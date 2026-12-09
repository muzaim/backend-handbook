# High-Throughput Ticketing Backend Engineering Handbook

> Baca versi bahasa Inggris: [English Version](README.en.md)

Panduan rekayasa backend studi kasus nyata (*real-case handbook*) dari hulu ke hilir untuk merancang, membangun, dan mengoptimalkan sistem penjualan tiket bertrafik tinggi (*high-throughput ticketing platform*) seperti konser musik, festival, bioskop, dan event olahraga.

Berbeda dengan 10 layer kamus konsep di root repositori yang bersifat referensi per topik, handbook ini dirancang sebagai **kurikulum berurutan 15 bab** yang menggunakan satu skenario sistem utuh (**100.000 concurrent users memperebutkan 5.000 tiket konser**), satu skema basis data PostgreSQL kanonik, dan satu stack produksi yang konsisten dari Bab 01 hingga Bab 15.

---

## Stack Teknologi Utama

- **Backend & Web Framework**: Golang + Gin (Layered Architecture + Event-Driven Architecture)
- **Primary Database**: PostgreSQL (+ PgBouncer connection pooling)
- **In-Memory Cache & Coordination**: Redis (atomic operations, Lua scripting, distributed locking, waiting room)
- **Message Broker**: RabbitMQ (exchanges, worker pools, delayed TTL+DLX queues, DLQ)
- **Edge & Load Balancer**: Nginx
- **Monitoring & Observability**: Prometheus + Grafana + OpenTelemetry
- **Load Testing**: k6

---

## Prasyarat Pembaca

Handbook ini ditujukan untuk **Backend / Full-Stack Developer** yang sudah memahami:
1. Dasar pembuatan REST API dengan Golang (Gin / `net/http`) dan *goroutine*.
2. Dasar query SQL, relasi tabel, dan transaksi di PostgreSQL.
3. Dasar key-value caching dengan Redis dan konsep HTTP status codes.

Belum familiar dengan konsep fondasi tertentu? Setiap bab menautkan langsung ke materi fondasi yang relevan di 10 layer utama repositori [Kamus Backend High-Throughput](../../README.md).

---

## Peta Kurikulum & Relasi Antar Bab (15 Bab)

