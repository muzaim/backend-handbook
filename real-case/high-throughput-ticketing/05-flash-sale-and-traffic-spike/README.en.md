# 05. Flash Sale & Traffic Spike Handling

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

At the opening of a national stadium concert sale, **100,000 users simultaneously attempt to buy 5,000 concert tickets** at exactly `T=00:00:00`. Prospective buyers have had the event page open for 10 minutes watching a server-synchronized countdown timer. The instant the **"Buy Tickets"** button activates, a massive wave of requests (*thundering herd*) hits the API vertically within a single second—not as a gradual linear ramp-up.

The demand-to-supply ratio is **20:1** (95,000 users are mathematically guaranteed not to get a ticket), even before accounting for automated scalper bots, multi-tab buyers, and double-click retry storms triggered whenever page latency degrades by even 1–2 seconds.

If all 100,000 requests pass straight through the Go Gin backend to PostgreSQL without layered traffic defense:
- **PostgreSQL collapses in < 3 seconds**: With `max_connections = 200`, 99,800 requests pile up waiting for database sockets or fail immediately with `too many clients already`.
- **Cascading timeouts & Retry Storm**: Goroutines across Go Gin pods block waiting on exhausted DB pools until timeouts fire, returning HTTP `502`/`504`. Users and mobile clients immediately mash refresh, multiplying traffic from 100,000 to 300,000+ requests per minute.
- **Reactive autoscaling arrives too late**: Kubernetes Horizontal Pod Autoscaler (HPA) typically requires 30–90 seconds to observe CPU spikes, pull container images, and pass readiness probes—by which point all 5,000 tickets are already gone or the entire platform is offline within the first 10 seconds.

**The Engineering Solution:**
Deploy a **multi-layer funnel filtering architecture**—spanning CDN/Edge caching, Nginx Load Balancing, Distributed Rate Limiting, a Virtual Waiting Room with Admission Control, Redis Stock Pre-Checks, RabbitMQ Bounded Queues, and PgBouncer—so that **PostgreSQL never receives 100,000 direct requests**, processing instead a smooth, strictly bounded stream of valid transactional writes.

## 2. What Is It and What Is It For?

**Flash Sale & Traffic Spike Handling** is a coordinated set of traffic-shaping and resilience patterns engineered to absorb sudden, extreme step-function traffic bursts and convert them into steady, bounded workloads that protect stateful downstream storage.

Core building blocks of a production concert flash-sale architecture:

1. **Traffic Spike Anatomy (*Thundering Herd*)**:
   During a scheduled drop (`T=00:00:00`), traffic jumps vertically from hundreds of RPS to tens of thousands of RPS in under a second. Unlike organic diurnal curves, this vertical step-function overwhelms systems that rely purely on reactive autoscaling.
2. **Load Balancing ([Nginx](../../../tools-and-technologies/nginx/README.en.md))**:
   Distributes inbound traffic evenly across stateless Go Gin pods using `least_conn` (routing new requests to the pod with the fewest active connections) paired with upstream `keepalive` pools to eliminate repeated TCP/TLS handshake overhead.
3. **Rate Limiting ([Rate Limiting](../../../traffic-and-edge/rate-limiting/README.en.md) — Token Bucket vs Leaky Bucket)**:
   Enforces request quotas per client IP at the edge and per authenticated account (`ratelimit:user:{user_id}`) at the application layer so no single user or bot can flood the API with hundreds of clicks per second.
4. **Virtual Waiting Room (Virtual Queue)**:
   Buffers the 100,000-user surge inside an in-memory Redis Sorted Set (`queue:waiting:{event_id}`) ordered by arrival timestamp (*FIFO fairness*). Users track their queue rank via jittered polling or Server-Sent Events (SSE) without touching the database.
5. **Request Throttling & Admission Control**:
   An explicit concurrency gate that admits only a controlled batch—such as **1,500–2,000 active users** at any given time—into the checkout flow using short-lived, cryptographically signed **JWT/HMAC admission tokens**.
6. **Horizontal Scaling (Stateless Go Gin Pods + HPA)**:
   Keeps Go Gin pods 100% stateless (zero in-memory sessions or local-only rate limit counters) so pods can be pre-scaled ahead of `T=00:00:00` and auto-scaled via Kubernetes HPA for post-spike tail traffic.
7. **Database Connection Pooling (Go `sql.DB` + [PgBouncer](../../../tools-and-technologies/pgbouncer/README.en.md))**:
   Caps per-pod connections via Go's `SetMaxOpenConns` and multiplexes hundreds of logical application connections into 100–200 physical PostgreSQL connections using **PgBouncer `transaction` pooling**.
8. **Backpressure & Load Shedding**:
   Overload protection mechanisms: enforcing bounded queue capacities, rejecting excess load immediately (*fail-fast*) with HTTP `429 Too Many Requests` or `503 Service Unavailable` plus `Retry-After` headers, and shedding non-critical endpoints to preserve core checkout availability.

## 3. Why Is It Needed at High Throughput?

Without layered traffic control on a 100,000-user vs 5,000-ticket drop:

1. **PostgreSQL Is Not Built for 100,000 Concurrent Connections**:
   Each physical PostgreSQL connection spawns a dedicated OS backend process (~5–10 MB RAM plus scheduler context switching and lock contention). Opening thousands of simultaneous connections degrades total throughput into severe thrashing.
2. **Enforcing Fairness and Predictable UX**:
   Without a Virtual Waiting Room, tickets go not to the earliest buyers, but to whoever spams requests fastest or runs aggressive bot scripts. A waiting room replaces frustrating `504 Gateway Timeout` errors with a transparent, ordered queue position.
