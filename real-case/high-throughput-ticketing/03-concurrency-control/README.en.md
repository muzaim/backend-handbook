# 03. Concurrency Control & Race Conditions in Ticketing Systems

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

During a **5,000-ticket concert sale** contested by **100,000 concurrent users**, the **VIP-FRONT** tier is down to its **last remaining ticket** (`available_stock = 1`) in the PostgreSQL `ticket_tiers` table. Within the exact same millisecond, 50 users across multiple stateless Go API pods click **"Reserve Ticket"** simultaneously for `quantity = 1`.

If the backend implements inventory deduction with a naive Read-Modify-Write sequence without concurrency control:

```sql
-- 1. Read current stock
SELECT available_stock FROM ticket_tiers WHERE id = $1;

-- 2. Validate in Go memory:
--    if availableStock < qty { return ErrOutOfStock }
--    newStock := availableStock - qty  --> 1 - 1 = 0

-- 3. Overwrite stock and create a reservation
UPDATE ticket_tiers SET available_stock = $1, updated_at = NOW() WHERE id = $2;
INSERT INTO reservations (event_id, tier_id, user_id, quantity, status) VALUES (...);
```

What breaks in production within milliseconds:
- 18 concurrent requests read the exact same snapshot (`available_stock = 1`) before any transaction commits.
- All 18 Go goroutines compute `newStock = 1 - 1 = 0` and execute `UPDATE ticket_tiers SET available_stock = 0`.
- Even a table-level `CHECK (available_stock >= 0)` constraint **cannot stop this bug** in the naive code above, because every transaction writes `0` (never `-1`). Each transaction silently overwrites the previous write (**Lost Update**) and proceeds to execute `INSERT INTO reservations`.
- The final database state is catastrophic: `available_stock` sits at `0`, yet the `reservations` table holds **18 active reservations** for 1 physical seat (**Overselling**).

**Solution with Concurrency Control:**
Use PostgreSQL ACID transactions combined with an explicit concurrency control pattern—**Atomic Conditional Update**, **Pessimistic Locking (`SELECT ... FOR UPDATE`)**, or **Optimistic Locking (`version` CAS)**—so that when 50 users race for the last ticket simultaneously, **exactly 1 user wins** and the other 49 receive a clean `ErrOutOfStock` rejection.

---

## 2. What Is It and What Is It For?

Building an overselling-proof ticketing backend requires precision around five foundational concepts:

### A. Concurrency vs Race Condition
- **Concurrency** is the system's ability to handle multiple overlapping requests or transactions simultaneously—both across thousands of goroutines inside one Go pod and across dozens of horizontally scaled pods behind a Load Balancer.
- **Race Condition** is a correctness defect where the final outcome depends on non-deterministic execution timing (*interleaving*) across concurrent operations mutating shared state such as `available_stock`.

### B. Lost Update and Overselling
- **Lost Update** occurs when Transaction A and Transaction B both read the same initial value (`available_stock = 10`), compute new values independently in application memory, and write them back to the database. The second write overwrites the first, causing the first mutation to vanish.
- **Overselling** is the direct business failure resulting from race conditions and lost updates in inventory or ticketing platforms: total reserved/sold tickets (`SUM(quantity)` across `reservations` / `orders`) exceed physical `total_stock`.

### C. Database Transactions (ACID)
A database transaction groups multiple SQL operations (such as deducting `ticket_tiers.available_stock`, inserting into `reservations`, and later creating `orders`) into a single unit of work with **ACID** guarantees:
1. **Atomicity (*All-or-Nothing*)**: Every statement in the transaction succeeds together (`COMMIT`) or rolls back together (`ROLLBACK`). Stock can never be deducted without creating a reservation, and a reservation can never be created if stock deduction fails.
2. **Consistency**: Every committed transaction transitions the database from one valid state to another while enforcing all schema constraints (`CHECK (available_stock >= 0)`, `FOREIGN KEY`, `UNIQUE`).
3. **Isolation**: Concurrent transactions do not corrupt one another's intermediate state, governed by the configured transaction isolation level.
4. **Durability**: Once `COMMIT` succeeds and is flushed to PostgreSQL's Write-Ahead Log (WAL), the reservation survives even an immediate power or server crash.

### D. Dirty Reads and SQL Transaction Isolation Levels
A **Dirty Read** occurs when Transaction B reads uncommitted modifications made by Transaction A **before Transaction A commits**. If Transaction A subsequently rolls back, Transaction B has made business decisions based on phantom data that never existed.

The SQL standard defines 4 transaction isolation levels:

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | PostgreSQL Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Possible (per SQL standard) | Possible | Possible | **PostgreSQL never allows Dirty Reads**: requesting `Read Uncommitted` behaves identically to `Read Committed`. |
| **Read Committed** *(PostgreSQL Default)* | Prevented | Possible | Possible | Each `SELECT` sees a fresh snapshot of data committed as of the start of that statement. **Still vulnerable to Lost Updates** when using unlocked `SELECT` followed by `UPDATE`! |
| **Repeatable Read** | Prevented | Prevented | Prevented (PostgreSQL Snapshot Isolation) | A transaction sees one consistent snapshot from its first query. If two concurrent transactions update the same row, PostgreSQL aborts one with SQLSTATE `40001` (*could not serialize access due to concurrent update*). |
| **Serializable** | Prevented | Prevented | Prevented | Strictest isolation (Serializable Snapshot Isolation / SSI). Prevents all anomalies including write skew, at higher runtime overhead and requiring retry handling for SQLSTATE `40001`. |

> **Critical PostgreSQL Fact:** Because PostgreSQL defaults to `Read Committed`, simply wrapping `SELECT` followed by `UPDATE` inside `BEGIN ... COMMIT` **does NOT prevent Lost Updates or Overselling**. You still need **Row-Level Locking**, **Optimistic Locking**, or an **Atomic Conditional Update**.

