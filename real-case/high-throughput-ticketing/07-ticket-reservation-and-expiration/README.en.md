# 07. Ticket Reservation & Expiration (10-Minute TTL)

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

During the launch of a **5,000-ticket concert sale** contested by **100,000 concurrent users**, every ticket shows up as sold out on the storefront within the first 45 seconds. Fifteen minutes later, however, operations spots a severe anomaly on the revenue dashboard: out of 5,000 tickets locked at checkout, only **3,400 were actually paid**, while the remaining **1,600 tickets** belonged to shoppers who closed their browser, ran out of e-wallet balance, failed 3DS/OTP verification, or simply abandoned their cart.

Without a disciplined **Ticket Reservation & Expiration** mechanism, two production failures hit simultaneously:

1. **Ghost Sold-Out (Permanently Locked Inventory)**: Those 1,600 tickets remain stuck in `RESERVED` state with `ticket_tiers.available_stock = 0`, blocking thousands of legitimate buyers in the waiting room even though 32% of the venue is still unsold.
2. **Payment vs Expiration Race Condition**: Once engineers add a basic background job to release tickets after **10 minutes**, a new incident strikes at 10:10:00. A buyer completes payment at the Payment Gateway at **09:59.950**, while the payment confirmation webhook arrives at the backend at **10:00.005**. At **10:00.000**, the Expiration Worker marks the reservation `EXPIRED` and restores the stock to `ticket_tiers`. Two seconds later, another buyer reserves that exact seat, while the webhook handler still marks the first order `PAID`. The outcome: **two buyers validly pay for the same single seat (double booking)**, or **a customer is charged while their ticket disappears without an automated refund**.

**Solution with Temporary Ticket Reservation & Atomic Expiration:**
Enforce a strict ticket lifecycle state machine (`AVAILABLE -> RESERVED -> PAID`, with recovery path `RESERVED -> AVAILABLE`), hold temporary reservations for **10 minutes** (`expires_at = NOW() + INTERVAL '10 minutes'`), pair a **RabbitMQ Delayed Queue (`x-message-ttl: 600000` + DLX `ticketing.reservations`)** with a **PostgreSQL Background Sweeper (`FOR UPDATE SKIP LOCKED`)** as a self-healing safety net, and serialize `Payment Success` against `Reservation Expiration` using `SELECT ... FOR UPDATE` on the `reservations` row backed by an **auto-refund policy** for late payments.

---

## 2. What Is It and What Is It For?

**Ticket Reservation & Expiration** is a temporary inventory hold pattern that grants a buyer a bounded checkout window (ticketing industry standard: **10 minutes**) to complete external payment after claiming tickets, then deterministically releases those tickets back to the available pool if payment does not succeed in time.

### A. Reservation Lifecycle & Canonical State Machine

In this ticketing architecture, two entities transition in lockstep inside the same PostgreSQL transaction:

1. **Ticket / Seat State Machine (`seats.status` & `ticket_tiers.available_stock` allocation)**:
   - `AVAILABLE`: The ticket/seat is free to be claimed by any buyer.
   - `RESERVED`: Exclusively held by one active reservation for up to **10 minutes** (`reserved_until = expires_at`), with `ticket_tiers.available_stock` atomically decremented.
   - `PAID`: Payment is confirmed; ownership is final and must never be reverted by an Expiration Worker.
   - **Recovery Path (`RESERVED -> AVAILABLE`)**: When the 10-minute TTL expires (`EXPIRED`), payment permanently fails, or the user cancels checkout (`CANCELLED`), the seat returns to `AVAILABLE` and `ticket_tiers.available_stock` is incremented back by `quantity`.

2. **Reservation State Machine (`reservations.status`)**:
   - `ACTIVE`: The hold is currently valid (`NOW() < expires_at`) and reserves inventory.
   - `COMPLETED`: Payment succeeded before expiration; positive terminal state.
   - `EXPIRED`: The 10-minute window elapsed without a completed payment and inventory has been restored; negative terminal state.
   - `CANCELLED`: The user explicitly cancelled checkout or payment permanently failed and inventory has been restored; negative terminal state.

### B. How the System Guarantees One Ticket Can Never Be Reserved Twice

The backend enforces **defense in depth** across cache, transaction logic, and database schema constraints:

1. **Front-Line Shield — Redis Pre-Check**:
   - For General Admission tiers (`ticket_tiers`), an atomic Redis Lua decrement on `stock:tier:{tier_id}` fails fast in memory once inventory reaches `0`.
   - For numbered seats (`seats`, e.g., `A1`), `SET lock:seat:{event_id}:{seat_code} <token> NX PX 600000` rejects simultaneous seat contention before hitting PostgreSQL.
2. **Transaction Boundary — PostgreSQL Atomic Conditional Update**:
   - General Admission: `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1`.
   - Numbered seats: `UPDATE seats SET status = 'RESERVED', reserved_by = $1, reservation_id = $2, reserved_until = $3 WHERE id = $4 AND status = 'AVAILABLE'`. If `RowsAffected() == 0`, another buyer already holds or owns that seat.
3. **Schema Integrity — Hard Database Constraints**:
   - `CHECK (available_stock >= 0)` on `ticket_tiers` strictly prohibits negative stock.
   - `UNIQUE (event_id, seat_code)` on `seats` guarantees each physical seat maps to a single row.
   - `UNIQUE (reservation_id)` on `orders` ensures one reservation can never spawn multiple payment orders.

### C. Comparing the 3 Expiration Mechanisms

Choosing how 10-minute reservations expire is a critical architectural decision. Three primary patterns are compared in production:

1. **Redis TTL + Keyspace Notifications (`__keyevent@0__:expired`)**:
   - Sets a temporary key with `EX 600` and subscribes to Redis Pub/Sub expiration events.
   - **Critical Danger If Used Alone**: Redis Pub/Sub is **fire-and-forget (*best-effort*) and non-persistent**. There are no acknowledgments, no retries, and no durable queue when a subscriber disconnects. If a Go worker pod restarts for 3 seconds during deployment while 200 keys expire, all 200 events are permanently lost and 200 tickets stay locked forever. Moreover, Redis relies on *lazy expiration* (callbacks can lag under CPU load, and `maxmemory` evictions can prematurely drop keys).
2. **RabbitMQ Delayed Queue (`x-message-ttl: 600000` + Dead Letter Exchange `ticketing.reservations`)**:
   - Upon reservation creation, the service publishes a message containing `reservation_id` to a consumerless delay queue `reservations.delay.10m` configured with `x-message-ttl = 600000` ms (10 minutes) and `x-dead-letter-exchange = ticketing.reservations` (`routing-key = reservation.expired`).
   - After exactly 10 minutes, RabbitMQ dead-letters the message into `reservations.expired.q`, where Expiration Workers consume it with **manual ACK**, disk persistence, controlled retries, and a DLQ (`reservations.expired.dlq`).
   - **Single Gap**: If an API pod crashes right *after* PostgreSQL `COMMIT` but *before* `Publish` to RabbitMQ completes (without an Outbox), or if the broker is temporarily unreachable, the delay message is never enqueued.
