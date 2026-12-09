# 14. Production System Design Case Study: High-Throughput Ticketing Platform

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

This chapter synthesizes every component from Chapters 01 through 13 into a single end-to-end **Production System Design Blueprint** ready to serve as a production architecture reference or a senior-level system design review document.

**Anchor Scenario:**
**A platform sells 5,000 concert tickets (a mix of General Admission & VIP Numbered Seats such as seat `A1`). A total of 100,000 concurrent users hit the application simultaneously when sales open (`T = 00:00:00`).**

---

## 1. Problem Statement & Capacity Estimates

### 1.1 Functional Requirements
1. **Event & Inventory Browsing**: Buyers browse concert details, ticket tiers (General Admission and VIP Numbered Seats), and live seat-map availability.
2. **Virtual Waiting Room**: During the flash-sale surge, buyers enter an ordered virtual queue and are admitted at a controlled rate using cryptographically signed admission tokens.
3. **Ticket Reservation (10-Minute TTL)**:
   - *General Admission (GA)*: Buyers reserve 1–4 tickets per transaction without picking seat numbers.
   - *VIP Numbered Seats*: Buyers select specific seats (e.g., `A1`, `A2`) locked exclusively for **10 minutes**.
4. **Idempotent Payment & Settlement**: Buyers complete payment before the 10-minute TTL expires via an external Payment Gateway; ticket status transitions from `RESERVED` to `PAID` via a cryptographically verified webhook.
5. **Automatic Expiration & Release**: If payment is not completed within 10 minutes or fails, the reservation transitions to `EXPIRED` and the stock/seat automatically returns to `AVAILABLE`.

### 1.2 Non-Functional Requirements & SLOs
- **Strict Inventory Consistency (Zero Overselling & Zero Double-Booking)**: Total sold tickets must never exceed `5,000` (`CHECK (available_stock >= 0)`), and a numbered seat such as `A1` can have at most one rightful owner (`UNIQUE (event_id, seat_code)`).
- **Zero Double-Charge**: Network timeout retries or rapid double-clicks must never charge a buyer's card more than once (`Idempotency-Key` + DB `UNIQUE`).
- **Latency Targets**:
  - `GET /v1/events/:event_id` (edge/cache hit): P99 < 50 ms
  - `POST /v1/waiting-room/join` & status polling: P99 < 80 ms
  - `POST /v1/events/:event_id/reservations`: P99 < 250 ms
  - `POST /v1/webhooks/payments` (fast ack): P99 < 100 ms
- **Availability**: >= 99.95% during active sale windows; failures in non-critical components (email/PDF generation) must never block checkout.

### 1.3 Back-of-the-Envelope Capacity Estimates

**Target Inventory Composition:**
- Total inventory: **5,000 tickets** = **4,000 General Admission** (2 tiers: `FESTIVAL-A` 2,500, `FESTIVAL-B` 1,500) + **1,000 VIP Numbered Seats** (e.g., 50 rows x 20 seats, including `A1`).
- Contention ratio: `100,000 users / 5,000 tickets = 20:1` (95% of buyers will not secure a ticket and must be handled via graceful fast-fail without exhausting PostgreSQL).

**Traffic & Infrastructure Sizing Estimates:**

| Capacity Dimension | Estimation Formula / Assumptions | Design Target | Architectural Implication |
| :--- | :--- | :--- | :--- |
| **Peak Edge Burst RPS (`T = 00:00:00`)** | 100,000 users load the page + hit *Join Queue* within a 2–3s window (~1.5 req/user) | **50,000 – 75,000 RPS** | Static assets and event catalog must be served by CDN + Nginx cache; direct DB traffic would collapse immediately. |
| **Waiting Room Polling RPS** | ~90,000 queued users polling every 5 seconds (with ±1.5s jitter) | **~18,000 RPS** | Must be served strictly from Redis (`ZSCORE`/`ZRANK`) with 0 PostgreSQL queries. |
| **Waiting Room Admission Rate** | Controlled release of **500 – 1,000 users/sec** into the reservation path | **~1,000 admitted/sec** | Caps active write concurrency hitting the transactional tier so PostgreSQL remains healthy. |
| **Peak Reservation Write RPS** | ~1,000 admitted/sec x 2 attempts (including seat conflicts & retries) | **~2,000 RPS** (Redis pre-filter) -> **~600 – 1,000 effective TPS** at PostgreSQL | Redis Lua pre-filtering rejects requests once stock hits 0 so PostgreSQL only processes valid candidates. |
| **Redis Operations/sec & RAM** | Rate limit + Waiting Room + Stock/Seat Lua + Cache reads (~70k edge + 18k poll + 2k write) | **120,000 – 180,000 ops/s**; working set **< 512 MB** (provision 4 GB+ for headroom) | Separate **Redis Cache** (`allkeys-lru`) from **Redis Coordination** (`noeviction`), both Multi-AZ HA. |
| **RabbitMQ Throughput** | 5,000–8,000 reservations (including failed/expired) + orders + webhooks + outbox over ~5–15 min | Peak **1,500 – 3,000 msg/s** (much lower sustained average) | A 3-node RabbitMQ cluster with Quorum Queues provides >10x safety margin. |
| **PostgreSQL TPS & Storage** | Peak **1,000 – 1,500 write TPS**; 1 event = ~10k reservations + 6k orders + 6k payments + 20k outbox (~15–25 MB/event; 100 events/yr ~2–3 GB + indexes ~10 GB) | Primary **16 vCPU / 64 GB RAM NVMe** + 2 Read Replicas + PgBouncer (100–150 server conns) | The bottleneck is never disk capacity—it is row-lock contention and active backend connections. |
| **Stateless Go (Gin) Pods** | 1 Go pod (2 vCPU, 2 GB RAM) sustains ~1,500–2,500 HTTP + Redis RPS | **20 – 30 pods** (pre-warmed before T=0) for API + **8 – 12 pods** for Workers | Pre-scaling before `T = 00:00:00` is mandatory because reactive HPA cannot absorb a 2-second burst. |

---

## 2. End-to-End System Architecture

The architecture cleanly separates **Edge Traffic Shaping**, **Stateless API + Redis Fast Path**, **Asynchronous Message Queue & Workers**, and the **ACID Relational Source of Truth**.

### 2.1 Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    C["Client Web & Mobile (100k Users)"] --> CDN["CDN & Edge Cache"]
    CDN --> NGINX["Nginx Load Balancer (HA Active-Active)"]
    NGINX --> RL["Rate Limiter (Token Bucket Lua)"]
    RL --> WR["Virtual Waiting Room (Admission Control)"]
    WR --> API["Go / Gin API Cluster (Stateless 20-30 Pods)"]

    API <--> RC["Redis Cache Cluster (allkeys-lru)"]
    API <--> RCO["Redis Coordination Cluster (noeviction: Stock, Seat Lock, Queue, Idemp)"]
    API --> RMQ["RabbitMQ 3-Node Cluster (Orders, Reservations TTL+DLX, Webhooks, DLX)"]
    API --> PGB["PgBouncer Pool (Transaction Mode)"]

    RMQ --> W1["Order & Outbox Worker Pool"]
    RMQ --> W2["Expiration Worker Pool"]
    RMQ --> W3["Webhook & Reconciliation Worker Pool"]

    W1 --> PGB
    W2 --> PGB
    W2 <--> RCO
    W3 --> PGB

    PGB --> PGP["PostgreSQL Primary (ACID Source of Truth)"]
    PGP -. "Streaming Replication" .-> PGR["PostgreSQL Read Replicas"]
    API -. "Read-Only Catalog Miss" .-> PGR

    API -- "Outbound Checkout (Timeout + CB)" --> PGW["External Payment Gateway"]
    W3 -- "Reconciliation Poll" --> PGW
    PGW -- "Signed HTTPS Webhook (HMAC-SHA256)" --> NGINX
