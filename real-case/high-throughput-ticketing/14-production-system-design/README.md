# 14. Production System Design Case Study: High-Throughput Ticketing Platform

> Baca versi bahasa Inggris: [English Version](README.en.md)

Bab ini menyatukan seluruh komponen dari Bab 01 hingga Bab 13 ke dalam satu **Production System Design Blueprint** end-to-end yang siap dijadikan acuan desain arsitektur produksi maupun presentasi *system design review*.

**Skenario Jangkar (*Anchor Scenario*):**
**Platform menjual 5.000 tiket konser (campuran *General Admission* & *VIP Numbered Seats* seperti kursi `A1`). Sebanyak 100.000 *concurrent users* mengakses aplikasi bersamaan saat penjualan dibuka (`T = 00:00:00`).**

---

## 1. Problem Statement & Estimasi Kapasitas

### 1.1 Persyaratan Fungsional (*Functional Requirements*)
1. **Event & Inventory Browsing**: Pengguna dapat melihat detail konser, kategori tiket (*General Admission* dan *VIP Numbered Seats*), serta ketersediaan peta kursi (*seat map*).
2. **Virtual Waiting Room**: Saat lonjakan *flash sale*, pengguna masuk ke antrean virtual terurut dan dilepas secara bertahap menggunakan *admission token* bertanda tangan kriptografi.
3. **Ticket Reservation (TTL 10 Menit)**:
   - *General Admission* (GA): Pengguna memesan 1–4 tiket per transaksi tanpa memilih nomor kursi.
   - *VIP Numbered Seat*: Pengguna memilih kursi spesifik (mis. `A1`, `A2`) yang terkunci eksklusif selama **10 menit**.
4. **Idempotent Payment & Settlement**: Pengguna menyelesaikan pembayaran sebelum TTL 10 menit habis melalui Payment Gateway eksternal; status tiket berubah dari `RESERVED` menjadi `PAID` berdasarkan *verified webhook*.
5. **Automatic Expiration & Release**: Jika pembayaran tidak selesai dalam 10 menit atau gagal, reservasi berubah menjadi `EXPIRED` dan stok/kursi otomatis kembali `AVAILABLE`.

### 1.2 Persyaratan Non-Fungsional (*Non-Functional Requirements* & SLO)
- **Strict Inventory Consistency (Zero Overselling & Zero Double-Booking)**: Total tiket terjual tidak pernah melampaui `5.000` (`CHECK (available_stock >= 0)`), dan satu kursi bernomor `A1` hanya boleh memiliki satu pemilik sah (`UNIQUE (event_id, seat_code)`).
- **Zero Double-Charge**: Retry akibat timeout jaringan atau *double-click* tidak pernah mendebit kartu pengguna lebih dari satu kali (`Idempotency-Key` + DB `UNIQUE`).
- **Latency Targets**:
  - `GET /v1/events/:event_id` (edge/cache hit): P99 < 50 ms
  - `POST /v1/waiting-room/join` & polling status: P99 < 80 ms
  - `POST /v1/events/:event_id/reservations`: P99 < 250 ms
  - `POST /v1/webhooks/payments` (fast ack): P99 < 100 ms
- **Availability**: >= 99,95% pada jendela penjualan aktif; kegagalan komponen non-kritis (email/PDF) tidak boleh memblokir checkout.

### 1.3 Back-of-the-Envelope Capacity Estimates

**Komposisi Inventori Target:**
- Total stok: **5.000 tiket** = **4.000 General Admission** (2 tier: `FESTIVAL-A` 2.500, `FESTIVAL-B` 1.500) + **1.000 VIP Numbered Seats** (mis. 50 baris x 20 kursi, termasuk `A1`).
- Rasio persaingan: `100.000 user / 5.000 tiket = 20:1` (95% pengguna tidak akan mendapatkan tiket dan harus ditangani dengan *fast-fail* yang ramah tanpa membebani PostgreSQL).

**Estimasi Beban Trafik & Komponen:**

| Dimensi Kapasitas | Rumus / Asumsi Estimasi | Angka Target Desain | Implikasi Arsitektur |
| :--- | :--- | :--- | :--- |
| **Peak Edge Burst RPS (`T = 00:00:00`)** | 100.000 user memuat halaman + menekan *Join Queue* dalam jendela 2–3 detik (rata-rata 1,5 req/user) | **50.000 – 75.000 RPS** | Aset statis & katalog dasar wajib dilayani CDN + Nginx cache; koneksi langsung ke DB pasti tumbang. |
| **Waiting Room Polling RPS** | ~90.000 user di ruang tunggu polling tiap 5 detik (dengan *jitter* ±1,5s) | **~18.000 RPS** | Wajib dilayani murni dari Redis (`ZSCORE`/`ZRANK`), 0 query ke PostgreSQL. |
| **Waiting Room Admission Rate** | Dilepas bertahap **500 – 1.000 user/detik** ke jalur reservasi | **~1.000 admitted/detik** | Membatasi *concurrency* aktif yang menyentuh jalur tulis agar PostgreSQL stabil. |
| **Peak Reservation Write RPS** | ~1.000 admitted/detik x 2 percobaan (termasuk bentrok kursi & retry) | **~2.000 RPS** (pra-filter Redis) -> **~600 – 1.000 TPS** efektif di PostgreSQL | Redis Lua *pre-filter* membuang request saat stok 0 sehingga DB hanya memproses kandidat valid. |
| **Redis Operations/sec & RAM** | Rate limit + Waiting Room + Seat/Stock Lua + Cache reads (~70k edge + 18k poll + 2k write) | **120.000 – 180.000 ops/s**; RAM kerja **< 512 MB** (siapkan 4 GB+ untuk headroom) | Pisahkan **Redis Cache** (`allkeys-lru`) dan **Redis Coordination** (`noeviction`), keduanya HA Multi-AZ. |
| **RabbitMQ Throughput** | 5.000–8.000 reservasi (termasuk yang gagal/expired) + order + webhook + outbox dalam ~5–15 menit | Puncak **1.500 – 3.000 msg/s** (rata-rata jauh lebih rendah) | Cluster 3-node RabbitMQ (Quorum Queues) sangat memadai dengan margin aman > 10x. |
| **PostgreSQL TPS & Storage** | Puncak **1.000 – 1.500 write TPS**; 1 event = ~10k reservations + 6k orders + 6k payments + 20k outbox (~15–25 MB/event; 100 event/tahun ~2–3 GB + index ~10 GB) | Primary **16 vCPU / 64 GB RAM NVMe** + 2 Read Replicas + PgBouncer (100–150 server conn) | Bottleneck bukan ukuran disk, melainkan *row lock contention* dan jumlah koneksi aktif. |
| **Stateless Go (Gin) Pods** | 1 pod Go (2 vCPU, 2 GB RAM) melayani ~1.500–2.500 RPS HTTP + Redis | **20 – 30 pods** (pre-warmed sebelum T=0) untuk API + **8 – 12 pods** Worker | *Pre-scaling* sebelum `T = 00:00:00` wajib dilakukan karena HPA terlalu lambat menahan lonjakan 2 detik pertama. |

---

## 2. Arsitektur Sistem End-to-End

Arsitektur memisahkan secara tegas **Edge Traffic Shaping**, **Stateless API + Redis Fast Path**, **Asynchronous Message Queue & Workers**, dan **ACID Relational Source of Truth**.

### 2.1 Diagram Arsitektur (Mermaid)

```mermaid
flowchart LR
    C["Client Web & Mobile (100k Users)"] --> CDN["CDN & Edge Cache"]
    CDN --> NGINX["Nginx Load Balancer (HA Active-Active)"]
    NGINX --> RL["Rate Limiter (Token Bucket Lua)"]
    RL --> WR["Virtual Waiting Room (Admission Control)"]
    WR --> API["Go / Gin API Cluster (Stateless 20-30 Pods)"]

    API <--> RC["Redis Cache Cluster (allkeys-lru)"]
    API <--> RCO["Redis Coordination Cluster (noeviction: Stock, Seat Lock, Queue, Idemp)"]
    API --> RMQ["RabbitMQ 3-Node Cluster (Orders, Reservations TTL+DLX, Webhooks, DLX)"]
    API --> PGB["PgBouncer Pool (Transaction Mode)"]

    RMQ --> W1["Order & Outbox Worker Pool"]
    RMQ --> W2["Expiration Worker Pool"]
    RMQ --> W3["Webhook & Reconciliation Worker Pool"]

    W1 --> PGB
    W2 --> PGB
    W2 <--> RCO
    W3 --> PGB

    PGB --> PGP["PostgreSQL Primary (ACID Source of Truth)"]
    PGP -. "Streaming Replication" .-> PGR["PostgreSQL Read Replicas"]
    API -. "Read-Only Catalog Miss" .-> PGR

    API -- "Outbound Checkout (Timeout + CB)" --> PGW["External Payment Gateway"]
    W3 -- "Reconciliation Poll" --> PGW
    PGW -- "Signed HTTPS Webhook (HMAC-SHA256)" --> NGINX
```

