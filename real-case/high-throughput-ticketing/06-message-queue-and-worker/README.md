# 06. Message Queue & Asynchronous Processing

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada gelombang *flash sale* **100.000 pengguna memperebutkan 5.000 tiket konser**, sekitar **1.500 pengguna aktif** yang telah lolos dari *Virtual Waiting Room* menekan tombol **"Bayar Sekarang"** dan menyelesaikan pembayaran hampir bersamaan dalam 120 detik pertama.

Jika backend Go Gin mengeksekusi seluruh rangkaian proses pasca-checkout secara **sinkron (blocking)** di dalam satu siklus HTTP request:
1. Validasi reservasi dan tulis baris `orders` + `payments` di PostgreSQL (~20 ms).
2. Panggil API Payment Gateway untuk menginisiasi atau memverifikasi transaksi (~450 ms).
3. Render file PDF e-ticket + QR Code bertanda tangan kriptografis (~600 ms, CPU-intensive).
4. Kirim email konfirmasi + lampiran e-ticket melalui SMTP/provider email eksternal (~800 ms).
5. Kirim push notification mobile dan sinkronisasi data analitik event (~300 ms).

Total latensi per request melonjak menjadi **> 2,1 detik** dalam kondisi normal—dan langsung memicu bencana produksi begitu salah satu layanan eksternal melambat:
- **Worker/Goroutine HTTP dan Koneksi DB Tersandera**: Jika penyedia email mengalami latensi 8 detik atau Payment Gateway merespons lambat, ribuan HTTP request menggantung di pod Go Gin, menguras memori dan slot koneksi PgBouncer.
- **Kegagalan Berantai (*Cascading Failure*)**: Error `503` dari server SMTP ikut menggagalkan endpoint checkout, sehingga pembeli mendapat pesan gagal padahal pembayaran sudah berhasil atau reservasi sudah dibuat.
- **Tidak Ada Mekanisme Pemulihan Otomatis**: Jika PDF e-ticket gagal dibuat akibat pod Go di-restart oleh Kubernetes di tengah request, tiket tidak pernah terkirim dan tidak ada jejak tugas untuk dicoba ulang (*retry*).

**Solusi dengan Message Queue & Asynchronous Processing:**
Memisahkan jalur kritis sinkron (*critical synchronous path*) dari pekerjaan latar belakang (*background side effects*) menggunakan **RabbitMQ** dan **Go Worker Pool**. Endpoint HTTP hanya menyelesaikan validasi, persistensi inti di PostgreSQL, dan menerbitkan event `order.created` atau `order.paid` ke exchange `ticketing.orders` dalam **< 40 ms**, sementara pemrosesan order lanjutan, pembuatan e-ticket, notifikasi email, dan pembaruan status pembayaran ditangani secara asinkron dengan jaminan *publisher confirms*, *manual acknowledgment*, *tiered retry*, *Dead Letter Queue (`orders.dlq`)*, dan *idempotent consumer*.

---

## 2. Apa Itu dan Buat Apa?

### 2.1. Apa Itu Message Broker & Asynchronous Processing?

**Message Broker** (seperti [RabbitMQ](../../../tools-and-technologies/rabbitmq/README.md) dan [Apache Kafka](../../../tools-and-technologies/kafka/README.md)) adalah middleware perantara yang menerima, menyimpan sementara (*buffer*), merutekan, dan mengirimkan pesan (*messages/events*) dari layanan pengirim (**Producer**) ke layanan pemroses (**Consumer/Worker**) secara terpisah (*decoupled*). Pembahasan fondasi konsep ini juga tersedia di [Message Queues](../../../async-and-distributed-systems/message-queues/README.md).

Pada arsitektur sistem tiket konser, **Asynchronous Processing** membagi alur kerja menjadi dua jalur tegas:
- **Jalur Sinkron (Fast Path — Harus Selesai Sebelum HTTP Response)**: Cek *admission token*, cek ketersediaan stok/reservasi, tulis baris inti ke PostgreSQL (`reservations`, `orders`, `payments`), lalu publikasikan event ke RabbitMQ dan segera kembalikan HTTP `202 Accepted` atau `201 Created`.
- **Jalur Asinkron (Background Workers — Diproses di Luar HTTP Request)**:
  - `order.created`: Inisiasi sesi pembayaran / *invoice*, pencatatan audit log, penjadwalan batas waktu reservasi 10 menit.
  - `order.paid`: Konfirmasi status `orders` dan `reservations` menjadi `COMPLETED`, generasi QR e-ticket PDF, pengiriman email/WhatsApp/push notification, serta pembaruan dasbor penjualan.

### 2.2. Perbandingan Message Broker: RabbitMQ vs Apache Kafka vs Redis Streams

Memilih broker yang keliru sering menyebabkan biaya operasional membengkak atau fitur antrean penting hilang. Berikut perbandingan konkret tiga teknologi populer untuk sistem ticketing:

| Dimensi | RabbitMQ | Apache Kafka | Redis Streams |
| :--- | :--- | :--- | :--- |
| **Model Arsitektur** | *Smart broker, dumb consumer* (Exchange -> Binding -> Queue; pesan dihapus setelah di-`Ack`) | *Dumb broker, smart consumer* (Distributed append-only commit log per partisi; retensi berbasis waktu/ukuran) | In-memory append-only log di dalam Redis (`XADD`, `XREADGROUP`, `XACK`) |
| **Throughput & Latensi** | Puluhan ribu msg/detik per node; latensi sangat rendah (~1–5 ms) | Ratusan ribu hingga jutaan msg/detik per cluster; optimal untuk batching | Ratusan ribu msg/detik; latensi sub-milidetik karena berbasis RAM |
| **Routing & Fleksibilitas** | Sangat kaya (`direct`, `topic`, `fanout`, `headers`); mendukung *per-message ACK*, TTL, dan DLX bawaan | Sederhana (hanya berdasarkan *topic* dan *partition key*); tidak ada DLX/delayed queue bawaan | Sederhana (per stream key + consumer group); tidak ada routing exchange kompleks |
| **Retry & Dead Letter Queue** | Sangat natural via `x-dead-letter-exchange`, `x-message-ttl`, dan `orders.dlq` per pesan | Sulit untuk *per-message retry* tanpa memblokir offset partisi (harus membuat topic retry terpisah) | Perlu membangun *pending entry list (PEL)* sweeper dan stream DLQ sendiri di aplikasi |
| **Message Ordering** | FIFO pada 1 queue + 1 consumer; pecah saat paralel multi-consumer atau retry | Ketat (*strict ordering*) di dalam 1 partisi berdasarkan *partition key* (mis. `order_id`) | Terurut per stream key (ID berbasis timestamp), pecah lintas consumer paralel |
| **Event Replay / Audit** | Tidak dirancang untuk replay historis panjang (hanya replay dari DLQ) | Unggul: consumer dapat memutar ulang (*seek offset*) event hari/minggu sebelumnya | Terbatas oleh kapasitas RAM (`MAXLEN` trimming); berisiko OOM jika backlog besar |
| **Durabilitas & Memori** | Quorum Queues (Raft) + disk persistence sangat andal untuk transaksi | Replikasi partisi ke disk (*ISR*) sangat kuat untuk volume masif | Bergantung pada AOF/RDB Redis; bukan pengganti broker transaksional disk-first |
| **Kecocokan di Sistem Ticketing** | **Utama untuk task queue & workflow**: `order.created`, `order.paid`, delayed expiration, webhook retry, DLQ | **Utama untuk event streaming & analitik**: audit log klik, *real-time analytics*, sinkronisasi data warehouse | **Cocok untuk ringan/sementara**: antrean ringan berumur pendek jika tidak ingin menambah infrastruktur baru |

Pada studi kasus ticketing ini, **RabbitMQ** dipilih sebagai broker utama untuk pemrosesan order dan pembayaran karena mendukung **acknowledgment per pesan**, **tiered retry via TTL + DLX**, **routing berbasis topic (`ticketing.orders`)**, dan **Dead Letter Queue (`ticketing.dlx` -> `orders.dlq`)** secara native tanpa overhead operasional sebesar cluster Kafka.

### 2.3. Konsep Inti yang Wajib Dikuasai

