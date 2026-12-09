# 11. Database Optimization in a High-Throughput Ticketing System

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

During the peak launch of **5,000 concert tickets** contested by **100,000 concurrent users**, the edge and coordination layers (Nginx, Rate Limiter, Virtual Waiting Room, and Redis) already absorb the raw surge. However, the moment **15,000 admitted users** simultaneously load seat maps (`seats`), create reservations (`reservations`), execute checkout payments (`orders` and `payments`), open order history pages, and trigger background expiration sweepers plus Outbox Relay workers (`outbox_events`), **PostgreSQL Primary** hits 100% CPU within the first 45 seconds.

Inspecting `pg_stat_activity` and production slow-query logs exposes six compounding performance bottlenecks hitting the database simultaneously:

```text
Observed symptoms on PostgreSQL Primary during peak sale (40 Go API pods + 15 Worker pods):
  1. Seat Map Query      : Seq Scan across 2,000,000 `seats` rows (using LOWER(seat_code) & SELECT *)
  2. Order History API   : Deep pagination `OFFSET 50000 LIMIT 20` + N+1 queries to `payments` & `reservations`
  3. Expiration Sweeper  : Full scan over `reservations` looking for `status = 'ACTIVE' AND expires_at < NOW()`
  4. Connection Explosion: 55 pods x 40 max open conns = 2,200 direct PG connections (limit 300 -> FATAL!)
  5. Table Bloat         : Unpartitioned `orders` (80M historical rows) & `outbox_events` (45M rows)
  6. Mixed Read/Write    : Catalog & order-history reads fighting critical checkout writes for Primary CPU/IOPS
```

Immediate production impact on customers:
- **Checkout Latency Spikes into Timeouts**: `UPDATE ticket_tiers` and `INSERT INTO orders` statements that should finish in `< 5 ms` stall past `4,000 ms` waiting on CPU scheduling, WAL `fsync`, and row lock queues.
- **Connection Exhaustion (`FATAL: sorry, too many clients already`)**: Every PostgreSQL backend connection spawns an OS process consuming ~5–10 MB RAM, causing severe context switching and rejecting legitimate payment transactions.
- **Autovacuum Falling Behind Dead Tuples**: Thousands of rapid updates across `seats`, `reservations`, and `outbox_events` create MVCC *bloat*, growing indexes past RAM (`shared_buffers`) and saturating disk IOPS.

**Solution with End-to-End Database Optimization:**
Systematically optimize PostgreSQL from schema design to connection topology: build **Composite, Partial, and Covering Indexes (`INCLUDE`)** obeying the *leftmost prefix rule*, verify every critical query with **`EXPLAIN (ANALYZE, BUFFERS)`**, eliminate **N+1 queries** and **deep `OFFSET`**, place **PgBouncer (`pool_mode = transaction`)** in front of PostgreSQL, apply **Range Partitioning** on `orders` and `outbox_events`, route read-heavy workloads to **Read Replicas** safely without *replication lag overselling*, and select the right **Transaction Isolation Level** to maximize throughput.

---

## 2. What Is It and What Is It For?

Database Optimization in a high-throughput ticketing backend is the engineering discipline of minimizing **CPU cycles, disk page fetches (*buffer reads*), lock hold duration, and connection overhead** in PostgreSQL—without compromising ACID data integrity.

Nine core database optimization pillars power production ticketing systems:

### A. PostgreSQL Indexing (B-Tree, Partial Index, & Covering Index `INCLUDE`)
- **B-Tree Index**: PostgreSQL's default balanced-tree structure supporting equality (`=`), range scans (`<`, `<=`, `>`, `>=`, `BETWEEN`), ordered retrieval (`ORDER BY`), and prefix matching (`LIKE 'VIP%'`). See foundational B-Tree internals in [Database Indexing](../../../performance-and-data/database-indexing/README.en.md).
- **Partial Index (`WHERE <predicate>`)**: Indexes only the small active subset of rows that hot queries actually target. On a `reservations` table with 10 million historical rows (`COMPLETED`/`EXPIRED`) and only ~5,000 `ACTIVE` rows, a partial index `WHERE status = 'ACTIVE'` shrinks index size by over **99%**, keeping it permanently resident in RAM and avoiding index maintenance once rows become `COMPLETED`.
- **Covering Index (`INCLUDE (col1, col2)`)**: Stores extra non-key payload columns inside B-Tree leaf pages without adding them to the sort key. When every column in `SELECT` and `WHERE` exists inside the index, PostgreSQL can execute an **Index Only Scan** without touching the main *heap table*, eliminating random I/O.

### B. Composite Index & Leftmost Prefix Rule
- A **Composite Index** is a multi-column B-Tree such as `(event_id, status, seat_code)`. Column order determines which queries can use the index.
- **Leftmost Prefix Rule**: An index on `(A, B, C)` accelerates queries filtering on `(A)`, `(A, B)`, or `(A, B, C)`, but is **ineffective** for queries filtering only on `(B)` or `(C)` without `(A)`.
- **Golden Column Ordering Rule (*Equality -> Sort/Range*)**:
  1. Place high-selectivity equality (`=`) predicates first.
  2. Place range predicates (`<`, `>`, `BETWEEN`) or `ORDER BY` columns after equality columns.
- **Mapping to the Canonical Ticketing Schema**:
  - `seats`: `(event_id, status, seat_code)` (with `INCLUDE (tier_id, reserved_until)`) -> accelerates rendering `AVAILABLE` seat maps per event already sorted by `seat_code`.
  - `reservations`: `(status, expires_at) WHERE status = 'ACTIVE'` -> enables sub-millisecond expiration sweeps for active 10-minute reservations.
  - `orders`: `(user_id, created_at DESC, id DESC)` -> accelerates per-user order history with zero in-memory `Sort` and native keyset pagination support.
  - `outbox_events`: `(created_at) WHERE status = 'PENDING'` -> keeps Outbox Relay Worker polling instant even when millions of older rows are `PUBLISHED`.

### C. Query Optimization (Sargability, Anti-Deep `OFFSET`, Anti-`SELECT *`, & Lock Minimization)
- **Avoid Deep `OFFSET`**: `OFFSET 50000 LIMIT 20` forces PostgreSQL to scan and discard 50,000 rows on every page request—degrading linearly as `O(N)`. Replace it with **Keyset (Cursor) Pagination** (`WHERE user_id = $1 AND (created_at, id) < ($2, $3) ORDER BY created_at DESC, id DESC LIMIT 20`), which stays constant at `O(log N)`. See full pagination trade-offs in [Pagination](../../../performance-and-data/pagination/README.en.md).
- **Avoid Functions on Indexed Columns (*Non-Sargable Predicates*)**: Writing `WHERE LOWER(seat_code) = 'a1'` or `WHERE DATE(created_at) = '2026-08-17'` prevents PostgreSQL from using a standard B-Tree index and forces a `Seq Scan`. Rewrite predicates into sargable ranges (`created_at >= '2026-08-17 00:00:00Z' AND created_at < '2026-08-18 00:00:00Z'`) or normalize values at write time (e.g., always store `seat_code` uppercase).
- **Avoid `SELECT *`**: Fetching every column breaks **Index Only Scans**, pulls oversized columns (such as TOASTed JSONB `payload` blobs), and wastes memory and network bandwidth between PostgreSQL and Go pods.
- **Minimize Lock Contention**: Keep transactions short, acquire multi-row locks in deterministic ID order (`ORDER BY id ASC`), and use `FOR UPDATE SKIP LOCKED` for worker queues (`outbox_events`, `reservations` sweeper).

