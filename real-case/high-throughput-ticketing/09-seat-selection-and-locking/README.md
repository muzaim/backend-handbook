# 09. Seat Selection & Seat Locking (Pemilihan & Penguncian Kursi Bernomor)

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada penjualan **5.000 tiket konser** yang diperebutkan oleh **100.000 pengguna konkuren**, selain kategori *General Admission* (berdiri bebas dengan penghitung stok agregat), terdapat **800 kursi VIP bernomor** (`A1` hingga `P50`) yang dapat dipilih langsung oleh pembeli melalui peta kursi interaktif (*interactive seat map*) layaknya konser VIP, bioskop, atau tribun stadion.

Tepat pukul 10:00:00.120, **User A** dan **User B** melihat kursi baris depan paling strategis **`A1`** berwarna hijau (*available*) di layar masing-masing, lalu menekan tombol **"Pilih & Pesan Kursi A1"** pada milidetik yang persis sama dari dua pod API Go yang berbeda.

Jika backend hanya memeriksa status kursi lewat `SELECT status FROM seats WHERE event_id = $1 AND seat_code = 'A1'` lalu menjalankan `UPDATE seats SET status = 'RESERVED', reserved_by = $2` tanpa koordinasi lock dan validasi kondisional:

```sql
-- 1. Pod-1 (User A) dan Pod-2 (User B) sama-sama membaca pada milidetik yang sama
SELECT id, status FROM seats WHERE event_id = 'evt-01' AND seat_code = 'A1';
-- Keduanya menerima: status = 'AVAILABLE'

-- 2. Pod-1 mengeksekusi UPDATE dan membuat reservasi untuk User A
UPDATE seats SET status = 'RESERVED', reserved_by = 'user-A' WHERE id = 'seat-A1';
INSERT INTO reservations (...) VALUES (..., 'user-A', ...);

-- 3. 3 milidetik kemudian, Pod-2 menimpa baris yang sama untuk User B!
UPDATE seats SET status = 'RESERVED', reserved_by = 'user-B' WHERE id = 'seat-A1';
INSERT INTO reservations (...) VALUES (..., 'user-B', ...);
```

Kerusakan yang langsung terjadi di produksi:
- **Double-Booked Seat**: Dua baris `reservations` aktif dan dua `orders` dibayar untuk **satu kursi fisik `A1`**. Pada hari konser, dua pemegang tiket VIP datang dengan kode QR sah untuk duduk di kursi yang sama.
- **Deadlock Multi-Kursi**: Saat User A memesan dua kursi bersebelahan `[A1, A2]` dan User B memesan `[A2, A1]` pada saat bersamaan tanpa pengurutan kunci, keduanya saling mengunci satu kursi dan menunggu kursi lainnya hingga terjadi *deadlock*.
- **Checkout Race Condition**: User A memilih kursi `A1`, tetapi baru menekan tombol bayar pada menit ke-10 lewat 1 detik tepat setelah lock Redis miliknya kedaluwarsa dan kursi `A1` sudah diambil oleh User B. Tanpa validasi kepemilikan dan masa berlaku ulang di PostgreSQL, transaksi checkout User A diam-diam membajak kursi milik User B.

**Solusi dengan Seat Selection & Seat Locking Berlapis:**
Mengombinasikan **Redis Temporary Seat Lock (`SET NX PX` + Lua safe release)** di lapisan depan untuk menolak perebutan kursi secara instan (*fail-fast*) dengan **PostgreSQL Constraints & Atomic Conditional Update** sebagai sumber kebenaran otoritatif (*source of truth*), disertai **pengurutan `seat_code` secara ascending** untuk mencegah deadlock multi-kursi dan **verifikasi ulang kepemilikan + `reserved_until > NOW()`** saat checkout.

---

## 2. Apa Itu dan Buat Apa?

### A. Perbedaan General Admission vs Numbered Seat Ticketing

Pada Bab 03 dan Bab 04, kategori *General Admission* (GA) bersifat *fungible*—siapa pun cukup mendapatkan pengurangan 1 angka dari `ticket_tiers.available_stock`. Sebaliknya, **Numbered Seat Ticketing** (konser VIP bernomor, bioskop, stadion, kereta/pesawat) bersifat **non-fungible**: setiap kursi adalah entitas unik (`event_id`, `seat_code`) yang hanya boleh dimiliki oleh **tepat satu pengguna** dalam satu waktu.

| Dimensi | General Admission (Stok Agregat) | Numbered Seating (Kursi `A1`, `A2`, ...) |
| :--- | :--- | :--- |
| **Unit Inventori** | Counter numerik (`ticket_tiers.available_stock`) | Baris entitas spesifik (`seats` dengan `seat_code`) |
| **Pola Kontensi** | Ribuan user memukul 1 baris tier yang sama (*hot row*) | Kontensi terdistribusi ke banyak kursi, namun kursi favorit (`A1`, baris tengah) menjadi *micro-hotspot* |
| **Permintaan Multi-Item** | `quantity = 2` (1 baris tier) | `seat_codes = ["A1", "A2"]` (banyak baris -> risiko deadlock!) |
| **Kebutuhan Read** | Cukup angka sisa stok (`GET stock:tier:{id}`) | Peta status ratusan/ribuan kursi (*real-time seat map*) |
| **Kebutuhan Lock** | Atomic decrement `WHERE available_stock >= $1` | Temporary seat lock per kursi + conditional DB update + deterministic sorting |

### B. Komponen Inti Arsitektur Seat Locking

1. **Seat Availability & Real-Time Seat Map Caching**:
   Menyajikan peta kursi (`AVAILABLE`, `RESERVED`, `PAID`) kepada 100.000 pengguna secara cepat dari cache Redis (`seatmap:event:{event_id}`) atau PostgreSQL Read Replica agar trafik baca tidak membebani database primary. Peta kursi bersifat **informasional (*eventual consistency* hitungan 1–2 detik)**, sedangkan keputusan penguncian selalu melewati jalur otoritatif (*write path*).
2. **Temporary Seat Locking (Redis Distributed Lock)**:
   Saat pengguna mengklik kursi `A1`, backend langsung memasang kunci sementara di Redis:
   ```text
   SET lock:seat:{event_id}:A1 <user_id>:<token> NX PX 600000
   ```
   Perintah `NX` (*Only Set If Not Exists*) bersifat atomik di single-threaded event loop Redis. Jika User A dan User B menembak `A1` di milidetik yang sama, hanya satu request yang mendapat balasan `OK`; request kedua langsung ditolak dengan HTTP `409 Conflict` dalam < 2ms tanpa menyentuh PostgreSQL.
3. **Seat Reservation (Persistensi 10 Menit di PostgreSQL)**:
   Begitu lock Redis berhasil diperoleh, backend segera membuat baris `reservations` (`status = 'ACTIVE'`, `expires_at = NOW() + INTERVAL '10 minutes'`) dan memperbarui baris `seats` (`status = 'RESERVED'`, `reserved_by = user_id`, `reservation_id = res_id`, `reserved_until = expires_at`) secara atomik dalam satu transaksi ACID.
4. **Lua Safe Release (Token Ownership Verification)**:
   Penghapusan lock Redis saat pengguna membatalkan pilihan, terjadi error parsial pada multi-kursi, atau transaksi selesai **harus menggunakan Lua script** yang membandingkan nilai `<user_id>:<token>` sebelum menjalankan `DEL`. Ini mencegah User A yang prosesnya lambat menghapus lock yang sebenarnya sudah kedaluwarsa dan kini dipegang User B.
