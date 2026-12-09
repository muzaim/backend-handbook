# 10. Webhook & Event-Driven Architecture in a Ticketing System

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

During the launch of **5,000 concert tickets** contested by **100,000 concurrent users**, roughly **4,500 buyers** complete checkout through external Payment Gateways (Virtual Accounts, QRIS, and credit cards) within the first 3 minutes. The Payment Gateway fires parallel transaction-status notifications to the **Ticketing Service** webhook endpoint at `POST /api/v1/webhooks/payment`.

In an initial **synchronous webhook handler** design, a single inbound HTTP webhook request executes the entire post-payment pipeline sequentially before replying:

```text
POST /api/v1/webhooks/payment
  1. Verify HMAC signature (1 ms)
  2. Update payments, orders, and reservations in PostgreSQL (15 ms)
  3. Generate QR code & render PDF e-ticket (650 ms)
  4. Upload PDF to S3/GCS Object Storage (400 ms)
  5. Send e-ticket email via SMTP / Email API (1,800 ms)
  6. Update analytics & trigger push notification (900 ms)
  --> Total execution time: ~3,766 ms (3.7 s) — or > 6 s whenever SMTP slows down!
```

Production failures follow immediately:
- **Gateway Timeouts & Retry Storms**: Payment Gateways enforce strict HTTP read timeouts (typically **3–5 seconds**). The moment SMTP slows past 5 seconds, the gateway drops the connection, treats the webhook as failed, and retries the exact same webhook repeatedly. Thousands of overlapping retries flood API pods until CPU and PostgreSQL connection pools collapse.
- **Dual-Write Inconsistency**: When the backend commits `orders.status = 'PAID'` in PostgreSQL and then calls `rabbitmq.Publish("order.paid")` outside the database transaction, a pod crash or network blip between those two operations leaves the **order marked `PAID` in PostgreSQL while the `order.paid` event is never published**—the customer's funds are deducted, yet no e-ticket ever arrives.
- **Out-of-Order & Duplicate Delivery**: Due to network retries, `payment.paid` arrives twice across concurrent connections, or a delayed `payment.pending` webhook arrives **after** `payment.paid` has already been processed and silently overwrites the order back to `PENDING`.

**Solution with Async Webhooks, Event-Driven Architecture, & Transactional Outbox:**
The webhook endpoint is stripped down to a **fast asynchronous receiver (< 20 ms)** that only verifies the HMAC signature and replay timestamp, enqueues the raw event to the RabbitMQ exchange `ticketing.webhooks`, and immediately returns `200 OK`. Domain state updates run inside asynchronous workers armed with **idempotent event deduplication**, a **monotonic state machine**, and the **Transactional Outbox Pattern** (`outbox_events` written inside the exact same PostgreSQL ACID transaction as `payments`/`orders`/`reservations` updates), followed by an **Outbox Relay Worker** publishing `order.paid` to the `ticketing.orders` exchange for independent E-Ticket and Notification consumers.

---

## 2. What Is It and What Is It For?

Building reliable cross-service communication (**Ticketing Service <-> Payment Service <-> Notification/E-Ticket Service**) under flash-sale load relies on nine interconnected architectural pillars:

### A. Webhook Fundamentals (Push vs Polling & Fast 2xx Acknowledgment)
- **Webhooks** implement **HTTP Push (server-to-server callbacks)**: instead of the Ticketing Service repeatedly querying the Payment Gateway (*polling* every 2 seconds for 5,000 pending orders = 2,500 HTTP requests/sec wasting rate limits), the Payment Service pushes an HTTP `POST` immediately upon any status transition.
- **Fast HTTP 2xx Acknowledgment**: The foundational contract of production webhooks is returning `200 OK` (or `202 Accepted`) **as fast as possible (< 20–50 ms)** once authenticity is verified and the payload is durably persisted into a queue or database—never waiting for downstream business side effects to finish.
- For a deeper foundational guide to webhook security (HMAC signing, timestamp replay protection, and delivery guarantees), see [Webhooks](../../../protocols-and-realtime/webhooks/README.en.md).

### B. Synchronous vs Asynchronous Webhook Processing
| Dimension | Synchronous Webhook Processing | Asynchronous Webhook Processing (Production Standard) |
| :--- | :--- | :--- |
| **HTTP Handler Scope** | Verify + DB update + render PDF + send email + push notif | Only verify HMAC + replay window + enqueue to RabbitMQ `ticketing.webhooks` |
| **Response Latency** | 500 ms – 8,000 ms (highly vulnerable to gateway timeouts) | **5 ms – 20 ms** (stable even when downstream services stall) |
| **Failure Isolation** | SMTP/PDF outage triggers HTTP `500` and gateway retry storms | SMTP/PDF outage only buffers messages in consumer queues; payments stay `PAID` |
| **Scalability** | Constrained by HTTP concurrency & gateway timeout caps | Consumers scale independently (*horizontal autoscaling* based on queue depth) |

### C. Event-Driven Architecture (Decoupling Ticketing, Payment, & E-Ticket Services)
**Event-Driven Architecture (EDA)** decouples services through immutable business facts (*domain events*) routed via a message broker such as RabbitMQ:
- **Payment Gateway / Payment Service** delivers payment callbacks into `ticketing.webhooks` (`payment.webhook.received`).
- **Ticketing Service** validates the payment, updates `payments`, `orders`, and `reservations`, and emits domain events such as `order.paid` (or `order.refunded`) to the `ticketing.orders` exchange.
- **E-Ticket / Notification Service** and **Analytics Service** subscribe to `ticketing.orders` independently. Adding a new subscriber (such as a Loyalty Points Service) requires zero code changes in Payment Service or the critical checkout path.
- For broader foundational EDA patterns, see [Event-Driven Architecture](../../../async-and-distributed-systems/event-driven-architecture/README.en.md).

### D. Event Producer and Event Consumer
- **Event Producer**: Emits well-structured, versioned event payloads with mandatory metadata (`event_id` unique UUID, `event_type`, `aggregate_id`, `sequence_version`, `occurred_at`), guarantees zero dropped events via Transactional Outbox, and publishes to exchanges with *persistent delivery mode*.
- **Event Consumer**: Consumes messages using **manual ACK/NACK**, bounds concurrency via `prefetch_count` (QoS), performs idempotent deduplication, executes business logic, and routes unrecoverable *poison pills* to the Dead Letter Exchange (`ticketing.dlx`) once retry limits are exhausted.

### E. Retry & Exponential Backoff (+ Jitter)
Transient network and dependency failures are inevitable on both ends:
1. **Webhook Sender Side (Payment Gateway -> Ticketing API)**: Upon timeout or HTTP `5xx` / `429`, the gateway retries delivery with exponential intervals—e.g., `1s -> 2s -> 4s -> 8s -> 16s -> ...` up to a maximum window (such as 24 hours).
2. **Event Consumer Side (RabbitMQ Workers)**: When a downstream dependency (busy PostgreSQL or rate-limited SMTP) fails transiently, consumers must never perform immediate zero-delay requeues (which create 100% CPU tight retry loops). Instead, consumers apply **Exponential Backoff + Full Jitter**:
   `delay = random(0, min(maxDelay, baseDelay * 2^attempt))`
   Adding **jitter** spreads retry attempts randomly across time so 2,000 failed deliveries do not slam the database on the exact same millisecond (*thundering herd*). Once `maxAttempts` is exhausted, the message is dead-lettered into `ticketing.dlx` (`*.dlq`).

