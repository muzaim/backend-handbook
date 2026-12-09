# 08. Idempotency & Payment Processing

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

Four minutes into a **5,000-ticket concert drop** contested by **100,000 concurrent users**, a buyer holds an `ACTIVE` row in `reservations` (10-minute TTL) for 2 **VIP-FRONT** tickets totaling **USD 200.00** (`20000` cents). When the user taps **"Pay Now"** from a mobile app over a congested 4G network, the `POST /v1/payments/checkout` request reaches a Go API pod, inserts records into `orders` and `payments`, calls the external Payment Gateway API, and successfully charges the buyer's card or e-wallet.

However, **200 milliseconds before the HTTP `200 OK` response reaches the handset**, the cellular connection drops (*client read timeout*). The mobile UI displays *"Connection lost, please try again."* Worried that only 3 minutes remain on the reservation countdown, the user taps **"Pay Now"** again—or the mobile HTTP client triggers an automatic retry.

Without **Idempotency** across the checkout and payment pipeline:
- A Go pod treats the second request as a brand-new checkout attempt.
- The backend calls the Payment Gateway API again and charges **USD 200.00 a second time** (**Double Charge**).
- Without `UNIQUE (reservation_id)` and `UNIQUE (user_id, idempotency_key)` on `orders`, the database even creates two `orders` and two `payments` rows for the exact same reservation.
- The reverse failure happens just as frequently: the Payment Gateway delivers the same `payment.paid` webhook three times (*at-least-once delivery*), or drops the webhook entirely during a network blip—leaving the buyer charged while the payment remains stuck in `PENDING` until the reservation expires!

**Solution with Idempotency, Payment State Machine, HMAC Webhooks, and Reconciliation:**
Every checkout request must carry an **`Idempotency-Key`** header bound to a **SHA-256 payload fingerprint**, protected by layered deduplication across Redis (`idemp:{user_id}:{idempotency_key}`) and PostgreSQL `UNIQUE` constraints (`orders`, `payments`, `idempotency_keys`). When a client times out and retries with the same `Idempotency-Key`, the backend replays the **cached response / existing payment** without ever double-charging. On the asynchronous path, incoming webhooks are cryptographically verified via **HMAC-SHA256** (*constant-time comparison*), status updates are strictly guarded by a **Payment State Machine**, and a scheduled **Payment Reconciliation Worker** periodically polls the Payment Gateway Settlement API to recover any `PENDING` payments whose webhooks were lost.

---

## 2. What Is It and What Is It For?

### A. What Is Idempotency and Why Is It Non-Negotiable in Ticket Payments?

Mathematically, an operation is **idempotent** if it satisfies:

`f(f(x)) = f(x)`

Executing the same request **once, twice, or ten times** produces the **exact same system side effects as a single execution** (exactly one `orders` row, one Payment Gateway charge, and one set of tickets marked `PAID`).

In HTTP, `GET`, `PUT`, and `DELETE` are designed to be idempotent by convention, whereas **`POST /v1/payments/checkout` is NOT naturally idempotent**. In ticket payment processing, failing to enforce idempotency directly causes double charges, bank chargebacks, corrupted financial ledgers, and severe customer distrust.

### B. Real-World Sources of Duplicate Requests

Duplicate requests in production are not edge cases—they are routine behavior across unreliable networks:
1. **User Double Clicks / Panic Taps**: Anxious buyers tap *"Pay"* multiple times when checkout feels slow during a flash sale.
2. **Mobile Network Drops & Client Timeouts**: The backend and Payment Gateway finish processing, but the HTTP response is lost in transit, triggering manual user retries or mobile SDK auto-retries.
3. **Proxy / Load Balancer Retries**: Nginx, an API Gateway, or a service mesh retries a request against another backend pod after an upstream reset or `502`/`504`.
4. **Webhook Redeliveries (*At-Least-Once Delivery*)**: Payment Gateways (Stripe, Midtrans, Xendit) repeatedly resend the same webhook payload whenever our endpoint fails to reply `200 OK` within their timeout window (typically 3–10 seconds).

### C. Five Pillars of Idempotent Payment Architecture

1. **`Idempotency-Key` Header + SHA-256 Payload Fingerprinting**:
   - The client (web/mobile) generates a unique key (typically UUIDv4) **per checkout intent** (not per HTTP attempt!), e.g., `Idempotency-Key: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d`, and persists it in local checkout state for the duration of that payment attempt.
   - The backend computes a **SHA-256** hash over the canonical request payload (`reservation_id`, `amount_cents`, `payment_method`).
   - If a retry arrives with the same `(user_id, idempotency_key)` and an **identical** `request_hash`, the backend replays the original response (or existing payment record).
   - If the same `(user_id, idempotency_key)` is reused with a **different** `request_hash` (e.g., different amount or `reservation_id` caused by a frontend bug), the backend immediately rejects it with **`422 Unprocessable Entity`** so it never silently returns another order's response.
2. **Database Unique Constraints (*Authoritative Safety Net*)**:
   - Redis (`idemp:{user_id}:{idempotency_key}`) serves as a sub-millisecond *fast-path lock and response cache*, but **must never be the sole safeguard**.
   - PostgreSQL enforces hard invariants through:
     - `PRIMARY KEY (user_id, key)` on `idempotency_keys`
     - `UNIQUE (user_id, idempotency_key)` and `UNIQUE (reservation_id)` on `orders`
     - `UNIQUE (provider_ref)` on `payments`
3. **Payment State Machine**:
   - Payment statuses follow a strict directed graph: **`INITIATED -> PENDING -> PAID | FAILED | REFUNDED`**.
   - **Prohibiting Backward / Illegal Transitions**: Transitions such as `PAID -> PENDING`, `PAID -> FAILED`, `FAILED -> PAID`, or `REFUNDED -> PAID` **must be explicitly rejected** in both Go domain logic and SQL `WHERE status IN (...)` clauses so delayed or out-of-order webhooks can never corrupt a terminal state.
4. **Payment Webhooks & HMAC-SHA256 Signature Verification**:
   - Webhook endpoints are publicly reachable, making them prime targets for spoofed requests attempting to mark unpaid tickets as `PAID`.
   - Every webhook must be verified using **HMAC-SHA256** over the *raw request body* + *webhook secret*, compared via **`hmac.Equal`** (*constant-time comparison* to eliminate timing side-channel leaks), and guarded by a **timestamp replay window** (rejecting payloads older than 5 minutes).
5. **Retry Mechanism & Payment Reconciliation**:
   - **Exponential Backoff + Jitter Retries**: Both client retries to our API and backend retries to the Payment Gateway must reuse the **exact same `Idempotency-Key`** with exponential backoff + *full jitter*, retrying only transient failures (`5xx`, `429`, network timeouts) and never permanent `4xx` rejections (`400`, `402`, `422`).
   - **Payment Reconciliation (Scheduled Batch Job)**: Because webhooks can be permanently lost (firewall misconfiguration, DNS blips, or gateway outages), a scheduled worker runs periodically (e.g., every 2–5 minutes) to scan `payments` stuck in `PENDING` beyond a grace period, query the Payment Gateway's Settlement/Status API, and apply the exact same idempotent state machine transition.

> For standalone foundational guides outside the ticketing handbook, see [Payment Idempotency](../../../resilience-and-fault-tolerance/payment-idempotency/README.en.md), [Idempotency](../../../resilience-and-fault-tolerance/idempotency/README.en.md), and [Webhooks](../../../protocols-and-realtime/webhooks/README.en.md).

---

## 3. Why Is It Needed at High Throughput?

During a peak **5,000-ticket** sellout with hundreds to thousands of concurrent checkouts per second:

1. **Payment Gateway Latency Widens the Duplicate-Request Window**: External payment API calls typically take 300ms–1,500ms and can spike past 5 seconds during national traffic peaks. Longer response times dramatically raise the probability of frantic double-taps and cellular timeouts—sending identical requests to different Go pods simultaneously.
2. **Eliminates Double Charges and Financial Overselling**: Layering Redis fast-path locks (`idemp:{user_id}:{idempotency_key}`) with PostgreSQL `UNIQUE (user_id, idempotency_key)` and `UNIQUE (reservation_id)` ensures each reservation produces at most **1 order** and **1 valid charge**, while forwarding the same `Idempotency-Key` downstream lets the Payment Gateway enforce deduplication on its side too.
3. **Keeps Database Transactions Short Outside External I/O**: Calling a Payment Gateway HTTP endpoint **must never** happen inside an open PostgreSQL transaction holding row locks (Chapter 03). An idempotent design splits the flow cleanly: persist intent (`INITIATED`) in a sub-5ms transaction -> call Payment Gateway outside the transaction -> transition to `PENDING` and cache the response.
4. **Self-Heals Asynchronous Delivery Failures**: At high volume, 0.1%–1% of webhooks inevitably arrive late, duplicated, or not at all. HMAC verification + idempotent state transitions absorb duplicates cleanly, while the *Payment Reconciliation Worker* recovers missed webhooks before the 10-minute reservation TTL mistakenly releases paid seats.

---

## 4. How It Works

### A. Concrete Flow: Client Timeout After Payment Gateway Success & Safe Retry (Zero Double-Charge)

The sequence diagram below traces what happens when a buyer taps Pay, the backend succeeds with the Payment Gateway, the client connection drops (*timeout*), and the frontend retries with the same `Idempotency-Key`:

```
User / Frontend                 Go API (Pod A / Pod B)         Redis + PostgreSQL              Payment Gateway
      |                                   |                             |                             |
      | 1. POST /v1/payments/checkout     |                             |                             |
      |    Idempotency-Key: k-881         |                             |                             |
      |    Body: {resv_id, 20000}         |                             |                             |
      +---------------------------------->|                             |                             |
      |                                   | 2. SHA-256(body) = h-abc    |                             |
      |                                   |    Redis SET NX idemp:u1:k-881 (PROCESSING, TTL 60s)      |
      |                                   |    PG INSERT idempotency_keys (PROCESSING, hash=h-abc)    |
      |                                   |    PG INSERT orders + payments (status='INITIATED')       |
      |                                   +---------------------------->|                             |
      |                                   |                             |                             |
      |                                   | 3. POST /charges (Idempotency-Key: k-881) [outside DB TX] |
      |                                   +---------------------------------------------------------->|
      |                                   |                             |                             |
      |                                   | 4. 201 Created {provider_ref: "pg_tx_901", status:PENDING}|
      |                                   |<----------------------------------------------------------+
      |                                   |                             |                             |
      |                                   | 5. PG UPDATE payments -> PENDING, provider_ref="pg_tx_901"|
      |                                   |    PG UPDATE idempotency_keys -> COMPLETED + response_body|
      |                                   |    Redis SET idemp:u1:k-881 = {hash, 201, response_body}  |
      |                                   +---------------------------->|                             |
      |                                   |                             |                             |
      |      X <--- 6. 201 Created        |                             |                             |
      |  [CLIENT TIMEOUT / 4G DROP!]      |                             |                             |
      |                                   |                             |                             |
      | 7. RETRY (Auto / Manual Tap)      |                             |                             |
      |    POST /v1/payments/checkout     |                             |                             |
      |    Idempotency-Key: k-881 (SAME!) |                             |                             |
      |    Body: {resv_id, 20000}         |                             |                             |
      +---------------------------------->| (may hit Pod B!)            |                             |
      |                                   | 8. Lookup Redis idemp:u1:k-881 (or PG idempotency_keys)   |
      |                                   |    - Status = COMPLETED     |                             |
      |                                   |    - Verify SHA-256(body) == h-abc (MATCH!)               |
      |                                   |    - DO NOT call Payment Gateway again!                   |
      |                                   +---------------------------->|                             |
      |                                   |                             |                             |
      | 9. 201 Created (Cached Response)  |                             |                             |
      |    Header: X-Idempotent-Replayed: true                          |                             |
      |    {order_id, payment_id, pg_tx_901, pay_url}                   |                             |
      |<----------------------------------+                             |                             |
      |                                   |                             |                             |
      | [OUTCOME: 0 Double Charges! Buyer seamlessly resumes the exact same payment/confirmation.]     |
```

> **Key Reuse Mismatch Scenario:** If step 7 mistakenly sends `Idempotency-Key: k-881` with a different body (e.g., another `reservation_id` or `amount_cents = 10000`, producing `SHA-256(body) = h-xyz != h-abc`), the backend immediately replies **`422 Unprocessable Entity`** without touching the existing payment or creating a new one.
>
> **Concurrent In-Flight Scenario:** If a retry arrives during step 3 while the first attempt is still awaiting the Payment Gateway (`status = PROCESSING`), the backend replies **`409 Conflict`** with `Retry-After: 1` so the client backs off briefly and retries with the same key.

### B. Payment State Machine (Legal vs Prohibited Transitions)

```
                      +-----------+
                      | INITIATED |  (Order & payment row persisted in DB before PG call)
                      +-----+-----+
                            |
           +----------------+----------------+
           | (PG accepts    |                | (PG rejects immediately /
           |  charge req)   |                |  card validation fails)
           v                |                v
      +---------+           |           +--------+
      | PENDING |-----------+---------->| FAILED |  (Terminal: never transitions to PAID!)
      +----+----+                       +--------+
           |
           | (Valid HMAC Webhook / Reconciliation API = SETTLED)
           v
      +---------+
      |  PAID   |  ---> reservation COMPLETED, order PAID, seats PAID
      +----+----+
           |
           | (Approved refund / event cancelled / chargeback)
           v
      +----------+
      | REFUNDED |  (Terminal: never reverts to PAID or PENDING!)
      +----------+

  ILLEGAL TRANSITIONS THAT MUST BE REJECTED:
  [x] PAID     ---> PENDING   (delayed / out-of-order webhook)
  [x] PAID     ---> FAILED    (late timeout/cancel notification)
  [x] FAILED   ---> PAID      (failed attempt cannot resurrect; create a new payment)
  [x] REFUNDED ---> PAID      (terminal state cannot be reversed)
  [x] PENDING  ---> INITIATED (backward transitions forbidden)
```

### C. Defense-in-Depth Architecture: Checkout, HMAC Webhooks, & Reconciliation Worker

```
+------------------------------------------------------------------------------+
| PATH 1: SYNCHRONOUS CHECKOUT (POST /v1/payments/checkout)                    |
| Client --(Idempotency-Key)--> Redis idemp:{uid}:{key}                        |
|                                  |                                           |
|                                  +--> PostgreSQL (idempotency_keys, orders,  |
|                                       payments UNIQUE constraints)           |
|                                  |                                           |
|                                  +--> Payment Gateway API (same key + retry) |
+------------------------------------------------------------------------------+
                                        |
              +-------------------------+-------------------------+
              |                                                   |
              v                                                   v
+---------------------------------------+   +----------------------------------+
| PATH 2: ASYNC WEBHOOK (Push)          |   | PATH 3: RECONCILIATION (Pull)    |
| POST /v1/webhooks/payment             |   | Scheduled Worker (every 2 mins)  |
|  1. Check X-Webhook-Timestamp (<= 5m) |   |  1. Query PG payments:           |
|  2. Verify HMAC-SHA256 using          |   |     status = 'PENDING' AND       |
|     hmac.Equal (constant-time)        |   |     updated_at < NOW() - 3 min   |
|  3. Atomic PG transition via          |   |  2. Poll GET /charges/{ref} at PG|
|     provider_ref + state guard        |   |  3. Invoke the SAME idempotent   |
+-------------------+-------------------+   |     state transition function    |
                    |                       +-----------------+----------------+
                    +--------------------+--------------------+
                                         |
                                         v
                    +-----------------------------------------+
                    | PostgreSQL Source of Truth              |
                    |  - payments: PENDING -> PAID / FAILED   |
                    |  - orders: PENDING -> PAID / FAILED     |
                    |  - reservations: ACTIVE -> COMPLETED    |
                    |  - outbox_events: insert order.paid     |
                    +-----------------------------------------+
```

---

## 5. Core Implementation Logic

All implementations below follow the handbook's canonical stack (**Go + Gin + PostgreSQL + Redis**) and canonical schema (`reservations`, `orders`, `payments`, `idempotency_keys`).