5. **Authoritative Database Constraints & Checkout Verification**:
   Redis hanyalah perisai *fail-fast* dan akselerator, bukan satu-satunya sumber kebenaran. PostgreSQL tetap menegakkan `UNIQUE (event_id, seat_code)`, *partial unique index* untuk reservasi/alokasi kursi aktif, serta *conditional update* saat reservasi maupun saat konfirmasi checkout (`RESERVED -> PAID`).

Untuk pendalaman konsep distributed lock dan concurrency control secara terisolasi, lihat panduan fondasi **[Distributed Locking (Redis)](../../../resilience-and-fault-tolerance/distributed-locking/README.md)** dan **[Database Concurrency Control](../../../performance-and-data/database-concurrency-control/README.md)**.

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

1. **Menyaring 99% Perebutan Kursi Populer di Memori Redis**:
   Saat 2.000 pengguna serentak mengklik kursi baris depan `A1`, tanpa Redis lock seluruh 2.000 query `UPDATE` akan langsung memukul baris `A1` di PostgreSQL dan mengantre di *tuple lock* hingga menghabiskan slot connection pool PgBouncer. Dengan `SET lock:seat:{event_id}:A1 ... NX PX`, 1.999 pengguna langsung ditolak dalam 1–2ms di Redis dan **hanya 1 pemenang** yang menulis ke PostgreSQL.
2. **Memisahkan Beban Baca Peta Kursi dari Beban Tulis Transaksi**:
   100.000 pengguna yang me-refresh atau memantau peta kursi menghasilkan puluhan ribu `GET /seats` per detik. Melayani bacaan dari Redis Hash/JSON cache ber-TTL singkat (atau Read Replica) menjaga CPU PostgreSQL Primary tetap lega khusus untuk mutasi reservasi dan pembayaran.
3. **Zero Double-Booking Meski Saat Redis Failover atau Lock Kedaluwarsa**:
   Redis bisa mengalami *eviction*, *network partition*, atau *clock drift* yang menyebabkan lock hilang sebelum 10 menit. Karena PostgreSQL mengeksekusi *conditional update* (`WHERE status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW())`) dan verifikasi checkout (`reserved_by = $user_id AND reserved_until > NOW()`), integritas kursi tetap 100% terjaga (*defense in depth*).
4. **Menghilangkan Deadlock pada Pembelian Multi-Kursi**:
   Dalam skenario konser atau bioskop, 60–80% pembeli memilih 2 hingga 4 kursi sekaligus. Tanpa pengurutan `seat_code` yang deterministik, transaksi silang (`[A1, A2]` vs `[A2, A1]`) memicu *deadlock* beruntun yang menjatuhkan throughput database dan memaksa rollback berulang.

---

## 4. Cara Kerjanya (Diagram Arsitektur & Alur)

### A. Perebutan Kursi `A1` oleh User A & User B di Milidetik yang Sama

```text
User A (Pilih A1)                        User B (Pilih A1)
  [t = 0.000ms]                            [t = 0.000ms]
        |                                        |
        v                                        v
   Go API Pod-1                             Go API Pod-2
        |                                        |
        +-------------------+--------------------+
                            |
                            v
+-----------------------------------------------------------------------+
| Redis Primary (Single-Threaded Atomic Execution)                      |
|                                                                       |
| 1. Pod-1: SET lock:seat:evt1:A1 "userA:tok1" NX PX 600000  --> OK!    |
| 2. Pod-2: SET lock:seat:evt1:A1 "userB:tok2" NX PX 600000  --> NIL!   |
+-----------------------------------------------------------------------+
        |                                        |
        | (Menang Lock Redis)                    | (Gagal Lock -> Fail-Fast!)
        v                                        v
+--------------------------------------+   HTTP 409 Conflict
| PostgreSQL Primary (ACID TX)         |   {"error": "seat A1 already locked"}
| 1. INSERT INTO reservations (10 min) |   (Tidak menyentuh PostgreSQL!)
| 2. UPDATE seats                      |
|    SET status='RESERVED',            |
|        reserved_by='userA',          |
|        reservation_id=$resID,        |
|        reserved_until=NOW()+10m,     |
|        version=version+1             |
|    WHERE event_id=$1 AND seat_code=$2|
|      AND (status='AVAILABLE' OR      |
|          (status='RESERVED' AND      |
|           reserved_until < NOW()));  |
| 3. COMMIT                            |
+--------------------------------------+
        |
        v
 Update Redis Seat Map Cache (HSET seatmap:event:evt1 A1 "RESERVED")
        |
        v
 HTTP 201 Created {reservation_id, seat_codes: ["A1"], expires_at}
```

### B. Pencegahan Deadlock Multi-Kursi (`[A1, A2]` vs `[A2, A1]`)

```text
TANPA SORTING (DEADLOCK!)                 DENGAN SORTING ASCENDING (AMAN!)
-------------------------                 --------------------------------
User A minta [A1, A2]                     User A minta [A1, A2] -> sort -> [A1, A2]
User B minta [A2, A1]                     User B minta [A2, A1] -> sort -> [A1, A2]

t1: User A lock A1 (OK)                   t1: User A lock A1 (OK)
t1: User B lock A2 (OK)                   t1: User B lock A1 (GAGAL / TUNGGU!)
t2: User A coba lock A2 -> GAGAL/TUNGGU   t2: User A lock A2 (OK) -> DB TX COMMIT!
t2: User B coba lock A1 -> GAGAL/TUNGGU   t3: User B langsung terima 409 Conflict
    ==> CIRCULAR WAIT / LIVELOCK!             (atau lanjut rapi setelah A selesai)
```

### C. Penanganan Race Condition Saat Checkout (Lock Expired Sebelum Commit)

```text
Timeline Kursi A1:
---------------------------------------------------------------------------------
t = 00:00  User A mengunci A1 (Redis TTL 10m, DB reserved_until = 10:00)
t = 09:59  User A menekan tombol "Konfirmasi & Bayar" (request melambat di jaringan)
t = 10:00  Redis key lock:seat:evt1:A1 EXPIRED otomatis!
           DB status masih 'RESERVED', tetapi reserved_until (10:00) < NOW()!
t = 10:01  User B memilih A1:
           - Redis SET NX berhasil ("userB:tok9")
           - DB Conditional Update berhasil karena reserved_until < NOW()
           - Baris seats A1 kini: reserved_by='userB', reservation_id='res-B',
             reserved_until=20:01, version=2
t = 10:02  Request checkout User A (res-A) akhirnya tiba di PostgreSQL:
           - Query checkout WAJIB mengecek:
               UPDATE seats
               SET status = 'PAID', version = version + 1
               WHERE reservation_id = 'res-A'
                 AND reserved_by = 'userA'
                 AND status = 'RESERVED'
                 AND reserved_until > NOW();
           - Hasil: RowsAffected = 0! (Karena kursi A1 sudah milik res-B / userB)
           - Transaksi User A di-ROLLBACK -> HTTP 410 Gone / 409 Reservation Expired
           - Kursi A1 milik User B 100% AMAN!
---------------------------------------------------------------------------------
```

### D. Arsitektur Read Seat Map vs Write Seat Lock

```text
100.000 Users (Lihat Peta Kursi)          Pengguna Memilih Kursi A1
        |                                         |
        v                                         v
  GET /v1/events/:id/seats                POST /v1/events/:id/seats/reserve
        |                                         |
        v                                         v
+---------------------------+           +-------------------------------+
| Redis Seat Map Cache      |           | 1. Sort seat_codes ASC        |
| Hash: seatmap:event:{id}  |           | 2. Redis SET NX PX per kursi  |
| (TTL 2-5s / event-updated)|           |    (rollback via Lua jika     |
| Cache Miss -> Read Replica|           |     salah satu kursi gagal)   |
+---------------------------+           | 3. PostgreSQL Primary TX      |
                                        |    (Conditional UPDATE +      |
                                        |     INSERT reservations)      |
                                        | 4. Sync update Redis seatmap  |
                                        +-------------------------------+
```

