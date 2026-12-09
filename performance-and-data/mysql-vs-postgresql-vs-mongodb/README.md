# MySQL vs PostgreSQL vs MongoDB

## 1. Skenario Sistem Nyata

Pada sebuah platform e-commerce multi-kategori yang menangani **25.000 request per detik**, tim backend membangun tiga modul inti dengan karakteristik beban kerja yang sangat berbeda:

1. **Modul Checkout & Pembukuan Finansial (`orders`, `payments`, `ledger`)**: Membutuhkan transaksi ACID ketat lintas tabel, query analitik agregasi (`JOIN`, `GROUP BY`, *Window Functions*), dan constraint integritas mutlak tanpa toleransi data kotor.
2. **Modul Profil Pengguna & CMS Konten (*Read-Heavy OLTP*)**: Didominasi operasi pencarian langsung berdasarkan Primary Key (`WHERE id = ?`) dengan rasio baca:tulis sebesar 95:5 dan puluhan *read replica* untuk menyebar beban trafik.
3. **Modul Katalog Produk Dinamis & Event Log**: Menyimpan 10 juta produk dari ratusan kategori berbeda—sepatu punya atribut `size` & `color`, laptop punya `cpu`, `ram_gb`, `gpu`, sementara makanan punya `expiry_date` & `halal_cert`—yang atributnya terus bertambah setiap minggu.

Kesalahan umum tim backend adalah memilih database hanya berdasarkan kebiasaan ("dari dulu pakai MySQL" atau "lagi tren MongoDB") tanpa memahami arsitektur internal *storage engine* masing-masing:
- Memakai **MySQL InnoDB** dengan Primary Key `UUID v4` acak memicu *clustered index page splitting* dan lonjakan disk I/O.
- Memakai **PostgreSQL** langsung dari 50 pod Go tanpa PgBouncer menguras RAM karena arsitektur *process-per-connection* (`fork()`).
- Memakai **MongoDB** untuk pembukuan transaksi finansial multi-koleksi memaksa *multi-document distributed transactions* yang lambat dan kompleks dibanding RDBMS.

**Solusi dengan Pemilihan Database Berbasis Karakteristik Engine:**
Memahami arsitektur internal, **kelebihan, dan kekurangan** masing-masing dari **MySQL (InnoDB)**, **PostgreSQL**, dan **MongoDB (WiredTiger)** memungkinkan arsitek backend memilih satu engine yang paling tepat—atau memadukannya secara sadar sesuai pola akses data.

## 2. Apa Itu dan Buat Apa?

Ketiga database ini merupakan tulang punggung mayoritas sistem backend modern, namun dibangun dengan filosofi penyimpanan (*storage engine*) dan model konkurensi yang sangat berbeda:

1. **MySQL (InnoDB Storage Engine)**:
   Database relasional (RDBMS) open-source paling populer untuk aplikasi web OLTP. InnoDB menyimpan data tabel secara fisik **menyatu di dalam struktur B-Tree Primary Key (*Clustered Index*)**, menggunakan model **thread-per-connection**, menangani MVCC lewat **Undo Log**, dan memakai level isolasi default `REPEATABLE READ` (dengan *Gap Locks / Next-Key Locks*).
2. **PostgreSQL**:
   Object-Relational Database Management System (ORDBMS) kelas enterprise yang unggul dalam kepatuhan standar SQL, query analitik kompleks, dan ekstensi kaya (`JSONB`, `PostGIS`, `pgvector`). PostgreSQL menyimpan baris di **Heap Table** terpisah dari semua index (setiap index menunjuk lokasi fisik *CTID*), memakai model **process-per-connection (`fork()`)**, menangani MVCC dengan menyimpan versi baris lama (*dead tuples*) yang dibersihkan `AUTOVACUUM`, dan menggunakan isolasi default `READ COMMITTED`.