3. **Stopping Cascading Failures**:
   When any downstream tier slows down, explicit backpressure (`429`/`503` + `Retry-After`) prevents goroutine pileups inside Go Gin pods and stops RabbitMQ queues or server RAM from triggering Out-Of-Memory (OOM) crashes.
4. **Infrastructure Cost Efficiency**:
   Provisioning a primary PostgreSQL cluster capable of absorbing 100,000 direct concurrent queries is both architecturally impractical and prohibitively expensive. Filtering 98% of excess traffic at CDN, Nginx, and Redis costs orders of magnitude less per request than disk-backed ACID transactions.

## 4. How It Works

### A. Multi-Layer Flash Sale Funnel Architecture

The core principle is **progressive traffic shedding** across every layer so PostgreSQL only executes the tiny fraction of requests that represent legitimate ticket reservations:

```
================================================================================
T = 00:00:00  |  100,000 CONCURRENT USERS  -->  5,000 CONCERT TICKETS
================================================================================
                                    |
                                    v
+------------------------------------------------------------------------------+
| LAYER 1: CDN & Edge Caching                                                  |
| - Serves static event landing pages, venue maps, JS/CSS, & event metadata    |
| - Absorbs ~100% of static read traffic before it reaches origin servers      |
+------------------------------------------------------------------------------+
                                    |  (API calls & "Buy Tickets" clicks)
                                    v
+------------------------------------------------------------------------------+
| LAYER 2: Nginx Load Balancer & Edge Protection                               |
| - TLS termination, HTTP/2, upstream least_conn + keepalive to 30 Go Gin pods |
| - Edge IP Rate Limit (Leaky Bucket) & Conn Limit -> drops bots/scrapers      |
| - Fail-fast rejection: HTTP 429 / 503 + Retry-After                          |
+------------------------------------------------------------------------------+
                                    |  (~80,000 - 90,000 legitimate buyers)
                                    v
+------------------------------------------------------------------------------+
| LAYER 3: Distributed Rate Limiter (Go Gin Middleware + Redis Lua)            |
| - Key: ratelimit:user:{user_id} (Token Bucket: small burst, steady refill)   |
| - Blocks rapid double-click spam per account (fail-fast HTTP 429)            |
+------------------------------------------------------------------------------+
                                    |  (1 queue join request per user)
                                    v
+------------------------------------------------------------------------------+
| LAYER 4: Virtual Waiting Room & Admission Control (Redis Sorted Set)         |
| - ZADD NX queue:waiting:{event_id} <timestamp_ms> <user_id>                  |
| - Jittered polling / SSE for queue rank (ZRANK) with zero DB queries         |
| - ADMISSION CAP: Admits only 1,500 - 2,000 active users to checkout at once! |
| - Admitted users receive a signed HMAC/JWT admission token (10-min TTL)      |
+------------------------------------------------------------------------------+
                                    |  (At most 1,500 - 2,000 active buyers)
                                    v
+------------------------------------------------------------------------------+
| LAYER 5: Redis Atomic Stock Pre-Check (Fast-Path Filter)                     |
| - Key: stock:tier:{tier_id} (atomic Lua DECRBY when stock >= qty)            |
| - Once stock hits 0 -> returns HTTP 409 Sold Out directly from RAM (< 1ms)   |
+------------------------------------------------------------------------------+
                                    |  (<= 5,000 valid reservation requests)
                                    v
+------------------------------------------------------------------------------+
| LAYER 6: RabbitMQ Bounded Queue & Go Worker Pool (Backpressure)              |
| - Bounded queue (x-max-length) smooths write spikes (load leveling)          |
| - Workers pull messages at controlled concurrency (bounded prefetch count)   |
+------------------------------------------------------------------------------+
                                    |  (Steady write rate, e.g., 300-500 TPS)
                                    v
+------------------------------------------------------------------------------+
| LAYER 7: PgBouncer (Transaction Pooling) --> PostgreSQL Primary              |
| - Go sql.DB SetMaxOpenConns(20) x 30 pods = 600 logical client connections   |
| - PgBouncer multiplexes --> 150 physical PostgreSQL backend connections      |
| - Atomic UPDATE ticket_tiers + INSERT reservations (ACID source of truth)    |
+------------------------------------------------------------------------------+
```

### B. Rate Limiting Algorithm Comparison: Token Bucket vs Leaky Bucket

These two algorithms complement each other across different layers of a ticketing stack:

```
1. TOKEN BUCKET (Used in Redis Lua: ratelimit:user:{user_id})
   +-------------------+
   | Refill: 2 tok/sec |---> [ o o o o o ] (Burst capacity = 5 tokens)
   +-------------------+          |
                                  v
   Request arrives --> Consume 1 token. If available: ALLOW (burst permitted!)
                       If bucket empty: FAIL-FAST (HTTP 429 + Retry-After)

2. LEAKY BUCKET (Used in Nginx limit_req & Queue Shaping)
   Request arrives (bursty) ---> \   o o o   / (Bounded queue capacity;
                                  \   o o   /   overflow -> DROP / HTTP 429)
                                   \__ o __/
                                       |
                                       v (Constant drip: exactly 10 req/sec)
                              Upstream / Downstream
```

