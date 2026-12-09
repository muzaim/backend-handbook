# 07. Ticket Reservation & Expiration (TTL 10 Menit)

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada pembukaan penjualan **5.000 tiket konser** untuk **100.000 pengguna konkuren**, seluruh tiket terjual habis di layar frontend dalam 45 detik pertama. Namun, 15 menit kemudian tim operasional melihat anomali serius di dashboard: dari 5.000 tiket yang dikunci di halaman checkout, hanya **3.400 tiket yang benar-benar dibayar**, sementara **1.600 tiket sisanya** berasal dari pengguna yang menutup browser, kehabisan saldo e-wallet, gagal OTP, atau sekadar iseng menahan keranjang belanja.

Tanpa mekanisme **Ticket Reservation & Expiration** yang disiplin, dua bencana produksi langsung muncul bersamaan:

1. **Ghost Sold-Out (Stok Terkunci Selamanya)**: 1.600 tiket tersebut tetap berstatus `RESERVED` dan `available_stock = 0` di `ticket_tiers`, sehingga ribuan pembeli serius di antrean tidak bisa membeli tiket padahal 32% kursi konser sebenarnya masih kosong.
2. **Payment vs Expiration Race Condition**: Ketika tim menambahkan *background job* sederhana untuk melepaskan tiket setelah **10 menit**, muncul insiden baru pada pukul 10:10:00. Seorang pembeli menyelesaikan pembayaran di Payment Gateway tepat pada detik **09:59.950**, tetapi webhook konfirmasi pembayaran baru tiba di server pada detik **10:00.005**. Pada detik **10:00.000**, Expiration Worker lebih dulu mengubah reservasi menjadi `EXPIRED` dan mengembalikan stok ke `ticket_tiers`. Dua detik kemudian pembeli lain langsung memesan kursi yang sama, sementara handler webhook pembayaran tetap menandai pesanan pertama sebagai `PAID`. Hasilnya: **2 orang membayar sah untuk 1 kursi yang sama (double booking)** atau **uang terpotong namun tiket hangus tanpa refund otomatis**.

**Solusi dengan Temporary Ticket Reservation & Atomic Expiration:**
Memisahkan siklus hidup tiket menjadi state machine yang ketat (`AVAILABLE -> RESERVED -> PAID`, dengan jalur pemulihan `RESERVED -> AVAILABLE`), mengunci reservasi sementara selama **10 menit** (`expires_at = NOW() + INTERVAL '10 minutes'`), menggabungkan **RabbitMQ Delayed Queue (`x-message-ttl: 600000` + DLX `ticketing.reservations`)** dengan **PostgreSQL Background Sweeper (`FOR UPDATE SKIP LOCKED`)** sebagai *safety net*, serta menyerialisasi transisi `Payment Success` vs `Reservation Expiration` lewat `SELECT ... FOR UPDATE` pada baris `reservations` disertai kebijakan **auto-refund** untuk pembayaran terlambat (*late payment*).

---

## 2. Apa Itu dan Buat Apa?

**Ticket Reservation & Expiration** adalah mekanisme alokasi stok sementara (*temporary inventory hold*) yang memberikan jendela waktu terbatas (standar industri ticketing: **10 menit**) bagi pengguna untuk menyelesaikan pembayaran setelah berhasil mengklaim tiket, lalu secara otomatis dan deterministik mengembalikan tiket ke kolam tersedia apabila pembayaran tidak selesai tepat waktu.

### A. Lifecycle Reservasi & State Machine Kanonik

Dalam arsitektur ticketing ini, dua entitas bergerak secara sinkron di dalam transaksi PostgreSQL yang sama:

1. **State Machine Tiket / Kursi (`seats.status` & alokasi `ticket_tiers.available_stock`)**:
   - `AVAILABLE`: Tiket/kursi bebas diklaim oleh siapa pun.
   - `RESERVED`: Tiket/kursi sedang dipegang eksklusif oleh 1 reservasi aktif selama maksimal **10 menit** (`reserved_until = expires_at`). Stok `ticket_tiers.available_stock` sudah dikurangi secara atomik.
   - `PAID`: Pembayaran terkonfirmasi sah; kepemilikan kursi bersifat final dan tidak boleh pernah dikembalikan oleh Expiration Worker.
   - **Jalur Pemulihan (`RESERVED -> AVAILABLE`)**: Jika waktu 10 menit habis (`EXPIRED`), pembayaran gagal permanen, atau pengguna membatalkan checkout (`CANCELLED`), status kursi kembali ke `AVAILABLE` dan `ticket_tiers.available_stock` ditambah kembali sebesar `quantity`.

2. **State Machine Reservasi (`reservations.status`)**:
   - `ACTIVE`: Reservasi sedang berjalan (`NOW() < expires_at`) dan menahan stok.
   - `COMPLETED`: Pembayaran sukses sebelum batas waktu; state terminal positif.
   - `EXPIRED`: Waktu 10 menit terlewati tanpa pembayaran sah dan stok sudah dikembalikan; state terminal negatif.
   - `CANCELLED`: Pengguna secara eksplisit membatalkan pesanan atau pembayaran ditolak permanen dan stok sudah dikembalikan; state terminal negatif.

### B. Bagaimana Sistem Menjamin Satu Tiket Tidak Bisa Direservasi Dua Kali?

Sistem menerapkan **pertahanan berlapis (*defense in depth*)** dari edge hingga skema database:

1. **Lapisan Depan — Redis Pre-Check**:
   - Untuk kategori *General Admission* (`ticket_tiers`), Redis atomic Lua decrement pada `stock:tier:{tier_id}` menolak trafik berlebih (*fail-fast*) saat stok sudah `0`.
   - Untuk kursi bernomor (`seats`, misalnya `A1`), Redis `SET lock:seat:{event_id}:{seat_code} <token> NX PX 600000` menyaring perebutan simultan di memori.
2. **Lapisan Transaksi — Conditional Atomic Update di PostgreSQL**:
   - General Admission: `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1`.
   - Kursi bernomor: `UPDATE seats SET status = 'RESERVED', reserved_by = $1, reservation_id = $2, reserved_until = $3 WHERE id = $4 AND status = 'AVAILABLE'`. Jika `RowsAffected() == 0`, kursi pasti sudah direservasi atau dibayar pengguna lain.
3. **Lapisan Integritas Skema — Hard DB Constraints**:
   - `CHECK (available_stock >= 0)` pada `ticket_tiers` mencegah stok minus mutlak.
   - `UNIQUE (event_id, seat_code)` pada `seats` menjamin satu nomor kursi fisik hanya direpresentasikan oleh satu baris.
   - `UNIQUE (reservation_id)` pada `orders` menjamin satu reservasi hanya dapat melahirkan tepat satu order pembayaran.

### C. Perbandingan 3 Mekanisme Expiration

Menentukan kapan reservasi 10 menit harus kedaluwarsa adalah keputusan arsitektur yang krusial. Ada tiga pendekatan utama yang sering dibandingkan di produksi:

1. **Redis TTL + Keyspace Notifications (`__keyevent@0__:expired`)**:
   - Membuat key sementara dengan `EX 600` lalu berlangganan event Pub/Sub saat key kedaluwarsa.
   - **Bahaya Kritis Jika Dipakai Sendirian**: Redis Pub/Sub bersifat **fire-and-forget (*best-effort*) dan tidak persisten**. Tidak ada *acknowledgment*, tidak ada *retry*, dan tidak ada antrean saat subscriber down. Jika worker Go sedang restart/deploy 3 detik tepat ketika 200 key kedaluwarsa, ke-200 event hilang selamanya dan 200 tiket terkunci permanen! Selain itu, Redis menerapkan *lazy expiration* (event bisa terlambat jika banyak key expired bersamaan atau memori penuh memicu eviction).
2. **RabbitMQ Delayed Queue (`x-message-ttl: 600000` + Dead Letter Exchange `ticketing.reservations`)**:
   - Saat reservasi dibuat, service mengirim pesan berisi `reservation_id` ke antrean tunda `reservations.delay.10m` tanpa consumer langsung, dengan `x-message-ttl = 600000` ms (10 menit) dan `x-dead-letter-exchange = ticketing.reservations` (`routing-key = reservation.expired`).
   - Setelah tepat 10 menit, RabbitMQ memindahkan pesan secara otomatis ke `reservations.expired.q` yang dibaca oleh Expiration Worker dengan **manual ACK**, pesan persisten di disk, retry terkontrol, dan DLQ (`reservations.expired.dlq`).
   - **Celah Tunggal**: Jika pod API crash tepat *setelah* PostgreSQL `COMMIT` namun *sebelum* `Publish` ke RabbitMQ selesai (tanpa Outbox), atau jika broker RabbitMQ sempat tidak dapat dijangkau, pesan delay tidak pernah terkirim.
