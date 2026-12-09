# 13. Load Testing & Performance Benchmarking (k6)

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

Before opening a **5,000-ticket concert drop** contested by **100,000 concurrent users** at exactly `T=00:00:00`, the backend engineering team has built every architectural layer from Chapters 01–12: Nginx Load Balancing, Redis Token Bucket Rate Limiting, a Virtual Waiting Room, RabbitMQ Worker Pools, PostgreSQL Atomic Stock Updates + PgBouncer, and Prometheus + Grafana observability dashboards. Yet every layer has only been exercised through unit tests and a handful of manual staging clicks.

Without structured load testing prior to launch day, three catastrophic failure modes can surface in the opening second of the sale:
- **Hidden High-Concurrency Race Conditions & Overselling**: Subtle defects in seat-locking order (`lock:seat:{event_id}:{seat_code}`) or `Idempotency-Key` payment retries never manifest with 2–5 manual testers, but immediately trigger negative inventory or duplicate seat assignments when 1,000+ concurrent requests strike the same rows simultaneously.
- **Invisible Infrastructure Misconfigurations at Low Traffic**: Nginx `worker_connections`, OS ephemeral port ceilings, PgBouncer `default_pool_size`, or RabbitMQ consumer `prefetch` settings that behave smoothly at 20 RPS can abruptly trigger queueing timeouts and HTTP `502`/`504` cascades at thousands of RPS.
- **Capacity Claims Based on Assumptions Rather Than Evidence**: Without staged testing from 1,000 VUs to 10,000 VUs and a distributed 100,000-VU architecture plan, the team has zero empirical proof of actual throughput headroom, Service Level Objectives (SLOs), or downstream breaking points.

**The Engineering Solution:**
Build a **staged k6 load-testing suite** (1,000-VU baseline, 10,000-VU flash-sale spike, and a Kubernetes distributed 100,000-VU load-testing design), correlate k6 output systematically against Chapter 12 Grafana dashboards to isolate true bottlenecks, and gate every test run with **automated post-test PostgreSQL data integrity verification** (proving zero overselling, `available_stock >= 0`, and zero duplicate paid seats).

> **Important Truthfulness Note (Measurement Transparency):**
> All k6 scripts, SLO thresholds, and bottleneck analysis checklists in this chapter are **ready-to-run templates**—not fabricated benchmark execution reports. This chapter intentionally makes **no claims** of executed RPS or P99 latency numbers; actual throughput, latency percentiles, and breaking points **must be measured directly** on your own staging or production-like environment, as results depend heavily on CPU/RAM sizing, network topology, PostgreSQL disk IOPS, and replica counts.

## 2. What Is It and What Is It For?

**Load Testing & Performance Benchmarking** is the engineering discipline of injecting realistic synthetic traffic into a backend system to validate **throughput capacity**, **latency distributions (P50/P95/P99)**, **resilience under sudden traffic spikes**, and **strict data integrity** under extreme concurrency.

### A. Load Testing vs. Stress Testing vs. Spike Testing vs. Soak Testing

Each test type targets a distinct risk profile and Virtual User (VU) shape—running only one is insufficient to harden a flash-sale ticketing platform:

| Test Type | Primary Objective | VU Pattern & Load Profile | Typical Duration | Bugs & Bottlenecks Uncovered |
| :--- | :--- | :--- | :--- | :--- |
| **Load Testing (Baseline)** | Validate that the system meets target SLOs (P95/P99 latency & error rate) under expected normal-to-peak traffic. | Gradual ramp-up to steady target load (e.g., 0 -> 1,000 VUs), hold steady state, then ramp down. | 10–30 minutes | Slow SQL queries (missing indexes), N+1 queries, undersized Go/PgBouncer connection pools, misconfigured Nginx `keepalive`. |
| **Stress Testing** | Identify the system's breaking point, observe degradation behavior, and confirm automatic recovery once load subsides. | Stepped VU increases well beyond normal capacity (e.g., 1k -> 3k -> 6k -> 10k -> 15k VUs) until errors/latency spike sharply. | 20–60 minutes | Cascading timeouts, PostgreSQL `max_connections` exhaustion, unbounded RabbitMQ memory/OOM, slow HPA scale-out, broken circuit breakers or backpressure. |
| **Spike Testing** | Simulate a sudden vertical traffic surge mirroring a `T=00:00:00` concert flash sale (*thundering herd*). | Instantaneous jump within seconds (e.g., 50 VUs -> 10,000 VUs in 10–15 seconds), hold 1–3 minutes, then drop sharply. | 3–10 minutes | Cold-start connection pool stalls, synchronized Waiting Room polling waves, rate-limiter bypass/leaks, extreme row-lock contention on `ticket_tiers`, overselling. |
| **Soak Testing (Endurance)** | Evaluate long-horizon stability under sustained moderate-to-high load to catch slow progressive degradation. | Constant sustained load (e.g., 60–80% of peak capacity continuously). | 4–24 hours | Go heap memory leaks, goroutine leaks, file descriptor / `CLOSE_WAIT` socket leaks, PostgreSQL table/index bloat from lagging autovacuum, Redis keys leaking without TTL. |

### B. Throughput Measurement vs. Latency Measurement

Both measurement axes must always be interpreted **together** (never in isolation):

1. **Throughput Measurement (System Work Rate)**:
   - **Raw HTTP RPS (`http_reqs/s`)**: Total HTTP requests completed per second. **Warning:** high raw RPS can be dangerously misleading! A broken server returning `500 Internal Server Error` or `429 Too Many Requests` in 1 ms can log tens of thousands of RPS while selling **zero tickets**.
   - **Business Throughput (`successful_reservations/sec`, `order_completion_rate`)**: The true business metric measuring valid reservations (`201`/`202`) and completed payments per second—representing genuine checkout funnel capacity.
2. **Latency Measurement (Response Time Distribution)**:
   - **P50 (Median)**: Typical experience for half of users—often looks healthy even when the backend is actively degrading.
   - **P95 & P99 (Tail Latency)**: Response time experienced by the slowest 5% and 1% of requests. On a 100,000-user flash sale, P99 matters far more than mean latency because 1% represents **1,000 frustrated buyers** staring at frozen screens and triggering retry storms.
   - **Latency Anatomy Breakdown in k6**:
     - **Connection Setup (`http_req_blocked` + `http_req_connecting` + `http_req_tls_handshaking`)**: Time spent waiting for a local socket slot, TCP 3-way handshake, and TLS negotiation. Spikes here point to the **network, Load Generator, or disabled Nginx `keepalive`**, not Go code or SQL.
     - **TTFB / Server Processing (`http_req_waiting`)**: Time from sending the last request byte to receiving the first response byte. Directly reflects Nginx -> Go Gin -> Redis/RabbitMQ/PostgreSQL execution time.
     - **Payload Transfer (`http_req_sending` + `http_req_receiving`)**: Request upload and response download time. Inflation here points to bloated JSON payloads (e.g., returning thousands of raw seat objects without pagination/compression) or NIC bandwidth saturation.
   - **Coordinated Omission (Closed Model vs. Open Model)**:
     - In a closed model (`ramping-vus`), each VU only sends the next request after the previous response returns. If the server slows down from 20 ms to 2,000 ms, VUs automatically throttle their own arrival rate, masking real-world queueing buildup.
     - In an open model (`constant-arrival-rate`), k6 launches new iterations on a fixed arrival schedule regardless of whether prior requests have finished—exposing the real queueing delays users experience at `T=00:00:00`.

## 3. Why Is It Needed at High Throughput?

1. **Proving Zero Overselling Under Real Contention**:
   Sequential unit tests never trigger sub-millisecond collisions across dozens of Go pods hitting the same `ticket_tiers` and `seats` rows. Only hundreds to thousands of concurrent VUs truly verify Redis Lua pre-checks, Distributed Locks, `SELECT ... FOR UPDATE`, and PostgreSQL `CHECK (available_stock >= 0)` constraints.
2. **Separating Healthy Business Rejections (`409`/`429`) from True System Outages (`5xx`)**:
   When 100,000 buyers compete for 5,000 tickets, **95% of purchase attempts are mathematically supposed to be rejected** (`409 Conflict` when sold out, or `429 Too Many Requests` when throttled by rate limits or the waiting room). **k6** allows explicit separation between expected business outcomes and true server failures (`5xx` / timeouts).