| Dimension | Token Bucket | Leaky Bucket |
| :--- | :--- | :--- |
| **Burst Behavior** | **Permits bounded bursts** up to bucket capacity whenever tokens are accumulated | **Smooths output rate** to a constant pace; excess burst queues briefly or drops immediately |
| **Output Rate Profile** | Can spike momentarily up to capacity, then settles to the average refill rate | Strictly constant and predictable, ideal for shielding fragile downstreams |
| **Redis Memory Footprint** | Very compact: stores only 2 numbers (`tokens`, `last_refill_ms`) per user | Requires tracking queue state / drip schedule per bucket |
| **Best Architectural Layer** | **Per-user API Rate Limiter** (`ratelimit:user:{user_id}`), since a normal user legitimately fires 3–5 parallel requests when opening checkout | **Nginx Edge (`limit_req`) & Worker Consumers** to guarantee smooth traffic delivery to upstream services and DBs |

### C. Virtual Waiting Room & Admission Token Lifecycle

1. **Queue Entry (`T=00:00:00`)**: The buyer calls `POST /api/v1/events/{event_id}/queue/join`. The backend runs `ZADD queue:waiting:{event_id} NX <now_ms> <user_id>`. The `NX` flag guarantees that repeated clicks never overwrite the user's original arrival timestamp.
2. **Position Tracking**: Clients observe their `ZRANK` position via **SSE** (a single lightweight unidirectional push stream) or **jittered polling** (for example, `5s + random(0..2s)` to prevent synchronized polling waves).
3. **Controlled Promotion (*Admission Control*)**: A periodic admission promoter monitors the active checkout set (`queue:active:{event_id}`, capped at 1,500–2,000 users). Whenever slots open (via completed purchases or expired 10-minute sessions), the promoter pops the earliest `N` users from `queue:waiting:{event_id}` via `ZPOPMIN` and moves them into `queue:active:{event_id}`.
4. **Admission Token Issuance**: Promoted users receive a 10-minute **HMAC-SHA256 / JWT** signed admission token. Any request to `POST /api/v1/reservations` lacking a valid `X-Admission-Token` header is rejected with `403`/`429` before touching Redis inventory or PostgreSQL.

## 5. Core Implementation Logic

### 5.1. Nginx Configuration: Load Balancer (`least_conn` + `keepalive`) & Edge Rate Limiting

This configuration sits in front of 30 pre-warmed Go Gin pods during the ticket drop:

```nginx
http {
    # 1. Define IP Rate Limit (Leaky Bucket) & Connection Limit zones in shared memory
    limit_req_zone  $binary_remote_addr zone=checkout_ip:50m rate=10r/s;
    limit_req_zone  $binary_remote_addr zone=queue_poll_ip:50m rate=2r/s;
    limit_conn_zone $binary_remote_addr zone=conn_per_ip:20m;

    # 2. Go Gin upstream pool using least_conn and persistent keepalive sockets
    upstream ticketing_api {
        least_conn;

        server go-api-1.internal:8080 max_fails=3 fail_timeout=10s;
        server go-api-2.internal:8080 max_fails=3 fail_timeout=10s;
        server go-api-3.internal:8080 max_fails=3 fail_timeout=10s;
        # In Kubernetes, route via headless Service / Ingress EndpointSlice (e.g., 30 pods)

        keepalive 256;
        keepalive_requests 10000;
        keepalive_timeout 60s;
    }

    server {
        listen 443 ssl http2;
        server_name tickets.example.com;

        # Cap concurrent TCP connections per IP to contain aggressive scrapers/bots
        limit_conn conn_per_ip 20;
        limit_conn_status 429;

        # 3. Critical Checkout / Reservation path: fail-fast & tight timeouts
        location /api/v1/reservations {
            limit_req zone=checkout_ip burst=20 nodelay;
            limit_req_status 429;

            proxy_pass http://ticketing_api;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            proxy_connect_timeout 2s;
            proxy_send_timeout    3s;
            proxy_read_timeout    5s;

            # Avoid blind retries on mutating POSTs to prevent duplicate load amplification
            proxy_next_upstream error timeout;
            proxy_next_upstream_tries 2;

            error_page 429 503 = @throttled_response;
        }

        # 4. Waiting Room SSE stream: disable buffering for real-time rank pushes
        location /api/v1/events/ {
            limit_req zone=queue_poll_ip burst=5 nodelay;
            limit_req_status 429;

            proxy_pass http://ticketing_api;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_buffering off;
            proxy_cache off;
            proxy_read_timeout 300s;

            error_page 429 503 = @throttled_response;
        }

        # 5. Standardized Backpressure JSON response with Retry-After header
        location @throttled_response {
            default_type application/json;
            add_header Retry-After 3 always;
            return 429 '{"error":"traffic_throttled","message":"High demand right now, please retry in a few seconds."}';
        }
    }
}
```

#### Step-by-Step Walkthrough of the Nginx Config:
1. **`limit_req_zone` (`checkout_ip` & `queue_poll_ip`)**: Allocates 50 MB of shared memory to track client IPs compactly (`$binary_remote_addr` uses just 4 bytes per IPv4 address). Nginx implements a Leaky Bucket algorithm; `burst=20 nodelay` allows short legitimate spikes up to 20 requests and immediately rejects excess traffic with HTTP `429` instead of holding sockets open in Nginx memory.
2. **`upstream ticketing_api` with `least_conn` + `keepalive 256`**: `least_conn` outperforms round-robin during flash sales because checkout requests have uneven latencies—busy pods stop receiving fresh traffic while finishing slow transactions. Setting `keepalive 256` together with `proxy_http_version 1.1` and `proxy_set_header Connection ""` reuses persistent TCP sockets to Go Gin pods, preventing ephemeral port exhaustion.
3. **Tight Timeouts (`proxy_connect_timeout 2s`, `proxy_read_timeout 5s`)**: Forces slow upstream calls to fail fast rather than tying up tens of thousands of Nginx worker connections.
4. **SSE Location (`proxy_buffering off`)**: Disables response buffering on waiting-room event streams so rank updates emitted by Go flush straight to user browsers.
5. **Named Location `@throttled_response`**: Returns a lightweight JSON error payload with `Retry-After: 3` so frontend clients back off cleanly instead of triggering a retry storm.

