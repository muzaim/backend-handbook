# 10. Webhook & Event-Driven Architecture pada Ticketing System

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada puncak penjualan **5.000 tiket konser** yang diperebutkan oleh **100.000 pengguna konkuren**, sekitar **4.500 pengguna** menyelesaikan pembayaran melalui Payment Gateway (Virtual Account, QRIS, dan kartu kredit) dalam jendela waktu 3 menit pertama. Payment Gateway mengirimkan notifikasi status transaksi secara paralel ke endpoint webhook `POST /api/v1/webhooks/payment` pada **Ticketing Service**.

Pada desain awal yang **sinkron (*synchronous webhook handler*)**, satu HTTP request webhook menjalankan seluruh rangkaian pekerjaan secara berurutan sebelum mengembalikan respons:

```text
POST /api/v1/webhooks/payment
  1. Verifikasi HMAC signature (1 ms)
  2. Update tabel payments, orders, reservations di PostgreSQL (15 ms)
  3. Generate QR code & render PDF e-ticket (650 ms)
  4. Upload PDF ke Object Storage S3/GCS (400 ms)
  5. Kirim email e-ticket via SMTP / Email API (1.800 ms)
  6. Update analitik & kirim push notification (900 ms)
  --> Total waktu eksekusi: ~3.766 ms (3,7 detik) — atau > 6 detik saat SMTP melambat!
```

Dampak kegagalan yang langsung terjadi di produksi:
- **Gateway Timeout & Retry Storm**: Payment Gateway menetapkan batas timeout ketat (umumnya **3–5 detik**). Begitu SMTP melambat hingga 5 detik, gateway memutus koneksi (*read timeout*), menganggap webhook gagal, lalu mengirim ulang webhook yang sama berkali-kali. Ribuan retry membanjiri pod API hingga CPU dan connection pool PostgreSQL habis.
- **Dual-Write Inconsistency**: Ketika backend mencoba memperbarui tabel `orders` menjadi `PAID` lalu langsung memanggil `rabbitmq.Publish("order.paid")` di luar transaksi database, sebuah crash atau network blip di antara kedua operasi tersebut menyebabkan **pesanan berstatus `PAID` di PostgreSQL tetapi event `order.paid` tidak pernah terbit**—pembeli sudah terpotong saldonya, namun e-ticket tidak pernah muncul di akun mereka.
- **Out-of-Order & Duplicate Delivery**: Akibat retry jaringan, event `payment.paid` tiba dua kali dari dua koneksi paralel, atau notifikasi `payment.pending` yang tertunda tiba **setelah** `payment.paid` sudah diproses dan menimpa status pesanan kembali menjadi `PENDING`.

**Solusi dengan Async Webhook, Event-Driven Architecture, & Transactional Outbox:**
Endpoint webhook dipangkas menjadi **fast receiver asinkron (< 20 ms)** yang hanya memverifikasi signature HMAC lalu memasukkan pesan ke RabbitMQ exchange `ticketing.webhooks` dan segera membalas `200 OK`. Pemrosesan domain dijalankan oleh worker asinkron dengan **idempotent event deduplication**, **monotonic state machine**, dan **Transactional Outbox Pattern** (`outbox_events` ditulis dalam satu transaksi ACID PostgreSQL yang sama dengan pembaruan `payments`/`orders`/`reservations`) sebelum **Outbox Relay Worker** menerbitkan event `order.paid` ke exchange `ticketing.orders` untuk dikonsumsi E-Ticket & Notification Service.

---

## 2. Apa Itu dan Buat Apa?

Untuk membangun komunikasi lintas layanan (**Ticketing Service <-> Payment Service <-> Notification/E-Ticket Service**) yang andal di skala flash sale, terdapat sembilan pilar konsep yang saling terhubung:

### A. Webhook Fundamentals (Push vs Polling & Fast 2xx Acknowledgment)
- **Webhook** adalah mekanisme komunikasi **HTTP Push (server-to-server callback)**: alih-alih Ticketing Service menanyakan status pembayaran berulang kali ke Payment Gateway (*polling* setiap 2 detik untuk 5.000 order = 2.500 HTTP request/detik yang memboroskan kuota API), Payment Service langsung mengirim HTTP `POST` begitu status pembayaran berubah.
- **Fast HTTP 2xx Acknowledgment**: Kontrak dasar webhook di produksi adalah penerima harus membalas `200 OK` (atau `202 Accepted`) **secepat mungkin (< 20–50 ms)** segera setelah keaslian payload terverifikasi dan pesan tersimpan dengan aman (*durably persisted*) di antrean atau database—bukan menunggu seluruh proses bisnis selesai.
- Untuk pendalaman konsep webhook secara umum (termasuk pola keamanan HMAC & timestamp anti-replay), lihat materi fondasi [Webhooks](../../../protocols-and-realtime/webhooks/README.md).

### B. Synchronous vs Asynchronous Webhook Processing
| Dimensi | Synchronous Webhook Processing | Asynchronous Webhook Processing (Standar Produksi) |
| :--- | :--- | :--- |
| **Tugas HTTP Handler** | Verifikasi + update DB + generate PDF + kirim email + push notif | Hanya verifikasi HMAC + timestamp + enqueue ke RabbitMQ `ticketing.webhooks` |
| **Latensi Respons** | 500 ms – 8.000 ms (sangat rentan timeout gateway) | **5 ms – 20 ms** (stabil meski downstream melambat) |
| **Isolasi Kegagalan** | SMTP/PDF down menyebabkan webhook `500` & memicu retry storm | SMTP/PDF down hanya menahan antrean consumer; pembayaran tetap tercatat `PAID` |
| **Skalabilitas** | Terikat concurrency HTTP server & batas timeout gateway | Worker dapat di-scale independen (*horizontal autoscaling* berbasis kedalaman queue) |

### C. Event-Driven Architecture (Decoupling Ticketing, Payment, & E-Ticket Services)
**Event-Driven Architecture (EDA)** memisahkan layanan menggunakan fakta bisnis yang tidak dapat diubah (*immutable domain events*) melalui message broker seperti RabbitMQ:
- **Payment Gateway / Payment Service** menerbitkan notifikasi webhook ke `ticketing.webhooks` (`payment.webhook.received`).
- **Ticketing Service** memvalidasi pembayaran, memperbarui `payments`, `orders`, dan `reservations`, lalu menerbitkan event domain `order.paid` (atau `order.refunded`) ke exchange `ticketing.orders`.
- **E-Ticket / Notification Service** dan **Analytics Service** berlangganan (*subscribe*) ke `ticketing.orders` secara independen. Penambahan layanan baru (misalnya Loyalty Points Service) tidak memerlukan perubahan kode pada Payment Service maupun jalur kritis checkout.
- Referensi konsep lengkap tersedia di [Event-Driven Architecture](../../../async-and-distributed-systems/event-driven-architecture/README.md).

### D. Event Producer dan Event Consumer
- **Event Producer**: Bertanggung jawab menghasilkan payload event terstruktur dengan metadata wajib (`event_id` UUID unik, `event_type`, `aggregate_id`, `sequence_version`, `occurred_at`), menjamin penulisan event tidak hilang menggunakan Transactional Outbox, serta mempublikasikan ke exchange yang tepat dengan *delivery mode persistent*.
- **Event Consumer**: Bertanggung jawab membaca pesan dengan **manual ACK/NACK**, membatasi laju konsumsi (`prefetch_count` / QoS), melakukan deduplikasi idempoten, memproses logika bisnis, serta meneruskan pesan rusak (*poison pill*) ke Dead Letter Exchange (`ticketing.dlx`) setelah batas retry terlampaui.

### E. Retry & Exponential Backoff (+ Jitter)
Kegagalan jaringan sementara (*transient failure*) pasti terjadi di kedua sisi:
1. **Sisi Pengirim Webhook (Payment Gateway -> Ticketing API)**: Jika webhook timeout atau menerima HTTP `5xx` / `429`, gateway mengulang pengiriman dengan jeda eksponensial: misalnya `1s -> 2s -> 4s -> 8s -> 16s -> ...` hingga batas maksimal (misalnya 24 jam).
2. **Sisi Event Consumer (Worker RabbitMQ)**: Jika downstream (PostgreSQL sementara sibuk atau SMTP rate-limited) gagal, consumer tidak boleh melakukan *immediate requeue* tanpa jeda (yang menyebabkan CPU 100% *tight retry loop*). Consumer menggunakan **Exponential Backoff + Full Jitter**:
   `delay = random(0, min(maxDelay, baseDelay * 2^attempt))`
   Penambahan **jitter** menyebarkan waktu percobaan ulang secara acak agar 2.000 pesan gagal tidak menghantam database pada milidetik yang sama (*thundering herd*). Setelah `maxAttempts` habis, pesan diparkir ke `ticketing.dlx` (`*.dlq`).