1. **Producer & Consumer Reliability**:
   - **Durable Exchange & Durable Queue**: Metadata exchange dan queue disimpan ke disk sehingga tidak hilang saat broker RabbitMQ restart.
   - **Persistent Messages (`DeliveryMode: amqp.Persistent`)**: Meminta RabbitMQ menulis payload pesan ke disk sebelum mengonfirmasi penerimaan.
   - **Publisher Confirms**: Mekanisme broker mengirim sinyal `ACK`/`NACK` balik ke Producer setelah pesan aman tersimpan (pada Quorum Queue, setelah direplikasi ke mayoritas node). Tanpa *publisher confirms*, panggilan `Publish` hanya berarti byte masuk ke buffer TCP lokal—pesan bisa raib diam-diam saat koneksi putus.
2. **Worker Pool di Golang + `Qos` Prefetch**:
   - Tanpa `ch.Qos(prefetchCount, 0, false)`, RabbitMQ akan mendorong (*push*) seluruh 5.000 pesan sekaligus ke satu pod worker Go secara *unbounded*, memicu lonjakan memori (OOM) dan distribusi beban tidak adil (*unfair dispatch*).
   - Mengatur `prefetchCount` selaras dengan ukuran **bounded worker pool** Go (misalnya `16` atau `32` goroutine per pod) memaksa RabbitMQ menahan pesan tersisa di broker hingga worker selesai memproses dan mengirim `Ack` (**backpressure alami**).
3. **Consumer Acknowledgment (Manual `Ack` vs `Nack`)**:
   - Selalu gunakan `autoAck = false`. Jika `autoAck = true`, RabbitMQ langsung menghapus pesan begitu terkirim ke socket TCP worker—sehingga jika pod Go mati 1 milidetik kemudian, order tiket hilang selamanya.
   - `d.Ack(false)`: Pesan sukses diproses (atau sudah dideteksi duplikat oleh idempotency check) dan aman dihapus dari queue.
   - `d.Nack(false, false)` (`requeue=false`): Pesan gagal dan **tidak dikembalikan** ke kepala queue asal, melainkan diarahkan ke *Dead Letter Exchange* atau *retry queue*.
   - `d.Nack(false, true)` (`requeue=true`): Mengembalikan pesan langsung ke queue asal. **Berbahaya untuk error permanen** karena memicu *infinite tight loop* ratusan kali per detik yang membakar CPU worker dan database.
4. **Retry Mechanism (Tiered Exponential Delay via TTL + DLX & Header `x-death`)**:
   - Error dibedakan menjadi **Transient Error** (PostgreSQL timeout sementara, deadlock, Payment Gateway HTTP 503) yang layak di-retry, dan **Permanent Error / Poison Pill** (JSON korup, format UUID salah, order sudah dibatalkan) yang harus langsung masuk `orders.dlq`.
   - RabbitMQ tidak mendukung *sleep* per pesan secara native di queue utama. Polanya adalah memublikasikan pesan gagal ke **retry queue bertingkat** dengan `x-message-ttl` (misalnya `10s`, `60s`, `300s`) dan `x-dead-letter-exchange: ticketing.orders`. Saat TTL habis, RabbitMQ otomatis mengembalikan pesan ke exchange utama sambil menambahkan metadata di header `x-death` (atau kita lacak juga via `x-retry-count`).
5. **Dead Letter Queue (`ticketing.dlx` + `orders.dlq`)**:
   - Tempat penampungan terakhir untuk pesan yang melampaui batas maksimal retry (misalnya `MaxRetries = 3`) atau gagal permanen (*poison pills*).
   - Pesan di `orders.dlq` memicu alert operasional agar engineer dapat menginspeksi payload, memperbaiki bug atau gangguan layanan hilir, lalu menjalankan **replay** kembali ke `ticketing.orders` secara aman.
6. **Message Ordering & Kapan Ordering Pecah**:
   - RabbitMQ menjamin urutan FIFO **hanya** jika ada 1 queue, 1 consumer tunggal (`prefetch = 1`), dan 0 retry/requeue.
   - Begitu Anda menjalankan **multi-consumer / worker pool paralel** atau **retry queue**, urutan pesan pasti bisa tertukar: misalkan event `order.created` mengalami timeout DB dan masuk `order.created.retry.10s.q`, sementara `order.paid` untuk order yang sama tiba 2 detik kemudian dan langsung diproses oleh worker lain.
   - Mitigasi produksi: Jangan bergantung pada urutan jaringan semata. Gunakan **state machine guard di PostgreSQL**, **monotonic timestamp/version**, atau *sharded routing* (RabbitMQ Consistent Hash Exchange / Kafka partition key `order_id`) bila urutan ketat per entitas mutlak diperlukan.
7. **Delivery Semantics: At-Most-Once, At-Least-Once, dan Exactly-Once**:
   - **At-Most-Once** (`autoAck=true`, tanpa publisher confirm): Pesan diproses 0 atau 1 kali. Cepat, tetapi pesan bisa hilang saat crash. Tidak boleh untuk transaksi tiket/pembayaran.
   - **At-Least-Once** (`Publisher Confirms` + `Persistent` + `Manual Ack` setelah DB commit): Pesan diproses **minimal 1 kali**, dan **bisa diterima lebih dari 1 kali** (misalnya worker sukses `COMMIT` ke PostgreSQL, lalu pod mati tepat sebelum frame `Ack` sampai ke RabbitMQ -> broker mengirim ulang pesan ke worker lain).
   - **Exactly-Once Delivery vs Effectively-Once Processing**: Dalam sistem terdistribusi lintas jaringan (Broker + Go Worker + PostgreSQL), *true exactly-once delivery* di tingkat protokol jaringan **tidak dapat dijamin** karena ketidakpastian *partial failure* setelah eksekusi sebelum acknowledgment diterima. Solusi standar industri adalah **Effectively-Once Processing = At-Least-Once Delivery + Idempotent Consumer**.
8. **Idempotent Consumer**:
   - Memastikan pemrosesan ulang pesan yang sama 2x, 5x, atau 10x menghasilkan kondisi akhir basis data yang identik tanpa duplikasi order, tanpa pemotongan stok ganda, dan tanpa pengiriman e-ticket ganda.
   - Diimplementasikan secara atomik di PostgreSQL dalam **satu transaksi** menggunakan kombinasi tabel deduplikasi `processed_events(event_id, consumer_name)` dengan `PRIMARY KEY (event_id, consumer_name)` (`INSERT ... ON CONFLICT DO NOTHING`), `UNIQUE` constraint domain (`orders.reservation_id`, `orders(user_id, idempotency_key)`, `payments.provider_ref`), serta *conditional state transition* (`UPDATE orders SET status = 'PAID' WHERE id = $1 AND status = 'PENDING'`).

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Pada puncak *flash sale* **100.000 user berebut 5.000 tiket**, memproses seluruh pekerjaan secara asinkron melalui RabbitMQ memberikan empat keuntungan arsitektural langsung:

1. **Peak Shaving & Traffic Smoothing (Pelindung PostgreSQL dan Layanan Eksternal)**:
   Meski 5.000 order terbentuk dalam 30–60 detik, RabbitMQ menampung lonjakan tersebut di antrean disk/memori sementara Go Worker Pool memprosesnya pada kecepatan konstan yang aman bagi PostgreSQL, generator PDF, dan API email (misalnya 200 pesan/detik).
2. **Isolasi Kegagalan (*Fault Isolation*)**:
   Jika penyedia email SMTP down selama 15 menit saat konser dibuka, transaksi checkout dan pembayaran di API Go Gin tetap berjalan 100% normal. Event `order.paid` cukup mengantre dengan aman di RabbitMQ dan terkirim otomatis begitu SMTP pulih.
3. **Latensi API Tetap Rendah & Konsisten (p99 < 50 ms)**:
   Pembeli segera mendapatkan kepastian status pesanan tanpa menunggu proses berat seperti pembuatan PDF QR Code atau panggilan webhook eksternal selesai.
4. **Resiliensi & Auditabilitas via Retry + DLQ**:
   Tidak ada transaksi pembayaran tiket yang hilang diam-diam (*silent drop*). Kegagalan sementara sembuh otomatis lewat *tiered retry*, sementara anomali permanen terkumpul rapi di `orders.dlq` untuk diinvestigasi dan di-*replay*.

---

## 4. Cara Kerjanya

### 4.1. Topologi Kanonik RabbitMQ Ticketing (Exchange, Retry, & DLQ)