3. **MongoDB (WiredTiger Storage Engine)**:
   Database NoSQL berbasis **Document Store** yang menyimpan data dalam format **BSON** (*Binary JSON*). Alih-alih memecah satu entitas ke banyak tabel terpisah, data terkait disimpan menyatu (*embedded document*), mendukung skema fleksibel tanpa migrasi DDL kaku, serta dirancang sejak awal dengan **Replica Set failover otomatis** dan **Native Horizontal Sharding**.

## 3. Kenapa Harus Dipahami di High-Throughput?

Pada trafik produksi berskala tinggi, perbedaan internal ketiga engine ini berdampak langsung ke performa, stabilitas, dan biaya infrastruktur:

1. **Pola Lookup & Write Amplification**: Di MySQL InnoDB, membaca baris via Primary Key hanya butuh 1 penelusuran B-Tree (*single lookup*), tetapi *secondary index* menyimpan nilai PK sehingga PK berukuran besar membengkakkan semua index. Di PostgreSQL, setiap `UPDATE` menciptakan versi baris baru di heap dan memicu pembaruan index (kecuali *HOT update*), sehingga membutuhkan tuning `AUTOVACUUM`.
2. **Efisiensi Koneksi & Memori**: MySQL menangani ribuan koneksi langsung jauh lebih ringan (berbasis *thread*) dibanding PostgreSQL (berbasis proses OS via `fork()` yang wajib dipasangkan dengan PgBouncer di skala tinggi). Sementara MongoDB menggunakan driver connection pool internal dengan *document-level locking* pada WiredTiger.
3. **Skalabilitas Tulis Horizontal (*Write Scaling*)**: MySQL dan PostgreSQL sangat kuat untuk *scale-up* vertikal dan *read replicas*, tetapi *write sharding* membutuhkan tooling tambahan (seperti Vitess untuk MySQL atau Citus untuk PostgreSQL). MongoDB menyediakan *auto-sharding* bawaan untuk mendistribusikan beban tulis ke banyak shard node.
4. **Menghindari Over-Engineering Polyglot**: Banyak tim buru-buru menambahkan MongoDB hanya untuk menyimpan payload JSON dinamis, padahal **PostgreSQL `JSONB` + GIN Index** sering kali sudah cukup tanpa menambah operasional cluster database kedua.

## 4. Cara Kerjanya (Perbandingan Penyimpanan Fisik 3 Engine)

```
+-------------------------------------------------------------------------+
| 1. MySQL (InnoDB) - Clustered Index B-Tree                              |
+-------------------------------------------------------------------------+
  [Secondary Index: idx_sku]           [Primary Key B-Tree (Clustered)]
  +------------------------+           +--------------------------------+
  | sku="LAP-01" -> PK=105 | --------> | PK=105 | name="Laptop" | ...   |
  +------------------------+           | (Data baris MENYATU di leaf!)  |
                                       +--------------------------------+
  * Lookup by PK: 1x lompatan B-Tree (sangat cepat).
  * Lookup by Secondary Index: 2x penelusuran B-Tree (Secondary -> PK).
  * MVCC: versi lama disimpan di Undo Log; UPDATE in-place lebih hemat bloat.

+-------------------------------------------------------------------------+
| 2. PostgreSQL - Heap Table + Index CTID                                 |
+-------------------------------------------------------------------------+
  [PK Index / Secondary / GIN JSONB]   [Heap Table (Unordered Pages)]
  +--------------------------------+   +--------------------------------+
  | id=105   -> CTID (page 4, #2)  |-->| (4,#2) id=105, specs={"ram":16}|
  | specs@>  -> CTID (page 4, #2)  |   | (4,#1) id=105 (dead tuple lama)|
  +--------------------------------+   +--------------------------------+
  * Semua index (PK & Secondary) setara, menunjuk langsung ke CTID di Heap.
  * MVCC: UPDATE menulis tuple baru; dead tuple lama dibersihkan AUTOVACUUM.

+-------------------------------------------------------------------------+
| 3. MongoDB (WiredTiger) - Embedded BSON Document & Native Sharding      |
+-------------------------------------------------------------------------+
  [Go App] --> [mongos Router] --(hash shard key: category_id)--> [Shard 2]
                                                                      |
               +------------------------------------------------------+
               v
  +-----------------------------------------------------------------------+
  | BSON Document (Collection: products)                                  |
  | { "_id": ObjectId("..."), "sku": "LAP-01", "price_cents": 15000000,   |
  |   "specs": { "cpu": "M4", "ram_gb": 16, "ports": ["USB-C", "HDMI"] } }|
  +-----------------------------------------------------------------------+
  * 1 dokumen utuh terbaca dalam 1 operasi tanpa JOIN multi-tabel.
  * Skalabilitas tulis horizontal bawaan melalui sharding berbasis shard key.
```