---

## 5. Cuplikan Logika Inti (Implementasi Lengkap PostgreSQL, Redis Lua & Go + Gin)

Seluruh kode berikut mengikuti skema kanonik handbook (`seats`, `reservations`, `orders`) dan konvensi Redis key `lock:seat:{event_id}:{seat_code}`.

### A. Desain Skema PostgreSQL & Constraints

```sql
-- 1. Tabel seats kanonik untuk kursi bernomor (VIP konser / bioskop / stadion)
CREATE TABLE seats (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id       UUID        NOT NULL REFERENCES events(id),
    tier_id        UUID        NOT NULL REFERENCES ticket_tiers(id),
    seat_code      VARCHAR(16) NOT NULL,
    status         VARCHAR(16) NOT NULL DEFAULT 'AVAILABLE'
                   CHECK (status IN ('AVAILABLE', 'RESERVED', 'PAID')),
    reserved_by    UUID        NULL,
    reservation_id UUID        NULL REFERENCES reservations(id),
    reserved_until TIMESTAMPTZ NULL,
    version        INT         NOT NULL DEFAULT 1,

    -- Constraint 1: Tidak boleh ada dua baris dengan nomor kursi sama di satu event
    CONSTRAINT uq_seats_event_seat_code UNIQUE (event_id, seat_code),

    -- Constraint 2: Konsistensi state kolom kepemilikan kursi
    CONSTRAINT chk_seats_state_consistency CHECK (
        (status = 'AVAILABLE' AND reserved_by IS NULL AND reservation_id IS NULL AND reserved_until IS NULL)
        OR
        (status = 'RESERVED'  AND reserved_by IS NOT NULL AND reservation_id IS NOT NULL AND reserved_until IS NOT NULL)
        OR
        (status = 'PAID'      AND reserved_by IS NOT NULL AND reservation_id IS NOT NULL)
    )
);

-- 2. Tabel reservations kanonik (TTL 10 menit)
CREATE TABLE reservations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id   UUID        NOT NULL REFERENCES events(id),
    tier_id    UUID        NOT NULL REFERENCES ticket_tiers(id),
    user_id    UUID        NOT NULL,
    quantity   INT         NOT NULL CHECK (quantity > 0),
    status     VARCHAR(16) NOT NULL DEFAULT 'ACTIVE'
               CHECK (status IN ('ACTIVE', 'COMPLETED', 'EXPIRED', 'CANCELLED')),
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. Tabel orders kanonik (1 order unik per reservation + idempotency key per user)
CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id  UUID        NOT NULL UNIQUE REFERENCES reservations(id),
    user_id         UUID        NOT NULL,
    total_cents     BIGINT      NOT NULL CHECK (total_cents >= 0),
    status          VARCHAR(16) NOT NULL DEFAULT 'PENDING'
                    CHECK (status IN ('PENDING', 'PAID', 'FAILED', 'CANCELLED')),
    idempotency_key VARCHAR(128) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_orders_user_idempotency UNIQUE (user_id, idempotency_key)
);

-- 4. Partial Unique Index: Membatasi maksimal 1 reservasi ACTIVE per user per event
--    (mencegah 1 pengguna menimbun banyak sesi lock kursi bersamaan)
CREATE UNIQUE INDEX uq_reservations_active_user_event
    ON reservations (event_id, user_id)
    WHERE status = 'ACTIVE';

-- 5. Partial Index untuk pencarian cepat kursi RESERVED yang sudah kedaluwarsa (sweeper job)
CREATE INDEX idx_seats_expired_reserved
    ON seats (reserved_until)
    WHERE status = 'RESERVED';

-- 6. Covering Index untuk query seat map cepat per event
CREATE INDEX idx_seats_event_map
    ON seats (event_id, tier_id, seat_code)
    INCLUDE (status, reserved_until);
```

**Penjelasan Desain Skema & Constraints:**
1. `UNIQUE (event_id, seat_code)` memastikan secara fisik di level basis data tidak pernah ada duplikasi kursi `A1` dalam satu konser.
2. `chk_seats_state_consistency` mencegah *invalid partial state*—misalnya kursi berstatus `RESERVED` tetapi `reserved_by` atau `reserved_until` kosong (`NULL`).
3. **Partial Unique Index** `uq_reservations_active_user_event` (`WHERE status = 'ACTIVE'`) memanfaatkan fitur *partial index* PostgreSQL sehingga seorang pengguna dapat memiliki banyak riwayat reservasi `EXPIRED`/`COMPLETED`, tetapi secara atomik hanya boleh memiliki **1 sesi reservasi aktif** pada event yang sama (anti-hoarding oleh bot/scalper). Jika arsitektur Anda menyimpan riwayat perpindahan kursi di tabel terpisah `seat_allocations(seat_id, reservation_id, status)`, pola *partial unique index* yang sama (`CREATE UNIQUE INDEX uq_seat_alloc_active ON seat_allocations (seat_id) WHERE status IN ('ACTIVE', 'COMPLETED')`) juga dapat menjamin satu kursi tidak pernah terikat ke dua alokasi aktif sekaligus.
4. `idx_seats_expired_reserved` (`WHERE status = 'RESERVED'`) membuat query background sweeper tetap kecil dan cepat meski tabel `seats` berisi jutaan kursi historis yang sudah `PAID`.

---

### B. Redis Locking & Lua Safe Release (`seat_locker.go`)

```go
package seat

import (
	"context"
	"errors"
	"fmt"
	"sort"
	"time"

	"github.com/google/uuid"
	"github.com/redis/go-redis/v9"
)

var (
	ErrSeatAlreadyLocked  = errors.New("seat is already locked by another user")
	ErrSeatUnavailable    = errors.New("one or more seats are no longer available")
	ErrReservationExpired = errors.New("reservation has expired or ownership changed")
)

// releaseLocksLua hanya menghapus key Redis yang nilainya PERSIS sama dengan ownerToken.
// Mencegah User A yang lambat menghapus lock milik User B setelah lock A expired.
var releaseLocksLua = redis.NewScript(`
local released = 0
for i = 1, #KEYS do
    if redis.call("GET", KEYS[i]) == ARGV[1] then
        redis.call("DEL", KEYS[i])
        released = released + 1
    end
end
return released
`)

// acquireMultipleLocksLua mengunci seluruh kursi secara atomik di satu eksekusi Redis:
// semua kursi berhasil dikunci bersama, atau 0 kursi dikunci jika salah satu sudah terkunci.
var acquireMultipleLocksLua = redis.NewScript(`
local ownerToken = ARGV[1]
local ttlMs      = tonumber(ARGV[2])

-- Fase 1: Periksa ketersediaan seluruh kursi terlebih dahulu
for i = 1, #KEYS do
    if redis.call("EXISTS", KEYS[i]) == 1 then
        return {0, KEYS[i]}
    end
end

-- Fase 2: Semua kosong -> pasang lock seluruh kursi sekaligus
for i = 1, #KEYS do
    redis.call("SET", KEYS[i], ownerToken, "NX", "PX", ttlMs)
end

