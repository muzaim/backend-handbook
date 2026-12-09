# MySQL vs PostgreSQL vs MongoDB

## 1. Real-World Scenario

On a multi-category e-commerce platform serving **25,000 requests per second**, backend engineers operate three core domains with sharply contrasting data workloads:

1. **Checkout & Financial Ledger Module (`orders`, `payments`, `ledger`)**: Demands strict multi-table ACID transactions, complex analytical aggregations (`JOIN`, `GROUP BY`, Window Functions), and ironclad referential integrity with zero tolerance for corrupt balances.
2. **User Profiles & Content CMS (*Read-Heavy OLTP*)**: Dominated by direct Primary Key lookups (`WHERE id = ?`) at a 95:5 read-to-write ratio fanned out across dozens of read replicas.
3. **Dynamic Product Catalog & Event Logs**: Stores 10 million SKUs spanning hundreds of heterogeneous categories—shoes carry `size` and `color`, laptops carry `cpu`, `ram_gb`, and `gpu`, while food items carry `expiry_date` and `halal_cert`—with new attributes introduced every week.

A frequent architectural mistake is selecting a database by habit ("we always use MySQL" or "MongoDB is trendy") without inspecting underlying storage engine mechanics:
- Deploying **MySQL InnoDB** with random `UUID v4` Primary Keys triggers clustered-index page splitting and severe disk I/O amplification.
- Connecting 50 Go pods directly to **PostgreSQL** without PgBouncer exhausts host RAM due to its process-per-connection (`fork()`) model.
- Running multi-collection financial ledgers on **MongoDB** forces expensive multi-document distributed transactions that underperform relational engines.

**Solution via Engine-Aware Datastore Selection:**
Understanding the storage internals, **pros, and cons** of **MySQL (InnoDB)**, **PostgreSQL**, and **MongoDB (WiredTiger)** enables backend architects to pick the right engine—or combine them deliberately based on real access patterns.

## 2. What Is It and What Is It For?

These three databases power the vast majority of production backends, yet each is built on a fundamentally different storage engine and concurrency model:

1. **MySQL (InnoDB Storage Engine)**:
   The most widely deployed open-source relational database (RDBMS) for web OLTP workloads. InnoDB physically stores table rows **inside the Primary Key B-Tree itself (*Clustered Index*)**, uses a **thread-per-connection** model, implements MVCC through **Undo Logs**, and defaults to `REPEATABLE READ` isolation (enforced via *Gap Locks / Next-Key Locks*).
2. **PostgreSQL**:
   An enterprise-grade Object-Relational Database Management System (ORDBMS) renowned for strict SQL compliance, advanced query planning, and rich extensibility (`JSONB`, `PostGIS`, `pgvector`). PostgreSQL stores rows in an unordered **Heap Table** separate from all indexes (every index points to physical tuple locations called *CTIDs*), uses a **process-per-connection (`fork()`)** model, implements MVCC via multi-version tuples cleaned up by `AUTOVACUUM`, and defaults to `READ COMMITTED` isolation.
3. **MongoDB (WiredTiger Storage Engine)**:
   A NoSQL **Document Store** persisting data as **BSON** (*Binary JSON*) documents. Instead of normalizing one entity across many tables, related fields are embedded together in a single document, enabling flexible schemas without heavy DDL migrations alongside built-in **Replica Set automatic failover** and **Native Horizontal Sharding**.

## 3. Why Is It Needed at High Throughput?

Under high-throughput production traffic, internal differences across these three engines directly dictate latency, reliability, and infrastructure cost:

1. **Lookup Cost & Write Amplification**: In MySQL InnoDB, Primary Key lookups require only a single B-Tree traversal, but every secondary index embeds the PK value—meaning bloated PKs inflate every index. In PostgreSQL, every `UPDATE` writes a new tuple version to the heap and updates indexes (unless eligible for a *HOT update*), requiring disciplined `AUTOVACUUM` tuning.
2. **Connection & Memory Efficiency**: MySQL's thread-per-connection design handles thousands of direct client connections far more cheaply than PostgreSQL's `fork()` OS processes (which practically mandate PgBouncer at scale). MongoDB uses driver-side pooling paired with WiredTiger's document-level locking.
3. **Horizontal Write Scaling**: MySQL and PostgreSQL excel at vertical scale-up and read replicas, whereas horizontal write sharding requires external tooling (such as Vitess for MySQL or Citus for PostgreSQL). MongoDB ships with native auto-sharding to spread heavy writes across multiple shard clusters.
4. **Preventing Unnecessary Polyglot Complexity**: Teams frequently spin up MongoDB solely to store dynamic JSON payloads when **PostgreSQL `JSONB` + GIN Indexes** can satisfy the exact requirement inside a single ACID datastore without doubling operational overhead.