```
+--------------------+     Publisher Confirm (ACK/NACK)     +----------------------------+
|  Go Gin API Pod    | -----------------------------------> |  Exchange: ticketing.orders|
| (Order/Payment API)|  routing_key: order.created          |  type: topic, durable      |
|                    |  routing_key: order.paid             +-------------+--------------+
+--------------------+                                                    |
                                           +------------------------------+------------------------------+
                                           | RK: order.created                                           | RK: order.paid
                                           v                                                             v
                              +--------------------------+                                  +--------------------------+
                              | Queue: orders.created.q  |                                  | Queue: orders.paid.q     |
                              | durable, quorum          |                                  | durable, quorum          |
                              | x-dead-letter-exchange:  |                                  | x-dead-letter-exchange:  |
                              |   ticketing.dlx          |                                  |   ticketing.dlx          |
                              +------------+-------------+                                  +------------+-------------+
                                           |                                                             |
                                           | Prefetch Qos(N)                                             | Prefetch Qos(N)
                                           v                                                             v
                              +----------------------------------------------------------------------------------------+
                              |                         Go Worker Pool (Bounded Goroutines)                            |
                              |  1. Begin PostgreSQL TX                                                                |
                              |  2. INSERT INTO processed_events ... ON CONFLICT DO NOTHING (Idempotency Gate)         |
                              |  3. Mutasi orders / payments / reservations dengan State Guard                         |
                              |  4. COMMIT TX -> d.Ack(false)                                                          |
                              +----------------------+------------------------------------+----------------------------+
                                                     |                                    |
                          Transient Error &          |                                    | Permanent Error OR
                          retry_count < MaxRetries   |                                    | retry_count >= MaxRetries
                                                     v                                    v
                              +----------------------------------------+     +--------------------------+
                              | Tiered Retry Queues (TTL + DLX Back)   |     | Exchange: ticketing.dlx  |
                              |                                        |     | type: direct, durable    |
                              | Attempt 1 -> *.retry.10s.q  (10s TTL)  |     +------------+-------------+
                              | Attempt 2 -> *.retry.60s.q  (60s TTL)  |                  | RK: orders.dlq
                              | Attempt 3 -> *.retry.300s.q (300s TTL) |                  v
                              |                                        |     +--------------------------+
                              | Saat TTL habis:                        |     | Queue: orders.dlq        |
                              | x-dead-letter-exchange:                |     | (Poison Pills & Replay)  |
                              |   ticketing.orders (kembali ke antrean)|     +--------------------------+
                              +----------------------------------------+
```

### 4.2. Alur At-Least-Once + Idempotent Consumer (Mengatasi Crash Sebelum `Ack`)

```
RabbitMQ (orders.paid.q)              Worker Pod A                      PostgreSQL                       Worker Pod B
         |                                 |                                |                                 |
         |-- Deliver Event evt-991 ------->|                                |                                 |
         |                                 |-- BEGIN TX ------------------->|                                 |
         |                                 |-- INSERT processed_events      |                                 |
         |                                 |   ('evt-991', 'order-worker')  |                                 |
         |                                 |   --> 1 row inserted (OK)      |                                 |
         |                                 |-- UPDATE orders SET status=PAID|                                 |
         |                                 |   WHERE id=$1 AND status=PEND  |                                 |
         |                                 |-- COMMIT --------------------->|                                 |
         |                                 |                                |                                 |
         |                    [CRASH! Pod A OOM-killed sebelum Ack]         |                                 |
         |                                 X                                |                                 |
         |                                                                  |                                 |
         |-- TCP putus -> Redeliver Event evt-991 (redelivered=true) ---------------------------------------->|
         |                                                                  |                                 |
         |                                                                  |<-- BEGIN TX --------------------|
         |                                                                  |<-- INSERT processed_events      |
         |                                                                  |    ('evt-991', 'order-worker')  |
         |                                                                  |    ON CONFLICT DO NOTHING       |
         |                                                                  |    --> 0 rows affected (DUP!)   |
         |                                                                  |<-- ROLLBACK (Skip side effects)-|
         |<------------------------------- d.Ack(false) ------------------------------------------------------|
         | (Hapus pesan dengan aman; 0 duplikasi pembayaran/e-ticket!)      |                                 |
```

### 4.3. Mengapa Message Ordering Bisa Pecah pada Worker Pool & Retry

```
Waktu  Event Masuk (Order #ORD-42)         Aksi Worker Pool / Broker
-----  ----------------------------        -----------------------------------------------------------
t=0ms  1. order.created (ORD-42)   ------> Worker-1 memproses -> DB timeout -> masuk *.retry.10s.q
t=80ms 2. order.paid    (ORD-42)   ------> Worker-2 memproses -> LEBIH DULU TIBA sebelum order.created!

Solusi di Consumer:
- Jika Worker-2 mendeteksi baris orders #ORD-42 belum siap / status belum sesuai prasyarat:
  -> Kembalikan Transient Error agar order.paid masuk order.paid.retry.10s.q dan dicoba ulang
     setelah order.created selesai diproses, ATAU buat order secara idempoten (UPSERT / state check).
```

---

## 5. Implementasi Realistis (Golang, RabbitMQ, & PostgreSQL)

Implementasi di bawah ini menggunakan pustaka resmi `github.com/rabbitmq/amqp091-go` dan skema PostgreSQL kanonik sistem ticketing (`reservations`, `orders`, `payments`) ditambah tabel deduplikasi `processed_events`.

### 5.1. Skema PostgreSQL Kanonik & Tabel Deduplikasi Consumer

```sql
-- Bagian skema kanonik sistem ticketing yang berinteraksi langsung dengan worker:
CREATE TABLE IF NOT EXISTS reservations (
    id         UUID PRIMARY KEY,
    event_id   UUID NOT NULL,
    tier_id    UUID NOT NULL,
    user_id    UUID NOT NULL,
    quantity   INT  NOT NULL CHECK (quantity > 0),
    status     TEXT NOT NULL CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS orders (
    id              UUID PRIMARY KEY,
    reservation_id  UUID NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID NOT NULL,
    total_cents     BIGINT NOT NULL CHECK (total_cents >= 0),
    status          TEXT NOT NULL CHECK (status IN ('PENDING', 'PAID', 'CANCELLED', 'EXPIRED')),
    idempotency_key TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, idempotency_key)
);

CREATE TABLE IF NOT EXISTS payments (
    id           UUID PRIMARY KEY,
    order_id     UUID NOT NULL REFERENCES orders(id),
    provider_ref TEXT NOT NULL UNIQUE,
    amount_cents BIGINT NOT NULL CHECK (amount_cents >= 0),
    status       TEXT NOT NULL CHECK (status IN ('INITIATED', 'PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Tabel idempotency consumer: kunci komposit (event_id, consumer_name) menjamin
-- satu event hanya diproses sekali per jenis consumer secara atomik di dalam TX.
CREATE TABLE IF NOT EXISTS processed_events (
    event_id      UUID NOT NULL,
    consumer_name TEXT NOT NULL,
    processed_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (event_id, consumer_name)
);
```

#### Cara Kerja Skema SQL:
1. **Lapisan Pertahanan Ganda (*Defense in Depth*)**: Selain tabel `processed_events` yang menyaring duplikasi *event_id* dari RabbitMQ, constraint `UNIQUE (reservation_id)`, `UNIQUE (user_id, idempotency_key)` pada `orders`, dan `UNIQUE (provider_ref)` pada `payments` memastikan duplikasi tetap tertolak bahkan jika Producer tanpa sengaja menerbitkan dua `event_id` berbeda untuk transaksi yang sama.
2. **Primary Key Komposit `(event_id, consumer_name)`**: Memungkinkan dua layanan berbeda (misalnya `order-payment-worker` dan `email-notification-worker`) sama-sama memproses `event_id` yang sama secara independen tanpa saling memblokir.

---

### 5.2. Deklarasi Topologi RabbitMQ (`ticketing.orders`, Retry Queues, `ticketing.dlx`, `orders.dlq`)