3. **Background Scheduled Sweeper Job di PostgreSQL (`FOR UPDATE SKIP LOCKED`)**:
   - Worker periodik (setiap 15–30 detik) menanyakan langsung ke sumber kebenaran (*source of truth*) PostgreSQL:
     `SELECT id FROM reservations WHERE status = 'ACTIVE' AND expires_at <= NOW() ORDER BY expires_at ASC LIMIT 100 FOR UPDATE SKIP LOCKED`.
   - Karena memakai indeks parsial (`WHERE status = 'ACTIVE'`), query tetap super cepat bahkan saat tabel memiliki jutaan baris historis. Klausa `FOR UPDATE SKIP LOCKED` memungkinkan banyak replica sweeper bekerja paralel tanpa saling memblokir atau memproses reservasi yang sama dua kali.
   - **Peran Terbaik**: Menjadi **jaring pengaman (*self-healing safety net*)** bagi RabbitMQ Delayed Queue agar *zero ticket leak* terjamin 100% dalam segala skenario kegagalan jaringan maupun crash.

> Baca juga materi fondasi terkait di repositori ini: [Message Queues](../../../async-and-distributed-systems/message-queues/README.md) dan [Database Concurrency Control](../../../performance-and-data/database-concurrency-control/README.md).

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Pada konser berkapasitas **5.000 tiket dengan 100.000 pengguna konkuren**:

1. **Mengembalikan 20–40% Inventori yang Terbuang (Cart Abandonment Recovery)**: Dalam flash sale nyata, 20% hingga 40% checkout berakhir gagal atau ditinggalkan pengguna. Tanpa expiration 10 menit yang cepat dan andal, ribuan tiket terjebak berstatus terjual padahal tidak menghasilkan pemasukan (*lost revenue*).
2. **Menjaga Keadilan Antrean (*Fairness*) Tanpa Membebani Database**: Pengguna yang menang akses dari Virtual Waiting Room (Bab 05) berhak mendapat waktu 10 menit yang tenang untuk membayar tanpa takut tiketnya direbut di tengah proses OTP. Di sisi lain, RabbitMQ Delayed Queue memproses ribuan kedaluwarsa tepat waktu secara *event-driven* tanpa membombardir PostgreSQL dengan polling agresif setiap detik.
3. **Mencegah Double-Booking dan Kehilangan Uang pada Batas Detik ke-600**: Di trafik tinggi, puluhan pembayaran pasti tiba tepat di rentang detik `09:58` hingga `10:02`. Hanya serialisasi transisi state atomik (`SELECT ... FOR UPDATE`) yang mampu menjamin konsistensi mutlak antara **status tiket** dan **status uang**.
4. **Ketahanan Terhadap Kegagalan Parsial (*Self-Healing Inventory*)**: Kombinasi RabbitMQ Delayed Queue (jalur cepat presisi) + PostgreSQL Sweeper `FOR UPDATE SKIP LOCKED` (jalur rekonsiliasi) menjamin tidak ada satu pun tiket yang bocor permanen meskipun Redis flush, pod API crash saat publish, atau RabbitMQ restart.

---

## 4. Cara Kerjanya

### A. Diagram State Machine Tiket & Reservasi

```
[State Machine Tiket / Kursi (seats.status)]

                     CreateReservation()
                   (Atomic Stock Deduct /
                    Seat Lock, TTL 10 min)
   +-----------+ -----------------------------> +----------+
   | AVAILABLE |                                | RESERVED |
   +-----------+ <----------------------------- +----------+
         ^        ExpireReservation() (T+10m)        |
         |        atau Payment Failed / Cancel       | CompleteReservationOnPayment()
         |        (Restore Stock + Release Seat)     | (Payment Webhook PAID)
         |                                           v
         |                                      +----------+
         +--------- (Tidak boleh kembali) --X-- |   PAID   | (Terminal State)
                                                +----------+


[State Machine Baris Reservasi (reservations.status)]

   +--------+ --- Payment Success (sebelum expired) ---> +-----------+
   |        |                                            | COMPLETED | (Final)
   | ACTIVE | --- Timeout 10 Menit (Worker/Sweeper) ---> +-----------+
   | (TTL   |                                            |  EXPIRED  | (Final)
   |  10m)  | --- User Cancel / Payment Hard Fail -----> +-----------+
   +--------+                                            | CANCELLED | (Final)
                                                         +-----------+
```

### B. Arsitektur Hybrid Expiration (RabbitMQ Delayed Queue + PostgreSQL Sweeper)

```
+---------------+      1. TX: Deduct stock & INSERT reservation (ACTIVE, +10m)
|  Booking API  | -------------------------------------------------------------> +------------+
|  (Go + Gin)   |                                                                | PostgreSQL |
+-------+-------+                                                                |  (Source   |
        |                                                                        |  of Truth) |
        | 2. Publish {reservation_id}                                            +-----+------+
        |    (after DB COMMIT)                                                         ^
        v                                                                              |
+------------------------------------------------------+                               |
| RabbitMQ Topology (Delayed Expiration Pattern)       |                               |
|                                                      |                               |
|  [Queue: reservations.delay.10m]                     |                               |
|   - Tanpa consumer aktif                             |                               |
|   - x-message-ttl: 600000 (10 menit)                 |                               |
|   - x-dead-letter-exchange: ticketing.reservations   |                               |
|   - x-dead-letter-routing-key: reservation.expired   |                               |
|                     |                                |                               |
|                     | (Setelah tepat 600.000 ms)     |                               |
|                     v                                |                               |
|  [Exchange: ticketing.reservations]                  |                               |
|                     | routing_key: reservation.expired                               |
|                     v                                |                               |
|  [Queue: reservations.expired.q] --(poison msg)--> [ticketing.dlx -> *.dlq]          |
+---------------------+--------------------------------+                               |
                      |                                                                |
                      | 3a. Jalur Utama (Presisi ~10:00)                               |
                      v                                                                |
            +-------------------+   4. SELECT ... FOR UPDATE (guard status='ACTIVE')   |
            | Expiration Worker | -----------------------------------------------------+
            |   (Go Consumer)   |   5. Restore stock & seat -> COMMIT -> Sync Redis    |
            +-------------------+                                                      |
                                                                                       |
            +-------------------+   3b. Safety Net (Tiap 15s, jika RMQ miss/crash)     |
            |  Sweeper Worker   | -----------------------------------------------------+
            | (Scheduled Cron)  |   SELECT ... WHERE status='ACTIVE' AND expires_at<=NOW()
            +-------------------+   ORDER BY expires_at ASC LIMIT 100 FOR UPDATE SKIP LOCKED
```

### C. Timeline Race Condition Kritis: Payment Success (09:59.950) vs Expiration (10:00.000)

Perhatikan dua skenario penjadwalan yang terjadi ketika kedua proses menembak baris `reservations` yang sama dalam rentang 5 milidetik:

```
KASUS 1: Payment Webhook Mendapat Row Lock Lebih Dulu (User Dapat Tiket)
========================================================================
Waktu        Payment Webhook Handler              Expiration Worker               DB (reservations row)
---------    ----------------------------------   -----------------------------   -----------------------
09:59.950    User sukses bayar di Gateway                                         status='ACTIVE'
10:00.000                                         Terima msg reservation.expired  status='ACTIVE'
10:00.002    BEGIN TX                                                             status='ACTIVE'
10:00.003    SELECT ... WHERE id=$1 FOR UPDATE    BEGIN TX                        [LOCKED oleh Payment]
10:00.004    Cek status == 'ACTIVE' -> LOLOS!     SELECT ... FOR UPDATE           [Expiration BLOCKED]
10:00.006    UPDATE reservations -> 'COMPLETED'                                   status='COMPLETED'
             UPDATE seats -> 'PAID'
             UPDATE orders & payments -> 'PAID'
10:00.008    COMMIT (Lock dilepas)                                                status='COMPLETED'
10:00.009                                         [Lock diperoleh oleh Worker]    status='COMPLETED'
10:00.010                                         Baca status == 'COMPLETED'
                                                  != 'ACTIVE' -> NO-OP!
                                                  ROLLBACK & ACK RabbitMQ         (Stok TIDAK diubah!)


KASUS 2: Expiration Worker Mendapat Row Lock Lebih Dulu (Late Payment -> Auto-Refund)
=====================================================================================
Waktu        Payment Webhook Handler              Expiration Worker               DB (reservations row)
---------    ----------------------------------   -----------------------------   -----------------------
09:59.950    User sukses bayar di Gateway                                         status='ACTIVE'
10:00.000                                         BEGIN TX                        status='ACTIVE'
10:00.001                                         SELECT ... FOR UPDATE           [LOCKED oleh Worker]
10:00.003    BEGIN TX                             Cek status='ACTIVE' &           [Payment BLOCKED]
             SELECT ... FOR UPDATE                expires_at <= NOW() -> EXPIRE!
10:00.005                                         UPDATE reservations -> 'EXPIRED'
                                                  UPDATE seats -> 'AVAILABLE'
                                                  UPDATE ticket_tiers stock + qty
10:00.007                                         COMMIT (Lock dilepas)           status='EXPIRED'
10:00.008    [Lock diperoleh oleh Payment]                                        status='EXPIRED'
10:00.009    Baca status == 'EXPIRED'!
             JANGAN aktifkan tiket (bisa sudah
             dipesan User B!).
             1. Catat payment PAID + flag late
             2. INSERT outbox_events:
                'payment.late_refund_required'
10:00.012    COMMIT -> Refund Worker otomatis                                     status='EXPIRED'
             mengembalikan dana ke User A!                                        (0 double booking,
                                                                                   0 uang hilang!)
```

> **Optimasi Grace Period di Produksi:** Banyak platform ticketing besar menampilkan hitung mundur **10:00** di UI dan menolak inisiasi pembayaran baru setelah `10:00`, namun memasang TTL delayed queue / sweeper pada **10:30 atau 11:00** (*grace buffer* 30–60 detik). Trik ini mereduksi >95% kejadian *late-payment refund* akibat latensi jaringan Payment Gateway, sementara `SELECT ... FOR UPDATE` + *auto-refund* tetap aktif menangani 5% kasus ekstrem (misalnya webhook tertunda 3 menit).

---

## 5. Cuplikan Logika Inti (Implementasi di Go, PostgreSQL, RabbitMQ, & Redis)

### 1. Skema PostgreSQL Kanonik & Partial Index untuk Sweeper

```sql
CREATE TABLE ticket_tiers (
    id              UUID PRIMARY KEY,
    event_id        UUID        NOT NULL,
    name            TEXT        NOT NULL,
    price_cents     BIGINT      NOT NULL,
    total_stock     INT         NOT NULL,
    available_stock INT         NOT NULL CHECK (available_stock >= 0),
    version         INT         NOT NULL DEFAULT 1,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE reservations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id   UUID        NOT NULL,
    tier_id    UUID        NOT NULL REFERENCES ticket_tiers(id),
    user_id    UUID        NOT NULL,
    quantity   INT         NOT NULL CHECK (quantity > 0),
    status     TEXT        NOT NULL CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '10 minutes'),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partial index krusial: hanya mengindeks baris ACTIVE sehingga Sweeper selalu O(log N_active)
CREATE INDEX idx_reservations_active_expires_at
    ON reservations (expires_at)
    WHERE status = 'ACTIVE';

CREATE TABLE seats (
    id             UUID PRIMARY KEY,
    event_id       UUID        NOT NULL,
    tier_id        UUID        NOT NULL REFERENCES ticket_tiers(id),
    seat_code      TEXT        NOT NULL,
    status         TEXT        NOT NULL CHECK (status IN ('AVAILABLE', 'RESERVED', 'PAID')),
    reserved_by    UUID,
    reservation_id UUID        REFERENCES reservations(id),
    reserved_until TIMESTAMPTZ,
    version        INT         NOT NULL DEFAULT 1,
    UNIQUE (event_id, seat_code)
);

CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID        NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID        NOT NULL,
    total_cents     BIGINT      NOT NULL,
    status          TEXT        NOT NULL CHECK (status IN ('PENDING', 'PAID', 'EXPIRED', 'REFUND_REQUIRED')),
    idempotency_key TEXT        NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, idempotency_key)
);

CREATE TABLE payments (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id     UUID        NOT NULL REFERENCES orders(id),
    provider_ref TEXT        NOT NULL UNIQUE,
    amount_cents BIGINT      NOT NULL,
    status       TEXT        NOT NULL CHECK (status IN ('INITIATED', 'PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE outbox_events (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type TEXT        NOT NULL,
    aggregate_id   UUID        NOT NULL,
    event_type     TEXT        NOT NULL,
    payload        JSONB       NOT NULL,
    status         TEXT        NOT NULL DEFAULT 'PENDING',
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at   TIMESTAMPTZ
);
```

**Penjelasan Skema:**
1. `idx_reservations_active_expires_at` adalah **partial index** (`WHERE status = 'ACTIVE'`). Setelah konser selesai dan ada 5 juta baris `COMPLETED`/`EXPIRED`, ukuran indeks tetap sangat kecil (hanya memuat reservasi yang masih aktif) sehingga query sweeper selesai dalam hitungan milidetik.
2. `UNIQUE (reservation_id)` di tabel `orders` dan `UNIQUE (provider_ref)` di `payments` memblokir pembuatan order ganda dari satu reservasi maupun pencatatan pembayaran duplikat di level database.
3. `expires_at` menggunakan `NOW() + INTERVAL '10 minutes'` dari jam server PostgreSQL (*single clock source*) agar bebas dari *clock skew* antar pod Go.

---

### 2. Deklarasi Topologi RabbitMQ Delayed Queue (`x-message-ttl: 600000` + DLX)

```go
package reservation

import (
	"fmt"

	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	ReservationsExchange  = "ticketing.reservations"
	DeadLetterExchange    = "ticketing.dlx"
	DelayQueue10m         = "reservations.delay.10m"
	ExpiredQueue          = "reservations.expired.q"
	ExpiredDLQ            = "reservations.expired.dlq"
	RoutingKeyExpired     = "reservation.expired"
	ReservationTTLMs      = 600_000 // 10 menit dalam milidetik
)

// SetupReservationTopology mendeklarasikan delayed queue TTL + DLX di RabbitMQ
func SetupReservationTopology(ch *amqp.Channel) error {
	// 1. Exchange utama untuk event kedaluwarsa reservasi
	if err := ch.ExchangeDeclare(ReservationsExchange, "direct", true, false, false, false, nil); err != nil {
		return fmt.Errorf("declare reservations exchange: %w", err)
	}
	// 2. Dead Letter Exchange untuk poison messages yang gagal diproses consumer
	if err := ch.ExchangeDeclare(DeadLetterExchange, "direct", true, false, false, false, nil); err != nil {
		return fmt.Errorf("declare dlx: %w", err)
	}

	// 3. DLQ permanen untuk investigasi pesan gagal
	if _, err := ch.QueueDeclare(ExpiredDLQ, true, false, false, false, nil); err != nil {
		return fmt.Errorf("declare expired dlq: %w", err)
	}
	if err := ch.QueueBind(ExpiredDLQ, RoutingKeyExpired, DeadLetterExchange, false, nil); err != nil {
		return fmt.Errorf("bind expired dlq: %w", err)
	}

	// 4. Queue tujuan akhir yang dikonsumsi oleh Expiration Worker
	if _, err := ch.QueueDeclare(ExpiredQueue, true, false, false, false, amqp.Table{
		"x-dead-letter-exchange":    DeadLetterExchange,
		"x-dead-letter-routing-key": RoutingKeyExpired,
	}); err != nil {
		return fmt.Errorf("declare expired queue: %w", err)
	}
	if err := ch.QueueBind(ExpiredQueue, RoutingKeyExpired, ReservationsExchange, false, nil); err != nil {
		return fmt.Errorf("bind expired queue: %w", err)
	}

	// 5. Queue tunda (parking queue) tanpa consumer: pesan otomatis diteruskan setelah 10 menit
	if _, err := ch.QueueDeclare(DelayQueue10m, true, false, false, false, amqp.Table{
		"x-message-ttl":             int32(ReservationTTLMs),
		"x-dead-letter-exchange":    ReservationsExchange,
		"x-dead-letter-routing-key": RoutingKeyExpired,
	}); err != nil {
		return fmt.Errorf("declare delay queue: %w", err)
	}

	return nil
}
```

