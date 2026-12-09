# 08. Idempotency & Payment Processing

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada menit ke-4 pembukaan penjualan **5.000 tiket konser** yang diperebutkan **100.000 pengguna konkuren**, seorang pembeli telah memegang baris `reservations` berstatus `ACTIVE` (TTL 10 menit) untuk 2 tiket **VIP-FRONT** senilai **Rp3.000.000**. Saat pengguna menekan tombol **"Bayar Sekarang"** dari aplikasi mobile di jaringan 4G yang padat, permintaan `POST /v1/payments/checkout` berhasil masuk ke pod API Go, membuat transaksi di tabel `orders` dan `payments`, lalu memanggil API Payment Gateway eksternal dan sukses mendebit kartu kredit/e-wallet pengguna.

Namun, **200 milidetik sebelum respons HTTP `200 OK` sampai ke ponsel**, koneksi seluler pengguna terputus (*client read timeout*). Layar aplikasi menampilkan pesan *"Koneksi terputus, silakan coba lagi"*. Panik karena waktu reservasi tinggal 3 menit, pengguna menekan tombol **"Bayar Sekarang"** sekali lagi—atau *HTTP client* di frontend melakukan *auto-retry*.

Tanpa mekanisme **Idempotency** di lapisan checkout dan pembayaran:
- Pod Go menerima permintaan kedua sebagai transaksi baru yang sama sekali berbeda.
- Backend kembali memanggil API Payment Gateway dan mendebit **Rp3.000.000 untuk kedua kalinya** (**Double Charge**).
- Jika tabel `orders` tidak memiliki `UNIQUE (reservation_id)` dan `UNIQUE (user_id, idempotency_key)`, sistem bahkan menerbitkan dua `orders` dan dua `payments` untuk satu reservasi yang sama.
- Masalah serupa juga terjadi dari arah sebaliknya: Payment Gateway mengirim webhook `payment.paid` sebanyak 3 kali (*at-least-once delivery*), atau sebaliknya webhook tersebut **hilang di jaringan** saat gateway sedang padat sehingga kartu pengguna sudah terdebit tetapi status pembayaran di database tetap macet di `PENDING` sampai reservasi kadaluarsa!

**Solusi dengan Idempotency, Payment State Machine, HMAC Webhook, dan Reconciliation:**
Setiap permintaan pembayaran wajib membawa header **`Idempotency-Key`** yang diikat pada *fingerprint* payload SHA-256, diamankan berlapis oleh cache fast-path Redis (`idemp:{user_id}:{idempotency_key}`) dan constraint `UNIQUE` di PostgreSQL (`orders`, `payments`, `idempotency_keys`). Ketika koneksi client *timeout* lalu mengirim ulang permintaan dengan `Idempotency-Key` yang sama, backend mengembalikan **respons tersimpan / pembayaran yang sudah ada** tanpa pernah mendebit ulang. Di jalur asinkron, webhook diverifikasi secara kriptografis menggunakan **HMAC-SHA256** (*constant-time comparison*), transisi status dikunci ketat oleh **Payment State Machine**, dan **Payment Reconciliation Worker** secara berkala menyinkronkan pembayaran `PENDING` yang kehilangan webhook terhadap API Settlement Payment Gateway.

---

## 2. Apa Itu dan Buat Apa?

### A. Apa Itu Idempotency dan Mengapa Mutlak pada Pembayaran Tiket?

Secara matematis, sebuah operasi bersifat **idempotent** apabila memenuhi sifat:

`f(f(x)) = f(x)`

Artinya, mengeksekusi permintaan yang sama **1 kali, 2 kali, atau 10 kali** menghasilkan **efek samping sistem yang tepat sama dengan 1 kali eksekusi** (tepat satu baris `orders`, tepat satu debit kartu di Payment Gateway, tepat satu tiket berstatus `PAID`).

Dalam HTTP, metode `GET`, `PUT`, dan `DELETE` secara konvensi didesain idempotent, tetapi **`POST /v1/payments/checkout` secara alami TIDAK idempotent**. Pada sistem pembayaran tiket, kegagalan menjamin idempotency berujung langsung pada *double charge*, *chargeback* bank, rusaknya rekonsiliasi keuangan, dan hilangnya kepercayaan pengguna.

### B. Sumber-Sumber Duplicate Request di Lingkungan Produksi

Permintaan duplikat di dunia nyata bukan kasus langka—melainkan perilaku normal jaringan terdistribusi:
1. **Double Click / Panik Pengguna**: Pembeli menekan tombol *"Bayar"* berkali-kali saat UI terasa lambat di tengah flash sale.
2. **Mobile Network Drop & Client Timeout**: Backend dan Payment Gateway sudah sukses memproses pembayaran, tetapi respons HTTP hilang di tengah perjalanan jaringan seluler, memicu *manual retry* oleh user atau *automatic retry* oleh SDK mobile.
3. **Proxy / Load Balancer Retry**: Nginx, API Gateway, atau *service mesh* mengulang permintaan ke pod backend lain saat terjadi *upstream reset* atau `502`/`504`.
4. **Webhook Redelivery (*At-Least-Once Delivery*)**: Payment Gateway (Midtrans, Xendit, Stripe) akan terus mengirim ulang notifikasi webhook yang sama jika server kita terlambat merespons `200 OK` dalam batas timeout (biasanya 3–10 detik).

### C. Lima Pilar Arsitektur Pembayaran Idempotent

1. **`Idempotency-Key` Header + Payload SHA-256 Fingerprinting**:
   - Client (web/mobile) membangkitkan kunci unik (umumnya UUIDv4) **per niat checkout** (bukan per HTTP request!), misalnya `Idempotency-Key: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d`, dan menyimpannya di *state* checkout lokal selama sesi bayar berlangsung.
   - Backend menghitung hash **SHA-256** dari payload kanonik request (`reservation_id`, `amount_cents`, `payment_method`).
   - Jika request ulang datang dengan `(user_id, idempotency_key)` yang sama dan `request_hash` **identik**, backend mengembalikan respons asli (atau status pembayaran yang sudah ada).
   - Jika `(user_id, idempotency_key)` yang sama dipakai ulang dengan `request_hash` **berbeda** (misalnya nominal berbeda atau `reservation_id` berbeda akibat bug frontend), backend wajib menolak keras dengan **`422 Unprocessable Entity`** agar tidak pernah diam-diam mengembalikan respons milik order lain.
2. **Database Unique Constraint (*Authoritative Safety Net*)**:
   - Redis (`idemp:{user_id}:{idempotency_key}`) bertindak sebagai *fast-path lock & response cache* berlatensi sub-milidetik, tetapi **tidak boleh menjadi satu-satunya penjaga**.
   - PostgreSQL menegakkan integritas mutlak lewat:
     - `PRIMARY KEY (user_id, key)` pada tabel `idempotency_keys`
     - `UNIQUE (user_id, idempotency_key)` dan `UNIQUE (reservation_id)` pada tabel `orders`
     - `UNIQUE (provider_ref)` pada tabel `payments`
3. **Payment State Machine**:
   - Status pembayaran dikunci ketat pada graf berarah: **`INITIATED -> PENDING -> PAID | FAILED | REFUNDED`**.
   - **Larangan Transisi Mundur / Ilegal**: Transisi seperti `PAID -> PENDING`, `PAID -> FAILED`, `FAILED -> PAID`, atau `REFUNDED -> PAID` **harus ditolak secara eksplisit** baik di kode domain Go maupun klausa `WHERE status IN (...)` di SQL agar webhook yang datang terlambat atau keluar urutan (*out-of-order*) tidak pernah merusak status final.
4. **Payment Webhook & HMAC-SHA256 Signature Verification**:
   - Endpoint webhook bersifat publik sehingga rawan pemalsuan (*spoofing*) oleh penyerang yang mencoba menandai tiket sebagai `PAID` tanpa membayar.
   - Setiap webhook diverifikasi menggunakan **HMAC-SHA256** atas *raw request body* + *webhook secret*, dibandingkan menggunakan **`hmac.Equal`** (*constant-time comparison* untuk mencegah *timing attack*), serta dilindungi **timestamp replay guard** (menolak payload yang lebih tua dari 5 menit).
5. **Retry Mechanism & Payment Reconciliation**:
   - **Retry dengan Exponential Backoff + Jitter**: Baik frontend saat retry ke backend maupun backend saat memanggil Payment Gateway wajib memakai **`Idempotency-Key` yang sama** dengan jeda eksponensial + *random jitter* hanya untuk error sementara (*transient errors* seperti `5xx`, `429`, atau network timeout).
   - **Payment Reconciliation (Scheduled Batch Job)**: Karena webhook dapat hilang permanen (misalnya saat firewall terganggu atau outage jaringan), *scheduled worker* berjalan berkala (misalnya setiap 2–5 menit) memeriksa baris `payments` yang masih `PENDING` melampaui ambang waktu tertentu, menanyakan status aktual ke API Settlement/Inquiry Payment Gateway, dan mengeksekusi transisi state machine yang sama secara idempotent.

> Untuk pembahasan fondasi yang berdiri sendiri di luar konteks ticketing, pelajari juga [Payment Idempotency](../../../resilience-and-fault-tolerance/payment-idempotency/README.md), [Idempotency](../../../resilience-and-fault-tolerance/idempotency/README.md), dan [Webhooks](../../../protocols-and-realtime/webhooks/README.md).

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Pada puncak penjualan **5.000 tiket** dengan trafik ratusan hingga ribuan checkout paralel per detik:

