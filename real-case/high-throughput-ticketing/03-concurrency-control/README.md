# 03. Concurrency Control & Race Condition pada Ticketing System

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada pembukaan penjualan **5.000 tiket konser** untuk **100.000 pengguna konkuren**, kategori tiket **VIP-FRONT** tinggal menyisakan **1 tiket terakhir** (`available_stock = 1`) di tabel PostgreSQL `ticket_tiers`. Pada milidetik yang sama, 50 pengguna dari berbagai pod API Go menekan tombol **"Pesan Tiket"** secara bersamaan untuk memesan `quantity = 1`.

Jika kode backend menggunakan pola baca-cek-tulis (*Read-Modify-Write*) naif tanpa kendali konkurensi:

```sql
-- 1. Baca stok saat ini
SELECT available_stock FROM ticket_tiers WHERE id = $1;

-- 2. Validasi di memori Go:
--    if availableStock < qty { return ErrOutOfStock }
--    newStock := availableStock - qty  --> 1 - 1 = 0

-- 3. Tulis nilai baru dan buat reservasi
UPDATE ticket_tiers SET available_stock = $1, updated_at = NOW() WHERE id = $2;
INSERT INTO reservations (event_id, tier_id, user_id, quantity, status) VALUES (...);
```

Yang terjadi di sistem produksi dalam hitungan milidetik:
- 18 request membaca snapshot yang identik (`available_stock = 1`) secara serentak sebelum satu pun transaksi sempat melakukan `COMMIT`.
- Ke-18 goroutine Go menghitung `newStock = 1 - 1 = 0`, lalu sama-sama mengeksekusi `UPDATE ticket_tiers SET available_stock = 0`.
- Bahkan constraint `CHECK (available_stock >= 0)` **tidak mampu menghentikan bug ini** pada kode naif di atas, karena nilai yang ditulis ulang setiap transaksi adalah `0` (bukan `-1`). Setiap transaksi saling menimpa (**Lost Update**) dan tetap mengeksekusi `INSERT INTO reservations`.
- Hasil akhirnya fatal: kolom `available_stock` tercatat `0`, namun tabel `reservations` memiliki **18 reservasi aktif** untuk 1 tiket fisik (**Overselling**).

**Solusi dengan Concurrency Control:**
Menjadikan transaksi ACID PostgreSQL dan mekanisme kendali konkurensi—**Atomic Conditional Update**, **Pessimistic Locking (`SELECT ... FOR UPDATE`)**, atau **Optimistic Locking (`version` CAS)**—sebagai penjaga integritas data yang ketat sehingga pada perebutan 1 tiket terakhir oleh 50 pengguna sekaligus, **tepat 1 pengguna menang** dan 49 pengguna lainnya menerima penolakan bersih `ErrOutOfStock`.

---

## 2. Apa Itu dan Buat Apa?

Untuk merancang sistem ticketing yang bebas overselling, ada beberapa fondasi inti yang wajib dipahami secara presisi:

### A. Concurrency vs Race Condition
- **Concurrency** adalah kemampuan sistem menangani banyak permintaan atau transaksi yang dieksekusi dalam rentang waktu tumpang-tindih (*overlapping*), baik melalui ribuan goroutine di satu pod Go maupun puluhan pod di balik Load Balancer.
- **Race Condition** adalah cacat logika ketika kebenaran hasil akhir bergantung pada urutan penjadwalan (*interleaving*) eksekusi yang tidak deterministik antar proses/transaksi yang mengakses data bersama (*shared mutable state*) seperti `available_stock`.

### B. Lost Update dan Overselling
- **Lost Update** terjadi ketika Transaksi A dan Transaksi B sama-sama membaca nilai awal yang sama (`available_stock = 10`), memodifikasinya di memori masing-masing, lalu menulis balik ke database. Pembaruan transaksi pertama tertimpa (*overwritten*) oleh transaksi kedua sehingga mutasi pertama lenyap tanpa jejak.
- **Overselling** adalah dampak bisnis langsung dari *race condition* dan *lost update* pada sistem inventori/ticketing: jumlah tiket yang ter-reservasi atau terjual (`SUM(quantity)` pada `reservations` / `orders`) melebihi kapasitas fisik `total_stock`.

### C. Database Transaction (ACID)
Transaksi basis data membungkus beberapa operasi SQL (misalnya memotong `ticket_tiers.available_stock`, menyisipkan baris ke `reservations`, dan nanti membuat `orders`) menjadi satu unit kerja tunggal dengan jaminan **ACID**:
1. **Atomicity (*All-or-Nothing*)**: Seluruh perintah dalam transaksi berhasil bersama (`COMMIT`) atau dibatalkan seluruhnya (`ROLLBACK`). Tidak boleh ada stok terpotong tanpa baris `reservations`, atau baris `reservations` tercipta sementara stok gagal dikurangi.
2. **Consistency**: Setiap transaksi memindahkan database dari satu state valid ke state valid lain yang mematuhi seluruh constraint (`CHECK (available_stock >= 0)`, `FOREIGN KEY`, `UNIQUE`).
3. **Isolation**: Transaksi yang berjalan bersamaan tidak boleh saling merusak hasil antara (*intermediate state*) sesuai tingkat isolasi (*isolation level*) yang dipilih.
4. **Durability**: Begitu `COMMIT` sukses dan ditulis ke Write-Ahead Log (WAL) PostgreSQL, reservasi tiket tidak hilang meski server crash sedetik kemudian.

### D. Dirty Read dan SQL Transaction Isolation Levels
**Dirty Read** adalah anomali ketika Transaksi B dapat membaca perubahan data yang dibuat Transaksi A **sebelum Transaksi A melakukan `COMMIT`**. Jika Transaksi A kemudian melakukan `ROLLBACK` (misalnya gagal validasi), Transaksi B telah mengambil keputusan bisnis berdasarkan data "hantu" yang tidak pernah eksis.

Standar SQL mendefinisikan 4 *isolation level* utama:

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Perilaku di PostgreSQL |
| :--- | :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Mungkin (di standar SQL) | Mungkin | Mungkin | **PostgreSQL tidak mendukung Dirty Read**: level ini secara internal diperlakukan sama persis dengan `Read Committed`. |
| **Read Committed** *(Default PostgreSQL)* | Tidak terjadi | Mungkin | Mungkin | Setiap statement `SELECT` melihat snapshot terbaru yang sudah di-`COMMIT` saat statement dimulai. **Masih rentan Lost Update** jika memakai pola `SELECT` lalu `UPDATE` tanpa lock! |
| **Repeatable Read** | Tidak terjadi | Tidak terjadi | Tidak terjadi (implementasi Snapshot Isolation PostgreSQL) | Transaksi melihat satu snapshot konsisten sejak query pertama. Jika dua transaksi mengubah baris yang sama, PostgreSQL menggagalkan salah satunya dengan error `40001` (*could not serialize access due to concurrent update*). |
| **Serializable** | Tidak terjadi | Tidak terjadi | Tidak terjadi | Tingkat isolasi tertinggi (Serializable Snapshot Isolation / SSI). Mencegah seluruh anomali termasuk *write skew*, namun berbiaya overhead lebih tinggi dan mewajibkan mekanisme retry atas error `40001`. |

