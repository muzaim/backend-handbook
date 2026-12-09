# 11. Database Optimization pada High-Throughput Ticketing System

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada puncak penjualan **5.000 tiket konser** yang diperebutkan **100.000 pengguna konkuren**, lapisan depan sistem (Nginx, Rate Limiter, Virtual Waiting Room, dan Redis) sudah menahan lonjakan trafik liar. Namun, saat **15.000 pengguna yang lolos admission** secara serentak memuat peta kursi (`seats`), membuat reservasi (`reservations`), memproses pembayaran (`orders` dan `payments`), membuka riwayat transaksi, serta menjalankan worker pembersih reservasi kedaluwarsa dan Outbox Relay (`outbox_events`), **PostgreSQL Primary** langsung jatuh ke CPU 100% dalam 45 detik pertama.

Hasil inspeksi `pg_stat_activity` dan slow query log di produksi mengungkap enam sumber kehancuran performa yang terjadi bersamaan:

```text
Gejala di PostgreSQL Primary saat puncak penjualan (40 pod Go API + 15 pod Worker):
  1. Seat Map Query      : Seq Scan pada 2.000.000 baris `seats` (memakai LOWER(seat_code) & SELECT *)
  2. Order History API   : Pagination `OFFSET 50000 LIMIT 20` + N+1 query ke `payments` & `reservations`
  3. Expiration Sweeper  : Scan penuh tabel `reservations` untuk mencari `status = 'ACTIVE' AND expires_at < NOW()`
  4. Connection Explosion: 55 pod x 40 max open conns = 2.200 koneksi langsung ke PostgreSQL (limit 300 -> FATAL!)
  5. Table Bloat         : Tabel `orders` (80 juta baris historis) & `outbox_events` (45 juta baris) tidak dipartisi
  6. Read/Write Campuran : Query katalog & riwayat order berebut CPU/IOPS Primary dengan transaksi checkout kritis
```

Dampak yang langsung dialami pengguna:
- **Latensi Checkout Meroket ke Timeout**: Query `UPDATE ticket_tiers` dan `INSERT INTO orders` yang seharusnya selesai dalam `< 5 ms` tertahan di atas `4.000 ms` karena antre CPU, WAL `fsync`, dan *lock wait*.
- **Connection Exhaustion (`FATAL: sorry, too many clients already`)**: Setiap koneksi backend PostgreSQL memakan proses OS dan memori (~5–10 MB per koneksi), sehingga lonjakan koneksi memicu *context switching* parah dan menolak transaksi pembayaran yang sah.
- **Autovacuum Kalah Cepat dari Dead Tuples**: Ribuan pembaruan berulang pada `seats`, `reservations`, dan `outbox_events` memicu *bloat*, memperbesar ukuran index hingga tidak lagi muat di RAM (`shared_buffers`), dan memaksa disk IOPS jenuh.

**Solusi dengan Database Optimization End-to-End:**
Mengoptimalkan PostgreSQL secara sistematis dari lapisan skema hingga arsitektur koneksi: merancang **Composite, Partial, dan Covering Index (`INCLUDE`)** berbasis aturan *leftmost prefix*, memverifikasi setiap query kritis dengan **`EXPLAIN (ANALYZE, BUFFERS)`**, menghilangkan **N+1 query** dan **`OFFSET` dalam**, menempatkan **PgBouncer (`pool_mode = transaction`)** di depan PostgreSQL, menerapkan **Range Partitioning** pada `orders` dan `outbox_events`, memisahkan beban baca ke **Read Replica** secara aman tanpa risiko *replication lag overselling*, serta memilih **Transaction Isolation Level** yang tepat untuk memaksimalkan throughput.

---

## 2. Apa Itu dan Buat Apa?

Database Optimization pada sistem ticketing bertrafik tinggi adalah disiplin rekayasa untuk meminimalkan **CPU cycles, pembacaan halaman disk (*buffer reads*), penahanan kunci (*lock hold time*), dan overhead koneksi** pada PostgreSQL—tanpa mengorbankan integritas data ACID.

Berikut sembilan pilar optimasi database yang wajib dikuasai pada arsitektur ticketing produksi:

### A. PostgreSQL Indexing (B-Tree, Partial Index, & Covering Index `INCLUDE`)
- **B-Tree Index**: Struktur pohon seimbang (*balanced tree*) bawaan PostgreSQL yang mendukung pencarian kesetaraan (`=`), rentang (`<`, `<=`, `>`, `>=`, `BETWEEN`), pengurutan (`ORDER BY`), serta pencocokan awalan (`LIKE 'VIP%'`). Pelajari fondasi cara kerja struktur B-Tree di [Database Indexing](../../../performance-and-data/database-indexing/README.md).
- **Partial Index (`WHERE <kondisi>`)**: Indeks yang hanya mengindeks sebagian kecil baris aktif yang benar-benar sering dicari. Pada tabel `reservations` dengan 10 juta baris historis (`COMPLETED`/`EXPIRED`) tetapi hanya ~5.000 baris `ACTIVE`, partial index `WHERE status = 'ACTIVE'` memangkas ukuran index lebih dari **99%** sehingga selalu muat di RAM dan bebas beban update saat status berubah menjadi `COMPLETED`.
- **Covering Index (`INCLUDE (col1, col2)`)**: Menambahkan kolom non-kunci (*payload*) ke leaf node B-Tree tanpa ikut mengurutkannya. Saat seluruh kolom pada `SELECT` dan `WHERE` tersedia di dalam index, PostgreSQL dapat mengeksekusi **Index Only Scan** tanpa perlu melompat ke tabel utama (*heap table*), memangkas random I/O secara drastis.

### B. Composite Index & Leftmost Prefix Rule
- **Composite Index** adalah indeks B-Tree multi-kolom seperti `(event_id, status, seat_code)`. Urutan kolom di dalam definisi index sangat menentukan query mana yang bisa memanfaatkannya.
- **Aturan Leftmost Prefix**: Indeks `(A, B, C)` dapat mempercepat query yang memfilter `(A)`, `(A, B)`, atau `(A, B, C)`, tetapi **tidak efektif** untuk query yang hanya memfilter `(B)` atau `(C)` tanpa `(A)`.
- **Aturan Emas Urutan Kolom (*Equality -> Sort/Range*)**:
  1. Letakkan kolom filter kesetaraan (`=`) berselektivitas tinggi di depan.
  2. Letakkan kolom rentang (`<`, `>`, `BETWEEN`) atau pengurutan (`ORDER BY`) setelah kolom kesetaraan.
- **Pemetaan ke Skema Kanonik Ticketing**:
  - `seats`: `(event_id, status, seat_code)` (atau dengan `INCLUDE (tier_id, reserved_until)`) -> mempercepat render peta kursi per event yang berstatus `AVAILABLE` terurut berdasarkan `seat_code`.
  - `reservations`: `(expires_at) WHERE status = 'ACTIVE'` atau `(status, expires_at) WHERE status = 'ACTIVE'` -> mempercepat sweeper mencari reservasi aktif yang sudah melewati batas 10 menit.
  - `orders`: `(user_id, created_at DESC, id DESC)` -> mempercepat halaman riwayat order per pengguna sekaligus mendukung *keyset pagination* tanpa `Sort` di memori.
  - `outbox_events`: `(created_at) WHERE status = 'PENDING'` -> menjaga polling Outbox Relay Worker tetap sub-milidetik walau jutaan baris lama berstatus `PUBLISHED`.

### C. Query Optimization (Sargability, Anti-Deep `OFFSET`, Anti-`SELECT *`, & Lock Minimization)
- **Hindari Deep `OFFSET`**: `OFFSET 50000 LIMIT 20` memaksa PostgreSQL memindai dan membuang 50.000 baris pertama setiap kali halaman dibuka—semakin dalam halamannya, semakin lambat secara linear `O(N)`. Ganti dengan **Keyset (Cursor) Pagination** (`WHERE user_id = $1 AND (created_at, id) < ($2, $3) ORDER BY created_at DESC, id DESC LIMIT 20`) yang konstan di `O(log N)`. Lihat pembahasan lengkap di [Pagination](../../../performance-and-data/pagination/README.md).
- **Hindari Fungsi pada Kolom Terindeks (*Non-Sargable Predicate*)**: Menulis `WHERE LOWER(seat_code) = 'a1'` atau `WHERE DATE(created_at) = '2026-08-17'` melumpuhkan B-Tree biasa sehingga planner jatuh ke `Seq Scan`. Tulis ulang menjadi rentang sargable (`created_at >= '2026-08-17 00:00:00Z' AND created_at < '2026-08-18 00:00:00Z'`) atau normalisasi data sejak input (misalnya selalu simpan `seat_code` dalam huruf kapital).
- **Hindari `SELECT *`**: Mengambil semua kolom menggagalkan **Index Only Scan**, menyedot kolom besar (misalnya JSONB `payload` yang tersimpan di TOAST), dan memperbesar alokasi memori serta bandwidth jaringan antara PostgreSQL dan pod Go.
- **Kurangi Lock Contention**: Batasi durasi transaksi, selalu kunci beberapa baris dengan urutan ID deterministik (`ORDER BY id ASC`), dan gunakan `FOR UPDATE SKIP LOCKED` untuk antrean worker (`outbox_events`, `reservations` sweeper).