## 4. How It Works (Physical Storage Comparison Across the 3 Engines)

```
+-------------------------------------------------------------------------+
| 1. MySQL (InnoDB) - Clustered Index B-Tree                              |
+-------------------------------------------------------------------------+
  [Secondary Index: idx_sku]           [Primary Key B-Tree (Clustered)]
  +------------------------+           +--------------------------------+
  | sku="LAP-01" -> PK=105 | --------> | PK=105 | name="Laptop" | ...   |
  +------------------------+           | (Row data LIVES in leaf node!) |
                                       +--------------------------------+
  * Lookup by PK: 1 B-Tree traversal (ultra-fast).
  * Lookup by Secondary Index: 2 B-Tree lookups (Secondary -> PK).
  * MVCC: older versions live in Undo Log; in-place updates minimize bloat.

+-------------------------------------------------------------------------+
| 2. PostgreSQL - Heap Table + Index CTID                                 |
+-------------------------------------------------------------------------+
  [PK Index / Secondary / GIN JSONB]   [Heap Table (Unordered Pages)]
  +--------------------------------+   +--------------------------------+
  | id=105   -> CTID (page 4, #2)  |-->| (4,#2) id=105, specs={"ram":16}|
  | specs@>  -> CTID (page 4, #2)  |   | (4,#1) id=105 (old dead tuple) |
  +--------------------------------+   +--------------------------------+
  * All indexes (PK & Secondary) are equal, pointing directly to Heap CTID.
  * MVCC: UPDATE appends a new tuple; dead tuples are reclaimed by AUTOVACUUM.

+-------------------------------------------------------------------------+
| 3. MongoDB (WiredTiger) - Embedded BSON Document & Native Sharding      |
+-------------------------------------------------------------------------+
  [Go App] --> [mongos Router] --(hash shard key: category_id)--> [Shard 2]
                                                                      |
               +------------------------------------------------------+
               v
  +-----------------------------------------------------------------------+
  | BSON Document (Collection: products)                                  |
  | { "_id": ObjectId("..."), "sku": "LAP-01", "price_cents": 15000000,   |
  |   "specs": { "cpu": "M4", "ram_gb": 16, "ports": ["USB-C", "HDMI"] } }|
  +-----------------------------------------------------------------------+
  * An entire nested entity is fetched in 1 lookup with zero table JOINs.
  * Built-in horizontal write distribution driven by the chosen shard key.
```

## 5. Core Implementation Logic (Go Implementations for MySQL, PostgreSQL, & MongoDB)

Below is a side-by-side Go comparison on the same domain: persisting a product with dynamic specification attributes and querying by those attributes across all three engines.

### 1. MySQL (`database/sql` + InnoDB Transaction & JSON)

```go
package main

import (
	"context"
	"database/sql"
	"encoding/json"
	"fmt"
)

type Product struct {
	SKU        string         `json:"sku" bson:"sku"`
	Name       string         `json:"name" bson:"name"`
	PriceCents int64          `json:"price_cents" bson:"price_cents"`
	Specs      map[string]any `json:"specs" bson:"specs"`
}

// CreateProductMySQL uses '?' placeholders inside an InnoDB ACID transaction
func CreateProductMySQL(ctx context.Context, db *sql.DB, p Product) error {
	specsJSON, err := json.Marshal(p.Specs)
	if err != nil {
		return err
	}

	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	// MySQL stores JSON columns; indexing nested fields typically uses Generated Columns + B-Tree
	_, err = tx.ExecContext(ctx, `
		INSERT INTO products (sku, name, price_cents, specs)
		VALUES (?, ?, ?, ?)
	`, p.SKU, p.Name, p.PriceCents, string(specsJSON))
	if err != nil {
		return fmt.Errorf("mysql insert failed: %w", err)
	}

	return tx.Commit()
}
```

### 2. PostgreSQL (`database/sql` + `JSONB` & GIN Containment Query `@>`)