---

### 5.2. Go Gin Middleware: Distributed Token Bucket (Redis Lua Script)

Behind Nginx, every authenticated user is rate-limited consistently across all 30 stateless Go Gin pods using the canonical Redis key `ratelimit:user:{user_id}` and an atomic Lua script:

```go
package middleware

import (
	"context"
	"fmt"
	"math"
	"net/http"
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/redis/go-redis/v9"
)

// tokenBucketLua atomically refills and consumes tokens on the Redis server.
// Uses redis.call("TIME") to avoid clock skew across horizontally scaled Go pods.
var tokenBucketLua = redis.NewScript(`
local key        = KEYS[1]
local capacity   = tonumber(ARGV[1])
local refillRate = tonumber(ARGV[2]) -- tokens per second
local requested  = tonumber(ARGV[3])

local redisTime = redis.call("TIME")
local nowMs     = (tonumber(redisTime[1]) * 1000) + math.floor(tonumber(redisTime[2]) / 1000)

local bucket = redis.call("HMGET", key, "tokens", "last_refill_ms")
local tokens = tonumber(bucket[1])
local lastMs = tonumber(bucket[2])

if tokens == nil or lastMs == nil then
    tokens = capacity
    lastMs = nowMs
else
    local elapsedSec = math.max(0, (nowMs - lastMs) / 1000.0)
    tokens = math.min(capacity, tokens + (elapsedSec * refillRate))
    lastMs = nowMs
end

local allowed = 0
local retryAfterMs = 0

if tokens >= requested then
    tokens = tokens - requested
    allowed = 1
else
    local deficit = requested - tokens
    retryAfterMs = math.ceil((deficit / refillRate) * 1000)
end

-- Persist updated state with automatic TTL so idle flash-sale keys self-expire
local ttlMs = math.max(60000, math.ceil((capacity / refillRate) * 2000))
redis.call("HSET", key, "tokens", tostring(tokens), "last_refill_ms", tostring(lastMs))
redis.call("PEXPIRE", key, ttlMs)

return {allowed, math.floor(tokens), retryAfterMs}
`)

// TokenBucketLimiter returns a Gin middleware enforcing a distributed Redis Token Bucket per user_id.
func TokenBucketLimiter(rdb *redis.Client, capacity float64, refillPerSec float64) gin.HandlerFunc {
	return func(c *gin.Context) {
		userID := c.GetString("user_id")
		if userID == "" {
			c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "unauthorized"})
			return
		}

		// Tight context timeout so Redis stalls never hold Gin goroutines hostage
		ctx, cancel := context.WithTimeout(c.Request.Context(), 150*time.Millisecond)
		defer cancel()

		key := fmt.Sprintf("ratelimit:user:%s", userID)
		res, err := tokenBucketLua.Run(ctx, rdb, []string{key}, capacity, refillPerSec, 1).Int64Slice()
		if err != nil {
			// Fail-closed backpressure on flash-sale write paths to protect PostgreSQL
			c.Header("Retry-After", "2")
			c.AbortWithStatusJSON(http.StatusServiceUnavailable, gin.H{
				"error":   "rate_limiter_unavailable",
				"message": "Queue service is currently busy, please retry in a few seconds.",
			})
			return
		}

		allowed, remaining, retryAfterMs := res[0], res[1], res[2]
		c.Header("X-RateLimit-Remaining", strconv.FormatInt(remaining, 10))

		if allowed == 0 {
			retryAfterSec := int(math.Ceil(float64(retryAfterMs) / 1000.0))
			if retryAfterSec < 1 {
				retryAfterSec = 1
			}
			c.Header("Retry-After", strconv.Itoa(retryAfterSec))
			c.AbortWithStatusJSON(http.StatusTooManyRequests, gin.H{
				"error":       "rate_limit_exceeded",
				"retry_after": retryAfterSec,
			})
			return
		}

		c.Next()
	}
}
```

#### Step-by-Step Walkthrough of the Token Bucket Middleware:
1. **Single-Threaded Atomic Execution in Redis (`tokenBucketLua`)**: Reading current tokens, computing elapsed refill, deducting 1 token, and updating TTL execute inside one atomic Lua script—eliminating race conditions even when one account fires 20 parallel requests across 10 different Go pods.
2. **Zero Clock Skew (`redis.call("TIME")`)**: Instead of trusting local wall clocks from individual Go pods (which can drift tens of milliseconds apart), timestamps originate from Redis itself.
3. **Self-Cleaning Memory (`PEXPIRE`)**: Once a buyer stops hitting the API, `ratelimit:user:{user_id}` expires automatically so 100,000 flash-sale users never leave permanent memory residue in Redis.
4. **Fail-Closed Backpressure Policy**: If Redis times out (> 150ms), the middleware immediately returns HTTP `503 Service Unavailable` with `Retry-After: 2`. On flash-sale write endpoints, failing closed prevents 100,000 unthrottled requests from slamming directly into PostgreSQL.
5. **Explicit Client Backoff Headers (`Retry-After` & `X-RateLimit-Remaining`)**: Signals web/mobile clients exactly how many seconds to wait before re-enabling the submit button.