**Penjelasan Cara Kerja Topologi RabbitMQ:**
1. `reservations.delay.10m` sengaja **tidak memiliki consumer**. Setiap pesan yang diterbitkan ke queue ini akan "diparkir" selama `x-message-ttl = 600000` ms (10 menit).
2. Karena seluruh pesan pada antrean ini memakai TTL seragam (10 menit), urutan FIFO identik dengan urutan waktu kedaluwarsa—sehingga bebas dari masalah *head-of-line blocking* pada per-message TTL.
3. Begitu TTL habis, RabbitMQ meneruskan pesan ke `ticketing.reservations` dengan routing key `reservation.expired`, masuk ke `reservations.expired.q` untuk diproses Expiration Worker. Jika pesan rusak/gagal permanen (`Nack(requeue=false)`), ia masuk ke `ticketing.dlx` -> `reservations.expired.dlq`.

---

### 3. `CreateReservation` (10 Menit) dengan Redis Pre-Check, PostgreSQL Atomic Guard, & RabbitMQ Publish

```go
package reservation

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"
	"github.com/redis/go-redis/v9"
)

var (
	ErrOutOfStock                    = errors.New("stok tiket tidak mencukupi")
	ErrSeatAlreadyReserved           = errors.New("kursi sudah direservasi atau terjual")
	ErrReservationExpiredLatePayment = errors.New("reservasi sudah kedaluwarsa; pembayaran ditandai untuk auto-refund")
)

type Service struct {
	db     *sql.DB
	rdb    *redis.Client
	amqpCh *amqp.Channel
}

type CreateReservationInput struct {
	EventID  string
	TierID   string
	UserID   string
	Quantity int
	SeatIDs  []string // opsional: diisi jika memesan kursi bernomor (misalnya VIP A1)
}

type ReservationResult struct {
	ReservationID string
	ExpiresAt     time.Time
}

type ExpirationMessage struct {
	ReservationID string `json:"reservation_id"`
}

// Lua script atomik untuk memotong pre-filter stok Redis tanpa membuat nilai negatif
var luaDecrStock = redis.NewScript(`
local current = tonumber(redis.call('GET', KEYS[1]) or '-1')
local qty = tonumber(ARGV[1])
if current < 0 then
    return -2 -- cache miss: biarkan jatuh ke PostgreSQL
end
if current < qty then
    return -1 -- stok habis di fast-path
end
return redis.call('DECRBY', KEYS[1], qty)
`)

// CreateReservation membuat reservasi sementara 10 menit dengan proteksi berlapis Redis + PostgreSQL
func (s *Service) CreateReservation(ctx context.Context, in CreateReservationInput) (*ReservationResult, error) {
	if len(in.SeatIDs) > 0 && len(in.SeatIDs) != in.Quantity {
		return nil, fmt.Errorf("jumlah seat_ids (%d) harus sama dengan quantity (%d)", len(in.SeatIDs), in.Quantity)
	}

	// 1. Redis Fast-Path Pre-Check untuk meredam trafik saat stok sudah 0
	stockKey := fmt.Sprintf("stock:tier:%s", in.TierID)
	redisDeducted := false
	resVal, err := luaDecrStock.Run(ctx, s.rdb, []string{stockKey}, in.Quantity).Int()
	if err == nil {
		if resVal == -1 {
			return nil, ErrOutOfStock
		}
		if resVal >= 0 {
			redisDeducted = true
		}
	}
	// Jika terjadi error setelah Redis terpotong, kembalikan counter Redis (best-effort)
	rollbackRedis := func() {
		if redisDeducted {
			_ = s.rdb.IncrBy(context.Background(), stockKey, int64(in.Quantity)).Err()
		}
	}

	// 2. Transaksi PostgreSQL sebagai Source of Truth
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("set lock_timeout: %w", err)
	}

	// 3. Atomic Conditional Update pada ticket_tiers (mencegah overselling & stok minus)
	var remaining int
	err = tx.QueryRowContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    version = version + 1,
		    updated_at = NOW()
		WHERE id = $2
		  AND available_stock >= $1
		RETURNING available_stock
	`, in.Quantity, in.TierID).Scan(&remaining)
	if errors.Is(err, sql.ErrNoRows) {
		rollbackRedis()
		return nil, ErrOutOfStock
	}
	if err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("deduct tier stock: %w", err)
	}

	// 4. Insert baris reservations dengan TTL eksak 10 menit dari jam PostgreSQL
	var res ReservationResult
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		RETURNING id, expires_at
	`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&res.ReservationID, &res.ExpiresAt)
	if err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("insert reservation: %w", err)
	}

	// 5. Jika memesan kursi bernomor, klaim setiap kursi secara atomik (AVAILABLE -> RESERVED)
	for _, seatID := range in.SeatIDs {
		tag, err := tx.ExecContext(ctx, `
			UPDATE seats
			SET status = 'RESERVED',
			    reserved_by = $1,
			    reservation_id = $2,
			    reserved_until = $3,
			    version = version + 1
			WHERE id = $4
			  AND tier_id = $5
			  AND status = 'AVAILABLE'
		`, in.UserID, res.ReservationID, res.ExpiresAt, seatID, in.TierID)
		if err != nil {
			rollbackRedis()
			return nil, fmt.Errorf("reserve seat %s: %w", seatID, err)
		}
		affected, _ := tag.RowsAffected()
		if affected != 1 {
			rollbackRedis()
			return nil, ErrSeatAlreadyReserved
		}
	}

	if err := tx.Commit(); err != nil {
		rollbackRedis()
		return nil, fmt.Errorf("commit reservation: %w", err)
	}

	// 6. Publish pesan ke RabbitMQ Delayed Queue (10 menit) di luar TX database.
	//    Jika publish gagal sementara, PostgreSQL Sweeper tetap menjadi safety net!
	payload, _ := json.Marshal(ExpirationMessage{ReservationID: res.ReservationID})
	_ = s.amqpCh.PublishWithContext(ctx, "", DelayQueue10m, false, false, amqp.Publishing{
		ContentType:  "application/json",
		DeliveryMode: amqp.Persistent,
		Body:         payload,
	})

	return &res, nil
}
```

**Penjelasan Cara Kerja `CreateReservation`:**
1. **Redis Pre-Check (`luaDecrStock`)** menahan ribuan permintaan saat stok habis sebelum menyentuh database; jika cache miss (`-2`) atau Redis sementara down, eksekusi tetap berjalan aman ke PostgreSQL.
2. **Atomic Conditional Update** di `ticket_tiers` menjamin `available_stock >= quantity` dievaluasi atomik dalam satu statement SQL.
3. **Conditional Seat Claim** (`WHERE id = $4 AND status = 'AVAILABLE'`) memastikan satu kursi tidak mungkin direservasi dua kali meskipun dua user lolos ke PostgreSQL bersamaan—salah satunya pasti mendapat `RowsAffected == 0` dan seluruh transaksi di-`ROLLBACK`.
4. **Publish RabbitMQ di Luar Transaksi**: Koneksi database tidak pernah ditahan selama network I/O ke broker. Jika publish gagal (misalnya broker sedang *failover*), reservasi tetap sah dan akan dilepas oleh **Background Sweeper** pada menit ke-10.

---

### 4. `ExpireReservation` (Idempotent Guard `status = 'ACTIVE'`)