## 5. Cuplikan Logika Inti (Implementasi Go untuk MySQL, PostgreSQL, & MongoDB)

Berikut perbandingan kode Go pada domain yang sama: menyimpan produk dengan atribut spesifikasi dinamis dan melakukan pencarian berdasarkan atribut tersebut di ketiga database.

### 1. MySQL (`database/sql` + InnoDB Transaction & JSON)

```go
package main

import (
	"context"
	"database/sql"
	"encoding/json"
	"fmt"
)

type Product struct {
	SKU        string         `json:"sku" bson:"sku"`
	Name       string         `json:"name" bson:"name"`
	PriceCents int64          `json:"price_cents" bson:"price_cents"`
	Specs      map[string]any `json:"specs" bson:"specs"`
}

// CreateProductMySQL menggunakan placeholder '?' dan transaksi InnoDB
func CreateProductMySQL(ctx context.Context, db *sql.DB, p Product) error {
	specsJSON, err := json.Marshal(p.Specs)
	if err != nil {
		return err
	}

	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	// MySQL menyimpan kolom JSON, dapat diindeks lewat Generated Column + B-Tree
	_, err = tx.ExecContext(ctx, `
		INSERT INTO products (sku, name, price_cents, specs)
		VALUES (?, ?, ?, ?)
	`, p.SKU, p.Name, p.PriceCents, string(specsJSON))
	if err != nil {
		return fmt.Errorf("mysql insert gagal: %w", err)
	}

	return tx.Commit()
}
```

### 2. PostgreSQL (`database/sql` + `JSONB` & GIN Containment Query `@>`)

```go
// CreateAndFindBySpecPostgres menggabungkan integritas relasional dengan query JSONB cepat
func CreateAndFindBySpecPostgres(ctx context.Context, db *sql.DB, p Product, filterJSON string) ([]string, error) {
	specsJSON, err := json.Marshal(p.Specs)
	if err != nil {
		return nil, err
	}

	// 1. Insert relasional dengan kolom JSONB (binary JSON yang terindeks GIN)
	_, err = db.ExecContext(ctx, `
		INSERT INTO products (sku, name, price_cents, specs)
		VALUES ($1, $2, $3, $4::jsonb)
	`, p.SKU, p.Name, p.PriceCents, string(specsJSON))
	if err != nil {
		return nil, fmt.Errorf("postgres insert gagal: %w", err)
	}

	// 2. Cari produk dengan atribut dinamis memakai operator @> (memanfaatkan GIN Index!)
	// Contoh filterJSON: `{"ram_gb": 16}`
	rows, err := db.QueryContext(ctx, `
		SELECT sku FROM products
		WHERE specs @> $1::jsonb
		LIMIT 20
	`, filterJSON)
	if err != nil {
		return nil, err
	}
	defer rows.Close()

	var skus []string
	for rows.Next() {
		var sku string
		if err := rows.Scan(&sku); err != nil {
			return nil, err
		}
		skus = append(skus, sku)
	}
	return skus, rows.Err()
}
```

### 3. MongoDB (`go.mongodb.org/mongo-driver/mongo` — Embedded BSON Document)