```
+-----------------------------------------------------------------------------+
| FASE 1: FONDASI SKALA, ARSITEKTUR, KONKURENSI, & PENAHAN LONJAKAN TRAFIK    |
|  01. High-Throughput Fundamentals --> 02. Ticketing System Architecture     |
|                 |                                    |                      |
|                 v                                    v                      |
|  03. Concurrency Control <------> 04. Redis & Caching --> 05. Flash Sale    |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| FASE 2: PEMROSESAN ASINKRON, RESERVASI, PEMBAYARAN, KURSI, & EVENT-DRIVEN   |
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
| FASE 3: OPTIMASI PRODUKSI, OBSERVABILITAS, BENCHMARK, & INTERVIEW           |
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

## Daftar Bab Lengkap (Urutan Belajar Disarankan)

Setiap folder bab berisi dokumentasi bilingual: `README.md` (Bahasa Indonesia) dan `README.en.md` (English).

### Fase 1: Fondasi, Arsitektur, Konkurensi, & Flash Sale
1. [01. Introduction to High-Throughput Systems](01-high-throughput-fundamentals/README.md) — Throughput, concurrency, parallelism, latency, RPS vs concurrent users, bottleneck, dan perhitungan kapasitas sistem 100.000 user.
2. [02. Ticketing System Architecture](02-ticketing-architecture/README.md) — Arsitektur end-to-end (`Client -> Nginx -> Rate Limiter -> Waiting Room -> API -> Redis -> RabbitMQ -> Worker -> PostgreSQL -> Payment Gateway`) dengan diagram Mermaid & ASCII.
3. [03. Concurrency Control & Race Condition](03-concurrency-control/README.md) — Lost update, dirty read & isolation level, overselling, `SELECT ... FOR UPDATE`, optimistic vs pessimistic locking, atomic update, deadlock, dan simulasi rebutan tiket terakhir di Go + PostgreSQL.
4. [04. Redis & Caching Strategy](04-redis-and-caching/README.md) — Arsitektur Redis, cache-aside/write-through/write-behind, TTL, invalidasi, atomic counter, distributed lock, Lua scripting, dan alasan Redis bukan satu-satunya source of truth stok.
5. [05. Flash Sale & Traffic Spike Handling](05-flash-sale-and-traffic-spike/README.md) — Studi kasus 100.000 user berebut 5.000 tiket: Nginx LB, token/leaky bucket rate limiting, virtual waiting room, admission control, connection pooling, dan backpressure.

### Fase 2: Asinkron, Reservasi, Pembayaran, Kursi, & Event-Driven
6. [06. Message Queue & Asynchronous Processing](06-message-queue-and-worker/README.md) — RabbitMQ vs Kafka vs Redis Streams, worker pool Go, manual ack, retry, DLQ, ordering, delivery semantics, dan idempotent consumer untuk order & payment.
7. [07. Ticket Reservation & Expiration](07-ticket-reservation-and-expiration/README.md) — State machine `AVAILABLE -> RESERVED -> PAID` (TTL 10 menit), Redis TTL, delayed queue RabbitMQ, background sweeper, dan race condition antara payment success vs expiration.
8. [08. Idempotency & Payment Processing](08-idempotency-and-payment/README.md) — `Idempotency-Key`, unique constraint DB, payment state machine, webhook HMAC verification, retry timeout frontend, dan payment reconciliation.
9. [09. Seat Selection & Seat Locking](09-seat-selection-and-locking/README.md) — Perebutan kursi bernomor `A1` oleh User A & B bersamaan: temporary seat lock Redis + DB constraint + checkout race condition di Go & PostgreSQL.
10. [10. Webhook & Event-Driven Architecture](10-webhook-and-event-driven-architecture/README.md) — Sync vs async webhook, event-driven Ticketing <-> Payment Service, exponential backoff, duplicate event, Transactional Outbox Pattern, eventual consistency, dan pengantar Saga.

### Fase 3: Optimasi Produksi, Observabilitas, Load Testing, & Interview
11. [11. Database Optimization](11-database-optimization/README.md) — Indexing & composite index, `EXPLAIN ANALYZE`, N+1 query, PgBouncer, partitioning, read replica, serta perbandingan query buruk vs teroptimasi.
12. [12. Monitoring & Observability](12-monitoring-and-observability/README.md) — Metrics/logs/traces, Prometheus, Grafana, OpenTelemetry, P50/P95/P99 latency, error rate, DB pool, queue lag, alerting, dan desain dashboard flash sale.
13. [13. Load Testing & Performance Benchmarking](13-load-testing/README.md) — Load, stress, spike, dan soak testing menggunakan k6 (skenario bertahap 1.000 VU, 10.000 VU, dan konseptual 100.000 VU) tanpa klaim benchmark fiktif.
14. [14. Production System Design Case Study](14-production-system-design/README.md) — Blueprint produksi end-to-end 100.000 user vs 5.000 tiket: arsitektur, skema DB lengkap, API, workflow, queue, Redis, concurrency, failure handling, scaling, monitoring, dan trade-offs.
15. [15. Backend Technical Interview Preparation](15-technical-interview-preparation/README.md) — 12+ pertanyaan interview teknis backend ticketing beserta jawaban natural ala senior backend engineer, follow-up probes, dan jebakan umum.

---

## Shared Domain Model & State Machine Kanonik

Seluruh cuplikan kode Go (Gin) dan SQL di bab 03–14 berbagi skema inti yang sama agar pembaca dapat melihat bagaimana satu sistem utuh dibangun:

- **Tabel PostgreSQL**: `events`, `ticket_tiers` (`CHECK (available_stock >= 0)`), `seats` (`UNIQUE (event_id, seat_code)`), `reservations` (TTL 10 menit), `orders` (`UNIQUE (user_id, idempotency_key)`), `payments` (`UNIQUE (provider_ref)`), `idempotency_keys`, dan `outbox_events`.
- **State Machine Tiket**:
  ```
  AVAILABLE ---> RESERVED (TTL 10 menit) ---> PAID
       ^               |
       |               | (Expired / Payment Failed)
       +---------------+
  ```
- **Redis Keyspace**: `stock:tier:{tier_id}`, `lock:seat:{event_id}:{seat_code}`, `queue:waiting:{event_id}`, `ratelimit:user:{user_id}`, `idemp:{user_id}:{idempotency_key}`.
- **RabbitMQ Exchanges & DLQ**: `ticketing.orders`, `ticketing.reservations` (delayed TTL + DLX), `ticketing.webhooks`, dan `ticketing.dlx`.