3. **PostgreSQL Background Scheduled Sweeper Job (`FOR UPDATE SKIP LOCKED`)**:
   - A periodic worker (every 15–30 seconds) queries PostgreSQL—the authoritative source of truth—directly:
     `SELECT id FROM reservations WHERE status = 'ACTIVE' AND expires_at <= NOW() ORDER BY expires_at ASC LIMIT 100 FOR UPDATE SKIP LOCKED`.
   - Backed by a partial index (`WHERE status = 'ACTIVE'`), this query remains fast even when the table grows to millions of historical rows. `FOR UPDATE SKIP LOCKED` lets multiple sweeper replicas run concurrently without blocking one another or processing the same reservation twice.
   - **Optimal Role**: Acts as the **authoritative self-healing safety net** behind RabbitMQ Delayed Queues, guaranteeing **zero permanently leaked tickets** across crashes, restarts, or network partitions.

> For deeper foundational concepts in this repository, see [Message Queues](../../../async-and-distributed-systems/message-queues/README.en.md) and [Database Concurrency Control](../../../performance-and-data/database-concurrency-control/README.en.md).

---

## 3. Why Is It Needed at High Throughput?

In a flash sale of **5,000 concert tickets contested by 100,000 concurrent users**:

1. **Recovers 20–40% Abandoned Inventory**: In real concert drops, 20% to 40% of checkouts fail or are abandoned. Without prompt, reliable 10-minute expiration, thousands of seats sit unsellable while generating zero revenue.
2. **Preserves Checkout Fairness Without Database Polling Storms**: Users admitted from the Virtual Waiting Room (Chapter 05) receive a protected 10-minute payment window without losing seats mid-OTP. Meanwhile, RabbitMQ Delayed Queues drive event-based expiration at exact timestamps without hammering PostgreSQL with 1-second polling loops.
3. **Eliminates Double-Booking and Lost Funds at the 600-Second Boundary**: Under heavy traffic, dozens of payments inevitably settle between `09:58` and `10:02`. Only atomic state-transition serialization (`SELECT ... FOR UPDATE`) guarantees strict consistency between **ticket ownership** and **captured funds**.
4. **Self-Healing Resilience Under Partial Failures**: Pairing RabbitMQ Delayed Queues (low-latency primary path) with a PostgreSQL `FOR UPDATE SKIP LOCKED` Sweeper (reconciliation safety net) ensures zero leaked inventory even if Redis flushes, an API pod dies mid-publish, or RabbitMQ restarts.

---

## 4. How It Works

### A. Ticket & Reservation State Machine Diagrams

```
[Ticket / Seat State Machine (seats.status)]

                     CreateReservation()
                   (Atomic Stock Deduct /
                    Seat Lock, 10m TTL)
   +-----------+ -----------------------------> +----------+
   | AVAILABLE |                                | RESERVED |
   +-----------+ <----------------------------- +----------+
         ^        ExpireReservation() (T+10m)        |
         |        or Payment Failed / Cancel         | CompleteReservationOnPayment()
         |        (Restore Stock + Release Seat)     | (Payment Webhook PAID)
         |                                           v
         |                                      +----------+
         +--------- (Never reverts) --------X-- |   PAID   | (Terminal State)
                                                +----------+


[Reservation Row State Machine (reservations.status)]

   +--------+ --- Payment Success (before expiry) -----> +-----------+
   |        |                                            | COMPLETED | (Final)
   | ACTIVE | --- 10-Minute Timeout (Worker/Sweeper) --> +-----------+
   | (10m   |                                            |  EXPIRED  | (Final)
   |  TTL)  | --- User Cancel / Payment Hard Fail -----> +-----------+
   +--------+                                            | CANCELLED | (Final)
                                                         +-----------+
```

### B. Hybrid Expiration Architecture (RabbitMQ Delayed Queue + PostgreSQL Sweeper)

```
+---------------+      1. TX: Deduct stock & INSERT reservation (ACTIVE, +10m)
|  Booking API  | -------------------------------------------------------------> +------------+
|  (Go + Gin)   |                                                                | PostgreSQL |
+-------+-------+                                                                |  (Source   |
        |                                                                        |  of Truth) |
        | 2. Publish {reservation_id}                                            +-----+------+
        |    (after DB COMMIT)                                                         ^
        v                                                                              |
+------------------------------------------------------+                               |
| RabbitMQ Topology (Delayed Expiration Pattern)       |                               |
|                                                      |                               |
|  [Queue: reservations.delay.10m]                     |                               |
|   - Zero active consumers                            |                               |
|   - x-message-ttl: 600000 (10 minutes)               |                               |
|   - x-dead-letter-exchange: ticketing.reservations   |                               |
|   - x-dead-letter-routing-key: reservation.expired   |                               |
|                     |                                |                               |
|                     | (After exactly 600,000 ms)     |                               |
|                     v                                |                               |
|  [Exchange: ticketing.reservations]                  |                               |
|                     | routing_key: reservation.expired                               |
|                     v                                |                               |
|  [Queue: reservations.expired.q] --(poison msg)--> [ticketing.dlx -> *.dlq]          |
+---------------------+--------------------------------+                               |
                      |                                                                |
                      | 3a. Primary Path (~10:00 precision)                            |
                      v                                                                |
            +-------------------+   4. SELECT ... FOR UPDATE (guard status='ACTIVE')   |
            | Expiration Worker | -----------------------------------------------------+
            |   (Go Consumer)   |   5. Restore stock & seat -> COMMIT -> Sync Redis    |
            +-------------------+                                                      |
                                                                                       |
            +-------------------+   3b. Safety Net (Every 15s if RMQ misses/crashes)   |
            |  Sweeper Worker   | -----------------------------------------------------+
            | (Scheduled Job)   |   SELECT ... WHERE status='ACTIVE' AND expires_at<=NOW()
            +-------------------+   ORDER BY expires_at ASC LIMIT 100 FOR UPDATE SKIP LOCKED
```

### C. Critical Race Condition Timeline: Payment Success (09:59.950) vs Expiration (10:00.000)

Compare the two possible scheduling interleavings when both actors target the exact same `reservations` row within 5 milliseconds:

```
CASE 1: Payment Webhook Acquires Row Lock First (Buyer Gets the Ticket)
=======================================================================
Time         Payment Webhook Handler              Expiration Worker               DB (reservations row)
---------    ----------------------------------   -----------------------------   -----------------------
09:59.950    User completes payment at Gateway                                    status='ACTIVE'
10:00.000                                         Receives reservation.expired    status='ACTIVE'
10:00.002    BEGIN TX                                                             status='ACTIVE'
10:00.003    SELECT ... WHERE id=$1 FOR UPDATE    BEGIN TX                        [LOCKED by Payment]
10:00.004    Check status == 'ACTIVE' -> PASS!    SELECT ... FOR UPDATE           [Expiration BLOCKED]
10:00.006    UPDATE reservations -> 'COMPLETED'                                   status='COMPLETED'
             UPDATE seats -> 'PAID'
             UPDATE orders & payments -> 'PAID'
10:00.008    COMMIT (Lock released)                                               status='COMPLETED'
10:00.009                                         [Lock acquired by Worker]       status='COMPLETED'
10:00.010                                         Reads status == 'COMPLETED'
                                                  != 'ACTIVE' -> IDEMPOTENT NO-OP
                                                  ROLLBACK & ACK RabbitMQ         (Stock NOT restored!)


CASE 2: Expiration Worker Acquires Row Lock First (Late Payment -> Auto-Refund)
===============================================================================
Time         Payment Webhook Handler              Expiration Worker               DB (reservations row)
---------    ----------------------------------   -----------------------------   -----------------------
09:59.950    User completes payment at Gateway                                    status='ACTIVE'
10:00.000                                         BEGIN TX                        status='ACTIVE'
10:00.001                                         SELECT ... FOR UPDATE           [LOCKED by Worker]
10:00.003    BEGIN TX                             Check status='ACTIVE' &         [Payment BLOCKED]
             SELECT ... FOR UPDATE                expires_at <= NOW() -> EXPIRE!
10:00.005                                         UPDATE reservations -> 'EXPIRED'
                                                  UPDATE seats -> 'AVAILABLE'
                                                  UPDATE ticket_tiers stock + qty
10:00.007    [Lock acquired by Payment]           COMMIT (Lock released)          status='EXPIRED'
10:00.008    Reads status == 'EXPIRED'!
             DO NOT reactivate ticket (User B
             may already have reserved it!).
             1. Record PAID payment + late flag
             2. INSERT outbox_events:
                'payment.late_refund_required'
10:00.012    COMMIT -> Refund Worker automatically                                status='EXPIRED'
             refunds User A via Payment Gateway!                                  (0 double bookings,
                                                                                   0 lost money!)
```