### E. Four Core Concurrency Control Mechanisms
1. **PostgreSQL Row-Level Locking & Pessimistic Locking (`SELECT ... FOR UPDATE`)**: Exclusively locks the target `ticket_tiers` row from read until `COMMIT`/`ROLLBACK`, forcing concurrent transactions on the same row to wait in queue.
2. **Optimistic Locking (`version` Column CAS + Bounded Retry)**: Reads without taking a row lock; embeds `WHERE id = $2 AND version = $3` on `UPDATE` while incrementing `version = version + 1`. When `RowsAffected == 0`, the application detects a conflict and performs a bounded retry.
3. **Atomic Operations (Atomic Conditional Update)**: Combines predicate validation and stock deduction into a single atomic `UPDATE` statement (`WHERE id = $2 AND available_stock >= $1 RETURNING available_stock`).
4. **Deadlock Prevention**: Eliminates circular wait cycles across multi-row transactions via deterministic **consistent lock ordering**, explicit `lock_timeout`, and ultra-short transactions.

> For broader foundational coverage outside the ticketing domain, see [Database Concurrency Control](../../../performance-and-data/database-concurrency-control/README.en.md) and [Distributed Locking](../../../resilience-and-fault-tolerance/distributed-locking/README.en.md).

---

## 3. Why Is It Needed at High Throughput?

Under extreme burst load—**100,000 concurrent users competing for 5,000 concert tickets**:

1. **Zero Tolerance for Overselling**: Selling 5,012 tickets for 5,000 physical seats is not a minor glitch—it causes direct financial losses (mass refunds and compensation), promoter trust breakdown, and consumer-protection penalties.
2. **Horizontal Stateless Scale-Out Breaks In-Memory Mutexes**: Go's `sync.Mutex` only coordinates goroutines inside **one single container/pod**. Once the API scales out to 20 pods behind Nginx, only a shared coordination layer (PostgreSQL concurrency control and Redis locks) can serialize access across pods.
3. **The Database Is the Authoritative Consistency Boundary (*Defense in Depth*)**: Even when Chapters 04 and 05 add Redis atomic pre-checks and a virtual waiting room in front of the API to absorb 100,000 users, Redis is in-memory and can undergo failover or cache drift. PostgreSQL concurrency control paired with `CHECK (available_stock >= 0)` guarantees 100% inventory integrity as the final source of truth.
4. **Preventing Connection Pool Collapse**: On a hot row like a popular `ticket_tiers` record, choosing the wrong locking strategy (such as holding `SELECT ... FOR UPDATE` too long) exhausts the entire PgBouncer/PostgreSQL connection pool within seconds. Understanding the trade-offs between Atomic Update, Pessimistic Locking, and Optimistic Locking keeps p99 latency low while guaranteeing zero overselling.

---

## 4. How It Works

### A. Anatomy of a Race Condition & Lost Update (Naive Code on the Last Ticket)

```
Time    User A (Pod 1)                       User B (Pod 2)                       DB ticket_tiers
-----   ----------------------------------   ----------------------------------   ------------------
 t1     BEGIN                                BEGIN                                available_stock=1
 t2     SELECT available_stock -> 1                                               available_stock=1
 t3                                          SELECT available_stock -> 1          available_stock=1
 t4     Go check: 1 >= 1 (PASS)              Go check: 1 >= 1 (PASS)              available_stock=1
 t5     UPDATE SET available_stock = 0                                            available_stock=0
 t6     INSERT INTO reservations (User A)                                         [Resv A created]
 t7     COMMIT                                                                    available_stock=0
 t8                                          UPDATE SET available_stock = 0       available_stock=0  <-- LOST UPDATE!
 t9                                          INSERT INTO reservations (User B)    [Resv B created!]
 t10                                         COMMIT                               OVERSELLING (2 > 1)!
```

### B. Pessimistic Locking (`SELECT ... FOR UPDATE`)

```
Time    User A (Pod 1)                       User B (Pod 2)                       DB Row Lock (Tier 1)
-----   ----------------------------------   ----------------------------------   -----------------------
 t1     BEGIN; SET LOCAL lock_timeout='2s'   BEGIN; SET LOCAL lock_timeout='2s'   [UNLOCKED]
 t2     SELECT available_stock ... FOR UPDATE                                     [LOCKED by User A]
 t3                                          SELECT available_stock ... FOR UPDATE[BLOCKED waiting A...]
 t4     available_stock = 1 >= 1 (PASS)                   |                       [LOCKED by User A]
 t5     UPDATE available_stock = 0                        |                       [LOCKED by User A]
 t6     INSERT INTO reservations (User A)                 |                       [LOCKED by User A]
 t7     COMMIT                                            v                       [UNLOCKED -> User B]
 t8                                          [Row Lock ACQUIRED!]                 [LOCKED by User B]
 t9                                          available_stock = 0 < 1 (FAIL!)      [LOCKED by User B]
 t10                                         ROLLBACK -> return ErrOutOfStock     [UNLOCKED]
```

### C. Optimistic Locking (`version` CAS + Bounded Retry)

```
Time    User A (Pod 1)                       User B (Pod 2)                       DB ticket_tiers
-----   ----------------------------------   ----------------------------------   -------------------------
 t1     SELECT available_stock, version      SELECT available_stock, version      stock=1, version=42
        -> (1, 42)                           -> (1, 42)
 t2     UPDATE SET available_stock=stock-1,                                       stock=0, version=43
               version=version+1
        WHERE id=$2 AND version=42
          AND available_stock >= 1
        --> RowsAffected = 1 (WINNER!)
 t3                                          UPDATE SET available_stock=stock-1,  stock=0, version=43
                                                    version=version+1
                                             WHERE id=$2 AND version=42
                                               AND available_stock >= 1
                                             --> RowsAffected = 0 (CONFLICT!)
 t4                                          Retry attempt 2: SELECT -> (0, 43)   stock=0, version=43
                                             available_stock < 1 -> ErrOutOfStock
```