```go
package main

import (
	"context"
	"fmt"

	"go.mongodb.org/mongo-driver/bson"
	"go.mongodb.org/mongo-driver/mongo"
)

// CreateAndFindBySpecMongo menyimpan struct Go langsung sebagai BSON tanpa migrasi kolom
func CreateAndFindBySpecMongo(ctx context.Context, col *mongo.Collection, p Product, minRAM int) ([]Product, error) {
	// 1. Insert dokumen BSON langsung — atribut dinamis di p.Specs otomatis tersimpan native
	if _, err := col.InsertOne(ctx, p); err != nil {
		return nil, fmt.Errorf("mongodb insert gagal: %w", err)
	}

	// 2. Query langsung ke nested field specs.ram_gb menggunakan dot-notation + index
	cursor, err := col.Find(ctx, bson.M{
		"specs.ram_gb": bson.M{"$gte": minRAM},
	})
	if err != nil {
		return nil, err
	}
	defer cursor.Close(ctx)

	var results []Product
	if err := cursor.All(ctx, &results); err != nil {
		return nil, err
	}
	return results, nil
}
```

**Penjelasan Singkat Perbedaan Kode:**
- Di **MySQL**, struktur kolom kaku dengan placeholder `?`; pencarian ke field dalam JSON biasanya memerlukan *Generated Column* yang diindeks B-Tree.
- Di **PostgreSQL**, tabel tetap menjaga integritas ACID/Foreign Key sekaligus mampu melakukan filter JSON dinamis cepat melalui `JSONB` dan operator `@>` yang didukung *GIN Index*.
- Di **MongoDB**, struct Go langsung diserialisasi menjadi dokumen BSON tanpa `json.Marshal` manual atau migrasi kolom, dan field bersarang (`specs.ram_gb`) dapat langsung di-query serta diindeks secara native.

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Matriks Perbandingan Head-to-Head

| Dimensi | MySQL (InnoDB) | PostgreSQL | MongoDB (WiredTiger) |
| :--- | :--- | :--- | :--- |
| **Model Data** | Relasional (Tabel kaku + kolom JSON) | Object-Relational (Tabel + `JSONB` native) | Document Store (BSON fleksibel) |
| **Storage Engine** | Clustered Index B-Tree (PK = data) | Heap Table + Index menunjuk CTID | WiredTiger B-Tree + compression |
| **Model Koneksi** | Thread-per-connection (ringan) | Process-per-connection (`fork()`, butuh PgBouncer) | Connection pool driver + thread |
| **Mekanisme MVCC** | Undo Log (update in-place, minim bloat) | Multi-version tuples (butuh `AUTOVACUUM`) | Snapshot isolation di WiredTiger |
| **Isolasi Default** | `REPEATABLE READ` (ada Gap Locks) | `READ COMMITTED` (tanpa Gap Locks) | Read/Write Concern per operasi |
| **Transaksi ACID** | Sangat kuat (multi-tabel) | Sangat kuat + DDL transaksional | Didukung (multi-doc lebih mahal) |
| **Query Kompleks / JOIN** | Baik untuk OLTP standar | Terbaik (CTE, Window Fn, Partial/GIN Index) | Terbatas (`$lookup` lambat di skala besar) |
| **Horizontal Write Scale** | Sulit native (butuh Vitess / ProxySQL) | Sulit native (butuh Citus / app sharding) | Native Auto-Sharding + Replica Set |

### MySQL (InnoDB)

**Kelebihan:**
- **Primary Key Lookup Sangat Cepat**: Karena data menyatu dengan B-Tree Primary Key (*Clustered Index*), pencarian berbasis `id` tidak membutuhkan lompatan ekstra ke heap.
- **Overhead Koneksi Lebih Rendah**: Arsitektur *thread-per-connection* memungkinkan MySQL menangani lebih banyak koneksi paralel secara langsung tanpa langsung memerlukan connection pooler eksternal seperti PgBouncer.
- **Minim Table Bloat pada Update Berat**: Mekanisme *Undo Log* melakukan pembaruan *in-place* pada halaman data, sehingga tidak memproduksi tumpukan *dead tuples* sebesar PostgreSQL pada tabel dengan update ekstrem.
- **Ekosistem & Operasi Sangat Matang**: Mudah ditemukan di hampir semua cloud provider, replikasi *binlog* (CDC) sangat teruji, dan akrab bagi mayoritas tim engineering.

