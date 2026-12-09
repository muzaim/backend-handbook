# 09. Seat Selection & Seat Locking (Numbered Seat Contention)

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

During a **5,000-ticket concert sale** contested by **100,000 concurrent users**, alongside *General Admission* standing tiers managed by an aggregate stock counter, the venue offers **800 numbered VIP seats** (`A1` through `P50`) that buyers choose directly on an interactive seat map—just like VIP concert sections, movie theaters, and stadium bowls.

At exactly `10:00:00.120`, **User A** and **User B** both see front-row seat **`A1`** highlighted green (*available*) on their screens and click **"Select & Reserve Seat A1"** within the exact same millisecond across two stateless Go API pods.

If the backend merely checks seat status via `SELECT status FROM seats WHERE event_id = $1 AND seat_code = 'A1'` and then runs `UPDATE seats SET status = 'RESERVED', reserved_by = $2` without lock coordination or conditional guards:

```sql
-- 1. Pod-1 (User A) and Pod-2 (User B) both read during the same millisecond
SELECT id, status FROM seats WHERE event_id = 'evt-01' AND seat_code = 'A1';
-- Both pods receive: status = 'AVAILABLE'

-- 2. Pod-1 updates seat A1 and creates a reservation for User A
UPDATE seats SET status = 'RESERVED', reserved_by = 'user-A' WHERE id = 'seat-A1';
INSERT INTO reservations (...) VALUES (..., 'user-A', ...);

-- 3. 3ms later, Pod-2 overwrites the exact same seat row for User B!
UPDATE seats SET status = 'RESERVED', reserved_by = 'user-B' WHERE id = 'seat-A1';
INSERT INTO reservations (...) VALUES (..., 'user-B', ...);
```

What breaks immediately in production:
- **Double-Booked Seat**: Two active `reservations` and two paid `orders` are issued for **one physical seat `A1`**. On concert night, two VIP ticket holders arrive with valid QR codes assigned to the exact same chair.
- **Multi-Seat Deadlock**: When User A books adjacent seats `[A1, A2]` and User B books `[A2, A1]` concurrently without deterministic lock ordering, each locks one seat and waits indefinitely for the other, triggering deadlocks.
- **Checkout Race Condition**: User A selects seat `A1` but submits checkout at minute 10:01 right after their Redis lock expires and User B legitimately re-claims `A1`. Without authoritative ownership and expiry re-verification in PostgreSQL, User A's checkout silently hijacks User B's seat.

**Solution with Layered Seat Selection & Seat Locking:**
Combine a **Redis Temporary Seat Lock (`SET NX PX` + Lua safe release)** at the front door to fail-fast conflicting seat clicks with **PostgreSQL Constraints & Atomic Conditional Updates** as the authoritative source of truth, backed by **ascending `seat_code` sorting** to prevent multi-seat deadlocks and **authoritative ownership + `reserved_until > NOW()` verification** during checkout.

---

## 2. What Is It and What Is It For?

### A. General Admission vs Numbered Seat Ticketing

In Chapters 03 and 04, *General Admission* (GA) inventory is *fungible*—any buyer simply decrements `ticket_tiers.available_stock` by `quantity`. In contrast, **Numbered Seat Ticketing** (VIP concerts, cinemas, stadiums, rail/airlines) is **non-fungible**: every seat is a distinct entity `(event_id, seat_code)` that may belong to **at most one user** at any point in time.

| Dimension | General Admission (Aggregate Counter) | Numbered Seating (Seats `A1`, `A2`, ...) |
| :--- | :--- | :--- |
| **Inventory Unit** | Numeric counter (`ticket_tiers.available_stock`) | Specific seat rows (`seats` keyed by `seat_code`) |
| **Contention Pattern** | Thousands of users hammer 1 tier row (*hot row*) | Contention spreads across seats, but prime seats (`A1`, center rows) become *micro-hotspots* |
| **Multi-Item Request** | `quantity = 2` (1 tier row) | `seat_codes = ["A1", "A2"]` (multiple rows -> deadlock risk!) |
| **Read Workload** | Single remaining count (`GET stock:tier:{id}`) | Full real-time availability map of hundreds/thousands of seats |
| **Locking Strategy** | Atomic decrement `WHERE available_stock >= $1` | Per-seat temporary lock + conditional DB update + deterministic sorting |

### B. Core Building Blocks of Seat Locking

1. **Seat Availability & Real-Time Seat Map Caching**:
   Serve the seat map (`AVAILABLE`, `RESERVED`, `PAID`) to 100,000 concurrent viewers from a Redis cache (`seatmap:event:{event_id}`) or PostgreSQL Read Replica so read traffic never starves the primary database. The seat map is **advisory (eventually consistent within 1–2 seconds)**, whereas every lock/reservation mutation executes on the authoritative write path.
2. **Temporary Seat Locking (Redis Distributed Lock)**:
   When a buyer selects seat `A1`, the backend immediately acquires a temporary distributed lock in Redis:
   ```text
   SET lock:seat:{event_id}:A1 <user_id>:<token> NX PX 600000
   ```
   The `NX` (*Set Only If Not Exists*) flag executes atomically inside Redis's single-threaded event loop. When User A and User B click `A1` in the same millisecond, exactly one receives `OK`; the losing request is rejected immediately with HTTP `409 Conflict` in < 2ms without touching PostgreSQL.
3. **Seat Reservation (10-Minute PostgreSQL Persistence)**:
   Immediately after acquiring the Redis lock, the backend creates an `ACTIVE` row in `reservations` (`expires_at = NOW() + INTERVAL '10 minutes'`) and transitions the target rows in `seats` (`status = 'RESERVED'`, `reserved_by = user_id`, `reservation_id = res_id`, `reserved_until = expires_at`) atomically inside one ACID transaction.
4. **Lua Safe Release (Token Ownership Verification)**:
   Releasing a Redis seat lock—whether on user cancellation, partial multi-seat rollback, or error recovery—**must run a Lua compare-and-delete script** verifying `<user_id>:<token>` before calling `DEL`. This prevents a delayed Pod handling User A from accidentally deleting a lock that expired and was already re-acquired by User B.
5. **Authoritative Database Constraints & Checkout Verification**:
   Redis is a fail-fast shield and accelerator, never the sole source of truth. PostgreSQL enforces `UNIQUE (event_id, seat_code)`, partial unique indexes for active holds/allocations, conditional updates during seat claiming, and strict ownership + expiration validation during checkout (`RESERVED -> PAID`).

For deeper foundational coverage of distributed locks and relational concurrency patterns, see **[Distributed Locking (Redis)](../../../resilience-and-fault-tolerance/distributed-locking/README.en.md)** and **[Database Concurrency Control](../../../performance-and-data/database-concurrency-control/README.en.md)**.