### 1. Canonical PostgreSQL Schema with Unique Constraints & Partial Index

```sql
-- 1. reservations table (from Chapter 07, referenced by orders)
CREATE TABLE reservations (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id    UUID NOT NULL,
    tier_id     UUID NOT NULL,
    user_id     UUID NOT NULL,
    quantity    INT  NOT NULL CHECK (quantity > 0),
    status      TEXT NOT NULL CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at  TIMESTAMPTZ NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. idempotency_keys table (cross-pod source of truth for request deduplication)
CREATE TABLE idempotency_keys (
    key           TEXT        NOT NULL,
    user_id       UUID        NOT NULL,
    request_hash  TEXT        NOT NULL,
    status        TEXT        NOT NULL CHECK (status IN ('PROCESSING', 'COMPLETED', 'FAILED')),
    response_code INT,
    response_body JSONB,
    locked_until  TIMESTAMPTZ NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, key)
);

-- 3. orders table: at most 1 order per reservation and 1 order per (user_id, idempotency_key)
CREATE TABLE orders (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID        NOT NULL REFERENCES reservations(id),
    user_id         UUID        NOT NULL,
    total_cents     BIGINT      NOT NULL CHECK (total_cents > 0),
    status          TEXT        NOT NULL CHECK (status IN ('PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    idempotency_key TEXT        NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_orders_reservation UNIQUE (reservation_id),
    CONSTRAINT uq_orders_user_idemp  UNIQUE (user_id, idempotency_key)
);

-- 4. payments table: unique provider_ref prevents duplicate gateway charges & webhook records
CREATE TABLE payments (
    id           UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id     UUID        NOT NULL REFERENCES orders(id),
    provider_ref TEXT,
    amount_cents BIGINT      NOT NULL CHECK (amount_cents > 0),
    status       TEXT        NOT NULL CHECK (status IN ('INITIATED', 'PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_payments_provider_ref UNIQUE (provider_ref)
);

-- Partial index accelerating the Payment Reconciliation Worker scan on PENDING rows
CREATE INDEX idx_payments_pending_reconcile
    ON payments (updated_at ASC)
    WHERE status = 'PENDING';
```

**Code Walkthrough (SQL Schema):**
1. **`PRIMARY KEY (user_id, key)` on `idempotency_keys`**: Scopes idempotency keys per user so User A can never guess or replay User B's checkout response, while enforcing atomic insertion across pods.
2. **`UNIQUE (reservation_id)` and `UNIQUE (user_id, idempotency_key)` on `orders`**: Even if Redis restarts or fails over and two concurrent requests reach PostgreSQL simultaneously, these database constraints make duplicate orders for the same reservation impossible.
3. **`UNIQUE (provider_ref)` on `payments`**: In PostgreSQL, multiple `NULL` values do not violate `UNIQUE` while a payment is still `INITIATED` (before receiving a gateway reference); once `provider_ref` is populated, no two payment rows can ever share the same gateway transaction reference.
4. **Partial Index `idx_payments_pending_reconcile`**: Indexes only the tiny active slice of `PENDING` rows instead of millions of historical `PAID`/`FAILED` rows, keeping reconciliation queries in the low millisecond range.

---

### 2. Payment State Machine & Exponential Backoff + Jitter Gateway Retry

```go
package payment

import (
	"context"
	"errors"
	"fmt"
	"math"
	"math/rand/v2"
	"net/http"
	"time"
)

type PaymentStatus string

const (
	StatusInitiated PaymentStatus = "INITIATED"
	StatusPending   PaymentStatus = "PENDING"
	StatusPaid      PaymentStatus = "PAID"
	StatusFailed    PaymentStatus = "FAILED"
	StatusRefunded  PaymentStatus = "REFUNDED"
)

var (
	ErrInvalidTransition   = errors.New("payment status transition is not allowed")
	ErrIdempotencyMismatch = errors.New("idempotency key reused with a different request payload")
	ErrRequestInFlight     = errors.New("a request with this idempotency key is currently processing")
	ErrTransientGateway    = errors.New("transient payment gateway error")
)

// allowedTransitions defines the directed graph of valid Payment State Machine edges
var allowedTransitions = map[PaymentStatus]map[PaymentStatus]bool{
	StatusInitiated: {StatusPending: true, StatusFailed: true},
	StatusPending:   {StatusPaid: true, StatusFailed: true},
	StatusPaid:      {StatusRefunded: true},
	StatusFailed:    {}, // terminal state
	StatusRefunded:  {}, // terminal state
}

// CanTransition verifies whether moving from current status to target status is legal
func CanTransition(from, to PaymentStatus) bool {
	if from == to {
		// Re-applying the same state is treated as an idempotent no-op
		return true
	}
	next, ok := allowedTransitions[from]
	if !ok {
		return false
	}
	return next[to]
}

type ChargeRequest struct {
	OrderID        string
	AmountCents    int64
	PaymentMethod  string
	IdempotencyKey string
}

type ChargeResponse struct {
	ProviderRef string
	PaymentURL  string
	Status      PaymentStatus
}

type GatewayClient interface {
	// CreateCharge sends HTTP POST to the Payment Gateway carrying the Idempotency-Key header
	CreateCharge(ctx context.Context, req ChargeRequest) (ChargeResponse, int, error)
	// GetChargeStatus queries the authoritative transaction status (used by ReconciliationWorker)
	GetChargeStatus(ctx context.Context, providerRef string) (PaymentStatus, error)
}

// ChargeWithRetry calls the Payment Gateway using Exponential Backoff + Full Jitter
// while reusing the EXACT SAME IdempotencyKey across every retry attempt.
func ChargeWithRetry(ctx context.Context, gw GatewayClient, req ChargeRequest, maxAttempts int) (ChargeResponse, error) {
	baseDelay := 150 * time.Millisecond
	maxDelay := 3 * time.Second

	var lastErr error
	for attempt := 0; attempt < maxAttempts; attempt++ {
		resp, statusCode, err := gw.CreateCharge(ctx, req)
		if err == nil && statusCode >= 200 && statusCode < 300 {
			return resp, nil
		}

		// Never retry permanent 4xx errors (400 Bad Request, 402 Card Declined, 422 Invalid)
		// Retry only network errors, 408 Request Timeout, 429 Too Many Requests, and 5xx
		isRetryable := err != nil ||
			statusCode == http.StatusTooManyRequests ||
			statusCode == http.StatusRequestTimeout ||
			statusCode >= 500

		if !isRetryable {
			return ChargeResponse{}, fmt.Errorf("gateway permanent rejection (status=%d): %w", statusCode, err)
		}

		lastErr = fmt.Errorf("attempt %d failed (status=%d): %w", attempt+1, statusCode, err)
		if attempt == maxAttempts-1 {
			break
		}

		// Exponential Backoff + Full Jitter: random(0, min(maxDelay, baseDelay * 2^attempt))
		expDelay := float64(baseDelay) * math.Pow(2, float64(attempt))
		capped := time.Duration(math.Min(expDelay, float64(maxDelay)))
		jittered := time.Duration(rand.Int64N(int64(capped) + 1))

		select {
		case <-ctx.Done():
			return ChargeResponse{}, ctx.Err()
		case <-time.After(jittered):
		}
	}

	return ChargeResponse{}, fmt.Errorf("%w: %v", ErrTransientGateway, lastErr)
}
```

**Code Walkthrough (State Machine & Gateway Retry):**
1. **`allowedTransitions` & `CanTransition`**: Explicitly models allowed forward transitions. Duplicate `PAID` notifications (`from == to`) are treated as safe idempotent no-ops, whereas an out-of-order `FAILED` notification arriving after `PAID` evaluates `CanTransition(StatusPaid, StatusFailed) == false` and is blocked.
2. **Reusing `IdempotencyKey` Across Gateway Retries**: Every attempt inside `ChargeWithRetry` forwards the exact same `req.IdempotencyKey` to the Payment Gateway. If attempt 1 actually succeeded upstream before the socket dropped, attempt 2 receives the original `provider_ref` without charging the card twice.
3. **Selective Retries with Full Jitter**: Permanent business rejections (`400`, `402`, `422`) abort immediately rather than wasting time and quota. Transient failures (`5xx`, `429`, timeouts) wait `random(0, min(maxDelay, baseDelay * 2^attempt))` to spread retries across time and prevent synchronized thundering herds against the Payment Gateway.