**Kekurangan:**
- **Query Planner & Fitur SQL Lebih Terbatas dibanding PostgreSQL**: Kurang optimal untuk query analitik sangat kompleks, tidak memiliki *Partial Index* native, dan dukungan tipe data/ekstensi khusus jauh lebih sedikit.
- **Risiko Gap Lock Deadlock pada Isolasi Default**: Default `REPEATABLE READ` menggunakan *Next-Key / Gap Locks* yang sering memicu deadlock tak terduga saat banyak `INSERT`/`UPDATE` paralel menyasar rentang index yang berdekatan.
- **Penalti Besar Jika Primary Key Acak**: Karena sifat *Clustered Index*, memakai `UUID v4` acak sebagai Primary Key menyebabkan fragmentasi halaman (*page splitting*) dan membengkakkan ukuran seluruh *secondary index*.
- **Dukungan JSON Lebih Lemah dari `JSONB`**: Kolom `JSON` di MySQL tidak memiliki *GIN Index* sefleksibel PostgreSQL; mengindeks properti JSON memerlukan *Virtual/Stored Generated Columns*.

### PostgreSQL

**Kelebihan:**
- **Standar Emas Konsistensi & Fitur SQL**: Kepatuhan ANSI SQL tertinggi, mendukung DDL transaksional (`BEGIN; ALTER TABLE ...; ROLLBACK;`), *Partial Index*, *Covering Index (`INCLUDE`)*, *Window Functions*, CTE, dan *Exclusion Constraints*.
- **Hybrid Relasional + Dokumen Terbaik (`JSONB` + GIN)**: Sanggup menyimpan dan mengindeks dokumen JSON dinamis dengan performa tinggi di dalam database ACID yang sama, sering kali menghilangkan kebutuhan menambah MongoDB.
- **Ekosistem Ekstensi Luar Biasa**: Dapat diperluas menjadi database geospasial (`PostGIS`), time-series (`TimescaleDB`), hingga pencarian vektor AI (`pgvector`) tanpa mengganti engine.
- **Konkurensi MVCC Tanpa Gap Lock Deadlock**: Default `READ COMMITTED` tidak mengunci celah (*gap*) antar baris saat `SELECT ... FOR UPDATE`, membuatnya lebih mudah diprediksi untuk workload *high-contention* seperti reservasi atau ledger.

**Kekurangan:**
- **Boros RAM untuk Koneksi Langsung**: Model *process-per-connection* (`fork()`) membuat ratusan atau ribuan koneksi aplikasi langsung cepat menguras memori; di produksi hampir wajib memasang PgBouncer.
- **Table Bloat & Beban `AUTOVACUUM`**: Karena setiap `UPDATE` menulis versi baris baru (*tuple*) ke heap, tabel yang sering di-update cepat membengkak dan membutuhkan tuning `AUTOVACUUM` (serta kewaspadaan terhadap *Transaction ID Wraparound*).
- **Write Amplification pada Index**: Jika kolom yang terindeks ikut diperbarui, seluruh index pada tabel harus diperbarui dengan CTID baru (kecuali memenuhi syarat *HOT update*).
- **Horizontal Write Sharding Tidak Native**: Sama seperti MySQL, penskalaan tulis lintas banyak node membutuhkan ekstensi seperti Citus atau sharding di lapisan aplikasi.

### MongoDB (WiredTiger)

