# 04. Redis & Caching Strategy

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

On a national concert ticketing platform, at 10:00:00 sharp when the sales gate (`sale_opens_at`) opens, **100,000 concurrent users** compete for **5,000 concert tickets** distributed across General Admission tiers in the `ticket_tiers` table and numbered VIP seats (such as `A1`) in the `seats` table.

The traffic profile during the opening seconds is severely skewed and unforgiving:
1. **Read-Heavy Surge (>90% of traffic)**: Hundreds of thousands of users refresh the concert detail page (`GET /events/{id}`) simultaneously. Each request triggers a `JOIN` across `events` and `ticket_tiers` to render the schedule, venue, pricing, and tier catalog.
2. **Write-Contention Burst on Stock & Seats**: Tens of thousands of users simultaneously click *"Buy Ticket"* targeting the same ticket tier (`stock:tier:{tier_id}`) or click the exact same numbered VIP seat (`A1`).

If all of those read and write requests hit PostgreSQL directly:
- PostgreSQL CPU spikes immediately to 100% just executing identical `SELECT` queries returning the **exact same** event metadata for 100,000 users.
- The 95,000 purchase attempts that are guaranteed to fail (since only 5,000 tickets exist) flood PostgreSQL's connection pool, starving and timing out the 5,000 legitimate buyers.
- Concurrent `SELECT ... FOR UPDATE` transactions targeting seat `A1` in `seats` form deep row-lock queues that hold database connections hostage.

**Solution with Redis & Caching Strategy:**
The architecture places **Redis** in front of PostgreSQL in two complementary roles:
1. **Read Cache Layer**: Stores read-heavy event and tier metadata under `event:detail:{event_id}` using the **Cache-Aside** pattern, `singleflight`, and **TTL + jitter**, serving 99% of read traffic directly from RAM in <1ms.
2. **Fast-Path Gatekeeper & Concurrency Coordinator**: Uses an **atomic Lua script** on `stock:tier:{tier_id}` to reject excess demand in memory and a **Distributed Lock** (`lock:seat:{event_id}:{seat_code}`) to throttle numbered seat contention—while **PostgreSQL remains the authoritative source of truth** for final ticket inventory integrity.

---

## 2. What Is It and What Is It For?

**Redis (Remote Dictionary Server)** is a sub-millisecond in-memory data structure store used in high-throughput ticketing systems as a **high-speed read cache**, **atomic counter**, **distributed lock manager**, and **rate limiter / virtual waiting room coordinator**.

For standalone foundational deep dives into each building block, see the repository dictionary guides:
- [Redis (Tools & Technologies)](../../../tools-and-technologies/redis/README.en.md)
- [Caching Strategies (Performance & Data)](../../../performance-and-data/caching/README.en.md)
- [Distributed Locking (Resilience & Fault Tolerance)](../../../resilience-and-fault-tolerance/distributed-locking/README.en.md)

### 2.1 Redis Internal Architecture

Redis's ability to handle tens to hundreds of thousands of operations per second on a single node stems from four core architectural design choices:

1. **Single-Threaded Event Loop (Command Execution)**:
   All data-mutating command execution in Redis runs on **a single main thread**. Because only one command runs at a time, Redis avoids internal mutex locks on its data structures and eliminates CPU thread context-switching overhead. The key takeaway for backend engineers: **every single command and every Lua script executes strictly atomically with zero interleaving**. *(Note: Since Redis 6+, optional **I/O threads** accelerate network socket reads/parsing and response writes, while core command execution remains strictly single-threaded).*
2. **I/O Multiplexing (`epoll` / `kqueue`)**:
   That single event loop serves tens of thousands of concurrent TCP connections via OS kernel I/O multiplexing (`epoll` on Linux, `kqueue` on macOS/BSD), processing only sockets ready for read/write without blocking idle connections.
3. **In-Memory Storage**:
   The active working set resides entirely in RAM using cache-friendly internal structures (SDS strings, hash tables, skiplists for Sorted Sets). RAM access takes hundreds of nanoseconds—orders of magnitude faster than random SSD/disk I/O and relational MVCC/WAL overhead.
4. **Persistence Trade-offs (RDB vs AOF)**:
   Although memory-first, Redis offers two disk persistence modes, each with explicit durability trade-offs:
   - **RDB (*Redis Database Snapshot*)**: Writes compact binary point-in-time snapshots periodically (e.g., every 5 minutes) via OS `fork()` (*Copy-on-Write*). Pros: tiny files and fast restarts. Cons: crashing between snapshots **loses every write since the last snapshot**, and `fork()` under heavy write traffic on large heaps can induce noticeable latency spikes.
   - **AOF (*Append-Only File*)**: Logs every write command to disk. The production default `appendfsync everysec` flushes once per second, meaning a sudden host power loss or kernel panic can drop up to ~1 second of acknowledged writes. Setting `appendfsync always` guarantees per-command durability at the cost of collapsing throughput. Modern deployments typically enable **Hybrid mode (`aof-use-rdb-preamble yes`)**, yet it still does not provide full PostgreSQL-grade ACID durability.

### 2.2 Core Caching Patterns

1. **Cache-Aside (*Lazy Loading*)**:
   The application checks Redis first (`GET event:detail:{event_id}`). On a *cache hit*, the cached payload is returned immediately. On a *cache miss*, the application queries PostgreSQL, populates Redis with a TTL, and returns the response. This is the **safest and default pattern** for read-heavy event and tier metadata.
2. **Write-Through**:
   Whenever data changes (e.g., an admin updates concert venue details or tier pricing), the application synchronously writes to both PostgreSQL and Redis before acknowledging success. Pros: cache stays immediately fresh on write. Cons: higher write latency and cache pollution from cold writes that may never be read.
3. **Write-Behind (*Write-Back*)**:
   The application writes solely to Redis and immediately returns success to the client; a background worker asynchronously batches and flushes changes to PostgreSQL later. Pros: ultra-low write latency. Cons: **severe data-loss risk** if Redis crashes or evicts keys before flushing to PostgreSQL—making it **unsafe for financial transactions or ticket ownership** unless backed by a durable message queue.

