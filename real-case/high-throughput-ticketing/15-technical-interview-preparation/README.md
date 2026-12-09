# 15. Backend Technical Interview Preparation (High-Throughput Ticketing)

> Baca versi bahasa Inggris: [English Version](README.en.md)

Bab ini adalah panduan persiapan interview teknis (*System Design* dan *Backend Deep-Dive*) berbasis arsitektur produksi sistem ticketing yang dibangun pada Bab 01–14: **Golang + Gin, PostgreSQL (+ PgBouncer), Redis, RabbitMQ, Nginx, Prometheus + Grafana + OpenTelemetry, dan k6**, dengan skenario acuan **100.000 concurrent users memperebutkan 5.000 tiket konser** (kombinasi General Admission dan kursi bernomor seperti `A1`).

Seluruh 14 pertanyaan di bawah ini disusun dalam 4 tema utama yang paling sering diuji interviewer pada level **Mid-to-Senior** hingga **Staff Backend Engineer**. Setiap jawaban ditulis dengan gaya penyampaian lisan yang natural namun terstruktur (*top-down*, berbasis trade-off nyata), dilengkapi poin teknis kunci untuk papan tulis, *follow-up probes* dari interviewer, *red flags* yang harus dihindari, dan tautan balik ke bab pendalaman terkait.

---

## Peta Cepat 14 Pertanyaan Interview