> **Poin Penting PostgreSQL:** Karena *default* PostgreSQL adalah `Read Committed`, sekadar membungkus `SELECT` diikuti `UPDATE` ke dalam `BEGIN ... COMMIT` **TIDAK mencegah Lost Update dan Overselling**. Anda tetap wajib menggunakan **Row-Level Locking**, **Optimistic Locking**, atau **Atomic Conditional Update**.

### E. Empat Mekanisme Kendali Konkurensi Inti
1. **PostgreSQL Row-Level Locking & Pessimistic Locking (`SELECT ... FOR UPDATE`)**: Mengunci baris `ticket_tiers` secara eksklusif sejak dibaca hingga transaksi selesai (`COMMIT`/`ROLLBACK`). Transaksi lain pada baris yang sama dipaksa menunggu antre.
2. **Optimistic Locking (`version` Column CAS + Bounded Retry)**: Tidak mengunci baris saat membaca; menyertakan syarat `WHERE id = $2 AND version = $3` saat `UPDATE` dan menaikkan `version = version + 1`. Jika `RowsAffected == 0`, aplikasi mendeteksi konflik dan melakukan *retry* terbatas.
3. **Atomic Operations (Atomic Conditional Update)**: Menggabungkan cek syarat dan pengurangan stok ke dalam 1 perintah `UPDATE` atomik (`WHERE id = $2 AND available_stock >= $1 RETURNING available_stock`).
4. **Deadlock Prevention**: Mencegah kondisi saling menunggu melingkar antar dua transaksi yang mengunci banyak baris dengan urutan berbeda, melalui pengurutan kunci deterministik (*consistent lock ordering*), batas waktu kunci (`lock_timeout`), dan durasi transaksi yang sangat singkat.

> Untuk referensi mendalam konsep umum di luar konteks studi kasus ticketing, baca juga materi fondasi [Database Concurrency Control](../../../performance-and-data/database-concurrency-control/README.md) dan [Distributed Locking](../../../resilience-and-fault-tolerance/distributed-locking/README.md).

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Pada trafik ekstrem **100.000 pengguna memperebutkan 5.000 tiket**:

1. **Zero Tolerance terhadap Overselling**: Menjual 5.012 tiket untuk 5.000 kursi fisik bukan sekadar bug kecil—ini memicu kerugian finansial (refund massal + kompensasi), krisis reputasi promotor, hingga sanksi regulasi perlindungan konsumen.
2. **Stateless API Scale-Out Membuat Mutex Lokal Tidak Berguna**: `sync.Mutex` di memori Golang hanya menyinkronkan goroutine di dalam **1 pod/container**. Ketika backend di-scale menjadi 20 pod Go, hanya mekanisme koordinasi terpusat (seperti PostgreSQL concurrency control dan Redis lock) yang dapat menyinkronkan akses lintas pod.
3. **Database adalah *Source of Truth* Terakhir (*Defense in Depth*)**: Sekalipun Bab 04 & 05 menempatkan Redis atomic counter dan virtual waiting room di garis depan untuk menahan lonjakan 100.000 user, Redis bersifat *in-memory* dan dapat mengalami *failover* atau desinkronisasi cache. PostgreSQL concurrency control ditambah `CHECK (available_stock >= 0)` adalah garis pertahanan akhir yang menjamin integritas inventori tetap 100% mutlak.
4. **Menghindari Connection Pool Collapse**: Pada *hot row* seperti 1 baris `ticket_tiers`, salah memilih mekanisme lock (misalnya menahan `SELECT ... FOR UPDATE` terlalu lama) dapat menghabiskan seluruh koneksi PgBouncer/PostgreSQL dalam hitungan detik. Memahami trade-off Atomic Update vs Pessimistic vs Optimistic memungkinkan kita menjaga latensi p99 tetap rendah sekaligus bebas overselling.

---

## 4. Cara Kerjanya

### A. Anatomi Race Condition & Lost Update (Kode Naif pada 1 Tiket Terakhir)

```
Waktu   User A (Pod 1)                       User B (Pod 2)                       DB ticket_tiers
-----   ----------------------------------   ----------------------------------   ------------------
 t1     BEGIN                                BEGIN                                available_stock=1
 t2     SELECT available_stock -> 1                                               available_stock=1
 t3                                          SELECT available_stock -> 1          available_stock=1
 t4     Cek di Go: 1 >= 1 (LOLOS)            Cek di Go: 1 >= 1 (LOLOS)            available_stock=1
 t5     UPDATE SET available_stock = 0                                            available_stock=0
 t6     INSERT INTO reservations (User A)                                         [Resv A dibuat]
 t7     COMMIT                                                                    available_stock=0
 t8                                          UPDATE SET available_stock = 0       available_stock=0  <-- LOST UPDATE!
 t9                                          INSERT INTO reservations (User B)    [Resv B dibuat!]
 t10                                         COMMIT                               OVERSELLING (2 > 1)!
```

### B. Pessimistic Locking (`SELECT ... FOR UPDATE`)

```
Waktu   User A (Pod 1)                       User B (Pod 2)                       DB Row Lock (Tier 1)
-----   ----------------------------------   ----------------------------------   -----------------------
 t1     BEGIN; SET LOCAL lock_timeout='2s'   BEGIN; SET LOCAL lock_timeout='2s'   [UNLOCKED]
 t2     SELECT available_stock ... FOR UPDATE                                     [LOCKED by User A]
 t3                                          SELECT available_stock ... FOR UPDATE[BLOCKED waiting A...]
 t4     available_stock = 1 >= 1 (LOLOS)                  |                       [LOCKED by User A]
 t5     UPDATE available_stock = 0                        |                       [LOCKED by User A]
 t6     INSERT INTO reservations (User A)                 |                       [LOCKED by User A]
 t7     COMMIT                                            v                       [UNLOCKED -> User B]
 t8                                          [Row Lock DIPEROLEH!]                [LOCKED by User B]
 t9                                          available_stock = 0 < 1 (GAGAL!)     [LOCKED by User B]
 t10                                         ROLLBACK -> return ErrOutOfStock     [UNLOCKED]
```

### C. Optimistic Locking (`version` CAS + Bounded Retry)