### F. Duplicate Event Handling (Idempotent Consumer)
Both HTTP webhooks and RabbitMQ guarantee **At-Least-Once Delivery**—the exact same event will inevitably be delivered more than once (e.g., a consumer ACK drops before reaching the broker, or a gateway retries because a `200 OK` response was lost in transit).
The standard defense is an **Idempotent Event Table (`processed_events`)**: each consumer inserts `(event_id, consumer_name)` protected by a `PRIMARY KEY` inside the **same PostgreSQL transaction** as the business update. If `INSERT ... ON CONFLICT DO NOTHING` returns `0 rows affected`, the consumer knows the event was already processed and immediately ACKs the message without repeating side effects (never emailing duplicate tickets or double-updating state).

### G. Event Ordering (Monotonic State Machine & Sequence Version)
Across parallel workers and asynchronous retries, **arrival order is never guaranteed to match causal occurrence order**:
- Concrete scenario: `payment.pending` (sequence `1`) stalls in a retry queue while `payment.paid` (sequence `2`) sails through and marks the order `PAID`. Five seconds later, the stale `payment.pending` arrives. Or in an instant refund flow, `payment.refunded` arrives 50 ms before `payment.paid`.
- **Mitigation**:
  1. **Monotonic State Machine**: Enforce strictly forward-only state transitions (`INITIATED -> PENDING -> PAID -> REFUNDED`, or `INITIATED -> PENDING -> FAILED`). Every SQL `UPDATE payments` must guard valid predecessor states (e.g., `WHERE status IN ('INITIATED', 'PENDING')` for `PAID`), making it impossible for a late `PENDING` event to regress a `PAID` record.
  2. **Sequence Version (`event_version`)**: Include a monotonically increasing sequence number from the payment source (`last_event_version < $new_version`). When `payment.refunded` arrives ahead of `payment.paid`, the consumer performs a *short delayed retry* until `PAID` settles, or records the terminal reconciliation state according to payment policy.

### H. Transactional Outbox Pattern (Solving the Dual-Write Problem)
The **Dual-Write Problem** arises whenever a service must mutate two separate systems that do not share a distributed transaction (PostgreSQL and RabbitMQ):
- `DB COMMIT` first, then `RabbitMQ Publish` -> if the pod crashes between them, **the database is updated while the event is permanently lost** (order `PAID`, no e-ticket ever issued).
- `RabbitMQ Publish` first, then `DB COMMIT` -> if the database rolls back, **a ghost event fires** (e-ticket issued for an unpaid order).

The **Transactional Outbox Pattern** eliminates dual writes using PostgreSQL's single ACID transaction boundary:
1. The consumer processes `payment.webhook.received`, updates `payments`, `orders`, and `reservations`, **and** inserts an `order.paid` row into `outbox_events` inside **one `BEGIN ... COMMIT` transaction**.
2. A separate background process—the **Outbox Relay Worker**—polls `PENDING` rows from `outbox_events` (using `SELECT ... FOR UPDATE SKIP LOCKED` for safe multi-replica parallelism), publishes them to RabbitMQ exchange `ticketing.orders` with **Publisher Confirms**, and marks them `status = 'PUBLISHED', published_at = NOW()`.

### I. Eventual Consistency & Introduction to the Saga Pattern
- **Eventual Consistency**: Because e-ticket generation runs asynchronously across Outbox -> RabbitMQ -> E-Ticket Consumer, there is a natural **100–500 ms window** between `payment.paid` commitment and QR/PDF e-ticket availability. Both backend APIs and frontend UI must explicitly model this transitional state (`PAID_ISSUING_TICKET` -> `TICKET_ISSUED`) via short polling or SSE/WebSocket updates.
- **Saga Pattern (Introduction)**: The end-to-end ticketing workflow spans service boundaries (`Reserve Ticket -> Charge Payment -> Issue E-Ticket`), so it cannot live inside a single database transaction. A **Saga** breaks a distributed business transaction into a sequence of local transactions that emit events/commands to trigger the next step; if any step fails, the Saga executes **Compensating Transactions** (such as `Release Stock / Cancel Reservation` or `Trigger Payment Refund`) to restore business consistency.
  - **Choreography Saga**: Services react to domain events autonomously without a central controller (ideal for 2–4 clean steps like core ticketing).
  - **Orchestration Saga**: A centralized *Saga Orchestrator* commands forward steps and compensations (easier to observe and evolve when workflows branch across many services, e.g., concert ticket + flight + hotel + insurance).
  - For a complete deep dive into Saga design and failure recovery, see [Saga Pattern](../../../async-and-distributed-systems/saga-pattern/README.en.md).

---

## 3. Why Is It Needed at High Throughput?

At **100,000 concurrent users competing for 5,000 tickets**:

1. **Absorbing Synchronized Payment Callback Bursts**: When 4,500 buyers complete payment within 2–3 minutes, Payment Gateways push hundreds to thousands of webhooks per second. A fast async receiver (`< 20 ms`) guarantees zero gateway timeouts and prevents self-inflicted retry storms.
2. **Isolating Heavy Downstream Work (PDF/QR/Email) from Payment Recording**: Rendering PDFs and calling external SMTP/SES APIs is CPU-heavy and latency-volatile. Decoupling them via `ticketing.orders` keeps `PAID` confirmation at millisecond latency even if the email provider degrades.
3. **Zero Lost Events on Financial Transitions**: Without Transactional Outbox, even a 0.5% crash/network-blip rate across 5,000 paid orders leaves **25 paying customers without e-tickets**, triggering immediate support escalation and chargebacks. Outbox guarantees deterministic *at-least-once publishing*.
4. **Resilience Against Duplicates & Out-of-Order Delivery Across Multi-Pod Workers**: With 10–20 parallel RabbitMQ worker pods, redeliveries and overlapping messages happen routinely. Combining `processed_events` with a monotonic state machine keeps database state 100% consistent.

---

## 4. How It Works

### A. End-to-End Flow: Async Webhook -> Transactional Outbox -> Relay -> E-Ticket Consumer

```text
+-----------------+    HTTP POST /api/v1/webhooks/payment     +-----------------------------+
| Payment Gateway | ----------------------------------------> | Ticketing Webhook API (Gin) |
| (Midtrans /     |    (X-Signature + X-Timestamp + JSON)     | 1. Verify HMAC-SHA256       |
|  Stripe / Xendit| <---------------------------------------- | 2. Check replay window (5m) |
+-----------------+         HTTP 200 OK (< 20 ms)             | 3. Publish to RabbitMQ      |
                                                              +--------------+--------------+
                                                                             |
                                                                             | routing key:
                                                                             | payment.webhook.received
                                                                             v
                                                              +-----------------------------+
                                                              | Exchange: ticketing.webhooks|
                                                              | Queue: payment.webhook.q    |
                                                              +--------------+--------------+
                                                                             |
                                                                             v
+-------------------------------------------------------------------------------------------+
| Payment Webhook Consumer (Go Worker Pool, Manual ACK)                                     |
|                                                                                           |
|  BEGIN PostgreSQL TX                                                                      |
|    1. INSERT INTO processed_events(event_id, 'payment-webhook-consumer') ON CONFLICT ...  |
|       -> If 0 rows: duplicate! ROLLBACK & ACK message immediately.                        |
|    2. UPDATE payments SET status = 'PAID' WHERE provider_ref = $1                         |
|       AND status IN ('INITIATED', 'PENDING')   <-- Monotonic State Guard!                 |
|    3. UPDATE orders SET status = 'PAID' & UPDATE reservations SET status = 'COMPLETED'    |
|    4. INSERT INTO outbox_events (aggregate_type='order', event_type='order.paid', ...)    |
|  COMMIT PostgreSQL TX  <-- Atomic! Dual-Write Problem Eliminated!                         |
+-------------------------------------------------------------------------------------------+
                                                                             |
                                              Polling (SKIP LOCKED)          v
                                           +------------------------------------------------+
                                           | PostgreSQL Table: outbox_events                |
                                           | [id, aggregate_id, event_type, payload, status]|
                                           +-------------------------+----------------------+
                                                                     |
                                                                     v
                                           +------------------------------------------------+
                                           | Outbox Relay Worker (Publisher Confirms)       |
                                           | 1. SELECT ... WHERE status='PENDING'           |
                                           |    FOR UPDATE SKIP LOCKED LIMIT 50             |
                                           | 2. Publish to Exchange: ticketing.orders       |
                                           |    (routing key: order.paid)                   |
                                           | 3. UPDATE status='PUBLISHED', published_at=NOW |
                                           +-------------------------+----------------------+
                                                                     |
                                                                     v
                                           +------------------------------------------------+
                                           | Exchange: ticketing.orders (Topic)             |
                                           +----------------+-------------------+-----------+
                                                            |                   |
                                          queue: eticket.q  |                   | queue: analytics.q
                                                            v                   v
                                           +-------------------------+   +------------------+
                                           | E-Ticket & Email Worker |   | Analytics Worker |
                                           | - Dedupe processed_evts |   | - Track revenue  |
                                           | - Generate QR & PDF     |   | - Update metrics |
                                           | - Send Email            |   +------------------+
                                           +------------+------------+
                                                        | (Failed > maxRetries)
                                                        v
                                           +-------------------------+
                                           | Exchange: ticketing.dlx |
                                           | Queue: order.paid.dlq   |
                                           +-------------------------+
```

