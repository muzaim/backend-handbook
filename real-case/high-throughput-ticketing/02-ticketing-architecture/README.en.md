# 02. Ticketing System Architecture

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

At 10:00:00 AM, sales for **5,000 concert tickets** (a mix of General Admission tiers and numbered VIP seats such as `A1`) open in front of **100,000 concurrent users** waiting across web and mobile apps. In an initial direct synchronous monolith setup, every `POST /v1/events/:event_id/reservations` request hits a single application tier directly; inside the exact same HTTP request cycle, the server queries PostgreSQL for inventory, calls an external Payment Gateway API (800ms–2,500ms latency), generates an e-ticket PDF, and dispatches a confirmation email.

Within the first 10 seconds of production load, cascading failures emerge:
- **Database Connection Pool Exhaustion**: Every PostgreSQL connection slot (e.g., 200 connections) stays locked inside open transactions stalled on external Payment Gateway HTTP calls.
- **Cascading Failure**: Once application CPU hits 100% and goroutines pile up, even buyers who already secured reservations receive `502 Bad Gateway` and `504 Gateway Timeout`.
- **Single Point of Failure (SPOF)**: One crashed Nginx node or a single PostgreSQL instance going down takes the entire ticketing platform offline—from event browsing to payment verification.
- **Lost State During Emergency Scaling**: Queue positions and seat locks stored in local process RAM (`sync.Map`) fragment across instances when engineers hurriedly spin up extra servers, allowing the exact same seat to be sold twice (**overselling**).

**Solution with a Layered, Decoupled Ticketing Architecture:**
The platform is decomposed into a staged pipeline with clear boundaries at every tier: `Client -> Nginx Load Balancer -> Rate Limiter -> Waiting Room -> Backend API (Stateless Go + Gin) -> Redis -> Message Queue (RabbitMQ) -> Worker -> PostgreSQL (+ PgBouncer) -> Payment Gateway`. Front-line edge tiers absorb and shape extreme bursts before traffic reaches the database, stateless API pods keep synchronous checkout responses fast, and slow or failure-prone workloads are offloaded to asynchronous RabbitMQ workers.

## 2. What Is It and What Is It For?

A High-Throughput Ticketing System Architecture is a layered backend topology that deliberately separates **edge traffic shaping**, **in-memory fast-path coordination**, **asynchronous background decoupling**, and **ACID transactional persistence**.

### Concrete Role of Every Pipeline Component

| Stage | Component | Concrete Responsibility in the Ticketing Platform |
| :---: | :--- | :--- |
| 1 | **Client (Web / Mobile App)** | Renders event catalogs and seat maps, displays the 10-minute reservation countdown, attaches admission tokens (`X-Queue-Token`) and `Idempotency-Key` headers to checkout/payment calls, and polls order status with bounded backoff. |
| 2 | **[Nginx Load Balancer](../../../tools-and-technologies/nginx/README.en.md)** | Terminates TLS/HTTPS, distributes incoming requests across dozens of Go + Gin pods using algorithms like `least_conn` ([Load Balancing](../../../traffic-and-edge/load-balancing/README.en.md)), enforces strict upstream timeouts, and drops coarse IP-level floods before they reach application servers. |
| 3 | **[Rate Limiter](../../../traffic-and-edge/rate-limiting/README.en.md)** | Enforces per-user (`ratelimit:user:{user_id}`) and per-IP request quotas using Token Bucket / Sliding Window algorithms in Redis so scalper bots and refresh scripts fail fast with HTTP `429 Too Many Requests`. |
| 4 | **Virtual Waiting Room** | Holds 100,000 waiting buyers inside an ordered Redis queue (`queue:waiting:{event_id}`) and releases a controlled batch per minute (*admission control*) using cryptographically verifiable admission tokens to protect backend capacity. |
| 5 | **Backend API (Stateless Go + Gin)** | Serves structured REST endpoints (`Handler -> Service -> Repository`), validates JWTs and queue admission tokens, executes Redis fast-path stock/seat checks, receives Payment Gateway webhooks (HMAC verification + immediate `200 OK`), and publishes domain events to RabbitMQ. |
| 6 | **[Redis](../../../tools-and-technologies/redis/README.en.md)** | Acts as the sub-millisecond cache and coordination layer: caches event metadata, stores rate-limit counters (`ratelimit:user:{user_id}`), manages the waiting room (`queue:waiting:{event_id}`), pre-filters stock (`stock:tier:{tier_id}`), holds temporary numbered seat locks (`lock:seat:{event_id}:{seat_code}`), and accelerates idempotency checks (`idemp:{user_id}:{idempotency_key}`). |
| 7 | **[Message Queue (RabbitMQ)](../../../tools-and-technologies/rabbitmq/README.en.md)** | Serves as the traffic shock absorber and asynchronous backbone ([Message Queues](../../../async-and-distributed-systems/message-queues/README.en.md)) using canonical exchanges `ticketing.orders`, `ticketing.reservations` (10-minute delayed TTL + DLX pattern), `ticketing.webhooks`, and `ticketing.dlx` for failed-message isolation. |
| 8 | **Worker Pool (Go Consumers)** | Dedicated asynchronous consumer processes pulling messages from RabbitMQ with bounded prefetch counts to persist order workflows to PostgreSQL, release expired reservations, reconcile payment webhooks, generate QR e-tickets, and send notifications. |
| 9 | **[PostgreSQL](../../../tools-and-technologies/postgresql/README.en.md) (+ [PgBouncer](../../../tools-and-technologies/pgbouncer/README.en.md))** | The authoritative ACID source of truth governing `events`, `ticket_tiers` (`CHECK (available_stock >= 0)`), `seats`, `reservations`, `orders`, `payments`, `idempotency_keys`, and `outbox_events`. PgBouncer multiplexes thousands of Go pod connections into a compact, stable pool of PostgreSQL backend connections. |
| 10 | **Payment Gateway (External)** | Third-party payment processor (cards, virtual accounts, e-wallets). Our backend initiates payment sessions via outbound REST APIs, and the gateway asynchronously reports final payment outcomes back via signed **HTTPS Webhooks**. |

