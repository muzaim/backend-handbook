# 06. Message Queue & Asynchronous Processing

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

During a concert flash sale where **100,000 concurrent users compete for 5,000 tickets**, roughly **1,500 active buyers** admitted from the Virtual Waiting Room click **"Pay Now"** and complete payment nearly simultaneously within the first 120 seconds.

If the Go Gin backend executes every post-checkout task **synchronously (blocking)** inside a single HTTP request lifecycle:
1. Validate the reservation and persist `orders` + `payments` rows in PostgreSQL (~20 ms).
2. Call the Payment Gateway API to initiate or verify the transaction (~450 ms).
3. Render a PDF e-ticket + cryptographically signed QR code (~600 ms, CPU-intensive).
4. Send a confirmation email with the e-ticket attachment via an external SMTP/email provider (~800 ms).
5. Dispatch a mobile push notification and sync event analytics (~300 ms).

Total request latency balloons past **2.1 seconds** even on a sunny day—and collapses into a production outage the moment any downstream dependency slows down:
- **HTTP Goroutines & DB Connections Held Hostage**: If the email provider stalls for 8 seconds or the Payment Gateway slows down, thousands of HTTP requests pile up inside Go Gin pods, exhausting memory and PgBouncer connection slots.
- **Cascading Failures**: A `503` error from the SMTP server causes the checkout endpoint itself to fail, leaving buyers with error screens even though payment succeeded or the order was already recorded.
- **Zero Automatic Recovery**: If PDF generation fails because Kubernetes restarts a Go pod mid-request, the e-ticket is never delivered and no durable record exists to retry the task.

**Solution with Message Queues & Asynchronous Processing:**
Decouple the **critical synchronous path** from **background side effects** using **RabbitMQ** and a **Go Worker Pool**. The HTTP endpoint completes only validation, core PostgreSQL persistence, and publishing an `order.created` or `order.paid` event to the `ticketing.orders` exchange in **< 40 ms**, while downstream order processing, payment confirmation, e-ticket generation, and email notifications run asynchronously with **publisher confirms**, **manual acknowledgments**, **tiered retries**, a **Dead Letter Queue (`orders.dlq`)**, and **idempotent consumers**.

---

## 2. What Is It and What Is It For?

### 2.1. What Are Message Brokers & Asynchronous Processing?

A **Message Broker** (such as [RabbitMQ](../../../tools-and-technologies/rabbitmq/README.en.md) or [Apache Kafka](../../../tools-and-technologies/kafka/README.en.md)) is intermediary middleware that accepts, buffers, routes, and delivers messages/events from sending services (**Producers**) to processing services (**Consumers/Workers**) in a decoupled manner. Foundational coverage is also available in [Message Queues](../../../async-and-distributed-systems/message-queues/README.en.md).

In a high-throughput ticketing backend, **Asynchronous Processing** draws a strict boundary between two execution paths:
- **Synchronous Fast Path (Must Complete Before HTTP Response)**: Verify the admission token, check inventory/reservation eligibility, write core state to PostgreSQL (`reservations`, `orders`, `payments`), publish the event to RabbitMQ, and immediately return HTTP `202 Accepted` or `201 Created`.
- **Asynchronous Background Path (Executed by Workers Outside the HTTP Request)**:
  - `order.created`: Initialize payment session / invoice metadata, record audit logs, schedule the 10-minute reservation expiration timer.
  - `order.paid`: Transition `orders` to `PAID` and `reservations` to `COMPLETED`, generate signed QR e-ticket PDFs, send confirmation emails/push notifications, and update sales dashboards.

### 2.2. Message Broker Comparison: RabbitMQ vs Apache Kafka vs Redis Streams

Selecting the wrong broker leads to unnecessary operational overhead or missing queue semantics. Below is a concrete comparison of the three most common choices for ticketing backends:

| Dimension | RabbitMQ | Apache Kafka | Redis Streams |
| :--- | :--- | :--- | :--- |
| **Architecture Model** | *Smart broker, dumb consumer* (Exchange -> Binding -> Queue; messages deleted upon `Ack`) | *Dumb broker, smart consumer* (Distributed append-only commit log per partition; time/size retention) | In-memory append-only log inside Redis (`XADD`, `XREADGROUP`, `XACK`) |
| **Throughput & Latency** | Tens of thousands msg/sec per node; very low latency (~1–5 ms) | Hundreds of thousands to millions msg/sec per cluster; optimized for batching | Hundreds of thousands msg/sec; sub-millisecond latency (RAM-backed) |
| **Routing & Flexibility** | Rich routing (`direct`, `topic`, `fanout`, `headers`); native per-message ACK, TTL, and DLX | Simple (topic + partition key); no native DLX or per-message delayed retry queues | Basic (per stream key + consumer group); no complex exchange routing |
| **Retry & Dead Letter Queue** | Native and ergonomic via `x-dead-letter-exchange`, `x-message-ttl`, and per-message `orders.dlq` | Awkward for per-message retries without blocking partition offsets (requires dedicated retry topics) | Requires custom Pending Entry List (PEL) sweepers and application-managed DLQ streams |
| **Message Ordering** | FIFO on 1 queue + 1 consumer; breaks under parallel multi-consumers or retries | Strict ordering within a single partition keyed by partition key (e.g., `order_id`) | Ordered per stream key (timestamp ID), breaks across parallel consumer workers |
| **Event Replay / Audit** | Not designed for long-term historical replay (targeted DLQ replay only) | Excellent: consumers can rewind offsets to replay days/weeks of historical events | Constrained by RAM capacity (`MAXLEN` trimming); OOM risk on deep backlogs |
| **Durability & Storage** | Quorum Queues (Raft) + disk persistence are highly reliable for transactional workloads | Multi-replica disk commit logs (`ISR`) excel at massive durable streaming | Relies on Redis AOF/RDB snapshots; not a replacement for disk-first transactional brokers |
| **Best Fit in Ticketing** | **Primary for task queues & workflows**: `order.created`, `order.paid`, delayed expiration, webhook retries, DLQs | **Primary for event streaming & analytics**: clickstreams, real-time analytics, data warehouse pipelines | **Suitable for lightweight/ephemeral queues** when avoiding extra broker infrastructure |

In this ticketing handbook, **RabbitMQ** serves as the primary broker for order and payment processing because it natively provides **per-message acknowledgments**, **tiered retries via TTL + DLX**, **topic-based routing (`ticketing.orders`)**, and **Dead Letter Queues (`ticketing.dlx` -> `orders.dlq`)** with lower operational complexity than a Kafka cluster.

### 2.3. Core Mechanics You Must Master

1. **Producer & Consumer Reliability**:
   - **Durable Exchanges & Durable Queues**: Exchange and queue definitions survive RabbitMQ broker restarts.
   - **Persistent Messages (`DeliveryMode: amqp.Persistent`)**: Instructs RabbitMQ to persist message payloads to disk before confirming receipt.
   - **Publisher Confirms**: Broker-to-producer `ACK`/`NACK` confirmation verifying a message was durably persisted (and replicated to a Raft quorum on Quorum Queues). Without publisher confirms, `Publish` only guarantees bytes entered the local TCP socket buffer—messages can vanish silently on network drops.