---

### 5.3. Waiting Room (`queue:waiting:{event_id}`), Admission Control (HMAC Token), Stock Pre-Check, & DB Pooling

This module implements the virtual queue capping active checkout users at **1,500 concurrent buyers**, cryptographically verifies HMAC admission tokens, performs fast-path stock pre-checks against `stock:tier:{tier_id}`, and configures Go `sql.DB` + PgBouncer connection pooling:

```go
package waitingroom

import (
	"context"
	"crypto/hmac"
	"crypto/sha256"
	"database/sql"
	"encoding/base64"
	"errors"
	"fmt"
	"net/http"
	"strconv"
	"strings"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/redis/go-redis/v9"
)

const (
	MaxActiveCheckoutUsers = 1500            // Admission cap: max 1,500 active checkout users
	AdmissionWindowTTL     = 10 * time.Minute // Matches canonical 10-minute reservation TTL
)

type Service struct {
	rdb        *redis.Client
	hmacSecret []byte
}

func NewService(rdb *redis.Client, secret string) *Service {
	return &Service{rdb: rdb, hmacSecret: []byte(secret)}
}

// 1. JoinWaitingRoom registers a user in the Redis Sorted Set without overwriting existing rank (NX).
func (s *Service) JoinWaitingRoom(ctx context.Context, eventID, userID string) (rank int64, total int64, err error) {
	queueKey := fmt.Sprintf("queue:waiting:%s", eventID)
	score := float64(time.Now().UnixMilli())

	// ZADD NX: repeated clicks never reset the user's original arrival timestamp
	if err = s.rdb.ZAddArgs(ctx, queueKey, redis.ZAddArgs{
		NX:      true,
		Members: []redis.Z{{Score: score, Member: userID}},
	}).Err(); err != nil {
		return 0, 0, fmt.Errorf("failed to join waiting room: %w", err)
	}

	rank, err = s.rdb.ZRank(ctx, queueKey, userID).Result()
	if err != nil {
		return 0, 0, fmt.Errorf("failed to fetch queue rank: %w", err)
	}
	total, err = s.rdb.ZCard(ctx, queueKey).Result()
	return rank + 1, total, err
}

// 2. PromoteBatch runs periodically via a background admission controller (e.g., every 1 second).
// Moves queued users into the active checkout set up to MaxActiveCheckoutUsers.
var promoteBatchLua = redis.NewScript(`
local waitingKey = KEYS[1]
local activeKey  = KEYS[2]
local nowSec     = tonumber(ARGV[1])
local maxActive  = tonumber(ARGV[2])
local expireAt   = tonumber(ARGV[3])

-- Evict expired checkout sessions (> 10 minutes old)
redis.call("ZREMRANGEBYSCORE", activeKey, "-inf", nowSec)

local activeCount = redis.call("ZCARD", activeKey)
local openSlots   = maxActive - activeCount
if openSlots <= 0 then
    return {}
end

-- Cap promotion at 250 users per tick to avoid secondary checkout spikes
local batchSize = math.min(openSlots, 250)
local popped = redis.call("ZPOPMIN", waitingKey, batchSize)

local admitted = {}
for i = 1, #popped, 2 do
    local userID = popped[i]
    redis.call("ZADD", activeKey, expireAt, userID)
    table.insert(admitted, userID)