```
Waktu   User A (Pod 1)                       User B (Pod 2)                       DB ticket_tiers
-----   ----------------------------------   ----------------------------------   -------------------------
 t1     SELECT available_stock, version      SELECT available_stock, version      stock=1, version=42
        -> (1, 42)                           -> (1, 42)
 t2     UPDATE SET available_stock=stock-1,                                       stock=0, version=43
               version=version+1
        WHERE id=$2 AND version=42
          AND available_stock >= 1
        --> RowsAffected = 1 (MENANG!)
 t3                                          UPDATE SET available_stock=stock-1,  stock=0, version=43
                                                    version=version+1
                                             WHERE id=$2 AND version=42
                                               AND available_stock >= 1
                                             --> RowsAffected = 0 (KONFLIK!)
 t4                                          Retry attempt 2: SELECT -> (0, 43)   stock=0, version=43
                                             available_stock < 1 -> ErrOutOfStock
```

### D. Atomic Conditional Update (Single Statement)

```
User A (qty=1)                    User B (qty=1)
      |                                 |
      v                                 v
+-----------------------------------------------------------------------------+
| PostgreSQL Engine (Internal Exclusive Tuple Lock Selama Eksekusi Statement) |
|                                                                             |
|  UPDATE ticket_tiers                                                        |
|  SET available_stock = available_stock - $1, updated_at = NOW()             |
|  WHERE id = $2 AND available_stock >= $1                                    |
|  RETURNING available_stock;                                                 |
|                                                                             |
|  1. User A mengevaluasi baris: available_stock=1 >= 1 -> menjadi 0 (1 row)  |
|  2. User B mengevaluasi versi terbaru: available_stock=0 >= 1 -> FALSE      |
|     --> 0 rows returned (sql.ErrNoRows) -> aplikasi langsung ROLLBACK       |
|         dan mengembalikan ErrOutOfStock!                                    |
+-----------------------------------------------------------------------------+
```

### E. Anatomi Deadlock & Pencegahan dengan Consistent Lock Ordering

```
SKENARIO DEADLOCK (Urutan Lock Berbeda):
  Transaksi A (beli Tier-1 + Tier-2)         Transaksi B (beli Tier-2 + Tier-1)
  ----------------------------------         ----------------------------------
  1. LOCK Tier-1  [OK]                       1. LOCK Tier-2  [OK]
  2. Minta Tier-2 [MENUNGGU B...]            2. Minta Tier-1 [MENUNGGU A...]
              \                                    /
               +--------> SALING TUNGGU! <--------+
               PostgreSQL deadlock detector membatalkan
               salah satu transaksi (SQLSTATE 40P01)

SOLUSI (Consistent Lock Ordering - Urutkan ID Ascending):
  Transaksi A: sort([Tier-1, Tier-2]) -> LOCK Tier-1 lalu Tier-2
  Transaksi B: sort([Tier-2, Tier-1]) -> LOCK Tier-1 lalu Tier-2
  Hasil: Transaksi B menunggu di Tier-1 sampai A COMMIT -> SIKLUS MUSTAHIL TERJADI!
```

---

## 5. Cuplikan Logika Inti

Seluruh contoh di bawah menggunakan skema kanonik PostgreSQL sistem ticketing:

```sql
CREATE TABLE ticket_tiers (
    id              UUID PRIMARY KEY,
    event_id        UUID NOT NULL,
    name            TEXT NOT NULL,
    price_cents     BIGINT NOT NULL CHECK (price_cents >= 0),
    total_stock     INT NOT NULL CHECK (total_stock >= 0),
    available_stock INT NOT NULL CHECK (available_stock >= 0),
    version         INT NOT NULL DEFAULT 1,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE reservations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id   UUID NOT NULL,
    tier_id    UUID NOT NULL REFERENCES ticket_tiers(id),
    user_id    UUID NOT NULL,
    quantity   INT NOT NULL CHECK (quantity > 0),
    status     TEXT NOT NULL CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '10 minutes'),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID NOT NULL,
    total_cents     BIGINT NOT NULL CHECK (total_cents >= 0),
    status          TEXT NOT NULL,
    idempotency_key TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, idempotency_key)
);
```

**Penjelasan Skema SQL:**
1. `ticket_tiers` menyimpan `available_stock` dengan `CHECK (available_stock >= 0)` sebagai jaring pengaman level tabel, serta kolom `version` untuk mendukung Optimistic Locking.
2. `reservations` mencatat pemesanan sementara berdurasi 10 menit (`expires_at = NOW() + INTERVAL '10 minutes'`) dengan status `ACTIVE` sebelum pembeli melunasi pembayaran dan membentuk baris di `orders`.
3. `orders` mengunci relasi 1-ke-1 terhadap reservasi (`UNIQUE (reservation_id)`) dan mencegah duplikasi pembayaran (`UNIQUE (user_id, idempotency_key)`), yang akan dibahas mendalam di Bab 08.

### 1. Kode Naif yang Rentan Race Condition (Anti-Pattern)

```go
package ticketing

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"time"
)

var (
	ErrOutOfStock = errors.New("stok tiket habis")
	ErrConflict   = errors.New("konflik pembaruan konkuren, silakan coba lagi")
)

type ReserveInput struct {
	EventID  string
	TierID   string
	UserID   string
	Quantity int
}

// ReserveNaive adalah ANTI-PATTERN: rentan Lost Update dan Overselling!
func ReserveNaive(ctx context.Context, db *sql.DB, in ReserveInput) (string, error) {
	tx, err := db.BeginTx(ctx, nil) // Default PostgreSQL: Read Committed
	if err != nil {
		return "", fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Baca stok tanpa row lock
	var availableStock int
	err = tx.QueryRowContext(ctx, `
		SELECT available_stock
		FROM ticket_tiers
		WHERE id = $1
	`, in.TierID).Scan(&availableStock)
	if err != nil {
		return "", fmt.Errorf("select stock: %w", err)
	}

	if availableStock < in.Quantity {
		return "", ErrOutOfStock
	}

	// Simulasi jeda komputasi/validasi bisnis 5ms yang memperlebar jendela race condition
	time.Sleep(5 * time.Millisecond)

	// 2. Tulis nilai absolut hasil hitung memori Go -> menimpa transaksi lain (Lost Update!)
	newStock := availableStock - in.Quantity
	if _, err := tx.ExecContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = $1, updated_at = NOW()
		WHERE id = $2
	`, newStock, in.TierID); err != nil {
		return "", fmt.Errorf("update stock: %w", err)
	}

	// 3. Buat reservasi meskipun tiket sebenarnya sudah diambil transaksi lain
	var reservationID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		RETURNING id
	`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&reservationID)
	if err != nil {
		return "", fmt.Errorf("insert reservation: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return "", fmt.Errorf("commit: %w", err)
	}
	return reservationID, nil
}
```