2. **Go Worker Pool + `Qos` Prefetch**:
   - Without `ch.Qos(prefetchCount, 0, false)`, RabbitMQ pushes all 5,000 queued messages into a single Go worker pod in an unbounded flood, triggering Out-Of-Memory (OOM) crashes and unfair dispatch.
   - Aligning `prefetchCount` with a **bounded Go worker pool** (for example, `16` or `32` goroutines per pod) forces RabbitMQ to hold remaining messages safely on the broker until workers finish and `Ack` (**natural backpressure**).
3. **Consumer Acknowledgment (Manual `Ack` vs `Nack`)**:
   - Always set `autoAck = false`. With `autoAck = true`, RabbitMQ deletes the message the instant bytes leave the broker socket—if the Go pod crashes 1 millisecond later, the ticket order is permanently lost.
   - `d.Ack(false)`: Message succeeded (or was safely detected as a duplicate by the idempotency gate) and can be removed from the queue.
   - `d.Nack(false, false)` (`requeue=false`): Message failed and is **not** returned to the head of the queue; RabbitMQ routes it to the configured Dead Letter Exchange (`ticketing.dlx` -> `orders.dlq`).
   - `d.Nack(false, true)` (`requeue=true`): Immediately pushes the message back onto the original queue. **Dangerous for permanent errors** because it creates an infinite tight loop firing hundreds of times per second, starving valid traffic and burning CPU.
4. **Retry Mechanism (Tiered Exponential Delay via TTL + DLX & `x-death` Header)**:
   - Classify failures strictly into **Transient Errors** (PostgreSQL timeout, deadlock, Payment Gateway HTTP 503) that warrant retry, versus **Permanent Errors / Poison Pills** (corrupt JSON, invalid UUID, permanently expired reservation) that belong immediately in `orders.dlq`.
   - Because RabbitMQ does not offer native per-message sleep on a work queue, workers publish transient failures into **tiered retry queues** configured with `x-message-ttl` (`10s`, `60s`, `300s`) and `x-dead-letter-exchange: ticketing.orders`. When TTL expires, RabbitMQ automatically republishes the message back to the main exchange while appending metadata to the built-in `x-death` header (which we inspect alongside an explicit `x-retry-count` header up to `MaxRetries`).
5. **Dead Letter Queue (`ticketing.dlx` + `orders.dlq`)**:
   - The terminal holding queue for messages that exhaust `MaxRetries` (e.g., `3` attempts) or hit a permanent failure (*poison pills*).
   - Messages landing in `orders.dlq` trigger operational alerts so engineers can inspect payloads, deploy a fix or wait for downstream recovery, and **replay** messages back into `ticketing.orders` safely.
6. **Message Ordering & When Ordering Breaks**:
   - RabbitMQ guarantees strict FIFO ordering **only** with 1 queue, 1 single consumer (`prefetch = 1`), and zero retries/requeues.
   - The moment you run a **parallel worker pool / multiple consumers** or **retry queues**, ordering breaks: `order.created` may hit a brief DB timeout and enter `order.created.retry.10s.q`, while `order.paid` for the exact same `order_id` arrives 2 seconds later and executes first on another worker.
   - Production mitigation: Never rely solely on transport ordering. Enforce **PostgreSQL state-machine guards**, monotonic versions/timestamps, or sharded routing (RabbitMQ Consistent Hash Exchange / Kafka partition key `order_id`) whenever strict per-entity ordering is mandatory.
7. **Delivery Semantics: At-Most-Once, At-Least-Once, & Exactly-Once**:
   - **At-Most-Once** (`autoAck=true`, no publisher confirms): Processed 0 or 1 time. Fast, but messages can be dropped silently on crash. Unacceptable for ticket orders or payments.
   - **At-Least-Once** (`Publisher Confirms` + `Persistent` + `Manual Ack` after DB commit): Processed **at least once**, meaning **duplicates will happen** (e.g., a worker commits to PostgreSQL, then crashes right before its `Ack` frame reaches RabbitMQ, causing the broker to redeliver the message to another worker).
   - **Exactly-Once Delivery vs Effectively-Once Processing**: Across distributed components separated by a network (Broker + Go Worker + PostgreSQL), *true end-to-end exactly-once delivery* cannot be guaranteed at the transport layer because of partial failures between commit and acknowledgment. Production systems therefore achieve **Effectively-Once Processing = At-Least-Once Delivery + Idempotent Consumer**.
8. **Idempotent Consumer**:
   - Guarantees that processing the exact same message 2, 5, or 10 times produces the exact same final database state—zero duplicate orders, zero double stock deductions, and zero duplicate e-tickets.
   - Enforced atomically inside a **single PostgreSQL transaction** combining a deduplication table `processed_events(event_id, consumer_name)` with `PRIMARY KEY (event_id, consumer_name)` (`INSERT ... ON CONFLICT DO NOTHING`), domain `UNIQUE` constraints (`orders.reservation_id`, `orders(user_id, idempotency_key)`, `payments.provider_ref`), and guarded state transitions (`UPDATE orders SET status = 'PAID' WHERE id = $1 AND status = 'PENDING'`).

---

## 3. Why Is It Needed at High Throughput?

During a **100,000-user flash sale competing for 5,000 tickets**, moving non-blocking work behind RabbitMQ provides four immediate architectural benefits:

1. **Peak Shaving & Traffic Smoothing (Protecting PostgreSQL and External APIs)**:
   Even when 5,000 orders are placed within 30–60 seconds, RabbitMQ buffers the burst safely while the Go Worker Pool drains it at a steady, predictable pace safe for PostgreSQL, PDF renderers, and email providers (e.g., 200 messages/sec).
2. **Fault Isolation**:
   If the external SMTP email provider goes down for 15 minutes at launch time, checkout and payment APIs stay 100% healthy. `order.paid` messages wait durably in RabbitMQ and drain automatically once SMTP recovers.
3. **Predictable Low API Latency (p99 < 50 ms)**:
   Buyers receive immediate checkout confirmation without waiting for CPU-heavy QR PDF generation or slow external HTTP callbacks.
4. **Resilience & Auditability via Retries + DLQ**:
   No paid ticket order vanishes silently. Transient hiccups self-heal through tiered retry queues, while permanent failures accumulate visibly in `orders.dlq` for investigation and replay.

---

## 4. How It Works

### 4.1. Canonical Ticketing RabbitMQ Topology (Exchange, Tiered Retry, & DLQ)