### D. `EXPLAIN (ANALYZE, BUFFERS)` — Reading PostgreSQL Query Plans
Plain `EXPLAIN` only prints planner cost estimates, whereas `EXPLAIN (ANALYZE, BUFFERS)` actually executes the statement (always wrap write queries in `BEGIN; ... ROLLBACK;`) and reveals real runtime behavior:
- **Scan Types**:
  - `Seq Scan`: Sequentially reads every page of the table. Acceptable for tiny tables (< a few hundred rows), catastrophic on multi-million-row tables under high RPS.
  - `Index Scan`: Walks the B-Tree to find tuple locations (*TIDs*), then performs random lookups into the *heap table* to fetch columns and verify MVCC visibility.
  - `Bitmap Index Scan` + `Bitmap Heap Scan`: Collects matching page locations from the index first, then reads heap pages in physical order; useful when thousands of rows match.
  - `Index Only Scan`: Reads directly from index pages without visiting the *heap* (provided the page is marked all-visible in the *Visibility Map*). The gold standard for high-frequency read paths.
- **`Heap Fetches`**: Inside an `Index Only Scan`, `Heap Fetches: 0` confirms 100% index-only execution. High `Heap Fetches` indicates a stale *Visibility Map* caused by lagging `autovacuum` or heavy recent writes.
- **`Buffers: shared hit=X read=Y`**:
  - `shared hit`: 8 KB pages served directly from PostgreSQL RAM (`shared_buffers`) — microseconds.
  - `shared read`: Pages missing from `shared_buffers`, fetched from OS page cache or disk — orders of magnitude slower and consumes disk IOPS.
- **`estimated rows` vs `actual rows`**: Large mismatches (e.g., planner estimates `rows=10` while `actual rows=120000`) signal stale `pg_statistic` metadata or skewed distributions, causing suboptimal join/scan choices. Run `ANALYZE` or tighten `autovacuum_analyze_scale_factor`.

### E. N+1 Query Problem & Batching in Go
- The **N+1 Query Problem** occurs when application code executes **1 query** to fetch `N` parent records (e.g., 20 `orders`) and then loops in Go executing **N additional queries** to load `payments` and `reservations` per order (`1 + 20 + 20 = 41` database roundtrips per HTTP request).
- **Solution**: Use SQL `JOIN` (for compact 1-to-1 relationships) or **Batch Queries with `WHERE order_id = ANY($1)`** (for 1-to-many relationships to avoid *Cartesian row multiplication*), reducing 41 roundtrips to a constant **2–3 queries**.

### F. Connection Pooling in Go (`database/sql`) & PgBouncer
- PostgreSQL uses a **process-per-connection** model: each open backend spawns a dedicated OS process (~5–10 MB RAM plus scheduler overhead). Opening thousands of direct connections across 40 Go pods degrades throughput even before CPU saturates.
- **Application Layer (`database/sql` in Go)**: Explicitly tune `SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`, and `SetConnMaxIdleTime` so every Go pod bounds its connections and cleanly recycles aged sockets.
- **Infrastructure Layer (PgBouncer)**: A lightweight connection multiplexer in front of PostgreSQL. Under **`pool_mode = transaction`**, thousands of mostly idle Go client connections share a compact pool of backend PostgreSQL connections, reassigned after each transaction commits.
- **Critical Implication for Prepared Statements**: Under `pool_mode = transaction`, transaction #1 may run on backend connection A while transaction #2 runs on backend connection B. Session-scoped server prepared statements created on A do not exist on B, triggering `prepared statement "..." does not exist` or `already exists` errors.
  - **Resolution**: On PgBouncer `< 1.21`, disable server-side prepared statements in the Go driver (`QueryExecModeSimpleProtocol` / `PreferSimpleProtocol: true` in `pgx`, or `binary_parameters=yes` in `lib/pq`). On **PgBouncer >= 1.21**, native **protocol-level prepared statement tracking** is supported by configuring `max_prepared_statements > 0` (e.g., `max_prepared_statements = 200`). See deep-dive guides in [PgBouncer](../../../tools-and-technologies/pgbouncer/README.en.md) and [PostgreSQL](../../../tools-and-technologies/postgresql/README.en.md).

### G. Table Partitioning (Range Partitioning on `orders` & `outbox_events`)
- **Declarative Range Partitioning** splits one logical table into smaller physical child partitions by time range (`created_at` monthly/weekly) or domain key (`event_id`).
- **Core Ticketing Benefits**:
  1. **Hot Indexes Fit in RAM**: During this month's flash sale, only the active partition (e.g., `orders_2026_08`) is hot, keeping its B-Tree indexes small enough to reside inside `shared_buffers`.
  2. **Partition Pruning**: Queries containing `WHERE created_at >= ...` automatically skip older partitions at plan/execution time.
  3. **Instant Archival & Cleanup**: Pruning last month's `outbox_events` avoids massive `DELETE` statements (which generate huge WAL spikes and vacuum bloat) by running `ALTER TABLE outbox_events DETACH PARTITION ... CONCURRENTLY` followed by `DROP TABLE` in milliseconds.
- **PostgreSQL Partitioning Rule**: Every `PRIMARY KEY` and `UNIQUE` constraint on a partitioned table **must include the partition key** (e.g., `PRIMARY KEY (id, created_at)` on `orders` and `outbox_events`).

### H. Read Replicas & Preventing *Replication Lag Overselling*
- **Read Replicas** consume PostgreSQL's WAL stream asynchronously (*Streaming Replication*) from **Primary** to serve read-heavy queries (event listings, public seat-map browsing, historical `orders`, admin reporting).
- **The Replication Lag Danger in Ticketing**: Asynchronous replication introduces lag ranging from milliseconds to seconds under heavy Primary writes. **Never read `ticket_tiers.available_stock` or `seats.status` from a Read Replica to authorize checkout or seat reservations.** If a replica lags by 500 ms, thousands of users see already-taken seats as `AVAILABLE`, triggering waves of failed checkouts—or worse, application code relying on stale replica reads for stock decisions causes severe consistency violations and *overselling*.
- **Strict Read/Write Routing Rules**:
  - **Primary (Strong Consistency Read/Write)**: All write transactions (`POST /reservations`, `POST /orders`, `POST /webhooks/payment`), authoritative inventory checks, and immediate *read-after-write* queries right after checkout (e-ticket confirmation screen).
  - **Read Replica (Eventual Read Scaling)**: Public `events` catalog, best-effort seat map previews (final lock/checkout still enforced by Redis + Primary), historical `orders` listings, and analytics dashboards.

### I. Database Bottleneck Identification & Transaction Isolation Level Impact
- **Five Primary PostgreSQL Bottlenecks**:
  1. **CPU Saturation**: Repeated `Seq Scans`, unindexed `Sort` operations, heavy JSONB parsing, or excessive backend processes causing OS context switching.
  2. **Disk IOPS & Buffer Misses**: High `shared read` counts when the working set exceeds `shared_buffers`, undersized `work_mem` spilling sorts to disk (`temp_bytes`), or aggressive checkpoint write spikes.
  3. **WAL `fsync` Latency**: Thousands of concurrent small `COMMIT` calls contending for Write-Ahead Log disk flushes; exacerbated by low-IOPS storage or unnecessarily strict `synchronous_commit = remote_apply`.
  4. **Autovacuum & Table/Index Bloat**: Because PostgreSQL uses MVCC (*Multi-Version Concurrency Control*), every `UPDATE` on `seats`, `ticket_tiers`, or `outbox_events` writes a new tuple version and leaves the old version as a *dead tuple*. If `autovacuum` lags, tables and indexes bloat, degrading scan latency and inflating `Heap Fetches`.
  5. **Lock Wait Contention**: Hundreds of transactions queuing behind a hot row lock (`ticket_tiers`, popular `seats`) or blocked by DDL migrations acquiring `ACCESS EXCLUSIVE` locks.