### 2.2 Diagram Arsitektur (ASCII Companion)

```text
[Client: 100k Concurrent Users]
             |
             v
    +------------------+
    |  CDN / Edge WAF  |  <-- Static assets, event page shell, DDoS filtering
    +------------------+
             |
             v
    +------------------+
    | Nginx LB (HA)    |  <-- TLS termination, least_conn, IP coarse limit, keepalive
    +------------------+
             |
             v
    +------------------+     +--------------------------------------------------+
    |  Rate Limiter    |<--->| Redis Coordination (noeviction, Sentinel/Cluster)|
    |  & Waiting Room  |     | - ratelimit:user:{uid}   - stock:tier:{tid}      |
    +------------------+     | - queue:waiting:{eid}    - lock:seat:{eid}:{code}|
             |               | - idemp:{uid}:{key}                              |
             | (Admitted     +--------------------------------------------------+
             |  Token)                               ^
             v                                       |
    +------------------+     +-----------------------+--------------------------+
    | Go/Gin API Pods  |<--->| Redis Cache (allkeys-lru): event & seatmap cache |
    | (Stateless x25)  |     +--------------------------------------------------+
    +------------------+
       |      |      |
       |      |      +------(Outbound HTTPS: Timeout + Circuit Breaker)------+
       |      |                                                              |
       |      v                                                              v
       |   +------------------------------------+                  +-------------------+
       |   | RabbitMQ 3-Node (Quorum Queues)    |                  | Payment Gateway   |
       |   | - ticketing.orders                 |                  | (Midtrans/Xendit/ |
       |   | - ticketing.reservations (TTL+DLX) |                  |  Stripe)          |
       |   | - ticketing.webhooks               |                  +-------------------+
       |   | - ticketing.dlx (*.dlq)            |                            |
       |   +------------------------------------+                            |
       |             |                                                       |
       |             v                                    (Async Signed HMAC Webhook)
       |   +------------------------------------+                            |
       |   | Go Worker Pools (Manual Ack + QoS) |<---------------------------+
       |   | - Expiration | Webhook | Outbox    |       (via Nginx -> API Fast Ack)
       |   +------------------------------------+
       |             |
       v             v
    +-------------------------------------------+
    | PgBouncer (HA, Transaction Pooling Mode)  |
    +-------------------------------------------+
             |                         |
             v                         v
    +------------------+      +----------------------+
    | PostgreSQL       |----->| PostgreSQL Read      |
    | Primary (ACID)   | repl | Replicas (x2)        |
    +------------------+      +----------------------+
```

### 2.3 Ringkasan Wiring End-to-End di Go (Gin)

Potongan kode berikut menunjukkan bagaimana lapisan `Middleware -> Handler -> Service -> Repository` di Go + Gin menghubungkan seluruh komponen infrastruktur secara *stateless* dan terukur:

```go
package main

import (
	"context"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/jackc/pgx/v5/pgxpool"
	"github.com/redis/go-redis/v9"
	amqp "github.com/rabbitmq/amqp091-go"
)

func buildRouter(
	dbPrimary *pgxpool.Pool,
	dbReplica *pgxpool.Pool,
	redisCoord *redis.Client,
	redisCache *redis.Client,
	amqpCh *amqp.Channel,
	mw MiddlewareSet,
	h HandlerSet,
) *gin.Engine {
	r := gin.New()
	r.Use(gin.Recovery(), mw.OpenTelemetryTrace(), mw.PrometheusMetrics())

	v1 := r.Group("/v1")
	{
		// 1. Read-heavy catalog & seat map (Redis Cache -> PG Read Replica)
		v1.GET("/events/:event_id", mw.IPRateLimit(100, time.Second), h.Event.GetEvent)
		v1.GET("/events/:event_id/seats", mw.IPRateLimit(60, time.Second), h.Event.GetSeatMap)

		// 2. Waiting room endpoints (pure Redis ZSET, zero PostgreSQL hit)
		wr := v1.Group("/waiting-room", mw.JWTAuth(), mw.UserTokenBucket(redisCoord, 5, time.Second))
		wr.POST("/:event_id/join", h.WaitingRoom.Join)
		wr.GET("/:event_id/status", h.WaitingRoom.Status)

		// 3. Admission-protected transactional write paths
		admitted := v1.Group("/", mw.JWTAuth(), mw.RequireAdmissionToken(redisCoord))
		{
			admitted.POST("/events/:event_id/reservations",
				mw.UserTokenBucket(redisCoord, 2, time.Second),
				h.Reservation.Create, // Redis Lua pre-filter -> PG Primary Tx -> RabbitMQ delayed TTL
			)
			admitted.POST("/orders",
				mw.RequireIdempotencyKey(redisCoord, dbPrimary),
				h.Order.Checkout, // PG Primary Tx -> Outbound Payment Gateway (outside Tx)
			)
			admitted.GET("/orders/:order_id", h.Order.GetStatus)
		}

		// 4. Inbound signed Payment Gateway webhook (no JWT, strict HMAC-SHA256 + fast 200 OK)
		v1.POST("/webhooks/payments",
			mw.VerifyHMACSignature(5*time.Minute),
			h.Webhook.IngestToRabbitMQ(amqpCh), // Publish to ticketing.webhooks -> 200 OK
		)
	}

	// Health & readiness probes for Kubernetes/Nginx
	r.GET("/healthz", func(c *gin.Context) { c.Status(http.StatusOK) })
	r.GET("/readyz", h.Health.CheckDeps(dbPrimary, redisCoord, amqpCh))
	return r
}
```

**Penjelasan Cara Kerja Kode:**
1. **Middleware Observabilitas Global**: `OpenTelemetryTrace()` mengekstrak `traceparent` dari header Nginx dan `PrometheusMetrics()` merekam histogram latensi per route sebelum masuk ke logika bisnis.
2. **Pemisahan Jalur Baca vs Tulis**: `GET /events/:event_id` hanya menyentuh `redisCache` dan `dbReplica`, sedangkan grup `admitted` wajib melewati `JWTAuth` dan `RequireAdmissionToken` sehingga pengguna yang belum lolos Waiting Room langsung ditolak di memori dengan `403`/`429` tanpa menyentuh PostgreSQL Primary.
3. **Middleware Idempotency di Jalur Checkout**: `RequireIdempotencyKey` mencegat `POST /orders` di lapisan *entry point* menggunakan kombinasi Redis `idemp:{user_id}:{key}` dan PostgreSQL `idempotency_keys` untuk menjamin *replay* aman saat timeout.
4. **Fast-Ack Webhook Terisolasi**: Endpoint `POST /webhooks/payments` tidak memakai JWT pengguna, melainkan `VerifyHMACSignature` dengan jendela *replay* 5 menit lalu langsung menerbitkan *raw event* ke RabbitMQ dan membalas `200 OK`.

---

## 3. Skema Database PostgreSQL & Strategi Indexing Lengkap

PostgreSQL Primary adalah **satu-satunya *authoritative source of truth***. Seluruh 8 tabel kanonik dirancang dengan *constraint* tingkat basis data agar *invariant* bisnis tetap terjaga meskipun terjadi *bug* aplikasi atau *failover* Redis.

### 3.1 DDL Lengkap 8 Tabel Kanonik

