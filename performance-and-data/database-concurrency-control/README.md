# Database Concurrency Control (Pessimistic, Optimistic, & Atomic Update)

## 1. Skenario Sistem Nyata

Pada sebuah platform penjualan tiket konser berskala nasional, kategori tiket **CAT-1** hanya menyisakan **100 tiket terakhir** di tabel PostgreSQL `ticket_tiers`. Tepat saat gerbang pembelian dibuka pukul 10:00:00, sebanyak **1.500 pengguna** menekan tombol *"Pesan Sekarang"* secara serentak dari 20 pod backend Go yang berjalan paralel di balik Load Balancer.

Jika developer mengimplementasikan pemotongan stok dengan pola baca-cek-tulis (*Read-Modify-Write*) naif di aplikasi Go:

```sql
-- LANGKAH 1: Baca sisa stok saat ini
SELECT stock FROM ticket_tiers WHERE id = 'CAT-1';

-- LANGKAH 2 (di memori Go): if stock >= qty { newStock := stock - qty }

-- LANGKAH 3: Tulis ulang hasil perhitungan
UPDATE ticket_tiers SET stock = $1 WHERE id = 'CAT-1';
```

Dampak yang langsung terjadi di produksi:
- Ratusan request membaca angka yang persis sama (`stock = 100`) pada milidetik yang sama sebelum salah satu transaksi sempat melakukan `COMMIT`.
- Pod A menghitung `100 - 2 = 98` dan mengeksekusi `UPDATE`. Di saat hampir bersamaan, Pod B yang juga membaca `100` menghitung `100 - 1 = 99` dan menimpa hasil Pod A (**Lost Update**).
- Akibatnya, 420 pesanan tiket berstatus *confirmed* dan dibayar oleh pembeli, sementara kolom `stock` akhirnya tercatat `0` padahal tiket fisik yang tersedia hanya 100 kursi (**Overselling**).

**Solusi dengan Database Concurrency Control:**
Penjagaan konsistensi dipindahkan langsung ke mekanisme kendali konkurensi basis data menggunakan salah satu dari tiga pola teruji: **Pessimistic Locking (`SELECT ... FOR UPDATE`)**, **Optimistic Locking** berbasis kolom `version`, atau **Atomic Conditional Update** (`WHERE stock >= qty`) sehingga **tidak pernah ada satu pun tiket yang terjual melebihi stok asli**.

## 2. Apa Itu dan Buat Apa?

Database Concurrency Control adalah kumpulan pola sinkronisasi di lapisan basis data relasional untuk mencegah anomali *race condition* (khususnya **Lost Update** dan **Overselling**) ketika banyak transaksi membaca dan memodifikasi baris data yang sama pada waktu bersamaan.

Dalam praktik rekayasa backend produksi, terdapat tiga strategi inti yang paling sering dibandingkan:

1. **Pessimistic Locking (`SELECT ... FOR UPDATE`)**:
   Mengasumsikan konflik **pasti terjadi**. Sebelum membaca dan mengubah data, transaksi langsung mengunci baris target di PostgreSQL menggunakan klausa `SELECT ... FOR UPDATE`. Transaksi lain yang menyasar baris yang sama dipaksa menunggu (*blocking*) hingga transaksi pemegang kunci mengeksekusi `COMMIT` atau `ROLLBACK`.
2. **Optimistic Locking (Berbasis Kolom `version`)**:
   Mengasumsikan konflik **jarang terjadi**, sehingga tidak mengambil kunci baris saat membaca. Setiap baris dilengkapi kolom angka `version`. Saat menulis pembaruan, aplikasi menyertakan syarat `WHERE id = $1 AND version = $2` dan menaikkan `version = version + 1`. Jika `RowsAffected() == 0`, artinya baris sudah diubah transaksi lain terlebih dahulu, sehingga aplikasi mendeteksi konflik dan melakukan *retry* terbatas.
3. **Atomic Conditional Update (`WHERE stock >= qty`)**:
   Menghilangkan siklus baca-cek-tulis di memori aplikasi dengan menggabungkan validasi kondisi dan mutasi ke dalam **satu perintah `UPDATE` tunggal**. Mesin database secara atomik mengunci baris selama eksekusi pernyataan tunggal tersebut, memeriksa apakah `stock >= qty`, dan langsung mengurangi stok tanpa perlu `SELECT` terpisah.

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Pada sistem transaksi bervolume tinggi dengan banyak pod aplikasi stateless:

