# Database Concurrency Control (Pessimistic, Optimistic, & Atomic Update)

## 1. Real-World Scenario

On a national concert ticketing platform, the **CAT-1** ticket tier has only **100 tickets remaining** in the PostgreSQL `ticket_tiers` table. The moment sales open at 10:00:00, **1,500 users** click *"Order Now"* simultaneously across 20 stateless Go backend pods running behind a Load Balancer.

If engineers implement inventory deduction using a naive Read-Modify-Write sequence in Go application memory:

```sql
-- STEP 1: Read current stock
SELECT stock FROM ticket_tiers WHERE id = 'CAT-1';

-- STEP 2 (in Go memory): if stock >= qty { newStock := stock - qty }

-- STEP 3: Write the computed balance back
UPDATE ticket_tiers SET stock = $1 WHERE id = 'CAT-1';
```

Immediate production failure follows:
- Hundreds of concurrent requests read the exact same snapshot (`stock = 100`) on the same millisecond before any transaction commits.
- Pod A calculates `100 - 2 = 98` and executes `UPDATE`. Almost simultaneously, Pod B—having also read `100`—calculates `100 - 1 = 99` and overwrites Pod A's write (**Lost Update**).
- As a result, 420 ticket orders are confirmed and paid by customers while `stock` eventually reaches `0`, even though only 100 physical seats exist (**Overselling**).

**Solution with Database Concurrency Control:**
Consistency enforcement is moved directly into the relational database layer using one of three proven patterns: **Pessimistic Locking (`SELECT ... FOR UPDATE`)**, **Optimistic Locking** using a `version` column, or **Atomic Conditional Update** (`WHERE stock >= qty`), ensuring **zero tickets are ever sold beyond available inventory**.

## 2. What Is It and What Is It For?

Database Concurrency Control is a set of synchronization patterns inside relational databases designed to prevent race condition anomalies—specifically **Lost Updates** and **Overselling**—when multiple concurrent transactions read and mutate the same row simultaneously.

In production backend engineering, three core strategies are most commonly compared:

1. **Pessimistic Locking (`SELECT ... FOR UPDATE`)**:
   Assumes write conflicts **will happen**. Before reading and modifying a record, the transaction acquires an exclusive row lock in PostgreSQL via `SELECT ... FOR UPDATE`. Any other transaction targeting the same row is forced to wait (*blocking*) until the lock holder executes `COMMIT` or `ROLLBACK`.
2. **Optimistic Locking (`version` Column CAS)**:
   Assumes write conflicts are **rare**, so no row lock is acquired during reads. Each row carries an integer `version` column. When updating, the application includes `WHERE id = $1 AND version = $2` and increments `version = version + 1`. If `RowsAffected() == 0`, another transaction modified the row first, signaling a conflict that triggers a bounded retry.
3. **Atomic Conditional Update (`WHERE stock >= qty`)**:
   Eliminates the Read-Modify-Write cycle in application memory by folding both the business condition check and the state mutation into a **single `UPDATE` statement**. The database engine atomically locks the row for the duration of that single statement, verifies `stock >= qty`, and deducts stock without a separate `SELECT` roundtrip.

## 3. Why Is It Needed at High Throughput?

In high-volume transactional backends running across horizontally scaled stateless pods:

1. **Eliminates Lost Updates and Negative Inventory**: Guarantees ticket counts, wallet balances, or promo quotas remain mathematically accurate even when thousands of goroutines and dozens of Go pods contend for the exact same row.
2. **Authoritative Consistency Boundary (*Defense in Depth*)**: Even when a Redis Distributed Lock sits in front of the service, the relational database remains the final source of truth. If a Redis lock TTL expires early or Redis fails over, database concurrency control guarantees data integrity remains 100% intact.
3. **Protects Database Connection Pools**: Choosing the right concurrency strategy (for example, replacing long `SELECT ... FOR UPDATE` transactions with an Atomic Conditional Update for simple stock deductions) shrinks lock hold times from tens of milliseconds to sub-milliseconds, preventing connection pool exhaustion under burst traffic.

## 4. How It Works (Flow Diagram of the 3 Concurrency Control Patterns)

### Pattern A: Pessimistic Locking (`SELECT ... FOR UPDATE`)