1. **Latensi Payment Gateway Memperlebar Jendela Duplicate Request**: Pembuatan transaksi ke Payment Gateway rata-rata memakan waktu 300ms–1.500ms (dan bisa melonjak 5+ detik saat trafik nasional tinggi). Semakin lama respons tertahan, semakin tinggi probabilitas pengguna mengklik ulang tombol bayar atau jaringan seluler memutus koneksi—sehingga dua request identik tiba di dua pod Go berbeda secara serentak.
2. **Mencegah Double Charge dan Overselling Finansial**: Kombinasi Redis lock (`idemp:{user_id}:{idempotency_key}`) + PostgreSQL `UNIQUE (user_id, idempotency_key)` dan `UNIQUE (reservation_id)` memastikan setiap reservasi maksimal hanya memiliki **1 order** dan **1 debit sah**, sekaligus meneruskan `Idempotency-Key` yang sama ke Payment Gateway agar sisi gateway ikut menolak duplikasi.
3. **Menjaga Transaksi Database Tetap Singkat di Luar I/O Eksternal**: Panggilan HTTP ke Payment Gateway **tidak boleh** dijalankan di dalam transaksi database yang menahan *row lock* (seperti dipelajari di Bab 03). Arsitektur idempotent memecah proses menjadi: simpan intent (`INITIATED`) dalam transaksi singkat -> panggil Payment Gateway di luar transaksi -> perbarui ke `PENDING` + simpan *cached response*.
4. **Pemulihan Otomatis dari Kegagalan Jaringan Asinkron**: Pada volume tinggi, 0,1%–1% webhook hampir pasti mengalami keterlambatan, duplikasi, atau kegagalan kirim. Verifikasi HMAC + idempotent state machine menangani duplikasi secara aman, sementara *Payment Reconciliation Worker* menutup celah webhook yang hilang sebelum reservasi 10 menit kadaluarsa secara keliru.

---

## 4. Cara Kerjanya

### A. Contoh Alur Konkret: Timeout Setelah Sukses di Payment Gateway & Retry Tanpa Double-Charge

Diagram berikut memperlihatkan alur langkah demi langkah saat pengguna menekan tombol bayar, backend sukses memproses ke Payment Gateway, koneksi client putus (*timeout*), lalu frontend mengirim ulang dengan `Idempotency-Key` yang sama:

```
User / Frontend                 API Go (Pod A / Pod B)         Redis + PostgreSQL              Payment Gateway
      |                                   |                             |                             |
      | 1. POST /v1/payments/checkout     |                             |                             |
      |    Idempotency-Key: k-881         |                             |                             |
      |    Body: {resv_id, 3000000}       |                             |                             |
      +---------------------------------->|                             |                             |
      |                                   | 2. SHA-256(body) = h-abc    |                             |
      |                                   |    Redis SET NX idemp:u1:k-881 (PROCESSING, TTL 60s)      |
      |                                   |    PG INSERT idempotency_keys (PROCESSING, hash=h-abc)    |
      |                                   |    PG INSERT orders + payments (status='INITIATED')       |
      |                                   +---------------------------->|                             |
      |                                   |                             |                             |
      |                                   | 3. POST /charges (Idempotency-Key: k-881) [di luar DB TX] |
      |                                   +---------------------------------------------------------->|
      |                                   |                             |                             |
      |                                   | 4. 201 Created {provider_ref: "pg_tx_901", status:PENDING}|
      |                                   |<----------------------------------------------------------+
      |                                   |                             |                             |
      |                                   | 5. PG UPDATE payments -> PENDING, provider_ref="pg_tx_901"|
      |                                   |    PG UPDATE idempotency_keys -> COMPLETED + response_body|
      |                                   |    Redis SET idemp:u1:k-881 = {hash, 201, response_body}  |
      |                                   +---------------------------->|                             |
      |                                   |                             |                             |
      |      X <--- 6. 201 Created        |                             |                             |
      |  [CLIENT TIMEOUT / 4G DROP!]      |                             |                             |
      |                                   |                             |                             |
      | 7. RETRY (Auto / Klik Ulang)      |                             |                             |
      |    POST /v1/payments/checkout     |                             |                             |
      |    Idempotency-Key: k-881 (SAMA!) |                             |                             |
      |    Body: {resv_id, 3000000}       |                             |                             |
      +---------------------------------->| (bisa masuk Pod B!)         |                             |
      |                                   | 8. Cek Redis idemp:u1:k-881 (atau PG idempotency_keys)    |
      |                                   |    - Status = COMPLETED     |                             |
      |                                   |    - Cek SHA-256(body) == h-abc (COCOK!)                  |
      |                                   |    - TIDAK memanggil Payment Gateway lagi!                |
      |                                   +---------------------------->|                             |
      |                                   |                             |                             |
      | 9. 201 Created (Cached Response)  |                             |                             |
      |    Header: X-Idempotent-Replayed: true                          |                             |
      |    {order_id, payment_id, pg_tx_901, pay_url}                   |                             |
      |<----------------------------------+                             |                             |
      |                                   |                             |                             |
      | [HASIL: 0 Double Charge! User langsung lanjut ke halaman bayar/konfirmasi yg sama.]           |
```

> **Skenario Penyalahgunaan Key:** Jika pada langkah 7 frontend keliru mengirim `Idempotency-Key: k-881` dengan body berbeda (misalnya `resv_id` lain atau nominal Rp1.500.000 sehingga `SHA-256(body) = h-xyz != h-abc`), backend langsung membalas **`422 Unprocessable Entity`** tanpa menyentuh pembayaran lama maupun membuat pembayaran baru.
>
> **Skenario Request Paralel (*In-Flight*):** Jika retry tiba di langkah 3 ketika request pertama masih menunggu respons Payment Gateway (status masih `PROCESSING`), backend langsung membalas **`409 Conflict`** dengan header `Retry-After: 1` agar client menunggu sejenak lalu mencoba lagi dengan kunci yang sama.

### B. Payment State Machine (Transisi Sah vs Transisi Ilegal)

```
                      +-----------+
                      | INITIATED |  (Order & payment record dibuat di DB sebelum call PG)
                      +-----+-----+
                            |
           +----------------+----------------+
           | (PG menerima   |                | (PG menolak langsung /
           |  permintaan)   |                |  validasi kartu gagal)
           v                |                v
      +---------+           |           +--------+
      | PENDING |-----------+---------->| FAILED |  (Terminal: tidak boleh ke PAID!)
      +----+----+                       +--------+
           |
           | (Webhook HMAC valid / Reconciliation API = SETTLED)
           v
      +---------+
      |  PAID   |  ---> reservasi COMPLETED, order PAID, kursi PAID
      +----+----+
           |
           | (Refund disetujui / acara batal / chargeback)
           v
      +----------+
      | REFUNDED |  (Terminal: tidak boleh kembali ke PAID/PENDING!)
      +----------+

  TRANSISI ILEGAL YANG WAJIB DITOLAK:
  [x] PAID     ---> PENDING   (webhook telat / out-of-order)
  [x] PAID     ---> FAILED    (notifikasi timeout/cancel yang datang belakangan)
  [x] FAILED   ---> PAID      (pembayaran gagal tidak boleh hidup kembali; buat payment baru)
  [x] REFUNDED ---> PAID      (state final tidak dapat dibalik)
  [x] PENDING  ---> INITIATED (transisi mundur dilarang)
```

### C. Pertahanan Berlapis: Checkout, Webhook HMAC, dan Reconciliation Worker

```
+------------------------------------------------------------------------------+
| JALUR 1: SYNCHRONOUS CHECKOUT (POST /v1/payments/checkout)                   |
| Client --(Idempotency-Key)--> Redis idemp:{uid}:{key}                        |
|                                  |                                           |
|                                  +--> PostgreSQL (idempotency_keys, orders,  |
|                                       payments UNIQUE constraints)           |
|                                  |                                           |
|                                  +--> Payment Gateway API (same key + retry) |
+------------------------------------------------------------------------------+
                                        |
              +-------------------------+-------------------------+
              |                                                   |
              v                                                   v
+---------------------------------------+   +----------------------------------+
| JALUR 2: ASYNC WEBHOOK (Push)         |   | JALUR 3: RECONCILIATION (Pull)   |
| POST /v1/webhooks/payment             |   | Scheduled Worker (setiap 2 mnt)  |
|  1. Cek X-Webhook-Timestamp (<= 5m)   |   |  1. Query PG payments:           |
|  2. Verifikasi HMAC-SHA256            |   |     status = 'PENDING' AND       |
|     dengan hmac.Equal (constant-time) |   |     updated_at < NOW() - 3 min   |
|  3. Transisi atomik PG via            |   |  2. Poll GET /charges/{ref} ke PG|
|     provider_ref + state guard        |   |  3. Panggil state transition     |
+-------------------+-------------------+   |     idempotent yang SAMA         |
                    |                       +-----------------+----------------+
                    +--------------------+--------------------+
                                         |
                                         v
                    +-----------------------------------------+
                    | PostgreSQL Source of Truth              |
                    |  - payments: PENDING -> PAID / FAILED   |
                    |  - orders: PENDING -> PAID / FAILED     |
                    |  - reservations: ACTIVE -> COMPLETED    |
                    |  - outbox_events: insert order.paid     |
                    +-----------------------------------------+
```