### Inter-Service Communication Flows & Protocols

1. **Client <-> Nginx <-> Backend API (HTTPS / HTTP 1.1 Keep-Alive & REST JSON)**:
   - External traffic terminates TLS at Nginx; internal Nginx-to-Go traffic reuses persistent HTTP/1.1 keep-alive connections to eliminate repeated TCP handshake overhead.
   - Core routes include `GET /v1/events/:event_id` (read-heavy, cached), `POST /v1/events/:event_id/reservations` (write-critical), `POST /v1/orders` (idempotent checkout), and `POST /v1/webhooks/payments` (inbound gateway callback).
2. **Backend API / Worker <-> Redis (RESP over Pooled TCP)**:
   - Atomic operations (`EVALSHA` Lua scripts, `SET NX PX`, `DECRBY`, `ZADD`/`ZPOPMIN`) execute in < 1–2ms over persistent Go connection pools (`go-redis`).
3. **Backend API <-> RabbitMQ <-> Worker (AMQP 0-9-1 Persistent Channel Pool)**:
   - API pods publish JSON messages with `delivery_mode = 2` (persistent) and publisher confirms to `ticketing.orders` or `ticketing.webhooks`.
   - Workers consume with manual acknowledgements (`autoAck = false`) and bounded `QoS prefetch` so no single worker hoards unprocessed messages.
4. **Backend API / Worker <-> PgBouncer <-> PostgreSQL (PostgreSQL Wire Protocol / SQL)**:
   - Cache-miss catalog reads route to **PostgreSQL Read Replicas**, while all stock, seat, reservation, order, and payment mutations route exclusively to **PostgreSQL Primary** through PgBouncer in *transaction pooling mode*.
5. **Worker / API <-> Payment Gateway (Outbound HTTPS REST + Inbound Signed Webhook)**:
   - Outbound calls enforce strict [Timeouts](../../../resilience-and-fault-tolerance/timeouts/README.en.md) and [Circuit Breakers](../../../resilience-and-fault-tolerance/circuit-breakers/README.en.md).
   - Inbound webhooks verify HMAC-SHA256 signatures at the API edge, enqueue the raw event to `ticketing.webhooks`, and immediately return `200 OK` so the gateway does not trigger storm retries.

## 3. Why Is It Needed at High Throughput?

### 1. Synchronous vs Asynchronous Processing Boundaries

Forcing every step into a single synchronous HTTP request is the fastest way to collapse a flash-sale backend. High-throughput ticketing draws a strict line between sync and async responsibilities:

| Dimension | Synchronous Path (Must Return Immediately) | Asynchronous Path (Processed in Background via Workers) |
| :--- | :--- | :--- |
| **Latency Budget** | < 50ms – 300ms (user is actively waiting on screen) | Seconds to tens of seconds (non-blocking for checkout UI) |
| **Ticketing Operations** | - Waiting room token & rate-limit validation<br>- Fast-path stock check & seat `A1` lock acquisition<br>- Reservation creation (`reservation_id` + 10-min `expires_at`)<br>- Payment session URL/token creation<br>- Webhook HMAC verification & fast `200 OK` ack | - Durable downstream order/ledger fan-out<br>- Payment webhook settlement (`PAID` / `FAILED`)<br>- QR code & PDF e-ticket generation<br>- Email / WhatsApp / push notification delivery<br>- Automated release of expired reservations (> 10 minutes) |
| **Engineering Rationale** | Buyers need immediate deterministic feedback on whether their seat is secured and how much time remains to pay, preventing duplicate panic clicks. | External dependencies (SMTP providers, PDF renderers, analytics pipelines, payment settlement retries) are slow and transiently unreliable; RabbitMQ decouples them with safe retries without failing user checkouts. |

### 2. Stateless Backend Requirement (Why Go + Gin Pods Must Never Store Local State)

Every Go + Gin API pod and Worker pod must be **100% stateless**: never store user sessions, rate-limit counters, waiting-room queues, or seat locks (`sync.Mutex` / `sync.Map`) in local pod memory.

What breaks if state lives in local Go RAM?
- **Split-Brain Seat Locking**: If Pod A locks seat `A1` inside its local `sync.Map`, Pod B has zero visibility into that lock and lets User B reserve seat `A1` on the exact same millisecond.
- **Leaky Rate Limiting**: If 20 pods each track a 10 req/s limit locally, a single attacker distributed by the load balancer can push 200 req/s through the edge.
- **State Loss on Deployments or Crashes**: Whenever Kubernetes scales pods down after a spike or restarts an OOM-killed container, all in-RAM sessions and locks vanish instantly.

By externalizing all shared state into **Redis** (fast ephemeral coordination), **PostgreSQL** (durable transactional records), and **signed JWTs** (stateless identity), Nginx can route consecutive requests from the same buyer to any healthy Go pod with zero sticky sessions.

### 3. Horizontal Scaling vs Vertical Scaling Strategy

Different layers scale differently when traffic jumps from 200 baseline RPS to 50,000+ flash-sale RPS:

- **[Horizontal Scaling](../../../architecture-and-scaling/horizontal-scaling/README.en.md) (Scale-Out — Adding More Nodes/Pods)**:
  - **Nginx Edge Nodes**: Scaled horizontally behind DNS / Cloud L4 Load Balancers to distribute TLS termination CPU and OS socket limits.
  - **Go + Gin API Pods**: Autoscaled (Kubernetes HPA) from 4 to 40+ pods based on CPU, RPS, and in-flight requests because they hold no local state.
  - **RabbitMQ Worker Pods**: Scaled dynamically (e.g., via KEDA) based on queue depth to drain order or e-ticket backlogs rapidly.
  - **PostgreSQL Read Replicas**: Added horizontally to absorb high-volume catalog and tier-listing reads (`GET /v1/events`) without touching primary write capacity.