**Penjelasan Cara Kerja & Cacat Kode Naif:**
1. `db.BeginTx(ctx, nil)` membuka transaksi dengan isolation level default PostgreSQL (`Read Committed`).
2. Banyak goroutine mengeksekusi `SELECT available_stock` pada saat yang sama dan semuanya melihat nilai `1`.
3. Karena semua goroutine lolos pengecekan `if availableStock < in.Quantity`, semuanya menghitung `newStock = 0` lalu menulis `SET available_stock = 0`.
4. PostgreSQL menerima semua `UPDATE` tersebut secara berurutan (masing-masing menimpa `0` dengan `0` tanpa melanggar `CHECK (available_stock >= 0)`), sehingga setiap goroutine berhasil mengeksekusi `INSERT INTO reservations` dan `COMMIT` -> **overselling terjadi**.

### 2. Solusi A: Pessimistic Locking (`SELECT ... FOR UPDATE`) + Pencegahan Deadlock

```go
package ticketing

import (
	"context"
	"database/sql"
	"fmt"
	"sort"
)

// ReservePessimistic mengunci baris tier secara eksklusif dengan lock_timeout
func ReservePessimistic(ctx context.Context, db *sql.DB, in ReserveInput) (string, error) {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return "", fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Batasi waktu tunggu lock agar antrean tidak menyandera connection pool
	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return "", fmt.Errorf("set lock_timeout: %w", err)
	}

	// 2. Kunci baris target secara eksklusif hingga COMMIT/ROLLBACK
	var availableStock int
	err = tx.QueryRowContext(ctx, `
		SELECT available_stock
		FROM ticket_tiers
		WHERE id = $1
		FOR UPDATE
	`, in.TierID).Scan(&availableStock)
	if err != nil {
		return "", fmt.Errorf("lock tier row: %w", err)
	}

	// 3. Validasi stok pada data yang pasti paling mutakhir
	if availableStock < in.Quantity {
		return "", ErrOutOfStock
	}

	// 4. Kurangi stok secara relatif di dalam lock
	if _, err := tx.ExecContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    updated_at = NOW()
		WHERE id = $2
	`, in.Quantity, in.TierID); err != nil {
		return "", fmt.Errorf("deduct stock: %w", err)
	}

	// 5. Simpan reservasi aktif berdurasi 10 menit secara atomik dalam transaksi yang sama
	var reservationID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		RETURNING id
	`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&reservationID)
	if err != nil {
		return "", fmt.Errorf("insert reservation: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return "", fmt.Errorf("commit: %w", err)
	}
	return reservationID, nil
}

// ReserveBundleConsistentOrdering mencegah deadlock saat mengunci beberapa tier sekaligus
func ReserveBundleConsistentOrdering(ctx context.Context, db *sql.DB, eventID, userID string, items map[string]int) error {
	// Urutkan semua tier ID secara deterministik (ascending) sebelum mengambil row lock
	tierIDs := make([]string, 0, len(items))
	for id := range items {
		tierIDs = append(tierIDs, id)
	}
	sort.Strings(tierIDs)

	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return fmt.Errorf("set lock_timeout: %w", err)
	}

	for _, tierID := range tierIDs {
		qty := items[tierID]
		var availableStock int
		if err := tx.QueryRowContext(ctx, `
			SELECT available_stock FROM ticket_tiers WHERE id = $1 FOR UPDATE
		`, tierID).Scan(&availableStock); err != nil {
			return fmt.Errorf("lock tier %s: %w", tierID, err)
		}
		if availableStock < qty {
			return ErrOutOfStock
		}
		if _, err := tx.ExecContext(ctx, `
			UPDATE ticket_tiers
			SET available_stock = available_stock - $1, updated_at = NOW()
			WHERE id = $2
		`, qty, tierID); err != nil {
			return fmt.Errorf("deduct tier %s: %w", tierID, err)
		}
		if _, err := tx.ExecContext(ctx, `
			INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
			VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		`, eventID, tierID, userID, qty); err != nil {
			return fmt.Errorf("insert reservation %s: %w", tierID, err)
		}
	}

	return tx.Commit()
}
```

**Penjelasan Cara Kerja Pessimistic Locking:**
1. `SET LOCAL lock_timeout = '2s'` berlaku khusus untuk transaksi aktif saat itu; jika baris terkunci lebih dari 2 detik, PostgreSQL segera menggagalkan query alih-alih menggantung koneksi selamanya.
2. `SELECT available_stock FROM ticket_tiers WHERE id = $1 FOR UPDATE` memasang *exclusive row-level lock* pada baris tier target. Transaksi konkuren kedua yang menyasar `id` sama otomatis menunggu hingga transaksi pertama `COMMIT` atau `ROLLBACK`.
3. Saat transaksi pertama selesai (`available_stock` menjadi `0`), transaksi kedua terbangun, langsung membaca nilai terbaru (`0`), masuk cabang `ErrOutOfStock`, dan menjalankan `defer tx.Rollback()`.
4. Pada `ReserveBundleConsistentOrdering`, pengurutan `sort.Strings(tierIDs)` menjamin semua transaksi mengunci banyak baris dalam urutan identik sehingga *circular wait* (deadlock) tidak mungkin terjadi.

### 3. Solusi B: Optimistic Locking (`version` CAS + Bounded Retry)

```go
package ticketing

import (
	"context"
	"database/sql"
	"fmt"
	"math/rand/v2"
	"time"
)

// ReserveOptimistic memakai Compare-And-Swap (CAS) kolom version dengan retry terbatas + jitter
func ReserveOptimistic(ctx context.Context, db *sql.DB, in ReserveInput, maxRetries int) (string, error) {
	for attempt := 1; attempt <= maxRetries; attempt++ {
		tx, err := db.BeginTx(ctx, nil)
		if err != nil {
			return "", fmt.Errorf("begin tx: %w", err)
		}

		// 1. Baca stok dan version saat ini tanpa mengunci baris
		var availableStock, version int
		err = tx.QueryRowContext(ctx, `
			SELECT available_stock, version
			FROM ticket_tiers
			WHERE id = $1
		`, in.TierID).Scan(&availableStock, &version)
		if err != nil {
			tx.Rollback()
			return "", fmt.Errorf("select tier: %w", err)
		}

		if availableStock < in.Quantity {
			tx.Rollback()
			return "", ErrOutOfStock
		}

		// 2. Compare-And-Swap: update hanya sah jika version belum berubah dan stok cukup
		res, err := tx.ExecContext(ctx, `
			UPDATE ticket_tiers
			SET available_stock = available_stock - $1,
			    version = version + 1,
			    updated_at = NOW()
			WHERE id = $2
			  AND version = $3
			  AND available_stock >= $1
		`, in.Quantity, in.TierID, version)
		if err != nil {
			tx.Rollback()
			return "", fmt.Errorf("optimistic update: %w", err)
		}

		affected, err := res.RowsAffected()
		if err != nil {
			tx.Rollback()
			return "", err
		}

		if affected == 1 {
			// Menang CAS -> catat reservasi dan commit secara atomik
			var reservationID string
			err = tx.QueryRowContext(ctx, `
				INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
				VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
				RETURNING id
			`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&reservationID)
			if err != nil {
				tx.Rollback()
				return "", fmt.Errorf("insert reservation: %w", err)
			}
			if err := tx.Commit(); err != nil {
				return "", fmt.Errorf("commit: %w", err)
			}
			return reservationID, nil
		}

		// affected == 0: versi sudah berubah oleh transaksi lain -> rollback & retry dengan jitter
		tx.Rollback()
		backoff := time.Duration(attempt*10+rand.IntN(15)) * time.Millisecond
		select {
		case <-ctx.Done():
			return "", ctx.Err()
		case <-time.After(backoff):
		}
	}

	return "", ErrConflict
}
```