---

### 3. Idempotent Checkout Handler (Gin + Redis Fast-Path + PostgreSQL + SHA-256 Fingerprint)

```go
package payment

import (
	"context"
	"crypto/sha256"
	"database/sql"
	"encoding/hex"
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/jackc/pgx/v5/pgconn"
	"github.com/redis/go-redis/v9"
)

type CheckoutInput struct {
	ReservationID string `json:"reservation_id" binding:"required,uuid"`
	AmountCents   int64  `json:"amount_cents" binding:"required,gt=0"`
	PaymentMethod string `json:"payment_method" binding:"required"`
}

type CheckoutResult struct {
	OrderID     string        `json:"order_id"`
	PaymentID   string        `json:"payment_id"`
	ProviderRef string        `json:"provider_ref"`
	PaymentURL  string        `json:"payment_url"`
	Status      PaymentStatus `json:"status"`
}

type cachedIdempRecord struct {
	RequestHash  string          `json:"request_hash"`
	Status       string          `json:"status"` // PROCESSING | COMPLETED
	ResponseCode int             `json:"response_code,omitempty"`
	ResponseBody json.RawMessage `json:"response_body,omitempty"`
}

type CheckoutHandler struct {
	db      *sql.DB
	rdb     *redis.Client
	gateway GatewayClient
}

// fingerprintRequest builds a deterministic SHA-256 digest of the core checkout fields
func fingerprintRequest(userID string, in CheckoutInput) string {
	canonical := fmt.Sprintf("%s|%s|%d|%s", userID, in.ReservationID, in.AmountCents, in.PaymentMethod)
	sum := sha256.Sum256([]byte(canonical))
	return hex.EncodeToString(sum[:])
}

// HandleCheckout serves POST /v1/payments/checkout idempotently across stateless pods
func (h *CheckoutHandler) HandleCheckout(c *gin.Context) {
	ctx := c.Request.Context()
	userID := c.GetString("user_id") // populated by JWT auth middleware
	idempKey := c.GetHeader("Idempotency-Key")
	if idempKey == "" || len(idempKey) > 128 {
		c.JSON(http.StatusBadRequest, gin.H{"error": "Idempotency-Key header is required (max 128 chars)"})
		return
	}

	var in CheckoutInput
	if err := c.ShouldBindJSON(&in); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
		return
	}

	reqHash := fingerprintRequest(userID, in)
	redisKey := fmt.Sprintf("idemp:%s:%s", userID, idempKey)

	// STEP 1: Redis fast-path lookup (handles retries & double clicks in < 1ms)
	if raw, err := h.rdb.Get(ctx, redisKey).Bytes(); err == nil {
		var cached cachedIdempRecord
		if json.Unmarshal(raw, &cached) == nil {
			if cached.RequestHash != reqHash {
				c.JSON(http.StatusUnprocessableEntity, gin.H{"error": ErrIdempotencyMismatch.Error()})
				return
			}
			if cached.Status == "PROCESSING" {
				c.Header("Retry-After", "1")
				c.JSON(http.StatusConflict, gin.H{"error": ErrRequestInFlight.Error()})
				return
			}
			c.Header("X-Idempotent-Replayed", "true")
			c.Data(cached.ResponseCode, "application/json", cached.ResponseBody)
			return
		}
	}

	// STEP 2: Short-lived Redis lock (SET NX) to reject simultaneous double clicks
	processingJSON, _ := json.Marshal(cachedIdempRecord{RequestHash: reqHash, Status: "PROCESSING"})
	acquired, redisErr := h.rdb.SetNX(ctx, redisKey, processingJSON, 60*time.Second).Result()
	if redisErr == nil && !acquired {
		// Another concurrent request for the same key is executing right now
		c.Header("Retry-After", "1")
		c.JSON(http.StatusConflict, gin.H{"error": ErrRequestInFlight.Error()})
		return
	}

	// STEP 3: Claim idempotency key + initialize order & payment (INITIATED) in PostgreSQL
	orderID, paymentID, replayCode, replayBody, err := h.claimAndInitOrder(ctx, userID, idempKey, reqHash, in)
	if err != nil {
		switch {
		case errors.Is(err, ErrIdempotencyMismatch):
			c.JSON(http.StatusUnprocessableEntity, gin.H{"error": err.Error()})
		case errors.Is(err, ErrRequestInFlight):
			c.Header("Retry-After", "1")
			c.JSON(http.StatusConflict, gin.H{"error": err.Error()})
		default:
			// Release Redis lock if validation failed before reaching the gateway
			_ = h.rdb.Del(ctx, redisKey).Err()
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
		}
		return
	}

	// If PostgreSQL already has a COMPLETED response (e.g., after Redis restart/eviction),
	// replay it directly and re-warm the Redis cache.
	if len(replayBody) > 0 {
		h.cacheCompletedResponse(ctx, redisKey, reqHash, replayCode, replayBody)
		c.Header("X-Idempotent-Replayed", "true")
		c.Data(replayCode, "application/json", replayBody)
		return
	}

	// STEP 4: Invoke Payment Gateway STRICTLY OUTSIDE any database transaction
	gwCtx, cancel := context.WithTimeout(ctx, 8*time.Second)
	defer cancel()

	gwResp, err := ChargeWithRetry(gwCtx, h.gateway, ChargeRequest{
		OrderID:        orderID,
		AmountCents:    in.AmountCents,
		PaymentMethod:  in.PaymentMethod,
		IdempotencyKey: idempKey, // forward the same key to the Payment Gateway
	}, 3)
	if err != nil {
		// Permanent gateway decline -> mark FAILED; transient/timeout -> preserve state for safe retry/reconciliation
		if !errors.Is(err, ErrTransientGateway) {
			_ = h.markCheckoutFailed(ctx, userID, idempKey, orderID, paymentID)
			_ = h.rdb.Del(ctx, redisKey).Err()
			c.JSON(http.StatusPaymentRequired, gin.H{"error": "payment declined by payment provider"})
			return
		}
		c.Header("Retry-After", "2")
		c.JSON(http.StatusGatewayTimeout, gin.H{"error": "payment gateway timeout; retry safely with the same Idempotency-Key"})
		return
	}

	// STEP 5: Persist PENDING status + cached response in PostgreSQL & Redis (24h TTL)
	result := CheckoutResult{
		OrderID:     orderID,
		PaymentID:   paymentID,
		ProviderRef: gwResp.ProviderRef,
		PaymentURL:  gwResp.PaymentURL,
		Status:      StatusPending,
	}
	respBytes, _ := json.Marshal(result)

	if err := h.finalizePendingCheckout(ctx, userID, idempKey, paymentID, gwResp.ProviderRef, http.StatusCreated, respBytes); err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to persist payment status"})
		return
	}

	h.cacheCompletedResponse(ctx, redisKey, reqHash, http.StatusCreated, respBytes)
	c.Data(http.StatusCreated, "application/json", respBytes)
}

func (h *CheckoutHandler) claimAndInitOrder(
	ctx context.Context, userID, idempKey, reqHash string, in CheckoutInput,
) (orderID, paymentID string, replayCode int, replayBody []byte, err error) {
	tx, err := h.db.BeginTx(ctx, nil)
	if err != nil {
		return "", "", 0, nil, err
	}
	defer tx.Rollback()

	// 1. Atomically insert idempotency key record
	res, err := tx.ExecContext(ctx, `
		INSERT INTO idempotency_keys (key, user_id, request_hash, status, locked_until)
		VALUES ($1, $2, $3, 'PROCESSING', NOW() + INTERVAL '60 seconds')
		ON CONFLICT (user_id, key) DO NOTHING
	`, idempKey, userID, reqHash)
	if err != nil {
		return "", "", 0, nil, err
	}

	affected, _ := res.RowsAffected()
	if affected == 0 {
		// Key already exists in PostgreSQL -> lock row to inspect status & request hash
		var existingHash, status string
		var lockedUntil time.Time
		var code sql.NullInt32
		var body []byte

		err = tx.QueryRowContext(ctx, `
			SELECT request_hash, status, response_code, response_body, locked_until
			FROM idempotency_keys
			WHERE user_id = $1 AND key = $2
			FOR UPDATE
		`, userID, idempKey).Scan(&existingHash, &status, &code, &body, &lockedUntil)
		if err != nil {
			return "", "", 0, nil, err
		}

		// Payload fingerprint mismatch -> reject with 422 Unprocessable Entity
		if existingHash != reqHash {
			return "", "", 0, nil, ErrIdempotencyMismatch
		}
		// Already finished -> replay exact original response
		if status == "COMPLETED" && code.Valid {
			return "", "", int(code.Int32), body, nil
		}
		// Actively executing on another pod
		if status == "PROCESSING" && time.Now().Before(lockedUntil) {
			return "", "", 0, nil, ErrRequestInFlight
		}
		// Previous lock expired (pod crashed mid-flight) -> safely take over
		_, err = tx.ExecContext(ctx, `
			UPDATE idempotency_keys
			SET status = 'PROCESSING', locked_until = NOW() + INTERVAL '60 seconds'
			WHERE user_id = $1 AND key = $2
		`, userID, idempKey)
		if err != nil {
			return "", "", 0, nil, err
		}
	}

	// 2. Verify this user's reservation is still ACTIVE and unexpired
	var resvStatus string
	err = tx.QueryRowContext(ctx, `
		SELECT status
		FROM reservations
		WHERE id = $1 AND user_id = $2 AND expires_at > NOW()
		FOR UPDATE
	`, in.ReservationID, userID).Scan(&resvStatus)
	if errors.Is(err, sql.ErrNoRows) || resvStatus != "ACTIVE" {
		return "", "", 0, nil, errors.New("reservation not found, already paid, or expired")
	}
	if err != nil {
		return "", "", 0, nil, err
	}

	// 3. Create order (guarded by UNIQUE(reservation_id) and UNIQUE(user_id, idempotency_key))
	err = tx.QueryRowContext(ctx, `
		INSERT INTO orders (reservation_id, user_id, total_cents, status, idempotency_key)
		VALUES ($1, $2, $3, 'PENDING', $4)
		ON CONFLICT (user_id, idempotency_key) DO UPDATE
		    SET updated_at = orders.updated_at
		RETURNING id
	`, in.ReservationID, userID, in.AmountCents, idempKey).Scan(&orderID)
	if err != nil {
		var pgErr *pgconn.PgError
		if errors.As(err, &pgErr) && pgErr.Code == "23505" {
			return "", "", 0, nil, errors.New("reservation already has an active order under another idempotency key")
		}
		return "", "", 0, nil, err
	}

	// 4. Create or reuse INITIATED payment row for this order
	err = tx.QueryRowContext(ctx, `
		SELECT id FROM payments WHERE order_id = $1 AND status IN ('INITIATED', 'PENDING') LIMIT 1
	`, orderID).Scan(&paymentID)
	if errors.Is(err, sql.ErrNoRows) {
		err = tx.QueryRowContext(ctx, `
			INSERT INTO payments (order_id, amount_cents, status)
			VALUES ($1, $2, 'INITIATED')
			RETURNING id
		`, orderID, in.AmountCents).Scan(&paymentID)
	}
	if err != nil {
		return "", "", 0, nil, err
	}

	if err := tx.Commit(); err != nil {
		return "", "", 0, nil, err
	}
	return orderID, paymentID, 0, nil, nil
}

func (h *CheckoutHandler) finalizePendingCheckout(
	ctx context.Context, userID, idempKey, paymentID, providerRef string, code int, respBody []byte,
) error {
	tx, err := h.db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	// Guarded INITIATED -> PENDING state transition
	_, err = tx.ExecContext(ctx, `
		UPDATE payments
		SET provider_ref = $1, status = 'PENDING', updated_at = NOW()
		WHERE id = $2 AND status = 'INITIATED'
	`, providerRef, paymentID)
	if err != nil {
		return err
	}

	_, err = tx.ExecContext(ctx, `
		UPDATE idempotency_keys
		SET status = 'COMPLETED', response_code = $1, response_body = $2
		WHERE user_id = $3 AND key = $4
	`, code, respBody, userID, idempKey)
	if err != nil {
		return err
	}
	return tx.Commit()
}

func (h *CheckoutHandler) markCheckoutFailed(ctx context.Context, userID, idempKey, orderID, paymentID string) error {
	tx, err := h.db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	_, _ = tx.ExecContext(ctx, `UPDATE payments SET status = 'FAILED', updated_at = NOW() WHERE id = $1 AND status IN ('INITIATED', 'PENDING')`, paymentID)
	_, _ = tx.ExecContext(ctx, `UPDATE orders SET status = 'FAILED', updated_at = NOW() WHERE id = $1 AND status = 'PENDING'`, orderID)
	_, _ = tx.ExecContext(ctx, `DELETE FROM idempotency_keys WHERE user_id = $1 AND key = $2 AND status = 'PROCESSING'`, userID, idempKey)
	return tx.Commit()
}

func (h *CheckoutHandler) cacheCompletedResponse(ctx context.Context, redisKey, reqHash string, code int, body []byte) {
	payload, _ := json.Marshal(cachedIdempRecord{
		RequestHash:  reqHash,
		Status:       "COMPLETED",
		ResponseCode: code,
		ResponseBody: body,
	})
	_ = h.rdb.Set(ctx, redisKey, payload, 24*time.Hour).Err()
}
```