```

### 2.2 Architecture Diagram (ASCII Companion)

```text
[Client: 100k Concurrent Users]
             |
             v
    +------------------+
    |  CDN / Edge WAF  |  <-- Static assets, event page shell, DDoS filtering
    +------------------+
             |
             v
    +------------------+
    | Nginx LB (HA)    |  <-- TLS termination, least_conn, IP coarse limit, keepalive
    +------------------+
             |
             v
    +------------------+     +--------------------------------------------------+
    |  Rate Limiter    |<--->| Redis Coordination (noeviction, Sentinel/Cluster)|
    |  & Waiting Room  |     | - ratelimit:user:{uid}   - stock:tier:{tid}      |
    +------------------+     | - queue:waiting:{eid}    - lock:seat:{eid}:{code}|
             |               | - idemp:{uid}:{key}                              |
             | (Admitted     +--------------------------------------------------+
             |  Token)                               ^
             v                                       |
    +------------------+     +-----------------------+--------------------------+
    | Go/Gin API Pods  |<--->| Redis Cache (allkeys-lru): event & seatmap cache |
    | (Stateless x25)  |     +--------------------------------------------------+
    +------------------+
       |      |      |
       |      |      +------(Outbound HTTPS: Timeout + Circuit Breaker)------+
       |      |                                                              |
       |      v                                                              v
       |   +------------------------------------+                  +-------------------+
       |   | RabbitMQ 3-Node (Quorum Queues)    |                  | Payment Gateway   |
       |   | - ticketing.orders                 |                  | (Midtrans/Xendit/ |
       |   | - ticketing.reservations (TTL+DLX) |                  |  Stripe)          |
       |   | - ticketing.webhooks               |                  +-------------------+
       |   | - ticketing.dlx (*.dlq)            |                            |
       |   +------------------------------------+                            |
       |             |                                                       |
       |             v                                    (Async Signed HMAC Webhook)
       |   +------------------------------------+                            |
       |   | Go Worker Pools (Manual Ack + QoS) |<---------------------------+
       |   | - Expiration | Webhook | Outbox    |       (via Nginx -> API Fast Ack)
       |   +------------------------------------+
       |             |
       v             v
    +-------------------------------------------+
    | PgBouncer (HA, Transaction Pooling Mode)  |
    +-------------------------------------------+
             |                         |
             v                         v
    +------------------+      +----------------------+
    | PostgreSQL       |----->| PostgreSQL Read      |
    | Primary (ACID)   | repl | Replicas (x2)        |
    +------------------+      +----------------------+
```

### 2.3 End-to-End Go (Gin) Layer Wiring Summary

The snippet below illustrates how the stateless Go + Gin router wires `Middleware -> Handler -> Service -> Repository` across every infrastructure dependency:

```go
package main

import (
	"context"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/jackc/pgx/v5/pgxpool"
	"github.com/redis/go-redis/v9"
	amqp "github.com/rabbitmq/amqp091-go"
)

func buildRouter(
	dbPrimary *pgxpool.Pool,
	dbReplica *pgxpool.Pool,
	redisCoord *redis.Client,
	redisCache *redis.Client,
	amqpCh *amqp.Channel,
	mw MiddlewareSet,
	h HandlerSet,
) *gin.Engine {
	r := gin.New()
	r.Use(gin.Recovery(), mw.OpenTelemetryTrace(), mw.PrometheusMetrics())

	v1 := r.Group("/v1")
	{
		// 1. Read-heavy catalog & seat map (Redis Cache -> PG Read Replica)
		v1.GET("/events/:event_id", mw.IPRateLimit(100, time.Second), h.Event.GetEvent)
		v1.GET("/events/:event_id/seats", mw.IPRateLimit(60, time.Second), h.Event.GetSeatMap)

		// 2. Waiting room endpoints (pure Redis ZSET, zero PostgreSQL hit)
		wr := v1.Group("/waiting-room", mw.JWTAuth(), mw.UserTokenBucket(redisCoord, 5, time.Second))
		wr.POST("/:event_id/join", h.WaitingRoom.Join)
		wr.GET("/:event_id/status", h.WaitingRoom.Status)

		// 3. Admission-protected transactional write paths
		admitted := v1.Group("/", mw.JWTAuth(), mw.RequireAdmissionToken(redisCoord))
		{
			admitted.POST("/events/:event_id/reservations",
				mw.UserTokenBucket(redisCoord, 2, time.Second),
				h.Reservation.Create, // Redis Lua pre-filter -> PG Primary Tx -> RabbitMQ delayed TTL
			)
			admitted.POST("/orders",
				mw.RequireIdempotencyKey(redisCoord, dbPrimary),
				h.Order.Checkout, // PG Primary Tx -> Outbound Payment Gateway (outside Tx)
			)
			admitted.GET("/orders/:order_id", h.Order.GetStatus)
		}

		// 4. Inbound signed Payment Gateway webhook (no JWT, strict HMAC-SHA256 + fast 200 OK)
		v1.POST("/webhooks/payments",
			mw.VerifyHMACSignature(5*time.Minute),
			h.Webhook.IngestToRabbitMQ(amqpCh), // Publish to ticketing.webhooks -> 200 OK
		)
	}

	// Health & readiness probes for Kubernetes/Nginx
	r.GET("/healthz", func(c *gin.Context) { c.Status(http.StatusOK) })
	r.GET("/readyz", h.Health.CheckDeps(dbPrimary, redisCoord, amqpCh))
	return r
}
```

**Code Walkthrough:**
1. **Global Observability Middleware**: `OpenTelemetryTrace()` extracts the W3C `traceparent` header from Nginx, and `PrometheusMetrics()` records per-route latency histograms before any handler executes.
2. **Strict Read vs. Write Isolation**: `GET /events/:event_id` hits only `redisCache` and `dbReplica`, whereas the `admitted` route group enforces both `JWTAuth` and `RequireAdmissionToken` so non-admitted buyers are rejected in memory without touching PostgreSQL Primary.
3. **Checkout Idempotency Guard**: `RequireIdempotencyKey` intercepts `POST /orders` at the router boundary using Redis `idemp:{user_id}:{key}` backed by PostgreSQL `idempotency_keys` to guarantee safe replays after client timeouts.
4. **Isolated Fast-Ack Webhook**: `POST /webhooks/payments` bypasses user JWTs, validates `HMAC-SHA256` with a 5-minute replay window, publishes the raw event to RabbitMQ, and immediately returns `200 OK`.

---

## 3. Complete PostgreSQL Database Schema & Indexing

PostgreSQL Primary is the **sole authoritative source of truth**. All 8 canonical tables enforce strict database-level constraints so business invariants hold even under application bugs or Redis failover.

### 3.1 Full DDL for All 8 Canonical Tables

```sql
-- 1. Events
CREATE TABLE events (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name          VARCHAR(255) NOT NULL,
    venue         VARCHAR(255) NOT NULL,
    starts_at     TIMESTAMPTZ  NOT NULL,
    sale_opens_at TIMESTAMPTZ  NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- 2. Ticket Tiers (GA & VIP stock source of truth)
CREATE TABLE ticket_tiers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        UUID         NOT NULL REFERENCES events(id) ON DELETE RESTRICT,
    name            VARCHAR(100) NOT NULL, -- e.g. 'FESTIVAL-A', 'VIP-FRONT'
    price_cents     BIGINT       NOT NULL CHECK (price_cents >= 0),
    total_stock     INT          NOT NULL CHECK (total_stock >= 0),
    available_stock INT          NOT NULL CHECK (available_stock >= 0 AND available_stock <= total_stock),
    version         BIGINT       NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (event_id, name)
);

