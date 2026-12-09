# 01. Introduction to High-Throughput Systems

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

At 10:00:00 sharp, a national concert ticketing platform opens sales for **5,000 tickets** (a mix of General Admission tiers and numbered VIP seats) to **100,000 active concurrent users** waiting on the event countdown page.

Five minutes earlier (09:55), system traffic looks calm at roughly 3,000–5,000 requests per second (RPS), dominated by read requests for event details. The exact second the clock hits 10:00:00, the **"Reserve Ticket"** button unlocks across 100,000 screens simultaneously. Within a 2-second burst window, traffic rockets to **50,000 RPS**—more than a 10x instantaneous jump—while thousands of write requests hammer the exact same rows in the PostgreSQL `ticket_tiers` table.

On a conventional CRUD backend built without high-throughput engineering fundamentals, cascading failure unfolds within seconds:
- **P99 latency spikes from 35ms to > 12 seconds** due to long queues forming on database connection pools and row-level locks.
- **PostgreSQL connection pools saturate completely** (all 300 active connections exhausted) because each request holds transactions open while blocked on lock queues.
- **Frontend retry storms amplify the blast**: users mash the button repeatedly and clients auto-retry timed-out requests, doubling incoming load from 50,000 to > 90,000 RPS until backend pods suffer Out-Of-Memory (OOM) crashes or `502/504 Gateway Timeout` outages.

**Solution with High-Throughput Engineering Fundamentals:**
Before writing a single line of flash-sale code or introducing Redis and RabbitMQ, engineers must master the mathematical relationship between **throughput, concurrency, parallelism, latency (P50/P95/P99), Little's Law, and resource bottlenecks**. With upfront capacity planning and bounded concurrency (*load shedding*), the backend handles 50,000 RPS predictably without taking down PostgreSQL.

---

## 2. What Is It and What Is It For?

A **high-throughput backend** is a server architecture engineered to process thousands to hundreds of thousands of requests or transactions per second reliably, keeping end-to-end latency predictable and data integrity intact even under extreme traffic bursts.

Designing such systems accurately requires separating five foundational concepts that are frequently conflated in day-to-day engineering:

### 1. Throughput vs Concurrency vs Parallelism vs Latency

| Concept | Technical Definition | Common Units | Stadium Ticket Gate Analogy |
| :--- | :--- | :--- | :--- |
| **Throughput** | Number of requests or operations completed by the system per unit of time | RPS (Requests/sec), TPS (Transactions/sec), ops/sec | How many spectators finish ticket scanning every minute |
| **Concurrency** | Ability to manage multiple in-flight tasks whose lifetimes overlap within a time window | Active in-flight requests / goroutines | One gate attendant checks Spectator A while Spectator B opens their QR code (interleaving work without blocking) |
| **Parallelism** | Physical simultaneous execution of multiple tasks at the exact same instant across CPU cores | Active CPU cores / parallel OS threads | 8 stadium gates open simultaneously with 8 attendants each scanning 1 spectator at the exact same instant |
| **Latency** | End-to-end duration required to complete **one** request from client dispatch to response receipt | Milliseconds (`ms`) or microseconds (`us`) | Total queue wait + scan duration for 1 spectator from entering the line to passing the gate |

Key distinction: **Concurrency is about structure (*dealing with lots of things at once*)**, whereas **Parallelism is about physical execution (*doing lots of things at once*)**. On a 4-vCPU machine, the Go runtime can multiplex 10,000 concurrent goroutines, while physically executing at most 4 CPU instructions in parallel on any single clock cycle.

### 2. Why Average Latency Misleads (P50, P95, P99 Tail Latency)

In high-throughput systems, **average (mean) latency** hides the most dangerous degradations because 99% fast requests mask 1% severely stalled requests. Production engineers track latency percentiles:

- **P50 (Median)**: 50% of requests finish faster than this value (typical user experience).
- **P95**: 95% of requests finish under this threshold; the slowest 5% exceed it.
- **P99 (*Tail Latency*)**: 99% of requests finish under this threshold; only the slowest 1% exceed it.

At **50,000 RPS**, 1% slow requests (above P99) means **500 users every single second** experience frozen screens or timeouts—a massive revenue and trust hit during a live ticket drop.

### 3. Little's Law (The Fundamental Capacity Equation)