```
+--------------------+     Publisher Confirm (ACK/NACK)     +----------------------------+
|  Go Gin API Pod    | -----------------------------------> |  Exchange: ticketing.orders|
| (Order/Payment API)|  routing_key: order.created          |  type: topic, durable      |
|                    |  routing_key: order.paid             +-------------+--------------+
+--------------------+                                                    |
                                           +------------------------------+------------------------------+
                                           | RK: order.created                                           | RK: order.paid
                                           v                                                             v
                              +--------------------------+                                  +--------------------------+
                              | Queue: orders.created.q  |                                  | Queue: orders.paid.q     |
                              | durable, quorum          |                                  | durable, quorum          |
                              | x-dead-letter-exchange:  |                                  | x-dead-letter-exchange:  |
                              |   ticketing.dlx          |                                  |   ticketing.dlx          |
                              +------------+-------------+                                  +------------+-------------+
                                           |                                                             |
                                           | Prefetch Qos(N)                                             | Prefetch Qos(N)
                                           v                                                             v
                              +----------------------------------------------------------------------------------------+
                              |                         Go Worker Pool (Bounded Goroutines)                            |
                              |  1. Begin PostgreSQL TX                                                                |
                              |  2. INSERT INTO processed_events ... ON CONFLICT DO NOTHING (Idempotency Gate)         |
                              |  3. Mutate orders / payments / reservations with State Guard                           |
                              |  4. COMMIT TX -> d.Ack(false)                                                          |
                              +----------------------+------------------------------------+----------------------------+
                                                     |                                    |
                          Transient Error &          |                                    | Permanent Error OR
                          retry_count < MaxRetries   |                                    | retry_count >= MaxRetries
                                                     v                                    v
                              +----------------------------------------+     +--------------------------+
                              | Tiered Retry Queues (TTL + DLX Back)   |     | Exchange: ticketing.dlx  |
                              |                                        |     | type: direct, durable    |
                              | Attempt 1 -> *.retry.10s.q  (10s TTL)  |     +------------+-------------+
                              | Attempt 2 -> *.retry.60s.q  (60s TTL)  |                  | RK: orders.dlq
                              | Attempt 3 -> *.retry.300s.q (300s TTL) |                  v
                              |                                        |     +--------------------------+
                              | When TTL expires:                      |     | Queue: orders.dlq        |
                              | x-dead-letter-exchange:                |     | (Poison Pills & Replay)  |
                              |   ticketing.orders (back to work Q)    |     +--------------------------+
                              +----------------------------------------+
```

### 4.2. At-Least-Once + Idempotent Consumer Flow (Surviving a Crash Before `Ack`)

```
RabbitMQ (orders.paid.q)              Worker Pod A                      PostgreSQL                       Worker Pod B
         |                                 |                                |                                 |
         |-- Deliver Event evt-991 ------->|                                |                                 |
         |                                 |-- BEGIN TX ------------------->|                                 |
         |                                 |-- INSERT processed_events      |                                 |
         |                                 |   ('evt-991', 'order-worker')  |                                 |
         |                                 |   --> 1 row inserted (OK)      |                                 |
         |                                 |-- UPDATE orders SET status=PAID|                                 |
         |                                 |   WHERE id=$1 AND status=PEND  |                                 |
         |                                 |-- COMMIT --------------------->|                                 |
         |                                 |                                |                                 |
         |                    [CRASH! Pod A OOM-killed before sending Ack]  |                                 |
         |                                 X                                |                                 |
         |                                                                  |                                 |
         |-- TCP dropped -> Redeliver Event evt-991 (redelivered=true) -------------------------------------->|
         |                                                                  |                                 |
         |                                                                  |<-- BEGIN TX --------------------|
         |                                                                  |<-- INSERT processed_events      |
         |                                                                  |    ('evt-991', 'order-worker')  |
         |                                                                  |    ON CONFLICT DO NOTHING       |
         |                                                                  |    --> 0 rows affected (DUP!)   |
         |                                                                  |<-- ROLLBACK (Skip side effects)-|
         |<------------------------------- d.Ack(false) ------------------------------------------------------|
         | (Safely removes message; zero duplicate payment/e-ticket!)       |                                 |
```

### 4.3. How Message Ordering Breaks Under Parallel Workers & Retries

```
Time   Incoming Event (Order #ORD-42)      Worker Pool / Broker Action
-----  ------------------------------      -----------------------------------------------------------
t=0ms  1. order.created (ORD-42)   ------> Worker-1 executes -> DB timeout -> routed to *.retry.10s.q
t=80ms 2. order.paid    (ORD-42)   ------> Worker-2 executes -> ARRIVES BEFORE order.created commits!

Consumer Mitigation:
- When Worker-2 sees order #ORD-42 does not exist yet:
  -> Return ErrTransient so order.paid enters order.paid.retry.10s.q and retries cleanly
     once order.created finishes, OR handle idempotent upsert / state validation.
```

---

## 5. Production-Grade Implementation (Golang, RabbitMQ, & PostgreSQL)

The implementation below uses the official `github.com/rabbitmq/amqp091-go` driver alongside the canonical ticketing PostgreSQL tables (`reservations`, `orders`, `payments`) and a consumer deduplication table (`processed_events`).

### 5.1. Canonical PostgreSQL Schema & Consumer Deduplication Table

```sql
-- Canonical ticketing tables operated on by the order & payment worker:
CREATE TABLE IF NOT EXISTS reservations (
    id         UUID PRIMARY KEY,
    event_id   UUID NOT NULL,
    tier_id    UUID NOT NULL,
    user_id    UUID NOT NULL,
    quantity   INT  NOT NULL CHECK (quantity > 0),
    status     TEXT NOT NULL CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS orders (
    id              UUID PRIMARY KEY,
    reservation_id  UUID NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID NOT NULL,
    total_cents     BIGINT NOT NULL CHECK (total_cents >= 0),
    status          TEXT NOT NULL CHECK (status IN ('PENDING', 'PAID', 'CANCELLED', 'EXPIRED')),
    idempotency_key TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, idempotency_key)
);

CREATE TABLE IF NOT EXISTS payments (
    id           UUID PRIMARY KEY,
    order_id     UUID NOT NULL REFERENCES orders(id),
    provider_ref TEXT NOT NULL UNIQUE,
    amount_cents BIGINT NOT NULL CHECK (amount_cents >= 0),
    status       TEXT NOT NULL CHECK (status IN ('INITIATED', 'PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Consumer idempotency table: composite primary key (event_id, consumer_name)
-- guarantees each event executes at most once per consumer inside the same DB TX.
CREATE TABLE IF NOT EXISTS processed_events (
    event_id      UUID NOT NULL,
    consumer_name TEXT NOT NULL,
    processed_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (event_id, consumer_name)
);
```

#### Step-by-Step Walkthrough of the SQL Schema:
1. **Defense in Depth**: Beyond `processed_events` deduplicating redelivered RabbitMQ `event_id` values, the domain `UNIQUE (reservation_id)`, `UNIQUE (user_id, idempotency_key)` constraints on `orders`, and `UNIQUE (provider_ref)` on `payments` block duplicates even if a producer accidentally publishes two distinct `event_id` envelopes for the same business transaction.
2. **Composite Primary Key `(event_id, consumer_name)`**: Allows distinct downstream services (e.g., `order-payment-worker` and `email-notification-worker`) to each process the same `event_id` independently without colliding.

---

### 5.2. RabbitMQ Topology Declaration (`ticketing.orders`, Tiered Retry Queues, `ticketing.dlx`, `orders.dlq`)