### D. Atomic Conditional Update (Single Statement)

```
User A (qty=1)                    User B (qty=1)
      |                                 |
      v                                 v
+-----------------------------------------------------------------------------+
| PostgreSQL Engine (Internal Exclusive Tuple Lock During Statement Execution)|
|                                                                             |
|  UPDATE ticket_tiers                                                        |
|  SET available_stock = available_stock - $1, updated_at = NOW()             |
|  WHERE id = $2 AND available_stock >= $1                                    |
|  RETURNING available_stock;                                                 |
|                                                                             |
|  1. User A evaluates row: available_stock=1 >= 1 -> becomes 0 (1 row)       |
|  2. User B re-evaluates committed row: available_stock=0 >= 1 -> FALSE      |
|     --> 0 rows returned (sql.ErrNoRows) -> application rolls back cleanly   |
|         and returns ErrOutOfStock!                                          |
+-----------------------------------------------------------------------------+
```

### E. Deadlock Anatomy & Prevention via Consistent Lock Ordering

```
DEADLOCK SCENARIO (Inconsistent Lock Ordering):
  Transaction A (buy Tier-1 + Tier-2)        Transaction B (buy Tier-2 + Tier-1)
  ----------------------------------         ----------------------------------
  1. LOCK Tier-1  [OK]                       1. LOCK Tier-2  [OK]
  2. Request Tier-2 [WAITING for B...]       2. Request Tier-1 [WAITING for A...]
              \                                    /
               +-------> CIRCULAR WAIT! <---------+
               PostgreSQL deadlock detector aborts one
               transaction with SQLSTATE 40P01

SOLUTION (Consistent Lock Ordering - Sort IDs Ascending):
  Transaction A: sort([Tier-1, Tier-2]) -> LOCK Tier-1 then Tier-2
  Transaction B: sort([Tier-2, Tier-1]) -> LOCK Tier-1 then Tier-2
  Outcome: Transaction B waits cleanly at Tier-1 until A commits -> NO CYCLE POSSIBLE!
```

---

## 5. Core Implementation Logic

All implementations below operate on the canonical ticketing PostgreSQL schema:

```sql
CREATE TABLE ticket_tiers (
    id              UUID PRIMARY KEY,
    event_id        UUID NOT NULL,
    name            TEXT NOT NULL,
    price_cents     BIGINT NOT NULL CHECK (price_cents >= 0),
    total_stock     INT NOT NULL CHECK (total_stock >= 0),
    available_stock INT NOT NULL CHECK (available_stock >= 0),
    version         INT NOT NULL DEFAULT 1,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE reservations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id   UUID NOT NULL,
    tier_id    UUID NOT NULL REFERENCES ticket_tiers(id),
    user_id    UUID NOT NULL,
    quantity   INT NOT NULL CHECK (quantity > 0),
    status     TEXT NOT NULL CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '10 minutes'),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID NOT NULL,
    total_cents     BIGINT NOT NULL CHECK (total_cents >= 0),
    status          TEXT NOT NULL,
    idempotency_key TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, idempotency_key)
);
```

**Schema Walkthrough:**
1. `ticket_tiers` tracks `available_stock` guarded by `CHECK (available_stock >= 0)` as a structural safety net, plus a `version` column for Optimistic Locking.
2. `reservations` stores 10-minute temporary holds (`expires_at = NOW() + INTERVAL '10 minutes'`) with status `ACTIVE` before checkout completes into `orders`.
3. `orders` enforces a 1-to-1 relationship with reservations (`UNIQUE (reservation_id)`) and prevents duplicate charges (`UNIQUE (user_id, idempotency_key)`), explored further in Chapter 08.

### 1. Naive Race-Condition Code (Anti-Pattern)

```go
package ticketing

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"time"
)

var (
	ErrOutOfStock = errors.New("ticket tier is out of stock")
	ErrConflict   = errors.New("concurrent update conflict, please retry")
)

type ReserveInput struct {
	EventID  string
	TierID   string
	UserID   string
	Quantity int
}

// ReserveNaive is an ANTI-PATTERN: vulnerable to Lost Updates and Overselling!
func ReserveNaive(ctx context.Context, db *sql.DB, in ReserveInput) (string, error) {
	tx, err := db.BeginTx(ctx, nil) // PostgreSQL default: Read Committed
	if err != nil {
		return "", fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Read stock without taking any row lock
	var availableStock int
	err = tx.QueryRowContext(ctx, `
		SELECT available_stock
		FROM ticket_tiers
		WHERE id = $1
	`, in.TierID).Scan(&availableStock)
	if err != nil {
		return "", fmt.Errorf("select stock: %w", err)
	}

	if availableStock < in.Quantity {
		return "", ErrOutOfStock
	}

	// Simulate 5ms of application validation work, widening the race window
	time.Sleep(5 * time.Millisecond)

	// 2. Write absolute value computed in Go memory -> overwrites concurrent writes (Lost Update!)
	newStock := availableStock - in.Quantity
	if _, err := tx.ExecContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = $1, updated_at = NOW()
		WHERE id = $2
	`, newStock, in.TierID); err != nil {
		return "", fmt.Errorf("update stock: %w", err)
	}

	// 3. Insert reservation even though another transaction already claimed the ticket
	var reservationID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		RETURNING id
	`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&reservationID)
	if err != nil {
		return "", fmt.Errorf("insert reservation: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return "", fmt.Errorf("commit: %w", err)
	}
	return reservationID, nil
}
```