3. **Exposing Bottlenecks Before Real Buyers Hit Launch Day**:
   Discovering in staging that PgBouncer saturates at 4,000 VUs is orders of magnitude cheaper than discovering it in production while 100,000 concert fans are watching a live countdown timer.
4. **Automating Performance & Correctness Quality Gates**:
   Because k6 scripts are versioned JavaScript/TypeScript code with declarative `thresholds` that return non-zero exit codes on SLO breaches, teams can pair k6 with automated Go/SQL integrity verifiers directly inside CI/CD release pipelines.

## 4. How It Works

### A. Load Testing Execution & Observability Correlation Architecture

```
+------------------------------------------------------------------------------+
|  LOAD TESTING LAYER (Staging / Pre-Prod)                                     |
|  - Level 1 (1k VU)  : Single k6 Node (Baseline SLO + Full Funnel)            |
|  - Level 2 (10k VU) : Tuned k6 Node / Multi-Node (Spike + Arrival Rate)      |
|  - Level 3 (100k VU): Kubernetes k6 Operator (20+ Generator Pods)            |
+------------------------------------+-----------------------------------------+
                                     |
             +-----------------------+-----------------------+
             | HTTP/HTTPS Traffic                            | Remote Write Metrics
             v                                               v
+----------------------------------------+      +------------------------------+
|  SYSTEM UNDER TEST (SUT)               |      |  OBSERVABILITY STACK (Ch 12) |
|  Nginx LB -> Go Gin Pods -> Redis      |----->|  Prometheus + Grafana + OTel |
|             -> RabbitMQ -> Workers     |      |  (Compare k6 vs Server Side) |
|             -> PgBouncer -> PostgreSQL |      +------------------------------+
+--------------------+-------------------+
                     |
                     v (Immediately after k6 completes & worker queues drain)
+------------------------------------------------------------------------------+
|  AUTOMATED POST-TEST DATA INTEGRITY GATE (Go + SQL Verifier)                 |
|  1. available_stock >= 0 across all ticket_tiers                             |
|  2. SUM(paid order qty) <= total_stock & exact stock conservation            |
|  3. 0 duplicate seat_id on PAID orders & 0 duplicate PAID payments per order |
+------------------------------------------------------------------------------+
```

### B. Systematic Bottleneck Analysis Framework

When k6 reports surging P99 latency or a throughput plateau, **never guess or blindly scale up PostgreSQL first**. Eliminate layers systematically from upstream (Load Generator) to downstream (PostgreSQL) by correlating k6 telemetry with the Grafana dashboards in [Chapter 12 — Monitoring & Observability](../12-monitoring-and-observability/README.en.md):

```
[k6 Output: P99 Surging / Throughput Plateau / Errors Appearing]
                          |
                          v
  1. Check the LOAD GENERATOR first!
     CPU > 80%? Errors "cannot assign requested address" / "too many open files"?
     High http_req_blocked?
       |-- YES --> Generator saturated (ephemeral ports / ulimit -n / CPU).
       |           Switch to Distributed k6 (multi-node / k6 Operator).
       |-- NO  --> Proceed to Layer 2.
                          |
                          v
  2. Check NGINX EDGE / LOAD BALANCER (Grafana Edge Panel)
     Nginx error logs: "worker_connections are not enough"? Spiking 502/504/429?
     High http_req_connecting due to disabled keepalive?
       |-- YES --> Increase worker_connections, enable upstream keepalive,
       |           or check if the single generator IP tripped Nginx limit_req!
       |-- NO  --> Proceed to Layer 3.
                          |
                          v
  3. Check GO GIN PODS (Grafana App & Go Runtime Panel)
     Pod CPU throttling? GC pause (go_gc_duration_seconds) spiking?
     Goroutine count climbing without draining? Heap near memory limit?
       |-- YES --> Capture pprof profiles (CPU/alloc/mutex), cut hot-path
       |           JSON/string allocations, pre-scale Go pod replicas.
       |-- NO  --> Proceed to Layer 4.
                          |
                          v
  4. Check REDIS (Grafana Redis Panel)
     redis_cpu_sys/user pinning 1 core (100%)? Network NIC saturated?
     Slowlog showing heavy Lua scripts or O(N) commands (KEYS/SMEMBERS)?
       |-- YES --> Optimize Lua scripts, shrink payload sizes, split Redis
       |           instances (waiting room vs cache vs rate limit), pipeline ops.
       |-- NO  --> Proceed to Layer 5.
                          |
                          v
  5. Check RABBITMQ & WORKERS (Grafana Queue Panel)
     Publish confirm latency climbing? Queue depth & consumer lag growing?
     Unacked messages pinned at prefetch cap? DLQ count rising?
       |-- YES --> Increase Go worker concurrency, tune QoS prefetch,
       |           diagnose downstream errors inside consumer handlers.
       |-- NO  --> Proceed to Layer 6.
                          |
                          v
  6. Check PGBOUNCER & POSTGRESQL (Grafana Database Panel)
     pgbouncer_pools_cl_waiting > 0? Wait events "Lock:tuple" / "Lock:transactionid"?
     pg_stat_statements showing Seq Scans? Disk IOPS / WAL flush at 100%?
       |-- YES --> Lower admission cap, use Atomic Updates (avoid long locks),
       |           add composite indexes, tune PgBouncer pool & WAL storage.
       |-- NO  --> Inspect external dependencies / mock Payment Gateway latency!
```

#### Correlation Matrix: k6 Symptoms vs. Chapter 12 Grafana Signals

| Suspect Layer | k6 Output Symptoms | Confirming Signals in Grafana (Ch 12) | Primary Remediation |
| :--- | :--- | :--- | :--- |
| **Load Generator** | High `http_req_blocked`, `EOF` / `cannot assign requested address`, flat RPS while server CPU is idle | Go pods, Nginx, Redis, & DB CPU all low (< 30%) | Tune `ulimit -n`, `ip_local_port_range`, or move to distributed k6 Operator |
| **Nginx Edge** | Immediate `429` wave (from 1 NAT IP), or `502`/`504` with `http_req_waiting` matching Nginx timeout | `nginx_connections_waiting` maxed, `worker_connections` log errors, `limit_req` drops spiking | Raise `worker_connections`, enable upstream `keepalive`, distribute generator IPs |
| **Go Gin Pods** | `http_req_waiting` rises linearly with VUs, `context deadline exceeded` errors | Pod CPU at 95–100% / CFS throttled, P99 `go_gc_duration_seconds` rising, `go_goroutines` climbing | Profile with `go tool pprof`, reduce heap allocations, pre-scale Go pods |
| **Redis** | Waiting Room & Rate Limiter endpoints slow down together even without touching PostgreSQL | High `redis_connected_clients`, single Redis CPU core pinned at 100%, `redis_slowlog` entries > 5 ms | Split Redis workloads, eliminate `O(N)` commands, simplify Lua scripts |
| **RabbitMQ & Workers** | `POST /reservations` stays fast (`202`), but end-to-end order completion lags badly | `rabbitmq_queue_messages_ready` climbing monotonically (lag), `unacked` maxed, DLQ rising | Scale worker replicas, tune `prefetch`, fix slow consumer DB queries |
| **PostgreSQL + PgBouncer** | `POST /reservations` & `POST /payments` P99 jumps to hundreds/thousands of ms, `503`/`500` DB timeouts | `pgbouncer_pools_cl_waiting > 0`, `pg_stat_activity` waiting on `Lock`/`IO`, deadlocks rising | Switch to Atomic Conditional Update, lower `MaxActiveCheckoutUsers`, tune indexes & pool |

### C. Why a Single Machine Cannot Simulate 100,000 Virtual Users

At Level 3 (**100,000 Virtual Users**), running `k6 run --vus 100000` from a single VM or developer laptop fails before traffic even stresses the target architecture due to four hard OS and networking boundaries:

1. **Ephemeral TCP Port Exhaustion (~28,000–60,000 Ports per Source IP)**:
   Every outbound TCP connection is uniquely identified by the 4-tuple `(src_ip, src_port, dst_ip, dst_port)`. Linux's default ephemeral port range (`net.ipv4.ip_local_port_range`) is `32768–60999` (**28,232 ports**), and even maximized to `1024–65535` yields at most **~64,511 ports** from one source IP to a single Nginx VIP. Mathematically, one source IP cannot sustain 100,000 simultaneous connections—especially with closed sockets lingering in `TIME_WAIT` for 60 seconds.
