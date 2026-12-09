# 04. Redis & Caching Strategy

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada platform penjualan tiket konser berskala nasional, tepat pukul 10:00:00 ketika gerbang penjualan (`sale_opens_at`) dibuka, sebanyak **100.000 concurrent users** memperebutkan **5.000 tiket konser** yang tersebar pada beberapa kategori *General Admission* di tabel `ticket_tiers` dan kursi bernomor VIP (seperti `A1`) di tabel `seats`.

Profil trafik pada detik-detik pertama sangat timpang dan brutal:
1. **Lonjakan Read-Heavy (>90% trafik)**: Ratusan ribu pengguna me-refresh halaman detail konser (`GET /events/{id}`) secara bersamaan. Setiap request memicu `JOIN` ke tabel `events` dan `ticket_tiers` untuk menampilkan jadwal, venue, harga, dan daftar kategori.
2. **Lonjakan Write-Contention pada Stok & Kursi**: Puluhan ribu pengguna secara serentak menekan tombol *"Pesan Tiket"* untuk kategori tiket yang sama (`stock:tier:{tier_id}`) atau mengeklik kursi VIP yang sama (`A1`).

Jika seluruh trafik baca dan tulis tersebut diteruskan mentah-mentah ke PostgreSQL:
- CPU PostgreSQL langsung menembus 100% hanya untuk mengulang query `SELECT` yang mengembalikan metadata konser yang **identik** bagi 100.000 pengguna.
- Sebanyak 95.000 permintaan pembelian yang pasti gagal (karena hanya tersedia 5.000 tiket) membanjiri *connection pool* PostgreSQL, membuat 5.000 pembeli sah ikut mengalami timeout.
- Transaksi `SELECT ... FOR UPDATE` pada baris `seats` (`A1`) menciptakan antrean *row lock* panjang yang menyandera slot koneksi database.

**Solusi dengan Redis & Caching Strategy:**
Sistem menempatkan **Redis** di depan PostgreSQL dalam dua peran strategis yang saling melengkapi:
1. **Lapisan Cache Baca (*Read Cache*)**: Menyimpan metadata event dan daftar tier di key `event:detail:{event_id}` dengan pola *Cache-Aside*, `singleflight`, dan *TTL + jitter* agar 99% trafik baca selesai di RAM dalam <1ms.
2. **Fast-Path Gatekeeper & Koordinator Konkurensi**: Menggunakan **Lua Script atomik** pada key `stock:tier:{tier_id}` untuk menyaring kelebihan permintaan di memori, serta **Distributed Lock** (`lock:seat:{event_id}:{seat_code}`) untuk meredam perebutan kursi bernomor, sementara **PostgreSQL tetap menjadi *authoritative source of truth*** untuk integritas akhir stok tiket.

---

## 2. Apa Itu dan Buat Apa?

**Redis (Remote Dictionary Server)** adalah *in-memory data structure store* berkecepatan sub-milidetik yang digunakan dalam arsitektur ticketing sebagai **cache berkecepatan tinggi**, **atomic counter**, **distributed lock manager**, dan **rate limiter / waiting room coordinator**.

Untuk materi fondasi tiap komponen secara terpisah, lihat juga referensi kamus:
- [Redis (Tools & Technologies)](../../../tools-and-technologies/redis/README.md)
- [Caching Strategies (Performance & Data)](../../../performance-and-data/caching/README.md)
- [Distributed Locking (Resilience & Fault Tolerance)](../../../resilience-and-fault-tolerance/distributed-locking/README.md)

### 2.1 Arsitektur Internal Redis

Kecepatan Redis (mampu melayani puluhan hingga ratusan ribu operasi per detik per node) bukan kebetulan, melainkan hasil empat keputusan desain inti:

1. **Single-Threaded Event Loop (Eksekusi Perintah)**:
   Seluruh eksekusi perintah manipulasi data di Redis berjalan pada **satu thread utama**. Karena hanya satu perintah dieksekusi pada satu waktu, Redis tidak memerlukan *mutex lock* antar-thread pada struktur data internalnya dan bebas dari biaya *context switching* CPU. Implikasi terpenting bagi backend engineer: **setiap perintah tunggal dan setiap Lua script dieksekusi secara atomik penuh tanpa bisa disela perintah lain**. *(Catatan: Mulai Redis 6+, Redis mendukung optional **I/O threads** khusus untuk membaca/parsing socket jaringan dan menulis response, namun eksekusi perintah inti tetap strictly single-threaded).*
2. **I/O Multiplexing (`epoll` / `kqueue`)**:
   Satu thread event loop dapat melayani puluhan ribu koneksi TCP secara bersamaan menggunakan mekanisme kernel *I/O multiplexing* (`epoll` di Linux, `kqueue` di macOS/BSD). Redis hanya memproses socket yang benar-benar siap baca/tulis tanpa memblokir koneksi lain.
3. **In-Memory Storage**:
   Seluruh dataset aktif disimpan di RAM dengan struktur data teroptimasi (SDS string, hash table, skiplist untuk Sorted Set). Akses RAM berada di kisaran ratusan nanodetik, ribuan kali lebih cepat dibandingkan *random disk I/O* dan overhead MVCC/WAL pada RDBMS.
4. **Trade-off Persistensi (RDB vs AOF)**:
   Meskipun berbasis RAM, Redis menyediakan dua mekanisme persistensi ke disk yang masing-masing punya kompromi:
   - **RDB (*Redis Database Snapshot*)**: Menyimpan *point-in-time snapshot* biner secara periodik (misalnya tiap 5 menit) melalui proses `fork()` sistem operasi (*Copy-on-Write*). Keunggulan: file ringkas dan waktu restart/recovery cepat. Kekurangan: jika server crash di antara jadwal snapshot, **seluruh perubahan sejak snapshot terakhir hilang**; proses `fork()` pada RAM besar juga bisa memicu lonjakan latensi (*latency spike*).
   - **AOF (*Append-Only File*)**: Mencatat setiap perintah tulis ke log disk. Mode `appendfsync everysec` (standar produksi) melakukan `fsync` tiap 1 detik sehingga berisiko kehilangan maksimal ~1 detik transaksi saat host mati mendadak. Mode `appendfsync always` memaksa `fsync` tiap perintah sehingga throughput anjlok drastis. Redis modern biasanya memakai mode **Hybrid (`aof-use-rdb-preamble yes`)**, namun tetap tidak memberikan jaminan ACID sekuat WAL PostgreSQL.

### 2.2 Pola Caching Utama

1. **Cache-Aside (*Lazy Loading*)**:
   Aplikasi mengecek Redis terlebih dahulu (`GET event:detail:{event_id}`). Jika *cache hit*, data langsung dikembalikan ke klien. Jika *cache miss*, aplikasi mengambil data dari PostgreSQL, menuliskannya ke Redis dengan TTL, lalu mengembalikannya. Ini adalah pola **paling aman dan paling umum** untuk data event & tier yang *read-heavy*.