- **Bagian A — Concurrency & Data Integrity**: [Q1 Overselling](#q1-bagaimana-mencegah-overselling-pada-penjualan-tiket) · [Q2 Double Booking Kursi A1](#q2-bagaimana-mencegah-double-booking-pada-kursi-bernomor-misalnya-kursi-a1) · [Q3 Optimistic vs Pessimistic Locking](#q3-apa-perbedaan-optimistic-locking-dan-pessimistic-locking-select--for-update-dan-kapan-pakai-masing-masing-serta-atomic-conditional-update) · [Q4 Race Condition Reservation TTL vs Payment](#q4-bagaimana-menjamin-konsistensi-data-antara-reservation-ttl-10-menit-dan-payment-saat-keduanya-balapan-di-detik-terakhir)
- **Bagian B — High-Traffic & Flash-Sale Scaling**: [Q5 100.000 Users vs 5.000 Tiket](#q5-bagaimana-menangani-100000-concurrent-users-yang-berebut-5000-tiket-bersamaan) · [Q6 Desain Virtual Waiting Room](#q6-bagaimana-mendesain-virtual-waiting-room--queue-gate-yang-adil-dan-anti-bypass) · [Q7 Kapan Pakai Redis & Source of Truth](#q7-kapan-menggunakan-redis-dan-mengapa-redis-tidak-boleh-menjadi-satu-satunya-source-of-truth-stok) · [Q8 PostgreSQL Bottleneck saat Flash Sale](#q8-bagaimana-mengatasi-database-bottleneck-di-postgresql-saat-flash-sale)
- **Bagian C — Asynchronous Workers, Payments, & Reliability**: [Q9 Mengapa Pakai RabbitMQ](#q9-mengapa-menggunakan-message-queue-rabbitmq-daripada-memproses-semuanya-secara-sinkron) · [Q10 Worker Crash/OOM di Tengah Proses](#q10-apa-yang-terjadi-jika-worker-mati-crashoom-di-tengah-pemrosesan-order-atau-pembayaran) · [Q11 Duplicate Payment & Timeout Retry](#q11-bagaimana-menangani-duplicate-payment-termasuk-skenario-koneksi-timeout-lalu-frontend-retry) · [Q12 Duplicate & Out-of-Order Webhook](#q12-bagaimana-menangani-payment-webhook-yang-datang-berulang-kali-atau-tidak-berurutan-out-of-order)
- **Bagian D — Bonus Senior/Staff Deep-Dive**: [Q13 Dual-Write & Transactional Outbox](#q13-bagaimana-memecahkan-dual-write-problem-antara-postgresql-dan-rabbitmq-transactional-outbox-pattern) · [Q14 Verifikasi Pra-Flash Sale (k6 + War Room)](#q14-bagaimana-memverifikasi-sistem-ticketing-siap-menghadapi-flash-sale-sebelum-hari-h-load-testing-k6--war-room-observability)

---

## Cheat Sheet Whiteboard: Framework Interview System Design 45 Menit

Saat interviewer memberi prompt terbuka seperti *"Design a high-throughput concert ticketing system for 100k concurrent users"*, jangan langsung menggambar database atau menyebut teknologi. Gunakan struktur waktu 45 menit berikut di papan tulis:

```text
+-------------------------------------------------------------------------------+
|               45-MINUTE SYSTEM DESIGN WHITEBOARD CHEAT SHEET                  |
+-------------------------------------------------------------------------------+
| [00-05m] 1. CLARIFY REQUIREMENTS & CONSTRAINTS                                |
|   - Functional   : Browse event, seat map / GA tier, hold 10m, checkout, pay  |
|   - Non-Func     : Zero overselling (Strong Consistency on stock/seat),       |
|                    High Availability on read/queue, P99 < 300ms for hold API  |
|   - Scale Anchor : 100,000 concurrent users -> 5,000 tickets (20:1 contention)|
|   - Ask Early    : General Admission only or numbered seats (e.g., A1)?       |
|                    Hold TTL? Multi-ticket per user? Payment gateway async?    |
+-------------------------------------------------------------------------------+
| [05-10m] 2. BACK-OF-THE-ENVELOPE CAPACITY & BOTTLENECK IDENTIFICATION         |
|   - Read burst   : ~50k-100k RPS (event page + seat map -> CDN/Redis)         |
|   - Write burst  : 100k clicks in 1st sec -> MUST shed/throttle before DB!    |
|   - Real DB write: Only 5,000 winning reservations + 5,000 payments           |
|   - Key Insight  : "Postgres tidak boleh melihat 100k write bersamaan. Kita   |
|                     saring 95%+ trafik di Edge, Waiting Room, dan Redis."     |
+-------------------------------------------------------------------------------+
| [10-20m] 3. HIGH-LEVEL ARCHITECTURE & CORE DATA MODEL                         |
|   Client -> CDN/Nginx LB -> Rate Limiter -> Waiting Room (Redis ZSET + JWT)   |
|          -> Go/Gin API -> Redis (Stock Pre-check / Seat Lock / Idemp)         |
|          -> PgBouncer -> PostgreSQL (ACID Source of Truth + Outbox)           |
|          -> Outbox Relay -> RabbitMQ -> Go Workers -> Payment Gateway         |
|   Canonical Tables:                                                           |
|     ticket_tiers (CHECK available_stock >= 0) | seats (UNIQUE event,seat_code)|
|     reservations (TTL 10m, ACTIVE/COMPLETED/EXPIRED) | orders | payments      |
|     idempotency_keys | outbox_events                                          |
+-------------------------------------------------------------------------------+
| [20-35m] 4. DEEP-DIVE ON 3 CRITICAL FAILURE MODES (LEAD THE CONVERSATION!)    |
|   (a) Concurrency : Atomic Conditional Update / SELECT FOR UPDATE + Lock Order|
|   (b) Expiration  : 10m TTL via RabbitMQ Delayed DLX + Sweeper + Late-Pay Guard|
|   (c) Payments    : Idempotency-Key + HMAC Webhook + State Machine + Outbox   |
+-------------------------------------------------------------------------------+
| [35-45m] 5. SCALING, OBSERVABILITY, & TRADE-OFFS                              |
|   - DB Tuning     : Partial/Composite index, PgBouncer Tx pooling, Read Replica|
|   - Resilience    : Manual Ack, Retry w/ Backoff, DLQ, Reconciliation Job     |
|   - Verification  : Staged k6 (1k->10k->100k) + War Room Grafana (RED + Lag)  |
|   - Explicit Trade-off: Eventual consistency on seat-map display vs Strong    |
|                         consistency on final seat reservation in PostgreSQL.  |
+-------------------------------------------------------------------------------+
```

---

## Bagian A — Concurrency & Data Integrity

### Q1. Bagaimana mencegah overselling pada penjualan tiket?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Untuk mencegah overselling, prinsip pertama yang saya pegang adalah **tidak pernah memisahkan operasi baca dan tulis stok di memori aplikasi** (*Read-Modify-Write*). Di arsitektur Go multi-pod, jika 50 goroutine sama-sama membaca `available_stock = 1`, lalu menghitung `1 - 1 = 0` di Go dan melakukan `UPDATE SET available_stock = 0`, semuanya akan lolos dan menciptakan 50 reservasi untuk 1 tiket—bahkan `CHECK (available_stock >= 0)` pun tidak menyelamatkan karena angka yang ditulis adalah `0`, bukan `-1`.
>
> Jadi saya menerapkan pendekatan **defense-in-depth** di tiga lapis:
> 1. **Fast-path pre-filtering di Redis** menggunakan **Lua script atomik** pada key `stock:tier:{tier_id}` untuk menolak 95% request yang datang setelah stok habis dalam hitungan sub-milidetik sebelum menyentuh database.
> 2. **Source of truth di PostgreSQL** dengan **Atomic Conditional Update**: `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1 RETURNING available_stock`, di dalam satu transaksi ACID bersama `INSERT INTO reservations`. PostgreSQL otomatis mengambil *row-level exclusive lock* hanya selama beberapa ratus mikrodetik pada baris tier tersebut, mengevaluasi ulang syarat `available_stock >= $1` setelah lock didapat, dan hanya mengembalikan 1 baris ke pemenang yang sah. Jika `RowsAffected() == 0` atau `sql.ErrNoRows`, Go langsung mengembalikan `ErrOutOfStock`.
> 3. **Safety net skema database** berupa `CHECK (available_stock >= 0)` pada `ticket_tiers`, sehingga bug kode di masa depan tidak mungkin menurunkan stok menjadi negatif.
>
> Dengan kombinasi ini, Redis memberi kecepatan dan melindungi DB dari *thundering herd*, sementara PostgreSQL menjamin invariant nol overselling secara matematis."

#### Poin Teknis Kunci & Trade-offs
- **Atomic Conditional Update**: durasi *row lock* jauh lebih singkat dibanding `SELECT ... FOR UPDATE` untuk pengurangan counter tier tunggal (`ticket_tiers`).
- **Pemeriksaan `RowsAffected()` / `sql.ErrNoRows`**: kegagalan predikat `WHERE available_stock >= $1` bukan error SQL; aplikasi wajib mengecek hasil baris terdampak secara eksplisit.
- **Hot-row contention trade-off**: semua pembeli pada satu `ticket_tier` mengantre pada satu baris di PostgreSQL. Untuk tier super-panas (misal 5.000 tiket Festival), Admission Control (Waiting Room) membatasi *in-flight writes*, atau stok dapat di-shard menjadi beberapa *bucket* (`stock_buckets`) jika diperlukan.
- **Sinkronisasi Redis vs PostgreSQL**: jika transaksi DB gagal/rollback setelah decrement Redis, aplikasi melakukan kompensasi `INCRBY` di Redis (dan *reconciliation* berkala menyelaraskan counter Redis dari DB).

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Apakah menaikkan isolation level ke `SERIALIZABLE` saja sudah cukup untuk mencegah overselling?"**  
   *Jawaban singkat:* Secara teori `SERIALIZABLE` mencegah *write skew* dan *lost update*, tetapi pada flash sale dengan kontensi tinggi pada satu baris `ticket_tiers`, PostgreSQL akan melempar ribuan error `SQLSTATE 40001 (serialization_failure)` yang memaksa retry masif dan menurunkan throughput drastis. Atomic Conditional Update di `READ COMMITTED` jauh lebih deterministik dan minim retry.
2. **Probe: "Bagaimana jika satu user membeli 4 tiket sekaligus lalu stok sisa 3?"**  
   *Jawaban singkat:* Predikat `WHERE available_stock >= 4` pada Atomic Update (dan cek `tonumber(stock) < qty` di Lua script Redis) memastikan transaksi bersifat *all-or-nothing*; stok tidak berkurang sebagian dan user menerima error stok tidak mencukupi.

#### Red Flags yang Harus Dihindari
- Menjawab *"pakai `sync.Mutex` di Golang"* — langsung gugur karena mutex lokal hanya bekerja di dalam 1 pod/proses, tidak lintas pod di Kubernetes/cluster.
- Menjawab *"cukup `SELECT available_stock`, cek `if stock > 0`, lalu `UPDATE`"* tanpa lock/kondisi atomik — klasik *lost update*.
- Menjadikan Redis `DECR` sebagai satu-satunya penyimpan stok tanpa persistensi dan guard di PostgreSQL.

**Referensi Bab Handbook:** [03. Concurrency Control & Race Condition](../03-concurrency-control/README.md) · [04. Redis & Caching Strategy](../04-redis-and-caching/README.md)

---

### Q2. Bagaimana mencegah double booking pada kursi bernomor (misalnya kursi `A1`)?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Berbeda dengan tiket General Admission yang berupa counter agregat, kursi bernomor seperti `A1` adalah **aset unik bergranularitas per-baris** di tabel `seats`. Tantangan utamanya adalah dua hal: User A dan User B bisa mengklik kursi `A1` di milidetik yang sama, dan User A juga bisa memilih beberapa kursi sekaligus (`A1`, `A2`, `A3`) yang rawan deadlock jika dikunci dalam urutan berbeda.
>
> Di sistem kita, saya menggabungkan **Redis Temporary Seat Lock** di lapisan depan dengan **PostgreSQL Atomic Transition & Unique Constraints** sebagai penentu akhir:
> 1. Saat user memilih kursi `A1`, API mencoba mengambil short-lived lock di Redis: `SET lock:seat:{event_id}:A1 {user_token} NX PX 600000`. Hanya satu user yang berhasil mendapatkan `OK`; user kedua langsung mendapat HTTP `409 Conflict` dalam ~1 ms tanpa membebani PostgreSQL.
> 2. Lock Redis **bukan** bukti kepemilikan final karena Redis bisa failover atau lock bisa *expire* saat terjadi GC pause. Oleh karena itu, pembuatan reservasi resmi selalu dieksekusi dalam transaksi PostgreSQL pada tabel `seats` (yang punya `UNIQUE (event_id, seat_code)`):
>    `UPDATE seats SET status = 'RESERVED', reserved_by = $1, reservation_id = $2, reserved_until = NOW() + INTERVAL '10 minutes', version = version + 1 WHERE event_id = $3 AND seat_code = 'A1' AND status = 'AVAILABLE'`.
>    Jika 0 baris terupdate, transaksi di-rollback dan kita kembalikan `409 Seat Already Taken`.
> 3. Untuk pemesanan multi-kursi (misalnya User A memilih `A1, A2` sementara User B memilih `A2, A1`), kode Go **wajib mengurutkan daftar `seat_code` secara leksikografis/ascending** sebelum melakukan `SELECT ... FOR UPDATE` atau batch `UPDATE` agar tidak pernah terjadi *circular wait* (deadlock).
> 4. Saat melepas lock Redis (misalnya user membatalkan pilihan kursi), kita gunakan **Lua script Compare-and-Delete** yang memverifikasi `GET key == user_token` sebelum `DEL`, supaya User A yang lock-nya sudah expired tidak secara tidak sengaja menghapus lock milik User B."

#### Poin Teknis Kunci & Trade-offs
- **Schema Guard**: `UNIQUE (event_id, seat_code)` pada `seats` + *partial unique index* pada tabel relasi/reservasi kursi aktif (misal `WHERE status IN ('RESERVED', 'PAID')`) mencegah dua reservasi aktif menunjuk kursi yang sama.
- **Deterministic Lock Ordering**: mengurutkan `seat_code` (`A1` lalu `A2`) sebelum `SELECT ... FOR UPDATE` menghilangkan deadlock secara struktural.
- **`FOR UPDATE NOWAIT` vs `FOR UPDATE`**: untuk pemilihan kursi interaktif, `NOWAIT` lebih baik karena user kedua segera menerima *"Kursi sedang diproses orang lain"* alih-alih hang menunggu lock.
- **Fencing / Safe Unlock**: nilai lock Redis berisi UUID/owner token (`reservation_id` atau `user_id:nonce`) + Lua release script mencegah *accidental unlock*.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Bagaimana jika User A sudah klik kursi `A1`, lock Redis berhasil, tetapi sebelum masuk PostgreSQL pod Go-nya crash?"**  
   *Jawaban singkat:* Jika lock awal diberi TTL singkat saat *seat-hold* (atau langsung menulis status `RESERVED` ke DB dalam satu langkah klik *Lock & Checkout*), crash di tengah hanya membuat lock Redis kadaluarsa sesuai PX TTL (misalnya 30 detik untuk pre-lock atau 10 menit jika sudah jadi reservasi DB), dan sweeper/DLX akan membebaskannya otomatis.
2. **Probe: "Kenapa seat map di UI kadang menampilkan kursi hijau, tapi saat diklik ternyata `409 Conflict`?"**  
   *Jawaban singkat:* Itu trade-off yang disengaja (*eventual consistency* pada read cache seat map agar 100.000 viewer tidak memukul DB, dipadukan *strong consistency* pada saat write/lock). UI cukup menyegarkan status kursi yang ditolak tersebut secara lokal dan meminta user memilih kursi lain.

#### Red Flags yang Harus Dihindari
- Hanya mengandalkan Redis `SETNX` tanpa validasi transisi status (`AND status = 'AVAILABLE'`) di PostgreSQL.
- Menggunakan `DEL lock:seat:...:A1` polos tanpa verifikasi pemilik token di Lua script.
- Mengunci multi-kursi dalam urutan input user tanpa sorting — langsung membuka celah deadlock di produksi.

**Referensi Bab Handbook:** [09. Seat Selection & Seat Locking](../09-seat-selection-and-locking/README.md) · [03. Concurrency Control & Race Condition](../03-concurrency-control/README.md)

---

### Q3. Apa perbedaan optimistic locking dan pessimistic locking (`SELECT ... FOR UPDATE`), dan kapan pakai masing-masing (serta atomic conditional update)?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Inti perbedaannya ada pada **asumsi terhadap frekuensi konflik** dan **kapan biaya koordinasi dibayar**.
>
> - **Pessimistic Locking (`SELECT ... FOR UPDATE`)** berasumsi konflik *sering terjadi*. Kita langsung mengunci baris di PostgreSQL sejak awal transaksi sehingga transaksi lain harus menunggu (*blocked*) sampai kita `COMMIT` atau `ROLLBACK`. Biaya utamanya adalah antrean koneksi di pool dan risiko *deadlock* jika kita mengunci lebih dari satu baris.
> - **Optimistic Locking (CAS dengan kolom `version`)** berasumsi konflik *jarang terjadi*. Kita membaca baris beserta `version = 5` tanpa mengunci, lalu saat menulis kita menyertakan `WHERE id = $1 AND version = 5` sambil menaikkan `version = version + 1`. Jika `RowsAffected() == 0`, artinya orang lain sudah mengubah baris itu duluan, sehingga aplikasi harus menolak atau melakukan retry.
> - **Atomic Conditional Update** adalah *sweet spot* ketiga yang sering terlewat di interview: kita tidak perlu `SELECT` dulu di awal transaksi, langsung `UPDATE ticket_tiers SET available_stock = available_stock - $1 WHERE id = $2 AND available_stock >= $1`. PostgreSQL hanya mengunci baris tersebut tepat saat eksekusi `UPDATE` hingga `COMMIT`.
>
> Dalam sistem ticketing kita, saya tidak memaksakan satu pola untuk semuanya, melainkan memilih sesuai pola kontensinya:
> 1. **Pengurangan stok tier tunggal (`ticket_tiers`)** → **Atomic Conditional Update**, karena durasi *row lock* minimal dan throughput tertinggi saat flash sale.
> 2. **Transisi multi-tabel/multi-baris berkontensi tinggi** (misalnya checkout multi-kursi + update reservasi + verifikasi kuota user) → **Pessimistic Locking (`SELECT ... FOR UPDATE`)** dengan urutan ID yang disortir dan `SET LOCAL lock_timeout = '2s'`, agar tidak terjadi *retry storm* seperti pada optimistic locking.
> 3. **Update profil event, admin edit harga/kuota, atau kursi berkontensi rendah di luar flash sale** → **Optimistic Locking (`version`)**, karena transaksi bisa berjalan paralel tanpa menahan lock DB."

#### Poin Teknis Kunci & Trade-offs
- **Mengapa Optimistic Locking buruk saat flash sale ekstrem**: jika 500 request membaca `version = 10` bersamaan, 1 menang (`version -> 11`) dan **499 gagal** lalu melakukan retry—menciptakan *livelock* / *retry storm* yang membuang CPU dan I/O PostgreSQL.
- **Aturan Wajib Pessimistic Locking**:
  - Jangan pernah melakukan network I/O (call Payment Gateway, HTTP, atau publish RabbitMQ) di dalam transaksi yang memegang `FOR UPDATE`.
  - Selalu pasang `SET LOCAL lock_timeout = '2s'` dan `context.WithTimeout` di Go agar satu transaksi macet tidak menguras seluruh connection pool.
  - Gunakan `FOR UPDATE SKIP LOCKED` khusus untuk pola antrean/worker (seperti `outbox_events` atau sweeper batch) agar banyak worker tidak saling menunggu baris yang sama.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Kapan Anda memilih `FOR UPDATE NOWAIT` dibanding `FOR UPDATE SKIP LOCKED`?"**  
   *Jawaban singkat:* `NOWAIT` dipakai untuk request interaktif user pada resource spesifik (seperti kursi `A1`) agar segera fail-fast daripada membuat user menunggu. `SKIP LOCKED` dipakai oleh background worker (seperti Outbox Relay atau Reservation Expiration Sweeper) yang hanya butuh mengambil *baris mana saja yang siap diproses* secara paralel tanpa saling blokir.
2. **Probe: "Apakah Atomic Conditional Update juga mengambil lock di PostgreSQL?"**  
   *Jawaban singkat:* Ya. Setiap statement `UPDATE` di PostgreSQL tetap mengambil *row-level exclusive lock* hingga akhir transaksi, tetapi jauh lebih efisien daripada `SELECT ... FOR UPDATE` + round-trip ke Go + `UPDATE`, karena tidak ada jeda network round-trip selama lock dipegang.

#### Red Flags yang Harus Dihindari
- Mengklaim *"Optimistic Locking selalu lebih cepat untuk semua kasus high-throughput"* — salah besar pada *hot-row contention* seperti flash sale.
- Menggunakan `SELECT ... FOR UPDATE` lalu memanggil API Midtrans/Stripe di dalam transaksi DB yang sama.
- Lupa menyebut pentingnya `lock_timeout` dan *consistent lock ordering*.

**Referensi Bab Handbook:** [03. Concurrency Control & Race Condition](../03-concurrency-control/README.md) · [09. Seat Selection & Seat Locking](../09-seat-selection-and-locking/README.md)

---

### Q4. Bagaimana menjamin konsistensi data antara reservation (TTL 10 menit) dan payment saat keduanya balapan di detik terakhir?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Ini salah satu *edge case* paling berbahaya di sistem ticketing: reservasi ber-TTL 10 menit sedang diekspirasi oleh worker tepat pada detik ke-600, sementara di milidetik yang sama webhook `PAID` dari Payment Gateway datang untuk reservasi tersebut. Jika tidak ada sinkronisasi yang ketat, stok bisa dikembalikan ke pool (`available_stock + 1` atau kursi `A1` kembali `AVAILABLE`) padahal uang user sudah terpotong—berujung pada tiket hantu atau dua orang memiliki kursi yang sama.
>
> Kuncinya adalah **membuat transisi status reservasi bersifat mutually exclusive di satu titik otoritatif—baris `reservations` di PostgreSQL—dengan state machine yang ketat**:
> 1. Kedua jalur (Expiration Worker dan Payment Webhook Worker) wajib mengunci baris `reservations` yang sama menggunakan `SELECT status, expires_at FROM reservations WHERE id = $1 FOR UPDATE` (atau `UPDATE ... WHERE id = $1 AND status = 'ACTIVE' RETURNING ...`). Karena keduanya memperebutkan *row lock* yang sama di PostgreSQL, **secara matematis hanya satu yang bisa menang**.
> 2. **Kasus A — Payment menang lebih dulu**: Payment mengubah `reservations.status` dari `ACTIVE` ke `COMPLETED` (dan kursi ke `PAID`), lalu commit. Saat Expiration Worker mendapat giliran lock sedetik kemudian, ia melihat status sudah `COMPLETED`, sehingga ia langsung melakukan *no-op* dan meng-`Ack` pesan kedaluwarsanya tanpa menyentuh stok.
> 3. **Kasus B — Expiration menang lebih dulu (Late Payment)**: Expiration Worker memverifikasi `status = 'ACTIVE' AND expires_at <= NOW()`, mengubah status ke `EXPIRED`, lalu mengembalikan stok/kursi dalam transaksi yang sama. Ketika Payment Webhook tiba beberapa milidetik kemudian, ia mendapati reservasi sudah `EXPIRED`.
>    - Di titik ini, kita **tidak boleh diam-diam gagal** atau memaksa mengklaim kursi yang mungkin sudah dibeli orang lain.
>    - Kita tetap mencatat transaksi di tabel `payments` dengan status `PAID` (atau menandai *late payment conflict*), lalu memicu **kompensasi otomatis (auto-refund)** via Payment Gateway atau—jika kebijakan bisnis mengizinkan dan stok/kursi ternyata masih `AVAILABLE` dalam *grace period* 30–60 detik—mencoba re-acquire secara atomik sebelum jatuh ke auto-refund.
> 4. Terakhir, di sisi UX/checkout, saya selalu memberi **buffer 30–60 detik** (*grace period* di sisi expiration worker dibanding countdown UI), sehingga user yang menekan bayar di detik 09:58 tidak langsung bertabrakan dengan sweeper tepat di 10:00."

#### Poin Teknis Kunci & Trade-offs
- **Single Arbitration Row**: baris `reservations` di PostgreSQL menjadi satu-satunya penentu apakah reservasi berakhir `COMPLETED` atau `EXPIRED`.
- **Dual Expiration Mechanism**:
  - *Primary*: RabbitMQ Delayed Message (TTL 10m + DLX ke `reservation.expired`) untuk ekspirasi tepat waktu.
  - *Safety Net*: Cron/Sweeper DB (`WHERE status = 'ACTIVE' AND expires_at <= NOW() FOR UPDATE SKIP LOCKED LIMIT 500`) untuk menjamin tidak ada reservasi nyangkut jika pesan RabbitMQ hilang/terlambat.
- **State Machine Guard**: `ACTIVE -> COMPLETED` dan `ACTIVE -> EXPIRED` bersifat terminal dan saling meniadakan; `EXPIRED` tidak pernah diam-diam menjadi `COMPLETED` tanpa re-acquisition stok atau refund.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Kenapa tidak pakai Redis Keyspace Notification (`__keyevent@0__:expired`) saja untuk mengekspirasi reservasi?"**  
   *Jawaban singkat:* Redis keyspace notifications bersifat *fire-and-forget* (tidak durable, tidak ada retry/ack jika subscriber mati saat key expire) dan waktu ekspirasi Redis bisa tertunda (lazy/probabilistic expiration). Oleh sebab itu, Redis TTL hanya cocok untuk UI/cache, sedangkan ekspirasi bisnis wajib menggunakan RabbitMQ Delayed Queue + DB Sweeper fallback.
2. **Probe: "Bagaimana jika Payment Gateway punya batas waktu pembayaran sendiri (misal VA/QRIS 15 menit) sedangkan reservasi kita 10 menit?"**  
   *Jawaban singkat:* Kita harus menyelaraskan `expiry_time` pada API pembuatan transaksi Payment Gateway agar **lebih pendek atau sama dengan** TTL reservasi (misalnya VA expired di menit ke-9, sedangkan reservasi baru disapu di menit ke-10:30). Itu memangkas mayoritas kasus *late payment* sejak dari sumbernya.

#### Red Flags yang Harus Dihindari
- Membiarkan Expiration Worker dan Payment Handler melakukan `UPDATE` pada tabel `ticket_tiers` atau `seats` tanpa terlebih dulu mengunci & memvalidasi transisi baris `reservations`.
- Hanya merespons HTTP `400`/`500` ke webhook Payment Gateway ketika reservasi sudah `EXPIRED` tanpa alur refund/reconciliation (uang customer hilang tanpa tiket!).
- Mengandalkan `time.AfterFunc` di memori pod Go untuk timer 10 menit (hilang total saat pod restart/rolling deploy).

**Referensi Bab Handbook:** [07. Ticket Reservation & Expiration](../07-ticket-reservation-and-expiration/README.md) · [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.md)

---

## Bagian B — High-Traffic & Flash-Sale Scaling

### Q5. Bagaimana menangani 100.000 concurrent users yang berebut 5.000 tiket bersamaan?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Kesalahan terbesar saat mendesain flash sale adalah mencoba menskalakan PostgreSQL agar kuat menerima 100.000 write sekaligus. Secara ekonomi dan teknis itu tidak masuk akal: stok kita hanya 5.000 tiket, artinya **95% request secara matematis pasti gagal**. Tugas utama arsitektur adalah **menyerap dan menyaring beban di lapisan paling luar dan termurah**, sehingga PostgreSQL hanya menangani aliran write yang terkendali.
>
> Saya memecah arsitektur penanganannya menjadi 5 lapisan bertahap (*Traffic Funneling*):
> 1. **Edge & Static Offloading (CDN + Nginx)**: halaman detail konser, aset frontend, dan jadwal diletakkan di CDN. Nginx melakukan terminasi TLS, *connection limits*, dan *IP/bot rate limiting* agar traffic scraper tidak menyentuh backend.
> 2. **Admission Control (Virtual Waiting Room)**: saat gate dibuka pukul 10:00, 100.000 user masuk ke antrean ringan berbasis Redis (`queue:waiting:{event_id}`). Hanya batch terkendali—misalnya 2.000–3.000 user per gelombang—yang diberi *admission token* bertanda tangan (JWT/HMAC ber-TTL pendek) untuk masuk ke halaman pemilihan tiket dan checkout.
> 3. **Rate Limiting & Fast-Path Stock Check (Redis)**: di belakang Nginx, API Go menjalankan *Token Bucket rate limiter* per-user di Redis (`ratelimit:user:{user_id}`) dan mengecek ketersediaan stok via Lua script atomik (`stock:tier:{tier_id}`). Begitu 5.000 tiket habis dialokasikan, seluruh request berikutnya langsung mendapat respons `410 Sold Out` dari Redis tanpa pernah menyentuh DB.
> 4. **Controlled Database Writes (Go API + PgBouncer + PostgreSQL)**: hanya kandidat pemenang (maksimal ribuan request terfilter) yang masuk ke PgBouncer (*transaction pooling*) untuk eksekusi Atomic Conditional Update + pembuatan `reservations` ber-TTL 10 menit.
> 5. **Asynchronous Post-Reservation Pipeline (RabbitMQ + Go Workers)**: semua pekerjaan non-instan—pembuatan invoice/link Payment Gateway, pengiriman e-ticket PDF, email/notifikasi, dan penjadwalan timer ekspirasi 10 menit—didorong ke RabbitMQ agar API tetap responsif dengan P99 rendah dan menerapkan *backpressure* ketika downstream melambat."

#### Poin Teknis Kunci & Trade-offs
- **Prinsip Traffic Funnel**:
  ```text
  100,000 Users -> CDN/Nginx -> Waiting Room (Redis ZSET) -> ~2k-5k Admitted -> Redis Lua Pre-filter -> PgBouncer -> PostgreSQL (~5k Winning Writes)
  ```
- **Read/Write Separation**: endpoint baca (*event catalog*, *tier availability* yang sedikit stale 1–2 detik) dilayani dari Redis cache/Read Replica, sehingga Primary PostgreSQL 100% fokus pada transaksi write kritis.
- **Pre-scaling Sebelum T-0**: jangan mengandalkan Kubernetes HPA (*reactive autoscaling*) saat T-0 karena pod baru butuh 30–90 detik untuk ready sementara 5.000 tiket habis dalam 15 detik. Lakukan *scheduled pre-warming* pod Go, koneksi PgBouncer, dan cache Redis sebelum jam buka penjualan.
- **Graceful Degradation**: saat beban puncak, matikan fitur non-esensial (rekomendasi event, riwayat order lama, analitik real-time) melalui *feature flag* agar seluruh kapasitas CPU & DB didedikasikan ke alur reservasi & pembayaran.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Bagaimana jika seluruh 5.000 tiket habis dalam 10 detik, tapi 1.500 orang batal bayar setelah 10 menit?"**  
   *Jawaban singkat:* Waiting Room tetap menahan user berikutnya dalam status *"All tickets currently held — standby for released seats"*. Begitu Expiration Worker mengembalikan stok ke DB dan me-reconcile `stock:tier:{tier_id}` di Redis, batch berikutnya dari Waiting Room otomatis diizinkan masuk untuk merebut tiket yang kembali tersedia.
2. **Probe: "Bagaimana mencegah 1 user atau bot memakai 1.000 akun untuk memborong tiket?"**  
   *Jawaban singkat:* Terapkan kombinasi batas kuota per-akun/NIK di DB (`MAX 4 tickets per user per event`), *device fingerprinting* / WAF challenge sebelum masuk Waiting Room, dan *rate limit* per-user + per-IP subnet di Edge & Redis.

#### Red Flags yang Harus Dihindari
- Mengandalkan autoscaling reaktif (HPA CPU 70%) untuk menangani lonjakan instan di detik pertama flash sale.
- Membiarkan 100.000 request langsung menembak PostgreSQL lalu berharap *"scale up RDS ke instance terbesar"* akan cukup.
- Mencampur proses generate PDF e-ticket dan SMTP email di dalam HTTP request sinkron saat checkout.

**Referensi Bab Handbook:** [01. High-Throughput Fundamentals](../01-high-throughput-fundamentals/README.md) · [02. Ticketing System Architecture](../02-ticketing-architecture/README.md) · [05. Flash Sale & Traffic Spike Handling](../05-flash-sale-and-traffic-spike/README.md)

---

### Q6. Bagaimana mendesain Virtual Waiting Room / Queue Gate yang adil dan anti-bypass?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Virtual Waiting Room bukan sekadar halaman loading di frontend—kalau hanya dicek di browser, bot bisa langsung menembak `POST /api/v1/reservations` dengan `curl` dan memotong antrean. Jadi Waiting Room harus bekerja di **sisi server dan edge**, punya **urutan yang adil**, dan **tidak bisa di-bypass**.
>
> Desain yang saya pakai berbasis Redis dan *signed admission token*:
> 1. **Pre-Queue Randomization (Anti-Clock-Advantage)**: 15–30 menit sebelum penjualan dibuka pukul 10:00, semua user yang masuk ruang tunggu menerima `queue_id`. Tepat pukul 10:00, semua peserta pre-queue diacak secara adil (*fair lottery shuffle*) untuk mendapatkan posisi awal di Redis Sorted Set `queue:waiting:{event_id}` dengan score urutan antrean, sementara user yang datang setelah 10:00 masuk secara FIFO di belakang mereka. Ini mencegah bot dengan koneksi latensi 2 ms selalu menang di detik 09:59:59.999.
> 2. **Admission Controller (Background Pacer)**: sebuah service ringan memantau kapasitas aktif di dalam area checkout (misal target maksimal 2.500 *active shoppers* berdasarkan metrik DB/API). Secara periodik (setiap 1 detik), ia melakukan `ZPOPMIN` sejumlah slot kosong dari `queue:waiting:{event_id}`, memindahkan user ke `queue:admitted:{event_id}` dengan TTL (misal 10 menit), dan menerbitkan **Admission Token (JWT bertanda tangan HMAC-SHA256 / Ed25519)** yang mengikat `user_id`, `event_id`, `jti`, dan `exp`.
> 3. **Anti-Bypass Enforcement di Edge/API Middleware**: setiap endpoint booking (`POST /reservations`, `POST /seats/lock`) wajib memvalidasi Admission Token di Nginx/Gin middleware:
>    - Verifikasi signature kriptografis dan `exp`.
>    - Verifikasi `token.user_id == authenticated_session.user_id` (token tidak bisa dicuri/dipakai akun lain).
>    - Cek *one-time / active admission state* di Redis (`GET admitted:{event_id}:{user_id}`) sehingga token tidak bisa di-replay berkali-kali setelah checkout selesai atau dicabut.
> 4. **Polling yang Hemat Resource**: frontend di ruang tunggu tidak melakukan polling tiap 500 ms ke API utama; ia memakai *adaptive polling* (misal tiap 5–10 detik dengan *jitter*) atau SSE/WebSocket di cluster terpisah yang hanya membaca posisi dari Redis (`ZRANK`) dan *current serving pointer*."

#### Poin Teknis Kunci & Trade-offs
- **Struktur Data Redis**:
  - `queue:waiting:{event_id}` (`ZSET`): `member = user_id`, `score = sequence_timestamp_or_lottery_rank`. `ZRANK` memberi posisi estimasi dalam `O(log N)`.
  - `admitted:{event_id}:{user_id}` (`STRING` + TTL): menandakan user sedang memegang slot aktif di area checkout.
- **Anti-Refresh Abuse**: jika user merefresh browser, sistem mengembalikan `queue_id` yang sama yang terikat ke `user_id` (via `ZADD ... NX`), sehingga refresh tidak mempercepat antrean maupun menghilangkan posisi user.
- **Isolasi Infrastruktur**: layanan Waiting Room (termasuk Redis cluster-nya) idealnya terpisah dari Redis/DB transaksi checkout agar lonjakan 100.000 pembaca status antrean tidak memengaruhi latensi transaksi pembayaran.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Bagaimana jika user sudah dipanggil masuk (admitted), tapi browser-nya sudah ditutup sehingga slot tidak terpakai?"**  
   *Jawaban singkat:* Token admission memiliki **claim window singkat** (misalnya 2 menit untuk masuk ke halaman pemilihan tiket) dan TTL total terbatas. Jika user tidak aktif dalam jendela tersebut, slotnya expired otomatis dan Admission Controller langsung memanggil user berikutnya dari antrean.
2. **Probe: "Mengapa tidak pakai WebSocket untuk semua 100.000 user sekaligus?"**  
   *Jawaban singkat:* 100.000 koneksi WebSocket stateful membutuhkan tuning file descriptor, memory, dan load balancer khusus, padahal data yang dibutuhkan di ruang tunggu hanyalah angka posisi antrean yang bisa di-cache/poll tiap 5–10 detik via HTTP ringan atau CDN edge worker. Short-polling dengan jitter jauh lebih simpel secara operasional dan mudah di-scale secara stateless.

#### Red Flags yang Harus Dihindari
- Memvalidasi antrean hanya di JavaScript frontend tanpa pengecekan token di backend middleware.
- Mengeluarkan Admission Token yang tidak terikat ke `user_id` (sehingga scalper bisa menjual atau membagikan URL/token antrean).
- Mengarahkan polling 100.000 user setiap 1 detik langsung ke PostgreSQL untuk menghitung posisi antrean (`COUNT(*)`).

**Referensi Bab Handbook:** [05. Flash Sale & Traffic Spike Handling](../05-flash-sale-and-traffic-spike/README.md) · [04. Redis & Caching Strategy](../04-redis-and-caching/README.md)

---

### Q7. Kapan menggunakan Redis (dan mengapa Redis tidak boleh menjadi satu-satunya source of truth stok)?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Saya menggunakan Redis pada skenario yang membutuhkan **latensi sub-milidetik, operasi atomik in-memory, dan data yang sifatnya berumur pendek (*ephemeral*) atau bisa direkonstruksi ulang**. Di sistem ticketing kita, ada lima peran konkret di mana Redis sangat unggul:
> 1. **Read Caching** metadata event & snapshot seat map (Cache-Aside + short TTL + singleflight/jitter) untuk menahan 100.000 pembaca.
> 2. **Fast-Path Stock Pre-Filtering** (`stock:tier:{tier_id}` via Lua script atomik) agar request setelah stok habis langsung ditolak sebelum menyentuh PostgreSQL.
> 3. **Rate Limiting & Virtual Waiting Room** (`ratelimit:user:{user_id}` Token Bucket Lua, `queue:waiting:{event_id}` Sorted Set).
> 4. **Short-Lived Distributed Seat Lock** (`lock:seat:{event_id}:{seat_code}` dengan `SET NX PX` + owner token) sebagai lapisan cepat sebelum transaksi DB.
> 5. **Fast-Path Idempotency Cache** (`idemp:{user_id}:{idempotency_key}`) untuk merespons klik ganda seketika.
>
> Namun, **Redis tidak boleh pernah menjadi satu-satunya source of truth untuk stok atau status pembayaran**, karena tiga alasan fundamental:
> 1. **Durability & Failover Window**: Redis menyimpan data di RAM. Bahkan dengan AOF `everysec` dan Redis Sentinel/Cluster, replikasi ke replica bersifat **asinkron**. Jika primary crash tepat 200 ms setelah `DECR` berhasil dan sebelum replikasi terkirim, replica yang dipromosikan tidak tahu decrement tersebut pernah terjadi—stok kembali naik dan terjadilah overselling.
> 2. **Tidak Ada ACID Multi-Entitas & Relational Constraints**: pembelian tiket tidak hanya mengurangi angka stok; ia harus secara atomik membuat baris `reservations`, mengaitkan `seats`, mencatat `orders`, dan menulis `outbox_events`. Redis tidak menyediakan transaksi ACID lintas tabel relasional dengan `FOREIGN KEY` dan `CHECK` constraint seperti PostgreSQL.
> 3. **Memory Eviction & Drift**: jika memori Redis penuh dan kebijakan eviction keliru, atau terjadi partial failure antara Redis dan DB, state di Redis bisa hilang atau menyimpang (*drift*).
>
> Jadi arsitektur yang benar adalah: **Redis sebagai pelindung performa (guard/cache/accelerator), PostgreSQL sebagai satu-satunya source of truth yang durable**, dilengkapi mekanisme kompensasi saat DB gagal dan job rekonsiliasi berkala dari DB ke Redis."

#### Poin Teknis Kunci & Trade-offs
- **Atomicity di Redis**: gunakan **Lua Script** (bukan `GET` lalu `DECR` terpisah dari Go) karena Redis mengeksekusi Lua secara single-threaded atomik tanpa interupsi perintah klien lain.
- **Cache Stampede Mitigation**: kombinasikan *TTL jitter* (`baseTTL + rand(0..30s)`) dan Go `singleflight.Group` agar saat cache event expired, hanya 1 goroutine per pod yang query ke PostgreSQL.
- **Kebijakan Eviction**: pisahkan instance/logical role Redis untuk **cache murni** (`allkeys-lru`) vs **coordination state** seperti rate-limit/lock/stock counter (`noeviction` dengan monitoring memori ketat) agar key lock/stok tidak pernah tergusur diam-diam oleh cache catalog.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Bagaimana jika Redis mati total tepat di tengah flash sale? Apakah sistem ticketing langsung down?"**  
   *Jawaban singkat:* Kita merancang **circuit breaker & degraded fallback**. Jika Redis tidak dapat dijangkau: read cache jatuh ke Read Replica (dengan rate limit ketat di Nginx), sementara write path tetap aman karena PostgreSQL adalah source of truth—kita cukup memperketat admission/rate limit di Nginx agar trafik yang tembus ke PostgreSQL masih dalam kapasitas PgBouncer. Sistem memang jadi lebih lambat, tetapi **tidak korup dan tidak oversell**.
2. **Probe: "Bagaimana menangani drift antara `stock:tier:{tier_id}` di Redis dan `available_stock` di PostgreSQL?"**  
   *Jawaban singkat:* Lebih aman jika counter Redis sedikit *under-report* sementara daripada *over-report* permanen; namun jika terjadi rollback DB setelah Redis decrement, kita langsung jalankan `INCRBY`. Selain itu, sebuah *periodic reconciliation worker* (misal tiap 10–30 detik atau saat stok mendekati 0) menyinkronkan ulang counter Redis dari query agregat PostgreSQL (memperhitungkan in-flight reservations).

#### Red Flags yang Harus Dihindari
- Menjawab *"aktifkan AOF `appendfsync always` di Redis maka Redis sudah sama dengan PostgreSQL"* — melumpuhkan performa Redis dan tetap tidak memberi relasi/ACID lintas entitas order-payment-seat.
- Melakukan `GET stock` lalu `DECR stock` dalam dua round-trip terpisah di Go tanpa Lua script.
- Menaruh key cache catalog dan key distributed lock di instance Redis yang sama dengan kebijakan `allkeys-lru` tanpa isolasi.

**Referensi Bab Handbook:** [04. Redis & Caching Strategy](../04-redis-and-caching/README.md) · [03. Concurrency Control & Race Condition](../03-concurrency-control/README.md)

---

### Q8. Bagaimana mengatasi database bottleneck di PostgreSQL saat flash sale?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Saat flash sale, PostgreSQL biasanya tumbang bukan karena disk penuh, melainkan karena empat penyebab utama: **connection exhaustion**, **lock contention pada hot rows**, **query lambat / sequential scan**, dan **bloat/I/O spike akibat update masif**. Jadi saya mengatasinya secara sistematis dari lapisan koneksi hingga desain query dan topologi:
> 1. **Connection Pooling dengan PgBouncer (Transaction Mode)**: setiap koneksi native PostgreSQL memakan ~5–10 MB RAM dan biaya context-switch proses OS. Jika 30 pod Go masing-masing membuka 50 koneksi, 1.500 koneksi akan melumpuhkan PostgreSQL. Dengan **PgBouncer mode `transaction`**, 30 pod Go bisa berbagi ribuan koneksi klien yang dimultiplex ke hanya ~50–100 koneksi backend aktif ke PostgreSQL (sesuai jumlah vCPU).
> 2. **Menjaga Transaksi Ultra-Singkat & Bebas I/O Eksternal**: semua transaksi reservasi hanya berisi 2–3 statement SQL terindeks (< 5 ms), dengan `SET LOCAL lock_timeout = '2s'` dan `statement_timeout`. Tidak pernah ada HTTP call ke Payment Gateway di dalam `BEGIN ... COMMIT`.
> 3. **Indexing yang Tepat (Composite & Partial Index)**: berdasarkan `EXPLAIN (ANALYZE, BUFFERS)`, saya memastikan tidak ada `Seq Scan` di jalur panas—misalnya `UNIQUE (event_id, seat_code)` pada `seats`, composite index `(event_id, status, seat_code)` untuk seat map, serta **Partial Index** `CREATE INDEX idx_reservations_active_exp ON reservations (expires_at) WHERE status = 'ACTIVE'` agar sweeper hanya memindai baris aktif yang jumlahnya kecil, bukan jutaan baris historis `COMPLETED`/`EXPIRED`.
> 4. **Read/Write Splitting & Cache Offloading**: seluruh query baca event, catalog, dan riwayat order diarahkan ke Redis atau **PostgreSQL Read Replicas**, sehingga Primary 100% didedikasikan untuk transaksi write.
> 5. **Partitioning & HOT Update Hygiene**: tabel bervolume tinggi seperti `reservations`, `orders`, dan `outbox_events` dipartisi berdasarkan `created_at` (bulanan/mingguan) atau `event_id` agar index tetap muat di RAM (*shared_buffers*) dan `VACUUM` berjalan cepat. Di level tabel panas seperti `ticket_tiers`, saya hindari menambah index pada kolom `available_stock` yang terus berubah agar PostgreSQL dapat memanfaatkan **HOT (Heap-Only Tuple) updates** dan menekan *index write amplification*."

#### Poin Teknis Kunci & Trade-offs
- **PgBouncer Transaction Pooling Gotcha**: jangan gunakan *session-level prepared statements* (nonaktifkan atau gunakan `PreferSimpleProtocol` / dukungan protocol-level PgBouncer >= 1.21) dan gunakan `SET LOCAL` (bukan `SET`) untuk `lock_timeout` agar state tidak bocor ke transaksi klien lain.
- **Read Replica Lag Trade-off**: Read Replica memiliki replication lag beberapa milidetik hingga detik. Oleh karena itu, **cek stok sebelum booking dan verifikasi status pembayaran tidak boleh membaca dari Read Replica**—harus ke Primary.
- **Hot-Row Sharding (Opsi Skala Ekstrem)**: jika satu baris `ticket_tiers` masih menjadi bottleneck lock pada >5.000 RPS write ke satu tier tunggal, pecah stok 5.000 tiket menjadi 10–20 *bucket rows* (`tier_stock_buckets`), lalu hash/acak pemilihan bucket per request sehingga kontensi lock turun 10–20x.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Bagaimana cara Anda mendiagnosis apakah bottleneck PostgreSQL berasal dari CPU, disk I/O, atau lock contention?"**  
   *Jawaban singkat:* Lihat `pg_stat_activity` (`wait_event_type` dan `wait_event`): dominasi `Lock` (`tuple`/`transactionid`) menandakan hot-row contention; dominasi `IO` (`DataFileRead`/`WALWrite`) menandakan cache miss atau bottleneck disk WAL; sedangkan CPU tinggi dengan `active` query tanpa wait event biasanya berasal dari missing index / `Seq Scan` yang bisa diverifikasi lewat `pg_stat_statements` dan `EXPLAIN (ANALYZE, BUFFERS)`.
2. **Probe: "Kenapa tidak langsung sharding PostgreSQL di hari pertama?"**  
   *Jawaban singkat:* Horizontal sharding database menambah kompleksitas besar (cross-shard join, distributed transaction, rebalancing). Dengan kombinasi Waiting Room + Redis pre-filter + PgBouncer + Partial Index + Read Replica, satu Primary PostgreSQL yang teroptimasi dengan mudah menangani puluhan ribu reservasi per menit untuk konser 5.000–50.000 tiket. Sharding baru masuk akal jika volume write lintas ratusan event serentak melampaui kapasitas vertikal Primary.

#### Red Flags yang Harus Dihindari
- Menambah index di setiap kolom tanpa analisis `EXPLAIN ANALYZE` (memperlambat `INSERT`/`UPDATE` secara drastis saat flash sale).
- Mengatur `max_connections = 5000` langsung di `postgresql.conf` alih-alih memasang PgBouncer.
- Membaca stok kritis atau melakukan validasi transaksi di Read Replica (rentan *stale read* dan overselling).

**Referensi Bab Handbook:** [11. Database Optimization](../11-database-optimization/README.md) · [12. Monitoring & Observability](../12-monitoring-and-observability/README.md)

---

## Bagian C — Asynchronous Workers, Payments, & Reliability

### Q9. Mengapa menggunakan message queue (RabbitMQ) daripada memproses semuanya secara sinkron?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Pada alur ticketing, ada pekerjaan yang **harus sinkron** karena user butuh kepastian seketika—yaitu memverifikasi stok/kursi dan membuat `reservations` di PostgreSQL. Namun di luar itu, banyak proses lanjutan yang lambat, rawan gagal, atau bergantung pada pihak ketiga: memanggil Payment Gateway, memproses webhook masuk, menghasilkan QR/e-ticket PDF, mengirim email/WhatsApp, dan menjadwalkan ekspirasi 10 menit.
>
> Jika semuanya dikerjakan secara sinkron di dalam satu HTTP handler Gin:
> 1. **Latency & Timeout Cascade**: jika API Payment Gateway atau layanan SMTP melambat 5 detik, ribuan goroutine dan koneksi HTTP di Nginx langsung tertahan dan timeout, memicu user menekan retry berkali-kali.
> 2. **Tight Coupling & Blast Radius**: gangguan pada layanan email/PDF akan ikut menjatuhkan endpoint checkout yang seharusnya tetap bisa menerima uang.
> 3. **Tidak Ada Load Leveling (Smoothing)**: lonjakan 10.000 event dalam 2 detik langsung menghantam downstream tanpa penyangga.
>
> Dengan memasukkan **RabbitMQ** di antara API/Outbox dan Go Worker Pool:
> - API hanya melakukan transaksi inti di DB + menulis event, lalu merespons cepat (`201 Created` / `202 Accepted`).
> - RabbitMQ bertindak sebagai **shock absorber** (*load leveling*): worker mengonsumsi pesan pada kecepatan stabil (via `PrefetchCount` / QoS) yang aman bagi PostgreSQL dan Payment Gateway.
> - Kita mendapat **resilience bawaan**: *manual ack*, *retry dengan exponential backoff* melalui retry queues, **Dead Letter Queue (DLQ)** untuk poison messages, serta **delayed TTL + DLX** untuk memicu `reservation.expired` tepat 10 menit kemudian."

#### Poin Teknis Kunci & Trade-offs
- **Kapan Sinkron vs Asinkron**:
  - *Sinkron*: `POST /reservations` (alokasi stok/kursi harus pasti sebelum user pindah ke halaman bayar).
  - *Asinkron*: `order.paid` -> generate e-ticket & kirim email, `payment.webhook.received` -> proses update pembayaran & state machine, `reservation.expired` -> rilis stok setelah 10 menit.
- **RabbitMQ vs Kafka (Alasan Pilihan di Handbook)**: RabbitMQ sangat cocok untuk *task queues*, routing fleksibel (topic/direct exchange), per-message `Ack`/`Nack`, serta pola `TTL + DLX` untuk delayed expiration dan retry queue tanpa perlu membangun consumer offset management yang kompleks. Kafka lebih unggul untuk *high-volume event streaming*, *log replay*, dan analitik real-time.
- **Trade-off Utama**: arsitektur asinkron memperkenalkan **eventual consistency** (user mungkin melihat status *"Sedang memproses pembayaran / menyiapkan e-ticket"* selama 1–2 detik) dan kompleksitas operasional tambahan (monitoring queue lag, DLQ replay, dan idempotent consumer).

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Bagaimana memastikan user tahu status order-nya jika pemrosesan berjalan asinkron?"**  
   *Jawaban singkat:* Endpoint checkout langsung mengembalikan `order_id` dengan status `PENDING_PAYMENT` atau `PROCESSING`. Frontend melakukan polling ringan ke `GET /api/v1/orders/{id}` (atau menerima push event via SSE/WebSocket) hingga status berubah menjadi `PAID` dan tautan e-ticket tersedia.
2. **Probe: "Bagaimana mencegah 1 worker lambat atau flood pesan memicu OOM pada consumer Go?"**  
   *Jawaban singkat:* Atur **RabbitMQ QoS (`channel.Qos(prefetchCount, 0, false)`)**, misalnya `prefetch = 20` per worker sesuai jumlah goroutine di worker pool, sehingga broker tidak pernah mendorong ribuan pesan sekaligus ke memori satu worker.

#### Red Flags yang Harus Dihindari
- Memasukkan seluruh proses termasuk pengecekan stok ke queue tanpa desain respons UX yang jelas, atau sebaliknya membuat semuanya sinkron.
- Menjawab *"pakai goroutine `go sendEmail()` di handler HTTP saja, tidak perlu RabbitMQ"* — begitu pod di-restart atau crash, semua task di memori hilang tanpa jejak dan tanpa retry.
- Tidak memahami konsekuensi *at-least-once delivery* (pesan bisa dikirim lebih dari sekali sehingga consumer wajib idempotent).

**Referensi Bab Handbook:** [06. Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.md) · [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.md)

---

### Q10. Apa yang terjadi jika worker mati (crash/OOM) di tengah pemrosesan order atau pembayaran?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Di sistem terdistribusi, kita harus berasumsi worker **pasti** bisa mati mendadak—entah karena OOM kill, node preempted, atau deploy restart—tepat setelah memproses sebagian pekerjaan namun sebelum selesai. Jika konfigurasinya salah (misalnya memakai `auto-ack`), pesan tersebut hilang permanen dan order user nyangkut selamanya.
>
> Untuk menjamin **zero message loss dan zero corrupt state**, saya menerapkan empat mekanisme yang saling mengunci:
> 1. **Manual Acknowledgement (`autoAck = false`) + Durable Queue & Persistent Message**: worker Go baru memanggil `msg.Ack(false)` **setelah** transaksi database berhasil `COMMIT`. Jika worker mati di tengah jalan sebelum `Ack`, koneksi TCP ke RabbitMQ terputus dan broker otomatis mengembalikan pesan (*requeue* / *redeliver*) ke worker lain yang masih hidup.
> 2. **Atomicity di Database**: seluruh perubahan state lokal (misal update `payments`, update `orders`, ubah `seats` ke `PAID`) dibungkus dalam satu transaksi PostgreSQL. Jika worker crash sebelum `COMMIT`, PostgreSQL otomatis melakukan `ROLLBACK`, sehingga tidak ada state setengah jadi.
> 3. **Idempotent Consumer (Kunci Utama saat Redelivery)**: ada satu skenario klasik—worker berhasil `COMMIT` ke PostgreSQL, lalu crash **1 milidetik sebelum** sempat mengirim `msg.Ack` ke RabbitMQ. RabbitMQ akan mengirim ulang pesan yang sama (`redelivered = true`) ke worker lain. Karena consumer kita bersifat **idempotent** (mengecek `event_id` di tabel `processed_events` atau `UNIQUE (provider_ref)` / guard transisi state `WHERE status = 'PENDING'`), worker kedua langsung mendeteksi bahwa pesan ini sudah diproses, melakukan *no-op*, dan mengirim `Ack`.
> 4. **Retry Limit + Dead Letter Queue (DLQ) + Graceful Shutdown**: jika worker crash berulang kali karena *poison message* (misal payload JSON korup yang memicu panic), header `x-death` / retry counter membatasi percobaan ulang (misal maksimal 5 kali dengan backoff) sebelum memindahkan pesan ke `*.dlq` dan menembak alert ke Grafana/PagerDuty agar tidak terjadi *infinite crash loop*. Selain itu, worker menangkap `SIGTERM` untuk menghentikan konsumsi pesan baru dan menyelesaikan pesan yang sedang diproses sebelum exit."

#### Poin Teknis Kunci & Trade-offs
- **At-Least-Once + Idempotency = Effectively-Once**: RabbitMQ tidak memberikan *exactly-once* lintas jaringan; kita mencapainya secara praktis lewat kombinasi `manual ack` + deduplikasi/state guard di PostgreSQL dalam transaksi yang sama.
- **Perbedaan Transient Error vs Permanent Error**:
  - *Transient* (DB timeout, 503 downstream): kirim ke retry queue dengan delay/exponential backoff.
  - *Permanent* (payload invalid, business invariant violated): langsung `Nack(requeue=false)` ke DLQ tanpa membuang retry.
- **Consumer Delivery Timeout**: RabbitMQ memiliki `consumer_timeout` (default 30 menit); pastikan `context.WithTimeout` pada handler worker jauh di bawah batas itu agar pesan macet tidak menyandera slot prefetch.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Bagaimana jika worker crash tepat setelah memanggil API eksternal (misal charge/create payment di Payment Gateway) tetapi sebelum menyimpan respons ke PostgreSQL?"**  
   *Jawaban singkat:* Kita selalu mengirim **`Idempotency-Key` deterministik** (misalnya berbasis `order_id` / `payment_attempt_id`) ke Payment Gateway. Saat pesan di-redeliver ke worker baru dan memanggil API Payment Gateway lagi dengan key yang sama, Payment Gateway mengembalikan transaksi yang sudah ada alih-alih membuat tagihan ganda. Selain itu, job rekonsiliasi periodik menyocokkan transaksi menggantung terhadap API status Payment Gateway.
2. **Probe: "Kenapa tidak langsung `msg.Nack(false, true)` (requeue langsung ke kepala antrean) saat terjadi error?"**  
   *Jawaban singkat:* Immediate requeue tanpa delay untuk error yang persisten menciptakan *hot tight loop*—pesan yang sama gagal ribuan kali per detik, menghabiskan CPU worker, dan membanjiri log. Selalu rutekan retry ke delay queue dengan backoff lalu ke DLQ setelah batas percobaan tercapai.

#### Red Flags yang Harus Dihindari
- Menggunakan `autoAck = true` pada consumer RabbitMQ.
- Memanggil `msg.Ack()` di awal handler sebelum pekerjaan selesai.
- Mengklaim *"RabbitMQ mendukung exactly-once delivery"* tanpa menjelaskan idempotency di sisi consumer.

**Referensi Bab Handbook:** [06. Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.md) · [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.md)

---

### Q11. Bagaimana menangani duplicate payment (termasuk skenario koneksi timeout lalu frontend retry)?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Skenario klasiknya sangat nyata di jaringan seluler: user menekan tombol **Bayar**, request masuk ke backend Go, backend berhasil membuat order dan memanggil Payment Gateway, tetapi sebelum respons HTTP kembali ke HP user, koneksi terputus (*client timeout*). Frontend—atau user yang panik—lalu mengirim request `POST /api/v1/orders` atau `POST /api/v1/payments` yang sama lagi. Tanpa proteksi idempotency, user bisa ter-charge dua kali.
>
> Cara saya menutup celah ini secara menyeluruh dari ujung ke ujung:
> 1. **Client-Generated `Idempotency-Key` Header**: frontend membangkitkan UUID v4 per upaya checkout (disimpan di state/storage lokal selama sesi bayar reservasi tersebut) dan mengirimkannya di header `Idempotency-Key` pada request awal maupun seluruh retry-nya.
> 2. **Atomic Lock & State Table (`idempotency_keys`) + Redis Fast-Path**:
>    - Saat request pertama tiba, kita menyisipkan record ke `idempotency_keys(key, user_id, request_hash, status='IN_PROGRESS', locked_until)` dengan `PRIMARY KEY (user_id, key)`.
>    - Jika request kedua datang **saat request pertama masih berjalan**, `INSERT ... ON CONFLICT DO NOTHING` mendeteksi status `IN_PROGRESS` dan langsung mengembalikan `409 Conflict` (dengan header `Retry-After`) alih-alih menjalankan eksekusi paralel kedua.
>    - Jika request kedua datang **setelah request pertama selesai (`COMPLETED`)**, backend membandingkan `request_hash` (untuk mencegah key dipakai ulang dengan payload berbeda → `422 Unprocessable Entity`), lalu mengembalikan persis `response_code` dan `response_body` yang tersimpan dari eksekusi pertama—termasuk payment URL/token yang sama!
> 3. **Domain-Level Unique Constraints di PostgreSQL**: sebagai lapisan pertahanan kedua jika frontend gagal mengirim key yang sama (misal user buka tab baru untuk reservasi yang sama), tabel `orders` memiliki **`UNIQUE (reservation_id)`** dan **`UNIQUE (user_id, idempotency_key)`**, sementara `payments` memiliki **`UNIQUE (provider_ref)`**. Jadi satu reservasi secara struktural tidak mungkin melahirkan dua order aktif.
> 4. **Forward Idempotency ke Payment Gateway + Reconciliation**: saat backend memanggil Payment Gateway, kita meneruskan `Idempotency-Key` yang diturunkan dari `order_id` agar retry di sisi server pun tidak membuat charge ganda. Untuk kasus ekstrem di mana dua charge tetap lolos di sisi bank/gateway, job **Payment Reconciliation** harian/per-jam mencocokkan settlement report gateway vs tabel `payments` dan memicu *auto-refund* / eskalasi finansial."

#### Poin Teknis Kunci & Trade-offs
- **Payload Hash Verification (`request_hash`)**: wajib menyimpan hash dari body request (misal SHA-256) pada `idempotency_keys` agar bug client yang memakai key lama untuk order berbeda langsung ditolak (`422`), bukan mengembalikan respons order lama secara keliru.
- **Penanganan `IN_PROGRESS` yang Macet**: kolom `locked_until` (lease timeout, misal 30–60 detik) memastikan jika pod pertama crash sebelum menulis `COMPLETED`/`FAILED`, retry setelah lease habis dapat mengambil alih atau melakukan *recovery check* ke status order/gateway.
- **Jangan Gunakan Redis Saja untuk Idempotency Pembayaran**: Redis (`idemp:{user_id}:{key}`) hanya dipakai sebagai fast-path cache; tabel PostgreSQL `idempotency_keys` + `UNIQUE (reservation_id)` tetap menjadi penentu durable agar eviction/failover Redis tidak pernah membuka celah double-charge.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Bagaimana jika request pertama gagal karena kartu kredit ditolak (`402 Payment Failed`)? Apakah `Idempotency-Key` yang sama boleh dipakai lagi saat user ganti kartu?"**  
   *Jawaban singkat:* Tidak. Ketika percobaan pertama mencapai kegagalan terminal (seperti saldo kurang/kartu ditolak), UI harus menghasilkan `Idempotency-Key` baru untuk percobaan pembayaran berikutnya (dengan kartu/metode baru), sementara key lama tetap mengembalikan hasil gagal percobaan pertama jika di-retry akibat network glitch.
2. **Probe: "Berapa lama record di `idempotency_keys` perlu disimpan?"**  
   *Jawaban singkat:* Minimal 24–72 jam (cukup jauh melewati jendela retry client dan reservasi 10 menit), lalu dibersihkan secara bertahap lewat partisi harian atau background cleanup job agar ukuran tabel tetap ramping.

#### Red Flags yang Harus Dihindari
- Menjawab *"cukup disable tombol Bayar di frontend setelah diklik"* — tidak melindungi dari network timeout retry, double-tab, atau API client non-browser.
- Menyimpan idempotency key hanya di Redis tanpa `UNIQUE` constraint di database (`orders.reservation_id`, `payments.provider_ref`).
- Tidak menangani kasus **concurrent duplicate request** (dua request identik tiba di milidetik yang sama sebelum yang pertama sempat selesai).

**Referensi Bab Handbook:** [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.md) · [07. Ticket Reservation & Expiration](../07-ticket-reservation-and-expiration/README.md)

---

### Q12. Bagaimana menangani payment webhook yang datang berulang kali atau tidak berurutan (out-of-order)?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Payment Gateway selalu menjamin pengiriman webhook dengan semantik **at-least-once** dan **tanpa jaminan urutan**. Artinya sangat normal kita menerima webhook `PAID` tiga kali (karena respons `200 OK` kita sempat lambat), atau menerima `PENDING` / `EXPIRED` datang *setelah* `PAID` sudah diproses karena keterlambatan jaringan atau retry antrean di sisi gateway.
>
> Penanganan webhook produksi yang aman berdiri di atas lima pilar:
> 1. **Verifikasi Autentisitas & Replay Protection di Edge/Ingress**: sebelum menyentuh logika bisnis, verifikasi **HMAC-SHA256 signature** dari raw body menggunakan `hmac.Equal` (*constant-time comparison*) untuk mencegah timing attack, serta cek timestamp webhook untuk menolak replay lama.
> 2. **Fast Ack + Async Ingestion**: handler HTTP Gin hanya memverifikasi signature, menyimpan payload mentah / event ke DB atau menerbitkannya ke exchange RabbitMQ `ticketing.webhooks` (`payment.webhook.received`), lalu langsung membalas `200 OK` dalam < 50 ms. Jika kita memproses semuanya secara sinkron dan butuh 6 detik, Payment Gateway akan menganggap timeout dan menembakkan retry badai.
> 3. **Deduplikasi Event (`provider_event_id`)**: worker webhook mencatat ID unik event dari gateway di tabel `webhook_events` (`UNIQUE (provider, provider_event_id)`). Jika webhook yang sama persis datang kedua kalinya, `INSERT ... ON CONFLICT DO NOTHING` langsung menghentikannya secara idempotent.
> 4. **Monotonic Payment State Machine (Anti Out-of-Order)**: di dalam transaksi PostgreSQL, kita mengunci baris `payments` (`SELECT ... FOR UPDATE`) dan hanya mengizinkan transisi state yang valid sesuai diagram:
>    `INITIATED -> PENDING -> PAID -> REFUNDED` (atau `PENDING -> FAILED`).
>    Jika status saat ini sudah `PAID` lalu datang webhook `PENDING` atau `FAILED` yang terlambat, state machine **menolak mundur** (*monotonic transition*), mencatat log audit, dan tetap meng-`Ack` pesan agar tidak terus di-retry.
> 5. **Polling Reconciliation sebagai Jaring Pengaman**: jika webhook hilang total akibat gangguan jaringan, *reconciliation worker* mem-poll API status Payment Gateway untuk seluruh pembayaran `PENDING` yang melewati batas waktu tertentu sehingga status tetap konsisten meski webhook tidak pernah tiba."

#### Poin Teknis Kunci & Trade-offs
- **Peta Transisi State Machine yang Aman**:
  ```text
  INITIATED --> PENDING --> PAID --> REFUNDED
                   |
                   +------> FAILED
  (Webhook PENDING/FAILED yang tiba saat state sudah PAID => IGNORE / NO-OP!)
  ```
- **Kapan Balas `200 OK` vs `5xx` ke Payment Gateway**:
  - Signature tidak valid → `401 Unauthorized` (jangan retry).
  - Duplicate / out-of-order yang sudah kadaluarsa secara state → `200 OK` (beritahu gateway untuk berhenti mengirim ulang).
  - Gagal menyimpan ke RabbitMQ/DB sementara → `503 Service Unavailable` agar gateway melakukan retry otomatis.
- **Jangan Percaya Nominal di Webhook Secara Buta**: selalu cocokkan `amount_cents` dan `currency` dari payload webhook (atau hasil verifikasi balik ke API Gateway) terhadap `orders.total_cents` sebelum mengubah status ke `PAID`.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Bagaimana jika webhook `REFUNDED` datang sebelum webhook `PAID` sempat sampai?"**  
   *Jawaban singkat:* Kita dapat mengecek status otoritatif langsung ke API Payment Gateway (*fetch-on-conflict*), atau menyimpan event ke audit log lalu melakukan transisi ke `REFUNDED` (karena `REFUNDED` adalah terminal state yang menyiratkan dana pernah diterima lalu dikembalikan) sambil memastikan tiket/kursi dibatalkan dan tidak diterbitkan.
2. **Probe: "Jika kita langsung membalas `200 OK` setelah publish ke RabbitMQ, bagaimana jika RabbitMQ sedang down saat webhook masuk?"**  
   *Jawaban singkat:* Jika publish gagal (atau lebih aman lagi: simpan raw webhook ke tabel `webhook_inbox` di PostgreSQL dalam satu transaksi), handler mengembalikan `500/503` sehingga Payment Gateway otomatis men-retry pengiriman webhook dengan backoff.

#### Red Flags yang Harus Dihindari
- Melakukan `UPDATE payments SET status = $1 WHERE provider_ref = $2` secara buta tanpa memeriksa status sebelumnya (out-of-order `PENDING` akan menimpa `PAID`!).
- Menggunakan perbandingan string biasa (`==`) untuk verifikasi signature HMAC atau lupa memverifikasi signature sama sekali.
- Memproses generate PDF e-ticket dan pengiriman email secara sinkron di dalam HTTP endpoint webhook.

**Referensi Bab Handbook:** [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.md) · [08. Idempotency & Payment Processing](../08-idempotency-and-payment/README.md)

---

## Bagian D — Bonus Senior/Staff Deep-Dive

### Q13. Bagaimana memecahkan dual-write problem antara PostgreSQL dan RabbitMQ (Transactional Outbox Pattern)?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Dual-write problem terjadi ketika satu operasi bisnis harus memperbarui dua sistem independen—misalnya `COMMIT` status `orders = 'PAID'` di PostgreSQL lalu `Publish("order.paid")` ke RabbitMQ. Karena PostgreSQL dan RabbitMQ tidak berbagi satu transaksi terdistribusi (dan 2PC/XA tidak praktis di microservice bertrafik tinggi), selalu ada celah kegagalan parsial:
> - **Skenario 1**: DB `COMMIT` sukses, lalu pod Go crash atau RabbitMQ timeout sebelum `Publish` selesai → order sudah `PAID`, tapi e-ticket tidak pernah digenerate (*silent lost event*).
> - **Skenario 2**: `Publish` sukses duluan, lalu DB gagal `COMMIT` / rollback → consumer menerbitkan e-ticket untuk order yang sebenarnya tidak pernah dibayar (*phantom event*).
>
> Solusi produksi yang saya gunakan adalah **Transactional Outbox Pattern**:
> 1. Di dalam **satu transaksi ACID PostgreSQL yang sama**, selain melakukan `UPDATE orders SET status = 'PAID'` dan `UPDATE seats SET status = 'PAID'`, kita juga menyisipkan baris event ke tabel **`outbox_events`** (`id`, `aggregate_type`, `aggregate_id`, `event_type`, `payload`, `status = 'PENDING'`). Karena berada di satu transaksi lokal yang sama, keduanya dijamin *all-or-nothing*—tidak mungkin order `PAID` tanpa outbox event, dan tidak mungkin ada outbox event jika transaksi rollback.
> 2. Sebuah proses **Outbox Relay** (bisa berupa Go poller ringan dengan `SELECT ... FROM outbox_events WHERE status = 'PENDING' ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED`, atau **CDC Debezium** membaca PostgreSQL WAL) mengambil event yang belum diterbitkan, mem-publish ke RabbitMQ dengan **Publisher Confirms**, lalu menandai `status = 'PUBLISHED', published_at = NOW()`.
> 3. Karena relay bisa crash tepat setelah publish ke RabbitMQ tetapi sebelum update `PUBLISHED`, pola ini memberikan jaminan **at-least-once delivery**—sehingga setiap consumer RabbitMQ wajib bersifat **idempotent** menggunakan `outbox_events.id` sebagai kunci deduplikasi."

#### Poin Teknis Kunci & Trade-offs
- **Polling Relay vs CDC (Debezium)**:
  - *Polling Relay (`FOR UPDATE SKIP LOCKED`)*: sangat mudah dioperasikan di awal tanpa menambah cluster Kafka Connect/Debezium; cukup untuk ribuan event/detik selama memakai **Partial Index** `WHERE status = 'PENDING'` dan partisi/retensi agar tabel tidak membengkak.
  - *CDC via PostgreSQL Logical Replication (WAL)*: latensi lebih rendah (puluhan ms) dan nol beban query polling ke Primary DB, ideal saat skala event sangat masif.
- **Publisher Confirms di RabbitMQ**: relay wajib menunggu *broker confirm* dari RabbitMQ sebelum menandai baris `outbox_events` sebagai `PUBLISHED`; jika tidak, pesan bisa hilang di buffer TCP saat broker restart.
- **Hubungan dengan Saga Pattern**: untuk alur lintas service yang kompleks (Ticketing -> Payment -> Notification -> Refund kompensasi), Transactional Outbox menjadi fondasi komunikasi yang andal di setiap langkah Saga agar *compensating transaction* tidak pernah hilang di tengah jalan.

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Apakah tabel `outbox_events` akan membuat PostgreSQL bengkak jika ada jutaan event?"**  
   *Jawaban singkat:* Tidak jika dikelola sejak awal: gunakan *partial index* khusus baris `status = 'PENDING'` sehingga ukuran index selalu kecil (hanya ratusan baris aktif), dan bersihkan baris `PUBLISHED` yang lebih tua dari 7 hari menggunakan **table partitioning harian** (`DROP TABLE` instan tanpa beban `VACUUM` berat).
2. **Probe: "Bagaimana menjamin urutan event (misal `order.created` sebelum `order.paid`) jika ada beberapa Outbox Relay berjalan paralel?"**  
   *Jawaban singkat:* Untuk consumer yang sensitif terhadap urutan per-order, bisa menggunakan single-partition ordering berdasarkan `aggregate_id` atau yang lebih tangguh: rancang consumer agar **order-tolerant** melalui state machine di DB + `version`/timestamp sehingga keterlambatan urutan tidak merusak state.

#### Red Flags yang Harus Dihindari
- Memanggil `rabbitmq.Publish()` di dalam transaksi DB (jika DB rollback setelah publish, event hantu sudah terkirim; plus menahan lock DB selama network call broker).
- Mengusulkan Two-Phase Commit (2PC / XA) lintas PostgreSQL dan RabbitMQ untuk sistem flash sale berlatensi rendah.
- Menerapkan Outbox Pattern tetapi lupa membuat consumer bersifat idempotent.

**Referensi Bab Handbook:** [10. Webhook & Event-Driven Architecture](../10-webhook-and-event-driven-architecture/README.md) · [06. Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.md)

---

### Q14. Bagaimana memverifikasi sistem ticketing siap menghadapi flash sale sebelum hari-H (Load Testing k6 + War Room Observability)?

#### Cara Menjawab ke Interviewer (Natural Senior Engineer Style)
> "Saya tidak pernah mengasumsikan sebuah arsitektur 'siap' hanya dari diagram di papan tulis—apalagi mengarang angka kapasitas tanpa pengujian nyata di environment yang menyerupai produksi. Persiapan pra-flash sale selalu saya jalankan dalam dua fase disiplin: **Load Testing bertahap dengan k6** dan **War Room Observability + Game Day**.
>
> 1. **Metodologi Load Testing Bertahap (k6)**:
>    - Saya tidak langsung menembak 100.000 VU dari satu laptop (yang justru bikin generator test-nya sendiri jadi bottleneck). Pengujian dilakukan bertahap: **1.000 VU (smoke/load baseline)** → **10.000 VU (stress & spike test)** → **distributed k6 cluster** (misal via k6 Operator di Kubernetes dengan beberapa load generator) untuk mensimulasikan pola konseptual **100.000 VU** lengkap dengan *think time*, aliran Waiting Room, dan kontensi rebutan 5.000 tiket.
>    - Kita jalankan 4 profil pengujian: **Load Test** (beban normal), **Spike Test** (lonjakan instan di T-0), **Stress Test** (cari titik patah/breaking point sistem), dan **Soak Test** (deteksi memory leak goroutine, DB connection leak, dan bloat pada durasi panjang).
>    - Yang paling penting bukan hanya memeriksa P99 latency < 300 ms dan error rate 5xx < 0.1%, melainkan **Invariant Verification pasca-test**: jalankan query audit PostgreSQL untuk membuktikan `COUNT(active_or_paid_reservations) <= 5000`, `available_stock >= 0`, nol kursi double-booked, dan nol pesan tersesat di DLQ.
> 2. **Observability & War Room Dashboard (Prometheus + Grafana + OpenTelemetry)**:
>    - Sebelum hari-H, kita memastikan 4 panel utama selalu terpampang di War Room: **(a) RED Metrics API** (RPS, 4xx vs 5xx rate, P50/P95/P99 latency per endpoint), **(b) Funnel Bisnis Real-Time** (Waiting Room depth, admission rate, `available_stock`, reservation-to-paid conversion, expiration count), **(c) Kesehatan Data & Queue** (PgBouncer active/waiting clients, PostgreSQL lock waits, Redis hit ratio & memory, RabbitMQ queue lag & DLQ depth), dan **(d) Distributed Tracing (OpenTelemetry)** dengan `trace_id` terhubung ke structured logs JSON untuk membedah penyebab tail latency P99 dalam hitungan menit.
>    - Terakhir, lakukan **Chaos / Game Day drill** singkat di staging: matikan 1 worker pod dan simulasikan latency Payment Gateway 5 detik untuk memastikan alert berbunyi, backpressure bekerja, dan runbook tim on-call benar-benar teruji."

#### Poin Teknis Kunci & Trade-offs
- **Prinsip Pengujian Jujur**: angka RPS dan P99 yang sahih hanya berasal dari eksekusi aktual pada infrastruktur setara produksi (spesifikasi CPU/RAM DB, ukuran pool PgBouncer, topologi jaringan yang sama)—bukan ekstrapolasi linier dari tes lokal.
- **Membedakan Error 4xx Bisnis vs 5xx Sistem di k6**: saat 100.000 VU berebut 5.000 tiket, 95.000 respons `409 Conflict` / `410 Sold Out` / `429 Too Many Requests` adalah **perilaku yang benar**, bukan kegagalan sistem! Threshold k6 harus memisahkan *expected business rejections* dari `5xx` atau *connection timeout*.
- **Actionable Alerting (Bukan Alert Fatigue)**: alert page hanya untuk gejala berdampak user/integritas (misalnya `5xx > 1%`, `PgBouncer waiting clients > 50` selama 1 menit, `DLQ depth > 0`, atau `available_stock < 0` / *oversell invariant breach*).

#### Kemungkinan Pertanyaan Follow-up (Interviewer Probes)
1. **Probe: "Saat Spike Test k6, P50 hanya 25 ms tetapi P99 melonjak ke 2.5 detik. Dari mana Anda mulai menyelidikinya?"**  
   *Jawaban singkat:* Ambil beberapa sample trace dengan durasi > 2 detik di OpenTelemetry/Grafana Tempo dan pecah span-nya: apakah waktu habis di menunggu koneksi PgBouncer, menunggu row lock `ticket_tiers` di PostgreSQL, GC pause di Go, atau panggilan sinkron ke layanan eksternal yang bocor ke jalur kritis.
2. **Probe: "Apa yang terjadi jika Anda melakukan load test langsung ke sandbox Payment Gateway eksternal?"**  
   *Jawaban singkat:* Sandbox pihak ketiga biasanya punya rate limit ketat dan tidak merepresentasikan performa produksi. Gunakan **mock Payment Gateway server** internal yang dapat dikonfigurasi untuk mensimulasikan latensi realistis (misal 300 ms–2 s), webhook callback asinkron, dan skenario error/timeout terkontrol.

#### Red Flags yang Harus Dihindari
- Hanya melihat *average latency* (mengabaikan P95/P99 yang menyembunyikan ribuan user terkena timeout).
- Tidak melakukan audit konsistensi data pasca load test (lulus latency 50 ms tapi ternyata terjadi overselling 200 tiket!).
- Menembak beban 100.000 VU dari satu mesin klien tanpa menyadari port ephemeral & CPU generator yang tersaturasi.

**Referensi Bab Handbook:** [13. Load Testing & Performance Benchmarking](../13-load-testing/README.md) · [12. Monitoring & Observability](../12-monitoring-and-observability/README.md) · [14. Production System Design Case Study](../14-production-system-design/README.md)

---

## Ringkasan Taktis Sebelum Masuk Ruang Interview

1. **Selalu Mulai dari Invariant Bisnis**: sebutkan sejak menit pertama bahwa *nol overselling* dan *nol double-charge* adalah syarat mutlak (Strong Consistency di PostgreSQL), sementara catalog/seat-map display boleh *eventually consistent*.
2. **Tunjukkan Pemahaman Trade-Off, Bukan Daftar Buzzword**: setiap kali menyebut Redis, RabbitMQ, PgBouncer, atau Read Replica, jelaskan *masalah spesifik* yang diselesaikannya sekaligus *risiko barunya* (drift, at-least-once duplicate, transaction pooling caveat, replication lag).
3. **Bicarakan Failure Modes Secara Proaktif**: kandidat Senior/Staff dibedakan dari bagaimana ia otomatis membahas worker crash, timeout retry, out-of-order webhook, dan race condition detik terakhir sebelum ditanya interviewer.

---

**Navigasi Bab:**
- Bab Sebelumnya: [14. Production System Design Case Study](../14-production-system-design/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