---

## 5. Cuplikan Logika Inti

Semua contoh kode di bawah ini menggunakan stack kanonik handbook (**Go + Gin + PostgreSQL + Redis**) serta skema tabel kanonik (`reservations`, `orders`, `payments`, `idempotency_keys`).

### 1. Skema PostgreSQL Kanonik dengan Unique Constraint & State Guard

```sql
-- 1. Tabel reservations (dari Bab 07, direferensikan oleh orders)
CREATE TABLE reservations (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id    UUID NOT NULL,
    tier_id     UUID NOT NULL,
    user_id     UUID NOT NULL,
    quantity    INT  NOT NULL CHECK (quantity > 0),
    status      TEXT NOT NULL CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at  TIMESTAMPTZ NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Tabel idempotency_keys (sumber kebenaran deduplikasi lintas pod)
CREATE TABLE idempotency_keys (
    key           TEXT        NOT NULL,
    user_id       UUID        NOT NULL,
    request_hash  TEXT        NOT NULL,
    status        TEXT        NOT NULL CHECK (status IN ('PROCESSING', 'COMPLETED', 'FAILED')),
    response_code INT,
    response_body JSONB,
    locked_until  TIMESTAMPTZ NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, key)
);

-- 3. Tabel orders: 1 reservasi = maksimal 1 order, 1 (user_id, idempotency_key) = maksimal 1 order
CREATE TABLE orders (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID        NOT NULL REFERENCES reservations(id),
    user_id         UUID        NOT NULL,
    total_cents     BIGINT      NOT NULL CHECK (total_cents > 0),
    status          TEXT        NOT NULL CHECK (status IN ('PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    idempotency_key TEXT        NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_orders_reservation UNIQUE (reservation_id),
    CONSTRAINT uq_orders_user_idemp  UNIQUE (user_id, idempotency_key)
);

-- 4. Tabel payments: provider_ref unik mencegah duplikasi transaksi gateway / webhook
CREATE TABLE payments (
    id           UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id     UUID        NOT NULL REFERENCES orders(id),
    provider_ref TEXT,
    amount_cents BIGINT      NOT NULL CHECK (amount_cents > 0),
    status       TEXT        NOT NULL CHECK (status IN ('INITIATED', 'PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_payments_provider_ref UNIQUE (provider_ref)
);

-- Partial index khusus mempercepat Payment Reconciliation Worker memindai pembayaran PENDING
CREATE INDEX idx_payments_pending_reconcile
    ON payments (updated_at ASC)
    WHERE status = 'PENDING';
```

**Penjelasan Cara Kerja Skema SQL:**
1. **`PRIMARY KEY (user_id, key)` pada `idempotency_keys`**: Menjamin ruang lingkup *idempotency key* terisolasi per pengguna (*per-user scoping*) sehingga pengguna A tidak bisa menebak atau membaca respons pembayaran milik pengguna B, sekaligus mencegah penyisipan dua baris dengan kunci sama secara atomik.
2. **`UNIQUE (reservation_id)` dan `UNIQUE (user_id, idempotency_key)` pada `orders`**: Sekalipun Redis mati atau mengalami *failover* dan dua request lolos bersamaan ke PostgreSQL, constraint ini menjadi benteng terakhir yang mustahil ditembus untuk mencegah pembuatan dua order atas satu reservasi.
3. **`UNIQUE (provider_ref)` pada `payments`**: Di PostgreSQL, nilai `NULL` pada constraint `UNIQUE` tidak saling bertabrakan saat pembayaran masih berstatus `INITIATED` (belum mendapat referensi dari gateway), tetapi begitu `provider_ref` terisi, tidak akan pernah ada dua baris pembayaran yang memakai ID transaksi gateway yang sama.
4. **Partial Index `idx_payments_pending_reconcile`**: Hanya mengindeks baris yang berstatus `PENDING` (porsi sangat kecil dari jutaan baris historis `PAID`/`FAILED`), membuat query *reconciliation worker* berjalan dalam hitungan milidetik tanpa *full table scan*.

---

### 2. Payment State Machine & Exponential Backoff + Jitter Retry ke Payment Gateway

```go
package payment

import (
	"context"
	"errors"
	"fmt"
	"math"
	"math/rand/v2"
	"net/http"
	"time"
)

type PaymentStatus string

const (
	StatusInitiated PaymentStatus = "INITIATED"
	StatusPending   PaymentStatus = "PENDING"
	StatusPaid      PaymentStatus = "PAID"
	StatusFailed    PaymentStatus = "FAILED"
	StatusRefunded  PaymentStatus = "REFUNDED"
)

var (
	ErrInvalidTransition   = errors.New("transisi status pembayaran tidak diizinkan")
	ErrIdempotencyMismatch = errors.New("idempotency key digunakan ulang dengan payload berbeda")
	ErrRequestInFlight     = errors.New("permintaan dengan idempotency key ini sedang diproses")
	ErrTransientGateway    = errors.New("kesalahan sementara pada payment gateway")
)

// allowedTransitions mendefinisikan graf transisi sah Payment State Machine
var allowedTransitions = map[PaymentStatus]map[PaymentStatus]bool{
	StatusInitiated: {StatusPending: true, StatusFailed: true},
	StatusPending:   {StatusPaid: true, StatusFailed: true},
	StatusPaid:      {StatusRefunded: true},
	StatusFailed:    {}, // state terminal
	StatusRefunded:  {}, // state terminal
}

// CanTransition memvalidasi apakah transisi dari status saat ini ke target diizinkan
func CanTransition(from, to PaymentStatus) bool {
	if from == to {
		// Transisi ke state yang sama dianggap idempotent no-op
		return true
	}
	next, ok := allowedTransitions[from]
	if !ok {
		return false
	}
	return next[to]
}

type ChargeRequest struct {
	OrderID        string
	AmountCents    int64
	PaymentMethod  string
	IdempotencyKey string
}

type ChargeResponse struct {
	ProviderRef string
	PaymentURL  string
	Status      PaymentStatus
}

type GatewayClient interface {
	// CreateCharge mengirim HTTP POST ke Payment Gateway dengan header Idempotency-Key
	CreateCharge(ctx context.Context, req ChargeRequest) (ChargeResponse, int, error)
	// GetChargeStatus menanyakan status aktual transaksi (untuk Reconciliation Worker)
	GetChargeStatus(ctx context.Context, providerRef string) (PaymentStatus, error)
}

// ChargeWithRetry memanggil Payment Gateway dengan Exponential Backoff + Full Jitter
// menggunakan IdempotencyKey yang SAMA pada setiap percobaan ulang.
func ChargeWithRetry(ctx context.Context, gw GatewayClient, req ChargeRequest, maxAttempts int) (ChargeResponse, error) {
	baseDelay := 150 * time.Millisecond
	maxDelay := 3 * time.Second

	var lastErr error
	for attempt := 0; attempt < maxAttempts; attempt++ {
		resp, statusCode, err := gw.CreateCharge(ctx, req)
		if err == nil && statusCode >= 200 && statusCode < 300 {
			return resp, nil
		}

		// Jangan pernah retry error 4xx permanen (400 Bad Request, 402 Declined, 422 Unprocessable)
		// Kecuali 429 Too Many Requests atau 408 Request Timeout
		isRetryable := err != nil ||
			statusCode == http.StatusTooManyRequests ||
			statusCode == http.StatusRequestTimeout ||
			statusCode >= 500

		if !isRetryable {
			return ChargeResponse{}, fmt.Errorf("gateway menolak permanen (status=%d): %w", statusCode, err)
		}

		lastErr = fmt.Errorf("percobaan %d gagal (status=%d): %w", attempt+1, statusCode, err)
		if attempt == maxAttempts-1 {
			break
		}

		// Exponential Backoff + Full Jitter: random(0, min(maxDelay, baseDelay * 2^attempt))
		expDelay := float64(baseDelay) * math.Pow(2, float64(attempt))
		capped := time.Duration(math.Min(expDelay, float64(maxDelay)))
		jittered := time.Duration(rand.Int64N(int64(capped) + 1))

		select {
		case <-ctx.Done():
			return ChargeResponse{}, ctx.Err()
		case <-time.After(jittered):
		}
	}

	return ChargeResponse{}, fmt.Errorf("%w: %v", ErrTransientGateway, lastErr)
}
```

**Penjelasan Cara Kerja State Machine & Retry:**
1. **`allowedTransitions` & `CanTransition`**: Memodelkan graf state machine secara eksplisit. Jika webhook `PAID` datang dua kali (`from == to`), sistem menganggapnya *idempotent no-op* (aman). Namun jika webhook `FAILED` datang terlambat setelah status sudah `PAID`, `CanTransition(StatusPaid, StatusFailed)` mengembalikan `false` dan memblokir transisi ilegal tersebut.
2. **`ChargeWithRetry` dengan `IdempotencyKey` yang Sama**: Setiap percobaan ulang meneruskan `req.IdempotencyKey` yang identik ke Payment Gateway, sehingga jika percobaan pertama sebenarnya sudah sukses di sisi gateway namun responsnya terputus di jaringan, percobaan kedua menerima `provider_ref` yang sama tanpa *double charge*.
3. **Selektif Retry + Full Jitter**: Error bisnis permanen seperti kartu ditolak (`402`) atau payload salah (`400`/`422`) langsung berhenti tanpa retry sia-sia. Untuk error jaringan/`5xx`/`429`, jeda *full jitter* (`random(0, min(maxDelay, baseDelay * 2^attempt))`) menyebar waktu retry agar ribuan pod tidak menggempur gateway pada milidetik yang sama (*thundering herd*).