2. **Write-Through**:
   Setiap kali data diubah (misalnya admin memperbarui jadwal konser atau harga tier), aplikasi menulis ke Redis dan PostgreSQL secara sinkron dalam satu alur request sebelum mengembalikan respon sukses. Keunggulan: cache selalu segar (*consistent on write*). Kekurangan: latensi tulis lebih tinggi dan cache cepat penuh oleh data jarang dibaca (*cold data*).
3. **Write-Behind (*Write-Back*)**:
   Aplikasi hanya menulis perubahan ke Redis dan langsung membalas klien sukses; sebuah background worker kemudian menggabungkan (*batch*) perubahan tersebut untuk ditulis secara asinkron ke PostgreSQL. Keunggulan: latensi tulis ekstrem rendah. Kekurangan: **risiko kehilangan data sangat tinggi** jika Redis crash sebelum worker sempat melakukan *flush* ke PostgreSQL, sehingga **sangat berbahaya untuk transaksi finansial atau kepemilikan tiket** tanpa durable message queue.

### 2.3 TTL, Jitter, dan Cache Invalidation

- **TTL (*Time-To-Live*)**: Batas waktu hidup setiap key di Redis agar data basi (*stale data*) pasti kedaluwarsa dan memori tidak bocor.
- **TTL + Jitter untuk Mencegah *Cache Avalanche* dan *Cache Stampede***:
  - *Cache Avalanche* terjadi ketika ribuan key dipasang TTL seragam (misalnya tepat 300 detik saat deployment), lalu seluruhnya kedaluwarsa di detik yang sama dan menembakkan ribuan query sekaligus ke PostgreSQL.
  - *Cache Stampede* (*Thundering Herd*) terjadi ketika **satu key super panas** seperti `event:detail:{event_id}` kedaluwarsa saat 100.000 user aktif; ribuan goroutine bersamaan mendeteksi *cache miss* dan semuanya menyerbu PostgreSQL untuk query yang persis sama.
  - **Solusi**: Tambahkan **randomized jitter** pada TTL (misalnya `baseTTL + rand(0..20%)`) untuk memisahkan waktu kedaluwarsa, serta gunakan **`singleflight`** di layer Go agar dalam satu pod hanya 1 goroutine yang menembak PostgreSQL sementara goroutine lain menunggu hasil yang sama.
- **Cache Invalidation**:
  - **Active Invalidation**: Saat admin mengubah data di PostgreSQL, aplikasi menghapus key (`DEL event:detail:{event_id}`) setelah commit DB berhasil.
  - **Urutan Wajib: *Update DB First, Then Delete Cache***: Menghapus cache *sebelum* update DB membuka *race window* di mana request baca paralel keburu mengambil data lama dari DB lalu menuliskannya kembali ke Redis (membuat cache basi permanen hingga TTL habis).

### 2.4 Atomic Counter, Lua Scripting, & Distributed Locking

1. **Redis Atomic Operations & Counter (`DECRBY`, `INCRBY`)**:
   Operasi `DECRBY stock:tier:{tier_id} 2` dan `INCRBY stock:tier:{tier_id} 2` bersifat atomik tunggal. Namun, pola `GET` lalu `DECRBY` di Go **tidak atomik** (*TOCTOU race condition*). Bahkan `DECRBY` saja bisa membuat nilai counter jatuh menjadi negatif (`-1`, `-50`) saat stok habis, sehingga perlu *rollback* manual yang rawan celah balapan jika tidak digabung dengan pengecekan kondisi.
2. **Redis Lua Scripting (`EVAL` / `EVALSHA`)**:
   Redis dapat menjalankan skrip Lua langsung di dalam single-threaded event loop secara **100% atomik**. Dengan Lua, pengecekan keberadaan key, validasi `current_stock >= qty`, dan pemotongan `DECRBY` pada `stock:tier:{tier_id}` terjadi dalam **satu eksekusi atomik tunggal dan satu network roundtrip** tanpa *race condition*.
3. **Redis Distributed Locking (`SET NX PX` + UUID Token + Safe Lua Release)**:
   Untuk kursi bernomor seperti `A1`, kita mencegah 500 user bersamaan memproses reservasi kursi yang sama menggunakan:
   ```text
   SET lock:seat:{event_id}:{seat_code} <unique-uuid-token> NX PX 10000
   ```
   - `NX`: Hanya berhasil jika key belum ada.
   - `PX 10000`: Auto-expire dalam 10.000 ms agar lock tidak macet selamanya (*deadlock*) jika pod Go crash.
   - **UUID Token + Lua Safe Release**: Saat melepas lock, pod **dilarang** memanggil `DEL` polos. Jika Pod A sempat mengalami GC pause hingga lock-nya kedaluwarsa dan diambil alih Pod B, `DEL` polos dari Pod A akan tanpa sengaja menghapus lock milik Pod B! Pelepasan wajib memakai Lua script yang memverifikasi nilai token terlebih dahulu (*compare-and-delete*).

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Pada sistem ticketing dengan 100.000 concurrent users untuk 5.000 tiket:

1. **Menyerap 90%+ Beban Baca Sebelum Menyentuh Database**:
   PostgreSQL tidak dirancang untuk melayani 80.000 RPS query `SELECT` berulang pada baris `events` dan `ticket_tiers` yang sama. Dengan Cache-Aside pada `event:detail:{event_id}`, beban baca dialihkan ke RAM dengan latensi <1ms, menjaga CPU PostgreSQL tetap lega untuk transaksi tulis.
2. **Fail-Fast Gatekeeper untuk 95.000 Pembeli Berlebih**:
   Ketika 5.000 tiket habis dalam hitungan detik, 95.000 pengguna tersisa masih terus menekan tombol pesan. Lua script atomik pada `stock:tier:{tier_id}` langsung menolak permintaan berlebih tersebut di memori dalam <1ms tanpa memakan satu pun koneksi *connection pool* PostgreSQL.
3. **Meredam Bentrokan Kursi Bernomor (*Seat Contention*)**:
   Pada pemesanan kursi VIP `A1`, `lock:seat:{event_id}:{seat_code}` menyaring ratusan klik serentak sehingga hanya satu pemenang tercepat yang melanjutkan ke transaksi database `seats`, mencegah badai *lock wait* di PostgreSQL.

### Mengapa Redis TIDAK BOLEH Menjadi Satu-Satunya *Source of Truth* Stok Tiket

Kesalahan arsitektur yang paling sering membuat sistem ticketing mengalami **overselling fatal** atau **stok terkunci permanen** adalah memperlakukan `stock:tier:{tier_id}` di Redis sebagai satu-satunya sumber kebenaran (*sole source of truth*) tanpa lapisan konsistensi di PostgreSQL. Berikut 4 kegagalan nyata di produksi yang membuktikan alasannya:

1. **Kehilangan Data pada Asynchronous Replication saat Failover**:
   Replikasi dari Redis Primary ke Replica secara default bersifat **asinkron** demi menjaga latensi sub-milidetik. Saat Pod Go mengeksekusi Lua `DECRBY` dari `10` menjadi `8`, Primary langsung membalas `OK` sebelum replikasi sampai ke Replica. Jika Primary tiba-tiba mati 2 milidetik kemudian, Redis Sentinel/Cluster mempromosikan Replica menjadi Primary baru—yang masih memegang nilai lama `stock = 10`! Dua tiket yang sudah terjual seolah "muncul kembali", memicu **overselling langsung**.
2. **OOM Eviction (`maxmemory-policy`) Menghapus Key Kritis**:
   Ketika kapasitas RAM Redis penuh (misalnya karena lonjakan cache sesi atau halaman event), kebijakan seperti `allkeys-lru` akan diam-diam menggusur (*evict*) key `stock:tier:{tier_id}` atau `lock:seat:{event_id}:{seat_code}` yang sedang aktif. Sebaliknya, jika `noeviction` dipasang pada instance yang dicampur dengan data cache biasa, seluruh operasi tulis akan mendadak gagal dengan error `OOM command not allowed`.
3. **Host Crash Sebelum AOF Flush atau RDB Snapshot**:
   Pada konfigurasi produksi umum (`appendfsync everysec`), crash kernel atau hilangnya daya listrik menghapus hingga **1 detik terakhir transaksi yang sudah di-acknowledge**. Pada puncak flash sale 10.000 RPS, 1 detik berarti ribuan potongan stok lenyap dari memori saat Redis hidup kembali.
4. **State Drift antara Redis dan PostgreSQL**:
   Redis dan PostgreSQL adalah dua sistem terpisah tanpa *distributed transaction (2PC)* bawaan. Jika Lua script di Redis sukses memotong `stock:tier:{tier_id}`, lalu pod Go mati (OOMKill) atau koneksi database putus sebelum transaksi `UPDATE ticket_tiers` di PostgreSQL melakukan `COMMIT`—dan kompensasi `INCRBY` tidak sempat dijalankan—maka angka stok di Redis menjadi lebih kecil dari stok asli di PostgreSQL (*phantom sold-out* / tiket tak terjual). Sebaliknya, jika kompensasi dieksekusi dua kali akibat retry jaringan, angka di Redis menjadi lebih besar dari stok asli.

**Desain Konsistensi Produksi yang Benar (Defense in Depth):**
- **Redis = Fast-Path Gatekeeper**: Menyaring kelebihan trafik secara cepat di memori.
- **PostgreSQL = Authoritative Source of Truth**: Mutasi final stok wajib melalui *Atomic Conditional Update* pada tabel `ticket_tiers` (`WHERE available_stock >= $1` + constraint `CHECK (available_stock >= 0)`) dan `UNIQUE (event_id, seat_code)` pada tabel `seats` (dibahas mendalam di Bab 03).
- **Compensation Rollback**: Jika pemotongan di PostgreSQL gagal atau timeout setelah Redis decrement sukses, aplikasi langsung menjalankan kompensasi `INCRBY` ke Redis.
- **Periodic Reconciliation Job**: Worker latar belakang secara berkala (atau saat deteksi *drift*) menghitung ulang stok riil dari PostgreSQL (`available_stock`) dan menyelaraskan kembali counter `stock:tier:{tier_id}` di Redis.

---

## 4. Cara Kerjanya

### 4.1 Redis Single-Threaded Event Loop & I/O Multiplexing

```text
  Client Pod 1 ---+                                        +--> [RAM: event:detail:{id}]
  Client Pod 2 ---+---> [ OS Kernel: epoll / kqueue ] ---> |    [RAM: stock:tier:{id}]
  Client Pod N ---+     (I/O Multiplexing: 10k+ sockets)   |    [RAM: lock:seat:{e}:{s}]
                                 |                         +--> (Eksekusi 100% Serial)
                                 v
                     +-----------------------+
                     | Single-Threaded Event |---> Response ke Client (< 1ms)
                     | Loop (1 Command /     |
                     | 1 Lua Script at a time|---> Async Replication ke Replica
                     +-----------------------+---> Async Disk Flush (AOF/RDB)
```

### 4.2 Cache-Aside dengan `singleflight` & TTL Jitter (`event:detail:{event_id}`)

```text
  1000 Goroutines (1 Pod) ---> GET /events/evt-101
                                        |
                                        v
                          [ Redis: GET event:detail:evt-101 ]
                                 /                \
                        (CACHE HIT)             (CACHE MISS)
                            /                        \
                           v                          v
                  Return JSON (<1ms)      [ Go singleflight.Do("evt-101") ]
                                          - 1 Goroutine query PostgreSQL
                                          - 999 Goroutine lain menunggu hasil
                                                      |
                                                      v
                                          SELECT events + ticket_tiers (PostgreSQL)
                                                      |
                                                      v
                                          SET event:detail:evt-101 <json>
                                              EX (300s + rand(0..60s) jitter)
                                                      |
                                                      v
                                          Return hasil yang sama ke 1000 Goroutines
```

### 4.3 Fast-Path Lua Atomic Decrement + PostgreSQL Source of Truth + Rollback

```text
  Buyer Request (tier_id=VIP, qty=2)
         |
         v
  +-------------------------------------------------------------------+
  | 1. Redis Lua Script (Atomik) pada key "stock:tier:VIP"            |
  |    - Key tidak ada?   --> return -2 (Trigger warm-up dari DB)     |
  |    - stock < 2?       --> return -1 (FAIL FAST: 409 Sold Out!)    |
  |    - stock >= 2?      --> DECRBY 2, return sisa stok (LANJUT)     |
  +-------------------------------------------------------------------+
         | (Lolos Fast-Path)
         v
  +-------------------------------------------------------------------+
  | 2. PostgreSQL Authoritative Transaction (Source of Truth)         |
  |    UPDATE ticket_tiers                                            |
  |    SET available_stock = available_stock - 2                      |
  |    WHERE id = 'VIP' AND available_stock >= 2;                     |
  |    INSERT INTO reservations (...); COMMIT;                        |
  +-------------------------------------------------------------------+
         |                                      |
      (COMMIT OK)                        (DB Error / 0 Rows / Timeout)
         |                                      |
         v                                      v
  Return 201 Created                 3. Compensation Rollback ke Redis:
  (Reservation Active 10m)              INCRBY stock:tier:VIP 2
                                        (Reconciliation job menjaga jika crash)
```

### 4.4 Safe Distributed Seat Lock (`lock:seat:{event_id}:{seat_code}`)

```text
  User A (Token: uuid-A)                   User B (Token: uuid-B)
         |                                        |
         v                                        v
  SET lock:seat:evt-101:A1                 SET lock:seat:evt-101:A1
      "uuid-A" NX PX 10000                     "uuid-B" NX PX 10000
         |                                        |
         v                                        v
  [OK --> Lock DIPEROLEH]                  [NIL --> Lock GAGAL, 409 Conflict]
         |
         v
  PostgreSQL TX: UPDATE seats SET status='RESERVED', reserved_by='user-A'
                 WHERE event_id='evt-101' AND seat_code='A1' AND status='AVAILABLE'
         |
         v
  Lua Safe Release:
    if GET("lock:seat:evt-101:A1") == "uuid-A" then
        DEL("lock:seat:evt-101:A1")
    end
  (Menjamin User A tidak pernah menghapus lock milik pod lain jika TTL sempat habis)
```