```go
// ExpireReservation melepaskan reservasi kedaluwarsa secara atomik & idempotent.
// Mengembalikan expired=true jika reservasi benar-benar diubah dari ACTIVE -> EXPIRED.
func (s *Service) ExpireReservation(ctx context.Context, reservationID string) (bool, error) {
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return false, fmt.Errorf("begin expire tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return false, fmt.Errorf("set lock_timeout: %w", err)
	}

	// 1. Kunci baris reservations dengan FOR UPDATE agar terserialisasi penuh
	//    terhadap CompleteReservationOnPayment yang mungkin tiba di milidetik sama
	var (
		tierID    string
		eventID   string
		quantity  int
		status    string
		isExpired bool
	)
	err = tx.QueryRowContext(ctx, `
		SELECT tier_id, event_id, quantity, status, (expires_at <= NOW()) AS is_expired
		FROM reservations
		WHERE id = $1
		FOR UPDATE
	`, reservationID).Scan(&tierID, &eventID, &quantity, &status, &isExpired)
	if errors.Is(err, sql.ErrNoRows) {
		return false, nil // Reservasi tidak ditemukan -> idempotent no-op
	}
	if err != nil {
		return false, fmt.Errorf("lock reservation: %w", err)
	}

	// 2. Idempotent guard: hanya proses jika masih ACTIVE dan sudah lewat expires_at (jam PostgreSQL)
	if status != "ACTIVE" || !isExpired {
		return false, nil
	}

	// 3. Transisi state reservations secara guarded: ACTIVE -> EXPIRED
	res, err := tx.ExecContext(ctx, `
		UPDATE reservations
		SET status = 'EXPIRED'
		WHERE id = $1
		  AND status = 'ACTIVE'
	`, reservationID)
	if err != nil {
		return false, fmt.Errorf("update reservation expired: %w", err)
	}
	affected, _ := res.RowsAffected()
	if affected == 0 {
		return false, nil
	}

	// 4. Kembalikan stok tier secara atomik
	if _, err := tx.ExecContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock + $1,
		    version = version + 1,
		    updated_at = NOW()
		WHERE id = $2
	`, quantity, tierID); err != nil {
		return false, fmt.Errorf("restore tier stock: %w", err)
	}

	// 5. Kembalikan kursi bernomor (jika ada) dari RESERVED -> AVAILABLE, sekaligus ambil seat_code untuk sinkronisasi Redis
	rows, err := tx.QueryContext(ctx, `
		UPDATE seats
		SET status = 'AVAILABLE',
		    reserved_by = NULL,
		    reservation_id = NULL,
		    reserved_until = NULL,
		    version = version + 1
		WHERE reservation_id = $1
		  AND status = 'RESERVED'
		RETURNING seat_code
	`, reservationID)
	if err != nil {
		return false, fmt.Errorf("release reserved seats: %w", err)
	}
	var releasedSeatCodes []string
	for rows.Next() {
		var code string
		if err := rows.Scan(&code); err != nil {
			rows.Close()
			return false, err
		}
		releasedSeatCodes = append(releasedSeatCodes, code)
	}
	rows.Close()

	// 6. Tandai order terkait (jika sudah sempat dibuat) sebagai EXPIRED
	if _, err := tx.ExecContext(ctx, `
		UPDATE orders
		SET status = 'EXPIRED', updated_at = NOW()
		WHERE reservation_id = $1
		  AND status = 'PENDING'
	`, reservationID); err != nil {
		return false, fmt.Errorf("expire pending order: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return false, fmt.Errorf("commit expiration: %w", err)
	}

	// 7. Sinkronisasi cache Redis (best-effort) setelah DB commit sukses
	stockKey := fmt.Sprintf("stock:tier:%s", tierID)
	_ = s.rdb.IncrBy(ctx, stockKey, int64(quantity)).Err()
	for _, seatCode := range releasedSeatCodes {
		lockKey := fmt.Sprintf("lock:seat:%s:%s", eventID, seatCode)
		_ = s.rdb.Del(ctx, lockKey).Err()
	}

	return true, nil
}
```

**Penjelasan Cara Kerja `ExpireReservation`:**
1. **`SELECT ... FOR UPDATE`** pada baris `reservations` menyerialisasi Expiration Worker terhadap Payment Webhook Handler maupun Sweeper yang mungkin mengeksekusi ID yang sama pada milidetik bersamaan.
2. **Double Guard (`status != "ACTIVE"` & `WHERE status = 'ACTIVE'`)** memastikan fungsi 100% **idempotent**. Jika pesan RabbitMQ dikirim ulang (*at-least-once delivery*) atau Sweeper sudah lebih dulu mengeksekusi baris ini, fungsi berhenti bersih tanpa pernah mengembalikan stok dua kali (*double-restock bug*!).
3. **Pengecekan `expires_at`** mencegah kedaluwarsa prematur apabila pesan masuk lebih cepat karena salah konfigurasi TTL.
4. **Update `seats` dengan `AND status = 'RESERVED'`** memberikan pagar tambahan bahwa kursi berstatus `PAID` tidak akan pernah disentuh.

---

### 5. `CompleteReservationOnPayment` (Menangani Race Condition `FOR UPDATE` + Late-Payment Auto-Refund)

```go
type PaymentConfirmation struct {
	ReservationID string
	OrderID       string
	UserID        string
	ProviderRef   string
	AmountCents   int64
}

// CompleteReservationOnPayment memproses Payment Success sambil menangani race condition
// melawan Expiration Worker menggunakan SELECT ... FOR UPDATE pada baris reservations.
func (s *Service) CompleteReservationOnPayment(ctx context.Context, in PaymentConfirmation) error {
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin payment completion tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return fmt.Errorf("set lock_timeout: %w", err)
	}

	// 1. Titik serialisasi tunggal: kunci baris reservations terlebih dahulu!
	var resStatus string
	err = tx.QueryRowContext(ctx, `
		SELECT status
		FROM reservations
		WHERE id = $1
		FOR UPDATE
	`, in.ReservationID).Scan(&resStatus)
	if err != nil {
		return fmt.Errorf("lock reservation for payment: %w", err)
	}

	// 2. Idempotency check: webhook duplikat untuk reservasi yang sudah COMPLETED
	if resStatus == "COMPLETED" {
		return nil
	}

	// 3. KASUS RACE CONDITION (Late Payment):
	//    Expiration Worker menang lock lebih dulu sehingga status sudah EXPIRED / CANCELLED.
	//    Tiket mungkin sudah dibeli orang lain -> DILARANG mengaktifkan tiket!
	//    Rekam pembayaran + masukkan event auto-refund ke outbox_events secara atomik.
	if resStatus == "EXPIRED" || resStatus == "CANCELLED" {
		if _, err := tx.ExecContext(ctx, `
			INSERT INTO payments (order_id, provider_ref, amount_cents, status)
			VALUES ($1, $2, $3, 'PAID')
			ON CONFLICT (provider_ref) DO NOTHING
		`, in.OrderID, in.ProviderRef, in.AmountCents); err != nil {
			return fmt.Errorf("record late payment: %w", err)
		}

		if _, err := tx.ExecContext(ctx, `
			UPDATE orders
			SET status = 'REFUND_REQUIRED', updated_at = NOW()
			WHERE id = $1
		`, in.OrderID); err != nil {
			return fmt.Errorf("flag order refund_required: %w", err)
		}

		refundPayload, _ := json.Marshal(map[string]any{
			"reservation_id": in.ReservationID,
			"order_id":       in.OrderID,
			"user_id":        in.UserID,
			"provider_ref":   in.ProviderRef,
			"amount_cents":   in.AmountCents,
			"reason":         "LATE_PAYMENT_AFTER_RESERVATION_EXPIRED",
		})
		if _, err := tx.ExecContext(ctx, `
			INSERT INTO outbox_events (aggregate_type, aggregate_id, event_type, payload)
			VALUES ('payment', $1, 'payment.late_refund_required', $2)
		`, in.OrderID, refundPayload); err != nil {
			return fmt.Errorf("enqueue auto-refund outbox: %w", err)
		}

		if err := tx.Commit(); err != nil {
			return fmt.Errorf("commit late payment refund flag: %w", err)
		}
		return ErrReservationExpiredLatePayment
	}

	// 4. KASUS NORMAL (Payment menang lock saat status masih ACTIVE):
	//    Transisikan reservations -> COMPLETED, seats -> PAID, orders -> PAID, payments -> PAID
	if _, err := tx.ExecContext(ctx, `
		UPDATE reservations
		SET status = 'COMPLETED'
		WHERE id = $1 AND status = 'ACTIVE'
	`, in.ReservationID); err != nil {
		return fmt.Errorf("complete reservation: %w", err)
	}

	if _, err := tx.ExecContext(ctx, `
		UPDATE seats
		SET status = 'PAID',
		    reserved_until = NULL,
		    version = version + 1
		WHERE reservation_id = $1
		  AND status = 'RESERVED'
	`, in.ReservationID); err != nil {
		return fmt.Errorf("mark seats paid: %w", err)
	}

	if _, err := tx.ExecContext(ctx, `
		UPDATE orders
		SET status = 'PAID', updated_at = NOW()
		WHERE id = $1
	`, in.OrderID); err != nil {
		return fmt.Errorf("mark order paid: %w", err)
	}

	if _, err := tx.ExecContext(ctx, `
		INSERT INTO payments (order_id, provider_ref, amount_cents, status)
		VALUES ($1, $2, $3, 'PAID')
		ON CONFLICT (provider_ref) DO UPDATE
		SET status = 'PAID', updated_at = NOW()
	`, in.OrderID, in.ProviderRef, in.AmountCents); err != nil {
		return fmt.Errorf("upsert payment paid: %w", err)
	}

	return tx.Commit()
}
```

**Penjelasan Cara Kerja `CompleteReservationOnPayment`:**
1. **Satu Baris Lock yang Sama (`reservations`)**: Baik `CompleteReservationOnPayment` maupun `ExpireReservation` selalu mengunci baris `reservations` pertama kali dengan `SELECT ... FOR UPDATE`. Tidak mungkin terjadi *interleaving* atau *deadlock* antara keduanya karena titik masuk lock-nya identik.
2. **Penanganan Late Payment Secara Deterministik**: Jika Expiration Worker menang lock lebih dulu (`resStatus == "EXPIRED"`), fungsi **tidak pernah** memaksa menghidupkan kembali reservasi (yang berisiko memicu double-booking). Sebaliknya, uang masuk tetap tercatat di `payments`, status order berubah menjadi `REFUND_REQUIRED`, dan event `payment.late_refund_required` ditulis ke `outbox_events` di transaksi yang sama agar Refund Worker mengembalikan dana pengguna secara otomatis.
3. **Jika Payment Menang Lock**: Transisi `reservations -> COMPLETED` dan `seats -> PAID` terjadi atomik. Begitu lock dilepas, Expiration Worker yang menunggu di belakangnya akan langsung membaca `COMPLETED` dan melakukan *no-op*.

---

### 6. Background Sweeper Worker (`FOR UPDATE SKIP LOCKED`) sebagai Safety Net

```go
package reservation