return {1, ""}
`)

type RedisSeatLocker struct {
	rdb *redis.Client
}

func NewRedisSeatLocker(rdb *redis.Client) *RedisSeatLocker {
	return &RedisSeatLocker{rdb: rdb}
}

func seatLockKey(eventID, seatCode string) string {
	return fmt.Sprintf("lock:seat:%s:%s", eventID, seatCode)
}

func seatMapCacheKey(eventID string) string {
	return fmt.Sprintf("seatmap:event:%s", eventID)
}

// AcquireSeats mengurutkan seatCodes ascending, lalu mengunci semuanya di Redis secara atomik.
// Mengembalikan ownerToken (<user_id>:<uuid>) yang wajib disimpan untuk safe release.
func (l *RedisSeatLocker) AcquireSeats(
	ctx context.Context,
	eventID string,
	userID string,
	seatCodes []string,
	ttl time.Duration,
) (string, []string, error) {
	sortedCodes := normalizeAndSortSeats(seatCodes)
	keys := make([]string, len(sortedCodes))
	for i, code := range sortedCodes {
		keys[i] = seatLockKey(eventID, code)
	}

	ownerToken := fmt.Sprintf("%s:%s", userID, uuid.NewString())

	// Untuk single seat (misal "A1"), SET NX PX langsung juga valid;
	// Lua script menyatukan single-seat & multi-seat agar atomik all-or-nothing.
	res, err := acquireMultipleLocksLua.Run(ctx, l.rdb, keys, ownerToken, ttl.Milliseconds()).Slice()
	if err != nil {
		return "", nil, fmt.Errorf("redis acquire seat locks: %w", err)
	}

	okFlag, _ := res[0].(int64)
	if okFlag == 0 {
		conflictKey, _ := res[1].(string)
		return "", nil, fmt.Errorf("%w (%s)", ErrSeatAlreadyLocked, conflictKey)
	}

	return ownerToken, sortedCodes, nil
}

// ReleaseSeats melepas seluruh lock kursi secara aman menggunakan Lua compare-and-delete.
func (l *RedisSeatLocker) ReleaseSeats(
	ctx context.Context,
	eventID string,
	seatCodes []string,
	ownerToken string,
) error {
	keys := make([]string, len(seatCodes))
	for i, code := range seatCodes {
		keys[i] = seatLockKey(eventID, code)
	}
	return releaseLocksLua.Run(ctx, l.rdb, keys, ownerToken).Err()
}

// UpdateSeatMapStatus memperbarui cache peta kursi (best-effort; TTL singkat sebagai fallback).
func (l *RedisSeatLocker) UpdateSeatMapStatus(
	ctx context.Context,
	eventID string,
	seatCodes []string,
	status string,
) {
	if len(seatCodes) == 0 {
		return
	}
	fields := make([]any, 0, len(seatCodes)*2)
	for _, code := range seatCodes {
		fields = append(fields, code, status)
	}
	_ = l.rdb.HSet(ctx, seatMapCacheKey(eventID), fields...).Err()
}

// normalizeAndSortSeats menghapus duplikat dan mengurutkan seat_code secara ascending
// untuk mencegah deadlock pada multi-seat booking ([A2, A1] -> [A1, A2]).
func normalizeAndSortSeats(raw []string) []string {
	seen := make(map[string]struct{}, len(raw))
	out := make([]string, 0, len(raw))
	for _, s := range raw {
		if _, exists := seen[s]; !exists && s != "" {
			seen[s] = struct{}{}
			out = append(out, s)
		}
	}
	sort.Strings(out)
	return out
}
```

**Penjelasan Cara Kerja `RedisSeatLocker`:**
1. **`normalizeAndSortSeats`**: Sebelum menyentuh Redis atau PostgreSQL, daftar kursi selalu dibersihkan dari duplikat dan diurutkan ascending (`["A2", "A1"]` menjadi `["A1", "A2"]`). Urutan deterministik ini menjamin seluruh transaksi mengambil kunci dalam urutan identik.
2. **`acquireMultipleLocksLua`**: Pada single-instance Redis (atau cluster dengan hash tag `{event_id}` seperti `lock:seat:{event_id}:A1` agar semua kursi dalam 1 event berada di slot hash yang sama), Lua script mengeksekusi pemeriksaan `EXISTS` dan pemasangan `SET ... NX PX` secara atomik tanpa interupsi request lain. Jika kursi `A2` sudah dikunci User B, kursi `A1` tidak pernah sempat dikunci untuk User A (*zero partial lock leak*).
3. **`ownerToken` (`<user_id>:<uuid>`)**: Menggabungkan `userID` dengan UUID unik per request memastikan bahkan jika User A membuka dua tab browser bersamaan, tab pertama tidak bisa menghapus lock milik tab kedua.
4. **`releaseLocksLua`**: Mengecek `GET KEYS[i] == ARGV[1]` secara atomik sebelum `DEL`. Jika lock User A sudah kedaluwarsa dan kini `lock:seat:evt1:A1` berisi `"userB:tok9"`, Lua melewati key tersebut sehingga lock User B tetap aman.

---

### C. PostgreSQL Repository: Conditional Seat Claim, Re-Claim Expired, & Authoritative Checkout (`seat_repository.go`)

```go
package seat

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"time"
)

type SeatSummary struct {
	SeatCode      string     `json:"seat_code"`
	TierID        string     `json:"tier_id"`
	Status        string     `json:"status"`
	ReservedUntil *time.Time `json:"reserved_until,omitempty"`
}

type ReservationResult struct {
	ReservationID string    `json:"reservation_id"`
	EventID       string    `json:"event_id"`
	SeatCodes     []string  `json:"seat_codes"`
	ExpiresAt     time.Time `json:"expires_at"`
}

type SeatRepository struct {
	db *sql.DB
}

func NewSeatRepository(db *sql.DB) *SeatRepository {
	return &SeatRepository{db: db}
}

// ReserveSeatsTX mengklaim 1 atau banyak kursi secara atomik di PostgreSQL.
// Mendukung lazy re-claim untuk kursi RESERVED yang reserved_until-nya sudah kedaluwarsa.
// Prasyarat: sortedSeatCodes HARUS sudah terurut ascending untuk mencegah deadlock!
func (r *SeatRepository) ReserveSeatsTX(
	ctx context.Context,
	eventID string,
	tierID string,
	userID string,
	sortedSeatCodes []string,
	holdDuration time.Duration,
) (*ReservationResult, error) {
	tx, err := r.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return nil, fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// Lindungi connection pool dari antrean lock yang menggantung
	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return nil, fmt.Errorf("set lock_timeout: %w", err)
	}

	expiresAt := time.Now().UTC().Add(holdDuration)

	// 1. Buat baris reservasi ACTIVE berdurasi 10 menit
	var reservationID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO reservations (event_id, tier_id, user_id, quantity, status, expires_at)
		VALUES ($1, $2, $3, $4, 'ACTIVE', $5)
		RETURNING id
	`, eventID, tierID, userID, len(sortedSeatCodes), expiresAt).Scan(&reservationID)
	if err != nil {
		return nil, fmt.Errorf("insert reservation: %w", err)
	}

	// 2. Klaim setiap kursi sesuai urutan ascending dengan Conditional UPDATE
	for _, seatCode := range sortedSeatCodes {
		var seatID string
		err := tx.QueryRowContext(ctx, `
			SELECT id
			FROM seats
			WHERE event_id = $1 AND tier_id = $2 AND seat_code = $3
		`, eventID, tierID, seatCode).Scan(&seatID)
		if errors.Is(err, sql.ErrNoRows) {
			return nil, fmt.Errorf("%w: seat %s not found", ErrSeatUnavailable, seatCode)
		}
		if err != nil {
			return nil, fmt.Errorf("lookup seat %s: %w", seatCode, err)
		}

		// Conditional Update otoritatif:
		// Hanya berhasil jika kursi AVAILABLE atau RESERVED yang sudah melewati reserved_until
		res, err := tx.ExecContext(ctx, `
			UPDATE seats
			SET status         = 'RESERVED',
			    reserved_by    = $2,
			    reservation_id = $3,
			    reserved_until = $4,
			    version        = version + 1
			WHERE id = $1
			  AND (
			      status = 'AVAILABLE'
			      OR (status = 'RESERVED' AND reserved_until < NOW())
			  )
		`, seatID, userID, reservationID, expiresAt)
		if err != nil {
			return nil, fmt.Errorf("claim seat %s: %w", seatCode, err)
		}

		affected, err := res.RowsAffected()
		if err != nil {
			return nil, fmt.Errorf("rows affected seat %s: %w", seatCode, err)
		}
		if affected == 0 {
			// Satu kursi saja tidak tersedia -> seluruh transaksi di-rollback (all-or-nothing)
			return nil, fmt.Errorf("%w: seat %s already taken", ErrSeatUnavailable, seatCode)
		}
	}

	if err := tx.Commit(); err != nil {
		return nil, fmt.Errorf("commit seat reservation: %w", err)
	}

	return &ReservationResult{
		ReservationID: reservationID,
		EventID:       eventID,
		SeatCodes:     sortedSeatCodes,
		ExpiresAt:     expiresAt,
	}, nil
}