```go
package mq

import (
	"fmt"

	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	OrdersExchange = "ticketing.orders"
	RetryExchange  = "ticketing.orders.retry"
	DeadLetterExch = "ticketing.dlx"

	RKOrderCreated = "order.created"
	RKOrderPaid    = "order.paid"
	RKOrdersDLQ    = "orders.dlq"

	OrderCreatedQ  = "orders.created.q"
	OrderPaidQ     = "orders.paid.q"
	OrdersDLQ      = "orders.dlq"
)

// DeclareTopology idempotently declares all exchanges, quorum work queues,
// per-routing-key tiered retry queues, and the dead letter queue at startup.
func DeclareTopology(ch *amqp.Channel) error {
	// 1. Durable topic exchange for orders, direct exchange for retries, and DLX
	exchanges := []struct {
		name string
		kind string
	}{
		{OrdersExchange, "topic"},
		{RetryExchange, "direct"},
		{DeadLetterExch, "direct"},
	}
	for _, ex := range exchanges {
		if err := ch.ExchangeDeclare(ex.name, ex.kind, true, false, false, false, nil); err != nil {
			return fmt.Errorf("declare exchange %s: %w", ex.name, err)
		}
	}

	// 2. Dead Letter Queue (orders.dlq) for poison pills & exhausted retries
	if _, err := ch.QueueDeclare(OrdersDLQ, true, false, false, false, nil); err != nil {
		return fmt.Errorf("declare dlq %s: %w", OrdersDLQ, err)
	}
	if err := ch.QueueBind(OrdersDLQ, RKOrdersDLQ, DeadLetterExch, false, nil); err != nil {
		return fmt.Errorf("bind dlq %s: %w", OrdersDLQ, err)
	}

	// 3. Main Work Queues configured with DLX fallback to ticketing.dlx -> orders.dlq
	workQueues := []struct {
		name       string
		routingKey string
	}{
		{OrderCreatedQ, RKOrderCreated},
		{OrderPaidQ, RKOrderPaid},
	}
	for _, q := range workQueues {
		args := amqp.Table{
			"x-dead-letter-exchange":    DeadLetterExch,
			"x-dead-letter-routing-key": RKOrdersDLQ,
			"x-queue-type":              "quorum", // Raft-replicated durability in production clusters
		}
		if _, err := ch.QueueDeclare(q.name, true, false, false, false, args); err != nil {
			return fmt.Errorf("declare queue %s: %w", q.name, err)
		}
		if err := ch.QueueBind(q.name, q.routingKey, OrdersExchange, false, nil); err != nil {
			return fmt.Errorf("bind queue %s: %w", q.name, err)
		}

		// 4. Dedicated 3-tier exponential retry queues (10s -> 60s -> 300s) per routing key
		if err := DeclareRetryQueuesForRK(ch, q.routingKey); err != nil {
			return err
		}
	}

	return nil
}

// DeclareRetryQueuesForRK creates 3 tiered TTL retry queues (10s, 60s, 300s) for a specific
// target routing key ("order.created" or "order.paid") so expired messages always dead-letter
// cleanly back to their exact original routing key on ticketing.orders.
func DeclareRetryQueuesForRK(ch *amqp.Channel, targetRK string) error {
	tiers := []struct {
		suffix string
		ttlMs  int32
	}{
		{"10s", 10_000},
		{"60s", 60_000},
		{"300s", 300_000},
	}

	for _, t := range tiers {
		qName := fmt.Sprintf("%s.retry.%s.q", targetRK, t.suffix)
		args := amqp.Table{
			"x-message-ttl":             t.ttlMs,
			"x-dead-letter-exchange":    OrdersExchange,
			"x-dead-letter-routing-key": targetRK,
		}
		if _, err := ch.QueueDeclare(qName, true, false, false, false, args); err != nil {
			return fmt.Errorf("declare retry queue %s: %w", qName, err)
		}
		if err := ch.QueueBind(qName, qName, RetryExchange, false, nil); err != nil {
			return fmt.Errorf("bind retry queue %s: %w", qName, err)
		}
	}
	return nil
}
```

#### Step-by-Step Walkthrough of the Topology Setup:
1. **`x-queue-type: "quorum"`**: Uses Raft-based consensus replication instead of deprecated classic mirrored queues so committed messages survive individual RabbitMQ node failures.
2. **Per-Routing-Key Tiered Retry Queues (`DeclareRetryQueuesForRK`)**: Sets an explicit `x-dead-letter-routing-key` matching `order.created` or `order.paid`, guaranteeing that after waiting `10s`, `60s`, or `300s`, each message returns strictly to its original work queue without cross-routing.
3. **Automatic DLX Fallback**: When a worker invokes `d.Nack(false, false)` on a work queue for a poison pill or exhausted retry count, RabbitMQ automatically routes the message through `ticketing.dlx` into `orders.dlq`.

---

### 5.3. Producer with Publisher Confirms & Persistent Messages

```go
package mq

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"sync"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"
)

// OrderEvent is the canonical JSON envelope for order.created and order.paid events.
type OrderEvent struct {
	EventID        string    `json:"event_id"`        // Unique UUID for consumer idempotency
	EventType      string    `json:"event_type"`      // "order.created" | "order.paid"
	OrderID        string    `json:"order_id"`
	ReservationID  string    `json:"reservation_id"`
	UserID         string    `json:"user_id"`
	TotalCents     int64     `json:"total_cents"`
	IdempotencyKey string    `json:"idempotency_key"`
	ProviderRef    string    `json:"provider_ref,omitempty"` // Populated on order.paid
	OccurredAt     time.Time `json:"occurred_at"`
}

// OrderProducer publishes persistent events safely using RabbitMQ Publisher Confirms.
type OrderProducer struct {
	mu sync.Mutex
	ch *amqp.Channel
}

func NewOrderProducer(conn *amqp.Connection) (*OrderProducer, error) {
	ch, err := conn.Channel()
	if err != nil {
		return nil, fmt.Errorf("open producer channel: %w", err)
	}

	// Put this channel into Publisher Confirm mode.
	if err := ch.Confirm(false); err != nil {
		_ = ch.Close()
		return nil, fmt.Errorf("enable publisher confirms: %w", err)
	}

	return &OrderProducer{ch: ch}, nil
}

// PublishEvent sends a persistent message and awaits broker ACK confirmation before returning.
func (p *OrderProducer) PublishEvent(ctx context.Context, exchange, routingKey string, evt OrderEvent, extraHeaders amqp.Table) error {
	body, err := json.Marshal(evt)
	if err != nil {
		return fmt.Errorf("marshal order event: %w", err)
	}

	headers := amqp.Table{
		"x-event-id":   evt.EventID,
		"x-event-type": evt.EventType,
	}
	for k, v := range extraHeaders {
		headers[k] = v
	}

	// amqp.Channel is NOT safe for concurrent Publish calls; serialize with a mutex
	// (under extreme publish concurrency, replace with a small pool of 8-16 channels).
	p.mu.Lock()
	defer p.mu.Unlock()

	confirmation, err := p.ch.PublishWithDeferredConfirmWithContext(
		ctx,
		exchange,
		routingKey,
		true,  // mandatory: fail if no queue is bound to this routing key
		false, // immediate: deprecated in AMQP 0-9-1
		amqp.Publishing{
			ContentType:  "application/json",
			DeliveryMode: amqp.Persistent, // Persist message to disk (value = 2)
			MessageId:    evt.EventID,
			Timestamp:    time.Now().UTC(),
			Headers:      headers,
			Body:         body,
		},
	)
	if err != nil {
		return fmt.Errorf("publish to %s (%s): %w", exchange, routingKey, err)
	}

	// Block until broker confirms persistence (ACK/NACK) or context times out.
	acked, err := confirmation.WaitContext(ctx)
	if err != nil {
		return fmt.Errorf("wait publisher confirm: %w", err)
	}
	if !acked {
		return errors.New("rabbitmq NACKed published message: broker refused persistence")
	}

	return nil
}

func (p *OrderProducer) Close() error {
	p.mu.Lock()
	defer p.mu.Unlock()
	return p.ch.Close()
}
```