### B. Event Ordering & Monotonic Payment State Machine

```text
                    +-------------------------------------------+
                    |    Event: payment.pending (stale retry)   |
                    |    REJECTED (no-op) because status = PAID |
                    +---------------------+---------------------+
                                          | (blocked by WHERE status IN ('INITIATED','PENDING'))
                                          v
+-----------+       +---------+       +------+       +----------+
| INITIATED | ----> | PENDING | ----> | PAID | ----> | REFUNDED |
+-----------+       +---------+       +------+       +----------+
                         |
                         | (failed / expired)
                         v
                    +--------+
                    | FAILED |  (terminal state; never regresses without reconciliation)
                    +--------+
```

### C. Saga Pattern Introduction: Happy Path vs Compensating Path

```text
[HAPPY PATH - Choreography / Orchestration]
  1. Reserve Ticket       2. Charge Payment        3. Issue E-Ticket
  (Ticket Service)        (Payment Service)        (E-Ticket Service)
  [RESERVED + Stock -1] -> [Payment PAID] -------> [QR/PDF Generated + Email Sent]

[FAILURE & COMPENSATING PATH A: Payment Failed / Expired]
  1. Reserve Ticket       2. Charge Payment (FAIL)
  [RESERVED + Stock -1] -> [Event: payment.failed]
        ^                          |
        |   Compensating Action:   |
        +--------------------------+
        Release Stock (+1) & Set Reservation = CANCELLED/EXPIRED

[FAILURE & COMPENSATING PATH B: Late Payment After Reservation Expired]
  1. Reservation Expired   2. Late Webhook: payment.paid arrives after TTL expiry
  [EXPIRED + Stock +1]     [Payment PAID at Gateway, but seat was already re-allocated!]
                                   |
                                   v
                           Compensating Action:
                           Publish `order.refund_requested` -> Payment Service runs Auto-Refund
```

### D. Eventual Consistency Window on the User Side (100–500 ms)

```text
t = 0 ms     User finishes payment on Payment Gateway & redirects to /orders/{id}
t = 40 ms    Gateway pushes `payment.paid` webhook -> Ticketing API replies 200 OK (12 ms)
t = 95 ms    Payment Webhook Consumer COMMITS: orders.status='PAID', outbox_events='PENDING'
t = 160 ms   User polls GET /api/v1/orders/{id} -> status='PAID', eticket_status='ISSUING'
             (UI renders: "Payment received! Issuing your e-ticket...")
t = 240 ms   Outbox Relay Worker publishes `order.paid` to RabbitMQ `ticketing.orders`
t = 480 ms   E-Ticket Worker generates QR/PDF -> updates ticket record + sends email
t = 650 ms   Next poll (or SSE push) -> eticket_status='ISSUED', QR renders immediately!
```

---

## 5. Core Implementation Logic (Go, PostgreSQL, & RabbitMQ)

All code snippets below follow the handbook's canonical schema (`orders`, `payments`, `reservations`, `outbox_events`) and RabbitMQ exchange topology (`ticketing.webhooks`, `ticketing.orders`, `ticketing.dlx`).

### 1. Canonical PostgreSQL Schema (`outbox_events` & `processed_events`)

```sql
-- Canonical outbox_events table for the Transactional Outbox Pattern
CREATE TABLE outbox_events (
    id             UUID PRIMARY KEY,
    aggregate_type VARCHAR(64)  NOT NULL, -- e.g., 'order', 'payment'
    aggregate_id   UUID         NOT NULL, -- e.g., order_id
    event_type     VARCHAR(100) NOT NULL, -- e.g., 'order.paid', 'order.refund_requested'
    payload        JSONB        NOT NULL,
    status         VARCHAR(20)  NOT NULL DEFAULT 'PENDING'
                   CHECK (status IN ('PENDING', 'PUBLISHED', 'FAILED')),
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    published_at   TIMESTAMPTZ
);

-- Partial index so Outbox Relay Workers only scan the tiny active PENDING slice
CREATE INDEX idx_outbox_events_pending
    ON outbox_events (created_at ASC)
    WHERE status = 'PENDING';

-- Idempotent deduplication table shared across all Event Consumers
CREATE TABLE processed_events (
    event_id      VARCHAR(128) NOT NULL,
    consumer_name VARCHAR(64)  NOT NULL,
    processed_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (event_id, consumer_name)
);
```

**Schema Walkthrough:**
1. `outbox_events` durably stores every outbound domain event inside PostgreSQL before RabbitMQ delivery.
2. The **partial index** `idx_outbox_events_pending WHERE status = 'PENDING'` keeps Outbox Relay polling sub-millisecond even after millions of historical `PUBLISHED` rows accumulate.
3. `processed_events` uses a composite primary key `(event_id, consumer_name)` so the same event (e.g., `order.paid`) is processed exactly once by `eticket-consumer` and independently processed exactly once by `analytics-consumer`.

---

### 2. Async Webhook Receiver (Gin + HMAC-SHA256 + RabbitMQ `ticketing.webhooks`)