// ConfirmSeatCheckoutTX memverifikasi kepemilikan & masa berlaku kursi secara otoritatif
// di PostgreSQL untuk menutup race condition saat Redis lock sudah expired sebelum commit.
func (r *SeatRepository) ConfirmSeatCheckoutTX(
	ctx context.Context,
	reservationID string,
	userID string,
	idempotencyKey string,
	totalCents int64,
) (string, []string, error) {
	tx, err := r.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return "", nil, fmt.Errorf("begin checkout tx: %w", err)
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return "", nil, fmt.Errorf("set lock_timeout: %w", err)
	}

	// 1. Kunci baris reservation dan verifikasi masih ACTIVE dan belum expired
	var expectedQty int
	var eventID string
	err = tx.QueryRowContext(ctx, `
		SELECT event_id, quantity
		FROM reservations
		WHERE id = $1
		  AND user_id = $2
		  AND status = 'ACTIVE'
		  AND expires_at > NOW()
		FOR UPDATE
	`, reservationID, userID).Scan(&eventID, &expectedQty)
	if errors.Is(err, sql.ErrNoRows) {
		return "", nil, ErrReservationExpired
	}
	if err != nil {
		return "", nil, fmt.Errorf("lock reservation: %w", err)
	}

	// 2. Kunci dan ubah kursi menjadi PAID hanya jika masih milik userID dan belum expired!
	//    ORDER BY seat_code ASC menjamin tidak ada deadlock dengan proses lain.
	rows, err := tx.QueryContext(ctx, `
		WITH target_seats AS (
			SELECT id
			FROM seats
			WHERE reservation_id = $1
			  AND reserved_by = $2
			  AND status = 'RESERVED'
			  AND reserved_until > NOW()
			ORDER BY seat_code ASC
			FOR UPDATE
		)
		UPDATE seats s
		SET status  = 'PAID',
		    version = s.version + 1
		FROM target_seats ts
		WHERE s.id = ts.id
		RETURNING s.seat_code
	`, reservationID, userID)
	if err != nil {
		return "", nil, fmt.Errorf("confirm seats to PAID: %w", err)
	}
	defer rows.Close()

	confirmedCodes := make([]string, 0, expectedQty)
	for rows.Next() {
		var code string
		if err := rows.Scan(&code); err != nil {
			return "", nil, fmt.Errorf("scan confirmed seat: %w", err)
		}
		confirmedCodes = append(confirmedCodes, code)
	}
	if err := rows.Err(); err != nil {
		return "", nil, fmt.Errorf("iterate confirmed seats: %w", err)
	}

	// Wajib cocok persis: jika ada 1 kursi saja sudah diambil user lain setelah expired, gagalkan!
	if len(confirmedCodes) != expectedQty {
		return "", nil, ErrReservationExpired
	}

	// 3. Tandai reservasi sebagai COMPLETED
	if _, err := tx.ExecContext(ctx, `
		UPDATE reservations
		SET status = 'COMPLETED'
		WHERE id = $1
	`, reservationID); err != nil {
		return "", nil, fmt.Errorf("complete reservation: %w", err)
	}

	// 4. Buat baris order secara idempoten (dilindungi UNIQUE reservation_id & user+idempotency_key)
	var orderID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO orders (reservation_id, user_id, total_cents, status, idempotency_key)
		VALUES ($1, $2, $3, 'PAID', $4)
		RETURNING id
	`, reservationID, userID, totalCents, idempotencyKey).Scan(&orderID)
	if err != nil {
		return "", nil, fmt.Errorf("insert order: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return "", nil, fmt.Errorf("commit checkout tx: %w", err)
	}

	return orderID, confirmedCodes, nil
}
```

**Penjelasan Cara Kerja `SeatRepository`:**
1. **Lazy Re-Claim di Conditional Update**: Klausa `WHERE id = $1 AND (status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW()))` berarti kursi yang reservasinya sudah lewat 10 menit dapat langsung direbut secara aman oleh pembeli berikutnya tanpa harus menunggu background sweeper selesai menyapu tabel.
2. **All-or-Nothing Multi-Seat Reservation**: Jika User A memesan `["A1", "A2"]`, `A1` berhasil di-update tetapi `A2` mengembalikan `RowsAffected == 0`, fungsi segera mengembalikan `ErrSeatUnavailable` dan `defer tx.Rollback()` membatalkan klaim `A1` maupun baris `reservations`.
3. **Authoritative Checkout Guard**: Pada `ConfirmSeatCheckoutTX`, query tidak pernah memercayai status lock Redis. PostgreSQL mengunci `reservations` (`status = 'ACTIVE' AND expires_at > NOW()`) dan mengunci kursi dalam urutan `ORDER BY seat_code ASC FOR UPDATE` dengan syarat `reserved_by = $2 AND status = 'RESERVED' AND reserved_until > NOW()`. Pemeriksaan `len(confirmedCodes) != expectedQty` menjamin seluruh kursi masih utuh milik pengguna sebelum `orders` dibuat.

---

### D. Service Layer & Gin HTTP Handler (`seat_service.go` & `seat_handler.go`)