The mathematical relationship linking concurrency (`L`), throughput (`lambda`), and average latency (`W`) is governed by **Little's Law**:

$$L = \lambda \times W$$

Where:
- `L` = average number of requests currently in-flight inside the system (concurrency).
- `lambda` = arrival rate / throughput (RPS).
- `W` = average processing time per request (in seconds).

**Concrete ticketing system example:**
- When the backend cluster serves `lambda = 50,000 RPS` at an average latency of `W = 20ms (0.02 seconds)`, the number of concurrent requests inside the system at any instant is only:
  `L = 50,000 x 0.02 = 1,000 in-flight requests`.
- However, if PostgreSQL lock contention causes average latency to degrade 50x to `W = 1,000ms (1.0 second)`, then at the exact same incoming RPS:
  `L = 50,000 x 1.0 = 50,000 in-flight requests`!
- That 50x explosion in `L` immediately exhausts RAM, OS file descriptors, and database connection pools until the cluster collapses.

### 4. RPS (Requests Per Second) vs Concurrent Users

One of the most frequent capacity-planning mistakes is equating **100,000 concurrent users** with **100,000 RPS**. Real humans do not emit HTTP requests every millisecond; users have **think time** while reading page content, selecting seats, or typing checkout details.

Core conversion formula:

$$\text{RPS} = \frac{\text{Concurrent Users}}{\text{Average Think Time (seconds)} + \text{Average Latency (seconds)}}$$

Concrete comparison for **100,000 concurrent users**:

| User Behavior Scenario | Concurrent Users | Average Think Time | Estimated RPS | Workload Profile |
| :--- | :--- | :--- | :--- | :--- |
| Normal event detail browsing | 100,000 | 10 seconds | ~10,000 RPS | 99% Read, easily cached at CDN/Redis |
| Reviewing seat map & choosing tiers | 100,000 | 5 seconds | ~20,000 RPS | Read-heavy, JSON seat-map payloads |
| **Flash-sale drop moment (10:00:00)** | 100,000 | **2 seconds** (synchronized click + refresh) | **~50,000 RPS** | Mixed Read (70%) & Write/Reserve (30%) |
| **Panic refresh + auto-retry during slowdown** | 100,000 | **1 second** | **~100,000 RPS** | Destructive surge (*retry storm*) |

### 5. Five Primary Backend Bottlenecks

As throughput scales upward, a backend never saturates uniformly—**one narrowest resource (*the bottleneck*)** always hits its ceiling first:

1. **CPU Bottleneck**: TLS handshakes, large JSON marshaling/unmarshaling, cryptographic signature checks (JWT/HMAC), or password hashing (bcrypt/argon2) pegging CPU cores to 100%, starving the Go scheduler and inflating run-queue latency.
2. **Database Connections Bottleneck**: PostgreSQL uses a process-per-connection model (each connection consumes ~5–10 MB RAM and adds OS context-switching overhead). Opening thousands of direct connections from dozens of Go pods without a connection pooler like [PgBouncer](../../../tools-and-technologies/pgbouncer/README.en.md) rapidly crashes the database.
3. **Network I/O Bottleneck**: Saturated NIC bandwidth, exhausted TCP ephemeral ports, disabled HTTP Keep-Alive, or synchronous calls to slow external APIs (such as an 800ms Payment Gateway) holding sockets open.
4. **Lock Contention Bottleneck**: Thousands of transactions updating the exact same PostgreSQL row (e.g., `ticket_tiers.id = 'CAT-1'`), global `sync.Mutex` contention in Go memory, or a single Redis hot key. CPU utilization can look deceptively low (15%), yet throughput plateaus because every request sits idle waiting on locks.
5. **Garbage Collection (GC) Bottleneck**: In garbage-collected runtimes like Go, excessive heap allocations on the hot path (creating millions of short-lived slices, maps, or strings per second during JSON parsing) trigger aggressive GC cycles and GC assist pauses that spike P99 latency.

---

## 3. Why Is It Needed at High Throughput?

Standard business applications (ERPs, CMS platforms, or internal dashboards) experience **steady diurnal traffic**—gradually climbing from 08:00, plateauing midday, and tapering off at night. Standard CRUD design paired with CPU-based autoscaling (which takes 1–3 minutes to spin up new pods) handles that curve comfortably.