### D. `EXPLAIN (ANALYZE, BUFFERS)` — Membaca Rencana Eksekusi PostgreSQL
`EXPLAIN` saja hanya menampilkan estimasi biaya (*planner cost*), sedangkan `EXPLAIN (ANALYZE, BUFFERS)` benar-benar menjalankan query (bungkus dengan `BEGIN; ... ROLLBACK;` untuk query mutasi!) dan menampilkan fakta eksekusi nyata:
- **Jenis Scan**:
  - `Seq Scan`: Membaca seluruh tabel blok demi blok dari awal sampai akhir. Normal untuk tabel kecil (< beberapa ratus baris), fatal pada tabel jutaan baris bertrafik tinggi.
  - `Index Scan`: Menelusuri B-Tree untuk menemukan lokasi baris (*TID*), lalu melompat ke *heap table* untuk mengambil kolom lain dan memeriksa visibilitas MVCC.
  - `Bitmap Index Scan` + `Bitmap Heap Scan`: Mengumpulkan semua lokasi halaman dari index terlebih dahulu lalu membaca *heap* secara berurutan; cocok ketika ribuan baris cocok sekaligus.
  - `Index Only Scan`: Membaca langsung dari index tanpa menyentuh *heap* (asalkan halaman tersebut bersih di *Visibility Map*). Target optimal untuk query baca berfrekuensi tinggi!
- **`Heap Fetches`**: Pada `Index Only Scan`, angka `Heap Fetches: 0` berarti 100% dilayani dari index. Jika `Heap Fetches` sangat tinggi, artinya *Visibility Map* kotor karena `autovacuum` jarang berjalan atau tabel baru banyak diubah.
- **`Buffers: shared hit=X read=Y`**:
  - `shared hit`: Halaman 8 KB ditemukan di RAM (`shared_buffers`) — sangat cepat (mikrodetik).
  - `shared read`: Halaman tidak ada di `shared_buffers`, harus dibaca dari OS page cache atau disk — jauh lebih lambat dan memakan disk IOPS.
- **`estimated rows` vs `actual rows`**: Jika planner mengira `rows=10` tetapi kenyataannya `actual rows=120000`, statistik tabel (`pg_statistic`) sudah basi (*stale*) atau distribusi data miring (*skewed*), membuat planner memilih strategi join/scan yang salah. Segera jalankan `ANALYZE` atau atur `autovacuum_analyze_scale_factor`.

### E. N+1 Query Problem & Batching di Go
- **N+1 Query Problem** terjadi ketika aplikasi mengeksekusi **1 query** untuk mengambil `N` baris induk (misalnya 20 `orders`), lalu di dalam loop Go mengeksekusi **N query tambahan** untuk mengambil `payments` dan `reservations` masing-masing order (`1 + 20 + 20 = 41` roundtrip database untuk 1 HTTP request!).
- **Solusi**: Gunakan SQL `JOIN` (untuk relasi 1-to-1 yang ringkas) atau **Batch Query dengan `WHERE order_id = ANY($1)`** (untuk relasi 1-to-many agar hasil tidak meledak akibat *Cartesian duplication*), sehingga 41 roundtrip terpangkas menjadi **2–3 query tetap**.

### F. Connection Pooling di Go (`database/sql`) & PgBouncer
- PostgreSQL menggunakan arsitektur **process-per-connection**: setiap koneksi aktif memunculkan 1 proses OS backend (~5–10 MB RAM + overhead penjadwalan CPU). Membuka ribuan koneksi langsung dari 40 pod Go menghancurkan performa bahkan saat CPU belum penuh.
- **Level Aplikasi (`database/sql` di Go)**: Mengatur `SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`, dan `SetConnMaxIdleTime` agar setiap pod Go punya batas koneksi terukur dan merecycle koneksi tua.
- **Level Infrastruktur (PgBouncer)**: Connection pooler ringan di depan PostgreSQL. Dengan **`pool_mode = transaction`**, ratusan koneksi aplikasi yang sedang *idle* di antara request berbagi puluhan koneksi backend PostgreSQL secara bergantian tiap transaksi.
- **Implikasi Kritis terhadap Prepared Statements**: Dalam `pool_mode = transaction`, transaksi #1 bisa memakai koneksi backend PostgreSQL A, lalu transaksi #2 memakai koneksi backend B. Prepared statement tingkat sesi (*protocol-level prepared statement*) yang dibuat pada koneksi A tidak dikenal oleh koneksi B, memicu error `prepared statement "..." does not exist` atau `already exists`.
  - **Solusi**: Pada PgBouncer `< 1.21`, matikan prepared statement sisi server di driver Go (misalnya `pgx` `QueryExecModeSimpleProtocol` / `PreferSimpleProtocol: true` atau `binary_parameters=yes` di `lib/pq`). Pada **PgBouncer >= 1.21**, fitur **protocol-level prepared statement caching** sudah didukung dengan menyetel `max_prepared_statements > 0` (misalnya `max_prepared_statements = 200`). Pelajari arsitektur detailnya di [PgBouncer](../../../tools-and-technologies/pgbouncer/README.md) dan [PostgreSQL](../../../tools-and-technologies/postgresql/README.md).

### G. Table Partitioning (Range Partitioning pada `orders` & `outbox_events`)
- **Declarative Range Partitioning** memecah satu tabel logis besar menjadi beberapa tabel fisik kecil (*child partitions*) berdasarkan rentang waktu (`created_at` per bulan/minggu) atau domain (`event_id`).
- **Manfaat Utama di Ticketing**:
  1. **Hot Index Muat di RAM**: Selama flash sale bulan ini, hanya partisi bulan berjalan (misalnya `orders_2026_08`) yang panas dan B-Tree index-nya tetap kecil sehingga muat di `shared_buffers`.
  2. **Partition Pruning**: Query dengan `WHERE created_at >= ...` otomatis melompati seluruh partisi bulan lama.
  3. **Archival & Cleanup Instan**: Menghapus `outbox_events` bulan lalu tidak perlu `DELETE FROM outbox_events WHERE created_at < ...` (yang memicu WAL raksasa & vacuum bloat), cukup `ALTER TABLE outbox_events DETACH PARTITION ... CONCURRENTLY` lalu `DROP TABLE` dalam hitungan milidetik.
- **Aturan Wajib PostgreSQL**: Setiap `PRIMARY KEY` atau `UNIQUE` constraint pada tabel berpartisi **wajib menyertakan kolom partition key** (contoh: `PRIMARY KEY (id, created_at)` pada `orders` dan `outbox_events`).

### H. Read Replica & Perlindungan dari *Replication Lag Overselling*
- **Read Replica** menerima aliran WAL (*Streaming Replication*) secara asinkron dari **Primary** untuk melayani beban baca tinggi (daftar `events`, tampilan peta kursi `seats` untuk browsing awal, riwayat `orders`, laporan admin).
- **Bahaya Replication Lag di Ticketing**: Replikasi asinkron memiliki jeda (*replication lag*) dari beberapa milidetik hingga beberapa detik saat Primary sibuk. **Jangan pernah membaca sisa stok `ticket_tiers.available_stock` atau status `seats` dari Read Replica untuk mengambil keputusan validasi checkout atau reservasi!** Jika replica tertinggal 500 ms, dua ribu pengguna bisa melihat kursi masih `AVAILABLE` lalu membanjiri checkout, atau lebih fatal lagi, kode yang mengandalkan bacaan replica untuk otorisasi mutasi dapat memicu inkonsistensi dan *overselling*.
- **Aturan Pemisahan Routing**:
  - **Primary (Read/Write Strong Consistency)**: Seluruh transaksi mutasi (`POST /reservations`, `POST /orders`, `POST /webhooks/payment`), cek stok otoritatif, serta *read-after-write* tepat setelah pengguna selesai membayar (halaman konfirmasi e-ticket).
  - **Read Replica (Eventual Read Scaling)**: Katalog `events`, pratinjau peta kursi publik (bersifat *best-effort*; validasi akhir tetap di Redis + Primary), riwayat `orders` historis, serta query analitik/dashboard.