```go
package mq

import (
	"fmt"

	amqp "github.com/rabbitmq/amqp091-go"
)

const (
	OrdersExchange   = "ticketing.orders"
	RetryExchange    = "ticketing.orders.retry"
	DeadLetterExch   = "ticketing.dlx"

	RKOrderCreated   = "order.created"
	RKOrderPaid      = "order.paid"
	RKOrdersDLQ      = "orders.dlq"

	OrderCreatedQ    = "orders.created.q"
	OrderPaidQ       = "orders.paid.q"
	OrdersDLQ        = "orders.dlq"
)

// DeclareTopology memastikan seluruh exchange, quorum work queue, tiered retry queue
// per routing key, dan DLQ terdefinisi secara idempoten sebelum producer/consumer berjalan.
func DeclareTopology(ch *amqp.Channel) error {
	// 1. Exchange utama (topic), retry exchange (direct), dan Dead Letter Exchange (direct)
	exchanges := []struct {
		name string
		kind string
	}{
		{OrdersExchange, "topic"},
		{RetryExchange, "direct"},
		{DeadLetterExch, "direct"},
	}
	for _, ex := range exchanges {
		if err := ch.ExchangeDeclare(ex.name, ex.kind, true, false, false, false, nil); err != nil {
			return fmt.Errorf("declare exchange %s: %w", ex.name, err)
		}
	}

	// 2. Dead Letter Queue (orders.dlq) untuk menampung poison pills & pesan habis jatah retry
	if _, err := ch.QueueDeclare(OrdersDLQ, true, false, false, false, nil); err != nil {
		return fmt.Errorf("declare dlq %s: %w", OrdersDLQ, err)
	}
	if err := ch.QueueBind(OrdersDLQ, RKOrdersDLQ, DeadLetterExch, false, nil); err != nil {
		return fmt.Errorf("bind dlq %s: %w", OrdersDLQ, err)
	}

	// 3. Main Work Queues dengan fallback DLX ke ticketing.dlx -> orders.dlq
	workQueues := []struct {
		name       string
		routingKey string
	}{
		{OrderCreatedQ, RKOrderCreated},
		{OrderPaidQ, RKOrderPaid},
	}
	for _, q := range workQueues {
		args := amqp.Table{
			"x-dead-letter-exchange":    DeadLetterExch,
			"x-dead-letter-routing-key": RKOrdersDLQ,
			"x-queue-type":              "quorum", // Replikasi Raft di cluster produksi
		}
		if _, err := ch.QueueDeclare(q.name, true, false, false, false, args); err != nil {
			return fmt.Errorf("declare queue %s: %w", q.name, err)
		}
		if err := ch.QueueBind(q.name, q.routingKey, OrdersExchange, false, nil); err != nil {
			return fmt.Errorf("bind queue %s: %w", q.name, err)
		}

		// 4. Tiered Exponential Retry Queues (10s -> 60s -> 300s) per routing key
		if err := DeclareRetryQueuesForRK(ch, q.routingKey); err != nil {
			return err
		}
	}

	return nil
}

// DeclareRetryQueuesForRK membuat 3 tingkat retry queue (10s, 60s, 300s) khusus
// untuk satu routing key target ("order.created" atau "order.paid") sehingga saat TTL habis
// RabbitMQ otomatis mengembalikan pesan persis ke routing key aslinya di ticketing.orders.
func DeclareRetryQueuesForRK(ch *amqp.Channel, targetRK string) error {
	tiers := []struct {
		suffix string
		ttlMs  int32
	}{
		{"10s", 10_000},
		{"60s", 60_000},
		{"300s", 300_000},
	}

	for _, t := range tiers {
		qName := fmt.Sprintf("%s.retry.%s.q", targetRK, t.suffix)
		args := amqp.Table{
			"x-message-ttl":             t.ttlMs,
			"x-dead-letter-exchange":    OrdersExchange,
			"x-dead-letter-routing-key": targetRK,
		}
		if _, err := ch.QueueDeclare(qName, true, false, false, false, args); err != nil {
			return fmt.Errorf("declare retry queue %s: %w", qName, err)
		}
		if err := ch.QueueBind(qName, qName, RetryExchange, false, nil); err != nil {
			return fmt.Errorf("bind retry queue %s: %w", qName, err)
		}
	}
	return nil
}
```

#### Cara Kerja Topologi:
1. **`x-queue-type: "quorum"`**: Menggantikan *classic mirrored queues* lama dengan replikasi berbasis algoritma konsensus Raft agar pesan tidak hilang saat satu node RabbitMQ gagal.
2. **Pemisahan Retry Queue per Routing Key (`DeclareRetryQueuesForRK`)**: Menjamin event `order.created` yang gagal akan kembali persis ke `orders.created.q`, dan `order.paid` kembali persis ke `orders.paid.q` setelah melewati jeda eksponensial `10s -> 60s -> 300s`.
3. **DLX Fallback pada Work Queue**: Jika worker mengeksekusi `d.Nack(false, false)` karena payload korup atau batas retry tercapai, RabbitMQ langsung memindahkan pesan ke `ticketing.dlx` -> `orders.dlq` tanpa perlu kode routing manual tambahan.

---

### 5.3. Producer dengan Publisher Confirms & Persistent Messages

```go
package mq

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"sync"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"
)

// OrderEvent adalah amplop pesan standar untuk order.created dan order.paid.
type OrderEvent struct {
	EventID        string    `json:"event_id"`        // UUID unik untuk idempotent consumer
	EventType      string    `json:"event_type"`      // "order.created" | "order.paid"
	OrderID        string    `json:"order_id"`
	ReservationID  string    `json:"reservation_id"`
	UserID         string    `json:"user_id"`
	TotalCents     int64     `json:"total_cents"`
	IdempotencyKey string    `json:"idempotency_key"`
	ProviderRef    string    `json:"provider_ref,omitempty"` // Diisi saat order.paid
	OccurredAt     time.Time `json:"occurred_at"`
}

// OrderProducer menerbitkan event ke RabbitMQ secara thread-safe dengan Publisher Confirms.
type OrderProducer struct {
	mu sync.Mutex
	ch *amqp.Channel
}

func NewOrderProducer(conn *amqp.Connection) (*OrderProducer, error) {
	ch, err := conn.Channel()
	if err != nil {
		return nil, fmt.Errorf("open producer channel: %w", err)
	}

	// Aktifkan mode Publisher Confirms pada channel ini.
	if err := ch.Confirm(false); err != nil {
		_ = ch.Close()
		return nil, fmt.Errorf("enable publisher confirms: %w", err)
	}

	return &OrderProducer{ch: ch}, nil
}

// PublishEvent mengirim pesan persistent dan menunggu konfirmasi broker (ACK) sebelum kembali.
func (p *OrderProducer) PublishEvent(ctx context.Context, exchange, routingKey string, evt OrderEvent, extraHeaders amqp.Table) error {
	body, err := json.Marshal(evt)
	if err != nil {
		return fmt.Errorf("marshal order event: %w", err)
	}

	headers := amqp.Table{
		"x-event-id":   evt.EventID,
		"x-event-type": evt.EventType,
	}
	for k, v := range extraHeaders {
		headers[k] = v
	}

	// amqp.Channel tidak thread-safe untuk Publish bersamaan; lindungi dengan mutex
	// (di beban sangat tinggi, gunakan channel pool agar goroutine tidak antre di 1 mutex).
	p.mu.Lock()
	defer p.mu.Unlock()

	confirmation, err := p.ch.PublishWithDeferredConfirmWithContext(
		ctx,
		exchange,
		routingKey,
		true,  // mandatory: gagal bila tidak ada queue yang cocok dengan routing key
		false, // immediate: deprecated di AMQP 0-9-1
		amqp.Publishing{
			ContentType:  "application/json",
			DeliveryMode: amqp.Persistent, // Tulis pesan ke disk (nilai = 2)
			MessageId:    evt.EventID,
			Timestamp:    time.Now().UTC(),
			Headers:      headers,
			Body:         body,
		},
	)
	if err != nil {
		return fmt.Errorf("publish to %s (%s): %w", exchange, routingKey, err)
	}

	// Tunggu konfirmasi broker sampai context timeout atau ACK/NACK diterima.
	acked, err := confirmation.WaitContext(ctx)
	if err != nil {
		return fmt.Errorf("wait publisher confirm: %w", err)
	}
	if !acked {
		return errors.New("rabbitmq NACKed published message: broker refused to persist")
	}

	return nil
}

func (p *OrderProducer) Close() error {
	p.mu.Lock()
	defer p.mu.Unlock()
	return p.ch.Close()
}
```

#### Cara Kerja Kode Producer:
1. **`ch.Confirm(false)` + `PublishWithDeferredConfirmWithContext`**: Mengubah channel ke mode *Publisher Confirms*. Panggilan `confirmation.WaitContext(ctx)` memblokir goroutine singkat hingga broker memastikan pesan tertulis ke disk/Quorum Queue. Jika broker mengirim `NACK` (misalnya disk broker penuh), fungsi mengembalikan error eksplisit sehingga API atau *Outbox Relay* dapat mencoba ulang.
2. **`DeliveryMode: amqp.Persistent` + `mandatory: true`**: Menjamin pesan bertahan melewati restart broker dan mendeteksi kesalahan konfigurasi routing key.
3. **Thread-Safety via `sync.Mutex`**: `amqp091-go` tidak mengizinkan dua goroutine memanggil `Publish` pada `amqp.Channel` yang sama secara bersamaan. Mutex mencegah kerusakan frame AMQP; untuk throughput ribuan publish/detik pada satu pod, pola ini mudah diperluas menjadi *channel pool* berukuran 8–16 channel.