```sql
-- 1. Events
CREATE TABLE events (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name          VARCHAR(255) NOT NULL,
    venue         VARCHAR(255) NOT NULL,
    starts_at     TIMESTAMPTZ  NOT NULL,
    sale_opens_at TIMESTAMPTZ  NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- 2. Ticket Tiers (GA & VIP stock source of truth)
CREATE TABLE ticket_tiers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        UUID         NOT NULL REFERENCES events(id) ON DELETE RESTRICT,
    name            VARCHAR(100) NOT NULL, -- e.g. 'FESTIVAL-A', 'VIP-FRONT'
    price_cents     BIGINT       NOT NULL CHECK (price_cents >= 0),
    total_stock     INT          NOT NULL CHECK (total_stock >= 0),
    available_stock INT          NOT NULL CHECK (available_stock >= 0 AND available_stock <= total_stock),
    version         BIGINT       NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (event_id, name)
);

-- 3. Reservations (10-minute default TTL)
CREATE TABLE reservations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id   UUID        NOT NULL REFERENCES events(id),
    tier_id    UUID        NOT NULL REFERENCES ticket_tiers(id),
    user_id    UUID        NOT NULL,
    quantity   INT         NOT NULL CHECK (quantity > 0 AND quantity <= 4),
    status     VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'
                   CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '10 minutes'),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. Seats (Numbered VIP seats such as A1)
CREATE TABLE seats (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id       UUID        NOT NULL REFERENCES events(id),
    tier_id        UUID        NOT NULL REFERENCES ticket_tiers(id),
    seat_code      VARCHAR(20) NOT NULL, -- e.g. 'A1', 'A2'
    status         VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE'
                       CHECK (status IN ('AVAILABLE', 'RESERVED', 'PAID')),
    reserved_by    UUID        NULL,
    reservation_id UUID        NULL REFERENCES reservations(id),
    reserved_until TIMESTAMPTZ NULL,
    version        BIGINT      NOT NULL DEFAULT 0,
    UNIQUE (event_id, seat_code)
);

-- 5. Orders (1-to-1 with reservation, deduplicated per user + idempotency_key)
CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID         NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID         NOT NULL,
    total_cents     BIGINT       NOT NULL CHECK (total_cents >= 0),
    status          VARCHAR(30)  NOT NULL DEFAULT 'PENDING_PAYMENT'
                        CHECK (status IN (
                            'PENDING_PAYMENT', 'PAID', 'FAILED', 'EXPIRED',
                            'LATE_PAYMENT_NEEDS_REFUND', 'REFUNDED'
                        )),
    idempotency_key VARCHAR(128) NOT NULL,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, idempotency_key)
);

-- 6. Payments (Authoritative payment state machine)
CREATE TABLE payments (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id     UUID         NOT NULL REFERENCES orders(id),
    provider_ref VARCHAR(128) NOT NULL UNIQUE, -- External gateway transaction ID
    amount_cents BIGINT       NOT NULL CHECK (amount_cents >= 0),
    status       VARCHAR(20)  NOT NULL DEFAULT 'INITIATED'
                     CHECK (status IN ('INITIATED', 'PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- 7. Idempotency Keys (Durable request deduplication & response replay)
CREATE TABLE idempotency_keys (
    key           VARCHAR(128) NOT NULL,
    user_id       UUID         NOT NULL,
    request_hash  CHAR(64)     NOT NULL, -- SHA-256 hex digest of canonical payload
    status        VARCHAR(20)  NOT NULL DEFAULT 'IN_PROGRESS'
                      CHECK (status IN ('IN_PROGRESS', 'COMPLETED', 'FAILED')),
    response_code INT          NULL,
    response_body JSONB        NULL,
    locked_until  TIMESTAMPTZ  NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, key)
);

-- 8. Outbox Events (Transactional Outbox Pattern for reliable RabbitMQ publishing)
CREATE TABLE outbox_events (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(50)  NOT NULL, -- e.g. 'ORDER', 'RESERVATION'
    aggregate_id   UUID         NOT NULL,
    event_type     VARCHAR(100) NOT NULL, -- e.g. 'order.paid', 'reservation.expired'
    payload        JSONB        NOT NULL,
    status         VARCHAR(20)  NOT NULL DEFAULT 'PENDING'
                       CHECK (status IN ('PENDING', 'PUBLISHED', 'FAILED')),
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    published_at   TIMESTAMPTZ  NULL
);
```

### 3.2 Strategi Composite & Partial Indexing

```sql
-- Fast lookup tier per event (catalog read)
CREATE INDEX idx_ticket_tiers_event_id ON ticket_tiers (event_id);

-- Seat map rendering & filtering available seats per tier
CREATE INDEX idx_seats_event_tier_status ON seats (event_id, tier_id, status);

-- Fast release of numbered seats when a reservation expires
CREATE INDEX idx_seats_reservation_id ON seats (reservation_id)
    WHERE reservation_id IS NOT NULL;

-- Partial index for fallback expiration sweeper (hanya memindai baris ACTIVE!)
CREATE INDEX idx_reservations_active_expires_at ON reservations (expires_at)
    WHERE status = 'ACTIVE';

-- User order & reservation history lookups
CREATE INDEX idx_reservations_user_created ON reservations (user_id, created_at DESC);
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);

-- Reconciliation worker: cari pembayaran PENDING yang macet > 5 menit
CREATE INDEX idx_payments_pending_created ON payments (created_at)
    WHERE status IN ('INITIATED', 'PENDING');

-- Lookup payments by order_id
CREATE INDEX idx_payments_order_id ON payments (order_id);

-- Outbox relay worker: hanya memindai event PENDING tanpa full-table scan
CREATE INDEX idx_outbox_pending_created ON outbox_events (created_at)
    WHERE status = 'PENDING';

-- Cleanup job untuk idempotency_keys kedaluwarsa (> 24 jam)
CREATE INDEX idx_idempotency_created_at ON idempotency_keys (created_at);
```

**Alasan Teknis Pemilihan Partial Index:**
Pada sistem ticketing, >99% baris di `reservations` dan `outbox_events` pada akhirnya berstatus terminal (`COMPLETED`/`EXPIRED`/`PUBLISHED`). Dengan **Partial Index** (`WHERE status = 'ACTIVE'` dan `WHERE status = 'PENDING'`), ukuran B-Tree tetap sangat kecil (hanya ratusan atau ribuan baris aktif) sehingga selalu muat di *shared buffers* PostgreSQL dan waktu eksekusi *sweeper* tetap < 5 ms meskipun tabel berisi jutaan baris historis.

---

## 4. Kontrak Core REST API Endpoints

### 4.1 Daftar Endpoint Utama

| Method & Path | Auth & Required Headers | Deskripsi | Target Layer |
| :--- | :--- | :--- | :--- |
| `GET /v1/events/:event_id` | Public (optional JWT) | Detail event & stok ringkas per tier | CDN / Redis Cache -> PG Replica |
| `GET /v1/events/:event_id/seats?tier_id=...` | `Authorization: Bearer <JWT>` | Peta kursi VIP (`AVAILABLE`/`RESERVED`/`PAID`) | Redis Cache (short TTL 2s) -> PG Replica |
| `POST /v1/waiting-room/:event_id/join` | `Authorization: Bearer <JWT>` | Mendaftarkan user ke `queue:waiting:{event_id}` | Redis Coordination |
| `GET /v1/waiting-room/:event_id/status` | `Authorization: Bearer <JWT>` | Cek posisi antrean; mengembalikan `admission_token` jika giliran tiba | Redis Coordination |
| `POST /v1/events/:event_id/reservations` | `Authorization: Bearer <JWT>`, `X-Admission-Token` | Mengunci tiket GA atau kursi bernomor (`seat_codes`) selama 10 menit | Redis Lua -> PG Primary -> RabbitMQ |
| `POST /v1/orders` | `Authorization: Bearer <JWT>`, `X-Admission-Token`, `Idempotency-Key` | Membuat order & sesi pembayaran Payment Gateway secara idempotent | Redis Idemp -> PG Primary -> Payment Gateway |
| `GET /v1/orders/:order_id` | `Authorization: Bearer <JWT>` | Cek status akhir order & link e-ticket | PG Replica / Primary |
| `POST /v1/webhooks/payments` | `X-Webhook-Signature`, `X-Webhook-Timestamp` | Menerima callback status pembayaran dari Payment Gateway | HMAC Middleware -> RabbitMQ `ticketing.webhooks` |

### 4.2 Contoh Request & Response JSON

**1) Reservasi Kursi Bernomor VIP (`A1`) — `POST /v1/events/evt-001/reservations`**

Request Headers:
```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
X-Admission-Token: adm_v1.eyJ1aWQiOiJ1LTQyIiwiZWlkIjoiZXZ0LTAwMSIsImV4cCI6MTczNDAwMDkwMH0.sig
Content-Type: application/json
```

Request Body:
```json
{
  "tier_id": "2c8d1b54-9e77-4f6a-8c3e-111111111111",
  "quantity": 1,
  "seat_codes": ["A1"]
}
```

Response (`201 Created`):
```json
{
  "reservation_id": "9f10c3aa-4b2a-4c8d-9c01-222222222222",
  "event_id": "evt-001",
  "tier_id": "2c8d1b54-9e77-4f6a-8c3e-111111111111",
  "seat_codes": ["A1"],
  "quantity": 1,
  "status": "ACTIVE",
  "expires_at": "2026-10-10T03:10:00Z"
}
```