### I. Database Bottleneck Identification & Dampak Transaction Isolation Level
- **Lima Bottleneck Utama PostgreSQL**:
  1. **CPU Saturation**: `Seq Scan` massal, `Sort` tanpa index, parsing JSONB berat, atau terlalu banyak koneksi aktif memicu *context switching*.
  2. **Disk IOPS & Buffer Miss**: `shared read` tinggi karena working set melebihi `shared_buffers`, `work_mem` terlalu kecil (memicu *external merge sort* ke disk `temp_bytes`), atau *checkpoint spike* terlalu agresif.
  3. **WAL `fsync` Bottleneck**: Ribuan `COMMIT` kecil per detik menunggu disk flush Write-Ahead Log; diperparah oleh disk NVMe ber-IOPS rendah atau `synchronous_commit = remote_apply` tanpa kebutuhan.
  4. **Autovacuum & Table/Index Bloat**: Karena PostgreSQL memakai MVCC (*Multi-Version Concurrency Control*), setiap `UPDATE` pada `seats`, `ticket_tiers`, atau `outbox_events` menciptakan versi baris baru (*tuple*) dan meninggalkan versi lama sebagai *dead tuple*. Jika `autovacuum` terlalu lambat, tabel dan index membengkak, memperlambat scan dan merusak `Index Only Scan`.
  5. **Lock Wait Contention**: Ratusan transaksi mengantre pada *row lock* yang sama (misalnya baris populer di `ticket_tiers` atau `seats`) atau terhambat oleh migrasi DDL yang mengambil `ACCESS EXCLUSIVE` lock.
- **Dampak Transaction Isolation Level terhadap Throughput**:
  - **`READ COMMITTED` (Default PostgreSQL)**: Setiap statement melihat snapshot data yang sudah di-commit terbaru. Overhead terendah dan throughput tertinggi. Untuk ticketing, isolasi ini **aman dari overselling** apabila mutasi stok memakai *Atomic Conditional Update* (`WHERE available_stock >= $1`), `SELECT ... FOR UPDATE`, dan `UNIQUE` constraint (seperti dibahas di Bab 03).
  - **`REPEATABLE READ`**: Snapshot dikunci pada awal transaksi. Jika dua transaksi mencoba mengubah baris `ticket_tiers` atau `seats` yang sama, transaksi kedua **otomatis gagal** dengan `ERROR: could not serialize access due to concurrent update (SQLSTATE 40001)` dan wajib di-retry dari awal. Pada kontensi tinggi flash sale, tingkat abort melonjak drastis dan membebani CPU. Cocok untuk laporan finansial/rekonsiliasi yang butuh snapshot konsisten, **bukan** hot-path checkout.
  - **`SERIALIZABLE` (SSI — Serializable Snapshot Isolation)**: Melacak *predicate locks (`SIRead`)* lintas transaksi untuk mencegah *write skew*. Menambah overhead memori dan memicu tingkat serialization failure (`40001`) sangat tinggi pada beban ribuan TPS di baris yang saling berdekatan.

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Pada sistem **100.000 pengguna konkuren berebut 5.000 tiket**, Redis dan RabbitMQ hanya bisa melindungi database sejauh mana PostgreSQL mampu menyelesaikan setiap transaksi otoritatif dengan cepat:

1. **Menjaga Transaksi Kritis Tetap Sub-10 ms**: Satu query lambat (`Seq Scan` 800 ms) yang berjalan 200 kali per detik sudah cukup menghabiskan seluruh core CPU PostgreSQL dan menjatuhkan latensi transaksi pembayaran yang sebenarnya ringan.
2. **Mencegah Connection Exhaustion saat Auto-Scaling Pod**: Ketika Kubernetes menaikkan jumlah pod Go dari 10 menjadi 60 saat flash sale, tanpa **PgBouncer (`pool_mode = transaction`)**, database akan langsung runtuh oleh ribuan koneksi idle sebelum satu pun tiket terjual habis.
3. **Menjaga Ukuran Working Set di Dalam RAM**: Gabungan **Partial Index**, **Covering Index**, dan **Range Partitioning** menjaga halaman index yang sering diakses tetap berada di `shared_buffers` (`Buffers: shared hit` > 99%), menghindari latensi random disk I/O.
4. **Skalabilitas Beban Baca Tanpa Mengorbankan Akurasi Stok**: Memisahkan query browsing dan riwayat order ke **Read Replica** membebaskan Primary agar 100% kapasitas write dan WAL IOPS-nya difokuskan pada reservasi, pembayaran, dan transactional outbox.

---

## 4. Cara Kerjanya

### A. Arsitektur Connection Pooling, Primary/Replica Routing, & Partitioning

```text
+------------------------------------------------------------------------------+
|                      40 Pod Go API + 15 Pod Background Worker                |
|  Go database/sql pool per pod:                                               |
|    - Primary handle : SetMaxOpenConns(15), SetMaxIdleConns(5)                |
|    - Replica handle : SetMaxOpenConns(25), SetMaxIdleConns(10)               |
+------------------------+------------------------------------+----------------+
                         |                                    |
        [CRITICAL WRITES & STRONG READS]      [READ-HEAVY / EVENTUAL OK]
        - Reserve seats / deduct stock        - Event catalog & tier list
        - Create order & payment              - Public seat map preview
        - Webhook & Outbox Relay              - Historical order listing
        - Post-checkout receipt read          - Admin analytics queries
                         |                                    |
                         v                                    v
        +--------------------------------+    +--------------------------------+
        |     PgBouncer (Write Pool)     |    |     PgBouncer (Read Pool)      |
        |   pool_mode = transaction      |    |   pool_mode = transaction      |
        |   max_client_conn = 2000       |    |   max_client_conn = 3000       |
        |   default_pool_size = 60       |    |   default_pool_size = 80       |
        +----------------+---------------+    +----------------+---------------+
                         | (<= 60 real PG backends)            | (<= 80 real PG backends)
                         v                                     v
        +--------------------------------+    +--------------------------------+
        |       PostgreSQL PRIMARY       |    |    PostgreSQL READ REPLICA(S)  |
        |  - ticket_tiers (Hot Rows)     |--->|  Streaming WAL Replication     |
        |  - seats (Composite Covering)  |WAL |  (lag: ~10ms - 500ms)          |
        |  - reservations (Partial Idx)  |    |  [NO STOCK AUTH / CHECKOUT!]   |
        |  - orders [Partitioned/Month]  |    |                                |
        |  - outbox_events [Partitioned] |    |                                |
        +--------------------------------+    +--------------------------------+
```

### B. Mekanisme `Leftmost Prefix` & `Index Only Scan` pada Tabel `seats`

```text
Index: idx_seats_event_status_code_cov
       ON seats (event_id, status, seat_code) INCLUDE (tier_id, reserved_until)

B-Tree Keys (Terurut):   [ event_id | status    | seat_code ]  --> Leaf Payload (INCLUDE)
                         [ ev-001   | AVAILABLE | A01       ]  --> (tier_id=vip, reserved_until=NULL)
                         [ ev-001   | AVAILABLE | A02       ]  --> (tier_id=vip, reserved_until=NULL)
                         [ ev-001   | AVAILABLE | A03       ]  --> (tier_id=vip, reserved_until=NULL)
                         [ ev-001   | RESERVED  | A04       ]  --> (tier_id=vip, reserved_until=10:12)

Evaluasi Query:
  1. WHERE event_id = 'ev-001' AND status = 'AVAILABLE' ORDER BY seat_code
     -> COCOK (Leftmost prefix + urutan cocok + semua kolom ada di index) => INDEX ONLY SCAN!

  2. WHERE event_id = 'ev-001' AND seat_code = 'A02'
     -> PARSIAL (hanya `event_id` yang di-seek; `status` terlewati) -> lebih cocok pakai UNIQUE (event_id, seat_code)!

  3. WHERE status = 'AVAILABLE' AND seat_code = 'A02'   (tanpa `event_id`)
     -> TIDAK COCOK leftmost prefix `event_id` => Jatuh ke SEQ SCAN!
```

### C. Perbedaan N+1 Query vs Batching `ANY($1)`

```text
[BURUK: N+1 Queries untuk 20 Order]
Go API ---> PG: SELECT ... FROM orders WHERE user_id = $1 LIMIT 20       (1 query)
Go API ---> PG: SELECT ... FROM payments WHERE order_id = ord_1          (query #2)
Go API ---> PG: SELECT ... FROM payments WHERE order_id = ord_2          (query #3)
  ... (diulang 20x!) ...
Go API ---> PG: SELECT ... FROM payments WHERE order_id = ord_20         (query #21)
Total: 21 roundtrip jaringan x 1.5 ms = 31.5 ms hanya untuk 1 tabel anak!

[TEROPTIMASI: Batch Query dengan ANY($1)]
Go API ---> PG: SELECT ... FROM orders WHERE user_id = $1 ... LIMIT 20   (Query #1 -> dapat 20 orderIDs)
Go API ---> PG: SELECT ... FROM payments WHERE order_id = ANY($1)        (Query #2 -> Index Scan 20 ID sekaligus)
Go API: Gabungkan hasil di memori Go memakai map[string]Payment          (O(N), mikrodetik)
Total: 2 roundtrip jaringan konstan, berapa pun ukuran halaman (20, 50, atau 100 order)!
```