```go
// CreateAndFindBySpecPostgres combines relational integrity with indexed JSONB queries
func CreateAndFindBySpecPostgres(ctx context.Context, db *sql.DB, p Product, filterJSON string) ([]string, error) {
	specsJSON, err := json.Marshal(p.Specs)
	if err != nil {
		return nil, err
	}

	// 1. Insert relational row with binary JSONB column backed by a GIN index
	_, err = db.ExecContext(ctx, `
		INSERT INTO products (sku, name, price_cents, specs)
		VALUES ($1, $2, $3, $4::jsonb)
	`, p.SKU, p.Name, p.PriceCents, string(specsJSON))
	if err != nil {
		return nil, fmt.Errorf("postgres insert failed: %w", err)
	}

	// 2. Query dynamic attributes using the @> containment operator (uses GIN index)
	// Example filterJSON: `{"ram_gb": 16}`
	rows, err := db.QueryContext(ctx, `
		SELECT sku FROM products
		WHERE specs @> $1::jsonb
		LIMIT 20
	`, filterJSON)
	if err != nil {
		return nil, err
	}
	defer rows.Close()

	var skus []string
	for rows.Next() {
		var sku string
		if err := rows.Scan(&sku); err != nil {
			return nil, err
		}
		skus = append(skus, sku)
	}
	return skus, rows.Err()
}
```

### 3. MongoDB (`go.mongodb.org/mongo-driver/mongo` — Embedded BSON Document)

```go
package main

import (
	"context"
	"fmt"

	"go.mongodb.org/mongo-driver/bson"
	"go.mongodb.org/mongo-driver/mongo"
)

// CreateAndFindBySpecMongo stores Go structs directly as BSON without column migrations
func CreateAndFindBySpecMongo(ctx context.Context, col *mongo.Collection, p Product, minRAM int) ([]Product, error) {
	// 1. Insert BSON document directly — dynamic fields in p.Specs persist natively
	if _, err := col.InsertOne(ctx, p); err != nil {
		return nil, fmt.Errorf("mongodb insert failed: %w", err)
	}

	// 2. Query nested field specs.ram_gb directly via dot notation + secondary index
	cursor, err := col.Find(ctx, bson.M{
		"specs.ram_gb": bson.M{"$gte": minRAM},
	})
	if err != nil {
		return nil, err
	}
	defer cursor.Close(ctx)

	var results []Product
	if err := cursor.All(ctx, &results); err != nil {
		return nil, err
	}
	return results, nil
}
```

**Brief Code Comparison Walkthrough:**
- In **MySQL**, columns follow a strict schema with `?` placeholders; indexing nested keys inside a JSON column usually requires defining virtual/stored Generated Columns with B-Tree indexes.
- In **PostgreSQL**, strict ACID tables and Foreign Keys coexist with fast dynamic JSON filtering via `JSONB` and the `@>` containment operator backed by a GIN index.
- In **MongoDB**, Go structs serialize straight to BSON without manual JSON marshaling or DDL changes, and nested fields (`specs.ram_gb`) are natively queryable and indexable.

## 6. Trade-offs (Pros & Cons)

### Head-to-Head Comparison Matrix

| Dimension | MySQL (InnoDB) | PostgreSQL | MongoDB (WiredTiger) |
| :--- | :--- | :--- | :--- |
| **Data Model** | Relational (Strict tables + JSON col) | Object-Relational (Tables + native `JSONB`) | Document Store (Flexible BSON) |
| **Storage Engine** | Clustered Index B-Tree (PK = row) | Heap Table + Indexes pointing to CTID | WiredTiger B-Tree + compression |
| **Connection Model** | Thread-per-connection (lightweight) | Process-per-connection (`fork()`, needs PgBouncer) | Driver pool + threaded execution |
| **MVCC Mechanism** | Undo Log (in-place update, low bloat) | Multi-version tuples (needs `AUTOVACUUM`) | WiredTiger snapshot isolation |
| **Default Isolation** | `REPEATABLE READ` (uses Gap Locks) | `READ COMMITTED` (no Gap Locks) | Configurable Read/Write Concern |
| **ACID Transactions** | Very strong (multi-table) | Very strong + transactional DDL | Supported (multi-doc is costlier) |
| **Complex Queries / JOINs** | Solid for standard OLTP | Best-in-class (CTE, Window Fn, Partial/GIN) | Weak (`$lookup` degrades at scale) |
| **Horizontal Write Scale** | Not native (needs Vitess / ProxySQL) | Not native (needs Citus / app sharding) | Native Auto-Sharding + Replica Set |