### F. Duplicate Event Handling (Idempotent Consumer)
Baik webhook HTTP maupun RabbitMQ beroperasi pada semantik **At-Least-Once Delivery**—pesan yang sama pasti sesekali terkirim lebih dari sekali (misalnya ACK consumer terputus sebelum sampai broker, atau gateway melakukan retry saat respons `200 OK` hilang di jaringan).
Solusinya adalah **Idempotent Event Table (`processed_events`)**: setiap consumer mencatat `(event_id, consumer_name)` dengan `PRIMARY KEY` di dalam **transaksi PostgreSQL yang sama** dengan pembaruan bisnis. Jika `INSERT ... ON CONFLICT DO NOTHING` menghasilkan `0 rows affected`, consumer tahu event tersebut sudah pernah diproses dan langsung mengembalikan `ACK` tanpa mengeksekusi efek samping ulang (tidak mengirim 2 email e-ticket atau memotong stok dua kali).

### G. Event Ordering (Monotonic State Machine & Sequence Version)
Pada sistem terdistribusi dengan banyak worker paralel dan retry jaringan, **urutan kedatangan event tidak pernah dijamin sama dengan urutan kejadiannya**:
- Contoh nyata: Event `payment.pending` (sequence `1`) tersendat di retry queue, sementara `payment.paid` (sequence `2`) langsung lolos dan mengubah order menjadi `PAID`. Lima detik kemudian, `payment.pending` datang terlambat. Atau pada kasus refund cepat, `payment.refunded` datang 50 ms sebelum `payment.paid`.
- **Mitigasi**:
  1. **Monotonic State Machine**: Tetapkan urutan transisi status yang hanya boleh bergerak maju (`INITIATED -> PENDING -> PAID -> REFUNDED`, atau `INITIATED -> PENDING -> FAILED`). Query SQL `UPDATE payments` wajib mencantumkan syarat transisi valid (misalnya `WHERE status IN ('INITIATED', 'PENDING')` saat memproses `PAID`), sehingga event `PENDING` yang datang belakangan tidak pernah bisa menurunkan status `PAID`.
  2. **Sequence Version (`event_version`)**: Sertakan angka versi monotonik dari sumber pembayaran (`last_event_version < $new_version`). Untuk kasus `payment.refunded` tiba sebelum `payment.paid`, consumer dapat melakukan *short delayed requeue* (menunggu state `PAID` terbentuk) atau mencatat status terminal `REFUNDED` secara eksplisit sesuai kebijakan rekonsiliasi.

### H. Transactional Outbox Pattern (Memecahkan Dual-Write Problem)
**Dual-Write Problem** terjadi ketika sebuah service harus memperbarui dua sistem penyimpanan terpisah yang tidak berbagi transaksi terdistribusi (PostgreSQL dan RabbitMQ):
- Jika `DB COMMIT` lalu `RabbitMQ Publish` dan pod crash di tengahnya -> **Data tersimpan, event hilang selamanya** (order `PAID`, e-ticket tidak pernah diterbitkan).
- Jika `RabbitMQ Publish` lalu `DB COMMIT` dan transaksi DB gagal/rollback -> **Event hantu (*ghost event*)** (e-ticket terbit untuk order yang gagal dibayar).

**Transactional Outbox Pattern** menghilangkan dual-write dengan memanfaatkan transaksi ACID tunggal PostgreSQL:
1. Consumer memproses `payment.webhook.received`, memperbarui `payments`, `orders`, `reservations`, **dan** menyisipkan baris event `order.paid` ke tabel `outbox_events` dalam **satu transaksi `BEGIN ... COMMIT`**.
2. Proses terpisah bernama **Outbox Relay Worker** secara periodik membaca baris `outbox_events` berstatus `PENDING` (menggunakan `SELECT ... FOR UPDATE SKIP LOCKED` agar aman dijalankan multi-replica), mempublikasikannya ke RabbitMQ exchange `ticketing.orders` dengan **Publisher Confirms**, lalu menandai baris tersebut `status = 'PUBLISHED', published_at = NOW()`.

### I. Eventual Consistency & Pengantar Saga Pattern
- **Eventual Consistency**: Karena penerbitan e-ticket berjalan asinkron melalui Outbox -> RabbitMQ -> E-Ticket Consumer, terdapat jeda alami sekitar **100–500 ms** antara saat status pembayaran berubah menjadi `PAID` dan saat QR/PDF e-ticket selesai diterbitkan. Backend dan UI harus merancang pengalaman yang eksplisit untuk kondisi sementara ini (status `PAID_ISSUING_TICKET` -> `TICKET_ISSUED`, ditambah polling singkat atau SSE/WebSocket).
- **Saga Pattern (Pengantar)**: Alur transaksi bisnis ticketing melintasi batas layanan (`Reserve Ticket -> Charge Payment -> Issue E-Ticket`) sehingga tidak bisa dibungkus satu transaksi ACID tunggal. **Saga** memecah transaksi terdistribusi menjadi rangkaian transaksi lokal yang masing-masing menerbitkan event/perintah ke langkah berikutnya; jika satu langkah gagal, Saga mengeksekusi **Compensating Transaction** (misalnya `Release Stock / Cancel Reservation` atau `Trigger Payment Refund`) untuk mengembalikan konsistensi bisnis.
  - **Choreography Saga**: Setiap layanan bereaksi terhadap domain event secara terdesentralisasi (cocok untuk 2–4 langkah sederhana seperti ticketing inti).
  - **Orchestration Saga**: Satu *Saga Orchestrator* terpusat mengatur langkah maju dan kompensasi (lebih mudah dipantau ketika langkah bercabang banyak, misalnya bundling tiket + hotel + asuransi + voucher).
  - Pendalaman penuh Saga Pattern dapat dibaca di [Saga Pattern](../../../async-and-distributed-systems/saga-pattern/README.md).

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Pada sistem ticketing berskala **100.000 concurrent users memperebutkan 5.000 tiket**:

1. **Menahan Ledakan Callback Pembayaran Secara Serentak**: Saat 4.500 pengguna membayar hampir bersamaan dalam 2–3 menit, Payment Gateway mengirimkan ratusan hingga ribuan webhook per detik. Fast async receiver (`< 20 ms`) memastikan tidak ada satu pun callback yang mengalami timeout dan memicu badai retry dari pihak gateway.
2. **Isolasi Beban Berat (PDF/QR/Email) dari Jalur Pembayaran Kritis**: Pembuatan PDF e-ticket dan pengiriman email membutuhkan CPU tinggi dan bergantung pada layanan eksternal (SMTP/SendGrid/SES) yang latensinya tidak stabil. Memisahkannya via `ticketing.orders` membuat pencatatan status `PAID` tetap secepat milidetik walau penyedia email sedang mengalami degradasi.
3. **Jaminan Zero Lost Event pada Transaksi Finansial**: Tanpa Transactional Outbox, rasio crash/timeout jaringan sebesar 0,5% saja pada 5.000 transaksi berarti **25 pembeli yang sudah membayar tidak pernah menerima e-ticket** dan langsung membanjiri customer support. Outbox menjamin *at-least-once publishing* secara deterministik.
4. **Ketahanan Terhadap Duplikasi & Out-of-Order di Multi-Pod Worker**: Dengan 10–20 pod worker RabbitMQ yang berjalan paralel, pesan bisa tumpang tindih atau terkirim ulang kapan saja. Kombinasi `processed_events` + monotonic state machine menjamin hasil akhir di database tetap akurat 100%.

---

## 4. Cara Kerjanya

### A. Alur End-to-End: Async Webhook -> Transactional Outbox -> Relay -> E-Ticket Consumer