---

### 3. Idempotent Checkout Handler (Gin + Redis Fast-Path + PostgreSQL + SHA-256 Fingerprint)

```go
package payment

import (
	"context"
	"crypto/sha256"
	"database/sql"
	"encoding/hex"
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/jackc/pgx/v5/pgconn"
	"github.com/redis/go-redis/v9"
)

type CheckoutInput struct {
	ReservationID string `json:"reservation_id" binding:"required,uuid"`
	AmountCents   int64  `json:"amount_cents" binding:"required,gt=0"`
	PaymentMethod string `json:"payment_method" binding:"required"`
}

type CheckoutResult struct {
	OrderID     string        `json:"order_id"`
	PaymentID   string        `json:"payment_id"`
	ProviderRef string        `json:"provider_ref"`
	PaymentURL  string        `json:"payment_url"`
	Status      PaymentStatus `json:"status"`
}

type cachedIdempRecord struct {
	RequestHash  string          `json:"request_hash"`
	Status       string          `json:"status"` // PROCESSING | COMPLETED
	ResponseCode int             `json:"response_code,omitempty"`
	ResponseBody json.RawMessage `json:"response_body,omitempty"`
}

type CheckoutHandler struct {
	db      *sql.DB
	rdb     *redis.Client
	gateway GatewayClient
}

// fingerprintRequest menghasilkan hash SHA-256 deterministik dari parameter checkout inti
func fingerprintRequest(userID string, in CheckoutInput) string {
	canonical := fmt.Sprintf("%s|%s|%d|%s", userID, in.ReservationID, in.AmountCents, in.PaymentMethod)
	sum := sha256.Sum256([]byte(canonical))
	return hex.EncodeToString(sum[:])
}

// HandleCheckout menangani POST /v1/payments/checkout secara idempotent lintas pod
func (h *CheckoutHandler) HandleCheckout(c *gin.Context) {
	ctx := c.Request.Context()
	userID := c.GetString("user_id") // diisi oleh JWT auth middleware
	idempKey := c.GetHeader("Idempotency-Key")
	if idempKey == "" || len(idempKey) > 128 {
		c.JSON(http.StatusBadRequest, gin.H{"error": "header Idempotency-Key wajib diisi (maks 128 karakter)"})
		return
	}

	var in CheckoutInput
	if err := c.ShouldBindJSON(&in); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
		return
	}

	reqHash := fingerprintRequest(userID, in)
	redisKey := fmt.Sprintf("idemp:%s:%s", userID, idempKey)

	// LANGKAH 1: Redis fast-path check (menangkap retry/double-click dalam < 1ms)
	if raw, err := h.rdb.Get(ctx, redisKey).Bytes(); err == nil {
		var cached cachedIdempRecord
		if json.Unmarshal(raw, &cached) == nil {
			if cached.RequestHash != reqHash {
				c.JSON(http.StatusUnprocessableEntity, gin.H{"error": ErrIdempotencyMismatch.Error()})
				return
			}
			if cached.Status == "PROCESSING" {
				c.Header("Retry-After", "1")
				c.JSON(http.StatusConflict, gin.H{"error": ErrRequestInFlight.Error()})
				return
			}
			c.Header("X-Idempotent-Replayed", "true")
			c.Data(cached.ResponseCode, "application/json", cached.ResponseBody)
			return
		}
	}

	// LANGKAH 2: Kunci sementara di Redis (SET NX) untuk menahan double-click simultan
	processingJSON, _ := json.Marshal(cachedIdempRecord{RequestHash: reqHash, Status: "PROCESSING"})
	acquired, redisErr := h.rdb.SetNX(ctx, redisKey, processingJSON, 60*time.Second).Result()
	if redisErr == nil && !acquired {
		// Permintaan paralel lain sedang berjalan pada milidetik yang sama
		c.Header("Retry-After", "1")
		c.JSON(http.StatusConflict, gin.H{"error": ErrRequestInFlight.Error()})
		return
	}

	// LANGKAH 3: Klaim Idempotency Key + buat order & payment INITIATED di PostgreSQL (Source of Truth)
	orderID, paymentID, replayCode, replayBody, err := h.claimAndInitOrder(ctx, userID, idempKey, reqHash, in)
	if err != nil {
		switch {
		case errors.Is(err, ErrIdempotencyMismatch):
			c.JSON(http.StatusUnprocessableEntity, gin.H{"error": err.Error()})
		case errors.Is(err, ErrRequestInFlight):
			c.Header("Retry-After", "1")
			c.JSON(http.StatusConflict, gin.H{"error": err.Error()})
		default:
			// Lepas lock Redis bila gagal sebelum menyentuh gateway agar user bisa retry bersih
			_ = h.rdb.Del(ctx, redisKey).Err()
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
		}
		return
	}

	// Jika ternyata kunci sudah COMPLETED di PostgreSQL (misalnya Redis sempat restart/evict),
	// kembalikan cached response dari DB dan hangatkan kembali Redis cache!
	if len(replayBody) > 0 {
		h.cacheCompletedResponse(ctx, redisKey, reqHash, replayCode, replayBody)
		c.Header("X-Idempotent-Replayed", "true")
		c.Data(replayCode, "application/json", replayBody)
		return
	}

	// LANGKAH 4: Panggil Payment Gateway DI LUAR transaksi DB (tidak menahan row lock!)
	gwCtx, cancel := context.WithTimeout(ctx, 8*time.Second)
	defer cancel()

	gwResp, err := ChargeWithRetry(gwCtx, h.gateway, ChargeRequest{
		OrderID:        orderID,
		AmountCents:    in.AmountCents,
		PaymentMethod:  in.PaymentMethod,
		IdempotencyKey: idempKey, // teruskan kunci yang sama ke Payment Gateway!
	}, 3)
	if err != nil {
		// Jika error gateway permanen, tandai FAILED; jika transient/timeout, biarkan
		// record tetap dapat direkonsiliasi/diretry dengan aman
		if !errors.Is(err, ErrTransientGateway) {
			_ = h.markCheckoutFailed(ctx, userID, idempKey, orderID, paymentID)
			_ = h.rdb.Del(ctx, redisKey).Err()
			c.JSON(http.StatusPaymentRequired, gin.H{"error": "pembayaran ditolak oleh penyedia pembayaran"})
			return
		}
		c.Header("Retry-After", "2")
		c.JSON(http.StatusGatewayTimeout, gin.H{"error": "payment gateway timeout, silakan coba ulang dengan Idempotency-Key yang sama"})
		return
	}

	// LANGKAH 5: Simpan hasil PENDING + cached response ke PostgreSQL & Redis (TTL 24 jam)
	result := CheckoutResult{
		OrderID:     orderID,
		PaymentID:   paymentID,
		ProviderRef: gwResp.ProviderRef,
		PaymentURL:  gwResp.PaymentURL,
		Status:      StatusPending,
	}
	respBytes, _ := json.Marshal(result)

	if err := h.finalizePendingCheckout(ctx, userID, idempKey, paymentID, gwResp.ProviderRef, http.StatusCreated, respBytes); err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "gagal menyimpan status pembayaran"})
		return
	}

	h.cacheCompletedResponse(ctx, redisKey, reqHash, http.StatusCreated, respBytes)
	c.Data(http.StatusCreated, "application/json", respBytes)
}

func (h *CheckoutHandler) claimAndInitOrder(
	ctx context.Context, userID, idempKey, reqHash string, in CheckoutInput,
) (orderID, paymentID string, replayCode int, replayBody []byte, err error) {
	tx, err := h.db.BeginTx(ctx, nil)
	if err != nil {
		return "", "", 0, nil, err
	}
	defer tx.Rollback()

	// 1. Coba sisipkan kunci idempotency secara atomik
	res, err := tx.ExecContext(ctx, `
		INSERT INTO idempotency_keys (key, user_id, request_hash, status, locked_until)
		VALUES ($1, $2, $3, 'PROCESSING', NOW() + INTERVAL '60 seconds')
		ON CONFLICT (user_id, key) DO NOTHING
	`, idempKey, userID, reqHash)
	if err != nil {
		return "", "", 0, nil, err
	}

	affected, _ := res.RowsAffected()
	if affected == 0 {
		// Kunci sudah ada di PostgreSQL -> kunci baris untuk memeriksa status & hash
		var existingHash, status string
		var lockedUntil time.Time
		var code sql.NullInt32
		var body []byte

		err = tx.QueryRowContext(ctx, `
			SELECT request_hash, status, response_code, response_body, locked_until
			FROM idempotency_keys
			WHERE user_id = $1 AND key = $2
			FOR UPDATE
		`, userID, idempKey).Scan(&existingHash, &status, &code, &body, &lockedUntil)
		if err != nil {
			return "", "", 0, nil, err
		}

		// Payload fingerprint mismatch -> tolak 422 Unprocessable Entity
		if existingHash != reqHash {
			return "", "", 0, nil, ErrIdempotencyMismatch
		}
		// Sudah pernah selesai -> replay persis respons sebelumnya
		if status == "COMPLETED" && code.Valid {
			return "", "", int(code.Int32), body, nil
		}
		// Masih aktif diproses worker/pod lain
		if status == "PROCESSING" && time.Now().Before(lockedUntil) {
			return "", "", 0, nil, ErrRequestInFlight
		}
		// Lock sudah kedaluwarsa (pod sebelumnya crash di tengah jalan) -> ambil alih
		_, err = tx.ExecContext(ctx, `
			UPDATE idempotency_keys
			SET status = 'PROCESSING', locked_until = NOW() + INTERVAL '60 seconds'
			WHERE user_id = $1 AND key = $2
		`, userID, idempKey)
		if err != nil {
			return "", "", 0, nil, err
		}
	}

	// 2. Pastikan reservasi milik user ini masih ACTIVE dan belum melewati expires_at
	var resvStatus string
	err = tx.QueryRowContext(ctx, `
		SELECT status
		FROM reservations
		WHERE id = $1 AND user_id = $2 AND expires_at > NOW()
		FOR UPDATE
	`, in.ReservationID, userID).Scan(&resvStatus)
	if errors.Is(err, sql.ErrNoRows) || resvStatus != "ACTIVE" {
		return "", "", 0, nil, errors.New("reservasi tidak ditemukan, sudah dibayar, atau telah kedaluwarsa")
	}
	if err != nil {
		return "", "", 0, nil, err
	}

	// 3. Buat order (dilindungi UNIQUE(reservation_id) dan UNIQUE(user_id, idempotency_key))
	err = tx.QueryRowContext(ctx, `
		INSERT INTO orders (reservation_id, user_id, total_cents, status, idempotency_key)
		VALUES ($1, $2, $3, 'PENDING', $4)
		ON CONFLICT (user_id, idempotency_key) DO UPDATE
		    SET updated_at = orders.updated_at
		RETURNING id
	`, in.ReservationID, userID, in.AmountCents, idempKey).Scan(&orderID)
	if err != nil {
		var pgErr *pgconn.PgError
		if errors.As(err, &pgErr) && pgErr.Code == "23505" {
			return "", "", 0, nil, errors.New("reservasi ini sudah memiliki order aktif dengan kunci lain")
		}
		return "", "", 0, nil, err
	}

	// 4. Buat atau ambil payment INITIATED untuk order ini
	err = tx.QueryRowContext(ctx, `
		SELECT id FROM payments WHERE order_id = $1 AND status IN ('INITIATED', 'PENDING') LIMIT 1
	`, orderID).Scan(&paymentID)
	if errors.Is(err, sql.ErrNoRows) {
		err = tx.QueryRowContext(ctx, `
			INSERT INTO payments (order_id, amount_cents, status)
			VALUES ($1, $2, 'INITIATED')
			RETURNING id
		`, orderID, in.AmountCents).Scan(&paymentID)
	}
	if err != nil {
		return "", "", 0, nil, err
	}

	if err := tx.Commit(); err != nil {
		return "", "", 0, nil, err
	}
	return orderID, paymentID, 0, nil, nil
}

func (h *CheckoutHandler) finalizePendingCheckout(
	ctx context.Context, userID, idempKey, paymentID, providerRef string, code int, respBody []byte,
) error {
	tx, err := h.db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	// Transisi INITIATED -> PENDING secara terproteksi
	_, err = tx.ExecContext(ctx, `
		UPDATE payments
		SET provider_ref = $1, status = 'PENDING', updated_at = NOW()
		WHERE id = $2 AND status = 'INITIATED'
	`, providerRef, paymentID)
	if err != nil {
		return err
	}

	_, err = tx.ExecContext(ctx, `
		UPDATE idempotency_keys
		SET status = 'COMPLETED', response_code = $1, response_body = $2
		WHERE user_id = $3 AND key = $4
	`, code, respBody, userID, idempKey)
	if err != nil {
		return err
	}
	return tx.Commit()
}

func (h *CheckoutHandler) markCheckoutFailed(ctx context.Context, userID, idempKey, orderID, paymentID string) error {
	tx, err := h.db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	_, _ = tx.ExecContext(ctx, `UPDATE payments SET status = 'FAILED', updated_at = NOW() WHERE id = $1 AND status IN ('INITIATED', 'PENDING')`, paymentID)
	_, _ = tx.ExecContext(ctx, `UPDATE orders SET status = 'FAILED', updated_at = NOW() WHERE id = $1 AND status = 'PENDING'`, orderID)
	_, _ = tx.ExecContext(ctx, `DELETE FROM idempotency_keys WHERE user_id = $1 AND key = $2 AND status = 'PROCESSING'`, userID, idempKey)
	return tx.Commit()
}

func (h *CheckoutHandler) cacheCompletedResponse(ctx context.Context, redisKey, reqHash string, code int, body []byte) {
	payload, _ := json.Marshal(cachedIdempRecord{
		RequestHash:  reqHash,
		Status:       "COMPLETED",
		ResponseCode: code,
		ResponseBody: body,
	})
	_ = h.rdb.Set(ctx, redisKey, payload, 24*time.Hour).Err()
}
```