end
return admitted
`)

func (s *Service) PromoteBatch(ctx context.Context, eventID string) ([]string, error) {
	waitingKey := fmt.Sprintf("queue:waiting:%s", eventID)
	activeKey := fmt.Sprintf("queue:active:%s", eventID)
	now := time.Now().Unix()
	expireAt := now + int64(AdmissionWindowTTL.Seconds())

	return promoteBatchLua.Run(ctx, s.rdb,
		[]string{waitingKey, activeKey},
		now, MaxActiveCheckoutUsers, expireAt,
	).StringSlice()
}

// 3. IssueAdmissionToken generates a compact HMAC-SHA256 token for admitted buyers.
func (s *Service) IssueAdmissionToken(eventID, userID string, expUnix int64) string {
	payload := fmt.Sprintf("%s:%s:%d", eventID, userID, expUnix)
	mac := hmac.New(sha256.New, s.hmacSecret)
	mac.Write([]byte(payload))
	sig := base64.RawURLEncoding.EncodeToString(mac.Sum(nil))
	return payload + "." + sig
}

// 4. VerifyAdmissionMiddleware validates the HMAC token, active set membership, and Redis stock pre-check.
func (s *Service) VerifyAdmissionMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		token := c.GetHeader("X-Admission-Token")
		userID := c.GetString("user_id")
		eventID := c.Param("event_id")
		tierID := c.Query("tier_id")

		if err := s.verifyToken(token, eventID, userID); err != nil {
			c.AbortWithStatusJSON(http.StatusForbidden, gin.H{
				"error":   "admission_token_invalid",
				"message": "Please enter through the waiting room first.",
			})
			return
		}

		// Confirm the user still holds an active, non-expired checkout slot
		ctx, cancel := context.WithTimeout(c.Request.Context(), 150*time.Millisecond)
		defer cancel()

		activeKey := fmt.Sprintf("queue:active:%s", eventID)
		expScore, err := s.rdb.ZScore(ctx, activeKey, userID).Result()
		if errors.Is(err, redis.Nil) || int64(expScore) < time.Now().Unix() {
			c.AbortWithStatusJSON(http.StatusForbidden, gin.H{
				"error": "admission_expired",
			})
			return
		}
		if err != nil {
			c.Header("Retry-After", "2")
			c.AbortWithStatusJSON(http.StatusServiceUnavailable, gin.H{"error": "queue_check_unavailable"})
			return
		}

		// Fast-path stock pre-check on stock:tier:{tier_id} so sold-out tiers never hit DB
		if tierID != "" {
			stockKey := fmt.Sprintf("stock:tier:%s", tierID)
			stockVal, err := s.rdb.Get(ctx, stockKey).Int()
			if err == nil && stockVal <= 0 {
				c.AbortWithStatusJSON(http.StatusConflict, gin.H{
					"error":   "sold_out",
					"message": "Tickets for this tier are sold out.",
				})
				return
			}
		}

		c.Next()
	}
}

func (s *Service) verifyToken(token, expectedEventID, expectedUserID string) error {
	parts := strings.Split(token, ".")
	if len(parts) != 2 {
		return errors.New("invalid token format")
	}
	payload, providedSig := parts[0], parts[1]

	mac := hmac.New(sha256.New, s.hmacSecret)
	mac.Write([]byte(payload))
	expectedSig := base64.RawURLEncoding.EncodeToString(mac.Sum(nil))
	if !hmac.Equal([]byte(providedSig), []byte(expectedSig)) {
		return errors.New("HMAC signature mismatch")
	}

	fields := strings.Split(payload, ":")
	if len(fields) != 3 {
		return errors.New("malformed token payload")
	}
	eventID, userID := fields[0], fields[1]
	expUnix, err := strconv.ParseInt(fields[2], 10, 64)
	if err != nil || eventID != expectedEventID || userID != expectedUserID || time.Now().Unix() > expUnix {
		return errors.New("token mismatch or expired")
	}
	return nil
}

// 5. Go sql.DB -> PgBouncer (Transaction Pooling) -> PostgreSQL pool sizing
func ConfigureDBPool(db *sql.DB) {
	// Example: 30 Go Gin pods x 20 logical connections = 600 client sockets to PgBouncer
	// PgBouncer multiplexes those 600 logical sockets onto 150 physical PostgreSQL connections
	db.SetMaxOpenConns(20)
	db.SetMaxIdleConns(10)
	db.SetConnMaxLifetime(15 * time.Minute)
	db.SetConnMaxIdleTime(5 * time.Minute)
}
```

Companion **`pgbouncer.ini`** configuration (see full reference in [PgBouncer](../../../tools-and-technologies/pgbouncer/README.en.md)):

```ini
[databases]
ticketing = host=pg-primary.internal port=5432 dbname=ticketing

[pgbouncer]
listen_port = 6432
pool_mode = transaction          # Mandatory 'transaction' mode for high-throughput multiplexing
max_client_conn = 2000           # Accommodates 30 Go pods + async workers
default_pool_size = 150          # Active physical connections to PostgreSQL Primary
reserve_pool_size = 20
reserve_pool_timeout = 2
server_idle_timeout = 30
query_wait_timeout = 5           # Fail-fast if pool wait queue exceeds 5 seconds
```

#### Step-by-Step Walkthrough of Waiting Room, Admission Control, & DB Pooling:
1. **`JoinWaitingRoom` (`ZADD NX`)**: Every buyer among the 100,000 arrivals enters `queue:waiting:{event_id}` scored by millisecond timestamp. The `NX` flag is essential: refreshing the browser or clicking twice never pushes the user to the back of the line or creates duplicate entries.
2. **`PromoteBatch` (Atomic Admission Cap)**: `promoteBatchLua` first purges expired checkout sessions from `queue:active:{event_id}`, calculates `openSlots = 1500 - activeCount`, and promotes at most `250` buyers per tick using `ZPOPMIN`. Pacing promotions at 250/sec prevents creating a secondary micro-thundering herd on the checkout endpoint.
3. **HMAC Verification (`VerifyAdmissionMiddleware`)**: Tokens are validated in Go CPU memory using constant-time `hmac.Equal`, rejecting unauthorized bypass requests with HTTP `403` in microseconds. Checking `queue:active:{event_id}` also prevents replaying tokens after a session completes or is revoked.
4. **Fast-Path Stock Pre-Check (`stock:tier:{tier_id}`)**: Before enqueuing into RabbitMQ or touching PostgreSQL, the middleware reads the Redis stock counter. The instant all 5,000 tickets are claimed, remaining requests receive `409 Conflict` straight from Redis RAM without loading PgBouncer or PostgreSQL.
5. **Connection Multiplexing (Go `sql.DB` + PgBouncer)**: 30 Go Gin pods each configured with `SetMaxOpenConns(20)` open at most 600 logical client connections, which PgBouncer in `transaction` pooling mode multiplexes onto only **150 physical PostgreSQL connections**. `query_wait_timeout = 5` acts as a built-in circuit breaker so queries fail fast instead of queueing indefinitely under saturation.

## 6. Trade-offs (Pros & Cons)

### Flash-Sale Defense Strategy Comparison

| Strategy | Impact on PostgreSQL | User Experience (UX) | Operational Complexity |
| :--- | :--- | :--- | :--- |
| **Unprotected (Direct DB + HPA)** | Collapses (`max_connections` exhausted in < 3s) | Random `502`/`504` failures triggering frantic refresh storms | Low initially, catastrophic during incidents |
| **Rate Limiting Only (No Waiting Room)** | Still hit by thousands of distinct users simultaneously | Users repeatedly receive `429` errors in a click-spam race | Moderate |
| **Multi-Layer Funnel + Waiting Room + PgBouncer** | Rock-solid (< 150 active physical connections, flat write rate) | Transparent queue position and predictable wait times | High (coordinates Redis, Nginx, SSE/polling, & workers) |