**Code Walkthrough (Idempotent Checkout Handler):**
1. **Payload Fingerprinting (`fingerprintRequest`)**: Computes a deterministic `SHA-256` hash across `user_id`, `reservation_id`, `amount_cents`, and `payment_method`. If a caller reuses the same `Idempotency-Key` with a different amount or reservation, both Redis and PostgreSQL immediately return `422 Unprocessable Entity`.
2. **Redis Fast-Path (`idemp:{user_id}:{idempotency_key}`)**: Absorbs double clicks and post-timeout retries in under 1ms without hitting PostgreSQL. If Redis experiences a failure (`redisErr != nil`) or cache eviction, execution seamlessly falls back to PostgreSQL `idempotency_keys`.
3. **Atomic PostgreSQL Claim (`claimAndInitOrder`)**: Uses atomic `INSERT ... ON CONFLICT DO NOTHING`. When a row already exists, `SELECT ... FOR UPDATE` inspects whether it is `COMPLETED` (replay cached response), actively `PROCESSING` before `locked_until` (`409 Conflict`), or abandoned by a crashed pod (`locked_until` passed) so the retry can safely resume execution.
4. **Decoupling DB Transactions from Gateway I/O**: `claimAndInitOrder` commits immediately before invoking `ChargeWithRetry`. Zero PostgreSQL connections or row locks are held while waiting for external Payment Gateway responses.
5. **End-to-End Key Forwarding**: Forwarding the identical `IdempotencyKey` to `gw.CreateCharge(...)` guarantees that even if our pod crashes right after the gateway charges the card (before `finalizePendingCheckout` commits), a subsequent retry receives the same `provider_ref` from the gateway with zero double-charging.

---

### 4. Payment Webhook Handler (Constant-Time HMAC-SHA256 + Replay Guard + Atomic Transition)