> **Production Grace-Period Optimization:** Many large ticketing platforms display a **10:00** countdown in the UI and stop accepting new payment initiations at `10:00`, while scheduling the actual backend Expiration Worker / Sweeper for **10:30 or 11:00** (a 30–60 second *grace buffer*). This eliminates >95% of late-payment refunds caused by normal gateway latency, while `SELECT ... FOR UPDATE` + auto-refund still cleanly handles the remaining edge cases (such as a 3-minute delayed webhook).

---

## 5. Core Implementation Logic (Go, PostgreSQL, RabbitMQ, & Redis)

### 1. Canonical PostgreSQL Schema & Partial Index for the Sweeper

```sql
CREATE TABLE ticket_tiers (
    id              UUID PRIMARY KEY,
    event_id        UUID        NOT NULL,
    name            TEXT        NOT NULL,
    price_cents     BIGINT      NOT NULL,
    total_stock     INT         NOT NULL,
    available_stock INT         NOT NULL CHECK (available_stock >= 0),
    version         INT         NOT NULL DEFAULT 1,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE reservations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id   UUID        NOT NULL,
    tier_id    UUID        NOT NULL REFERENCES ticket_tiers(id),
    user_id    UUID        NOT NULL,
    quantity   INT         NOT NULL CHECK (quantity > 0),
    status     TEXT        NOT NULL CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '10 minutes'),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Critical partial index: indexes ONLY ACTIVE rows so Sweeper queries stay O(log N_active)
CREATE INDEX idx_reservations_active_expires_at
    ON reservations (expires_at)
    WHERE status = 'ACTIVE';

CREATE TABLE seats (
    id             UUID PRIMARY KEY,
    event_id       UUID        NOT NULL,
    tier_id        UUID        NOT NULL REFERENCES ticket_tiers(id),
    seat_code      TEXT        NOT NULL,
    status         TEXT        NOT NULL CHECK (status IN ('AVAILABLE', 'RESERVED', 'PAID')),
    reserved_by    UUID,
    reservation_id UUID        REFERENCES reservations(id),
    reserved_until TIMESTAMPTZ,
    version        INT         NOT NULL DEFAULT 1,
    UNIQUE (event_id, seat_code)
);

CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID        NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID        NOT NULL,
    total_cents     BIGINT      NOT NULL,
    status          TEXT        NOT NULL CHECK (status IN ('PENDING', 'PAID', 'EXPIRED', 'REFUND_REQUIRED')),
    idempotency_key TEXT        NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, idempotency_key)
);

CREATE TABLE payments (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id     UUID        NOT NULL REFERENCES orders(id),
    provider_ref TEXT        NOT NULL UNIQUE,
    amount_cents BIGINT      NOT NULL,
    status       TEXT        NOT NULL CHECK (status IN ('INITIATED', 'PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE outbox_events (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type TEXT        NOT NULL,
    aggregate_id   UUID        NOT NULL,
    event_type     TEXT        NOT NULL,
    payload        JSONB       NOT NULL,
    status         TEXT        NOT NULL DEFAULT 'PENDING',
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at   TIMESTAMPTZ
);
```

**Schema Walkthrough:**
1. `idx_reservations_active_expires_at` is a **partial index** (`WHERE status = 'ACTIVE'`). Even after 5 million historical `COMPLETED`/`EXPIRED` reservations accumulate, the index stays tiny and sweeper lookups finish in single-digit milliseconds.
2. `UNIQUE (reservation_id)` on `orders` and `UNIQUE (provider_ref)` on `payments` enforce one-order-per-reservation and payment deduplication directly inside PostgreSQL.
3. `expires_at` is computed via PostgreSQL `NOW() + INTERVAL '10 minutes'` (*single authoritative clock*), avoiding clock skew across Go pods.

---

### 2. RabbitMQ Delayed Queue Topology (`x-message-ttl: 600000` + DLX)

```go
package reservation

import (
	"fmt"

	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	ReservationsExchange = "ticketing.reservations"
	DeadLetterExchange   = "ticketing.dlx"
	DelayQueue10m        = "reservations.delay.10m"
	ExpiredQueue         = "reservations.expired.q"
	ExpiredDLQ           = "reservations.expired.dlq"
	RoutingKeyExpired    = "reservation.expired"
	ReservationTTLMs     = 600_000 // 10 minutes in milliseconds
)

// SetupReservationTopology declares the TTL + DLX delayed expiration topology in RabbitMQ
func SetupReservationTopology(ch *amqp.Channel) error {
	// 1. Main exchange for reservation expiration events
	if err := ch.ExchangeDeclare(ReservationsExchange, "direct", true, false, false, false, nil); err != nil {
		return fmt.Errorf("declare reservations exchange: %w", err)
	}
	// 2. Dead Letter Exchange for poison messages rejected by consumers
	if err := ch.ExchangeDeclare(DeadLetterExchange, "direct", true, false, false, false, nil); err != nil {
		return fmt.Errorf("declare dlx: %w", err)
	}

	// 3. Permanent DLQ for operator inspection and replay
	if _, err := ch.QueueDeclare(ExpiredDLQ, true, false, false, false, nil); err != nil {
		return fmt.Errorf("declare expired dlq: %w", err)
	}
	if err := ch.QueueBind(ExpiredDLQ, RoutingKeyExpired, DeadLetterExchange, false, nil); err != nil {
		return fmt.Errorf("bind expired dlq: %w", err)
	}

	// 4. Target work queue consumed by Expiration Workers
	if _, err := ch.QueueDeclare(ExpiredQueue, true, false, false, false, amqp.Table{
		"x-dead-letter-exchange":    DeadLetterExchange,
		"x-dead-letter-routing-key": RoutingKeyExpired,
	}); err != nil {
		return fmt.Errorf("declare expired queue: %w", err)
	}
	if err := ch.QueueBind(ExpiredQueue, RoutingKeyExpired, ReservationsExchange, false, nil); err != nil {
		return fmt.Errorf("bind expired queue: %w", err)
	}

	// 5. Consumerless parking queue: every message automatically dead-letters after 10 minutes
	if _, err := ch.QueueDeclare(DelayQueue10m, true, false, false, false, amqp.Table{
		"x-message-ttl":             int32(ReservationTTLMs),
		"x-dead-letter-exchange":    ReservationsExchange,
		"x-dead-letter-routing-key": RoutingKeyExpired,
	}); err != nil {
		return fmt.Errorf("declare delay queue: %w", err)
	}

	return nil
}
```