#### Step-by-Step Walkthrough of the Producer:
1. **`ch.Confirm(false)` + `PublishWithDeferredConfirmWithContext`**: Enables broker acknowledgments on the channel. `confirmation.WaitContext(ctx)` waits until RabbitMQ confirms the message is persisted (and Raft-replicated on a Quorum Queue). If RabbitMQ returns `NACK` (for example, during a disk alarm), the producer surfaces an explicit error so the caller or Outbox relay can retry.
2. **`DeliveryMode: amqp.Persistent` + `mandatory: true`**: Ensures messages survive broker restarts and prevents silent drops caused by misconfigured routing keys.
3. **Mutex Synchronization**: Because `amqp091-go` channels are not concurrency-safe for overlapping `Publish` frames, the mutex prevents protocol corruption; high-RPS services can scale this directly into a bounded channel pool (e.g., 8–16 channels per pod).

---

### 5.4. Consumer Worker Pool (Golang) with Manual `Ack`, Tiered Retry (`x-death`), DLQ, & Idempotent PostgreSQL Handler

```go
package worker

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"log/slog"
	"sync"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"

	"ticketing/internal/mq"
)

const (
	MaxRetries   = 3
	ConsumerName = "order-payment-worker"
)

// ErrTransient marks temporary failures (DB timeout, gateway 503, out-of-order dependency)
// that should be retried via the tiered retry queues.
var ErrTransient = errors.New("transient processing error")

// ErrPermanent marks poison pills (malformed JSON, permanent business rule failure)
// that must route directly to orders.dlq without wasting retry attempts.
var ErrPermanent = errors.New("permanent processing error")

type OrderWorkerPool struct {
	conn       *amqp.Connection
	producer   *mq.OrderProducer // Dedicated publisher channel for routing to retry queues
	db         *sql.DB
	logger     *slog.Logger
	numWorkers int
	queueName  string
	targetRK   string
}

func NewOrderWorkerPool(
	conn *amqp.Connection,
	producer *mq.OrderProducer,
	db *sql.DB,
	logger *slog.Logger,
	queueName, targetRK string,
	numWorkers int,
) *OrderWorkerPool {
	return &OrderWorkerPool{
		conn:       conn,
		producer:   producer,
		db:         db,
		logger:     logger,
		numWorkers: numWorkers,
		queueName:  queueName,
		targetRK:   targetRK,
	}
}

// Start runs a bounded goroutine worker pool and drains in-flight work cleanly when ctx cancels.
func (w *OrderWorkerPool) Start(ctx context.Context) error {
	ch, err := w.conn.Channel()
	if err != nil {
		return fmt.Errorf("open consumer channel: %w", err)
	}
	defer ch.Close()

	// 1. Qos Prefetch: cap unacknowledged messages to match worker pool capacity.
	// Prevents a single pod from hoarding thousands of messages in RAM (backpressure).
	if err := ch.Qos(w.numWorkers, 0, false); err != nil {
		return fmt.Errorf("set qos prefetch: %w", err)
	}

	// 2. Start consuming with autoAck = false (mandatory manual Ack/Nack).
	consumerTag := fmt.Sprintf("%s-%s", ConsumerName, w.queueName)
	deliveries, err := ch.Consume(
		w.queueName,
		consumerTag,
		false, // autoAck = false
		false, // exclusive
		false, // noLocal
		false, // noWait
		nil,
	)
	if err != nil {
		return fmt.Errorf("consume queue %s: %w", w.queueName, err)
	}

	jobs := make(chan amqp.Delivery, w.numWorkers)
	var wg sync.WaitGroup

	// 3. Spawn bounded worker goroutines matching numWorkers.
	for i := 0; i < w.numWorkers; i++ {
		wg.Add(1)
		go func(workerID int) {
			defer wg.Done()
			for d := range jobs {
				w.handleDelivery(ctx, workerID, d)
			}
		}(i + 1)
	}

	// 4. Dispatcher: feed deliveries to workers until graceful shutdown.
	go func() {
		defer close(jobs)
		for {
			select {
			case <-ctx.Done():
				// Stop receiving new deliveries; let active workers finish in-flight DB transactions
				_ = ch.Cancel(consumerTag, false)
				return
			case d, ok := <-deliveries:
				if !ok {
					return
				}
				jobs <- d
			}
		}
	}()

	wg.Wait()
	return nil
}

// handleDelivery orchestrates decoding, idempotent execution, retry routing, and manual Ack/Nack.
func (w *OrderWorkerPool) handleDelivery(parentCtx context.Context, workerID int, d amqp.Delivery) {
	ctx, cancel := context.WithTimeout(parentCtx, 15*time.Second)
	defer cancel()

	var evt mq.OrderEvent
	if err := json.Unmarshal(d.Body, &evt); err != nil {
		// Corrupt payload (poison pill): never retry; Nack(requeue=false) -> orders.dlq
		w.logger.Error("poison pill: failed to unmarshal JSON", "worker_id", workerID, "err", err)
		_ = d.Nack(false, false)
		return
	}

	err := w.processIdempotently(ctx, evt)
	if err == nil {
		// Success (or duplicate safely ignored): acknowledge so RabbitMQ removes the message.
		if ackErr := d.Ack(false); ackErr != nil {
			w.logger.Error("failed to send Ack", "event_id", evt.EventID, "err", ackErr)
		}
		return
	}

	// Permanent error -> dead-letter immediately to ticketing.dlx -> orders.dlq
	if errors.Is(err, ErrPermanent) {
		w.logger.Error("permanent error, routing straight to DLQ", "event_id", evt.EventID, "err", err)
		_ = d.Nack(false, false)
		return
	}

	// Transient error -> inspect prior retry attempts from x-death / x-retry-count headers
	retryCount := extractRetryCount(d.Headers)
	if retryCount >= MaxRetries {
		w.logger.Error("max retries exhausted, routing to DLQ",
			"event_id", evt.EventID,
			"retry_count", retryCount,
			"err", err,
		)
		// Nack(requeue=false) triggers x-dead-letter-exchange: ticketing.dlx -> orders.dlq
		_ = d.Nack(false, false)
		return
	}

	// Select exponential retry tier for next attempt: 10s -> 60s -> 300s
	nextAttempt := retryCount + 1
	retryQueueRK := selectRetryQueue(w.targetRK, nextAttempt)

	retryHeaders := amqp.Table{
		"x-retry-count": int32(nextAttempt),
		"x-last-error":  err.Error(),
	}

	// Publish to retry queue with Publisher Confirms FIRST before Acking the original message
	// so a broker hiccup never drops the message in transit.
	if pubErr := w.producer.PublishEvent(ctx, mq.RetryExchange, retryQueueRK, evt, retryHeaders); pubErr != nil {
		w.logger.Error("failed to publish to retry queue, requeuing original message",
			"event_id", evt.EventID,
			"err", pubErr,
		)
		_ = d.Nack(false, true)
		return
	}

	w.logger.Warn("scheduled message into tiered retry queue",
		"event_id", evt.EventID,
		"attempt", nextAttempt,
		"retry_queue", retryQueueRK,
		"err", err,
	)
	// Message is durably confirmed in the retry queue -> safe to Ack original delivery.
	_ = d.Ack(false)
}

// processIdempotently executes processed_events deduplication and domain mutations
// inside a SINGLE atomic PostgreSQL transaction.
func (w *OrderWorkerPool) processIdempotently(ctx context.Context, evt mq.OrderEvent) error {
	tx, err := w.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return fmt.Errorf("%w: begin tx: %v", ErrTransient, err)
	}
	defer tx.Rollback()

	// 1. Idempotency Gate: atomically record event_id for this consumer.
	res, err := tx.ExecContext(ctx, `
		INSERT INTO processed_events (event_id, consumer_name)
		VALUES ($1, $2)
		ON CONFLICT (event_id, consumer_name) DO NOTHING
	`, evt.EventID, ConsumerName)
	if err != nil {
		return fmt.Errorf("%w: insert processed_events: %v", ErrTransient, err)
	}

	affected, err := res.RowsAffected()
	if err != nil {
		return fmt.Errorf("%w: rows affected: %v", ErrTransient, err)
	}
	if affected == 0 {
		// Already committed previously -> treat as idempotent success without repeating side effects.
		w.logger.Info("duplicate event ignored idempotently", "event_id", evt.EventID)
		return nil
	}

	// 2. Dispatch domain business logic by EventType
	switch evt.EventType {
	case mq.RKOrderCreated:
		if err := handleOrderCreatedTx(ctx, tx, evt); err != nil {
			return err
		}
	case mq.RKOrderPaid:
		if err := handleOrderPaidTx(ctx, tx, evt); err != nil {
			return err
		}
	default:
		return fmt.Errorf("%w: unknown event_type %q", ErrPermanent, evt.EventType)
	}

	// 3. Atomic commit: processed_events record and order/payment mutations succeed together.
	if err := tx.Commit(); err != nil {
		return fmt.Errorf("%w: commit tx: %v", ErrTransient, err)
	}
	return nil
}

// handleOrderCreatedTx persists the order idempotently guarded by reservation status & UNIQUE constraints.
func handleOrderCreatedTx(ctx context.Context, tx *sql.Tx, evt mq.OrderEvent) error {
	var resStatus string
	err := tx.QueryRowContext(ctx, `
		SELECT status FROM reservations WHERE id = $1 FOR UPDATE
	`, evt.ReservationID).Scan(&resStatus)
	if errors.Is(err, sql.ErrNoRows) {
		return fmt.Errorf("%w: reservation %s not found", ErrPermanent, evt.ReservationID)
	}
	if err != nil {
		return fmt.Errorf("%w: query reservation: %v", ErrTransient, err)
	}
	if resStatus == "EXPIRED" || resStatus == "CANCELLED" {
		return fmt.Errorf("%w: reservation %s is already %s", ErrPermanent, evt.ReservationID, resStatus)
	}

	// ON CONFLICT DO NOTHING leverages UNIQUE (reservation_id)
	_, err = tx.ExecContext(ctx, `
		INSERT INTO orders (id, reservation_id, user_id, total_cents, status, idempotency_key)
		VALUES ($1, $2, $3, $4, 'PENDING', $5)
		ON CONFLICT (reservation_id) DO NOTHING
	`, evt.OrderID, evt.ReservationID, evt.UserID, evt.TotalCents, evt.IdempotencyKey)
	if err != nil {
		return fmt.Errorf("%w: insert order: %v", ErrTransient, err)
	}

	return nil
}

// handleOrderPaidTx enforces state-machine guards and finalizes orders, payments, & reservations.
func handleOrderPaidTx(ctx context.Context, tx *sql.Tx, evt mq.OrderEvent) error {
	if evt.ProviderRef == "" {
		return fmt.Errorf("%w: missing provider_ref on order.paid", ErrPermanent)
	}

	// Check order existence (handles out-of-order delivery when order.paid overtakes order.created)
	var currentStatus string
	err := tx.QueryRowContext(ctx, `
		SELECT status FROM orders WHERE id = $1 FOR UPDATE
	`, evt.OrderID).Scan(&currentStatus)
	if errors.Is(err, sql.ErrNoRows) {
		// order.created may still be in-flight or retrying -> treat as Transient Error!
		return fmt.Errorf("%w: order %s not found yet (possible out-of-order)", ErrTransient, evt.OrderID)
	}
	if err != nil {
		return fmt.Errorf("%w: lock order: %v", ErrTransient, err)
	}

	// State-machine guard: if already PAID, treat as idempotent success
	if currentStatus == "PAID" {
		return nil
	}
	if currentStatus != "PENDING" {
		return fmt.Errorf("%w: invalid state transition from %s to PAID", ErrPermanent, currentStatus)
	}

	// Record payment idempotently via UNIQUE (provider_ref)
	_, err = tx.ExecContext(ctx, `
		INSERT INTO payments (id, order_id, provider_ref, amount_cents, status)
		VALUES (gen_random_uuid(), $1, $2, $3, 'PAID')
		ON CONFLICT (provider_ref) DO UPDATE
		SET status = 'PAID', updated_at = NOW()
		WHERE payments.status IN ('INITIATED', 'PENDING')
	`, evt.OrderID, evt.ProviderRef, evt.TotalCents)
	if err != nil {
		return fmt.Errorf("%w: upsert payment: %v", ErrTransient, err)
	}

	// Atomically finalize orders -> PAID and reservations -> COMPLETED
	if _, err := tx.ExecContext(ctx, `
		UPDATE orders SET status = 'PAID', updated_at = NOW()
		WHERE id = $1 AND status = 'PENDING'
	`, evt.OrderID); err != nil {
		return fmt.Errorf("%w: update order paid: %v", ErrTransient, err)
	}

	if _, err := tx.ExecContext(ctx, `
		UPDATE reservations SET status = 'COMPLETED'
		WHERE id = $1 AND status = 'ACTIVE'
	`, evt.ReservationID); err != nil {
		return fmt.Errorf("%w: complete reservation: %v", ErrTransient, err)
	}

	return nil
}

// extractRetryCount inspects both our explicit x-retry-count header and RabbitMQ's native
// x-death header (cumulative count of dead-lettered expirations from TTL retry queues).
func extractRetryCount(headers amqp.Table) int {
	if headers == nil {
		return 0
	}

	var maxCount int
	if v, ok := headers["x-retry-count"]; ok {
		switch n := v.(type) {
		case int32:
			maxCount = int(n)
		case int64:
			maxCount = int(n)
		case int:
			maxCount = n
		}
	}

	// Also inspect RabbitMQ's built-in x-death header populated by TTL + DLX cycles
	if rawDeaths, ok := headers["x-death"].([]interface{}); ok {
		var deathTotal int
		for _, item := range rawDeaths {
			if tbl, ok := item.(amqp.Table); ok {
				if cnt, ok := tbl["count"].(int64); ok {
					deathTotal += int(cnt)
				}
			}
		}
		if deathTotal > maxCount {
			maxCount = deathTotal
		}
	}

	return maxCount
}

func selectRetryQueue(targetRK string, attempt int) string {
	switch attempt {
	case 1:
		return fmt.Sprintf("%s.retry.10s.q", targetRK)
	case 2:
		return fmt.Sprintf("%s.retry.60s.q", targetRK)
	default:
		return fmt.Sprintf("%s.retry.300s.q", targetRK)
	}
}
```