---

### 5.4. Consumer Worker Pool (Golang) dengan Manual `Ack`, Tiered Retry (`x-death`), DLQ, & Idempotent PostgreSQL Handler

```go
package worker

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"log/slog"
	"sync"
	"time"

	amqp "github.com/rabbitmq/amqp091-go"

	"ticketing/internal/mq"
)

const (
	MaxRetries   = 3
	ConsumerName = "order-payment-worker"
)

// ErrTransient menandai kegagalan sementara (DB timeout, gateway 503, ordering belum siap)
// yang layak dicoba ulang via tiered retry queue.
var ErrTransient = errors.New("transient processing error")

// ErrPermanent menandai poison pill (JSON korup, aturan bisnis permanen gagal)
// yang harus segera dikirim ke orders.dlq tanpa retry sia-sia.
var ErrPermanent = errors.New("permanent processing error")

type OrderWorkerPool struct {
	conn       *amqp.Connection
	producer   *mq.OrderProducer // Channel terpisah untuk menerbitkan ke retry queue
	db         *sql.DB
	logger     *slog.Logger
	numWorkers int
	queueName  string
	targetRK   string
}

func NewOrderWorkerPool(
	conn *amqp.Connection,
	producer *mq.OrderProducer,
	db *sql.DB,
	logger *slog.Logger,
	queueName, targetRK string,
	numWorkers int,
) *OrderWorkerPool {
	return &OrderWorkerPool{
		conn:       conn,
		producer:   producer,
		db:         db,
		logger:     logger,
		numWorkers: numWorkers,
		queueName:  queueName,
		targetRK:   targetRK,
	}
}

// Start menjalankan bounded worker pool dan berhenti secara graceful saat ctx dibatalkan.
func (w *OrderWorkerPool) Start(ctx context.Context) error {
	ch, err := w.conn.Channel()
	if err != nil {
		return fmt.Errorf("open consumer channel: %w", err)
	}
	defer ch.Close()

	// 1. Qos Prefetch: batasi pesan unacknowledged agar setara kapasitas worker pool.
	// Mencegah 1 pod menimbun ribuan pesan di RAM (backpressure).
	if err := ch.Qos(w.numWorkers, 0, false); err != nil {
		return fmt.Errorf("set qos prefetch: %w", err)
	}

	// 2. Mulai konsumsi dengan autoAck = false (WAJIB manual Ack/Nack).
	deliveries, err := ch.Consume(
		w.queueName,
		fmt.Sprintf("%s-%s", ConsumerName, w.queueName),
		false, // autoAck = false
		false, // exclusive
		false, // noLocal
		false, // noWait
		nil,
	)
	if err != nil {
		return fmt.Errorf("consume queue %s: %w", w.queueName, err)
	}

	jobs := make(chan amqp.Delivery, w.numWorkers)
	var wg sync.WaitGroup

	// 3. Jalankan bounded goroutines sesuai numWorkers.
	for i := 0; i < w.numWorkers; i++ {
		wg.Add(1)
		go func(workerID int) {
			defer wg.Done()
			for d := range jobs {
				w.handleDelivery(ctx, workerID, d)
			}
		}(i + 1)
	}

	// 4. Dispatcher: salurkan pesan dari RabbitMQ ke worker pool hingga shutdown.
	go func() {
		defer close(jobs)
		for {
			select {
			case <-ctx.Done():
				// Berhenti menerima pesan baru; tunggu worker menyelesaikan in-flight jobs
				_ = ch.Cancel(fmt.Sprintf("%s-%s", ConsumerName, w.queueName), false)
				return
			case d, ok := <-deliveries:
				if !ok {
					return
				}
				jobs <- d
			}
		}
	}()

	wg.Wait()
	return nil
}

// handleDelivery mengorkestrasi parsing, pemrosesan idempoten, retry routing, dan manual Ack/Nack.
func (w *OrderWorkerPool) handleDelivery(parentCtx context.Context, workerID int, d amqp.Delivery) {
	ctx, cancel := context.WithTimeout(parentCtx, 15*time.Second)
	defer cancel()

	var evt mq.OrderEvent
	if err := json.Unmarshal(d.Body, &evt); err != nil {
		// Payload rusak (poison pill): jangan retry, langsung Nack(requeue=false) -> orders.dlq
		w.logger.Error("poison pill: gagal unmarshal JSON", "worker_id", workerID, "err", err)
		_ = d.Nack(false, false)
		return
	}

	err := w.processIdempotently(ctx, evt)
	if err == nil {
		// Sukses (atau duplikat terdeteksi aman): konfirmasi ke RabbitMQ agar pesan dihapus.
		if ackErr := d.Ack(false); ackErr != nil {
			w.logger.Error("gagal mengirim Ack", "event_id", evt.EventID, "err", ackErr)
		}
		return
	}

	// Error permanen -> langsung lempar ke ticketing.dlx -> orders.dlq
	if errors.Is(err, ErrPermanent) {
		w.logger.Error("error permanen, rute langsung ke DLQ", "event_id", evt.EventID, "err", err)
		_ = d.Nack(false, false)
		return
	}

	// Error sementara -> hitung jumlah percobaan sebelumnya dari header x-death / x-retry-count
	retryCount := extractRetryCount(d.Headers)
	if retryCount >= MaxRetries {
		w.logger.Error("batas retry tercapai, rute ke DLQ",
			"event_id", evt.EventID,
			"retry_count", retryCount,
			"err", err,
		)
		// Nack(requeue=false) pada work queue otomatis memicu x-dead-letter-exchange: ticketing.dlx
		_ = d.Nack(false, false)
		return
	}

	// Pilih tier retry queue berdasarkan percobaan ke-(retryCount + 1): 10s -> 60s -> 300s
	nextAttempt := retryCount + 1
	retryQueueRK := selectRetryQueue(w.targetRK, nextAttempt)

	retryHeaders := amqp.Table{
		"x-retry-count": int32(nextAttempt),
		"x-last-error":  err.Error(),
	}

	// Publikasikan salinan ke retry queue dengan Publisher Confirms terlebih dahulu
	// SEBELUM meng-Ack pesan asli agar tidak terjadi kehilangan pesan jika publish gagal.
	if pubErr := w.producer.PublishEvent(ctx, mq.RetryExchange, retryQueueRK, evt, retryHeaders); pubErr != nil {
		w.logger.Error("gagal menerbitkan ke retry queue, kembalikan pesan untuk dicoba lagi",
			"event_id", evt.EventID,
			"err", pubErr,
		)
		// Jangan Ack pesan asli bila gagal masuk retry queue; biarkan broker kirim ulang singkat
		_ = d.Nack(false, true)
		return
	}

	w.logger.Warn("pesan dijadwalkan ulang ke tiered retry queue",
		"event_id", evt.EventID,
		"attempt", nextAttempt,
		"retry_queue", retryQueueRK,
		"err", err,
	)
	// Pesan sudah aman di retry queue (terkonfirmasi) -> Ack pesan dari queue utama.
	_ = d.Ack(false)
}

// processIdempotently menjalankan deduplikasi processed_events dan mutasi domain
// dalam SATU transaksi atomik PostgreSQL.
func (w *OrderWorkerPool) processIdempotently(ctx context.Context, evt mq.OrderEvent) error {
	tx, err := w.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return fmt.Errorf("%w: begin tx: %v", ErrTransient, err)
	}
	defer tx.Rollback()

	// 1. Gerbang Idempotency: catat event_id secara atomik.
	res, err := tx.ExecContext(ctx, `
		INSERT INTO processed_events (event_id, consumer_name)
		VALUES ($1, $2)
		ON CONFLICT (event_id, consumer_name) DO NOTHING
	`, evt.EventID, ConsumerName)
	if err != nil {
		return fmt.Errorf("%w: insert processed_events: %v", ErrTransient, err)
	}

	affected, err := res.RowsAffected()
	if err != nil {
		return fmt.Errorf("%w: rows affected: %v", ErrTransient, err)
	}
	if affected == 0 {
		// Event ini sudah pernah sukses di-COMMIT sebelumnya -> anggap sukses tanpa efek samping!
		w.logger.Info("duplikat event diabaikan secara idempoten", "event_id", evt.EventID)
		return nil
	}

	// 2. Eksekusi logika bisnis sesuai EventType
	switch evt.EventType {
	case mq.RKOrderCreated:
		if err := handleOrderCreatedTx(ctx, tx, evt); err != nil {
			return err
		}
	case mq.RKOrderPaid:
		if err := handleOrderPaidTx(ctx, tx, evt); err != nil {
			return err
		}
	default:
		return fmt.Errorf("%w: unknown event_type %q", ErrPermanent, evt.EventType)
	}

	// 3. Commit atomik: catatan processed_events dan perubahan orders/payments sukses bersamaan.
	if err := tx.Commit(); err != nil {
		return fmt.Errorf("%w: commit tx: %v", ErrTransient, err)
	}
	return nil
}

// handleOrderCreatedTx menginisiasi baris order & payment secara idempoten menggunakan UNIQUE constraint.
func handleOrderCreatedTx(ctx context.Context, tx *sql.Tx, evt mq.OrderEvent) error {
	// Pastikan reservasi masih ACTIVE sebelum menerbitkan order
	var resStatus string
	err := tx.QueryRowContext(ctx, `
		SELECT status FROM reservations WHERE id = $1 FOR UPDATE
	`, evt.ReservationID).Scan(&resStatus)
	if errors.Is(err, sql.ErrNoRows) {
		return fmt.Errorf("%w: reservation %s tidak ditemukan", ErrPermanent, evt.ReservationID)
	}
	if err != nil {
		return fmt.Errorf("%w: query reservation: %v", ErrTransient, err)
	}
	if resStatus == "EXPIRED" || resStatus == "CANCELLED" {
		return fmt.Errorf("%w: reservation %s sudah %s", ErrPermanent, evt.ReservationID, resStatus)
	}

	// ON CONFLICT DO NOTHING memanfaatkan UNIQUE (reservation_id) dan UNIQUE (user_id, idempotency_key)
	_, err = tx.ExecContext(ctx, `
		INSERT INTO orders (id, reservation_id, user_id, total_cents, status, idempotency_key)
		VALUES ($1, $2, $3, $4, 'PENDING', $5)
		ON CONFLICT (reservation_id) DO NOTHING
	`, evt.OrderID, evt.ReservationID, evt.UserID, evt.TotalCents, evt.IdempotencyKey)
	if err != nil {
		return fmt.Errorf("%w: insert order: %v", ErrTransient, err)
	}

	return nil
}

// handleOrderPaidTx memvalidasi state machine dan menyelesaikan order, payment, & reservation.
func handleOrderPaidTx(ctx context.Context, tx *sql.Tx, evt mq.OrderEvent) error {
	if evt.ProviderRef == "" {
		return fmt.Errorf("%w: provider_ref kosong pada order.paid", ErrPermanent)
	}

	// Cek keberadaan order (mengatasi out-of-order: order.paid tiba sebelum order.created selesai)
	var currentStatus string
	err := tx.QueryRowContext(ctx, `
		SELECT status FROM orders WHERE id = $1 FOR UPDATE
	`, evt.OrderID).Scan(&currentStatus)
	if errors.Is(err, sql.ErrNoRows) {
		// Mungkin order.created masih dalam antrean/retry -> perlakukan sebagai Transient Error!
		return fmt.Errorf("%w: order %s belum tersedia (kemungkinan out-of-order)", ErrTransient, evt.OrderID)
	}
	if err != nil {
		return fmt.Errorf("%w: lock order: %v", ErrTransient, err)
	}

	// State-machine guard: jika sudah PAID, anggap idempoten sukses
	if currentStatus == "PAID" {
		return nil
	}
	if currentStatus != "PENDING" {
		return fmt.Errorf("%w: transisi tidak valid dari status %s ke PAID", ErrPermanent, currentStatus)
	}

	// Catat pembayaran secara idempoten dengan UNIQUE (provider_ref)
	_, err = tx.ExecContext(ctx, `
		INSERT INTO payments (id, order_id, provider_ref, amount_cents, status)
		VALUES (gen_random_uuid(), $1, $2, $3, 'PAID')
		ON CONFLICT (provider_ref) DO UPDATE
		SET status = 'PAID', updated_at = NOW()
		WHERE payments.status IN ('INITIATED', 'PENDING')
	`, evt.OrderID, evt.ProviderRef, evt.TotalCents)
	if err != nil {
		return fmt.Errorf("%w: upsert payment: %v", ErrTransient, err)
	}

	// Perbarui orders -> PAID dan reservations -> COMPLETED secara atomik
	if _, err := tx.ExecContext(ctx, `
		UPDATE orders SET status = 'PAID', updated_at = NOW()
		WHERE id = $1 AND status = 'PENDING'
	`, evt.OrderID); err != nil {
		return fmt.Errorf("%w: update order paid: %v", ErrTransient, err)
	}

	if _, err := tx.ExecContext(ctx, `
		UPDATE reservations SET status = 'COMPLETED'
		WHERE id = $1 AND status = 'ACTIVE'
	`, evt.ReservationID); err != nil {
		return fmt.Errorf("%w: complete reservation: %v", ErrTransient, err)
	}

	return nil
}

// extractRetryCount membaca jumlah retry dari header kustom x-retry-count serta
// header bawaan RabbitMQ x-death (count kumulatif pesan yang pernah expired dari retry queue).
func extractRetryCount(headers amqp.Table) int {
	if headers == nil {
		return 0
	}

	var maxCount int
	if v, ok := headers["x-retry-count"]; ok {
		switch n := v.(type) {
		case int32:
			maxCount = int(n)
		case int64:
			maxCount = int(n)
		case int:
			maxCount = n
		}
	}

	// Periksa juga header x-death bawaan RabbitMQ saat pesan kembali dari TTL+DLX queue
	if rawDeaths, ok := headers["x-death"].([]interface{}); ok {
		var deathTotal int
		for _, item := range rawDeaths {
			if tbl, ok := item.(amqp.Table); ok {
				if cnt, ok := tbl["count"].(int64); ok {
					deathTotal += int(cnt)
				}
			}
		}
		if deathTotal > maxCount {
			maxCount = deathTotal
		}
	}

	return maxCount
}

func selectRetryQueue(targetRK string, attempt int) string {
	switch attempt {
	case 1:
		return fmt.Sprintf("%s.retry.10s.q", targetRK)
	case 2:
		return fmt.Sprintf("%s.retry.60s.q", targetRK)
	default:
		return fmt.Sprintf("%s.retry.300s.q", targetRK)
	}
}
```