**2) Idempotent Checkout — `POST /v1/orders`**

Request Headers:
```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
X-Admission-Token: adm_v1.eyJ1aWQiOiJ1LTQyIiwiZWlkIjoiZXZ0LTAwMSIsImV4cCI6MTczNDAwMDkwMH0.sig
Idempotency-Key: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d
Content-Type: application/json
```

Request Body:
```json
{
  "reservation_id": "9f10c3aa-4b2a-4c8d-9c01-222222222222",
  "payment_method": "VIRTUAL_ACCOUNT_BCA"
}
```

Response (`201 Created` pada eksekusi pertama, atau `200 OK` saat *idempotent replay*):
```json
{
  "order_id": "77a1e8f0-1122-4334-8990-333333333333",
  "reservation_id": "9f10c3aa-4b2a-4c8d-9c01-222222222222",
  "status": "PENDING_PAYMENT",
  "total_cents": 150000000,
  "payment": {
    "payment_id": "88b2f901-2233-4445-9aa1-444444444444",
    "provider_ref": "pgw_tx_88291044",
    "payment_url": "https://pay.gateway.example/checkout/pgw_tx_88291044",
    "expires_at": "2026-10-10T03:10:00Z"
  }
}
```

### 4.3 Semantik HTTP Status Code

| Status Code | Arti Operasional di Sistem Ticketing | Aksi Client yang Diharapkan |
| :---: | :--- | :--- |
| **`200 OK`** | Pembacaan berhasil, *idempotent replay* mengembalikan respons asli, atau webhook berhasil di-enqueue. | Tampilkan data / lanjutkan sesi pembayaran. |
| **`201 Created`** | Reservasi baru atau order pembayaran baru berhasil dibuat di PostgreSQL. | Mulai *countdown* 10 menit / arahkan ke `payment_url`. |
| **`202 Accepted`** | Permintaan masuk antrean Waiting Room atau proses asinkron diterima. | Mulai polling status dengan interval *jittered*. |
| **`409 Conflict`** | Stok habis, kursi `A1` sudah terkunci user lain, reservasi sudah `EXPIRED`, atau request dengan `Idempotency-Key` sama masih `IN_PROGRESS`. | Minta user memilih kursi/tier lain atau tunggu 1–2 detik jika *in-flight*. |
| **`422 Unprocessable Entity`** | Validasi payload gagal (mis. `quantity > 4`), atau **`Idempotency-Key` dipakai ulang dengan payload berbeda** (*request hash mismatch*). | Jangan retry otomatis; perbaiki payload atau generate `Idempotency-Key` baru untuk niat baru. |
| **`429 Too Many Requests`** | Kuota Token Bucket per user/IP terlampaui. | Hormati header `Retry-After` dengan *exponential backoff*. |
| **`503 Service Unavailable`** | *Circuit breaker* Payment Gateway terbuka, *load shedding* aktif, atau DB sedang failover singkat. | Tampilkan status sibuk & retry terbatas dengan *backoff + jitter*. |

---

## 5. Workflow Reservasi Tiket (GA & Numbered Seat)

Seluruh reservasi mengikuti state machine kanonik:
```text
AVAILABLE ---> RESERVED (TTL 10 menit) ---> PAID
     ^                |
     |                | (Expired / Payment Failed / Cancelled)
     +----------------+
```

### 5.1 Jalur A: General Admission (GA) — High-Contention Counter
1. **Admission & Rate Limit Check**: Middleware memvalidasi tanda tangan `X-Admission-Token` dan kuota `ratelimit:user:{user_id}`.
2. **Redis Lua Pre-Filter (Sub-milidetik)**:
   Eksekusi skrip Lua atomik terhadap `stock:tier:{tier_id}`: jika `current < quantity`, langsung tolak dengan `409 Conflict` (**0 query ke PostgreSQL**); jika cukup, kurangi `DECRBY stock:tier:{tier_id} quantity`.
3. **PostgreSQL Authoritative Transaction (Primary)**:
   ```sql
   BEGIN;
   UPDATE ticket_tiers
      SET available_stock = available_stock - $1,
          version = version + 1,
          updated_at = NOW()
    WHERE id = $2
      AND available_stock >= $1
   RETURNING available_stock;

   INSERT INTO reservations (id, event_id, tier_id, user_id, quantity, status, expires_at)
   VALUES ($3, $4, $2, $5, $1, 'ACTIVE', NOW() + INTERVAL '10 minutes');
   COMMIT;
   ```
   Jika transaksi gagal/rollback (mis. `rows_affected == 0`), aplikasi **mengompensasi Redis** dengan `INCRBY stock:tier:{tier_id} quantity`.
4. **Penjadwalan Kedaluwarsa 10 Menit**:
   Publikasikan pesan `reservation.created` ke `ticketing.reservations` (delay queue dengan `x-message-ttl = 600000` ms -> DLX ke `reservation.expired.queue`).

### 5.2 Jalur B: VIP Numbered Seat (`A1`) — Exact Seat Exclusivity
Saat User A dan User B mengklik kursi `A1` di milidetik yang sama:
1. **Redis Distributed Seat Lock (Fast Gatekeeper)**:
   Urutkan `seat_codes` secara leksikografis (mis. `["A1", "A2"]`) untuk mencegah *deadlock*, lalu kunci di Redis:
   `SET lock:seat:{event_id}:A1 <owner_token> NX PX 600000`.
   User B langsung menerima `409 Conflict` dalam < 2 ms tanpa menyentuh PostgreSQL.
2. **PostgreSQL Pessimistic Row Lock & Atomic Claim (Primary)**:
   User A masuk ke transaksi PostgreSQL Primary:
   ```sql
   BEGIN;
   -- Kunci baris kursi secara deterministik (ORDER BY seat_code ASC)
   SELECT id, status FROM seats
    WHERE event_id = $1 AND seat_code = ANY($2)
    ORDER BY seat_code ASC
      FOR UPDATE;

   -- Verifikasi di aplikasi bahwa semua kursi berstatus 'AVAILABLE'
   INSERT INTO reservations (id, event_id, tier_id, user_id, quantity, status, expires_at)
   VALUES ($3, $1, $4, $5, $6, 'ACTIVE', NOW() + INTERVAL '10 minutes');

   UPDATE seats
      SET status = 'RESERVED',
          reserved_by = $5,
          reservation_id = $3,
          reserved_until = NOW() + INTERVAL '10 minutes',
          version = version + 1
    WHERE event_id = $1 AND seat_code = ANY($2) AND status = 'AVAILABLE';

   UPDATE ticket_tiers
      SET available_stock = available_stock - $6,
          updated_at = NOW()
    WHERE id = $4 AND available_stock >= $6;
   COMMIT;
   ```
   Jika salah satu kursi tidak `AVAILABLE` atau terjadi kegagalan DB, transaksi di-rollback dan lock Redis dilepas aman melalui skrip Lua *compare-and-delete* (memastikan hanya pemilik `<owner_token>` yang dapat menghapus lock).

### 5.3 Mekanisme Kedaluwarsa Ganda (*Dual-Layer Expiration*)
1. **Primary Trigger (RabbitMQ Delayed TTL + DLX)**: Tepat pada menit ke-10, pesan masuk ke `Expiration Worker`. Worker menjalankan transaksi PostgreSQL:
   - `UPDATE reservations SET status = 'EXPIRED' WHERE id = $1 AND status = 'ACTIVE' RETURNING tier_id, quantity;`
   - Jika 0 baris berubah (artinya sudah `COMPLETED`/`PAID` atau sudah `EXPIRED`), worker langsung `Ack` (*idempotent no-op*).
   - Jika 1 baris berubah: kembalikan kursi `seats.status = 'AVAILABLE'` (`reserved_by = NULL`, `reservation_id = NULL`), tambahkan `ticket_tiers.available_stock = available_stock + quantity`, lalu sinkronkan ulang Redis (`INCRBY stock:tier:{tier_id}` & hapus `lock:seat:*`).
2. **Fallback Safety Net (DB Sweeper Job)**: Cron/worker berjalan setiap 30 detik mengeksekusi query berbasis partial index `idx_reservations_active_expires_at`:
   ```sql
   SELECT id FROM reservations
    WHERE status = 'ACTIVE' AND expires_at <= NOW()
    ORDER BY expires_at ASC
    LIMIT 200
      FOR UPDATE SKIP LOCKED;
   ```
   Menjamin tidak ada tiket "hantu" yang tertahan selamanya meskipun pesan RabbitMQ sempat hilang saat gangguan broker.