#### Step-by-Step Walkthrough of the Consumer Worker Pool:
1. **Backpressure via `ch.Qos(w.numWorkers, 0, false)`**: RabbitMQ delivers at most `numWorkers` unacknowledged messages to this pod concurrently. When all 16 worker goroutines are busy executing PostgreSQL queries, message #17 stays buffered on the broker—keeping pod memory flat and distributing remaining work fairly to other worker pods.
2. **Separate Consume vs Publish Channels**: Workers never call `Publish` on the consuming channel `ch` (which would violate AMQP channel concurrency rules); instead, retry republishing flows through `w.producer` on its own Publisher-Confirm-enabled channel.
3. **Safe *Publish-Before-Ack* Ordering on Retries**: On an `ErrTransient`, the worker first publishes the retry copy into `order.created.retry.10s.q` and waits for RabbitMQ's Publisher Confirm. Only **after** the copy is durably confirmed does the worker invoke `d.Ack(false)` on the original delivery. If publishing fails mid-flight, the original delivery is not acked, preventing message loss.
4. **Strict Poison Pill vs Transient Error Classification**: Malformed JSON or an already-`EXPIRED` reservation returns `ErrPermanent`, triggering `d.Nack(false, false)` so `x-dead-letter-exchange: ticketing.dlx` immediately isolates the message in `orders.dlq` without burning retry cycles.
5. **Pragmatic Out-of-Order Recovery**: Inside `handleOrderPaidTx`, if `order.paid` arrives before `order.created` commits (due to parallel workers or retries), `sql.ErrNoRows` is treated as `ErrTransient`. The event enters `order.paid.retry.10s.q` and succeeds 10 seconds later once the `orders` row is present—while still terminating cleanly in `orders.dlq` after `MaxRetries` if the order ID truly does not exist.
6. **Atomic Idempotency Transaction**: `INSERT INTO processed_events ... ON CONFLICT DO NOTHING` and all `orders`/`payments`/`reservations` updates execute within the **same PostgreSQL transaction**. If `tx.Commit()` fails, the `processed_events` insert rolls back automatically so subsequent retries are never falsely skipped.
7. **Graceful Shutdown**: On context cancellation (e.g., Kubernetes `SIGTERM`), the dispatcher calls `ch.Cancel(...)` to halt new deliveries, closes `jobs`, and awaits `wg.Wait()` so every in-flight goroutine finishes its database transaction and sends `Ack` before process exit.