```go
package webhook

import (
	"context"
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"io"
	"math"
	"net/http"
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	ExchangeWebhooks      = "ticketing.webhooks"
	RoutingKeyPaymentRecv = "payment.webhook.received"
	MaxReplaySkewSeconds  = 300 // 5-minute replay tolerance window
)

type PaymentWebhookPayload struct {
	EventID         string `json:"event_id"`
	EventType       string `json:"event_type"`       // payment.pending | payment.paid | payment.failed | payment.refunded
	SequenceVersion int64  `json:"sequence_version"` // monotonic version per provider_ref
	ProviderRef     string `json:"provider_ref"`
	OrderID         string `json:"order_id"`
	AmountCents     int64  `json:"amount_cents"`
	OccurredAt      string `json:"occurred_at"`
}

type WebhookHandler struct {
	webhookSecret []byte
	amqpCh        *amqp.Channel
}

func NewWebhookHandler(secret string, ch *amqp.Channel) *WebhookHandler {
	return &WebhookHandler{
		webhookSecret: []byte(secret),
		amqpCh:        ch,
	}
}

// HandlePaymentWebhook verifies authenticity and enqueues to RabbitMQ in < 20 ms
func (h *WebhookHandler) HandlePaymentWebhook(c *gin.Context) {
	// 1. Cap body size (256 KB max) to prevent memory exhaustion attacks
	rawBody, err := io.ReadAll(io.LimitReader(c.Request.Body, 256*1024))
	if err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "failed to read request body"})
		return
	}

	// 2. Enforce anti-replay timestamp window (reject callbacks older than 5 minutes)
	tsHeader := c.GetHeader("X-Webhook-Timestamp")
	tsUnix, err := strconv.ParseInt(tsHeader, 10, 64)
	if err != nil || math.Abs(float64(time.Now().Unix()-tsUnix)) > MaxReplaySkewSeconds {
		c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid or expired webhook timestamp"})
		return
	}

	// 3. Verify HMAC-SHA256 over "<timestamp>.<rawBody>" in constant time
	sigHeader := c.GetHeader("X-Webhook-Signature")
	if !h.verifyHMAC(tsHeader, rawBody, sigHeader) {
		c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid webhook signature"})
		return
	}

	// 4. Perform lightweight structural validation before enqueuing
	var payload PaymentWebhookPayload
	if err := json.Unmarshal(rawBody, &payload); err != nil || payload.EventID == "" || payload.ProviderRef == "" {
		c.JSON(http.StatusBadRequest, gin.H{"error": "malformed webhook payload"})
		return
	}

	// 5. Persistently enqueue to RabbitMQ exchange ticketing.webhooks (strict 1s timeout)
	ctx, cancel := context.WithTimeout(c.Request.Context(), 1*time.Second)
	defer cancel()

	err = h.amqpCh.PublishWithContext(ctx,
		ExchangeWebhooks,
		RoutingKeyPaymentRecv,
		false, // mandatory
		false, // immediate
		amqp.Publishing{
			ContentType:  "application/json",
			DeliveryMode: amqp.Persistent, // survive RabbitMQ broker restarts
			MessageId:    payload.EventID,
			Timestamp:    time.Now().UTC(),
			Body:         rawBody,
		},
	)
	if err != nil {
		// Return 503 so the Payment Gateway schedules an exponential backoff retry
		c.JSON(http.StatusServiceUnavailable, gin.H{"error": "queue temporarily unavailable"})
		return
	}

	// 6. Fast ACK 200 OK (< 20 ms) — DB updates, PDF generation, & email run asynchronously!
	c.JSON(http.StatusOK, gin.H{
		"received": true,
		"event_id": payload.EventID,
	})
}

func (h *WebhookHandler) verifyHMAC(timestamp string, body []byte, providedSig string) bool {
	mac := hmac.New(sha256.New, h.webhookSecret)
	mac.Write([]byte(timestamp))
	mac.Write([]byte("."))
	mac.Write(body)
	expected := hex.EncodeToString(mac.Sum(nil))
	return hmac.Equal([]byte(expected), []byte(providedSig))
}
```

**Code Walkthrough (Async Webhook Receiver):**
1. **Payload Cap & Replay Protection**: `io.LimitReader` caps inbound memory at 256 KB, while `X-Webhook-Timestamp` blocks attackers from replaying captured callbacks hours later.
2. **Constant-Time HMAC Verification**: `hmac.Equal` compares digests without timing side-channel leaks, computing HMAC over `timestamp + "." + rawBody`.
3. **Zero Heavy Work in the HTTP Layer**: The handler **never** opens long PostgreSQL transactions, renders PDFs, or contacts SMTP servers. It strictly publishes with `DeliveryMode: amqp.Persistent` to `ticketing.webhooks`.
4. **Correct Retry Signaling**: If RabbitMQ is transiently unreachable, returning `503 Service Unavailable` signals the Payment Gateway to retry with exponential backoff. Once accepted by the broker, the handler replies `200 OK` in `< 20 ms`.
5. **Production AMQP Concurrency Note**: In `amqp091-go`, a raw `amqp.Channel` is not goroutine-safe for concurrent `Publish` calls; production services wrap publishing in a channel pool (or a dedicated publisher goroutine with Publisher Confirms) so hundreds of Gin request goroutines publish safely.

---

### 3. Idempotent Payment Consumer + Monotonic State Guard + Transactional Outbox Writer

This worker consumes messages from `ticketing.webhooks` (`payment.webhook.received`), enforces deduplication and monotonic state transitions, and atomically updates `payments`/`orders`/`reservations` while inserting `order.paid` into `outbox_events` in **one PostgreSQL ACID transaction**.

