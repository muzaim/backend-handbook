# High-Throughput Ticketing Backend Engineering Handbook

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

An end-to-end real-world backend engineering handbook (*real-case track*) focused on designing, building, and optimizing high-throughput ticketing backends for concerts, festivals, cinemas, and major sporting events.

Unlike the 10 foundational reference layers at the repository root, this handbook is structured as a **sequential 15-chapter curriculum** anchored on a single unified production scenario (**100,000 concurrent users competing for 5,000 concert tickets**), one canonical PostgreSQL schema, and one consistent engineering stack from Chapter 01 through Chapter 15.

---

## Core Technology Stack

- **Backend & Web Framework**: Golang + Gin (Layered Architecture + Event-Driven Architecture)
- **Primary Database**: PostgreSQL (+ PgBouncer connection pooling)
- **In-Memory Cache & Coordination**: Redis (atomic operations, Lua scripting, distributed locking, waiting room)
- **Message Broker**: RabbitMQ (exchanges, worker pools, delayed TTL+DLX queues, DLQs)
- **Edge & Load Balancer**: Nginx
- **Monitoring & Observability**: Prometheus + Grafana + OpenTelemetry
- **Load Testing**: k6

---

## Prerequisites

This handbook is written for **Backend / Full-Stack Developers** who already understand:
1. Building REST APIs with Golang (Gin / `net/http`) and basic goroutine usage.
2. Core SQL queries, relational constraints, and PostgreSQL transactions.
3. Basic Redis key-value caching and HTTP status codes.

Need a refresher on a foundational concept? Each chapter cross-links directly to relevant reference topics in the 10-layer [High-Throughput Backend Handbook](../../README.en.md).

---

## Curriculum Roadmap & Chapter Dependencies (15 Chapters)

```
+-----------------------------------------------------------------------------+
| PHASE 1: SCALE FOUNDATIONS, ARCHITECTURE, CONCURRENCY, & TRAFFIC SPIKES     |
|  01. High-Throughput Fundamentals --> 02. Ticketing System Architecture     |
|                 |                                    |                      |
|                 v                                    v                      |
|  03. Concurrency Control <------> 04. Redis & Caching --> 05. Flash Sale    |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| PHASE 2: ASYNC WORKERS, RESERVATIONS, PAYMENTS, SEATS, & EVENT-DRIVEN       |
|  06. Message Queue & Worker --> 07. Ticket Reservation & Expiration (10m)   |
|                 |                                    |                      |
|                 v                                    v                      |
|  08. Idempotency & Payment <---> 09. Seat Selection & Locking               |
|                 |                                                           |
|                 v                                                           |
|  10. Webhook & Event-Driven Architecture (Outbox + Saga Intro)              |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| PHASE 3: PRODUCTION OPTIMIZATION, OBSERVABILITY, LOAD TESTING, & INTERVIEW  |
|  11. Database Optimization --> 12. Monitoring & Observability               |
|                 |                                    |                      |
|                 v                                    v                      |
|  13. Load Testing (k6) ------> 14. Production System Design (100k -> 5k)    |
|                                                      |                      |
|                                                      v                      |
|                                15. Backend Technical Interview Preparation  |
+-----------------------------------------------------------------------------+
```

---

## Complete Chapter Directory (Recommended Learning Order)

Each chapter folder contains bilingual documentation: `README.md` (Indonesian) and `README.en.md` (English).

### Phase 1: Foundations, Architecture, Concurrency, & Flash Sales
1. [01. Introduction to High-Throughput Systems](01-high-throughput-fundamentals/README.en.md) — Throughput, concurrency, parallelism, latency, RPS vs concurrent users, bottlenecks, and capacity estimation math for 100,000 users.
2. [02. Ticketing System Architecture](02-ticketing-architecture/README.en.md) — End-to-end architecture (`Client -> Nginx -> Rate Limiter -> Waiting Room -> API -> Redis -> RabbitMQ -> Worker -> PostgreSQL -> Payment Gateway`) with Mermaid & ASCII diagrams.
3. [03. Concurrency Control & Race Condition](03-concurrency-control/README.en.md) — Lost updates, dirty reads & isolation levels, overselling, `SELECT ... FOR UPDATE`, optimistic vs pessimistic locking, atomic updates, deadlocks, and a Go + PostgreSQL last-ticket contention simulation.
4. [04. Redis & Caching Strategy](04-redis-and-caching/README.en.md) — Redis internals, cache-aside/write-through/write-behind, TTL, invalidation, atomic counters, distributed locking, Lua scripting, and why Redis must never be the sole inventory source of truth.
5. [05. Flash Sale & Traffic Spike Handling](05-flash-sale-and-traffic-spike/README.en.md) — 100,000 users competing for 5,000 tickets: Nginx LB, token/leaky bucket rate limiting, virtual waiting room, admission control, connection pooling, and backpressure.