---

## 5. Cuplikan Logika Inti (Implementasi di Go, PostgreSQL, & PgBouncer)

### 1. Skema Kanonik Teroptimasi: Composite, Partial, Covering Index, & Range Partitioning

```sql
-- ============================================================================
-- 1. INDEXING PADA TABEL `seats` (Peta Kursi & Lookup Kursi Bernomor)
-- ============================================================================
-- Constraint kanonik untuk lookup tunggal kursi A1 dan mencegah duplikasi:
-- UNIQUE (event_id, seat_code) otomatis membuat B-Tree pada (event_id, seat_code).

-- Composite Covering Index untuk render peta kursi yang masih AVAILABLE:
-- Kolom kunci mengikuti aturan leftmost prefix: event_id (=), status (=), seat_code (ORDER BY).
-- INCLUDE menyertakan kolom tambahan agar query cukup memakai Index Only Scan.
CREATE INDEX CONCURRENTLY idx_seats_event_status_code_cov
    ON seats (event_id, status, seat_code)
    INCLUDE (tier_id, reserved_until);

-- ============================================================================
-- 2. PARTIAL INDEX PADA TABEL `reservations` (Expiration Sweeper 10 Menit)
-- ============================================================================
-- Hanya mengindeks baris ACTIVE (~ribuan baris), mengabaikan jutaan baris COMPLETED/EXPIRED.
CREATE INDEX CONCURRENTLY idx_reservations_active_expires
    ON reservations (status, expires_at)
    WHERE status = 'ACTIVE';

-- ============================================================================
-- 3. RANGE PARTITIONING + COMPOSITE INDEX PADA `orders`
-- ============================================================================
-- Catatan PostgreSQL: semua PRIMARY KEY dan UNIQUE constraint pada tabel berpartisi
-- WAJIB menyertakan partition key (`created_at`).
CREATE TABLE orders (
    id              UUID        NOT NULL,
    reservation_id  UUID        NOT NULL,
    user_id         UUID        NOT NULL,
    total_cents     BIGINT      NOT NULL,
    status          TEXT        NOT NULL,
    idempotency_key TEXT        NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, created_at),
    UNIQUE (reservation_id, created_at),
    UNIQUE (user_id, idempotency_key, created_at)
) PARTITION BY RANGE (created_at);

-- Partisi bulanan (partisi bulan berjalan tetap kecil dan index-nya muat di RAM)
CREATE TABLE orders_2026_08 PARTITION OF orders
    FOR VALUES FROM ('2026-08-01 00:00:00+00') TO ('2026-09-01 00:00:00+00');

CREATE TABLE orders_2026_09 PARTITION OF orders
    FOR VALUES FROM ('2026-09-01 00:00:00+00') TO ('2026-10-01 00:00:00+00');

-- Composite index otomatis diteruskan ke setiap partisi untuk Keyset Pagination riwayat user
CREATE INDEX idx_orders_user_created_id_desc
    ON orders (user_id, created_at DESC, id DESC)
    INCLUDE (total_cents, status, reservation_id);

-- ============================================================================
-- 4. RANGE PARTITIONING + PARTIAL INDEX PADA `outbox_events`
-- ============================================================================
CREATE TABLE outbox_events (
    id              UUID        NOT NULL,
    aggregate_type  TEXT        NOT NULL,
    aggregate_id    UUID        NOT NULL,
    event_type      TEXT        NOT NULL,
    payload         JSONB       NOT NULL,
    status          TEXT        NOT NULL DEFAULT 'PENDING',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at    TIMESTAMPTZ,
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

CREATE TABLE outbox_events_2026_w33 PARTITION OF outbox_events
    FOR VALUES FROM ('2026-08-10 00:00:00+00') TO ('2026-08-17 00:00:00+00');

-- Partial index super kecil untuk Outbox Relay Worker (hanya baris PENDING)
CREATE INDEX idx_outbox_pending_created
    ON outbox_events (created_at ASC)
    WHERE status = 'PENDING';

-- Archival cepat tanpa DELETE massal & tanpa vacuum bloat:
-- ALTER TABLE outbox_events DETACH PARTITION outbox_events_2026_w31 CONCURRENTLY;
-- DROP TABLE outbox_events_2026_w31;

-- ============================================================================
-- 5. INDEX FOREIGN KEY PADA `payments` UNTUK ANTI-N+1 BATCH QUERY
-- ============================================================================
CREATE INDEX CONCURRENTLY idx_payments_order_id_cov
    ON payments (order_id)
    INCLUDE (provider_ref, amount_cents, status, updated_at);
```

**Penjelasan Cara Kerja Skema & Index:**
1. **`CREATE INDEX CONCURRENTLY`** digunakan pada tabel produksi aktif agar pembuatan indeks tidak memblokir operasi `INSERT`/`UPDATE`/`DELETE` (tanpa menahan `SHARE` table lock yang menghentikan checkout).
2. **`idx_seats_event_status_code_cov`** memanfaatkan *leftmost prefix* `(event_id, status, seat_code)` dan menambahkan `INCLUDE (tier_id, reserved_until)` sehingga query daftar kursi kosong tidak perlu membuka *heap table*.
3. **`idx_reservations_active_expires`** memakai klausa `WHERE status = 'ACTIVE'` agar ukuran index tetap mikroskopis dan bebas mutasi pada baris historis.
4. **`orders` & `outbox_events` berpartisi Range** memastikan index bulan/minggu berjalan tetap muat di `shared_buffers`, sekaligus memungkinkan penghapusan data kedaluwarsa lewat `DETACH PARTITION CONCURRENTLY` + `DROP TABLE` dalam milidetik tanpa memicu *autovacuum storm*.

---

### 2. Perbandingan Konkret: Query Buruk vs Query Teroptimasi (`EXPLAIN (ANALYZE, BUFFERS)`)

> **Catatan Metodologi**: Angka `cost`, `actual time`, `rows`, dan `Buffers` di bawah ini adalah **ilustrasi pembacaan output `EXPLAIN (ANALYZE, BUFFERS)`** untuk menunjukkan cara mendiagnosis query plan PostgreSQL pada dataset ticketing berskala jutaan baris—bukan klaim hasil benchmark mesin tertentu.

#### Kasus 1: Query Peta Kursi (`seats`) — Fungsi pada Kolom & `SELECT *` vs Covering Index

**Query Buruk (Non-Sargable + `SELECT *`):**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM seats
WHERE event_id = '550e8400-e29b-41d4-a716-446655440000'
  AND UPPER(status) = 'AVAILABLE'
ORDER BY seat_code ASC
LIMIT 100;
```

```text
-- Output EXPLAIN (ANALYZE, BUFFERS) ILUSTRATIF — QUERY BURUK:
Limit  (cost=48210.40..48222.07 rows=100 width=118) (actual time=312.441..312.489 rows=100 loops=1)
  Buffers: shared hit=1842 read=26410
  ->  Sort  (cost=48210.40..48248.90 rows=15400 width=118) (actual time=312.438..312.462 rows=100 loops=1)
        Sort Key: seat_code
        Sort Method: top-N heapsort  Memory: 42kB
        Buffers: shared hit=1842 read=26410
        ->  Seq Scan on seats  (cost=0.00..47621.80 rows=15400 width=118) (actual time=0.812..304.115 rows=4820 loops=1)
              Filter: ((event_id = '550e8400-...'::uuid) AND (upper(status) = 'AVAILABLE'::text))
              Rows Removed by Filter: 1995180
              Buffers: shared hit=1842 read=26410
Planning Time: 0.312 ms
Execution Time: 312.540 ms
```

**Diagnosis Plan Buruk:**
- `Seq Scan on seats` memindai seluruh 2 juta baris dan membuang `1.995.180` baris karena fungsi `UPPER(status)` membuat index tidak terpakai.
- `Buffers: shared read=26410` berarti ~206 MB data dibaca dari disk (`26.410 * 8 KB`), menyedot disk IOPS.
- `Sort` ekstra diperlukan di memori karena scan tidak mengikuti urutan `seat_code`.
- `estimated rows=15400` jauh meleset dari `actual rows=4820` (planner tidak punya statistik akurat untuk ekspresi `upper(status)`).

**Query Teroptimasi (Sargable + Proyeksi Kolom + Composite Covering Index):**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT seat_code, tier_id, reserved_until
FROM seats
WHERE event_id = '550e8400-e29b-41d4-a716-446655440000'
  AND status = 'AVAILABLE'
ORDER BY seat_code ASC
LIMIT 100;
```