**Code Walkthrough & Why It Fails:**
1. `db.BeginTx(ctx, nil)` starts a transaction using PostgreSQL's default `Read Committed` isolation level.
2. Multiple goroutines execute `SELECT available_stock` simultaneously and all observe `1`.
3. Every goroutine passes `if availableStock < in.Quantity`, computes `newStock = 0`, and issues `SET available_stock = 0`.
4. PostgreSQL executes each `UPDATE` in turn—each overwriting `0` with `0` without violating `CHECK (available_stock >= 0)`—so every competing goroutine inserts a row into `reservations` and commits, causing **overselling**.

### 2. Solution A: Pessimistic Locking (`SELECT ... FOR UPDATE`) + Deadlock Prevention

```go
package ticketing

import (
	"context"
	"database/sql"
	"fmt"
	"sort"
)

// ReservePessimistic exclusively locks the target tier row with a bounded lock_timeout
func ReservePessimistic(ctx context.Context, db *sql.DB, in ReserveInput) (string, error) {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return "", fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Bound lock wait duration so contention cannot stall the connection pool indefinitely
	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return "", fmt.Errorf("set lock_timeout: %w", err)
	}

	// 2. Acquire an exclusive row lock held until COMMIT or ROLLBACK
	var availableStock int
	err = tx.QueryRowContext(ctx, `
		SELECT available_stock
		FROM ticket_tiers
		WHERE id = $1
		FOR UPDATE
	`, in.TierID).Scan(&availableStock)
	if err != nil {
		return "", fmt.Errorf("lock tier row: %w", err)
	}

	// 3. Validate stock against guaranteed latest committed state
	if availableStock < in.Quantity {
		return "", ErrOutOfStock
	}

	// 4. Perform relative stock deduction while holding the lock
	if _, err := tx.ExecContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    updated_at = NOW()
		WHERE id = $2
	`, in.Quantity, in.TierID); err != nil {
		return "", fmt.Errorf("deduct stock: %w", err)
	}

	// 5. Create the 10-minute ACTIVE reservation atomically inside the same transaction
	var reservationID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		RETURNING id
	`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&reservationID)
	if err != nil {
		return "", fmt.Errorf("insert reservation: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return "", fmt.Errorf("commit: %w", err)
	}
	return reservationID, nil
}

// ReserveBundleConsistentOrdering prevents deadlocks when locking multiple tiers in one TX
func ReserveBundleConsistentOrdering(ctx context.Context, db *sql.DB, eventID, userID string, items map[string]int) error {
	// Sort all tier IDs deterministically (ascending) before acquiring any row lock
	tierIDs := make([]string, 0, len(items))
	for id := range items {
		tierIDs = append(tierIDs, id)
	}
	sort.Strings(tierIDs)

	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return fmt.Errorf("set lock_timeout: %w", err)
	}

	for _, tierID := range tierIDs {
		qty := items[tierID]
		var availableStock int
		if err := tx.QueryRowContext(ctx, `
			SELECT available_stock FROM ticket_tiers WHERE id = $1 FOR UPDATE
		`, tierID).Scan(&availableStock); err != nil {
			return fmt.Errorf("lock tier %s: %w", tierID, err)
		}
		if availableStock < qty {
			return ErrOutOfStock
		}
		if _, err := tx.ExecContext(ctx, `
			UPDATE ticket_tiers
			SET available_stock = available_stock - $1, updated_at = NOW()
			WHERE id = $2
		`, qty, tierID); err != nil {
			return fmt.Errorf("deduct tier %s: %w", tierID, err)
		}
		if _, err := tx.ExecContext(ctx, `
			INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
			VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		`, eventID, tierID, userID, qty); err != nil {
			return fmt.Errorf("insert reservation %s: %w", tierID, err)
		}
	}

	return tx.Commit()
}
```

**Code Walkthrough (Pessimistic Locking):**
1. `SET LOCAL lock_timeout = '2s'` scopes the timeout strictly to the active transaction; if a row lock is unavailable for more than 2 seconds, PostgreSQL fails fast instead of hanging connections indefinitely.
2. `SELECT available_stock FROM ticket_tiers WHERE id = $1 FOR UPDATE` acquires an exclusive row-level lock on the target tier. Any concurrent transaction targeting the same `id` blocks until the lock holder commits or rolls back.
3. Once the first transaction commits (`available_stock` becomes `0`), the queued second transaction wakes up, reads the fresh value `0`, returns `ErrOutOfStock`, and cleans up via `defer tx.Rollback()`.
4. In `ReserveBundleConsistentOrdering`, `sort.Strings(tierIDs)` ensures every multi-tier checkout acquires row locks in the exact same order, making circular deadlock cycles structurally impossible.

### 3. Solution B: Optimistic Locking (`version` CAS + Bounded Retry)