---

## 5. Cuplikan Logika Inti

Seluruh implementasi Go berikut menggunakan Redis client produksi **`github.com/redis/go-redis/v9`**, keyspace kanonik (`event:detail:{event_id}`, `stock:tier:{tier_id}`, `lock:seat:{event_id}:{seat_code}`), dan skema PostgreSQL kanonik (`events`, `ticket_tiers`, `seats`).

```sql
-- Referensi skema PostgreSQL kanonik yang dijaga oleh lapisan Redis
-- events(id, name, venue, starts_at, sale_opens_at, created_at)
-- ticket_tiers(id, event_id, name, price_cents, total_stock, available_stock, version, updated_at)
--   dengan constraint: CHECK (available_stock >= 0)
-- seats(id, event_id, tier_id, seat_code, status, reserved_by, reservation_id, reserved_until, version)
--   dengan constraint: UNIQUE (event_id, seat_code)
```

### 5.1 Cache-Aside dengan `singleflight`, TTL + Jitter, dan Active Invalidation

```go
package cache

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"math/rand/v2"
	"time"

	"github.com/redis/go-redis/v9"
	"golang.org/x/sync/singleflight"
)

type TicketTierDTO struct {
	ID             string `json:"id"`
	Name           string `json:"name"`
	PriceCents     int64  `json:"price_cents"`
	TotalStock     int    `json:"total_stock"`
	AvailableStock int    `json:"available_stock"`
}

type EventDetailDTO struct {
	ID          string          `json:"id"`
	Name        string          `json:"name"`
	Venue       string          `json:"venue"`
	StartsAt    time.Time       `json:"starts_at"`
	SaleOpensAt time.Time       `json:"sale_opens_at"`
	Tiers       []TicketTierDTO `json:"tiers"`
}

type EventCacheService struct {
	rdb     *redis.Client
	db      *sql.DB
	sfGroup singleflight.Group
	baseTTL time.Duration
}

func NewEventCacheService(rdb *redis.Client, db *sql.DB) *EventCacheService {
	return &EventCacheService{
		rdb:     rdb,
		db:      db,
		baseTTL: 5 * time.Minute,
	}
}

func eventDetailKey(eventID string) string {
	return fmt.Sprintf("event:detail:%s", eventID)
}

// ttlWithJitter menambahkan 0..20% variasi acak agar ribuan key tidak kedaluwarsa serentak
func (s *EventCacheService) ttlWithJitter() time.Duration {
	maxJitterMs := int64(s.baseTTL.Milliseconds() / 5) // 20% dari baseTTL
	if maxJitterMs <= 0 {
		return s.baseTTL
	}
	jitter := time.Duration(rand.Int64N(maxJitterMs)) * time.Millisecond
	return s.baseTTL + jitter
}

// GetEventDetail menerapkan Cache-Aside + singleflight untuk mencegah Cache Stampede
func (s *EventCacheService) GetEventDetail(ctx context.Context, eventID string) (*EventDetailDTO, error) {
	key := eventDetailKey(eventID)

	// 1. Fast path: coba baca dari Redis terlebih dahulu
	cached, err := s.rdb.Get(ctx, key).Bytes()
	if err == nil {
		var detail EventDetailDTO
		if unmarshalErr := json.Unmarshal(cached, &detail); unmarshalErr == nil {
			return &detail, nil
		}
		// Payload korup: jatuh ke DB untuk rekonstruksi cache
	} else if !errors.Is(err, redis.Nil) {
		// Redis bermasalah (graceful degradation): log metric lalu lanjut baca ke DB
	}

	// 2. Cache miss: gunakan singleflight agar hanya 1 goroutine per pod yang query PostgreSQL
	val, err, _ := s.sfGroup.Do(key, func() (any, error) {
		// Gunakan timeout terpisah agar pembatalan 1 client tidak menggagalkan pemanggil lain di group
		loadCtx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
		defer cancel()

		detail, dbErr := s.loadEventFromDB(loadCtx, eventID)
		if dbErr != nil {
			return nil, dbErr
		}

		payload, marshalErr := json.Marshal(detail)
		if marshalErr == nil {
			// Tulis kembali ke Redis dengan TTL + jitter (best-effort)
			_ = s.rdb.Set(loadCtx, key, payload, s.ttlWithJitter()).Err()
		}
		return detail, nil
	})
	if err != nil {
		return nil, err
	}

	return val.(*EventDetailDTO), nil
}

// UpdateEventVenue menerapkan urutan aman: Update PostgreSQL dahulu, baru DEL cache
func (s *EventCacheService) UpdateEventVenue(ctx context.Context, eventID, newVenue string) error {
	_, err := s.db.ExecContext(ctx, `
		UPDATE events SET venue = $1 WHERE id = $2
	`, newVenue, eventID)
	if err != nil {
		return fmt.Errorf("gagal memperbarui venue event di DB: %w", err)
	}

	// Invalidate cache setelah commit DB sukses
	if delErr := s.rdb.Del(ctx, eventDetailKey(eventID)).Err(); delErr != nil {
		// Jangan gagal-total-kan write DB jika Redis sementara gangguan; TTL tetap menjadi pengaman akhir
		return fmt.Errorf("DB sukses, tetapi gagal invalidate cache %s: %w", eventID, delErr)
	}
	return nil
}

func (s *EventCacheService) loadEventFromDB(ctx context.Context, eventID string) (*EventDetailDTO, error) {
	var detail EventDetailDTO
	err := s.db.QueryRowContext(ctx, `
		SELECT id, name, venue, starts_at, sale_opens_at
		FROM events
		WHERE id = $1
	`, eventID).Scan(&detail.ID, &detail.Name, &detail.Venue, &detail.StartsAt, &detail.SaleOpensAt)
	if err != nil {
		return nil, fmt.Errorf("gagal membaca tabel events: %w", err)
	}

	rows, err := s.db.QueryContext(ctx, `
		SELECT id, name, price_cents, total_stock, available_stock
		FROM ticket_tiers
		WHERE event_id = $1
		ORDER BY price_cents DESC
	`, eventID)
	if err != nil {
		return nil, fmt.Errorf("gagal membaca tabel ticket_tiers: %w", err)
	}
	defer rows.Close()

	for rows.Next() {
		var t TicketTierDTO
		if scanErr := rows.Scan(&t.ID, &t.Name, &t.PriceCents, &t.TotalStock, &t.AvailableStock); scanErr != nil {
			return nil, scanErr
		}
		detail.Tiers = append(detail.Tiers, t)
	}
	return &detail, rows.Err()
}
```