```text
+-----------------+    HTTP POST /api/v1/webhooks/payment     +-----------------------------+
| Payment Gateway | ----------------------------------------> | Ticketing Webhook API (Gin) |
| (Midtrans /     |    (X-Signature + X-Timestamp + JSON)     | 1. Verify HMAC-SHA256       |
|  Stripe / Xendit| <---------------------------------------- | 2. Check replay window (5m) |
+-----------------+         HTTP 200 OK (< 20 ms)             | 3. Publish to RabbitMQ      |
                                                              +--------------+--------------+
                                                                             |
                                                                             | routing key:
                                                                             | payment.webhook.received
                                                                             v
                                                              +-----------------------------+
                                                              | Exchange: ticketing.webhooks|
                                                              | Queue: payment.webhook.q    |
                                                              +--------------+--------------+
                                                                             |
                                                                             v
+-------------------------------------------------------------------------------------------+
| Payment Webhook Consumer (Go Worker Pool, Manual ACK)                                     |
|                                                                                           |
|  BEGIN PostgreSQL TX                                                                      |
|    1. INSERT INTO processed_events(event_id, 'payment-webhook-consumer') ON CONFLICT ...  |
|       -> Jika 0 rows: duplikat! ROLLBACK & ACK pesan segera.                              |
|    2. UPDATE payments SET status = 'PAID' WHERE provider_ref = $1                         |
|       AND status IN ('INITIATED', 'PENDING')   <-- Monotonic State Guard!                 |
|    3. UPDATE orders SET status = 'PAID' & UPDATE reservations SET status = 'COMPLETED'    |
|    4. INSERT INTO outbox_events (aggregate_type='order', event_type='order.paid', ...)    |
|  COMMIT PostgreSQL TX  <-- Atomik! Bebas Dual-Write Problem!                              |
+-------------------------------------------------------------------------------------------+
                                                                             |
                                              Polling (SKIP LOCKED)          v
                                           +------------------------------------------------+
                                           | PostgreSQL Table: outbox_events                |
                                           | [id, aggregate_id, event_type, payload, status]|
                                           +-------------------------+----------------------+
                                                                     |
                                                                     v
                                           +------------------------------------------------+
                                           | Outbox Relay Worker (Publisher Confirms)       |
                                           | 1. SELECT ... WHERE status='PENDING'           |
                                           |    FOR UPDATE SKIP LOCKED LIMIT 50             |
                                           | 2. Publish ke Exchange: ticketing.orders       |
                                           |    (routing key: order.paid)                   |
                                           | 3. UPDATE status='PUBLISHED', published_at=NOW |
                                           +-------------------------+----------------------+
                                                                     |
                                                                     v
                                           +------------------------------------------------+
                                           | Exchange: ticketing.orders (Topic)             |
                                           +----------------+-------------------+-----------+
                                                            |                   |
                                          queue: eticket.q  |                   | queue: analytics.q
                                                            v                   v
                                           +-------------------------+   +------------------+
                                           | E-Ticket & Email Worker |   | Analytics Worker |
                                           | - Dedupe processed_evts |   | - Hitung revenue |
                                           | - Generate QR & PDF     |   | - Update metrics |
                                           | - Send Email            |   +------------------+
                                           +------------+------------+
                                                        | (Gagal > maxRetries)
                                                        v
                                           +-------------------------+
                                           | Exchange: ticketing.dlx |
                                           | Queue: order.paid.dlq   |
                                           +-------------------------+
```

### B. Alur Event Ordering & Monotonic Payment State Machine

```text
                    +-------------------------------------------+
                    |    Event: payment.pending (stale retry)   |
                    |    DITOLAK (no-op) karena status = PAID   |
                    +---------------------+---------------------+
                                          | (blocked by WHERE status IN ('INITIATED','PENDING'))
                                          v
+-----------+       +---------+       +------+       +----------+
| INITIATED | ----> | PENDING | ----> | PAID | ----> | REFUNDED |
+-----------+       +---------+       +------+       +----------+
                         |
                         | (gagal / expired)
                         v
                    +--------+
                    | FAILED |  (status terminal; tidak boleh balik ke PENDING/PAID tanpa rekonsiliasi)
                    +--------+
```

### C. Pengantar Saga Pattern: Happy Path vs Compensating Path

```text
[HAPPY PATH - Choreography / Orchestration]
  1. Reserve Ticket       2. Charge Payment        3. Issue E-Ticket
  (Ticket Service)        (Payment Service)        (E-Ticket Service)
  [RESERVED + Stock -1] -> [Payment PAID] -------> [QR/PDF Generated + Email Sent]

[FAILURE & COMPENSATING PATH A: Pembayaran Gagal / Expired]
  1. Reserve Ticket       2. Charge Payment (FAIL)
  [RESERVED + Stock -1] -> [Event: payment.failed]
        ^                          |
        |   Compensating Action:   |
        +--------------------------+
        Release Stock (+1) & Set Reservation = CANCELLED/EXPIRED

[FAILURE & COMPENSATING PATH B: Late Payment Setelah Reservasi Expired]
  1. Reservation Expired   2. Late Webhook: payment.paid tiba terlambat
  [EXPIRED + Stock +1]     [Payment PAID di Gateway, tapi kursi sudah diambil user lain!]
                                   |
                                   v
                           Compensating Action:
                           Publish `order.refund_requested` -> Payment Service eksekusi Auto-Refund
```

### D. Eventual Consistency Window di Sisi Pengguna (100–500 ms)

```text
t = 0 ms     User menyelesaikan bayar di halaman Payment Gateway & redirect ke /orders/{id}
t = 40 ms    Gateway kirim webhook `payment.paid` -> Ticketing API balas 200 OK (12 ms)
t = 95 ms    Payment Webhook Consumer COMMIT: orders.status='PAID', outbox_events='PENDING'
t = 160 ms   User polling GET /api/v1/orders/{id} -> status='PAID', eticket_status='ISSUING'
             (UI menampilkan: "Pembayaran berhasil! Sedang menerbitkan e-ticket Anda...")
t = 240 ms   Outbox Relay Worker mem-publish `order.paid` ke RabbitMQ `ticketing.orders`
t = 480 ms   E-Ticket Worker selesai generate QR/PDF -> UPDATE orders/etickets + kirim email
t = 650 ms   Polling berikutnya (atau SSE push) -> eticket_status='ISSUED', QR langsung tampil!
```

---

## 5. Cuplikan Logika Inti (Implementasi di Go, PostgreSQL, & RabbitMQ)

Seluruh kode di bawah menggunakan skema kanonik handbook (`orders`, `payments`, `reservations`, `outbox_events`) dan topologi exchange RabbitMQ (`ticketing.webhooks`, `ticketing.orders`, `ticketing.dlx`).

### 1. Skema PostgreSQL Kanonik (`outbox_events` & `processed_events`)

```sql
-- Tabel kanonik outbox_events untuk Transactional Outbox Pattern
CREATE TABLE outbox_events (
    id             UUID PRIMARY KEY,
    aggregate_type VARCHAR(64)  NOT NULL, -- contoh: 'order', 'payment'
    aggregate_id   UUID         NOT NULL, -- contoh: order_id
    event_type     VARCHAR(100) NOT NULL, -- contoh: 'order.paid', 'order.refund_requested'
    payload        JSONB        NOT NULL,
    status         VARCHAR(20)  NOT NULL DEFAULT 'PENDING'
                   CHECK (status IN ('PENDING', 'PUBLISHED', 'FAILED')),
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    published_at   TIMESTAMPTZ
);

-- Partial index agar Outbox Relay Worker hanya memindai baris PENDING yang sedikit
CREATE INDEX idx_outbox_events_pending
    ON outbox_events (created_at ASC)
    WHERE status = 'PENDING';

-- Tabel deduplikasi idempoten untuk seluruh Event Consumer
CREATE TABLE processed_events (
    event_id      VARCHAR(128) NOT NULL,
    consumer_name VARCHAR(64)  NOT NULL,
    processed_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (event_id, consumer_name)
);
```

**Penjelasan Cara Kerja Skema:**
1. `outbox_events` menyimpan setiap domain event secara persisten di PostgreSQL sebelum dikirim ke RabbitMQ.
2. **Partial index** `idx_outbox_events_pending WHERE status = 'PENDING'` menjaga query polling Outbox Relay tetap super cepat (sub-milidetik) meskipun tabel historis sudah menyimpan jutaan baris `PUBLISHED`.
3. `processed_events` menggunakan composite primary key `(event_id, consumer_name)` agar satu event (misalnya `order.paid`) dapat diproses tepat satu kali oleh `eticket-consumer` dan tepat satu kali pula oleh `analytics-consumer` tanpa saling memblokir.

---

### 2. Async Webhook Receiver (Gin + HMAC-SHA256 + RabbitMQ `ticketing.webhooks`)