- **[Vertical Scaling](../../../architecture-and-scaling/vertical-scaling/README.en.md) (Scale-Up — Upgrading Machine Capacity)**:
  - **PostgreSQL Primary (Write Node)**: Because cross-table ACID transactions (`ticket_tiers`, `seats`, `reservations`, `orders`) remain cleanest and lowest-latency on a single authoritative primary prior to sharding, scaling starts by upgrading vCPU, RAM (`shared_buffers`), and NVMe IOPS alongside PgBouncer connection pooling.
  - **Redis Primary**: Since Redis core command execution is single-threaded, higher single-core CPU clock speed and RAM headroom deliver immediate throughput gains before partitioning across Redis Cluster shards.

### 4. Eliminating Single Points of Failure (SPOF) at Every Layer

| Layer | SPOF Risk with a Single Node | Production High Availability (HA) Mitigation |
| :--- | :--- | :--- |
| **Nginx Load Balancer** | 1 server crashes -> 100% of inbound traffic drops immediately. | Run at least 2–3 **Active-Active** Nginx nodes across Availability Zones (AZs) behind a Cloud L4 Load Balancer (NLB) or Keepalived VRRP. |
| **Backend API & Workers** | 1 instance fails -> API outages or stalled background queues. | Run at least 3 pod replicas spread across AZs with `PodDisruptionBudget`, readiness/liveness probes, and graceful `SIGTERM` shutdown. |
| **Redis** | 1 Redis node dies -> Rate Limiter, Waiting Room, and Seat Locks fail simultaneously. | Deploy **Redis Sentinel** (automated failover to replica) or **Redis Cluster** (multi-shard primary + replicas across AZs) with fail-closed behavior on stock mutations. |
| **RabbitMQ** | 1 broker dies -> async order/webhook delivery halts and non-durable messages are lost. | Deploy a **3-node cluster across AZs** using **Quorum Queues** (Raft consensus), persistent messages (`delivery_mode=2`), and publisher confirms. |
| **PostgreSQL & PgBouncer** | Primary fails -> all reservations, orders, and payment updates halt. | Run **PostgreSQL Primary + Standby Multi-AZ** with streaming replication and automated failover (Patroni / managed Multi-AZ RDS) behind at least 2 stateless PgBouncer instances. |
| **Payment Gateway (External)** | External vendor degrades -> checkout requests hang until timeout. | Enforce strict timeouts, circuit breakers, async queue-backed reconciliation, and multi-provider routing where business contracts allow. |

### 5. Bottleneck Identification per Layer

Effective performance tuning starts by spotting the signature bottleneck of each layer:
1. **Nginx / Edge**: Exhausted `worker_connections`, ephemeral port starvation (`TIME_WAIT` exhaustion), or CPU saturation from massive TLS handshakes without HTTP/2 and TLS session caching.
2. **Rate Limiter & Waiting Room**: Polling storms from 100,000 browsers checking queue rank every 500ms simultaneously can overwhelm APIs and Redis unless jitter, adaptive polling intervals, or Server-Sent Events are used.
3. **Backend API (Go + Gin)**: Missing upstream timeouts cause goroutines to accumulate while waiting on Redis/DB/Payment Gateway, driving up heap memory and Garbage Collector (GC) pause pressure.
4. **Redis**: Ultra-hot keys (such as `stock:tier:vip-1`) or expensive blocking commands (`KEYS *`, slow Lua scripts) stall Redis's single-threaded event loop and degrade latency for every concurrent caller.
5. **RabbitMQ**: Rising unacknowledged messages from oversized `prefetch` counts or slow consumers trigger RabbitMQ's memory high watermark, throttling all upstream API publishers.
6. **Worker & PostgreSQL Primary**: Hundreds of workers mutating the exact same `ticket_tiers` row concurrently cause row-level lock contention and `max_connections` saturation without PgBouncer and proper database concurrency control.
7. **Payment Gateway**: Vendor-enforced TPS caps (e.g., max 100 TPS) and unpredictable public internet latency (200ms–5,000ms).

## 4. How It Works (End-to-End Architecture Diagrams)

### Mermaid Architecture Flowchart (End-to-End Sync & Async Flow)

```mermaid
flowchart TD
    Client["Client (Web and Mobile App)"] -->|"HTTPS REST + Idempotency-Key"| Nginx["Nginx Load Balancer (HA Edge)"]
    Nginx -->|"Check IP and User Quota"| RateLimiter["Rate Limiter (Token Bucket)"]
    RateLimiter -->|"429 Too Many Requests"| Client
    RateLimiter -->|"Allowed Traffic"| WaitingRoom["Virtual Waiting Room (Admission Control)"]
    WaitingRoom -->|"Hold in Queue (Position and Polling)"| Client
    WaitingRoom -->|"Valid Admission Token"| API["Backend API (Stateless Go + Gin Pods)"]

    subgraph FastPath["In-Memory Coordination Layer"]
        Redis["Redis Cluster / Sentinel (Stock Cache, Seat Lock, Queue, Idempotency)"]
    end

    API <-->|"RESP Atomic Ops and Lua"| Redis

    subgraph AsyncPipeline["Asynchronous Processing Layer"]
        MQ["RabbitMQ Cluster (Quorum Queues: orders, reservations, webhooks, dlx)"]
        Worker["Go Worker Pool (Order, Expiry, Webhook, Notification Consumers)"]
    end

    API -->|"AMQP Publish (Persistent + Confirm)"| MQ
    MQ -->|"AMQP Consume (Manual Ack + Prefetch)"| Worker

    subgraph DataLayer["Authoritative Transactional Data Layer"]
        PgBouncer["PgBouncer Pool (Transaction Mode)"]
        PGPrimary["PostgreSQL Primary (ACID Writes)"]
        PGReplica["PostgreSQL Read Replicas (Catalog Reads)"]
    end

    API -->|"Catalog Read (Cache Miss)"| PGReplica
    API -->|"Sync Reservation Write (via Pool)"| PgBouncer
    Worker -->|"Order, Settlement, Expiry SQL"| PgBouncer
    PgBouncer --> PGPrimary
    PGPrimary -.->|"Streaming Replication"| PGReplica

    subgraph ExternalPayment["External Payment Layer"]
        PGW["Payment Gateway (External Provider)"]
    end

    API -->|"Create Checkout Session (HTTPS + Timeout)"| PGW
    Worker -->|"Reconciliation / Refund API"| PGW
    PGW -->|"Inbound Signed HTTPS Webhook"| Nginx
```