---

## 3. Why Use It in High-Throughput Systems?

1. **Absorb 99% of Hot-Seat Contention in Redis Memory**:
   When 2,000 users click front-row seat `A1` at the exact same moment, hitting PostgreSQL directly queues 2,000 `UPDATE` statements on a single tuple lock and exhausts PgBouncer connection slots. With `SET lock:seat:{event_id}:A1 ... NX PX`, 1,999 competing requests fail fast in 1–2ms inside Redis, and **only 1 winner** writes to PostgreSQL.
2. **Decouple Seat Map Reads from Transactional Writes**:
   100,000 users polling or refreshing the interactive seat map generate tens of thousands of `GET /seats` requests per second. Serving seat maps from a short-TTL Redis Hash/JSON cache (backed by Read Replicas on cache miss) reserves PostgreSQL Primary CPU strictly for reservation and payment writes.
3. **Zero Double-Booking Even Across Redis Failover or Lock Expiry**:
   Redis locks can vanish due to eviction, primary failover, or clock drift. Because PostgreSQL executes a conditional update (`WHERE status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW())`) and re-checks ownership at checkout (`reserved_by = $user_id AND reserved_until > NOW()`), seat integrity remains 100% intact (*defense in depth*).
4. **Eliminate Multi-Seat Booking Deadlocks**:
   In concerts and cinemas, 60–80% of buyers book 2 to 4 adjacent seats together. Without deterministic `seat_code` ordering, overlapping bookings (`[A1, A2]` vs `[A2, A1]`) trigger cascading deadlocks that slash throughput and force constant rollbacks.

---

## 4. How It Works (Architecture & Flow Diagrams)

### A. User A & User B Selecting Seat `A1` in the Exact Same Millisecond

```text
User A (Clicks A1)                       User B (Clicks A1)
  [t = 0.000ms]                            [t = 0.000ms]
        |                                        |
        v                                        v
   Go API Pod-1                             Go API Pod-2
        |                                        |
        +-------------------+--------------------+
                            |
                            v
+-----------------------------------------------------------------------+
| Redis Primary (Single-Threaded Atomic Execution)                      |
|                                                                       |
| 1. Pod-1: SET lock:seat:evt1:A1 "userA:tok1" NX PX 600000  --> OK!    |
| 2. Pod-2: SET lock:seat:evt1:A1 "userB:tok2" NX PX 600000  --> NIL!   |
+-----------------------------------------------------------------------+
        |                                        |
        | (Wins Redis Lock)                      | (Loses Lock -> Fail-Fast!)
        v                                        v
+--------------------------------------+   HTTP 409 Conflict
| PostgreSQL Primary (ACID TX)         |   {"error": "seat A1 already locked"}
| 1. INSERT INTO reservations (10 min) |   (Zero load on PostgreSQL!)
| 2. UPDATE seats                      |
|    SET status='RESERVED',            |
|        reserved_by='userA',          |
|        reservation_id=$resID,        |
|        reserved_until=NOW()+10m,     |
|        version=version+1             |
|    WHERE event_id=$1 AND seat_code=$2|
|      AND (status='AVAILABLE' OR      |
|          (status='RESERVED' AND      |
|           reserved_until < NOW()));  |
| 3. COMMIT                            |
+--------------------------------------+
        |
        v
 Update Redis Seat Map Cache (HSET seatmap:event:evt1 A1 "RESERVED")
        |
        v
 HTTP 201 Created {reservation_id, seat_codes: ["A1"], expires_at}
```

### B. Multi-Seat Deadlock Prevention (`[A1, A2]` vs `[A2, A1]`)

```text
WITHOUT SORTING (DEADLOCK!)               WITH ASCENDING SORT (DEADLOCK-FREE!)
---------------------------               ------------------------------------
User A requests [A1, A2]                  User A requests [A1, A2] -> sort -> [A1, A2]
User B requests [A2, A1]                  User B requests [A2, A1] -> sort -> [A1, A2]

t1: User A locks A1 (OK)                  t1: User A locks A1 (OK)
t1: User B locks A2 (OK)                  t1: User B tries A1 (FAILS / WAITS!)
t2: User A tries A2 -> BLOCKED/FAIL       t2: User A locks A2 (OK) -> DB TX COMMITS!
t2: User B tries A1 -> BLOCKED/FAIL       t3: User B immediately gets 409 Conflict
    ==> CIRCULAR WAIT / LIVELOCK!             (zero circular wait possible)
```

### C. Checkout Race Condition (Redis Lock Expires Before DB Checkout Commits)

```text
Seat A1 Timeline:
---------------------------------------------------------------------------------
t = 00:00  User A locks A1 (Redis TTL 10m, DB reserved_until = 10:00)
t = 09:59  User A clicks "Confirm & Pay" (request stalls in network / GC pause)
t = 10:00  Redis key lock:seat:evt1:A1 EXPIRES automatically!
           DB status is still 'RESERVED', but reserved_until (10:00) < NOW()!
t = 10:01  User B selects A1:
           - Redis SET NX succeeds ("userB:tok9")
           - DB Conditional Update succeeds because reserved_until < NOW()
           - Seat A1 row is now: reserved_by='userB', reservation_id='res-B',
             reserved_until=20:01, version=2
t = 10:02  User A's delayed checkout request (res-A) finally reaches PostgreSQL:
           - Checkout SQL MUST verify ownership and expiry:
               UPDATE seats
               SET status = 'PAID', version = version + 1
               WHERE reservation_id = 'res-A'
                 AND reserved_by = 'userA'
                 AND status = 'RESERVED'
                 AND reserved_until > NOW();
           - Result: RowsAffected = 0! (Seat A1 now belongs to res-B / userB)
           - User A's TX rolls back -> HTTP 410 Gone (Reservation Expired)
           - User B's seat A1 remains 100% PROTECTED!
---------------------------------------------------------------------------------
```

### D. Read Seat Map Cache vs Authoritative Write Lock Path

```text
100,000 Users (Viewing Seat Map)          Buyer Selecting Seat A1
        |                                         |
        v                                         v
  GET /v1/events/:id/seats                POST /v1/events/:id/seats/reserve
        |                                         |
        v                                         v
+---------------------------+           +-------------------------------+
| Redis Seat Map Cache      |           | 1. Dedupe & sort seat_codes   |
| Hash: seatmap:event:{id}  |           | 2. Redis SET NX PX per seat   |
| (Short TTL 2-5s + push)   |           |    (atomic Lua all-or-nothing |
| Cache Miss -> Read Replica|           |     + Lua safe release)       |
+---------------------------+           | 3. PostgreSQL Primary TX      |
                                        |    (Conditional UPDATE +      |
                                        |     INSERT reservations)      |
                                        | 4. Sync update Redis seatmap  |
                                        +-------------------------------+
```