---

## 6. Trade-offs (Pros & Cons)

### Pros
- **Strong Decoupling & Resilience**: The checkout API stays completely insulated from slow or failing PDF renderers, SMTP servers, and downstream analytics services.
- **Controlled Traffic Smoothing**: A burst of 5,000 orders in seconds is absorbed safely by RabbitMQ and drained at a steady rate by the Go Worker Pool without overwhelming PostgreSQL.
- **Structured Failure Recovery**: Separating tiered retry queues (for transient hiccups) from `orders.dlq` (for poison pills) ensures every failure is visible, inspectable, and replayable.
- **Independent Horizontal Scaling**: You can scale `order-payment-worker` from 4 to 20 pods during a concert drop without touching the public HTTP API tier.

### Cons
- **Eventual Consistency**: Buyers do not receive a rendered PDF e-ticket inside the initial HTTP `201`/`202` response; the client must display a *"Processing your order"* state backed by short polling, WebSockets, or email notifications.
- **Operational Overhead**: Engineers must monitor RabbitMQ cluster health (disk/memory alarms, Quorum Raft replication), queue depth, and maintain operational runbooks for inspecting and replaying `orders.dlq`.
- **Mandatory Idempotency & Out-of-Order Handling**: Moving from synchronous calls to *at-least-once* messaging requires every consumer to be strictly idempotent and resilient to out-of-order deliveries.
- **Producer Dual-Write Gap**: If an HTTP handler commits to PostgreSQL and then calls `PublishEvent` separately, a crash between those two steps persists the DB row without ever emitting the RabbitMQ event (solved completely by the **Transactional Outbox Pattern** covered in Chapter 10).

---

## 7. When to Use vs When to Avoid

### When to Use
- **Post-Transaction Side Effects**: Generating QR PDF e-tickets, dispatching confirmation emails/SMS/push notifications, and feeding analytics pipelines.
- **Slow or Unreliable External Integrations**: Outbound merchant webhooks, payment gateway reconciliation jobs, or third-party CRM syncs with multi-hundred-millisecond latencies.
- **Bursty Write Workloads**: Buffering massive payment webhook bursts during a flash sale so bounded worker pools protect PostgreSQL connection pools.
- **Delayed Workflows**: Such as enforcing the 10-minute ticket reservation expiration window (implemented in detail in Chapter 07).

### When to Avoid
- **Immediate User-Facing Validation**: Do not push authentication checks, admission-token verification, or seat/inventory reservation locks behind an async queue if the buyer needs instant synchronous confirmation of whether seat `A1` was secured.
- **Simple Read Queries (CRUD Reads)**: Serving event catalogs or remaining tier stock belongs on HTTP APIs + Redis caching; adding a queue only adds latency and complexity.
- **Massive Historical Event Streaming & Multi-Consumer Replay**: If you need to retain millions of clickstream events per second for 30 days across analytics and ML consumers, use [Apache Kafka](../../../tools-and-technologies/kafka/README.en.md) instead of RabbitMQ.

---

## 8. Key Observability Metrics (Monitoring Dashboard)

Track these Prometheus + Grafana metrics (expanded in Chapter 12) to detect queue degradation before buyers notice:

- **`rabbitmq_queue_messages_ready` (Gauge per queue)**: Messages waiting in `orders.created.q` and `orders.paid.q`. Sustained growth with constant worker replicas indicates consumer lag—a direct trigger to scale worker pods.
- **`rabbitmq_queue_messages_unacked` (Gauge)**: In-flight messages currently held by workers. Healthy values stay ≤ `worker_pods × prefetch_count`. Staying pegged at the ceiling while throughput drops signals worker deadlocks, DB pool exhaustion, or leaked unacked messages.
- **`rabbitmq_queue_messages_ready{queue="orders.dlq"}` (Gauge — Critical Alert)**: Messages in the Dead Letter Queue. Any increment `> 0` must page/alert engineers because it represents a poison pill or an order/payment failure that exhausted all retries.
- **`worker_message_processing_duration_seconds` (Histogram — p50, p95, p99)**: End-to-end processing latency per `event_type`. A p99 jump on `order.paid` immediately exposes slow PostgreSQL queries or row-lock contention.
- **`worker_messages_total{event_type, outcome}` (Counter)**: Breakdown of message outcomes (`acked`, `retried`, `dlq`, `duplicate_skipped`). A sudden spike in `duplicate_skipped` warns of broker network instability or worker pods crashing before sending `Ack`.
- **`rabbitmq_publish_confirm_duration_seconds` & `rabbitmq_publish_nacks_total`**: Tracks broker persistence latency and surfaces publisher confirm rejections (e.g., RabbitMQ disk or memory high-watermark alarms).

---

## 9. Real-World Failure Scenarios & Ticketing Edge Cases

### 9.1. Poison Pill Tight Loop Taking Down the Worker Fleet (`Nack(requeue=true)`)
- **Incident**: Three minutes into a concert drop, a newly enabled e-wallet payment channel sent `amount_cents` as the JSON string `"150000"` instead of the integer `150000`. Legacy consumer code called `d.Nack(false, true)` whenever `json.Unmarshal` failed.
- **Impact**: 400 malformed messages cycled back to the head of the queue and retried up to 2,000 times per second across all workers. Container logs filled node disks in 4 minutes, worker CPU pinned at 100%, and 4,600 valid payment confirmations stalled behind the poison pills right up against the 10-minute reservation timeout.
- **Resolution**: Strictly separate `ErrPermanent` from `ErrTransient`, ban unbounded `Nack(requeue=true)` on parsing/business failures, and route poison pills immediately via `Nack(false, false)` into `ticketing.dlx` -> `orders.dlq` with alerting. After deploying the parser fix, all 400 messages were replayed cleanly from `orders.dlq`.