```go
package seat

import (
	"context"
	"errors"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

const defaultSeatHoldTTL = 10 * time.Minute

type SeatService struct {
	repo   *SeatRepository
	locker *RedisSeatLocker
}

func NewSeatService(repo *SeatRepository, locker *RedisSeatLocker) *SeatService {
	return &SeatService{repo: repo, locker: locker}
}

// ReserveSeats mengorkestrasi: sort -> Redis atomic lock -> DB TX -> update seat map cache.
func (s *SeatService) ReserveSeats(
	ctx context.Context,
	eventID, tierID, userID string,
	seatCodes []string,
) (*ReservationResult, error) {
	// 1. Fail-fast di Redis (sudah termasuk normalisasi & sorting ascending)
	ownerToken, sortedCodes, err := s.locker.AcquireSeats(
		ctx, eventID, userID, seatCodes, defaultSeatHoldTTL,
	)
	if err != nil {
		return nil, err
	}

	// 2. Persistensi otoritatif di PostgreSQL (10 menit)
	result, err := s.repo.ReserveSeatsTX(
		ctx, eventID, tierID, userID, sortedCodes, defaultSeatHoldTTL,
	)
	if err != nil {
		// Wajib lepas lock Redis secara aman (Lua compare-and-delete) jika DB gagal!
		releaseCtx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
		defer cancel()
		_ = s.locker.ReleaseSeats(releaseCtx, eventID, sortedCodes, ownerToken)
		return nil, err
	}

	// 3. Perbarui cache peta kursi agar pengguna lain segera melihat kursi berwarna abu-abu
	s.locker.UpdateSeatMapStatus(ctx, eventID, sortedCodes, "RESERVED")
	return result, nil
}

// ConfirmCheckout mengonfirmasi kursi RESERVED -> PAID di PostgreSQL lalu memperbarui cache peta kursi.
func (s *SeatService) ConfirmCheckout(
	ctx context.Context,
	eventID, reservationID, userID, idempotencyKey string,
	totalCents int64,
) (string, []string, error) {
	orderID, confirmedCodes, err := s.repo.ConfirmSeatCheckoutTX(
		ctx, reservationID, userID, idempotencyKey, totalCents,
	)
	if err != nil {
		return "", nil, err
	}

	// Sinkronkan status PAID ke cache seat map
	s.locker.UpdateSeatMapStatus(ctx, eventID, confirmedCodes, "PAID")
	return orderID, confirmedCodes, nil
}

// --- Gin HTTP Handler ---

type SeatHandler struct {
	svc *SeatService
}

func NewSeatHandler(svc *SeatService) *SeatHandler {
	return &SeatHandler{svc: svc}
}

type reserveSeatsRequest struct {
	TierID    string   `json:"tier_id" binding:"required,uuid"`
	SeatCodes []string `json:"seat_codes" binding:"required,min=1,max=6"`
}

type confirmSeatCheckoutRequest struct {
	EventID    string `json:"event_id" binding:"required,uuid"`
	TotalCents int64  `json:"total_cents" binding:"required,gt=0"`
}

func (h *SeatHandler) RegisterRoutes(rg *gin.RouterGroup) {
	rg.POST("/events/:eventId/seats/reserve", h.ReserveSeats)
	rg.POST("/reservations/:reservationId/confirm-seats", h.ConfirmSeatCheckout)
}

func (h *SeatHandler) ReserveSeats(c *gin.Context) {
	eventID := c.Param("eventId")
	userID := c.GetString("user_id") // dari auth middleware

	var req reserveSeatsRequest
	if err := c.ShouldBindJSON(&req); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid request payload"})
		return
	}

	ctx, cancel := context.WithTimeout(c.Request.Context(), 5*time.Second)
	defer cancel()

	res, err := h.svc.ReserveSeats(ctx, eventID, req.TierID, userID, req.SeatCodes)
	if err != nil {
		switch {
		case errors.Is(err, ErrSeatAlreadyLocked), errors.Is(err, ErrSeatUnavailable):
			c.JSON(http.StatusConflict, gin.H{
				"error":   "seat_unavailable",
				"message": "One or more selected seats have just been taken. Please pick another seat.",
			})
			return
		default:
			c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to reserve seats"})
			return
		}
	}

	c.JSON(http.StatusCreated, res)
}

func (h *SeatHandler) ConfirmSeatCheckout(c *gin.Context) {
	reservationID := c.Param("reservationId")
	userID := c.GetString("user_id")
	idempotencyKey := c.GetHeader("Idempotency-Key")
	if idempotencyKey == "" {
		c.JSON(http.StatusBadRequest, gin.H{"error": "Idempotency-Key header is required"})
		return
	}

	var req confirmSeatCheckoutRequest
	if err := c.ShouldBindJSON(&req); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid checkout payload"})
		return
	}

	ctx, cancel := context.WithTimeout(c.Request.Context(), 5*time.Second)
	defer cancel()

	orderID, seats, err := h.svc.ConfirmCheckout(
		ctx, req.EventID, reservationID, userID, idempotencyKey, req.TotalCents,
	)
	if err != nil {
		if errors.Is(err, ErrReservationExpired) {
			c.JSON(http.StatusGone, gin.H{
				"error":   "reservation_expired",
				"message": "Your 10-minute seat hold has expired before checkout completed.",
			})
			return
		}
		c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to confirm seat checkout"})
		return
	}

	c.JSON(http.StatusOK, gin.H{
		"order_id":   orderID,
		"seat_codes": seats,
		"status":     "PAID",
	})
}
```

**Penjelasan Cara Kerja Alur Service & Handler:**
1. **`ReserveSeats` (Service)**: Menjalankan pola *Redis-first fail-fast + DB authoritative commit*. Perhatikan penggunaan `context.Background()` ber-timeout 2 detik saat melepaskan lock Redis di cabang error DB: jika konteks HTTP client kebetulan sudah dibatalkan (`context.Canceled`) tepat saat DB gagal, proses pembersihan lock Redis tetap tereksekusi tuntas agar kursi `A1` tidak tersandera selama 10 menit.
2. **Batas `max=6` di Gin Binding**: Membatasi maksimal 6 kursi per transaksi bukan sekadar aturan bisnis anti-calo, melainkan perlindungan teknis agar jumlah kunci yang dipegang dalam satu eksekusi Lua dan satu transaksi PostgreSQL selalu kecil dan berlatensi konstan.
3. **Respons HTTP Semantik**: Perebutan kursi oleh User B dikembalikan sebagai **`409 Conflict`** agar frontend langsung me-refresh peta kursi dan menyarankan kursi bersebelahan; sedangkan reservasi yang kedaluwarsa saat checkout dikembalikan sebagai **`410 Gone`** agar frontend mengarahkan pengguna memilih kursi baru.

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Perbandingan Strategi Seat Locking

| Strategi | Cara Kerja | Kelebihan | Kekurangan |
| :--- | :--- | :--- | :--- |
| **DB-Only (`SELECT ... FOR UPDATE` / Conditional Update)** | Semua klik langsung masuk ke PostgreSQL Primary | Arsitektur sederhana, tidak perlu sinkronisasi Redis | Saat ribuan user mengklik kursi `A1`, connection pool PostgreSQL cepat jenuh oleh *lock contention* |
| **Redis-Only Lock (Tanpa DB State)** | Hanya mengandalkan `SET lock:seat:... NX PX` sampai bayar | Latensi sangat rendah (< 2ms) | **Berbahaya**: failover/restart Redis menghapus seluruh lock; rawan *double-booking* saat TTL kedaluwarsa di tengah checkout |
| **Hybrid: Redis Short Mutex (5–10s) + DB 10-Min `RESERVED`** | Redis hanya mengunci saat proses tulis singkat; DB menampung hold 10 menit | Memori Redis hemat; mudah mengandalkan DB untuk expired re-claim | Request kedua yang datang 15 detik kemudian tetap menyentuh DB (walau ditolak cepat lewat index) |
| **Hybrid: Redis 10-Min Lock + DB 10-Min `RESERVED` (Direkomendasikan)** | Redis memegang `lock:seat:{event_id}:{seat_code}` 10 menit + DB `seats.status = 'RESERVED'` + validasi checkout di DB | 99% kontensi pada kursi populer ditolak < 2ms di Redis; tetap 100% aman oleh DB sebagai *source of truth* | Membutuhkan disiplin sinkronisasi saat pembatalan dini (*early cancel*) atau re-claim kursi |