```go
package ticketing

import (
	"context"
	"database/sql"
	"fmt"
	"math/rand/v2"
	"time"
)

// ReserveOptimistic uses Compare-And-Swap (CAS) on the version column with bounded jittered retries
func ReserveOptimistic(ctx context.Context, db *sql.DB, in ReserveInput, maxRetries int) (string, error) {
	for attempt := 1; attempt <= maxRetries; attempt++ {
		tx, err := db.BeginTx(ctx, nil)
		if err != nil {
			return "", fmt.Errorf("begin tx: %w", err)
		}

		// 1. Read current stock and version without acquiring a row lock
		var availableStock, version int
		err = tx.QueryRowContext(ctx, `
			SELECT available_stock, version
			FROM ticket_tiers
			WHERE id = $1
		`, in.TierID).Scan(&availableStock, &version)
		if err != nil {
			tx.Rollback()
			return "", fmt.Errorf("select tier: %w", err)
		}

		if availableStock < in.Quantity {
			tx.Rollback()
			return "", ErrOutOfStock
		}

		// 2. Compare-And-Swap: update succeeds only if version is unchanged and stock suffices
		res, err := tx.ExecContext(ctx, `
			UPDATE ticket_tiers
			SET available_stock = available_stock - $1,
			    version = version + 1,
			    updated_at = NOW()
			WHERE id = $2
			  AND version = $3
			  AND available_stock >= $1
		`, in.Quantity, in.TierID, version)
		if err != nil {
			tx.Rollback()
			return "", fmt.Errorf("optimistic update: %w", err)
		}

		affected, err := res.RowsAffected()
		if err != nil {
			tx.Rollback()
			return "", err
		}

		if affected == 1 {
			// CAS succeeded -> insert reservation and commit atomically
			var reservationID string
			err = tx.QueryRowContext(ctx, `
				INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
				VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
				RETURNING id
			`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&reservationID)
			if err != nil {
				tx.Rollback()
				return "", fmt.Errorf("insert reservation: %w", err)
			}
			if err := tx.Commit(); err != nil {
				return "", fmt.Errorf("commit: %w", err)
			}
			return reservationID, nil
		}

		// affected == 0: another transaction updated the row -> rollback & retry with jitter
		tx.Rollback()
		backoff := time.Duration(attempt*10+rand.IntN(15)) * time.Millisecond
		select {
		case <-ctx.Done():
			return "", ctx.Err()
		case <-time.After(backoff):
		}
	}

	return "", ErrConflict
}
```

**Code Walkthrough (Optimistic Locking):**
1. Reading `available_stock, version` takes no row lock, allowing concurrent reads to proceed freely.
2. The `UPDATE` predicate `WHERE id = $2 AND version = $3 AND available_stock >= $1` guarantees that at most **one** transaction matching that `version` succeeds and increments `version = version + 1`.
3. Losing transactions observe `affected == 0`, immediately call `tx.Rollback()`, pause with a short randomized backoff (jitter reduces synchronized retry storms), and re-read fresh state up to `maxRetries`.
4. On the subsequent attempt, if `availableStock` is now `0`, the early check returns `ErrOutOfStock` immediately without executing another `UPDATE`.

### 4. Solution C: Atomic Conditional Update (Primary Recommendation for Stock Deduction)

```go
package ticketing

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
)

// ReserveAtomic performs a single-statement conditional deduction + reservation insert in a minimal TX
func ReserveAtomic(ctx context.Context, db *sql.DB, in ReserveInput) (string, int, error) {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return "", 0, fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Atomic conditional update: check stock and decrement in one atomic SQL statement
	var remainingStock int
	err = tx.QueryRowContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    version = version + 1,
		    updated_at = NOW()
		WHERE id = $2
		  AND available_stock >= $1
		RETURNING available_stock
	`, in.Quantity, in.TierID).Scan(&remainingStock)
	if errors.Is(err, sql.ErrNoRows) {
		// No row matched (tier missing or available_stock < quantity)
		return "", 0, ErrOutOfStock
	}
	if err != nil {
		return "", 0, fmt.Errorf("atomic stock update: %w", err)
	}

	// 2. Insert the active reservation inside the same atomic transaction
	var reservationID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		RETURNING id
	`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&reservationID)
	if err != nil {
		return "", 0, fmt.Errorf("insert reservation: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return "", 0, fmt.Errorf("commit: %w", err)
	}
	return reservationID, remainingStock, nil
}
```

**Code Walkthrough (Atomic Conditional Update):**
1. PostgreSQL executes `UPDATE ticket_tiers SET available_stock = available_stock - $1 ... WHERE id = $2 AND available_stock >= $1 RETURNING available_stock` by acquiring an internal row-level lock only while evaluating and applying the statement.
2. Under `Read Committed`, if two concurrent `UPDATE` statements hit the same row, the second waits for the first to commit and PostgreSQL automatically **re-evaluates `WHERE available_stock >= $1`** against the newly committed tuple (PostgreSQL's *EvalPlanQual* mechanism).
3. Once the first transaction reduces `available_stock` from `1` to `0`, the re-evaluation for the second transaction evaluates to `FALSE`, returning `sql.ErrNoRows`, which maps cleanly to `ErrOutOfStock`.
4. Keeping `UPDATE` and `INSERT INTO reservations` inside one minimal transaction guarantees full Atomicity: if the reservation insert fails, `defer tx.Rollback()` restores the deducted stock automatically.

### 5. Multi-User Go Simulation: 50 Goroutines Racing for the Last Ticket

The following simulation program pits **50 concurrent goroutines** against **1 remaining ticket** (`available_stock = 1`) using `sync.WaitGroup` and a barrier channel (`startCh`) so every goroutine hits PostgreSQL on the exact same millisecond:

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"log"
	"sync"
	"sync/atomic"
	"time"

	_ "github.com/lib/pq"
	"ticketing/internal/ticketing"
)

type reserveFunc func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error