```
Request A (Buy 2 tickets)                Request B (Buy 2 tickets)
         |                                        |
         v                                        v
  BEGIN TRANSACTION                        BEGIN TRANSACTION
  SELECT stock FROM ticket_tiers           SELECT stock FROM ticket_tiers
  WHERE id = 'CAT-1' FOR UPDATE;           WHERE id = 'CAT-1' FOR UPDATE;
         |                                        |
         | [Row Lock ACQUIRED]                    | [WAITING / BLOCKED...]
         | stock = 100                            | (queued behind lock A)
         v                                        |
  UPDATE ticket_tiers                             |
  SET stock = 98 WHERE id = 'CAT-1';              |
  COMMIT; (Row Lock RELEASED)                     |
         |                                        v
         +--------------------------------------> [Row Lock ACQUIRED]
                                                  stock = 98 (fresh value!)
                                                  UPDATE ticket_tiers
                                                  SET stock = 96 WHERE id = 'CAT-1';
                                                  COMMIT;
```

### Pattern B: Optimistic Locking (Version CAS + Bounded Retry)

```
Request A                                Request B
    |                                        |
    v                                        v
SELECT stock, version                    SELECT stock, version
--> stock=100, version=5                 --> stock=100, version=5
    |                                        |
    v                                        v
UPDATE ticket_tiers                      UPDATE ticket_tiers
SET stock = 98, version = 6              SET stock = 98, version = 6
WHERE id = 'CAT-1' AND version = 5;      WHERE id = 'CAT-1' AND version = 5;
    |                                        |
    v                                        v
[RowsAffected = 1 --> SUCCESS!]          [RowsAffected = 0 --> CONFLICT!]
(DB version is now 6)                    Retry: re-read (stock=98, version=6)
                                         then UPDATE with WHERE version = 6
```

### Pattern C: Atomic Conditional Update (Single Statement)

```
Request A (qty=2)                        Request B (qty=2)
    |                                        |
    v                                        v
+-------------------------------------------------------------------------+
| PostgreSQL Engine (Atomic Per-Statement Execution on Row 'CAT-1')       |
|                                                                         |
| UPDATE ticket_tiers                                                     |
| SET stock = stock - $1                                                  |
| WHERE id = 'CAT-1' AND stock >= $1                                      |
| RETURNING stock;                                                        |
|                                                                         |
| 1. Request A executes atomically: 100 >= 2 --> stock becomes 98 (OK)    |
| 2. Request B evaluates latest row: 98 >= 2 --> stock becomes 96 (OK)    |
| 3. If stock = 1 and qty = 2 --> RowsAffected = 0 (Sold Out!)            |
+-------------------------------------------------------------------------+
```

## 5. Core Implementation Logic (Go & PostgreSQL Implementations)

All three strategies below operate against the same PostgreSQL table schema so their mechanics can be compared side by side:

```sql
CREATE TABLE ticket_tiers (
    id      TEXT PRIMARY KEY,
    name    TEXT NOT NULL,
    stock   INT  NOT NULL CHECK (stock >= 0),
    version INT  NOT NULL DEFAULT 1
);
```

### 1. Pessimistic Locking (`SELECT ... FOR UPDATE`) in Go

Best suited when a transaction requires multiple sequential read-validate-write steps across related tables (such as deducting stock while recording order line items and enforcing per-user purchase limits).

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
)

var (
	ErrOutOfStock = errors.New("insufficient ticket stock")
	ErrConflict   = errors.New("concurrent update conflict, please retry")
)