```go
package worker

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"time"

	"github.com/google/uuid"
)

const paymentConsumerName = "payment-webhook-consumer"

var (
	ErrOutOfOrderEvent = errors.New("event arrived out of order; state transition rejected")
	ErrLatePayment     = errors.New("reservation already expired; compensation refund required")
)

type PaymentWebhookEvent struct {
	EventID         string `json:"event_id"`
	EventType       string `json:"event_type"`
	SequenceVersion int64  `json:"sequence_version"`
	ProviderRef     string `json:"provider_ref"`
	OrderID         string `json:"order_id"`
	AmountCents     int64  `json:"amount_cents"`
}

type PaymentWebhookProcessor struct {
	db *sql.DB
}

func NewPaymentWebhookProcessor(db *sql.DB) *PaymentWebhookProcessor {
	return &PaymentWebhookProcessor{db: db}
}

// ProcessWebhookEvent runs deduplication, monotonic state checks, and Transactional Outbox in 1 TX
func (p *PaymentWebhookProcessor) ProcessWebhookEvent(ctx context.Context, evt PaymentWebhookEvent) error {
	tx, err := p.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Idempotent Deduplication (At-Least-Once -> Effectively-Once)
	res, err := tx.ExecContext(ctx, `
		INSERT INTO processed_events (event_id, consumer_name)
		VALUES ($1, $2)
		ON CONFLICT (event_id, consumer_name) DO NOTHING
	`, evt.EventID, paymentConsumerName)
	if err != nil {
		return fmt.Errorf("insert processed_events: %w", err)
	}
	affected, err := res.RowsAffected()
	if err != nil {
		return fmt.Errorf("rows affected processed_events: %w", err)
	}
	if affected == 0 {
		// Duplicate event already processed cleanly -> safe no-op!
		return nil
	}

	// 2. Dispatch by event type using a Monotonic State Machine Guard
	switch evt.EventType {
	case "payment.paid":
		if err := p.handlePaymentPaidTx(ctx, tx, evt); err != nil {
			return err
		}
	case "payment.failed":
		if err := p.handlePaymentFailedTx(ctx, tx, evt); err != nil {
			return err
		}
	case "payment.refunded":
		if err := p.handlePaymentRefundedTx(ctx, tx, evt); err != nil {
			return err
		}
	default:
		// Informational event (e.g., payment.pending) must never regress PAID/FAILED/REFUNDED
		_, err := tx.ExecContext(ctx, `
			UPDATE payments
			SET status = 'PENDING', updated_at = NOW()
			WHERE provider_ref = $1
			  AND status = 'INITIATED'
		`, evt.ProviderRef)
		if err != nil {
			return fmt.Errorf("update payment pending: %w", err)
		}
	}

	// 3. Atomic Commit: business tables + processed_events + outbox_events commit together!
	if err := tx.Commit(); err != nil {
		return fmt.Errorf("commit webhook tx: %w", err)
	}
	return nil
}

func (p *PaymentWebhookProcessor) handlePaymentPaidTx(ctx context.Context, tx *sql.Tx, evt PaymentWebhookEvent) error {
	// Monotonic guard: only INITIATED/PENDING -> PAID transitions are permitted
	var orderID string
	err := tx.QueryRowContext(ctx, `
		UPDATE payments
		SET status = 'PAID', updated_at = NOW()
		WHERE provider_ref = $1
		  AND amount_cents = $2
		  AND status IN ('INITIATED', 'PENDING')
		RETURNING order_id
	`, evt.ProviderRef, evt.AmountCents).Scan(&orderID)
	if errors.Is(err, sql.ErrNoRows) {
		// Already PAID/REFUNDED or stale/out-of-order event -> safe no-op
		return nil
	}
	if err != nil {
		return fmt.Errorf("update payment paid: %w", err)
	}

	// Lock the order row and retrieve its reservation_id
	var reservationID, userID string
	err = tx.QueryRowContext(ctx, `
		SELECT reservation_id, user_id
		FROM orders
		WHERE id = $1
		FOR UPDATE
	`, orderID).Scan(&reservationID, &userID)
	if err != nil {
		return fmt.Errorf("lock order: %w", err)
	}

	// Verify reservation is still ACTIVE (detect Late Payment -> Saga Compensation)
	res, err := tx.ExecContext(ctx, `
		UPDATE reservations
		SET status = 'COMPLETED'
		WHERE id = $1
		  AND status = 'ACTIVE'
	`, reservationID)
	if err != nil {
		return fmt.Errorf("complete reservation: %w", err)
	}
	resAffected, _ := res.RowsAffected()

	var outboxEventType string
	var orderStatus string
	if resAffected == 1 {
		orderStatus = "PAID"
		outboxEventType = "order.paid"
	} else {
		// Reservation expired before payment webhook arrived -> trigger Saga Auto-Refund!
		orderStatus = "REFUND_PENDING"
		outboxEventType = "order.refund_requested"
	}

	if _, err := tx.ExecContext(ctx, `
		UPDATE orders
		SET status = $1, updated_at = NOW()
		WHERE id = $2
	`, orderStatus, orderID); err != nil {
		return fmt.Errorf("update order status: %w", err)
	}

	// 4. Write to Transactional Outbox inside the exact same PostgreSQL transaction!
	outboxPayload, err := json.Marshal(map[string]any{
		"event_id":       uuid.NewString(),
		"order_id":       orderID,
		"reservation_id": reservationID,
		"user_id":        userID,
		"provider_ref":   evt.ProviderRef,
		"amount_cents":   evt.AmountCents,
		"occurred_at":    time.Now().UTC().Format(time.RFC3339Nano),
	})
	if err != nil {
		return fmt.Errorf("marshal outbox payload: %w", err)
	}

	_, err = tx.ExecContext(ctx, `
		INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload, status)
		VALUES ($1, 'order', $2, $3, $4, 'PENDING')
	`, uuid.New(), orderID, outboxEventType, outboxPayload)
	if err != nil {
		return fmt.Errorf("insert outbox_events: %w", err)
	}
	return nil
}

func (p *PaymentWebhookProcessor) handlePaymentFailedTx(ctx context.Context, tx *sql.Tx, evt PaymentWebhookEvent) error {
	var orderID string
	err := tx.QueryRowContext(ctx, `
		UPDATE payments
		SET status = 'FAILED', updated_at = NOW()
		WHERE provider_ref = $1
		  AND status IN ('INITIATED', 'PENDING')
		RETURNING order_id
	`, evt.ProviderRef).Scan(&orderID)
	if errors.Is(err, sql.ErrNoRows) {
		return nil
	}
	if err != nil {
		return fmt.Errorf("update payment failed: %w", err)
	}

	_, err = tx.ExecContext(ctx, `
		UPDATE orders SET status = 'FAILED', updated_at = NOW() WHERE id = $1 AND status != 'PAID'
	`, orderID)
	return err
}

func (p *PaymentWebhookProcessor) handlePaymentRefundedTx(ctx context.Context, tx *sql.Tx, evt PaymentWebhookEvent) error {
	// If payment.refunded arrives ahead of payment.paid (out-of-order),
	// return ErrOutOfOrderEvent so the consumer performs a short delayed retry.
	var currentStatus string
	err := tx.QueryRowContext(ctx, `
		SELECT status FROM payments WHERE provider_ref = $1 FOR UPDATE
	`, evt.ProviderRef).Scan(&currentStatus)
	if err != nil {
		return fmt.Errorf("select payment for refund: %w", err)
	}
	if currentStatus == "INITIATED" || currentStatus == "PENDING" {
		return ErrOutOfOrderEvent
	}
	if currentStatus == "REFUNDED" {
		return nil
	}

	var orderID string
	err = tx.QueryRowContext(ctx, `
		UPDATE payments
		SET status = 'REFUNDED', updated_at = NOW()
		WHERE provider_ref = $1 AND status = 'PAID'
		RETURNING order_id
	`, evt.ProviderRef).Scan(&orderID)
	if err != nil {
		return fmt.Errorf("update payment refunded: %w", err)
	}

	_, err = tx.ExecContext(ctx, `
		UPDATE orders SET status = 'REFUNDED', updated_at = NOW() WHERE id = $1
	`, orderID)
	if err != nil {
		return fmt.Errorf("update order refunded: %w", err)
	}

	payload, _ := json.Marshal(map[string]any{
		"event_id":     uuid.NewString(),
		"order_id":     orderID,
		"provider_ref": evt.ProviderRef,
		"occurred_at":  time.Now().UTC().Format(time.RFC3339Nano),
	})
	_, err = tx.ExecContext(ctx, `
		INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload, status)
		VALUES ($1, 'order', $2, 'order.refunded', $3, 'PENDING')
	`, uuid.New(), orderID, payload)
	return err
}
```

**Code Walkthrough (Payment Consumer & Outbox Writer):**
1. **Atomic Deduplication (`processed_events`)**: `INSERT ... ON CONFLICT DO NOTHING` runs at the start of the business transaction. If a transient error forces a rollback, the `processed_events` row rolls back too so subsequent retries still process the event cleanly.
2. **Monotonic State Machine Guard**: Clauses like `WHERE provider_ref = $1 AND status IN ('INITIATED', 'PENDING')` for `PAID` and `WHERE status = 'INITIATED'` for `PENDING` guarantee stale retries can never regress a forward state.
3. **Out-of-Order Refund Protection**: If `payment.refunded` arrives while `payments.status` is still `PENDING` (because `payment.paid` is still in flight), `handlePaymentRefundedTx` returns `ErrOutOfOrderEvent` (rolling back `processed_events`), prompting the consumer to perform a brief 1–2s delayed retry once `PAID` has committed.
4. **Saga Compensation for Late Payments**: If `reservations` is already `EXPIRED` when `payment.paid` lands, the worker refuses to issue a duplicate ticket (preventing overselling), marks the order `REFUND_PENDING`, and writes a compensating `order.refund_requested` event to `outbox_events`.
5. **Zero Dual Writes**: Updating `payments`, `orders`, `reservations`, and inserting into `outbox_events` all commit in one atomic `tx.Commit()`. A `PAID` order without an accompanying outbox event is structurally impossible.

---

### 4. Outbox Relay Worker (PostgreSQL `SKIP LOCKED` -> RabbitMQ `ticketing.orders` + Publisher Confirms)