---

## 5. Core Implementation (Complete PostgreSQL, Redis Lua & Go + Gin)

All code snippets below conform to the handbook's canonical schema (`seats`, `reservations`, `orders`) and Redis key convention `lock:seat:{event_id}:{seat_code}`.

### A. PostgreSQL Schema & Integrity Constraints

```sql
-- 1. Canonical seats table for numbered seating (VIP concert / cinema / stadium)
CREATE TABLE seats (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id       UUID        NOT NULL REFERENCES events(id),
    tier_id        UUID        NOT NULL REFERENCES ticket_tiers(id),
    seat_code      VARCHAR(16) NOT NULL,
    status         VARCHAR(16) NOT NULL DEFAULT 'AVAILABLE'
                   CHECK (status IN ('AVAILABLE', 'RESERVED', 'PAID')),
    reserved_by    UUID        NULL,
    reservation_id UUID        NULL REFERENCES reservations(id),
    reserved_until TIMESTAMPTZ NULL,
    version        INT         NOT NULL DEFAULT 1,

    -- Constraint 1: No two rows may share the same seat_code within an event
    CONSTRAINT uq_seats_event_seat_code UNIQUE (event_id, seat_code),

    -- Constraint 2: Enforce state-column consistency across status transitions
    CONSTRAINT chk_seats_state_consistency CHECK (
        (status = 'AVAILABLE' AND reserved_by IS NULL AND reservation_id IS NULL AND reserved_until IS NULL)
        OR
        (status = 'RESERVED'  AND reserved_by IS NOT NULL AND reservation_id IS NOT NULL AND reserved_until IS NOT NULL)
        OR
        (status = 'PAID'      AND reserved_by IS NOT NULL AND reservation_id IS NOT NULL)
    )
);

-- 2. Canonical reservations table (10-minute default TTL)
CREATE TABLE reservations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id   UUID        NOT NULL REFERENCES events(id),
    tier_id    UUID        NOT NULL REFERENCES ticket_tiers(id),
    user_id    UUID        NOT NULL,
    quantity   INT         NOT NULL CHECK (quantity > 0),
    status     VARCHAR(16) NOT NULL DEFAULT 'ACTIVE'
               CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. Canonical orders table (1 unique order per reservation + per-user idempotency key)
CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID        NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID        NOT NULL,
    total_cents     BIGINT      NOT NULL CHECK (total_cents >= 0),
    status          VARCHAR(16) NOT NULL DEFAULT 'PENDING'
                    CHECK (status IN ('PENDING', 'PAID', 'FAILED', 'CANCELLED')),
    idempotency_key VARCHAR(128) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_orders_user_idempotency UNIQUE (user_id, idempotency_key)
);

-- 4. Partial Unique Index: Allow at most 1 ACTIVE reservation per user per event
--    (prevents a single account from hoarding multiple seat holds concurrently)
CREATE UNIQUE INDEX uq_reservations_active_user_event
    ON reservations (event_id, user_id)
    WHERE status = 'ACTIVE';

-- 5. Partial Index for fast lookup of expired RESERVED seats (background sweeper)
CREATE INDEX idx_seats_expired_reserved
    ON seats (reserved_until)
    WHERE status = 'RESERVED';

-- 6. Covering Index for fast event seat map reads
CREATE INDEX idx_seats_event_map
    ON seats (event_id, tier_id, seat_code)
    INCLUDE (status, reserved_until);
```

**Schema & Constraint Walkthrough:**
1. `UNIQUE (event_id, seat_code)` guarantees at the storage engine level that duplicate `A1` rows can never exist for the same event.
2. `chk_seats_state_consistency` prevents illegal partial states—such as marking a seat `RESERVED` while leaving `reserved_by` or `reserved_until` as `NULL`.
3. **Partial Unique Index** `uq_reservations_active_user_event` (`WHERE status = 'ACTIVE'`) allows a user to have unlimited historical `EXPIRED` or `COMPLETED` reservations while atomically capping them to **1 active seat hold** per event (anti-hoarding protection). If your system also stores an immutable allocation audit table `seat_allocations(seat_id, reservation_id, status)`, applying the same partial unique index pattern (`CREATE UNIQUE INDEX uq_seat_alloc_active ON seat_allocations (seat_id) WHERE status IN ('ACTIVE', 'COMPLETED')`) guarantees a seat can never belong to two active allocations simultaneously.
4. `idx_seats_expired_reserved` (`WHERE status = 'RESERVED'`) keeps expiration sweeper scans tiny and fast even when the `seats` table contains millions of historical `PAID` rows.

---

### B. Redis Locking & Lua Safe Release (`seat_locker.go`)

```go
package seat

import (
	"context"
	"errors"
	"fmt"
	"sort"
	"time"

	"github.com/google/uuid"
	"github.com/redis/go-redis/v9"
)

var (
	ErrSeatAlreadyLocked  = errors.New("seat is already locked by another user")
	ErrSeatUnavailable    = errors.New("one or more seats are no longer available")
	ErrReservationExpired = errors.New("reservation has expired or ownership changed")
)

// releaseLocksLua deletes only Redis keys whose current value EXACTLY matches ownerToken.
// Prevents a delayed request for User A from deleting User B's newly acquired lock.
var releaseLocksLua = redis.NewScript(`
local released = 0
for i = 1, #KEYS do
    if redis.call("GET", KEYS[i]) == ARGV[1] then
        redis.call("DEL", KEYS[i])
        released = released + 1
    end
end
return released
`)

// acquireMultipleLocksLua locks all requested seats atomically in one Redis execution:
// either every requested seat is locked together, or zero seats are locked if any is taken.
var acquireMultipleLocksLua = redis.NewScript(`
local ownerToken = ARGV[1]
local ttlMs      = tonumber(ARGV[2])

-- Phase 1: Verify every target seat key is currently unlocked
for i = 1, #KEYS do
    if redis.call("EXISTS", KEYS[i]) == 1 then
        return {0, KEYS[i]}
    end
end

-- Phase 2: All seats are free -> acquire every lock atomically
for i = 1, #KEYS do
    redis.call("SET", KEYS[i], ownerToken, "NX", "PX", ttlMs)
end