#### Cara Kerja Kode (5.1)
1. **Fast-Path Cache Lookup (`rdb.Get`)**: Permintaan baca langsung mencari key `event:detail:{event_id}`. Jika ditemukan (*cache hit*), JSON langsung di-unmarshal tanpa menyentuh PostgreSQL. Jika Redis mengembalikan error jaringan (bukan `redis.Nil`), sistem menerapkan *graceful degradation* dengan meneruskan bacaan ke database.
2. **Coalescing dengan `singleflight.Do`**: Saat key kedaluwarsa di tengah 100.000 pengguna, ribuan goroutine pada satu pod yang meminta `event:detail:evt-101` bersamaan akan digabung (*coalesced*) sehingga hanya **1 query PostgreSQL** yang dikirim per pod, bukan 1.000 query identik. Pemakaian `context.WithTimeout(context.Background(), 3*time.Second)` di dalam closure sangat penting agar jika pemanggil pertama menutup browser, pemanggil lain yang ikut menunggu tidak ikut gagal terkena `context.Canceled`.
3. **TTL + Randomized Jitter (`ttlWithJitter`)**: Setiap penyimpanan ke Redis diberi variasi acak +0% hingga +20% (5 menit hingga 6 menit), mencegah fenomena *Cache Avalanche* ketika banyak event aktif bersamaan.
4. **Update-DB-First Invalidation (`UpdateEventVenue`)**: Perubahan data admin selalu ditulis ke tabel `events` terlebih dahulu, barulah `DEL event:detail:{event_id}` dieksekusi agar tidak meninggalkan data lama terjebak di cache.

---

### 5.2 Lua Script Atomic Stock Decrement + PostgreSQL Authoritative Write + Compensation Rollback

```go
package inventory

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

var (
	ErrOutOfStock      = errors.New("stok tiket tidak mencukupi")
	ErrStockCacheCold  = errors.New("cache stok belum diinisialisasi di redis")
)

// atomicDecrStockScript memeriksa dan memotong stok secara atomik di single-threaded event loop Redis.
// Return values:
//   -2 : key tidak ditemukan (cache cold / evicted -> perlu reload dari PostgreSQL)
//   -1 : stok tidak mencukupi (fail-fast sold out)
//  >=0 : sisa stok setelah pemotongan sukses
var atomicDecrStockScript = redis.NewScript(`
local current = redis.call("GET", KEYS[1])
if not current then
	return -2
end

local stock = tonumber(current)
local qty = tonumber(ARGV[1])
if not stock or not qty or qty <= 0 then
	return -1
end

if stock < qty then
	return -1
end

return redis.call("DECRBY", KEYS[1], qty)
`)

type StockGatekeeper struct {
	rdb *redis.Client
	db  *sql.DB
}

func NewStockGatekeeper(rdb *redis.Client, db *sql.DB) *StockGatekeeper {
	return &StockGatekeeper{rdb: rdb, db: db}
}

func tierStockKey(tierID string) string {
	return fmt.Sprintf("stock:tier:%s", tierID)
}

// ReserveTierStock memotong stok di Redis secara atomik sebagai fast-path gatekeeper,
// lalu memvalidasi dan menyimpan pengurangan definitif di PostgreSQL (source of truth).
func (g *StockGatekeeper) ReserveTierStock(ctx context.Context, tierID string, qty int) (int, error) {
	key := tierStockKey(tierID)

	// 1. Fast-Path Gatekeeper di Redis (otomatis memakai EVALSHA di go-redis/v9)
	res, err := atomicDecrStockScript.Run(ctx, g.rdb, []string{key}, qty).Int64()
	if err != nil {
		return 0, fmt.Errorf("gagal menjalankan lua script stok redis: %w", err)
	}

	switch res {
	case -2:
		// Key hilang (belum pre-warm atau ter-evict): wajib sinkronisasi dari DB sebelum menolak
		return 0, ErrStockCacheCold
	case -1:
		// 95% trafik berlebih berhenti di sini dalam <1ms tanpa menyentuh PostgreSQL
		return 0, ErrOutOfStock
	}

	// 2. Authoritative Write di PostgreSQL (Source of Truth)
	var dbRemaining int
	err = g.db.QueryRowContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    version = version + 1,
		    updated_at = NOW()
		WHERE id = $2
		  AND available_stock >= $1
		RETURNING available_stock
	`, qty, tierID).Scan(&dbRemaining)

	if err != nil {
		// 3. Compensation Rollback: kembalikan kuota Redis karena DB gagal atau ternyata stok DB sudah 0
		compCtx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
		defer cancel()
		_ = g.rdb.IncrBy(compCtx, key, int64(qty)).Err()

		if errors.Is(err, sql.ErrNoRows) {
			// Terjadi drift (Redis sempat mengira stok ada, namun PostgreSQL menyatakan habis)
			// Sinkronkan counter Redis ke 0 atau biarkan reconciliation worker meluruskan
			return 0, ErrOutOfStock
		}
		return 0, fmt.Errorf("gagal commit stok otoritatif di PostgreSQL: %w", err)
	}

	return dbRemaining, nil
}
```

#### Cara Kerja Kode (5.2)
1. **`redis.NewScript` dengan `EVALSHA` Otomatis**: Pustaka `go-redis/v9` secara otomatis mengeksekusi `EVALSHA` (mengirim hash SHA-1 script, bukan seluruh teks Lua setiap kali) dan melakukan fallback `EVAL` hanya sekali saat Redis belum men-cache skrip tersebut. Ini menghemat bandwidth secara drastis pada puluhan ribu RPS.
2. **Eksekusi Atomik Tanpa *Race Condition***: Di dalam `atomicDecrStockScript`, pembacaan `GET`, pengecekan `stock < qty`, dan mutasi `DECRBY` berjalan tanpa jeda di single-threaded event loop Redis. Nilai `stock:tier:{tier_id}` **tidak pernah jatuh menjadi negatif**, dan key yang hilang dibedakan secara eksplisit dengan kode `-2` (bukan dianggap stok 0).
3. **PostgreSQL Tetap Menjadi Hakim Akhir**: Lolos dari Redis **tidak langsung** menjanjikan tiket. Langkah 2 tetap mengeksekusi *Atomic Conditional Update* (`WHERE available_stock >= $1`) di tabel `ticket_tiers` yang dilindungi `CHECK (available_stock >= 0)`. Bahkan jika Redis baru saja mengalami failover asinkron dan memiliki angka stok terlalu tinggi, PostgreSQL tetap mencegah overselling 100%.
4. **Compensation Rollback Berbatas Waktu (`compCtx`)**: Jika langkah 2 gagal (timeout jaringan, DB error, atau `sql.ErrNoRows`), blok kompensasi memakai `context.Background()` dengan timeout 2 detik untuk memanggil `INCRBY`. Jika rollback pun gagal karena pod crash mendadak, *reconciliation worker* akan menyelaraskan ulang `stock:tier:{tier_id}` dari `ticket_tiers.available_stock`.

---

### 5.3 Safe Distributed Seat Lock (`SET NX PX` + UUID Token + Lua Safe Release)

```go
package seatlock

import (
	"context"
	"errors"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/redis/go-redis/v9"
)