```go
package relay

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	ExchangeOrders = "ticketing.orders"
	BatchSize      = 50
)

type OutboxRow struct {
	ID            string
	AggregateType string
	AggregateID   string
	EventType     string
	Payload       []byte
}

type OutboxRelay struct {
	db       *sql.DB
	amqpCh   *amqp.Channel
	confirms <-chan amqp.Confirmation
}

func NewOutboxRelay(db *sql.DB, ch *amqp.Channel) (*OutboxRelay, error) {
	// Enable RabbitMQ Publisher Confirms so we know the broker durably persisted each message
	if err := ch.Confirm(false); err != nil {
		return nil, fmt.Errorf("enable publisher confirms: %w", err)
	}
	confirms := ch.NotifyPublish(make(chan amqp.Confirmation, BatchSize))
	return &OutboxRelay{
		db:       db,
		amqpCh:   ch,
		confirms: confirms,
	}, nil
}

// RunPollingLoop runs continuously in background pods to relay outbox_events to RabbitMQ
func (r *OutboxRelay) RunPollingLoop(ctx context.Context, interval time.Duration) error {
	ticker := time.NewTicker(interval) // e.g., 100 ms
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-ticker.C:
			processed, err := r.relayBatch(ctx)
			if err != nil {
				log.Printf("[outbox-relay] batch error: %v", err)
				continue
			}
			// Drain immediately without waiting for the next tick whenever a full batch is processed
			for processed == BatchSize && ctx.Err() == nil {
				processed, err = r.relayBatch(ctx)
				if err != nil {
					log.Printf("[outbox-relay] drain error: %v", err)
					break
				}
			}
		}
	}
}

func (r *OutboxRelay) relayBatch(ctx context.Context) (int, error) {
	tx, err := r.db.BeginTx(ctx, nil)
	if err != nil {
		return 0, fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// FOR UPDATE SKIP LOCKED allows multiple Outbox Relay replicas to run concurrently without contention
	rows, err := tx.QueryContext(ctx, `
		SELECT id, aggregate_type, aggregate_id, event_type, payload
		FROM outbox_events
		WHERE status = 'PENDING'
		ORDER BY created_at ASC
		FOR UPDATE SKIP LOCKED
		LIMIT $1
	`, BatchSize)
	if err != nil {
		return 0, fmt.Errorf("select pending outbox: %w", err)
	}

	var batch []OutboxRow
	for rows.Next() {
		var row OutboxRow
		if err := rows.Scan(&row.ID, &row.AggregateType, &row.AggregateID, &row.EventType, &row.Payload); err != nil {
			rows.Close()
			return 0, fmt.Errorf("scan outbox: %w", err)
		}
		batch = append(batch, row)
	}
	rows.Close()

	if len(batch) == 0 {
		return 0, nil
	}

	// Publish each event to exchange ticketing.orders with routing key = event_type (e.g., "order.paid")
	publishedIDs := make([]string, 0, len(batch))
publishLoop:
	for _, ev := range batch {
		pubCtx, cancel := context.WithTimeout(ctx, 2*time.Second)
		err := r.amqpCh.PublishWithContext(pubCtx,
			ExchangeOrders,
			ev.EventType, // routing key: "order.paid" | "order.refund_requested" | "order.refunded"
			false,
			false,
			amqp.Publishing{
				ContentType:  "application/json",
				DeliveryMode: amqp.Persistent,
				MessageId:    ev.ID,
				Timestamp:    time.Now().UTC(),
				Body:         ev.Payload,
			},
		)
		cancel()
		if err != nil {
			log.Printf("[outbox-relay] publish failed for %s: %v", ev.ID, err)
			break publishLoop
		}

		// Wait for Broker Publisher Confirm before marking the row PUBLISHED
		select {
		case conf := <-r.confirms:
			if !conf.Ack {
				log.Printf("[outbox-relay] broker NACK for %s", ev.ID)
				continue
			}
			publishedIDs = append(publishedIDs, ev.ID)
		case <-time.After(2 * time.Second):
			log.Printf("[outbox-relay] confirm timeout for %s", ev.ID)
			break publishLoop
		}
	}

	// Mark strictly broker-confirmed rows as PUBLISHED
	for _, id := range publishedIDs {
		if _, err := tx.ExecContext(ctx, `
			UPDATE outbox_events
			SET status = 'PUBLISHED', published_at = NOW()
			WHERE id = $1
		`, id); err != nil {
			return 0, fmt.Errorf("mark published %s: %w", id, err)
		}
	}

	if err := tx.Commit(); err != nil {
		return 0, fmt.Errorf("commit outbox batch: %w", err)
	}
	return len(publishedIDs), nil
}
```

**Code Walkthrough (Outbox Relay Worker):**
1. **`FOR UPDATE SKIP LOCKED`**: Allows running 2–4 Outbox Relay replicas simultaneously without blocking one another or publishing overlapping rows.
2. **RabbitMQ Publisher Confirms**: The relay never marks a row `PUBLISHED` until RabbitMQ explicitly confirms receipt (`conf.Ack == true`). If RabbitMQ crashes mid-batch, unconfirmed rows remain `PENDING` and are picked up automatically on the next cycle.
3. **At-Least-Once Delivery Guarantee**: If the relay pod crashes right after receiving `conf.Ack == true` but before `tx.Commit()`, the row remains `PENDING` and gets republished upon restart—completely safe because downstream consumers deduplicate via `processed_events`.
4. **Adaptive Drain Loop**: Under flash-sale bursts, `for processed == BatchSize` drains back-to-back batches immediately without sleeping 100 ms between them, keeping eventual consistency lag low (~100–300 ms).

---

### 5. Idempotent E-Ticket Consumer with Exponential Backoff + Jitter & DLQ (`ticketing.dlx`)

```go
package consumer

import (
	"context"
	"database/sql"
	"encoding/json"
	"fmt"
	"math"
	"math/rand/v2"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	eticketConsumerName = "eticket-issuer-consumer"
	maxRetryAttempts    = 5
	baseBackoff         = 500 * time.Millisecond
	maxBackoff          = 30 * time.Second
)

type OrderPaidEvent struct {
	EventID       string `json:"event_id"`
	OrderID       string `json:"order_id"`
	ReservationID string `json:"reservation_id"`
	UserID        string `json:"user_id"`
	AmountCents   int64  `json:"amount_cents"`
}

type ETicketService interface {
	GenerateAndSendTicket(ctx context.Context, orderID, userID string) error
}

type ETicketConsumer struct {
	db      *sql.DB
	tickets ETicketService
}

// ComputeBackoffWithFullJitter prevents thundering herds when many messages fail simultaneously
func ComputeBackoffWithFullJitter(attempt int) time.Duration {
	exp := float64(baseBackoff) * math.Pow(2, float64(attempt-1))
	capped := math.Min(exp, float64(maxBackoff))
	// Full Jitter: uniform random duration in [0, capped]
	return time.Duration(rand.Int64N(int64(capped) + 1))
}

// HandleDelivery processes order.paid with manual ACK, deduplication, and jittered backoff retry
func (c *ETicketConsumer) HandleDelivery(ctx context.Context, msg amqp.Delivery) {
	var evt OrderPaidEvent
	if err := json.Unmarshal(msg.Body, &evt); err != nil || evt.EventID == "" {
		// Poison pill (malformed JSON): NACK without requeue -> routes directly to ticketing.dlx (order.paid.dlq)
		_ = msg.Nack(false, false)
		return
	}

	// 1. Fast check if event_id has already been processed by this consumer
	var exists bool
	if err := c.db.QueryRowContext(ctx, `
		SELECT EXISTS(
			SELECT 1 FROM processed_events
			WHERE event_id = $1 AND consumer_name = $2
		)
	`, evt.EventID, eticketConsumerName).Scan(&exists); err != nil {
		// Transient DB error -> requeue
		_ = msg.Nack(false, true)
		return
	}
	if exists {
		_ = msg.Ack(false) // Idempotent skip!
		return
	}

	// 2. Execute heavy downstream work (QR/PDF generation + S3 upload + email) with jittered retry
	var lastErr error
	for attempt := 1; attempt <= maxRetryAttempts; attempt++ {
		if err := c.tickets.GenerateAndSendTicket(ctx, evt.OrderID, evt.UserID); err == nil {
			lastErr = nil
			break
		} else {
			lastErr = err
			if attempt == maxRetryAttempts {
				break
			}
			delay := ComputeBackoffWithFullJitter(attempt)
			select {
			case <-ctx.Done():
				_ = msg.Nack(false, true)
				return
			case <-time.After(delay):
			}
		}
	}

	if lastErr != nil {
		// Retries exhausted -> NACK(requeue=false) routes to ticketing.dlx -> order.paid.dlq
		_ = msg.Nack(false, false)
		return
	}

	// 3. Record processed_events and send Manual ACK to RabbitMQ
	_, err := c.db.ExecContext(ctx, `
		INSERT INTO processed_events (event_id, consumer_name)
		VALUES ($1, $2)
		ON CONFLICT (event_id, consumer_name) DO NOTHING
	`, evt.EventID, eticketConsumerName)
	if err != nil {
		_ = msg.Nack(false, true)
		return
	}

	if err := msg.Ack(false); err != nil {
		fmt.Printf("[eticket-consumer] ack error for order %s: %v\n", evt.OrderID, err)
	}
}
```