### Companion ASCII Flow Diagram (Sync vs Async Boundary)

```
================================================================================
                        SYNCHRONOUS PATH (LOW LATENCY)
================================================================================
[Client: 100k Users]
         |
         | (1) HTTPS Request + X-Queue-Token + Idempotency-Key
         v
[Nginx Load Balancer (Active-Active HA)] ---> TLS Termination & least_conn
         |
         v
[Rate Limiter (Redis Token Bucket)] --------> Bot/Flood? -> HTTP 429 Fail-Fast
         |
         v
[Virtual Waiting Room (queue:waiting)] -----> Not Admitted? -> HTTP 202 Queue
         | (passed admission control)
         v
[Backend API: Stateless Go + Gin Pods] <====> [Redis Sentinel/Cluster]
         |                                    - stock:tier:{tier_id}
         |                                    - lock:seat:{event_id}:{seat_code}
         |                                    - idemp:{user_id}:{key}
         |
         +---(Catalog Read Cache Miss)------> [PostgreSQL Read Replica]
         |
         +---(Fast Reservation / Order)-----> [PgBouncer] ---> [PostgreSQL Primary]
         |
         +---(Create Payment Session)-------> [Payment Gateway API]
         |                                           |
         | (2) Publish Event (Non-Blocking)          | (Webhook Callback:
         v                                           |  HMAC Verified -> Enqueue
=====================================================|===== -> 200 OK Fast) ====
                       ASYNCHRONOUS PATH (DECOUPLED) |
=====================================================v==========================
[RabbitMQ 3-Node Cluster (Quorum Queues)]
  |-- ticketing.orders        (order.created, order.paid)
  |-- ticketing.reservations  (reservation.expired via 10m TTL + DLX)
  |-- ticketing.webhooks      (payment.webhook.received)
  +-- ticketing.dlx           (dead-letter queues for inspection & replay)
         |
         | (Manual Ack + Bounded Prefetch)
         v
[Go Worker Pool (Autoscaled by Queue Depth)]
  |-- Order & Ticket Worker   --> Downstream persistence / QR E-Ticket / Email
  |-- Expiration Worker       --> Release unpaid stock & seats after 10 minutes
  +-- Webhook Worker          --> Transition payments & orders -> PAID/FAILED
         |
         v
[PgBouncer] ---> [PostgreSQL Primary (ACID Source of Truth)]
```

## 5. Core Implementation Logic (Nginx Config & Go + Gin Layered Architecture)

This section demonstrates two production building blocks for the architecture above: (1) an Nginx upstream load-balancer and edge protection configuration, and (2) stateless Go + Gin Layered Architecture wiring (`handler -> service -> repository`) connected to Redis, RabbitMQ, and PostgreSQL.

### 1. Nginx Upstream Load Balancer & Edge Protection Config

```nginx
# /etc/nginx/conf.d/ticketing-api.conf

# Edge rate-limit zone keyed by client IP (10 MB holds ~160,000 IP states)
limit_req_zone $binary_remote_addr zone=edge_reserve_limit:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=edge_conn_per_ip:10m;

# Stateless Go + Gin pod pool (in Kubernetes, backed by a Service / Ingress controller)
upstream ticketing_api_pool {
    least_conn; # Route to the pod with the fewest active in-flight connections

    server 10.0.1.11:8080 max_fails=3 fail_timeout=15s;
    server 10.0.1.12:8080 max_fails=3 fail_timeout=15s;
    server 10.0.1.13:8080 max_fails=3 fail_timeout=15s;

    # Keep upstream TCP connections warm to eliminate handshake overhead
    keepalive 256;
    keepalive_requests 10000;
    keepalive_timeout 60s;
}

server {
    listen 443 ssl http2;
    server_name api.ticketing.example.com;

    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;
    ssl_session_cache   shared:SSL:20m;
    ssl_session_timeout 10m;

    # Baseline defense against slowloris and oversized payloads
    client_max_body_size 1m;
    client_body_timeout  5s;
    send_timeout         10s;

    # Flash-sale critical ticket reservation endpoint
    location ~ ^/v1/events/[^/]+/reservations$ {
        # Absorb short bursts up to 20 requests, reject excess immediately with 429
        limit_req zone=edge_reserve_limit burst=20 nodelay;
        limit_req_status 429;
        limit_conn edge_conn_per_ip 20;

        proxy_pass http://ticketing_api_pool;
        proxy_http_version 1.1;
        proxy_set_header Connection ""; # Must be cleared to enable upstream keepalive!
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Request-ID $request_id;

        # Strict timeouts: fail fast rather than stalling Nginx worker processes
        proxy_connect_timeout 1s;
        proxy_send_timeout    3s;
        proxy_read_timeout    5s;

        # CRITICAL: Do NOT auto-retry non-idempotent POST on timeout;
        # only retry if the initial TCP connection failed before dispatch.
        proxy_next_upstream error;
        proxy_next_upstream_tries 2;
    }

    # Payment Gateway webhook endpoint (bypass aggressive IP rate limits; enforce allowlist + HMAC in Go)
    location = /v1/webhooks/payments {
        # Restrict strictly to official Payment Gateway egress CIDRs (example range)
        allow 203.0.113.0/24;
        deny all;

        proxy_pass http://ticketing_api_pool;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Request-ID $request_id;

        proxy_connect_timeout 1s;
        proxy_read_timeout    3s;
    }

    # Lightweight health check for L4 Load Balancers / Kubernetes probes
    location = /healthz {
        proxy_pass http://ticketing_api_pool;
        access_log off;
    }
}
```