**RabbitMQ Topology Walkthrough:**
1. `reservations.delay.10m` intentionally has **no consumers**. Every published message sits parked in FIFO order for `x-message-ttl = 600000` ms (10 minutes).
2. Because all messages in this queue share the exact same 10-minute queue-level TTL, FIFO order matches expiration order—completely avoiding *head-of-line blocking* caused by mixing different per-message TTLs in one queue.
3. Once TTL elapses, RabbitMQ routes the message through `ticketing.reservations` (`reservation.expired`) into `reservations.expired.q` for Expiration Workers. Any malformed or unprocessable message (`Nack(requeue=false)`) is forwarded to `ticketing.dlx` -> `reservations.expired.dlq`.

---

### 3. `CreateReservation` (10 Minutes) with Redis Pre-Check, PostgreSQL Atomic Guard, & RabbitMQ Publish

```go
package reservation

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"
	"github.com/redis/go-redis/v9"
)

var (
	ErrOutOfStock                    = errors.New("insufficient ticket stock")
	ErrSeatAlreadyReserved           = errors.New("seat is already reserved or sold")
	ErrReservationExpiredLatePayment = errors.New("reservation already expired; payment flagged for auto-refund")
)

type Service struct {
	db     *sql.DB
	rdb    *redis.Client
	amqpCh *amqp.Channel
}

type CreateReservationInput struct {
	EventID  string
	TierID   string
	UserID   string
	Quantity int
	SeatIDs  []string // optional: populated when booking numbered seats (e.g. VIP A1)
}

type ReservationResult struct {
	ReservationID string
	ExpiresAt     time.Time
}

type ExpirationMessage struct {
	ReservationID string `json:"reservation_id"`
}

// Atomic Lua script for fast-path Redis stock pre-filtering without going negative
var luaDecrStock = redis.NewScript(`
local current = tonumber(redis.call('GET', KEYS[1]) or '-1')
local qty = tonumber(ARGV[1])
if current < 0 then
    return -2 -- cache miss: fall through to PostgreSQL
end
if current < qty then
    return -1 -- sold out on fast path
end
return redis.call('DECRBY', KEYS[1], qty)
`)

// CreateReservation creates a 10-minute temporary reservation with layered Redis + PostgreSQL protection
func (s *Service) CreateReservation(ctx context.Context, in CreateReservationInput) (*ReservationResult, error) {
	if len(in.SeatIDs) > 0 && len(in.SeatIDs) != in.Quantity {
		return nil, fmt.Errorf("seat_ids count (%d) must match quantity (%d)", len(in.SeatIDs), in.Quantity)
	}

	// 1. Redis fast-path pre-check to shed excess traffic once stock hits 0
	stockKey := fmt.Sprintf("stock:tier:%s", in.TierID)
	redisDeducted := false
	resVal, err := luaDecrStock.Run(ctx, s.rdb, []string{stockKey}, in.Quantity).Int()
	if err == nil {
		if resVal == -1 {
			return nil, ErrOutOfStock
		}
		if resVal >= 0 {
			redisDeducted = true
		}
	}
	// Best-effort Redis counter rollback if any subsequent DB step fails
	rollbackRedis := func() {
		if redisDeducted {
			_ = s.rdb.IncrBy(context.Background(), stockKey, int64(in.Quantity)).Err()
		}
	}

	// 2. Authoritative PostgreSQL transaction
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("set lock_timeout: %w", err)
	}

	// 3. Atomic Conditional Update on ticket_tiers (prevents overselling & negative stock)
	var remaining int
	err = tx.QueryRowContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    version = version + 1,
		    updated_at = NOW()
		WHERE id = $2
		  AND available_stock >= $1
		RETURNING available_stock
	`, in.Quantity, in.TierID).Scan(&remaining)
	if errors.Is(err, sql.ErrNoRows) {
		rollbackRedis()
		return nil, ErrOutOfStock
	}
	if err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("deduct tier stock: %w", err)
	}

	// 4. Insert ACTIVE reservation with an exact 10-minute TTL using PostgreSQL's clock
	var res ReservationResult
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		RETURNING id, expires_at
	`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&res.ReservationID, &res.ExpiresAt)
	if err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("insert reservation: %w", err)
	}

	// 5. For numbered seats, atomically claim each seat (AVAILABLE -> RESERVED)
	for _, seatID := range in.SeatIDs {
		tag, err := tx.ExecContext(ctx, `
			UPDATE seats
			SET status = 'RESERVED',
			    reserved_by = $1,
			    reservation_id = $2,
			    reserved_until = $3,
			    version = version + 1
			WHERE id = $4
			  AND tier_id = $5
			  AND status = 'AVAILABLE'
		`, in.UserID, res.ReservationID, res.ExpiresAt, seatID, in.TierID)
		if err != nil {
			rollbackRedis()
			return nil, fmt.Errorf("reserve seat %s: %w", seatID, err)
		}
		affected, _ := tag.RowsAffected()
		if affected != 1 {
			rollbackRedis()
			return nil, ErrSeatAlreadyReserved
		}
	}

	if err := tx.Commit(); err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("commit reservation: %w", err)
	}

	// 6. Publish delayed expiration message to RabbitMQ strictly outside the DB transaction.
	//    If publish fails transiently, the PostgreSQL Sweeper guarantees eventual release!
	payload, _ := json.Marshal(ExpirationMessage{ReservationID: res.ReservationID})
	_ = s.amqpCh.PublishWithContext(ctx, "", DelayQueue10m, false, false, amqp.Publishing{
		ContentType:  "application/json",
		DeliveryMode: amqp.Persistent,
		Body:         payload,
	})

	return &res, nil
}
```

**`CreateReservation` Walkthrough:**
1. **Redis Pre-Check (`luaDecrStock`)** absorbs burst traffic once inventory hits zero; if the key misses (`-2`) or Redis is briefly unavailable, the request degrades gracefully to PostgreSQL.
2. **Atomic Conditional Update** on `ticket_tiers` verifies `available_stock >= quantity` and decrements stock in a single atomic statement.
3. **Conditional Seat Claim** (`WHERE id = $4 AND status = 'AVAILABLE'`) guarantees no physical seat can be double-reserved even if two buyers reach PostgreSQL simultaneously—the loser observes `RowsAffected == 0` and rolls back the entire transaction.
4. **Out-of-Transaction RabbitMQ Publish**: Database connections are never held open during broker network I/O. If the publish fails, the reservation stays valid and the **Background Sweeper** cleans it up at minute 10.

---

### 4. `ExpireReservation` (Idempotent Guard `AND status = 'ACTIVE'`)