```go
package webhook

import (
	"context"
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"io"
	"math"
	"net/http"
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	ExchangeWebhooks      = "ticketing.webhooks"
	RoutingKeyPaymentRecv = "payment.webhook.received"
	MaxReplaySkewSeconds  = 300 // toleransi replay window 5 menit
)

type PaymentWebhookPayload struct {
	EventID         string `json:"event_id"`
	EventType       string `json:"event_type"`       // payment.pending | payment.paid | payment.failed | payment.refunded
	SequenceVersion int64  `json:"sequence_version"` // versi monotonik per provider_ref
	ProviderRef     string `json:"provider_ref"`
	OrderID         string `json:"order_id"`
	AmountCents     int64  `json:"amount_cents"`
	OccurredAt      string `json:"occurred_at"`
}

type WebhookHandler struct {
	webhookSecret []byte
	amqpCh        *amqp.Channel
}

func NewWebhookHandler(secret string, ch *amqp.Channel) *WebhookHandler {
	return &WebhookHandler{
		webhookSecret: []byte(secret),
		amqpCh:        ch,
	}
}

// HandlePaymentWebhook memverifikasi signature dan enqueue ke RabbitMQ dalam < 20 ms
func (h *WebhookHandler) HandlePaymentWebhook(c *gin.Context) {
	// 1. Batasi ukuran body (maks 256 KB) untuk mencegah memory exhaustion
	rawBody, err := io.ReadAll(io.LimitReader(c.Request.Body, 256*1024))
	if err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "failed to read request body"})
		return
	}

	// 2. Validasi timestamp anti-replay (tolak request yang usianya > 5 menit)
	tsHeader := c.GetHeader("X-Webhook-Timestamp")
	tsUnix, err := strconv.ParseInt(tsHeader, 10, 64)
	if err != nil || math.Abs(float64(time.Now().Unix()-tsUnix)) > MaxReplaySkewSeconds {
		c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid or expired webhook timestamp"})
		return
	}

	// 3. Verifikasi HMAC-SHA256 pada "<timestamp>.<rawBody>" secara constant-time
	sigHeader := c.GetHeader("X-Webhook-Signature")
	if !h.verifyHMAC(tsHeader, rawBody, sigHeader) {
		c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid webhook signature"})
		return
	}

	// 4. Validasi minimal struktur JSON sebelum masuk antrean
	var payload PaymentWebhookPayload
	if err := json.Unmarshal(rawBody, &payload); err != nil || payload.EventID == "" || payload.ProviderRef == "" {
		c.JSON(http.StatusBadRequest, gin.H{"error": "malformed webhook payload"})
		return
	}

	// 5. Enqueue secara persisten ke RabbitMQ exchange ticketing.webhooks (timeout ketat 1s)
	ctx, cancel := context.WithTimeout(c.Request.Context(), 1*time.Second)
	defer cancel()

	err = h.amqpCh.PublishWithContext(ctx,
		ExchangeWebhooks,
		RoutingKeyPaymentRecv,
		false, // mandatory
		false, // immediate
		amqp.Publishing{
			ContentType:  "application/json",
			DeliveryMode: amqp.Persistent, // tulis ke disk RabbitMQ agar tahan broker restart
			MessageId:    payload.EventID,
			Timestamp:    time.Now().UTC(),
			Body:         rawBody,
		},
	)
	if err != nil {
		// Balas 503 agar Payment Gateway melakukan retry dengan exponential backoff
		c.JSON(http.StatusServiceUnavailable, gin.H{"error": "queue temporarily unavailable"})
		return
	}

	// 6. Fast ACK 200 OK (< 20 ms) — pemrosesan DB, e-ticket, & email berjalan asinkron!
	c.JSON(http.StatusOK, gin.H{
		"received": true,
		"event_id": payload.EventID,
	})
}

func (h *WebhookHandler) verifyHMAC(timestamp string, body []byte, providedSig string) bool {
	mac := hmac.New(sha256.New, h.webhookSecret)
	mac.Write([]byte(timestamp))
	mac.Write([]byte("."))
	mac.Write(body)
	expected := hex.EncodeToString(mac.Sum(nil))
	return hmac.Equal([]byte(expected), []byte(providedSig))
}
```

**Penjelasan Cara Kerja Async Webhook Receiver:**
1. **Proteksi Ukuran & Replay Attack**: `io.LimitReader` membatasi payload di 256 KB, sementara `X-Webhook-Timestamp` memastikan penyerang tidak bisa memutar ulang (*replay*) request sah yang disadap berjam-jam sebelumnya.
2. **Constant-Time HMAC Comparison**: `hmac.Equal` membandingkan tanda tangan digital tanpa kebocoran *timing side-channel*, menghitung HMAC atas gabungan `timestamp + "." + rawBody`.
3. **Zero Business Logic di HTTP Layer**: Handler **tidak** membuka transaksi PostgreSQL panjang, tidak me-render PDF, dan tidak menghubungi server SMTP. Handler hanya melakukan `PublishWithContext` dengan `DeliveryMode: amqp.Persistent` ke exchange `ticketing.webhooks`.
4. **Sinyal Retry yang Tepat**: Jika RabbitMQ sementara tidak terjangkau, handler mengembalikan `503 Service Unavailable` agar Payment Gateway otomatis menjadwalkan retry dengan exponential backoff. Begitu pesan diterima broker, handler langsung membalas `200 OK` dalam `< 20 ms`.
5. **Catatan Produksi Concurrency AMQP**: Di produksi, `amqp.Channel` pada `amqp091-go` tidak *goroutine-safe* untuk `Publish` konkuren, sehingga `h.amqpCh` dibungkus *channel pool* (atau publisher terdedikasi dengan *Publisher Confirms*) agar aman dipanggil ratusan goroutine Gin secara bersamaan.

---

### 3. Idempotent Payment Consumer + Monotonic State Guard + Transactional Outbox Writer

Worker ini mengonsumsi pesan dari `ticketing.webhooks` (`payment.webhook.received`), menjaga deduplikasi dan urutan state, lalu menulis perubahan `payments`/`orders`/`reservations` dan event `order.paid` ke `outbox_events` dalam **satu transaksi ACID PostgreSQL**.