#### Cara Kerja Kode Consumer Worker Pool (Langkah demi Langkah):
1. **Backpressure dengan `ch.Qos(w.numWorkers, 0, false)`**: RabbitMQ hanya mengirim maksimal `numWorkers` pesan belum di-`Ack` ke pod ini secara bersamaan. Jika 16 worker sedang sibuk memproses query PostgreSQL, pesan ke-17 tetap antre aman di RabbitMQ—sehingga memori pod Go tetap datar dan pesan didistribusikan merata ke pod worker lain yang lebih longgar.
2. **Pemisahan Channel Konsumsi vs Channel Publish Retry**: Worker tidak pernah memanggil `Publish` pada channel konsumsi `ch` (yang melanggar batas konkurensi AMQP), melainkan mendelegasikannya ke `w.producer` yang memiliki channel terpisah dengan *Publisher Confirms*.
3. **Urutan Aman *Publish-Before-Ack* saat Retry**: Ketika terjadi `ErrTransient`, worker terlebih dahulu memublikasikan pesan ke `order.created.retry.10s.q` dan menunggu *Publisher Confirm*. Pesan di queue utama hanya di-`d.Ack(false)` **setelah** salinannya terkonfirmasi tersimpan di retry queue. Jika broker sempat terputus di tengah langkah ini, pesan asli tidak di-`Ack` sehingga tidak pernah lenyap.
4. **Deteksi Poison Pill vs Transient Error**: Error JSON rusak atau reservasi yang sudah `EXPIRED` diklasifikasikan sebagai `ErrPermanent` dan langsung memanggil `d.Nack(false, false)`, yang memicu `x-dead-letter-exchange: ticketing.dlx` untuk memindahkan pesan ke `orders.dlq` tanpa membakar kuota retry.
5. **Menangani *Out-of-Order* Secara Pragmatis**: Di `handleOrderPaidTx`, jika `order.paid` datang lebih awal sebelum `order.created` selesai di-commit (akibat pemrosesan paralel atau retry), `sql.ErrNoRows` diperlakukan sebagai `ErrTransient`. Pesan `order.paid` masuk ke `order.paid.retry.10s.q` dan 10 detik kemudian diproses ulang saat baris `orders` sudah tersedia.
6. **Transaksi Atomik Idempotency**: `INSERT INTO processed_events ... ON CONFLICT DO NOTHING` dan pembaruan `orders`/`payments`/`reservations` berada di dalam **satu transaksi PostgreSQL yang sama**. Jika `tx.Commit()` gagal, catatan `processed_events` ikut ter-rollback sehingga retry berikutnya tidak salah mengira pesan sudah diproses.
7. **Graceful Shutdown**: Saat `ctx` dibatalkan (misalnya `SIGTERM` dari Kubernetes), dispatcher memanggil `ch.Cancel(...)` agar broker berhenti mengirim pesan baru, menutup channel `jobs`, lalu menunggu `wg.Wait()` hingga seluruh goroutine yang sedang aktif menyelesaikan transaksi database dan mengirim `Ack`.

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Kelebihan
- **Decoupling & Resiliensi Tinggi**: Layanan checkout API tidak lagi bergantung pada ketersediaan langsung layanan PDF e-ticket, SMTP email, atau analitik.
- **Traffic Smoothing Terkontrol**: Lonjakan 5.000 order dalam hitungan detik diserap oleh RabbitMQ dan dicerna pada laju konstan oleh Worker Pool tanpa membuat PostgreSQL kolaps.
- **Penanganan Error Terstruktur**: Pemisahan antara *tiered retry queue* (untuk gangguan sementara) dan `orders.dlq` (untuk *poison pills*) membuat setiap kegagalan dapat dilacak dan dipulihkan.
- **Horizontal Scaling Independen**: Anda dapat menambah pod `order-payment-worker` dari 4 menjadi 20 pod secara instan saat *flash sale* tanpa mengubah kode atau kapasitas API publik.