### 2.3 TTL, Jitter, and Cache Invalidation

- **TTL (*Time-To-Live*)**: Every cached entry must carry an expiration boundary so stale data eventually expires and RAM does not leak unboundedly.
- **TTL + Jitter to Prevent *Cache Avalanche* and *Cache Stampede***:
  - *Cache Avalanche* happens when thousands of keys are populated with an identical TTL (e.g., exactly 300 seconds during a batch warm-up), causing all of them to expire at the exact same second and hammering PostgreSQL simultaneously.
  - *Cache Stampede* (*Thundering Herd*) happens when **one ultra-hot key** such as `event:detail:{event_id}` expires while 100,000 users are active; thousands of concurrent goroutines observe a cache miss at once and fire identical queries at PostgreSQL.
  - **Mitigation**: Add **randomized jitter** to TTLs (e.g., `baseTTL + rand(0..20%)`) to spread expirations over time, and wrap DB fallback reads with Go's **`singleflight`** so at most 1 goroutine per pod queries PostgreSQL while sibling goroutines share its result.
- **Cache Invalidation**:
  - **Active Invalidation**: When an admin updates event metadata in PostgreSQL, the application explicitly issues `DEL event:detail:{event_id}` immediately after the DB commit succeeds.
  - **Mandatory Ordering — *Update DB First, Then Delete Cache***: Deleting the cache *before* committing the DB update creates a race window where a concurrent read fetches old pre-commit data from PostgreSQL and repopulates Redis with stale data until TTL expires.

### 2.4 Atomic Counters, Lua Scripting, & Distributed Locking

1. **Redis Atomic Operations & Counters (`DECRBY`, `INCRBY`)**:
   Commands like `DECRBY stock:tier:{tier_id} 2` and `INCRBY stock:tier:{tier_id} 2` are individually atomic. However, executing `GET` followed by `DECRBY` in Go is **not atomic** (*TOCTOU race condition*). Even a standalone `DECRBY` will drive `stock:tier:{tier_id}` negative (`-1`, `-50`) once inventory hits zero, forcing messy manual rollbacks that introduce subtle race windows.
2. **Redis Lua Scripting (`EVAL` / `EVALSHA`)**:
   Redis executes Lua scripts directly inside its single-threaded event loop **100% atomically**. A Lua script verifies key existence, checks `current_stock >= qty`, and performs `DECRBY` on `stock:tier:{tier_id}` in **one atomic execution and one network roundtrip**, eliminating race conditions completely.
3. **Redis Distributed Locking (`SET NX PX` + UUID Token + Safe Lua Release)**:
   For numbered seats such as `A1`, we stop 500 concurrent users from simultaneously processing the same seat using:
   ```text
   SET lock:seat:{event_id}:{seat_code} <unique-uuid-token> NX PX 10000
   ```
   - `NX`: Succeeds only if the lock key does not currently exist.
   - `PX 10000`: Auto-expires after 10,000 ms so a crashed Go pod never leaves a permanent deadlock.
   - **UUID Token + Safe Lua Release**: When releasing the lock, a pod must **never** call plain `DEL`. If Pod A stalls (e.g., GC pause or network hiccup) past the TTL, Pod B acquires the lock; if Pod A wakes up and runs plain `DEL`, it accidentally deletes Pod B's active lock! Releasing must use an atomic Lua script that verifies ownership first (*compare-and-delete*).

---

## 3. Why Is It Needed at High Throughput?

In a ticketing platform serving 100,000 concurrent users competing for 5,000 tickets:

1. **Offloads 90%+ of Read Traffic Away from PostgreSQL**:
   PostgreSQL is not built to serve 80,000 RPS of repetitive `SELECT` queries against the same `events` and `ticket_tiers` rows. Cache-Aside on `event:detail:{event_id}` serves metadata from RAM in <1ms, preserving PostgreSQL CPU for transactional writes.
2. **Fail-Fast Gatekeeper for 95,000 Excess Buyers**:
   Once 5,000 tickets sell out within seconds, the remaining 95,000 users keep hammering the purchase endpoint. An atomic Lua script on `stock:tier:{tier_id}` rejects excess requests in <1ms inside RAM without consuming a single slot from PostgreSQL's connection pool.
3. **Absorbs Numbered Seat Contention**:
   When hundreds of buyers click VIP seat `A1` at once, `lock:seat:{event_id}:{seat_code}` lets only one winner proceed to the PostgreSQL `seats` transaction, preventing massive row-lock queues in the database.

### Why Redis Must NEVER Be the Sole Source of Truth for Ticket Inventory

One of the most catastrophic production mistakes in ticketing architecture is treating Redis's `stock:tier:{tier_id}` counter as the **sole source of truth** without an authoritative consistency boundary in PostgreSQL. Four real-world failure modes explain why:

1. **Asynchronous Replication Data Loss During Failover**:
   Redis Primary-to-Replica replication is **asynchronous** by default to preserve sub-millisecond latency. When a Go pod executes Lua `DECRBY` from `10` to `8`, Primary acknowledges `OK` immediately before replicating to the Replica. If Primary crashes 2 milliseconds later, Sentinel/Cluster promotes the Replica to Primary—still holding stale `stock = 10`! Two already-sold tickets suddenly reappear, immediately causing **overselling**.
2. **OOM Eviction (`maxmemory-policy`) Silently Dropping Critical Keys**:
   When Redis hits its memory ceiling (e.g., during a surge of session data or event page caches), policies such as `allkeys-lru` silently evict active `stock:tier:{tier_id}` or `lock:seat:{event_id}:{seat_code}` keys. Conversely, setting `noeviction` on a shared cache-plus-stock instance causes all writes to fail abruptly with `OOM command not allowed`.