---

## 6. Workflow Pembayaran, Idempotency & Webhook

### 6.1 Idempotent Checkout & Timeout-Retry Replay
1. **Fast-Path & Durable Idempotency Guard**:
   - Client mengirim `Idempotency-Key` (UUIDv4 per sesi checkout).
   - Backend menghitung `request_hash = SHA256(reservation_id + payment_method)`.
   - Cek Redis `idemp:{user_id}:{key}` -> jika ada respons `COMPLETED` dan `request_hash` cocok, langsung replay respons (`200 OK`).
   - Jika cache miss, jalankan `INSERT INTO idempotency_keys ... ON CONFLICT (user_id, key) DO NOTHING`:
     - Jika baris sudah ada dengan `request_hash` **berbeda** -> tolak **`422 Unprocessable Entity`**.
     - Jika baris sudah ada dan status `IN_PROGRESS` (`locked_until > NOW()`) -> tolak **`409 Conflict`** (*request concurrent sedang diproses*).
     - Jika baris sudah `COMPLETED` -> kembalikan `response_code` & `response_body` tersimpan.
2. **Pembuatan Order Lokal (DB Transaction Pendek)**:
   - Kunci baris `reservations` (`SELECT ... FOR UPDATE`), pastikan `status = 'ACTIVE'`, `user_id` cocok, dan `expires_at > NOW()`.
   - `INSERT INTO orders` (dijaga `UNIQUE (reservation_id)` & `UNIQUE (user_id, idempotency_key)`) dan `INSERT INTO payments (status = 'INITIATED')`.
   - **`COMMIT` segera!** Jangan pernah memanggil API Payment Gateway di dalam transaksi database.
3. **Outbound Call ke Payment Gateway (Di Luar Transaksi)**:
   - Teruskan `Idempotency-Key` (atau `order_id`) ke Payment Gateway dengan *timeout* ketat (mis. 5 detik) dan *Circuit Breaker*.
   - Setelah mendapat `provider_ref` & `payment_url`, update `payments SET status = 'PENDING', provider_ref = $1` dan simpan respons final ke `idempotency_keys` (`status = 'COMPLETED'`) serta cache Redis (`idemp:{user_id}:{key}`).
   - Jika client mengalami *read timeout* lalu mengirim ulang `POST /v1/orders` dengan `Idempotency-Key` yang sama, sistem langsung me-replay `payment_url` yang sama tanpa mendebit dua kali.

### 6.2 Asynchronous Signed Webhook & Transactional Outbox
1. **Edge Verification & Fast-Ack**:
   - `POST /v1/webhooks/payments` memverifikasi header `X-Webhook-Signature` (HMAC-SHA256 atas *raw body* dengan `hmac.Equal`) dan `X-Webhook-Timestamp` (maksimal selisih ±5 menit).
   - Event mentah dipublikasikan ke exchange `ticketing.webhooks` (`payment.webhook.received`) dengan *publisher confirm*, lalu API langsung membalas **`200 OK`** (< 50 ms) agar gateway tidak memicu badai retry.
2. **Webhook Worker & Transactional Outbox (Atomic Commit)**:
   Di dalam **satu transaksi PostgreSQL Primary**:
   - Kunci `payments` berdasarkan `provider_ref` (`SELECT ... FOR UPDATE`).
   - Terapkan **Payment State Machine** (`INITIATED/PENDING -> PAID | FAILED`; tolak transisi mundur/duplikat seperti `PAID -> PAID` atau `PAID -> FAILED` secara idempotent).
   - Kunci `orders` dan `reservations`:
     - **Kasus Normal (`reservations.status = 'ACTIVE'`)**: Ubah `payments -> PAID`, `orders -> PAID`, `reservations -> COMPLETED`, `seats -> PAID`, dan `INSERT INTO outbox_events (event_type = 'order.paid', status = 'PENDING')`.
     - **Race Condition Late Payment vs Expiration (`reservations.status = 'EXPIRED'`)**:
       Jika webhook `PAID` tiba pada menit ke-10:02 saat kursi sudah dilepas oleh `Expiration Worker`:
       - **Dilarang keras meng-overbook kembali kursi yang mungkin sudah dibeli user lain!**
       - Catat `payments.status = 'PAID'`, tandai `orders.status = 'LATE_PAYMENT_NEEDS_REFUND'`, dan tulis event `payment.refund.requested` ke `outbox_events` + picu alert operasional agar dana otomatis dikembalikan ke pembeli.
   - `Outbox Relay Worker` membaca `outbox_events WHERE status = 'PENDING'` (via partial index), menerbitkan `order.paid` ke `ticketing.orders` (untuk generator QR e-ticket & notifikasi email/push), lalu menandai `status = 'PUBLISHED'`.

### 6.3 Payment Reconciliation Worker
Setiap 2–5 menit, worker terpisah memindai `payments WHERE status IN ('INITIATED', 'PENDING') AND created_at < NOW() - INTERVAL '5 minutes'` (via `idx_payments_pending_created`), lalu menanyakan status resmi ke **Settlement/Status API Payment Gateway**. Jika ternyata sudah terbayar di gateway namun webhook-nya hilang di jaringan, worker memicu alur settlement idempotent yang sama persis dengan jalur webhook.

---

## 7. Arsitektur Message Queue & Worker Pool

### 7.1 Topologi RabbitMQ Kanonik

```text
[Go API / Outbox Relay]
   |
   +--> Exchange: ticketing.orders (topic)
   |       |-- rk: order.created ----------> q.order.notifications   --> Notification Worker
   |       +-- rk: order.paid -------------> q.eticket.generation    --> E-Ticket PDF/QR Worker
   |
   +--> Exchange: ticketing.reservations (direct)
   |       +-- rk: reservation.wait -------> q.reservation.delay.10m (TTL=600s, DLX=ticketing.reservations)
   |                                              | (after 10m)
   |                                              v (rk: reservation.expired)
   |                                         q.reservation.expired   --> Expiration Worker
   |
   +--> Exchange: ticketing.webhooks (direct)
   |       +-- rk: payment.webhook.received -> q.payment.webhooks    --> Webhook Settlement Worker
   |
   +--> Exchange: ticketing.dlx (topic)
           |-- rk: *.dead -----------------> q.orders.dlq
           |-- rk: *.dead -----------------> q.reservations.dlq
           +-- rk: *.dead -----------------> q.webhooks.dlq  (PagerDuty/Slack Alert!)
```

### 7.2 Konfigurasi Produksi Worker Pool (Go)

| Queue | Tipe Queue | Prefetch (`QoS`) | Jumlah Worker Pods | Kebijakan Retry & DLQ |
| :--- | :---: | :---: | :---: | :--- |
| `q.payment.webhooks` | Quorum Queue | `10` | 4 – 6 pods | Retry 5x via delay queue (2s, 10s, 30s, 2m, 5m) -> `q.webhooks.dlq` |
| `q.reservation.expired` | Quorum Queue | `20` | 2 – 4 pods | Retry 3x -> `q.reservations.dlq` (dilapisi DB Sweeper fallback) |
| `q.eticket.generation` | Quorum Queue | `5` (CPU-heavy PDF/QR) | 4 – 8 pods | Retry 5x -> `q.orders.dlq` |
| `q.order.notifications` | Quorum Queue | `25` (I/O-bound SMTP/Push) | 2 – 4 pods | Retry 5x -> `q.orders.dlq` |

**Aturan Wajib Konsumen Worker:**
1. **Manual Acknowledgement (`autoAck = false`)**: `Ack` hanya dikirim **setelah** transaksi PostgreSQL berhasil `COMMIT`.
2. **Idempotent Consumer**: Karena RabbitMQ memberikan *at-least-once delivery*, setiap handler wajib aman jika menerima pesan identik dua kali (mengandalkan `WHERE status = ...` atau tabel deduplikasi).
3. **Publisher Confirms + Persistent Delivery (`DeliveryMode = 2`)**: Mencegah pesan hilang di memori broker sebelum tertulis ke disk quorum.
4. **Graceful Shutdown**: Tangkap `SIGINT`/`SIGTERM`, hentikan `channel.Cancel()` agar tidak menerima pesan baru, tunggu *in-flight goroutines* selesai (maks 30 detik), baru tutup koneksi.

---

## 8. Strategi Redis & Caching