func runLastTicketRace(db *sql.DB, label string, eventID, tierID string, users int, fn reserveFunc) {
	ctx := context.Background()

	// Reset inventory to exactly 1 remaining ticket and clear previous test reservations
	if _, err := db.ExecContext(ctx, `DELETE FROM reservations WHERE tier_id = $1`, tierID); err != nil {
		log.Fatalf("[%s] reset reservations: %v", label, err)
	}
	if _, err := db.ExecContext(ctx, `
		UPDATE ticket_tiers SET available_stock = 1, version = 1, updated_at = NOW() WHERE id = $1
	`, tierID); err != nil {
		log.Fatalf("[%s] reset tier stock: %v", label, err)
	}

	var (
		wg         sync.WaitGroup
		startCh    = make(chan struct{})
		winners    atomic.Int64
		outOfStock atomic.Int64
		conflicts  atomic.Int64
		otherErrs  atomic.Int64
	)

	for i := 0; i < users; i++ {
		wg.Add(1)
		userID := fmt.Sprintf("00000000-0000-0000-0000-%012d", i+1)

		go func(uid string) {
			defer wg.Done()

			// Wait at the starting barrier so all 50 goroutines fire simultaneously
			<-startCh

			reqCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
			defer cancel()

			err := fn(reqCtx, db, ticketing.ReserveInput{
				EventID:  eventID,
				TierID:   tierID,
				UserID:   uid,
				Quantity: 1,
			})
			switch {
			case err == nil:
				winners.Add(1)
			case errors.Is(err, ticketing.ErrOutOfStock):
				outOfStock.Add(1)
			case errors.Is(err, ticketing.ErrConflict):
				conflicts.Add(1)
			default:
				otherErrs.Add(1)
			}
		}(userID)
	}

	// Release all 50 goroutines at once
	close(startCh)
	wg.Wait()

	// Verify authoritative state directly in PostgreSQL after all goroutines finish
	var finalStock, reservationCount int
	_ = db.QueryRowContext(ctx, `SELECT available_stock FROM ticket_tiers WHERE id = $1`, tierID).Scan(&finalStock)
	_ = db.QueryRowContext(ctx, `SELECT COUNT(*) FROM reservations WHERE tier_id = $1 AND status = 'ACTIVE'`, tierID).Scan(&reservationCount)

	fmt.Printf(
		"%-14s | winners=%2d | out_of_stock=%2d | conflict=%2d | err=%2d | db_stock=%d | db_reservations=%d\n",
		label, winners.Load(), outOfStock.Load(), conflicts.Load(), otherErrs.Load(), finalStock, reservationCount,
	)
}