**Kelebihan:**
- **Skema Fleksibel & Iterasi Produk Cepat**: Menyimpan data heterogen (seperti katalog produk multi-atribut atau CMS) tanpa migrasi `ALTER TABLE` yang berisiko mengunci tabel raksasa.
- **Pembacaan Entitas Kompleks dalam 1 Lookup**: Pola *embedded document* menyimpan objek induk beserta anak-anaknya dalam satu dokumen BSON, memangkas kebutuhan `JOIN` lintas banyak tabel.
- **Horizontal Scaling & High Availability Bawaan**: Fitur *Replica Set* (auto-failover) dan *Native Sharding* terintegrasi langsung sejak desain awal, memudahkan distribusi *write throughput* dan penyimpanan multi-terabyte.
- **Ergonomis untuk Developer Modern**: Format BSON memetakan langsung ke struct Go / objek JSON API dengan *Aggregation Pipeline* yang ekspresif untuk transformasi dokumen.

**Kekurangan:**
- **Buruk untuk Relasi Kompleks & Banyak `JOIN`**: Operasi `$lookup` lintas koleksi (terutama lintas shard) jauh lebih lambat dibanding `JOIN` RDBMS; relasi *many-to-many* sering berakhir menjadi denormalisasi rumit dan duplikasi data yang rawan inkonsisten.
- **Biaya Transaksi Multi-Dokumen Lebih Mahal**: Meskipun MongoDB mendukung transaksi ACID multi-dokumen, performanya jauh lebih berat dibanding RDBMS (terutama di cluster *sharded*) dan tidak dirancang sebagai pengganti ledger finansial ketat.
- **Batas Ukuran Dokumen 16 MB & Konsumsi RAM Besar**: Dokumen tunggal tidak boleh melebihi 16 MB (bahaya *unbounded array*), dan setiap dokumen mengulang nama *field key* secara fisik sehingga footprint penyimpanan & RAM WiredTiger sering lebih besar.
- **Risiko Data Kotor Tanpa Disiplin Schema Validation**: Sifat *schemaless* dapat menjadi bumerang di tim besar—satu bug deploy bisa menulis tipe data berbeda (`"100"` string vs `100` integer) pada field yang sama jika `JSON Schema Validation` tidak diaktifkan.

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Panduan Keputusan Praktis

- **Pilih PostgreSQL (Default Terbaik untuk Mayoritas Backend Modern)** jika:
  - Membangun sistem finansial, pembayaran, e-commerce, ticketing, SaaS B2B, atau aplikasi dengan relasi data kuat dan query analitik kompleks.
  - Membutuhkan kombinasi data relasional ketat **sekaligus** atribut JSON dinamis (`JSONB` + GIN Index)—dalam banyak kasus, ini sudah menggantikan kebutuhan menambah MongoDB.
- **Pilih MySQL (InnoDB)** jika:
  - Beban kerja didominasi OLTP sederhana dengan lookup Primary Key super tinggi, update baris intensif yang ingin meminimalkan *vacuum/bloat*, atau tim/infrastruktur perusahaan sudah matang dengan ekosistem MySQL / PlanetScale / Vitess.
- **Pilih MongoDB** jika:
  - Struktur data benar-benar polimorfik dan berubah cepat (katalog marketplace ekstrem, CMS, profil konfigurasi dinamis, *event/audit ingestion* besar) yang mayoritas diakses sebagai satu dokumen utuh tanpa banyak relasi lintas entitas.
  - Membutuhkan *native horizontal sharding* sejak awal untuk volume tulis dan penyimpanan yang melampaui kapasitas satu mesin vertikal.

### Kapan Jangan Pakai
- **Jangan memilih MongoDB** hanya karena "malas mendesain skema awal" pada sistem yang sebenarnya sangat relasional (transaksi order, dompet, akuntansi)—utang teknis inkonsistensi datanya akan jauh lebih mahal di kemudian hari.
- **Jangan memilih PostgreSQL tanpa Connection Pooler** di arsitektur microservices Kubernetes dengan puluhan pod yang membuka ratusan koneksi masing-masing.
- **Jangan memilih MySQL** jika aplikasi sangat bergantung pada query JSON kompleks, *Partial Index*, atau ekosistem ekstensi seperti `PostGIS` / `pgvector`.