**Penjelasan Cara Kerja Optimistic Locking:**
1. Pembacaan `SELECT available_stock, version` tidak mengambil *row lock*, sehingga beberapa transaksi bisa membaca baris bersamaan.
2. Saat `UPDATE`, klausa `WHERE id = $2 AND version = $3 AND available_stock >= $1` memastikan hanya **satu** transaksi dengan `version` tersebut yang berhasil mengubah baris dan menaikkan `version = version + 1`.
3. Transaksi yang kalah memperoleh `affected == 0`, langsung melakukan `tx.Rollback()`, menunggu *backoff* singkat dengan *random jitter* (untuk menghindari *retry storm* serentak), lalu membaca ulang state terbaru pada percobaan berikutnya hingga batas `maxRetries`.
4. Jika pada percobaan berikutnya stok sudah `0`, pengecekan `if availableStock < in.Quantity` segera mengembalikan `ErrOutOfStock` tanpa melakukan `UPDATE` sia-sia.

### 4. Solusi C: Atomic Conditional Update (Rekomendasi Utama untuk Pengurangan Stok)

```go
package ticketing

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
)

// ReserveAtomic memotong stok dalam 1 statement atomik + insert reservasi dalam TX super singkat
func ReserveAtomic(ctx context.Context, db *sql.DB, in ReserveInput) (string, int, error) {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return "", 0, fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// 1. Atomic conditional update: validasi stok + decrement dalam 1 statement tunggal
	var remainingStock int
	err = tx.QueryRowContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    version = version + 1,
		    updated_at = NOW()
		WHERE id = $2
		  AND available_stock >= $1
		RETURNING available_stock
	`, in.Quantity, in.TierID).Scan(&remainingStock)
	if errors.Is(err, sql.ErrNoRows) {
		// Tidak ada baris yang memenuhi (tier tidak ada atau available_stock < quantity)
		return "", 0, ErrOutOfStock
	}
	if err != nil {
		return "", 0, fmt.Errorf("atomic stock update: %w", err)
	}

	// 2. Buat baris reservasi aktif dalam transaksi atomik yang sama
	var reservationID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', NOW() + INTERVAL '10 minutes')
		RETURNING id
	`, in.EventID, in.TierID, in.UserID, in.Quantity).Scan(&reservationID)
	if err != nil {
		return "", 0, fmt.Errorf("insert reservation: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return "", 0, fmt.Errorf("commit: %w", err)
	}
	return reservationID, remainingStock, nil
}
```

**Penjelasan Cara Kerja Atomic Conditional Update:**
1. PostgreSQL mengeksekusi `UPDATE ticket_tiers SET available_stock = available_stock - $1 ... WHERE id = $2 AND available_stock >= $1 RETURNING available_stock` dengan mengambil *row-level lock* internal secara atomik tepat saat pernyataan dievaluasi.
2. Pada mode `Read Committed`, jika dua request `UPDATE` tiba bersamaan pada baris yang sama, request kedua menunggu request pertama `COMMIT`, lalu PostgreSQL otomatis **mengevaluasi ulang klausa `WHERE available_stock >= $1`** terhadap versi baris terbaru hasil commit request pertama (mekanisme *EvalPlanQual* di PostgreSQL).
3. Ketika request pertama menurunkan `available_stock` dari `1` ke `0`, evaluasi ulang untuk request kedua langsung bernilai `FALSE`, menghasilkan `sql.ErrNoRows` yang diterjemahkan bersih menjadi `ErrOutOfStock`.
4. Membungkus `UPDATE` dan `INSERT INTO reservations` dalam satu `tx` singkat menjamin Atomicity penuh: jika insert reservasi gagal, pengurangan stok otomatis dibatalkan oleh `defer tx.Rollback()`.

### 5. Simulasi Multi-User di Go: 50 Goroutine Memperebutkan 1 Tiket Terakhir

Program simulasi berikut menguji skenario perebutan **1 tiket terakhir** (`available_stock = 1`) oleh **50 pengguna secara serentak** menggunakan `sync.WaitGroup` dan kanal *barrier* (`startCh`) agar seluruh goroutine menembak PostgreSQL di milidetik yang sama:

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"log"
	"sync"
	"sync/atomic"
	"time"

	_ "github.com/lib/pq"
	"ticketing/internal/ticketing"
)

type reserveFunc func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error

func runLastTicketRace(db *sql.DB, label string, eventID, tierID string, users int, fn reserveFunc) {
	ctx := context.Background()

	// Reset stok menjadi tepat 1 tiket terakhir dan bersihkan reservasi simulasi sebelumnya
	if _, err := db.ExecContext(ctx, `DELETE FROM reservations WHERE tier_id = $1`, tierID); err != nil {
		log.Fatalf("[%s] reset reservations: %v", label, err)
	}
	if _, err := db.ExecContext(ctx, `
		UPDATE ticket_tiers SET available_stock = 1, version = 1, updated_at = NOW() WHERE id = $1
	`, tierID); err != nil {
		log.Fatalf("[%s] reset tier stock: %v", label, err)
	}

	var (
		wg         sync.WaitGroup
		startCh    = make(chan struct{})
		winners    atomic.Int64
		outOfStock atomic.Int64
		conflicts  atomic.Int64
		otherErrs  atomic.Int64
	)

	for i := 0; i < users; i++ {
		wg.Add(1)
		userID := fmt.Sprintf("00000000-0000-0000-0000-%012d", i+1)

		go func(uid string) {
			defer wg.Done()

			// Tunggu sinyal start bersama agar 50 goroutine benar-benar menembak serentak
			<-startCh

			reqCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
			defer cancel()

			err := fn(reqCtx, db, ticketing.ReserveInput{
				EventID:  eventID,
				TierID:   tierID,
				UserID:   uid,
				Quantity: 1,
			})
			switch {
			case err == nil:
				winners.Add(1)
			case errors.Is(err, ticketing.ErrOutOfStock):
				outOfStock.Add(1)
			case errors.Is(err, ticketing.ErrConflict):
				conflicts.Add(1)
			default:
				otherErrs.Add(1)
			}
		}(userID)
	}

	// Lepas seluruh 50 goroutine secara bersamaan
	close(startCh)
	wg.Wait()

	// Verifikasi keadaan aktual di PostgreSQL setelah seluruh goroutine selesai
	var finalStock, reservationCount int
	_ = db.QueryRowContext(ctx, `SELECT available_stock FROM ticket_tiers WHERE id = $1`, tierID).Scan(&finalStock)
	_ = db.QueryRowContext(ctx, `SELECT COUNT(*) FROM reservations WHERE tier_id = $1 AND status = 'ACTIVE'`, tierID).Scan(&reservationCount)

	fmt.Printf(
		"%-14s | pemenang=%2d | out_of_stock=%2d | conflict=%2d | err=%2d | db_stock=%d | db_reservations=%d\n",
		label, winners.Load(), outOfStock.Load(), conflicts.Load(), otherErrs.Load(), finalStock, reservationCount,
	)
}