var ErrSeatLocked = errors.New("kursi sedang diproses oleh pengguna lain")

// safeReleaseLockScript memastikan hanya pemilik token UUID yang sah yang boleh menghapus lock.
var safeReleaseLockScript = redis.NewScript(`
if redis.call("GET", KEYS[1]) == ARGV[1] then
	return redis.call("DEL", KEYS[1])
else
	return 0
end
`)

type SeatLocker struct {
	rdb *redis.Client
}

func NewSeatLocker(rdb *redis.Client) *SeatLocker {
	return &SeatLocker{rdb: rdb}
}

func seatLockKey(eventID, seatCode string) string {
	return fmt.Sprintf("lock:seat:%s:%s", eventID, seatCode)
}

// Acquire mengambil distributed lock untuk kursi bernomor (misalnya A1) dan mengembalikan
// fungsi release yang aman dipakai dengan defer.
func (l *SeatLocker) Acquire(
	ctx context.Context,
	eventID, seatCode string,
	ttl time.Duration,
) (release func(context.Context) error, err error) {
	key := seatLockKey(eventID, seatCode)
	token := uuid.NewString()

	// SET lock:seat:{event_id}:{seat_code} <token> NX PX <ttl_ms>
	acquired, err := l.rdb.SetNX(ctx, key, token, ttl).Result()
	if err != nil {
		return nil, fmt.Errorf("gagal mengakses redis seat lock: %w", err)
	}
	if !acquired {
		return nil, ErrSeatLocked
	}

	releaseFn := func(relCtx context.Context) error {
		// Gunakan Lua compare-and-delete agar tidak pernah menghapus lock milik pod lain
		_, relErr := safeReleaseLockScript.Run(relCtx, l.rdb, []string{key}, token).Int64()
		if relErr != nil && !errors.Is(relErr, redis.Nil) {
			return fmt.Errorf("gagal melepas seat lock %s: %w", key, relErr)
		}
		return nil
	}

	return releaseFn, nil
}
```

#### Cara Kerja Kode (5.3)
1. **Akuisisi Atomik (`SetNX` dengan TTL)**: Di `go-redis/v9`, `rdb.SetNX(ctx, key, token, ttl)` mengirimkan satu perintah tunggal `SET key token NX PX <ms>`—menghindari bug klasik dua perintah terpisah `SETNX` + `EXPIRE` yang berisiko meninggalkan lock abadi jika pod mati di tengah jalan.
2. **Token Kepemilikan Unik (`uuid.NewString()`)**: Setiap request yang berhasil meraih lock membawa identitas UUID unik. Nilai `1` atau `"locked"` yang statis tidak aman karena tidak bisa membedakan siapa pemilik lock saat ini.
3. **Pelepasan Aman dengan Lua (`safeReleaseLockScript`)**: Ketika pemanggil menjalankan `defer release(releaseCtx)`, Lua script memeriksa apakah nilai di `lock:seat:{event_id}:{seat_code}` masih cocok dengan `token` miliknya sebelum mengeksekusi `DEL`. Jika transaksi sebelumnya melambat melebihi `ttl` dan lock sudah berpindah ke pengguna lain, skrip mengembalikan `0` tanpa merusak lock baru tersebut—sementara transaksi database pada tabel `seats` tetap terlindungi oleh `WHERE status = 'AVAILABLE'` dan `UNIQUE (event_id, seat_code)`.

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### 6.1 Tabel Perbandingan Redis vs PostgreSQL

| Dimensi | Redis | PostgreSQL |
| :--- | :--- | :--- |
| **Media Penyimpanan Utama** | RAM (*in-memory*) + disk opsional (RDB/AOF) | Disk (SSD/NVMe) + shared buffers RAM |
| **Model Data** | Key-Value & struktur data (String, Hash, ZSet, List, Stream) | Relasional (Tabel, Join, Foreign Key, `CHECK`, `UNIQUE`) |
| **Latensi Tipikal** | Sub-milidetik (`0.2ms – 1.5ms`) | Milidetik (`2ms – 20ms+`, naik saat kontensi lock) |
| **Throughput per Node** | Sangat tinggi (puluhan–ratusan ribu ops/detik) | Sedang–Tinggi (terbatas disk fsync & row lock contention) |
| **Model Konkurensi** | Single-threaded event loop (atomik per perintah / Lua script) | MVCC + Row-Level Locking + Isolation Levels |
| **Durabilitas & ACID** | Lemah–Menengah (async replication, RDB/AOF loss window) | Kuat (WAL `fsync`, full ACID, synchronous replication opsional) |
| **Risiko Failover** | Potensi kehilangan transaksi terakhir saat failover asinkron | Sangat minim dengan *synchronous standby* / WAL archiving |
| **Biaya per GB** | Tinggi (RAM jauh lebih mahal daripada SSD) | Rendah (penyimpanan SSD/NVMe ekonomis untuk TB data) |
| **Peran di Sistem Ticketing** | **Cache baca, Fast-Path Gatekeeper, Seat Lock, Rate Limiter, Waiting Room** | **Authoritative Source of Truth** (`events`, `ticket_tiers`, `seats`, `reservations`, `orders`, `payments`) |

### 6.2 Tabel Perbandingan Pola Caching

| Pola | Latensi Baca | Latensi Tulis | Risiko Data Basi (*Stale*) | Risiko Kehilangan Data | Cocok di Sistem Ticketing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside** | Sangat cepat (saat hit) | Normal (hanya DB + `DEL`) | Rendah–Sedang (dibatasi TTL & invalidasi) | Tidak ada (DB selalu ditulis) | **Ya** — `event:detail:{event_id}` & daftar tier |
| **Write-Through** | Sangat cepat | Lebih lambat (DB + Redis sinkron) | Sangat rendah | Tidak ada | **Terbatas** — konfigurasi promo/event panas yang sering diubah & langsung dibaca |
| **Write-Behind** | Sangat cepat | Paling cepat (hanya Redis) | Rendah (cache selalu terbaru) | **Tinggi** jika Redis crash sebelum flush | **Tidak untuk stok/order**; hanya cocok untuk metrik non-kritis (page view counter) |

### 6.3 Kelebihan & Kekurangan Menggunakan Redis di Hot Path

**Kelebihan:**
- Menurunkan beban query baca ke PostgreSQL hingga >90% pada puncak flash sale 100.000 pengguna.
- Menolak permintaan stok habis dan bentrokan kursi dalam hitungan sub-milidetik di RAM sebelum menghabiskan *connection pool* database.
- Struktur data kaya (Lua, ZSet, Hash) mempermudah pembangunan fitur pelengkap seperti *Virtual Waiting Room* dan *Token Bucket Rate Limiter* (Bab 05).

**Kekurangan:**
- Menambah komponen jaringan dan kompleksitas operasional (membutuhkan Redis Sentinel/Cluster, monitoring memori, dan penanganan *cache drift*).
- Memerlukan disiplin kode tambahan (*compensation rollback*, *reconciliation job*, dan *graceful degradation*) karena Redis bukan basis data ACID penuh.

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Redis Cocok Digunakan
- **Caching Metadata *Read-Heavy***: Menyimpan `event:detail:{event_id}`, daftar harga, venue, dan denah kursi statis yang dibaca ratusan ribu kali tetapi jarang berubah.
- **Fast-Path Pre-Filtering Counter**: Memakai Lua script pada `stock:tier:{tier_id}` untuk menyaring 95% pembeli yang terlambat saat stok sudah habis sebelum menyentuh PostgreSQL.
- **Short-Lived Distributed Locking**: Menggunakan `lock:seat:{event_id}:{seat_code}` (TTL 5–15 detik) untuk mencegah badai *row lock* database pada kursi VIP populer.
- **Koordinasi Trafik Flash Sale**: *Rate limiting* (`ratelimit:user:{user_id}`), *virtual waiting room* (`queue:waiting:{event_id}`), dan *fast-path idempotency guard* (`idemp:{user_id}:{idempotency_key}`).

### Kapan Redis Tidak Cocok Digunakan
- **Sebagai Satu-Satunya *Source of Truth* Stok Tiket atau Pembayaran**: Risiko *async failover loss*, *AOF everysec loss*, dan *OOM eviction* membuat Redis tidak layak menjadi catatan tunggal transaksi finansial atau inventori tiket.
- **Transaksi Relasional Multi-Tabel yang Kompleks**: Membuat reservasi sekaligus memvalidasi kuota per user, memotong stok tier, dan mencatat entri *outbox* membutuhkan jaminan ACID penuh di PostgreSQL.
- **Penyimpanan Dataset Historis Berukuran Besar (*Cold Data*)**: Menyimpan riwayat pesanan bertahun-tahun di Redis hanya memboroskan RAM mahal tanpa manfaat performa berarti.
- **Lock Jangka Panjang Tanpa Pengaman Database**: Jangan mengandalkan Redis lock berdurasi 10 menit sebagai satu-satunya penjaga kursi yang sedang menunggu pembayaran; gunakan status `RESERVED` + `reserved_until` di tabel `seats` dan mekanisme expirasi di Bab 07 & Bab 09.

---

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Pantau metrik Prometheus berikut pada dashboard Redis saat simulasi dan hari-H flash sale:

- **`redis_cache_hit_ratio` (`hits / (hits + misses)`) (Gauge)**: Rasio keberhasilan cache untuk `event:detail:{event_id}`. Pada flash sale sehat, angka ini harus berada di atas **95–99%**. Penurunan tajam menandakan TTL terlalu pendek, *cache stampede*, atau *eviction* berlebihan.
- **`redis_command_duration_seconds` (Histogram — p95/p99)**: Mengukur latensi eksekusi perintah dan Lua script (`EVALSHA`). Latensi normal < 2ms; lonjakan > 10ms mengindikasikan perintah lambat `O(N)` yang memblokir single-threaded event loop atau lonjakan `fork()` RDB/AOF.
- **`redis_memory_used_bytes / redis_memory_max_bytes` & `redis_evicted_keys_total` (Gauge & Counter)**: Untuk instance Redis yang memegang `stock:tier:{tier_id}` dan `lock:seat:...`, **`redis_evicted_keys_total` WAJIB bernilai 0**. Kenaikan > 0 berarti key stok atau lock sedang tergusur dari memori.
- **`ticketing_redis_stock_rejected_total` vs `ticketing_db_stock_rejected_total` (Counter)**: Membandingkan penolakan stok habis di lapisan Redis vs di PostgreSQL. Jika `db_stock_rejected_total` tinggi saat Redis masih meloloskan request, artinya terjadi **state drift** (counter Redis lebih tinggi dari PostgreSQL).
- **`ticketing_stock_compensation_rollback_total` (Counter)**: Menghitung seberapa sering aplikasi harus mengeksekusi `INCRBY` balik ke Redis akibat kegagalan/timeout PostgreSQL. Lonjakan tajam menandakan PostgreSQL sedang tercekik atau terjadi ketidaksinkronan stok.
- **`redis_replication_lag_bytes` (`master_repl_offset - slave_repl_offset`) (Gauge)**: Mengukur ketertinggalan replika dari primary. Lag besar saat trafik puncak memperbesar potensi jumlah tiket yang hilang jika terjadi failover mendadak.

---

## 9. Studi Kasus Industri Nyata

### Kasus 1: Overselling & Phantom Sold-Out akibat Mencampur Cache dengan Counter Stok saat Failover

- **Tantangan Rekayasa Riil (The Problem)**:
  Sebuah platform ticketing konser menjalankan satu cluster Redis tunggal dengan kebijakan `maxmemory-policy allkeys-lru` untuk menyimpan *sekaligus* cache halaman event (`event:detail:*`), sesi user, dan counter stok (`stock:tier:*`). Pada pembukaan penjualan 5.000 tiket untuk 100.000 pengguna, lonjakan penyimpanan sesi membuat RAM menyentuh 100% dalam 90 detik. Redis mulai meng-evict key lama—termasuk `stock:tier:cat-1` yang dianggap jarang diubah beberapa detik sebelumnya—sementara di menit ke-3 node Primary mengalami OOM crash dan failover ke Replica yang tertinggal 400ms. Karena kode aplikasi saat itu langsung mempercayai Redis tanpa memverifikasi `UPDATE ... WHERE available_stock >= $1` di PostgreSQL secara sinkron, **84 tiket terjual melebihi kuota (overselling)** dari data Replica basi, dan 120 tiket lain tersangkut (*phantom sold-out*) akibat kompensasi rollback yang hilang saat pod restart.

- **Implementasi Solusi Industri (The Architectural Solution)**:
  1. **Pemisahan Workload Redis**: Memisahkan Redis menjadi dua deployment terisolasi: *Redis Cache* (`allkeys-lru`) khusus `event:detail:{event_id}` dan *Redis Coordination* (`noeviction`, RAM teralokasi longgar) khusus `stock:tier:{tier_id}` dan `lock:seat:{event_id}:{seat_code}`.
  2. **Lua Fast-Path + PostgreSQL Authoritative Boundary**: Memasang Lua script dengan kode pengembalian `-2` (cache cold) untuk trigger reload aman, mewajibkan setiap pesanan melewati `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1`, serta memasang `CHECK (available_stock >= 0)`.
  3. **Compensation Rollback + Reconciliation Worker**: Menambahkan kompensasi `INCRBY` saat DB gagal dan worker rekonsiliasi tiap 30 detik yang membandingkan `stock:tier:{tier_id}` terhadap `ticket_tiers.available_stock` di PostgreSQL.

- **Dampak & Hasil Sistem (The Engineering Outcome)**:
  - Insiden overselling turun menjadi **0 tiket** meskipun dilakukan uji *chaos failover* mematikan Redis Primary di tengah puncak penjualan.
  - Tingkat *eviction* pada key koordinasi stok dan kursi turun menjadi **0**.
  - Seluruh *drift* minor akibat pod crash tersinkronkan otomatis dalam < 30 detik tanpa ada tiket yang hilang dari penjualan.

### Kasus 2: Cache Stampede pada Detik `sale_opens_at` (`event:detail:{event_id}`)

- **Tantangan Rekayasa Riil (The Problem)**:
  Semua 20 pod Go men-cache `event:detail:evt-101` dengan TTL tetap 5 menit tanpa jitter dan tanpa `singleflight`. Kebetulan TTL habis tepat 12 detik setelah penjualan dibuka saat 100.000 pengguna aktif melakukan refresh halaman. Dalam 1 detik, 18.000 goroutine bersamaan mendeteksi `redis.Nil` dan langsung menembakkan query `JOIN events + ticket_tiers` ke PostgreSQL, membuat CPU database melonjak ke 100% dan mengganggu transaksi checkout yang sedang berjalan.

- **Implementasi Solusi Industri (The Architectural Solution)**:
  1. **Pre-Warming Cache**: Menjalankan job pemanasan cache 10 menit sebelum `sale_opens_at` dengan TTL panjang ditambah jitter acak (+0..20%).
  2. **Request Coalescing dengan `singleflight`**: Memasang `singleflight.Group` per pod Go sehingga saat cache benar-benar kedaluwarsa, maksimum hanya **20 query** (1 per pod) yang masuk ke PostgreSQL, bukan 18.000 query.

- **Dampak & Hasil Sistem (The Engineering Outcome)**:
  - Query baca `events` ke PostgreSQL pada momen kedaluwarsa turun dari 18.000/detik menjadi **<= 20 query total**.
  - CPU PostgreSQL tetap stabil di bawah 30%, menjaga jalur pemesanan tiket tetap responsif.

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Menggunakan `GET` lalu `DECRBY` Terpisah di Kode Go (*TOCTOU Race Condition*)**:
   Mengecek `stock := rdb.Get(...)`, lalu `if stock >= qty { rdb.DecrBy(...) }` di Go memberi celah waktu antar-pod sehingga ratusan request sama-sama lolos pengecekan dan memotong stok hingga minus.  
   *Solusi*: Selalu gabungkan pengecekan dan pengurangan stok ke dalam **satu Lua script atomik** (`EVALSHA`).
2. **Mencampur Data Cache (`allkeys-lru`) dengan Key Stok/Lock (`noeviction`) di Satu Instance**:
   Saat cache halaman atau sesi tumbuh tak terkendali, Redis akan menggusur key `stock:tier:{tier_id}` atau `lock:seat:...` secara diam-diam.  
   *Solusi*: Pisahkan instance Redis antara **ephemeral cache** (`allkeys-lru`) dan **state/coordination** (`noeviction`) dengan alerting memori di ambang 70%.
3. **Melepas Distributed Lock dengan `DEL` Langsung Tanpa Cek Token**:
   Jika Pod A lambat hingga TTL lock habis dan Pod B sudah mengambil alih kursi `A1`, panggilan `rdb.Del(ctx, key)` dari Pod A akan menghapus lock milik Pod B dan membuka pintu *double-booking*.  
   *Solusi*: Selalu gunakan **UUID token unik** saat `SET NX PX` dan lepaskan lock hanya melalui **Lua script compare-and-delete**.
4. **Menjalankan Perintah `O(N)` atau Lua Script Berat di Single-Threaded Event Loop**:
   Menjalankan `KEYS *`, `HGETALL` pada hash berjuta field, atau loop berat dalam Lua script akan membekukan seluruh Redis karena hanya ada satu thread eksekusi perintah.  
   *Solusi*: Gunakan `SCAN` dengan batch kecil untuk inspeksi, jaga setiap Lua script hanya menjalankan operasi `O(1)` (< 1ms), dan pantau `SLOWLOG`.
5. **Menghapus Cache Sebelum Update Database & Melupakan Reconciliation**:
   Urutan `DEL cache -> UPDATE DB` membuat request baca paralel mengembalikan data lama dari DB ke Redis sebelum transaksi selesai. Selain itu, mengandalkan `INCRBY` rollback tanpa *reconciliation job* tetap meninggalkan *drift* ketika pod terkena OOMKill sebelum sempat menjalankan rollback.  
   *Solusi*: Terapkan urutan **Update DB -> Commit -> `DEL` Cache**, padukan dengan TTL sebagai jaring pengaman, dan jalankan **periodic reconciliation job** untuk menyelaraskan `stock:tier:{tier_id}` dengan `ticket_tiers.available_stock`.

---

## 11. Rangkuman Singkat

1. **Arsitektur Event Loop Membuat Operasi Tunggal & Lua 100% Atomik**: Single-threaded execution + I/O multiplexing (`epoll`/`kqueue`) menjadikan Redis sangat cepat untuk metadata cache, atomic counter, dan distributed lock—selama tidak diblokir perintah `O(N)`.
2. **Lindungi Jalur Baca dengan Cache-Aside + `singleflight` + TTL Jitter**: Gunakan `event:detail:{event_id}` dengan jitter acak dan `singleflight` agar 100.000 concurrent users tidak memicu *Cache Avalanche* atau *Cache Stampede* ke PostgreSQL.
3. **Gunakan Lua Script untuk Atomisitas Stok & Pelepasan Lock yang Aman**: Gabungkan pengecekan + `DECRBY` pada `stock:tier:{tier_id}` via Lua (`EVALSHA`), dan lindungi `lock:seat:{event_id}:{seat_code}` dengan `SET NX PX` + UUID token + Lua compare-and-delete.
4. **Redis Bukan *Sole Source of Truth* Stok Tiket**: Karena risiko *async replication failover loss*, *OOM eviction*, *AOF everysec loss*, dan *state drift*, posisikan Redis strictly sebagai **fast-path gatekeeper**, pertahankan **PostgreSQL** (`CHECK (available_stock >= 0)` & `UNIQUE (event_id, seat_code)`) sebagai *authoritative source of truth*, dan lengkapi dengan *compensation rollback* + *reconciliation job*.
5. **Interview Takeaway**: Saat ditanya *"Kenapa tidak simpan dan potong stok tiket sepenuhnya di Redis saja supaya cepat?"*, jawab dengan terstruktur: jelaskan bahwa Redis sangat unggul sebagai **fast-path shock absorber** via Lua atomic decrement untuk menolak 95% trafik berlebih dalam <1ms, tetapi karena replikasi asinkron saat failover, jendela kehilangan data AOF `everysec`, potensi OOM eviction, dan ketiadaan transaksi ACID lintas tabel, **PostgreSQL wajib tetap menjadi *authoritative source of truth*** yang disinkronkan melalui compensation rollback dan periodic reconciliation.

---

### Navigasi Bab
- **Bab Sebelumnya**: [03. Concurrency Control & Race Condition](../03-concurrency-control/README.md)
- **Bab Selanjutnya**: [05. Flash Sale & Traffic Spike Handling](../05-flash-sale-and-traffic-spike/README.md)
- **Daftar Isi Handbook**: [High-Throughput Ticketing Backend Engineering Handbook](../README.md)