```go
package worker

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"time"

	"github.com/google/uuid"
)

const paymentConsumerName = "payment-webhook-consumer"

var (
	ErrOutOfOrderEvent = errors.New("event arrived out of order; state transition rejected")
	ErrLatePayment     = errors.New("reservation already expired; compensation refund required")
)

type PaymentWebhookEvent struct {
	EventID         string `json:"event_id"`
	EventType       string `json:"event_type"`
	SequenceVersion int64  `json:"sequence_version"`
	ProviderRef     string `json:"provider_ref"`
	OrderID         string `json:"order_id"`
	AmountCents     int64  `json:"amount_cents"`
}

type PaymentWebhookProcessor struct {
	db *sql.DB
}

func NewPaymentWebhookProcessor(db *sql.DB) *PaymentWebhookProcessor {
	return &PaymentWebhookProcessor{db: db}
}

// ProcessWebhookEvent menjalankan deduplikasi, monotonic state transition, dan Transactional Outbox dalam 1 TX
func (p *PaymentWebhookProcessor) ProcessWebhookEvent(ctx context.Context, evt PaymentWebhookEvent) error {
	tx, err := p.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Deduplikasi Idempoten (At-Least-Once -> Effectively-Once)
	res, err := tx.ExecContext(ctx, `
		INSERT INTO processed_events (event_id, consumer_name)
		VALUES ($1, $2)
		ON CONFLICT (event_id, consumer_name) DO NOTHING
	`, evt.EventID, paymentConsumerName)
	if err != nil {
		return fmt.Errorf("insert processed_events: %w", err)
	}
	affected, err := res.RowsAffected()
	if err != nil {
		return fmt.Errorf("rows affected processed_events: %w", err)
	}
	if affected == 0 {
		// Event duplikat sudah pernah sukses diproses sebelumnya -> skip bersih!
		return nil
	}

	// 2. Tangani event berdasarkan tipe dengan Monotonic State Machine Guard
	switch evt.EventType {
	case "payment.paid":
		if err := p.handlePaymentPaidTx(ctx, tx, evt); err != nil {
			return err
		}
	case "payment.failed":
		if err := p.handlePaymentFailedTx(ctx, tx, evt); err != nil {
			return err
		}
	case "payment.refunded":
		if err := p.handlePaymentRefundedTx(ctx, tx, evt); err != nil {
			return err
		}
	default:
		// Event informasional (mis. payment.pending) tidak boleh menurunkan status PAID/FAILED/REFUNDED
		_, err := tx.ExecContext(ctx, `
			UPDATE payments
			SET status = 'PENDING', updated_at = NOW()
			WHERE provider_ref = $1
			  AND status = 'INITIATED'
		`, evt.ProviderRef)
		if err != nil {
			return fmt.Errorf("update payment pending: %w", err)
		}
	}

	// 3. Commit atomik: state bisnis + processed_events + outbox_events ter-commit serentak!
	if err := tx.Commit(); err != nil {
		return fmt.Errorf("commit webhook tx: %w", err)
	}
	return nil
}

func (p *PaymentWebhookProcessor) handlePaymentPaidTx(ctx context.Context, tx *sql.Tx, evt PaymentWebhookEvent) error {
	// Monotonic guard: hanya transisi sah INITIATED/PENDING -> PAID yang diterima
	var orderID string
	err := tx.QueryRowContext(ctx, `
		UPDATE payments
		SET status = 'PAID', updated_at = NOW()
		WHERE provider_ref = $1
		  AND amount_cents = $2
		  AND status IN ('INITIATED', 'PENDING')
		RETURNING order_id
	`, evt.ProviderRef, evt.AmountCents).Scan(&orderID)
	if errors.Is(err, sql.ErrNoRows) {
		// Sudah PAID/REFUNDED atau event stale/out-of-order -> no-op aman
		return nil
	}
	if err != nil {
		return fmt.Errorf("update payment paid: %w", err)
	}

	// Ambil reservation_id dari order
	var reservationID, userID string
	err = tx.QueryRowContext(ctx, `
		SELECT reservation_id, user_id
		FROM orders
		WHERE id = $1
		FOR UPDATE
	`, orderID).Scan(&reservationID, &userID)
	if err != nil {
		return fmt.Errorf("lock order: %w", err)
	}

	// Pastikan reservasi masih ACTIVE (deteksi Late Payment / Saga Compensation)
	res, err := tx.ExecContext(ctx, `
		UPDATE reservations
		SET status = 'COMPLETED'
		WHERE id = $1
		  AND status = 'ACTIVE'
	`, reservationID)
	if err != nil {
		return fmt.Errorf("complete reservation: %w", err)
	}
	resAffected, _ := res.RowsAffected()

	var outboxEventType string
	var orderStatus string
	if resAffected == 1 {
		orderStatus = "PAID"
		outboxEventType = "order.paid"
	} else {
		// Reservasi sudah EXPIRED sebelum webhook bayar tiba -> picu Saga Compensation (Auto-Refund)!
		orderStatus = "REFUND_PENDING"
		outboxEventType = "order.refund_requested"
	}

	if _, err := tx.ExecContext(ctx, `
		UPDATE orders
		SET status = $1, updated_at = NOW()
		WHERE id = $2
	`, orderStatus, orderID); err != nil {
		return fmt.Errorf("update order status: %w", err)
	}

	// 4. Tulis Transactional Outbox dalam transaksi PostgreSQL yang sama!
	outboxPayload, err := json.Marshal(map[string]any{
		"event_id":       uuid.NewString(),
		"order_id":       orderID,
		"reservation_id": reservationID,
		"user_id":        userID,
		"provider_ref":   evt.ProviderRef,
		"amount_cents":   evt.AmountCents,
		"occurred_at":    time.Now().UTC().Format(time.RFC3339Nano),
	})
	if err != nil {
		return fmt.Errorf("marshal outbox payload: %w", err)
	}

	_, err = tx.ExecContext(ctx, `
		INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload, status)
		VALUES ($1, 'order', $2, $3, $4, 'PENDING')
	`, uuid.New(), orderID, outboxEventType, outboxPayload)
	if err != nil {
		return fmt.Errorf("insert outbox_events: %w", err)
	}
	return nil
}

func (p *PaymentWebhookProcessor) handlePaymentFailedTx(ctx context.Context, tx *sql.Tx, evt PaymentWebhookEvent) error {
	var orderID string
	err := tx.QueryRowContext(ctx, `
		UPDATE payments
		SET status = 'FAILED', updated_at = NOW()
		WHERE provider_ref = $1
		  AND status IN ('INITIATED', 'PENDING')
		RETURNING order_id
	`, evt.ProviderRef).Scan(&orderID)
	if errors.Is(err, sql.ErrNoRows) {
		return nil
	}
	if err != nil {
		return fmt.Errorf("update payment failed: %w", err)
	}

	_, err = tx.ExecContext(ctx, `
		UPDATE orders SET status = 'FAILED', updated_at = NOW() WHERE id = $1 AND status != 'PAID'
	`, orderID)
	return err
}

func (p *PaymentWebhookProcessor) handlePaymentRefundedTx(ctx context.Context, tx *sql.Tx, evt PaymentWebhookEvent) error {
	// Jika payment.refunded tiba lebih cepat daripada payment.paid (out-of-order),
	// kembalikan ErrOutOfOrderEvent agar consumer melakukan delayed retry singkat.
	var currentStatus string
	err := tx.QueryRowContext(ctx, `
		SELECT status FROM payments WHERE provider_ref = $1 FOR UPDATE
	`, evt.ProviderRef).Scan(&currentStatus)
	if err != nil {
		return fmt.Errorf("select payment for refund: %w", err)
	}
	if currentStatus == "INITIATED" || currentStatus == "PENDING" {
		return ErrOutOfOrderEvent
	}
	if currentStatus == "REFUNDED" {
		return nil
	}

	var orderID string
	err = tx.QueryRowContext(ctx, `
		UPDATE payments
		SET status = 'REFUNDED', updated_at = NOW()
		WHERE provider_ref = $1 AND status = 'PAID'
		RETURNING order_id
	`, evt.ProviderRef).Scan(&orderID)
	if err != nil {
		return fmt.Errorf("update payment refunded: %w", err)
	}

	_, err = tx.ExecContext(ctx, `
		UPDATE orders SET status = 'REFUNDED', updated_at = NOW() WHERE id = $1
	`, orderID)
	if err != nil {
		return fmt.Errorf("update order refunded: %w", err)
	}

	payload, _ := json.Marshal(map[string]any{
		"event_id":     uuid.NewString(),
		"order_id":     orderID,
		"provider_ref": evt.ProviderRef,
		"occurred_at":  time.Now().UTC().Format(time.RFC3339Nano),
	})
	_, err = tx.ExecContext(ctx, `
		INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload, status)
		VALUES ($1, 'order', $2, 'order.refunded', $3, 'PENDING')
	`, uuid.New(), orderID, payload)
	return err
}
```

**Penjelasan Cara Kerja Payment Consumer & Outbox Writer:**
1. **Deduplikasi Atomik (`processed_events`)**: Sisipan `INSERT ... ON CONFLICT DO NOTHING` dieksekusi di awal transaksi yang sama. Jika transaksi rollback karena error sementara, catatan `processed_events` ikut ter-rollback sehingga retry berikutnya tetap dapat memproses event tersebut!
2. **Monotonic State Machine Guard**: Klausa `WHERE provider_ref = $1 AND status IN ('INITIATED', 'PENDING')` pada `handlePaymentPaidTx` dan `WHERE status = 'INITIATED'` pada event `payment.pending` menjamin event lama tidak pernah menimpa state yang lebih maju.
3. **Penanganan Out-of-Order Refund**: Jika `payment.refunded` datang saat `payments.status` masih `PENDING` (karena `payment.paid` belum sampai), `handlePaymentRefundedTx` mengembalikan `ErrOutOfOrderEvent` (transaksi rollback termasuk `processed_events`), sehingga consumer menunda (*delayed retry*) 1–2 detik sebelum mencoba ulang saat status sudah `PAID`.
4. **Kompensasi Saga untuk Late Payment**: Jika `reservations` sudah `EXPIRED` ketika webhook `payment.paid` tiba, worker **tidak** menerbitkan e-ticket ganda (mencegah overselling!), melainkan menandai order `REFUND_PENDING` dan menulis event kompensasi `order.refund_requested` ke `outbox_events`.
5. **Bebas Dual-Write**: Pembaruan `payments`, `orders`, `reservations`, dan `INSERT INTO outbox_events` terikat dalam satu `tx.Commit()`. Mustahil terjadi order `PAID` tanpa baris `outbox_events`.

---

### 4. Outbox Relay Worker (PostgreSQL `SKIP LOCKED` -> RabbitMQ `ticketing.orders` + Publisher Confirms)