func main() {
	db, err := sql.Open("postgres", "postgres://postgres:postgres@localhost:5432/ticketing?sslmode=disable")
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	// Buka koneksi paralel agar 50 goroutine benar-benar bersaing di PostgreSQL
	db.SetMaxOpenConns(50)
	db.SetMaxIdleConns(50)

	eventID := "11111111-1111-1111-1111-111111111111"
	tierID := "22222222-2222-2222-2222-222222222222"
	const concurrentUsers = 50

	runLastTicketRace(db, "NAIVE", eventID, tierID, concurrentUsers, func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error {
		_, err := ticketing.ReserveNaive(ctx, db, in)
		return err
	})

	runLastTicketRace(db, "PESSIMISTIC", eventID, tierID, concurrentUsers, func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error {
		_, err := ticketing.ReservePessimistic(ctx, db, in)
		return err
	})

	runLastTicketRace(db, "OPTIMISTIC", eventID, tierID, concurrentUsers, func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error {
		_, err := ticketing.ReserveOptimistic(ctx, db, in, 3)
		return err
	})

	runLastTicketRace(db, "ATOMIC", eventID, tierID, concurrentUsers, func(ctx context.Context, db *sql.DB, in ticketing.ReserveInput) error {
		_, _, err := ticketing.ReserveAtomic(ctx, db, in)
		return err
	})
}
```

**Contoh Pola Output Simulasi (untuk 50 Goroutine vs 1 Tiket Terakhir):**

```text
NAIVE          | pemenang=17 | out_of_stock=33 | conflict= 0 | err= 0 | db_stock=0 | db_reservations=17  <-- OVERSELLING!
PESSIMISTIC    | pemenang= 1 | out_of_stock=49 | conflict= 0 | err= 0 | db_stock=0 | db_reservations= 1  <-- AMAN!
OPTIMISTIC     | pemenang= 1 | out_of_stock=49 | conflict= 0 | err= 0 | db_stock=0 | db_reservations= 1  <-- AMAN!
ATOMIC         | pemenang= 1 | out_of_stock=49 | conflict= 0 | err= 0 | db_stock=0 | db_reservations= 1  <-- AMAN!
```

**Penjelasan Cara Kerja Kode Simulasi:**
1. **`close(startCh)` sebagai Starting Gate**: Semua 50 goroutine dibuat terlebih dahulu lalu berhenti pada `<-startCh`. Begitu `close(startCh)` dipanggil, seluruh 50 goroutine serentak mengeksekusi query ke PostgreSQL tanpa jeda penjadwalan loop `for`.
2. **`db.SetMaxOpenConns(50)`**: Sengaja mengizinkan hingga 50 koneksi paralel terbuka ke PostgreSQL agar kontensi konkuren benar-benar terjadi di mesin database (jika `MaxOpenConns=1`, database hanya melihat request serial satu per satu sehingga bug race condition tersembunyi saat testing lokal!).
3. **Counter Thread-Safe (`atomic.Int64`)**: Merekam jumlah pemenang, `ErrOutOfStock`, `ErrConflict`, dan error lain secara aman tanpa *data race* di sisi Go.
4. **Verifikasi Lintas-Tabel di Akhir**: Program tidak hanya percaya pada counter aplikasi, melainkan men-query langsung `ticket_tiers.available_stock` dan `COUNT(*) FROM reservations`. Pada `NAIVE`, angka `pemenang` selalu `> 1` (nilainya bervariasi tiap eksekusi karena sifat non-deterministik race condition), sedangkan pada `PESSIMISTIC`, `OPTIMISTIC`, dan `ATOMIC`, hasilnya selalu deterministik: **tepat 1 pemenang**, `49` ditolak, `db_stock = 0`, dan `db_reservations = 1`.

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Matriks Perbandingan Strategi Concurrency Control

| Aspek | Pessimistic (`SELECT ... FOR UPDATE`) | Optimistic (`version` CAS) | Atomic Conditional Update |
| :--- | :--- | :--- | :--- |
| **Mekanisme Kunci** | Row lock eksklusif dari `SELECT` hingga `COMMIT` | Tanpa lock saat baca; cek `version` saat `UPDATE` | Row lock internal sangat singkat hanya saat `UPDATE` |
| **Jumlah Query / Roundtrip** | Tinggi (`BEGIN`, `SET LOCAL`, `SELECT`, `UPDATE`, `INSERT`, `COMMIT`) | Sedang–Tinggi (`SELECT` + `UPDATE` dikali jumlah retry) | Paling Rendah (`UPDATE ... RETURNING` + `INSERT` dalam 1 TX singkat) |
| **Ketahanan di Flash Sale (Kontensi Ekstrem)** | Antrean kunci cepat menumpuk jika TX tidak super singkat | Rasio gagal tinggi -> *retry storm* pada hot row | **Terbaik** untuk pengurangan stok tier tunggal |
| **Kompleksitas Bisnis Multi-Tabel** | Sangat fleksibel (cek kuota per user, multi-tier bundle, dll.) | Cukup baik untuk read-modify-write konflik rendah | Terbatas pada syarat yang dapat ditulis di klausa `WHERE` |
| **Risiko Deadlock** | Ada jika mengunci beberapa baris tanpa urutan konsisten | Sangat rendah | Sangat rendah untuk baris tunggal |

### Kelebihan
- **Atomic Conditional Update**: Latensi terendah, durasi penahanan row lock sub-milidetik, bebas *retry loop*, dan sangat cocok untuk penjualan tiket *General Admission* berkecepatan tinggi.
- **Pessimistic Locking (`SELECT ... FOR UPDATE`)**: Menjamin eksekusi serial yang bersih tanpa perlu retry di sisi aplikasi, ideal untuk transaksi kompleks seperti pembelian paket bundling multi-tier atau validasi batas tiket per pengguna (`MAX 4 tickets per user`).
- **Optimistic Locking**: Tidak mengunci baris selama pembacaan/kalkulasi aplikasi; sangat efisien untuk mutasi berkonflik rendah seperti pembaruan metadata event oleh admin atau perubahan status pesanan.

### Kekurangan
- **Pessimistic Locking**: Rentan *lock wait queue* dan *connection pool exhaustion* apabila ribuan request menghantam 1 baris `ticket_tiers` yang sama secara bersamaan, serta berisiko *deadlock* bila urutan lock multi-baris tidak seragam.
- **Optimistic Locking**: Pada puncak flash sale 100.000 user, mayoritas transaksi kalah CAS dan melakukan retry berulang-ulang sehingga memboroskan CPU PostgreSQL.
- **Atomic Conditional Update**: Kurang ekspresif jika validasi memerlukan pembacaan banyak tabel terlebih dahulu sebelum memutuskan jumlah pengurangan stok.

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Gunakan Atomic Conditional Update** sebagai pilihan *default* saat mengurangi `ticket_tiers.available_stock` untuk kategori tiket tunggal (*General Admission* / *Festival*).
- **Gunakan Pessimistic Locking (`SELECT ... FOR UPDATE`)** saat transaksi harus membaca lalu memvalidasi beberapa kondisi lintas baris/tabel sekaligus—misalnya paket bundling beberapa kategori tiket (selalu dengan *consistent lock ordering*) atau pengecekan batas maksimal pembelian per user sebelum membuat reservasi.
- **Gunakan Optimistic Locking (`version` CAS)** pada entitas dengan kontensi rendah–menengah (dashboard admin penyelenggara event, pengeditan data profil pembeli, atau transisi status `reservations`/`orders` yang jarang bertabrakan).
- **Selalu pasang `CHECK (available_stock >= 0)`** pada definisi tabel `ticket_tiers` di semua strategi sebagai pengaman struktural terakhir.

### Kapan Jangan Pakai
- **Jangan pernah memakai pola naif `SELECT` lalu `UPDATE SET available_stock = $1`** dengan nilai absolut hasil perhitungan memori aplikasi, meskipun dibungkus `BEGIN ... COMMIT` di level `Read Committed`.
- **Jangan gunakan `SELECT ... FOR UPDATE` sambil memanggil layanan eksternal** (HTTP request ke Payment Gateway, pengiriman email tiket, atau panggilan gRPC lintas service) di dalam transaksi yang sama.
- **Jangan gunakan Optimistic Locking pada baris super panas (*hot row*)** seperti 1 tier tiket konser populer yang diserbu ribuan request per detik tanpa lapisan peredam di depan.
- **Jangan mengandalkan concurrency control database sendirian untuk menyerap 100.000 concurrent users**: Di Bab 04 dan Bab 05, kita akan menempatkan Redis atomic pre-check, rate limiter, dan virtual waiting room di depan PostgreSQL agar database hanya memproses permintaan yang lolos seleksi.

---

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Untuk memantau kesehatan kendali konkurensi PostgreSQL selama puncak penjualan tiket:

1. **`db_row_lock_wait_duration_seconds` (Histogram — p50, p95, p99)**: Durasi query tertahan menunggu *row-level lock* pada `ticket_tiers`. Lonjakan p99 di atas 100–200ms menandakan *hot-row contention* atau transaksi terlalu panjang.
2. **`pg_stat_database_deadlocks_total` (Counter)**: Jumlah deadlock yang terdeteksi dan dibatalkan PostgreSQL (SQLSTATE `40P01`). Idealnya selalu **0**; kemunculan > 0 menandakan adanya jalur kode yang mengunci beberapa baris dengan urutan tidak konsisten.
3. **`db_lock_timeout_errors_total` (Counter)**: Jumlah transaksi yang gagal akibat `SET LOCAL lock_timeout` terlampaui (SQLSTATE `55P03`). Membantu mendeteksi saturasi lock sebelum menjadi timeout massal di sisi pengguna.
4. **`db_optimistic_lock_conflicts_total` (Counter)**: Frekuensi `RowsAffected == 0` pada query Optimistic Locking. Jika rasio konflik melebihi 25–30%, baris tersebut perlu dipindahkan ke Atomic Conditional Update atau dilindungi antrean.
5. **`db_active_waiting_locks` (`pg_stat_activity` where `wait_event_type = 'Lock'`) (Gauge)**: Jumlah sesi aktif yang sedang diblokir menunggu lock. Alarm harus berbunyi sebelum melampaui 60–70% kapasitas connection pool.
6. **`ticketing_inventory_integrity_gap` (Gauge — Audit Periodik)**: Selisih `total_stock - available_stock - (SUM(active_reservations) + SUM(paid_tickets))`. Nilai selain `0` adalah sinyal darurat kebocoran stok atau overselling.

---

## 9. Studi Kasus Industri Nyata

### A. Insiden Overselling Akibat `Read Committed` + Nilai Absolut pada Penjualan Tiket Konser
- **Skenario Kegagalan**: Pada pembukaan penjualan 5.000 tiket konser (terbagi 4 tier), API pemesanan Go sudah membungkus `SELECT available_stock` -> hitung `newStock` di Go -> `UPDATE SET available_stock = $1` -> `INSERT INTO reservations` di dalam `db.BeginTx`. Tim berasumsi blok `BEGIN ... COMMIT` sudah menjamin isolasi penuh, ditambah tabel sudah punya `CHECK (available_stock >= 0)`.
- **Akar Masalah**: Di PostgreSQL (`Read Committed`), banyak transaksi membaca angka `available_stock = 1` secara paralel dan masing-masing menuliskan nilai absolut `0` (`>= 0`, lolos constraint!). Akibatnya terjadi *Lost Update* massal dan 43 pengguna mendapatkan reservasi terkonfirmasi untuk 1 tiket terakhir.
- **Perbaikan**: Mengganti pola Read-Modify-Write dengan **Atomic Conditional Update** (`SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1 RETURNING available_stock`) + `INSERT INTO reservations` di dalam transaksi berdurasi < 3ms. Overselling turun menjadi **0**.

### B. Deadlock Berantai pada Fitur Pembelian Paket Bundling Multi-Tier
- **Skenario Kegagalan**: Platform menambahkan fitur *checkout* keranjang multi-tier (misalnya 1 tiket `VIP-FRONT` + 1 tiket `SOUNDCHECK-ADDON` dalam satu transaksi `SELECT ... FOR UPDATE`). Request dikirim dalam bentuk JSON array sesuai urutan klik pengguna di frontend.
- **Akar Masalah**: Pengguna A mengklik `VIP-FRONT` lalu `SOUNDCHECK-ADDON`; Pengguna B mengklik `SOUNDCHECK-ADDON` lalu `VIP-FRONT`. Saat keduanya checkout bersamaan, PostgreSQL terus-menerus melempar error `deadlock detected (40P01)` dan tingkat error 500 melonjak saat flash sale.
- **Perbaikan**: Backend mengurutkan daftar `tier_id` secara *ascending* sebelum melakukan `SELECT ... FOR UPDATE` dan memasang `SET LOCAL lock_timeout = '2s'`. Insiden deadlock turun menjadi **0** secara permanen.

### C. Transaksi `FOR UPDATE` Menyandera Connection Pool Saat Payment Gateway Lambat
- **Skenario Kegagalan**: Developer memanggil API eksternal pembuatan *payment link* (rata-rata 400ms, sesekali 6 detik saat gateway padat) di dalam blok transaksi `SELECT ... FOR UPDATE` yang sedang mengunci baris `ticket_tiers`.
- **Akar Masalah**: Selama 6 detik tersebut, seluruh permintaan lain untuk tier tiket yang sama mengantre di belakang satu baris lock hingga 100% slot PgBouncer habis dan seluruh platform lumpuh (`504 Gateway Timeout`).
- **Perbaikan**: Memisahkan alur menjadi dua tahap: transaksi database sangat singkat hanya untuk memotong stok + membuat baris `reservations` (`ACTIVE`), lalu `COMMIT` segera; barulah panggilan Payment Gateway dijalankan di luar transaksi database (pola lengkap dibahas di Bab 07 & 08).

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Mengira `BEGIN ... COMMIT` Otomatis Mencegah Race Condition**:
   Pada level default `Read Committed`, transaksi biasa tidak mencegah dua transaksi membaca snapshot yang sama lalu saling menimpa (*Lost Update*).  
   *Mitigasi*: Gunakan Atomic Conditional Update, `SELECT ... FOR UPDATE`, atau Optimistic Locking dengan kolom `version`.
2. **Mengira `CHECK (available_stock >= 0)` Cukup Tanpa Atomic Update**:
   Constraint `CHECK` hanya memblokir angka negatif (`-1`), tetapi **gagal** menghentikan *Lost Update* ketika dua transaksi sama-sama menulis nilai absolut `SET available_stock = 0` dari hasil hitung memori Go.  
   *Mitigasi*: Selalu gunakan pengurangan relatif (`available_stock = available_stock - $1`) dengan syarat `WHERE available_stock >= $1` di SQL.
3. **Menjalankan HTTP Call atau Sleep di Dalam Transaksi Ber-Lock**:
   Menahan koneksi + *row lock* sambil menunggu respons jaringan eksternal adalah resep tercepat menghabiskan connection pool saat flash sale.  
   *Mitigasi*: Jaga transaksi database hanya berisi operasi SQL murni berdurasi milidetik; pindahkan integrasi Payment Gateway, email, dan webhook ke luar transaksi.
4. **Lupa Menyetel `SET LOCAL lock_timeout` dan `context.WithTimeout`**:
   Satu transaksi macet (*idle in transaction*) tanpa timeout akan menahan antrean ratusan request lain tanpa batas waktu.  
   *Mitigasi*: Wajib setel `SET LOCAL lock_timeout = '2s'` di transaksi kritis dan `context.WithTimeout` pada setiap pemanggilan `db`/`tx` di Go.
5. **Pengujian Konkurensi Lokal dengan `MaxOpenConns(1)`**:
   Jika connection pool di test hanya membuka 1 koneksi (atau tidak memakai *barrier* `close(startCh)`), semua goroutine tereksekusi bergantian sehingga bug race condition tidak pernah tertangkap sebelum rilis produksi.  
   *Mitigasi*: Selalu uji dengan `SetMaxOpenConns(>= jumlah goroutine)` dan *starting barrier* agar kontensi riil terjadi di PostgreSQL.
6. **Tidak Memeriksa `RowsAffected()` atau `sql.ErrNoRows`**:
   Pada Atomic Update maupun Optimistic Locking, kegagalan syarat `WHERE` **tidak mengembalikan error SQL**, melainkan hanya `0 rows affected` / `sql.ErrNoRows`. Mengabaikannya berarti menganggap pembelian sukses padahal stok tidak berkurang.  
   *Mitigasi*: Selalu periksa `RowsAffected() == 1` atau tangani `errors.Is(err, sql.ErrNoRows)` secara eksplisit sebagai `ErrOutOfStock` / konflik.

---

## 11. Rangkuman Singkat

1. **Concurrency Memerlukan Koordinasi Eksplisit di Database**: Di lingkungan multi-pod Go, *race condition* dan *lost update* pada `available_stock` menyebabkan overselling; isolation level default PostgreSQL (`Read Committed`) saja tidak cukup tanpa mekanisme kendali konkurensi.
2. **PostgreSQL Tidak Mengalami Dirty Read**: Bahkan jika `Read Uncommitted` diminta, PostgreSQL menjalankannya sebagai `Read Committed`; namun untuk mencegah *Lost Update*, Anda tetap harus memakai **Atomic Conditional Update**, **Pessimistic Locking (`SELECT ... FOR UPDATE`)**, atau **Optimistic Locking (`version` CAS)**.
3. **Utamakan Atomic Conditional Update untuk Stok Tier Tunggal**: `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1 RETURNING available_stock` memberikan durasi lock paling singkat dan throughput tertinggi untuk pengurangan stok sederhana.
4. **Cegah Deadlock Secara Struktural**: Saat mengunci banyak baris dengan `SELECT ... FOR UPDATE`, selalu urutkan ID target secara deterministik (*ascending*), batasi dengan `SET LOCAL lock_timeout`, dan jangan pernah melakukan I/O eksternal di dalam transaksi.
5. **Interview Takeaway**: *"Untuk mencegah overselling pada sistem ticketing bertrafik tinggi, jangan pernah mengandalkan pola Read-Modify-Write di memori aplikasi atau `Read Committed` polos; gunakan Atomic Conditional Update (`WHERE available_stock >= $1`) sebagai default karena durasi row lock-nya sub-milidetik, cadangkan `SELECT ... FOR UPDATE` dengan urutan kunci konsisten dan `lock_timeout` untuk transaksi multi-baris, dan selalu jadikan constraint `CHECK (available_stock >= 0)` di PostgreSQL sebagai garis pertahanan terakhir di balik lapisan Redis."*

---

**Navigasi Bab:**
- Bab Sebelumnya: [02. Ticketing System Architecture](../02-ticketing-architecture/README.md)
- Bab Selanjutnya: [04. Redis & Caching Strategy](../04-redis-and-caching/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