> Baca juga perbandingan paradigma makro di [SQL vs NoSQL](../sql-vs-nosql/README.md) serta bedah mendalam arsitektur internal Postgres di [PostgreSQL](../../tools-and-technologies/postgresql/README.md).

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

- **MySQL — `mysql_global_status_innodb_buffer_pool_reads` vs `read_requests` (Ratio)**: Mengukur *Buffer Pool Hit Ratio* (target > 99%). Penurunan tajam berarti working set tidak lagi muat di RAM dan disk I/O melonjak.
- **MySQL — `mysql_global_status_innodb_deadlocks` (Counter)**: Mendeteksi lonjakan deadlock (sering dipicu *Gap Locks* pada `REPEATABLE READ`).
- **PostgreSQL — `pg_stat_user_tables_n_dead_tup` & `pg_stat_activity` Waiting on `Lock` (Gauge)**: Memantau penumpukan *dead tuples* (tanda `AUTOVACUUM` tertinggal) serta koneksi yang tertahan menunggu kunci.
- **MongoDB — `mongodb_ss_wt_cache_bytes_currently_in_the_cache` & Eviction Rate (Gauge/Rate)**: Jika utilisasi cache WiredTiger melewati 80–95%, thread aplikasi terpaksa ikut melakukan *eviction* sehingga latensi p99 melonjak drastis.
- **MongoDB — `mongodb_replset_member_optime_date` Lag (Gauge)**: Memantau jeda replikasi antar node Primary dan Secondary di Replica Set.

## 9. Studi Kasus Industri Nyata

### Konsolidasi dan Penempatan Ulang Datastore pada Platform E-Commerce 18 Juta SKU

- **Tantangan Rekayasa Riil (The Problem)**:
  Sebuah platform marketplace awalnya membangun seluruh layanan di atas **MongoDB** agar cepat meluncurkan katalog produk dengan ratusan variasi atribut per kategori. Saat transaksi tumbuh menjadi 15.000 order/jam, tim menghadapi dua masalah kritis: pertama, fitur dompet merchant, refund parsial, dan laporan rekonsiliasi keuangan membutuhkan konsistensi lintas 5 koleksi sehingga *multi-document transactions* MongoDB memicu *write conflict* berulang dan latensi checkout p99 menembus 2,8 detik. Kedua, di sisi lain, layanan autentikasi dan sesi pengguna di tim terpisah yang memakai **MySQL InnoDB** mengalami lonjakan I/O 4x lipat setelah migrasi Primary Key dari `BIGINT AUTO_INCREMENT` ke `UUID v4` acak.

- **Implementasi Solusi Industri (The Architectural Solution)**:
  1. **Pemindahan Domain Finansial & Order ke PostgreSQL (+ PgBouncer)**: Seluruh tabel transaksional (`orders`, `payments`, `merchant_ledgers`) dipindahkan ke **PostgreSQL** untuk memanfaatkan transaksi ACID deterministik, *Partial Index*, dan query rekonsiliasi analitik. PgBouncer mode `transaction` dipasang di depan agar 40 pod Go hanya memakai 80 koneksi server PostgreSQL.
  2. **Pemanfaatan MongoDB Khusus pada Kekuatannya**: MongoDB dipertahankan secara terfokus untuk **Product Catalog Service** (18 juta dokumen produk dengan atribut sangat polimorfik dan *embedded variant specs*) dengan *shard key* komposit `(merchant_id, category_id)` serta mengaktifkan `JSON Schema Validation` ketat.
  3. **Perbaikan Clustered Index di MySQL**: Pada layanan user/CMS yang tetap berjalan di **MySQL InnoDB**, Primary Key `UUID v4` acak diganti menjadi **UUIDv7** (terurut kronologis) sehingga operasi insert kembali berurutan di ujung B-Tree tanpa *page splitting*.