- **Impact of Transaction Isolation Levels on Throughput**:
  - **`READ COMMITTED` (PostgreSQL Default)**: Each statement sees the latest committed snapshot. Lowest overhead and highest throughput. For ticketing, this isolation level is **completely safe against overselling** when paired with *Atomic Conditional Updates* (`WHERE available_stock >= $1`), `SELECT ... FOR UPDATE`, and `UNIQUE` constraints (covered in Chapter 03).
  - **`REPEATABLE READ`**: Freezes the MVCC snapshot at transaction start. When two concurrent transactions update the same `ticket_tiers` or `seats` row, the second transaction **aborts immediately** with `ERROR: could not serialize access due to concurrent update (SQLSTATE 40001)` and must retry from scratch. Under flash-sale hot-row contention, abort rates spike and waste CPU. Ideal for consistent financial reconciliation snapshots, **not** hot-path checkout.
  - **`SERIALIZABLE` (SSI — Serializable Snapshot Isolation)**: Tracks *predicate locks (`SIRead`)* across transactions to prevent *write skew*. Adds memory overhead and produces very high `40001` serialization failure rates under thousands of concurrent writes targeting adjacent ticket rows.

---

## 3. Why Is It Needed at High Throughput?

In a system where **100,000 concurrent users compete for 5,000 tickets**, Redis and RabbitMQ can only protect PostgreSQL if PostgreSQL itself processes every authoritative transaction cleanly and rapidly:

1. **Keep Critical Checkout Transactions Sub-10 ms**: A single unindexed 800 ms `Seq Scan` running at 200 RPS is enough to saturate every PostgreSQL CPU core and stall otherwise lightweight payment transactions.
2. **Prevent Connection Exhaustion During Pod Auto-Scaling**: When Kubernetes scales Go API pods from 10 to 60 during a flash sale, running without **PgBouncer (`pool_mode = transaction`)** crashes PostgreSQL under thousands of idle sockets before tickets even sell out.
3. **Keep the Working Set Resident in RAM**: Combining **Partial Indexes**, **Covering Indexes**, and **Range Partitioning** keeps hot index pages inside `shared_buffers` (`Buffers: shared hit` > 99%), avoiding random disk I/O latency cliffs.
4. **Scale Reads Without Compromising Inventory Accuracy**: Offloading browsing and historical order queries to **Read Replicas** dedicates 100% of Primary CPU and WAL IOPS to reservations, payments, and transactional outbox writes.

---

## 4. How It Works

### A. Connection Pooling, Primary/Replica Routing, & Partitioning Architecture

```text
+------------------------------------------------------------------------------+
|                      40 Go API Pods + 15 Background Worker Pods              |
|  Go database/sql pool per pod:                                               |
|    - Primary handle : SetMaxOpenConns(15), SetMaxIdleConns(5)                |
|    - Replica handle : SetMaxOpenConns(25), SetMaxIdleConns(10)               |
+------------------------+------------------------------------+----------------+
                         |                                    |
        [CRITICAL WRITES & STRONG READS]      [READ-HEAVY / EVENTUAL OK]
        - Reserve seats / deduct stock        - Event catalog & tier list
        - Create order & payment              - Public seat map preview
        - Webhook & Outbox Relay              - Historical order listing
        - Post-checkout receipt read          - Admin analytics queries
                         |                                    |
                         v                                    v
        +--------------------------------+    +--------------------------------+
        |     PgBouncer (Write Pool)     |    |     PgBouncer (Read Pool)      |
        |   pool_mode = transaction      |    |   pool_mode = transaction      |
        |   max_client_conn = 2000       |    |   max_client_conn = 3000       |
        |   default_pool_size = 60       |    |   default_pool_size = 80       |
        +----------------+---------------+    +----------------+---------------+
                         | (<= 60 real PG backends)            | (<= 80 real PG backends)
                         v                                     v
        +--------------------------------+    +--------------------------------+
        |       PostgreSQL PRIMARY       |    |    PostgreSQL READ REPLICA(S)  |
        |  - ticket_tiers (Hot Rows)     |--->|  Streaming WAL Replication     |
        |  - seats (Composite Covering)  |WAL |  (lag: ~10ms - 500ms)          |
        |  - reservations (Partial Idx)  |    |  [NO STOCK AUTH / CHECKOUT!]   |
        |  - orders [Partitioned/Month]  |    |                                |
        |  - outbox_events [Partitioned] |    |                                |
        +--------------------------------+    +--------------------------------+
```

### B. `Leftmost Prefix` & `Index Only Scan` Mechanics on `seats`

```text
Index: idx_seats_event_status_code_cov
       ON seats (event_id, status, seat_code) INCLUDE (tier_id, reserved_until)

Ordered B-Tree Keys:     [ event_id | status    | seat_code ]  --> Leaf Payload (INCLUDE)
                         [ ev-001   | AVAILABLE | A01       ]  --> (tier_id=vip, reserved_until=NULL)
                         [ ev-001   | AVAILABLE | A02       ]  --> (tier_id=vip, reserved_until=NULL)
                         [ ev-001   | AVAILABLE | A03       ]  --> (tier_id=vip, reserved_until=NULL)
                         [ ev-001   | RESERVED  | A04       ]  --> (tier_id=vip, reserved_until=10:12)

Query Evaluation:
  1. WHERE event_id = 'ev-001' AND status = 'AVAILABLE' ORDER BY seat_code
     -> MATCH (Leftmost prefix + sort order + all columns covered) => INDEX ONLY SCAN!

  2. WHERE event_id = 'ev-001' AND seat_code = 'A02'
     -> PARTIAL (only `event_id` sought; `status` skipped) -> served by UNIQUE (event_id, seat_code) instead!

  3. WHERE status = 'AVAILABLE' AND seat_code = 'A02'   (missing `event_id`)
     -> MISSES leftmost prefix `event_id` => Falls back to SEQ SCAN!
```

### C. N+1 Queries vs `ANY($1)` Batching

```text
[BAD: N+1 Queries for 20 Orders]
Go API ---> PG: SELECT ... FROM orders WHERE user_id = $1 LIMIT 20       (Query #1)
Go API ---> PG: SELECT ... FROM payments WHERE order_id = ord_1          (Query #2)
Go API ---> PG: SELECT ... FROM payments WHERE order_id = ord_2          (Query #3)
  ... (repeated 20 times!) ...
Go API ---> PG: SELECT ... FROM payments WHERE order_id = ord_20         (Query #21)
Total: 21 network roundtrips x 1.5 ms = 31.5 ms just for one child table!

[OPTIMIZED: Batch Query with ANY($1)]
Go API ---> PG: SELECT ... FROM orders WHERE user_id = $1 ... LIMIT 20   (Query #1 -> collects 20 orderIDs)
Go API ---> PG: SELECT ... FROM payments WHERE order_id = ANY($1)        (Query #2 -> Index Scan on all 20 IDs)
Go API: Stitch results in Go memory using map[string][]PaymentSummary    (O(N), microseconds)
Total: 2 constant network roundtrips regardless of page size (20, 50, or 100 orders)!
```

---

## 5. Core Logic Snippets (Implementation in Go, PostgreSQL, & PgBouncer)

### 1. Optimized Canonical Schema: Composite, Partial, Covering Indexes, & Range Partitioning