```go
// ExpireReservation atomically and idempotently expires an overdue reservation.
// Returns expired=true only if this call actually transitioned ACTIVE -> EXPIRED.
func (s *Service) ExpireReservation(ctx context.Context, reservationID string) (bool, error) {
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return false, fmt.Errorf("begin expire tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return false, fmt.Errorf("set lock_timeout: %w", err)
	}

	// 1. Lock the reservations row via FOR UPDATE to serialize strictly against
	//    CompleteReservationOnPayment arriving on the exact same millisecond
	var (
		tierID    string
		eventID   string
		quantity  int
		status    string
		isExpired bool
	)
	err = tx.QueryRowContext(ctx, `
		SELECT tier_id, event_id, quantity, status, (expires_at <= NOW()) AS is_expired
		FROM reservations
		WHERE id = $1
		FOR UPDATE
	`, reservationID).Scan(&tierID, &eventID, &quantity, &status, &isExpired)
	if errors.Is(err, sql.ErrNoRows) {
		return false, nil // Reservation missing -> idempotent no-op
	}
	if err != nil {
		return false, fmt.Errorf("lock reservation: %w", err)
	}

	// 2. Idempotent guard: proceed only if still ACTIVE and past expires_at (PostgreSQL clock)
	if status != "ACTIVE" || !isExpired {
		return false, nil
	}

	// 3. Guarded state transition: ACTIVE -> EXPIRED
	res, err := tx.ExecContext(ctx, `
		UPDATE reservations
		SET status = 'EXPIRED'
		WHERE id = $1
		  AND status = 'ACTIVE'
	`, reservationID)
	if err != nil {
		return false, fmt.Errorf("update reservation expired: %w", err)
	}
	affected, _ := res.RowsAffected()
	if affected == 0 {
		return false, nil
	}

	// 4. Atomically restore ticket tier inventory
	if _, err := tx.ExecContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock + $1,
		    version = version + 1,
		    updated_at = NOW()
		WHERE id = $2
	`, quantity, tierID); err != nil {
		return false, fmt.Errorf("restore tier stock: %w", err)
	}

	// 5. Release numbered seats (RESERVED -> AVAILABLE) and collect seat_code for Redis cleanup
	rows, err := tx.QueryContext(ctx, `
		UPDATE seats
		SET status = 'AVAILABLE',
		    reserved_by = NULL,
		    reservation_id = NULL,
		    reserved_until = NULL,
		    version = version + 1
		WHERE reservation_id = $1
		  AND status = 'RESERVED'
		RETURNING seat_code
	`, reservationID)
	if err != nil {
		return false, fmt.Errorf("release reserved seats: %w", err)
	}
	var releasedSeatCodes []string
	for rows.Next() {
		var code string
		if err := rows.Scan(&code); err != nil {
			rows.Close()
			return false, err
		}
		releasedSeatCodes = append(releasedSeatCodes, code)
	}
	rows.Close()

	// 6. Mark any associated pending order as EXPIRED
	if _, err := tx.ExecContext(ctx, `
		UPDATE orders
		SET status = 'EXPIRED', updated_at = NOW()
		WHERE reservation_id = $1
		  AND status = 'PENDING'
	`, reservationID); err != nil {
		return false, fmt.Errorf("expire pending order: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return false, fmt.Errorf("commit expiration: %w", err)
	}

	// 7. Best-effort Redis cache synchronization after PostgreSQL commit
	stockKey := fmt.Sprintf("stock:tier:%s", tierID)
	_ = s.rdb.IncrBy(ctx, stockKey, int64(quantity)).Err()
	for _, seatCode := range releasedSeatCodes {
		lockKey := fmt.Sprintf("lock:seat:%s:%s", eventID, seatCode)
		_ = s.rdb.Del(ctx, lockKey).Err()
	}

	return true, nil
}
```

**`ExpireReservation` Walkthrough:**
1. **`SELECT ... FOR UPDATE`** on the `reservations` row serializes the Expiration Worker against both `CompleteReservationOnPayment` and any concurrent Sweeper instance targeting the same ID.
2. **Double Idempotency Guard (`status != "ACTIVE"` and `WHERE status = 'ACTIVE'`)** guarantees that redelivered RabbitMQ messages (*at-least-once delivery*) or Sweeper overlaps never restore stock twice (*double-restock bug*).
3. **Timestamp Check (`expires_at`)** prevents premature expiration if a misconfigured delay queue delivers a message early.
4. **Guarded Seat Release (`AND status = 'RESERVED'`)** provides a second barrier ensuring a `PAID` seat is never reverted.

---

### 5. `CompleteReservationOnPayment` (Handling the Race Condition with `FOR UPDATE` + Auto-Refund Flag)

```go
type PaymentConfirmation struct {
	ReservationID string
	OrderID       string
	UserID        string
	ProviderRef   string
	AmountCents   int64
}

// CompleteReservationOnPayment processes payment confirmation while safely resolving the
// Payment-vs-Expiration race condition using SELECT ... FOR UPDATE on reservations.
func (s *Service) CompleteReservationOnPayment(ctx context.Context, in PaymentConfirmation) error {
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin payment completion tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return fmt.Errorf("set lock_timeout: %w", err)
	}

	// 1. Single serialization point: acquire exclusive row lock on reservations first
	var resStatus string
	err = tx.QueryRowContext(ctx, `
		SELECT status
		FROM reservations
		WHERE id = $1
		FOR UPDATE
	`, in.ReservationID).Scan(&resStatus)
	if err != nil {
		return fmt.Errorf("lock reservation for payment: %w", err)
	}

	// 2. Idempotency check: duplicate webhook for an already COMPLETED reservation
	if resStatus == "COMPLETED" {
		return nil
	}

	// 3. RACE CONDITION BRANCH (Late Payment):
	//    Expiration Worker won the row lock first, so status is already EXPIRED / CANCELLED.
	//    The ticket may already be reserved by another buyer -> NEVER grant the ticket!
	//    Record the captured payment + enqueue an auto-refund outbox event atomically.
	if resStatus == "EXPIRED" || resStatus == "CANCELLED" {
		if _, err := tx.ExecContext(ctx, `
			INSERT INTO payments (order_id, provider_ref, amount_cents, status)
			VALUES ($1, $2, $3, 'PAID')
			ON CONFLICT (provider_ref) DO NOTHING
		`, in.OrderID, in.ProviderRef, in.AmountCents); err != nil {
			return fmt.Errorf("record late payment: %w", err)
		}

		if _, err := tx.ExecContext(ctx, `
			UPDATE orders
			SET status = 'REFUND_REQUIRED', updated_at = NOW()
			WHERE id = $1
		`, in.OrderID); err != nil {
			return fmt.Errorf("flag order refund_required: %w", err)
		}

		refundPayload, _ := json.Marshal(map[string]any{
			"reservation_id": in.ReservationID,
			"order_id":       in.OrderID,
			"user_id":        in.UserID,
			"provider_ref":   in.ProviderRef,
			"amount_cents":   in.AmountCents,
			"reason":         "LATE_PAYMENT_AFTER_RESERVATION_EXPIRED",
		})
		if _, err := tx.ExecContext(ctx, `
			INSERT INTO outbox_events (aggregate_type, aggregate_id, event_type, payload)
			VALUES ('payment', $1, 'payment.late_refund_required', $2)
		`, in.OrderID, refundPayload); err != nil {
			return fmt.Errorf("enqueue auto-refund outbox: %w", err)
		}

		if err := tx.Commit(); err != nil {
			return fmt.Errorf("commit late payment refund flag: %w", err)
		}
		return ErrReservationExpiredLatePayment
	}

	// 4. NORMAL BRANCH (Payment won the lock while status is still ACTIVE):
	//    Transition reservations -> COMPLETED, seats -> PAID, orders -> PAID, payments -> PAID
	if _, err := tx.ExecContext(ctx, `
		UPDATE reservations
		SET status = 'COMPLETED'
		WHERE id = $1 AND status = 'ACTIVE'
	`, in.ReservationID); err != nil {
		return fmt.Errorf("complete reservation: %w", err)
	}

	if _, err := tx.ExecContext(ctx, `
		UPDATE seats
		SET status = 'PAID',
		    reserved_until = NULL,
		    version = version + 1
		WHERE reservation_id = $1
		  AND status = 'RESERVED'
	`, in.ReservationID); err != nil {
		return fmt.Errorf("mark seats paid: %w", err)
	}

	if _, err := tx.ExecContext(ctx, `
		UPDATE orders
		SET status = 'PAID', updated_at = NOW()
		WHERE id = $1
	`, in.OrderID); err != nil {
		return fmt.Errorf("mark order paid: %w", err)
	}

	if _, err := tx.ExecContext(ctx, `
		INSERT INTO payments (order_id, provider_ref, amount_cents, status)
		VALUES ($1, $2, $3, 'PAID')
		ON CONFLICT (provider_ref) DO UPDATE
		SET status = 'PAID', updated_at = NOW()
	`, in.OrderID, in.ProviderRef, in.AmountCents); err != nil {
		return fmt.Errorf("upsert payment paid: %w", err)
	}

	return tx.Commit()
}
```

**`CompleteReservationOnPayment` Walkthrough:**
1. **Shared Lock Entry Point (`reservations`)**: Both `CompleteReservationOnPayment` and `ExpireReservation` always lock the `reservations` row first with `SELECT ... FOR UPDATE`. Because they share the same lock entry point, they cannot deadlock or interleave destructively.
2. **Deterministic Late-Payment Handling**: If the Expiration Worker won the lock first (`resStatus == "EXPIRED"`), the handler **never** resurrects the expired reservation (which would risk double-booking). Instead, it persists the payment ledger entry, flags the order `REFUND_REQUIRED`, and inserts `payment.late_refund_required` into `outbox_events` in the exact same transaction so a Refund Worker issues an automatic refund.
3. **When Payment Wins First**: `reservations` transitions to `COMPLETED` and `seats` becomes `PAID` atomically. When the waiting Expiration Worker acquires the lock milliseconds later, it sees `COMPLETED` and exits as an idempotent no-op.

---

### 6. Background Sweeper Worker (`FOR UPDATE SKIP LOCKED`) as Safety Net

```go
package reservation