```go
package relay

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	ExchangeOrders = "ticketing.orders"
	BatchSize      = 50
)

type OutboxRow struct {
	ID            string
	AggregateType string
	AggregateID   string
	EventType     string
	Payload       []byte
}

type OutboxRelay struct {
	db       *sql.DB
	amqpCh   *amqp.Channel
	confirms <-chan amqp.Confirmation
}

func NewOutboxRelay(db *sql.DB, ch *amqp.Channel) (*OutboxRelay, error) {
	// Aktifkan RabbitMQ Publisher Confirms agar kita yakin broker benar-benar menerima pesan
	if err := ch.Confirm(false); err != nil {
		return nil, fmt.Errorf("enable publisher confirms: %w", err)
	}
	confirms := ch.NotifyPublish(make(chan amqp.Confirmation, BatchSize))
	return &OutboxRelay{
		db:       db,
		amqpCh:   ch,
		confirms: confirms,
	}, nil
}

// RunPollingLoop berjalan terus-menerus di background pod untuk menyalurkan outbox_events ke RabbitMQ
func (r *OutboxRelay) RunPollingLoop(ctx context.Context, interval time.Duration) error {
	ticker := time.NewTicker(interval) // misal 100 ms
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-ticker.C:
			processed, err := r.relayBatch(ctx)
			if err != nil {
				log.Printf("[outbox-relay] batch error: %v", err)
				continue
			}
			// Jika batch penuh, segera tarik batch berikutnya tanpa menunggu tick berikutnya
			for processed == BatchSize && ctx.Err() == nil {
				processed, err = r.relayBatch(ctx)
				if err != nil {
					log.Printf("[outbox-relay] drain error: %v", err)
					break
				}
			}
		}
	}
}

func (r *OutboxRelay) relayBatch(ctx context.Context) (int, error) {
	tx, err := r.db.BeginTx(ctx, nil)
	if err != nil {
		return 0, fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// FOR UPDATE SKIP LOCKED memungkinkan banyak replika Outbox Relay bekerja paralel tanpa bentrok!
	rows, err := tx.QueryContext(ctx, `
		SELECT id, aggregate_type, aggregate_id, event_type, payload
		FROM outbox_events
		WHERE status = 'PENDING'
		ORDER BY created_at ASC
		FOR UPDATE SKIP LOCKED
		LIMIT $1
	`, BatchSize)
	if err != nil {
		return 0, fmt.Errorf("select pending outbox: %w", err)
	}

	var batch []OutboxRow
	for rows.Next() {
		var row OutboxRow
		if err := rows.Scan(&row.ID, &row.AggregateType, &row.AggregateID, &row.EventType, &row.Payload); err != nil {
			rows.Close()
			return 0, fmt.Errorf("scan outbox: %w", err)
		}
		batch = append(batch, row)
	}
	rows.Close()

	if len(batch) == 0 {
		return 0, nil
	}

	// Publish setiap event ke exchange ticketing.orders dengan routing key = event_type (mis. "order.paid")
	publishedIDs := make([]string, 0, len(batch))
publishLoop:
	for _, ev := range batch {
		pubCtx, cancel := context.WithTimeout(ctx, 2*time.Second)
		err := r.amqpCh.PublishWithContext(pubCtx,
			ExchangeOrders,
			ev.EventType, // routing key: "order.paid" | "order.refund_requested" | "order.refunded"
			false,
			false,
			amqp.Publishing{
				ContentType:  "application/json",
				DeliveryMode: amqp.Persistent,
				MessageId:    ev.ID,
				Timestamp:    time.Now().UTC(),
				Body:         ev.Payload,
			},
		)
		cancel()
		if err != nil {
			log.Printf("[outbox-relay] publish failed for %s: %v", ev.ID, err)
			break publishLoop
		}

		// Tunggu Broker Publisher Confirm sebelum menandai PUBLISHED
		select {
		case conf := <-r.confirms:
			if !conf.Ack {
				log.Printf("[outbox-relay] broker NACK for %s", ev.ID)
				continue
			}
			publishedIDs = append(publishedIDs, ev.ID)
		case <-time.After(2 * time.Second):
			log.Printf("[outbox-relay] confirm timeout for %s", ev.ID)
			break publishLoop
		}
	}

	// Tandai baris yang benar-benar terkonfirmasi RabbitMQ sebagai PUBLISHED
	for _, id := range publishedIDs {
		if _, err := tx.ExecContext(ctx, `
			UPDATE outbox_events
			SET status = 'PUBLISHED', published_at = NOW()
			WHERE id = $1
		`, id); err != nil {
			return 0, fmt.Errorf("mark published %s: %w", id, err)
		}
	}

	if err := tx.Commit(); err != nil {
		return 0, fmt.Errorf("commit outbox batch: %w", err)
	}
	return len(publishedIDs), nil
}
```

**Penjelasan Cara Kerja Outbox Relay Worker:**
1. **`FOR UPDATE SKIP LOCKED`**: Memungkinkan menjalankan 2–4 replika Outbox Relay secara bersamaan tanpa saling memblokir atau mem-publish batch baris yang sama secara paralel.
2. **RabbitMQ Publisher Confirms**: Relay tidak pernah menandai baris `PUBLISHED` sebelum RabbitMQ mengembalikan `conf.Ack == true`. Jika RabbitMQ mati mendadak, baris tetap berstatus `PENDING` dan otomatis dicoba ulang pada siklus berikutnya.
3. **At-Least-Once Guarantee**: Jika pod Relay crash persis sesudah `conf.Ack == true` tetapi sebelum `tx.Commit()`, baris masih `PENDING` sehingga akan ter-publish ulang saat pod menyala lagi. Hal ini sepenuhnya aman karena consumer hilir sudah **idempoten** menggunakan `processed_events`!
4. **Adaptive Drain Loop**: Saat flash sale memicu ribuan event per detik, loop `for processed == BatchSize` langsung menguras batch berikutnya tanpa jeda 100 ms sehingga lag eventual consistency tetap rendah (~100–300 ms).

---

### 5. Idempotent E-Ticket Consumer dengan Exponential Backoff + Jitter & DLQ (`ticketing.dlx`)

```go
package consumer

import (
	"context"
	"database/sql"
	"encoding/json"
	"fmt"
	"math"
	"math/rand/v2"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	eticketConsumerName = "eticket-issuer-consumer"
	maxRetryAttempts    = 5
	baseBackoff         = 500 * time.Millisecond
	maxBackoff          = 30 * time.Second
)

type OrderPaidEvent struct {
	EventID       string `json:"event_id"`
	OrderID       string `json:"order_id"`
	ReservationID string `json:"reservation_id"`
	UserID        string `json:"user_id"`
	AmountCents   int64  `json:"amount_cents"`
}

type ETicketService interface {
	GenerateAndSendTicket(ctx context.Context, orderID, userID string) error
}

type ETicketConsumer struct {
	db      *sql.DB
	tickets ETicketService
}

// ComputeBackoffWithFullJitter mencegah thundering herd saat banyak pesan gagal bersamaan
func ComputeBackoffWithFullJitter(attempt int) time.Duration {
	exp := float64(baseBackoff) * math.Pow(2, float64(attempt-1))
	capped := math.Min(exp, float64(maxBackoff))
	// Full Jitter: nilai acak seragam di rentang [0, capped]
	return time.Duration(rand.Int64N(int64(capped) + 1))
}

// HandleDelivery memproses pesan order.paid dengan manual ACK, deduplikasi, dan backoff retry
func (c *ETicketConsumer) HandleDelivery(ctx context.Context, msg amqp.Delivery) {
	var evt OrderPaidEvent
	if err := json.Unmarshal(msg.Body, &evt); err != nil || evt.EventID == "" {
		// Poison pill (JSON rusak): NACK tanpa requeue -> otomatis masuk exchange ticketing.dlx (order.paid.dlq)
		_ = msg.Nack(false, false)
		return
	}

	// 1. Cek cepat apakah event_id sudah pernah selesai diproses
	var exists bool
	if err := c.db.QueryRowContext(ctx, `
		SELECT EXISTS(
			SELECT 1 FROM processed_events
			WHERE event_id = $1 AND consumer_name = $2
		)
	`, evt.EventID, eticketConsumerName).Scan(&exists); err != nil {
		// Error DB sementara -> requeue setelah jeda
		_ = msg.Nack(false, true)
		return
	}
	if exists {
		_ = msg.Ack(false) // Idempotent skip!
		return
	}

	// 2. Eksekusi pekerjaan berat (generate QR/PDF + upload S3 + kirim email) dengan retry & jitter
	var lastErr error
	for attempt := 1; attempt <= maxRetryAttempts; attempt++ {
		if err := c.tickets.GenerateAndSendTicket(ctx, evt.OrderID, evt.UserID); err == nil {
			lastErr = nil
			break
		} else {
			lastErr = err
			if attempt == maxRetryAttempts {
				break
			}
			delay := ComputeBackoffWithFullJitter(attempt)
			select {
			case <-ctx.Done():
				_ = msg.Nack(false, true)
				return
			case <-time.After(delay):
			}
		}
	}

	if lastErr != nil {
		// Batas retry habis -> NACK(requeue=false) merutekan pesan ke ticketing.dlx -> order.paid.dlq
		_ = msg.Nack(false, false)
		return
	}

	// 3. Tandai event sudah diproses dan kirim Manual ACK ke RabbitMQ
	_, err := c.db.ExecContext(ctx, `
		INSERT INTO processed_events (event_id, consumer_name)
		VALUES ($1, $2)
		ON CONFLICT (event_id, consumer_name) DO NOTHING
	`, evt.EventID, eticketConsumerName)
	if err != nil {
		_ = msg.Nack(false, true)
		return
	}

	if err := msg.Ack(false); err != nil {
		fmt.Printf("[eticket-consumer] ack error for order %s: %v\n", evt.OrderID, err)
	}
}
```