```sql
-- ============================================================================
-- 1. INDEXING ON `seats` (Seat Map Rendering & Numbered Seat Lookup)
-- ============================================================================
-- Canonical constraint for single-seat lookup (e.g. A1) and uniqueness:
-- UNIQUE (event_id, seat_code) automatically creates a B-Tree on (event_id, seat_code).

-- Composite Covering Index for rendering AVAILABLE seat maps:
-- Key columns obey leftmost prefix: event_id (=), status (=), seat_code (ORDER BY).
-- INCLUDE carries extra projection columns so queries run as an Index Only Scan.
CREATE INDEX CONCURRENTLY idx_seats_event_status_code_cov
    ON seats (event_id, status, seat_code)
    INCLUDE (tier_id, reserved_until);

-- ============================================================================
-- 2. PARTIAL INDEX ON `reservations` (10-Minute Expiration Sweeper)
-- ============================================================================
-- Indexes only ACTIVE rows (~thousands), ignoring millions of COMPLETED/EXPIRED rows.
CREATE INDEX CONCURRENTLY idx_reservations_active_expires
    ON reservations (status, expires_at)
    WHERE status = 'ACTIVE';

-- ============================================================================
-- 3. RANGE PARTITIONING + COMPOSITE INDEX ON `orders`
-- ============================================================================
-- PostgreSQL rule: every PRIMARY KEY and UNIQUE constraint on a partitioned table
-- MUST include the partition key (`created_at`).
CREATE TABLE orders (
    id              UUID        NOT NULL,
    reservation_id  UUID        NOT NULL,
    user_id         UUID        NOT NULL,
    total_cents     BIGINT      NOT NULL,
    status          TEXT        NOT NULL,
    idempotency_key TEXT        NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, created_at),
    UNIQUE (reservation_id, created_at),
    UNIQUE (user_id, idempotency_key, created_at)
) PARTITION BY RANGE (created_at);

-- Monthly partitions (the active month stays compact so its indexes fit in RAM)
CREATE TABLE orders_2026_08 PARTITION OF orders
    FOR VALUES FROM ('2026-08-01 00:00:00+00') TO ('2026-09-01 00:00:00+00');

CREATE TABLE orders_2026_09 PARTITION OF orders
    FOR VALUES FROM ('2026-09-01 00:00:00+00') TO ('2026-10-01 00:00:00+00');

-- Composite covering index propagated to each partition for Keyset Pagination order history
CREATE INDEX idx_orders_user_created_id_desc
    ON orders (user_id, created_at DESC, id DESC)
    INCLUDE (total_cents, status, reservation_id);

-- ============================================================================
-- 4. RANGE PARTITIONING + PARTIAL INDEX ON `outbox_events`
-- ============================================================================
CREATE TABLE outbox_events (
    id              UUID        NOT NULL,
    aggregate_type  TEXT        NOT NULL,
    aggregate_id    UUID        NOT NULL,
    event_type      TEXT        NOT NULL,
    payload         JSONB       NOT NULL,
    status          TEXT        NOT NULL DEFAULT 'PENDING',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at    TIMESTAMPTZ,
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

CREATE TABLE outbox_events_2026_w33 PARTITION OF outbox_events
    FOR VALUES FROM ('2026-08-10 00:00:00+00') TO ('2026-08-17 00:00:00+00');

-- Tiny partial index for the Outbox Relay Worker (only PENDING rows)
CREATE INDEX idx_outbox_pending_created
    ON outbox_events (created_at ASC)
    WHERE status = 'PENDING';

-- Instant archival without massive DELETE or vacuum bloat:
-- ALTER TABLE outbox_events DETACH PARTITION outbox_events_2026_w31 CONCURRENTLY;
-- DROP TABLE outbox_events_2026_w31;

-- ============================================================================
-- 5. FOREIGN KEY COVERING INDEX ON `payments` FOR ANTI-N+1 BATCH QUERIES
-- ============================================================================
CREATE INDEX CONCURRENTLY idx_payments_order_id_cov
    ON payments (order_id)
    INCLUDE (provider_ref, amount_cents, status, updated_at);
```

**Schema & Indexing Walkthrough:**
1. **`CREATE INDEX CONCURRENTLY`** builds indexes on live production tables without holding a `SHARE` table lock that would block concurrent `INSERT`/`UPDATE`/`DELETE` checkout traffic.
2. **`idx_seats_event_status_code_cov`** aligns keys to the leftmost prefix `(event_id, status, seat_code)` and includes `(tier_id, reserved_until)` so seat-map reads resolve purely from the index.
3. **`idx_reservations_active_expires`** filters `WHERE status = 'ACTIVE'` so the sweeper index stays microscopic and immune to historical table growth.
4. **Range-partitioned `orders` and `outbox_events`** keep active monthly/weekly indexes resident inside `shared_buffers`, while allowing expired partitions to be removed in milliseconds via `DETACH PARTITION CONCURRENTLY` + `DROP TABLE` without triggering an *autovacuum storm*.

---

### 2. Concrete Comparison: Bad Query vs Optimized Query (`EXPLAIN (ANALYZE, BUFFERS)`)

> **Methodology Note**: The `cost`, `actual time`, `rows`, and `Buffers` values below are **illustrative `EXPLAIN (ANALYZE, BUFFERS)` query plan readings** demonstrating how to interpret PostgreSQL execution plans on multi-million-row ticketing datasets—not claimed benchmark measurements from a specific machine.

#### Case 1: Seat Map Query (`seats`) — Function on Column & `SELECT *` vs Covering Index

**Bad Query (Non-Sargable Predicate + `SELECT *`):**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM seats
WHERE event_id = '550e8400-e29b-41d4-a716-446655440000'
  AND UPPER(status) = 'AVAILABLE'
ORDER BY seat_code ASC
LIMIT 100;
```

```text
-- ILLUSTRATIVE EXPLAIN (ANALYZE, BUFFERS) OUTPUT — BAD QUERY:
Limit  (cost=48210.40..48222.07 rows=100 width=118) (actual time=312.441..312.489 rows=100 loops=1)
  Buffers: shared hit=1842 read=26410
  ->  Sort  (cost=48210.40..48248.90 rows=15400 width=118) (actual time=312.438..312.462 rows=100 loops=1)
        Sort Key: seat_code
        Sort Method: top-N heapsort  Memory: 42kB
        Buffers: shared hit=1842 read=26410
        ->  Seq Scan on seats  (cost=0.00..47621.80 rows=15400 width=118) (actual time=0.812..304.115 rows=4820 loops=1)
              Filter: ((event_id = '550e8400-...'::uuid) AND (upper(status) = 'AVAILABLE'::text))
              Rows Removed by Filter: 1995180
              Buffers: shared hit=1842 read=26410
Planning Time: 0.312 ms
Execution Time: 312.540 ms
```

**Diagnosing the Bad Plan:**
- `Seq Scan on seats` reads all 2 million rows and discards `1,995,180` rows because wrapping `status` in `UPPER(status)` disables standard B-Tree index matching.
- `Buffers: shared read=26410` pulls ~206 MB from disk (`26,410 * 8 KB`), exhausting disk IOPS.
- An extra `Sort` node is required because rows are not scanned in `seat_code` order.
- `estimated rows=15400` diverges sharply from `actual rows=4820` because the planner lacks accurate statistics for the `upper(status)` expression.

**Optimized Query (Sargable Predicate + Narrow Projection + Composite Covering Index):**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT seat_code, tier_id, reserved_until
FROM seats
WHERE event_id = '550e8400-e29b-41d4-a716-446655440000'
  AND status = 'AVAILABLE'
ORDER BY seat_code ASC
LIMIT 100;
```