### 9.2. Duplicate Payment Finalization After Pod OOM-Kill Before `Ack`
- **Incident**: When 2,000 `order.paid` events arrived in a burst, a service deployed with `Qos(0, 0, false)` (*unlimited prefetch*) also ran heavy PDF rendering inside the same worker process. One Go pod pulled 1,400 messages into RAM, committed 300 payments to PostgreSQL, and was `OOMKilled` before sending `Ack` frames back to RabbitMQ.
- **Impact**: RabbitMQ detected the dropped TCP connection and immediately redelivered all 300 `order.paid` events to surviving pods. Without `processed_events` and `UNIQUE (provider_ref)`, the system risked generating duplicate QR e-tickets and sending duplicate confirmation emails.
- **Resolution**: Enforce `Qos(numWorkers, 0, false)` (e.g., `16`), isolate CPU/RAM-heavy PDF rendering onto its own dedicated queue/worker deployment, and enforce the `processed_events` + `UNIQUE (provider_ref)` + `WHERE status = 'PENDING'` idempotency gate inside one atomic PostgreSQL transaction.

### 9.3. `order.paid` Overtaking `order.created` (Out-of-Order Delivery)
- **Incident**: An instant QRIS payment webhook arrived 800 ms after checkout, while the `order.created` worker experienced a 2-second DB connection retry delay. The `order.paid` worker ran `SELECT status FROM orders WHERE id = $1` and hit `sql.ErrNoRows`.
- **Impact**: Treating `sql.ErrNoRows` as `ErrPermanent` would immediately dump a legitimate paid transaction into `orders.dlq`, leaving the buyer stuck on *"Awaiting Payment"*.
- **Resolution**: Classify `sql.ErrNoRows` on `order.paid` as `ErrTransient`, routing it into `order.paid.retry.10s.q` so it succeeds 10 seconds later once `order.created` has committed (while `MaxRetries = 3` ensures genuinely invalid order IDs still terminate in `orders.dlq`).

---

## 10. Production Gotchas

1. **Enabling `autoAck: true` on Consumers**:
   Looks simpler in tutorials, but RabbitMQ deletes the message the moment bytes enter the worker's TCP receive buffer. Any pod restart or deployment rollout silently destroys live ticket orders.  
   *Mitigation*: Always enforce `autoAck: false` and invoke `d.Ack(false)` **only after** PostgreSQL `tx.Commit()` succeeds.
2. **Forgetting `ch.Qos(prefetch, 0, false)`**:
   RabbitMQ defaults to prefetch `0` (*unlimited*). A single newly booted worker pod vacuums thousands of messages into RAM, triggering OOM kills while peer pods sit idle (*worker starvation*).  
   *Mitigation*: Always match `prefetchCount` to the pod's bounded worker pool capacity (typically `1x` to `2x` worker goroutines).
3. **Sharing a Single `amqp.Channel` Across Goroutines Without Synchronization**:
   Unlike Go's built-in pooled `*sql.DB`, a single `amqp.Channel` is **not safe** for concurrent `Publish` calls and should never be shared simultaneously for consuming and high-volume publishing.  
   *Mitigation*: Separate producer and consumer connections/channels, guard producer publishing with a mutex or a dedicated channel pool.
4. **Calling Long `time.Sleep` Inside Consumer Handlers**:
   Sleeping for 30 seconds inside a worker goroutine to delay retries pins a prefetch slot, tanks worker throughput, and risks breaching RabbitMQ's `consumer_timeout` (default 30 minutes).  
   *Mitigation*: Offload backoff delays to **tiered TTL + DLX retry queues** so workers immediately release slots for healthy messages.
5. **Ignoring the PostgreSQL-to-RabbitMQ Dual-Write Gap**:
   When an HTTP handler commits to PostgreSQL and then invokes `producer.PublishEvent()`, a crash between those two lines leaves committed DB state with no published event.  
   *Mitigation*: For mission-critical workflows, use the **Transactional Outbox Pattern** (persist events to `outbox_events` in the same DB transaction, then relay to RabbitMQ), covered in depth in Chapter 10.
6. **Never Testing `orders.dlq` Replay Procedures**:
   Many teams build a DLQ without building or rehearsing a replay tool—and forget to reset `x-retry-count` headers, causing replayed messages to bounce straight back to `orders.dlq` on the first transient blip.  
   *Mitigation*: Maintain a tested DLQ replay CLI/script that resets `x-retry-count` before republishing to `ticketing.orders`, backed by 100% idempotent consumers.

---

## 11. Key Takeaways

1. **Decouple the Critical Path with RabbitMQ**: Keep Go Gin HTTP handlers focused on millisecond-level validation and core database writes, offloading downstream order processing, payment finalization, PDF e-tickets, and emails via `ticketing.orders` (`order.created`, `order.paid`).
2. **Match the Broker to the Workload**: Choose **RabbitMQ** for task queues, per-message ACK, tiered TTL+DLX retries, and DLQs; choose **Apache Kafka** for massive durable event streaming and long-term offset replay; use **Redis Streams** only for lightweight, short-lived queues.
3. **Enforce the Full Reliability Stack**: Pair **Durable Exchanges/Queues + Persistent Messages + Publisher Confirms** on producers with **Bounded Go Worker Pools + `Qos` Prefetch + Manual `Ack`/`Nack`** on consumers.
4. **Separate Transient Failures from Poison Pills**: Route temporary errors into tiered retry queues (`10s -> 60s -> 300s`) tracked via `x-death` / `x-retry-count`, and send permanent poison pills straight to `ticketing.dlx` -> `orders.dlq` (never use unbounded `Nack(requeue=true)`).
5. **Effectively-Once = At-Least-Once + Idempotent Consumer**: Because true network-level exactly-once delivery does not exist in distributed systems, combine at-least-once delivery with `processed_events` (`ON CONFLICT DO NOTHING`), domain `UNIQUE` constraints on `orders`/`payments`, and state-machine guards inside one atomic PostgreSQL transaction.
6. **Interview Takeaway**: When asked *"How do you guarantee no ticket order or payment is ever lost or double-processed when using a Message Queue?"*, walk through the full chain: **Publisher Confirms + Quorum/Durable Queues -> `Qos` Prefetch + Bounded Go Worker Pool -> Manual `Ack` after DB `COMMIT` -> Tiered TTL+DLX Retries & `orders.dlq` -> Idempotent Consumer (`processed_events` + `UNIQUE` constraints + state-machine guards) in one PostgreSQL transaction**, plus the **Transactional Outbox Pattern** to eliminate producer dual-write gaps.

---

**Handbook Navigation:**
- Previous: [Chapter 05 — Flash Sale & Traffic Spike Handling](../05-flash-sale-and-traffic-spike/README.en.md)
- Table of Contents: [High-Throughput Ticketing Handbook Roadmap](../README.en.md)
- Next: [Chapter 07 — Ticket Reservation & Expiration](../07-ticket-reservation-and-expiration/README.en.md)