// PurchasePessimistic locks the target row using SELECT ... FOR UPDATE
func PurchasePessimistic(ctx context.Context, db *sql.DB, tierID string, qty int) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("failed to begin transaction: %w", err)
	}
	defer tx.Rollback()

	// 1. Acquire an exclusive row lock; concurrent transactions for this tierID queue here
	var currentStock int
	err = tx.QueryRowContext(ctx, `
		SELECT stock
		FROM ticket_tiers
		WHERE id = $1
		FOR UPDATE
	`, tierID).Scan(&currentStock)
	if err != nil {
		return fmt.Errorf("failed to lock ticket tier row: %w", err)
	}

	// 2. Validate business rules against guaranteed latest committed stock
	if currentStock < qty {
		return ErrOutOfStock
	}

	// 3. Deduct stock safely while holding the row lock
	_, err = tx.ExecContext(ctx, `
		UPDATE ticket_tiers
		SET stock = stock - $1
		WHERE id = $2
	`, qty, tierID)
	if err != nil {
		return fmt.Errorf("failed to deduct stock: %w", err)
	}

	// 4. Commit transaction and release the row lock
	return tx.Commit()
}
```

### 2. Optimistic Locking (Version Column + Bounded Retry) in Go

Best suited for low-to-moderate write contention, or workflows where records must be read and processed in application logic before being written back.

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"time"
)

// PurchaseOptimistic checks the version column and performs bounded retries on conflict
func PurchaseOptimistic(ctx context.Context, db *sql.DB, tierID string, qty int, maxRetries int) error {
	for attempt := 1; attempt <= maxRetries; attempt++ {
		// 1. Read current stock and version without taking a row lock
		var currentStock, currentVersion int
		err := db.QueryRowContext(ctx, `
			SELECT stock, version
			FROM ticket_tiers
			WHERE id = $1
		`, tierID).Scan(&currentStock, &currentVersion)
		if err != nil {
			return fmt.Errorf("failed to read ticket tier: %w", err)
		}

		if currentStock < qty {
			return ErrOutOfStock
		}

		// 2. Update only if no other transaction has incremented version in the meantime
		res, err := db.ExecContext(ctx, `
			UPDATE ticket_tiers
			SET stock = stock - $1,
			    version = version + 1
			WHERE id = $2
			  AND version = $3
			  AND stock >= $1
		`, qty, tierID, currentVersion)
		if err != nil {
			return fmt.Errorf("failed to execute optimistic update: %w", err)
		}

		affected, err := res.RowsAffected()
		if err != nil {
			return err
		}

		// 3. If 1 row was updated, this request won and completed cleanly
		if affected == 1 {
			return nil
		}

		// 4. If affected == 0, a version conflict occurred -> brief backoff before retry
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(time.Duration(attempt*15) * time.Millisecond):
		}
	}

	return ErrConflict
}
```

### 3. Atomic Conditional Update (Single-Statement Guarded Update) in Go

The fastest and cleanest option for straightforward numeric stock, balance, or quota deductions because it requires only **a single database roundtrip** without holding an open transaction.

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
)