Redis dipecah menjadi **dua cluster logis/fisik terpisah** agar *cache eviction* tidak pernah menghapus data koordinasi kritis:
1. **Redis Cache Cluster (`maxmemory-policy allkeys-lru`)**: Cache baca katalog event dan peta kursi.
2. **Redis Coordination Cluster (`maxmemory-policy noeviction`, AOF `appendfsync everysec`, Sentinel/Cluster HA)**: Stok pre-filter, kunci kursi, waiting room, rate limiter, dan fast-path idempotency.

### 8.1 Canonical Redis Keyspace

| Key Pattern | Tipe Data | Cluster | TTL | Fungsi |
| :--- | :---: | :---: | :---: | :--- |
| `cache:event:{event_id}` | String (JSON) | Cache | 60s + jitter ±10s | Cache detail event & tier (`singleflight` anti-stampede) |
| `cache:seatmap:{event_id}:{tier_id}` | Hash / JSON | Cache | 2s – 3s | Snapshot peta kursi untuk meredam 100k viewer |
| `ratelimit:user:{user_id}` | Hash (Lua) | Coordination | 60s | Token Bucket per user untuk cegah bot & burst |
| `queue:waiting:{event_id}` | Sorted Set (`ZSET`) | Coordination | 6 jam | Antrean virtual terurut berdasarkan *arrival timestamp* |
| `stock:tier:{tier_id}` | String (Int) | Coordination | Durasi sale | Fast-path pre-filter stok via skrip Lua atomik |
| `lock:seat:{event_id}:{seat_code}` | String (`owner_token`) | Coordination | 600s (`PX 600000`) | Lock sementara kursi bernomor (mis. `A1`) via `SET NX PX` |
| `idemp:{user_id}:{idempotency_key}` | String (JSON) | Coordination | 24 jam | Fast-path lock & response cache untuk `POST /v1/orders` |

### 8.2 Mengapa Redis Bukan Satu-Satunya Source of Truth & Strategi Failover
Redis menggunakan replikasi asinkron; pada skenario *primary crash* sebelum replikasi selesai, beberapa decrement atau lock terakhir bisa hilang. Oleh karena itu:
- **PostgreSQL selalu menjadi penjaga kebenaran akhir**: `CHECK (available_stock >= 0)` dan `UNIQUE (event_id, seat_code)` memblokir segala bentuk *overselling* walau counter Redis sempat *stale* atau *reset*.
- **Prosedur Rehydrasi Pasca-Failover Redis**:
  1. Jika Redis Coordination mendeteksi *cold start* / *failover*, *Circuit Breaker* menahan sementara jalur pre-filter (atau me-route langsung ke DB dengan rate limit lebih ketat) selama **rehydration job** berjalan (< 3 detik).
  2. Job menghitung ulang nilai akurat dari PostgreSQL Primary:
     - `SELECT id, available_stock FROM ticket_tiers WHERE event_id = $1` -> `SET stock:tier:{tier_id} <available_stock>`
     - `SELECT seat_code, reserved_by, EXTRACT(EPOCH FROM (reserved_until - NOW())) FROM seats WHERE event_id = $1 AND status = 'RESERVED' AND reserved_until > NOW()` -> muat ulang `lock:seat:{event_id}:{seat_code}` dengan sisa TTL akurat.
  3. **Periodic Drift Reconciler**: Setiap 60 detik selama flash sale, bandingkan `stock:tier:{tier_id}` dengan `ticket_tiers.available_stock`; jika Redis lebih besar dari DB, turunkan nilai Redis agar *false positive* tidak membanjiri PostgreSQL.

---

## 9. Strategi Concurrency Control

Satu strategi locking tidak cocok untuk seluruh operasi. Sistem menggunakan **kombinasi selektif** sesuai profil *contention* masing-masing entitas di PostgreSQL dengan isolation level default **`READ COMMITTED`**:

| Operasi / Domain | Strategi Concurrency Control | Mekanisme Teknis | Alasan Pemilihan |
| :--- | :--- | :--- | :--- |
| **Stok General Admission (`ticket_tiers`)** | **Redis Lua Pre-Filter + PostgreSQL Atomic Conditional Update** | `UPDATE ticket_tiers SET available_stock = available_stock - $qty WHERE id = $id AND available_stock >= $qty` | Satu baris `ticket_tiers` diperebutkan ribuan request/detik (*hot row*). Atomic update menahan row lock hanya sepersekian milidetik (tanpa round-trip `SELECT` lalu `UPDATE`) dan tidak perlu *retry loop* seperti Optimistic Locking. |
| **Kursi Bernomor VIP (`seats`, mis. `A1`)** | **Redis Distributed Lock (`SET NX PX`) + PostgreSQL Pessimistic Lock (`SELECT ... FOR UPDATE`)** | Redis memblokir 99% tabrakan di < 2 ms; DB mengunci baris secara terurut (`ORDER BY seat_code ASC FOR UPDATE`) sebelum mengubah `AVAILABLE -> RESERVED`. | Satu kursi memiliki tepat 1 baris unik; mengurutkan lock berdasarkan `seat_code` menghilangkan risiko *deadlock* saat user memesan beberapa kursi sekaligus (`A1`, `A2`). |
| **Checkout & Payment State Machine (`reservations`, `orders`, `payments`)** | **Pessimistic Lock (`SELECT ... FOR UPDATE`) + Unique Constraints** | Mengunci `reservations` dan `payments` saat transisi `ACTIVE -> COMPLETED` atau `PENDING -> PAID` agar bertarung secara serial melawan `Expiration Worker`. | Menjamin atomisitas antara *late payment webhook* dan *expiration job*; transaksi sangat singkat (< 10 ms) dan hanya menyentuh 1 user. |
| **Admin Update Harga / Metadata Tier** | **Optimistic Locking (`version`)** | `UPDATE ticket_tiers SET price_cents = $1, version = version + 1 WHERE id = $2 AND version = $3` | *Contention* sangat rendah; menghindari menahan row lock panjang selama admin mengedit formulir. |
| **Sweeper & Outbox Worker Multi-Instance** | **Non-Blocking Row Claim (`FOR UPDATE SKIP LOCKED`)** | `SELECT id FROM reservations WHERE status = 'ACTIVE' AND expires_at <= NOW() LIMIT 200 FOR UPDATE SKIP LOCKED` | Memungkinkan banyak pod worker memproses batch secara paralel tanpa saling mengunci atau memproses baris yang sama. |

**Mengapa tidak menggunakan `SERIALIZABLE` Isolation Level?**
Pada beban 1.000+ write TPS terhadap baris *hot* yang sama (`ticket_tiers`), `SERIALIZABLE` memicu *serialization failure* (`SQLSTATE 40001`) massal yang memaksa aplikasi mengulang transaksi berkali-kali (*retry storm*) dan menjatuhkan throughput secara drastis. `READ COMMITTED` yang dipadukan dengan *atomic conditional update*, `SELECT ... FOR UPDATE`, dan `CHECK`/`UNIQUE` constraints memberikan jaminan integritas setara untuk domain ticketing dengan throughput jauh lebih tinggi.

---

## 10. Failure Handling & Resilience Matrix