**Code Walkthrough (E-Ticket Consumer):**
1. **Poison Pill Isolation**: Malformed JSON is immediately rejected via `Nack(false, false)`, allowing the queue's `x-dead-letter-exchange: ticketing.dlx` configuration to park it in `order.paid.dlq` without blocking valid orders.
2. **Full Jitter Exponential Backoff**: `ComputeBackoffWithFullJitter` spreads retries across `[0, min(30s, 500ms * 2^(attempt-1))]` so recovering SMTP or Object Storage endpoints are not crushed by synchronized retry waves.
3. **Idempotent Record & Manual ACK**: `msg.Ack(false)` executes only after e-ticket issuance succeeds and `processed_events` is persisted. (For production workloads requiring long retry delays > 30 seconds, offload retries into **RabbitMQ delayed retry queues** using TTL + DLX so worker `prefetch_count` slots are not tied up sleeping.)

---

## 6. Trade-offs (Pros & Cons)

### Integration Pattern Comparison (Ticketing <-> Payment <-> E-Ticket)

| Dimension | Synchronous Webhook (Direct HTTP) | Async Webhook + Direct Publish | Async Webhook + Transactional Outbox (Recommended) |
| :--- | :--- | :--- | :--- |
| **Webhook Response Latency** | Very high (1–8 s; prone to timeouts) | Very low (< 20 ms) | Very low (< 20 ms) |
| **Dual-Write / Lost Event Risk** | Low (but fragile to partial failure) | **High** (DB commits, broker fails) | **Zero** (atomic inside 1 DB transaction) |
| **Infrastructure Complexity** | Lowest | Medium (requires RabbitMQ) | Higher (RabbitMQ + `outbox_events` + Relay Worker) |
| **Data Consistency** | Strong (in 1 request, but brittle) | Eventual (can drift permanently) | **Guaranteed Eventual Consistency** (100–500 ms) |
| **Flash-Sale Resilience** | Poor (collapses when SMTP slows) | Good | **Excellent** |

### Saga Pattern Comparison: Choreography vs Orchestration

| Dimension | Choreography Saga (Event-Driven) | Orchestration Saga (Central Coordinator) |
| :--- | :--- | :--- |
| **Coordination** | Decentralized via domain events (`order.paid`, `payment.failed`) | Centralized inside a *Saga Orchestrator* state machine |
| **Coupling** | Very loose coupling | Orchestrator knows all participating services |
| **Pros** | Simple for 2–4 linear steps; no central coordinator bottleneck | Complex branching compensations are easy to audit, trace, and debug |
| **Cons** | Evolves into *event spaghetti* beyond ~5 branching steps | Additional orchestrator component requiring high availability |

### Pros
- **Zero Gateway Timeouts & Retry Storms**: Returning `200 OK` under `20 ms` keeps Payment Gateway delivery healthy throughout peak flash-sale volume.
- **Zero Lost Financial Events**: Transactional Outbox guarantees every paid order reliably triggers e-ticket issuance (or compensating refund on late payments).
- **Independent Service Scaling**: E-ticket PDF/email workers can autoscale to 40 pods during ticket drops and scale back down to 2 pods afterward without touching payment endpoints.

### Cons
- **Eventual Consistency UX Requirements**: The frontend cannot assume a PDF e-ticket exists 1 ms after payment redirect; UI flows must explicitly present transitional states (`ISSUING` -> `ISSUED`).
- **Growth of `outbox_events` & `processed_events`**: High-throughput events grow both tables quickly, requiring automated retention policies or partitioning (e.g., pruning/archiving `PUBLISHED` rows older than 7–14 days).
- **Higher Observability Bar**: A single purchase now spans HTTP API -> RabbitMQ -> Payment Worker -> Outbox Relay -> RabbitMQ -> E-Ticket Worker, making distributed tracing (`trace_id` propagation via AMQP headers) essential (covered in Chapter 12).

---

## 7. When to Use vs When to Avoid

### When to Use
- **Use an Async Webhook Receiver (`ticketing.webhooks`)** for every Payment Gateway, logistics, or third-party integration with strict HTTP timeouts or downstream processing exceeding 100 ms.
- **Use the Transactional Outbox Pattern** whenever a PostgreSQL state change **must** publish an event to RabbitMQ/Kafka with zero loss tolerance (`PAID` orders, refunds, ticket issuance).
- **Use Idempotent Consumers (`processed_events`) + Monotonic State Guards** on every consumer receiving messages from webhooks or *at-least-once* brokers.
- **Use Choreography Saga** for standard 3-step ticketing flows (`Reserve -> Pay -> Issue Ticket`), and adopt **Orchestration Saga** when expanding into multi-vendor travel/hospitality bundles (concert ticket + flight + hotel + insurance).