- **Dampak & Hasil Sistem (The Engineering Outcome)**:
  - Latensi checkout p99 turun dari **2.800ms** menjadi **42ms** dengan **0 kasus** inkonsistensi saldo rekonsiliasi.
  - Disk write IOPS pada cluster MySQL anjlok **68%** setelah beralih dari UUIDv4 ke UUIDv7 berurutan.
  - Tim katalog tetap dapat meluncurkan kategori produk baru dalam hitungan jam di MongoDB tanpa migrasi DDL yang membahayakan database transaksi utama.

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **MySQL: Memakai `UUID v4` Acak sebagai Primary Key InnoDB**: Karena InnoDB menyimpan seluruh baris secara fisik mengikuti urutan PK (*Clustered Index*), insert UUID acak memaksa mesin menyisipkan data di tengah halaman B-Tree secara acak—memicu *page splitting*, fragmentasi disk, dan melambatkan insert hingga berkali-kali lipat.  
   *Solusi*: Gunakan `BIGINT AUTO_INCREMENT`, `ULID`, atau `UUIDv7` yang terurut secara kronologis (dan simpan sebagai `BINARY(16)`, bukan `VARCHAR(36)`).
2. **PostgreSQL: Lupa Memasang PgBouncer & Mengabaikan `AUTOVACUUM`**: Membuka 1.000 koneksi langsung dari pod Go ke PostgreSQL menghabiskan gigabyte RAM untuk proses `fork()` dan memperburuk *context switching* CPU. Sementara tabel dengan update tinggi tanpa tuning `autovacuum_vacuum_scale_factor` akan membengkak drastis (*table bloat*).  
   *Solusi*: Selalu pasang PgBouncer di produksi dan pantau metrik `n_dead_tup` pada tabel yang sering di-update.
3. **MongoDB: Anti-Pattern *Unbounded Array* (> 16 MB) & *Hot Shard Key***: Menyimpan seluruh riwayat komentar atau log transaksi selamanya di dalam satu array dokumen hingga menyentuh batas keras 16 MB, atau memilih `created_at` monotonik sebagai *shard key* yang membuat 100% operasi tulis menumpuk di 1 shard terakhir (*hot shard*).  
   *Solusi*: Pisahkan data yang tumbuh tak terbatas ke koleksi terpisah (*bucket/reference pattern*) dan pilih *shard key* ber-kardinalitas tinggi serta distribusi tulis merata.
4. **Salah Kaprah "MongoDB Lebih Cepat dari SQL"**: Pada query berelasi atau transaksi multi-entitas, MongoDB justru sering lebih lambat daripada PostgreSQL/MySQL yang terindeks dengan benar. Kecepatan database selalu ditentukan oleh kecocokan model data dan pola index, bukan label SQL vs NoSQL.

## 11. Rangkuman Singkat

1. **MySQL (InnoDB)** unggul di workload OLTP klasik dengan PK lookup super cepat (*Clustered Index*), overhead koneksi rendah (*thread-based*), dan minim *table bloat* pada update berat—tetapi lemah pada query analitik/JSON kompleks dan sensitif terhadap PK acak serta *Gap Lock deadlock*.
2. **PostgreSQL** adalah pilihan *general-purpose* terkuat untuk backend modern berkat kepatuhan SQL penuh, transaksi ACID, ekstensi kaya, dan kemampuan hybrid **`JSONB` + GIN Index**—dengan syarat wajib disiplin menggunakan **PgBouncer** dan merawat **`AUTOVACUUM`**.
3. **MongoDB (WiredTiger)** bersinar untuk data dokumen polimorfik yang dibaca utuh tanpa banyak `JOIN` serta kebutuhan **native horizontal sharding**—namun bukan pilihan ideal untuk relasi kompleks atau pembukuan transaksi finansial multi-entitas.
4. **Pilih Sesuai Pola Akses, Bukan Tren**: Mulai dari satu database relasional yang kuat (umumnya PostgreSQL) saat arsitektur masih berkembang, dan baru tambahkan MongoDB atau MySQL terpisah jika profil beban kerja benar-benar membuktikan keunggulan arsitekturalnya.