1. **Mencegah Lost Update dan Stok Minus Mutlak**: Menjamin perubahan stok tiket, saldo dompet, atau kuota promo dihitung secara akurat meskipun ribuan goroutine dan puluhan pod Go mengakses baris yang sama secara paralel.
2. **Garis Pertahanan Terakhir (*Authoritative Consistency Boundary*)**: Bahkan ketika sistem sudah memasang Redis Distributed Lock di depan, database tetap menjadi sumber kebenaran akhir (*source of truth*). Jika terjadi *lock TTL expiration* atau *Redis failover*, kendali konkurensi database memastikan integritas data tetap 100% aman.
3. **Menjaga Kestabilan Connection Pool**: Memilih pola yang tepat (misalnya mengganti transaksi `SELECT ... FOR UPDATE` yang panjang dengan *Atomic Conditional Update* untuk pemotongan stok sederhana) memangkas durasi penahanan kunci dari puluhan milidetik menjadi sub-milidetik, sehingga *connection pool* database tidak kehabisan slot saat trafik meledak.

## 4. Cara Kerjanya (Diagram Alur 3 Pola Concurrency Control)

### Pola A: Pessimistic Locking (`SELECT ... FOR UPDATE`)

```
Request A (Beli 2 tiket)                 Request B (Beli 2 tiket)
         |                                        |
         v                                        v
  BEGIN TRANSACTION                        BEGIN TRANSACTION
  SELECT stock FROM ticket_tiers           SELECT stock FROM ticket_tiers
  WHERE id = 'CAT-1' FOR UPDATE;           WHERE id = 'CAT-1' FOR UPDATE;
         |                                        |
         | [Row Lock DIPEROLEH]                   | [MENUNGGU / BLOCKED...]
         | stock = 100                            | (tertahan oleh lock A)
         v                                        |
  UPDATE ticket_tiers                             |
  SET stock = 98 WHERE id = 'CAT-1';              |
  COMMIT; (Row Lock DILEPAS)                      |
         |                                        v
         +--------------------------------------> [Row Lock DIPEROLEH]
                                                  stock = 98 (data terbaru!)
                                                  UPDATE ticket_tiers
                                                  SET stock = 96 WHERE id = 'CAT-1';
                                                  COMMIT;
```

### Pola B: Optimistic Locking (Version CAS + Bounded Retry)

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
[RowsAffected = 1 --> SUKSES!]           [RowsAffected = 0 --> KONFLIK!]
(version di DB kini 6)                   Retry: baca ulang (stock=98, version=6)
                                         lalu UPDATE dengan WHERE version = 6
```

### Pola C: Atomic Conditional Update (Single Statement)

```
Request A (qty=2)                        Request B (qty=2)
    |                                        |
    v                                        v