import (
	"context"
	"fmt"
	"log/slog"
	"time"
)

type Sweeper struct {
	svc       *Service
	interval  time.Duration
	batchSize int
	logger    *slog.Logger
}

func NewSweeper(svc *Service, interval time.Duration, batchSize int, logger *slog.Logger) *Sweeper {
	return &Sweeper{
		svc:       svc,
		interval:  interval,  // contoh: 15 * time.Second
		batchSize: batchSize, // contoh: 100
		logger:    logger,
	}
}

// Run menjalankan loop periodik yang menyapu reservasi ACTIVE yang sudah melewati expires_at
func (w *Sweeper) Run(ctx context.Context) {
	ticker := time.NewTicker(w.interval)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			count, err := w.sweepBatch(ctx)
			if err != nil {
				w.logger.Error("sweeper batch failed", "err", err)
				continue
			}
			if count > 0 {
				w.logger.Info("sweeper expired reservations", "count", count)
			}
		}
	}
}

// sweepBatch mengambil dan mengeksekusi batch reservasi expired secara aman lintas banyak pod worker
func (w *Sweeper) sweepBatch(ctx context.Context) (int, error) {
	tx, err := w.svc.db.BeginTx(ctx, nil)
	if err != nil {
		return 0, fmt.Errorf("begin sweep tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Ambil hingga batchSize baris ACTIVE yang sudah lewat expires_at;
	//    SKIP LOCKED memastikan pod sweeper lain tidak saling tunggu atau ambil baris sama
	rows, err := tx.QueryContext(ctx, `
		SELECT id, event_id, tier_id, quantity
		FROM reservations
		WHERE status = 'ACTIVE'
		  AND expires_at <= NOW()
		ORDER BY expires_at ASC
		LIMIT $1
		FOR UPDATE SKIP LOCKED
	`, w.batchSize)
	if err != nil {
		return 0, fmt.Errorf("select expired batch: %w", err)
	}

	type expiredItem struct {
		ID       string
		EventID  string
		TierID   string
		Quantity int
	}
	var items []expiredItem
	for rows.Next() {
		var it expiredItem
		if err := rows.Scan(&it.ID, &it.EventID, &it.TierID, &it.Quantity); err != nil {
			rows.Close()
			return 0, err
		}
		items = append(items, it)
	}
	rows.Close()

	if len(items) == 0 {
		return 0, nil
	}

	// 2. Transisikan setiap baris terpilih menjadi EXPIRED dan kembalikan stok & kursi
	tierRestores := make(map[string]int)
	var seatLockKeys []string

	for _, it := range items {
		if _, err := tx.ExecContext(ctx, `
			UPDATE reservations SET status = 'EXPIRED' WHERE id = $1 AND status = 'ACTIVE'
		`, it.ID); err != nil {
			return 0, fmt.Errorf("mark expired %s: %w", it.ID, err)
		}

		if _, err := tx.ExecContext(ctx, `
			UPDATE orders SET status = 'EXPIRED', updated_at = NOW()
			WHERE reservation_id = $1 AND status = 'PENDING'
		`, it.ID); err != nil {
			return 0, fmt.Errorf("expire order for %s: %w", it.ID, err)
		}

		seatRows, err := tx.QueryContext(ctx, `
			UPDATE seats
			SET status = 'AVAILABLE',
			    reserved_by = NULL,
			    reservation_id = NULL,
			    reserved_until = NULL,
			    version = version + 1
			WHERE reservation_id = $1 AND status = 'RESERVED'
			RETURNING seat_code
		`, it.ID)
		if err != nil {
			return 0, fmt.Errorf("release seats for %s: %w", it.ID, err)
		}
		for seatRows.Next() {
			var seatCode string
			if err := seatRows.Scan(&seatCode); err == nil {
				seatLockKeys = append(seatLockKeys, fmt.Sprintf("lock:seat:%s:%s", it.EventID, seatCode))
			}
		}
		seatRows.Close()

		tierRestores[it.TierID] += it.Quantity
	}

	// 3. Agregasi pengembalian stok per tier_id agar lock contention pada ticket_tiers minimal
	for tierID, totalQty := range tierRestores {
		if _, err := tx.ExecContext(ctx, `
			UPDATE ticket_tiers
			SET available_stock = available_stock + $1,
			    version = version + 1,
			    updated_at = NOW()
			WHERE id = $2
		`, totalQty, tierID); err != nil {
			return 0, fmt.Errorf("restore stock tier %s: %w", tierID, err)
		}
	}

	if err := tx.Commit(); err != nil {
		return 0, fmt.Errorf("commit sweep batch: %w", err)
	}

	// 4. Sinkronisasi Redis (best-effort) setelah commit
	for tierID, totalQty := range tierRestores {
		_ = w.svc.rdb.IncrBy(ctx, fmt.Sprintf("stock:tier:%s", tierID), int64(totalQty)).Err()
	}
	if len(seatLockKeys) > 0 {
		_ = w.svc.rdb.Del(ctx, seatLockKeys...).Err()
	}

	return len(items), nil
}
```

**Penjelasan Cara Kerja `Sweeper`:**
1. **`FOR UPDATE SKIP LOCKED`** adalah kunci skalabilitas horizontal sweeper: jika 3 pod sweeper berjalan bersamaan atau satu baris sedang dikunci oleh `CompleteReservationOnPayment`, sweeper **langsung melewati** baris yang terkunci tanpa memblokir pembayaran maupun memproses baris ganda.
2. **Batching & Agregasi per `tier_id`**: Alih-alih mengeksekusi 100 query `UPDATE ticket_tiers` terpisah pada baris hot tier yang sama, sweeper menjumlahkan `tierRestores[tierID] += it.Quantity` lalu menjalankan **1 kali `UPDATE`** per tier—memangkas drastis *lock contention* di PostgreSQL saat ratusan reservasi kedaluwarsa serentak di menit ke-10 flash sale!
3. **Partial Index Hit**: Klausa `WHERE status = 'ACTIVE' AND expires_at <= NOW() ORDER BY expires_at ASC` langsung memanfaatkan `idx_reservations_active_expires_at` tanpa *full table scan*.

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Matriks Perbandingan 3 Mekanisme Expiration

| Aspek | Redis TTL + Keyspace Notification | RabbitMQ Delayed Queue (`x-message-ttl` + DLX) | PostgreSQL Background Sweeper (`FOR UPDATE SKIP LOCKED`) |
| :--- | :--- | :--- | :--- |
| **Durabilitas Event** | **Tidak persisten** (Pub/Sub *fire-and-forget*; hilang jika subscriber down) | **Persisten di disk** + manual ACK + DLQ | **100% Durable** (membaca langsung dari *source of truth* PostgreSQL) |
| **Ketepatan Waktu** | Rendah–Sedang (*lazy expiration* bisa meleset saat beban tinggi) | **Sangat Presisi** (dikirim tepat saat TTL 600s habis) | Bergantung interval polling (misalnya keterlambatan 0–15 detik) |
| **Beban ke PostgreSQL** | Rendah (hanya menyentuh DB saat event masuk) | **Rendah & Merata** (event-driven per reservasi) | Sedang jika polling terlalu sering atau tanpa partial index; sangat efisien dengan `batch + partial index` |
| **Skalabilitas Multi-Worker** | Sulit (Pub/Sub mengirim ke semua subscriber, bukan *competing consumers*) | **Native** (*competing consumers* di `reservations.expired.q`) | **Native** dengan `FOR UPDATE SKIP LOCKED` |
| **Risiko Tiket Bocor (Stok Hilang)** | **Tinggi** (restart worker / Redis eviction / failover menghilangkan event) | **Rendah** (hanya berisiko jika crash tepat antara DB commit dan RMQ publish) | **Nol** (selalu menyapu setiap baris `ACTIVE` yang melewati `expires_at`) |
| **Rekomendasi Produksi** | **Jangan pernah jadi mekanisme tunggal!** Cocok hanya untuk TTL lock UI/cache | **Jalur Utama (Primary Path)** | **Safety Net Wajib** (atau jalur tunggal untuk sistem skala menengah) |

### Kelebihan Arsitektur Hybrid (RabbitMQ Delayed Queue + PostgreSQL Sweeper)
- **Presisi Tinggi + Zero Ticket Leak**: 99,9% reservasi kedaluwarsa dilepas tepat pada detik ke-600 oleh RabbitMQ Expiration Worker, sementara 0,1% kasus gagal publish/crash disapu bersih oleh PostgreSQL Sweeper maksimal 15 detik kemudian.
- **Anti Double-Booking & Anti Uang Hilang**: Serialisasi `SELECT ... FOR UPDATE` pada baris `reservations` menghilangkan celah antara webhook pembayaran dan expiration worker.
- **Stok Kembali Cepat ke Pembeli Antre**: Saat 1.500 keranjang flash sale kedaluwarsa serentak di menit ke-10, stok langsung kembali tersedia di PostgreSQL & Redis dalam hitungan detik (*second wave drop*).

### Kekurangan & Biaya Operasional
- **Kompleksitas Alur Late-Payment Refund**: Bisnis wajib menyediakan *Refund Worker* terotomasi, integrasi API refund Payment Gateway, serta notifikasi pengguna yang transparan apabila pembayaran tiba setelah reservasi terlanjur `EXPIRED`.
- **Risiko Cache Drift di Redis**: Jika PostgreSQL berhasil commit pengembalian stok tetapi `INCRBY` Redis gagal sementara, angka `stock:tier:{tier_id}` di Redis bisa lebih kecil daripada stok asli di DB (aman dari overselling, tetapi menyebabkan *false sold-out* sementara sampai rekonsiliasi cache berjalan).

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Sistem dengan Inventori Terbatas & Checkout Multi-Langkah**: Penjualan tiket konser, bioskop, penerbangan, hotel, atau *flash sale* e-commerce di mana pengguna membutuhkan waktu 5–15 menit untuk menyelesaikan pembayaran eksternal (Virtual Account, QRIS, kartu kredit 3DS).
- **Wajib Pakai Hybrid (RabbitMQ Delayed + Sweeper)** pada sistem ticketing *high-throughput* (puluhan ribu user) di mana tiket harus segera kembali ke pasar di menit ke-10 tanpa membebani DB dengan polling 1 detik sekali.
- **Wajib Pakai `SELECT ... FOR UPDATE` + Auto-Refund Policy** setiap kali integrasi pembayaran bersifat asinkron (webhook Payment Gateway) sehingga waktu konfirmasi pembayaran tidak sepenuhnya berada di bawah kendali server Anda.

### Kapan Jangan Pakai
- **Jangan Pakai Redis Keyspace Notifications sebagai Satu-Satunya Sumber Expiration**: Setiap kali worker Go melakukan *rolling deployment* atau Redis mengalami *failover*, event kedaluwarsa lenyap tanpa jejak dan tiket terkunci permanen.
- **Jangan Pakai Temporary Reservation 10 Menit untuk Produk Stok Tak Terbatas** (misalnya langganan SaaS, kursus online, atau barang digital tanpa kuota): tidak ada kelangkaan fisik yang perlu diamankan, sehingga mekanisme reservasi hanya menambah kompleksitas.
- **Jangan Pakai Durasi TTL Terlalu Panjang (misalnya 24 jam) pada Flash Sale**: Menahan kursi konser selama berjam-jam mengundang bot/calo mengunci 100% stok secara gratis tanpa membayar (*inventory hoarding attack*). Batasi di 5–15 menit (standar 10 menit) serta terapkan batas reservasi aktif per pengguna.

---

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Pantau metrik berikut di Prometheus & Grafana (dibahas lengkap di Bab 12):

- **`ticketing_reservations_created_total` & `ticketing_reservations_expired_total` (Counter)**: Memantau rasio konversi vs *abandonment rate*. Jika rasio `expired / created` tiba-tiba melonjak dari 25% ke 80%, biasanya ada gangguan pada Payment Gateway atau kendala UX di halaman checkout.
- **`ticketing_reservation_expiration_lag_seconds` (Histogram)**: Selisih waktu antara `NOW()` saat reservasi berhasil diubah ke `EXPIRED` dikurangi `expires_at`. Pada kondisi sehat, p99 berada di `< 2s` (via RabbitMQ). Jika melonjak ke `> 30s`, kemungkinan RabbitMQ consumer lambat atau sedang jatuh ke jalur Sweeper.
- **`ticketing_sweeper_recovered_reservations_total` (Counter)**: Jumlah reservasi yang disapu oleh PostgreSQL Sweeper (bukan oleh RabbitMQ Worker). Pada kondisi normal angka ini harus mendekati **0**. Kenaikan mendadak adalah sinyal dini bahwa publish ke RabbitMQ atau Expiration Worker sedang bermasalah!
- **`ticketing_late_payment_refunds_total` (Counter)**: Menghitung berapa kali `CompleteReservationOnPayment` menemukan status `EXPIRED` dan memicu *auto-refund*. Lonjakan metrik ini menandakan webhook Payment Gateway sedang sangat terlambat atau *grace period* terlalu sempit.
- **`ticketing_active_reservations_overdue_gauge` (Gauge)**: Query periodik `COUNT(*) FROM reservations WHERE status = 'ACTIVE' AND expires_at < NOW() - INTERVAL '1 minute'`. Harus selalu **0**; angka `> 0` menandakan baik RabbitMQ maupun Sweeper sedang macet (alert kritis P1!).

---

## 9. Studi Kasus Industri Nyata

### A. Insiden "Second-Wave Lock Contention" di Menit ke-10 Flash Sale
- **Skenario Kegagalan**: Pada penjualan 5.000 tiket konser, sebanyak 1.400 reservasi tercipta pada detik 10:00:00–10:00:15 dan tidak dibayar oleh pengguna. Tepat pukul 10:10:00, RabbitMQ melepas 1.400 pesan `reservation.expired` secara serentak ke 20 Expiration Worker. Setiap worker menjalankan transaksi individual yang langsung mengunci 1 baris hot `ticket_tiers` (`UPDATE ticket_tiers SET available_stock = available_stock + qty`), tepat bersamaan dengan ribuan pembeli baru yang mencoba merebut tiket gelombang kedua.
- **Akar Masalah**: 1.400 pembaruan individual pada baris `ticket_tiers` yang sama menciptakan antrean *row lock* masif dan menaikkan p99 latency endpoint booking dari 30ms menjadi 2.800ms selama 40 detik.
- **Perbaikan**: Membatasi `prefetch_count` RabbitMQ Expiration Worker, memberi *jitter* kecil (0–5 detik) pada pelepasan non-kritis, serta mengagregasi pengembalian stok per `tier_id` pada jalur Sweeper batch (1 kali `UPDATE ticket_tiers` per 100 reservasi kedaluwarsa). Latency gelombang kedua turun stabil di bawah 45ms.

### B. Double-Booking pada Batas Detik ke-600 Akibat Tidak Mengunci Baris `reservations`
- **Skenario Kegagalan**: Handler webhook pembayaran lama langsung mengeksekusi `UPDATE orders SET status = 'PAID'` dan `UPDATE seats SET status = 'PAID' WHERE reservation_id = $1` tanpa memeriksa dan mengunci baris `reservations` terlebih dahulu. Seorang pembeli menyelesaikan pembayaran QRIS pada detik `09:59.950`, sementara cron expiration melepaskan kursi `VIP-A1` pada detik `10:00.000`.
- **Akar Masalah**: Kursi `VIP-A1` sempat direservasi ulang oleh Pengguna B pada detik `10:00.400`, lalu webhook pembayaran Pengguna A masuk di detik `10:00.600` dan menimpa status kursi menjadi `PAID` atas nama Pengguna A. Dua pengguna memegang e-ticket untuk kursi fisik `VIP-A1` yang sama.
- **Perbaikan**: Menjadikan `SELECT status FROM reservations WHERE id = $1 FOR UPDATE` sebagai pintu masuk wajib bagi `ExpireReservation` dan `CompleteReservationOnPayment`, memasang *grace buffer* 30 detik sebelum expiration melepas kursi, serta menambahkan alur `REFUND_REQUIRED` + `outbox_events` untuk pembayaran terlambat. Insiden double-booking turun menjadi **0**.

### C. Kebocoran 430 Tiket Permanen Akibat Mengandalkan Redis Keyspace Notifications
- **Skenario Kegagalan**: Versi awal sistem mengandalkan Redis `SETEX reserve:{id} 600 1` dan listener `__keyevent@0__:expired` di satu pod worker Go untuk memicu pengembalian stok di PostgreSQL. Saat terjadi *rolling deploy* 8 detik di puncak penjualan, koneksi Pub/Sub terputus sementara.
- **Akar Masalah**: Karena Pub/Sub Redis tidak menyimpan pesan untuk subscriber yang sedang offline, 430 event kedaluwarsa hilang selamanya. Sebanyak 430 kursi konser terkunci berstatus `RESERVED` hingga hari H acara tanpa pernah kembali dijual.
- **Perbaikan**: Memigrasikan mekanisme expiration ke **RabbitMQ Delayed Queue (`reservations.delay.10m` -> `ticketing.reservations`)** dan menambahkan **PostgreSQL Sweeper (`FOR UPDATE SKIP LOCKED`)** yang berjalan setiap 15 detik. Sejak saat itu, 100% tiket tak terbayar selalu kembali tersedia secara otomatis.

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Mengandalkan Redis Keyspace Notifications Sendirian**:
   Pub/Sub Redis tidak menjamin pengiriman (*at-most-once*) dan langsung kehilangan event saat network blip atau deploy pod.  
   *Mitigasi*: Gunakan RabbitMQ Delayed Queue + PostgreSQL Sweeper sebagai mekanisme otoritatif; jadikan Redis hanya untuk cache dan fast-path pre-filtering.
2. **Mencampur Banyak Nilai TTL Berbeda dalam Satu RabbitMQ Delay Queue**:
   RabbitMQ hanya memeriksa TTL pesan di **ujung depan (head)** antrean. Jika pesan dengan TTL 30 menit berada di depan pesan ber-TTL 5 menit dalam queue yang sama, pesan 5 menit akan ikut tersandera 30 menit (*head-of-line blocking*).  
   *Mitigasi*: Tetapkan `x-message-ttl` di level queue dengan durasi tetap seragam (khusus `reservations.delay.10m` = `600000` ms). Jika butuh durasi berbeda (misalnya 5m dan 15m), buat queue tunda terpisah per durasi.
3. **Double-Restock Bug Saat Expiration Worker Tidak Idempotent**:
   Pesan RabbitMQ bisa terkirim ulang (*at-least-once*), atau Sweeper dan RabbitMQ Worker bisa menargetkan reservasi yang sama. Tanpa guard `WHERE status = 'ACTIVE'`, stok `available_stock` dapat ditambah dua kali sehingga `available_stock > total_stock` (menciptakan tiket fiktif!).  
   *Mitigasi*: Wajib kunci baris dengan `FOR UPDATE`, cek `status == 'ACTIVE'`, periksa `RowsAffected() == 1`, dan tambahkan constraint `CHECK (available_stock <= total_stock)` di tabel `ticket_tiers`.
4. **Menggunakan Jam Aplikasi Go (`time.Now()`) di Pod Berbeda sebagai Sumber `expires_at`**:
   Perbedaan jam (*clock skew*) beberapa detik antar pod Go menyebabkan reservasi kedaluwarsa lebih cepat atau lebih lambat dari semestinya.  
   *Mitigasi*: Selalu hitung `expires_at = NOW() + INTERVAL '10 minutes'` dan bandingkan `expires_at <= NOW()` langsung menggunakan jam PostgreSQL.
5. **Sweeper Tanpa Partial Index & Tanpa `FOR UPDATE SKIP LOCKED`**:
   Menjalankan `SELECT * FROM reservations WHERE status = 'ACTIVE' AND expires_at <= NOW()` tanpa partial index akan memicu *Sequential Scan* jutaan baris historis dan menaikkan CPU DB ke 100%. Tanpa `SKIP LOCKED`, beberapa pod sweeper akan saling mengunci dan menggantung transaksi pembayaran yang sedang berlangsung.  
   *Mitigasi*: Wajib buat `CREATE INDEX ... ON reservations (expires_at) WHERE status = 'ACTIVE'` dan selalu gunakan `LIMIT N FOR UPDATE SKIP LOCKED`.
6. **Cache Drift Redis Setelah Pengembalian Stok**:
   Jika `INCRBY stock:tier:{tier_id}` gagal karena Redis timeout sementara, Redis akan menampilkan stok lebih rendah dari PostgreSQL (atau sebaliknya jika double-increment).  
   *Mitigasi*: Jalankan *periodic stock cache reconciler* (misalnya tiap 30–60 detik menyelaraskan nilai `stock:tier:{tier_id}` dari `ticket_tiers.available_stock` di PostgreSQL saat trafik reda, atau gunakan pendekatan konservatif di Redis dan selalu verifikasi final di PostgreSQL).

---

## 11. Rangkuman Singkat

1. **State Machine Ketat Mencegah Ghost Sold-Out**: Reservasi sementara berdurasi **10 menit** (`AVAILABLE -> RESERVED -> PAID`, atau kembali ke `AVAILABLE` saat expired/gagal) memastikan pembeli memiliki waktu bayar yang adil sekaligus mengembalikan 20–40% keranjang terbengkalai ke pasar secara otomatis.
2. **Proteksi Berlapis Anti Double-Reservation**: Gabungkan Redis fast-path pre-check, Atomic Conditional Update (`WHERE available_stock >= $1` dan `WHERE status = 'AVAILABLE'`), serta hard constraints PostgreSQL (`CHECK`, `UNIQUE`) agar satu tiket tidak pernah bisa direservasi dua kali.
3. **Hybrid Expiration Mengalahkan Mekanisme Tunggal**: Jangan pernah mengandalkan Redis TTL Keyspace Notification sendirian karena sifatnya *best-effort*. Padukan **RabbitMQ Delayed Queue (`x-message-ttl: 600000` + DLX `ticketing.reservations`)** sebagai jalur utama presisi tinggi dengan **PostgreSQL Background Sweeper (`FOR UPDATE SKIP LOCKED` + partial index)** sebagai jaring pengaman anti tiket bocor.
4. **Serialisasi Race Condition Payment vs Expiration**: Kedua proses wajib mengunci baris `reservations` yang sama menggunakan `SELECT ... FOR UPDATE`. Jika Payment menang lock, Expiration menjadi *idempotent no-op*; jika Expiration menang lock lebih dulu, Payment dilarang mengaktifkan tiket dan wajib memicu alur **auto-refund** secara atomik melalui `outbox_events`.
5. **Interview Takeaway**: *"Untuk merancang ticket reservation 10 menit yang bebas overselling dan bebas tiket bocor, saya tidak akan mengandalkan Redis keyspace notification karena bersifat fire-and-forget. Saya menggunakan arsitektur hybrid: RabbitMQ Delayed Queue (`x-message-ttl: 600000` + DLX) untuk pelepasan tepat waktu dan PostgreSQL Sweeper dengan partial index serta `FOR UPDATE SKIP LOCKED` sebagai safety net. Untuk race condition di detik 09:59.950 antara payment success dan expiration, keduanya diserialisasi dengan `SELECT ... FOR UPDATE` pada baris `reservations`: jika payment menang, expiration menjadi no-op; jika expiration sudah lebih dulu mengembalikan stok, sistem mencatat late payment dan memicu auto-refund lewat transactional outbox agar tidak pernah terjadi double-booking maupun dana hilang."*

---

**Navigasi Bab:**
- Bab Sebelumnya: [06. Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.md)
- Bab Selanjutnya: [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