### MySQL (InnoDB)

**Pros:**
- **Blazing-Fast Primary Key Lookups**: Because table data lives directly in the Primary Key B-Tree (*Clustered Index*), `WHERE id = ?` queries complete in a single B-Tree lookup without an extra heap hop.
- **Lower Direct Connection Overhead**: Thread-per-connection execution lets MySQL handle significantly more direct concurrent connections before requiring an external pooler.
- **Minimal Table Bloat on Heavy Updates**: InnoDB updates rows in place while keeping prior versions in the Undo Log, avoiding the aggressive dead-tuple bloat PostgreSQL faces on update-heavy tables.
- **Battle-Tested Ecosystem & Replication**: Ubiquitous across cloud providers, mature `binlog` Change Data Capture (CDC), and deep operational familiarity across engineering teams.

**Cons:**
- **Less Expressive SQL & Query Planner vs. PostgreSQL**: Weaker on deeply complex analytical queries, lacks native *Partial Indexes*, and offers a smaller extension ecosystem.
- **Gap Lock Deadlocks Under Default Isolation**: Default `REPEATABLE READ` uses Next-Key / Gap Locks that frequently trigger unexpected deadlocks when concurrent `INSERT`/`UPDATE` statements touch adjacent index ranges.
- **Severe Penalty for Random Primary Keys**: Because of Clustered Indexing, using random `UUID v4` Primary Keys causes B-Tree page splitting, disk fragmentation, and bloated secondary indexes.
- **Weaker JSON Indexing than `JSONB`**: MySQL's `JSON` type lacks PostgreSQL's flexible GIN indexing; indexing nested JSON paths requires Generated Columns.

### PostgreSQL

**Pros:**
- **Gold Standard for SQL & Data Integrity**: Highest ANSI SQL conformance, transactional DDL (`BEGIN; ALTER TABLE ...; ROLLBACK;`), Partial Indexes, Covering Indexes (`INCLUDE`), Window Functions, CTEs, and Exclusion Constraints.
- **Best Hybrid Relational + Document Engine (`JSONB` + GIN)**: Stores and indexes dynamic JSON structures at high speed inside the same ACID database, frequently eliminating the need to operate MongoDB separately.
- **Unmatched Extension Ecosystem**: Extends seamlessly into geospatial (`PostGIS`), time-series (`TimescaleDB`), and AI vector search (`pgvector`) without introducing another datastore.
- **Predictable MVCC Without Gap Lock Deadlocks**: Default `READ COMMITTED` avoids range gap locking on `SELECT ... FOR UPDATE`, making high-contention booking and ledger flows far easier to reason about.

**Cons:**
- **High RAM Cost for Direct Connections**: Process-per-connection (`fork()`) causes hundreds or thousands of direct app connections to exhaust RAM quickly; production deployments almost always require PgBouncer.
- **Table Bloat & `AUTOVACUUM` Maintenance**: Because every `UPDATE` writes a new tuple version to the heap, write-heavy tables bloat rapidly unless `AUTOVACUUM` is tuned properly (and Transaction ID wraparound must be monitored).
- **Index Write Amplification**: Modifying an indexed column forces updates across all indexes on that table to point to the new CTID (unless eligible for a *HOT update*).
- **No Native Horizontal Write Sharding**: Like MySQL, scaling writes across multiple shards requires extensions such as Citus or application-level sharding.

### MongoDB (WiredTiger)

**Pros:**
- **Flexible Schema & Rapid Product Iteration**: Effortlessly stores polymorphic entities (marketplace catalogs, CMS content) without blocking `ALTER TABLE` schema migrations on huge tables.
- **Single-Lookup Reads for Nested Entities**: Embedded documents fetch a parent record and its child items in a single BSON read without multi-table `JOIN`s.
- **Built-In Horizontal Scaling & High Availability**: Replica Sets (automatic primary election/failover) and Native Auto-Sharding are first-class features designed for multi-terabyte write distribution.
- **High Developer Ergonomics**: BSON maps cleanly to Go structs and JSON APIs, backed by an expressive Aggregation Pipeline for document transformations.