**Penjelasan Cara Kerja Idempotent Checkout Handler:**
1. **Payload Fingerprinting (`fingerprintRequest`)**: Menghitung `SHA-256` dari gabungan `user_id`, `reservation_id`, `amount_cents`, dan `payment_method`. Jika `Idempotency-Key` yang sama dikirim ulang dengan nominal atau reservasi berbeda, baik jalur Redis maupun PostgreSQL langsung membalas `422 Unprocessable Entity`.
2. **Redis Fast-Path (`idemp:{user_id}:{idempotency_key}`)**: Menahan *double click* dan *retry* setelah timeout dalam < 1ms tanpa menyentuh PostgreSQL. Namun jika Redis mengalami gangguan (`redisErr != nil`) atau cache ter-evict, alur tetap jatuh dengan aman (*graceful fallback*) ke PostgreSQL `idempotency_keys`.
3. **Klaim Atomik di PostgreSQL (`claimAndInitOrder`)**: Memakai `INSERT ... ON CONFLICT DO NOTHING` yang atomik. Jika baris sudah ada, `SELECT ... FOR UPDATE` memeriksa apakah transaksi sudah `COMPLETED` (kembalikan cached response), masih `PROCESSING` sebelum `locked_until` (`409 Conflict`), atau pod sebelumnya crash (`locked_until` terlewati) sehingga pod saat ini boleh mengambil alih secara aman.
4. **Pemisahan Transaksi DB dan Panggilan Gateway**: Transaksi database `claimAndInitOrder` langsung di-`COMMIT` sebelum memanggil `ChargeWithRetry`. Artinya, **tidak ada koneksi atau row lock database yang disandera** selama HTTP call ke Payment Gateway berjalan.
5. **Replikasi Kunci ke Payment Gateway**: `IdempotencyKey` yang sama diteruskan ke `gw.CreateCharge(...)` sehingga meskipun pod kita crash tepat setelah gateway sukses sebelum sempat mengeksekusi `finalizePendingCheckout`, retry berikutnya dengan kunci yang sama tetap mengembalikan `provider_ref` yang sama dari sisi gateway tanpa mendebit ulang!

---

### 4. Payment Webhook Handler (HMAC-SHA256 Constant-Time + Replay Guard + Transisi Atomik)