+-------------------------------------------------------------------------+
| PostgreSQL Engine (Eksekusi Atomik Per-Statement pada Baris 'CAT-1')    |
|                                                                         |
| UPDATE ticket_tiers                                                     |
| SET stock = stock - $1                                                  |
| WHERE id = 'CAT-1' AND stock >= $1                                      |
| RETURNING stock;                                                        |
|                                                                         |
| 1. Request A mengeksekusi atomik: 100 >= 2 --> stock jadi 98 (OK)       |
| 2. Request B langsung evaluasi versi terbaru: 98 >= 2 --> stock jadi 96 |
| 3. Jika sisa stock = 1 dan qty = 2 --> RowsAffected = 0 (Stok Habis!)   |
+-------------------------------------------------------------------------+
```

## 5. Cuplikan Logika Inti (Implementasi di Go & PostgreSQL)

Ketiga strategi di bawah ini bekerja pada tabel PostgreSQL yang sama agar perbedaannya mudah dibandingkan baris demi baris:

```sql
CREATE TABLE ticket_tiers (
    id      TEXT PRIMARY KEY,
    name    TEXT NOT NULL,
    stock   INT  NOT NULL CHECK (stock >= 0),
    version INT  NOT NULL DEFAULT 1
);
```

### 1. Pessimistic Locking (`SELECT ... FOR UPDATE`) di Go

Cocok saat proses di dalam transaksi membutuhkan beberapa langkah baca-validasi-tulis lintas tabel secara terurut (misalnya memotong stok sekaligus mencatat baris detail pesanan dan kuota per pengguna).

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
)

var (
	ErrOutOfStock = errors.New("stok tiket tidak mencukupi")
	ErrConflict   = errors.New("konflik pembaruan data, silakan coba lagi")
)

// PurchasePessimistic mengunci baris target menggunakan SELECT ... FOR UPDATE
func PurchasePessimistic(ctx context.Context, db *sql.DB, tierID string, qty int) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("gagal memulai transaksi: %w", err)
	}
	defer tx.Rollback()

	// 1. Kunci baris secara eksklusif; transaksi lain yang menyasar tierID ini akan mengantre
	var currentStock int
	err = tx.QueryRowContext(ctx, `
		SELECT stock
		FROM ticket_tiers
		WHERE id = $1
		FOR UPDATE
	`, tierID).Scan(&currentStock)
	if err != nil {
		return fmt.Errorf("gagal mengunci baris tiket: %w", err)
	}

	// 2. Validasi aturan bisnis dengan data yang dijamin paling mutakhir
	if currentStock < qty {
		return ErrOutOfStock
	}

	// 3. Kurangi stok secara aman selama row lock dipegang
	_, err = tx.ExecContext(ctx, `
		UPDATE ticket_tiers
		SET stock = stock - $1
		WHERE id = $2
	`, qty, tierID)
	if err != nil {
		return fmt.Errorf("gagal mengurangi stok: %w", err)
	}

	// 4. Commit transaksi sekaligus melepaskan row lock
	return tx.Commit()
}
```

### 2. Optimistic Locking (Version Column + Bounded Retry) di Go

Cocok ketika konflik tulis rendah hingga menengah, atau ketika data perlu dibaca terlebih dahulu untuk kalkulasi bisnis sebelum di-submit kembali.

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"time"
)

// PurchaseOptimistic menggunakan kolom version dan retry terbatas saat terjadi konflik
func PurchaseOptimistic(ctx context.Context, db *sql.DB, tierID string, qty int, maxRetries int) error {
	for attempt := 1; attempt <= maxRetries; attempt++ {
		// 1. Baca stok dan versi saat ini tanpa mengunci baris
		var currentStock, currentVersion int
		err := db.QueryRowContext(ctx, `
			SELECT stock, version
			FROM ticket_tiers
			WHERE id = $1
		`, tierID).Scan(&currentStock, &currentVersion)
		if err != nil {
			return fmt.Errorf("gagal membaca data tiket: %w", err)
		}

		if currentStock < qty {
			return ErrOutOfStock
		}

		// 2. Update hanya jika version belum berubah oleh transaksi lain
		res, err := db.ExecContext(ctx, `
			UPDATE ticket_tiers
			SET stock = stock - $1,
			    version = version + 1
			WHERE id = $2
			  AND version = $3
			  AND stock >= $1
		`, qty, tierID, currentVersion)
		if err != nil {
			return fmt.Errorf("gagal mengeksekusi optimistic update: %w", err)
		}

		affected, err := res.RowsAffected()
		if err != nil {
			return err
		}

		// 3. Jika 1 baris terpengaruh, transaksi menang dan selesai!
		if affected == 1 {
			return nil
		}

		// 4. Jika affected == 0, terjadi konflik versi -> tunggu singkat lalu retry
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(time.Duration(attempt*15) * time.Millisecond):
		}
	}

	return ErrConflict
}
```

### 3. Atomic Conditional Update (Single-Statement Guarded Update) di Go

Pilihan tercepat dan paling bersih untuk pemotongan stok, saldo, atau kuota numerik sederhana karena hanya membutuhkan **1 kali roundtrip ke database** tanpa menahan transaksi terbuka.

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
)

// PurchaseAtomic menggabungkan pengecekan stok dan pengurangan dalam 1 statement SQL atomik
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
		// Tidak ada baris yang memenuhi syarat (tier tidak ditemukan atau stock < qty)
		return 0, ErrOutOfStock
	}
	if err != nil {
		return 0, fmt.Errorf("gagal mengeksekusi atomic update: %w", err)
	}

	return remainingStock, nil
}
```

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Matriks Perbandingan 3 Strategi