### Kelebihan Pendekatan Hybrid (Redis + PostgreSQL)
- **Skalabilitas Baca & Tulis Seimbang**: Peta kursi dibaca dari Redis Hash/Read Replica, bentrokan tulis ditahan Redis `SET NX PX`, dan kebenaran akhir dijamin ACID PostgreSQL.
- **Tahan Banting Terhadap Kegagalan Parsial**: Jika Redis kehilangan key karena failover, *conditional update* PostgreSQL tetap menolak pemesanan ganda.
- **Anti-Deadlock Deterministik**: Sorting `seat_code` secara ascending memastikan transaksi multi-kursi tidak pernah mengalami *circular wait*.

### Kekurangan & Biaya Operasional
- **Stale Seat Map Singkat (1–3 Detik)**: Pengguna bisa melihat kursi `A1` masih hijau di layar walau baru saja dikunci 300ms lalu; frontend wajib menangani `409 Conflict` dengan UX yang mulus.
- **Redis Cluster Hash Slot Requirement**: Agar Lua script multi-kursi (`acquireMultipleLocksLua`) berjalan di **Redis Cluster**, seluruh key dalam 1 event wajib menggunakan *hash tag* `{event_id}` (misalnya `lock:seat:{evt-01}:A1` dan `lock:seat:{evt-01}:A2`) agar dipetakan ke hash slot yang sama.

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Konser VIP Bernomor, Bioskop, Teater, Stadion, & Transportasi**: Setiap tiket merujuk pada koordinat fisik spesifik (`row`, `seat_code`) yang dipilih langsung oleh pengguna.
- **Pemesanan Multi-Item Spesifik (All-or-Nothing)**: Pengguna ingin duduk bersebelahan (`A1`, `A2`, `A3`); jika `A2` gagal, `A1` dan `A3` tidak boleh terpesan sebagian.
- **Event dengan Puncak Kontensi Tinggi**: Ribuan pengguna masuk bersamaan dan berlomba memilih baris depan/tengah terbaik dalam beberapa detik pertama.

### Kapan Jangan Pakai
- **Tiket General Admission (Standing / Festival Tanpa Nomor Kursi)**: Jangan membuat 5.000 baris `seats` dan mengunci satu per satu untuk kategori berdiri bebas—cukup gunakan counter stok atomik pada `ticket_tiers.available_stock` (Bab 03 & Bab 04) agar jauh lebih cepat dan sederhana.
- **Sistem dengan Trafik Sangat Rendah (Misalnya Rapat Internal / Booking Ruang Kantor Kecil)**: Jika puncak trafik hanya 5–10 RPS, PostgreSQL Conditional Update + `UNIQUE` constraint saja sudah lebih dari cukup tanpa menambah kompleksitas operasi Redis lock.
- **Menahan Kursi Tanpa Batas Waktu (No TTL)**: Jangan pernah mengunci kursi tanpa `PX` di Redis dan tanpa `reserved_until` di PostgreSQL—satu pengguna yang menutup browser akan mengunci kursi selamanya (*ghost hold*).

---

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

1. **`seat_lock_acquire_total{result="acquired|conflict|error"}` (Counter)**:
   Melacak rasio keberhasilan vs bentrokan lock di Redis. Lonjakan tajam `conflict` pada menit awal flash sale adalah normal, tetapi lonjakan `error` menandakan gangguan konektivitas Redis atau *CROSSSLOT error* pada Redis Cluster.
2. **`seat_reserve_db_conflict_total` (Counter)**:
   Menghitung berapa kali request lolos dari Redis tetapi ditolak oleh PostgreSQL Conditional Update (`RowsAffected == 0`). Dalam operasi sehat, angka ini harus mendekati **0**; jika meningkat, artinya terjadi *Redis lock drift*, TTL tidak sinkron, atau Redis failover.
3. **`seat_checkout_expired_race_total` (Counter)**:
   Mencatat jumlah checkout yang gagal karena `ErrReservationExpired` (`reserved_until <= NOW()` atau kursi sudah direbut ulang). Berguna untuk mengevaluasi apakah durasi hold 10 menit terlalu singkat bagi alur pembayaran tertentu.
4. **`seat_multilock_deadlock_total` (Counter)**:
   Menghitung error PostgreSQL `SQLSTATE 40P01` (*deadlock detected*) pada transaksi `seats`. Target produksi mutlak: **0** berkat pengurutan `seat_code` ascending.
5. **`seat_map_cache_stale_conflict_ratio` (Gauge / Derived Ratio)**:
   Rasio antara respons `409 Conflict` terhadap total permintaan pemilihan kursi. Jika terlalu tinggi (> 40% di luar puncak flash sale), kurangi TTL cache peta kursi atau aktifkan pembaruan *push* via WebSocket/SSE.
6. **`seat_hold_reclaimed_total{source="lazy|sweeper"}` (Counter)**:
   Memantau berapa banyak kursi kedaluwarsa yang kembali ke pool `AVAILABLE` baik lewat *lazy re-claim* saat request baru masuk maupun lewat background sweeper / delayed queue (Bab 07).

---

## 9. Studi Kasus Kegagalan Nyata & Edge Cases

### Kasus 1: Redis Failover di Tengah Penjualan Kursi VIP
- **Skenario**: Redis Primary mengalami crash dan Sentinel mempromosikan Replica yang tertinggal replikasi asinkron selama 120ms. Sebanyak 45 key `lock:seat:evt1:*` yang baru ditulis hilang di Primary baru.
- **Apa yang Terjadi Jika Hanya Mengandalkan Redis**: 45 kursi VIP yang sudah di-hold User A langsung bisa dikunci lagi oleh User B di Redis, menghasilkan 45 *double-booked seats*.
- **Mitigasi Arsitektur**: Saat User B lolos dari Redis baru dan memukul PostgreSQL, query `UPDATE seats ... WHERE id = $1 AND (status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW()))` menemukan bahwa kursi tersebut sudah berstatus `RESERVED` dengan `reserved_until > NOW()` milik User A. PostgreSQL mengembalikan `RowsAffected == 0`, User B ditolak bersih dengan `409 Conflict`, dan integritas data 100% utuh.

### Kasus 2: Lock Expiry Tepat Saat Pengguna Menekan Tombol Bayar
- **Skenario**: User A memilih `A1` pukul 10:00:00 (`reserved_until = 10:10:00`). User A memasukkan OTP kartu kredit pada 10:09:58; callback Payment Gateway sukses baru tiba pukul 10:10:04. Sementara itu, pada 10:10:02 User B sudah merebut kursi `A1`.
- **Mitigasi Arsitektur**:
  1. **Grace Window / Buffer**: Di layer pembayaran, tetapkan batas waktu inisiasi pembayaran sedikit lebih ketat dari TTL kursi (misalnya tombol bayar ditutup di menit 09:30, sementara lock DB & Redis berlaku 10:00) untuk memperkecil jendela tabrakan.
  2. **Authoritative Guard + Auto-Refund**: Jika webhook pembayaran User A tetap datang setelah kursi `A1` sah menjadi milik User B, `ConfirmSeatCheckoutTX` menolak konfirmasi kursi (`ErrReservationExpired`) dan memicu alur kompensasi otomatis (*auto-refund* / *manual reconciliation queue*, dibahas lebih lanjut di Bab 08 & Bab 10) alih-alih mencetak dua tiket untuk kursi `A1`.