-- 3. Reservations (10-minute default TTL)
CREATE TABLE reservations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id   UUID        NOT NULL REFERENCES events(id),
    tier_id    UUID        NOT NULL REFERENCES ticket_tiers(id),
    user_id    UUID        NOT NULL,
    quantity   INT         NOT NULL CHECK (quantity > 0 AND quantity <= 4),
    status     VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'
                   CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '10 minutes'),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. Seats (Numbered VIP seats such as A1)
CREATE TABLE seats (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id       UUID        NOT NULL REFERENCES events(id),
    tier_id        UUID        NOT NULL REFERENCES ticket_tiers(id),
    seat_code      VARCHAR(20) NOT NULL, -- e.g. 'A1', 'A2'
    status         VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE'
                       CHECK (status IN ('AVAILABLE', 'RESERVED', 'PAID')),
    reserved_by    UUID        NULL,
    reservation_id UUID        NULL REFERENCES reservations(id),
    reserved_until TIMESTAMPTZ NULL,
    version        BIGINT      NOT NULL DEFAULT 0,
    UNIQUE (event_id, seat_code)
);

-- 5. Orders (1-to-1 with reservation, deduplicated per user + idempotency_key)
CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID         NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID         NOT NULL,
    total_cents     BIGINT       NOT NULL CHECK (total_cents >= 0),
    status          VARCHAR(30)  NOT NULL DEFAULT 'PENDING_PAYMENT'
                        CHECK (status IN (
                            'PENDING_PAYMENT', 'PAID', 'FAILED', 'EXPIRED',
                            'LATE_PAYMENT_NEEDS_REFUND', 'REFUNDED'
                        )),
    idempotency_key VARCHAR(128) NOT NULL,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, idempotency_key)
);