```go
package payment

import (
	"context"
	"crypto/hmac"
	"crypto/sha256"
	"database/sql"
	"encoding/hex"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"math"
	"net/http"
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
)

type WebhookPayload struct {
	EventID     string        `json:"event_id"`
	ProviderRef string        `json:"provider_ref"`
	Status      PaymentStatus `json:"status"` // PAID | FAILED | REFUNDED
	AmountCents int64         `json:"amount_cents"`
}

type WebhookHandler struct {
	db            *sql.DB
	webhookSecret []byte
	maxSkew       time.Duration // misal: 5 * time.Minute
}

// verifySignature memeriksa timestamp replay window dan HMAC-SHA256 secara constant-time
func (h *WebhookHandler) verifySignature(timestampHeader, sigHeader string, rawBody []byte) error {
	tsUnix, err := strconv.ParseInt(timestampHeader, 10, 64)
	if err != nil {
		return errors.New("header X-Webhook-Timestamp tidak valid")
	}

	// 1. Replay Attack Guard: tolak payload yang lebih tua/maju dari ambang maxSkew (5 menit)
	drift := time.Since(time.Unix(tsUnix, 0))
	if math.Abs(drift.Seconds()) > h.maxSkew.Seconds() {
		return errors.New("timestamp webhook di luar batas toleransi (potensi replay attack)")
	}

	// 2. Hitung HMAC-SHA256 dari "<timestamp>.<rawBody>" dengan webhookSecret
	mac := hmac.New(sha256.New, h.webhookSecret)
	mac.Write([]byte(timestampHeader))
	mac.Write([]byte("."))
	mac.Write(rawBody)
	expectedMAC := mac.Sum(nil)

	providedMAC, err := hex.DecodeString(sigHeader)
	if err != nil {
		return errors.New("format hex signature tidak valid")
	}

	// 3. Wajib pakai hmac.Equal (constant-time) untuk mencegah timing side-channel attack
	if !hmac.Equal(expectedMAC, providedMAC) {
		return errors.New("signature HMAC webhook tidak cocok")
	}
	return nil
}

// HandleWebhook menangani POST /v1/webhooks/payment dari Payment Gateway
func (h *WebhookHandler) HandleWebhook(c *gin.Context) {
	// Baca raw body persis apa adanya SEBELUM parsing JSON (whitespace memengaruhi hash!)
	rawBody, err := io.ReadAll(io.LimitReader(c.Request.Body, 1<<20)) // batas 1MB
	if err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "gagal membaca body"})
		return
	}

	tsHeader := c.GetHeader("X-Webhook-Timestamp")
	sigHeader := c.GetHeader("X-Webhook-Signature")
	if err := h.verifySignature(tsHeader, sigHeader, rawBody); err != nil {
		c.JSON(http.StatusUnauthorized, gin.H{"error": err.Error()})
		return
	}

	var payload WebhookPayload
	if err := json.Unmarshal(rawBody, &payload); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "payload JSON tidak valid"})
		return
	}

	if err := ApplyPaymentTransition(c.Request.Context(), h.db, payload.ProviderRef, payload.Status, payload.AmountCents); err != nil {
		if errors.Is(err, ErrInvalidTransition) {
			// Transisi ilegal (misal webhook FAILED datang setelah PAID):
			// log sebagai anomali lalu balas 200 OK agar gateway tidak retry selamanya
			c.JSON(http.StatusOK, gin.H{"status": "ignored_invalid_transition"})
			return
		}
		// Error DB sementara -> balas 500 agar gateway melakukan retry otomatis
		c.JSON(http.StatusInternalServerError, gin.H{"error": "gagal memproses webhook"})
		return
	}

	c.JSON(http.StatusOK, gin.H{"status": "processed"})
}

// ApplyPaymentTransition dipakai bersama oleh WebhookHandler dan ReconciliationWorker
// untuk menjamin transisi state machine yang atomik & idempotent di PostgreSQL.
func ApplyPaymentTransition(
	ctx context.Context, db *sql.DB, providerRef string, targetStatus PaymentStatus, expectedAmount int64,
) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	// 1. Kunci baris payment berdasarkan provider_ref (UNIQUE)
	var paymentID, orderID, reservationID string
	var currentStatus PaymentStatus
	var amountCents int64

	err = tx.QueryRowContext(ctx, `
		SELECT p.id, p.order_id, o.reservation_id, p.status, p.amount_cents
		FROM payments p
		JOIN orders o ON o.id = p.order_id
		WHERE p.provider_ref = $1
		FOR UPDATE OF p, o
	`, providerRef).Scan(&paymentID, &orderID, &reservationID, &currentStatus, &amountCents)
	if err != nil {
		return fmt.Errorf("payment provider_ref=%s tidak ditemukan: %w", providerRef, err)
	}

	// Validasi nominal bila dikirim oleh webhook (mencegah manipulasi nominal parsial)
	if expectedAmount > 0 && amountCents != expectedAmount {
		return fmt.Errorf("nominal tidak cocok: db=%d, gateway=%d", amountCents, expectedAmount)
	}

	// 2. Idempotent duplicate check: jika status sudah sama, selesai bersih!
	if currentStatus == targetStatus {
		return nil
	}

	// 3. Validasi Payment State Machine: cegah transisi mundur/ilegal
	if !CanTransition(currentStatus, targetStatus) {
		return fmt.Errorf("%w: %s -> %s", ErrInvalidTransition, currentStatus, targetStatus)
	}

	// 4. Perbarui status payments & orders secara atomik
	_, err = tx.ExecContext(ctx, `
		UPDATE payments
		SET status = $1, updated_at = NOW()
		WHERE id = $2 AND status = $3
	`, targetStatus, paymentID, currentStatus)
	if err != nil {
		return err
	}

	_, err = tx.ExecContext(ctx, `
		UPDATE orders
		SET status = $1, updated_at = NOW()
		WHERE id = $2
	`, targetStatus, orderID)
	if err != nil {
		return err
	}

	// 5. Jika PAID, selesaikan reservasi dan sisipkan outbox event untuk penerbitan e-ticket
	if targetStatus == StatusPaid {
		_, err = tx.ExecContext(ctx, `
			UPDATE reservations
			SET status = 'COMPLETED'
			WHERE id = $1 AND status = 'ACTIVE'
		`, reservationID)
		if err != nil {
			return err
		}

		outboxPayload, _ := json.Marshal(map[string]string{
			"order_id":       orderID,
			"reservation_id": reservationID,
			"provider_ref":   providerRef,
		})
		_, err = tx.ExecContext(ctx, `
			INSERT INTO outbox_events (aggregate_type, aggregate_id, event_type, payload, status)
			VALUES ('order', $1, 'order.paid', $2, 'PENDING')
		`, orderID, outboxPayload)
		if err != nil {
			return err
		}
	}

	return tx.Commit()
}
```

**Penjelasan Cara Kerja Webhook Handler & Transisi Atomik:**
1. **Verifikasi Raw Body + Timestamp + `hmac.Equal`**: Body dibaca mentah dengan `io.LimitReader` (1MB) sebelum *JSON decoding* agar perbedaan spasi/urutan field tidak mengubah HMAC. Menggabungkan `<timestamp>.<rawBody>` dan mengecek selisih waktu maksimal 5 menit mencegah penyerang menangkap paket sah lalu memutarnya ulang (*replay attack*). Pembandingan memakai `hmac.Equal` agar waktu eksekusi konstan dan kebal terhadap *timing attack*.
2. **Idempotency & Concurrency lewat `SELECT ... FOR UPDATE`**: Jika Payment Gateway mengirim 2 webhook identik pada milidetik yang sama, transaksi kedua menunggu baris `payments` dibuka, lalu melihat `currentStatus == targetStatus` (`PAID == PAID`) dan keluar sebagai *no-op* yang mengembalikan `200 OK`—tanpa menerbitkan e-ticket ganda!
3. **Menolak Transisi Mundur dengan Status HTTP yang Tepat**: Jika webhook `FAILED` datang terlambat setelah transaksi sudah `PAID`, `CanTransition` mengembalikan `ErrInvalidTransition`. Handler sengaja membalas **`200 OK`** (setelah mencatat log/metrik peringatan) agar Payment Gateway berhenti mengirim ulang webhook basi tersebut, sementara error database sementara tetap dibalas `500` agar gateway melakukan retry.
4. **Atomic Outbox untuk Penerbitan E-Ticket**: Pembaruan `payments`, `orders`, `reservations`, dan penyisipan event `order.paid` ke tabel `outbox_events` terjadi dalam satu transaksi ACID (pola *Transactional Outbox* dibahas mendalam di Bab 10).

---

### 5. Payment Reconciliation Worker (Menangani Webhook yang Hilang)

```go
package payment

import (
	"context"
	"database/sql"
	"log"
	"time"
)

type ReconciliationWorker struct {
	db          *sql.DB
	gateway     GatewayClient
	interval    time.Duration // misal: 2 * time.Minute
	staleAfter  time.Duration // misal: 3 * time.Minute sejak updated_at terakhir
	batchSize   int           // misal: 100 baris per siklus
}

// Start menjalankan scheduled batch job rekonsiliasi secara berkala
func (w *ReconciliationWorker) Start(ctx context.Context) {
	ticker := time.NewTicker(w.interval)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			if err := w.reconcileBatch(ctx); err != nil {
				log.Printf("[reconcile] error siklus batch: %v", err)
			}
		}
	}
}

func (w *ReconciliationWorker) reconcileBatch(ctx context.Context) error {
	// 1. Ambil daftar pembayaran PENDING yang belum menerima webhook melewati batas staleAfter
	// Menggunakan partial index idx_payments_pending_reconcile
	rows, err := w.db.QueryContext(ctx, `
		SELECT provider_ref, amount_cents
		FROM payments
		WHERE status = 'PENDING'
		  AND provider_ref IS NOT NULL
		  AND updated_at < NOW() - ($1 * INTERVAL '1 second')
		ORDER BY updated_at ASC
		LIMIT $2
	`, int(w.staleAfter.Seconds()), w.batchSize)
	if err != nil {
		return err
	}
	defer rows.Close()

	type pendingItem struct {
		providerRef string
		amountCents int64
	}
	var items []pendingItem
	for rows.Next() {
		var it pendingItem
		if err := rows.Scan(&it.providerRef, &it.amountCents); err != nil {
			return err
		}
		items = append(items, it)
	}
	if err := rows.Err(); err != nil {
		return err
	}

	// 2. Cocokkan masing-masing transaksi ke API Settlement/Status Payment Gateway
	for _, item := range items {
		pollCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
		gwStatus, err := w.gateway.GetChargeStatus(pollCtx, item.providerRef)
		cancel()
		if err != nil {
			log.Printf("[reconcile] gagal cek gateway provider_ref=%s: %v", item.providerRef, err)
			continue
		}

		// Masih benar-benar menunggu pembayaran user di sisi gateway -> lewati
		if gwStatus == StatusPending {
			continue
		}

		// 3. Gateway sudah PAID / FAILED / REFUNDED (webhook sempat hilang!)
		// Pakai fungsi ApplyPaymentTransition yang SAMA agar tetap atomik & idempotent
		if err := ApplyPaymentTransition(ctx, w.db, item.providerRef, gwStatus, item.amountCents); err != nil {
			log.Printf("[reconcile] gagal transisi provider_ref=%s ke %s: %v", item.providerRef, gwStatus, err)
			continue
		}
		log.Printf("[reconcile] berhasil sinkronisasi provider_ref=%s -> %s", item.providerRef, gwStatus)
	}

	return nil
}
```