import (
	"context"
	"fmt"
	"log/slog"
	"time"
)

type Sweeper struct {
	svc       *Service
	interval  time.Duration
	batchSize int
	logger    *slog.Logger
}

func NewSweeper(svc *Service, interval time.Duration, batchSize int, logger *slog.Logger) *Sweeper {
	return &Sweeper{
		svc:       svc,
		interval:  interval,  // e.g. 15 * time.Second
		batchSize: batchSize, // e.g. 100
		logger:    logger,
	}
}

// Run executes a periodic sweep loop catching any ACTIVE reservations past expires_at
func (w *Sweeper) Run(ctx context.Context) {
	ticker := time.NewTicker(w.interval)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			count, err := w.sweepBatch(ctx)
			if err != nil {
				w.logger.Error("sweeper batch failed", "err", err)
				continue
			}
			if count > 0 {
				w.logger.Info("sweeper expired reservations", "count", count)
			}
		}
	}
}

// sweepBatch claims and expires a batch of overdue reservations safely across multiple worker pods
func (w *Sweeper) sweepBatch(ctx context.Context) (int, error) {
	tx, err := w.svc.db.BeginTx(ctx, nil)
	if err != nil {
		return 0, fmt.Errorf("begin sweep tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Claim up to batchSize overdue ACTIVE rows;
	//    SKIP LOCKED guarantees sibling sweepers and active payment handlers never block each other
	rows, err := tx.QueryContext(ctx, `
		SELECT id, event_id, tier_id, quantity
		FROM reservations
		WHERE status = 'ACTIVE'
		  AND expires_at <= NOW()
		ORDER BY expires_at ASC
		LIMIT $1
		FOR UPDATE SKIP LOCKED
	`, w.batchSize)
	if err != nil {
		return 0, fmt.Errorf("select expired batch: %w", err)
	}

	type expiredItem struct {
		ID       string
		EventID  string
		TierID   string
		Quantity int
	}
	var items []expiredItem
	for rows.Next() {
		var it expiredItem
		if err := rows.Scan(&it.ID, &it.EventID, &it.TierID, &it.Quantity); err != nil {
			rows.Close()
			return 0, err
		}
		items = append(items, it)
	}
	rows.Close()

	if len(items) == 0 {
		return 0, nil
	}

	// 2. Mark claimed reservations EXPIRED, expire pending orders, and release reserved seats
	tierRestores := make(map[string]int)
	var seatLockKeys []string

	for _, it := range items {
		if _, err := tx.ExecContext(ctx, `
			UPDATE reservations SET status = 'EXPIRED' WHERE id = $1 AND status = 'ACTIVE'
		`, it.ID); err != nil {
			return 0, fmt.Errorf("mark expired %s: %w", it.ID, err)
		}

		if _, err := tx.ExecContext(ctx, `
			UPDATE orders SET status = 'EXPIRED', updated_at = NOW()
			WHERE reservation_id = $1 AND status = 'PENDING'
		`, it.ID); err != nil {
			return 0, fmt.Errorf("expire order for %s: %w", it.ID, err)
		}

		seatRows, err := tx.QueryContext(ctx, `
			UPDATE seats
			SET status = 'AVAILABLE',
			    reserved_by = NULL,
			    reservation_id = NULL,
			    reserved_until = NULL,
			    version = version + 1
			WHERE reservation_id = $1 AND status = 'RESERVED'
			RETURNING seat_code
		`, it.ID)
		if err != nil {
			return 0, fmt.Errorf("release seats for %s: %w", it.ID, err)
		}
		for seatRows.Next() {
			var seatCode string
			if err := seatRows.Scan(&seatCode); err == nil {
				seatLockKeys = append(seatLockKeys, fmt.Sprintf("lock:seat:%s:%s", it.EventID, seatCode))
			}
		}
		seatRows.Close()

		tierRestores[it.TierID] += it.Quantity
	}

	// 3. Aggregate stock restoration per tier_id to minimize row lock contention on ticket_tiers
	for tierID, totalQty := range tierRestores {
		if _, err := tx.ExecContext(ctx, `
			UPDATE ticket_tiers
			SET available_stock = available_stock + $1,
			    version = version + 1,
			    updated_at = NOW()
			WHERE id = $2
		`, totalQty, tierID); err != nil {
			return 0, fmt.Errorf("restore stock tier %s: %w", tierID, err)
		}
	}

	if err := tx.Commit(); err != nil {
		return 0, fmt.Errorf("commit sweep batch: %w", err)
	}

	// 4. Best-effort Redis cache sync after commit
	for tierID, totalQty := range tierRestores {
		_ = w.svc.rdb.IncrBy(ctx, fmt.Sprintf("stock:tier:%s", tierID), int64(totalQty)).Err()
	}
	if len(seatLockKeys) > 0 {
		_ = w.svc.rdb.Del(ctx, seatLockKeys...).Err()
	}

	return len(items), nil
}
```

**`Sweeper` Walkthrough:**
1. **`FOR UPDATE SKIP LOCKED`** enables safe horizontal scaling of sweeper workers: if 3 sweeper pods tick concurrently—or if `CompleteReservationOnPayment` currently holds a row lock on one reservation—the sweeper immediately skips locked rows without stalling payments or double-processing rows.
2. **Per-Tier Batch Aggregation**: Instead of issuing 100 individual `UPDATE ticket_tiers` statements against the same hot row, the sweeper aggregates `tierRestores[tierID] += it.Quantity` and runs **one `UPDATE` per tier**, slashing lock contention when hundreds of flash-sale holds expire together at minute 10.
3. **Partial Index Utilization**: `WHERE status = 'ACTIVE' AND expires_at <= NOW() ORDER BY expires_at ASC` directly hits `idx_reservations_active_expires_at` with zero full-table scan.

---

## 6. Trade-offs (Pros & Cons)

### 3-Way Comparison Matrix of Expiration Mechanisms

| Dimension | Redis TTL + Keyspace Notifications | RabbitMQ Delayed Queue (`x-message-ttl` + DLX) | PostgreSQL Background Sweeper (`FOR UPDATE SKIP LOCKED`) |
| :--- | :--- | :--- | :--- |
| **Event Durability** | **Non-persistent** (fire-and-forget Pub/Sub; lost if subscriber disconnects) | **Disk-persistent** + manual ACK + DLQ | **100% Durable** (reads directly from PostgreSQL source of truth) |
| **Timing Precision** | Low–Moderate (*lazy expiration* drifts under load) | **High Precision** (delivered right as 600s TTL elapses) | Bounded by polling interval (e.g. 0–15 seconds lag) |
| **PostgreSQL Load** | Low (touches DB only on event receipt) | **Low & Smooth** (event-driven per reservation) | Moderate if polled too aggressively without partial index; very lightweight with `batch + partial index` |
| **Multi-Worker Scaling** | Poor (Pub/Sub broadcasts to all subscribers, not competing consumers) | **Native** (competing consumers on `reservations.expired.q`) | **Native** via `FOR UPDATE SKIP LOCKED` |
| **Ticket Leak Risk** | **High** (worker deploy, Redis eviction, or failover drops events permanently) | **Low** (only vulnerable to crash between DB commit and RMQ publish) | **Zero** (eventually sweeps every overdue `ACTIVE` row) |
| **Production Recommendation** | **Never use alone!** Fit only for ephemeral cache/UI locks | **Primary Low-Latency Path** | **Mandatory Safety Net** (or standalone for moderate scale) |

### Pros of the Hybrid Architecture (RabbitMQ Delayed Queue + PostgreSQL Sweeper)
- **High Precision + Zero Leaked Inventory**: 99.9% of expired reservations are released right at second 600 by RabbitMQ Expiration Workers, while the 0.1% affected by transient publish failures or pod crashes are automatically recovered by the PostgreSQL Sweeper within 15 seconds.
- **Zero Double-Booking & Zero Lost Customer Money**: Serializing on the `reservations` row via `SELECT ... FOR UPDATE` eliminates the gap between payment webhooks and expiration jobs.
- **Fast Second-Wave Recovery**: When 1,500 abandoned flash-sale carts expire simultaneously at minute 10, stock returns cleanly to PostgreSQL and Redis within seconds.

### Cons & Operational Costs
- **Late-Payment Refund Workflow Complexity**: The platform must run an automated Refund Worker integrated with Payment Gateway refund APIs and communicate transparently with users whenever a late payment is refunded.
- **Temporary Redis Cache Drift**: If PostgreSQL commits a stock restoration but the follow-up Redis `INCRBY` fails transiently, `stock:tier:{tier_id}` can under-report available tickets (safe from overselling, but causing a brief *false sold-out* until cache reconciliation runs).

---

## 7. When to Use vs When to Avoid

### When to Use
- **Scarce Inventory with Multi-Step External Checkout**: Concert tickets, cinema seats, flights, hotel rooms, or flash-sale SKUs where buyers need 5–15 minutes to complete external payment flows (Virtual Accounts, QRIS, 3DS credit cards).
- **Use Hybrid (RabbitMQ Delayed Queue + PostgreSQL Sweeper)** for high-throughput ticketing systems where abandoned tickets must return to the pool right at minute 10 without hammering PostgreSQL with 1-second polling loops.
- **Always Pair with `SELECT ... FOR UPDATE` + Auto-Refund** whenever payment settlement arrives asynchronously via webhooks outside your backend's direct synchronous control.

### When to Avoid
- **Never Rely on Redis Keyspace Notifications Alone**: Any worker rolling deployment, network hiccup, or Redis failover permanently drops expiration events and leaks inventory.
- **Avoid 10-Minute Temporary Reservations for Unlimited Digital Goods** (SaaS subscriptions, online courses, or non-scarce digital downloads): there is no physical scarcity to protect, so reservation state machines add unnecessary complexity.
- **Avoid Overly Long TTLs (e.g. 24 Hours) During Flash Sales**: Long unpaid holds invite bots and scalpers to lock 100% of inventory for free (*inventory hoarding attack*). Keep holds tight (5–15 minutes, typically 10 minutes) and enforce per-user active reservation caps.

---

## 8. Key Observability Metrics (Monitoring Dashboard)

Track these metrics in Prometheus & Grafana (covered in detail in Chapter 12):

- **`ticketing_reservations_created_total` & `ticketing_reservations_expired_total` (Counter)**: Measures checkout conversion vs abandonment rate. If `expired / created` jumps from 25% to 80%, suspect a Payment Gateway outage or broken checkout UI.
- **`ticketing_reservation_expiration_lag_seconds` (Histogram)**: Difference between `NOW()` when a reservation transitions to `EXPIRED` minus `expires_at`. Under healthy operation, p99 stays `< 2s` (via RabbitMQ). A spike above `30s` indicates lagging RabbitMQ consumers or fallback to the Sweeper.
- **`ticketing_sweeper_recovered_reservations_total` (Counter)**: Count of overdue reservations recovered by the PostgreSQL Sweeper rather than the RabbitMQ Expiration Worker. Normally near **0**; any sudden surge is an early warning that RabbitMQ publishing or consumers are degraded.
- **`ticketing_late_payment_refunds_total` (Counter)**: Counts how often `CompleteReservationOnPayment` encounters an `EXPIRED` reservation and enqueues an auto-refund. Rising values point to severely delayed Payment Gateway webhooks or an overly narrow grace buffer.
- **`ticketing_active_reservations_overdue_gauge` (Gauge)**: Periodic query `COUNT(*) FROM reservations WHERE status = 'ACTIVE' AND expires_at < NOW() - INTERVAL '1 minute'`. Must stay **0**; any value `> 0` means both RabbitMQ and the Sweeper are stalled (page on-call P1!).

---

## 9. Real-World Case Studies

### A. "Second-Wave Lock Contention" at Minute 10 of a Concert Flash Sale
- **Failure Scenario**: During a 5,000-ticket concert launch, 1,400 reservations created between 10:00:00 and 10:00:15 went unpaid. At exactly 10:10:00, RabbitMQ released all 1,400 `reservation.expired` messages simultaneously to 20 Expiration Workers. Each worker ran an individual transaction updating the same hot `ticket_tiers` row (`available_stock = available_stock + qty`) at the exact moment thousands of waiting buyers attempted to grab second-wave tickets.
- **Root Cause**: 1,400 single-row updates competing on one `ticket_tiers` row created a massive row-lock queue, pushing booking p99 latency from 30ms to 2,800ms for 40 seconds.
- **Fix**: Capped RabbitMQ worker `prefetch_count`, introduced minor release jitter (0–5s), and aggregated stock restorations per `tier_id` inside Sweeper batches (1 `UPDATE ticket_tiers` per 100 expired reservations). Second-wave p99 latency stabilized below 45ms.

### B. Double-Booking at Second 600 from Skipping Row Locks on `reservations`
- **Failure Scenario**: A legacy payment webhook handler directly executed `UPDATE orders SET status = 'PAID'` and `UPDATE seats SET status = 'PAID' WHERE reservation_id = $1` without locking or verifying the `reservations` row first. Buyer A paid via QRIS at `09:59.950`, while the expiration job released seat `VIP-A1` at `10:00.000`.
- **Root Cause**: Buyer B reserved the freshly released seat `VIP-A1` at `10:00.400`, and Buyer A's webhook arrived at `10:00.600` overwriting the seat status to `PAID` for Buyer A. Two different attendees received valid e-tickets for physical seat `VIP-A1`.
- **Fix**: Made `SELECT status FROM reservations WHERE id = $1 FOR UPDATE` the mandatory entry point for both `ExpireReservation` and `CompleteReservationOnPayment`, added a 30-second grace buffer before expiration releases seats, and implemented the `REFUND_REQUIRED` + `outbox_events` auto-refund workflow for late payments. Double-bookings dropped to **0**.

### C. 430 Permanently Leaked Tickets from Relying Solely on Redis Keyspace Notifications
- **Failure Scenario**: An early version of the ticketing service set Redis keys via `SETEX reserve:{id} 600 1` and relied on a single Go worker listening to `__keyevent@0__:expired` to restore PostgreSQL inventory. During an 8-second rolling deployment at peak traffic, the Pub/Sub connection dropped momentarily.
- **Root Cause**: Because Redis Pub/Sub does not buffer events for disconnected subscribers, 430 expiration notifications vanished permanently. All 430 seats stayed frozen in `RESERVED` state until showtime without ever returning to sale.
- **Fix**: Migrated expiration to **RabbitMQ Delayed Queues (`reservations.delay.10m` -> `ticketing.reservations`)** paired with a **PostgreSQL Sweeper (`FOR UPDATE SKIP LOCKED`)** every 15 seconds. Since migration, 100% of unpaid tickets return to inventory automatically.

---

## 10. Production Gotchas

1. **Relying Solely on Redis Keyspace Notifications**:
   Redis Pub/Sub delivers *at-most-once* notifications and silently drops events during rolling restarts, network blips, or failovers.  
   *Mitigation*: Use RabbitMQ Delayed Queues + a PostgreSQL Sweeper as the authoritative expiration pipeline; keep Redis strictly for caching and fast-path pre-filtering.
2. **Mixing Different Per-Message TTLs in One RabbitMQ Delay Queue**:
   RabbitMQ only inspects TTL at the **head** of a queue. If a 30-minute message sits ahead of a 5-minute message in the same queue, the 5-minute message gets stuck for 30 minutes (*head-of-line blocking*).  
   *Mitigation*: Configure a uniform queue-level `x-message-ttl` (`reservations.delay.10m` = `600000` ms). If multiple reservation durations are needed (e.g. 5m and 15m), declare separate delay queues per duration.
3. **Double-Restock Bugs from Non-Idempotent Expiration Workers**:
   RabbitMQ provides *at-least-once* delivery, and a Sweeper may inspect the same reservation ID as a RabbitMQ worker. Without guarding `WHERE status = 'ACTIVE'`, `available_stock` can be incremented twice—exceeding `total_stock` and inventing phantom tickets.  
   *Mitigation*: Always lock the row via `FOR UPDATE`, assert `status == 'ACTIVE'` and `RowsAffected() == 1`, and enforce `CHECK (available_stock <= total_stock)` on `ticket_tiers`.
4. **Computing `expires_at` from Go Application Clocks (`time.Now()`) Across Pods**:
   Clock skew of several seconds between stateless Go pods causes inconsistent early or late expirations.  
   *Mitigation*: Always compute `expires_at = NOW() + INTERVAL '10 minutes'` and evaluate `expires_at <= NOW()` using PostgreSQL's single authoritative clock.
5. **Running a Sweeper Without a Partial Index or `FOR UPDATE SKIP LOCKED`**:
   Querying `WHERE status = 'ACTIVE' AND expires_at <= NOW()` without a partial index forces a Sequential Scan across millions of historical reservations and spikes DB CPU to 100%. Omitting `SKIP LOCKED` causes sweeper replicas to block each other and stall live payment completions.  
   *Mitigation*: Create `CREATE INDEX ... ON reservations (expires_at) WHERE status = 'ACTIVE'` and always query with `LIMIT N FOR UPDATE SKIP LOCKED`.
6. **Redis Stock Cache Drift After Restorations**:
   If a transient Redis timeout drops an `INCRBY stock:tier:{tier_id}` call after PostgreSQL commits, Redis under-counts available inventory until corrected.  
   *Mitigation*: Run a lightweight periodic stock reconciler (e.g. syncing `stock:tier:{tier_id}` from PostgreSQL `ticket_tiers.available_stock` during low-contention windows) and always keep PostgreSQL as the final authority.

---

## 11. Key Takeaways

1. **Strict State Machines Eliminate Ghost Sold-Outs**: Enforcing a **10-minute temporary reservation** (`AVAILABLE -> RESERVED -> PAID`, reverting to `AVAILABLE` on expiration or failure) gives buyers a fair checkout window while automatically recovering 20–40% of abandoned carts.
2. **Layered Defense Prevents Double-Reservation**: Combine Redis fast-path pre-checks, PostgreSQL Atomic Conditional Updates (`WHERE available_stock >= $1` and `WHERE status = 'AVAILABLE'`), and hard schema constraints (`CHECK`, `UNIQUE`) so no ticket can ever be reserved twice.
3. **Hybrid Expiration Beats Any Single Mechanism**: Never trust Redis TTL Keyspace Notifications alone because Pub/Sub is best-effort. Pair a **RabbitMQ Delayed Queue (`x-message-ttl: 600000` + DLX `ticketing.reservations`)** for precise primary expiration with a **PostgreSQL Background Sweeper (`FOR UPDATE SKIP LOCKED` + partial index)** as a zero-leak safety net.
4. **Serialize Payment Success vs Expiration on One Row**: Both flows must acquire `SELECT ... FOR UPDATE` on the exact same `reservations` row. If payment commits first, expiration becomes an idempotent no-op; if expiration already released the ticket, payment never reactivates the seat and instead atomically triggers an **auto-refund** via `outbox_events`.
5. **Interview Takeaway**: *"To build a 10-minute ticket reservation system with zero overselling and zero leaked inventory, I would never rely on Redis keyspace notifications alone because they are fire-and-forget. Instead, I use a hybrid design: a RabbitMQ Delayed Queue (`x-message-ttl: 600000` + DLX) for timely expiration and a PostgreSQL Sweeper using a partial index with `FOR UPDATE SKIP LOCKED` as a self-healing safety net. To resolve the 09:59.950 race between payment success and expiration, both paths lock the same `reservations` row with `SELECT ... FOR UPDATE`: if payment wins, expiration becomes a no-op; if expiration already restored the ticket, the webhook records the late payment and atomically enqueues an auto-refund via the transactional outbox so neither double-booking nor lost funds can ever occur."*

---

**Chapter Navigation:**
- Previous Chapter: [06. Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.en.md)
- Next Chapter: [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