#### Step-by-Step Nginx Configuration Walkthrough
1. **`limit_req_zone` & `limit_conn_zone`**: Filters coarse IP floods directly inside Nginx shared memory before requests consume Go goroutines or Redis commands. Using `burst=20 nodelay` absorbs legitimate bursts from shared office/carrier NAT IPs while returning `429 Too Many Requests` immediately for excess traffic instead of queuing requests in Nginx.
2. **`upstream ticketing_api_pool` with `least_conn` + `keepalive 256`**: `least_conn` outperforms round-robin when endpoint latencies vary widely (5ms catalog reads vs 40ms reservations). Setting `keepalive 256` must be paired with `proxy_http_version 1.1` and `proxy_set_header Connection ""` so upstream TCP sockets are reused and ephemeral ports are never exhausted.
3. **`proxy_next_upstream error` (excluding `timeout`)**: Automatically retrying `POST /reservations` on `timeout` risks dispatching duplicate mutations while the first pod is still executing the transaction. Retrying is safe only when the initial TCP connection fails (`error`) before payload transmission.
4. **Dedicated `/v1/webhooks/payments` Location**: Isolates Payment Gateway callbacks from strict per-IP rate limits so thousands of legitimate settlement webhooks from the provider's egress IPs are not rejected with `429`, relying instead on CIDR allowlisting and HMAC signature verification in Go.

---

### 2. Go + Gin Layered Architecture Wiring (`Handler -> Service -> Repository` + Redis & RabbitMQ)

The code below illustrates how a stateless Go + Gin pod wires clean dependency injection and separates the synchronous reservation critical path (queue verification, Redis fast-path pre-check, PostgreSQL authoritative write) from the asynchronous RabbitMQ event pipeline:

```go
package main

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/google/uuid"
	amqp "github.com/rabbitmq/amqp091-go"
	"github.com/redis/go-redis/v9"
)

// ==================== DOMAIN & CONTRACTS ====================

var (
	ErrQueueTokenInvalid = errors.New("waiting room token is invalid or expired")
	ErrSoldOut           = errors.New("ticket tier is sold out")
)

type ReserveRequest struct {
	TierID   string `json:"tier_id" binding:"required"`
	Quantity int    `json:"quantity" binding:"required,min=1,max=4"`
}

type Reservation struct {
	ID        string    `json:"reservation_id"`
	EventID   string    `json:"event_id"`
	TierID    string    `json:"tier_id"`
	UserID    string    `json:"user_id"`
	Quantity  int       `json:"quantity"`
	Status    string    `json:"status"`
	ExpiresAt time.Time `json:"expires_at"`
}

type ReservationRepository interface {
	CreateReservationTx(ctx context.Context, r *Reservation) error
}

type FastStockCoordinator interface {
	VerifyAdmissionToken(ctx context.Context, eventID, userID, token string) (bool, error)
	DecrementStockFastPath(ctx context.Context, tierID string, qty int) (int64, error)
	RollbackStockFastPath(ctx context.Context, tierID string, qty int) error
}

type EventPublisher interface {
	PublishOrderEvent(ctx context.Context, routingKey string, payload any) error
}

// ==================== REPOSITORY LAYER (PostgreSQL) ====================

type PostgresReservationRepo struct {
	db *sql.DB
}

func (p *PostgresReservationRepo) CreateReservationTx(ctx context.Context, r *Reservation) error {
	tx, err := p.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// Protect the connection pool from unbounded lock waits
	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return fmt.Errorf("set lock_timeout: %w", err)
	}

	// 1. Authoritative atomic conditional update on the canonical ticket_tiers table
	var remaining int
	err = tx.QueryRowContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    updated_at = NOW()
		WHERE id = $2
		  AND available_stock >= $1
		RETURNING available_stock
	`, r.Quantity, r.TierID).Scan(&remaining)
	if errors.Is(err, sql.ErrNoRows) {
		return ErrSoldOut
	}
	if err != nil {
		return fmt.Errorf("deduct ticket_tiers stock: %w", err)
	}

	// 2. Persist reservation with canonical 10-minute expiration TTL
	_, err = tx.ExecContext(ctx, `
		INSERT INTO reservations (id, event_id, tier_id, user_id, quantity, status, expires_at, created_at)
		VALUES ($1, $2, $3, $4, $5, 'ACTIVE', $6, NOW())
	`, r.ID, r.EventID, r.TierID, r.UserID, r.Quantity, r.ExpiresAt)
	if err != nil {
		return fmt.Errorf("insert reservation: %w", err)
	}

	return tx.Commit()
}

// ==================== REDIS COORDINATION ADAPTER ====================

type RedisCoordinator struct {
	rdb *redis.Client
}

// atomicDecrScript atomically prevents the Redis fast-path counter from dropping below zero
var atomicDecrScript = redis.NewScript(`
local current = tonumber(redis.call("GET", KEYS[1]) or "-1")
local qty = tonumber(ARGV[1])
if current < qty then
	return -1
end
return redis.call("DECRBY", KEYS[1], qty)
`)

func (rc *RedisCoordinator) VerifyAdmissionToken(ctx context.Context, eventID, userID, token string) (bool, error) {
	key := fmt.Sprintf("queue:waiting:%s:admitted:%s", eventID, userID)
	val, err := rc.rdb.Get(ctx, key).Result()
	if errors.Is(err, redis.Nil) {
		return false, nil
	}
	if err != nil {
		return false, err
	}
	return val == token, nil
}

func (rc *RedisCoordinator) DecrementStockFastPath(ctx context.Context, tierID string, qty int) (int64, error) {
	key := fmt.Sprintf("stock:tier:%s", tierID)
	return atomicDecrScript.Run(ctx, rc.rdb, []string{key}, qty).Int64()
}

func (rc *RedisCoordinator) RollbackStockFastPath(ctx context.Context, tierID string, qty int) error {
	key := fmt.Sprintf("stock:tier:%s", tierID)
	return rc.rdb.IncrBy(ctx, key, int64(qty)).Err()
}

// ==================== RABBITMQ PUBLISHER ADAPTER ====================

type RabbitMQPublisher struct {
	ch *amqp.Channel
}

func (p *RabbitMQPublisher) PublishOrderEvent(ctx context.Context, routingKey string, payload any) error {
	body, err := json.Marshal(payload)
	if err != nil {
		return fmt.Errorf("marshal event payload: %w", err)
	}

	return p.ch.PublishWithContext(
		ctx,
		"ticketing.orders", // Canonical exchange
		routingKey,
		false,
		false,
		amqp.Publishing{
			ContentType:  "application/json",
			DeliveryMode: amqp.Persistent, // Survives broker restarts on quorum queues
			Timestamp:    time.Now().UTC(),
			Body:         body,
		},
	)
}