3. **Host Crash Before AOF Flush or RDB Snapshot Window**:
   Under standard production persistence (`appendfsync everysec`), a sudden kernel panic or host power loss discards up to **1 full second of acknowledged writes**. During a 10,000 RPS flash sale, 1 second means thousands of accepted stock decrements vanish upon restart.
4. **State Drift Between Redis and PostgreSQL**:
   Redis and PostgreSQL are independent systems with no built-in distributed two-phase commit (2PC). If the Redis Lua decrement succeeds, and the Go pod gets OOMKilled or loses database connectivity before PostgreSQL commits `UPDATE ticket_tiers`—without executing compensation `INCRBY`—Redis's counter drops permanently below PostgreSQL's true stock (**phantom sold-out** / trapped unsold tickets). Conversely, duplicate compensation retries inflate Redis above PostgreSQL's real stock.

**The Safe Production Architecture (Defense in Depth):**
- **Redis = Fast-Path Gatekeeper**: Sheds 95%+ of excess demand at sub-millisecond RAM speed.
- **PostgreSQL = Authoritative Source of Truth**: Final stock mutation always executes through an Atomic Conditional Update on `ticket_tiers` (`WHERE available_stock >= $1` backed by `CHECK (available_stock >= 0)`) and `UNIQUE (event_id, seat_code)` on `seats` (covered in depth in Chapter 03).
- **Compensation Rollback**: If the PostgreSQL write fails or times out after Redis decrements, the service immediately executes `INCRBY` against Redis to restore the counter.
- **Periodic Reconciliation Job**: A background worker periodically (or on drift detection) recomputes true remaining inventory from PostgreSQL (`ticket_tiers.available_stock`) and reconciles `stock:tier:{tier_id}` in Redis.

---

## 4. How It Works

### 4.1 Redis Single-Threaded Event Loop & I/O Multiplexing

```text
  Client Pod 1 ---+                                        +--> [RAM: event:detail:{id}]
  Client Pod 2 ---+---> [ OS Kernel: epoll / kqueue ] ---> |    [RAM: stock:tier:{id}]
  Client Pod N ---+     (I/O Multiplexing: 10k+ sockets)   |    [RAM: lock:seat:{e}:{s}]
                                 |                         +--> (100% Serial Execution)
                                 v
                     +-----------------------+
                     | Single-Threaded Event |---> Response to Client (< 1ms)
                     | Loop (1 Command /     |
                     | 1 Lua Script at a time|---> Async Replication to Replica
                     +-----------------------+---> Async Disk Flush (AOF/RDB)
```

### 4.2 Cache-Aside with `singleflight` & TTL Jitter (`event:detail:{event_id}`)

```text
  1000 Goroutines (1 Pod) ---> GET /events/evt-101
                                        |
                                        v
                          [ Redis: GET event:detail:evt-101 ]
                                 /                \
                        (CACHE HIT)             (CACHE MISS)
                            /                        \
                           v                          v
                  Return JSON (<1ms)      [ Go singleflight.Do("evt-101") ]
                                          - 1 Goroutine queries PostgreSQL
                                          - 999 sibling goroutines wait for result
                                                      |
                                                      v
                                          SELECT events + ticket_tiers (PostgreSQL)
                                                      |
                                                      v
                                          SET event:detail:evt-101 <json>
                                              EX (300s + rand(0..60s) jitter)
                                                      |
                                                      v
                                          Share single result with all 1000 Goroutines
```

### 4.3 Fast-Path Lua Atomic Decrement + PostgreSQL Source of Truth + Rollback

```text
  Buyer Request (tier_id=VIP, qty=2)
         |
         v
  +-------------------------------------------------------------------+
  | 1. Redis Lua Script (Atomic) on key "stock:tier:VIP"              |
  |    - Key missing?     --> return -2 (Trigger warm-up from DB)     |
  |    - stock < 2?       --> return -1 (FAIL FAST: 409 Sold Out!)    |
  |    - stock >= 2?      --> DECRBY 2, return remaining (PROCEED)    |
  +-------------------------------------------------------------------+
         | (Passed Fast-Path)
         v
  +-------------------------------------------------------------------+
  | 2. PostgreSQL Authoritative Transaction (Source of Truth)         |
  |    UPDATE ticket_tiers                                            |
  |    SET available_stock = available_stock - 2                      |
  |    WHERE id = 'VIP' AND available_stock >= 2;                     |
  |    INSERT INTO reservations (...); COMMIT;                        |
  +-------------------------------------------------------------------+
         |                                      |
      (COMMIT OK)                        (DB Error / 0 Rows / Timeout)
         |                                      |
         v                                      v
  Return 201 Created                 3. Compensation Rollback to Redis:
  (Reservation Active 10m)              INCRBY stock:tier:VIP 2
                                        (Reconciliation job heals crash drift)
```

### 4.4 Safe Distributed Seat Lock (`lock:seat:{event_id}:{seat_code}`)

```text
  User A (Token: uuid-A)                   User B (Token: uuid-B)
         |                                        |
         v                                        v
  SET lock:seat:evt-101:A1                 SET lock:seat:evt-101:A1
      "uuid-A" NX PX 10000                     "uuid-B" NX PX 10000
         |                                        |
         v                                        v
  [OK --> Lock ACQUIRED]                   [NIL --> Lock DENIED, 409 Conflict]
         |
         v
  PostgreSQL TX: UPDATE seats SET status='RESERVED', reserved_by='user-A'
                 WHERE event_id='evt-101' AND seat_code='A1' AND status='AVAILABLE'
         |
         v
  Lua Safe Release:
    if GET("lock:seat:evt-101:A1") == "uuid-A" then
        DEL("lock:seat:evt-101:A1")
    end
  (Guarantees User A never deletes another pod's lock if its own TTL expired)
```

---

## 5. Core Implementation Logic

All Go implementations below use the production Go Redis client **`github.com/redis/go-redis/v9`**, the canonical Redis keyspace (`event:detail:{event_id}`, `stock:tier:{tier_id}`, `lock:seat:{event_id}:{seat_code}`), and the canonical PostgreSQL schema (`events`, `ticket_tiers`, `seats`).