-- 6. Payments (Authoritative payment state machine)
CREATE TABLE payments (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id     UUID         NOT NULL REFERENCES orders(id),
    provider_ref VARCHAR(128) NOT NULL UNIQUE, -- External gateway transaction ID
    amount_cents BIGINT       NOT NULL CHECK (amount_cents >= 0),
    status       VARCHAR(20)  NOT NULL DEFAULT 'INITIATED'
                     CHECK (status IN ('INITIATED', 'PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- 7. Idempotency Keys (Durable request deduplication & response replay)
CREATE TABLE idempotency_keys (
    key           VARCHAR(128) NOT NULL,
    user_id       UUID         NOT NULL,
    request_hash  CHAR(64)     NOT NULL, -- SHA-256 hex digest of canonical payload
    status        VARCHAR(20)  NOT NULL DEFAULT 'IN_PROGRESS'
                      CHECK (status IN ('IN_PROGRESS', 'COMPLETED', 'FAILED')),
    response_code INT          NULL,
    response_body JSONB        NULL,
    locked_until  TIMESTAMPTZ  NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, key)
);

-- 8. Outbox Events (Transactional Outbox Pattern for reliable RabbitMQ publishing)
CREATE TABLE outbox_events (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(50)  NOT NULL, -- e.g. 'ORDER', 'RESERVATION'
    aggregate_id   UUID         NOT NULL,
    event_type     VARCHAR(100) NOT NULL, -- e.g. 'order.paid', 'reservation.expired'
    payload        JSONB        NOT NULL,
    status         VARCHAR(20)  NOT NULL DEFAULT 'PENDING'
                       CHECK (status IN ('PENDING', 'PUBLISHED', 'FAILED')),
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    published_at   TIMESTAMPTZ  NULL
);
```

### 3.2 Composite & Partial Indexing Strategy

```sql
-- Fast tier lookup per event (catalog read)
CREATE INDEX idx_ticket_tiers_event_id ON ticket_tiers (event_id);

-- Seat map rendering & filtering available seats per tier
CREATE INDEX idx_seats_event_tier_status ON seats (event_id, tier_id, status);

-- Fast release of numbered seats when a reservation expires
CREATE INDEX idx_seats_reservation_id ON seats (reservation_id)
    WHERE reservation_id IS NOT NULL;

-- Partial index for fallback expiration sweeper (scans ONLY ACTIVE rows!)
CREATE INDEX idx_reservations_active_expires_at ON reservations (expires_at)
    WHERE status = 'ACTIVE';

-- User order & reservation history lookups
CREATE INDEX idx_reservations_user_created ON reservations (user_id, created_at DESC);
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);

-- Reconciliation worker: locate stuck PENDING payments older than 5 minutes
CREATE INDEX idx_payments_pending_created ON payments (created_at)
    WHERE status IN ('INITIATED', 'PENDING');

-- Lookup payments by order_id
CREATE INDEX idx_payments_order_id ON payments (order_id);

-- Outbox relay worker: scan ONLY PENDING events without full-table scans
CREATE INDEX idx_outbox_pending_created ON outbox_events (created_at)
    WHERE status = 'PENDING';

-- Cleanup job for expired idempotency_keys (> 24 hours)
CREATE INDEX idx_idempotency_created_at ON idempotency_keys (created_at);
```

**Why Partial Indexes Matter Here:**
In a ticketing system, >99% of rows in `reservations` and `outbox_events` quickly settle into terminal states (`COMPLETED`, `EXPIRED`, `PUBLISHED`). By using **Partial Indexes** (`WHERE status = 'ACTIVE'` and `WHERE status = 'PENDING'`), the B-Tree remains tiny (only hundreds or thousands of live entries), stays hot in PostgreSQL `shared_buffers`, and keeps sweeper/relay queries under 5 ms even with millions of historical rows.

---

## 4. Core REST API Endpoints

### 4.1 Endpoint Contract Table

| Method & Path | Auth & Required Headers | Description | Target Layer |
| :--- | :--- | :--- | :--- |
| `GET /v1/events/:event_id` | Public (optional JWT) | Event metadata & tier availability summary | CDN / Redis Cache -> PG Replica |
| `GET /v1/events/:event_id/seats?tier_id=...` | `Authorization: Bearer <JWT>` | VIP seat map (`AVAILABLE`/`RESERVED`/`PAID`) | Redis Cache (short 2s TTL) -> PG Replica |
| `POST /v1/waiting-room/:event_id/join` | `Authorization: Bearer <JWT>` | Enqueue buyer into `queue:waiting:{event_id}` | Redis Coordination |
| `GET /v1/waiting-room/:event_id/status` | `Authorization: Bearer <JWT>` | Poll queue rank; returns signed `admission_token` when admitted | Redis Coordination |
| `POST /v1/events/:event_id/reservations` | `Authorization: Bearer <JWT>`, `X-Admission-Token` | Hold GA stock or numbered seats (`seat_codes`) for 10 minutes | Redis Lua -> PG Primary -> RabbitMQ |
| `POST /v1/orders` | `Authorization: Bearer <JWT>`, `X-Admission-Token`, `Idempotency-Key` | Idempotently create order & external Payment Gateway session | Redis Idemp -> PG Primary -> Payment Gateway |
| `GET /v1/orders/:order_id` | `Authorization: Bearer <JWT>` | Check final order status & e-ticket URL | PG Replica / Primary |
| `POST /v1/webhooks/payments` | `X-Webhook-Signature`, `X-Webhook-Timestamp` | Ingest signed Payment Gateway callbacks | HMAC Middleware -> RabbitMQ `ticketing.webhooks` |

### 4.2 Sample JSON Requests & Responses

**1) Reserve VIP Numbered Seat (`A1`) — `POST /v1/events/evt-001/reservations`**

Request Headers:
```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
X-Admission-Token: adm_v1.eyJ1aWQiOiJ1LTQyIiwiZWlkIjoiZXZ0LTAwMSIsImV4cCI6MTczNDAwMDkwMH0.sig
Content-Type: application/json
```

Request Body:
```json
{
  "tier_id": "2c8d1b54-9e77-4f6a-8c3e-111111111111",
  "quantity": 1,
  "seat_codes": ["A1"]
}
```

Response (`201 Created`):
```json
{
  "reservation_id": "9f10c3aa-4b2a-4c8d-9c01-222222222222",
  "event_id": "evt-001",
  "tier_id": "2c8d1b54-9e77-4f6a-8c3e-111111111111",
  "seat_codes": ["A1"],
  "quantity": 1,
  "status": "ACTIVE",
  "expires_at": "2026-10-10T03:10:00Z"
}
```

**2) Idempotent Checkout — `POST /v1/orders`**

Request Headers:
```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
X-Admission-Token: adm_v1.eyJ1aWQiOiJ1LTQyIiwiZWlkIjoiZXZ0LTAwMSIsImV4cCI6MTczNDAwMDkwMH0.sig
Idempotency-Key: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d
Content-Type: application/json
```

Request Body:
```json
{
  "reservation_id": "9f10c3aa-4b2a-4c8d-9c01-222222222222",
  "payment_method": "VIRTUAL_ACCOUNT_BCA"
}
```

Response (`201 Created` on first execution, or `200 OK` on idempotent replay):
```json
{
  "order_id": "77a1e8f0-1122-4334-8990-333333333333",
  "reservation_id": "9f10c3aa-4b2a-4c8d-9c01-222222222222",
  "status": "PENDING_PAYMENT",
  "total_cents": 150000000,
  "payment": {
    "payment_id": "88b2f901-2233-4445-9aa1-444444444444",
    "provider_ref": "pgw_tx_88291044",
    "payment_url": "https://pay.gateway.example/checkout/pgw_tx_88291044",
    "expires_at": "2026-10-10T03:10:00Z"
  }
}
```

### 4.3 HTTP Status Code Semantics

| Status Code | Operational Meaning in Ticketing | Expected Client Action |
| :---: | :--- | :--- |
| **`200 OK`** | Successful read, idempotent replay returning stored response, or webhook successfully queued. | Render data / continue existing payment session. |
| **`201 Created`** | New reservation or new payment order persisted in PostgreSQL. | Start 10-minute countdown / redirect to `payment_url`. |
| **`202 Accepted`** | Buyer enqueued in Waiting Room or async workflow accepted. | Poll status endpoint with jittered interval. |
| **`409 Conflict`** | Sold out, seat `A1` already locked by another user, reservation already `EXPIRED`, or concurrent request with same `Idempotency-Key` is still `IN_PROGRESS`. | Prompt buyer to pick another seat/tier, or retry after 1–2s if in-flight. |
| **`422 Unprocessable Entity`** | Payload validation failed (e.g., `quantity > 4`), or **`Idempotency-Key` reused with a different payload** (request hash mismatch). | Do not auto-retry; fix payload or generate a new `Idempotency-Key` for a new intent. |
| **`429 Too Many Requests`** | Per-user or per-IP Token Bucket quota exceeded. | Honor `Retry-After` header with exponential backoff. |
| **`503 Service Unavailable`** | Payment Gateway circuit breaker open, load shedding active, or brief DB failover in progress. | Display busy state and perform bounded retry with backoff + jitter. |

---

## 5. Reservation Workflow (GA & Numbered Seats)

All reservations follow the canonical state machine:
```text
AVAILABLE ---> RESERVED (10-minute TTL) ---> PAID
     ^                |
     |                | (Expired / Payment Failed / Cancelled)
     +----------------+
```

### 5.1 Path A: General Admission (GA) — High-Contention Counter
1. **Admission & Rate Limit Check**: Middleware verifies the `X-Admission-Token` signature and `ratelimit:user:{user_id}` quota.
2. **Redis Lua Pre-Filter (Sub-Millisecond)**:
   Execute an atomic Lua script on `stock:tier:{tier_id}`: if `current < quantity`, immediately reject with `409 Conflict` (**0 PostgreSQL queries**); otherwise atomically execute `DECRBY stock:tier:{tier_id} quantity`.
3. **PostgreSQL Authoritative Transaction (Primary)**:
   ```sql
   BEGIN;
   UPDATE ticket_tiers
      SET available_stock = available_stock - $1,
          version = version + 1,
          updated_at = NOW()
    WHERE id = $2
      AND available_stock >= $1
   RETURNING available_stock;

   INSERT INTO reservations (id, event_id, tier_id, user_id, quantity, status, expires_at)
   VALUES ($3, $4, $2, $5, $1, 'ACTIVE', NOW() + INTERVAL '10 minutes');
   COMMIT;
   ```
   If the transaction fails or rolls back (e.g., `rows_affected == 0`), the service **compensates Redis** via `INCRBY stock:tier:{tier_id} quantity`.
4. **Schedule 10-Minute Expiration**:
   Publish `reservation.created` to `ticketing.reservations` (delay queue with `x-message-ttl = 600000` ms -> DLX routes to `reservation.expired.queue`).

### 5.2 Path B: VIP Numbered Seat (`A1`) — Exact Seat Exclusivity
When User A and User B click seat `A1` in the same millisecond:
1. **Redis Distributed Seat Lock (Fast Gatekeeper)**:
   Sort `seat_codes` lexicographically (e.g., `["A1", "A2"]`) to prevent deadlocks, then acquire locks in Redis:
   `SET lock:seat:{event_id}:A1 <owner_token> NX PX 600000`.
   User B receives `409 Conflict` in < 2 ms without ever touching PostgreSQL.
2. **PostgreSQL Pessimistic Row Lock & Atomic Claim (Primary)**:
   User A enters a short PostgreSQL Primary transaction:
   ```sql
   BEGIN;
   -- Lock seat rows in deterministic order (ORDER BY seat_code ASC)
   SELECT id, status FROM seats
    WHERE event_id = $1 AND seat_code = ANY($2)
    ORDER BY seat_code ASC
      FOR UPDATE;

   -- Application verifies every selected seat has status = 'AVAILABLE'
   INSERT INTO reservations (id, event_id, tier_id, user_id, quantity, status, expires_at)
   VALUES ($3, $1, $4, $5, $6, 'ACTIVE', NOW() + INTERVAL '10 minutes');

   UPDATE seats
      SET status = 'RESERVED',
          reserved_by = $5,
          reservation_id = $3,
          reserved_until = NOW() + INTERVAL '10 minutes',
          version = version + 1
    WHERE event_id = $1 AND seat_code = ANY($2) AND status = 'AVAILABLE';

   UPDATE ticket_tiers
      SET available_stock = available_stock - $6,
          updated_at = NOW()
    WHERE id = $4 AND available_stock >= $6;
   COMMIT;
   ```
   If any seat is no longer `AVAILABLE` or the DB transaction fails, PostgreSQL rolls back cleanly and Redis locks are released via a **compare-and-delete Lua script** (ensuring only the matching `<owner_token>` can delete the lock).

### 5.3 Dual-Layer Expiration Mechanism
1. **Primary Trigger (RabbitMQ Delayed TTL + DLX)**: At minute 10, the delayed message lands in the `Expiration Worker`. Inside a PostgreSQL transaction:
   - `UPDATE reservations SET status = 'EXPIRED' WHERE id = $1 AND status = 'ACTIVE' RETURNING tier_id, quantity;`
   - If 0 rows are updated (already `COMPLETED`/`PAID` or already `EXPIRED`), the worker simply `Ack`s the message (idempotent no-op).
   - If 1 row is updated: reset `seats.status = 'AVAILABLE'` (`reserved_by = NULL`, `reservation_id = NULL`), restore `ticket_tiers.available_stock = available_stock + quantity`, and synchronize Redis (`INCRBY stock:tier:{tier_id}` & delete `lock:seat:*`).
2. **Fallback Safety Net (DB Sweeper Job)**: A background worker runs every 30 seconds against partial index `idx_reservations_active_expires_at`:
   ```sql
   SELECT id FROM reservations
    WHERE status = 'ACTIVE' AND expires_at <= NOW()
    ORDER BY expires_at ASC
    LIMIT 200
      FOR UPDATE SKIP LOCKED;
   ```
   This guarantees no "ghost tickets" stay locked indefinitely even if a RabbitMQ message was lost during a broker outage.

---

## 6. Payment & Webhook Workflow

### 6.1 Idempotent Checkout & Timeout-Retry Replay
1. **Fast-Path & Durable Idempotency Guard**:
   - Client sends `Idempotency-Key` (UUIDv4 generated once per checkout intent).
   - Backend computes `request_hash = SHA256(reservation_id + payment_method)`.
   - Check Redis `idemp:{user_id}:{key}` -> if a `COMPLETED` response exists with matching `request_hash`, immediately replay it (`200 OK`).
   - On cache miss, execute `INSERT INTO idempotency_keys ... ON CONFLICT (user_id, key) DO NOTHING`:
     - If an existing row has a **different** `request_hash` -> reject with **`422 Unprocessable Entity`**.
     - If an existing row is `IN_PROGRESS` (`locked_until > NOW()`) -> reject with **`409 Conflict`** (concurrent request still executing).
     - If an existing row is `COMPLETED` -> return stored `response_code` and `response_body`.
2. **Local Order Creation (Short DB Transaction)**:
   - Lock the `reservations` row (`SELECT ... FOR UPDATE`), verify `status = 'ACTIVE'`, `user_id` ownership, and `expires_at > NOW()`.
   - `INSERT INTO orders` (guarded by `UNIQUE (reservation_id)` and `UNIQUE (user_id, idempotency_key)`) and `INSERT INTO payments (status = 'INITIATED')`.
   - **`COMMIT` immediately!** Never call an external Payment Gateway inside an open database transaction.
3. **Outbound Payment Gateway Call (Outside DB Transaction)**:
   - Forward the `Idempotency-Key` (or `order_id`) to the Payment Gateway with a strict 5-second timeout and Circuit Breaker.
   - Upon receiving `provider_ref` and `payment_url`, update `payments SET status = 'PENDING', provider_ref = $1` and persist the final response into `idempotency_keys` (`status = 'COMPLETED'`) plus Redis (`idemp:{user_id}:{key}`).
   - If the client hits a network read timeout and retries `POST /v1/orders` with the same `Idempotency-Key`, the backend safely replays the exact same `payment_url` without creating a duplicate charge.

### 6.2 Asynchronous Signed Webhook & Transactional Outbox
1. **Edge Verification & Fast-Ack**:
   - `POST /v1/webhooks/payments` validates `X-Webhook-Signature` (HMAC-SHA256 over the raw request body using constant-time `hmac.Equal`) and `X-Webhook-Timestamp` (rejects payloads outside a ±5-minute replay window).
   - The raw payload is published to `ticketing.webhooks` (`payment.webhook.received`) with publisher confirms, and the API immediately responds **`200 OK`** (< 50 ms) to prevent gateway retry storms.
2. **Webhook Worker & Transactional Outbox (Single Atomic Commit)**:
   Inside **one PostgreSQL Primary transaction**:
   - Lock `payments` by `provider_ref` (`SELECT ... FOR UPDATE`).
   - Enforce the **Payment State Machine** (`INITIATED/PENDING -> PAID | FAILED`; idempotently ignore duplicate or illegal backward transitions such as `PAID -> PAID` or `PAID -> FAILED`).
   - Lock `orders` and `reservations`:
     - **Normal Case (`reservations.status = 'ACTIVE'`)**: Transition `payments -> PAID`, `orders -> PAID`, `reservations -> COMPLETED`, `seats -> PAID`, and `INSERT INTO outbox_events (event_type = 'order.paid', status = 'PENDING')`.
     - **Late Payment vs. Expiration Race (`reservations.status = 'EXPIRED'`)**:
       If a `PAID` webhook arrives at minute 10:02 after `Expiration Worker` has already released the seat:
       - **Never re-allocate or oversell a seat that another buyer may have already purchased!**
       - Record `payments.status = 'PAID'`, mark `orders.status = 'LATE_PAYMENT_NEEDS_REFUND'`, write a `payment.refund.requested` event to `outbox_events`, and emit an operational alert to trigger an automated refund.
   - `Outbox Relay Worker` polls `outbox_events WHERE status = 'PENDING'` (via partial index), publishes `order.paid` to `ticketing.orders` (triggering QR e-ticket generation and email/push notifications), and updates `status = 'PUBLISHED'`.

### 6.3 Payment Reconciliation Worker
Every 2–5 minutes, a dedicated worker scans `payments WHERE status IN ('INITIATED', 'PENDING') AND created_at < NOW() - INTERVAL '5 minutes'` (using `idx_payments_pending_created`) and queries the Payment Gateway's official status API. If a charge actually settled at the gateway while its webhook was dropped in transit, the worker feeds the result through the exact same idempotent settlement state machine.

---

## 7. Queue & Worker Architecture

### 7.1 Canonical RabbitMQ Topology

```text
[Go API / Outbox Relay]
   |
   +--> Exchange: ticketing.orders (topic)
   |       |-- rk: order.created ----------> q.order.notifications   --> Notification Worker
   |       +-- rk: order.paid -------------> q.eticket.generation    --> E-Ticket PDF/QR Worker
   |
   +--> Exchange: ticketing.reservations (direct)
   |       +-- rk: reservation.wait -------> q.reservation.delay.10m (TTL=600s, DLX=ticketing.reservations)
   |                                              | (after 10m)
   |                                              v (rk: reservation.expired)
   |                                         q.reservation.expired   --> Expiration Worker
   |
   +--> Exchange: ticketing.webhooks (direct)
   |       +-- rk: payment.webhook.received -> q.payment.webhooks    --> Webhook Settlement Worker
   |
   +--> Exchange: ticketing.dlx (topic)
           |-- rk: *.dead -----------------> q.orders.dlq
           |-- rk: *.dead -----------------> q.reservations.dlq
           +-- rk: *.dead -----------------> q.webhooks.dlq  (PagerDuty/Slack Alert!)
```

### 7.2 Production Worker Pool Configuration (Go)

| Queue | Queue Type | Prefetch (`QoS`) | Worker Pods | Retry & DLQ Policy |
| :--- | :---: | :---: | :---: | :--- |
| `q.payment.webhooks` | Quorum Queue | `10` | 4 – 6 pods | 5 retries via backoff delay queues (2s, 10s, 30s, 2m, 5m) -> `q.webhooks.dlq` |
| `q.reservation.expired` | Quorum Queue | `20` | 2 – 4 pods | 3 retries -> `q.reservations.dlq` (backed by DB Sweeper fallback) |
| `q.eticket.generation` | Quorum Queue | `5` (CPU-heavy PDF/QR) | 4 – 8 pods | 5 retries -> `q.orders.dlq` |
| `q.order.notifications` | Quorum Queue | `25` (I/O-bound SMTP/Push) | 2 – 4 pods | 5 retries -> `q.orders.dlq` |

**Mandatory Worker Consumer Rules:**
1. **Manual Acknowledgements (`autoAck = false`)**: Send `Ack` strictly **after** the PostgreSQL transaction commits.
2. **Idempotent Consumers**: Because RabbitMQ provides at-least-once delivery, every consumer must safely handle duplicate redeliveries via SQL state guards (`WHERE status = ...`) or deduplication keys.
3. **Publisher Confirms + Persistent Delivery (`DeliveryMode = 2`)**: Prevents unpersisted messages from disappearing in broker RAM before reaching quorum disk.
4. **Graceful Shutdown**: Catch `SIGINT`/`SIGTERM`, invoke `channel.Cancel()` to stop receiving new deliveries, drain in-flight goroutines (up to 30s), and then close connections cleanly.

---

## 8. Redis & Caching Strategy

Redis is deployed as **two isolated logical/physical clusters** so cache evictions can never drop critical coordination state:
1. **Redis Cache Cluster (`maxmemory-policy allkeys-lru`)**: Read-heavy event catalog and seat-map snapshots.
2. **Redis Coordination Cluster (`maxmemory-policy noeviction`, AOF `appendfsync everysec`, Sentinel/Cluster HA)**: Stock pre-filter counters, numbered seat locks, waiting room queue, rate limiter, and fast-path idempotency.

### 8.1 Canonical Redis Keyspace

| Key Pattern | Data Type | Cluster | TTL | Purpose |
| :--- | :---: | :---: | :---: | :--- |
| `cache:event:{event_id}` | String (JSON) | Cache | 60s + ±10s jitter | Event & tier catalog cache (`singleflight` anti-stampede) |
| `cache:seatmap:{event_id}:{tier_id}` | Hash / JSON | Cache | 2s – 3s | Seat-map snapshot absorbing 100k concurrent viewers |
| `ratelimit:user:{user_id}` | Hash (Lua) | Coordination | 60s | Per-user Token Bucket blocking bots & burst abuse |
| `queue:waiting:{event_id}` | Sorted Set (`ZSET`) | Coordination | 6 hours | Virtual waiting room ordered by arrival timestamp |
| `stock:tier:{tier_id}` | String (Int) | Coordination | Sale duration | Atomic Lua stock pre-filter counter |
| `lock:seat:{event_id}:{seat_code}` | String (`owner_token`) | Coordination | 600s (`PX 600000`) | Temporary numbered seat lock (e.g., `A1`) via `SET NX PX` |
| `idemp:{user_id}:{idempotency_key}` | String (JSON) | Coordination | 24 hours | Fast-path lock & response cache for `POST /v1/orders` |

### 8.2 Why Redis Is Never the Sole Source of Truth & Failover Strategy
Redis uses asynchronous replication; if a Redis primary crashes before replicating the latest writes, recent decrements or seat locks can vanish. Therefore:
- **PostgreSQL always enforces the final boundary**: `CHECK (available_stock >= 0)` and `UNIQUE (event_id, seat_code)` prevent overselling even if Redis counters drift or reset.
- **Post-Failover Redis Rehydration Procedure**:
  1. When Redis Coordination detects a cold start or failover, a Circuit Breaker temporarily throttles write admissions while a **rehydration job** executes (< 3 seconds).
  2. The job reconstructs exact state directly from PostgreSQL Primary:
     - `SELECT id, available_stock FROM ticket_tiers WHERE event_id = $1` -> `SET stock:tier:{tier_id} <available_stock>`
     - `SELECT seat_code, reserved_by, EXTRACT(EPOCH FROM (reserved_until - NOW())) FROM seats WHERE event_id = $1 AND status = 'RESERVED' AND reserved_until > NOW()` -> restore `lock:seat:{event_id}:{seat_code}` with exact remaining TTL.
  3. **Periodic Drift Reconciler**: Every 60 seconds during a flash sale, compare `stock:tier:{tier_id}` against `ticket_tiers.available_stock`; if Redis exceeds DB stock, clamp Redis downward so false-positive traffic does not flood PostgreSQL.

---

## 9. Concurrency Control Strategy

No single locking mechanism fits every entity. The system applies a **selective concurrency matrix** under PostgreSQL's default **`READ COMMITTED`** isolation level:

| Operation / Domain | Concurrency Strategy | Technical Mechanism | Rationale |
| :--- | :--- | :--- | :--- |
| **General Admission Stock (`ticket_tiers`)** | **Redis Lua Pre-Filter + PostgreSQL Atomic Conditional Update** | `UPDATE ticket_tiers SET available_stock = available_stock - $qty WHERE id = $id AND available_stock >= $qty` | Thousands of requests contend on a single hot row (`ticket_tiers`). An atomic conditional update holds the row lock for sub-milliseconds (no `SELECT`-then-`UPDATE` round-trip) without Optimistic Locking retry storms. |
| **VIP Numbered Seats (`seats`, e.g., `A1`)** | **Redis Distributed Lock (`SET NX PX`) + PostgreSQL Pessimistic Lock (`SELECT ... FOR UPDATE`)** | Redis blocks 99% of seat collisions in < 2 ms; DB locks rows in deterministic order (`ORDER BY seat_code ASC FOR UPDATE`) before changing `AVAILABLE -> RESERVED`. | Each seat is a distinct row; deterministic ordering eliminates circular wait deadlocks when buyers select multiple seats (`A1`, `A2`) simultaneously. |
| **Checkout & Payment State Machine (`reservations`, `orders`, `payments`)** | **Pessimistic Lock (`SELECT ... FOR UPDATE`) + Unique Constraints** | Locks `reservations` and `payments` during `ACTIVE -> COMPLETED` or `PENDING -> PAID` transitions to serialize safely against `Expiration Worker`. | Guarantees strict atomicity between late payment webhooks and expiration jobs; lock scope is single-user and lasts < 10 ms. |
| **Admin Price / Tier Metadata Updates** | **Optimistic Locking (`version`)** | `UPDATE ticket_tiers SET price_cents = $1, version = version + 1 WHERE id = $2 AND version = $3` | Very low contention; avoids holding database locks while an operator edits an admin form. |
| **Multi-Instance Sweeper & Outbox Workers** | **Non-Blocking Row Claim (`FOR UPDATE SKIP LOCKED`)** | `SELECT id FROM reservations WHERE status = 'ACTIVE' AND expires_at <= NOW() LIMIT 200 FOR UPDATE SKIP LOCKED` | Enables multiple worker pods to process distinct batches concurrently without blocking one another or double-claiming rows. |

**Why Not Global `SERIALIZABLE` Isolation?**
Under 1,000+ write TPS targeting the same hot `ticket_tiers` row, `SERIALIZABLE` triggers widespread serialization failures (`SQLSTATE 40001`), causing application retry storms that collapse throughput. `READ COMMITTED` paired with atomic conditional updates, `SELECT ... FOR UPDATE`, and `CHECK`/`UNIQUE` constraints delivers identical domain safety at dramatically higher throughput.

---

## 10. Failure Handling & Resilience Matrix

| Failure Scenario | Blast Radius | Automated Mitigation & Fallback | Data Consistency Guarantee | Recovery & Reconciliation Procedure |
| :--- | :--- | :--- | :--- | :--- |
| **1. Redis Crash / Primary Failover** | Waiting room polling briefly stalls; pre-filter & cache misses spike. | Automatic Sentinel/Cluster failover (~5–15s); Nginx enables strict emergency IP rate limiting; write path degrades safely via tight Go concurrency semaphores directly to PostgreSQL. | **Zero overselling**: PostgreSQL `CHECK` & `UNIQUE` remain authoritative. | Run automated post-failover rehydration script to rebuild `stock:tier:*` and `lock:seat:*` from PostgreSQL Primary. |
| **2. RabbitMQ Outage / Broker Partition** | Direct publishes (`webhooks`, `reservations`) fail temporarily. | 3-node Quorum Queue cluster tolerates 1 node loss with zero downtime. If the whole cluster is unreachable: order path writes to **`outbox_events`** in PostgreSQL; webhook endpoint returns `503` so the gateway executes scheduled retries; DB Sweeper takes over 10-minute expirations. | **Zero lost events**: Transactional Outbox persists all critical domain events ACID-safely in PostgreSQL. | Once RabbitMQ recovers, `Outbox Relay Worker` drains `outbox_events WHERE status = 'PENDING'` automatically. |
| **3. PostgreSQL Primary Failover** | Write path (`reservations`, `orders`, `webhooks`) fails during Standby promotion (15–30s). | Multi-AZ Synchronous/Semi-Sync Standby auto-promotes; PgBouncer repoints pool to the new Primary; API fails fast with `503 Service Unavailable` (3s timeout) while catalog browsing stays online via Redis & Read Replicas. | Uncommitted transactions roll back cleanly; checkout clients safely retry with the same `Idempotency-Key`. | Verify no split-brain, reattach Read Replicas, and reconcile Redis stock counters against the new Primary. |
| **4. Payment Gateway Latency Spike / Timeout / 5xx** | Buyers cannot initiate new payment sessions. | Outbound gateway calls always run **outside DB transactions** with a 5s timeout + Circuit Breaker (opens if error rate > 50% over 30s) -> fast-fail `503`. | PostgreSQL connection pool is **never exhausted**; any payment already accepted by the gateway is protected by `Idempotency-Key`. | `Payment Reconciliation Worker` reconciles `INITIATED`/`PENDING` records once the gateway recovers. |
| **5. Worker Crash Mid-Job (OOM / Pod Eviction)** | 1–20 in-flight messages (bounded by `QoS prefetch`) abort mid-execution. | Because `autoAck = false`, RabbitMQ detects the broken TCP socket and automatically requeues unacked messages to healthy workers. | **Idempotent consumers** & SQL state guards prevent duplicate side effects (no duplicate e-tickets or double stock restoration). | Inspect pod restart metrics; repeatedly failing poison-pill messages route automatically to `*.dlq`. |
| **6. Webhook Delivery Failure (Dropped / Delayed / Duplicated)** | Order stays `PENDING_PAYMENT` even though the user paid, or identical webhooks arrive multiple times. | **Duplicates**: safely ignored by the payment state machine (`PAID -> PAID` = no-op). **Dropped/Delayed**: `Payment Reconciliation Worker` polls gateway status every 2–5 minutes. **Late Webhook post-Expiry**: mark `LATE_PAYMENT_NEEDS_REFUND` and trigger automated refund. | Buyers never lose funds without receiving either a ticket or an automatic refund, and expired seats are never double-booked. | End-of-day settlement reconciliation compares gateway ledger totals against the `payments` table. |

---

## 11. Scaling Strategy & Flash Sale Pre-Warming

### 11.1 Pre-Warming Timeline Before `T = 00:00:00`
Reactive autoscaling (CPU-based Kubernetes HPA) takes 1–3 minutes to provision pods, whereas a 100,000-user surge arrives within the **first 2 seconds**. Scheduled **pre-warming** is mandatory:

| Timestamp | Operational Action |
| :---: | :--- |
| **T - 60 min** | Pre-scale Go API pods to **25–30 pods** (raise `minReplicas`), Worker Pools to peak count, and Nginx HA nodes. Verify Pod Disruption Budgets (PDB). |
| **T - 30 min** | Seed and verify `stock:tier:{tier_id}` in Redis Coordination against PostgreSQL `ticket_tiers.available_stock`; warm CDN & `cache:event:{event_id}`. |
| **T - 15 min** | Warm PgBouncer and `pgxpool` minimum connections (`MinConns`), confirm Read Replica lag (< 100 ms), and enable the edge Waiting Room countdown shell. |
| **T - 5 min** | Open Waiting Room enrollment (`POST /waiting-room/:event_id/join`) with admission rate = `0` so 100,000 users queue cleanly before sale open without hitting transactional APIs. |
| **T = 00:00:00** | Ramp Waiting Room admission rate in steps (`250 -> 500 -> 1,000 users/sec`) while watching PostgreSQL P99 latency and error rates on the War Room Dashboard. |

### 11.2 Per-Tier Scaling Strategy
1. **Stateless Go/Gin Horizontal Scaling**: Zero in-memory sessions or locks; every pod is identical and scales horizontally behind Nginx `least_conn`.
2. **PgBouncer Transaction Pooling**:
   - 30 API pods + 12 Worker pods x 20 connections = ~840 client connections -> multiplexed by PgBouncer (`pool_mode = transaction`, `max_client_conn = 5000`, `default_pool_size = 100`) into just **100 PostgreSQL Primary backend connections**.
   - **Go `pgx` Compatibility**: Use `pgx.QueryExecModeSimpleProtocol` or transaction-pool-safe protocol prepared statements (`max_prepared_statements` on PgBouncer >= 1.21).
3. **PostgreSQL Read Replicas**: Offload read-heavy queries (`GET /events`, cache-miss `GET /seats`, order history, and admin reporting) to 2 Read Replicas. Checkout and settlement always read from **Primary** to avoid read-after-write replication lag.
4. **Table Partitioning**: Unbounded append-heavy tables (`orders`, `payments`, `outbox_events`, `idempotency_keys`) use monthly range partitioning (`PARTITION BY RANGE (created_at)`). Archiving old partitions (> 6–12 months) becomes an instant `DETACH PARTITION` / `DROP TABLE` with zero heavy autovacuum bloat.
5. **Nginx Edge Tuning**:
   - `worker_processes auto; worker_connections 16384; multi_accept on;`
   - `upstream go_api { least_conn; keepalive 256; }` with `proxy_http_version 1.1; proxy_set_header Connection "";` to prevent ephemeral port exhaustion.
   - Strict `proxy_connect_timeout 2s; proxy_read_timeout 10s;` to cut hung upstream calls fast.

---

## 12. Monitoring & Alerting Strategy

### 12.1 Four Golden Signals Mapped to Ticketing
1. **Latency**: P50 / P95 / P99 histograms per Gin route (`http_request_duration_seconds`), PostgreSQL query latency, and Payment Gateway RTT.
2. **Traffic**: Nginx Edge RPS, Waiting Room depth (`queue:waiting:{event_id}`), admission rate/sec, and reservation attempts/sec.
3. **Errors**: HTTP `5xx` rate (target < 0.1%), expected vs. anomalous `409`/`429` rates, HMAC webhook verification failures, and DLQ message ingress.
4. **Saturation**: Go pod CPU/RAM, `pgbouncer_pools_cl_waiting` (queued DB clients), `pg_stat_activity` lock waits, Redis Coordination RAM usage, and RabbitMQ queue depth.

### 12.2 Flash Sale War Room Dashboard (Grafana)
1. **Row 1 — Business & Traffic Funnel**: Concurrent users in Waiting Room, Admission Rate/s, Reservation Success vs. `409 Sold Out`, Conversion Rate (`RESERVED -> PAID`), and Live Remaining Stock per Tier.
2. **Row 2 — API & Edge Performance**: Nginx RPS by status class (`2xx/4xx/5xx`), Go API P95/P99 latency per critical route, Goroutine count & GC pause time.
3. **Row 3 — Database & Redis Health**: PgBouncer active vs. waiting clients, PostgreSQL TPS & lock wait duration, Read Replica lag (ms), Redis ops/s, Cache Hit Ratio (target > 95%), and Redis Coordination RAM utilization.
4. **Row 4 — Async Queue & Payment Health**: RabbitMQ Queue Depth & Consumer Lag, **DLQ Message Count**, Payment Gateway latency & Circuit Breaker state, and `LATE_PAYMENT_NEEDS_REFUND` count.

### 12.3 Critical Alerting Thresholds (PagerDuty vs. Slack)

| Alert Name | Trigger Condition (PromQL / Metric) | Severity & Channel | Immediate On-Call Action |
| :--- | :--- | :---: | :--- |
| **Inventory Invariant Breach** | `available_stock < 0` or `paid_count > total_stock` | **SEV-1 (PagerDuty)** | Pause Waiting Room admissions immediately; audit DB transaction logs. |
| **API 5xx Error Spike** | `5xx rate > 1%` for 1 minute on `/reservations` or `/orders` | **SEV-1 (PagerDuty)** | Inspect PostgreSQL Primary, PgBouncer, and Go pod panic logs. |
| **PgBouncer Client Queueing** | `pgbouncer_pools_cl_waiting > 50` for 30 seconds | **SEV-1 (PagerDuty)** | Reduce Waiting Room admission rate by 50% to shed write pressure. |
| **Webhook / Order DLQ Non-Zero** | `rabbitmq_queue_messages{queue=~".*\\.dlq"} > 0` | **SEV-1 (PagerDuty)** | Inspect poison-pill payload or DB error; ensure no valid payment is dropped. |
| **Redis Coordination RAM > 80%** | `redis_memory_used_bytes / redis_memory_max_bytes > 0.80` | **SEV-1 (PagerDuty)** | Cluster uses `noeviction`; scale memory immediately before writes fail with `OOM`. |
| **Late Payment Race Detected** | `increase(orders_late_payment_refund_total[5m]) > 0` | **SEV-2 (Slack Ops)** | Verify automated refund succeeded and no buyer support ticket stalls. |
| **Payment Gateway P99 > 4s** | `histogram_quantile(0.99, pgw_latency_seconds) > 4` for 2 minutes | **SEV-2 (Slack Ops)** | Monitor Circuit Breaker state and check gateway status page. |
| **Checkout P99 Latency > 500ms** | `histogram_quantile(0.99, http_req_dur{route="/v1/orders"}) > 0.5` | **SEV-2 (Slack Ops)** | Inspect slow PostgreSQL queries or Go API CPU saturation. |

### 12.4 OpenTelemetry Distributed Trace Propagation
Every inbound request at Nginx receives a W3C `traceparent` header. The Go OpenTelemetry SDK propagates the exact same `trace_id` through:
- Gin HTTP span -> Redis span (`go-redis` otel hook) -> SQL span (`pgx` otel tracer) -> **AMQP Message Headers** (`headers["traceparent"]`) on RabbitMQ publish -> extracted by Go Workers processing `Expiration`, `Webhook`, and `E-Ticket` jobs.
Engineers can trace a single ticket's complete lifecycle from the buyer's "Reserve" click at minute 0 through webhook settlement at minute 7 in **one unified waterfall trace** (using tail-based sampling: 100% of error traces and traces > 500 ms, plus 1–5% baseline sampling of healthy requests).

---

## 13. Key Architectural Trade-offs

Every production architecture choice trades one property for another. The matrix below documents **why** each core decision was made and **what was consciously traded away**:

| Decision Area | Chosen Approach | Alternative Considered | Why We Chose It | What We Traded Away |
| :--- | :--- | :--- | :--- | :--- |
| **Traffic Shaping** | **Virtual Waiting Room (Redis ZSET + Admission Token)** | Direct First-Come-First-Served without a queue | Converts a DB-crushing 100k burst into a smooth, predictable 500–1,000/s write stream with transparent buyer fairness. | Added frontend/backend state complexity (queue tokens, polling UI) and minor entry latency for early arrivals. |
| **Inventory Architecture** | **Redis Pre-Filter + PostgreSQL ACID Source of Truth** | (a) PostgreSQL-only, or (b) Redis-only inventory | Combines sub-millisecond Redis rejection of 95% losing requests with strict PostgreSQL ACID zero-overselling guarantees. | Dual-state synchronization overhead (requires Redis compensation on DB rollback and rehydration after Redis failover). |
| **Message Broker** | **RabbitMQ (Quorum Queues + TTL/DLX)** | Apache Kafka / Redis Streams | Native per-queue/per-message TTL + DLX fits the 10-minute expiration pattern cleanly, with flexible topic/direct routing and per-message worker ACKs. | Lower aggregate log throughput and long-term event replay retention than Kafka (though 3,000 msg/s is far below RabbitMQ's ceiling). |
| **Concurrency Control** | **Hybrid: Atomic Update (GA) + `FOR UPDATE` (Seat `A1`) + `READ COMMITTED`** | Global `SERIALIZABLE` or Optimistic Locking everywhere | Avoids retry storms on hot `ticket_tiers` rows while preserving strict exclusivity and deadlock-free locking on numbered seats. | Engineers must follow entity-specific locking patterns consistently rather than one uniform lock primitive everywhere. |
| **DB Connection Scaling** | **PgBouncer (`transaction` pooling mode)** | Direct app-level pooling or `session` pooling | Multiplexes thousands of connections across 40+ Go pods into ~100 PostgreSQL backend processes, preventing context-switching and RAM exhaustion. | Session-scoped PostgreSQL features (`LISTEN/NOTIFY`, session temp tables, persistent `SET` variables) cannot be used on this pool. |
| **Event Reliability** | **Transactional Outbox (`outbox_events`)** | Direct dual-write (DB commit + RabbitMQ publish) | Eliminates split-brain states where a payment commits as `PAID` in PostgreSQL but RabbitMQ publish fails and the buyer never gets an e-ticket. | One extra DB insert per event, slight extra latency (~50–200 ms) from the Relay Worker, and periodic outbox partitioning/cleanup. |
| **Service Topology** | **Modular Monolith (Go/Gin API) + Focused Async Workers** | Full microservices (10+ services with separate DBs) | Cross-table mutations across `ticket_tiers`, `seats`, `reservations`, and `orders` execute inside **one local PostgreSQL ACID transaction** without distributed 2PC/Saga overhead on the critical reservation path. | Shared API deployment unit across teams (mitigated via strict `Handler -> Service -> Repository` boundaries and fast CI pipelines). |
| **Post-Payment Fulfillment** | **Eventual Consistency for E-Ticket PDF & Email** | Synchronous PDF generation & SMTP send during webhook/checkout | Keeps webhook acknowledgement < 100 ms and isolates checkout from SMTP or PDF renderer slowdowns. | Buyers briefly see "Payment Confirmed — Generating E-Ticket" for 1–5 seconds before the PDF appears. |

---

## Production Blueprint Summary

By combining **Waiting Room + Token Bucket** at the edge, **Redis Lua Pre-Filter + Seat Locking** in memory, **PostgreSQL ACID (`CHECK`, `UNIQUE`, Atomic Conditional Updates, `FOR UPDATE`, Partial Indexes)** as the sole source of truth, **Idempotency-Key + HMAC Webhooks + Transactional Outbox + Reconciliation** on the payment path, and **Pre-Warming + PgBouncer + War Room Observability**, this ticketing platform reliably serves **100,000 concurrent users competing for 5,000 concert tickets** with **zero overselling, zero double-booking, and zero double-charges**.

---

**Chapter Navigation:**
- Previous Chapter: [13. Load Testing & Performance Benchmarking](../13-load-testing/README.en.md)
- Next Chapter: [15. Backend Technical Interview Preparation](../15-technical-interview-preparation/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