By contrast, **ticketing platforms face an extreme spiky flash-sale traffic profile**:

1. **Instantaneous 100x–500x Burst Within 2 Seconds**: Kubernetes Horizontal Pod Autoscaler (HPA) cannot react fast enough when traffic jumps from 200 RPS to 50,000 RPS at 10:00:00. Capacity must be calculated upfront and **pre-warmed** before sales open.
2. **Extreme Contention Ratio (20:1 to 100:1)**: 100,000 users are competing for just 5,000 tickets. That means **95% of reservation attempts are guaranteed to fail (sold out or queued)**. A high-throughput architecture must reject or absorb that 95% excess traffic as cheaply as possible at the edge (Nginx/Redis/Waiting Room) so it never burns PostgreSQL resources.
3. **Zero Tolerance for Data Inconsistency**: Unlike social media like counters that tolerate eventual consistency, a ticketing platform must never sell 5,001 tickets for a 5,000-seat venue (*overselling*) and must never double-charge a buyer's card.
4. **Tail Latency Amplification**: The moment one downstream dependency slows down (for example, DB lock wait rising from 5ms to 500ms), Little's Law dictates that in-flight requests explode 100x, triggering cascading failure across the entire API fleet.

---

## 4. How It Works (Traffic Profile & Capacity Estimation for 100,000 Users -> 5,000 Tickets)

### A. Traffic Profile Comparison: Steady CRUD vs Spiky Flash-Sale Ticketing

```
Steady Business App (Diurnal)           Ticketing Flash Sale (10:00:00 Drop)
RPS                                     RPS
 ^                                       ^       50,000 RPS (2s burst!)
 |         .-------.                     |          |
 |       .'         '.                   |          ||
 |     .'             '.                 |          |||
 |   .'                 '.               |          ||||.
 | .'                     '.             |          |||||'.
 +----------------------------> Time     +----------++++++'----------> Time
 08:00     13:00         20:00           09:55   10:00:00  10:05
 (HPA scales out comfortably)            (HPA is too late! Must pre-warm &
                                          protect DB via admission control)
```

### B. Load-Reduction Funnel (*Traffic Funneling*) for 100,000 Concurrent Users

To prevent 50,000 Peak RPS from slamming directly into PostgreSQL, capacity is layered as a funnel:

```
+---------------------------------------------------------------------------+
| 100,000 Concurrent Users (Countdown 10:00:00, Think Time ~2s)             |
| --> 50,000 Peak RPS (35,000 Read RPS + 15,000 Write/Reserve RPS)          |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
| Layer 1: CDN + Nginx Edge & Rate Limiter                                  |
| - Static assets (JS/CSS/Images) 100% offloaded to CDN (zero origin hits)  |
| - Nginx handles TLS termination & per-IP/user rate limiting               |
| - Origin JSON payload ~4 KB/req --> ~1.6 Gbps (provision >= 5 Gbps NIC)   |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
| Layer 2: Go + Gin Stateless API Cluster (25 Pre-Warmed Pods, 4 vCPU/pod)  |
| - Safe target: 2,000 RPS/pod (comfortable ceiling 2,500-3,000 RPS/pod)    |
| - Little's Law: L = 2,000 RPS * 0.02s = 40 in-flight req/pod              |
| - Bounded Concurrency Semaphore sheds surplus fail-fast (HTTP 503)        |
+---------------------------------------------------------------------------+
                        |                                 |
         (35k Read + 15k Pre-check)              (Passed Admission Control)
                        v                                 v
+--------------------------------------+  +---------------------------------+
| Layer 3: Redis Cluster (3 Shards)    |  | Layer 4: PgBouncer + PostgreSQL |
| - Total: ~110,000 ops/sec            |  | - Admitted Writes: 2,000 TPS    |
|   * Rate limit Lua: 50k ops/s        |  |   (3 queries/TX = 6,000 QPS)    |
|   * Read cache: 35k ops/s            |  | - PgBouncer: 500 client conns   |
|   * Stock pre-check & queue: 25k/s   |  |   --> 60 active PG server conns |
| - Rejects 13,000/15,000 excess writes|  | - DB Capacity (W=10ms):         |
|   in memory (< 1ms) before DB!       |  |   60 / 0.01s = 6,000 TPS (3x    |
+--------------------------------------+  |   safety headroom!)             |
                                          +---------------------------------+
```