func main() {
	db, err := sql.Open("postgres", "postgres://postgres:postgres@localhost:5432/ticketing?sslmode=disable")
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	// Allow 50 concurrent DB connections so goroutines genuinely contend inside PostgreSQL
	db.SetMaxOpenConns(50)
	db.SetMaxIdleConns(50)

	eventID := "11111111-1111-1111-1111-111111111111"
	tierID := "22222222-2222-2222-2222-222222222222"
	const concurrentUsers = 50

	runLastTicketRace(db, "NAIVE", eventID, tierID, concurrentUsers, func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error {
		_, err := ticketing.ReserveNaive(ctx, db, in)
		return err
	})

	runLastTicketRace(db, "PESSIMISTIC", eventID, tierID, concurrentUsers, func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error {
		_, err := ticketing.ReservePessimistic(ctx, db, in)
		return err
	})

	runLastTicketRace(db, "OPTIMISTIC", eventID, tierID, concurrentUsers, func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error {
		_, err := ticketing.ReserveOptimistic(ctx, db, in, 3)
		return err
	})

	runLastTicketRace(db, "ATOMIC", eventID, tierID, concurrentUsers, func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error {
		_, _, err := ticketing.ReserveAtomic(ctx, db, in)
		return err
	})
}
```

**Expected Simulation Output Pattern (50 Goroutines vs 1 Last Ticket):**

```text
NAIVE          | winners=17 | out_of_stock=33 | conflict= 0 | err= 0 | db_stock=0 | db_reservations=17  <-- OVERSELLING!
PESSIMISTIC    | winners= 1 | out_of_stock=49 | conflict= 0 | err= 0 | db_stock=0 | db_reservations= 1  <-- SAFE!
OPTIMISTIC     | winners= 1 | out_of_stock=49 | conflict= 0 | err= 0 | db_stock=0 | db_reservations= 1  <-- SAFE!
ATOMIC         | winners= 1 | out_of_stock=49 | conflict= 0 | err= 0 | db_stock=0 | db_reservations= 1  <-- SAFE!
```

**Simulation Code Walkthrough:**
1. **`close(startCh)` Starting Barrier**: All 50 goroutines spawn first and block on `<-startCh`. Calling `close(startCh)` unblocks all 50 simultaneously so they hit PostgreSQL together rather than staggering through loop startup overhead.
2. **`db.SetMaxOpenConns(50)`**: Deliberately opens up to 50 parallel connections so true concurrent execution occurs inside PostgreSQL (with `MaxOpenConns(1)`, queries serialize silently on the client pool and mask race bugs during local testing).
3. **Thread-Safe Counters (`atomic.Int64`)**: Tallies winners, `ErrOutOfStock`, `ErrConflict`, and unexpected errors without introducing Go data races.
4. **Cross-Table Database Verification**: Instead of trusting only in-memory counters, the harness queries `ticket_tiers.available_stock` and `COUNT(*) FROM reservations` directly. `NAIVE` consistently produces `winners > 1` (exact number varies per run due to non-deterministic scheduling), whereas `PESSIMISTIC`, `OPTIMISTIC`, and `ATOMIC` deterministically yield **exactly 1 winner**, `49` rejected, `db_stock = 0`, and `db_reservations = 1`.

---

## 6. Trade-offs (Pros & Cons)

### Concurrency Control Strategy Comparison Matrix

| Dimension | Pessimistic (`SELECT ... FOR UPDATE`) | Optimistic (`version` CAS) | Atomic Conditional Update |
| :--- | :--- | :--- | :--- |
| **Locking Mechanism** | Exclusive row lock held from `SELECT` until `COMMIT` | Lock-free read; `version` check during `UPDATE` | Brief internal row lock held only during `UPDATE` |
| **Queries / Roundtrips** | High (`BEGIN`, `SET LOCAL`, `SELECT`, `UPDATE`, `INSERT`, `COMMIT`) | Medium–High (`SELECT` + `UPDATE` multiplied by retries) | Lowest (`UPDATE ... RETURNING` + `INSERT` in 1 short TX) |
| **Flash-Sale Contention Behavior** | Lock wait queues build rapidly if TX is not sub-millisecond | High failure rate -> retry storms on hot rows | **Best** for single-tier stock deductions |
| **Multi-Table Business Flexibility** | High (per-user limits, multi-tier bundles, complex rules) | Good for low-conflict read-modify-write flows | Restricted to conditions expressible in SQL `WHERE` |
| **Deadlock Risk** | Present if multiple rows are locked inconsistently | Very low | Very low for single-row updates |

### Pros
- **Atomic Conditional Update**: Lowest latency, sub-millisecond row lock duration, zero retry loops, and highest throughput for high-velocity General Admission ticket sales.
- **Pessimistic Locking (`SELECT ... FOR UPDATE`)**: Deterministic serial execution without application retry complexity; ideal for multi-step workflows like bundled multi-tier purchases or enforcing per-user ticket caps (`MAX 4 tickets per user`).
- **Optimistic Locking**: Never holds database locks while application computation runs; efficient for low-contention updates such as organizer dashboard edits or admin order transitions.

### Cons
- **Pessimistic Locking**: Prone to lock wait queues and connection pool exhaustion when thousands of requests target the same `ticket_tiers` row, and prone to deadlocks if multi-row lock order is inconsistent.
- **Optimistic Locking**: During a 100,000-user flash sale, most concurrent transactions fail the `version` check and waste PostgreSQL CPU on repeated retries.
- **Atomic Conditional Update**: Less expressive when deduction decisions depend on multi-table lookups and complex branching logic before computing the write.

---

## 7. When to Use vs When to Avoid

### When to Use
- **Use Atomic Conditional Update** as the default pattern for deducting `ticket_tiers.available_stock` on single-tier tickets (*General Admission* / *Festival*).
- **Use Pessimistic Locking (`SELECT ... FOR UPDATE`)** when one transaction must read and validate across multiple rows or tables—such as multi-tier bundles (always paired with consistent lock ordering) or enforcing per-user purchase quotas before creating reservations.
- **Use Optimistic Locking (`version` CAS)** for low-to-moderate contention entities (organizer event updates, customer profile edits, or infrequent status transitions on `reservations`/`orders`).
- **Always enforce `CHECK (available_stock >= 0)`** on `ticket_tiers` across every strategy as a final structural invariant.

### When to Avoid
- **Never use naive `SELECT` followed by `UPDATE SET available_stock = $1`** using an absolute value calculated in application memory, even inside a `Read Committed` transaction.
- **Never call external services inside a `SELECT ... FOR UPDATE` transaction** (Payment Gateway HTTP calls, ticket email dispatch, or downstream gRPC requests).
- **Avoid Optimistic Locking on ultra-hot rows** (a single popular concert tier hit by thousands of concurrent buyers per second) without a front-line rate-limiting or queuing buffer.
- **Never rely on database concurrency control alone to absorb 100,000 concurrent users**: In Chapters 04 and 05, we layer Redis atomic pre-checks, rate limiters, and a virtual waiting room in front of PostgreSQL so only qualified traffic reaches the database.

---

## 8. Key Observability Metrics (Monitoring Dashboard)

Monitor these database concurrency signals continuously during ticket drops:

1. **`db_row_lock_wait_duration_seconds` (Histogram — p50, p95, p99)**: Measures how long queries wait for row-level locks on `ticket_tiers`. Spikes in p99 above 100–200ms signal hot-row contention or oversized transactions.
2. **`pg_stat_database_deadlocks_total` (Counter)**: Counts deadlocks detected and aborted by PostgreSQL (SQLSTATE `40P01`). Target is strictly **0**; any non-zero value indicates an inconsistent multi-row locking code path.
3. **`db_lock_timeout_errors_total` (Counter)**: Counts transactions aborted because `SET LOCAL lock_timeout` expired (SQLSTATE `55P03`). Surfaces lock saturation before cascading user timeouts occur.
4. **`db_optimistic_lock_conflicts_total` (Counter)**: Counts `RowsAffected == 0` outcomes on Optimistic Locking updates. Conflict rates exceeding 25–30% indicate the row should move to Atomic Conditional Updates or front-line queuing.
5. **`db_active_waiting_locks` (`pg_stat_activity` where `wait_event_type = 'Lock'`) (Gauge)**: Number of active PostgreSQL sessions blocked on locks. Alert before crossing 60–70% of connection pool capacity.
6. **`ticketing_inventory_integrity_gap` (Gauge — Periodic Audit)**: Evaluates `total_stock - available_stock - (SUM(active_reservations) + SUM(paid_tickets))`. Any non-zero drift is a high-severity inventory leak or overselling alert.

---

## 9. Real-World Case Studies

### A. Overselling Under `Read Committed` with Absolute Stock Writes
- **Failure Scenario**: During a 5,000-ticket concert drop across 4 tiers, a Go booking service wrapped `SELECT available_stock` -> Go math (`newStock`) -> `UPDATE SET available_stock = $1` -> `INSERT INTO reservations` inside `db.BeginTx`. The team assumed `BEGIN ... COMMIT` plus `CHECK (available_stock >= 0)` prevented overselling.
- **Root Cause**: Under PostgreSQL's default `Read Committed`, dozens of concurrent transactions read `available_stock = 1` simultaneously and each wrote the absolute value `0` (which satisfied `CHECK (available_stock >= 0)`). Silent Lost Updates allowed 43 buyers to receive confirmed reservations for the last single seat.
- **Fix**: Replaced the Read-Modify-Write sequence with an **Atomic Conditional Update** (`SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1 RETURNING available_stock`) + `INSERT INTO reservations` inside a sub-3ms transaction. Overselling dropped to **0**.

### B. Cascading Deadlocks in Multi-Tier Bundle Checkout
- **Failure Scenario**: A platform launched multi-tier bundle checkout (e.g., 1 `VIP-FRONT` ticket + 1 `SOUNDCHECK-ADDON` inside one `SELECT ... FOR UPDATE` transaction). The frontend sent the JSON array of tier IDs in the exact order users clicked them.
- **Root Cause**: User A selected `VIP-FRONT` then `SOUNDCHECK-ADDON`; User B selected `SOUNDCHECK-ADDON` then `VIP-FRONT`. Concurrent checkouts triggered continuous `deadlock detected (40P01)` errors and spikes in HTTP 500s during peak sales.
- **Fix**: Sorted `tier_id` slices ascending before executing `SELECT ... FOR UPDATE` and enforced `SET LOCAL lock_timeout = '2s'`. Deadlocks permanently dropped to **0**.

### C. Connection Pool Exhaustion from Holding `FOR UPDATE` Across a Slow Payment Gateway
- **Failure Scenario**: Engineers called an external payment-link creation API (400ms average, spiking to 6 seconds under load) inside the same `SELECT ... FOR UPDATE` transaction locking `ticket_tiers`.
- **Root Cause**: During a 6-second payment gateway stall, every competing buyer for that tier queued behind the single locked row until 100% of PgBouncer slots saturated, triggering platform-wide `504 Gateway Timeout` errors.
- **Fix**: Split checkout into two decoupled stages: a minimal database transaction that deducts stock and inserts an `ACTIVE` row into `reservations` and commits immediately, followed by Payment Gateway invocation strictly outside the transaction (detailed in Chapters 07 & 08).

---

## 10. Production Gotchas

1. **Assuming `BEGIN ... COMMIT` Automatically Eliminates Race Conditions**:
   Under default `Read Committed`, a plain transaction does not stop two concurrent requests from reading identical snapshots and overwriting each other (Lost Update).  
   *Mitigation*: Use Atomic Conditional Updates, `SELECT ... FOR UPDATE`, or version-based Optimistic Locking.
2. **Assuming `CHECK (available_stock >= 0)` Prevents Overselling Alone**:
   A `CHECK` constraint blocks negative values (`-1`), but **cannot stop** Lost Updates when multiple concurrent transactions write the absolute value `SET available_stock = 0` computed in Go memory.  
   *Mitigation*: Always perform relative decrements (`available_stock = available_stock - $1`) guarded by `WHERE available_stock >= $1` in SQL.
3. **Making External HTTP Calls or Sleeping Inside a Locked Transaction**:
   Holding a database connection and row lock while waiting on network I/O is the fastest way to collapse a connection pool during a flash sale.  
   *Mitigation*: Keep transactions strictly limited to millisecond-level SQL mutations; move Payment Gateway calls, emails, and webhooks outside the transaction boundary.
4. **Omitting `SET LOCAL lock_timeout` and `context.WithTimeout`**:
   A single stalled transaction (*idle in transaction*) without a timeout can block hundreds of queued goroutines indefinitely.  
   *Mitigation*: Always enforce `SET LOCAL lock_timeout = '2s'` on critical transactions and `context.WithTimeout` on every Go database call.
5. **Testing Concurrency Locally with `MaxOpenConns(1)`**:
   If a test pool allows only 1 connection (or omits a `close(startCh)` barrier), goroutines silently execute one by one and hide race conditions until production launch.  
   *Mitigation*: Configure `SetMaxOpenConns(>= goroutine count)` and use a starting barrier channel so genuine concurrency occurs inside PostgreSQL.
6. **Ignoring `RowsAffected()` or `sql.ErrNoRows`**:
   In both Atomic Conditional Updates and Optimistic Locking, a failed `WHERE` predicate does **not** return a SQL syntax or constraint error—it silently returns `0 rows affected` / `sql.ErrNoRows`. Ignoring that return value treats a failed stock deduction as a successful order.  
   *Mitigation*: Always assert `RowsAffected() == 1` or explicitly map `errors.Is(err, sql.ErrNoRows)` to `ErrOutOfStock` / conflict handling.

---

## 11. Key Takeaways

1. **Multi-Pod Concurrency Requires Database-Level Coordination**: Across stateless Go pods, race conditions and lost updates on `available_stock` cause overselling; PostgreSQL's default `Read Committed` isolation alone does not prevent them.
2. **PostgreSQL Never Permits Dirty Reads**: Even if `Read Uncommitted` is requested, PostgreSQL enforces `Read Committed`; preventing Lost Updates still requires **Atomic Conditional Updates**, **Pessimistic Locking (`SELECT ... FOR UPDATE`)**, or **Optimistic Locking (`version` CAS)**.
3. **Default to Atomic Conditional Updates for Single-Tier Inventory**: `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1 RETURNING available_stock` minimizes row lock hold time and maximizes flash-sale throughput.
4. **Eliminate Deadlocks Structurally**: Whenever locking multiple rows with `SELECT ... FOR UPDATE`, always sort target IDs deterministically (ascending), set `SET LOCAL lock_timeout`, and never run external I/O inside the transaction.
5. **Interview Takeaway**: *"To prevent overselling in a high-throughput ticketing system, never rely on application-level Read-Modify-Write or plain `Read Committed` transactions; default to an Atomic Conditional Update (`WHERE available_stock >= $1`) for sub-millisecond lock duration, reserve `SELECT ... FOR UPDATE` with consistent lock ordering and `lock_timeout` for multi-row business invariants, and keep `CHECK (available_stock >= 0)` in PostgreSQL as your final source-of-truth safeguard behind Redis."*

---

**Chapter Navigation:**
- Previous Chapter: [02. Ticketing System Architecture](../02-ticketing-architecture/README.en.md)
- Next Chapter: [04. Redis & Caching Strategy](../04-redis-and-caching/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