```text
-- Output EXPLAIN (ANALYZE, BUFFERS) ILUSTRATIF — QUERY TEROPTIMASI:
Limit  (cost=0.43..6.85 rows=100 width=34) (actual time=0.048..0.112 rows=100 loops=1)
  Buffers: shared hit=5
  ->  Index Only Scan using idx_seats_event_status_code_cov on seats
        (cost=0.43..310.12 rows=4830 width=34) (actual time=0.046..0.098 rows=100 loops=1)
        Index Cond: ((event_id = '550e8400-...'::uuid) AND (status = 'AVAILABLE'::text))
        Heap Fetches: 0
        Buffers: shared hit=5
Planning Time: 0.145 ms
Execution Time: 0.141 ms
```

**Diagnosis Plan Teroptimasi:**
- **`Index Only Scan`**: Seluruh kolom (`seat_code`, `tier_id`, `reserved_until`) terpenuhi dari index; tidak ada node `Sort` karena leaf index sudah terurut berdasarkan `seat_code ASC`.
- **`Heap Fetches: 0`**: Visibility Map bersih, sehingga nol akses ke *heap table*.
- **`Buffers: shared hit=5`** (hanya 40 KB dari RAM, **0 disk read**!) dan `estimated rows=4830` sangat mendekati kenyataan.

---

#### Kasus 2: Riwayat Order (`orders`) — Deep `OFFSET` vs Keyset Pagination + Partition Pruning

**Query Buruk (Deep `OFFSET` tanpa Batas Partisi):**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, reservation_id, total_cents, status, created_at
FROM orders
WHERE user_id = 'a1b2c3d4-0000-0000-0000-000000000001'
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 20000;
```

```text
-- Output EXPLAIN (ANALYZE, BUFFERS) ILUSTRATIF — DEEP OFFSET:
Limit  (cost=18420.11..18438.55 rows=20 width=64) (actual time=148.920..149.015 rows=20 loops=1)
  Buffers: shared hit=12040 read=3412
  ->  Merge Append  (cost=1.28..45120.40 rows=48900 width=64) (actual time=0.214..146.810 rows=20020 loops=1)
        Sort Key: orders.created_at DESC, orders.id DESC
        ->  Index Scan using orders_2026_08_user_created_idx on orders_2026_08 ...
        ->  Index Scan using orders_2026_07_user_created_idx on orders_2026_07 ...
        ->  Index Scan using orders_2026_06_user_created_idx on orders_2026_06 ...
Planning Time: 1.120 ms
Execution Time: 149.110 ms
```

**Query Teroptimasi (Keyset / Cursor Pagination):**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, reservation_id, total_cents, status, created_at
FROM orders
WHERE user_id = 'a1b2c3d4-0000-0000-0000-000000000001'
  AND created_at >= '2026-08-01 00:00:00+00'
  AND (created_at, id) < ('2026-08-15 10:22:11+00', '9f8e7d6c-0000-0000-0000-000000000099')
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

```text
-- Output EXPLAIN (ANALYZE, BUFFERS) ILUSTRATIF — KEYSET PAGINATION + PARTITION PRUNING:
Limit  (cost=0.43..4.12 rows=20 width=64) (actual time=0.052..0.094 rows=20 loops=1)
  Buffers: shared hit=4
  ->  Index Only Scan using orders_2026_08_user_created_id_desc_idx on orders_2026_08 orders
        (cost=0.43..18.40 rows=100 width=64) (actual time=0.050..0.088 rows=20 loops=1)
        Index Cond: ((user_id = 'a1b2c3d4-...'::uuid)
                     AND (created_at >= '2026-08-01 00:00:00+00'::timestamptz)
                     AND (ROW(created_at, id) < ROW('2026-08-15 10:22:11+00'::timestamptz, '9f8e7d6c-...'::uuid)))
        Heap Fetches: 0
        Buffers: shared hit=4
Planning Time: 0.210 ms
Execution Time: 0.128 ms
```

**Kenapa Melonjak Jauh Lebih Cepat:**
1. **Partition Pruning**: Syarat `created_at >= '2026-08-01...'` membuat planner hanya menyentuh 1 partisi (`orders_2026_08`) alih-alih menggabungkan banyak partisi dengan `Merge Append`.
2. **Konstan `O(log N)`**: Alih-alih memindai dan membuang 20.000 baris (`actual rows=20020`), perbandingan tuple `(created_at, id) < ($cursorTime, $cursorID)` langsung melompat ke titik kursor di B-Tree dan membaca tepat 20 baris (`Buffers: shared hit=4`).

---

### 3. Konfigurasi PgBouncer (`pgbouncer.ini`) untuk Ticketing Produksi

```ini
[databases]
; Pool Primary untuk transaksi write & strong-consistency reads
ticketing_primary = host=pg-primary.internal port=5432 dbname=ticketing
; Pool Read Replica untuk query baca (event catalog, seat map preview, history)
ticketing_replica = host=pg-replica-lb.internal port=5432 dbname=ticketing

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt

; Transaction pooling: 1 koneksi PG backend dipakai bergantian tiap transaksi selesai
pool_mode = transaction

; Batas koneksi klien dari seluruh pod Go (API + Worker)
max_client_conn = 2500

; Koneksi nyata yang dibuka ke masing-masing database (Primary/Replica)
; Rumus awal aman: ~(2x hingga 4x jumlah vCPU PostgreSQL) untuk workload OLTP SSD/NVMe
default_pool_size = 60
min_pool_size = 15
reserve_pool_size = 15
reserve_pool_timeout = 3

; Wajib diperhatikan pada pool_mode = transaction!
; PgBouncer >= 1.21 mendukung protocol-level prepared statements secara aman jika > 0.
; Jika memakai PgBouncer < 1.21, set 0 dan matikan server-side prepared statements di driver Go.
max_prepared_statements = 200

; Proteksi koneksi menggantung & server idle
server_idle_timeout = 300
server_lifetime = 3600
query_wait_timeout = 10
```

**Penjelasan Konfigurasi PgBouncer:**
- **`pool_mode = transaction`** mencegah 55 pod Go menyandera koneksi backend PostgreSQL saat goroutine sedang *idle*, menunggu respons HTTP, atau memproses JSON.
- **`default_pool_size = 60`** memastikan PostgreSQL Primary hanya melayani maksimal 60 (+15 cadangan) koneksi backend nyata meskipun ada 2.500 koneksi klien yang antre di PgBouncer.
- **`max_prepared_statements = 200`** (PgBouncer 1.21+) mengaktifkan pemetaan prepared statement per koneksi klien agar driver Go tidak terkena error `prepared statement does not exist` saat koneksi server berpindah di antara transaksi.
- **`query_wait_timeout = 10`** menerapkan *fail-fast* jika antrean pool penuh lebih dari 10 detik agar goroutine Go tidak menumpuk tanpa batas.

---

### 4. Go: Connection Pool Tuning, Primary/Replica Router, & Batch Query Anti-N+1

```go
package db

import (
	"context"
	"database/sql"
	"fmt"
	"time"

	"github.com/lib/pq"
)

// PoolConfig menyimpan parameter tuning connection pool untuk tiap target DB.
type PoolConfig struct {
	DSN             string
	MaxOpenConns    int
	MaxIdleConns    int
	ConnMaxLifetime time.Duration
	ConnMaxIdleTime time.Duration
}

// DBRouter memisahkan koneksi Primary (write & strong read) dan Read Replica (read-heavy).
type DBRouter struct {
	primary *sql.DB
	replica *sql.DB
}

func NewDBRouter(primaryCfg, replicaCfg PoolConfig) (*DBRouter, error) {
	primaryDB, err := openPool(primaryCfg)
	if err != nil {
		return nil, fmt.Errorf("init primary pool: %w", err)
	}

	replicaDB, err := openPool(replicaCfg)
	if err != nil {
		_ = primaryDB.Close()
		return nil, fmt.Errorf("init replica pool: %w", err)
	}

	return &DBRouter{
		primary: primaryDB,
		replica: replicaDB,
	}, nil
}