### C. Concrete Capacity Planning Table (100,000 Users -> 5,000 Tickets)

The back-of-the-envelope estimates below serve as the canonical sizing baseline from Chapter 02 through Chapter 14:

| Component / Metric | Assumptions & Calculation Formula | Estimated Figure | Engineering Notes |
| :--- | :--- | :--- | :--- |
| **Peak Total RPS** | `100,000 concurrent users / 2s burst window` | **50,000 RPS** | 70% Read (`35,000 RPS`) + 30% Write/Reserve (`15,000 RPS`) |
| **Go/Gin Pod Count** | `50,000 RPS / 2,000 RPS per pod` (4 vCPU, 4 GB RAM, 30% headroom) | **25 Pods** | Must be pre-warmed 15 minutes before 10:00:00 (do not wait for HPA) |
| **In-Flight Concurrency (`L`)** | Little's Law: `50,000 RPS * 0.02s` (20ms avg latency target) | **1,000 reqs** (40/pod) | Enforce per-pod hard cap of `150–200` in-flight requests (*load shedding*) |
| **Network Bandwidth (Origin)** | `50,000 RPS * 4 KB JSON` = `200 MB/s` = `1.6 Gbps` (+15% TLS) | **~1.84 Gbps** | Provision `>= 5 Gbps` network capacity; serve all media via CDN |
| **Redis Ops/sec** | `50k` (rate limit) + `35k` (read cache) + `25k` (waiting room & stock Lua) | **~110,000 ops/sec** | Deploy 3-shard Redis Cluster (primary + replicas) to keep CPU < 50% |
| **PostgreSQL Admitted QPS** | Waiting Room + Redis admit `2,000` checkouts/sec x `3` SQL/TX | **6,000 QPS** (`2,000 TPS`) | Over 86% of excess write traffic is shed/queued before reaching PostgreSQL |
| **PostgreSQL Pool Sizing** | 16 vCPU NVMe primary -> `60` active DB connections (`W = 10ms` -> `6,000 TPS`) | **60 PG Server Conns** | `25 pods x 20 max open conns = 500` client conns into PgBouncer (`transaction` mode) |
| **Sellout Duration** | `5,000 tickets / ~2 tickets per order = 2,500 orders` at `500–2,000 TPS` | **2–10 seconds** (reservations) | Payment completes asynchronously within the 10-minute TTL window (Chapter 07) |

---

## 5. Core Implementation Logic (Bounded Concurrency Guard & Telemetry Middleware in Go/Gin)

One of the most direct production applications of **Little's Law** in a Go (Gin) backend is a **Bounded Concurrency Middleware (Load Shedding)**. It deterministically caps in-flight requests (`L`) per pod while recording real-time throughput and latency telemetry so pods never collapse when downstream PostgreSQL slows down.