| Skenario Kegagalan | Blast Radius | Mitigasi Otomatis & Fallback | Jaminan Konsistensi Data | Prosedur Recovery & Rekonsiliasi |
| :--- | :--- | :--- | :--- | :--- |
| **1. Redis Crash / Primary Failover** | Waiting room polling tersendat sementara; pre-filter & cache miss melonjak. | Sentinel/Cluster failover otomatis (~5–15 detik); Nginx mengaktifkan *strict IP rate limit* darurat; jalur checkout degradasi sementara dengan *concurrency semaphore* ketat langsung ke PostgreSQL. | **Zero overselling**: PostgreSQL `CHECK` & `UNIQUE` tetap menjadi penjaga akhir. | Jalankan *rehydration script* otomatis pasca-failover untuk menyinkronkan `stock:tier:*` dan `lock:seat:*` dari PostgreSQL Primary. |
| **2. RabbitMQ Outage / Broker Partition** | Publikasi event langsung (`webhooks`, `reservations`) gagal sementara. | Cluster 3-node Quorum Queue menoleransi 1 node mati tanpa downtime. Jika seluruh cluster tak terjangkau: jalur order menulis ke tabel **`outbox_events`** di PostgreSQL; webhook mengembalikan `503` agar Payment Gateway melakukan retry terjadwal; DB Sweeper mengambil alih kedaluwarsa 10 menit. | **Zero lost events**: Transactional Outbox menyimpan semua event kritis secara ACID di PostgreSQL. | Begitu RabbitMQ pulih, `Outbox Relay Worker` otomatis menguras `outbox_events WHERE status = 'PENDING'` ke exchange target. |
| **3. PostgreSQL Primary Failover** | Write path (`reservations`, `orders`, `webhooks`) gagal selama jendela promosi Standby (15–30 detik). | Multi-AZ Synchronous/Semi-Sync Standby dipromosikan otomatis; PgBouncer mengarahkan ulang pool ke Primary baru; API mengembalikan `503 Service Unavailable` (*fail fast* dengan timeout 3s) sementara katalog tetap jalan dari Redis & Read Replicas. | Transaksi yang belum `COMMIT` di-rollback bersih; klien checkout aman melakukan retry dengan `Idempotency-Key` sama. | Validasi tidak ada *split-brain*, sambungkan ulang Read Replicas, dan sinkronkan *counter* Redis terhadap Primary baru. |
| **4. Payment Gateway Latency Spike / Timeout / 5xx** | Pengguna gagal memulai sesi bayar baru. | Panggilan gateway selalu berada **di luar transaksi DB** dengan timeout 5s + *Circuit Breaker* (terbuka jika error rate > 50% dalam 30s) -> *fail fast* `503`. | Slot koneksi PostgreSQL **tidak pernah habis**; pembayaran yang sudah sempat diproses di gateway terlindungi oleh `Idempotency-Key`. | `Payment Reconciliation Worker` memverifikasi status transaksi `INITIATED`/`PENDING` setelah gateway pulih. |
| **5. Worker Crash Mid-Job (OOM / Pod Eviction)** | 1–20 pesan *in-flight* (sesuai `QoS prefetch`) berhenti di tengah jalan. | Karena `autoAck = false`, RabbitMQ mendeteksi TCP putus dan otomatis melakukan *requeue* pesan ke worker sehat lain. | **Idempotent consumer** & state machine SQL mencegah pemrosesan ganda (e-ticket ganda atau pengembalian stok ganda). | Pantau metric restart pod; jika pesan gagal berulang akibat *poison pill*, pindahkan otomatis ke `*.dlq` untuk inspeksi. |
| **6. Webhook Delivery Failure (Hilang / Terlambat / Duplikat)** | Status order tertahan di `PENDING_PAYMENT` walau saldo user sudah terpotong, atau webhook datang berulang kali. | **Duplikat**: ditolak aman oleh state machine (`PAID -> PAID` = no-op). **Hilang/Terlambat**: `Payment Reconciliation Worker` melakukan *polling* status ke API Payment Gateway setiap 2–5 menit. **Late Webhook pasca-Expired**: tandai `LATE_PAYMENT_NEEDS_REFUND` dan picu auto-refund. | Pengguna tidak pernah kehilangan uang tanpa tiket, dan sistem tidak pernah overbook kursi yang sudah dilepas. | Rekonsiliasi harian (*end-of-day settlement report*) mencocokkan total mutasi gateway dengan tabel `payments`. |

---

## 11. Strategi Scaling & Pre-Warming Flash Sale

### 11.1 Timeline Pre-Warming Sebelum `T = 00:00:00`
Autoscaling reaktif (Kubernetes HPA berbasis CPU) membutuhkan 1–3 menit untuk *scale-out*, sementara lonjakan 100.000 user terjadi dalam **2 detik pertama**. Oleh karena itu wajib dilakukan **scheduled pre-warming**:

| Waktu | Aksi Operasional |
| :---: | :--- |
| **T - 60 menit** | *Pre-scale* pod Go API ke **25–30 pods** (set `minReplicas`), Worker Pools ke kapasitas puncak, dan Nginx HA nodes. Verifikasi Pod Disruption Budget (PDB). |
| **T - 30 menit** | Muat dan verifikasi `stock:tier:{tier_id}` di Redis Coordination terhadap `ticket_tiers.available_stock` di PostgreSQL; panaskan cache CDN & `cache:event:{event_id}`. |
| **T - 15 menit** | Pastikan koneksi pool PgBouncer dan `pgxpool` siap (`MinConns` aktif), periksa replication lag Read Replicas (< 100 ms), dan aktifkan halaman *countdown* Waiting Room di edge. |
| **T - 5 menit** | Buka ruang antrean Waiting Room (`POST /waiting-room/:event_id/join`) dengan rate admission = `0` agar 100.000 user masuk teratur sebelum jam buka tanpa menabrak API transaksi. |
| **T = 00:00:00** | Naikkan *admission rate* Waiting Room secara bertahap (mis. `250 -> 500 -> 1.000 user/detik`) sambil memantau latensi P99 PostgreSQL dan error rate di War Room Dashboard. |

### 11.2 Strategi Scaling Per Lapisan
1. **Stateless Go/Gin Horizontal Scaling**: Nol *in-memory session/lock*; setiap pod identik dan dapat ditambah/dikurangi dinamis di belakang Nginx `least_conn`.
2. **PgBouncer Transaction Pooling**:
   - 30 pod API + 12 pod Worker x 20 koneksi = ~840 koneksi klien -> dimultipleks oleh PgBouncer (`pool_mode = transaction`, `max_client_conn = 5000`, `default_pool_size = 100`) menjadi hanya **100 koneksi backend PostgreSQL Primary**.
   - **Catatan Go `pgx`**: Gunakan `pgx.QueryExecModeSimpleProtocol` atau *statement cache* yang kompatibel dengan *transaction pooling* (PgBouncer >= 1.21 mendukung *protocol-level prepared statements* dengan `max_prepared_statements`).
3. **PostgreSQL Read Replicas**: Mengalihkan seluruh bacaan berat (`GET /events`, `GET /seats` saat cache miss, `GET /orders` riwayat, dan query *reporting* admin) ke 2 Read Replicas. Jalur checkout/pembayaran selalu membaca dari **Primary** untuk menghindari *read-after-write replication lag*.
4. **Table Partitioning**: Tabel yang tumbuh linear tak terbatas (`orders`, `payments`, `outbox_events`, `idempotency_keys`) dipartisi per bulan (`PARTITION BY RANGE (created_at)`). Pembersihan data lama (> 6–12 bulan) cukup menggunakan `DROP TABLE` / `DETACH PARTITION` yang instan tanpa memicu beban *autovacuum* berat.
5. **Nginx Edge Tuning**:
   - `worker_processes auto; worker_connections 16384; multi_accept on;`
   - `upstream go_api { least_conn; keepalive 256; }` dengan `proxy_http_version 1.1; proxy_set_header Connection "";` untuk mencegah *ephemeral port exhaustion*.
   - Batasi `proxy_connect_timeout 2s; proxy_read_timeout 10s;` agar request macet segera diputus.

---

## 12. Strategi Monitoring, Observability & Alerting

### 12.1 Pemetaan Four Golden Signals
1. **Latency**: Histogram P50 / P95 / P99 per route Gin (`http_request_duration_seconds`), durasi query PostgreSQL, dan durasi panggilan Payment Gateway.
2. **Traffic**: Edge RPS di Nginx, Waiting Room queue length (`queue:waiting:{event_id}`), admission rate/detik, dan reservation attempts/detik.
3. **Errors**: Rasio HTTP `5xx` (target < 0,1%), rasio `409`/`429` (ekspektasi tinggi namun terkontrol saat sold-out), gagal verifikasi HMAC webhook, dan pesan masuk DLQ.
4. **Saturation**: Utilisasi CPU/RAM pod Go, `pgbouncer_pools_cl_waiting` (antrean koneksi DB), `pg_stat_activity` active/waiting locks, utilisasi RAM Redis Coordination, dan kedalaman queue RabbitMQ.

### 12.2 Desain Flash Sale War Room Dashboard (Grafana)
1. **Baris 1 — Traffic & Funnel Kesehatan Bisnis**: Concurrent Users di Waiting Room, Admission Rate/s, Reservation Success vs `409 Sold Out`, Conversion Rate (`RESERVED -> PAID`), dan Sisa Stok Real-Time per Tier.
2. **Baris 2 — API & Edge Performance**: Nginx RPS per status code (`2xx/4xx/5xx`), Go API P95/P99 Latency per endpoint kritis, Go Goroutine count & GC Pause.
3. **Baris 3 — Database & Redis Health**: PgBouncer active vs waiting clients, PostgreSQL TPS & Lock Wait Time, Read Replica Lag (ms), Redis ops/s, Cache Hit Ratio (target > 95%), dan Redis Memory Usage (khusus Coordination cluster).
4. **Baris 4 — Async Queue & Payment Health**: RabbitMQ Queue Depth & Consumer Lag, **DLQ Message Count**, Payment Gateway Latency & Circuit Breaker State, serta jumlah `LATE_PAYMENT_NEEDS_REFUND`.