return {1, ""}
`)

type RedisSeatLocker struct {
	rdb *redis.Client
}

func NewRedisSeatLocker(rdb *redis.Client) *RedisSeatLocker {
	return &RedisSeatLocker{rdb: rdb}
}

func seatLockKey(eventID, seatCode string) string {
	return fmt.Sprintf("lock:seat:%s:%s", eventID, seatCode)
}

func seatMapCacheKey(eventID string) string {
	return fmt.Sprintf("seatmap:event:%s", eventID)
}

// AcquireSeats sorts seatCodes ascending and locks all of them atomically in Redis.
// Returns ownerToken (<user_id>:<uuid>), required later for safe release.
func (l *RedisSeatLocker) AcquireSeats(
	ctx context.Context,
	eventID string,
	userID string,
	seatCodes []string,
	ttl time.Duration,
) (string, []string, error) {
	sortedCodes := normalizeAndSortSeats(seatCodes)
	keys := make([]string, len(sortedCodes))
	for i, code := range sortedCodes {
		keys[i] = seatLockKey(eventID, code)
	}

	ownerToken := fmt.Sprintf("%s:%s", userID, uuid.NewString())

	// For a single seat (e.g., "A1"), direct SET NX PX is equivalent;
	// using the Lua script unifies single-seat and multi-seat bookings atomically.
	res, err := acquireMultipleLocksLua.Run(ctx, l.rdb, keys, ownerToken, ttl.Milliseconds()).Slice()
	if err != nil {
		return "", nil, fmt.Errorf("redis acquire seat locks: %w", err)
	}

	okFlag, _ := res[0].(int64)
	if okFlag == 0 {
		conflictKey, _ := res[1].(string)
		return "", nil, fmt.Errorf("%w (%s)", ErrSeatAlreadyLocked, conflictKey)
	}

	return ownerToken, sortedCodes, nil
}

// ReleaseSeats safely releases all seat locks using Lua compare-and-delete.
func (l *RedisSeatLocker) ReleaseSeats(
	ctx context.Context,
	eventID string,
	seatCodes []string,
	ownerToken string,
) error {
	keys := make([]string, len(seatCodes))
	for i, code := range seatCodes {
		keys[i] = seatLockKey(eventID, code)
	}
	return releaseLocksLua.Run(ctx, l.rdb, keys, ownerToken).Err()
}

// UpdateSeatMapStatus updates the read-through seat map cache (best-effort; short TTL fallback).
func (l *RedisSeatLocker) UpdateSeatMapStatus(
	ctx context.Context,
	eventID string,
	seatCodes []string,
	status string,
) {
	if len(seatCodes) == 0 {
		return
	}
	fields := make([]any, 0, len(seatCodes)*2)
	for _, code := range seatCodes {
		fields = append(fields, code, status)
	}
	_ = l.rdb.HSet(ctx, seatMapCacheKey(eventID), fields...).Err()
}

// normalizeAndSortSeats deduplicates and sorts seat codes ascending
// to eliminate multi-seat booking deadlocks ([A2, A1] -> [A1, A2]).
func normalizeAndSortSeats(raw []string) []string {
	seen := make(map[string]struct{}, len(raw))
	out := make([]string, 0, len(raw))
	for _, s := range raw {
		if _, exists := seen[s]; !exists && s != "" {
			seen[s] = struct{}{}
			out = append(out, s)
		}
	}
	sort.Strings(out)
	return out
}
```

**Code Walkthrough (`RedisSeatLocker`):**
1. **`normalizeAndSortSeats`**: Before touching Redis or PostgreSQL, incoming seat codes are deduplicated and sorted ascending (`["A2", "A1"]` becomes `["A1", "A2"]`). Every concurrent request acquires locks in the exact same order.
2. **`acquireMultipleLocksLua`**: On single-instance Redis (or Redis Cluster using hash tags `{event_id}`, e.g. `lock:seat:{evt1}:A1`, so all seats for one event map to the same hash slot), the Lua script checks `EXISTS` and writes `SET ... NX PX` atomically with zero interleaving. If `A2` is already locked by User B, `A1` is never locked for User A (*zero partial lock leaks*).
3. **`ownerToken` (`<user_id>:<uuid>`)**: Combining `userID` with a per-request UUID ensures that even if User A opens two browser tabs simultaneously, tab 1 cannot accidentally release a lock held by tab 2.
4. **`releaseLocksLua`**: Atomically verifies `GET KEYS[i] == ARGV[1]` before executing `DEL`. If User A's lock expired and `lock:seat:evt1:A1` now stores `"userB:tok9"`, the script skips deletion and leaves User B's lock untouched.

---

### C. PostgreSQL Repository: Conditional Seat Claim, Expired Re-Claim, & Authoritative Checkout (`seat_repository.go`)

```go
package seat

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"time"
)

type SeatSummary struct {
	SeatCode      string     `json:"seat_code"`
	TierID        string     `json:"tier_id"`
	Status        string     `json:"status"`
	ReservedUntil *time.Time `json:"reserved_until,omitempty"`
}

type ReservationResult struct {
	ReservationID string    `json:"reservation_id"`
	EventID       string    `json:"event_id"`
	SeatCodes     []string  `json:"seat_codes"`
	ExpiresAt     time.Time `json:"expires_at"`
}

type SeatRepository struct {
	db *sql.DB
}

func NewSeatRepository(db *sql.DB) *SeatRepository {
	return &SeatRepository{db: db}
}

// ReserveSeatsTX atomically claims 1 or more seats in PostgreSQL.
// Supports lazy re-claiming of expired RESERVED seats whose reserved_until < NOW().
// Precondition: sortedSeatCodes MUST be sorted ascending to prevent deadlocks!
func (r *SeatRepository) ReserveSeatsTX(
	ctx context.Context,
	eventID string,
	tierID string,
	userID string,
	sortedSeatCodes []string,
	holdDuration time.Duration,
) (*ReservationResult, error) {
	tx, err := r.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return nil, fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// Protect connection pool from hanging indefinitely on row-lock queues
	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return nil, fmt.Errorf("set lock_timeout: %w", err)
	}

	expiresAt := time.Now().UTC().Add(holdDuration)

	// 1. Insert the 10-minute ACTIVE reservation row
	var reservationID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', $5)
		RETURNING id
	`, eventID, tierID, userID, len(sortedSeatCodes), expiresAt).Scan(&reservationID)
	if err != nil {
		return nil, fmt.Errorf("insert reservation: %w", err)
	}

	// 2. Claim each seat in ascending seat_code order using an authoritative Conditional UPDATE
	for _, seatCode := range sortedSeatCodes {
		var seatID string
		err := tx.QueryRowContext(ctx, `
			SELECT id
			FROM seats
			WHERE event_id = $1 AND tier_id = $2 AND seat_code = $3
		`, eventID, tierID, seatCode).Scan(&seatID)
		if errors.Is(err, sql.ErrNoRows) {
			return nil, fmt.Errorf("%w: seat %s not found", ErrSeatUnavailable, seatCode)
		}
		if err != nil {
			return nil, fmt.Errorf("lookup seat %s: %w", seatCode, err)
		}

		// Authoritative Conditional Update:
		// Succeeds ONLY if the seat is AVAILABLE or RESERVED past its reserved_until timestamp
		res, err := tx.ExecContext(ctx, `
			UPDATE seats
			SET status         = 'RESERVED',
			    reserved_by    = $2,
			    reservation_id = $3,
			    reserved_until = $4,
			    version        = version + 1
			WHERE id = $1
			  AND (
			      status = 'AVAILABLE'
			      OR (status = 'RESERVED' AND reserved_until < NOW())
			  )
		`, seatID, userID, reservationID, expiresAt)
		if err != nil {
			return nil, fmt.Errorf("claim seat %s: %w", seatCode, err)
		}

		affected, err := res.RowsAffected()
		if err != nil {
			return nil, fmt.Errorf("rows affected seat %s: %w", seatCode, err)
		}
		if affected == 0 {
			// If even one seat fails, defer tx.Rollback() aborts the whole booking (all-or-nothing)
			return nil, fmt.Errorf("%w: seat %s already taken", ErrSeatUnavailable, seatCode)
		}
	}

	if err := tx.Commit(); err != nil {
		return nil, fmt.Errorf("commit seat reservation: %w", err)
	}

	return &ReservationResult{
		ReservationID: reservationID,
		EventID:       eventID,
		SeatCodes:     sortedSeatCodes,
		ExpiresAt:     expiresAt,
	}, nil
}