2. **File Descriptor Limits (`ulimit -n`) & `nf_conntrack` Saturation**:
   Every open socket consumes one file descriptor. Default OS limits are often 1,024–65,535, and Linux connection tracking (`netfilter`/`conntrack`) silently drops packets once `nf_conntrack_count` exceeds `nf_conntrack_max`.
3. **k6 Runtime RAM & CPU Overhead**:
   Each k6 VU runs an isolated JavaScript execution context (~2–5 MB RAM depending on script and response payloads). Running 100,000 VUs on one host demands **200–500 GB RAM** and dozens of vCPUs purely for client-side execution, triggering generator GC pauses that fabricate false latency spikes.
4. **Nginx Per-IP Rate Limiter Distortion**:
   Funneling 100,000 VUs through one NAT egress IP trips Nginx's per-IP `limit_req` rule immediately, turning the test into an edge-blocking exercise rather than a realistic 100,000-buyer simulation.

**Architectural Solution (Distributed Load Testing with k6 Operator on Kubernetes):**

```
                    +-------------------------------------------+
                    |  Kubernetes Control Plane (k6 Operator)   |
                    |  CRD: TestRun (parallelism: 20 pods)      |
                    |  Total Target: 100,000 VUs (5,000 VU/pod) |
                    +---------------------+---------------------+
                                          |
          +---------------+---------------+---------------+---------------+
          |               |                               |               |
          v               v                               v               v
   +-------------+ +-------------+                 +-------------+ +-------------+
   | k6-pod-1    | | k6-pod-2    |      ...        | k6-pod-19   | | k6-pod-20   |
   | 5,000 VUs   | | 5,000 VUs   |                 | 5,000 VUs   | | 5,000 VUs   |
   | IP: 10.1.1  | | IP: 10.1.2  |                 | IP: 10.1.19 | | IP: 10.1.20 |
   | Users 1..5k | | Users 5k..  |                 | Users 90k.. | | Users 95k.. |
   +------+------+ +------+------+                 +------+------+ +------+------+
          |               |                               |               |
          +---------------+---------------+---------------+---------------+
                                          |
                     (Distinct pod IP, port pool, & partitioned user IDs per pod)
                                          |
                                          v
          +---------------------------------------------------------------+
          |  Target Staging Cluster (Production-Like Sizing)              |
          |  Nginx LB -> 30 Go Gin Pods -> Redis -> RabbitMQ -> PgBouncer |
          |                                                  -> Postgres  |
          +---------------------------------------------------------------+
                                          |
                                          v
          +---------------------------------------------------------------+
          |  Prometheus Remote Write (Global Aggregation Across 20 Pods)  |
          |  -> Grafana Unified Flash-Sale Benchmark Dashboard            |
          +---------------------------------------------------------------+
```

## 5. Core Implementation Snippets (Staged k6 Scripts & Post-Test Integrity Verifier)

> **Template Reminder:** The `thresholds` below (such as `p(95)<250`, `p(99)<600`) are **starter SLO templates** for a properly provisioned staging stack. Adjust them to match your product SLA and **measure actual results directly** against your target infrastructure before making production go/no-go decisions.

---

### 5.1. Level 1 — 1,000 Concurrent Users Baseline Load Test (Single-Node Staging)

`01-baseline-1k-vus.js` exercises the full end-to-end ticketing workflow from a single k6 generator: fetching event details (`GET /api/v1/events/:id`), joining the virtual queue (`POST /api/v1/waiting-room/join`), reserving tickets (`POST /api/v1/reservations`), and paying (`POST /api/v1/payments`) with a deterministic **`Idempotency-Key`** header (including a 10% simulated double-click retry to stress payment idempotency).

```javascript
// File: loadtest/01-baseline-1k-vus.js
// Run: k6 run -e BASE_URL=https://staging-api.example.com -e EVENT_ID=evt-concert-2026 -e TIER_ID=tier-ga-1 loadtest/01-baseline-1k-vus.js
import http from 'k6/http';
import { check, group, sleep } from 'k6';
import { Counter, Rate, Trend } from 'k6/metrics';
import exec from 'k6/execution';

// Custom business & technical metrics
const reservationsCreated = new Counter('ticketing_reservations_created_total');
const reservationsSoldOut = new Counter('ticketing_reservations_sold_out_total');
const paymentsSucceeded   = new Counter('ticketing_payments_succeeded_total');
const unexpected5xx       = new Counter('ticketing_unexpected_5xx_total');
const serverErrorRate     = new Rate('ticketing_server_error_rate');
const reservationTtfbMs   = new Trend('ticketing_reservation_ttfb_ms', true);
const paymentDurationMs   = new Trend('ticketing_payment_duration_ms', true);

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';
const EVENT_ID = __ENV.EVENT_ID || 'evt-concert-2026';
const TIER_ID  = __ENV.TIER_ID  || 'tier-ga-1';

// Treat 409 (Sold Out) and 429 (Rate Limit / Waiting Room) as expected business responses,
// not transport-level HTTP failures.
http.setResponseCallback(http.expectedStatuses({ min: 200, max: 299 }, 409, 429));

export const options = {
  scenarios: {
    staging_baseline_1k: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '2m', target: 250 },  // Warm up connection pools & Redis caches
        { duration: '2m', target: 1000 }, // Ramp to 1,000 concurrent VU baseline
        { duration: '5m', target: 1000 }, // Steady state for stable SLO measurement
        { duration: '1m', target: 0 },    // Ramp down & drain
      ],
      gracefulRampDown: '30s',
    },
  },
  // Starter SLO threshold templates (tune to your target staging hardware)
  thresholds: {
    ticketing_server_error_rate: ['rate<0.005'],        // 5xx / timeout rate < 0.5%
    'http_req_duration{endpoint:get_event}': ['p(95)<120', 'p(99)<250'],
    'http_req_duration{endpoint:join_waiting_room}': ['p(95)<150', 'p(99)<350'],
    'http_req_duration{endpoint:create_reservation}': ['p(95)<300', 'p(99)<700'],
    'http_req_duration{endpoint:create_payment}': ['p(95)<450', 'p(99)<1000'],
    ticketing_reservation_ttfb_ms: ['p(95)<250'],
  },
};

function trackServerError(res) {
  const is5xxOrNetworkErr = res.status === 0 || res.status >= 500;
  serverErrorRate.add(is5xxOrNetworkErr);
  if (is5xxOrNetworkErr) {
    unexpected5xx.add(1);
  }
}

export default function () {
  const userId = `user-${exec.vu.idInTest}-${exec.vu.iterationInScenario}`;
  const authHeaders = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer staging-jwt-${userId}`,
    'X-User-ID': userId,
  };

  // 1. Browse event metadata & tier availability (Read Path - CDN / Redis Cache-Aside)
  group('01_browse_event', () => {
    const res = http.get(`${BASE_URL}/api/v1/events/${EVENT_ID}`, {
      headers: authHeaders,
      tags: { endpoint: 'get_event' },
    });
    trackServerError(res);
    check(res, {
      'event detail status 200': (r) => r.status === 200,
    });
  });

  // Realistic human think time while reading ticket tiers
  sleep(0.5 + Math.random() * 1.5);

  // 2. Join Virtual Waiting Room and obtain admission token
  let admissionToken = '';
  group('02_join_waiting_room', () => {
    const payload = JSON.stringify({ event_id: EVENT_ID });
    const res = http.post(`${BASE_URL}/api/v1/waiting-room/join`, payload, {
      headers: authHeaders,
      tags: { endpoint: 'join_waiting_room' },
    });
    trackServerError(res);

    const ok = check(res, {
      'waiting room status 200/202/429': (r) => [200, 202, 429].includes(r.status),
    });

    if (ok && (res.status === 200 || res.status === 202)) {
      admissionToken = res.json('admission_token') || '';
    }
  });

  if (!admissionToken) {
    // Still waiting in queue or throttled by rate limiter
    sleep(1 + Math.random() * 2);
    return;
  }

  // 3. Reserve tickets (Write Path - Redis pre-check + Atomic DB / Seat Lock)
  let reservationId = '';
  group('03_create_reservation', () => {
    const payload = JSON.stringify({
      event_id: EVENT_ID,
      tier_id: TIER_ID,
      quantity: 1,
    });
    const res = http.post(`${BASE_URL}/api/v1/reservations`, payload, {
      headers: Object.assign({}, authHeaders, {
        'X-Admission-Token': admissionToken,
      }),
      tags: { endpoint: 'create_reservation' },
    });
    trackServerError(res);
    reservationTtfbMs.add(res.timings.waiting);

    check(res, {
      'reservation status 201/202/409/429': (r) => [201, 202, 409, 429].includes(r.status),
    });

    if (res.status === 201 || res.status === 202) {
      reservationsCreated.add(1);
      reservationId = res.json('reservation_id') || '';
    } else if (res.status === 409) {
      reservationsSoldOut.add(1);
    }
  });

  if (!reservationId) {
    sleep(0.5 + Math.random());
    return;
  }

  // Think time while selecting payment method
  sleep(1 + Math.random() * 2);

  // 4. Execute payment with Idempotency-Key (including 10% simulated double-click retry)
  group('04_create_payment', () => {
    const idempotencyKey = `pay-${EVENT_ID}-${reservationId}`;
    const payload = JSON.stringify({
      reservation_id: reservationId,
      payment_method: 'VIRTUAL_ACCOUNT',
    });
    const paymentHeaders = Object.assign({}, authHeaders, {
      'Idempotency-Key': idempotencyKey,
    });

    const res = http.post(`${BASE_URL}/api/v1/payments`, payload, {
      headers: paymentHeaders,
      tags: { endpoint: 'create_payment' },
    });
    trackServerError(res);
    paymentDurationMs.add(res.timings.duration);

    if (res.status === 200 || res.status === 201 || res.status === 202) {
      paymentsSucceeded.add(1);
    }

    check(res, {
      'payment status 200/201/202/409': (r) => [200, 201, 202, 409].includes(r.status),
    });

    // Simulate 10% of users double-clicking pay with the EXACT same Idempotency-Key
    if (Math.random() < 0.1 && (res.status === 200 || res.status === 201)) {
      const retryRes = http.post(`${BASE_URL}/api/v1/payments`, payload, {
        headers: paymentHeaders,
        tags: { endpoint: 'create_payment_idempotent_retry' },
      });
      trackServerError(retryRes);
      check(retryRes, {
        'idempotent retry returns clean 200/201/409 (no 500)': (r) =>
          [200, 201, 202, 409].includes(r.status),
      });
    }
  });
}
```

#### Step-by-Step Walkthrough of Level 1 (`01-baseline-1k-vus.js`):
1. **Business Status Classification (`http.setResponseCallback`)**: By default, k6 flags any status outside `2xx–3xx` as `http_req_failed`. Whitelisting `409` (sold out) and `429` (rate-limited/waiting room) ensures failure thresholds track genuine anomalies (`5xx`, timeouts, dropped sockets).
2. **Custom Business Metrics (`Counter`, `Rate`, `Trend`)**: Beyond endpoint-tagged duration percentiles (`{endpoint:create_reservation}`), custom metrics track `ticketing_reservations_created_total`, `ticketing_payments_succeeded_total`, and `ticketing_reservation_ttfb_ms` (`res.timings.waiting`) so engineers separate network waits from Go/PostgreSQL execution time.
3. **Deterministic User IDs & Payment Idempotency Stress**: Every iteration derives a unique `userId` and binds `Idempotency-Key` to `reservation_id`. Replaying 10% of successful payment calls with the identical key verifies deduplication under concurrent load (see [Chapter 08 — Idempotency & Payment](../08-idempotency-and-payment/README.en.md)).
4. **Jittered Think Time**: `sleep(0.5 + Math.random() * 1.5)` avoids artificial lockstep synchronization across all 1,000 VUs during baseline steady-state testing.

---

### 5.2. Level 2 — 10,000 Concurrent Users Flash-Sale Spike Test (`T=00:00:00`)

`02-flash-sale-spike-10k.js` simulates a vertical flash-sale launch by pairing **two concurrent k6 scenarios**:
- **`flash_sale_waiting_room_spike` (`ramping-vus`)**: Jumps rapidly to **10,000 concurrent VUs** in 15 seconds to hammer event browsing and `POST /api/v1/waiting-room/join`.
- **`checkout_open_model_burst` (`constant-arrival-rate`)**: An **open-model** executor injecting a fixed arrival rate into `POST /api/v1/reservations` so k6 **avoids Coordinated Omission** if Redis or PostgreSQL begins slowing down.

```javascript
// File: loadtest/02-flash-sale-spike-10k.js
// Run on a tuned generator host (ulimit -n >= 100000, multi-core):
// k6 run -e BASE_URL=https://staging-api.example.com -e EVENT_ID=evt-concert-2026 -e TIER_ID=tier-vip-1 loadtest/02-flash-sale-spike-10k.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Counter, Rate, Trend } from 'k6/metrics';
import exec from 'k6/execution';