**Penjelasan Cara Kerja E-Ticket Consumer:**
1. **Poison Pill Protection**: JSON korup langsung di-`Nack(false, false)` sehingga queue yang dikonfigurasi dengan `x-dead-letter-exchange: ticketing.dlx` langsung memindahkannya ke `order.paid.dlq` tanpa menghambat pesan valid lainnya.
2. **Full Jitter Exponential Backoff**: `ComputeBackoffWithFullJitter` menyebarkan percobaan ulang dari ratusan worker secara acak di `[0, min(30s, 500ms * 2^(attempt-1))]` agar server SMTP atau Object Storage yang baru pulih tidak langsung tumbang lagi.
3. **Idempotent Record & Manual ACK**: `msg.Ack(false)` hanya dipanggil setelah e-ticket berhasil diterbitkan dan `processed_events` tercatat. (Pada sistem produksi dengan tuntutan lebih ketat, retry berdurasi panjang > 30 detik dipindahkan ke **RabbitMQ delayed retry queue** berbasis TTL + DLX agar slot `prefetch_count` worker tidak tertahan lama saat tidur).

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Perbandingan Pola Integrasi Ticketing <-> Payment <-> E-Ticket

| Aspek | Synchronous Webhook (HTTP Langsung) | Async Webhook + Direct Publish | Async Webhook + Transactional Outbox (Rekomendasi) |
| :--- | :--- | :--- | :--- |
| **Latensi Respons Webhook** | Sangat tinggi (1–8 detik; rawan timeout) | Sangat rendah (< 20 ms) | Sangat rendah (< 20 ms) |
| **Risiko Dual-Write / Lost Event** | Rendah (tapi rawan kegagalan parsial) | **Tinggi** (DB commit, broker fail) | **Nol** (atomik dalam 1 transaksi DB) |
| **Kompleksitas Infrastruktur** | Paling rendah | Sedang (butuh RabbitMQ) | Lebih tinggi (RabbitMQ + tabel `outbox_events` + Relay Worker) |
| **Konsistensi Data** | Strong (di 1 request, tapi rapuh) | Eventual (tapi bisa permanen inkonsisten) | **Guaranteed Eventual Consistency** (100–500 ms) |
| **Ketahanan Flash Sale** | Buruk (mudah kolaps saat SMTP lambat) | Baik | **Sangat Baik** |

### Perbandingan Saga: Choreography vs Orchestration

| Dimensi | Choreography Saga (Event-Driven) | Orchestration Saga (Central Coordinator) |
| :--- | :--- | :--- |
| **Koordinasi** | Terdesentralisasi lewat event (`order.paid`, `payment.failed`) | Terpusat di satu *Saga Orchestrator* (state machine) |
| **Coupling** | Sangat longgar (*loose coupling*) | Orchestrator mengetahui seluruh layanan peserta |
| **Kelebihan** | Sederhana untuk alur 2–4 langkah; tanpa single point of coordination | Alur kompensasi kompleks mudah dilacak, di-audit, dan di-debug |
| **Kekurangan** | Alur menjadi *spaghetti events* jika langkah > 5 cabang | Tambahan layanan orchestrator yang harus dikelola *high availability* |

### Kelebihan Arsitektur Ini
- **Zero Gateway Timeout & Retry Storm**: Membalas `200 OK` dalam `< 20 ms` menjaga hubungan stabil dengan Payment Gateway sepanjang puncak penjualan.
- **Zero Lost Event**: Transactional Outbox memastikan setiap pembayaran sukses pasti memicu penerbitan e-ticket (atau kompensasi refund jika reservasi sudah expired).
- **Independent Scaling**: Worker PDF/email bisa di-scale ke 40 pod selama flash sale lalu diturunkan kembali ke 2 pod tanpa menyentuh API pembayaran.

### Kekurangan Arsitektur Ini
- **Eventual Consistency UX**: Frontend tidak boleh langsung mengasumsikan PDF e-ticket sudah tersedia 1 ms setelah redirect pembayaran; UI harus mendukung status transisi (`ISSUING` -> `ISSUED`).
- **Pertumbuhan Tabel `outbox_events` & `processed_events`**: Kedua tabel terus bertambah cepat di trafik tinggi dan membutuhkan kebijakan retensi/partisi (misalnya hapus/arsip baris `PUBLISHED` yang lebih tua dari 7–14 hari).
- **Kompleksitas Observabilitas**: Satu transaksi pengguna kini melintasi HTTP API -> RabbitMQ -> Payment Worker -> Outbox Relay -> RabbitMQ -> E-Ticket Worker, sehingga *distributed tracing* (`trace_id` yang diteruskan lewat AMQP headers) menjadi wajib (dibahas mendalam di Bab 12).

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Gunakan Async Webhook Receiver (`ticketing.webhooks`)** untuk semua integrasi Payment Gateway, ekspedisi, atau penyedia eksternal yang sensitif terhadap timeout HTTP dan memicu pekerjaan hilir > 100 ms.
- **Gunakan Transactional Outbox Pattern** kapan pun mutasi basis data PostgreSQL **wajib** diikuti publikasi event ke RabbitMQ/Kafka tanpa boleh kehilangan satu pun pesan (pembayaran `PAID`, pembatalan/refund, penerbitan tiket).
- **Gunakan Idempotent Consumer (`processed_events`) + Monotonic State Guard** pada setiap consumer yang menerima pesan dari jaringan atau message broker *at-least-once*.
- **Gunakan Choreography Saga** untuk alur ticketing standar 3 langkah (`Reserve -> Pay -> Issue Ticket`), dan naikkan ke **Orchestration Saga** jika bisnis berkembang ke paket multi-vendor kompleks (tiket konser + penerbangan + hotel + asuransi).

### Kapan Jangan Pakai
- **Jangan memaksakan Event-Driven / Outbox untuk operasi baca-tulis sinkron sederhana di dalam 1 service** (misalnya update nama profil pengguna atau validasi ketersediaan stok instan sebelum checkout—itu membutuhkan respons langsung).
- **Jangan menggunakan Polling ke Payment Gateway sebagai mekanisme utama**: Gunakan webhook sebagai jalur utama (*primary*), dan cadangkan polling hanya sebagai *reconciliation fallback* periodik (misalnya tiap 5 menit untuk order `PENDING` > 10 menit seperti pada Bab 08).
- **Jangan menahan transaksi `outbox_events` terlalu lama sambil menunggu broker mati**: Jika RabbitMQ down 10 menit, biarkan `outbox_events` menumpuk dengan aman di PostgreSQL dan atur *circuit breaker* / backoff pada Outbox Relay Worker alih-alih menahan transaksi terbuka.

---

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Pantau metrik berikut pada dashboard Prometheus/Grafana selama penjualan tiket berlangsung:

1. **`webhook_ack_duration_seconds` (Histogram — p50, p95, p99)**: Durasi HTTP handler `POST /api/v1/webhooks/payment`. Target p99 **< 25 ms**; lonjakan di atas 200 ms menandakan broker RabbitMQ melambat atau connection pool AMQP penuh.
2. **`webhook_signature_invalid_total` (Counter)**: Jumlah request webhook yang ditolak (`401`). Lonjakan mendadak menandakan rotasi secret belum sinkron atau serangan spoofing/replay.
3. **`outbox_events_pending_count` (Gauge) & `outbox_oldest_pending_age_seconds` (Gauge)**: Jumlah baris `status = 'PENDING'` di `outbox_events` dan usia baris tertua. Jika usia tertua > 5 detik, Outbox Relay Worker tertinggal atau koneksi RabbitMQ bermasalah.
4. **`event_consumer_duplicate_skipped_total` (Counter, label `consumer_name`)**: Frekuensi duplikat yang berhasil ditahan `processed_events`. Membuktikan mekanisme idempotensi aktif; lonjakan tajam mengindikasikan banyak timeout ACK atau retry storm dari gateway.
5. **`event_ordering_rejected_total` (Counter, label `event_type`)**: Jumlah event yang ditolak oleh monotonic state guard atau di-delay karena datang tidak berurutan (misalnya `payment.refunded` sebelum `payment.paid`).
6. **`rabbitmq_dlq_messages_total` (Gauge, label `queue`)**: Jumlah pesan di `payment.webhook.dlq` dan `order.paid.dlq`. Nilai **> 0** harus memicu alert operasional segera karena berarti ada pembayaran atau e-ticket yang gagal diproses setelah seluruh retry habis.
7. **`eticket_issuance_e2e_lag_seconds` (Histogram)**: Selisih waktu antara `payments.updated_at` (`PAID`) hingga e-ticket berstatus `ISSUED`. Memantau SLA eventual consistency (target p95 **< 1 detik**).

---

## 9. Studi Kasus Industri Nyata