### 12.3 Critical Alerting Thresholds (PagerDuty vs Slack)

| Alert Name | Kondisi Pemicu (PromQL / Metric) | Severity & Channel | Aksi Segera On-Call |
| :--- | :--- | :---: | :--- |
| **Inventory Invariant Breach** | `available_stock < 0` atau `paid_count > total_stock` | **SEV-1 (PagerDuty)** | Hentikan admission Waiting Room segera; audit log transaksi DB. |
| **API 5xx Error Spike** | `5xx rate > 1%` selama 1 menit pada jalur `/reservations` atau `/orders` | **SEV-1 (PagerDuty)** | Cek kesehatan PostgreSQL Primary, PgBouncer, dan log panic pod Go. |
| **PgBouncer Client Queueing** | `pgbouncer_pools_cl_waiting > 50` selama 30 detik | **SEV-1 (PagerDuty)** | Turunkan admission rate Waiting Room 50% untuk meredakan tekanan tulis. |
| **Webhook / Order DLQ Non-Zero** | `rabbitmq_queue_messages{queue=~".*\\.dlq"} > 0` | **SEV-1 (PagerDuty)** | Inspeksi *poison pill* atau error DB; pastikan tidak ada pembayaran sah gagal tersimpan. |
| **Redis Coordination RAM > 80%** | `redis_memory_used_bytes / redis_memory_max_bytes > 0.80` | **SEV-1 (PagerDuty)** | Cluster memakai `noeviction`; scale memory segera sebelum operasi tulis gagal `OOM`. |
| **Late Payment Race Detected** | `increase(orders_late_payment_refund_total[5m]) > 0` | **SEV-2 (Slack Ops)** | Pastikan refund otomatis sukses diproses & tidak ada keluhan tertunda. |
| **Payment Gateway P99 > 4s** | `histogram_quantile(0.99, pgw_latency_seconds) > 4` selama 2 menit | **SEV-2 (Slack Ops)** | Pantau status Circuit Breaker & koordinasi dengan status page gateway. |
| **Checkout P99 Latency > 500ms** | `histogram_quantile(0.99, http_req_dur{route="/v1/orders"}) > 0.5` | **SEV-2 (Slack Ops)** | Periksa *slow query* PostgreSQL atau saturasi CPU pod Go. |

### 12.4 OpenTelemetry Distributed Trace Propagation
Setiap request masuk di Nginx mendapat `traceparent` (W3C Trace Context). Go SDK secara otomatis menyuntikkan `trace_id` yang sama ke:
- Span HTTP Gin -> Span Redis (`go-redis` otel hook) -> Span SQL (`pgx` otel tracer) -> **AMQP Message Headers** (`headers["traceparent"]`) saat publish ke RabbitMQ -> diekstrak kembali oleh Go Worker saat memproses `Expiration`, `Webhook`, atau `E-Ticket`.
Hasilnya, engineer dapat menelusuri satu siklus hidup tiket dari klik tombol "Pesan" di menit ke-0 hingga webhook pembayaran di menit ke-7 dalam **satu *waterfall trace* utuh** (dengan *tail-based sampling* 100% untuk semua request error dan latensi > 500 ms, serta 1–5% untuk request sukses normal).

---

## 13. Trade-offs Keputusan Arsitektur Utama

Setiap pilihan arsitektur di produksi selalu menukar satu properti dengan properti lain. Tabel berikut merangkum **mengapa** setiap keputusan inti diambil dan **apa yang secara sadar dikorbankan**:

| Area Keputusan | Pilihan yang Diambil | Alternatif yang Dipertimbangkan | Mengapa Dipilih | Apa yang Dikorbankan (*Trade-off*) |
| :--- | :--- | :--- | :--- | :--- |
| **Traffic Shaping** | **Virtual Waiting Room (Redis ZSET + Admission Token)** | Direct First-Come-First-Served tanpa antrean | Mengubah lonjakan 100k user yang menghancurkan DB menjadi aliran terkontrol (500–1.000/detik) dengan pengalaman *fairness* yang jelas. | Tambahan kompleksitas frontend/backend (token, polling, state antrean) dan sedikit tambahan latensi masuk bagi pengguna yang datang duluan. |
| **Inventory Architecture** | **Redis Pre-Filter + PostgreSQL ACID Source of Truth** | (a) PostgreSQL-only, atau (b) Redis-only inventory | Menggabungkan kecepatan sub-milidetik Redis untuk membuang 95% request gagal dengan integritas ACID PostgreSQL (zero overselling). | Kompleksitas sinkronisasi dua state (butuh kompensasi saat rollback DB dan *rehydration* saat Redis failover). |
| **Message Broker** | **RabbitMQ (Quorum Queues + TTL/DLX)** | Apache Kafka / Redis Streams | Dukungan native *per-message/queue TTL + DLX* untuk pola delay 10 menit, *flexible routing* antar exchange, dan manajemen worker ACK per pesan yang sangat ergonomis. | Throughput agregat & retensi *event replay* jangka panjang tidak setinggi Kafka (namun 3.000 msg/s jauh di bawah batas RabbitMQ). |
| **Concurrency Control** | **Hybrid: Atomic Update (GA) + `FOR UPDATE` (Seat `A1`) + `READ COMMITTED`** | `SERIALIZABLE` global atau Optimistic Locking untuk semuanya | Menghindari *retry storm* pada hot row `ticket_tiers` sambil tetap menjamin eksklusivitas ketat dan bebas deadlock pada kursi bernomor. | Engineer harus disiplin memahami pola kunci yang berbeda per tabel (tidak satu pola seragam untuk seluruh kode). |
| **Database Connection Scaling** | **PgBouncer (`transaction` pooling mode)** | Direct pooling di aplikasi atau `session` pooling | Memultipleks ribuan koneksi dari 40+ pod Go ke ~100 koneksi PostgreSQL sehingga menghindari *context switching* & kehabisan RAM DB. | Fitur tingkat sesi PostgreSQL (seperti `LISTEN/NOTIFY`, *session-level temp tables*, atau `SET` variabel sesi persisten) tidak boleh dipakai di jalur transaksi ini. |
| **Event Reliability** | **Transactional Outbox (`outbox_events`)** | Dual-write langsung (DB commit + RabbitMQ publish) | Menghilangkan kondisi *split state* di mana DB sudah `PAID` namun publish RabbitMQ gagal sehingga e-ticket tidak pernah terbit. | Tambahan 1 penulisan baris di PostgreSQL per event, sedikit latensi ekstra (~50–200 ms) dari Relay Worker, dan kebutuhan *cleanup/partitioning* tabel outbox. |
| **Service Topology** | **Modular Monolith (Go/Gin API) + Focused Async Workers** | Microservices penuh (10+ service terpisah dengan DB sendiri) | Transaksi lintas `ticket_tiers`, `seats`, `reservations`, dan `orders` tetap berjalan dalam **1 ACID transaction PostgreSQL lokal** tanpa kerumitan *distributed 2PC/Saga* di jalur reservasi kritis. | Seluruh tim berbagi satu repositori/deploy unit API (dimitigasi dengan batas paket bersih `Handler -> Service -> Repository` dan *CI test suite* cepat). |
| **Post-Payment Fulfillment** | **Eventual Consistency untuk E-Ticket PDF & Email** | Generasi PDF & kirim SMTP sinkron saat checkout/webhook | Menjaga respons webhook < 100 ms dan melindungi checkout dari gangguan SMTP/PDF renderer. | Pembeli melihat status "Pembayaran Berhasil — E-Ticket sedang dibuat" selama 1–5 detik sebelum PDF muncul di aplikasi/email. |

---

## Ringkasan Blueprint Siap Produksi

Dengan menggabungkan **Waiting Room + Token Bucket** di tepi jaringan, **Redis Lua Pre-Filter + Seat Lock** di memori, **PostgreSQL ACID (`CHECK`, `UNIQUE`, Atomic Update, `FOR UPDATE`, Partial Indexes)** sebagai satu-satunya *source of truth*, **Idempotency-Key + HMAC Webhook + Transactional Outbox + Reconciliation** pada jalur pembayaran, serta **Pre-Warming + PgBouncer + Observability War Room**, sistem ticketing ini mampu melayani **100.000 concurrent users memperebutkan 5.000 tiket konser** dengan jaminan **zero overselling, zero double-booking, dan zero double-charge**.

---

**Navigasi Bab:**
- Bab Sebelumnya: [13. Load Testing & Performance Benchmarking](../13-load-testing/README.md)
- Bab Selanjutnya: [15. Backend Technical Interview Preparation](../15-technical-interview-preparation/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