| Aspek | Pessimistic (`SELECT ... FOR UPDATE`) | Optimistic Locking (`version`) | Atomic Conditional Update |
| :--- | :--- | :--- | :--- |
| **Mekanisme Utama** | Mengunci baris eksklusif hingga `COMMIT` | Memeriksa `version` saat `UPDATE` + retry | Validasi syarat & mutasi dalam 1 `UPDATE` |
| **Jumlah Roundtrip DB** | Tinggi (`BEGIN`, `SELECT`, `UPDATE`, `COMMIT`) | Sedang-Tinggi (`SELECT` + `UPDATE` x jumlah retry) | Paling Rendah (**1 statement SQL**) |
| **Perilaku Saat Kontensi Tinggi** | Request antre (*lock wait*), koneksi cepat penuh | Banyak konflik (`RowsAffected == 0`) & *retry storm* | Paling cepat; durasi lock internal sangat singkat |
| **Kompleksitas Alur Bisnis** | Mendukung logika multi-step & multi-tabel dalam 1 TX | Cocok untuk validasi di aplikasi / form edit | Terbatas pada ekspresi kondisi yang bisa ditulis di SQL |
| **Risiko Deadlock** | Tinggi jika mengunci banyak baris dengan urutan beda | Sangat rendah (tidak menahan row lock panjang) | Sangat rendah untuk pembaruan baris tunggal |

### Kelebihan
- **Pessimistic Locking (`SELECT ... FOR UPDATE`)**: Menjamin eksekusi serial yang deterministik tanpa perlu logika retry di aplikasi; sangat andal untuk transaksi multi-tabel yang saling bergantung.
- **Optimistic Locking**: Tidak memblokir koneksi database selama komputasi aplikasi berjalan; sangat cocok untuk skenario *read-heavy* dengan tingkat bentrokan rendah (misalnya update profil atau edit dokumen).
- **Atomic Conditional Update**: Latensi paling rendah, kode paling ringkas, bebas *idle-in-transaction*, dan throughput tertinggi untuk pengurangan stok/kuota sederhana.

### Kekurangan
- **Pessimistic Locking (`SELECT ... FOR UPDATE`)**: Pada kontensi ekstrem (ribuan request pada 1 baris tiket populer), antrean kunci dapat menghabiskan seluruh *connection pool* dan memicu *deadlock*.
- **Optimistic Locking**: Pada *war* tiket berkecepatan tinggi, mayoritas request gagal mencocokkan `version` dan berulang kali melakukan retry, membebani CPU database dengan query sia-sia (*livelock* / *retry storm*).
- **Atomic Conditional Update**: Tidak cocok jika keputusan mutasi memerlukan pembacaan data kompleks, perhitungan bertahap di Go, atau koordinasi lintas beberapa tabel sebelum menentukan nilai akhir.

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Gunakan Atomic Conditional Update** sebagai pilihan utama (*default*) untuk operasi pengurangan stok tiket, kuota kupon, atau saldo sederhana yang syaratnya bisa diekspresikan langsung di klausa `WHERE`.
- **Gunakan Optimistic Locking** untuk entitas dengan kontensi rendah–menengah di mana konflik jarang terjadi (misalnya pembaruan status pesanan oleh admin, pengeditan keranjang belanja, atau perubahan profil pengguna).
- **Gunakan Pessimistic Locking (`SELECT ... FOR UPDATE`)** ketika transaksi memiliki beberapa langkah bisnis kritis dalam satu transaksi database (misalnya cek kuota maks per user + kurangi stok beberapa kategori tiket sekaligus + insert invoice) dan tingkat kontensi pada baris tertentu terukur.