**Penjelasan Cara Kerja Payment Reconciliation Worker:**
1. **Query Cepat Tanpa Mengunci Baris Selama HTTP Call**: Worker pertama-tama membaca daftar maksimal `batchSize` (100 baris) pembayaran `PENDING` yang sudah diam lebih dari `staleAfter` (3 menit) menggunakan partial index `idx_payments_pending_reconcile`, lalu menutup result set sebelum melakukan panggilan jaringan ke Payment Gateway.
2. **Konvergensi ke Satu Fungsi State Transition**: Jika Payment Gateway melaporkan status sudah `PAID` atau `FAILED` (artinya webhook asli sempat hilang di jaringan), worker memanggil **`ApplyPaymentTransition`**—fungsi transisi atomik yang persis sama dengan `WebhookHandler`.
3. **Aman Terhadap Balapan (*Race Condition*) dengan Webhook Telat**: Bila pada milidetik yang sama webhook asli akhirnya tiba bersamaan dengan eksekusi worker, `SELECT ... FOR UPDATE` di dalam `ApplyPaymentTransition` mengeksekusi keduanya secara serial: pihak pertama memindahkan `PENDING -> PAID`, dan pihak kedua melihat `PAID == PAID` lalu keluar bersih tanpa duplikasi e-ticket!

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Matriks Perbandingan Lapisan Deduplikasi Pembayaran

| Pendekatan | Kecepatan (Latensi) | Ketahanan Saat Crash / Failover | Perlindungan Payload Mismatch | Peran Ideal di Produksi |
| :--- | :--- | :--- | :--- | :--- |
| **Redis-Only (`SET NX`)** | Sangat cepat (< 1ms) | Rentan kehilangan data saat Redis restart/eviction | Harus simpan hash manual | **Fast-path shield** di depan DB (bukan satu-satunya penjaga) |
| **PostgreSQL `idempotency_keys` + `UNIQUE` Constraints** | Cepat (2–8ms) | ACID & persisten (Source of Truth) | Penuh (`request_hash` + `422`) | **Penjaga integritas utama** lintas pod |
| **Gateway-Side Idempotency Only** | Lambat (300ms–1.5s setiap retry) | Bergantung retensi kunci pihak ketiga | Bervariasi per vendor | **Lapisan perlindungan hilir** saat retry jaringan |
| **Kombinasi Redis + PostgreSQL + Gateway Key + Reconciliation** | Optimal (< 1ms untuk retry cache hit) | Sangat tinggi (*defense in depth*) | Penuh end-to-end | **Standar produksi sistem pembayaran tiket** |

### Kelebihan
- **Zero Double-Charge pada Retry & Timeout**: Pengguna aman menekan ulang tombol bayar atau mengalami putus jaringan 4G tanpa pernah terdebit dua kali.
- **Anti-Tampering & Anti-Replay di Jalur Webhook**: Verifikasi HMAC-SHA256 (*constant-time*) + jendela timestamp 5 menit menutup celah pemalsuan status lunas.
- **Self-Healing Terhadap Webhook yang Hilang**: *Payment Reconciliation Worker* memastikan tidak ada pengguna yang sudah terdebit tetapi tiketnya hangus karena webhook jatuh.
- **State Machine Deterministik**: Menjamin status pembayaran tidak pernah mengalami regresi (*out-of-order corruption*).

### Kekurangan
- **Kompleksitas Manajemen Siklus Kunci**: Tabel `idempotency_keys` akan terus membengkak jika tidak dipartisi atau dibersihkan secara berkala (misalnya retensi 24–72 jam setelah `COMPLETED`).
- **Tantangan Kontrak Client-Server**: Frontend/mobile harus disiplin membuat `Idempotency-Key` baru **hanya saat pengguna memulai sesi pembayaran baru**, dan **memakai ulang kunci yang sama** saat retry atas niat bayar yang sama.
- **Beban Tambahan Rate Limit API Gateway untuk Reconciliation**: Jika ribuan pembayaran `PENDING` menumpuk saat gangguan massal, worker rekonsiliasi harus menerapkan *batching* dan *rate limiting* agar tidak terkena blokir `429` dari Payment Gateway.

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Wajib pada seluruh endpoint mutasi finansial dan penerbitan aset**: Checkout pembayaran (`POST /v1/payments/checkout`), proses *refund*, pembuatan `orders`, serta pemrosesan webhook dari Payment Gateway.
- **Wajib untuk semua operasi lintas batas jaringan eksternal**: Setiap panggilan HTTP ke Payment Gateway, penerbit voucher, atau API perbankan di mana *timeout* tidak pernah memberi kepastian apakah aksi di sisi penerima sukses atau gagal.
- **Wajib menambahkan Reconciliation Worker** pada setiap alur pembayaran asinkron (Virtual Account, QRIS, e-wallet, 3DS credit card) yang mengandalkan webhook sebagai konfirmasi akhir.

### Kapan Jangan Pakai
- **Jangan memasang tabel `idempotency_keys` pada operasi `GET` (*read-only*)**: Permintaan baca secara alami sudah idempotent; cukup gunakan caching biasa.
- **Jangan menggunakan satu `Idempotency-Key` permanen untuk seluruh percobaan bayar berbeda milik satu user**: Jika pembayaran pertama ditolak kartu (*declined* / `FAILED`) dan user mengganti metode bayar (misalnya dari kartu kredit ke QRIS), frontend **harus** membangkitkan `Idempotency-Key` baru agar percobaan baru tidak terbentur `422 Unprocessable Entity` atau respons gagal yang lama.
- **Jangan menjalankan Payment Reconciliation dengan interval terlalu agresif (misal setiap 5 detik tanpa `staleAfter`)**: Transaksi yang baru berumur 10 detik umumnya memang masih menunggu pengguna memindai QRIS atau memasukkan OTP; mem-poll terlalu dini hanya memboroskan kuota API Payment Gateway.

---

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

1. **`payment_idempotency_replayed_total` (Counter, label: `source=redis|postgres`)**: Menghitung berapa banyak permintaan duplikat yang berhasil diselamatkan lewat *cached replay*. Lonjakan tiba-tiba menandakan jaringan client bermasalah, latensi checkout meningkat, atau tombol bayar frontend tidak di-*disable* saat loading.
2. **`payment_idempotency_conflicts_total` (Counter, label: `reason=in_flight_409|payload_mismatch_422`)**: Jika `payload_mismatch_422` meningkat di atas 0, hampir pasti ada bug di frontend/mobile yang salah me-reuse `Idempotency-Key` antar order berbeda.
3. **`payment_webhook_verification_failed_total` (Counter, label: `reason=invalid_hmac|expired_timestamp`)**: Indikator langsung adanya percobaan spoofing/serangan webhook, *clock drift* server (NTP tidak sinkron), atau rotasi *webhook secret* yang belum sinkron.
4. **`payment_state_invalid_transitions_total` (Counter, label: `from_status, to_status`)**: Melacak seberapa sering webhook terlambat atau keluar urutan mencoba membalik status pembayaran (misalnya `PAID -> FAILED`).
5. **`payment_reconciliation_recovered_total` (Counter, label: `target_status=PAID|FAILED`)**: Mengukur jumlah pembayaran yang diselamatkan oleh *Reconciliation Worker* karena webhook asli hilang. Jika angka ini melonjak drastis (> 1% dari total transaksi), segera audit kesehatan endpoint webhook, firewall, atau status insiden Payment Gateway.
6. **`payment_pending_age_seconds` (Histogram / Gauge p95)**: Usia transaksi yang masih bertahan di status `PENDING`. Kenaikan tajam memperingatkan adanya keterlambatan settlement atau antrean webhook macet sebelum tiket mulai kadaluarsa.

---

## 9. Studi Kasus Industri Nyata

### A. Badai Double-Charge Saat Lonjakan 4G di Checkout Flash Sale Konser
- **Skenario Kegagalan**: Saat penjualan 5.000 tiket konser dibuka, rata-rata waktu respons API Payment Gateway melonjak dari 350ms menjadi 4,2 detik. Aplikasi mobile memiliki konfigurasi HTTP timeout 3 detik dan *interceptor* retry otomatis 2 kali tanpa header `Idempotency-Key`. Dalam 6 menit pertama, 184 pembeli tercatat terdebit 2 hingga 3 kali pada kartu kredit dan e-wallet mereka.
- **Akar Masalah**: Backend memperlakukan setiap HTTP `POST` sebagai transaksi baru tanpa deduplikasi, tidak menyimpan `idempotency_keys`, dan tidak meneruskan *idempotency key* ke Payment Gateway.
- **Perbaikan**: Menerapkan `Idempotency-Key` (UUIDv4 dibuat sekali saat layar checkout dibuka) + SHA-256 payload fingerprinting, lapisan fast-path Redis `idemp:{user_id}:{idempotency_key}`, constraint `UNIQUE (user_id, idempotency_key)` & `UNIQUE (reservation_id)` di PostgreSQL, serta meneruskan kunci yang sama ke API Payment Gateway. Insiden *double charge* turun menjadi **0** pada event berikutnya meski rasio timeout jaringan mobile tetap ~4%.