// ==================== SERVICE LAYER (Business Logic) ====================

type ReservationService struct {
	repo      ReservationRepository
	redis     FastStockCoordinator
	publisher EventPublisher
	logger    *slog.Logger
}

func (s *ReservationService) ReserveTickets(
	ctx context.Context,
	eventID, userID, queueToken string,
	req ReserveRequest,
) (*Reservation, error) {
	// 1. Confirm buyer passed the Virtual Waiting Room
	admitted, err := s.redis.VerifyAdmissionToken(ctx, eventID, userID, queueToken)
	if err != nil {
		return nil, fmt.Errorf("verify admission token: %w", err)
	}
	if !admitted {
		return nil, ErrQueueTokenInvalid
	}

	// 2. Redis fast-path pre-filtering (sheds 95%+ sold-out traffic before hitting PostgreSQL)
	remaining, err := s.redis.DecrementStockFastPath(ctx, req.TierID, req.Quantity)
	if err != nil {
		return nil, fmt.Errorf("redis stock pre-check: %w", err)
	}
	if remaining < 0 {
		return nil, ErrSoldOut
	}

	// 3. Authoritative PostgreSQL write (source of truth) with 10-minute reservation TTL
	res := &Reservation{
		ID:        uuid.NewString(),
		EventID:   eventID,
		TierID:    req.TierID,
		UserID:    userID,
		Quantity:  req.Quantity,
		Status:    "ACTIVE",
		ExpiresAt: time.Now().UTC().Add(10 * time.Minute),
	}

	if err := s.repo.CreateReservationTx(ctx, res); err != nil {
		// Compensate Redis counter if the database transaction fails or rejects the reservation
		if rbErr := s.redis.RollbackStockFastPath(ctx, req.TierID, req.Quantity); rbErr != nil {
			s.logger.Error("failed to rollback redis stock counter", "tier_id", req.TierID, "err", rbErr)
		}
		return nil, err
	}

	// 4. Asynchronous path: emit event for expiration scheduling & background processing
	//    (Chapter 10 hardens this step via the Transactional Outbox Pattern to eliminate dual-write gaps)
	if err := s.publisher.PublishOrderEvent(ctx, "order.created", res); err != nil {
		s.logger.Warn("failed to publish order.created event, deferring to reconciliation", "reservation_id", res.ID, "err", err)
	}

	return res, nil
}

// ==================== HANDLER LAYER (HTTP / Gin) ====================

type ReservationHandler struct {
	svc *ReservationService
}

func (h *ReservationHandler) Reserve(c *gin.Context) {
	var req ReserveRequest
	if err := c.ShouldBindJSON(&req); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid reservation payload"})
		return
	}

	eventID := c.Param("event_id")
	userID := c.GetString("auth_user_id") // Populated by stateless JWT middleware
	queueToken := c.GetHeader("X-Queue-Token")

	// Bound end-to-end execution below the Nginx upstream read timeout
	ctx, cancel := context.WithTimeout(c.Request.Context(), 3*time.Second)
	defer cancel()

	res, err := h.svc.ReserveTickets(ctx, eventID, userID, queueToken, req)
	if err != nil {
		switch {
		case errors.Is(err, ErrQueueTokenInvalid):
			c.JSON(http.StatusForbidden, gin.H{"error": err.Error()})
		case errors.Is(err, ErrSoldOut):
			c.JSON(http.StatusConflict, gin.H{"error": err.Error()})
		default:
			c.JSON(http.StatusInternalServerError, gin.H{"error": "service busy, please retry"})
		}
		return
	}

	c.JSON(http.StatusCreated, res)
}

// ==================== APPLICATION BOOTSTRAP (main) ====================

func NewRouter(handler *ReservationHandler, authMiddleware gin.HandlerFunc) *gin.Engine {
	gin.SetMode(gin.ReleaseMode)
	r := gin.New()
	r.Use(gin.Recovery())

	r.GET("/healthz", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "ok"})
	})

	v1 := r.Group("/v1")
	v1.Use(authMiddleware)
	{
		v1.POST("/events/:event_id/reservations", handler.Reserve)
	}
	return r
}