### Pros
- **Complete PostgreSQL Isolation**: The database is never exposed directly to 100,000 concurrent buyers; CPU and socket utilization remain strictly within safe operating envelopes.
- **Fairness and Smooth Checkout**: Admitted buyers (`1,500–2,000` active users) experience snappy checkout latencies without fighting 98,000 queued users for compute or DB locks.
- **Graceful Degradation**: When demand exceeds provisioned limits, the platform sheds excess traffic cleanly via `429`/`503` + `Retry-After` instead of suffering a total blackout.

### Cons
- **Higher Stateful Coordination Complexity**: Engineering teams must operate `queue:waiting:{event_id}`, `queue:active:{event_id}`, HMAC key rotation, and recovery paths if Redis fails over mid-sale.
- **Perceived Queue Latency**: Buyers toward the back wait several minutes in the waiting room, and poorly tuned polling intervals can still consume substantial edge bandwidth.
- **PgBouncer `transaction` Mode Constraints**: Session-bound PostgreSQL features—such as session-level prepared statements (unless explicitly configured in newer PgBouncer versions or using simple protocol), `LISTEN/NOTIFY`, and session advisory locks—are incompatible with transaction pooling.

## 7. When to Use vs When to Avoid

### When to Use
- **Scheduled Drops Where Demand Vastly Exceeds Supply**: High-profile concerts, championship finals, limited-edition product drops, or e-commerce flash sales expecting > 10x vertical traffic spikes within seconds.
- **Expensive Write-Heavy Flows**: Ticket reservation workflows involving stock locks, numbered seat claims, order creation, and payment gateway orchestration that cannot be served from a read cache.
- **Horizontally Scaled Stateless Services**: Multi-pod Go Gin deployments on Kubernetes sharing a single primary PostgreSQL instance.

### When to Avoid
- **Small Events with Steady Traffic**: For a local show seeing 200 buyers per minute for 2,000 tickets, inserting a Virtual Waiting Room adds UX friction with no technical payoff.
- **Read-Only Workloads (Event Catalog & Search)**: Event listings, schedules, and pricing tiers should be served via CDN + Redis Cache-Aside rather than gated behind a waiting room.
- **Relying on Reactive HPA Instead of Pre-Warming**: Never rely solely on HPA for `T=00:00:00`. Always execute scheduled pre-scaling 15–30 minutes before doors open, reserving HPA for unexpected post-spike tail traffic.

## 8. Key Observability Metrics (Monitoring Dashboard)

Critical dashboard signals to monitor throughout the opening minutes of a flash sale:

- **`nginx_http_requests_total{status=~"429|503"}` (Counter / Rate)**: Rate of edge-throttled requests. Sharp spikes right at `T=00:00:00` reveal bot swarms or misbehaving clients ignoring `Retry-After`.
- **`ticketing_waiting_room_depth{event_id}` (Gauge)**: Live `ZCARD queue:waiting:{event_id}` depth. Should peak within the first second and drain steadily at the configured promotion rate.
- **`ticketing_active_checkout_users{event_id}` (Gauge)**: Live `ZCARD queue:active:{event_id}` count. Must strictly stay at or below the admission ceiling (`<= 1,500`).
- **`ticketing_admission_wait_seconds` (Histogram p50/p95/p99)**: Actual elapsed wait time from `ZADD` until a buyer receives an admission token.
- **`ticketing_ratelimit_rejected_total{layer="edge|app"}` (Counter)**: Separates traffic blocked at Nginx IP limits versus Go Redis Token Bucket (`ratelimit:user:{user_id}`) rejections.
- **`pgbouncer_pools_cl_waiting` & `pgbouncer_pools_sv_active` (Gauge)**: Client sockets waiting for a pooled server connection and active physical PostgreSQL connections. Sustained `cl_waiting > 0` signals that `MaxActiveCheckoutUsers` is still too high for current DB throughput and should be dialed down dynamically.

## 9. Real-World Case Studies

### Flash Sale Failure Modes & Recovery for 100,000 Users Competing for 5,000 Concert Tickets

- **Production Failure Scenarios & Edge Cases**:
  1. **Incident 1 — Thundering Herd Exhausts PostgreSQL in 4 Seconds**: In an initial load simulation for 5,000 tickets, engineers deployed Nginx round-robin in front of 20 Go Gin pods with no Waiting Room and no PgBouncer (`SetMaxOpenConns(50)` per pod = 1,000 connections). At `T=00:00:00`, 100,000 users clicked purchase simultaneously. PostgreSQL (`max_connections = 200`) immediately rejected 800 new sockets; Go pods returned `500`/`504`, and the frontend auto-retried every 1 second (*Retry Storm*), taking down even unrelated login endpoints.
  2. **Incident 2 — Waiting Room Bypass & Synchronized Polling Stampede**: After introducing a basic waiting room, two severe edge cases surfaced: first, scalper bots called `POST /api/v1/reservations` directly without visiting the queue because no HMAC admission token was verified on the backend; second, 95,000 waiting browsers polled queue status every exact 3.000 seconds in lockstep, hitting Redis with recurring 31,000 RPS shockwaves.