### Kasus 3: Bot Scalper Memborong Lock Kursi Tanpa Pernah Membayar (*Seat Hoarding*)
- **Skenario**: 50 akun bot terus mengunci 6 kursi setiap 10 menit untuk membuat konser terlihat *sold out* bagi pembeli asli, lalu melepaskannya di detik terakhir.
- **Mitigasi Arsitektur**:
  - Partial unique index `uq_reservations_active_user_event` membatasi 1 reservasi aktif per pengguna per event.
  - Rate limit berbasis `user_id` & IP pada endpoint `/seats/reserve` (misalnya maks 3 kali pembuatan reservasi per 15 menit) ditambah penalti *cooldown* progresif bagi akun yang berulang kali membiarkan reservasi kedaluwarsa tanpa membayar.

### Kasus 4: Kunci Redis Bocor Karena Aplikasi Crash Setelah `AcquireSeats` Sebelum `ReserveSeatsTX`
- **Skenario**: Pod Go berhasil mengeksekusi `SET lock:seat:evt1:A1 ... NX PX 600000`, namun 2ms kemudian pod tersebut mati karena OOMKill sebelum sempat membuka transaksi PostgreSQL.
- **Dampak**: Baris di PostgreSQL masih `AVAILABLE`, tetapi di Redis kursi `A1` terkunci selama 10 menit (*orphan lock*).
- **Mitigasi Arsitektur**: Gunakan pendekatan **two-phase TTL**: pasang Redis lock awal dengan TTL singkat (`PX 15000` / 15 detik) saat akan masuk ke transaksi PostgreSQL, lalu segera perpanjang (`PEXPIRE 600000` via Lua owner-check) hanya setelah PostgreSQL `COMMIT` sukses! Dengan demikian, jika pod mati sebelum DB commit, *orphan lock* otomatis pulih dalam 15 detik, bukan 10 menit.

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Menggunakan `DEL lock:seat:...` Tanpa Lua Script Pengecekan Token**:
   Jika Pod-1 mengalami GC pause 12 menit lalu baru mengeksekusi `DEL lock:seat:evt1:A1`, Pod-1 akan menghapus lock sah yang kini dimiliki User B.  
   *Mitigasi*: Selalu simpan nilai `<user_id>:<uuid>` dan wajib hapus menggunakan Lua compare-and-delete (`GET == ARGV[1] then DEL`).
2. **Lupa Menggunakan Hash Tag `{event_id}` Saat Menjalankan Multi-Key Lua di Redis Cluster**:
   Perintah Lua yang mengakses `lock:seat:evt1:A1` dan `lock:seat:evt1:A2` akan melempar error `CROSSSLOT Keys in request don't hash to the same slot` di Redis Cluster jika hash tag `{evt1}` tidak dipasang.  
   *Mitigasi*: Bungkus `event_id` dalam kurung kurawal pada key cluster: `lock:seat:{evt1}:A1` dan `lock:seat:{evt1}:A2`.
3. **Menyalin Urutan `seat_codes` Mentah dari Payload Client**:
   Client Web/Mobile mengirim array sesuai urutan klik pengguna (`["A2", "A1"]` vs `["A1", "A2"]`). Tanpa pengurutan di backend, multi-seat booking langsung rentan deadlock di PostgreSQL.  
   *Mitigasi*: Selalu jalankan deduplikasi dan `sort.Strings(seatCodes)` di sisi backend sebelum lock Redis maupun query PostgreSQL.
4. **Hanya Mengandalkan Background Sweeper untuk Melepas Kursi Kedaluwarsa**:
   Jika sweeper berjalan setiap 60 detik, kursi yang sudah kedaluwarsa pukul 10:10:00 tidak bisa dibeli sampai 10:11:00.  
   *Mitigasi*: Selalu izinkan *lazy re-claim* langsung di klausa SQL `WHERE id = $1 AND (status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW()))` dan tetap jalankan sweeper/delayed queue untuk membersihkan status `reservations` menjadi `EXPIRED` serta memperbarui cache peta kursi.
5. **Mengembalikan Peta Kursi Tanpa Menimbang `reserved_until < NOW()`**:
   Query peta kursi yang hanya memproyeksikan kolom `status` mentah akan terus menampilkan kursi kedaluwarsa sebagai `RESERVED` (abu-abu) sebelum sweeper lewat.  
   *Mitigasi*: Hitung status efektif saat membaca dari DB: `CASE WHEN status = 'RESERVED' AND reserved_until < NOW() THEN 'AVAILABLE' ELSE status END`.
6. **Tidak Memverifikasi Jumlah Kursi Terkonfirmasi Saat Checkout (`len(confirmedCodes) != expectedQty`)**:
   Pada pemesanan 2 kursi (`A1`, `A2`), jika karena anomali hanya 1 kursi yang lolos filter `UPDATE seats ... RETURNING seat_code`, tidak memeriksa `len == expectedQty` akan menciptakan order berbayar penuh untuk kursi parsial.  
   *Mitigasi*: Selalu pastikan jumlah baris kursi yang berubah menjadi `PAID` sama persis dengan `reservations.quantity`, jika tidak segera `ROLLBACK`.

---

## 11. Rangkuman Singkat

1. **Numbered Seating Adalah Entitas Non-Fungible**: Berbeda dari stok agregat *General Admission*, perebutan kursi spesifik seperti `A1` oleh User A dan User B di milidetik sama memerlukan penguncian per entitas kursi (`event_id`, `seat_code`) disertai pemisahan jalur baca peta kursi (cache/replica) dari jalur tulis otoritatif.
2. **Defense in Depth (Redis + PostgreSQL)**: Gunakan Redis `SET lock:seat:{event_id}:{seat_code} <user_id>:<token> NX PX` (dengan Lua safe release) untuk menolak 99% kontensi secara *fail-fast* dalam < 2ms, dan jadikan PostgreSQL (`UNIQUE (event_id, seat_code)`, partial unique index, serta conditional update `status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW())`) sebagai sumber kebenaran akhir.
3. **Cegah Deadlock Multi-Kursi Secara Struktural**: Selalu lakukan deduplikasi dan pengurutan `seat_code` secara *ascending* di backend sebelum mengambil lock Redis maupun mengunci baris di PostgreSQL, dan pastikan pemesanan multi-kursi berjalan *all-or-nothing*.
4. **Tutup Race Condition Checkout di PostgreSQL**: Jangan pernah memercayai status lock Redis saat mengonfirmasi pembayaran; selalu verifikasi `reserved_by = $user_id AND status = 'RESERVED' AND reserved_until > NOW()` dan cocokkan jumlah kursi yang terkonfirmasi dalam transaksi ACID sebelum mengubah status ke `PAID`.
5. **Interview Takeaway**: *"Saat User A dan User B memilih kursi `A1` di milidetik yang sama, saya menempatkan Redis atomic lock (`SET lock:seat:{event_id}:A1 <user>:<token> NX PX` + Lua compare-and-delete) di depan agar request kalah langsung ditolak `409 Conflict` dalam 1–2ms tanpa membebani database. Pemenangnya lalu menjalankan transaksi PostgreSQL dengan conditional update (`WHERE status = 'AVAILABLE' OR (status = 'RESERVED' AND reserved_until < NOW())`) dan `UNIQUE (event_id, seat_code)` sebagai source of truth. Untuk multi-seat booking (`[A2, A1]` vs `[A1, A2]`), saya selalu men-sort `seat_code` secara ascending sebelum lock untuk meniadakan deadlock, dan pada tahap checkout saya selalu memverifikasi ulang kepemilikan serta `reserved_until > NOW()` di PostgreSQL agar lock Redis yang kedaluwarsa tidak pernah menyebabkan double-booking."*

---

**Navigasi Bab:**
- Bab Sebelumnya: [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.md)
- Bab Selanjutnya: [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