const outcomeAccepted   = new Counter('spike_outcome_201_202_total');
const outcomeExpected4x = new Counter('spike_outcome_expected_409_429_total');
const outcomeUnexpected = new Counter('spike_outcome_unexpected_error_total');
const true5xxRate       = new Rate('spike_true_5xx_or_timeout_rate');
const connSetupMs       = new Trend('spike_conn_setup_ms', true);
const serverTtfbMs      = new Trend('spike_server_ttfb_ms', true);

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';
const EVENT_ID = __ENV.EVENT_ID || 'evt-concert-2026';
const TIER_ID  = __ENV.TIER_ID  || 'tier-vip-1';

// Expected outcomes: 2xx success, 409 (Sold Out / Seat Taken), 429 (Rate Limited / Backpressure)
http.setResponseCallback(http.expectedStatuses({ min: 200, max: 299 }, 409, 429));

export const options = {
  discardResponseBodies: false,
  scenarios: {
    // Scenario A: Vertical T=00:00:00 spike to 10,000 VUs (Browse + Waiting Room)
    flash_sale_waiting_room_spike: {
      executor: 'ramping-vus',
      exec: 'waitingRoomSpikeFlow',
      startVUs: 100,
      stages: [
        { duration: '30s', target: 200 },   // T-30s: Buyers waiting on countdown page
        { duration: '15s', target: 10000 }, // T=00:00:00: Vertical 10,000 VU surge!
        { duration: '2m',  target: 10000 }, // Peak flash-sale pressure
        { duration: '30s', target: 500 },   // Post-sold-out tail traffic
        { duration: '30s', target: 0 },     // Cooldown (verify clean recovery)
      ],
      gracefulRampDown: '20s',
    },

    // Scenario B: Open-model constant-arrival-rate targeting the critical write path
    // Prevents Coordinated Omission when backend latency rises under stock contention
    checkout_open_model_burst: {
      executor: 'constant-arrival-rate',
      exec: 'reservationBurstFlow',
      startTime: '30s',          // Fires right at T=00:00:00
      duration: '2m',
      rate: 1500,                // Target 1,500 iterations/sec (tune to staging sizing)
      timeUnit: '1s',
      preAllocatedVUs: 1000,
      maxVUs: 3000,
    },
  },
  // Starter spike SLO thresholds (calibrate against your target staging environment)
  thresholds: {
    spike_true_5xx_or_timeout_rate: ['rate<0.01'],       // Strict < 1% true 5xx/timeout budget
    spike_outcome_unexpected_error_total: ['count<50'],  // Minimal unexpected 400/401/403
    spike_server_ttfb_ms: ['p(95)<500', 'p(99)<1200'],
    spike_conn_setup_ms: ['p(95)<100'],                  // > 100ms signals generator/Nginx bottleneck!
  },
};

function recordTelemetry(res) {
  const connSetup =
    res.timings.blocked + res.timings.connecting + res.timings.tls_handshaking;
  connSetupMs.add(connSetup);
  serverTtfbMs.add(res.timings.waiting);

  if (res.status === 0 || res.status >= 500) {
    true5xxRate.add(true);
    outcomeUnexpected.add(1);
    return;
  }

  true5xxRate.add(false);
  if (res.status === 201 || res.status === 202 || res.status === 200) {
    outcomeAccepted.add(1);
  } else if (res.status === 409 || res.status === 429) {
    outcomeExpected4x.add(1);
  } else {
    outcomeUnexpected.add(1);
  }
}