```sql
-- Canonical PostgreSQL schema guarded by the Redis layer
-- events(id, name, venue, starts_at, sale_opens_at, created_at)
-- ticket_tiers(id, event_id, name, price_cents, total_stock, available_stock, version, updated_at)
--   with constraint: CHECK (available_stock >= 0)
-- seats(id, event_id, tier_id, seat_code, status, reserved_by, reservation_id, reserved_until, version)
--   with constraint: UNIQUE (event_id, seat_code)
```

### 5.1 Cache-Aside with `singleflight`, TTL + Jitter, and Active Invalidation

```go
package cache

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"math/rand/v2"
	"time"

	"github.com/redis/go-redis/v9"
	"golang.org/x/sync/singleflight"
)

type TicketTierDTO struct {
	ID             string `json:"id"`
	Name           string `json:"name"`
	PriceCents     int64  `json:"price_cents"`
	TotalStock     int    `json:"total_stock"`
	AvailableStock int    `json:"available_stock"`
}

type EventDetailDTO struct {
	ID          string          `json:"id"`
	Name        string          `json:"name"`
	Venue       string          `json:"venue"`
	StartsAt    time.Time       `json:"starts_at"`
	SaleOpensAt time.Time       `json:"sale_opens_at"`
	Tiers       []TicketTierDTO `json:"tiers"`
}

type EventCacheService struct {
	rdb     *redis.Client
	db      *sql.DB
	sfGroup singleflight.Group
	baseTTL time.Duration
}

func NewEventCacheService(rdb *redis.Client, db *sql.DB) *EventCacheService {
	return &EventCacheService{
		rdb:     rdb,
		db:      db,
		baseTTL: 5 * time.Minute,
	}
}

func eventDetailKey(eventID string) string {
	return fmt.Sprintf("event:detail:%s", eventID)
}

// ttlWithJitter adds 0..20% random spread so thousands of keys never expire simultaneously
func (s *EventCacheService) ttlWithJitter() time.Duration {
	maxJitterMs := int64(s.baseTTL.Milliseconds() / 5) // 20% of baseTTL
	if maxJitterMs <= 0 {
		return s.baseTTL
	}
	jitter := time.Duration(rand.Int64N(maxJitterMs)) * time.Millisecond
	return s.baseTTL + jitter
}

// GetEventDetail implements Cache-Aside + singleflight to prevent Cache Stampedes
func (s *EventCacheService) GetEventDetail(ctx context.Context, eventID string) (*EventDetailDTO, error) {
	key := eventDetailKey(eventID)

	// 1. Fast path: try reading from Redis first
	cached, err := s.rdb.Get(ctx, key).Bytes()
	if err == nil {
		var detail EventDetailDTO
		if unmarshalErr := json.Unmarshal(cached, &detail); unmarshalErr == nil {
			return &detail, nil
		}
		// Corrupted payload: fall back to PostgreSQL to rebuild cache
	} else if !errors.Is(err, redis.Nil) {
		// Redis unreachable (graceful degradation): record metric and continue to DB
	}

	// 2. Cache miss: coalesce concurrent requests via singleflight (1 DB query per pod)
	val, err, _ := s.sfGroup.Do(key, func() (any, error) {
		// Use a detached timeout so one caller disconnecting does not cancel shared DB work
		loadCtx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
		defer cancel()

		detail, dbErr := s.loadEventFromDB(loadCtx, eventID)
		if dbErr != nil {
			return nil, dbErr
		}

		payload, marshalErr := json.Marshal(detail)
		if marshalErr == nil {
			// Repopulate Redis with jittered TTL (best-effort)
			_ = s.rdb.Set(loadCtx, key, payload, s.ttlWithJitter()).Err()
		}
		return detail, nil
	})
	if err != nil {
		return nil, err
	}

	return val.(*EventDetailDTO), nil
}

// UpdateEventVenue enforces the safe invalidation order: Update PostgreSQL first, then DEL cache
func (s *EventCacheService) UpdateEventVenue(ctx context.Context, eventID, newVenue string) error {
	_, err := s.db.ExecContext(ctx, `
		UPDATE events SET venue = $1 WHERE id = $2
	`, newVenue, eventID)
	if err != nil {
		return fmt.Errorf("failed to update event venue in DB: %w", err)
	}

	// Invalidate cache strictly after DB commit succeeds
	if delErr := s.rdb.Del(ctx, eventDetailKey(eventID)).Err(); delErr != nil {
		// Do not fail the committed DB write on transient Redis error; TTL remains the safety net
		return fmt.Errorf("DB updated, but failed to invalidate cache %s: %w", eventID, delErr)
	}
	return nil
}

func (s *EventCacheService) loadEventFromDB(ctx context.Context, eventID string) (*EventDetailDTO, error) {
	var detail EventDetailDTO
	err := s.db.QueryRowContext(ctx, `
		SELECT id, name, venue, starts_at, sale_opens_at
		FROM events
		WHERE id = $1
	`, eventID).Scan(&detail.ID, &detail.Name, &detail.Venue, &detail.StartsAt, &detail.SaleOpensAt)
	if err != nil {
		return nil, fmt.Errorf("failed to query events table: %w", err)
	}

	rows, err := s.db.QueryContext(ctx, `
		SELECT id, name, price_cents, total_stock, available_stock
		FROM ticket_tiers
		WHERE event_id = $1
		ORDER BY price_cents DESC
	`, eventID)
	if err != nil {
		return nil, fmt.Errorf("failed to query ticket_tiers table: %w", err)
	}
	defer rows.Close()

	for rows.Next() {
		var t TicketTierDTO
		if scanErr := rows.Scan(&t.ID, &t.Name, &t.PriceCents, &t.TotalStock, &t.AvailableStock); scanErr != nil {
			return nil, scanErr
		}
		detail.Tiers = append(detail.Tiers, t)
	}
	return &detail, rows.Err()
}
```