### A. Badai Retry Payment Gateway Akibat Generate PDF Sinkron di Endpoint Webhook
- **Skenario Kegagalan**: Pada konser stadion 5.000 tiket, endpoint `POST /api/v1/webhooks/payment` langsung memperbarui database, me-render PDF e-ticket menggunakan headless Chromium, dan mengirim email lewat SMTP sebelum membalas `200 OK`. Saat 3.000 pembayaran masuk dalam 2 menit, rendering PDF memakan CPU 100% dan waktu respons melonjak menjadi **7,5 detik**.
- **Akar Masalah**: Payment Gateway menerapkan timeout 5 detik dan menganggap seluruh webhook gagal, lalu memicu retry agresif untuk ribuan transaksi secara bersamaan. Beban CPU makin memburuk dan ratusan order yang sudah terbayar tertunda pembaruannya hingga 40 menit.
- **Perbaikan**: Memisahkan webhook menjadi *fast receiver* (`< 15 ms`) yang hanya memverifikasi HMAC lalu mem-publish ke `ticketing.webhooks`, dan memindahkan pembuatan PDF + email ke worker terpisah di belakang `ticketing.orders`. Tingkat timeout webhook turun menjadi **0%**.

### B. 34 Pembeli Sudah Membayar Namun E-Ticket Tidak Pernah Terbit (Dual-Write Bug)
- **Skenario Kegagalan**: Setelah memigrasi webhook ke RabbitMQ, consumer pembayaran menjalankan `tx.Commit()` pada `orders` (`PAID`), lalu di baris kode berikutnya memanggil `amqpCh.Publish("ticketing.orders", "order.paid")`. Di tengah puncak trafik, terjadi *rolling restart* Kubernetes dan lonjakan sementara broker RabbitMQ.
- **Akar Masalah**: **Dual-Write Problem**. Sebanyak 34 transaksi sudah ter-commit `PAID` di PostgreSQL, namun pemanggilan `Publish` gagal atau pod terhenti sebelum pesan mencapai RabbitMQ. Tidak ada catatan antrean yang tersisa untuk diulang.
- **Perbaikan**: Menerapkan **Transactional Outbox Pattern** menggunakan tabel `outbox_events` di transaksi PostgreSQL yang sama dan Outbox Relay Worker dengan Publisher Confirms. Insiden *lost paid event* turun dari 34 menjadi **0**.

### C. Status Order `PAID` Kembali Menjadi `PENDING` Karena Out-of-Order Webhook
- **Skenario Kegagalan**: Payment Gateway mengirimkan dua webhook: `payment.pending` (saat VA dibuat) dan `payment.paid` (ketika user membayar 8 detik kemudian). Pengiriman pertama `payment.pending` sempat gagal di jaringan dan masuk jadwal retry gateway 30 detik kemudian.
- **Akar Masalah**: Consumer lama menjalankan query polos `UPDATE payments SET status = $1 WHERE provider_ref = $2` tanpa penjagaan arah transisi state. Ketika `payment.pending` hasil retry tiba setelah `payment.paid`, status pembayaran di database tertimpa kembali menjadi `PENDING` dan tiket pengguna hilang dari daftar aktif!
- **Perbaikan**: Menerapkan **Monotonic State Machine Guard** (`WHERE status IN ('INITIATED', 'PENDING')` untuk `PAID`, dan `WHERE status = 'INITIATED'` untuk `PENDING`) serta mencatat `processed_events` per `event_id`. Status maju tidak pernah lagi bisa ditimpa mundur oleh event terlambat.

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Memakai `json.Unmarshal` Lalu `json.Marshal` Ulang Sebelum Cek HMAC**:
   Mengubah urutan field atau spasi JSON akan menghasilkan hash HMAC berbeda dan menyebabkan semua webhook sah ditolak `401`.  
   *Mitigasi*: Selalu baca dan verifikasi HMAC pada **raw request bytes** persis seperti dikirim pengirim.
2. **Menulis ke `processed_events` di Luar Transaksi Bisnis**:
   Jika `processed_events` ditulis lebih dulu di transaksi terpisah lalu transaksi update `orders` gagal, event tidak akan pernah bisa diproses ulang saat retry. Sebaliknya, jika ditulis setelah email terkirim tanpa transaksi, crash di antara keduanya menyebabkan email terkirim ganda.  
   *Mitigasi*: Untuk mutasi database, selalu satukan `INSERT INTO processed_events` dan `UPDATE orders/payments` + `INSERT INTO outbox_events` dalam **1 transaksi PostgreSQL**. Untuk efek samping eksternal (email), gunakan juga *idempotency key* pada API penyedia email bila didukung.
3. **Menjalankan Outbox Relay Worker Multi-Replica Tanpa `SKIP LOCKED`**:
   Dua pod Relay yang menjalankan `SELECT ... WHERE status = 'PENDING' LIMIT 50` polos akan membaca 50 baris yang persis sama dan mem-publish setiap event dua kali secara rutin.  
   *Mitigasi*: Wajib gunakan `SELECT ... FOR UPDATE SKIP LOCKED` (atau pertimbangkan CDC seperti Debezium bila skala sudah puluhan ribu event/detik).
4. **Melupakan Pembersihan (`Pruning`) Tabel `outbox_events` dan `processed_events`**:
   Jika dibiarkan bertahun-tahun tanpa partisi atau cron retensi, tabel membengkak hingga ratusan GB, memicu *table bloat* dan memperlambat indeks serta *autovacuum* PostgreSQL.  
   *Mitigasi*: Gunakan *time-based partitioning* (mingguan/bulanan) atau job retensi periodik untuk mengarsipkan/menghapus baris `outbox_events` berstatus `PUBLISHED` yang lebih tua dari 14 hari.
5. **Infinite Requeue (`msg.Nack(false, true)`) pada Poison Pill**:
   Mengembalikan pesan JSON rusak ke kepala antrean tanpa batas percobaan akan memicu *infinite hot loop* yang memakan 100% CPU consumer dan membanjiri log hingga disk penuh.  
   *Mitigasi*: Bedakan error permanen (payload korup -> langsung `Nack(false, false)` ke `ticketing.dlx`) dari error sementara (DB/SMTP sibuk -> retry dengan capped exponential backoff + jitter, lalu DLQ setelah `maxRetryAttempts`).
6. **Tidak Menguji Jalur Kompensasi Saga (`Late Payment`)**:
   Banyak tim hanya menguji *happy path* (`Reserve -> Pay -> Issue Ticket`) dan lupa menguji kondisi webhook `payment.paid` yang datang 5 detik setelah reservasi `EXPIRED`.  
   *Mitigasi*: Tulis integration test eksplisit untuk *late payment* yang memverifikasi stok tidak minus/oversold dan event `order.refund_requested` benar-benar masuk ke `outbox_events`.

---

## 11. Rangkuman Singkat

1. **Webhook Receiver Harus Cepat & Asinkron (< 20 ms)**: Endpoint `POST /api/v1/webhooks/payment` hanya bertugas memverifikasi HMAC + replay window lalu memasukkan pesan ke RabbitMQ `ticketing.webhooks` dan segera membalas `200 OK`; seluruh kerja berat (PDF, QR, SMTP) dipindahkan ke worker hilir.
2. **Pecahkan Dual-Write dengan Transactional Outbox Pattern**: Simpan mutasi `payments`/`orders`/`reservations` dan baris `outbox_events` dalam satu transaksi ACID PostgreSQL, lalu serahkan pengiriman ke RabbitMQ `ticketing.orders` kepada Outbox Relay Worker (`FOR UPDATE SKIP LOCKED` + Publisher Confirms).
3. **Wajib Idempoten & Tahan Out-of-Order**: Gunakan tabel `processed_events` (`ON CONFLICT DO NOTHING`) untuk menangani *duplicate delivery* dan terapkan **Monotonic State Machine** agar event lama atau tertukar urutannya tidak pernah merusak status pembayaran.
4. **Rancang untuk Eventual Consistency & Kompensasi Saga**: Tangani jeda 100–500 ms antara `payment.paid` dan terbitnya e-ticket secara transparan di UI/API, serta siapkan aksi kompensasi (rilis stok atau auto-refund) ketika salah satu langkah transaksi terdistribusi gagal.
5. **Interview Takeaway**: *"Dalam komunikasi Ticketing Service dan Payment Service bertrafik tinggi, jangan pernah memproses bisnis atau generate e-ticket secara sinkron di endpoint webhook—verifikasi HMAC, enqueue ke RabbitMQ, dan balas `200 OK` di bawah 20 ms untuk menghindari retry storm. Di sisi consumer, kombinasikan tabel `processed_events` untuk idempotensi, monotonic state machine untuk out-of-order event, serta Transactional Outbox (`outbox_events` + Relay Worker `SKIP LOCKED` + Publisher Confirms) agar pembaruan database dan publikasi event `order.paid` benar-benar atomik tanpa dual-write problem."*

---

**Navigasi Bab:**
- Bab Sebelumnya: [09. Seat Selection & Seat Locking](../09-seat-selection-and-locking/README.md)
- Bab Selanjutnya: [11. Database Optimization](../11-database-optimization/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