export function waitingRoomSpikeFlow() {
  const userId = `spike-wr-${exec.vu.idInTest}-${exec.vu.iterationInScenario}`;
  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer staging-jwt-${userId}`,
    'X-User-ID': userId,
  };

  // 1. Fetch event metadata
  const evRes = http.get(`${BASE_URL}/api/v1/events/${EVENT_ID}`, {
    headers,
    tags: { scenario_flow: 'waiting_room', endpoint: 'get_event' },
    timeout: '5s',
  });
  recordTelemetry(evRes);

  // 2. Rush the Waiting Room
  const wrRes = http.post(
    `${BASE_URL}/api/v1/waiting-room/join`,
    JSON.stringify({ event_id: EVENT_ID }),
    {
      headers,
      tags: { scenario_flow: 'waiting_room', endpoint: 'join_waiting_room' },
      timeout: '5s',
    }
  );
  recordTelemetry(wrRes);

  check(wrRes, {
    'waiting room responds cleanly (200/202/429)': (r) =>
      [200, 202, 429].includes(r.status),
  });

  // Jittered polling (avoids synchronized polling stampede)
  sleep(2 + Math.random() * 3);
}

export function reservationBurstFlow() {
  const iterId = exec.scenario.iterationInTest;
  const userId = `spike-buyer-${iterId}`;
  // Pre-issued staging admission token to directly stress the transactional write path
  const admissionToken = __ENV.STAGING_ADMISSION_TOKEN || `staging-admit-${userId}`;

  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer staging-jwt-${userId}`,
    'X-User-ID': userId,
    'X-Admission-Token': admissionToken,
  };

  const res = http.post(
    `${BASE_URL}/api/v1/reservations`,
    JSON.stringify({
      event_id: EVENT_ID,
      tier_id: TIER_ID,
      quantity: 1,
    }),
    {
      headers,
      tags: { scenario_flow: 'checkout_burst', endpoint: 'create_reservation' },
      timeout: '8s',
    }
  );
  recordTelemetry(res);

  check(res, {
    'reservation clean outcome (201/202=won, 409=soldout, 429=throttled)': (r) =>
      [201, 202, 409, 429].includes(r.status),
  });

  // Proceed immediately to idempotent payment when a reservation is won
  if (res.status === 201 || res.status === 202) {
    const reservationId = res.json('reservation_id');
    if (reservationId) {
      const payRes = http.post(
        `${BASE_URL}/api/v1/payments`,
        JSON.stringify({
          reservation_id: reservationId,
          payment_method: 'QRIS',
        }),
        {
          headers: Object.assign({}, headers, {
            'Idempotency-Key': `spike-pay-${reservationId}`,
          }),
          tags: { scenario_flow: 'checkout_burst', endpoint: 'create_payment' },
          timeout: '8s',
        }
      );
      recordTelemetry(payRes);
    }
  }
}
```

#### Step-by-Step Walkthrough of Level 2 (`02-flash-sale-spike-10k.js`):
1. **Hybrid Closed-Model + Open-Model Execution (`ramping-vus` + `constant-arrival-rate`)**: `flash_sale_waiting_room_spike` models 10,000 browsers rushing `T=00:00:00`, while `checkout_open_model_burst` maintains a strict arrival rate (`1,500 iterations/sec`) into `POST /api/v1/reservations`. If the backend slows down, k6 spins up additional VUs up to `maxVUs: 3000`, exposing true queueing latency and `dropped_iterations`.
2. **Explicit Classification of Business vs. Infrastructure Outcomes (`recordTelemetry`)**:
   - `200`/`201`/`202` increment `spike_outcome_201_202_total` (tickets claimed/paid).
   - `409` (sold out / seat conflict) and `429` (rate limit / backpressure) increment `spike_outcome_expected_409_429_total`—proving defensive layers are working properly.
   - `status === 0` (timeout / connection reset) and `>= 500` drive `spike_true_5xx_or_timeout_rate`, failing the test immediately if real errors exceed SLO.
3. **Splitting `connSetupMs` vs. `serverTtfbMs`**: If `spike_conn_setup_ms` crosses 100 ms while `spike_server_ttfb_ms` stays flat, the bottleneck is guaranteed to be generator ephemeral ports or Nginx `worker_connections`, not PostgreSQL.

---

### 5.3. Level 3 — 100,000 Virtual Users Design (Distributed Load Testing via Kubernetes k6 Operator)

To simulate this handbook's full target scale (**100,000 VUs competing for 5,000 tickets**), load generation **must be distributed across multiple generator nodes**. Below is a ready-to-adapt **Kubernetes `TestRun` CRD manifest (k6 Operator)** paired with a sharded k6 script so all 20 generator pods have distinct source IPs and non-overlapping synthetic user IDs:

```yaml
# File: loadtest/k8s/k6-testrun-100k.yaml
# Prerequisite: k6-operator deployed in a dedicated load-generator cluster separate from the SUT!
apiVersion: k6.io/v1alpha1
kind: TestRun
metadata:
  name: ticketing-flash-sale-100k
  namespace: loadtest
spec:
  # Shard 100,000 VUs across 20 generator pods (5,000 VUs / pod)
  # Distinct nodes/IPs bypass the ~28k-60k ephemeral TCP port ceiling per source IP
  parallelism: 20
  script:
    configMap:
      name: k6-flash-sale-100k-script
      file: 03-distributed-100k.js
  arguments: >-
    --out experimental-prometheus-rw
    --tag testid=flash-sale-100k-dryrun
  runner:
    image: grafana/k6:latest
    env:
      - name: BASE_URL
        value: "https://staging-api.example.com"
      - name: EVENT_ID
        value: "evt-stadium-5000"
      - name: TIER_ID
        value: "tier-cat1-5000"
      - name: K6_PROMETHEUS_RW_SERVER_URL
        value: "http://prometheus-operated.monitoring.svc:9090/api/v1/write"
      - name: K6_PROMETHEUS_RW_TREND_AS_NATIVE_HISTOGRAM
        value: "true"
    resources:
      requests:
        cpu: "4"
        memory: "8Gi"
      limits:
        cpu: "8"
        memory: "16Gi"
    # Spread k6 pods across distinct worker nodes to prevent saturating a single host NIC
    affinity:
      podAntiAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  k6_cr: ticketing-flash-sale-100k
              topologyKey: kubernetes.io/hostname
```

The companion script `03-distributed-100k.js` uses `K6_INSTANCE_ID` (injected automatically by the k6 Operator) to partition all 100,000 synthetic users cleanly (`5,000` unique accounts per pod):

```javascript
// File: loadtest/03-distributed-100k.js
// Total 100,000 VUs achieved by running via k6 Operator (parallelism: 20)
// Each pod runs 5,000 local VUs -> 20 x 5,000 = 100,000 distributed VUs.
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Counter, Rate } from 'k6/metrics';
import exec from 'k6/execution';

const distSuccess2xx   = new Counter('dist_http_2xx_total');
const distExpected409  = new Counter('dist_http_409_soldout_total');
const distExpected429  = new Counter('dist_http_429_throttled_total');
const distError5xxRate = new Rate('dist_http_5xx_rate');

const BASE_URL    = __ENV.BASE_URL || 'https://staging-api.example.com';
const EVENT_ID    = __ENV.EVENT_ID || 'evt-stadium-5000';
const TIER_ID     = __ENV.TIER_ID  || 'tier-cat1-5000';
const INSTANCE_ID = parseInt(__ENV.K6_INSTANCE_ID || '1', 10); // 1..20 assigned by k6 Operator

http.setResponseCallback(http.expectedStatuses({ min: 200, max: 299 }, 409, 429));

export const options = {
  // discardResponseBodies: true drastically cuts generator pod RAM & GC overhead
  discardResponseBodies: true,
  noConnectionReuse: false, // Keep HTTP keep-alive active like real browsers
  scenarios: {
    distributed_flash_sale_shard: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '1m',  target: 500 },  // Pre-warm per pod (10,000 VUs global)
        { duration: '20s', target: 5000 }, // T=00:00:00 vertical spike per pod (100,000 VUs global!)
        { duration: '3m',  target: 5000 }, // Hold 100,000 global VUs
        { duration: '1m',  target: 0 },    // Ramp down
      ],
    },
  },
  thresholds: {
    dist_http_5xx_rate: ['rate<0.01'],
  },
};