### Phase 2: Async Queues, Reservations, Payments, Seat Locking, & Event-Driven
6. [06. Message Queue & Asynchronous Processing](06-message-queue-and-worker/README.en.md) — RabbitMQ vs Kafka vs Redis Streams, Go worker pools, manual ack, retries, DLQs, ordering, delivery semantics, and idempotent consumers for orders & payments.
7. [07. Ticket Reservation & Expiration](07-ticket-reservation-and-expiration/README.en.md) — `AVAILABLE -> RESERVED -> PAID` lifecycle (10-minute TTL), Redis TTL, RabbitMQ delayed queues, background sweeper jobs, and payment-success vs expiration race conditions.
8. [08. Idempotency & Payment Processing](08-idempotency-and-payment/README.en.md) — `Idempotency-Key`, DB unique constraints, payment state machine, HMAC webhook verification, timeout retry flow, and payment reconciliation.
9. [09. Seat Selection & Seat Locking](09-seat-selection-and-locking/README.en.md) — Numbered seat `A1` contention by Users A & B: temporary Redis seat locks, PostgreSQL constraints, lock expiration, and checkout race conditions in Go & PostgreSQL.
10. [10. Webhook & Event-Driven Architecture](10-webhook-and-event-driven-architecture/README.en.md) — Sync vs async webhooks, event-driven Ticketing <-> Payment Service integration, exponential backoff, duplicate events, Transactional Outbox Pattern, eventual consistency, and Saga intro.

### Phase 3: Production Optimization, Observability, Load Testing, & Interviews
11. [11. Database Optimization](11-database-optimization/README.en.md) — PostgreSQL indexing, composite indexes, `EXPLAIN ANALYZE`, N+1 queries, PgBouncer, partitioning, read replicas, and bad-vs-optimized ticketing queries.
12. [12. Monitoring & Observability](12-monitoring-and-observability/README.en.md) — Metrics/logs/traces, Prometheus, Grafana, OpenTelemetry, P50/P95/P99 latency, error rate, DB pool saturation, queue lag, alerting, and a flash-sale monitoring dashboard design.
13. [13. Load Testing & Performance Benchmarking](13-load-testing/README.en.md) — Load, stress, spike, and soak testing using k6 (staged 1,000 VU, 10,000 VU, and conceptual 100,000 VU designs) with zero fabricated benchmark results.
14. [14. Production System Design Case Study](14-production-system-design/README.en.md) — End-to-end production blueprint for 100,000 users vs 5,000 tickets: architecture, full DB schema, API endpoints, workflows, queue topology, Redis strategy, concurrency, failure handling, scaling, monitoring, and trade-offs.
15. [15. Backend Technical Interview Preparation](15-technical-interview-preparation/README.en.md) — 12+ core ticketing backend interview questions with natural senior-engineer answers, follow-up probes, and red flags to avoid.

---

## Canonical Shared Domain Model & State Machine

All Go (Gin) and SQL snippets across Chapters 03–14 share one unified schema so every chapter fits together as a single production codebase:

- **PostgreSQL Tables**: `events`, `ticket_tiers` (`CHECK (available_stock >= 0)`), `seats` (`UNIQUE (event_id, seat_code)`), `reservations` (10-minute TTL), `orders` (`UNIQUE (user_id, idempotency_key)`), `payments` (`UNIQUE (provider_ref)`), `idempotency_keys`, and `outbox_events`.
- **Ticket State Machine**:
  ```
  AVAILABLE ---> RESERVED (10-min TTL) ---> PAID
       ^               |
       |               | (Expired / Payment Failed)
       +---------------+
  ```
- **Redis Keyspace**: `stock:tier:{tier_id}`, `lock:seat:{event_id}:{seat_code}`, `queue:waiting:{event_id}`, `ratelimit:user:{user_id}`, `idemp:{user_id}:{idempotency_key}`.
- **RabbitMQ Exchanges & DLQ**: `ticketing.orders`, `ticketing.reservations` (delayed TTL + DLX), `ticketing.webhooks`, and `ticketing.dlx`.