### Kapan Jangan Pakai
- **Jangan gunakan `SELECT ... FOR UPDATE`** sambil memanggil API eksternal (Payment Gateway, pengiriman email, atau HTTP call ke microservice lain) di dalam transaksi yang sama—koneksi database akan disandera ratusan milidetik hingga detik.
- **Jangan gunakan Optimistic Locking** pada *hotspot row* berkecepatan sangat tinggi (seperti 1 baris stok tiket konser yang diperebutkan ribuan user per detik), karena rasio gagal dan pengulangan (*retry*) akan melonjak drastis.
- **Jangan mengandalkan DB Concurrency Control sendirian sebagai peredam banjir trafik ekstrem**: Untuk lonjakan puluhan ribu RPS pada satu kursi/item, padukan dengan **[Distributed Locking (Redis)](../../resilience-and-fault-tolerance/distributed-locking/README.md)** atau mekanisme antrean di lapisan depan agar 99% request kontensi ditolak cepat (*fail-fast*) di memori sebelum menyentuh database, sementara database concurrency control tetap aktif sebagai penjaga integritas akhir (*defense in depth*).

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

- **`db_row_lock_wait_duration_seconds` (Histogram)**: Mengukur berapa lama query `SELECT ... FOR UPDATE` tertahan menunggu kunci baris dilepas oleh transaksi lain. Lonjakan p95/p99 menandakan *hot-row contention* atau transaksi terlalu lama.
- **`db_optimistic_lock_conflicts_total` (Counter)**: Menghitung berapa kali `UPDATE ... WHERE version = $2` menghasilkan `RowsAffected == 0`. Jika rasio konflik melebihi 20–30%, baris tersebut terlalu panas untuk Optimistic Locking.
- **`db_atomic_stock_rejected_total` (Counter)**: Mencatat jumlah permintaan pembelian yang ditolak secara bersih oleh klausa `WHERE stock >= $1` saat stok habis (indikator normal saat tiket *sold out*).
- **`pg_stat_activity` Waiting on `Lock` / `tuple` (Gauge)**: Jumlah koneksi aktif PostgreSQL yang sedang terblokir menunggu *row-level lock*. Jika mendekati batas maksimal connection pool (misalnya > 70% dari `max_connections`), layanan berisiko mengalami *cascading timeout*.

## 9. Studi Kasus Industri Nyata

### Mengatasi Overselling dan Lock Contention pada Penjualan 50.000 Tiket Konser Stadion

- **Tantangan Rekayasa Riil (The Problem)**:
  Sebuah platform ticketing konser mengoperasikan 30 pod Go di Kubernetes yang terhubung ke cluster PostgreSQL (batas 300 koneksi via PgBouncer). Saat penjualan 50.000 tiket untuk 4 kategori tribun dibuka serentak oleh 120.000 pengguna, kode lama membaca stok dengan `SELECT stock`, memvalidasi di memori Go, lalu menjalankan `UPDATE`. Pada uji coba pertama, terjadi **overselling sebanyak 612 tiket** akibat *Lost Update*. Tim kemudian langsung mengganti semua query dengan `SELECT ... FOR UPDATE` di dalam transaksi yang sekaligus membuat invoice dan memanggil layanan verifikasi pembayaran internal (rata-rata 350ms per transaksi). Hasilnya justru fatal: 300 slot koneksi PostgreSQL penuh terblokir dalam 4 detik karena ribuan request mengantre pada 4 baris `ticket_tiers` yang sama, memicu *504 Gateway Timeout* massal.

- **Implementasi Solusi Industri (The Architectural Solution)**:
  1. **Pemotongan Stok via Atomic Conditional Update**: Untuk pembelian kategori tunggal (*General Admission*), transaksi panjang diganti menjadi 1 statement atomik `UPDATE ticket_tiers SET stock = stock - $1 WHERE id = $2 AND stock >= $1 RETURNING stock` dilengkapi `CHECK (stock >= 0)` di skema tabel. Durasi penahanan kunci turun dari 350ms menjadi < 1.5ms.
  2. **Pessimistic Locking Terisolasi untuk Paket Bundling**: Khusus pesanan multi-kategori (VIP + Merchandise) yang harus sukses atau gagal bersamaan, tetap digunakan `SELECT ... FOR UPDATE` dengan urutan kunci terurut (`ORDER BY id ASC`) untuk mencegah deadlock, serta seluruh panggilan HTTP eksternal dikeluarkan sepenuhnya dari blok transaksi database.
  3. **Pertahanan Berlapis dengan Redis di Lapisan Depan**: Permintaan berlebih disaring terlebih dahulu di lapisan edge/Redis (rate limit & distributed lock untuk kursi bernomor), sehingga PostgreSQL hanya menerima trafik yang valid sementara Atomic Update menjamin stok tidak pernah minus.