// PurchaseAtomic combines stock validation and deduction into a single atomic SQL statement
func PurchaseAtomic(ctx context.Context, db *sql.DB, tierID string, qty int) (int, error) {
	var remainingStock int
	err := db.QueryRowContext(ctx, `
		UPDATE ticket_tiers
		SET stock = stock - $1
		WHERE id = $2
		  AND stock >= $1
		RETURNING stock
	`, qty, tierID).Scan(&remainingStock)

	if errors.Is(err, sql.ErrNoRows) {
		// No row satisfied the predicate (tier missing or stock < qty)
		return 0, ErrOutOfStock
	}
	if err != nil {
		return 0, fmt.Errorf("failed to execute atomic update: %w", err)
	}

	return remainingStock, nil
}
```

## 6. Trade-offs (Pros & Cons)

### 3-Way Comparison Matrix

| Dimension | Pessimistic (`SELECT ... FOR UPDATE`) | Optimistic Locking (`version`) | Atomic Conditional Update |
| :--- | :--- | :--- | :--- |
| **Core Mechanism** | Exclusively locks target row until `COMMIT` | Validates `version` during `UPDATE` + retry | Checks predicate & mutates in 1 `UPDATE` |
| **DB Roundtrips** | High (`BEGIN`, `SELECT`, `UPDATE`, `COMMIT`) | Medium-High (`SELECT` + `UPDATE` x retries) | Lowest (**1 SQL statement**) |
| **High-Contention Behavior** | Requests queue (*lock wait*); pool saturates quickly | High conflict rate (`RowsAffected == 0`) & retry storms | Fastest; internal row lock held only microseconds |
| **Business Logic Flexibility** | Supports multi-step, multi-table logic inside 1 TX | Suitable for application-level validation / edits | Limited to conditions expressible in SQL |
| **Deadlock Risk** | High if multiple rows are locked in inconsistent order | Very low (no long-lived row locks) | Very low for single-row updates |

### Pros
- **Pessimistic Locking (`SELECT ... FOR UPDATE`)**: Guarantees deterministic serial execution without requiring application retry loops; highly reliable for tightly coupled multi-table transactions.
- **Optimistic Locking**: Never blocks database connections while application logic runs; ideal for read-heavy workloads with infrequent write collisions (such as profile updates or document editing).
- **Atomic Conditional Update**: Delivers the lowest latency, simplest code path, zero *idle-in-transaction* exposure, and highest throughput for simple inventory or counter deductions.

### Cons
- **Pessimistic Locking (`SELECT ... FOR UPDATE`)**: Under extreme contention (thousands of requests hitting one popular ticket tier row), lock queues can exhaust the entire connection pool and trigger deadlocks.
- **Optimistic Locking**: During high-velocity ticket drops, most concurrent requests fail the `version` predicate and retry repeatedly, wasting database CPU on aborted updates (*livelock* / *retry storm*).
- **Atomic Conditional Update**: Unsuitable when deciding the final write depends on multi-step computations in Go or coordinated reads across several tables.

## 7. When to Use vs When to Avoid

### When to Use
- **Use Atomic Conditional Update** as the default choice for simple ticket inventory, coupon quota, or balance deductions where the invariant fits cleanly inside a `WHERE` clause.
- **Use Optimistic Locking** for low-to-moderate contention entities where write collisions are uncommon (admin order status changes, cart edits, or user profile modifications).
- **Use Pessimistic Locking (`SELECT ... FOR UPDATE`)** when a transaction spans multiple dependent steps inside one database transaction (such as checking per-user ticket caps, deducting stock across multiple tiers, and inserting invoice records) under bounded contention.

### When to Avoid
- **Avoid `SELECT ... FOR UPDATE`** when calling external APIs (Payment Gateways, email providers, or downstream HTTP microservices) inside the same transaction—database connections will be held hostage for hundreds of milliseconds or seconds.
- **Avoid Optimistic Locking** on ultra-hot single rows (such as a single concert ticket tier contested by thousands of concurrent buyers per second), where conflict and retry rates spike sharply.
- **Avoid relying on DB Concurrency Control alone as a traffic shock absorber**: For extreme bursts of tens of thousands of RPS targeting a single seat or SKU, pair it with **[Distributed Locking (Redis)](../../resilience-and-fault-tolerance/distributed-locking/README.en.md)** or an edge queue so 99% of contending requests fail fast in memory before reaching PostgreSQL, while database concurrency control remains active as the authoritative integrity boundary (*defense in depth*).

## 8. Key Observability Metrics (Monitoring Dashboard)

- **`db_row_lock_wait_duration_seconds` (Histogram)**: Tracks how long `SELECT ... FOR UPDATE` queries wait for another transaction to release a row lock. Spikes in p95/p99 signal hot-row contention or overly long transactions.
- **`db_optimistic_lock_conflicts_total` (Counter)**: Counts how often `UPDATE ... WHERE version = $2` returns `RowsAffected == 0`. Conflict rates exceeding 20–30% indicate the row is too hot for Optimistic Locking.
- **`db_atomic_stock_rejected_total` (Counter)**: Tracks purchase attempts cleanly rejected by `WHERE stock >= $1` once stock runs out (expected to surge naturally when a tier sells out).
- **`pg_stat_activity` Waiting on `Lock` / `tuple` (Gauge)**: Number of active PostgreSQL sessions blocked waiting on row-level locks. Approaching the connection pool ceiling (e.g., > 70% of `max_connections`) warns of imminent cascading timeouts.

## 9. Real-World Case Studies

### Eliminating Overselling and Lock Contention in a 50,000-Ticket Stadium Concert Drop

- **The Engineering Problem**:
  A concert ticketing platform operated 30 Go pods on Kubernetes backed by PostgreSQL (capped at 300 pooled connections via PgBouncer). When 50,000 tickets across 4 stadium tiers went live simultaneously to 120,000 buyers, legacy code read stock via `SELECT stock`, validated in Go memory, and issued `UPDATE`. During the first load test, **612 tickets were oversold** due to Lost Updates. Engineers initially wrapped all order flows in `SELECT ... FOR UPDATE` transactions that also generated invoices and called an internal payment verification service (averaging 350ms per transaction). That fix backfired catastrophically: all 300 PostgreSQL connections saturated within 4 seconds as thousands of requests queued behind the same 4 `ticket_tiers` rows, causing widespread `504 Gateway Timeout` outages.

- **The Architectural Solution**:
  1. **Atomic Conditional Update for Single-Tier Stock**: For standard General Admission purchases, the multi-step transaction was replaced with a single atomic statement `UPDATE ticket_tiers SET stock = stock - $1 WHERE id = $2 AND stock >= $1 RETURNING stock`, backed by a `CHECK (stock >= 0)` table constraint. Row lock duration dropped from 350ms to under 1.5ms.
  2. **Scoped Pessimistic Locking for Bundled Packages**: For multi-tier bundles (VIP + Merchandise) requiring all-or-nothing deduction, engineers retained `SELECT ... FOR UPDATE` with deterministic lock ordering (`ORDER BY id ASC`) to prevent deadlocks, and moved every external HTTP call strictly outside the database transaction.
  3. **Defense in Depth with Front-Line Redis Shielding**: Excess burst traffic was filtered at the edge/Redis layer (rate limiting and distributed locks for numbered seats), ensuring PostgreSQL processed only legitimate contention while Atomic Updates mathematically prevented negative stock.

- **The Engineering Outcome**:
  - Overselling dropped from 612 tickets to **0 incidents** across a full 50,000-ticket sellout completed in 6 minutes.
  - Order endpoint p99 latency plunged from **4,200ms (timeouts)** to **38ms**.
  - PostgreSQL connection pool utilization stayed below **35%** throughout peak surge with zero deadlocks or connection exhaustion events.

## 10. Production Gotchas

1. **Holding `SELECT ... FOR UPDATE` Across External API Calls**: Invoking a Payment Gateway HTTP request or email service while a database transaction holds a row lock. If the upstream API stalls for 5 seconds, every other request for that ticket tier freezes for 5 seconds until the connection pool collapses.  
   *Mitigation*: Keep database mutations tight and commit immediately; execute external I/O outside the transaction (or via an asynchronous worker / message queue).
2. **Deadlocks from Inconsistent Row Lock Ordering**: Transaction A locks `tier-1` then requests `tier-2` via `SELECT ... FOR UPDATE`, while Transaction B locks `tier-2` then requests `tier-1`. Both wait indefinitely until PostgreSQL aborts one with `deadlock detected`.  
   *Mitigation*: Always lock multiple rows in a consistent deterministic order (e.g., sort row IDs ascending before locking).
3. **Omitting `lock_timeout` and `statement_timeout`**: Without bounded lock wait timeouts, a single stalled transaction (*idle in transaction*) can queue hundreds of Go goroutines behind it indefinitely.  
   *Mitigation*: Always enforce `context.WithTimeout` in Go and configure `SET LOCAL lock_timeout = '2s'` on critical transactions.
4. **Unbounded Optimistic Retries or Ignoring `RowsAffected()`**: Running an unbounded `for {}` retry loop during heavy contention triggers a retry storm that saturates database CPU. Conversely, ignoring `res.RowsAffected()` causes the application to assume success when 0 rows were actually updated.  
   *Mitigation*: Enforce a strict `maxRetries` cap (e.g., 3–5 attempts with short backoff/jitter) and always verify `RowsAffected() == 1`.

## 11. Key Takeaways

1. **Match the Pattern to Contention and Logic Complexity**: Default to **Atomic Conditional Update** for straightforward stock/quota deductions, use **Optimistic Locking (`version`)** for low-to-moderate contention updates, and reserve **Pessimistic Locking (`SELECT ... FOR UPDATE`)** for multi-step transactions requiring strict serial consistency.
2. **Never Perform External I/O Inside a Row Lock**: Keep `SELECT ... FOR UPDATE` transactions strictly to millisecond-level SQL work and move all HTTP/payment gateway calls outside the transaction boundary.
3. **Always Check `RowsAffected()` and Bound Retries**: In both Optimistic Locking and Atomic Conditional Updates, `0 rows affected` is the explicit signal of a conflict or sold-out state and must be handled with strict retry limits.
4. **Enforce Defense in Depth**: Redis Distributed Locking shields your database from massive burst traffic at the edge, while **Database Concurrency Control** (paired with `CHECK (stock >= 0)`) provides the final ironclad guarantee against data corruption and overselling.