```go
package payment

import (
	"context"
	"crypto/hmac"
	"crypto/sha256"
	"database/sql"
	"encoding/hex"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"math"
	"net/http"
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
)

type WebhookPayload struct {
	EventID     string        `json:"event_id"`
	ProviderRef string        `json:"provider_ref"`
	Status      PaymentStatus `json:"status"` // PAID | FAILED | REFUNDED
	AmountCents int64         `json:"amount_cents"`
}

type WebhookHandler struct {
	db            *sql.DB
	webhookSecret []byte
	maxSkew       time.Duration // e.g., 5 * time.Minute
}

// verifySignature validates the timestamp replay window and constant-time HMAC-SHA256 digest
func (h *WebhookHandler) verifySignature(timestampHeader, sigHeader string, rawBody []byte) error {
	tsUnix, err := strconv.ParseInt(timestampHeader, 10, 64)
	if err != nil {
		return errors.New("invalid X-Webhook-Timestamp header")
	}

	// 1. Replay Attack Guard: reject payloads outside the allowed time skew (5 minutes)
	drift := time.Since(time.Unix(tsUnix, 0))
	if math.Abs(drift.Seconds()) > h.maxSkew.Seconds() {
		return errors.New("webhook timestamp outside allowed skew window (potential replay attack)")
	}

	// 2. Compute HMAC-SHA256 over "<timestamp>.<rawBody>" using webhookSecret
	mac := hmac.New(sha256.New, h.webhookSecret)
	mac.Write([]byte(timestampHeader))
	mac.Write([]byte("."))
	mac.Write(rawBody)
	expectedMAC := mac.Sum(nil)

	providedMAC, err := hex.DecodeString(sigHeader)
	if err != nil {
		return errors.New("invalid hex signature format")
	}

	// 3. Always use hmac.Equal (constant-time) to prevent timing side-channel attacks
	if !hmac.Equal(expectedMAC, providedMAC) {
		return errors.New("webhook HMAC signature mismatch")
	}
	return nil
}

// HandleWebhook processes POST /v1/webhooks/payment callbacks from the Payment Gateway
func (h *WebhookHandler) HandleWebhook(c *gin.Context) {
	// Read exact raw body bytes BEFORE JSON decoding (whitespace alters the HMAC!)
	rawBody, err := io.ReadAll(io.LimitReader(c.Request.Body, 1<<20)) // 1MB cap
	if err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "failed to read request body"})
		return
	}

	tsHeader := c.GetHeader("X-Webhook-Timestamp")
	sigHeader := c.GetHeader("X-Webhook-Signature")
	if err := h.verifySignature(tsHeader, sigHeader, rawBody); err != nil {
		c.JSON(http.StatusUnauthorized, gin.H{"error": err.Error()})
		return
	}

	var payload WebhookPayload
	if err := json.Unmarshal(rawBody, &payload); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid JSON payload"})
		return
	}

	if err := ApplyPaymentTransition(c.Request.Context(), h.db, payload.ProviderRef, payload.Status, payload.AmountCents); err != nil {
		if errors.Is(err, ErrInvalidTransition) {
			// Illegal transition (e.g., late FAILED webhook after PAID):
			// log anomaly and return 200 OK so the gateway stops retrying permanently
			c.JSON(http.StatusOK, gin.H{"status": "ignored_invalid_transition"})
			return
		}
		// Transient DB error -> return 500 so the gateway retries automatically
		c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to process webhook"})
		return
	}

	c.JSON(http.StatusOK, gin.H{"status": "processed"})
}

// ApplyPaymentTransition is shared by both WebhookHandler and ReconciliationWorker
// to guarantee atomic, idempotent state machine transitions in PostgreSQL.
func ApplyPaymentTransition(
	ctx context.Context, db *sql.DB, providerRef string, targetStatus PaymentStatus, expectedAmount int64,
) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	// 1. Lock the payment and order rows by UNIQUE provider_ref
	var paymentID, orderID, reservationID string
	var currentStatus PaymentStatus
	var amountCents int64

	err = tx.QueryRowContext(ctx, `
		SELECT p.id, p.order_id, o.reservation_id, p.status, p.amount_cents
		FROM payments p
		JOIN orders o ON o.id = p.order_id
		WHERE p.provider_ref = $1
		FOR UPDATE OF p, o
	`, providerRef).Scan(&paymentID, &orderID, &reservationID, &currentStatus, &amountCents)
	if err != nil {
		return fmt.Errorf("payment provider_ref=%s not found: %w", providerRef, err)
	}

	// Verify amount integrity when provided by the webhook (blocks partial-amount tampering)
	if expectedAmount > 0 && amountCents != expectedAmount {
		return fmt.Errorf("amount mismatch: db=%d, gateway=%d", amountCents, expectedAmount)
	}

	// 2. Idempotent duplicate check: already in target state -> clean no-op
	if currentStatus == targetStatus {
		return nil
	}

	// 3. Payment State Machine guard: reject backward or illegal transitions
	if !CanTransition(currentStatus, targetStatus) {
		return fmt.Errorf("%w: %s -> %s", ErrInvalidTransition, currentStatus, targetStatus)
	}

	// 4. Atomically update payments & orders
	_, err = tx.ExecContext(ctx, `
		UPDATE payments
		SET status = $1, updated_at = NOW()
		WHERE id = $2 AND status = $3
	`, targetStatus, paymentID, currentStatus)
	if err != nil {
		return err
	}

	_, err = tx.ExecContext(ctx, `
		UPDATE orders
		SET status = $1, updated_at = NOW()
		WHERE id = $2
	`, targetStatus, orderID)
	if err != nil {
		return err
	}

	// 5. On PAID, finalize the reservation and insert an outbox event for e-ticket issuance
	if targetStatus == StatusPaid {
		_, err = tx.ExecContext(ctx, `
			UPDATE reservations
			SET status = 'COMPLETED'
			WHERE id = $1 AND status = 'ACTIVE'
		`, reservationID)
		if err != nil {
			return err
		}

		outboxPayload, _ := json.Marshal(map[string]string{
			"order_id":       orderID,
			"reservation_id": reservationID,
			"provider_ref":   providerRef,
		})
		_, err = tx.ExecContext(ctx, `
			INSERT INTO outbox_events (aggregate_type, aggregate_id, event_type, payload, status)
			VALUES ('order', $1, 'order.paid', $2, 'PENDING')
		`, orderID, outboxPayload)
		if err != nil {
			return err
		}
	}

	return tx.Commit()
}
```

**Code Walkthrough (Webhook Handler & Atomic Transition):**
1. **Raw Body + Timestamp + `hmac.Equal` Verification**: The raw HTTP body is read up to a 1MB safety cap (`io.LimitReader`) before JSON parsing so whitespace or key reordering never invalidates the digest. Signing `<timestamp>.<rawBody>` and enforcing a 5-minute skew window blocks captured webhook replay attacks, while `hmac.Equal` prevents timing side-channel leaks.
2. **Duplicate & Concurrent Webhook Safety (`SELECT ... FOR UPDATE`)**: If the Payment Gateway delivers two identical `PAID` webhooks on the same millisecond, the second transaction waits behind the row lock, observes `currentStatus == targetStatus` (`PAID == PAID`), and exits cleanly with `200 OK`—never issuing duplicate e-tickets.
3. **Correct HTTP Codes for Illegal Transitions vs Transient Failures**: When a stale `FAILED` webhook arrives after `PAID`, `CanTransition` returns `ErrInvalidTransition`. The handler deliberately returns **`200 OK`** (after emitting a warning metric/log) so the gateway stops retrying an obsolete event, whereas transient DB errors return `500` to trigger gateway retry.
4. **Atomic Outbox Insertion**: Updating `payments`, `orders`, `reservations`, and inserting `order.paid` into `outbox_events` all commit in one ACID transaction (covered in depth in Chapter 10).

---

### 5. Payment Reconciliation Worker (Recovering Lost Webhooks)