#### Code Walkthrough (5.1)
1. **Fast-Path Cache Lookup (`rdb.Get`)**: Every read checks `event:detail:{event_id}` first. On a hit, JSON is unmarshaled straight from memory without touching PostgreSQL. If Redis returns a transport error (anything other than `redis.Nil`), the handler degrades gracefully and falls through to PostgreSQL instead of failing the request.
2. **Request Coalescing with `singleflight.Do`**: When a hot key expires under 100,000 concurrent users, thousands of goroutines inside one pod requesting `event:detail:evt-101` collapse into **a single PostgreSQL query per pod**. Using a detached `context.WithTimeout(context.Background(), 3*time.Second)` inside the closure ensures that if the first caller aborts its HTTP connection, waiting sibling goroutines do not fail with `context.Canceled`.
3. **TTL + Randomized Jitter (`ttlWithJitter`)**: Every cache write adds +0% to +20% random jitter (5 to 6 minutes), preventing synchronized mass expirations (*Cache Avalanche*) across multiple active events.
4. **Update-DB-First Invalidation (`UpdateEventVenue`)**: Admin mutations always commit to `events` before running `DEL event:detail:{event_id}`, preventing concurrent reads from re-caching stale pre-update rows.

---

### 5.2 Lua Script Atomic Stock Decrement + PostgreSQL Authoritative Write + Compensation Rollback

```go
package inventory

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

var (
	ErrOutOfStock     = errors.New("insufficient ticket stock")
	ErrStockCacheCold = errors.New("stock counter is not initialized in redis")
)

// atomicDecrStockScript checks and decrements stock atomically on Redis's single-threaded event loop.
// Return values:
//   -2 : key does not exist (cold cache / evicted -> must reload from PostgreSQL)
//   -1 : insufficient stock (fail-fast sold out)
//  >=0 : remaining stock after successful atomic decrement
var atomicDecrStockScript = redis.NewScript(`
local current = redis.call("GET", KEYS[1])
if not current then
	return -2
end

local stock = tonumber(current)
local qty = tonumber(ARGV[1])
if not stock or not qty or qty <= 0 then
	return -1
end

if stock < qty then
	return -1
end

return redis.call("DECRBY", KEYS[1], qty)
`)

type StockGatekeeper struct {
	rdb *redis.Client
	db  *sql.DB
}

func NewStockGatekeeper(rdb *redis.Client, db *sql.DB) *StockGatekeeper {
	return &StockGatekeeper{rdb: rdb, db: db}
}

func tierStockKey(tierID string) string {
	return fmt.Sprintf("stock:tier:%s", tierID)
}

// ReserveTierStock executes an atomic Redis Lua decrement as a fast-path gatekeeper,
// then commits the authoritative deduction in PostgreSQL (source of truth).
func (g *StockGatekeeper) ReserveTierStock(ctx context.Context, tierID string, qty int) (int, error) {
	key := tierStockKey(tierID)

	// 1. Fast-Path Gatekeeper in Redis (go-redis/v9 automatically uses EVALSHA)
	res, err := atomicDecrStockScript.Run(ctx, g.rdb, []string{key}, qty).Int64()
	if err != nil {
		return 0, fmt.Errorf("failed to execute redis stock lua script: %w", err)
	}

	switch res {
	case -2:
		// Key missing (not warmed or evicted): must sync from DB before rejecting users
		return 0, ErrStockCacheCold
	case -1:
		// 95% of excess burst traffic stops right here in <1ms without touching PostgreSQL
		return 0, ErrOutOfStock
	}

	// 2. Authoritative Write in PostgreSQL (Source of Truth)
	var dbRemaining int
	err = g.db.QueryRowContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    version = version + 1,
		    updated_at = NOW()
		WHERE id = $2
		  AND available_stock >= $1
		RETURNING available_stock
	`, qty, tierID).Scan(&dbRemaining)

	if err != nil {
		// 3. Compensation Rollback: restore Redis counter because DB failed or actually had 0 stock
		compCtx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
		defer cancel()
		_ = g.rdb.IncrBy(compCtx, key, int64(qty)).Err()

		if errors.Is(err, sql.ErrNoRows) {
			// State drift detected (Redis thought stock existed, but PostgreSQL confirmed sold out)
			// Sync Redis counter to 0 or let the periodic reconciliation worker realign it
			return 0, ErrOutOfStock
		}
		return 0, fmt.Errorf("failed to commit authoritative stock in PostgreSQL: %w", err)
	}

	return dbRemaining, nil
}
```

#### Code Walkthrough (5.2)
1. **Automatic `EVALSHA` via `redis.NewScript`**: `go-redis/v9` invokes `EVALSHA` (transmitting only the SHA-1 digest instead of the full Lua source on every call) and automatically falls back to `EVAL` once if Redis has not cached the script yet—saving substantial network bandwidth at tens of thousands of RPS.
2. **Race-Free Atomic Execution**: Inside `atomicDecrStockScript`, `GET`, the `stock < qty` guard, and `DECRBY` execute back-to-back on Redis's single-threaded event loop. `stock:tier:{tier_id}` **never goes negative**, and a missing key returns explicit sentinel `-2` rather than being misread as sold out.
3. **PostgreSQL Remains the Final Arbiter**: Passing the Redis gatekeeper does **not** finalize ownership. Step 2 always runs an Atomic Conditional Update (`WHERE available_stock >= $1`) against `ticket_tiers` protected by `CHECK (available_stock >= 0)`. Even if Redis just experienced an asynchronous failover with stale higher stock, PostgreSQL guarantees zero overselling.
4. **Bounded Compensation Rollback (`compCtx`)**: If Step 2 fails (timeout, DB error, or `sql.ErrNoRows`), the rollback uses a fresh 2-second `context.Background()` to execute `INCRBY`. If the pod crashes before compensation completes, the background reconciliation worker realigns `stock:tier:{tier_id}` from `ticket_tiers.available_stock`.

---

### 5.3 Safe Distributed Seat Lock (`SET NX PX` + UUID Token + Lua Safe Release)

```go
package seatlock