```text
-- ILLUSTRATIVE EXPLAIN (ANALYZE, BUFFERS) OUTPUT — OPTIMIZED QUERY:
Limit  (cost=0.43..6.85 rows=100 width=34) (actual time=0.048..0.112 rows=100 loops=1)
  Buffers: shared hit=5
  ->  Index Only Scan using idx_seats_event_status_code_cov on seats
        (cost=0.43..310.12 rows=4830 width=34) (actual time=0.046..0.098 rows=100 loops=1)
        Index Cond: ((event_id = '550e8400-...'::uuid) AND (status = 'AVAILABLE'::text))
        Heap Fetches: 0
        Buffers: shared hit=5
Planning Time: 0.145 ms
Execution Time: 0.141 ms
```

**Diagnosing the Optimized Plan:**
- **`Index Only Scan`**: Every requested column (`seat_code`, `tier_id`, `reserved_until`) is satisfied directly from the index; no `Sort` node is needed because index leaves are already ordered by `seat_code ASC`.
- **`Heap Fetches: 0`**: A clean Visibility Map ensures zero heap table lookups.
- **`Buffers: shared hit=5`** (just 40 KB from RAM, **zero disk reads**), and `estimated rows=4830` closely matches reality.

---

#### Case 2: Order History (`orders`) — Deep `OFFSET` vs Keyset Pagination + Partition Pruning

**Bad Query (Deep `OFFSET` Without Partition Bound):**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, reservation_id, total_cents, status, created_at
FROM orders
WHERE user_id = 'a1b2c3d4-0000-0000-0000-000000000001'
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 20000;
```

```text
-- ILLUSTRATIVE EXPLAIN (ANALYZE, BUFFERS) OUTPUT — DEEP OFFSET:
Limit  (cost=18420.11..18438.55 rows=20 width=64) (actual time=148.920..149.015 rows=20 loops=1)
  Buffers: shared hit=12040 read=3412
  ->  Merge Append  (cost=1.28..45120.40 rows=48900 width=64) (actual time=0.214..146.810 rows=20020 loops=1)
        Sort Key: orders.created_at DESC, orders.id DESC
        ->  Index Scan using orders_2026_08_user_created_idx on orders_2026_08 ...
        ->  Index Scan using orders_2026_07_user_created_idx on orders_2026_07 ...
        ->  Index Scan using orders_2026_06_user_created_idx on orders_2026_06 ...
Planning Time: 1.120 ms
Execution Time: 149.110 ms
```

**Optimized Query (Keyset / Cursor Pagination + Partition Pruning):**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, reservation_id, total_cents, status, created_at
FROM orders
WHERE user_id = 'a1b2c3d4-0000-0000-0000-000000000001'
  AND created_at >= '2026-08-01 00:00:00+00'
  AND (created_at, id) < ('2026-08-15 10:22:11+00', '9f8e7d6c-0000-0000-0000-000000000099')
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

```text
-- ILLUSTRATIVE EXPLAIN (ANALYZE, BUFFERS) OUTPUT — KEYSET PAGINATION + PARTITION PRUNING:
Limit  (cost=0.43..4.12 rows=20 width=64) (actual time=0.052..0.094 rows=20 loops=1)
  Buffers: shared hit=4
  ->  Index Only Scan using orders_2026_08_user_created_id_desc_idx on orders_2026_08 orders
        (cost=0.43..18.40 rows=100 width=64) (actual time=0.050..0.088 rows=20 loops=1)
        Index Cond: ((user_id = 'a1b2c3d4-...'::uuid)
                     AND (created_at >= '2026-08-01 00:00:00+00'::timestamptz)
                     AND (ROW(created_at, id) < ROW('2026-08-15 10:22:11+00'::timestamptz, '9f8e7d6c-...'::uuid)))
        Heap Fetches: 0
        Buffers: shared hit=4
Planning Time: 0.210 ms
Execution Time: 0.128 ms
```

**Why Performance Jumps Dramatically:**
1. **Partition Pruning**: Adding `created_at >= '2026-08-01...'` lets the planner touch only `orders_2026_08` instead of scanning and merging across all historical partitions via `Merge Append`.
2. **Constant `O(log N)` Seek**: Instead of scanning and discarding 20,000 rows (`actual rows=20020`), tuple comparison `(created_at, id) < ($cursorTime, $cursorID)` seeks directly to the cursor position in the B-Tree and reads exactly 20 rows (`Buffers: shared hit=4`).

---

### 3. Production PgBouncer Configuration (`pgbouncer.ini`)

```ini
[databases]
; Primary pool for writes & strong-consistency reads
ticketing_primary = host=pg-primary.internal port=5432 dbname=ticketing
; Read Replica pool for read-heavy endpoints (catalog, seat map preview, history)
ticketing_replica = host=pg-replica-lb.internal port=5432 dbname=ticketing

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt

; Transaction pooling: 1 real PG backend is reused across clients on every transaction boundary
pool_mode = transaction

; Maximum inbound client connections across all Go API and Worker pods
max_client_conn = 2500

; Real backend connections opened per database target (Primary / Replica)
; Practical starting point: ~(2x to 4x PostgreSQL vCPU count) for NVMe OLTP workloads
default_pool_size = 60
min_pool_size = 15
reserve_pool_size = 15
reserve_pool_timeout = 3

; Critical setting for pool_mode = transaction!
; PgBouncer >= 1.21 safely supports protocol-level prepared statements when > 0.
; On PgBouncer < 1.21, set 0 and disable server-side prepared statements in your Go driver.
max_prepared_statements = 200

; Idle connection hygiene & fail-fast queue timeout
server_idle_timeout = 300
server_lifetime = 3600
query_wait_timeout = 10
```

**PgBouncer Configuration Walkthrough:**
- **`pool_mode = transaction`** prevents 55 Go pods from holding onto real PostgreSQL backend processes while goroutines are idle, waiting on HTTP clients, or encoding JSON.
- **`default_pool_size = 60`** caps PostgreSQL Primary to at most 60 (+15 reserve) physical backend connections even when 2,500 Go client sockets connect through PgBouncer.
- **`max_prepared_statements = 200`** (PgBouncer 1.21+) enables transparent per-client prepared statement mapping so Go drivers do not fail with `prepared statement does not exist` when server connections rotate between transactions.
- **`query_wait_timeout = 10`** enforces *fail-fast* backpressure if clients queue for more than 10 seconds, preventing unbounded goroutine buildup.

---

### 4. Go: Connection Pool Tuning, Primary/Replica Router, & Anti-N+1 Batch Query

```go
package db

import (
	"context"
	"database/sql"
	"fmt"
	"time"

	"github.com/lib/pq"
)

// PoolConfig holds connection pool tuning parameters for each DB endpoint.
type PoolConfig struct {
	DSN             string
	MaxOpenConns    int
	MaxIdleConns    int
	ConnMaxLifetime time.Duration
	ConnMaxIdleTime time.Duration
}

// DBRouter explicitly separates Primary (writes & strong reads) from Read Replica (read-heavy).
type DBRouter struct {
	primary *sql.DB
	replica *sql.DB
}

func NewDBRouter(primaryCfg, replicaCfg PoolConfig) (*DBRouter, error) {
	primaryDB, err := openPool(primaryCfg)
	if err != nil {
		return nil, fmt.Errorf("init primary pool: %w", err)
	}

	replicaDB, err := openPool(replicaCfg)
	if err != nil {
		_ = primaryDB.Close()
		return nil, fmt.Errorf("init replica pool: %w", err)
	}

	return &DBRouter{
		primary: primaryDB,
		replica: replicaDB,
	}, nil
}