### B. Webhook Hilang Akibat Pembaruan Aturan WAF Menyebabkan Tiket Hangus Padahal Saldo Terdebit
- **Skenario Kegagalan**: Tim infrastruktur memperketat aturan Web Application Firewall (WAF) 30 menit sebelum konser besar dimulai dan tanpa sengaja memblokir rentang IP baru milik Payment Gateway selama 14 menit. Sebanyak 312 pembeli sukses membayar via Virtual Account/QRIS, tetapi webhook `payment.paid` mendapat respons `403` dan tidak sempat terkirim ulang sebelum reservasi 10 menit mereka diekspirasi oleh sweeper (Bab 07).
- **Akar Masalah**: Sistem 100% bergantung pada *push webhook* tanpa mekanisme *pull reconciliation* dan tanpa pengecekan status aktual ke gateway sebelum menandai pembayaran gagal.
- **Perbaikan**: Mengaktifkan **Payment Reconciliation Worker** setiap 2 menit (`staleAfter = 3 menit`) yang mengecek status `PENDING` langsung ke API Settlement Payment Gateway serta menyinkronkannya lewat `ApplyPaymentTransition`, ditambah integrasi pra-ekspirasi di Bab 07 agar transaksi yang sedang `PENDING` di gateway dicek dulu sebelum dikembalikan ke stok.

### C. Pembayaran Sudah `PAID` Tertimpa Menjadi `FAILED` Akibat Webhook Out-of-Order
- **Skenario Kegagalan**: Pembeli sempat mengalami gagal 3DS pada percobaan pertama lalu segera menyelesaikan pembayaran pada saluran lain dengan referensi terkait, atau Payment Gateway mengirim notifikasi `EXPIRED` yang sempat tertunda di antrean 4 menit setelah webhook `PAID` selesai diproses. Kode webhook lama langsung menjalankan `UPDATE payments SET status = $1 WHERE provider_ref = $2` tanpa mengecek status saat ini.
- **Akar Masalah**: Tidak ada *Payment State Machine guard* di kode maupun SQL sehingga status terminal `PAID` tertimpa mundur menjadi `FAILED`.
- **Perbaikan**: Menambahkan `CanTransition(currentStatus, targetStatus)` dan `WHERE id = $2 AND status = $3` di dalam transaksi `FOR UPDATE`. Setiap transisi ilegal langsung ditolak, dicatat ke metrik `payment_state_invalid_transitions_total`, dan dibalas `200 OK` agar gateway berhenti mengirim ulang.

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Menggunakan `==` Biasa untuk Membandingkan Signature HMAC**:
   Operator string `==` di Go berhenti pada byte pertama yang berbeda, membocorkan informasi waktu perbandingan (*timing side-channel attack*) yang dapat dieksploitasi untuk menebak HMAC byte demi byte.  
   *Mitigasi*: Selalu gunakan `hmac.Equal(expectedMAC, providedMAC)` dari paket standar `crypto/hmac`.
2. **Menghitung HMAC dari JSON Hasil `json.Marshal` Ulang, Bukan Raw Request Body**:
   Setelah di-unmarshal ke struct Go lalu di-marshal ulang, urutan key JSON, spasi, atau escape unicode berubah sehingga verifikasi HMAC selalu gagal pada request sah sekalipun.  
   *Mitigasi*: Baca raw bytes langsung dari `c.Request.Body` (batasi dengan `io.LimitReader`) sebelum melakukan `json.Unmarshal`.
3. **Memanggil Payment Gateway di Dalam Transaksi PostgreSQL**:
   Membuka `db.BeginTx`, mengunci baris `reservations`/`orders`, lalu menunggu respons HTTP Payment Gateway selama 3 detik akan menyandera slot PgBouncer dan memicu *connection pool exhaustion* saat flash sale.  
   *Mitigasi*: Commit dulu state `INITIATED` + `idempotency_keys (PROCESSING)` dalam transaksi < 5ms, panggil gateway di luar transaksi, lalu simpan hasil `PENDING` + `COMPLETED` pada transaksi terpisah.
4. **Mengandalkan Redis Saja Tanpa `idempotency_keys` dan `UNIQUE` Constraint di PostgreSQL**:
   Jika Redis mengalami *failover*, restart, atau *memory eviction (LRU)*, seluruh kunci deduplikasi hilang dan retry pengguna langsung memicu *double charge*.  
   *Mitigasi*: Perlakukan Redis murni sebagai *fast-path accelerator*; jadikan tabel `idempotency_keys` dan constraint `UNIQUE` di PostgreSQL sebagai *source of truth*.
5. **Mengembalikan `422` atau Error Saat Webhook Duplikat Tiba**:
   Jika webhook `PAID` datang kedua kalinya lalu server membalas `400` atau `500`, Payment Gateway menganggap pengiriman gagal dan terus membanjiri server dengan retry selama 24–72 jam.  
   *Mitigasi*: Perlakukan webhook duplikat (`currentStatus == targetStatus`) sebagai **sukses idempotent (`200 OK`)**.
6. **Tidak Mengunci `Idempotency-Key` per `user_id` dan Tidak Memvalidasi `request_hash`**:
   Menggunakan kunci global tanpa `user_id` membuka kebocoran data lintas pengguna jika kunci bisa ditebak; mengabaikan `request_hash` menyebabkan user yang keliru memakai ulang key menerima detail pembayaran dari order berbeda.  
   *Mitigasi*: Selalu gunakan kunci komposit `(user_id, key)` di PostgreSQL (`idemp:{user_id}:{idempotency_key}` di Redis) dan bandingkan SHA-256 payload (`422 Unprocessable Entity` bila tidak cocok).
7. **Membiarkan Tabel `idempotency_keys` Tumbuh Tanpa Kebijakan Retensi**:
   Menyimpan jutaan payload `response_body` JSONB selamanya akan memicu *table bloat* dan memperlambat indeks PostgreSQL.  
   *Mitigasi*: Jalankan *cleanup job* harian (atau *time-based partitioning*) untuk menghapus baris `idempotency_keys` yang sudah `COMPLETED` dan lebih tua dari 24–72 jam.

---

## 11. Rangkuman Singkat

1. **Idempotency Mutlak pada Checkout & Pembayaran**: Gunakan header `Idempotency-Key` yang diikat ke *payload SHA-256 fingerprint* (tolak `422 Unprocessable Entity` bila payload berbeda, `409 Conflict` bila masih *in-flight*, dan replay respons tersimpan bila sudah selesai) agar timeout client + retry tidak pernah memicu *double charge*.
2. **Pertahanan Berlapis Redis + PostgreSQL + Gateway**: Redis `idemp:{user_id}:{idempotency_key}` menyerap retry dalam < 1ms, PostgreSQL `idempotency_keys` + `UNIQUE (user_id, idempotency_key)` + `UNIQUE (reservation_id)` + `UNIQUE (provider_ref)` menjamin integritas mutlak saat Redis gagal, dan meneruskan `Idempotency-Key` yang sama ke Payment Gateway mengamankan sisi penyedia pembayaran.
3. **Kunci Transisi dengan Payment State Machine**: Hanya izinkan transisi searah `INITIATED -> PENDING -> PAID | FAILED | REFUNDED`; blokir setiap transisi mundur/ilegal seperti `PAID -> FAILED` akibat webhook terlambat atau keluar urutan.
4. **Amankan Webhook & Tutup Celah Webhook Hilang**: Verifikasi webhook memakai **HMAC-SHA256** atas *raw body* dengan `hmac.Equal` (*constant-time*) + *timestamp replay guard*, lalu jalankan **Payment Reconciliation Worker** berkala untuk menyinkronkan status `PENDING` terhadap API Settlement Payment Gateway lewat fungsi transisi idempotent yang sama.
5. **Interview Takeaway**: *"Untuk mencegah double-charge dan anomali pembayaran pada sistem ticketing bertrafik tinggi, saya menggabungkan `Idempotency-Key` + payload SHA-256 fingerprinting dengan fast-path Redis (`idemp:{user_id}:{key}`) dan PostgreSQL `UNIQUE` constraints sebagai source of truth, mengeksekusi panggilan Payment Gateway di luar transaksi DB dengan exponential backoff + jitter memakai kunci yang sama, mengunci alur status via Payment State Machine (`INITIATED -> PENDING -> PAID | FAILED | REFUNDED`), memverifikasi webhook dengan HMAC-SHA256 `hmac.Equal` + replay window, serta menutup risiko webhook hilang lewat Payment Reconciliation Worker berkala."*

---

**Navigasi Bab:**
- Bab Sebelumnya: [07. Ticket Reservation & Expiration](../07-ticket-reservation-and-expiration/README.md)
- Bab Selanjutnya: [09. Seat Selection & Seat Locking](../09-seat-selection-and-locking/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