func openPool(cfg PoolConfig) (*sql.DB, error) {
	// Contoh DSN menuju PgBouncer (jika PgBouncer < 1.21, sertakan binary_parameters=yes
	// pada lib/pq atau PreferSimpleProtocol=true pada pgx untuk kompatibilitas transaction pooling).
	db, err := sql.Open("postgres", cfg.DSN)
	if err != nil {
		return nil, err
	}

	// 1. Batasi koneksi terbuka per pod agar (jumlah_pod x MaxOpenConns) <= PgBouncer max_client_conn
	db.SetMaxOpenConns(cfg.MaxOpenConns)
	// 2. Simpan sebagian koneksi idle siap pakai agar burst tidak memicu TCP/TLS handshake ulang
	db.SetMaxIdleConns(cfg.MaxIdleConns)
	// 3. Daur ulang koneksi secara berkala agar seimbang di balik load balancer / failover replica
	db.SetConnMaxLifetime(cfg.ConnMaxLifetime)
	// 4. Lepas koneksi idle berlebih saat trafik flash sale mereda
	db.SetConnMaxIdleTime(cfg.ConnMaxIdleTime)

	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	if err := db.PingContext(ctx); err != nil {
		_ = db.Close()
		return nil, err
	}

	return db, nil
}

// Primary WAJIB dipakai untuk seluruh write, cek stok otoritatif, reservasi, & read-after-write checkout.
func (r *DBRouter) Primary() *sql.DB { return r.primary }

// Replica dipakai untuk katalog event, preview seat map publik, dan riwayat order historis.
func (r *DBRouter) Replica() *sql.DB { return r.replica }

func (r *DBRouter) Close() error {
	errP := r.primary.Close()
	errR := r.replica.Close()
	if errP != nil {
		return errP
	}
	return errR
}

// ============================================================================
// ANTI-N+1 BATCH QUERY + KEYSET PAGINATION (Membaca Riwayat Order dari Replica)
// ============================================================================

type PaymentSummary struct {
	OrderID     string
	ProviderRef string
	AmountCents int64
	Status      string
}

type OrderHistoryItem struct {
	ID            string
	ReservationID string
	TotalCents    int64
	Status        string
	CreatedAt     time.Time
	Payments      []PaymentSummary
}

type OrderRepository struct {
	router *DBRouter
}

func NewOrderRepository(router *DBRouter) *OrderRepository {
	return &OrderRepository{router: router}
}

// ListUserOrdersByCursor mengambil riwayat order dengan Keyset Pagination (tanpa OFFSET)
// dan memuat seluruh payments dalam 1 batch query (ANY($1)) — total hanya 2 query ke Replica!
func (repo *OrderRepository) ListUserOrdersByCursor(
	ctx context.Context,
	userID string,
	partitionFrom time.Time,
	cursorTime *time.Time,
	cursorID string,
	limit int,
) ([]OrderHistoryItem, error) {
	if limit <= 0 || limit > 100 {
		limit = 20
	}

	// Selalu pasang query timeout ketat di sisi aplikasi
	qCtx, cancel := context.WithTimeout(ctx, 2*time.Second)
	defer cancel()

	// QUERY 1: Ambil halaman order dari Read Replica (memanfaatkan Partition Pruning + Index Only Scan)
	var (
		rows *sql.Rows
		err  error
	)
	if cursorTime == nil {
		rows, err = repo.router.Replica().QueryContext(qCtx, `
			SELECT id, reservation_id, total_cents, status, created_at
			FROM orders
			WHERE user_id = $1
			  AND created_at >= $2
			ORDER BY created_at DESC, id DESC
			LIMIT $3
		`, userID, partitionFrom, limit)
	} else {
		rows, err = repo.router.Replica().QueryContext(qCtx, `
			SELECT id, reservation_id, total_cents, status, created_at
			FROM orders
			WHERE user_id = $1
			  AND created_at >= $2
			  AND (created_at, id) < ($3, $4)
			ORDER BY created_at DESC, id DESC
			LIMIT $5
		`, userID, partitionFrom, *cursorTime, cursorID, limit)
	}
	if err != nil {
		return nil, fmt.Errorf("query orders page: %w", err)
	}
	defer rows.Close()

	orders := make([]OrderHistoryItem, 0, limit)
	orderIDs := make([]string, 0, limit)

	for rows.Next() {
		var item OrderHistoryItem
		if err := rows.Scan(
			&item.ID,
			&item.ReservationID,
			&item.TotalCents,
			&item.Status,
			&item.CreatedAt,
		); err != nil {
			return nil, fmt.Errorf("scan order: %w", err)
		}
		orders = append(orders, item)
		orderIDs = append(orderIDs, item.ID)
	}
	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("iterate orders: %w", err)
	}
	if len(orders) == 0 {
		return orders, nil
	}

	// QUERY 2 (ANTI N+1): Ambil seluruh payments untuk semua orderIDs dalam 1 roundtrip!
	payRows, err := repo.router.Replica().QueryContext(qCtx, `
		SELECT order_id, provider_ref, amount_cents, status
		FROM payments
		WHERE order_id = ANY($1)
	`, pq.Array(orderIDs))
	if err != nil {
		return nil, fmt.Errorf("batch query payments: %w", err)
	}
	defer payRows.Close()

	paymentsByOrder := make(map[string][]PaymentSummary, len(orderIDs))
	for payRows.Next() {
		var p PaymentSummary
		if err := payRows.Scan(&p.OrderID, &p.ProviderRef, &p.AmountCents, &p.Status); err != nil {
			return nil, fmt.Errorf("scan payment: %w", err)
		}
		paymentsByOrder[p.OrderID] = append(paymentsByOrder[p.OrderID], p)
	}
	if err := payRows.Err(); err != nil {
		return nil, fmt.Errorf("iterate payments: %w", err)
	}

	// Gabungkan payments ke masing-masing order di memori Go (O(N))
	for i := range orders {
		orders[i].Payments = paymentsByOrder[orders[i].ID]
	}

	return orders, nil
}