```go
package middleware

import (
	"net/http"
	"sync/atomic"
	"time"

	"github.com/gin-gonic/gin"
)

// CapacityMetrics tracks active in-flight requests, completed requests, and load-shed rejections.
type CapacityMetrics struct {
	InFlightRequests atomic.Int64
	CompletedTotal   atomic.Int64
	RejectedTotal    atomic.Int64
	LatencySumMicros atomic.Int64
}

// CapacityGuard enforces a deterministic in-flight concurrency cap (L_max) derived from Little's Law.
// When L = lambda * W exceeds pod capacity, surplus traffic is rejected fail-fast (HTTP 503).
type CapacityGuard struct {
	sem     chan struct{}
	maxWait time.Duration
	metrics *CapacityMetrics
}

// NewCapacityGuard computes the in-flight semaphore limit from target RPS and target latency,
// multiplied by a burst factor so brief micro-bursts do not trigger premature shedding.
func NewCapacityGuard(targetRPS int, targetLatency time.Duration, burstFactor float64, maxWait time.Duration) *CapacityGuard {
	// Little's Law: L = lambda * W
	baseConcurrency := float64(targetRPS) * targetLatency.Seconds()
	maxInFlight := int(baseConcurrency * burstFactor)
	if maxInFlight < 1 {
		maxInFlight = 1
	}

	return &CapacityGuard{
		sem:     make(chan struct{}, maxInFlight),
		maxWait: maxWait,
		metrics: &CapacityMetrics{},
	}
}

// Middleware protects Gin routes (e.g. POST /api/v1/events/:event_id/reservations)
// so P99 latency stays bounded during traffic spikes or database slowdowns.
func (g *CapacityGuard) Middleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		timer := time.NewTimer(g.maxWait)
		defer timer.Stop()

		// 1. Attempt to acquire a concurrency slot within a short bounded wait
		select {
		case g.sem <- struct{}{}:
			// Slot acquired; guarantee release once downstream handlers return
			defer func() { <-g.sem }()
		case <-timer.C:
			// Pod is at capacity -> fail-fast (Load Shedding) to protect active requests
			g.metrics.RejectedTotal.Add(1)
			c.Header("Retry-After", "2")
			c.AbortWithStatusJSON(http.StatusServiceUnavailable, gin.H{
				"error":   "server_overloaded",
				"message": "System queue is full, please retry in a few seconds.",
			})
			return
		case <-c.Request.Context().Done():
			// Client disconnected before acquiring a slot
			g.metrics.RejectedTotal.Add(1)
			c.AbortWithStatus(499) // Client Closed Request
			return
		}

		// 2. Track active in-flight concurrency and start latency measurement
		g.metrics.InFlightRequests.Add(1)
		start := time.Now()
		defer func() {
			elapsed := time.Since(start)
			g.metrics.InFlightRequests.Add(-1)
			g.metrics.CompletedTotal.Add(1)
			g.metrics.LatencySumMicros.Add(elapsed.Microseconds())
		}()

		// 3. Execute downstream business handlers
		c.Next()
	}
}

// Snapshot returns current pod capacity telemetry for /health inspection or Prometheus exporters.
func (g *CapacityGuard) Snapshot() map[string]any {
	completed := g.metrics.CompletedTotal.Load()
	var avgLatencyMs float64
	if completed > 0 {
		avgLatencyMs = float64(g.metrics.LatencySumMicros.Load()) / float64(completed) / 1000.0
	}

	return map[string]any{
		"max_in_flight":   cap(g.sem),
		"in_flight":       g.metrics.InFlightRequests.Load(),
		"completed_total": completed,
		"rejected_total":  g.metrics.RejectedTotal.Load(),
		"avg_latency_ms":  avgLatencyMs,
	}
}
```

Wiring the guard into a Gin server sized for our per-pod budget (`targetRPS = 2000`, `targetLatency = 20ms`, `burstFactor = 4.0` -> `maxInFlight = 160` slots):

```go
package main

import (
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"ticketing/internal/middleware"
)

func main() {
	router := gin.New()
	router.Use(gin.Recovery())

	// Per-pod Little's Law baseline: 2,000 RPS * 0.02s = 40 normal in-flight requests.
	// With burstFactor 4.0, each pod caps active concurrency at 160 in-flight requests.
	guard := middleware.NewCapacityGuard(2000, 20*time.Millisecond, 4.0, 25*time.Millisecond)

	api := router.Group("/api/v1")
	api.Use(guard.Middleware())
	{
		api.POST("/events/:event_id/reservations", func(c *gin.Context) {
			// In Chapters 03-07, this invokes Redis pre-filtering + Reservation Service
			c.JSON(http.StatusAccepted, gin.H{"status": "reservation_accepted"})
		})
	}

	router.GET("/internal/capacity", func(c *gin.Context) {
		c.JSON(http.StatusOK, guard.Snapshot())
	})

	srv := &http.Server{
		Addr:              ":8080",
		Handler:           router,
		ReadHeaderTimeout: 2 * time.Second,
		ReadTimeout:       5 * time.Second,
		WriteTimeout:      10 * time.Second,
		IdleTimeout:       60 * time.Second,
	}
	_ = srv.ListenAndServe()
}
```

### Step-by-Step Code Walkthrough

1. **Deriving `maxInFlight` from Little's Law (`NewCapacityGuard`)**:
   Given `targetRPS = 2000` and `targetLatency = 20ms (0.02s)`, baseline in-flight concurrency per pod is `L = 2000 * 0.02 = 40`. Multiplying by `burstFactor = 4.0` allocates a buffered semaphore channel `sem` of `160` slots—large enough to absorb brief variance without false rejections, yet tight enough to stop tens of thousands of goroutines from piling up if PostgreSQL stalls.