func openPool(cfg PoolConfig) (*sql.DB, error) {
	// DSN points to PgBouncer (on PgBouncer < 1.21, pass binary_parameters=yes for lib/pq
	// or PreferSimpleProtocol=true for pgx to remain compatible with transaction pooling).
	db, err := sql.Open("postgres", cfg.DSN)
	if err != nil {
		return nil, err
	}

	// 1. Cap open connections per pod so (pod_count x MaxOpenConns) <= PgBouncer max_client_conn
	db.SetMaxOpenConns(cfg.MaxOpenConns)
	// 2. Keep warm idle connections ready so bursts avoid repeated TCP/TLS handshakes
	db.SetMaxIdleConns(cfg.MaxIdleConns)
	// 3. Periodically recycle connections to rebalance across replica LBs / failovers
	db.SetConnMaxLifetime(cfg.ConnMaxLifetime)
	// 4. Release surplus idle sockets once flash-sale traffic subsides
	db.SetConnMaxIdleTime(cfg.ConnMaxIdleTime)

	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	if err := db.PingContext(ctx); err != nil {
		_ = db.Close()
		return nil, err
	}

	return db, nil
}

// Primary MUST be used for all writes, authoritative stock checks, reservations, and post-checkout reads.
func (r *DBRouter) Primary() *sql.DB { return r.primary }

// Replica serves event catalogs, public seat map previews, and historical order pages.
func (r *DBRouter) Replica() *sql.DB { return r.replica }

func (r *DBRouter) Close() error {
	errP := r.primary.Close()
	errR := r.replica.Close()
	if errP != nil {
		return errP
	}
	return errR
}

// ============================================================================
// ANTI-N+1 BATCH QUERY + KEYSET PAGINATION (Serving Order History from Replica)
// ============================================================================

type PaymentSummary struct {
	OrderID     string
	ProviderRef string
	AmountCents int64
	Status      string
}

type OrderHistoryItem struct {
	ID            string
	ReservationID string
	TotalCents    int64
	Status        string
	CreatedAt     time.Time
	Payments      []PaymentSummary
}

type OrderRepository struct {
	router *DBRouter
}

func NewOrderRepository(router *DBRouter) *OrderRepository {
	return &OrderRepository{router: router}
}

// ListUserOrdersByCursor fetches paginated order history using Keyset Pagination (no OFFSET)
// and hydrates all payments in 1 batch query (ANY($1)) — exactly 2 Replica queries total!
func (repo *OrderRepository) ListUserOrdersByCursor(
	ctx context.Context,
	userID string,
	partitionFrom time.Time,
	cursorTime *time.Time,
	cursorID string,
	limit int,
) ([]OrderHistoryItem, error) {
	if limit <= 0 || limit > 100 {
		limit = 20
	}

	// Always enforce tight query-level timeouts at the application layer
	qCtx, cancel := context.WithTimeout(ctx, 2*time.Second)
	defer cancel()

	// QUERY 1: Fetch one page of orders from Read Replica (Partition Pruning + Index Only Scan)
	var (
		rows *sql.Rows
		err  error
	)
	if cursorTime == nil {
		rows, err = repo.router.Replica().QueryContext(qCtx, `
			SELECT id, reservation_id, total_cents, status, created_at
			FROM orders
			WHERE user_id = $1
			  AND created_at >= $2
			ORDER BY created_at DESC, id DESC
			LIMIT $3
		`, userID, partitionFrom, limit)
	} else {
		rows, err = repo.router.Replica().QueryContext(qCtx, `
			SELECT id, reservation_id, total_cents, status, created_at
			FROM orders
			WHERE user_id = $1
			  AND created_at >= $2
			  AND (created_at, id) < ($3, $4)
			ORDER BY created_at DESC, id DESC
			LIMIT $5
		`, userID, partitionFrom, *cursorTime, cursorID, limit)
	}
	if err != nil {
		return nil, fmt.Errorf("query orders page: %w", err)
	}
	defer rows.Close()

	orders := make([]OrderHistoryItem, 0, limit)
	orderIDs := make([]string, 0, limit)

	for rows.Next() {
		var item OrderHistoryItem
		if err := rows.Scan(
			&item.ID,
			&item.ReservationID,
			&item.TotalCents,
			&item.Status,
			&item.CreatedAt,
		); err != nil {
			return nil, fmt.Errorf("scan order: %w", err)
		}
		orders = append(orders, item)
		orderIDs = append(orderIDs, item.ID)
	}
	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("iterate orders: %w", err)
	}
	if len(orders) == 0 {
		return orders, nil
	}

	// QUERY 2 (ANTI N+1): Fetch all payments for every orderID in a single roundtrip!
	payRows, err := repo.router.Replica().QueryContext(qCtx, `
		SELECT order_id, provider_ref, amount_cents, status
		FROM payments
		WHERE order_id = ANY($1)
	`, pq.Array(orderIDs))
	if err != nil {
		return nil, fmt.Errorf("batch query payments: %w", err)
	}
	defer payRows.Close()

	paymentsByOrder := make(map[string][]PaymentSummary, len(orderIDs))
	for payRows.Next() {
		var p PaymentSummary
		if err := payRows.Scan(&p.OrderID, &p.ProviderRef, &p.AmountCents, &p.Status); err != nil {
			return nil, fmt.Errorf("scan payment: %w", err)
		}
		paymentsByOrder[p.OrderID] = append(paymentsByOrder[p.OrderID], p)
	}
	if err := payRows.Err(); err != nil {
		return nil, fmt.Errorf("iterate payments: %w", err)
	}

	// Stitch payments onto their parent orders in Go memory (O(N))
	for i := range orders {
		orders[i].Payments = paymentsByOrder[orders[i].ID]
	}

	return orders, nil
}