// GetOrderAfterCheckout WAJIB membaca dari Primary agar bebas dari replication lag
// tepat setelah user menyelesaikan pembayaran (read-your-own-writes consistency).
func (repo *OrderRepository) GetOrderAfterCheckout(ctx context.Context, orderID string, createdAt time.Time) (OrderHistoryItem, error) {
	qCtx, cancel := context.WithTimeout(ctx, 1500*time.Millisecond)
	defer cancel()

	var item OrderHistoryItem
	err := repo.router.Primary().QueryRowContext(qCtx, `
		SELECT id, reservation_id, total_cents, status, created_at
		FROM orders
		WHERE id = $1 AND created_at = $2
	`, orderID, createdAt).Scan(
		&item.ID,
		&item.ReservationID,
		&item.TotalCents,
		&item.Status,
		&item.CreatedAt,
	)
	if err != nil {
		return OrderHistoryItem{}, fmt.Errorf("get order on primary: %w", err)
	}
	return item, nil
}
```

**Penjelasan Cara Kerja Kode Go (Langkah demi Langkah):**
1. **`openPool` & Tuning `database/sql`**: Menyetel empat knob kritis (`SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`, `SetConnMaxIdleTime`). Misalnya untuk 40 pod API menuju PgBouncer `max_client_conn = 2500`, tiap pod disetel `MaxOpenConns: 15` (Primary) dan `MaxOpenConns: 25` (Replica) sehingga total koneksi klien tetap terkendali dan PgBouncer memultiplex-nya ke ~60 koneksi PostgreSQL nyata.
2. **`DBRouter` (Primary vs Replica)**: Memaksa developer memilih secara eksplisit di level kode antara `router.Primary()` dan `router.Replica()`. Ini mencegah kesalahan fatal membaca stok dari Replica saat checkout.
3. **Keyset Pagination (`ListUserOrdersByCursor`)**: Mengirim `partitionFrom` (agar PostgreSQL melakukan *partition pruning*) dan pasangan `(created_at, id) < ($3, $4)` agar halaman ke-100 secepat halaman ke-1 tanpa `OFFSET`.
4. **Anti-N+1 Batching (`WHERE order_id = ANY($1)`)**: Mengumpulkan semua `orderIDs` dari halaman pertama, lalu menembak tepat **1 query** menggunakan `pq.Array(orderIDs)` (atau slice `[]string` langsung jika memakai driver `pgx`) yang dilayani oleh `idx_payments_order_id_cov`, lalu melakukan *stitching* di memori Go melalui `map[string][]PaymentSummary`.
5. **Read-Your-Own-Writes (`GetOrderAfterCheckout`)**: Setelah pembayaran berhasil, panggilan langsung diarahkan ke `router.Primary()` disertai partition key `created_at` agar halaman status e-ticket tidak menampilkan status lama `PENDING` akibat *replication lag*.

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Matriks Perbandingan Strategi Optimasi PostgreSQL

| Teknik Optimasi | Masalah yang Diselesaikan | Trade-off / Biaya Utama |
| :--- | :--- | :--- |
| **Composite & Covering Index (`INCLUDE`)** | Memangkas `Seq Scan` dan random heap read menjadi `Index Only Scan` | Menambah biaya `INSERT`/`UPDATE` (*write amplification*), memperbesar ukuran disk, dan dapat menghalangi optimasi HOT (*Heap-Only Tuple*) jika kolom yang sering di-update ikut diindeks |
| **Partial Index (`WHERE ...`)** | Index super kecil di RAM untuk baris aktif (`ACTIVE`, `PENDING`) | Hanya terpakai jika predikat `WHERE` query persis cocok dengan syarat partial index |
| **Keyset Pagination** | Menghapus degradasi linear `OFFSET` dalam | Tidak mendukung loncat langsung ke "Halaman 47" (*random page jump*); UI harus memakai Next/Previous atau infinite scroll |
| **PgBouncer (`transaction` mode)** | Mencegah kehabisan koneksi saat pod Go auto-scale | Tidak mendukung fitur berbasis sesi (`LISTEN/NOTIFY`, `SET` tanpa `LOCAL`, temporary tables, advisory lock sesi) serta butuh konfigurasi khusus untuk prepared statements |
| **Range Partitioning** | Menjaga index aktif muat di RAM & archival via `DROP PARTITION` | Semua `PRIMARY KEY` / `UNIQUE` wajib menyertakan partition key; query tanpa filter partition key tetap memindai semua partisi |
| **Read Replica** | Memindahkan beban baca dari Primary agar checkout lancar | Ada *replication lag* asinkron; berisiko *stale reads* jika dipakai pada alur checkout atau *read-after-write* |
| **`READ COMMITTED` vs `REPEATABLE READ`/`SERIALIZABLE`** | Menentukan batas antara throughput tinggi vs isolasi snapshot ketat | Isolasi makin tinggi menambah risiko error `40001` (*serialization failure*) dan *retry storm* di hot rows |

### Kelebihan
- **Performa Deterministik di Bawah Lonjakan**: Kombinasi index yang tepat, `ANY($1)` batching, dan PgBouncer menjaga latensi query di kisaran sub-milidetik hingga beberapa milidetik meski trafik meningkat 10x–50x.
- **Efisiensi Biaya Infrastruktur**: Memperbaiki 3 query `Seq Scan` dan menambahkan partial index sering kali menghemat 70–85% CPU database dibandingkan langsung menaikkan ukuran instance (vertical scaling yang mahal).
- **Operasional Jangka Panjang Sehat**: Range partitioning menghindari *downtime* atau pelambatan massal akibat `DELETE` jutaan baris historis dan menjaga *autovacuum* tetap ringan.

### Kekurangan
- **Over-Indexing Memperlambat Write**: Menambahkan 12 index di tabel `seats` atau `orders` akan membuat setiap `INSERT`/`UPDATE` saat flash sale harus memperbarui 12 B-Tree sekaligus dan menghasilkan jauh lebih banyak WAL.
- **Kompleksitas Routing & Skema**: Memisahkan Primary/Replica dan mempartisi tabel menuntut disiplin kode aplikasi (selalu menyertakan `created_at` pada query `orders` dan memastikan mutasi/checkout hanya menyentuh Primary).

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Composite, Partial, & Covering Index**: Wajib sejak awal pada seluruh query *hot path* yang dieksekusi ribuan kali per menit (`seats`, `reservations`, `orders`, `outbox_events`), selalu diverifikasi dengan `EXPLAIN (ANALYZE, BUFFERS)`.
- **PgBouncer (`pool_mode = transaction`)**: Wajib ketika aplikasi berjalan di banyak pod/container stateless (misalnya > 10 pod Go) atau memakai arsitektur serverless/auto-scaling.
- **Range Partitioning**: Terapkan ketika tabel *append-heavy* (`orders`, `outbox_events`, `audit_logs`) diproyeksikan tumbuh melampaui puluhan juta baris atau puluhan gigabyte dan memiliki kebijakan retensi/arsip berkala.
- **Read Replica**: Terapkan ketika proporsi query baca melebihi 60–70% total beban CPU Primary atau ketika query pelaporan/riwayat mulai mengganggu latensi p99 transaksi checkout.

### Kapan Jangan Pakai
- **Jangan asal menambah index di setiap kolom**: Setiap index baru membebani throughput write dan WAL. Audit index tak terpakai secara rutin melalui `pg_stat_user_indexes` (`idx_scan = 0`).
- **Jangan mempartisi tabel kecil (< 10 juta baris / < 5 GB)**: Contohnya tabel `events` atau `ticket_tiers` yang jumlah barisnya relatif kecil—mempartisi tabel kecil justru menambah overhead planning time tanpa manfaat RAM berarti.
- **Jangan memakai Read Replica untuk validasi stok, locking kursi, atau idempotency check**: *Replication lag* sekecil 50 ms cukup untuk meloloskan transaksi ganda atau merusak konsistensi *read-your-own-writes*.
- **Jangan mengaktifkan `SERIALIZABLE` secara global untuk seluruh transaksi ticketing**: Pada kontensi tinggi flash sale, `READ COMMITTED` + *Atomic Conditional Update* + `UNIQUE` constraint jauh lebih stabil dan cepat.

---

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Pantau metrik berikut dari PostgreSQL (`pg_stat_statements`, `pg_stat_database`, `pg_stat_user_tables`, `pg_stat_replication`), PgBouncer (`SHOW POOLS`), dan Go (`sql.DBStats`):

- **Buffer Cache Hit Ratio (`blks_hit / (blks_hit + blks_read)`)**: Target produksi **> 99%** pada beban OLTP ticketing. Penurunan di bawah 95% menandakan working set/index melebihi RAM (`shared_buffers`) atau muncul query `Seq Scan` baru.
- **Top Slow & High-Total-Time Queries (`pg_stat_statements`)**: Urutkan berdasarkan `total_exec_time` dan `shared_blks_read` (bukan hanya `mean_exec_time`)—query 15 ms yang dipanggil 5.000 kali/detik jauh lebih mematikan daripada query 2 detik yang dipanggil sekali sejam.
- **PgBouncer `cl_waiting` & `maxwait` (Gauge)**: Jumlah klien Go yang antre menunggu koneksi backend PostgreSQL. Jika `cl_waiting > 0` terus-menerus atau `maxwait > 100 ms`, berarti transaksi di Primary terlalu lama atau `default_pool_size` perlu dievaluasi bersama kapasitas CPU.
- **Go `db_pool_wait_count` & `db_pool_wait_duration_seconds` (`sql.DBStats`)**: Menunjukkan seberapa sering goroutine Go menunggu slot di connection pool lokal sebelum bahkan mencapai PgBouncer.
- **Replication Lag (`pg_stat_replication`: `replay_lag` dalam detik / byte)**: Jika `replay_lag > 2 detik`, sistem harus memberi peringatan (*alert*) karena halaman riwayat/katalog di Replica mulai tampak basi bagi pengguna.
- **Dead Tuples & Autovacuum Lag (`pg_stat_user_tables`: `n_dead_tup`, `last_autovacuum`)**: Lonjakan `n_dead_tup` pada `seats`, `reservations`, atau `outbox_events` adalah sinyal awal *table/index bloat* dan naiknya `Heap Fetches`.
- **Active Lock Waits (`pg_stat_activity` `wait_event_type = 'Lock'` & `LWLock`)**: Membedakan antara *row lock contention* (logika aplikasi/hot row) vs *internal engine contention* (seperti `WALWrite` / `BufferMapping`).

---

## 9. Studi Kasus Industri Nyata

### Menyelamatkan PostgreSQL Primary dari Keruntuhan CPU 100% Saat Penjualan 50.000 Tiket Festival

- **Tantangan Rekayasa Riil (The Problem)**:
  Sebuah platform ticketing konser mengoperasikan 35 pod API Go + 12 pod Worker yang terhubung langsung ke satu instance PostgreSQL Primary (`16 vCPU, 64 GB RAM`, `max_connections = 400`). Ketika 100.000 pengguna masuk pada jam pembukaan tiket:
  1. Endpoint `/api/v1/events/:id/seats` mengeksekusi `SELECT * FROM seats WHERE event_id = $1 AND LOWER(status) = 'available'` tanpa covering index -> memicu `Seq Scan` berulang dengan ribuan `shared read`.
  2. Endpoint `/api/v1/orders/me?page=5` masih memakai `OFFSET` dan memuat detail `payments` di dalam loop `for` Go (**N+1 query**: 21 query per request).
  3. Pod Go membuka 15 koneksi masing-masing (`47 x 15 = 705` permintaan koneksi), langsung menabrak batas 400 koneksi PostgreSQL dan memicu `FATAL: sorry, too many clients already`.
  4. Tabel `outbox_events` telah menumpuk 38 juta baris `PUBLISHED` tanpa partisi sehingga Outbox Relay Worker melambat dari 3 ms menjadi 1,4 detik per batch.

- **Implementasi Solusi Industri (The Architectural Solution)**:
  1. **Indexing Terukur via `EXPLAIN (ANALYZE, BUFFERS)`**: Memasang `idx_seats_event_status_code_cov` (`INCLUDE (tier_id, reserved_until)`), partial index `idx_reservations_active_expires` (`WHERE status = 'ACTIVE'`), dan partial index `idx_outbox_pending_created` (`WHERE status = 'PENDING'`). Seluruh fungsi `LOWER()` dihapus dan data dinormalisasi ke uppercase.
  2. **Eliminasi N+1 & Deep `OFFSET`**: Endpoint riwayat order diubah ke Keyset Pagination `(created_at, id) < ($cursor)` + batch query `WHERE order_id = ANY($1)`, lalu dialihkan ke **Read Replica** melalui `DBRouter`.
  3. **Deploy PgBouncer (`pool_mode = transaction`)**: Memisahkan pool Write (`default_pool_size = 50` ke Primary) dan pool Read (`default_pool_size = 80` ke 2 Read Replica), serta menyetel `max_prepared_statements = 200` pada PgBouncer 1.22.
  4. **Range Partitioning pada `orders` & `outbox_events`**: Migrasi ke partisi bulanan/mingguan dan menjadwalkan cron `DETACH PARTITION CONCURRENTLY` + `DROP TABLE` untuk outbox > 14 hari.

- **Dampak & Hasil Sistem (The Engineering Outcome)**:
  - Beban CPU PostgreSQL Primary pada puncak penjualan berikutnya stabil di kisaran **38–48%** (sebelumnya 100% dan jatuh dalam 1 menit).
  - Query peta kursi berubah dari `Seq Scan` ratusan milidetik menjadi `Index Only Scan` sub-milidetik dengan `Heap Fetches: 0` dan *buffer cache hit ratio* bertahan di **99,6%**.
  - Nol error `too many clients` selama seluruh siklus auto-scaling dari 10 ke 50 pod Go.
  - Tidak ada satu pun insiden *overselling* karena seluruh mutasi stok/reservasi dan verifikasi pasca-pembayaran tetap diarahkan eksklusif ke Primary.

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Menjalankan `CREATE INDEX` Tanpa `CONCURRENTLY` di Produksi**:
   `CREATE INDEX` biasa mengambil `SHARE` lock pada tabel yang **memblokir seluruh `INSERT`, `UPDATE`, dan `DELETE`** sampai pembangunan index selesai (bisa beberapa menit pada tabel jutaan baris)—sama saja dengan mematikan layanan checkout.  
   *Mitigasi*: Selalu gunakan `CREATE INDEX CONCURRENTLY` di luar blok transaksi migrasi, lalu cek jika status index menjadi `INVALID` bila terjadi error.
2. **Error `prepared statement "..." already exists` / `does not exist` di PgBouncer `transaction` Mode**:
   Terjadi saat driver PostgreSQL membuat server-side prepared statement di belakang PgBouncer `< 1.21` atau saat `max_prepared_statements = 0`.  
   *Mitigasi*: Gunakan PgBouncer `>= 1.21` dengan `max_prepared_statements > 0`, atau konfigurasikan driver Go ke *simple protocol* (`PreferSimpleProtocol: true` di `pgx`).
3. **Membaca Stok atau Status Kursi dari Read Replica untuk Keputusan Checkout**:
   Karena *replication lag*, Read Replica bisa menampilkan kursi `A1` masih `AVAILABLE` padahal sudah dikunci di Primary 200 ms lalu, memicu gelombang transaksi gagal atau *read-your-own-writes* yang membingungkan pembeli setelah bayar.  
   *Mitigasi*: Pisahkan routing secara eksplisit di kode (`router.Primary()` vs `router.Replica()`); seluruh jalur reservasi, checkout, webhook, dan konfirmasi pasca-bayar wajib menyentuh Primary.
4. **Lupa Mempertimbangkan `autovacuum` pada Tabel High-Churn (`ticket_tiers`, `seats`, `outbox_events`)**:
   Pengaturan default PostgreSQL (`autovacuum_vacuum_scale_factor = 0.2`, yakni baru vacuum setelah 20% baris mati) terlalu lambat untuk tabel jutaan baris—tabel `orders` atau `seats` akan menumpuk ratusan ribu *dead tuples* dulu sebelum dibersihkan, sehingga `Heap Fetches` melonjak dan `Index Only Scan` kehilangan kecepatannya.  
   *Mitigasi*: Turunkan threshold autovacuum per-tabel untuk tabel panas, misalnya `ALTER TABLE outbox_events SET (autovacuum_vacuum_scale_factor = 0.02, autovacuum_analyze_scale_factor = 0.01);`.
5. **Menganggap `EXPLAIN` (Tanpa `ANALYZE, BUFFERS`) Sudah Cukup**:
   `EXPLAIN` biasa hanya menampilkan tebakan planner dari statistik lama dan tidak memperlihatkan apakah query membaca 5 halaman RAM atau 30.000 halaman disk.  
   *Mitigasi*: Selalu evaluasi query dengan `EXPLAIN (ANALYZE, BUFFERS)` pada dataset staging yang volumenya mendekati produksi (bungkus query mutasi di dalam `BEGIN; ... ROLLBACK;`).
6. **Menyetel `SetMaxOpenConns` Terlalu Besar atau `0` (Unlimited) di Go**:
   Nilai default `database/sql` di Go (`SetMaxOpenConns(0)`) berarti **tidak ada batas koneksi**. Saat satu query melambat di puncak flash sale, Go akan membuka ratusan koneksi baru per pod hingga PgBouncer dan PostgreSQL kolaps bersamaan.  
   *Mitigasi*: Selalu hitung dan setel secara eksplisit keempat parameter pool (`SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`, `SetConnMaxIdleTime`) sesuai kapasitas PgBouncer dan jumlah maksimum pod auto-scaling.

---

## 11. Rangkuman Singkat

1. **Rancang Index Mengikuti Pola Akses & Leftmost Prefix**: Gunakan Composite Index `(event_id, status, seat_code)` + `INCLUDE` untuk *Index Only Scan* peta kursi, Partial Index `WHERE status = 'ACTIVE'` / `WHERE status = 'PENDING'` untuk worker sweeper/outbox, serta `(user_id, created_at DESC, id DESC)` untuk riwayat order.
2. **Buktikan Setiap Query dengan `EXPLAIN (ANALYZE, BUFFERS)`**: Cari `Seq Scan`, fungsi pada kolom terindeks, `OFFSET` dalam, selisih besar antara *estimated vs actual rows*, `Heap Fetches` tinggi, dan `Buffers: shared read` besar.
3. **Hilangkan N+1 & Lindungi Koneksi dengan PgBouncer**: Ganti query di dalam loop Go dengan batch `WHERE id = ANY($1)` atau `JOIN`, batasi `database/sql` pool tiap pod, dan pasang PgBouncer `pool_mode = transaction` (dengan penanganan prepared statements yang benar).
4. **Skalakan Storage & Bacaan Secara Aman**: Terapkan Range Partitioning berdasarkan `created_at` pada `orders` dan `outbox_events` agar index panas muat di RAM dan archival cepat, alihkan query read-heavy ke **Read Replica**, namun jaga seluruh jalur checkout/stok tetap di **Primary** menggunakan isolasi `READ COMMITTED` + kendali konkurensi eksplisit.
5. **Interview Takeaway**: *"Optimasi PostgreSQL untuk sistem ticketing 100.000 user bukan sekadar menambah spesifikasi server, melainkan menyelaraskan 5 lapisan sekaligus: (1) Composite, Partial, & Covering Index (`INCLUDE`) yang diverifikasi dengan `EXPLAIN (ANALYZE, BUFFERS)` hingga `Index Only Scan` + `shared hit`, (2) eliminasi N+1 (`ANY($1)`) dan deep `OFFSET` (Keyset Pagination), (3) PgBouncer `pool_mode = transaction` + Go pool tuning untuk mencegah connection exhaustion, (4) Range Partitioning pada `orders`/`outbox_events` agar working set muat di RAM dan bebas vacuum bloat, serta (5) pemisahan Read Replica untuk beban baca non-kritis sambil mengunci semua checkout dan cek stok otoritatif di Primary dengan `READ COMMITTED` agar tidak pernah terjadi replication-lag overselling."*

---

**Navigasi Bab:**
- Bab Sebelumnya: [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.md)
- Bab Selanjutnya: [12. Monitoring & Observability](../12-monitoring-and-observability/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