### Kekurangan
- **Eventual Consistency**: Pengguna tidak langsung melihat PDF e-ticket pada respons HTTP `201`/`202` pertama; frontend perlu menampilkan status *"Pesanan sedang diproses"* dengan polling singkat, WebSocket, atau notifikasi email.
- **Kompleksitas Operasional Tambahan**: Tim harus memantau kesehatan cluster RabbitMQ (disk alarm, memory high watermark, quorum raft lag), kedalaman queue, dan menjalankan SOP inspeksi + *replay* `orders.dlq`.
- **Risiko Duplikasi & Ketidakurutan (*Out-of-Order*)**: Beralih dari eksekusi sinkron ke *at-least-once* memaksa seluruh consumer wajib dirancang **idempoten** dan tahan terhadap kedatangan event yang tidak berurutan.
- **Dual-Write Problem di Producer**: Jika API menulis ke PostgreSQL lalu memanggil `PublishEvent` ke RabbitMQ secara terpisah, crash di antara kedua langkah tersebut menyebabkan data ada di DB tetapi event tidak pernah terkirim (solusi tuntasnya menggunakan **Transactional Outbox Pattern** yang dibahas mendalam pada Bab 10).

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Side Effects Pasca-Transaksi**: Generasi PDF e-ticket & QR Code, pengiriman email/SMS/WhatsApp konfirmasi, push notification, dan sinkronisasi data analitik.
- **Integrasi Layanan Eksternal Lambat atau Tidak Stabil**: Pemanggilan webhook merchant, rekonsiliasi Payment Gateway, atau CRM pihak ketiga yang latensinya ratusan milidetik hingga detik.
- **Beban Kerja Berlonjakan (*Bursty Write Workloads*)**: Pemrosesan *webhook* pembayaran massal saat *flash sale* tiket agar PostgreSQL dilindungi oleh *bounded worker pool*.
- **Penjadwalan Tertunda (*Delayed Jobs*)**: Seperti pengecekan kedaluwarsa reservasi tiket 10 menit (yang akan kita bangun mendetail di Bab 07).

### Kapan Jangan Pakai
- **Validasi Sinkron yang Dibutuhkan Seketika oleh Pengguna**: Jangan memasukkan validasi autentikasi, pengecekan *admission token*, atau pemotongan stok tiket (*reservation lock*) ke antrean asinkron jika pengguna harus langsung tahu apakah kursi `A1` berhasil didapat atau sudah direbut orang lain.
- **Query Baca Sederhana (CRUD Read)**: Mengambil daftar event atau sisa stok tier cukup lewat HTTP API + Redis cache; menambahkan message queue hanya menambah latensi dan kerumitan tanpa manfaat.
- **Kebutuhan Event Streaming Historis & Replay Multi-Konsumer Skala Besar**: Jika Anda membutuhkan penyimpanan jutaan event klik per detik selama 30 hari untuk *real-time analytics* dan *machine learning pipeline*, gunakan [Apache Kafka](../../../tools-and-technologies/kafka/README.md) alih-alih RabbitMQ.

---

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Pantau metrik berikut pada Prometheus + Grafana (dibahas lebih lanjut di Bab 12) untuk mendeteksi masalah antrean sebelum berdampak ke pembeli:

- **`rabbitmq_queue_messages_ready` (Gauge per queue)**: Jumlah pesan yang menunggu diproses di `orders.created.q` dan `orders.paid.q`. Jika terus menanjak sementara jumlah worker tetap, berarti laju produksi melebihi laju konsumsi (*consumer lag*)—sinyal untuk menambah replika worker.
- **`rabbitmq_queue_messages_unacked` (Gauge)**: Jumlah pesan yang sedang dipegang oleh worker. Nilai normalnya ≤ `jumlah_pod_worker × prefetch_count`. Jika mentok di batas atas sementara throughput turun drastis, kemungkinan worker mengalami *deadlock*, *DB connection exhaustion*, atau lupa memanggil `Ack`/`Nack`.
- **`rabbitmq_queue_messages_ready{queue="orders.dlq"}` (Gauge — Alert Kritis)**: Jumlah pesan di Dead Letter Queue. Setiap kenaikan `> 0` pada `orders.dlq` harus memicu alert (Slack/PagerDuty) karena menandakan *poison pill* atau transaksi pembayaran gagal setelah habis jatah retry.
- **`worker_message_processing_duration_seconds` (Histogram — p50, p95, p99)**: Durasi pemrosesan per event berdasarkan `event_type`. Lonjakan p99 pada `order.paid` segera mengungkap query PostgreSQL lambat atau *lock contention*.
- **`worker_messages_total{event_type, outcome}` (Counter)**: Menghitung jumlah pesan berdasarkan hasil (`acked`, `retried`, `dlq`, `duplicate_skipped`). Rasio `duplicate_skipped` yang tiba-tiba tinggi mengindikasikan jaringan broker tidak stabil atau worker sering restart sebelum sempat mengirim `Ack`.
- **`rabbitmq_publish_confirm_duration_seconds` & `rabbitmq_publish_nacks_total`**: Mengukur latensi konfirmasi broker dan mendeteksi penolakan *publisher confirm* (misalnya akibat *disk/memory alarm* di node RabbitMQ).

---

## 9. Studi Kasus Kegagalan & Edge Cases di Sistem Ticketing

### 9.1. Poison Pill Loop yang Melumpuhkan Cluster Worker (`Nack(requeue=true)`)
- **Insiden**: Pada menit ke-3 penjualan tiket, Payment Gateway mengirimkan field `amount_cents` bernilai string `"150000"` alih-alih integer `150000` untuk satu metode pembayaran e-wallet baru. Kode consumer lama memanggil `d.Nack(false, true)` setiap kali `json.Unmarshal` gagal.
- **Dampak**: 400 pesan bermasalah tersebut dikembalikan ke kepala antrean dan dicoba ulang hingga 2.000 kali per detik oleh seluruh worker. Log memenuhi disk pod dalam 4 menit, CPU worker mencapai 100%, dan 4.600 pesan pembayaran valid lainnya antre di belakang hingga batas waktu reservasi 10 menit hampir habis.
- **Solusi**: Membedakan tegas `ErrPermanent` vs `ErrTransient`, melarang `Nack(requeue=true)` untuk error bisnis/parsing, dan langsung membuang *poison pill* via `Nack(false, false)` ke `ticketing.dlx` -> `orders.dlq` sambil mengaktifkan alert. Setelah parser diperbaiki dan di-deploy, 400 pesan di `orders.dlq` di-*replay* kembali dan seluruh tiket terbit normal.