```go
package payment

import (
	"context"
	"database/sql"
	"log"
	"time"
)

type ReconciliationWorker struct {
	db         *sql.DB
	gateway    GatewayClient
	interval   time.Duration // e.g., 2 * time.Minute
	staleAfter time.Duration // e.g., 3 * time.Minute since last updated_at
	batchSize  int           // e.g., 100 rows per cycle
}

// Start runs the scheduled payment reconciliation batch job on a ticker
func (w *ReconciliationWorker) Start(ctx context.Context) {
	ticker := time.NewTicker(w.interval)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			if err := w.reconcileBatch(ctx); err != nil {
				log.Printf("[reconcile] batch cycle error: %v", err)
			}
		}
	}
}

func (w *ReconciliationWorker) reconcileBatch(ctx context.Context) error {
	// 1. Fetch stale PENDING payments that have not received a webhook past staleAfter
	// Uses partial index idx_payments_pending_reconcile
	rows, err := w.db.QueryContext(ctx, `
		SELECT provider_ref, amount_cents
		FROM payments
		WHERE status = 'PENDING'
		  AND provider_ref IS NOT NULL
		  AND updated_at < NOW() - ($1 * INTERVAL '1 second')
		ORDER BY updated_at ASC
		LIMIT $2
	`, int(w.staleAfter.Seconds()), w.batchSize)
	if err != nil {
		return err
	}
	defer rows.Close()

	type pendingItem struct {
		providerRef string
		amountCents int64
	}
	var items []pendingItem
	for rows.Next() {
		var it pendingItem
		if err := rows.Scan(&it.providerRef, &it.amountCents); err != nil {
			return err
		}
		items = append(items, it)
	}
	if err := rows.Err(); err != nil {
		return err
	}

	// 2. Poll the Payment Gateway Settlement/Status API for each stale transaction
	for _, item := range items {
		pollCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
		gwStatus, err := w.gateway.GetChargeStatus(pollCtx, item.providerRef)
		cancel()
		if err != nil {
			log.Printf("[reconcile] gateway status check failed provider_ref=%s: %v", item.providerRef, err)
			continue
		}

		// Still genuinely awaiting user action at the gateway -> skip
		if gwStatus == StatusPending {
			continue
		}

		// 3. Gateway reports PAID / FAILED / REFUNDED (original webhook was lost!)
		// Reuse ApplyPaymentTransition for atomic, idempotent convergence
		if err := ApplyPaymentTransition(ctx, w.db, item.providerRef, gwStatus, item.amountCents); err != nil {
			log.Printf("[reconcile] failed transition provider_ref=%s -> %s: %v", item.providerRef, gwStatus, err)
			continue
		}
		log.Printf("[reconcile] successfully reconciled provider_ref=%s -> %s", item.providerRef, gwStatus)
	}

	return nil
}
```

**Code Walkthrough (Payment Reconciliation Worker):**
1. **Lock-Free Batch Scan Before Network I/O**: The worker reads up to `batchSize` (100) `PENDING` payments older than `staleAfter` (3 minutes) using the partial index `idx_payments_pending_reconcile` and closes the cursor before making any HTTP calls to the Payment Gateway.
2. **Single Convergent Transition Path**: When the gateway confirms `PAID` or `FAILED` (meaning the push webhook was lost), the worker calls **`ApplyPaymentTransition`**—the exact same atomic function used by `WebhookHandler`.
3. **Race-Safe Against Late Webhooks**: If the delayed webhook happens to arrive at the exact millisecond the reconciliation worker commits, `SELECT ... FOR UPDATE` inside `ApplyPaymentTransition` serializes both operations cleanly: the winner moves `PENDING -> PAID`, and the runner-up sees `PAID == PAID` and exits as an idempotent no-op without issuing duplicate tickets.

---

## 6. Trade-offs (Pros & Cons)

### Comparison Matrix of Payment Deduplication Layers

| Approach | Speed (Latency) | Crash / Failover Durability | Payload Mismatch Protection | Ideal Production Role |
| :--- | :--- | :--- | :--- | :--- |
| **Redis-Only (`SET NX`)** | Ultra-fast (< 1ms) | Vulnerable to data loss on restart/eviction | Requires manual hash storage | **Fast-path shield** in front of DB (never sole guard) |
| **PostgreSQL `idempotency_keys` + `UNIQUE` Constraints** | Fast (2–8ms) | Full ACID durability (Source of Truth) | Full (`request_hash` + `422`) | **Primary integrity boundary** across all pods |
| **Gateway-Side Idempotency Only** | Slow (300ms–1.5s per retry) | Depends on third-party key retention window | Varies by vendor | **Downstream safety layer** during network retries |
| **Layered Redis + PostgreSQL + Gateway Key + Reconciliation** | Optimal (< 1ms on cached retries) | Very high (*defense in depth*) | Full end-to-end | **Production standard for ticketing payments** |

### Pros
- **Zero Double Charges on Timeouts & Retries**: Buyers can safely retry after 4G drops or double-taps without ever being billed twice.
- **Tamper-Proof & Replay-Resistant Webhooks**: Constant-time HMAC-SHA256 verification plus a 5-minute timestamp window defeats forged or replayed payment callbacks.
- **Self-Healing Against Lost Webhooks**: The scheduled *Payment Reconciliation Worker* ensures charged buyers never lose their tickets simply because a webhook was dropped.
- **Deterministic State Machine**: Prevents status regressions from out-of-order asynchronous notifications.

### Cons
- **Key Lifecycle & Storage Management**: The `idempotency_keys` table grows continuously unless pruned via daily retention cleanup or time-based partitioning (e.g., 24–72 hour retention after `COMPLETED`).
- **Strict Client-Server Contract**: Frontend and mobile apps must generate a new `Idempotency-Key` **only for a new checkout intent**, while faithfully reusing the same key across retries of that intent.
- **Gateway API Rate-Limit Overhead During Reconciliation**: If thousands of payments stall in `PENDING` during an incident, the reconciliation worker must batch and rate-limit its polling calls to avoid `429` throttling from the Payment Gateway.

---

## 7. When to Use vs When to Avoid

### When to Use
- **Mandatory for all financial mutation and asset-issuance endpoints**: Payment checkout (`POST /v1/payments/checkout`), refunds, order creation, and incoming Payment Gateway webhooks.
- **Mandatory across every external network boundary**: Any HTTP call to a Payment Gateway, banking rail, or voucher issuer where a network timeout leaves the remote outcome ambiguous.
- **Mandatory to pair with a Reconciliation Worker** for every asynchronous payment rail (Virtual Accounts, QRIS, e-wallets, 3DS credit cards) that depends on webhooks for final settlement.

### When to Avoid
- **Do not attach `idempotency_keys` tables to read-only `GET` endpoints**: Reads are inherently idempotent and only require standard caching.
- **Do not reuse one static `Idempotency-Key` across distinct payment attempts by the same user**: If a card charge is permanently declined (`FAILED`) and the buyer switches to another payment method (e.g., e-wallet), the client **must** generate a fresh `Idempotency-Key` so the new attempt does not collide with `422 Unprocessable Entity` or the previous failure.
- **Do not run Payment Reconciliation too aggressively (e.g., every 5 seconds with zero `staleAfter` buffer)**: Transactions that are only 10 seconds old are normally still awaiting OTP entry or QR code scanning; polling prematurely wastes Payment Gateway API quotas.

---

## 8. Key Observability Metrics (Monitoring Dashboard)

1. **`payment_idempotency_replayed_total` (Counter, label: `source=redis|postgres`)**: Counts duplicate checkout requests safely served from cached responses. Sudden spikes signal degraded client networks, slow checkout latencies, or a frontend button not disabled during loading.
2. **`payment_idempotency_conflicts_total` (Counter, label: `reason=in_flight_409|payload_mismatch_422`)**: Any non-zero rise in `payload_mismatch_422` strongly indicates a frontend/mobile bug reusing an `Idempotency-Key` across different orders.
3. **`payment_webhook_verification_failed_total` (Counter, label: `reason=invalid_hmac|expired_timestamp`)**: Immediate signal of webhook spoofing attempts, server NTP clock drift, or an unsynchronized webhook secret rotation.
4. **`payment_state_invalid_transitions_total` (Counter, label: `from_status, to_status`)**: Tracks how often delayed or out-of-order webhooks attempt illegal state regressions (such as `PAID -> FAILED`).
5. **`payment_reconciliation_recovered_total` (Counter, label: `target_status=PAID|FAILED`)**: Counts payments rescued by the *Reconciliation Worker* after missing webhooks. If this exceeds ~1% of payment volume, immediately audit webhook ingress, WAF rules, or Payment Gateway delivery health.
6. **`payment_pending_age_seconds` (Histogram / p95 Gauge)**: Measures how long payments remain in `PENDING`. Rising p95 age provides early warning of settlement delays or stalled webhook queues before reservations expire.

---

## 9. Real-World Case Studies