// GetOrderAfterCheckout MUST query Primary to guarantee read-your-own-writes consistency
// immediately after payment completes without replication lag glitches.
func (repo *OrderRepository) GetOrderAfterCheckout(ctx context.Context, orderID string, createdAt time.Time) (OrderHistoryItem, error) {
	qCtx, cancel := context.WithTimeout(ctx, 1500*time.Millisecond)
	defer cancel()

	var item OrderHistoryItem
	err := repo.router.Primary().QueryRowContext(qCtx, `
		SELECT id, reservation_id, total_cents, status, created_at
		FROM orders
		WHERE id = $1 AND created_at = $2
	`, orderID, createdAt).Scan(
		&item.ID,
		&item.ReservationID,
		&item.TotalCents,
		&item.Status,
		&item.CreatedAt,
	)
	if err != nil {
		return OrderHistoryItem{}, fmt.Errorf("get order on primary: %w", err)
	}
	return item, nil
}
```

**Step-by-Step Code Walkthrough:**
1. **`openPool` & `database/sql` Pool Tuning**: Explicitly configures all four critical knobs (`SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`, `SetConnMaxIdleTime`). For 40 Go API pods connecting to PgBouncer (`max_client_conn = 2500`), setting `MaxOpenConns: 15` (Primary) and `MaxOpenConns: 25` (Replica) bounds total client sockets while PgBouncer multiplexes them onto ~60 physical PostgreSQL backends.
2. **`DBRouter` (Primary vs Replica)**: Forces every repository method to choose explicitly between `router.Primary()` and `router.Replica()`, eliminating accidental replica reads inside checkout or inventory authorization paths.
3. **Keyset Pagination (`ListUserOrdersByCursor`)**: Supplies `partitionFrom` (enabling *partition pruning*) alongside tuple comparison `(created_at, id) < ($3, $4)` so page 100 runs just as fast as page 1 with zero `OFFSET`.
4. **Anti-N+1 Batching (`WHERE order_id = ANY($1)`)**: Collects `orderIDs` from Query 1, executes exactly **1 batch query** via `pq.Array(orderIDs)` (or a plain `[]string` slice with `pgx`) backed by `idx_payments_order_id_cov`, and joins payments back in Go memory via `map[string][]PaymentSummary`.
5. **Read-Your-Own-Writes (`GetOrderAfterCheckout`)**: Immediately after payment confirmation, reads hit `router.Primary()` with the `created_at` partition key so the customer's receipt page never displays a stale `PENDING` status caused by *replication lag*.

---

## 6. Pros and Cons (Trade-offs)

### PostgreSQL Optimization Strategy Comparison Matrix

| Optimization Technique | Problem Solved | Primary Trade-off / Cost |
| :--- | :--- | :--- |
| **Composite & Covering Index (`INCLUDE`)** | Turns `Seq Scans` and random heap reads into `Index Only Scans` | Increases `INSERT`/`UPDATE` write amplification, disk footprint, and can block HOT (*Heap-Only Tuple*) updates if frequently mutated columns are indexed |
| **Partial Index (`WHERE ...`)** | Keeps active-row indexes (`ACTIVE`, `PENDING`) tiny in RAM | Only chosen by the planner when the query's `WHERE` predicate matches the partial index condition |
| **Keyset Pagination** | Eliminates linear `O(N)` degradation of deep `OFFSET` | Does not support arbitrary page jumps ("Go to page 47"); UI must use Next/Previous or infinite scrolling |
| **PgBouncer (`transaction` mode)** | Prevents connection exhaustion across auto-scaling Go pods | Incompatible with session-level features (`LISTEN/NOTIFY`, non-`LOCAL` `SET`, temp tables, session advisory locks) and requires careful prepared statement handling |
| **Range Partitioning** | Keeps hot indexes in RAM and enables instant `DROP PARTITION` archival | Every `PRIMARY KEY` / `UNIQUE` constraint must include the partition key; queries omitting the partition key scan all partitions |
| **Read Replica** | Offloads read-heavy traffic from Primary so checkout stays fast | Introduces asynchronous *replication lag*; unsafe for checkout validation or immediate *read-after-write* flows |
| **`READ COMMITTED` vs `REPEATABLE READ`/`SERIALIZABLE`** | Balances raw OLTP throughput against strict snapshot isolation | Stricter isolation raises `40001` serialization aborts and *retry storms* under hot-row contention |

### Pros
- **Deterministic Latency Under Spikes**: Combining tailored indexes, `ANY($1)` batching, and PgBouncer keeps query execution in the sub-millisecond to low-millisecond range even under 10x–50x traffic surges.
- **High Infrastructure Cost Efficiency**: Eliminating 3 hot `Seq Scans` and adding partial indexes routinely saves 70–85% of database CPU compared to blindly scaling instance sizes vertically.
- **Healthy Long-Term Operations**: Range partitioning prevents maintenance slowdowns caused by deleting millions of historical rows and keeps `autovacuum` lightweight.

### Cons
- **Over-Indexing Hurts Write Throughput**: Adding 12 indexes to `seats` or `orders` forces every flash-sale `INSERT`/`UPDATE` to maintain 12 B-Trees and emit substantially more WAL volume.
- **Application Routing & Schema Discipline**: Splitting Primary/Replica and partitioning tables requires developers to pass partition keys (`created_at`) consistently and enforce strict Primary-only routing for checkout paths.

---

## 7. When to Use vs When Not to Use

### When to Use
- **Composite, Partial, & Covering Indexes**: Essential from day one for every hot-path query running thousands of times per minute (`seats`, `reservations`, `orders`, `outbox_events`), always validated with `EXPLAIN (ANALYZE, BUFFERS)`.
- **PgBouncer (`pool_mode = transaction`)**: Essential whenever stateless backend pods scale horizontally (e.g., > 10 Go pods) or run on auto-scaling/serverless runtimes.
- **Range Partitioning**: Adopt once append-heavy tables (`orders`, `outbox_events`, audit logs) grow past tens of millions of rows or tens of gigabytes and require scheduled archival/retention pruning.
- **Read Replicas**: Adopt when read traffic exceeds 60–70% of Primary CPU or when reporting and order-history queries begin impacting p99 checkout latency.

### When Not to Use
- **Do not blindly index every column**: Every extra index taxes write throughput and WAL generation. Regularly audit unused indexes via `pg_stat_user_indexes` (`idx_scan = 0`).
- **Do not partition small tables (< 10M rows / < 5 GB)**: Tables like `events` or `ticket_tiers` hold relatively few rows—partitioning them adds planning overhead with negligible RAM savings.
- **Do not query Read Replicas for stock validation, seat locking, or idempotency checks**: Even 50 ms of *replication lag* is enough to approve conflicting reservations or break *read-your-own-writes* receipts.
- **Do not enable `SERIALIZABLE` globally across all ticketing transactions**: Under flash-sale contention, `READ COMMITTED` paired with *Atomic Conditional Updates* and `UNIQUE` constraints delivers far higher stability and throughput.

---

## 8. Key Metrics & Observability (Monitoring Dashboard)

Track these indicators across PostgreSQL (`pg_stat_statements`, `pg_stat_database`, `pg_stat_user_tables`, `pg_stat_replication`), PgBouncer (`SHOW POOLS`), and Go (`sql.DBStats`):

- **Buffer Cache Hit Ratio (`blks_hit / (blks_hit + blks_read)`)**: Target **> 99%** on OLTP ticketing workloads. Dropping below 95% signals working-set overflow past `shared_buffers` or a newly introduced `Seq Scan`.
- **Top Queries by Total Execution Time & Disk Reads (`pg_stat_statements`)**: Rank by `total_exec_time` and `shared_blks_read` (not just `mean_exec_time`)—a 15 ms query called 5,000 times/sec is far more destructive than a 2-second report run once per hour.
- **PgBouncer `cl_waiting` & `maxwait` (Gauge)**: Number of Go clients queued waiting for a PostgreSQL backend slot. Sustained `cl_waiting > 0` or `maxwait > 100 ms` indicates slow Primary transactions or an undersized pool relative to CPU headroom.
- **Go `db_pool_wait_count` & `db_pool_wait_duration_seconds` (`sql.DBStats`)**: Reveals how often Go goroutines stall waiting for a local `database/sql` slot before even reaching PgBouncer.
- **Replication Lag (`pg_stat_replication`: `replay_lag` in seconds / bytes)**: Alert if `replay_lag > 2 seconds`, as user-facing catalog and history reads on Replicas begin appearing noticeably stale.
- **Dead Tuples & Autovacuum Lag (`pg_stat_user_tables`: `n_dead_tup`, `last_autovacuum`)**: Rising `n_dead_tup` on `seats`, `reservations`, or `outbox_events` is an early warning of table/index bloat and increasing `Heap Fetches`.
- **Active Lock Waits (`pg_stat_activity` `wait_event_type = 'Lock'` & `LWLock`)**: Distinguishes application row-lock contention (`ticket_tiers` hot rows) from engine-internal contention (`WALWrite`, `BufferMapping`).

---

## 9. Real-World Industry Case Study

### Rescuing a 100%-CPU PostgreSQL Primary During a 50,000-Ticket Festival Launch

- **The Problem**:
  A concert ticketing platform ran 35 Go API pods and 12 Worker pods directly against a single PostgreSQL Primary (`16 vCPU, 64 GB RAM`, `max_connections = 400`). When 100,000 fans entered at launch time:
  1. `/api/v1/events/:id/seats` ran `SELECT * FROM seats WHERE event_id = $1 AND LOWER(status) = 'available'` with no covering index, causing repeated `Seq Scans` and thousands of `shared read` disk fetches.
  2. `/api/v1/orders/me?page=5` used deep `OFFSET` plus a Go `for` loop fetching `payments` per order (**N+1 query**: 21 queries per HTTP request).
  3. Each Go pod opened up to 15 connections (`47 x 15 = 705` connection attempts), immediately hitting PostgreSQL's 400-connection ceiling with `FATAL: sorry, too many clients already`.
  4. `outbox_events` had accumulated 38 million unpartitioned `PUBLISHED` rows, slowing Outbox Relay Worker batches from 3 ms to 1.4 seconds.

- **The Architectural Solution**:
  1. **Evidence-Driven Indexing via `EXPLAIN (ANALYZE, BUFFERS)`**: Added `idx_seats_event_status_code_cov` (`INCLUDE (tier_id, reserved_until)`), partial index `idx_reservations_active_expires` (`WHERE status = 'ACTIVE'`), and partial index `idx_outbox_pending_created` (`WHERE status = 'PENDING'`). Removed `LOWER()` and normalized seat status strings to uppercase.
  2. **Eliminating N+1 & Deep `OFFSET`**: Refactored order history to Keyset Pagination `(created_at, id) < ($cursor)` + batch query `WHERE order_id = ANY($1)` and routed it to **Read Replicas** through `DBRouter`.
  3. **Deployed PgBouncer (`pool_mode = transaction`)**: Isolated a Write Pool (`default_pool_size = 50` to Primary) and a Read Pool (`default_pool_size = 80` across 2 Read Replicas), with `max_prepared_statements = 200` on PgBouncer 1.22.
  4. **Range Partitioning on `orders` & `outbox_events`**: Migrated both tables to monthly/weekly partitions and scheduled `DETACH PARTITION CONCURRENTLY` + `DROP TABLE` for published outbox data older than 14 days.

- **The Engineering Outcome**:
  - PostgreSQL Primary CPU stabilized at **38–48%** during the next major festival drop (previously hitting 100% and failing within 1 minute).
  - Seat-map queries shifted from multi-hundred-millisecond `Seq Scans` to sub-millisecond `Index Only Scans` with `Heap Fetches: 0` and a **99.6%** buffer cache hit ratio.
  - Zero `too many clients` errors across the entire auto-scaling cycle from 10 to 50 Go pods.
  - Zero overselling incidents because all inventory mutations, seat locks, and post-payment confirmations remained pinned exclusively to Primary.

---

## 10. Common Production Pitfalls (Gotchas)

1. **Running `CREATE INDEX` Without `CONCURRENTLY` in Production**:
   Standard `CREATE INDEX` acquires a `SHARE` lock that **blocks every `INSERT`, `UPDATE`, and `DELETE`** until index creation finishes (potentially minutes on multi-million-row tables), effectively halting checkout.  
   *Mitigation*: Always run `CREATE INDEX CONCURRENTLY` outside a migration transaction block, and verify no `INVALID` index was left behind if an error occurred.
2. **`prepared statement "..." already exists` / `does not exist` Under PgBouncer `transaction` Mode**:
   Occurs when a PostgreSQL driver registers server-side prepared statements behind PgBouncer `< 1.21` or when `max_prepared_statements = 0`.  
   *Mitigation*: Upgrade to PgBouncer `>= 1.21` with `max_prepared_statements > 0`, or configure the Go driver to use the simple query protocol (`PreferSimpleProtocol: true` in `pgx`).
3. **Reading Stock or Seat Status from a Read Replica During Checkout**:
   Due to asynchronous *replication lag*, a Read Replica can report seat `A1` as `AVAILABLE` 200 ms after Primary already locked it, triggering waves of failed reservations or confusing customers with stale post-payment receipts.  
   *Mitigation*: Enforce explicit code-level routing (`router.Primary()` vs `router.Replica()`); route all reservations, checkouts, webhooks, and immediate post-payment reads strictly to Primary.
4. **Leaving Default `autovacuum` Settings on High-Churn Tables (`ticket_tiers`, `seats`, `outbox_events`)**:
   PostgreSQL's default `autovacuum_vacuum_scale_factor = 0.2` waits until 20% of a table becomes dead tuples—on a multi-million-row table, hundreds of thousands of dead tuples pile up before cleanup runs, inflating `Heap Fetches` and degrading `Index Only Scans`.  
   *Mitigation*: Lower per-table autovacuum thresholds on hot tables, e.g. `ALTER TABLE outbox_events SET (autovacuum_vacuum_scale_factor = 0.02, autovacuum_analyze_scale_factor = 0.01);`.
5. **Relying on Plain `EXPLAIN` Without `(ANALYZE, BUFFERS)`**:
   Plain `EXPLAIN` only displays planner guesses based on statistics and hides whether a query touches 5 RAM pages or 30,000 disk pages.  
   *Mitigation*: Always profile critical queries with `EXPLAIN (ANALYZE, BUFFERS)` against production-sized staging datasets (wrapping write queries inside `BEGIN; ... ROLLBACK;`).
6. **Leaving Go's `SetMaxOpenConns` Unlimited (`0`) or Oversized**:
   Go's `database/sql` defaults to `SetMaxOpenConns(0)` (**unlimited open connections**). The moment one slow query stalls during a flash sale, every Go pod opens hundreds of concurrent connections, crashing PgBouncer and PostgreSQL simultaneously.  
   *Mitigation*: Always calculate and explicitly set `SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`, and `SetConnMaxIdleTime` based on PgBouncer limits and maximum auto-scaled pod counts.

---

## 11. Key Takeaways

1. **Design Indexes Around Access Patterns & the Leftmost Prefix Rule**: Use Composite Covering Indexes `(event_id, status, seat_code) INCLUDE (...)` for `Index Only Scans` on seat maps, Partial Indexes `WHERE status = 'ACTIVE'` / `WHERE status = 'PENDING'` for sweepers and outbox relays, and `(user_id, created_at DESC, id DESC)` for order history.
2. **Prove Every Hot Query with `EXPLAIN (ANALYZE, BUFFERS)`**: Hunt down `Seq Scans`, non-sargable functions on indexed columns, deep `OFFSET`, large estimated-vs-actual row gaps, high `Heap Fetches`, and heavy `Buffers: shared read` disk I/O.
3. **Eliminate N+1 Queries & Protect Connections with PgBouncer**: Replace in-loop Go queries with `WHERE id = ANY($1)` batching or `JOIN`, cap per-pod `database/sql` pools, and deploy PgBouncer in `pool_mode = transaction` (with proper prepared statement configuration).
4. **Scale Storage and Reads Without Sacrificing Correctness**: Apply Range Partitioning by `created_at` on `orders` and `outbox_events` so hot indexes fit in RAM and archival is instant, offload read-heavy endpoints to **Read Replicas**, and keep all checkout/inventory paths strictly on **Primary** under `READ COMMITTED` with explicit concurrency controls.
5. **Interview Takeaway**: *"Optimizing PostgreSQL for a 100,000-user ticketing launch isn't about throwing bigger hardware at the database—it's aligning five layers together: (1) Composite, Partial, and Covering (`INCLUDE`) indexes verified via `EXPLAIN (ANALYZE, BUFFERS)` down to `Index Only Scan` and RAM `shared hit`, (2) eliminating N+1 (`ANY($1)`) and deep `OFFSET` (Keyset Pagination), (3) PgBouncer `pool_mode = transaction` plus tuned Go pools to stop connection exhaustion, (4) Range Partitioning on `orders`/`outbox_events` so hot working sets fit in memory and prune cleanly without vacuum bloat, and (5) splitting non-critical reads to Read Replicas while pinning every checkout and authoritative stock check to Primary under `READ COMMITTED` to prevent replication-lag overselling."*

---

**Chapter Navigation:**
- Previous Chapter: [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.en.md)
- Next Chapter: [12. Monitoring & Observability](../12-monitoring-and-observability/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