- **Dampak & Hasil Sistem (The Engineering Outcome)**:
  - Kasus overselling turun dari 612 tiket menjadi **0 kasus** pada penjualan penuh 50.000 tiket yang habis terjual dalam 6 menit.
  - Latensi p99 endpoint pemesanan anjlok dari **4.200ms (timeout)** menjadi **38ms**.
  - Utilisasi connection pool PostgreSQL tetap stabil di bawah **35%** sepanjang puncak trafik tanpa satu pun kejadian *deadlock* atau *connection exhaustion*.

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Menahan `SELECT ... FOR UPDATE` Sambil Memanggil API Eksternal**: Menjalankan HTTP call ke Payment Gateway atau mengirim email notifikasi di dalam transaksi yang masih memegang *row lock*. Jika API eksternal lambat 5 detik, seluruh transaksi lain pada baris tiket yang sama ikut membeku 5 detik hingga connection pool habis.  
   *Solusi*: Selesaikan mutasi database secepat mungkin lalu `COMMIT`; panggil layanan eksternal di luar transaksi (atau lewat background worker / message queue).
2. **Deadlock Akibat Urutan Penguncian Berbeda**: Transaksi A mengunci `tier-1` lalu mencoba mengunci `tier-2` dengan `SELECT ... FOR UPDATE`, sementara di saat sama Transaksi B mengunci `tier-2` lalu meminta `tier-1`. Keduanya saling menunggu selamanya hingga PostgreSQL mematikan salah satunya dengan error `deadlock detected`.  
   *Solusi*: Selalu kunci beberapa baris dalam urutan deterministik yang sama (misalnya urutkan daftar ID secara *ascending* sebelum query).
3. **Lupa Menyetel `lock_timeout` dan `statement_timeout`**: Tanpa batas waktu tunggu kunci, satu transaksi yang macet (*idle in transaction*) dapat menyandera ratusan goroutine Go yang mengantre di belakangnya.  
   *Solusi*: Selalu pasang `context.WithTimeout` di Go dan atur `SET LOCAL lock_timeout = '2s'` pada transaksi kritis.
4. **Optimistic Locking Tanpa Batas Retry atau Lupa Mengecek `RowsAffected()`**: Melakukan loop retry tak terbatas (`for {}`) saat terjadi konflik massal akan memicu *retry storm* yang melumpuhkan CPU database. Sebaliknya, lupa memeriksa `res.RowsAffected()` membuat aplikasi mengira pembaruan sukses padahal 0 baris yang berubah!  
   *Solusi*: Selalu batasi `maxRetries` (misalnya 3–5 kali dengan jeda singkat/jitter) dan selalu verifikasi `RowsAffected() == 1`.

## 11. Rangkuman Singkat

1. **Pilih Pola Sesuai Pola Akses & Kontensi**: Gunakan **Atomic Conditional Update** sebagai standar utama pemotongan stok/kuota sederhana, **Optimistic Locking (`version`)** untuk kontensi rendah–menengah, dan **Pessimistic Locking (`SELECT ... FOR UPDATE`)** untuk transaksi multi-langkah yang membutuhkan konsistensi serial ketat.
2. **Jangan Pernah Melakukan I/O Eksternal di Dalam Row Lock**: Jaga transaksi `SELECT ... FOR UPDATE` sesingkat mungkin (hitungan milidetik) dan pindahkan panggilan HTTP/Payment Gateway ke luar blok transaksi.
3. **Selalu Verifikasi `RowsAffected()` dan Batasi Retry**: Baik pada Optimistic Locking maupun Atomic Conditional Update, hasil `0 rows affected` adalah sinyal konflik atau stok habis yang wajib ditangani secara eksplisit dengan batas retry yang aman.
4. **Pertahanan Berlapis (*Defense in Depth*)**: Redis Distributed Locking melindungi database dari banjir trafik di pintu depan, tetapi **Database Concurrency Control** (ditambah `CHECK (stock >= 0)`) adalah jaminan mutlak agar data tidak pernah korup atau *oversold*.