**Cons:**
- **Poor Fit for Complex Relations & Heavy `JOIN`s**: Cross-collection `$lookup` (especially across shards) is far slower than relational `JOIN`s; many-to-many graphs often devolve into fragile denormalization and stale duplicated data.
- **Higher Overhead for Multi-Document ACID Transactions**: Although supported, multi-document transactions—especially across shards—carry significantly higher latency and write-conflict overhead than RDBMS transactions.
- **16 MB Document Limit & Higher Storage/RAM Footprint**: Single documents hit a hard 16 MB cap (making unbounded arrays dangerous), and storing field names inside every BSON document increases storage and WiredTiger RAM usage.
- **Silent Data Corruption Without Schema Discipline**: Schemaless freedom can backfire across large teams—a single buggy deployment can write `"100"` (string) alongside `100` (int) unless strict `JSON Schema Validation` is enforced.

## 7. When to Use vs When to Avoid

### Practical Decision Framework

- **Choose PostgreSQL (Strongest Default for Modern Backends)** when:
  - Building fintech, payments, e-commerce, ticketing, B2B SaaS, or any relational domain demanding strict ACID consistency and complex analytical queries.
  - Needing relational tables **plus** dynamic JSON attributes (`JSONB` + GIN Index)—in most cases, this removes any need to operate MongoDB separately.
- **Choose MySQL (InnoDB)** when:
  - Workloads are classic high-volume OLTP dominated by Primary Key lookups and heavy row updates where avoiding PostgreSQL vacuum bloat matters, or when your organization already operates mature MySQL / Vitess / PlanetScale infrastructure.
- **Choose MongoDB** when:
  - Data is genuinely polymorphic and rapidly evolving (extreme multi-category product catalogs, CMS, dynamic configuration trees, high-volume event ingestion) accessed primarily as self-contained documents without cross-entity joins.
  - Native horizontal write sharding is required from the outset beyond single-node vertical limits.

### When to Avoid
- **Avoid MongoDB** simply to skip upfront schema design on inherently relational domains (orders, wallets, accounting)—the long-term consistency tax is far higher than writing SQL migrations.
- **Avoid connecting directly to PostgreSQL without a Connection Pooler** across Kubernetes microservices with dozens of pods opening hundreds of connections each.
- **Avoid MySQL** if your roadmap relies heavily on complex JSON containment queries, Partial Indexes, or extensions like `PostGIS` / `pgvector`.

> See also the macro paradigm guide in [SQL vs NoSQL](../sql-vs-nosql/README.en.md) and the deep dive on Postgres internals in [PostgreSQL](../../tools-and-technologies/postgresql/README.en.md).

## 8. Key Observability Metrics (Monitoring Dashboard)

- **MySQL — `mysql_global_status_innodb_buffer_pool_reads` vs `read_requests` (Ratio)**: Tracks InnoDB Buffer Pool Hit Ratio (target > 99%). Drops indicate the working set no longer fits in RAM and disk reads are spiking.
- **MySQL — `mysql_global_status_innodb_deadlocks` (Counter)**: Detects deadlock spikes (frequently driven by Gap Locks under `REPEATABLE READ`).
- **PostgreSQL — `pg_stat_user_tables_n_dead_tup` & `pg_stat_activity` Waiting on `Lock` (Gauge)**: Tracks dead-tuple accumulation (signaling lagging `AUTOVACUUM`) and sessions blocked on row/table locks.
- **MongoDB — `mongodb_ss_wt_cache_bytes_currently_in_the_cache` & Eviction Rate (Gauge/Rate)**: When WiredTiger cache utilization crosses 80–95%, application threads are forced into cache eviction, causing severe p99 latency spikes.
- **MongoDB — `mongodb_replset_member_optime_date` Lag (Gauge)**: Tracks replication delay between Primary and Secondary nodes in a Replica Set.

## 9. Real-World Case Studies

### Datastore Re-Alignment Across an 18-Million SKU E-Commerce Platform

- **The Engineering Problem**:
  A fast-growing marketplace initially built all backend services on **MongoDB** to ship dynamic product categories quickly. Once order volume reached 15,000 orders/hour, two critical bottlenecks emerged: first, merchant wallets, partial refunds, and financial reconciliation required strict consistency across 5 collections, causing MongoDB multi-document transactions to suffer recurring write conflicts and pushing checkout p99 latency to 2.8 seconds. Simultaneously, a separate identity/CMS service running on **MySQL InnoDB** experienced a 4x surge in disk write IOPS after migrating Primary Keys from `BIGINT AUTO_INCREMENT` to random `UUID v4`.