2. **Bounded Slot Acquisition Without Indefinite Blocking (`select` + `maxWait`)**:
   Every incoming HTTP request attempts to send an empty struct into `g.sem`. If all 160 slots are busy and none free up within `25ms` (`maxWait`), the middleware aborts immediately with `HTTP 503 Service Unavailable` and a `Retry-After: 2` header. This fail-fast shedding preserves sub-50ms latency for the 160 admitted requests instead of letting 10,000 requests time out simultaneously.
3. **Early Client Disconnect Detection (`c.Request.Context().Done()`)**:
   If a user closes their browser tab or Nginx cuts the upstream connection on timeout, `select` exits immediately so semaphore slots are never wasted executing work nobody is waiting to read.
4. **Lock-Free Atomic Metrics (`atomic.Int64`)**:
   `InFlightRequests`, `CompletedTotal`, `RejectedTotal`, and `LatencySumMicros` use lock-free `sync/atomic` primitives rather than a global `sync.Mutex`. At 2,000–5,000 RPS per pod, avoiding a shared mutex in hot-path middleware eliminates CPU cache-line bouncing and lock contention.
5. **Explicit `http.Server` Timeouts**:
   Rather than calling `router.Run()`, `main` configures an explicit `http.Server` with `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, and `IdleTimeout`. This prevents Slowloris attacks and zombie keep-alive connections from silently draining OS file descriptors.

---

## 6. Trade-offs (Pros & Cons)

### Capacity Design Approach Comparison

| Dimension | Standard Unbounded CRUD Backend | High-Throughput Backend (Bounded & Layered) |
| :--- | :--- | :--- |
| **Behavior Under 2x–10x Surge** | Latency grows exponentially until OOM / total 504 outage | Throughput holds flat at ceiling; surplus shed cleanly (`429`/`503`) |
| **Infrastructure Complexity** | Low (1 API + 1 DB) | Moderate–High (CDN, Nginx, Redis, Waiting Room, PgBouncer, Workers) |
| **Upfront Infrastructure Cost** | Low during quiet periods | Higher due to pre-warmed pods and Redis clusters before drops |
| **P99 Latency Predictability** | Poor (highly vulnerable to noisy neighbors & GC spikes) | High (protected by admission control, caching, and load shedding) |

### Pros
- **Graceful Degradation Under Extreme Load**: When demand exceeds capacity, the system keeps delivering fast, successful responses (*goodput*) to admitted users instead of collapsing completely for everyone.
- **Data-Driven Scaling and Cost Control**: Using RPS conversion formulas, Little's Law, and bandwidth estimates prevents blind "throw more pods at it" scaling that frequently worsens PostgreSQL saturation.
- **Faster Bottleneck Isolation**: Separating CPU, DB connections, network I/O, lock contention, and GC signals allows engineers to optimize the exact limiting layer instead of guessing.

### Cons
- **Risk of Over-Engineering for Low-Traffic Apps**: Introducing Redis clusters, PgBouncer, load shedding, and pre-warming for low-RPS internal tools adds operational overhead without business payoff.
- **Thresholds Require Ongoing Calibration**: Setting `maxInFlight` or DB pool limits too conservatively rejects valid traffic (*false shedding*), whereas setting them too high defeats overload protection.
- **Depends on Mature Observability**: Paper capacity calculations drift from production reality unless continuously validated against live P99, in-flight gauges, and DB wait metrics.

---

## 7. When to Use vs When to Avoid

### When to Use
- **Synchronized traffic spike events**: Concert and sports ticket drops, e-commerce flash sales, limited-quota government/scholarship registrations, or viral voucher claims.
- **High-contention finite inventory systems**: Tens of thousands of users competing for far fewer seats, SKUs, or promo slots.
- **Latency-critical APIs with strict SLAs**: Payment gateways, edge API gateways, or core authentication services where P99 spikes directly cause lost revenue.

### When to Avoid
- **Low-traffic steady internal tools (< 50 RPS)**: Back-office admin portals, internal reporting tools, or standard CRUD apps run cleanly on a properly indexed single PostgreSQL database without waiting rooms or Redis clusters.
- **Early pre-PMF prototypes**: Apply cheap, clean defaults first (DB indexes, explicit `http.Server` timeouts, sane connection pools), and add pre-warming or multi-tier load shedding once traffic patterns justify the complexity.
- **Blindly scaling API pods when PostgreSQL is the bottleneck**: If database row locks or connection slots are saturated, scaling Go pods from 25 to 100 accelerates database collapse (see [Horizontal Scaling](../../../architecture-and-scaling/horizontal-scaling/README.en.md) and [Database Concurrency Control](../../../performance-and-data/database-concurrency-control/README.en.md)).

---

## 8. Key Observability Metrics (Monitoring Dashboard)

To monitor high-throughput fundamentals in real time (covered in depth in Chapter 12 and the [Prometheus](../../../monitoring-and-observability/prometheus/README.en.md) guide), dashboards should track these core **RED & USE metrics**:

- **`http_requests_total` by `status` & `route` (Counter -> `rate()` = RPS)**: Separates healthy *goodput* (`2xx`), controlled load shedding (`429`/`503`), and genuine failures (`500`/`502`/`504`).
- **`http_request_duration_seconds` P50, P95, P99 (Histogram)**: Surfaces tail-latency divergence. If P50 holds at 15ms while P99 leaps from 40ms to 1,200ms, investigate GC pauses, row-lock contention, or a degraded Redis/DB shard.
- **`http_in_flight_requests` (Gauge)**: Direct measurement of Little's Law variable `L`. A vertical climb in `L` while RPS stays flat is the earliest signature of congestion collapse.
- **`db_pool_wait_count` & `db_pool_wait_duration_seconds` (`sql.DBStats`)**: Shows how often Go goroutines block waiting for a free connection from the pool—the clearest leading indicator before mass timeouts hit.
- **`go_goroutines` & `go_gc_duration_seconds` (Gauge / Summary)**: Detects goroutine leaks from missing network timeouts as well as heap-allocation pressure on the Go Garbage Collector.
- **`container_cpu_cfs_throttled_periods_total` (Counter)**: In Kubernetes, Go pods hitting CPU CFS throttling suffer dramatic P99 spikes even when average CPU graphs look safely below 70%.

---

## 9. Real-World Case Studies

### Failure of Reactive "Autoscaling + Add Pods" During a 5,000-Ticket Music Festival Drop

- **The Engineering Problem**:
  A ticketing platform scheduled a 5,000-ticket early-bird drop expecting 80,000–100,000 simultaneous buyers. Operations relied solely on Kubernetes HPA (60% CPU target, min 4 pods, max 40 pods) and configured each Go pod with `SetMaxOpenConns(50)` directly against the PostgreSQL primary (`max_connections = 300`) with no PgBouncer, no Redis pre-filter, and no per-pod concurrency cap. At 10:00:00, traffic surged to ~42,000 RPS within 3 seconds:
  1. The 4 baseline pods took > 10,000 RPS each; latency spiked from 25ms to 9,000ms (Little's Law in-flight explosion).
  2. HPA did not finish spinning up new pods until second 45. Once the deployment grew from 4 to 12 pods, combined connection demand exceeded PostgreSQL's `300` limit (`12 x 50 = 600` connections), triggering `pq: sorry, too many clients already`.
  3. Buyers receiving `500` errors hammered refresh, creating a retry storm that kept the platform down for 18 minutes.

- **The Architectural Solution**:
  1. **Capacity-Driven Pre-Warming**: 20 minutes before sales opened, the Go cluster was scheduled to **25 pre-warmed pods** (4 vCPU/pod) targeting 2,000 RPS/pod instead of relying on reactive HPA.
  2. **PgBouncer Transaction Pooling**: All 25 pods routed through [PgBouncer](../../../tools-and-technologies/pgbouncer/README.en.md) (`default_pool_size = 60` into the 16-vCPU PostgreSQL primary), locking physical database connections at <= 60 even with 500 pooled client connections from Go pods.
  3. **Redis Pre-Filter + Bounded Concurrency Middleware**: Read traffic hit Redis cache, initial stock checks ran against the atomic Redis key `stock:tier:{tier_id}`, and every Go pod enforced `CapacityGuard` (`maxInFlight = 160`) to shed overflow cleanly with `503` + `Retry-After`.

- **The Engineering Outcome**:
  - On the subsequent wave with **100,000+ concurrent users** (~48,000 Peak RPS), all 5,000 tickets were reserved cleanly with zero `too many clients already` errors and zero OOM restarts.
  - Reservation endpoint P99 latency dropped from > **9,000ms** to under **65ms** for admitted traffic.
  - PostgreSQL primary CPU utilization stayed comfortably below **45%** throughout the entire drop peak.

---

## 10. Production Gotchas

1. **Tracking Average Latency Instead of P95/P99**:
   If 99% of requests finish in 10ms and 1% stall for 10 seconds, the average reads ~110ms—hiding the fact that 500 users per second are timing out.
   *Mitigation*: Always define SLOs and alerts using **P95 and P99 percentiles**.
2. **Equating Concurrent Users with Constant RPS in Load Tests**:
   Teams either hammer staging with a flat 100,000 RPS when realistic think times produce 20,000–50,000 RPS, or test only 1,000 steady RPS without modeling the 2-second countdown spike.
   *Mitigation*: Explicitly state think-time assumptions, Read:Write ratios, and burst ramps in every capacity model and k6 load test (Chapter 13).
3. **Scaling Application Pods Without Bounding Database Connections**:
   Scaling Go pods from 10 to 50 while keeping `SetMaxOpenConns(50)` jumps DB connections from 500 to 2,500, crippling PostgreSQL with context switching and lock contention.
   *Mitigation*: Size physical DB pools to database CPU cores and place PgBouncer (`transaction` mode) in front of PostgreSQL.
4. **Ignoring Go `GOMAXPROCS` Inside Kubernetes Containers**:
   When a Kubernetes pod has `limits.cpu: 2` on a 64-vCPU host node, an unconfigured Go runtime spawns 64 OS threads competing for a 2-CPU quota—triggering severe CFS CPU throttling and P99 spikes.
   *Mitigation*: Match `GOMAXPROCS` to container CPU limits using `uber-go/automaxprocs` or an explicit `GOMAXPROCS` environment variable.
5. **Omitting `http.Server` and `http.Client` Timeouts**:
   Go's `http.DefaultClient` has no timeout by default (waits forever). A single stalled external API permanently pins goroutines until pod memory runs out.
   *Mitigation*: Always configure explicit timeouts on `http.Client`, `http.Server`, and pass `context.WithTimeout` into every database and Redis call.

---

## 11. Key Takeaways

1. **Master the Four Core Metrics & Little's Law**: Clearly distinguish **Throughput (RPS)**, **Concurrency (`L`)**, **Parallelism (CPU cores)**, and **Latency (P50/P95/P99)**. Little's Law (`L = lambda * W`) proves that latency spikes multiply in-flight concurrency proportionally even when incoming RPS stays flat.
2. **Convert Concurrent Users to RPS Realistically**: 100,000 concurrent users does not automatically equal 100,000 RPS. Apply `RPS = Concurrent Users / (Think Time + Latency)` and split Read vs Write traffic profiles for flash-sale bursts.
3. **Identify and Shield the Narrowest Bottleneck**: In ticketing backends, **PostgreSQL connection pools and row-lock contention** almost always saturate long before Go CPU does. Protect the database with a layered capacity funnel (`CDN -> Nginx -> Go Bounded Concurrency -> Redis/Waiting Room -> PgBouncer -> PostgreSQL`).
4. **Pre-Calculate and Pre-Warm Before Launch**: For 100,000 concurrent users competing for 5,000 tickets (~50,000 Peak RPS), pre-warm 25 Go pods, provision a Redis Cluster (~110k ops/sec), cap PostgreSQL behind PgBouncer (~60 active server connections), and allocate `>= 5 Gbps` network headroom.
5. **Interview Perspective**: When asked *"How would you estimate server capacity for 100,000 users in a concert ticket drop?"*, never blurt out an arbitrary server count—start by converting concurrent users to Peak RPS via an explicit think-time assumption, split Read vs Write traffic, apply Little's Law to size in-flight concurrency and PostgreSQL connection pools, and explain how edge/Redis admission control sheds excess writes before they ever touch the database.

---

### Curriculum Navigation
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
- Next Chapter: [02. Ticketing System Architecture](../02-ticketing-architecture/README.en.md)