export default function () {
  // Deterministic user sharding: Pod 1 -> 1..5000, Pod 2 -> 5001..10000, ..., Pod 20 -> 95001..100000
  const globalUserIdx = (INSTANCE_ID - 1) * 5000 + exec.vu.idInTest;
  const userId = `fan-100k-${globalUserIdx}`;
  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer staging-jwt-${userId}`,
    'X-User-ID': userId,
  };

  // 1. Join Waiting Room (selectively retain response body only here to parse admission_token)
  const wrRes = http.post(
    `${BASE_URL}/api/v1/waiting-room/join`,
    JSON.stringify({ event_id: EVENT_ID }),
    {
      headers,
      responseType: 'text', // Override global discardResponseBodies only when parsing JSON
      tags: { endpoint: 'join_waiting_room', shard: String(INSTANCE_ID) },
      timeout: '8s',
    }
  );

  distError5xxRate.add(wrRes.status === 0 || wrRes.status >= 500);
  if (wrRes.status === 429) {
    distExpected429.add(1);
    sleep(2 + Math.random() * 4);
    return;
  }

  let admissionToken = '';
  if (wrRes.status === 200 || wrRes.status === 202) {
    distSuccess2xx.add(1);
    try {
      const body = JSON.parse(wrRes.body);
      admissionToken = body.admission_token || '';
    } catch (_) {
      admissionToken = '';
    }
  }

  if (!admissionToken) {
    sleep(3 + Math.random() * 4);
    return;
  }

  // 2. Only admitted users hit POST /reservations
  const res = http.post(
    `${BASE_URL}/api/v1/reservations`,
    JSON.stringify({ event_id: EVENT_ID, tier_id: TIER_ID, quantity: 1 }),
    {
      headers: Object.assign({}, headers, { 'X-Admission-Token': admissionToken }),
      tags: { endpoint: 'create_reservation', shard: String(INSTANCE_ID) },
      timeout: '10s',
    }
  );

  distError5xxRate.add(res.status === 0 || res.status >= 500);
  if (res.status === 201 || res.status === 202) {
    distSuccess2xx.add(1);
  } else if (res.status === 409) {
    distExpected409.add(1);
  } else if (res.status === 429) {
    distExpected429.add(1);
  }

  check(res, {
    'distributed reservation valid status': (r) =>
      [201, 202, 409, 429].includes(r.status),
  });

  sleep(2 + Math.random() * 3);
}
```

#### Step-by-Step Walkthrough of Level 3 (`k6-testrun-100k.yaml` + `03-distributed-100k.js`):
1. **Isolated Generator Cluster & `podAntiAffinity`**: Generator pods run on a dedicated cluster/node pool separate from the System Under Test with `podAntiAffinity` spreading all 20 pods (5,000 VUs each = 100,000 VUs total) across distinct worker nodes—eliminating single-host ephemeral port ceilings and NIC saturation.
2. **Deterministic Account Partitioning (`INSTANCE_ID`)**: Computing `(INSTANCE_ID - 1) * 5000 + exec.vu.idInTest` guarantees 100,000 distinct accounts with zero cross-pod collisions on `ratelimit:user:{user_id}` or `queue:waiting:{event_id}`.
3. **Generator Memory Optimization (`discardResponseBodies: true`)**: Discarding HTTP response bodies globally slashes pod RAM and GC pressure, selectively opting back into `responseType: 'text'` only on `POST /waiting-room/join` to extract `admission_token`.
4. **Centralized Global Percentiles (`experimental-prometheus-rw`)**: Per-pod CLI summaries cannot be averaged into a global P99. Streaming metrics via Prometheus Remote Write (with Native Histograms) aggregates all 20 shards into a single Grafana dashboard aligned directly with Chapter 12 server panels.

---

### 5.4. Automated Post-Test Data Integrity Verification (SQL & Go Verifier)

**Golden rule of ticketing load tests:** *High throughput and low latency are worthless if 5,000 tickets sold as 5,012 or two buyers paid for the same VIP seat!* After every k6 test finishes (and RabbitMQ queues drain), execute automated integrity verification against the canonical PostgreSQL schema (`ticket_tiers`, `seats`, `reservations`, `orders`, `payments`).

#### A. Post-Load-Test SQL Audit Queries

```sql
-- 1. INVARIANT A: Zero tiers with available_stock < 0 or > total_stock
SELECT id, event_id, name, total_stock, available_stock
FROM ticket_tiers
WHERE event_id = $1
  AND (available_stock < 0 OR available_stock > total_stock);

-- 2. INVARIANT B: Strict stock conservation & zero overselling
--    Total ACTIVE + COMPLETED reservation quantity + available_stock must equal total_stock,
--    and total PAID order quantity must never exceed total_stock.
SELECT
    t.id AS tier_id,
    t.total_stock,
    t.available_stock,
    COALESCE(SUM(CASE WHEN r.status IN ('ACTIVE', 'COMPLETED') THEN r.quantity ELSE 0 END), 0) AS claimed_qty,
    COALESCE(SUM(CASE WHEN o.status = 'PAID' THEN r.quantity ELSE 0 END), 0) AS paid_qty
FROM ticket_tiers t
LEFT JOIN reservations r ON r.tier_id = t.id
LEFT JOIN orders o       ON o.reservation_id = r.id
WHERE t.event_id = $1
GROUP BY t.id, t.total_stock, t.available_stock
HAVING
    COALESCE(SUM(CASE WHEN o.status = 'PAID' THEN r.quantity ELSE 0 END), 0) > t.total_stock
    OR (t.available_stock + COALESCE(SUM(CASE WHEN r.status IN ('ACTIVE', 'COMPLETED') THEN r.quantity ELSE 0 END), 0)) <> t.total_stock;

-- 3. INVARIANT C: Zero duplicate seat_id across PAID orders
SELECT s.id AS seat_id, s.seat_code, COUNT(o.id) AS paid_order_count
FROM seats s
JOIN reservations r ON r.id = s.reservation_id
JOIN orders o       ON o.reservation_id = r.id
WHERE s.event_id = $1
  AND o.status = 'PAID'
GROUP BY s.id, s.seat_code
HAVING COUNT(o.id) > 1;

-- 4. INVARIANT D: Zero duplicate PAID payments for the same order_id (Idempotency-Key check)
SELECT p.order_id, COUNT(*) AS paid_payment_count
FROM payments p
JOIN orders o       ON o.id = p.order_id
JOIN reservations r ON r.id = o.reservation_id
WHERE r.event_id = $1
  AND p.status = 'PAID'
GROUP BY p.order_id
HAVING COUNT(*) > 1;
```

#### B. Automated Go Verifier CLI (CI/CD Post-Load-Test Quality Gate)

```go
// File: cmd/loadtest-verify/main.go
// Run immediately after k6 completes and RabbitMQ workers drain:
// DATABASE_URL="postgres://..." EVENT_ID="evt-concert-2026" go run ./cmd/loadtest-verify
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

type IntegrityReport struct {
	NegativeStockTiers    int
	StockMismatchTiers    int
	DuplicatePaidSeats    int
	DuplicatePaidPayments int
	TotalStock            int64
	TotalPaidQuantity     int64
	TotalAvailableStock   int64
}

func main() {
	dsn := os.Getenv("DATABASE_URL")
	eventID := os.Getenv("EVENT_ID")
	if dsn == "" || eventID == "" {
		log.Fatal("DATABASE_URL and EVENT_ID are required")
	}

	db, err := sql.Open("pgx", dsn)
	if err != nil {
		log.Fatalf("failed to open DB connection: %v", err)
	}
	defer db.Close()

	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	report, err := verifyEventIntegrity(ctx, db, eventID)
	if err != nil {
		log.Fatalf("integrity verification failed to run: %v", err)
	}

	fmt.Printf("=== POST-LOAD-TEST DATA INTEGRITY REPORT (event=%s) ===\n", eventID)
	fmt.Printf("Total Stock           : %d\n", report.TotalStock)
	fmt.Printf("Total Paid Quantity   : %d\n", report.TotalPaidQuantity)
	fmt.Printf("Total Available Stock : %d\n", report.TotalAvailableStock)
	fmt.Printf("Negative Stock Tiers  : %d (must be 0)\n", report.NegativeStockTiers)
	fmt.Printf("Stock Mismatch Tiers  : %d (must be 0)\n", report.StockMismatchTiers)
	fmt.Printf("Duplicate Paid Seats  : %d (must be 0)\n", report.DuplicatePaidSeats)
	fmt.Printf("Duplicate Paid Orders : %d (must be 0)\n", report.DuplicatePaidPayments)

	if report.NegativeStockTiers > 0 ||
		report.StockMismatchTiers > 0 ||
		report.DuplicatePaidSeats > 0 ||
		report.DuplicatePaidPayments > 0 ||
		report.TotalPaidQuantity > report.TotalStock {
		log.Fatal("FAILED: Post-load-test data integrity violation detected!")
	}

	fmt.Println("PASSED: All inventory, seat uniqueness, and payment idempotency invariants hold.")
}

func verifyEventIntegrity(ctx context.Context, db *sql.DB, eventID string) (IntegrityReport, error) {
	var r IntegrityReport

	// 1. Check for negative stock or stock exceeding total_stock
	err := db.QueryRowContext(ctx, `
		SELECT COUNT(*)
		FROM ticket_tiers
		WHERE event_id = $1
		  AND (available_stock < 0 OR available_stock > total_stock)
	`, eventID).Scan(&r.NegativeStockTiers)
	if err != nil {
		return r, fmt.Errorf("check negative stock: %w", err)
	}

	// 2. Check strict stock conservation and paid_qty <= total_stock
	err = db.QueryRowContext(ctx, `
		WITH tier_audit AS (
			SELECT
				t.id,
				t.total_stock,
				t.available_stock,
				COALESCE(SUM(CASE WHEN res.status IN ('ACTIVE', 'COMPLETED') THEN res.quantity ELSE 0 END), 0) AS claimed_qty,
				COALESCE(SUM(CASE WHEN o.status = 'PAID' THEN res.quantity ELSE 0 END), 0) AS paid_qty
			FROM ticket_tiers t
			LEFT JOIN reservations res ON res.tier_id = t.id
			LEFT JOIN orders o         ON o.reservation_id = res.id
			WHERE t.event_id = $1
			GROUP BY t.id, t.total_stock, t.available_stock
		)
		SELECT
			COALESCE(SUM(total_stock), 0),
			COALESCE(SUM(paid_qty), 0),
			COALESCE(SUM(available_stock), 0),
			COUNT(*) FILTER (
				WHERE paid_qty > total_stock
				   OR (available_stock + claimed_qty) <> total_stock
			)
		FROM tier_audit
	`, eventID).Scan(&r.TotalStock, &r.TotalPaidQuantity, &r.TotalAvailableStock, &r.StockMismatchTiers)
	if err != nil {
		return r, fmt.Errorf("check stock conservation: %w", err)
	}

	// 3. Check for duplicate seat_id across PAID orders
	err = db.QueryRowContext(ctx, `
		SELECT COUNT(*) FROM (
			SELECT s.id
			FROM seats s
			JOIN reservations res ON res.id = s.reservation_id
			JOIN orders o         ON o.reservation_id = res.id
			WHERE s.event_id = $1
			  AND o.status = 'PAID'
			GROUP BY s.id
			HAVING COUNT(o.id) > 1
		) dup_seats
	`, eventID).Scan(&r.DuplicatePaidSeats)
	if err != nil {
		return r, fmt.Errorf("check duplicate seats: %w", err)
	}

	// 4. Check for duplicate PAID payments per order_id (Idempotency-Key verification)
	err = db.QueryRowContext(ctx, `
		SELECT COUNT(*) FROM (
			SELECT p.order_id
			FROM payments p
			JOIN orders o         ON o.id = p.order_id
			JOIN reservations res ON res.id = o.reservation_id
			WHERE res.event_id = $1
			  AND p.status = 'PAID'
			GROUP BY p.order_id
			HAVING COUNT(*) > 1
		) dup_payments
	`, eventID).Scan(&r.DuplicatePaidPayments)
	if err != nil {
		return r, fmt.Errorf("check duplicate payments: %w", err)
	}

	return r, nil
}
```

#### Step-by-Step Walkthrough of the Go Integrity Verifier (`cmd/loadtest-verify/main.go`):
1. **Deterministic CI/CD Quality Gate (`log.Fatal`)**: The verifier checks all four mandatory database invariants and exits non-zero if a single violation occurs—blocking release pipelines even when k6 latency charts look green.
2. **Stock Conservation Audit (`available_stock + claimed_qty == total_stock`)**: The `tier_audit` CTE catches both **overselling** (`paid_qty > total_stock`) and **stock leaks / underselling** (where `available_stock` was decremented without a matching `ACTIVE`/`COMPLETED` reservation surviving commit or rollback).
3. **Seat Uniqueness & Payment Idempotency Proofs**: The final two checks confirm that no numbered `seat_id` belongs to more than one `PAID` order (`DuplicatePaidSeats == 0`) and no `order_id` accumulated multiple `PAID` payment records under concurrent retry traffic (`DuplicatePaidPayments == 0`).
4. **Execution Timing**: Run this verifier only after RabbitMQ queues (`ticketing.orders`, `ticketing.webhooks`) finish draining so asynchronous order and payment transitions have reached eventual consistency.

## 6. Trade-offs (Pros & Cons)

### Load Testing Execution Approaches Compared

| Approach | Core Strengths | Trade-offs & Limitations | Best Fit |
| :--- | :--- | :--- | :--- |
| **Single-Node k6 (`ramping-vus`)** | Fast setup (single CLI command), lightweight for CI/CD and staging. | Vulnerable to Coordinated Omission; capped by ~28k–60k ephemeral ports & 1 source IP. | 1,000-VU baseline, daily regression checks, early endpoint tuning. |
| **Open-Model k6 (`constant-arrival-rate`)** | Reveals genuine queueing delays without Coordinated Omission bias. | Requires careful `preAllocatedVUs`/`maxVUs` sizing to prevent generator-side dropped iterations. | 10,000-VU spike testing, true write-path capacity (`POST /reservations`). |
| **Distributed k6 Operator (Kubernetes)** | Scales cleanly to 100,000+ VUs across distinct IPs with global Prometheus aggregation. | Higher staging infrastructure cost; requires user-data sharding and pod time sync. | Pre-concert dress rehearsals & end-to-end multi-layer funnel validation. |

### Pros
- **Performance Testing as Code**: k6 scripts live in Git alongside Go Gin services, go through Pull Request reviews, and run reproducibly before major ticket drops.
- **Unified Client + Server Telemetry**: Pairing k6's `conn_setup_ms`/`ttfb_ms` with Chapter 12 Prometheus/Grafana dashboards replaces guesswork with layer-by-layer root-cause isolation.
- **Combined Performance & Correctness Proof**: Pairing k6 runs with `cmd/loadtest-verify` guarantees that performance optimizations never silently break inventory consistency or payment idempotency.

### Cons
- **Production-Like Staging Costs**: High-scale tests (10k–100k VUs) are only predictive when staging mirrors production proportions (Go pod count, PostgreSQL instance class, PgBouncer pool, Redis tier); linear extrapolation from a tiny 2-core staging box often misleads due to non-linear lock contention.
- **Third-Party Payment Gateway Mocking Overhead**: External payment sandboxes enforce strict rate limits and must never be blasted with 10,000 RPS; teams must build internal mock Payment Gateways that emulate realistic latency distributions, timeouts, and duplicate webhook callbacks.

## 7. When to Use vs When to Avoid

### When to Use
- **Before High-Profile Ticket Drops**: Run staged dress rehearsals (1k -> 10k -> distributed simulation) at least 3–7 days ahead of launch so bottlenecks can be remediated calmly.
- **After Critical Architecture Changes**: Mandatory whenever changing database locking strategy, PgBouncer pool modes, Nginx settings, PostgreSQL indexes, or RabbitMQ worker concurrency.
- **Automated CI/CD Regression Gates (Small-to-Medium Scale)**: Run lightweight baseline tests (200–1,000 VUs) on pre-release pipelines to catch N+1 queries or Go memory regressions early.

### When to Avoid
- **Never Point k6 at Live Production or External Payment Gateway Sandboxes**: Doing so triggers provider bans or generates thousands of bogus payment intents. Always route payment traffic to an internal realistic mock service.
- **Never Load-Test Shared Production Without Complete Isolation**: Running unisolated load tests in production degrades live buyer latency and pollutes `orders`, analytics, and accounting tables.
- **Never Linearly Extrapolate Tiny Staging Hardware to 100,000 VUs**: Surviving 500 RPS on a 2-core node does **not** imply 5,000 RPS on a 20-core node—single-row contention on a hot `ticket_tiers` row scales sub-linearly because updates serialize on the same tuple.

## 8. Key Observability Metrics (Monitoring Dashboard)

To interpret k6 runs accurately alongside [Chapter 12 — Monitoring & Observability](../12-monitoring-and-observability/README.en.md), plot these panels time-aligned on one Grafana dashboard:

- **`http_reqs` & `ticketing_reservations_created_total` (Rate / Counter)**: Compares raw HTTP RPS against true business reservation throughput so `429`/`500` floods are never mistaken for checkout capacity.
- **`http_req_duration` (`p50`, `p95`, `p99`) segmented by `endpoint` tag**: Tracks tail latency separately for read (`get_event`), queue (`join_waiting_room`), and critical write endpoints (`create_reservation`, `create_payment`).
- **`spike_conn_setup_ms` (`blocked + connecting + tls_handshaking`) vs. `spike_server_ttfb_ms` (`waiting`)**: The fastest diagnostic split between generator/network/Nginx congestion versus Go/Redis/PostgreSQL processing time.
- **`dropped_iterations` (k6 Open-Model Counter)**: Under `constant-arrival-rate`, `dropped_iterations > 0` indicates the server (or generator `maxVUs`) could not keep pace with the target arrival rate.
- **`ticketing_server_error_rate` (`5xx` + timeouts) vs. `spike_outcome_expected_409_429_total`**: Verifies true infrastructure error rates stay below SLO (e.g., < 0.5%–1%) even while 95% of demand is cleanly rejected by sold-out or rate-limiting rules.
- **Server-Side Correlation Panels (Chapter 12 Grafana)**: Go pod CPU & GC pause time, `pgbouncer_pools_cl_waiting`, `pg_stat_activity` lock wait events, Redis single-core CPU usage, and RabbitMQ consumer lag.

## 9. Real-World Case Studies

### Common Failure Patterns Uncovered During Ticketing Load-Test Dress Rehearsals

Rather than relying on theoretical estimates, staging dress rehearsals routinely expose three recurring classes of production-threatening failures that never appear in functional tests:

1. **Case A — "Phantom Bottleneck" From a Single Generator IP & Nginx Rate Limiting**:
   - **Symptom**: Running a 10,000-VU spike test from a single generator VM toward staging Nginx produced an immediate wave of `429 Too Many Requests` and high `http_req_blocked`, while Go pod and PostgreSQL CPU stayed nearly idle.
   - **Root Cause**: All 10,000 VUs exited through one NAT IP that immediately tripped Nginx's per-IP `limit_req` directive, compounded by ephemeral port exhaustion on the single generator host.
   - **Fix**: Migrated to **distributed k6 Operator pods** across separate worker nodes/IPs and validated per-user Redis rate limits (`ratelimit:user:{user_id}`) independently from edge IP protection.

2. **Case B — Healthy Latency Charts Hiding Overselling & Stock Leaks**:
   - **Symptom**: During a 1,000-VU baseline run, k6 showed fast response times and `0` `5xx` errors. Yet running the post-test SQL verifier (`cmd/loadtest-verify`) immediately failed due to `available_stock + claimed_qty != total_stock` and duplicate `seat_id` rows linked to multiple orders.
   - **Root Cause**: Redis `stock:tier:{tier_id}` decrements occurred before PostgreSQL transactions rolled back without compensating reconciliation, and seat uniqueness constraints were missing on retry paths.
   - **Fix**: Enforced `cmd/loadtest-verify` as a mandatory release gate after every k6 run and hardened PostgreSQL Atomic Conditional Updates + unique seat constraints (see [Chapter 03 — Concurrency Control](../03-concurrency-control/README.en.md) and [Chapter 09 — Seat Selection & Locking](../09-seat-selection-and-locking/README.en.md)).

3. **Case C — Coordinated Omission Masking PgBouncer Queue Saturation**:
   - **Symptom**: Early tests used only closed-model `ramping-vus`; latency charts appeared deceptively smooth because VUs automatically slowed their submission pace whenever PostgreSQL stalled. Once switched to open-model `constant-arrival-rate`, `pgbouncer_pools_cl_waiting` spiked immediately and exposed cascading timeouts.
   - **Fix**: Paired `ramping-vus` with `constant-arrival-rate` on critical checkout routes and calibrated the Waiting Room's `MaxActiveCheckoutUsers` cap strictly against measured PgBouncer + PostgreSQL throughput in staging.

## 10. Production Gotchas

1. **Running Load Generators on the Same Machine or Cluster as the System Under Test**:
   k6 CPU and network I/O compete directly with Go Gin, Redis, and PostgreSQL for host resources, invalidating every measurement.  
   *Mitigation*: Always isolate k6 pods/VMs in a dedicated generator cluster or node pool separate from the SUT.
2. **Reusing One `user_id` or One `Idempotency-Key` Across Thousands of VUs**:
   Sharing one synthetic account causes Redis Rate Limiting (`ratelimit:user:{user_id}`) or idempotency caches to short-circuit 99.9% of requests, leaving PostgreSQL write paths completely untested.  
   *Mitigation*: Derive unique user IDs per VU/iteration (and `K6_INSTANCE_ID` in distributed runs) to mirror realistic multi-buyer concurrency.
3. **Treating `409 Conflict` & `429 Too Many Requests` as System Failures**:
   In a 100,000-user vs. 5,000-ticket sale, 95% of attempts **must** receive `409` or `429`. Leaving k6's default `http_req_failed` callback unchanged falsely paints a healthy flash sale as a 95% outage.  
   *Mitigation*: Configure `http.setResponseCallback` and isolate expected business rejections (`409`/`429`) from true infrastructure failures (`status === 0` / `5xx`).
4. **Forgetting to Reset Database & Redis State Between Test Runs**:
   Re-running a load test without resetting PostgreSQL `available_stock`, `seats`, and Redis `stock:tier:*` / `queue:waiting:*` keys causes every request to fail fast with `409 Sold Out` in 1 ms—creating an illusion of massive throughput.  
   *Mitigation*: Automate deterministic pre-test seeding and targeted Redis key cleanup for the test `event_id` prior to every run.
5. **Ignoring Coordinated Omission**:
   Testing a flash sale exclusively with `ramping-vus` hides real queueing buildup because real concert buyers do not wait for previous users' requests to finish before clicking "Buy".  
   *Mitigation*: Combine `ramping-vus` with open-model `constant-arrival-rate` and monitor `dropped_iterations`.
6. **Skipping Post-Test Data Integrity Verification**:
   Green latency percentiles do not guarantee zero overselling or zero double charges.  
   *Mitigation*: Execute `cmd/loadtest-verify` automatically after every k6 run once RabbitMQ queues have drained.

## 11. Key Takeaways

1. **Match All 4 Load-Testing Types to Their Risk**: Use **Load Tests** for steady-state SLO validation, **Stress Tests** to locate breaking points, **Spike Tests** for `T=00:00:00` thundering herds, and **Soak Tests** to expose slow memory, goroutine, connection, or Redis TTL leaks.
2. **Read Business Throughput & Latency Anatomy Together**: Never trust raw HTTP RPS dominated by `429`/`500`; pair `successful_reservations/sec` with `P50/P95/P99`, `conn_setup_ms`, and `TTFB`, using `constant-arrival-rate` to defeat Coordinated Omission.
3. **Scale Staged Tests to Distributed k6 Operator for 100k VUs**: Progress from 1,000 VUs (single-node baseline) to 10,000 VUs (spike + open model), and use **Kubernetes k6 Operator** for 100,000 VUs because a single machine hits ~28k–60k ephemeral port limits, `ulimit -n`, RAM limits, and single-IP distortion.
4. **Hunt Bottlenecks Systematically Upstream-to-Downstream**: Always clear the Load Generator first before blaming Nginx, Go CPU/GC, Redis single-threaded execution, RabbitMQ lag, or PgBouncer/PostgreSQL—and always measure real numbers on your own staging infrastructure rather than assuming benchmarks.
5. **Gate Every Load Test on Automated SQL Data Integrity**: A ticketing load test only passes when post-test PostgreSQL verification proves `available_stock >= 0`, `SUM(paid qty) <= total_stock`, exact stock conservation, `0` duplicate paid `seat_id`s, and `0` duplicate `PAID` payments per order.
6. **Interview Takeaway**: When asked *"How would you validate that your ticketing system can handle 100,000 users competing for 5,000 tickets before launch?"*, walk through **staged k6 load testing** (1k baseline -> 10k spike using `constant-arrival-rate` -> multi-node distributed k6 Operator to bypass ephemeral port ceilings), separating **healthy `409`/`429` rejections from `5xx` errors**, correlating **k6 metrics with Grafana layer-by-layer**, and enforcing an **automated post-test SQL integrity gate** to prove zero overselling.

---

**Handbook Navigation:**
- Previous: [Chapter 12 — Monitoring & Observability](../12-monitoring-and-observability/README.en.md)
- Table of Contents: [High-Throughput Ticketing Handbook Roadmap](../README.en.md)
- Next: [Chapter 14 — Production System Design Case Study](../14-production-system-design/README.en.md)