### A. Double-Charge Storm During a Mobile 4G Flash-Sale Checkout Spike
- **Failure Scenario**: During a 5,000-ticket concert launch, Payment Gateway API latency surged from 350ms to 4.2 seconds. The mobile app enforced a 3-second HTTP timeout with 2 automatic retries and no `Idempotency-Key` header. Within the first 6 minutes, 184 buyers were billed 2 to 3 times on their credit cards and e-wallets.
- **Root Cause**: The backend treated each retried `POST` as a brand-new checkout, lacked `idempotency_keys` persistence, and did not forward an idempotency key to the Payment Gateway.
- **Fix**: Introduced client-generated UUIDv4 `Idempotency-Key` headers (minted once per checkout screen session) + SHA-256 payload fingerprinting, Redis fast-path `idemp:{user_id}:{idempotency_key}`, PostgreSQL `UNIQUE (user_id, idempotency_key)` & `UNIQUE (reservation_id)` constraints, and downstream key forwarding to the Payment Gateway. Double charges dropped to **0** on subsequent events despite ~4% mobile timeout rates.

### B. Lost Webhooks After a WAF Rule Update Caused Paid Tickets to Expire
- **Failure Scenario**: Infrastructure engineers tightened Web Application Firewall (WAF) rules 30 minutes before a major concert drop and inadvertently blocked a newly added Payment Gateway egress IP range for 14 minutes. A total of 312 buyers completed payment via Virtual Account/QRIS, but `payment.paid` webhooks received `403` errors and did not redeliver before the 10-minute reservation sweeper (Chapter 07) expired their bookings.
- **Root Cause**: The platform relied 100% on push webhooks with no pull-based reconciliation worker and no gateway status check prior to expiring active checkouts.
- **Fix**: Deployed the scheduled **Payment Reconciliation Worker** every 2 minutes (`staleAfter = 3 minutes`) polling the Payment Gateway Settlement API and converging via `ApplyPaymentTransition`, paired with Chapter 07's pre-expiration guard so `PENDING` transactions are verified before stock is returned.

### C. Out-of-Order Webhook Overwriting a `PAID` Order Back to `FAILED`
- **Failure Scenario**: A buyer retried a payment flow after an initial 3DS timeout, or a delayed `EXPIRED` webhook arrived from the gateway queue 4 minutes after `PAID` had already been processed. Legacy webhook handler code blindly ran `UPDATE payments SET status = $1 WHERE provider_ref = $2` without inspecting the current status.
- **Root Cause**: Absence of a Payment State Machine guard in application logic and SQL allowed terminal `PAID` records to regress to `FAILED`.
- **Fix**: Enforced `CanTransition(currentStatus, targetStatus)` plus `WHERE id = $2 AND status = $3` inside `FOR UPDATE` transactions. Illegal transitions are rejected, counted via `payment_state_invalid_transitions_total`, and acknowledged with `200 OK` so the gateway ceases redelivery.

---

## 10. Production Gotchas

1. **Comparing HMAC Signatures Using Standard `==`**:
   Standard string equality (`==`) short-circuits on the first mismatched byte, leaking timing differences (*timing side-channel attack*) that attackers can exploit to forge HMAC digests incrementally.  
   *Mitigation*: Always use `hmac.Equal(expectedMAC, providedMAC)` from Go's `crypto/hmac` package.
2. **Computing HMAC Over Re-Marshaled JSON Instead of the Raw Request Body**:
   Unmarshaling into a Go struct and marshaling back changes key order, whitespace, and unicode escaping, causing legitimate webhooks to fail signature verification.  
   *Mitigation*: Read the exact raw bytes from `c.Request.Body` (bounded by `io.LimitReader`) before calling `json.Unmarshal`.
3. **Calling the Payment Gateway Inside a PostgreSQL Transaction**:
   Opening `db.BeginTx`, locking `reservations`/`orders`, and waiting 3 seconds for a Payment Gateway HTTP response holds PgBouncer slots hostage and triggers connection pool exhaustion during flash sales.  
   *Mitigation*: Commit `INITIATED` + `idempotency_keys (PROCESSING)` in a sub-5ms transaction, call the gateway outside the transaction, then persist `PENDING` + `COMPLETED` in a separate short transaction.
4. **Relying Solely on Redis Without `idempotency_keys` and PostgreSQL `UNIQUE` Constraints**:
   If Redis fails over, restarts, or evicts keys under memory pressure (LRU), deduplication state vanishes and retries immediately trigger double charges.  
   *Mitigation*: Treat Redis strictly as a fast-path accelerator; enforce `idempotency_keys` and PostgreSQL `UNIQUE` constraints as the authoritative source of truth.
5. **Returning `422` or `500` on Duplicate Webhook Deliveries**:
   If a second `PAID` webhook receives a `400` or `500` error, the Payment Gateway treats delivery as failed and keeps retrying aggressively for 24–72 hours.  
   *Mitigation*: Treat duplicate webhooks (`currentStatus == targetStatus`) as **idempotent success (`200 OK`)**.
6. **Failing to Scope `Idempotency-Key` by `user_id` or Skipping `request_hash` Validation**:
   Global keys without `user_id` risk cross-user data leakage if keys are guessable; omitting `request_hash` lets a buggy client accidentally receive another order's payment details.  
   *Mitigation*: Always key on `(user_id, key)` in PostgreSQL (`idemp:{user_id}:{idempotency_key}` in Redis) and validate the SHA-256 payload digest (`422 Unprocessable Entity` on mismatch).
7. **Letting `idempotency_keys` Grow Unbounded Without Retention Cleanup**:
   Retaining millions of JSONB `response_body` rows forever causes table bloat and degrades PostgreSQL index performance.  
   *Mitigation*: Run a daily cleanup job (or time-based partitioning) to prune `COMPLETED` `idempotency_keys` rows older than 24–72 hours.

---

## 11. Key Takeaways

1. **Idempotency Is Non-Negotiable for Ticket Payments**: Require an `Idempotency-Key` header paired with a SHA-256 payload fingerprint (`422 Unprocessable Entity` on payload mismatch, `409 Conflict` while in-flight, and cached replay once completed) so client timeouts and retries never cause double charges.
2. **Enforce Defense in Depth Across Redis, PostgreSQL, and the Gateway**: Redis `idemp:{user_id}:{idempotency_key}` absorbs retries in < 1ms, PostgreSQL `idempotency_keys` + `UNIQUE (user_id, idempotency_key)` + `UNIQUE (reservation_id)` + `UNIQUE (provider_ref)` preserve absolute integrity if Redis fails, and forwarding the same `Idempotency-Key` downstream protects the Payment Gateway side.
3. **Lock Transitions with a Payment State Machine**: Allow only forward transitions along `INITIATED -> PENDING -> PAID | FAILED | REFUNDED`; explicitly block backward or illegal transitions such as `PAID -> FAILED` caused by delayed or out-of-order webhooks.
4. **Authenticate Webhooks & Close the Lost-Webhook Gap**: Verify every webhook using constant-time **HMAC-SHA256** (`hmac.Equal`) over the raw body plus a timestamp replay window, and run a scheduled **Payment Reconciliation Worker** polling the Payment Gateway Settlement API through the exact same idempotent transition function.
5. **Interview Takeaway**: *"To prevent double charges and payment anomalies in a high-throughput ticketing system, I pair `Idempotency-Key` headers and SHA-256 payload fingerprinting with a Redis fast-path (`idemp:{user_id}:{key}`) backed by PostgreSQL `UNIQUE` constraints as the source of truth, execute Payment Gateway calls outside database transactions using exponential backoff + jitter with the same idempotency key, enforce forward-only transitions via a Payment State Machine (`INITIATED -> PENDING -> PAID | FAILED | REFUNDED`), authenticate webhooks with constant-time HMAC-SHA256 (`hmac.Equal`) plus a replay window, and recover dropped webhooks through a scheduled Payment Reconciliation Worker."*

---

**Chapter Navigation:**
- Previous Chapter: [07. Ticket Reservation & Expiration](../07-ticket-reservation-and-expiration/README.en.md)
- Next Chapter: [09. Seat Selection & Seat Locking](../09-seat-selection-and-locking/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