- **The Architectural Solution**:
  1. **Migrating Financial & Order Domains to PostgreSQL (+ PgBouncer)**: All transactional tables (`orders`, `payments`, `merchant_ledgers`) were moved to **PostgreSQL** for deterministic ACID transactions, Partial Indexes, and analytical reconciliation queries, fronted by PgBouncer in `transaction` mode so 40 Go pods shared 80 PostgreSQL server connections.
  2. **Focusing MongoDB Where It Excels**: MongoDB remained dedicated to the **Product Catalog Service** (18 million highly polymorphic SKU documents with embedded variant specs), using a composite `(merchant_id, category_id)` shard key and strict `JSON Schema Validation`.
  3. **Fixing InnoDB Clustered Index Fragmentation in MySQL**: The user/CMS service on **MySQL InnoDB** replaced random `UUID v4` Primary Keys with time-ordered **UUIDv7** (`BINARY(16)`), restoring sequential append writes at the end of the clustered B-Tree.

- **The Engineering Outcome**:
  - Checkout p99 latency fell from **2,800ms** to **42ms** with **0** ledger reconciliation discrepancies.
  - MySQL cluster disk write IOPS dropped **68%** after switching from random UUIDv4 to sequential UUIDv7 keys.
  - Catalog teams retained the ability to launch new product categories in MongoDB within hours without DDL locks impacting transactional checkout.

## 10. Production Gotchas

1. **MySQL: Using Random `UUID v4` as an InnoDB Primary Key**: Because InnoDB physically sorts rows inside the Primary Key B-Tree (*Clustered Index*), inserting random UUIDs scatters writes across random pages—triggering constant page splits, disk fragmentation, and degraded insert throughput.  
   *Mitigation*: Use `BIGINT AUTO_INCREMENT`, `ULID`, or time-ordered `UUIDv7` stored as `BINARY(16)` rather than `VARCHAR(36)`.
2. **PostgreSQL: Skipping PgBouncer & Neglecting `AUTOVACUUM`**: Opening 1,000 direct connections from Go pods to PostgreSQL burns gigabytes of RAM in `fork()` processes and triggers severe CPU context switching, while update-heavy tables without tuned `autovacuum_vacuum_scale_factor` suffer heavy table bloat.  
   *Mitigation*: Always deploy PgBouncer in production and monitor `n_dead_tup` on high-churn tables.
3. **MongoDB: Unbounded Arrays (> 16 MB) & Monotonic Hot Shard Keys**: Appending comments or event logs indefinitely into a single embedded array eventually breaks the hard 16 MB document limit; picking a monotonically increasing `created_at` shard key funnels 100% of writes to a single *hot shard*.  
   *Mitigation*: Move unbounded sub-collections into separate collections (*bucket/reference pattern*) and pick high-cardinality, evenly distributed shard keys.
4. **The "MongoDB Is Automatically Faster Than SQL" Myth**: On relational lookups or multi-entity transactions, MongoDB is often slower than properly indexed PostgreSQL or MySQL. Real speed comes from matching your data model and indexing strategy to access patterns, not from the SQL vs. NoSQL label.

## 11. Key Takeaways

1. **MySQL (InnoDB)** excels at classic OLTP workloads with ultra-fast PK lookups (*Clustered Index*), lower direct connection overhead (*thread-based*), and minimal update bloat—but trails PostgreSQL on complex analytics/JSON indexing and is sensitive to random PKs and Gap Lock deadlocks.
2. **PostgreSQL** is the strongest general-purpose default for modern backends thanks to full SQL compliance, strict ACID transactions, rich extensions, and hybrid **`JSONB` + GIN Indexing**—provided you pair it with **PgBouncer** and maintain **`AUTOVACUUM`**.
3. **MongoDB (WiredTiger)** shines for polymorphic self-contained documents fetched without heavy `JOIN`s and workloads demanding **native horizontal sharding**—but is a poor substitute for relational multi-entity financial ledgers.
4. **Match the Engine to Access Patterns, Not Hype**: Start with a strong relational default (typically PostgreSQL) while your system evolves, and introduce MongoDB or MySQL deliberately when workload profiles clearly justify their architectural strengths.