### 9.2. Double Payment Confirmation Akibat Pod OOM-Kill Sebelum `Ack`
- **Insiden**: Saat 2.000 pesan `order.paid` masuk bersamaan, seorang developer menyetel `Qos(0, 0, false)` (*unlimited prefetch*) dan lupa menaruh pembuatan PDF di worker terpisah. Satu pod Go menerima 1.400 pesan sekaligus ke RAM, sukses melakukan `COMMIT` pembayaran di PostgreSQL untuk 300 order, lalu langsung mengalami `OOMKilled` sebelum sempat mengirim `Ack` ke RabbitMQ.
- **Dampak**: RabbitMQ mendeteksi koneksi TCP terputus dan langsung mengirim ulang (*redeliver*) seluruh 300 pesan `order.paid` ke pod lain. Tanpa `processed_events` dan `UNIQUE (provider_ref)`, sistem berisiko mencetak 2 set QR e-ticket dan mengirim 2 email konfirmasi berbeda ke pembeli.
- **Solusi**: Membatasi `Qos(numWorkers, 0, false)` (misalnya `16`), memisahkan worker berat (PDF rendering) ke queue khusus, serta menegakkan gerbang idempotency `processed_events` + `UNIQUE (provider_ref)` + state guard `WHERE status = 'PENDING'` di dalam transaksi PostgreSQL yang sama.

### 9.3. `order.paid` Mendahului `order.created` (Out-of-Order Delivery)
- **Insiden**: Webhook pembayaran instan (QRIS) masuk sangat cepat (800 ms setelah checkout), sementara worker yang memproses `order.created` sempat mengalami jeda 2 detik akibat retry timeout koneksi DB. Worker `order.paid` mengeksekusi `SELECT status FROM orders WHERE id = $1` dan mendapat `sql.ErrNoRows`.
- **Dampak**: Jika `sql.ErrNoRows` dianggap `ErrPermanent`, pembayaran sah pembeli langsung dibuang ke `orders.dlq` dan status tiket di aplikasi tetap "Menunggu Pembayaran".
- **Solusi**: Mengklasifikasikan `sql.ErrNoRows` pada `order.paid` sebagai `ErrTransient` sehingga pesan masuk ke `order.paid.retry.10s.q` dan berhasil diselesaikan 10 detik kemudian setelah `order.created` selesai di-commit (dengan batas `MaxRetries = 3` agar order ID fiktif tetap berakhir di `orders.dlq`).

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Memakai `autoAck: true` di Consumer**:
   Terlihat lebih sederhana, tetapi pesan langsung hilang dari RabbitMQ saat baru masuk buffer TCP worker. Jika worker crash atau restart saat deployment, data order hilang permanen.  
   *Solusi*: Wajib `autoAck: false` dan panggil `d.Ack(false)` **hanya setelah** `tx.Commit()` PostgreSQL sukses.
2. **Lupa Menyetel `ch.Qos(prefetch, 0, false)`**:
   Nilai default prefetch di RabbitMQ adalah `0` (*tak terbatas*). Satu pod worker baru akan menyedot ribuan pesan sekaligus, memicu OOM dan membuat pod worker lain menganggur (*starvation*).  
   *Solusi*: Selalu atur `prefetchCount` sesuai kapasitas bounded worker pool (umumnya `1x` hingga `2x` jumlah goroutine worker per pod).
3. **Berbagi Satu `amqp.Channel` Secara Bersamaan Tanpa Sinkronisasi**:
   Berbeda dengan `*sql.DB` yang sudah memiliki connection pool bawaan, satu `amqp.Channel` **tidak aman** dipanggil `Publish` bersamaan dari banyak goroutine, dan tidak boleh dipakai sekaligus untuk *consume* serta *publish* bervolume tinggi.  
   *Solusi*: Pisahkan koneksi/channel untuk Producer dan Consumer, lindungi channel Producer dengan mutex atau gunakan *channel pool*.
4. **Menaruh `time.Sleep` Panjang di Dalam Consumer Handler**:
   Melakukan `time.Sleep(30 * time.Second)` untuk retry di dalam goroutine worker akan menahan slot `prefetch` dan membuat koneksi consumer melebihi batas `consumer_timeout` RabbitMQ (default 30 menit, namun di beban tinggi langsung menyumbat seluruh throughput worker pool).  
   *Solusi*: Gunakan **tiered retry queues (TTL + DLX)** agar worker segera membebaskan slot untuk pesan valid lainnya.
5. **Mengabaikan *Dual-Write* antara PostgreSQL dan RabbitMQ**:
   Jika HTTP handler melakukan `tx.Commit()` lalu `producer.PublishEvent()`, crash di antara kedua baris kode tersebut membuat baris di DB tercipta tanpa pernah mengirim event ke RabbitMQ.  
   *Solusi*: Untuk alur transaksional kritis, gunakan **Transactional Outbox Pattern** (tulis event ke tabel `outbox_events` dalam transaksi DB yang sama, lalu relay ke RabbitMQ) seperti yang dibahas lengkap di Bab 10.
6. **Tidak Menguji Prosedur Replay `orders.dlq`**:
   Banyak tim membangun DLQ tetapi tidak pernah membangun atau menguji tool/runbook untuk memutar ulang pesan dari `orders.dlq` kembali ke `ticketing.orders` (termasuk mereset header `x-retry-count` agar pesan tidak langsung mental kembali ke DLQ pada percobaan pertama!).  
   *Solusi*: Sediakan utilitas replay yang membersihkan/mereset `x-retry-count` sebelum menerbitkan ulang ke `ticketing.orders` dan pastikan consumer 100% idempoten.

---

## 11. Rangkuman Singkat

1. **Decouple Jalur Kritis dengan RabbitMQ**: Biarkan HTTP API Go Gin hanya menyelesaikan validasi + persistensi inti dalam milidetik, lalu serahkan pemrosesan order lanjutan, konfirmasi pembayaran, e-ticket PDF, dan email ke worker asinkron melalui exchange `ticketing.orders` (`order.created`, `order.paid`).
2. **Pilih Broker Sesuai Karakteristik Beban Kerja**: Gunakan **RabbitMQ** untuk *task queue*, *per-message ACK*, *tiered retry (TTL+DLX)*, dan *DLQ*; gunakan **Apache Kafka** untuk *high-volume event streaming* dan replay historis panjang; gunakan **Redis Streams** hanya untuk antrean ringan berumur pendek.
3. **Wajib Terapkan Reliability Stack Penuh**: Gabungkan **Durable Exchange/Queue + Persistent Messages + Publisher Confirms** di sisi Producer, serta **Bounded Worker Pool + `Qos` Prefetch + Manual `Ack`/`Nack`** di sisi Consumer.
4. **Pisahkan Transient Error vs Poison Pill**: Rute gangguan sementara ke *tiered retry queues* (`10s -> 60s -> 300s`) dengan melacak batas percobaan via `x-death` / `x-retry-count`, dan lempar *poison pill* langsung ke `ticketing.dlx` -> `orders.dlq` (jangan pernah `Nack(requeue=true)` tanpa batas).
5. **Effectively-Once = At-Least-Once + Idempotent Consumer**: Karena *exactly-once delivery* di tingkat jaringan terdistribusi tidak dapat dijamin, gabungkan pengiriman *at-least-once* dengan tabel `processed_events` (`ON CONFLICT DO NOTHING`), constraint `UNIQUE` pada `orders`/`payments`, dan *state machine guard* dalam satu transaksi atomik PostgreSQL.
6. **Poin Penting Interview (*Interview Takeaway*)**: Jika ditanya *"Bagaimana menjamin tidak ada order/pembayaran tiket yang hilang atau terproses dua kali saat memakai Message Queue?"*, jelaskan rantai ujung-ke-ujung: **Publisher Confirms + Quorum/Durable Queue -> `Qos` Prefetch + Bounded Go Worker Pool -> Manual `Ack` setelah `COMMIT` -> Tiered TTL+DLX Retry & `orders.dlq` -> Idempotent Consumer (`processed_events` + `UNIQUE` constraint + state guard) dalam 1 transaksi PostgreSQL**, serta sebutkan **Transactional Outbox** untuk menutup celah *dual-write*.

---

**Navigasi Handbook:**
- Sebelumnya: [Bab 05 — Flash Sale & Traffic Spike Handling](../05-flash-sale-and-traffic-spike/README.md)
- Daftar Isi: [High-Throughput Ticketing Handbook Roadmap](../README.md)
- Selanjutnya: [Bab 07 — Ticket Reservation & Expiration](../07-ticket-reservation-and-expiration/README.md)