- **The Architectural Solution**:
  1. **Full 7-Layer Funnel**: Deployed CDN static offloading, Nginx `least_conn` + `keepalive` + edge IP rate limiting, Go Redis Lua Token Bucket (`ratelimit:user:{user_id}`), Redis Sorted Set Waiting Room (`queue:waiting:{event_id}`), HMAC-SHA256 Admission Control dynamically capped at `1,500` active checkout users, fast-path `stock:tier:{tier_id}` pre-checks, RabbitMQ bounded queues, and PgBouncer `transaction` pooling (`default_pool_size = 150`).
  2. **Eliminating Polling Shockwaves**: Switched queue status updates to **SSE** with a **jittered polling** fallback (`interval = 5s + rand(0..3s)`), flattening read load smoothly across time.
  3. **Scheduled Pre-Scaling**: Pre-scaled Go Gin deployments from 6 pods to 30 pods at `T-20 minutes` before the drop so full compute capacity was warm prior to `T=00:00:00`.

- **The Engineering Outcome**:
  - PostgreSQL never exceeded **150 active physical connections** throughout the entire 100,000-user spike.
  - All 5,000 tickets were reserved cleanly with **zero overselling incidents** and **zero `504 Gateway Timeout` errors** for admitted checkout buyers.
  - The remaining 95,000 buyers received clear `Sold Out` responses directly from the Redis fast-path within seconds of the final ticket being claimed.

## 10. Production Gotchas

1. **Relying Solely on Kubernetes HPA Without Pre-Warming**:
   HPA requires metrics scraping intervals (15–30s), stabilization windows, image pulls, and readiness probes. On a `T=00:00:00` drop, traffic spikes in under 1 second—new pods only finish booting after the outage has already occurred.  
   *Mitigation*: Use scheduled scaling (CronHPA or pre-event scale-up) 15–30 minutes before sales open, leaving HPA as secondary tail protection.
2. **Polling Waiting Room Status Without Jitter (*Synchronized Polling Stampede*)**:
   When 90,000 clients load the page together at `T=00:00:00` and run `setInterval(poll, 3000)`, your servers suffer a synchronized 90,000-request hammer every 3 seconds.  
   *Mitigation*: Prefer SSE or add randomized jitter (`baseInterval + random(0, jitterMax)`) and honor server-returned `Retry-After` headers.
3. **Storing Rate-Limiter State in Local Go Pod Memory**:
   Running in-process `golang.org/x/time/rate` across 30 pods effectively turns a 5 req/sec per-user limit into 150 req/sec per user, and resets all counters whenever pods restart.  
   *Mitigation*: Use centralized atomic Redis Lua scripts (`ratelimit:user:{user_id}`) for per-user rate limits, keeping in-memory limiters strictly as per-pod emergency load-shedding fuses.
4. **Forgetting `ZADD NX` on the Virtual Waiting Room**:
   Without `NX`, a buyer who accidentally clicks "Join Queue" twice overwrites their earlier timestamp score and gets sent to the very back of the queue (or allows client-side manipulation).  
   *Mitigation*: Always enforce `ZADD NX` and generate timestamp scores strictly on the server, never from client request bodies.
5. **Enabling PgBouncer `transaction` Pooling Without Updating the Go PostgreSQL Driver**:
   Drivers such as `pgx` or `lib/pq` may default to session-scoped prepared statements that fail with `prepared statement already exists` once PgBouncer rotates physical connections between transactions.  
   *Mitigation*: Configure `QueryExecModeSimpleProtocol` (or verify PgBouncer's `max_prepared_statements` support) and validate under staging load tests before launch day.
6. **Unbound Admission Tokens (Token Scalping)**:
   If an admission token is just a global random UUID not tied to a specific account, bots can farm thousands of queue slots and resell active checkout tokens to third parties.  
   *Mitigation*: Cryptographically bind the HMAC/JWT payload to `(event_id, user_id, exp)` and assert it matches the authenticated caller on every checkout request.

## 11. Key Takeaways

1. **Never Expose PostgreSQL Directly to 100,000 Concurrent Requests**: Filter traffic progressively through a multi-layer funnel (*CDN -> Nginx -> Rate Limiter -> Waiting Room -> Redis Stock Pre-Check -> RabbitMQ Bounded Queue -> PgBouncer -> PostgreSQL*).
2. **Combine Leaky Bucket and Token Bucket**: Use Nginx Leaky Bucket (`limit_req`) to smooth IP-level traffic at the edge and a Redis Lua Token Bucket (`ratelimit:user:{user_id}`) for burst-tolerant per-account fairness.
3. **Virtual Waiting Room + Admission Control Guarantees Checkout Stability**: Buffer surges in `queue:waiting:{event_id}` using `ZADD NX`, and admit only **1,500–2,000 active users** at a time via signed HMAC/JWT admission tokens.
4. **Enforce Backpressure and Connection Multiplexing**: Return fail-fast HTTP `429`/`503` + `Retry-After` headers, bound Go's `SetMaxOpenConns`, and run PgBouncer in `transaction` pooling mode to keep physical PostgreSQL connections strictly capped.
5. **Interview Takeaway**: When asked *"How would you handle 100,000 users competing for 5,000 concert tickets at T=00:00:00?"*, emphasize that you **do not scale PostgreSQL to 100,000 RPS**—instead, you **convert a vertical traffic spike into a bounded, fair pipeline** using pre-scaled stateless pods, multi-layer rate limiting, a Redis virtual waiting room with admission control, fast-path stock pre-checks, bounded queue backpressure, and PgBouncer transaction pooling.

---

**Handbook Navigation:**
- Previous: [Chapter 04 — Redis & Caching Strategy](../04-redis-and-caching/README.en.md)
- Table of Contents: [High-Throughput Ticketing Handbook Roadmap](../README.en.md)
- Next: [Chapter 06 — Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.en.md)
