# 15. Backend Technical Interview Preparation (High-Throughput Ticketing)

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

This chapter is a technical interview preparation guide (*System Design* and *Backend Deep-Dive*) grounded in the production ticketing architecture built across Chapters 01–14: **Golang + Gin, PostgreSQL (+ PgBouncer), Redis, RabbitMQ, Nginx, Prometheus + Grafana + OpenTelemetry, and k6**, anchored to the canonical scale scenario of **100,000 concurrent users competing for 5,000 concert tickets** (a mix of General Admission tiers and numbered seats such as `A1`).

All 14 questions below are organized into 4 core themes most frequently tested at **Mid-to-Senior** through **Staff Backend Engineer** levels. Each answer is written in a natural spoken-yet-structured senior engineer voice (*top-down*, grounded in concrete trade-offs), accompanied by key whiteboard technical points, likely interviewer follow-up probes, red flags to avoid, and direct links back to the corresponding deep-dive chapters.

---

## Quick Map of the 14 Interview Questions

- **Section A — Concurrency & Data Integrity**: [Q1 Preventing Overselling](#q1-how-do-you-prevent-overselling-during-ticket-sales) · [Q2 Preventing Double Booking on Seat A1](#q2-how-do-you-prevent-double-booking-on-numbered-seats-such-as-seat-a1) · [Q3 Optimistic vs. Pessimistic Locking](#q3-what-is-the-difference-between-optimistic-locking-and-pessimistic-locking-select--for-update-and-when-should-you-use-each-as-well-as-atomic-conditional-updates) · [Q4 10-Minute Reservation TTL vs. Payment Race](#q4-how-do-you-guarantee-data-consistency-between-a-10-minute-ttl-reservation-and-a-payment-when-they-race-at-the-final-second)
- **Section B — High-Traffic & Flash-Sale Scaling**: [Q5 100,000 Users vs. 5,000 Tickets](#q5-how-do-you-handle-100000-concurrent-users-competing-for-5000-tickets-at-the-same-time) · [Q6 Designing a Virtual Waiting Room](#q6-how-do-you-design-a-fair-anti-bypass-virtual-waiting-room--queue-gate) · [Q7 When to Use Redis & Source of Truth](#q7-when-should-you-use-redis-and-why-must-redis-never-be-the-sole-source-of-truth-for-ticket-stock) · [Q8 PostgreSQL Bottlenecks During Flash Sales](#q8-how-do-you-solve-postgresql-database-bottlenecks-during-a-flash-sale)
- **Section C — Asynchronous Workers, Payments, & Reliability**: [Q9 Why Use RabbitMQ](#q9-why-use-a-message-queue-rabbitmq-instead-of-processing-everything-synchronously) · [Q10 Worker Crash/OOM Mid-Processing](#q10-what-happens-if-a-worker-crashes-or-gets-oom-killed-in-the-middle-of-processing-an-order-or-payment) · [Q11 Duplicate Payments & Timeout Retries](#q11-how-do-you-handle-duplicate-payments-including-client-timeout-followed-by-frontend-retries) · [Q12 Duplicate & Out-of-Order Webhooks](#q12-how-do-you-handle-duplicate-or-out-of-order-payment-webhooks)
- **Section D — Bonus Senior/Staff Deep-Dive**: [Q13 Dual-Write & Transactional Outbox](#q13-how-do-you-solve-the-dual-write-problem-between-postgresql-and-rabbitmq-transactional-outbox-pattern) · [Q14 Pre-Flash-Sale Verification (k6 + War Room)](#q14-how-do-you-verify-a-ticketing-system-is-ready-for-a-flash-sale-before-launch-day-k6-load-testing--war-room-observability)

---

## Whiteboard Cheat Sheet: 45-Minute System Design Interview Framework

When an interviewer opens with a broad prompt like *"Design a high-throughput concert ticketing system for 100k concurrent users"*, resist the urge to draw tables or name tools immediately. Run this 45-minute structure on the whiteboard:

```text
+-------------------------------------------------------------------------------+
|               45-MINUTE SYSTEM DESIGN WHITEBOARD CHEAT SHEET                  |
+-------------------------------------------------------------------------------+
| [00-05m] 1. CLARIFY REQUIREMENTS & CONSTRAINTS                                |
|   - Functional   : Browse event, seat map / GA tier, hold 10m, checkout, pay  |
|   - Non-Func     : Zero overselling (Strong Consistency on stock/seat),       |
|                    High Availability on read/queue, P99 < 300ms for hold API  |
|   - Scale Anchor : 100,000 concurrent users -> 5,000 tickets (20:1 contention)|
|   - Ask Early    : General Admission only or numbered seats (e.g., A1)?       |
|                    Hold TTL? Multi-ticket per user? Payment gateway async?    |
+-------------------------------------------------------------------------------+
| [05-10m] 2. BACK-OF-THE-ENVELOPE CAPACITY & BOTTLENECK IDENTIFICATION         |
|   - Read burst   : ~50k-100k RPS (event page + seat map -> CDN/Redis)         |
|   - Write burst  : 100k clicks in 1st sec -> MUST shed/throttle before DB!    |
|   - Real DB write: Only 5,000 winning reservations + 5,000 payments           |
|   - Key Insight  : "PostgreSQL must never face 100k concurrent writes. We     |
|                     shed 95%+ of traffic at the Edge, Waiting Room, & Redis." |
+-------------------------------------------------------------------------------+
| [10-20m] 3. HIGH-LEVEL ARCHITECTURE & CORE DATA MODEL                         |
|   Client -> CDN/Nginx LB -> Rate Limiter -> Waiting Room (Redis ZSET + JWT)   |
|          -> Go/Gin API -> Redis (Stock Pre-check / Seat Lock / Idemp)         |
|          -> PgBouncer -> PostgreSQL (ACID Source of Truth + Outbox)           |
|          -> Outbox Relay -> RabbitMQ -> Go Workers -> Payment Gateway         |
|   Canonical Tables:                                                           |
|     ticket_tiers (CHECK available_stock >= 0) | seats (UNIQUE event,seat_code)|
|     reservations (TTL 10m, ACTIVE/COMPLETED/EXPIRED) | orders | payments      |
|     idempotency_keys | outbox_events                                          |
+-------------------------------------------------------------------------------+
| [20-35m] 4. DEEP-DIVE ON 3 CRITICAL FAILURE MODES (LEAD THE CONVERSATION!)    |
|   (a) Concurrency : Atomic Conditional Update / SELECT FOR UPDATE + Lock Order|
|   (b) Expiration  : 10m TTL via RabbitMQ Delayed DLX + Sweeper + Late-Pay Guard|
|   (c) Payments    : Idempotency-Key + HMAC Webhook + State Machine + Outbox   |
+-------------------------------------------------------------------------------+
| [35-45m] 5. SCALING, OBSERVABILITY, & TRADE-OFFS                              |
|   - DB Tuning     : Partial/Composite index, PgBouncer Tx pooling, Read Replica|
|   - Resilience    : Manual Ack, Retry w/ Backoff, DLQ, Reconciliation Job     |
|   - Verification  : Staged k6 (1k->10k->100k) + War Room Grafana (RED + Lag)  |
|   - Explicit Trade-off: Eventual consistency on seat-map display vs Strong    |
|                         consistency on final seat reservation in PostgreSQL.  |
+-------------------------------------------------------------------------------+
```

---

## Section A — Concurrency & Data Integrity

### Q1. How do you prevent overselling during ticket sales?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "My first rule for preventing overselling is **never splitting stock reads and stock writes across application memory** (*Read-Modify-Write*). Across multiple stateless Go pods, if 50 goroutines read `available_stock = 1` simultaneously, compute `1 - 1 = 0` in Go, and issue `UPDATE SET available_stock = 0`, all 50 succeed and create 50 reservations for 1 ticket—even a `CHECK (available_stock >= 0)` constraint won't catch it because every transaction writes `0`, not `-1`.
>
> Instead, I apply **defense-in-depth** across three layers:
> 1. **Fast-path pre-filtering in Redis** using an **atomic Lua script** against `stock:tier:{tier_id}` to reject the 95% of requests arriving after stock hits zero in sub-millisecond time before they ever touch the database.
> 2. **Authoritative source of truth in PostgreSQL** using an **Atomic Conditional Update**: `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1 RETURNING available_stock`, inside the same ACID transaction as `INSERT INTO reservations`. PostgreSQL automatically acquires a short row-level exclusive lock on that tier row for a few hundred microseconds, re-evaluates `available_stock >= $1` after acquiring the lock, and returns a row to the exact winner. If `RowsAffected() == 0` or `sql.ErrNoRows`, Go immediately returns `ErrOutOfStock`.
> 3. **Schema-level safety net** with `CHECK (available_stock >= 0)` on `ticket_tiers`, making it structurally impossible for a future code bug to drive inventory negative.
>
> That split gives us Redis speed and thundering-herd protection up front, while PostgreSQL mathematically enforces the zero-overselling invariant."

#### Key Technical Points & Trade-offs
- **Atomic Conditional Update**: holds the PostgreSQL row lock for a much shorter window than `SELECT ... FOR UPDATE` when deducting a single-tier counter (`ticket_tiers`).
- **Checking `RowsAffected()` / `sql.ErrNoRows`**: a failed `WHERE available_stock >= $1` predicate is not a SQL error; the Go layer must explicitly inspect affected rows and map zero rows to `ErrOutOfStock`.
- **Hot-row contention trade-off**: all buyers targeting the same `ticket_tier` serialize on one PostgreSQL row. For ultra-hot tiers (such as 5,000 Festival tickets), Admission Control (Waiting Room) caps in-flight writes, or stock can be sharded across multiple bucket rows (`stock_buckets`) if single-row throughput becomes the ceiling.
- **Redis-to-PostgreSQL alignment**: if the DB transaction fails or rolls back after a Redis decrement, the service issues a compensating `INCRBY` in Redis (backed by a periodic reconciliation job syncing Redis from PostgreSQL).

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "Isn't switching PostgreSQL isolation to `SERIALIZABLE` enough to prevent overselling?"**  
   *Concise answer:* In theory `SERIALIZABLE` prevents write skew and lost updates, but under high flash-sale contention on a single `ticket_tiers` row, PostgreSQL aborts huge numbers of transactions with `SQLSTATE 40001 (serialization_failure)`, triggering massive retry storms that tank throughput. An Atomic Conditional Update under `READ COMMITTED` is far more deterministic and avoids retry amplification.
2. **Probe: "What happens if a user requests 4 tickets when only 3 remain?"**  
   *Concise answer:* The predicate `WHERE available_stock >= 4` in the Atomic Update (and `tonumber(stock) < qty` in the Redis Lua script) guarantees all-or-nothing execution; inventory is never partially decremented and the user receives an insufficient-stock error.

#### Red Flags to Avoid
- Saying *"use `sync.Mutex` in Go"* — fails immediately because an in-process mutex does not coordinate across horizontally scaled pods.
- Saying *"run `SELECT available_stock`, check `if stock > 0`, then `UPDATE`"* without locking or conditional predicates — textbook lost update.
- Treating Redis `DECR` as the sole inventory store without PostgreSQL persistence and constraints.

**Handbook Chapter Reference:** [03. Concurrency Control & Race Conditions](../03-concurrency-control/README.en.md) · [04. Redis & Caching Strategy](../04-redis-and-caching/README.en.md)

---

### Q2. How do you prevent double booking on numbered seats (such as seat `A1`)?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "Unlike General Admission tiers that behave like an aggregate counter, a numbered seat like `A1` is a **unique per-row asset** in the `seats` table. There are two core hazards here: User A and User B clicking seat `A1` in the same millisecond, and multi-seat selections (User A picking `A1, A2` while User B picks `A2, A1`) deadlocking if locked in opposite orders.
>
> In our architecture, I pair a **Redis Temporary Seat Lock** at the front with **PostgreSQL Atomic State Transitions & Unique Constraints** as the final arbiter:
> 1. When a user selects seat `A1`, the API acquires a short-lived Redis lock: `SET lock:seat:{event_id}:A1 {user_token} NX PX 600000`. Exactly one caller receives `OK`; the second user immediately gets HTTP `409 Conflict` in ~1 ms without hitting PostgreSQL.
> 2. Because a Redis lock is **not** durable proof of ownership (failover or GC pauses can break exclusivity), the official reservation is always committed inside a PostgreSQL transaction on `seats` (enforced by `UNIQUE (event_id, seat_code)`):
>    `UPDATE seats SET status = 'RESERVED', reserved_by = $1, reservation_id = $2, reserved_until = NOW() + INTERVAL '10 minutes', version = version + 1 WHERE event_id = $3 AND seat_code = 'A1' AND status = 'AVAILABLE'`.
>    If 0 rows are affected, the transaction rolls back and returns `409 Seat Already Taken`.
> 3. For multi-seat bookings (`A1, A2, A3`), the Go service **deterministically sorts `seat_code` ascending** before issuing `SELECT ... FOR UPDATE` or batch `UPDATE`, structurally eliminating circular waits and deadlocks.
> 4. When releasing a Redis lock (for example on user cancellation), we execute a **Compare-and-Delete Lua script** that checks `GET key == user_token` before `DEL`, so an expired lock from User A can never accidentally delete User B's active lock."

#### Key Technical Points & Trade-offs
- **Schema Guard**: `UNIQUE (event_id, seat_code)` on `seats` plus a partial unique index on active seat reservations (`WHERE status IN ('RESERVED', 'PAID')`) guarantees two active reservations can never claim the same physical seat.
- **Deterministic Lock Ordering**: sorting `seat_code` (`A1` before `A2`) prior to `SELECT ... FOR UPDATE` eliminates deadlocks by design.
- **`FOR UPDATE NOWAIT` vs. `FOR UPDATE`**: for interactive seat selection, `NOWAIT` is preferable because the losing user fails fast with *"Seat is currently being claimed"* instead of hanging behind a row lock.
- **Fencing / Safe Unlock**: storing a unique owner token (`reservation_id` or `user_id:nonce`) in the Redis lock value and checking it atomically in Lua prevents accidental unlocks.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "What if User A acquires the Redis lock for `A1`, and the Go pod crashes right before writing to PostgreSQL?"**  
   *Concise answer:* Either we use a short pre-lock TTL (such as 30 seconds) before checkout confirmation or write the `RESERVED` state directly to PostgreSQL in the same hold request. If the pod crashes mid-flight, the Redis lock expires automatically via `PX`, and if the DB row was written, the 10-minute expiration pipeline releases it cleanly.
2. **Probe: "Why does the seat map sometimes show a seat as green, yet clicking it returns `409 Conflict`?"**  
   *Concise answer:* That is an intentional trade-off: **eventual consistency** on the cached seat map so 100,000 viewers do not hammer PostgreSQL, paired with **strong consistency** at write/lock time. The UI simply refreshes the rejected seat locally and prompts the user to pick another seat.

#### Red Flags to Avoid
- Relying solely on Redis `SETNX` without verifying `AND status = 'AVAILABLE'` inside PostgreSQL.
- Issuing a raw `DEL lock:seat:...:A1` without verifying token ownership in a Lua script.
- Locking multiple seats in arbitrary client-supplied order without sorting — directly inviting production deadlocks.

**Handbook Chapter Reference:** [09. Seat Selection & Seat Locking](../09-seat-selection-and-locking/README.en.md) · [03. Concurrency Control & Race Conditions](../03-concurrency-control/README.en.md)

---

### Q3. What is the difference between optimistic locking and pessimistic locking (`SELECT ... FOR UPDATE`), and when should you use each (as well as atomic conditional updates)?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "The core difference comes down to your **assumption about conflict frequency** and **when you pay the coordination cost**.
>
> - **Pessimistic Locking (`SELECT ... FOR UPDATE`)** assumes conflicts are *frequent*. You lock the target rows in PostgreSQL up front so competing transactions block until you `COMMIT` or `ROLLBACK`. The cost is connection pool wait time and deadlock risk whenever multiple rows are locked.
> - **Optimistic Locking (CAS using a `version` column)** assumes conflicts are *rare*. You read the row along with `version = 5` without holding a lock, then write with `WHERE id = $1 AND version = 5` while incrementing `version = version + 1`. If `RowsAffected() == 0`, someone modified the row first, so the application rejects or retries.
> - **Atomic Conditional Update** is the third pattern that often gets overlooked in interviews: you skip the upfront `SELECT` altogether and run `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1`. PostgreSQL only acquires the row lock during the `UPDATE` itself until `COMMIT`.
>
> In our ticketing system, I match the mechanism to the contention profile rather than forcing one pattern everywhere:
> 1. **Single-tier stock deduction (`ticket_tiers`)** → **Atomic Conditional Update**, because lock hold time is minimal and flash-sale throughput is highest.
> 2. **High-contention multi-row transitions** (such as multi-seat checkout + reservation insert + per-user quota verification) → **Pessimistic Locking (`SELECT ... FOR UPDATE`)** with sorted IDs and `SET LOCAL lock_timeout = '2s'`, avoiding the retry storm of optimistic locking.
> 3. **Low-contention edits** (admin updating event metadata/prices, or off-peak seat updates) → **Optimistic Locking (`version`)**, allowing concurrent reads without holding database locks."

#### Key Technical Points & Trade-offs
- **Why Optimistic Locking collapses during a flash sale**: if 500 concurrent requests read `version = 10`, 1 wins (`version -> 11`) and **499 fail** and retry—triggering a livelock / retry storm that burns PostgreSQL CPU and I/O.
- **Mandatory Guardrails for Pessimistic Locking**:
  - Never perform external network I/O (Payment Gateway HTTP calls, SMTP, RabbitMQ publish) inside a transaction holding `FOR UPDATE`.
  - Always set `SET LOCAL lock_timeout = '2s'` and `context.WithTimeout` in Go so one stalled transaction never exhausts the connection pool.
  - Use `FOR UPDATE SKIP LOCKED` specifically for worker/queue polling patterns (`outbox_events`, expiration sweepers) so parallel workers never block on the same rows.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "When would you choose `FOR UPDATE NOWAIT` over `FOR UPDATE SKIP LOCKED`?"**  
   *Concise answer:* Use `NOWAIT` for interactive user requests targeting a specific resource (like seat `A1`) so the caller fails fast instead of waiting. Use `SKIP LOCKED` for background workers (Outbox Relay or Expiration Sweeper) that just need *any available batch of pending rows* to process in parallel without contending with peer workers.
2. **Probe: "Does an Atomic Conditional Update still acquire a lock in PostgreSQL?"**  
   *Concise answer:* Yes. Every `UPDATE` in PostgreSQL takes a row-level exclusive lock until transaction commit, but it is significantly more efficient than `SELECT ... FOR UPDATE` + round-trip to Go + `UPDATE`, because no application network round-trip occurs while the lock is held.

#### Red Flags to Avoid
- Claiming *"Optimistic Locking is always faster for high-throughput systems"* — demonstrably false under hot-row flash-sale contention.
- Calling Stripe/Midtrans APIs inside a `SELECT ... FOR UPDATE` database transaction.
- Omitting `lock_timeout` and deterministic lock ordering when discussing `SELECT ... FOR UPDATE`.

**Handbook Chapter Reference:** [03. Concurrency Control & Race Conditions](../03-concurrency-control/README.en.md) · [09. Seat Selection & Seat Locking](../09-seat-selection-and-locking/README.en.md)

---

### Q4. How do you guarantee data consistency between a 10-minute TTL reservation and a payment when they race at the final second?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "This is one of the nastiest edge cases in ticketing: a 10-minute reservation hits second 600 and the Expiration Worker wakes up to release the ticket, while in the exact same millisecond a `PAID` webhook arrives from the Payment Gateway. Without strict serialization, the sweeper can put the ticket back into inventory (`available_stock + 1` or seat `A1 -> AVAILABLE`) even though the customer's card was charged—leading to either a lost paid ticket or two people owning the same seat.
>
> The solution is to **make reservation state transitions mutually exclusive at one authoritative arbitration point—the `reservations` row in PostgreSQL—guarded by a strict state machine**:
> 1. Both paths (Expiration Worker and Payment Webhook Worker) must lock the same `reservations` row via `SELECT status, expires_at FROM reservations WHERE id = $1 FOR UPDATE` (or `UPDATE ... WHERE id = $1 AND status = 'ACTIVE' RETURNING ...`). Because both compete for the exact same PostgreSQL row lock, **mathematically only one path can win**.
> 2. **Case A — Payment wins first**: Payment transitions `reservations.status` from `ACTIVE` to `COMPLETED` (and seats to `PAID`), then commits. When the Expiration Worker acquires the lock milliseconds later, it sees `status = 'COMPLETED'`, performs a clean no-op, and `Ack`s its expiration message without touching inventory.
> 3. **Case B — Expiration wins first (Late Payment)**: Expiration verifies `status = 'ACTIVE' AND expires_at <= NOW()`, transitions the row to `EXPIRED`, and returns the stock/seat inside the same transaction. When the Payment Webhook acquires the lock next, it sees the reservation is already `EXPIRED`.
>    - At this point, we **never silently drop the webhook** or blindly overwrite a seat someone else may already hold.
>    - We record the `payments` row as `PAID` (flagged as a late-payment conflict) and trigger an **automated refund compensation** via the Payment Gateway—or, if business policy allows a short 30–60s grace window and the seat/stock is still `AVAILABLE`, attempt an atomic re-acquisition before falling back to auto-refund.
> 4. Finally, I always build a **30–60 second grace buffer** between the UI countdown and the backend expiration worker, so a user clicking pay at 09:58 doesn't collide head-on with the sweeper at 10:00."

#### Key Technical Points & Trade-offs
- **Single Arbitration Row**: the `reservations` row in PostgreSQL is the sole decider of whether a hold ends as `COMPLETED` or `EXPIRED`.
- **Dual Expiration Architecture**:
  - *Primary*: RabbitMQ Delayed Message (10-minute TTL + DLX routed to `reservation.expired`) for timely release.
  - *Safety Net*: PostgreSQL Sweeper job (`WHERE status = 'ACTIVE' AND expires_at <= NOW() FOR UPDATE SKIP LOCKED LIMIT 500`) to guarantee no reservation stays stuck if a broker message is delayed or lost.
- **Terminal State Machine**: `ACTIVE -> COMPLETED` and `ACTIVE -> EXPIRED` are mutually exclusive terminal transitions; `EXPIRED` never silently flips to `COMPLETED` without explicit stock re-acquisition or refund.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "Why not just use Redis Keyspace Notifications (`__keyevent@0__:expired`) to expire reservations?"**  
   *Concise answer:* Redis keyspace notifications are fire-and-forget (no durability, no ack/retry if the subscriber is offline when the key expires) and Redis expiration timing is lazy/probabilistic. Redis TTL is fine for cache/UI hints, while business expiration must rely on RabbitMQ Delayed Queues + a DB Sweeper fallback.
2. **Probe: "What if the Payment Gateway enforces a 15-minute VA/QRIS expiry while our ticket hold is only 10 minutes?"**  
   *Concise answer:* Always pass an explicit `expiry_time` when creating the Payment Gateway session that is **shorter than or equal to** the reservation TTL (for instance, gateway payment expires at minute 9 while our sweeper releases at minute 10:30). That prevents the vast majority of late-payment races at the source.

#### Red Flags to Avoid
- Letting the Expiration Worker and Payment Handler update `ticket_tiers` or `seats` without first locking and checking the parent `reservations` row transition.
- Returning HTTP `400`/`500` to a `PAID` webhook on an expired reservation with no refund or reconciliation workflow (charging the customer with no ticket!).
- Using in-memory Go `time.AfterFunc` timers for 10-minute holds (lost immediately on pod restart or rolling deploy).

**Handbook Chapter Reference:** [07. Ticket Reservation & Expiration](../07-ticket-reservation-and-expiration/README.en.md) · [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.en.md)

---

## Section B — High-Traffic & Flash-Sale Scaling

### Q5. How do you handle 100,000 concurrent users competing for 5,000 tickets at the same time?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "The biggest mistake in flash-sale system design is trying to scale PostgreSQL to absorb 100,000 simultaneous writes. Economically and technically that makes no sense: we only have 5,000 tickets, which means **95% of requests are mathematically guaranteed to fail**. The architecture's primary job is to **absorb and shed excess load at the outermost, cheapest layers**, so PostgreSQL only processes a controlled stream of viable writes.
>
> I structure this as a 5-stage **Traffic Funnel**:
> 1. **Edge & Static Offloading (CDN + Nginx)**: serve event details, static assets, and schedules from CDN. Terminate TLS at Nginx with strict connection limits and edge IP/bot rate limiting so scrapers never reach application pods.
> 2. **Admission Control (Virtual Waiting Room)**: when gates open at 10:00, all 100,000 users enter a lightweight Redis queue (`queue:waiting:{event_id}`). Only controlled batches—say 2,000–3,000 active shoppers per wave—receive a cryptographically signed short-TTL admission token (JWT/HMAC) to enter ticket selection and checkout.
> 3. **Rate Limiting & Fast-Path Stock Pre-Filter (Redis)**: behind Nginx, Go API pods enforce per-user Token Bucket rate limiting (`ratelimit:user:{user_id}`) and check remaining inventory via an atomic Redis Lua script (`stock:tier:{tier_id}`). The moment all 5,000 tickets are allocated, every subsequent request gets `410 Sold Out` straight from Redis without ever hitting PostgreSQL.
> 4. **Controlled Database Writes (Go API + PgBouncer + PostgreSQL)**: only winning candidates flow through PgBouncer (*transaction pooling*) to execute the Atomic Conditional Update and insert 10-minute `reservations`.
> 5. **Asynchronous Post-Reservation Pipeline (RabbitMQ + Go Workers)**: slow or failure-prone work—Payment Gateway session creation/webhooks, e-ticket PDF/QR rendering, email delivery, and 10-minute expiration timers—runs asynchronously via RabbitMQ so the API maintains low P99 latency and applies clean backpressure when downstream slows down."

#### Key Technical Points & Trade-offs
- **The Traffic Funnel**:
  ```text
  100,000 Users -> CDN/Nginx -> Waiting Room (Redis ZSET) -> ~2k-5k Admitted -> Redis Lua Pre-filter -> PgBouncer -> PostgreSQL (~5k Winning Writes)
  ```
- **Read/Write Isolation**: read-heavy endpoints (event catalog, slightly stale 1–2s tier availability) serve from Redis cache or Read Replicas, dedicating Primary PostgreSQL exclusively to critical writes.
- **Pre-Scaling Before T-0**: never rely on reactive Kubernetes HPA at launch time—new pods take 30–90 seconds to become ready while 5,000 tickets can sell out in 15 seconds. Pre-warm Go pods, PgBouncer pools, and Redis caches on a schedule ahead of T-0.
- **Graceful Degradation**: disable non-essential features (recommendations, order history, live analytics) via feature flags during peak minutes to devote 100% of CPU and DB headroom to booking and payment.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "What if all 5,000 tickets are reserved in 10 seconds, but 1,500 users abandon payment after 10 minutes?"**  
   *Concise answer:* The Waiting Room keeps queued users in a *"Tickets currently held — standing by for released seats"* state. As Expiration Workers return unpaid tickets to PostgreSQL and reconcile `stock:tier:{tier_id}` in Redis, the Admission Controller automatically lets the next wave in to claim the released inventory.
2. **Probe: "How do you stop a scalper from spinning up 1,000 bot accounts to sweep the tickets?"**  
   *Concise answer:* Combine database-enforced per-user/ID-number purchase caps (`MAX 4 tickets per user per event`), WAF/bot challenge before entering the Waiting Room, and layered per-user + per-IP-subnet rate limiting at the edge and Redis.

#### Red Flags to Avoid
- Relying on reactive CPU-based autoscaling (HPA) to survive an instantaneous T-0 spike.
- Letting 100,000 requests slam PostgreSQL directly and assuming *"just vertically scale RDS to the biggest instance"* will hold.
- Generating PDF e-tickets and sending SMTP emails synchronously inside the checkout HTTP request.

**Handbook Chapter Reference:** [01. High-Throughput Fundamentals](../01-high-throughput-fundamentals/README.en.md) · [02. Ticketing System Architecture](../02-ticketing-architecture/README.en.md) · [05. Flash Sale & Traffic Spike Handling](../05-flash-sale-and-traffic-spike/README.en.md)

---

### Q6. How do you design a fair, anti-bypass Virtual Waiting Room / Queue Gate?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "A Virtual Waiting Room cannot just be a frontend spinner—if it's only enforced in JavaScript, any script can `curl POST /api/v1/reservations` directly and skip the line. It has to be **enforced server-side and at the edge**, **provably fair**, and **tamper-proof**.
>
> Here is how I design it using Redis and signed admission tokens:
> 1. **Pre-Queue Randomization (Eliminating Clock/Latency Advantage)**: 15–30 minutes before the 10:00 AM drop, everyone arriving in the lobby gets a `queue_id`. At exactly 10:00 AM, all pre-queue participants are shuffled via a fair lottery to assign initial ranks in a Redis Sorted Set `queue:waiting:{event_id}`, while anyone arriving after 10:00 AM joins strictly FIFO behind them. This neutralizes bots with 2 ms latency gaming `09:59:59.999`.
> 2. **Admission Controller (Background Pacer)**: a lightweight controller tracks active shopper capacity (for example, capping active checkout sessions at 2,500 based on live API/DB health). Every second, it pops available slots via `ZPOPMIN` from `queue:waiting:{event_id}`, registers them in `admitted:{event_id}:{user_id}` with a bounded TTL (e.g., 10 minutes), and issues a **cryptographically signed Admission Token (JWT with HMAC-SHA256 or Ed25519)** binding `user_id`, `event_id`, `jti`, and `exp`.
> 3. **Anti-Bypass Enforcement in Nginx / Gin Middleware**: every booking endpoint (`POST /reservations`, `POST /seats/lock`) validates the Admission Token before touching business logic:
>    - Verify cryptographic signature and `exp`.
>    - Verify `token.user_id == authenticated_session.user_id` so tokens cannot be stolen or resold across accounts.
>    - Check active admission state in Redis (`GET admitted:{event_id}:{user_id}`) so tokens cannot be replayed after checkout completes or gets revoked.
> 4. **Resource-Efficient Status Polling**: queued clients do not poll the main API every 500 ms; they use adaptive polling (every 5–10 seconds with jitter) against a separate stateless queue-status tier that only reads rank (`ZRANK`) and current serving pointer from Redis."

#### Key Technical Points & Trade-offs
- **Redis Data Structures**:
  - `queue:waiting:{event_id}` (`ZSET`): `member = user_id`, `score = lottery_rank_or_timestamp`. `ZRANK` computes live queue position in `O(log N)`.
  - `admitted:{event_id}:{user_id}` (`STRING` + TTL): tracks active checkout eligibility.
- **Anti-Refresh Abuse**: bind the queue entry to `user_id` via `ZADD ... NX`, so refreshing the page neither jumps the line nor loses the user's spot.
- **Infrastructure Isolation**: deploy the Waiting Room service and its Redis cluster separately from the checkout Redis/PostgreSQL tier so 100,000 queued viewers polling their rank never degrade active checkout latency.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "What if a user gets admitted, but they already closed their browser tab so the slot goes unused?"**  
   *Concise answer:* Admitted tokens carry a short **claim window** (such as 2 minutes to enter checkout) plus a hard total TTL. Unclaimed slots expire automatically and the Admission Controller immediately admits the next user in line.
2. **Probe: "Why not open WebSockets for all 100,000 queued users?"**  
   *Concise answer:* Maintaining 100,000 stateful WebSocket connections demands specialized kernel, memory, and load-balancer tuning, whereas the waiting room only needs a periodic rank number. Jittered short-polling every 5–10 seconds against a stateless edge/Redis tier is far simpler to operate and scale horizontally.

#### Red Flags to Avoid
- Enforcing queue position only in frontend UI code without backend token validation.
- Issuing anonymous admission tokens not bound to `user_id` (allowing scalpers to resell queue links).
- Running `SELECT COUNT(*)` against PostgreSQL every second for 100,000 queued users to compute queue positions.

**Handbook Chapter Reference:** [05. Flash Sale & Traffic Spike Handling](../05-flash-sale-and-traffic-spike/README.en.md) · [04. Redis & Caching Strategy](../04-redis-and-caching/README.en.md)

---

### Q7. When should you use Redis (and why must Redis never be the sole source of truth for ticket stock)?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "I use Redis wherever we need **sub-millisecond latency, atomic in-memory operations, and ephemeral or reconstructible state**. In our ticketing system, Redis shines in five specific roles:
> 1. **Read Caching** for event metadata and seat-map snapshots (Cache-Aside + short TTL + singleflight/jitter) to absorb 100,000 concurrent viewers.
> 2. **Fast-Path Stock Pre-Filtering** (`stock:tier:{tier_id}` via atomic Lua script) so post-sellout traffic gets rejected before touching PostgreSQL.
> 3. **Rate Limiting & Virtual Waiting Room** (`ratelimit:user:{user_id}` Token Bucket Lua, `queue:waiting:{event_id}` Sorted Set).
> 4. **Short-Lived Distributed Seat Locks** (`lock:seat:{event_id}:{seat_code}` via `SET NX PX` + owner token) to deflect colliding seat clicks in ~1 ms.
> 5. **Fast-Path Idempotency Cache** (`idemp:{user_id}:{idempotency_key}`) to absorb rapid double-clicks.
>
> However, **Redis must never be the sole source of truth for ticket inventory or payment state**, for three fundamental reasons:
> 1. **Durability & Async Replication Failover Window**: Redis is in-memory. Even with AOF `everysec` and Sentinel/Cluster, replication to replicas is **asynchronous**. If the primary crashes 200 ms after a `DECR` succeeds and before replication ships, the newly promoted replica never saw that decrement—inventory jumps back up and overselling occurs.
> 2. **No Multi-Entity ACID Transactions or Relational Constraints**: buying a ticket isn't just decrementing an integer; it must atomically insert `reservations`, claim `seats`, create `orders`, and append `outbox_events`. Redis does not provide relational `FOREIGN KEY` and `CHECK` invariants across multi-table entities like PostgreSQL.
> 3. **Memory Eviction & State Drift**: under memory pressure with a misconfigured eviction policy, or after a partial failure between Redis and PostgreSQL, in-memory counters can vanish or drift.
>
> Therefore, the right architecture is **Redis as a performance shield and fast-path coordinator, PostgreSQL as the sole durable source of truth**, paired with rollback compensation and periodic DB-to-Redis reconciliation."

#### Key Technical Points & Trade-offs
- **Atomicity in Redis**: always combine check-and-decrement inside a **Lua script** (never a separate Go `GET` followed by `DECR`), because Redis executes Lua atomically on its single command thread.
- **Cache Stampede Prevention**: pair TTL jitter (`baseTTL + rand(0..30s)`) with Go `singleflight.Group` so only one goroutine per pod queries PostgreSQL when a hot event key expires.
- **Eviction Policy Separation**: isolate pure **cache instances** (`allkeys-lru`) from **coordination state** like rate limits, seat locks, and stock counters (`noeviction` with tight memory alerts) so catalog caching can never evict an active lock or counter.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "What happens if Redis goes down completely in the middle of a flash sale? Does the entire ticketing platform die?"**  
   *Concise answer:* We design **circuit breakers with degraded fallback**. If Redis becomes unreachable, reads fall back to Read Replicas (under strict Nginx rate limiting), while writes remain safe because PostgreSQL is the authoritative source of truth—we simply tighten Nginx admission limits so the write rate reaching PostgreSQL stays within PgBouncer capacity. Throughput drops, but **zero data corruption or overselling occurs**.
2. **Probe: "How do you handle drift between `stock:tier:{tier_id}` in Redis and `available_stock` in PostgreSQL?"**  
   *Concise answer:* Temporary slight under-reporting in Redis is safer than permanent over-reporting; whenever a PostgreSQL transaction rolls back after a Redis decrement, we compensate with `INCRBY`. On top of that, a periodic reconciliation worker (every 10–30 seconds, or triggered as stock nears zero) recalculates Redis counters directly from PostgreSQL.

#### Red Flags to Avoid
- Claiming *"just turn on `appendfsync always` in Redis and it replaces PostgreSQL"* — destroys Redis latency while still lacking multi-table ACID constraints.
- Doing `GET stock` followed by `DECR stock` as two separate network round-trips from Go without Lua.
- Mixing catalog cache keys and distributed lock keys in one Redis instance configured with `allkeys-lru`.

**Handbook Chapter Reference:** [04. Redis & Caching Strategy](../04-redis-and-caching/README.en.md) · [03. Concurrency Control & Race Conditions](../03-concurrency-control/README.en.md)

---

### Q8. How do you solve PostgreSQL database bottlenecks during a flash sale?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "During a flash sale, PostgreSQL rarely dies from running out of disk—it collapses from four concrete bottlenecks: **connection exhaustion**, **hot-row lock contention**, **missing indexes / sequential scans**, and **bloat/WAL I/O spikes from heavy updates**. I tackle these systematically from connection management down to indexing and topology:
> 1. **Connection Pooling with PgBouncer (Transaction Mode)**: every native PostgreSQL backend connection consumes ~5–10 MB of RAM plus OS context-switching overhead. If 30 Go pods each open 50 connections, 1,500 active backends will thrash PostgreSQL. Putting **PgBouncer in `transaction` pooling mode** in front multiplexes thousands of application connections onto ~50–100 active PostgreSQL connections tuned to vCPU count.
> 2. **Ultra-Short, I/O-Free Transactions**: keep reservation transactions to 2–3 indexed SQL statements (< 5 ms), guarded by `SET LOCAL lock_timeout = '2s'` and `statement_timeout`. Never make HTTP calls to a Payment Gateway between `BEGIN` and `COMMIT`.
> 3. **Targeted Composite & Partial Indexing**: verified with `EXPLAIN (ANALYZE, BUFFERS)` so zero `Seq Scan` hits hot paths—`UNIQUE (event_id, seat_code)` on `seats`, composite `(event_id, status, seat_code)` for seat-map queries, and a **Partial Index** `CREATE INDEX idx_reservations_active_exp ON reservations (expires_at) WHERE status = 'ACTIVE'` so the expiration sweeper only scans active holds instead of millions of historical `COMPLETED`/`EXPIRED` rows.
> 4. **Read/Write Splitting & Cache Offloading**: route event browsing, catalog reads, and order history to Redis or **PostgreSQL Read Replicas**, leaving Primary 100% dedicated to critical writes.
> 5. **Partitioning & HOT Update Hygiene**: partition high-growth tables (`reservations`, `orders`, `outbox_events`) by `created_at` (weekly/monthly) or `event_id` so hot indexes stay resident in `shared_buffers` and `VACUUM` stays fast. On heavily updated tables like `ticket_tiers`, avoid indexing `available_stock` so PostgreSQL can leverage **HOT (Heap-Only Tuple) updates** and minimize index write amplification."

#### Key Technical Points & Trade-offs
- **PgBouncer Transaction Pooling Gotchas**: avoid session-level prepared statements (or use simple protocol / PgBouncer >= 1.21 protocol-level prepared statement support), and always use `SET LOCAL` (never session `SET`) for `lock_timeout` so settings don't bleed across clients.
- **Read Replica Lag Trade-off**: Read Replicas trail the Primary by milliseconds to seconds. Therefore, **pre-booking stock checks and payment verification must never read from a Read Replica**—they must hit Primary.
- **Hot-Row Sharding (Extreme-Scale Option)**: if a single `ticket_tiers` row still saturates lock throughput at >5,000 write RPS on one tier, split the 5,000 tickets across 10–20 `tier_stock_buckets` rows and route requests randomly/by hash across buckets to reduce lock contention 10–20x.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "How do you diagnose whether a PostgreSQL bottleneck is CPU, disk I/O, or lock contention?"**  
   *Concise answer:* Inspect `pg_stat_activity` (`wait_event_type` and `wait_event`): heavy `Lock` (`tuple`/`transactionid`) points to hot-row contention; heavy `IO` (`DataFileRead`/`WALWrite`) points to buffer cache misses or WAL disk saturation; high CPU with active queries and no wait events usually indicates missing indexes or sequential scans, which we confirm via `pg_stat_statements` and `EXPLAIN (ANALYZE, BUFFERS)`.
2. **Probe: "Why not shard PostgreSQL horizontally from day one?"**  
   *Concise answer:* Horizontal database sharding adds steep operational and architectural complexity (cross-shard joins, distributed transactions, resharding). With a Waiting Room + Redis pre-filter + PgBouncer + Partial Indexes + Read Replicas, one tuned PostgreSQL Primary comfortably sustains tens of thousands of reservations per minute for 5,000–50,000 ticket drops. Sharding only pays off when concurrent multi-event write volume exceeds a single Primary's vertical ceiling.

#### Red Flags to Avoid
- Indexing every column blindly without `EXPLAIN ANALYZE` (cripples `INSERT`/`UPDATE` write throughput during flash sales).
- Cranking `max_connections = 5000` in `postgresql.conf` instead of deploying PgBouncer.
- Reading authoritative stock or payment state from an async Read Replica.

**Handbook Chapter Reference:** [11. Database Optimization](../11-database-optimization/README.en.md) · [12. Monitoring & Observability](../12-monitoring-and-observability/README.en.md)

---

## Section C — Asynchronous Workers, Payments, & Reliability

### Q9. Why use a message queue (RabbitMQ) instead of processing everything synchronously?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "In a ticketing flow, one part **must be synchronous** because the user needs immediate confirmation—verifying stock/seat availability and creating `reservations` in PostgreSQL. Beyond that, several downstream steps are slow, failure-prone, or externally coupled: calling the Payment Gateway, ingesting payment webhooks, rendering QR/PDF e-tickets, sending emails/notifications, and scheduling 10-minute expiration releases.
>
> Running all of those synchronously inside a Gin HTTP handler fails in three ways:
> 1. **Latency & Timeout Cascades**: if the Payment Gateway or SMTP provider slows down to 5 seconds, thousands of HTTP connections pile up at Nginx and time out, causing users to hammer retry.
> 2. **Tight Coupling & Blast Radius**: an outage in the PDF renderer or email service would take down the core checkout endpoint and stop revenue collection.
> 3. **No Load Leveling**: a 10,000-event burst in 2 seconds hits downstream services unfiltered.
>
> Placing **RabbitMQ** between our API/Outbox and Go Worker Pools solves all three:
> - The API commits the core DB state + outbox event and responds fast (`201 Created` / `202 Accepted`).
> - RabbitMQ acts as a **shock absorber** (*load leveling*): workers pull messages at a steady, bounded concurrency (`PrefetchCount` / QoS) safe for PostgreSQL and external APIs.
> - We get built-in **reliability primitives**: manual `Ack`, retry queues with exponential backoff, **Dead Letter Queues (DLQ)** for poison messages, and **delayed TTL + DLX** routing to trigger `reservation.expired` exactly 10 minutes later."

#### Key Technical Points & Trade-offs
- **Synchronous vs. Asynchronous Boundary**:
  - *Synchronous*: `POST /reservations` (inventory/seat claim must be deterministic before redirecting to payment).
  - *Asynchronous*: `order.paid` -> e-ticket generation & email, `payment.webhook.received` -> payment state processing, `reservation.expired` -> 10-minute stock release.
- **Why RabbitMQ over Kafka here**: RabbitMQ excels at task queues, flexible topic/direct routing, per-message `Ack`/`Nack`, and native `TTL + DLX` delayed queues without needing custom partition-offset management. Kafka shines for high-throughput event streaming, long-term log replay, and real-time analytics pipelines.
- **Key Trade-off**: asynchronous pipelines introduce **eventual consistency** (users see *"Confirming payment / generating e-ticket"* for 1–2 seconds) and operational overhead (monitoring queue lag, DLQ replay tooling, and strictly idempotent consumers).

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "How does the user know their order succeeded if post-payment processing is asynchronous?"**  
   *Concise answer:* Checkout immediately returns an `order_id` with status `PENDING_PAYMENT` or `PROCESSING`. The frontend runs lightweight polling on `GET /api/v1/orders/{id}` (or receives a push notification via SSE/WebSocket) until the status transitions to `PAID` and the e-ticket download link is ready.
2. **Probe: "How do you stop a slow worker or message flood from OOM-killing your Go consumer?"**  
   *Concise answer:* Configure **RabbitMQ QoS (`channel.Qos(prefetchCount, 0, false)`)**—for example `prefetch = 20` matched to the Go worker pool size—so the broker never pushes thousands of unacked messages into a single worker's memory.

#### Red Flags to Avoid
- Pushing stock validation itself blindly onto a queue without explaining the UX confirmation flow, or conversely keeping everything synchronous.
- Saying *"just spawn `go sendEmail()` in the Gin handler, no queue needed"* — any pod crash or rolling deployment silently drops in-memory goroutines with zero retry.
- Forgetting that at-least-once broker delivery mandates idempotent consumers.

**Handbook Chapter Reference:** [06. Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.en.md) · [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.en.md)

---

### Q10. What happens if a worker crashes (or gets OOM-killed) in the middle of processing an order or payment?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "In distributed systems, you have to assume workers **will** die mid-flight—from OOM kills, spot node preemption, or rolling deploys—right in the middle of processing an order or payment. If you use `auto-ack`, that message vanishes forever and the customer's order is permanently stuck.
>
> To guarantee **zero message loss and zero corrupted state**, I combine four interlocking mechanisms:
> 1. **Manual Acknowledgement (`autoAck = false`) + Durable Queues & Persistent Messages**: the Go worker only calls `msg.Ack(false)` **after** the PostgreSQL transaction has successfully committed. If the worker crashes beforehand, the TCP connection drops and RabbitMQ automatically requeues/redelivers the message to a healthy peer worker.
> 2. **Database Transaction Atomicity**: all local state updates (updating `payments`, `orders`, and flipping `seats` to `PAID`) happen inside one PostgreSQL transaction. A mid-flight crash causes PostgreSQL to automatically `ROLLBACK`, leaving zero half-written state.
> 3. **Idempotent Consumers (Critical for Post-Commit Crash)**: consider the classic window where the worker successfully `COMMIT`s to PostgreSQL, then dies **1 millisecond before** sending `msg.Ack` to RabbitMQ. RabbitMQ redelivers the message (`redelivered = true`) to another worker. Because our consumer is **idempotent** (checking `event_id` in `processed_events`, `UNIQUE (provider_ref)`, or guarding transitions with `WHERE status = 'PENDING'`), the second worker detects the work is already done, executes a clean no-op, and calls `Ack`.
> 4. **Bounded Retries + Dead Letter Queue (DLQ) + Graceful Shutdown**: if a poison message repeatedly crashes workers (e.g., malformed payload triggering a panic), retry headers (`x-death` / retry count) cap attempts (say 5 retries with exponential backoff) before routing the message to `*.dlq` and paging on-call—preventing infinite crash loops. Workers also trap `SIGTERM` to stop fetching new messages and drain in-flight work cleanly before exiting."

#### Key Technical Points & Trade-offs
- **At-Least-Once + Idempotency = Effectively-Once**: message brokers cannot guarantee true exactly-once across network boundaries; combining `manual ack` with PostgreSQL deduplication/state guards inside the same transaction achieves effectively-once semantics in practice.
- **Transient vs. Permanent Errors**:
  - *Transient* (DB timeout, downstream 503): route to retry queue with delayed backoff.
  - *Permanent* (schema validation error, violated business invariant): `Nack(requeue=false)` straight to DLQ instead of burning retries.
- **Consumer Delivery Timeout**: RabbitMQ enforces `consumer_timeout` (default 30 minutes); keep Go handler `context.WithTimeout` far shorter so hung handlers don't starve prefetch slots.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "What if the worker crashes right after calling the Payment Gateway's charge/create API, but before saving the response to PostgreSQL?"**  
   *Concise answer:* We always send a **deterministic `Idempotency-Key`** (derived from `order_id` / `payment_attempt_id`) to the Payment Gateway. When the redelivered message retries the gateway call with the same key, the gateway returns the existing transaction rather than charging the user twice. A periodic reconciliation job also resolves any hanging attempts against the gateway's status API.
2. **Probe: "Why not just call `msg.Nack(false, true)` to immediately requeue on error?"**  
   *Concise answer:* Immediate requeue on a persistent failure creates a tight hot-loop—the same message fails thousands of times per second, pegging worker CPU and flooding logs. Always route retries through delayed backoff queues and cap attempts into a DLQ.

#### Red Flags to Avoid
- Configuring `autoAck = true` on payment or order consumers.
- Calling `msg.Ack()` at the start of the worker handler before committing database writes.
- Claiming *"RabbitMQ gives us exactly-once delivery"* without explaining consumer-side idempotency.

**Handbook Chapter Reference:** [06. Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.en.md) · [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.en.md)

---

### Q11. How do you handle duplicate payments (including client timeout followed by frontend retries)?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "This happens constantly on mobile networks: a user taps **Pay**, the request reaches our Go API, we create the order and call the Payment Gateway, and right before the HTTP response makes it back to the phone, the connection drops (*client timeout*). The frontend—or an anxious user—retries the exact same `POST /api/v1/orders` or `POST /api/v1/payments` request. Without end-to-end idempotency, the user gets double-charged.
>
> I close every gap in that chain across four layers:
> 1. **Client-Generated `Idempotency-Key` Header**: the frontend generates a UUID v4 per checkout attempt (persisted in local state for that reservation's payment attempt) and sends it in the `Idempotency-Key` header on both the initial call and every retry.
> 2. **Atomic Lock & State Table (`idempotency_keys`) + Redis Fast-Path**:
>    - On the first request, we insert into `idempotency_keys(key, user_id, request_hash, status='IN_PROGRESS', locked_until)` keyed by `PRIMARY KEY (user_id, key)`.
>    - If a retry arrives **while the first request is still running**, `INSERT ... ON CONFLICT DO NOTHING` sees `status = 'IN_PROGRESS'` and returns `409 Conflict` (with `Retry-After`) instead of launching a parallel execution.
>    - If a retry arrives **after the first request completes (`COMPLETED`)**, we compare `request_hash` (returning `422 Unprocessable Entity` if the same key was mistakenly reused with a different payload) and replay the exact stored `response_code` and `response_body`—returning the identical payment URL/token.
> 3. **Domain-Level Unique Constraints in PostgreSQL**: as a second line of defense if the client fails to reuse the key (e.g., opening a second browser tab for the same reservation), `orders` enforces **`UNIQUE (reservation_id)`** and **`UNIQUE (user_id, idempotency_key)`**, while `payments` enforces **`UNIQUE (provider_ref)`**. One reservation structurally cannot spawn two active orders.
> 4. **Forwarded Gateway Idempotency + Financial Reconciliation**: when calling the Payment Gateway from Go, we forward a deterministic `Idempotency-Key` derived from `order_id` so server-side retries don't double-charge either. For extreme edge cases where two charges still slip through at the acquiring bank, an hourly/daily **Payment Reconciliation** job diffs gateway settlement reports against `payments` and triggers automated refunds or finance alerts."

#### Key Technical Points & Trade-offs
- **Payload Hash Verification (`request_hash`)**: storing a SHA-256 hash of the request payload in `idempotency_keys` ensures a buggy client reusing an old key for a different order gets rejected (`422`) rather than silently receiving a stale response.
- **Recovering Stuck `IN_PROGRESS` Rows**: `locked_until` (a 30–60s lease) ensures that if the first pod crashes before writing `COMPLETED`/`FAILED`, a later retry can safely recover by checking existing order/gateway state.
- **Never Rely on Redis Alone for Payment Idempotency**: Redis (`idemp:{user_id}:{key}`) serves only as a fast-path cache; PostgreSQL `idempotency_keys` + `UNIQUE (reservation_id)` remains the durable guarantee so Redis eviction or failover can never allow a double charge.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "What if the first attempt fails because the card was declined (`402 Payment Failed`)? Should the client reuse the same `Idempotency-Key` when switching to another card?"**  
   *Concise answer:* No. Once an attempt hits a terminal payment failure (insufficient funds or declined card), the frontend must mint a fresh `Idempotency-Key` for the new payment attempt, while the old key continues replaying the original declined response if retried over a flaky network.
2. **Probe: "How long should records remain in `idempotency_keys`?"**  
   *Concise answer:* At least 24–72 hours (well beyond client retry windows and the 10-minute reservation TTL), then pruned cheaply via daily table partitions or a background cleanup job to keep the table compact.

#### Red Flags to Avoid
- Saying *"just disable the Pay button in the frontend after the first click"* — useless against network timeout retries, multiple tabs, or direct API calls.
- Storing idempotency keys exclusively in Redis with no PostgreSQL `UNIQUE` constraints (`orders.reservation_id`, `payments.provider_ref`).
- Ignoring **concurrent duplicate requests** (two identical requests landing in the same millisecond before the first finishes).

**Handbook Chapter Reference:** [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.en.md) · [07. Ticket Reservation & Expiration](../07-ticket-reservation-and-expiration/README.en.md)

---

### Q12. How do you handle duplicate or out-of-order payment webhooks?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "Payment Gateways universally deliver webhooks with **at-least-once semantics** and **no ordering guarantee**. In production, receiving the `PAID` webhook three times (because our `200 OK` was slow once) or receiving a delayed `PENDING` / `FAILED` webhook *after* `PAID` has already been processed is completely normal.
>
> A production-grade webhook pipeline rests on five pillars:
> 1. **Cryptographic Verification & Replay Guard at Ingress**: before touching any business logic, verify the **HMAC-SHA256 signature** against the raw request body using `hmac.Equal` (*constant-time comparison* to prevent timing attacks), and validate the webhook timestamp to reject stale replays.
> 2. **Fast Ack + Async Ingestion**: the Gin webhook handler only verifies the signature, persists the raw event (or publishes it to RabbitMQ exchange `ticketing.webhooks` with routing key `payment.webhook.received`), and immediately returns `200 OK` in < 50 ms. Doing heavy work synchronously for 6 seconds causes the gateway to time out and fire retry storms.
> 3. **Event Deduplication (`provider_event_id`)**: the webhook worker inserts the gateway's unique event ID into `webhook_events` with `UNIQUE (provider, provider_event_id)`. Any exact duplicate hits `INSERT ... ON CONFLICT DO NOTHING` and terminates idempotently.
> 4. **Monotonic Payment State Machine (Defeating Out-of-Order Events)**: inside a PostgreSQL transaction, we lock the `payments` row (`SELECT ... FOR UPDATE`) and enforce strict forward-only transitions:
>    `INITIATED -> PENDING -> PAID -> REFUNDED` (or `PENDING -> FAILED`).
>    If the current status is already `PAID` and a late `PENDING` or `FAILED` webhook arrives, the state machine **refuses to regress**, logs an audit record, and still `Ack`s the message so it stops retrying.
> 5. **Polling Reconciliation Safety Net**: if a webhook is dropped completely due to a network outage, a background reconciliation worker polls the Payment Gateway's transaction status API for any `PENDING` payment older than a threshold, ensuring eventual convergence even with zero webhooks."

#### Key Technical Points & Trade-offs
- **Monotonic State Machine Transition Map**:
  ```text
  INITIATED --> PENDING --> PAID --> REFUNDED
                   |
                   +------> FAILED
  (Late PENDING/FAILED arriving while state is already PAID => IGNORE / NO-OP!)
  ```
- **When to Return `200 OK` vs. `5xx` to the Gateway**:
  - Invalid HMAC signature → `401 Unauthorized` (do not retry).
  - Duplicate or stale out-of-order event → `200 OK` (tell the gateway to stop redelivering).
  - Temporary RabbitMQ/DB failure during ingestion → `503 Service Unavailable` so the gateway backs off and retries.
- **Amount & Currency Cross-Check**: never blindly trust a webhook status; verify `amount_cents` and `currency` from the payload (or server-to-server gateway lookup) against `orders.total_cents` before marking `PAID`.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "What if a `REFUNDED` webhook arrives before the `PAID` webhook ever lands?"**  
   *Concise answer:* Either perform a *fetch-on-conflict* call to the Payment Gateway's authoritative status API, or allow a monotonic jump to `REFUNDED` (since `REFUNDED` is a higher terminal state implying funds were settled and returned), record the full audit trail, and ensure tickets/seats are revoked and never issued.
2. **Probe: "If you immediately reply `200 OK` after publishing to RabbitMQ, what if RabbitMQ is down when the webhook hits?"**  
   *Concise answer:* If publishing fails (or even safer: if we persist the raw webhook into a PostgreSQL `webhook_inbox` table inside a local transaction), the endpoint returns `500/503` so the Payment Gateway automatically retries delivery with exponential backoff.

#### Red Flags to Avoid
- Executing a blind `UPDATE payments SET status = $1 WHERE provider_ref = $2` without checking the current state (an out-of-order `PENDING` overwrites `PAID`!).
- Comparing HMAC signatures with plain `==` string equality, or skipping signature verification entirely.
- Generating PDF e-tickets and sending emails synchronously inside the webhook HTTP handler.

**Handbook Chapter Reference:** [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.en.md) · [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.en.md)

---

## Section D — Bonus Senior/Staff Deep-Dive

### Q13. How do you solve the dual-write problem between PostgreSQL and RabbitMQ (Transactional Outbox Pattern)?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "The dual-write problem appears whenever one business action has to mutate two independent systems—for example, committing `orders.status = 'PAID'` in PostgreSQL and calling `Publish("order.paid")` on RabbitMQ. Because PostgreSQL and RabbitMQ don't share an atomic distributed transaction (and 2PC/XA is a non-starter for high-throughput microservices), partial failures are inevitable:
> - **Failure Mode 1**: PostgreSQL `COMMIT` succeeds, then the Go pod crashes or RabbitMQ times out before `Publish` completes → the order is `PAID`, yet no e-ticket is ever generated (*silent lost event*).
> - **Failure Mode 2**: `Publish` succeeds first, then PostgreSQL rolls back → downstream consumers issue an e-ticket for an unpaid order (*phantom event*).
>
> The production pattern I use to eliminate dual writes is the **Transactional Outbox Pattern**:
> 1. Inside the **exact same local PostgreSQL ACID transaction** that executes `UPDATE orders SET status = 'PAID'` and `UPDATE seats SET status = 'PAID'`, we insert an event row into **`outbox_events`** (`id`, `aggregate_type`, `aggregate_id`, `event_type`, `payload`, `status = 'PENDING'`). Because both writes live in one ACID transaction, they are strictly all-or-nothing—it is impossible to have a `PAID` order without an outbox event, or an outbox event if the transaction rolls back.
> 2. A separate **Outbox Relay** process—either a lightweight Go poller using `SELECT ... FROM outbox_events WHERE status = 'PENDING' ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED`, or **Debezium CDC** tailing PostgreSQL WAL—reads pending rows, publishes them to RabbitMQ with **Publisher Confirms**, and marks `status = 'PUBLISHED', published_at = NOW()`.
> 3. Because the relay can crash right after RabbitMQ confirms the publish but before marking `PUBLISHED` in PostgreSQL, this guarantees **at-least-once delivery**—which is why every RabbitMQ consumer remains strictly **idempotent** using `outbox_events.id` as its deduplication key."

#### Key Technical Points & Trade-offs
- **Polling Relay vs. CDC (Debezium)**:
  - *Polling Relay (`FOR UPDATE SKIP LOCKED`)*: operationally simple with zero extra Kafka Connect/Debezium infrastructure; easily sustains thousands of events/sec when paired with a **Partial Index** `WHERE status = 'PENDING'` and retention partitioning.
  - *CDC via PostgreSQL Logical Replication (WAL)*: delivers lower publish latency (tens of milliseconds) and removes polling load from Primary DB at very high event volume.
- **RabbitMQ Publisher Confirms**: the relay must wait for broker acknowledgement before updating `status = 'PUBLISHED'`; otherwise messages sitting in TCP buffers can vanish if RabbitMQ restarts.
- **Connection to the Saga Pattern**: for multi-service workflows (Ticketing -> Payment -> Notification -> Refund compensation), the Transactional Outbox is the reliability backbone ensuring no Saga step or compensating event is ever silently lost.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "Won't `outbox_events` bloat PostgreSQL if you process millions of events?"**  
   *Concise answer:* Not if you design for retention up front: put a partial index solely on `status = 'PENDING'` so the working index stays tiny (hundreds of active rows), and drop `PUBLISHED` rows older than 7 days instantly via **daily table partitioning** (`DROP TABLE`) instead of running massive `DELETE` + `VACUUM` sweeps.
2. **Probe: "How do you preserve event ordering (e.g., `order.created` before `order.paid`) if multiple Outbox Relays run concurrently?"**  
   *Concise answer:* Either partition relay work deterministically by `aggregate_id` or—even more resilient—design downstream consumers to be **order-tolerant** via database state machines and monotonic versions/timestamps so minor reordering never corrupts state.

#### Red Flags to Avoid
- Calling `rabbitmq.Publish()` inside an open PostgreSQL transaction (publishes phantom events on rollback and holds DB locks across broker network I/O).
- Proposing Two-Phase Commit (2PC / XA) across PostgreSQL and RabbitMQ for a low-latency flash-sale system.
- Implementing the Outbox Pattern while forgetting consumer-side idempotency.

**Handbook Chapter Reference:** [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.en.md) · [06. Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.en.md)

---

### Q14. How do you verify a ticketing system is ready for a flash sale before launch day (k6 Load Testing + War Room Observability)?

#### How to Answer the Interviewer (Natural Senior Engineer Style)
> "I never assume an architecture is launch-ready just because the whiteboard looks clean—and I never extrapolate fabricated RPS numbers without running real tests against production-equivalent infrastructure. Pre-launch readiness comes down to two disciplined practices: **staged k6 load testing** and **War Room observability + Game Day drills**.
>
> 1. **Staged Load Testing Methodology (k6)**:
>    - Never blast 100,000 VUs from a single laptop (your load generator saturates its own CPU and ephemeral ports before the backend even sweats). I ramp in stages: **1,000 VU baseline load test** → **10,000 VU stress & spike test** → a **distributed k6 cluster** (e.g., k6 Operator on Kubernetes across multiple generator nodes) to simulate the conceptual **100,000 VU** profile complete with realistic think times, Waiting Room flow, and 5,000-ticket contention.
>    - We run four distinct profiles: **Load Test** (steady baseline), **Spike Test** (instant T-0 wall of traffic), **Stress Test** (find the exact breaking point), and **Soak Test** (catch Go goroutine leaks, DB connection leaks, and bloat over extended duration).
>    - Beyond checking SLOs like P99 < 300 ms and 5xx < 0.1%, the most important step is **Post-Test Data Invariant Verification**: query PostgreSQL directly to prove `COUNT(active_or_paid_reservations) <= 5000`, `available_stock >= 0`, zero double-booked seats, and zero unexpected DLQ messages.
> 2. **War Room Observability & Game Day (Prometheus + Grafana + OpenTelemetry)**:
>    - Before launch day, four dashboard rows are live in the War Room: **(a) API RED Metrics** (RPS, 4xx vs. 5xx split, P50/P95/P99 latency per route), **(b) Real-Time Business Funnel** (Waiting Room depth, admission rate, `available_stock`, reservation-to-paid conversion, expiration volume), **(c) Data & Queue Saturation** (PgBouncer active/waiting clients, PostgreSQL lock waits, Redis hit ratio & memory, RabbitMQ queue lag & DLQ depth), and **(d) OpenTelemetry Distributed Traces** linked via `trace_id` to structured JSON logs so P99 tail latency can be pinned down to the exact span in minutes.
>    - Finally, run a short **Game Day drill** in staging: kill a worker pod mid-traffic and inject 5-second latency into the mock Payment Gateway to verify alerts fire accurately, backpressure holds, and on-call runbooks work under pressure."

#### Key Technical Points & Trade-offs
- **Honest Benchmarking Principle**: valid throughput and latency numbers only come from live execution on production-equivalent hardware, database specs, PgBouncer limits, and network topology—never guessed or extrapolated linearly from local runs.
- **Separating Business 4xx from System 5xx in k6**: when 100,000 VUs race for 5,000 tickets, 95,000 responses of `409 Conflict` / `410 Sold Out` / `429 Too Many Requests` are **correct system behavior**, not failures! Configure k6 thresholds to distinguish expected business rejections from `5xx` errors and timeouts.
- **Actionable Alerting (No Alert Fatigue)**: page on user-facing or integrity-critical symptoms (`5xx > 1%`, `PgBouncer waiting clients > 50` for 1m, `DLQ depth > 0`, or any `available_stock < 0` invariant alert), not noisy vanity metrics.

#### Likely Follow-Up Questions (Interviewer Probes)
1. **Probe: "During your k6 Spike Test, P50 is 25 ms, yet P99 shoots up to 2.5 seconds. Where do you investigate first?"**  
   *Concise answer:* Pull slow traces (> 2s) in OpenTelemetry/Grafana Tempo and inspect the span breakdown: is time spent waiting for a PgBouncer connection, blocked on a `ticket_tiers` row lock in PostgreSQL, paused in Go GC, or stuck on an external network call that leaked into the critical path?
2. **Probe: "Should you run load tests directly against a third-party Payment Gateway sandbox?"**  
   *Concise answer:* No. External sandboxes have strict rate limits and don't reflect production latency. Deploy an internal **mock Payment Gateway server** with configurable latency distributions (e.g., 300 ms–2 s), async webhook callbacks, and injectable error/timeout rates.

#### Red Flags to Avoid
- Watching only average latency while ignoring P95/P99 tail spikes where thousands of users time out.
- Skipping post-load-test database invariant audits (celebrating 50 ms latency while silently overselling 200 tickets!).
- Running 100,000 VUs from a single client machine without accounting for load-generator saturation.

**Handbook Chapter Reference:** [13. Load Testing & Performance Benchmarking](../13-load-testing/README.en.md) · [12. Monitoring & Observability](../12-monitoring-and-observability/README.en.md) · [14. Production System Design Case Study](../14-production-system-design/README.en.md)

---

## Tactical Checklist Before Walking Into the Interview

1. **Lead With Business Invariants**: state in the first five minutes that *zero overselling* and *zero double-charging* are non-negotiable (Strong Consistency in PostgreSQL), while catalog and seat-map displays can be *eventually consistent*.
2. **Talk in Trade-Offs, Not Buzzwords**: every time you introduce Redis, RabbitMQ, PgBouncer, or Read Replicas, state both the *specific bottleneck it solves* and the *new failure mode it introduces* (cache drift, at-least-once duplicates, transaction pooling caveats, replication lag).
3. **Volunteer Failure Modes Proactively**: Senior and Staff candidates stand out by bringing up worker crashes, timeout retries, out-of-order webhooks, and final-second expiration races before the interviewer even asks.

---

**Chapter Navigation:**
- Previous Chapter: [14. Production System Design Case Study](../14-production-system-design/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