### When to Avoid
- **Avoid Event-Driven / Outbox overhead for simple synchronous CRUD within one service** (such as updating a user's display name or checking live seat availability before checkout—those require immediate synchronous answers).
- **Avoid using Payment Gateway polling as your primary confirmation channel**: Treat webhooks as the primary push path, and reserve polling strictly as a periodic reconciliation fallback (e.g., every 5 minutes for orders stuck `PENDING` > 10 minutes, as covered in Chapter 08).
- **Avoid holding open transactions on `outbox_events` while waiting on a downed broker**: If RabbitMQ goes down for 10 minutes, let `outbox_events` safely buffer in PostgreSQL and apply circuit breaking / backoff inside the Outbox Relay Worker instead of holding long database transactions.

---

## 8. Key Observability Metrics (Monitoring Dashboard)

Monitor these Prometheus/Grafana signals closely during ticket drops:

1. **`webhook_ack_duration_seconds` (Histogram — p50, p95, p99)**: HTTP handler latency for `POST /api/v1/webhooks/payment`. Target p99 **< 25 ms**; spikes above 200 ms point to RabbitMQ saturation or AMQP channel pool contention.
2. **`webhook_signature_invalid_total` (Counter)**: Rejected webhook calls (`401`). Sudden spikes indicate unsynchronized secret rotation or spoofing/replay attempts.
3. **`outbox_events_pending_count` (Gauge) & `outbox_oldest_pending_age_seconds` (Gauge)**: Backlog size and oldest un-relayed row age in `outbox_events`. Age > 5 seconds warns that the Outbox Relay Worker is lagging or unable to publish to RabbitMQ.
4. **`event_consumer_duplicate_skipped_total` (Counter, label `consumer_name`)**: Count of duplicate events cleanly skipped via `processed_events`. Confirms idempotency is active; sharp surges highlight consumer ACK timeouts or gateway retry storms.
5. **`event_ordering_rejected_total` (Counter, label `event_type`)**: Events ignored by monotonic state guards or delayed due to out-of-order arrival (e.g., `payment.refunded` before `payment.paid`).
6. **`rabbitmq_dlq_messages_total` (Gauge, label `queue`)**: Message count in `payment.webhook.dlq` and `order.paid.dlq`. Any value **> 0** must page on-call engineers because a payment or e-ticket failed after exhausting all retries.
7. **`eticket_issuance_e2e_lag_seconds` (Histogram)**: End-to-end delay from `payments.updated_at` (`PAID`) to e-ticket `ISSUED`. Tracks your eventual consistency SLA (target p95 **< 1 second**).

---

## 9. Real-World Case Studies

### A. Payment Gateway Retry Storm Caused by Synchronous PDF Generation in the Webhook
- **Failure Scenario**: During a 5,000-ticket stadium drop, `POST /api/v1/webhooks/payment` updated PostgreSQL, rendered PDF e-tickets using headless Chromium, and dispatched SMTP emails inline before returning `200 OK`. When 3,000 payments arrived within 2 minutes, PDF rendering pegged CPU at 100% and response times surged to **7.5 seconds**.
- **Root Cause**: The Payment Gateway enforced a 5-second timeout, marked every timed-out callback as failed, and triggered aggressive concurrent retries across thousands of transactions. CPU saturation snowballed, delaying hundreds of paid order confirmations by up to 40 minutes.
- **Fix**: Refactored the webhook endpoint into a fast receiver (`< 15 ms`) that only verified HMAC signatures and enqueued to `ticketing.webhooks`, offloading PDF generation and email delivery to isolated workers behind `ticketing.orders`. Webhook timeout rates dropped to **0%**.

### B. 34 Paying Customers Never Received E-Tickets (Dual-Write Bug)
- **Failure Scenario**: After migrating webhooks to RabbitMQ, the payment consumer ran `tx.Commit()` on `orders` (`PAID`), then called `amqpCh.Publish("ticketing.orders", "order.paid")` on the next line. Mid-sale, a Kubernetes rolling restart coincided with a brief RabbitMQ broker hiccup.
- **Root Cause**: Classic **Dual-Write Problem**. Thirty-four transactions committed `PAID` in PostgreSQL, yet the subsequent `Publish` call failed or the pod terminated before messages reached RabbitMQ, leaving no durable record to retry.
- **Fix**: Adopted the **Transactional Outbox Pattern** using `outbox_events` inside the same PostgreSQL transaction plus an Outbox Relay Worker with Publisher Confirms. Lost paid events fell from 34 to **0**.

### C. Paid Orders Regressed Back to `PENDING` from Out-of-Order Webhooks
- **Failure Scenario**: The Payment Gateway emitted two webhooks: `payment.pending` (upon Virtual Account creation) and `payment.paid` (8 seconds later when the user paid). The initial `payment.pending` delivery hit a transient network error and was retried by the gateway 30 seconds later.
- **Root Cause**: Legacy consumer code ran an unguarded `UPDATE payments SET status = $1 WHERE provider_ref = $2`. When the retried `payment.pending` arrived after `payment.paid`, it blindly overwrote the database row back to `PENDING`, making paid tickets vanish from buyers' dashboards.
- **Fix**: Enforced a **Monotonic State Machine Guard** (`WHERE status IN ('INITIATED', 'PENDING')` for `PAID`, and `WHERE status = 'INITIATED'` for `PENDING`) paired with `processed_events` deduplication. Late events can no longer regress forward payment states.

---

## 10. Production Gotchas

1. **Unmarshaling and Re-Marshaling JSON Before HMAC Verification**:
   Re-serializing JSON alters key ordering or whitespace, changing the HMAC digest and causing every legitimate webhook to fail with `401`.  
   *Mitigation*: Always read and compute HMAC signatures directly against the exact **raw request bytes**.
2. **Writing `processed_events` Outside the Business Transaction**:
   Inserting into `processed_events` in an earlier standalone transaction means a failure in the subsequent `orders` update permanently drops the event on retry. Conversely, writing it after sending an email without external idempotency allows duplicate emails on crash.  
   *Mitigation*: For database mutations, always combine `INSERT INTO processed_events`, `UPDATE orders/payments`, and `INSERT INTO outbox_events` inside **one PostgreSQL transaction**. For external email APIs, also pass an explicit provider idempotency key where supported.
3. **Running Multi-Replica Outbox Relay Workers Without `SKIP LOCKED`**:
   Two relay pods running plain `SELECT ... WHERE status = 'PENDING' LIMIT 50` read the exact same 50 rows and publish every event twice under normal operation.  
   *Mitigation*: Always query with `SELECT ... FOR UPDATE SKIP LOCKED` (or consider log-based CDC such as Debezium once event rates reach tens of thousands per second).
4. **Forgetting to Prune `outbox_events` and `processed_events`**:
   Leaving both tables unpruned for years bloats storage to hundreds of gigabytes, slowing index lookups and straining PostgreSQL `autovacuum`.  
   *Mitigation*: Apply weekly/monthly time-based partitioning or run a scheduled retention job that archives/deletes `PUBLISHED` outbox rows older than 14 days.
5. **Infinite Requeue (`msg.Nack(false, true)`) on Poison Pills**:
   Requeuing corrupt JSON payloads back to the head of the queue with no retry cap creates an infinite hot loop that maxes out worker CPU and fills disk logs.  
   *Mitigation*: Separate permanent failures (malformed payloads -> immediate `Nack(false, false)` to `ticketing.dlx`) from transient failures (DB/SMTP hiccups -> capped exponential backoff with jitter, then DLQ after `maxRetryAttempts`).
6. **Never Testing Saga Compensation Paths (`Late Payment`)**:
   Teams often test only the happy path (`Reserve -> Pay -> Issue Ticket`) and miss the edge case where `payment.paid` arrives 5 seconds after a reservation became `EXPIRED`.  
   *Mitigation*: Add explicit integration tests for late payments verifying zero overselling and confirming `order.refund_requested` is written cleanly to `outbox_events`.

---

## 11. Key Takeaways

1. **Keep Webhook Receivers Fast & Asynchronous (< 20 ms)**: `POST /api/v1/webhooks/payment` should strictly verify HMAC signatures + replay timestamps, enqueue to RabbitMQ `ticketing.webhooks`, and reply `200 OK`; offload PDF, QR, and SMTP work completely to downstream consumers.
2. **Eliminate Dual Writes with the Transactional Outbox Pattern**: Persist `payments`/`orders`/`reservations` mutations alongside `outbox_events` in one PostgreSQL ACID transaction, then let an Outbox Relay Worker (`FOR UPDATE SKIP LOCKED` + Publisher Confirms) publish to `ticketing.orders`.
3. **Design Every Consumer for Duplicates and Out-of-Order Events**: Combine `processed_events` (`ON CONFLICT DO NOTHING`) for effectively-once processing with a **Monotonic State Machine** so stale or reordered callbacks never corrupt payment state.
4. **Embrace Eventual Consistency & Saga Compensations**: Surface the 100–500 ms async e-ticket issuance window gracefully in UI/API states, and implement explicit compensating actions (stock release or automated refund) whenever a distributed step fails.
5. **Interview Takeaway**: *"In high-throughput Ticketing-to-Payment integration, never run business processing or e-ticket generation synchronously inside a webhook handler—verify the HMAC signature, enqueue to RabbitMQ, and return `200 OK` in under 20 ms to avoid gateway retry storms. On the consumer side, pair a `processed_events` table for idempotency, a monotonic state machine for out-of-order events, and the Transactional Outbox Pattern (`outbox_events` + `SKIP LOCKED` Relay Worker + Publisher Confirms) so database updates and `order.paid` event publishing stay strictly atomic without the dual-write problem."*

---

**Chapter Navigation:**
- Previous Chapter: [09. Seat Selection & Seat Locking](../09-seat-selection-and-locking/README.en.md)
- Next Chapter: [11. Database Optimization](../11-database-optimization/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