import (
	"context"
	"errors"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/redis/go-redis/v9"
)

var ErrSeatLocked = errors.New("seat is currently being processed by another user")

// safeReleaseLockScript guarantees only the legitimate UUID token holder can delete the lock.
var safeReleaseLockScript = redis.NewScript(`
if redis.call("GET", KEYS[1]) == ARGV[1] then
	return redis.call("DEL", KEYS[1])
else
	return 0
end
`)

type SeatLocker struct {
	rdb *redis.Client
}

func NewSeatLocker(rdb *redis.Client) *SeatLocker {
	return &SeatLocker{rdb: rdb}
}

func seatLockKey(eventID, seatCode string) string {
	return fmt.Sprintf("lock:seat:%s:%s", eventID, seatCode)
}

// Acquire takes a distributed lock for a numbered seat (e.g., A1) and returns a safe release
// callback designed to be invoked via defer.
func (l *SeatLocker) Acquire(
	ctx context.Context,
	eventID, seatCode string,
	ttl time.Duration,
) (release func(context.Context) error, err error) {
	key := seatLockKey(eventID, seatCode)
	token := uuid.NewString()

	// SET lock:seat:{event_id}:{seat_code} <token> NX PX <ttl_ms>
	acquired, err := l.rdb.SetNX(ctx, key, token, ttl).Result()
	if err != nil {
		return nil, fmt.Errorf("failed to acquire redis seat lock: %w", err)
	}
	if !acquired {
		return nil, ErrSeatLocked
	}

	releaseFn := func(relCtx context.Context) error {
		// Use atomic Lua compare-and-delete so we never delete another pod's lock
		_, relErr := safeReleaseLockScript.Run(relCtx, l.rdb, []string{key}, token).Int64()
		if relErr != nil && !errors.Is(relErr, redis.Nil) {
			return fmt.Errorf("failed to release seat lock %s: %w", key, relErr)
		}
		return nil
	}

	return releaseFn, nil
}
```

#### Code Walkthrough (5.3)
1. **Atomic Acquisition (`SetNX` with TTL)**: In `go-redis/v9`, `rdb.SetNX(ctx, key, token, ttl)` sends a single atomic `SET key token NX PX <ms>` command—avoiding the classic two-command `SETNX` + `EXPIRE` bug that leaves immortal locks if a pod crashes between commands.
2. **Unique Ownership Token (`uuid.NewString()`)**: Each lock acquisition stores a unique UUID value. Static values like `"1"` or `"locked"` are unsafe because callers cannot prove whether they still own the key.
3. **Safe Release via Lua (`safeReleaseLockScript`)**: When the caller runs `defer release(releaseCtx)`, the Lua script verifies that `lock:seat:{event_id}:{seat_code}` still holds its exact `token` before invoking `DEL`. If the prior transaction stalled beyond `ttl` and another user acquired the seat lock, the script safely returns `0` without corrupting the new lock—while PostgreSQL's `seats` table remains protected by `WHERE status = 'AVAILABLE'` and `UNIQUE (event_id, seat_code)`.

---

## 6. Trade-offs (Pros & Cons)

### 6.1 Redis vs PostgreSQL Comparison Table

| Dimension | Redis | PostgreSQL |
| :--- | :--- | :--- |
| **Primary Storage Medium** | RAM (*in-memory*) + optional disk persistence (RDB/AOF) | Disk (SSD/NVMe) + RAM shared buffers |
| **Data Model** | Key-Value & rich data structures (String, Hash, ZSet, List, Stream) | Relational (Tables, Joins, Foreign Keys, `CHECK`, `UNIQUE`) |
| **Typical Latency** | Sub-millisecond (`0.2ms – 1.5ms`) | Milliseconds (`2ms – 20ms+`, spikes under lock contention) |
| **Throughput per Node** | Extremely high (tens to hundreds of thousands of ops/sec) | Moderate–High (bounded by disk `fsync` & row-lock contention) |
| **Concurrency Model** | Single-threaded event loop (atomic per command / Lua script) | MVCC + Row-Level Locking + Isolation Levels |
| **Durability & ACID** | Weak–Moderate (async replication, RDB/AOF loss window) | Strong (WAL `fsync`, full ACID, optional synchronous replication) |
| **Failover Risk** | Potential loss of latest acknowledged writes on async failover | Minimal with synchronous standby / WAL archiving |
| **Cost per GB** | High (RAM is significantly pricier than SSD) | Low (economical SSD/NVMe storage for TB-scale history) |
| **Role in Ticketing System** | **Read Cache, Fast-Path Gatekeeper, Seat Lock, Rate Limiter, Waiting Room** | **Authoritative Source of Truth** (`events`, `ticket_tiers`, `seats`, `reservations`, `orders`, `payments`) |

### 6.2 Caching Patterns Comparison Table

| Pattern | Read Latency | Write Latency | Stale Data Risk | Data Loss Risk | Fit for Ticketing System |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside** | Ultra-fast (on hit) | Normal (DB + `DEL`) | Low–Moderate (bounded by TTL & invalidation) | None (DB always persisted) | **Yes** — `event:detail:{event_id}` & tier catalog |
| **Write-Through** | Ultra-fast | Slower (sync DB + Redis) | Very low | None | **Limited** — hot promo/event config mutated and read immediately |
| **Write-Behind** | Ultra-fast | Fastest (Redis only) | Low (cache always latest) | **High** if Redis crashes before flush | **No for stock/orders**; only suitable for non-critical counters (page views) |

### 6.3 Pros & Cons of Placing Redis on the Hot Path

**Pros:**
- Cuts PostgreSQL read query volume by >90% during a 100,000-user flash sale peak.
- Rejects sold-out requests and numbered seat collisions in sub-millisecond RAM before consuming database connection pool slots.
- Rich primitives (Lua, Sorted Sets, Hashes) seamlessly power adjacent flash-sale protections like Virtual Waiting Rooms and Token Bucket Rate Limiters (Chapter 05).

**Cons:**
- Adds a network hop and operational surface area (Redis Sentinel/Cluster topology, memory capacity planning, failover monitoring).
- Demands extra engineering discipline (*compensation rollback*, *reconciliation workers*, and *graceful degradation*) because Redis is not a full ACID database.

---

## 7. When to Use vs When to Avoid

### When to Use Redis
- **Read-Heavy Metadata Caching**: Storing `event:detail:{event_id}`, pricing tiers, venue metadata, and static seat maps read hundreds of thousands of times with rare updates.
- **Fast-Path Stock Pre-Filtering**: Running an atomic Lua decrement on `stock:tier:{tier_id}` to shed 95% of late buyers once inventory reaches zero before they reach PostgreSQL.
- **Short-Lived Distributed Locking**: Holding `lock:seat:{event_id}:{seat_code}` (5–15 second TTL) to serialize concurrent clicks on VIP seat `A1` and shield PostgreSQL from lock-wait storms.
- **Flash-Sale Traffic Coordination**: Rate limiting (`ratelimit:user:{user_id}`), virtual waiting room queues (`queue:waiting:{event_id}`), and fast-path payment deduplication (`idemp:{user_id}:{idempotency_key}`).

### When to Avoid Redis
- **As the Sole Source of Truth for Ticket Stock or Payments**: Asynchronous failover loss, `appendfsync everysec` loss windows, and OOM eviction make Redis unsuitable as the lone ledger for financial or inventory records.
- **Complex Multi-Table Relational ACID Transactions**: Enforcing per-user purchase limits, deducting tier stock, creating reservations, and inserting transactional outbox rows require PostgreSQL's ACID transactions.
- **Large Cold Historical Datasets**: Storing years of completed orders in RAM wastes expensive memory with negligible latency benefit.
- **Long-Lived Seat Holds Without Database State**: Never rely solely on a 10-minute Redis lock to guard a seat awaiting payment; persist `status = 'RESERVED'` + `reserved_until` in PostgreSQL `seats` and handle expiration deterministically (Chapters 07 & 09).

---

## 8. Key Observability Metrics (Monitoring Dashboard)

Track these Prometheus metrics on your Redis dashboard during load tests and live ticket drops:

- **`redis_cache_hit_ratio` (`hits / (hits + misses)`) (Gauge)**: Cache effectiveness for `event:detail:{event_id}`. During a healthy flash sale, expect **95–99%+**. Sudden drops indicate overly short TTLs, cache stampedes, or aggressive evictions.
- **`redis_command_duration_seconds` (Histogram — p95/p99)**: Tracks command and `EVALSHA` execution latency. Normal latency is < 2ms; spikes above 10ms point to `O(N)` commands blocking the single-threaded event loop or RDB/AOF `fork()` stalls.
- **`redis_memory_used_bytes / redis_memory_max_bytes` & `redis_evicted_keys_total` (Gauge & Counter)**: On Redis instances holding `stock:tier:{tier_id}` and `lock:seat:...`, **`redis_evicted_keys_total` MUST stay strictly 0**. Any increment > 0 means stock counters or active locks are being silently dropped.
- **`ticketing_redis_stock_rejected_total` vs `ticketing_db_stock_rejected_total` (Counter)**: Compares sold-out rejections caught at Redis vs PostgreSQL. High `db_stock_rejected_total` while Redis still passes requests signals **state drift** (Redis counter is higher than PostgreSQL).
- **`ticketing_stock_compensation_rollback_total` (Counter)**: Counts how often the service executes `INCRBY` rollbacks due to PostgreSQL errors or timeouts. Sudden spikes indicate database saturation or inventory desynchronization.
- **`redis_replication_lag_bytes` (`master_repl_offset - slave_repl_offset`) (Gauge)**: Measures how far behind replicas trail the primary. High lag during peak bursts widens the potential data-loss window if failover occurs.

---

## 9. Real-World Case Studies

### Case 1: Overselling & Phantom Sold-Out Caused by Mixing Cache with Stock Counters During Failover

- **The Engineering Problem**:
  A concert ticketing platform ran a single shared Redis cluster configured with `maxmemory-policy allkeys-lru` holding event page caches (`event:detail:*`), user sessions, and live stock counters (`stock:tier:*`) together. When 5,000 tickets went on sale to 100,000 concurrent users, surging session keys filled RAM to 100% within 90 seconds. Redis began evicting keys—including `stock:tier:cat-1`—and at minute 3 the Primary node OOM-crashed, failing over to a Replica lagging 400ms behind. Because the legacy service trusted Redis blindly without running a synchronous `UPDATE ... WHERE available_stock >= $1` check in PostgreSQL, **84 tickets were oversold** from the stale Replica state, while another 120 tickets became trapped (**phantom sold-out**) after pods crashed before running compensation rollbacks.

- **The Architectural Solution**:
  1. **Workload Isolation**: Split Redis into two dedicated deployments—*Redis Cache* (`allkeys-lru`) strictly for `event:detail:{event_id}` and *Redis Coordination* (`noeviction`, generously provisioned RAM) strictly for `stock:tier:{tier_id}` and `lock:seat:{event_id}:{seat_code}`.
  2. **Lua Fast-Path + PostgreSQL Authoritative Boundary**: Deployed the atomic Lua script returning `-2` on cold/missing keys to trigger safe DB reload, enforced `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1` on every booking, and kept `CHECK (available_stock >= 0)`.
  3. **Compensation Rollback + Reconciliation Worker**: Added immediate `INCRBY` rollback on DB failures plus a 30-second reconciliation worker aligning `stock:tier:{tier_id}` with PostgreSQL's `ticket_tiers.available_stock`.

- **The Engineering Outcome**:
  - Overselling dropped to **0 tickets**, even during live chaos drills that killed the Redis Primary mid-burst.
  - Evictions on stock and seat-lock keys dropped to **0**.
  - Minor crash-induced counter drift self-healed automatically within < 30 seconds with zero stranded inventory.

### Case 2: Cache Stampede at `sale_opens_at` (`event:detail:{event_id}`)

- **The Engineering Problem**:
  All 20 Go pods cached `event:detail:evt-101` with a flat 5-minute TTL, zero jitter, and no `singleflight`. The TTL expired 12 seconds after `sale_opens_at` while 100,000 users actively refreshed the concert page. Within one second, 18,000 concurrent goroutines hit `redis.Nil` and fired identical `JOIN events + ticket_tiers` queries at PostgreSQL, pinning DB CPU at 100% and stalling active checkout transactions.

- **The Architectural Solution**:
  1. **Cache Pre-Warming**: Scheduled a warm-up job 10 minutes before `sale_opens_at` populating `event:detail:{event_id}` with an extended TTL plus randomized +0..20% jitter.
  2. **Per-Pod Coalescing via `singleflight`**: Wrapped cache-miss DB reads in `singleflight.Group` so any expiration triggers at most **20 DB queries total** (1 per pod) instead of 18,000.

- **The Engineering Outcome**:
  - Database read queries on expiration dropped from 18,000/sec to **<= 20 total queries**.
  - PostgreSQL CPU stayed cleanly below 30%, keeping ticket reservation writes fast and predictable.

---

## 10. Production Gotchas

1. **Separate `GET` Then `DECRBY` in Go (*TOCTOU Race Condition*)**:
   Checking `stock := rdb.Get(...)` followed by `if stock >= qty { rdb.DecrBy(...) }` leaves a concurrency gap across pods where hundreds of buyers pass the check simultaneously and drive stock negative.  
   *Mitigation*: Always fold stock validation and decrement into **a single atomic Lua script** (`EVALSHA`).
2. **Co-Locating Evictable Cache (`allkeys-lru`) with Critical Stock/Lock Keys (`noeviction`)**:
   Under memory pressure from page caches or user sessions, Redis will silently evict `stock:tier:{tier_id}` or `lock:seat:...`.  
   *Mitigation*: Isolate **ephemeral cache** (`allkeys-lru`) and **state/coordination** (`noeviction`) onto separate Redis instances with memory alerts at 70%.
3. **Releasing Distributed Locks with Unconditional `DEL`**:
   If Pod A stalls past the lock TTL and Pod B acquires seat `A1`, Pod A executing plain `rdb.Del(ctx, key)` deletes Pod B's active lock and opens the door to double-booking.  
   *Mitigation*: Always pair `SET NX PX` with a **unique UUID token** and release strictly via an **atomic Lua compare-and-delete script**.
4. **Running `O(N)` Commands or Heavy Lua Scripts on the Single-Threaded Event Loop**:
   Executing `KEYS *`, `HGETALL` on massive hashes, or looping Lua scripts freezes the entire Redis instance for every client because command execution is single-threaded.  
   *Mitigation*: Use `SCAN` in small batches for debugging, keep every Lua script strictly `O(1)` (< 1ms), and monitor `SLOWLOG`.
5. **Deleting Cache Before Updating PostgreSQL & Omitting Reconciliation**:
   Running `DEL cache -> UPDATE DB` allows concurrent reads to reload old pre-update values into Redis. Likewise, relying solely on `INCRBY` rollbacks without a reconciliation worker leaves permanent drift if a pod is OOMKilled mid-request.  
   *Mitigation*: Enforce **Update DB -> Commit -> `DEL` Cache**, rely on TTL as a safety net, and run a **periodic reconciliation job** syncing `stock:tier:{tier_id}` from `ticket_tiers.available_stock`.

---

## 11. Key Takeaways

1. **The Single-Threaded Event Loop Makes Individual Commands & Lua Scripts 100% Atomic**: Combined with `epoll`/`kqueue` I/O multiplexing and RAM storage, Redis excels at metadata caching, atomic counters, and short-lived locks—provided you never block it with `O(N)` operations.
2. **Protect Read Paths with Cache-Aside + `singleflight` + TTL Jitter**: Caching `event:detail:{event_id}` with randomized jitter and per-pod request coalescing shields PostgreSQL from Cache Avalanches and Cache Stampedes under 100,000 concurrent users.
3. **Use Lua Scripts for Atomic Stock Deductions & Safe Lock Releases**: Execute check-and-decrement on `stock:tier:{tier_id}` via `EVALSHA`, and guard `lock:seat:{event_id}:{seat_code}` with `SET NX PX` + UUID token + Lua compare-and-delete.
4. **Redis Is Never the Sole Source of Truth for Ticket Inventory**: Due to asynchronous failover loss, OOM eviction, `appendfsync everysec` windows, and Redis–PostgreSQL drift, treat Redis strictly as a **fast-path gatekeeper**, keep **PostgreSQL** (`CHECK (available_stock >= 0)` & `UNIQUE (event_id, seat_code)`) as the *authoritative source of truth*, and enforce compensation rollbacks plus periodic reconciliation.
5. **Interview Takeaway**: When asked *"Why not store and deduct all ticket inventory solely in Redis for maximum speed?"*, explain clearly that while Redis is ideal as a **fast-path shock absorber** using atomic Lua scripts to reject 95% of excess burst traffic in <1ms, its asynchronous replication failover risk, `everysec` AOF loss window, OOM eviction hazard, and lack of cross-table ACID guarantees mean **PostgreSQL must remain the authoritative source of truth**, paired with compensation rollbacks and periodic reconciliation.

---

### Chapter Navigation
- **Previous Chapter**: [03. Concurrency Control & Race Condition](../03-concurrency-control/README.en.md)
- **Next Chapter**: [05. Flash Sale & Traffic Spike Handling](../05-flash-sale-and-traffic-spike/README.en.md)
- **Handbook Index**: [High-Throughput Ticketing Backend Engineering Handbook](../README.en.md)