// ConfirmSeatCheckoutTX authoritatively verifies seat ownership and expiration in PostgreSQL,
// closing the race window when a Redis lock expires right before checkout commits.
func (r *SeatRepository) ConfirmSeatCheckoutTX(
	ctx context.Context,
	reservationID string,
	userID string,
	idempotencyKey string,
	totalCents int64,
) (string, []string, error) {
	tx, err := r.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return "", nil, fmt.Errorf("begin checkout tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return "", nil, fmt.Errorf("set lock_timeout: %w", err)
	}

	// 1. Lock the reservation row and verify it is still ACTIVE and unexpired
	var expectedQty int
	var eventID string
	err = tx.QueryRowContext(ctx, `
		SELECT event_id, quantity
		FROM reservations
		WHERE id = $1
		  AND user_id = $2
		  AND status = 'ACTIVE'
		  AND expires_at > NOW()
		FOR UPDATE
	`, reservationID, userID).Scan(&eventID, &expectedQty)
	if errors.Is(err, sql.ErrNoRows) {
		return "", nil, ErrReservationExpired
	}
	if err != nil {
		return "", nil, fmt.Errorf("lock reservation: %w", err)
	}

	// 2. Lock and transition seats to PAID ONLY if still owned by userID and unexpired!
	//    ORDER BY seat_code ASC preserves deterministic lock ordering across concurrent TXs.
	rows, err := tx.QueryContext(ctx, `
		WITH target_seats AS (
			SELECT id
			FROM seats
			WHERE reservation_id = $1
			  AND reserved_by = $2
			  AND status = 'RESERVED'
			  AND reserved_until > NOW()
			ORDER BY seat_code ASC
			FOR UPDATE
		)
		UPDATE seats s
		SET status  = 'PAID',
		    version = s.version + 1
		FROM target_seats ts
		WHERE s.id = ts.id
		RETURNING s.seat_code
	`, reservationID, userID)
	if err != nil {
		return "", nil, fmt.Errorf("confirm seats to PAID: %w", err)
	}
	defer rows.Close()

	confirmedCodes := make([]string, 0, expectedQty)
	for rows.Next() {
		var code string
		if err := rows.Scan(&code); err != nil {
			return "", nil, fmt.Errorf("scan confirmed seat: %w", err)
		}
		confirmedCodes = append(confirmedCodes, code)
	}
	if err := rows.Err(); err != nil {
		return "", nil, fmt.Errorf("iterate confirmed seats: %w", err)
	}

	// Exact count check: if even one seat was re-claimed by another user after expiry, abort!
	if len(confirmedCodes) != expectedQty {
		return "", nil, ErrReservationExpired
	}

	// 3. Mark the reservation COMPLETED
	if _, err := tx.ExecContext(ctx, `
		UPDATE reservations
		SET status = 'COMPLETED'
		WHERE id = $1
	`, reservationID); err != nil {
		return "", nil, fmt.Errorf("complete reservation: %w", err)
	}

	// 4. Insert the order idempotently (guarded by UNIQUE reservation_id & user+idempotency_key)
	var orderID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO orders (reservation_id, user_id, total_cents, status, idempotency_key)
		VALUES ($1, $2, $3, 'PAID', $4)
		RETURNING id
	`, reservationID, userID, totalCents, idempotencyKey).Scan(&orderID)
	if err != nil {
		return "", nil, fmt.Errorf("insert order: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return "", nil, fmt.Errorf("commit checkout tx: %w", err)
	}

	return orderID, confirmedCodes, nil
}
```

**Code Walkthrough (`SeatRepository`):**
1. **Lazy Re-Claim Inside the Conditional Update**: The predicate `WHERE id = $1 AND (status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW()))` lets the next buyer safely re-claim an expired seat immediately—even if the background sweeper job has not scanned the table yet.
2. **All-or-Nothing Multi-Seat Reservation**: If User A requests `["A1", "A2"]`, `A1` updates cleanly, and `A2` returns `RowsAffected == 0`, the method immediately returns `ErrSeatUnavailable` and `defer tx.Rollback()` reverts both `A1` and the `reservations` insert.
3. **Authoritative Checkout Guard**: `ConfirmSeatCheckoutTX` never trusts Redis lock state alone. PostgreSQL locks `reservations` (`status = 'ACTIVE' AND expires_at > NOW()`) and locks the seats in `ORDER BY seat_code ASC FOR UPDATE` order verifying `reserved_by = $2 AND status = 'RESERVED' AND reserved_until > NOW()`. Asserting `len(confirmedCodes) != expectedQty` guarantees every seat still belongs to the buyer before creating the `orders` row.

---

### D. Service Layer & Gin HTTP Handler (`seat_service.go` & `seat_handler.go`)

```go
package seat

import (
	"context"
	"errors"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

const defaultSeatHoldTTL = 10 * time.Minute

type SeatService struct {
	repo   *SeatRepository
	locker *RedisSeatLocker
}

func NewSeatService(repo *SeatRepository, locker *RedisSeatLocker) *SeatService {
	return &SeatService{repo: repo, locker: locker}
}

// ReserveSeats orchestrates: sort -> Redis atomic lock -> DB TX -> seat map cache update.
func (s *SeatService) ReserveSeats(
	ctx context.Context,
	eventID, tierID, userID string,
	seatCodes []string,
) (*ReservationResult, error) {
	// 1. Fail-fast in Redis (includes deduplication & ascending sort)
	ownerToken, sortedCodes, err := s.locker.AcquireSeats(
		ctx, eventID, userID, seatCodes, defaultSeatHoldTTL,
	)
	if err != nil {
		return nil, err
	}

	// 2. Authoritative 10-minute reservation persistence in PostgreSQL
	result, err := s.repo.ReserveSeatsTX(
		ctx, eventID, tierID, userID, sortedCodes, defaultSeatHoldTTL,
	)
	if err != nil {
		// Always release Redis locks safely (Lua compare-and-delete) if DB persistence fails!
		releaseCtx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
		defer cancel()
		_ = s.locker.ReleaseSeats(releaseCtx, eventID, sortedCodes, ownerToken)
		return nil, err
	}

	// 3. Refresh seat map cache so other viewers quickly see the seat grayed out
	s.locker.UpdateSeatMapStatus(ctx, eventID, sortedCodes, "RESERVED")
	return result, nil
}

// ConfirmCheckout transitions seats RESERVED -> PAID in PostgreSQL and syncs the seat map cache.
func (s *SeatService) ConfirmCheckout(
	ctx context.Context,
	eventID, reservationID, userID, idempotencyKey string,
	totalCents int64,
) (string, []string, error) {
	orderID, confirmedCodes, err := s.repo.ConfirmSeatCheckoutTX(
		ctx, reservationID, userID, idempotencyKey, totalCents,
	)
	if err != nil {
		return "", nil, err
	}

	// Sync PAID state into the read seat map cache
	s.locker.UpdateSeatMapStatus(ctx, eventID, confirmedCodes, "PAID")
	return orderID, confirmedCodes, nil
}

// --- Gin HTTP Handler ---

type SeatHandler struct {
	svc *SeatService
}

func NewSeatHandler(svc *SeatService) *SeatHandler {
	return &SeatHandler{svc: svc}
}

type reserveSeatsRequest struct {
	TierID    string   `json:"tier_id" binding:"required,uuid"`
	SeatCodes []string `json:"seat_codes" binding:"required,min=1,max=6"`
}

type confirmSeatCheckoutRequest struct {
	EventID    string `json:"event_id" binding:"required,uuid"`
	TotalCents int64  `json:"total_cents" binding:"required,gt=0"`
}

func (h *SeatHandler) RegisterRoutes(rg *gin.RouterGroup) {
	rg.POST("/events/:eventId/seats/reserve", h.ReserveSeats)
	rg.POST("/reservations/:reservationId/confirm-seats", h.ConfirmSeatCheckout)
}

func (h *SeatHandler) ReserveSeats(c *gin.Context) {
	eventID := c.Param("eventId")
	userID := c.GetString("user_id") // injected by auth middleware

	var req reserveSeatsRequest
	if err := c.ShouldBindJSON(&req); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid request payload"})
		return
	}

	ctx, cancel := context.WithTimeout(c.Request.Context(), 5*time.Second)
	defer cancel()

	res, err := h.svc.ReserveSeats(ctx, eventID, req.TierID, userID, req.SeatCodes)
	if err != nil {
		switch {
		case errors.Is(err, ErrSeatAlreadyLocked), errors.Is(err, ErrSeatUnavailable):
			c.JSON(http.StatusConflict, gin.H{
				"error":   "seat_unavailable",
				"message": "One or more selected seats have just been taken. Please pick another seat.",
			})
			return
		default:
			c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to reserve seats"})
			return
		}
	}

	c.JSON(http.StatusCreated, res)
}

func (h *SeatHandler) ConfirmSeatCheckout(c *gin.Context) {
	reservationID := c.Param("reservationId")
	userID := c.GetString("user_id")
	idempotencyKey := c.GetHeader("Idempotency-Key")
	if idempotencyKey == "" {
		c.JSON(http.StatusBadRequest, gin.H{"error": "Idempotency-Key header is required"})
		return
	}

	var req confirmSeatCheckoutRequest
	if err := c.ShouldBindJSON(&req); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid checkout payload"})
		return
	}

	ctx, cancel := context.WithTimeout(c.Request.Context(), 5*time.Second)
	defer cancel()

	orderID, seats, err := h.svc.ConfirmCheckout(
		ctx, req.EventID, reservationID, userID, idempotencyKey, req.TotalCents,
	)
	if err != nil {
		if errors.Is(err, ErrReservationExpired) {
			c.JSON(http.StatusGone, gin.H{
				"error":   "reservation_expired",
				"message": "Your 10-minute seat hold has expired before checkout completed.",
			})
			return
		}
		c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to confirm seat checkout"})
		return
	}

	c.JSON(http.StatusOK, gin.H{
		"order_id":   orderID,
		"seat_codes": seats,
		"status":     "PAID",
	})
}
```

**Code Walkthrough (Service & Handler Flow):**
1. **`ReserveSeats` (Service)**: Executes the *Redis-first fail-fast + PostgreSQL authoritative commit* pipeline. Notice the detached `context.Background()` with a 2-second timeout when releasing Redis locks on DB failure: even if the caller's HTTP context was canceled mid-flight (`context.Canceled`), Redis lock cleanup still completes so seat `A1` is not stranded for 10 minutes.
2. **`max=6` Binding Cap in Gin**: Capping bookings at 6 seats per request is both an anti-scalping rule and a technical guardrail ensuring every Redis Lua script and PostgreSQL transaction touches a bounded, constant-latency set of keys and rows.
3. **Semantic HTTP Status Codes**: Losing a seat race returns **`409 Conflict`** so the frontend immediately refreshes the seat map and offers nearby seats; failing checkout after TTL expiry returns **`410 Gone`** so the UI directs the buyer to select fresh seats.

---

## 6. Pros and Cons (Trade-offs)

### Seat Locking Strategy Comparison

| Strategy | Mechanism | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **DB-Only (`SELECT ... FOR UPDATE` / Conditional Update)** | Every seat click goes straight to PostgreSQL Primary | Simple architecture; no Redis sync overhead | When thousands click seat `A1`, PostgreSQL connection pools quickly saturate on tuple lock waits |
| **Redis-Only Lock (No DB Hold State)** | Relies purely on `SET lock:seat:... NX PX` until payment | Ultra-low latency (< 2ms) | **Unsafe**: Redis restart/failover wipes active locks; vulnerable to double-booking when TTL expires mid-checkout |
| **Hybrid: Short Redis Mutex (5–10s) + DB 10-Min `RESERVED`** | Redis serializes only the brief write burst; DB tracks the 10-minute hold | Lower Redis memory footprint; natural DB-driven expiry re-claim | Subsequent clicks 15s later still reach PostgreSQL (though rejected quickly via index) |
| **Hybrid: 10-Min Redis Lock + DB 10-Min `RESERVED` (Recommended)** | Redis holds `lock:seat:{event_id}:{seat_code}` for 10 minutes + DB `seats.status = 'RESERVED'` + DB checkout validation | 99% of hot-seat contention fails fast in < 2ms in Redis; PostgreSQL guarantees 100% correctness as source of truth | Requires disciplined cleanup on early user cancellation or lazy re-claim |

### Pros of the Hybrid (Redis + PostgreSQL) Pattern
- **Balanced Read & Write Scalability**: Seat map reads scale horizontally via Redis Hash/Read Replicas, write spikes are filtered by Redis `SET NX PX`, and correctness is guaranteed by PostgreSQL ACID transactions.
- **Resilient Against Partial Infrastructure Failures**: Even if Redis loses keys during primary failover, PostgreSQL's conditional update blocks duplicate seat claims.
- **Structurally Deadlock-Free**: Sorting `seat_code` ascending eliminates circular waits on multi-seat bookings.

### Cons & Operational Costs
- **Brief Seat Map Staleness (1–3 Seconds)**: Buyers may still see seat `A1` rendered green 300ms after someone else locked it; the frontend must gracefully handle `409 Conflict` responses.
- **Redis Cluster Hash Slot Constraint**: To run multi-key Lua scripts (`acquireMultipleLocksLua`) on **Redis Cluster**, all seat keys for an event must share a hash tag `{event_id}` (e.g., `lock:seat:{evt-01}:A1` and `lock:seat:{evt-01}:A2`) so they map to the same hash slot.

---

## 7. When to Use vs When Not to Use

### When to Use
- **Numbered VIP Concerts, Cinemas, Theaters, Stadiums, & Transport**: Every ticket maps to a specific physical coordinate (`row`, `seat_code`) chosen interactively by the customer.
- **All-or-Nothing Multi-Seat Selections**: Groups want adjacent seats (`A1`, `A2`, `A3`); if `A2` is unavailable, `A1` and `A3` must not be partially booked.
- **High-Contention On-Sale Drops**: Thousands of users enter simultaneously and race for prime front-row or center-aisle seats in the opening seconds.

### When Not to Use
- **General Admission (Standing / Open-Floor Festivals)**: Do not pre-generate 5,000 numbered rows and lock them individually for non-assigned standing admission—use an atomic counter on `ticket_tiers.available_stock` (Chapters 03 & 04) for far better simplicity and throughput.
- **Very Low-Traffic Internal Tools (e.g., Small Office Desk/Room Booking)**: At 5–10 RPS peak traffic, PostgreSQL Conditional Updates + `UNIQUE` constraints alone are sufficient without adding Redis distributed lock operational overhead.
- **Indefinite Locks Without Expiration (No TTL)**: Never lock a seat without Redis `PX` and PostgreSQL `reserved_until`—a single user closing their browser tab would freeze the seat forever (*ghost hold*).

---

## 8. Key Metrics & Observability (Monitoring Dashboard)

1. **`seat_lock_acquire_total{result="acquired|conflict|error"}` (Counter)**:
   Tracks Redis seat lock acquisition vs conflict ratio. A spike in `conflict` at flash-sale launch is expected, whereas rising `error` indicates Redis connectivity failures or Redis Cluster `CROSSSLOT` misconfiguration.
2. **`seat_reserve_db_conflict_total` (Counter)**:
   Counts requests that passed Redis lock acquisition but were rejected by PostgreSQL's conditional update (`RowsAffected == 0`). Under healthy operation this should stay near **0**; spikes signal Redis lock drift, desynchronized TTLs, or a Redis failover event.
3. **`seat_checkout_expired_race_total` (Counter)**:
   Counts checkouts rejected with `ErrReservationExpired` (`reserved_until <= NOW()` or seat already re-claimed). Helps tune whether the 10-minute hold window is sufficient for slower payment methods (e.g., 3DS / bank transfer).
4. **`seat_multilock_deadlock_total` (Counter)**:
   Tracks PostgreSQL `SQLSTATE 40P01` (*deadlock detected*) errors on `seats` transactions. Strict production target: **0** thanks to ascending `seat_code` sorting.
5. **`seat_map_cache_stale_conflict_ratio` (Gauge / Derived Ratio)**:
   Ratio of `409 Conflict` responses to total seat reservation attempts. If it remains elevated (> 40% outside launch bursts), shorten the seat map cache TTL or push deltas via WebSocket/SSE.
6. **`seat_hold_reclaimed_total{source="lazy|sweeper"}` (Counter)**:
   Measures how many expired holds return to `AVAILABLE` via lazy SQL re-claim versus the background sweeper / delayed RabbitMQ worker (Chapter 07).

---

## 9. Real-World Failure Scenarios & Edge Cases

### Scenario 1: Redis Primary Failover Mid-Sale
- **Failure**: The Redis Primary crashes and Sentinel promotes a Replica lagging 120ms behind async replication. 45 newly written `lock:seat:evt1:*` keys disappear on the promoted Primary.
- **What Breaks with Redis-Only Locking**: All 45 VIP seats held by User A can immediately be re-locked by User B in Redis, causing 45 double-booked seats.
- **Architectural Mitigation**: When User B passes the new Redis primary and hits PostgreSQL, `UPDATE seats ... WHERE id = $1 AND (status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW()))` detects that the row is `RESERVED` with `reserved_until > NOW()` for User A. PostgreSQL returns `RowsAffected == 0`, User B cleanly receives `409 Conflict`, and zero double-bookings occur.

### Scenario 2: Lock Expiration Right as Payment Completes
- **Failure**: User A selects `A1` at `10:00:00` (`reserved_until = 10:10:00`). User A submits card 3DS OTP at `10:09:58`, but the Payment Gateway success callback arrives at `10:10:04`. Meanwhile, at `10:10:02`, User B legitimately re-claimed seat `A1`.
- **Architectural Mitigation**:
  1. **Payment Cutoff Buffer**: Close checkout initiation slightly earlier than the underlying seat TTL (e.g., UI & API stop accepting new payment attempts at `09:30` while DB/Redis hold expires at `10:00`) to shrink the race window.
  2. **Authoritative Guard + Auto-Refund**: If User A's late payment webhook still arrives after `A1` belongs to User B, `ConfirmSeatCheckoutTX` rejects the seat transition (`ErrReservationExpired`) and triggers an automated refund / reconciliation workflow (covered in Chapters 08 & 10) instead of issuing duplicate tickets for `A1`.

### Scenario 3: Scalper Bots Hoarding Seat Locks Without Paying (*Seat Hoarding*)
- **Failure**: 50 bot accounts repeatedly lock 6 prime seats every 10 minutes to make the venue appear sold out to genuine fans, letting holds expire without paying.
- **Architectural Mitigation**:
  - The partial unique index `uq_reservations_active_user_event` limits each account to 1 active reservation per event.
  - Apply per-`user_id` and IP rate limits on `/seats/reserve` (e.g., max 3 reservation creations per 15 minutes) plus progressive cooldown penalties for accounts that repeatedly abandon holds without checkout.

### Scenario 4: Orphaned Redis Lock After Pod Crash Between Redis Acquire and DB Commit
- **Failure**: A Go pod acquires `SET lock:seat:evt1:A1 ... NX PX 600000`, then gets OOMKilled 2ms later before opening the PostgreSQL transaction.
- **Impact**: PostgreSQL still shows seat `A1` as `AVAILABLE`, but Redis blocks every buyer for 10 full minutes (*orphan lock*).
- **Architectural Mitigation**: Use **two-phase lock TTL**: acquire the initial Redis lock with a short TTL (`PX 15000` / 15 seconds) prior to opening the DB transaction, then atomically extend it (`PEXPIRE 600000` via an owner-checked Lua script) only after PostgreSQL `COMMIT` succeeds. If the pod dies before DB commit, the orphan lock heals automatically in 15 seconds instead of 10 minutes.

---

## 10. Production Gotchas

1. **Calling Plain `DEL lock:seat:...` Without a Lua Owner Check**:
   If Pod-1 stalls in a long pause and runs `DEL lock:seat:evt1:A1` after its TTL already expired, it deletes User B's active lock.  
   *Mitigation*: Always store `<user_id>:<uuid>` as the lock value and release exclusively via Lua compare-and-delete (`GET == ARGV[1] then DEL`).
2. **Omitting Hash Tags `{event_id}` in Multi-Key Lua on Redis Cluster**:
   A Lua script touching `lock:seat:evt1:A1` and `lock:seat:evt1:A2` fails with `CROSSSLOT Keys in request don't hash to the same slot` on Redis Cluster unless hash tags are present.  
   *Mitigation*: Wrap `event_id` in braces for cluster deployments: `lock:seat:{evt1}:A1` and `lock:seat:{evt1}:A2`.
3. **Iterating Over Unsorted Client-Provided `seat_codes`**:
   Web/mobile clients send arrays in click order (`["A2", "A1"]` vs `["A1", "A2"]`). Passing raw order to SQL triggers PostgreSQL deadlocks under multi-seat concurrency.  
   *Mitigation*: Always deduplicate and `sort.Strings(seatCodes)` on the backend before acquiring Redis locks or executing SQL updates.
4. **Relying Exclusively on a Background Sweeper to Free Expired Seats**:
   If a cron sweeper runs every 60 seconds, seats expiring at `10:10:00` remain unbookable until `10:11:00`.  
   *Mitigation*: Support *lazy re-claim* directly inside the SQL predicate `WHERE id = $1 AND (status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW()))` alongside the background sweeper/delayed queue that marks `reservations` as `EXPIRED` and refreshes the seat map cache.
5. **Projecting Raw `seats.status` in Seat Map Queries Without Checking `reserved_until`**:
   Returning raw `status` displays expired seats as grayed-out `RESERVED` until the sweeper catches up.  
   *Mitigation*: Compute effective availability when reading from PostgreSQL: `CASE WHEN status = 'RESERVED' AND reserved_until < NOW() THEN 'AVAILABLE' ELSE status END`.
6. **Skipping the Confirmed Seat Count Assertion During Checkout (`len(confirmedCodes) != expectedQty`)**:
   In a 2-seat booking (`A1`, `A2`), if only 1 row matches the checkout `UPDATE ... RETURNING seat_code`, omitting the exact-count check creates a fully paid order for a partial seat set.  
   *Mitigation*: Always verify `len(confirmedCodes) == expectedQty` inside the checkout transaction and `ROLLBACK` immediately on mismatch.

---

## 11. Key Takeaways

1. **Numbered Seats Are Non-Fungible Entities**: Unlike aggregate *General Admission* stock counters, concurrent clicks on seat `A1` by User A and User B require per-seat locking (`event_id`, `seat_code`) and strict separation between advisory seat map reads (cache/replica) and authoritative lock writes.
2. **Defense in Depth (Redis + PostgreSQL)**: Use Redis `SET lock:seat:{event_id}:{seat_code} <user_id>:<token> NX PX` (with Lua safe release) to reject 99% of hot-seat contention fail-fast in < 2ms, while PostgreSQL (`UNIQUE (event_id, seat_code)`, partial unique indexes, and conditional updates checking `status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW())`) serves as the final source of truth.
3. **Eliminate Multi-Seat Deadlocks Structurally**: Always deduplicate and sort `seat_code` ascending on the backend before acquiring Redis locks or updating PostgreSQL rows, and keep multi-seat reservations strictly all-or-nothing.
4. **Close the Checkout Expiry Race in PostgreSQL**: Never rely solely on Redis during payment confirmation; always re-verify `reserved_by = $user_id AND status = 'RESERVED' AND reserved_until > NOW()` and assert the exact confirmed seat count inside an ACID transaction before flipping seats to `PAID`.
5. **Interview Takeaway**: *"When User A and User B select seat `A1` in the exact same millisecond, I front the write path with an atomic Redis lock (`SET lock:seat:{event_id}:A1 <user>:<token> NX PX` plus Lua compare-and-delete) so losing requests fail fast with `409 Conflict` in 1–2ms without touching the database. The winner then executes an authoritative PostgreSQL transaction using a conditional update (`WHERE status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW())`) backed by `UNIQUE (event_id, seat_code)`. For multi-seat bookings (`[A2, A1]` vs `[A1, A2]`), I always sort `seat_code` ascending prior to locking to guarantee zero deadlocks, and at checkout I re-verify seat ownership and `reserved_until > NOW()` inside PostgreSQL so an expired Redis lock can never cause a double-booking."*

---

**Chapter Navigation:**
- Previous Chapter: [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.en.md)
- Next Chapter: [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