func startServer(router *gin.Engine) {
	srv := &http.Server{
		Addr:              ":8080",
		Handler:           router,
		ReadHeaderTimeout: 2 * time.Second,
		ReadTimeout:       5 * time.Second,
		WriteTimeout:      10 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	go func() {
		if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
			slog.Error("http server listen failed", "err", err)
			os.Exit(1)
		}
	}()

	// Graceful shutdown when Kubernetes sends SIGTERM during scale-in or rolling deploys
	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	<-quit

	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
	defer cancel()
	_ = srv.Shutdown(ctx)
}
```

#### Step-by-Step Go + Gin Code Walkthrough
1. **Clean Interface Boundaries (`ReservationRepository`, `FastStockCoordinator`, `EventPublisher`)**: The service layer never couples directly to `*sql.DB`, `*redis.Client`, or `*amqp.Channel`. This isolates business logic for deterministic unit testing and enables infrastructure adapters to evolve independently of HTTP handlers.
2. **Stateless Execution Across `Handler -> Service`**: `ReservationHandler` extracts request parameters (`event_id`, `auth_user_id` from stateless JWT middleware, and `X-Queue-Token`), attaches a 3-second `context.WithTimeout` aligned under Nginx's 5-second `proxy_read_timeout`, and delegates to `ReservationService`. Zero mutable request state is retained in pod memory.
3. **Defense-in-Depth Across Redis + PostgreSQL**:
   - First, `VerifyAdmissionToken` checks that the caller legitimately cleared the Virtual Waiting Room (`queue:waiting:...`).
   - Second, `DecrementStockFastPath` executes an atomic Lua script against `stock:tier:{tier_id}` in Redis to shed tens of thousands of sold-out requests before they ever touch PostgreSQL.
   - Third, `CreateReservationTx` performs the authoritative conditional deduction `WHERE available_stock >= $1` inside PostgreSQL, calling `RollbackStockFastPath` as compensation if the database rejects or fails the transaction.
4. **RabbitMQ Decoupling & Graceful Shutdown**: Once the `ACTIVE` reservation commits, `PublishOrderEvent` emits a persistent message to `ticketing.orders` so downstream notifications and lifecycle handling execute asynchronously in worker pods. On `SIGTERM`, `srv.Shutdown(ctx)` drains in-flight requests cleanly for up to 15 seconds so no active buyer transaction is aborted mid-flight.

## 6. Trade-offs (Pros & Cons)

### Architectural Comparison Matrix

| Dimension | Direct Synchronous Monolith | Layered & Decoupled Ticketing Architecture |
| :--- | :--- | :--- |
| **Burst Survival (100k Users)** | Collapses rapidly (DB connection pool saturates in seconds) | High; surges are shaped across Edge, Rate Limiter, Waiting Room, and RabbitMQ |
| **Checkout User Latency** | High & erratic (blocked on external gateway & email I/O) | Low & predictable (only the critical reservation path runs synchronously) |
| **Operational Complexity** | Low (1 binary + 1 database) | High (Nginx HA, Redis Sentinel/Cluster, RabbitMQ, PgBouncer, multiple worker pools) |
| **Data Consistency Model** | Straightforward single-transaction strong consistency | Hybrid: strong ACID consistency for stock/reservations, eventual consistency for notifications & read projections |
| **Debugging Effort** | Simple single-log inspection | Requires distributed tracing (`X-Request-ID` / OpenTelemetry) spanning API and Workers |

### Pros
- **Blast Radius Containment**: If email delivery, PDF e-ticket generation, or analytics services fail, ticket reservations and payments continue smoothly because messages remain safely durable in RabbitMQ.
- **Independent Layer Scaling**: Teams can scale Go API pods during the initial click surge, then scale Worker pods minutes later when payment webhooks flood in, without over-provisioning unrelated layers.
- **Maximum Database Protection**: PostgreSQL Primary only processes authenticated, rate-limited, waiting-room-admitted, Redis-pre-filtered write traffic.

### Cons
- **Higher Infrastructure & Operational Overhead**: Operating HA Redis, a 3-node RabbitMQ cluster, and multi-AZ PostgreSQL + PgBouncer demands infrastructure automation, proactive observability, and regular failover drills.
- **Transient Sync Gaps (*Dual-Write & Cache Drift*)**: Writing to Redis/PostgreSQL and publishing to RabbitMQ in separate network calls can leave inconsistent states if a pod crashes mid-flight (solved systematically via the **Transactional Outbox Pattern** in Chapter 10).
- **Async UX Complexity**: Clients cannot expect a finalized e-ticket PDF in the immediate checkout HTTP response and must handle transitional states (`ACTIVE -> PENDING_PAYMENT -> PAID`) via polling, SSE, or WebSockets.

## 7. When to Use vs When to Avoid

### When to Use
- **Extreme Demand-to-Inventory Ratios**: Stadium concerts, championship finals, or flash sales where demand exceeds supply by 5:1 to 20:1+ (e.g., 100,000 users competing for 5,000 tickets within minutes).
- **Slow External Dependencies in the Critical Path**: Workflows integrating third-party Payment Gateways, fraud checks, QR/PDF rendering, and multi-channel messaging that must never block checkout HTTP handlers.
- **Strict Zero-Overselling & High Availability SLAs**: Platforms that cannot tolerate single-node outages (SPOF) or double-booked seats.

### When to Avoid
- **Small Internal or Low-Traffic Ticketing (< 50 Peak RPS)**: Campus seminars or company events with a few hundred attendees. A single Go monolith backed by PostgreSQL using an Atomic Conditional Update is dramatically faster to ship, cheaper to operate, and simpler to debug than a Waiting Room + RabbitMQ Cluster + Redis Sentinel stack.
- **Teams Without Observability Foundations**: Adopting distributed asynchronous pipelines without centralized logging, queue lag metrics, and Dead Letter Queue alerts turns routine production bugs into silent data losses.

## 8. Key Observability Metrics (Monitoring Dashboard)

Monitoring the full pipeline end-to-end requires layer-specific signals (covered in depth in Chapter 12 and in the [Prometheus](../../../monitoring-and-observability/prometheus/README.en.md) and [OpenTelemetry](../../../monitoring-and-observability/opentelemetry/README.en.md) reference guides):

- **Edge & Nginx**: `nginx_http_requests_total` (broken down by `2xx/429/502/504`), `nginx_connections_active`, and `nginx_upstream_response_time_seconds` (P95/P99). Rising `502/504` counts warn that Go pods are saturated or exceeding upstream timeouts.
- **Rate Limiter & Waiting Room**: `429 Too Many Requests` rejection rate, active queue length in `queue:waiting:{event_id}`, and admission release rate (users admitted per minute).
- **Backend API (Go + Gin)**: Per-route P50/P95/P99 latency, `5xx` error rate, active goroutine count (`go_goroutines`), and Garbage Collector pause duration.
- **Redis**: P99 command latency (target < 2ms), cache hit/miss ratio, memory utilization against `maxmemory`, and `evicted_keys` (must remain `0` on lock/queue clusters).
- **RabbitMQ & Workers**: `rabbitmq_queue_messages_ready` (backlog depth), `rabbitmq_queue_messages_unacked`, consumer acknowledgement rate, and Dead Letter Queue depth (`*.dlq` — must trigger alerts whenever > 0).
- **PgBouncer & PostgreSQL**: PgBouncer waiting clients (`cl_waiting` should stay near `0`), `pg_stat_activity` sessions waiting on `Lock`, Read Replica replication lag (milliseconds), and Primary CPU/IOPS utilization.
- **Payment Gateway**: Outbound API latency, external timeout/failure rate, and webhook-to-`PAID` settlement lag.

## 9. Real-World Case Studies

### Evolving a Ticketing Platform from a Synchronous Monolith to a 100,000-User Decoupled Pipeline

- **The Engineering Problem**:
  A concert ticketing platform operated 6 monolithic backend servers behind a single Nginx instance connected directly to a single PostgreSQL Primary (capped at 250 connections). When 5,000 international concert tickets launched at 10:00 AM under 100,000 concurrent users:
  1. By second 3, all 250 PostgreSQL connections were exhausted because every reservation transaction held its DB connection open while synchronously calling the Payment Gateway API (averaging 1.2 seconds).
  2. By second 12, the lone Nginx node ran out of ephemeral ports and hit 100% CPU from TLS handshakes without upstream keep-alive, returning `502/504` on 78% of incoming requests.
  3. Engineers attempted to launch 10 emergency servers, but local in-RAM seat locks failed to synchronize across nodes, causing dozens of double-booked seats.

- **The Architectural Solution**:
  1. **HA Edge & Traffic Shaping**: Nginx was expanded to 3 Active-Active nodes behind a Cloud NLB with `least_conn`, `keepalive 256`, and edge IP rate limiting. Behind Nginx, engineers added per-user Redis Token Bucket rate limiting and a Virtual Waiting Room admitting a steady 1,500 buyers per minute into checkout.
  2. **Stateless Backend + Redis Fast-Path**: The Go + Gin backend was refactored into a 100% stateless Layered Architecture (`Handler -> Service -> Repository`), moving all seat locks and fast-path stock counters into Multi-AZ Redis Sentinel.
  3. **Sync/Async Split with RabbitMQ & PgBouncer**: Reservations and stock deductions executed as sub-10ms transactions via PgBouncer into a Multi-AZ PostgreSQL Primary. Payment webhook processing, PDF e-ticket rendering, emails, and 10-minute expiration releases moved entirely onto a 3-node RabbitMQ cluster (Quorum Queues) and autoscaling Go Worker Pools.

- **The Engineering Outcome**:
  - The full 5,000-ticket drop under 100,000 concurrent users completed smoothly with zero downtime (`0` `502/504` errors for admitted buyers).
  - PostgreSQL Primary connection utilization stayed cleanly below 40% throughout peak load thanks to PgBouncer pooling and Redis pre-filtering.
  - Overselling and duplicate seat bookings dropped to **0 tickets**, while all 5,000 e-tickets rendered and delivered asynchronously without slowing down checkout latency.

## 10. Production Gotchas

1. **Enabling Nginx `keepalive` Without `proxy_http_version 1.1` and `Connection ""`**:
   By default Nginx speaks HTTP/1.0 to upstreams and sends `Connection: close`. Without overriding both directives, `keepalive 256` is silently ignored and Nginx exhausts ephemeral ports (`TIME_WAIT`) under burst load.  
   *Mitigation*: Always pair `keepalive` in `upstream` with `proxy_http_version 1.1;` and `proxy_set_header Connection "";` inside every proxied `location`.
2. **Hiding Local State Leaks Behind Sticky Sessions**:
   Enabling `ip_hash` or cookie-based sticky sessions in Nginx to mask in-RAM sessions or locks skews load heavily (thousands of mobile users share carrier NAT IPs) and still loses state whenever a pod restarts.  
   *Mitigation*: Eliminate all local mutable state from Go pods, store shared state in Redis/PostgreSQL, and balance with `least_conn`.
3. **Calling External Payment Gateways Inside a Database Transaction**:
   Holding `BEGIN ... COMMIT` open while waiting on an external Payment Gateway HTTP response allows a single 3-second network stall to block connection slots and lock hot inventory rows for thousands of buyers.  
   *Mitigation*: Commit local reservation state immediately, call the Payment Gateway outside the database transaction, and finalize settlement asynchronously via signed webhooks + RabbitMQ.
4. **Accidentally Introducing Redis or PgBouncer as a New SPOF**:
   Teams deploy multi-pod Go APIs and Multi-AZ PostgreSQL but route all traffic through a single standalone Redis node or a single PgBouncer container—causing a full outage whenever that single node restarts.  
   *Mitigation*: Ensure every critical-path infrastructure tier (Nginx, Redis, RabbitMQ, PgBouncer, PostgreSQL) runs multi-node across AZs with regularly tested automated failover.
5. **Sharing One Redis Eviction Policy Across Cache and Coordination Keys**:
   Running catalog caches (`allkeys-lru`) on the same Redis instance as active seat locks (`lock:seat:*`) and waiting room queues (`queue:waiting:*`) risks Redis silently evicting active locks or queue tickets when memory fills up.  
   *Mitigation*: Isolate **Cache Redis** (`allkeys-lru`) from **Coordination/Lock/Queue Redis** (`noeviction`).

## 11. Key Takeaways

1. **Layered Pipelines Protect the Database**: Routing traffic through `Client -> Nginx -> Rate Limiter -> Waiting Room -> Stateless Go API -> Redis -> RabbitMQ -> Worker -> PostgreSQL (+ PgBouncer) -> Payment Gateway` guarantees that only validated, controlled write traffic reaches the transactional database.
2. **Draw a Hard Sync vs Async Boundary**: Keep the synchronous path strictly focused on instant buyer feedback (admission checks, reservation + 10-minute timer, fast webhook acks), and offload slow or failure-prone work (settlement, PDF e-tickets, emails, expirations) to RabbitMQ workers.
3. **Stateless Services Unlock Horizontal Scaling**: Go + Gin APIs and Workers scale out effortlessly because all shared state lives in Redis and PostgreSQL, while PostgreSQL Primary starts with vertical scaling + PgBouncer + Read Replicas for read offloading.
4. **Eliminate SPOFs End-to-End**: High availability must span every single hop—Active-Active Nginx, Redis Sentinel/Cluster, RabbitMQ 3-node Quorum Queues, multi-instance PgBouncer, and Multi-AZ PostgreSQL Primary-Standby.
5. **Interview Takeaway**: In a senior backend system design interview for ticketing, start by explaining *why* 100,000 concurrent users cannot hit PostgreSQL directly, clearly separate **synchronous vs asynchronous** workflows, emphasize **stateless horizontal scaling**, and proactively call out **SPOF mitigations and bottlenecks** at every layer.

---

**Chapter Navigation:**
- Previous Chapter: [01. Introduction to High-Throughput Systems](../01-high-throughput-fundamentals/README.en.md)
- Next Chapter: [03. Concurrency Control & Race Condition](../03-concurrency-control/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
