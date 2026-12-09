# 13. Load Testing & Performance Benchmarking (k6)

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Sebelum membuka penjualan **5.000 tiket konser** untuk **100.000 pengguna konkuren** tepat pada `T=00:00:00`, tim backend telah menerapkan seluruh lapisan arsitektur dari Bab 01–12: Nginx Load Balancer, Redis Token Bucket Rate Limiter, Virtual Waiting Room, RabbitMQ Worker Pool, PostgreSQL Atomic Stock Update + PgBouncer, serta dashboard observabilitas Prometheus & Grafana. Namun, seluruh komponen tersebut baru pernah diuji lewat *unit test* dan beberapa klik manual di lingkungan *staging*.

Tanpa pengujian beban (*load testing*) terstruktur sebelum hari peluncuran, tiga kegagalan fatal berpotensi muncul secara mendadak pada detik pertama penjualan dibuka:
- **Overselling Tersembunyi Akibat Race Condition Konkurensi Tinggi**: Bug halus pada urutan kunci kursi (`lock:seat:{event_id}:{seat_code}`) atau *retry* pembayaran dengan `Idempotency-Key` yang tidak pernah muncul saat diuji oleh 2–5 orang bisa langsung menghasilkan stok minus atau kursi ganda ketika 1.000+ request menghantam baris yang sama secara serentak.
- **Bottleneck Konfigurasi Infrastruktur yang Tidak Terlihat di Trafik Rendah**: Konfigurasi `worker_connections` Nginx, batas *ephemeral port*, `default_pool_size` PgBouncer, atau *prefetch* RabbitMQ yang terasa mulus di 20 RPS dapat tiba-tiba memicu antrean timeout dan HTTP `502`/`504` pada ribuan RPS.
- **Klaim Kapasitas Berdasarkan Asumsi, Bukan Pengukuran**: Tanpa uji bertahap dari 1.000 VU ke 10.000 VU hingga arsitektur simulasi terdistribusi 100.000 VU, tim tidak memiliki bukti empiris mengenai kapasitas maksimum sistem, ambang batas SLO (*Service Level Objective*), maupun titik patah (*breaking point*) komponen hilir.

**Solusi Rekayasa:**
Membangun rangkaian **uji beban bertahap berbasis k6** (*baseline* 1.000 VU, *flash-sale spike* 10.000 VU, dan arsitektur *distributed load testing* 100.000 VU di Kubernetes), mengkorelasikan output k6 secara sistematis dengan metrik Grafana Bab 12 untuk melacak *bottleneck* sejati, lalu menutup setiap sesi pengujian dengan **verifikasi integritas data otomatis di PostgreSQL** (memastikan nol *overselling*, `available_stock >= 0`, dan nol duplikasi kursi terbayar).

> **Catatan Penting (Transparansi & Kebenaran Pengukuran):**
> Seluruh skrip k6, ambang batas *SLO thresholds*, dan daftar periksa analisis *bottleneck* di bab ini adalah **template siap jalan (*ready-to-run templates*)**—bukan laporan hasil eksekusi benchmark. Bab ini **tidak** mengklaim angka RPS atau latensi P99 hasil uji coba fiktif; kapasitas throughput, latensi aktual, dan titik jenuh sistem **wajib diukur langsung** di lingkungan *staging* atau *production-like* milik pembaca sendiri karena hasil sangat bergantung pada spesifikasi CPU/RAM, topologi jaringan, konfigurasi disk PostgreSQL, dan jumlah replika pod.

## 2. Apa Itu dan Buat Apa?

**Load Testing & Performance Benchmarking** adalah praktik rekayasa untuk menyuntikkan trafik sintetis yang menyerupai perilaku pengguna nyata ke sistem backend guna memvalidasi **kapasitas throughput**, **profil latensi (P50/P95/P99)**, **stabilitas di bawah lonjakan ekstrem**, serta **kebenaran integritas data** di bawah tekanan konkurensi tinggi.

### A. Perbedaan Load Testing, Stress Testing, Spike Testing, dan Soak Testing

Keempat jenis pengujian kinerja memiliki tujuan dan pola Virtual User (VU) yang berbeda—menjalankan hanya satu jenis tidak cukup untuk mengamankan sistem *ticketing flash sale*:

| Jenis Uji | Tujuan Utama | Pola VU & Profil Beban | Durasi Tipikal | Jenis Bug & Bottleneck yang Ditemukan |
| :--- | :--- | :--- | :--- | :--- |
| **Load Testing (Baseline)** | Memvalidasi bahwa sistem memenuhi target SLO (latensi P95/P99 & error rate) pada beban normal hingga puncak harian terencana. | *Ramp-up* bertahap ke beban target stabil (mis. 0 -> 1.000 VU), tahan stabil (*steady state*), lalu *ramp-down*. | 10–30 menit | Query SQL lambat (*missing index*), *N+1 query*, ukuran *connection pool* Go/PgBouncer kurang optimal, misconfig Nginx `keepalive`. |
| **Stress Testing** | Menemukan titik patah (*breaking point*) sistem dan mengamati bagaimana sistem melambat serta apakah dapat pulih otomatis (*recovery*) saat beban turun. | Kenaikan VU bertangga melampaui kapasitas normal (mis. 1k -> 3k -> 6k -> 10k -> 15k VU) hingga error/latensi melonjak tajam. | 20–60 menit | *Cascading timeout*, kehabisan `max_connections` PostgreSQL, antrean RabbitMQ meledak (OOM), HPA lambat *scale-out*, kegagalan *circuit breaker* / *backpressure*. |
| **Spike Testing** | Mensimulasikan lonjakan vertikal mendadak ala pembukaan *flash sale* konser `T=00:00:00` (*thundering herd*). | Lompatan instan dalam hitungan detik (mis. 50 VU -> 10.000 VU dalam 10 detik), tahan 1–3 menit, lalu turun drastis. | 3–10 menit | *Cold-start* connection pool, *synchronized polling wave* di Waiting Room, *rate limiter* bocor, *row-lock contention* ekstrem pada baris `ticket_tiers`, *overselling*. |
| **Soak Testing (Endurance)** | Menguji ketahanan jangka panjang pada beban konstan sedang-tinggi untuk mendeteksi degradasi perlahan. | Beban stabil jangka panjang (mis. 60–80% kapasitas puncak secara terus-menerus). | 4–24 jam | *Memory leak* di pod Go, *goroutine leak*, kebocoran *file descriptor* / soket `CLOSE_WAIT`, *table/index bloat* PostgreSQL akibat *autovacuum* tertinggal, *Redis key leak* tanpa TTL. |

### B. Throughput Measurement vs Latency Measurement

Dua sumbu pengukuran yang wajib selalu dibaca **bersamaan** (tidak pernah terpisah):

1. **Throughput Measurement (Laju Kerja Sistem)**:
   - **Raw HTTP RPS (`http_reqs/s`)**: Total permintaan HTTP yang diproses per detik. **Peringatan:** angka raw RPS tinggi bisa sangat menipu! Server yang langsung mengembalikan `500 Internal Server Error` atau `429 Too Many Requests` dalam 1 ms bisa mencatat puluhan ribu RPS sementara **0 tiket berhasil dipesan**.
   - **Business Throughput (`successful_reservations/sec`, `order_completion_rate`)**: Metrik bisnis sejati yang mengukur berapa banyak reservasi valid (`201`/`202`) dan pembayaran sukses per detik—inilah kapasitas riil corong *checkout*.
2. **Latency Measurement (Distribusi Waktu Respons)**:
   - **P50 (Median)**: Pengalaman tipikal 50% pengguna—sering terlihat bagus meskipun sistem sebenarnya sedang bermasalah.
   - **P95 & P99 (Tail Latency)**: Waktu respons yang dialami 5% dan 1% pengguna paling lambat. Pada sistem *high-throughput ticketing*, P99 jauh lebih kritis daripada rata-rata (*average*) karena 1% dari 100.000 user berarti **1.000 pengguna** mengalami halaman macet dan mulai memicu *retry storm*.
   - **Pemecahan Anatomi Latensi di k6**:
     - **Connection Setup (`http_req_blocked` + `http_req_connecting` + `http_req_tls_handshaking`)**: Waktu menunggu slot koneksi lokal, TCP 3-way handshake, dan negosiasi TLS. Jika komponen ini membengkak, masalah ada di **jaringan, Load Generator, atau Nginx `keepalive`**, bukan di kode Go atau SQL.
     - **TTFB / Server Processing (`http_req_waiting`)**: Waktu sejak byte terakhir request dikirim hingga byte pertama response diterima dari server. Ini adalah cerminan langsung waktu eksekusi Nginx -> Go Gin -> Redis/RabbitMQ/PostgreSQL.
     - **Transfer Payload (`http_req_sending` + `http_req_receiving`)**: Waktu kirim dan baca body HTTP. Pembengkakan di sini menandakan respons JSON terlalu gemuk (misalnya mengembalikan ribuan objek kursi tanpa kompresi/paginasi) atau saturasi bandwidth NIC.
   - **Coordinated Omission (Model Tertutup vs Terbuka)**:
     - Pada model tertutup (`ramping-vus`), satu VU hanya mengirim request berikutnya setelah request sebelumnya selesai. Jika server melambat dari 20 ms menjadi 2.000 ms, VU otomatis melambatkan laju pengiriman sehingga antrean nyata pengguna di dunia asli tersamarkan.
     - Pada model terbuka (`constant-arrival-rate`), k6 terus menyuntikkan iterasi baru sesuai jadwal laju kedatangan (*arrival rate*) tanpa menunggu request lama selesai—menyingkap penumpukan antrean (*queueing delay*) yang sebenarnya terjadi saat `T=00:00:00`.

## 3. Kenapa Harus Pakai Ini di High-Throughput?

1. **Membuktikan Nol Overselling di Bawah Kontensi Nyata**:
   *Unit test* sekuensial tidak akan pernah memicu bentrokan milidetik antara puluhan pod Go pada baris `ticket_tiers` dan `seats` yang sama. Hanya simulasi ratusan hingga ribuan VU paralel yang benar-benar menguji efektivitas Redis Lua pre-check, Distributed Lock, `SELECT ... FOR UPDATE`, dan constraint PostgreSQL `CHECK (available_stock >= 0)`.
2. **Membedakan Penolakan Bisnis yang Sehat (`409`/`429`) dari Kegagalan Sistem (`5xx`)**:
   Pada skenario 100.000 user memperebutkan 5.000 tiket, **95% permintaan secara matematis memang harus gagal mendapatkan tiket** (`409 Conflict` saat sold out atau `429 Too Many Requests` saat terkena rate limit/waiting room). Alat uji seperti **k6** memungkinkan kita memisahkan secara tegas antara status yang *diharapkan* oleh aturan bisnis dan error server sejati (`5xx` / timeout).
3. **Menemukan Bottleneck Sebelum Pengguna Nyata Merasakannya**:
   Mengetahui di lingkungan *staging* bahwa PgBouncer jenuh pada 4.000 VU jauh lebih murah daripada menyaksikannya di produksi saat 100.000 penggemar konser sedang menunggu di halaman *countdown*.
4. **Mengotomatisasi Gerbang Kualitas Kinerja (*Performance Quality Gate*)**:
   Karena skrip k6 ditulis dalam JavaScript/TypeScript dan mendukung deklarasi `thresholds` yang langsung menghasilkan *exit code* non-nol jika SLO dilanggar, uji beban dapat dipadukan dengan skrip verifikasi SQL Go di pipeline CI/CD sebelum rilis event besar.

## 4. Cara Kerjanya

### A. Arsitektur Eksekusi Load Testing & Korelasi Observabilitas

```
+------------------------------------------------------------------------------+
|  LOAD TESTING LAYER (Staging / Pre-Prod)                                     |
|  - Level 1 (1k VU)  : Single k6 Node (Baseline SLO + Full Funnel)            |
|  - Level 2 (10k VU) : Tuned k6 Node / Multi-Node (Spike + Arrival Rate)      |
|  - Level 3 (100k VU): Kubernetes k6 Operator (20+ Generator Pods)            |
+------------------------------------+-----------------------------------------+
                                     |
             +-----------------------+-----------------------+
             | HTTP/HTTPS Traffic                            | Remote Write Metrics
             v                                               v
+----------------------------------------+      +------------------------------+
|  SYSTEM UNDER TEST (SUT)               |      |  OBSERVABILITY STACK (Ch 12) |
|  Nginx LB -> Go Gin Pods -> Redis      |----->|  Prometheus + Grafana + OTel |
|             -> RabbitMQ -> Workers     |      |  (Compare k6 vs Server Side) |
|             -> PgBouncer -> PostgreSQL |      +------------------------------+
+--------------------+-------------------+
                     |
                     v (Tepat setelah k6 selesai & masa drain worker berakhir)
+------------------------------------------------------------------------------+
|  AUTOMATED POST-TEST DATA INTEGRITY GATE (Go + SQL Verifier)                 |
|  1. available_stock >= 0 pada seluruh ticket_tiers                           |
|  2. SUM(paid order qty) <= total_stock & konservasi stok akurat              |
|  3. 0 duplicate seat_id pada order PAID & 0 duplicate payment per order      |
+------------------------------------------------------------------------------+
```

### B. Kerangka Analisis Bottleneck Sistematis (*Systematic Bottleneck Analysis*)

Ketika latensi P99 di output k6 melonjak atau throughput mentok (*plateau*), **jangan langsung menebak atau menaikkan spesifikasi database**. Ikuti alur eliminasi dari hulu (Load Generator) ke hilir (PostgreSQL) dengan mengkorelasikan output k6 terhadap panel dashboard Grafana di [Bab 12 — Monitoring & Observability](../12-monitoring-and-observability/README.md):

```
[Output k6: P99 Naik / Throughput Plateau / Error Muncul]
                          |
                          v
  1. Cek LOAD GENERATOR terlebih dahulu!
     CPU > 80%? Error "cannot assign requested address" / "too many open files"?
     http_req_blocked tinggi?
       |-- YA  --> Generator jenuh (ephemeral ports / ulimit -n / CPU).
       |           Pindah ke Distributed k6 (multi-node / k6 Operator).
       |-- TIDAK -> Lanjut ke Layer 2.
                          |
                          v
  2. Cek NGINX EDGE / LOAD BALANCER (Grafana Panel Edge)
     Nginx error log: "worker_connections are not enough"? Lonjakan 502/504/429?
     http_req_connecting tinggi saat keepalive mati?
       |-- YA  --> Naikkan worker_connections, aktifkan upstream keepalive,
       |           atau cek apakah IP Load Generator terkena limit_req IP!
       |-- TIDAK -> Lanjut ke Layer 3.
                          |
                          v
  3. Cek GO GIN PODS (Grafana Panel App & Go Runtime)
     Pod CPU throttling? GC pause (go_gc_duration_seconds) naik?
     Jumlah goroutine melonjak tanpa turun? Heap mendekati memory limit?
       |-- YA  --> Profiling dengan pprof (CPU/alloc/mutex), kurangi alokasi
       |           JSON/string di hot path, tambah replika pod Go.
       |-- TIDAK -> Lanjut ke Layer 4.
                          |
                          v
  4. Cek REDIS (Grafana Panel Redis)
     redis_cpu_sys/user mendekati 1 core (100%)? Network bandwidth penuh?
     Slowlog menampilkan skrip Lua berat atau perintah O(N) (KEYS/SMEMBERS)?
       |-- YA  --> Optimasi skrip Lua, hindari payload besar, pisahkan instance
       |           Redis (waiting room vs cache vs rate limit), aktifkan pipelining.
       |-- TIDAK -> Lanjut ke Layer 5.
                          |
                          v
  5. Cek RABBITMQ & WORKERS (Grafana Panel Queue)
     Publish confirm latency naik? Queue depth & consumer lag naik terus?
     Unacked messages penuh di batas prefetch? DLQ bertambah?
       |-- YA  --> Tambah concurrency worker Go, tuning QoS prefetch,
       |           periksa penyebab kegagalan downstream worker.
       |-- TIDAK -> Lanjut ke Layer 6.
                          |
                          v
  6. Cek PGBOUNCER & POSTGRESQL (Grafana Panel Database)
     pgbouncer_pools_cl_waiting > 0? Wait event "Lock:tuple" / "Lock:transactionid"?
     pg_stat_statements menunjukkan Seq Scan? Disk IOPS / WAL write 100%?
       |-- YA  --> Turunkan admission cap, pastikan Atomic Update (bukan lock panjang),
       |           tambahkan composite index, tuning PgBouncer pool & WAL disk.
       |-- TIDAK -> Cek layanan eksternal / mock Payment Gateway latency!
```

#### Matriks Korelasi Gejala k6 vs Metrik Grafana Bab 12

| Lapisan Tersangka | Gejala di Output k6 | Sinyal Konfirmasi di Dashboard Grafana (Bab 12) | Tindakan Perbaikan Utama |
| :--- | :--- | :--- | :--- |
| **Load Generator** | `http_req_blocked` tinggi, error `EOF` / `cannot assign requested address`, RPS mentok meski CPU server rendah | CPU pod Go, Nginx, Redis, & DB semuanya santai (< 30%) | Tuning `ulimit -n`, `ip_local_port_range`, atau pecah ke multi-node k6 Operator |
| **Nginx Edge** | Banyak `429` instan (dari 1 IP NAT), atau `502`/`504` dengan `http_req_waiting` tepat di angka timeout Nginx | `nginx_connections_waiting` mentok, log `worker_connections` penuh, `limit_req` drop tinggi | Naikkan `worker_connections`, aktifkan `keepalive` upstream, whitelist/distribusi IP generator |
| **Go Gin Pods** | `http_req_waiting` naik linier mengikuti VU, error `context deadline exceeded` | CPU pod 95–100% / CFS throttled, `go_gc_duration_seconds` P99 naik, `go_goroutines` membengkak | Jalankan `go tool pprof`, kurangi alokasi heap, *pre-scale* pod Go sebelum spike |
| **Redis** | Latensi endpoint Waiting Room & Rate Limit ikut melambat serentak meski DB tidak tersentuh | `redis_connected_clients` tinggi, CPU 1 core Redis 100%, `redis_slowlog` mencatat perintah > 5 ms | Pecah workload Redis, hapus perintah `O(N)`, persingkat skrip Lua |
| **RabbitMQ & Worker** | `POST /reservations` cepat (`202`), tetapi status order tertunda lama (*end-to-end order completion* melambat) | `rabbitmq_queue_messages_ready` terus naik (lag), `unacked` mentok, DLQ meningkat | Tambah replika worker, kalibrasi `prefetch`, cek bottleneck DB di sisi consumer |
| **PostgreSQL + PgBouncer** | `POST /reservations` & `POST /payments` P99 meledak ke ratusan/ribuan ms, `503`/`500` DB timeout | `pgbouncer_pools_cl_waiting > 0`, `pg_stat_activity` penuh status `Lock`/`IO`, `deadlock` naik | Gunakan Atomic Conditional Update, perketat `MaxActiveCheckoutUsers`, optimasi index & pool |

### C. Kenapa 1 Mesin Tunggal Tidak Sanggup Mensimulasikan 100.000 VU?

Pada Level 3 (**100.000 Virtual Users**), menjalankan `k6 run --vus 100000` dari satu VM/laptop pasti gagal sebelum trafik benar-benar menghantam sistem target, karena empat batas fisik sistem operasi dan jaringan:

1. **Batas Ephemeral TCP Ports (~28.000–60.000 Port per Pasangan IP)**:
   Setiap koneksi TCP baru diidentifikasi oleh 4-tuple `(src_ip, src_port, dst_ip, dst_port)`. Rentang *ephemeral port* default Linux (`net.ipv4.ip_local_port_range`) hanya sekitar `32768–60999` (**28.232 port**), dan bahkan setelah diperlebar maksimal ke `1024–65535` hanya tersedia **~64.511 port** per IP sumber ke satu VIP Nginx. Tanpa beberapa IP sumber (*multi-node*), 100.000 koneksi simultan secara matematis tidak mungkin dibuka dari satu IP—ditambah lagi soket yang baru ditutup tertahan di status `TIME_WAIT` selama 60 detik.
2. **Batas File Descriptors (`ulimit -n`) & Tabel `nf_conntrack`**:
   Setiap koneksi soket memakan 1 *file descriptor*. Default Linux sering hanya 1.024–65.535, dan kernel firewall (`netfilter`/`conntrack`) akan mulai menjatuhkan paket secara diam-diam (*silent packet drop*) bila `nf_conntrack_count` melebihi `nf_conntrack_max`.
3. **Konsumsi Memori & CPU Runtime k6**:
   Setiap VU di k6 menjalankan konteks runtime JavaScript terisolasi (~2–5 MB RAM tergantung ukuran skrip dan payload). 100.000 VU pada satu mesin membutuhkan **200–500 GB RAM** dan puluhan vCPU hanya untuk menjalankan skrip klien, sehingga generator mengalami *GC stall* dan melaporkan latensi palsu.
4. **Distorsi IP Rate Limiter di Nginx**:
   Jika seluruh trafik datang dari 1 alamat IP generator, aturan `limit_req` per IP di Nginx akan langsung memblokir seluruh uji coba dengan `429`, sehingga skenario tidak lagi mencerminkan 100.000 pengguna dari ribuan IP berbeda.

**Solusi Arsitektur (Distributed Load Testing dengan k6 Operator di Kubernetes):**

```
                    +-------------------------------------------+
                    |  Kubernetes Control Plane (k6 Operator)   |
                    |  CRD: TestRun (parallelism: 20 pods)      |
                    |  Total Target: 100.000 VUs (5.000 VU/pod) |
                    +---------------------+---------------------+
                                          |
          +---------------+---------------+---------------+---------------+
          |               |                               |               |
          v               v                               v               v
   +-------------+ +-------------+                 +-------------+ +-------------+
   | k6-pod-1    | | k6-pod-2    |      ...        | k6-pod-19   | | k6-pod-20   |
   | 5.000 VUs   | | 5.000 VUs   |                 | 5.000 VUs   | | 5.000 VUs   |
   | IP: 10.1.1  | | IP: 10.1.2  |                 | IP: 10.1.19 | | IP: 10.1.20 |
   | Users 1..5k | | Users 5k..  |                 | Users 90k.. | | Users 95k.. |
   +------+------+ +------+------+                 +------+------+ +------+------+
          |               |                               |               |
          +---------------+---------------+---------------+---------------+
                                          |
                     (Setiap pod punya IP, NIC/port pool, & segment user sendiri)
                                          |
                                          v
          +---------------------------------------------------------------+
          |  Target Staging Cluster (Identik Produksi)                    |
          |  Nginx LB -> 30 Go Gin Pods -> Redis -> RabbitMQ -> PgBouncer |
          |                                                  -> Postgres  |
          +---------------------------------------------------------------+
                                          |
                                          v
          +---------------------------------------------------------------+
          |  Prometheus Remote Write (Agregasi Metrik Seluruh 20 Pod k6)  |
          |  -> Grafana Unified Flash-Sale Benchmark Dashboard            |
          +---------------------------------------------------------------+
```

## 5. Cuplikan Logika Inti (Skrip k6 Bertahap & Verifikasi Integritas Data)

> **Peringatan Template:** Angka `thresholds` di bawah (misalnya `p(95)<250`, `p(99)<600`) adalah **contoh target SLO awal (*template*)** untuk lingkungan *staging* yang memadai. Sesuaikan target tersebut dengan kontrak SLA produk Anda, dan **ukur hasil aktualnya secara langsung** pada infrastruktur target sebelum mengambil keputusan *go/no-go* produksi.

---

### 5.1. Level 1 — Baseline Load Test 1.000 Concurrent Users (Single-Node Staging)

Skrip `01-baseline-1k-vus.js` menguji seluruh alur bisnis inti secara *end-to-end* pada satu node k6: membaca detail event (`GET /api/v1/events/:id`), masuk antrean (`POST /api/v1/waiting-room/join`), memesan tiket (`POST /api/v1/reservations`), lalu mengeksekusi pembayaran (`POST /api/v1/payments`) dengan header **`Idempotency-Key`** yang unik per transaksi (termasuk simulasi *client retry* acak untuk menguji idempotensi).

```javascript
// File: loadtest/01-baseline-1k-vus.js
// Jalankan: k6 run -e BASE_URL=https://staging-api.example.com -e EVENT_ID=evt-concert-2026 -e TIER_ID=tier-ga-1 loadtest/01-baseline-1k-vus.js
import http from 'k6/http';
import { check, group, sleep } from 'k6';
import { Counter, Rate, Trend } from 'k6/metrics';
import exec from 'k6/execution';

// Custom business & technical metrics
const reservationsCreated = new Counter('ticketing_reservations_created_total');
const reservationsSoldOut = new Counter('ticketing_reservations_sold_out_total');
const paymentsSucceeded   = new Counter('ticketing_payments_succeeded_total');
const unexpected5xx       = new Counter('ticketing_unexpected_5xx_total');
const serverErrorRate     = new Rate('ticketing_server_error_rate');
const reservationTtfbMs   = new Trend('ticketing_reservation_ttfb_ms', true);
const paymentDurationMs   = new Trend('ticketing_payment_duration_ms', true);

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';
const EVENT_ID = __ENV.EVENT_ID || 'evt-concert-2026';
const TIER_ID  = __ENV.TIER_ID  || 'tier-ga-1';

// Status 409 (Sold Out) dan 429 (Rate Limit / Waiting Room) adalah respons bisnis valid,
// bukan kegagalan transportasi HTTP.
http.setResponseCallback(http.expectedStatuses({ min: 200, max: 299 }, 409, 429));

export const options = {
  scenarios: {
    staging_baseline_1k: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '2m', target: 250 },  // Pemanasan pool koneksi & cache
        { duration: '2m', target: 1000 }, // Naik ke target baseline 1.000 VU
        { duration: '5m', target: 1000 }, // Steady state untuk pengukuran stabil
        { duration: '1m', target: 0 },    // Ramp-down & drain
      ],
      gracefulRampDown: '30s',
    },
  },
  // Contoh SLO thresholds (wajib disesuaikan dengan spesifikasi staging target)
  thresholds: {
    ticketing_server_error_rate: ['rate<0.005'],        // Error 5xx / timeout < 0.5%
    'http_req_duration{endpoint:get_event}': ['p(95)<120', 'p(99)<250'],
    'http_req_duration{endpoint:join_waiting_room}': ['p(95)<150', 'p(99)<350'],
    'http_req_duration{endpoint:create_reservation}': ['p(95)<300', 'p(99)<700'],
    'http_req_duration{endpoint:create_payment}': ['p(95)<450', 'p(99)<1000'],
    ticketing_reservation_ttfb_ms: ['p(95)<250'],
  },
};

function trackServerError(res) {
  const is5xxOrNetworkErr = res.status === 0 || res.status >= 500;
  serverErrorRate.add(is5xxOrNetworkErr);
  if (is5xxOrNetworkErr) {
    unexpected5xx.add(1);
  }
}

export default function () {
  const userId = `user-${exec.vu.idInTest}-${exec.vu.iterationInScenario}`;
  const authHeaders = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer staging-jwt-${userId}`,
    'X-User-ID': userId,
  };

  // 1. Browse detail event & stok tier (Read Path - CDN / Redis Cache-Aside)
  group('01_browse_event', () => {
    const res = http.get(`${BASE_URL}/api/v1/events/${EVENT_ID}`, {
      headers: authHeaders,
      tags: { endpoint: 'get_event' },
    });
    trackServerError(res);
    check(res, {
      'event detail status 200': (r) => r.status === 200,
    });
  });

  // Think time realistis (pengguna membaca harga & memilih kategori)
  sleep(0.5 + Math.random() * 1.5);

  // 2. Masuk Virtual Waiting Room & peroleh admission token
  let admissionToken = '';
  group('02_join_waiting_room', () => {
    const payload = JSON.stringify({ event_id: EVENT_ID });
    const res = http.post(`${BASE_URL}/api/v1/waiting-room/join`, payload, {
      headers: authHeaders,
      tags: { endpoint: 'join_waiting_room' },
    });
    trackServerError(res);

    const ok = check(res, {
      'waiting room status 200/202/429': (r) => [200, 202, 429].includes(r.status),
    });

    if (ok && (res.status === 200 || res.status === 202)) {
      admissionToken = res.json('admission_token') || '';
    }
  });

  if (!admissionToken) {
    // User masih menunggu giliran di waiting room atau terkena rate limit
    sleep(1 + Math.random() * 2);
    return;
  }

  // 3. Reservasi tiket (Write Path - Redis pre-check + Atomic DB / Seat Lock)
  let reservationId = '';
  group('03_create_reservation', () => {
    const payload = JSON.stringify({
      event_id: EVENT_ID,
      tier_id: TIER_ID,
      quantity: 1,
    });
    const res = http.post(`${BASE_URL}/api/v1/reservations`, payload, {
      headers: Object.assign({}, authHeaders, {
        'X-Admission-Token': admissionToken,
      }),
      tags: { endpoint: 'create_reservation' },
    });
    trackServerError(res);
    reservationTtfbMs.add(res.timings.waiting);

    check(res, {
      'reservation status 201/202/409/429': (r) => [201, 202, 409, 429].includes(r.status),
    });

    if (res.status === 201 || res.status === 202) {
      reservationsCreated.add(1);
      reservationId = res.json('reservation_id') || '';
    } else if (res.status === 409) {
      reservationsSoldOut.add(1);
    }
  });

  if (!reservationId) {
    sleep(0.5 + Math.random());
    return;
  }

  // Think time mengisi metode pembayaran
  sleep(1 + Math.random() * 2);

  // 4. Pembayaran dengan Idempotency-Key (termasuk 10% simulasi double-click retry)
  group('04_create_payment', () => {
    const idempotencyKey = `pay-${EVENT_ID}-${reservationId}`;
    const payload = JSON.stringify({
      reservation_id: reservationId,
      payment_method: 'VIRTUAL_ACCOUNT',
    });
    const paymentHeaders = Object.assign({}, authHeaders, {
      'Idempotency-Key': idempotencyKey,
    });

    const res = http.post(`${BASE_URL}/api/v1/payments`, payload, {
      headers: paymentHeaders,
      tags: { endpoint: 'create_payment' },
    });
    trackServerError(res);
    paymentDurationMs.add(res.timings.duration);

    if (res.status === 200 || res.status === 201 || res.status === 202) {
      paymentsSucceeded.add(1);
    }

    check(res, {
      'payment status 200/201/202/409': (r) => [200, 201, 202, 409].includes(r.status),
    });

    // Simulasikan 10% pengguna melakukan klik ulang (retry) dengan Idempotency-Key SAMA
    if (Math.random() < 0.1 && (res.status === 200 || res.status === 201)) {
      const retryRes = http.post(`${BASE_URL}/api/v1/payments`, payload, {
        headers: paymentHeaders,
        tags: { endpoint: 'create_payment_idempotent_retry' },
      });
      trackServerError(retryRes);
      check(retryRes, {
        'idempotent retry returns same 200/201/409 (no 500)': (r) =>
          [200, 201, 202, 409].includes(r.status),
      });
    }
  });
}
```

#### Cara Kerja Skrip Level 1 (`01-baseline-1k-vus.js`):
1. **Klasifikasi Status Bisnis (`http.setResponseCallback`)**: Secara default, k6 menandai semua status di luar `2xx–3xx` sebagai `http_req_failed`. Dengan mendaftarkan `409` (tiket habis) dan `429` (rate limit/waiting room) sebagai status yang diharapkan, metrik kegagalan hanya menghitung anomali nyata (`5xx`, timeout, koneksi terputus).
2. **Metrik Bisnis Kustom (`Counter`, `Rate`, `Trend`)**: Selain latensi per tag endpoint (`{endpoint:create_reservation}`), skrip melacak `ticketing_reservations_created_total`, `ticketing_payments_succeeded_total`, serta `ticketing_reservation_ttfb_ms` (`res.timings.waiting`) agar tim dapat memisahkan waktu tunggu jaringan vs waktu proses backend Go & PostgreSQL.
3. **Identitas Deterministik & Simulasi Idempotensi**: Setiap iterasi menghasilkan `userId` unik serta `Idempotency-Key` yang terikat pada `reservation_id`. Sebanyak 10% transaksi sukses sengaja dikirim ulang dengan `Idempotency-Key` yang persis sama untuk memverifikasi bahwa backend mengembalikan hasil *deduplicated* tanpa menagih dua kali (lihat [Bab 08 — Idempotency & Payment](../08-idempotency-and-payment/README.md)).
4. **Think Time Ber-Jitter**: `sleep(0.5 + Math.random() * 1.5)` mencegah seluruh 1.000 VU menembak secara sinkron buatan (*artificial lockstep*) pada mode baseline.

---

### 5.2. Level 2 — Flash Sale Spike Test 10.000 Concurrent Users (`T=00:00:00`)

Skrip `02-flash-sale-spike-10k.js` mensimulasikan gelombang vertikal pembukaan *flash sale* dengan menggabungkan **dua skenario paralel**:
- **`flash_sale_waiting_room_spike` (`ramping-vus`)**: Lonjakan cepat menuju **10.000 VU konkuren** dalam 15 detik yang menyerbu halaman event dan `POST /api/v1/waiting-room/join`.
- **`checkout_open_model_burst` (`constant-arrival-rate`)**: Model terbuka (*open model*) untuk menembak jalur `POST /api/v1/reservations` dengan laju kedatangan konstan sehingga k6 **tidak mengalami Coordinated Omission** bila PostgreSQL atau Redis melambat.

```javascript
// File: loadtest/02-flash-sale-spike-10k.js
// Jalankan di mesin generator yang sudah di-tuning (ulimit -n >= 100000, multi-core):
// k6 run -e BASE_URL=https://staging-api.example.com -e EVENT_ID=evt-concert-2026 -e TIER_ID=tier-vip-1 loadtest/02-flash-sale-spike-10k.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Counter, Rate, Trend } from 'k6/metrics';
import exec from 'k6/execution';

const outcomeAccepted   = new Counter('spike_outcome_201_202_total');
const outcomeExpected4x = new Counter('spike_outcome_expected_409_429_total');
const outcomeUnexpected = new Counter('spike_outcome_unexpected_error_total');
const true5xxRate       = new Rate('spike_true_5xx_or_timeout_rate');
const connSetupMs       = new Trend('spike_conn_setup_ms', true);
const serverTtfbMs      = new Trend('spike_server_ttfb_ms', true);

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';
const EVENT_ID = __ENV.EVENT_ID || 'evt-concert-2026';
const TIER_ID  = __ENV.TIER_ID  || 'tier-vip-1';

// Izinkan 200-299, 409 (Sold Out / Seat Taken), dan 429 (Rate Limited / Backpressure)
http.setResponseCallback(http.expectedStatuses({ min: 200, max: 299 }, 409, 429));

export const options = {
  // Menghemat RAM generator saat 10.000 VU aktif (kecuali response yang perlu dibaca)
  discardResponseBodies: false,
  scenarios: {
    // Skenario A: Lonjakan vertikal 10.000 VU di T=00:00:00 (Browse + Waiting Room)
    flash_sale_waiting_room_spike: {
      executor: 'ramping-vus',
      exec: 'waitingRoomSpikeFlow',
      startVUs: 100,
      stages: [
        { duration: '30s', target: 200 },   // T-30s: User bersiap di halaman countdown
        { duration: '15s', target: 10000 }, // T=00:00:00: Lonjakan vertikal 10.000 VU!
        { duration: '2m',  target: 10000 }, // Puncak flash sale
        { duration: '30s', target: 500 },   // Pasca sold-out (ekor trafik)
        { duration: '30s', target: 0 },     // Pemulihan (verifikasi sistem kembali sehat)
      ],
      gracefulRampDown: '20s',
    },

    // Skenario B: Open-model constant-arrival-rate pada jalur reservasi kritis
    // Menghindari Coordinated Omission ketika server melambat di bawah kontensi stok
    checkout_open_model_burst: {
      executor: 'constant-arrival-rate',
      exec: 'reservationBurstFlow',
      startTime: '30s',          // Dimulai tepat saat T=00:00:00
      duration: '2m',
      rate: 1500,                // Target 1.500 iterasi/detik (sesuaikan kapasitas staging)
      timeUnit: '1s',
      preAllocatedVUs: 1000,
      maxVUs: 3000,
    },
  },
  // Contoh SLO thresholds untuk spike test (evaluasi terhadap lingkungan target Anda)
  thresholds: {
    spike_true_5xx_or_timeout_rate: ['rate<0.01'],       // Toleransi 5xx/timeout < 1% saat spike
    spike_outcome_unexpected_error_total: ['count<50'],  // Error 400/401/403 tak terduga minimal
    spike_server_ttfb_ms: ['p(95)<500', 'p(99)<1200'],
    spike_conn_setup_ms: ['p(95)<100'],                  // Jika >100ms -> cek generator/Nginx!
  },
};

function recordTelemetry(res) {
  const connSetup =
    res.timings.blocked + res.timings.connecting + res.timings.tls_handshaking;
  connSetupMs.add(connSetup);
  serverTtfbMs.add(res.timings.waiting);

  if (res.status === 0 || res.status >= 500) {
    true5xxRate.add(true);
    outcomeUnexpected.add(1);
    return;
  }

  true5xxRate.add(false);
  if (res.status === 201 || res.status === 202 || res.status === 200) {
    outcomeAccepted.add(1);
  } else if (res.status === 409 || res.status === 429) {
    outcomeExpected4x.add(1);
  } else {
    outcomeUnexpected.add(1);
  }
}

export function waitingRoomSpikeFlow() {
  const userId = `spike-wr-${exec.vu.idInTest}-${exec.vu.iterationInScenario}`;
  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer staging-jwt-${userId}`,
    'X-User-ID': userId,
  };

  // 1. Cek metadata event
  const evRes = http.get(`${BASE_URL}/api/v1/events/${EVENT_ID}`, {
    headers,
    tags: { scenario_flow: 'waiting_room', endpoint: 'get_event' },
    timeout: '5s',
  });
  recordTelemetry(evRes);

  // 2. Serbu Waiting Room
  const wrRes = http.post(
    `${BASE_URL}/api/v1/waiting-room/join`,
    JSON.stringify({ event_id: EVENT_ID }),
    {
      headers,
      tags: { scenario_flow: 'waiting_room', endpoint: 'join_waiting_room' },
      timeout: '5s',
    }
  );
  recordTelemetry(wrRes);

  check(wrRes, {
    'waiting room responds cleanly (200/202/429)': (r) =>
      [200, 202, 429].includes(r.status),
  });

  // Jittered polling (menghindari synchronized polling stampede)
  sleep(2 + Math.random() * 3);
}

export function reservationBurstFlow() {
  const iterId = exec.scenario.iterationInTest;
  const userId = `spike-buyer-${iterId}`;
  // Token admission pra-terbit khusus beban staging untuk menguji jalur tulis langsung
  const admissionToken = __ENV.STAGING_ADMISSION_TOKEN || `staging-admit-${userId}`;

  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer staging-jwt-${userId}`,
    'X-User-ID': userId,
    'X-Admission-Token': admissionToken,
  };

  const res = http.post(
    `${BASE_URL}/api/v1/reservations`,
    JSON.stringify({
      event_id: EVENT_ID,
      tier_id: TIER_ID,
      quantity: 1,
    }),
    {
      headers,
      tags: { scenario_flow: 'checkout_burst', endpoint: 'create_reservation' },
      timeout: '8s',
    }
  );
  recordTelemetry(res);

  check(res, {
    'reservation clean outcome (201/202=won, 409=soldout, 429=throttled)': (r) =>
      [201, 202, 409, 429].includes(r.status),
  });

  // Jika berhasil mendapat reservasi, langsung lanjutkan pembayaran idempoten
  if (res.status === 201 || res.status === 202) {
    const reservationId = res.json('reservation_id');
    if (reservationId) {
      const payRes = http.post(
        `${BASE_URL}/api/v1/payments`,
        JSON.stringify({
          reservation_id: reservationId,
          payment_method: 'QRIS',
        }),
        {
          headers: Object.assign({}, headers, {
            'Idempotency-Key': `spike-pay-${reservationId}`,
          }),
          tags: { scenario_flow: 'checkout_burst', endpoint: 'create_payment' },
          timeout: '8s',
        }
      );
      recordTelemetry(payRes);
    }
  }
}
```

#### Cara Kerja Skrip Level 2 (`02-flash-sale-spike-10k.js`):
1. **Gabungan Closed-Model + Open-Model (`ramping-vus` + `constant-arrival-rate`)**: Skenario `flash_sale_waiting_room_spike` meniru 10.000 browser yang masuk bersamaan pada `T=00:00:00`, sementara `checkout_open_model_burst` menyuntikkan laju kedatangan tetap (`1.500 iterasi/detik`) ke endpoint reservasi. Jika server melambat, k6 tetap memacu VU baru hingga `maxVUs: 3000` sehingga penumpukan antrean asli langsung terlihat di metrik `dropped_iterations` dan P99.
2. **Pemisahan Status Bisnis vs Kegagalan Sistem (`recordTelemetry`)**:
   - `200`/`201`/`202` dicatat ke `spike_outcome_201_202_total` (tiket berhasil diproses).
   - `409` (stok habis / kursi diambil) & `429` (rate limit / backpressure) dicatat ke `spike_outcome_expected_409_429_total`—menunjukkan sistem pertahanan bekerja dengan sehat.
   - `status === 0` (timeout / connection reset) dan `>= 500` dicatat ke `spike_true_5xx_or_timeout_rate` yang langsung menggagalkan threshold bila melebihi batas.
3. **Pemecahan `connSetupMs` vs `serverTtfbMs`**: Jika `spike_conn_setup_ms` melonjak > 100 ms sementara `spike_server_ttfb_ms` tetap rendah, tim langsung tahu masalah berada di *ephemeral ports* generator atau Nginx `worker_connections`, bukan di PostgreSQL.

---

### 5.3. Level 3 — Desain Skala 100.000 Virtual Users (Distributed Load Testing dengan k6 Operator di Kubernetes)

Untuk mensimulasikan skala penuh handbook ini (**100.000 VU memperebutkan 5.000 tiket**), pengujian **harus dipecah ke beberapa node generator terdistribusi**. Berikut adalah template manifest **`TestRun` CRD (k6 Operator)** dan skrip segmentasi data user agar ke-20 pod generator tidak saling menabrak `user_id` maupun menumpuk di satu IP sumber:

```yaml
# File: loadtest/k8s/k6-testrun-100k.yaml
# Prasyarat: k6-operator terpasang di cluster load-generator terpisah dari cluster SUT!
apiVersion: k6.io/v1alpha1
kind: TestRun
metadata:
  name: ticketing-flash-sale-100k
  namespace: loadtest
spec:
  # Pecah 100.000 VU ke 20 pod generator (5.000 VU / pod)
  # Setiap pod berada di node/IP berbeda -> bebas batas ephemeral port ~28k/IP
  parallelism: 20
  script:
    configMap:
      name: k6-flash-sale-100k-script
      file: 03-distributed-100k.js
  arguments: >-
    --out experimental-prometheus-rw
    --tag testid=flash-sale-100k-dryrun
  runner:
    image: grafana/k6:latest
    env:
      - name: BASE_URL
        value: "https://staging-api.example.com"
      - name: EVENT_ID
        value: "evt-stadium-5000"
      - name: TIER_ID
        value: "tier-cat1-5000"
      - name: K6_PROMETHEUS_RW_SERVER_URL
        value: "http://prometheus-operated.monitoring.svc:9090/api/v1/write"
      - name: K6_PROMETHEUS_RW_TREND_AS_NATIVE_HISTOGRAM
        value: "true"
    resources:
      requests:
        cpu: "4"
        memory: "8Gi"
      limits:
        cpu: "8"
        memory: "16Gi"
    # Paksa setiap pod k6 tersebar ke node fisik berbeda (menghindari saturasi 1 NIC)
    affinity:
      podAntiAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  k6_cr: ticketing-flash-sale-100k
              topologyKey: kubernetes.io/hostname
```

Skrip pendamping `03-distributed-100k.js` memanfaatkan `exec.instance` dan variabel `K6_INSTANCE_ID` (yang otomatis disuntikkan oleh k6 Operator) agar 100.000 akun sintetis terpartisi secara bersih (`5.000` akun unik per pod):

```javascript
// File: loadtest/03-distributed-100k.js
// Total 100.000 VU dicapai dengan menjalankan skrip ini lewat k6 Operator (parallelism: 20)
// Setiap pod menjalankan 5.000 VU lokal -> 20 x 5.000 = 100.000 total VU terdistribusi.
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Counter, Rate } from 'k6/metrics';
import exec from 'k6/execution';

const distSuccess2xx   = new Counter('dist_http_2xx_total');
const distExpected409  = new Counter('dist_http_409_soldout_total');
const distExpected429  = new Counter('dist_http_429_throttled_total');
const distError5xxRate = new Rate('dist_http_5xx_rate');

const BASE_URL    = __ENV.BASE_URL || 'https://staging-api.example.com';
const EVENT_ID    = __ENV.EVENT_ID || 'evt-stadium-5000';
const TIER_ID     = __ENV.TIER_ID  || 'tier-cat1-5000';
const INSTANCE_ID = parseInt(__ENV.K6_INSTANCE_ID || '1', 10); // 1..20 dari k6 Operator

http.setResponseCallback(http.expectedStatuses({ min: 200, max: 299 }, 409, 429));

export const options = {
  // discardResponseBodies: true memangkas konsumsi RAM & GC CPU pod generator secara drastis
  discardResponseBodies: true,
  noConnectionReuse: false, // Aktifkan HTTP keep-alive seperti browser modern
  scenarios: {
    distributed_flash_sale_shard: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '1m',  target: 500 },  // Pre-warm per pod (total 10.000 VU)
        { duration: '20s', target: 5000 }, // Lonjakan T=00:00:00 per pod (total 100.000 VU!)
        { duration: '3m',  target: 5000 }, // Tahan puncak 100.000 VU global
        { duration: '1m',  target: 0 },    // Ramp-down
      ],
    },
  },
  thresholds: {
    dist_http_5xx_rate: ['rate<0.01'],
  },
};

export default function () {
  // Partisi user_id deterministik: Pod 1 -> 1..5000, Pod 2 -> 5001..10000, ..., Pod 20 -> 95001..100000
  const globalUserIdx = (INSTANCE_ID - 1) * 5000 + exec.vu.idInTest;
  const userId = `fan-100k-${globalUserIdx}`;
  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer staging-jwt-${userId}`,
    'X-User-ID': userId,
  };

  // 1. Masuk Waiting Room (harus baca response body khusus request ini untuk ambil token)
  const wrRes = http.post(
    `${BASE_URL}/api/v1/waiting-room/join`,
    JSON.stringify({ event_id: EVENT_ID }),
    {
      headers,
      responseType: 'text', // Override discardResponseBodies hanya saat body diperlukan
      tags: { endpoint: 'join_waiting_room', shard: String(INSTANCE_ID) },
      timeout: '8s',
    }
  );

  distError5xxRate.add(wrRes.status === 0 || wrRes.status >= 500);
  if (wrRes.status === 429) {
    distExpected429.add(1);
    sleep(2 + Math.random() * 4);
    return;
  }

  let admissionToken = '';
  if (wrRes.status === 200 || wrRes.status === 202) {
    distSuccess2xx.add(1);
    try {
      const body = JSON.parse(wrRes.body);
      admissionToken = body.admission_token || '';
    } catch (_) {
      admissionToken = '';
    }
  }

  if (!admissionToken) {
    sleep(3 + Math.random() * 4);
    return;
  }

  // 2. Hanya user yang lolos admission control yang menembak POST /reservations
  const res = http.post(
    `${BASE_URL}/api/v1/reservations`,
    JSON.stringify({ event_id: EVENT_ID, tier_id: TIER_ID, quantity: 1 }),
    {
      headers: Object.assign({}, headers, { 'X-Admission-Token': admissionToken }),
      tags: { endpoint: 'create_reservation', shard: String(INSTANCE_ID) },
      timeout: '10s',
    }
  );

  distError5xxRate.add(res.status === 0 || res.status >= 500);
  if (res.status === 201 || res.status === 202) {
    distSuccess2xx.add(1);
  } else if (res.status === 409) {
    distExpected409.add(1);
  } else if (res.status === 429) {
    distExpected429.add(1);
  }

  check(res, {
    'distributed reservation valid status': (r) =>
      [201, 202, 409, 429].includes(r.status),
  });

  sleep(2 + Math.random() * 3);
}
```

#### Cara Kerja Arsitektur Level 3 (`k6-testrun-100k.yaml` + `03-distributed-100k.js`):
1. **Cluster Generator Terpisah & `podAntiAffinity`**: Pod k6 dijalankan pada cluster/node pool terpisah dari *System Under Test (SUT)* dengan `podAntiAffinity` agar 20 pod (masing-masing 5.000 VU = 100.000 VU total) tersebar di node fisik berbeda—menghilangkan batas *ephemeral port* dan saturasi NIC satu mesin.
2. **Partisi Identitas User (`INSTANCE_ID`)**: Formula `(INSTANCE_ID - 1) * 5000 + exec.vu.idInTest` menjamin 100.000 akun unik tanpa tabrakan antar pod di `ratelimit:user:{user_id}` maupun `queue:waiting:{event_id}`.
3. **Optimasi RAM Generator (`discardResponseBodies: true`)**: Membuang body respons HTTP secara default menekan konsumsi RAM & GC pod k6 secara masif, dan hanya mengaktifkan `responseType: 'text'` secara selektif pada `POST /waiting-room/join` untuk mengekstrak `admission_token`.
4. **Agregasi Metrik Terpusat (`experimental-prometheus-rw`)**: Karena 20 pod berjalan paralel, ringkasan CLI per pod tidak mencerminkan persentil P99 global. Mengirim metrik via *Prometheus Remote Write* (dengan *Native Histograms*) menyatukan seluruh 20 pod dalam satu dashboard Grafana yang sejajar dengan metrik server Bab 12.

---

### 5.4. Automated Post-Test Data Integrity Verification (SQL & Go Verifier)

**Aturan emas uji beban ticketing:** *Throughput tinggi dan latensi rendah tidak ada artinya jika 5.000 tiket terjual menjadi 5.012 tiket atau satu kursi VIP dimiliki dua pembeli!* Setelah setiap eksekusi k6 selesai (dan antrean RabbitMQ selesai diproses/drain), jalankan skrip verifikasi otomatis terhadap skema PostgreSQL kanonik (`ticket_tiers`, `seats`, `reservations`, `orders`, `payments`).

#### A. Query SQL Audit Integritas Pasca-Uji Beban

```sql
-- 1. INVARIAN A: Tidak boleh ada tier dengan available_stock < 0 atau > total_stock
SELECT id, event_id, name, total_stock, available_stock
FROM ticket_tiers
WHERE event_id = $1
  AND (available_stock < 0 OR available_stock > total_stock);

-- 2. INVARIAN B: Konservasi stok & nol overselling
--    Total kuantitas reservasi ACTIVE + COMPLETED tidak boleh melampaui total_stock,
--    dan total kuantitas order PAID wajib <= total_stock.
SELECT
    t.id AS tier_id,
    t.total_stock,
    t.available_stock,
    COALESCE(SUM(CASE WHEN r.status IN ('ACTIVE', 'COMPLETED') THEN r.quantity ELSE 0 END), 0) AS claimed_qty,
    COALESCE(SUM(CASE WHEN o.status = 'PAID' THEN r.quantity ELSE 0 END), 0) AS paid_qty
FROM ticket_tiers t
LEFT JOIN reservations r ON r.tier_id = t.id
LEFT JOIN orders o       ON o.reservation_id = r.id
WHERE t.event_id = $1
GROUP BY t.id, t.total_stock, t.available_stock
HAVING
    COALESCE(SUM(CASE WHEN o.status = 'PAID' THEN r.quantity ELSE 0 END), 0) > t.total_stock
    OR (t.available_stock + COALESCE(SUM(CASE WHEN r.status IN ('ACTIVE', 'COMPLETED') THEN r.quantity ELSE 0 END), 0)) <> t.total_stock;

-- 3. INVARIAN C: Nol duplikasi seat_id pada order berstatus PAID
SELECT s.id AS seat_id, s.seat_code, COUNT(o.id) AS paid_order_count
FROM seats s
JOIN reservations r ON r.id = s.reservation_id
JOIN orders o       ON o.reservation_id = r.id
WHERE s.event_id = $1
  AND o.status = 'PAID'
GROUP BY s.id, s.seat_code
HAVING COUNT(o.id) > 1;

-- 4. INVARIAN D: Nol duplikasi pembayaran PAID untuk 1 order_id (uji Idempotency-Key)
SELECT p.order_id, COUNT(*) AS paid_payment_count
FROM payments p
JOIN orders o       ON o.id = p.order_id
JOIN reservations r ON r.id = o.reservation_id
WHERE r.event_id = $1
  AND p.status = 'PAID'
GROUP BY p.order_id
HAVING COUNT(*) > 1;
```

#### B. Otomatisasi Verifikasi di Go (CI/CD Post-Load-Test Quality Gate)

```go
// File: cmd/loadtest-verify/main.go
// Jalankan tepat setelah k6 selesai + worker drain:
// DATABASE_URL="postgres://..." EVENT_ID="evt-concert-2026" go run ./cmd/loadtest-verify
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

type IntegrityReport struct {
	NegativeStockTiers     int
	StockMismatchTiers     int
	DuplicatePaidSeats     int
	DuplicatePaidPayments  int
	TotalStock             int64
	TotalPaidQuantity      int64
	TotalAvailableStock    int64
}

func main() {
	dsn := os.Getenv("DATABASE_URL")
	eventID := os.Getenv("EVENT_ID")
	if dsn == "" || eventID == "" {
		log.Fatal("DATABASE_URL dan EVENT_ID wajib diisi")
	}

	db, err := sql.Open("pgx", dsn)
	if err != nil {
		log.Fatalf("gagal membuka koneksi DB: %v", err)
	}
	defer db.Close()

	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	report, err := verifyEventIntegrity(ctx, db, eventID)
	if err != nil {
		log.Fatalf("gagal menjalankan verifikasi integritas: %v", err)
	}

	fmt.Printf("=== POST-LOAD-TEST DATA INTEGRITY REPORT (event=%s) ===\n", eventID)
	fmt.Printf("Total Stock           : %d\n", report.TotalStock)
	fmt.Printf("Total Paid Quantity   : %d\n", report.TotalPaidQuantity)
	fmt.Printf("Total Available Stock : %d\n", report.TotalAvailableStock)
	fmt.Printf("Negative Stock Tiers  : %d (harus 0)\n", report.NegativeStockTiers)
	fmt.Printf("Stock Mismatch Tiers  : %d (harus 0)\n", report.StockMismatchTiers)
	fmt.Printf("Duplicate Paid Seats  : %d (harus 0)\n", report.DuplicatePaidSeats)
	fmt.Printf("Duplicate Paid Orders : %d (harus 0)\n", report.DuplicatePaidPayments)

	if report.NegativeStockTiers > 0 ||
		report.StockMismatchTiers > 0 ||
		report.DuplicatePaidSeats > 0 ||
		report.DuplicatePaidPayments > 0 ||
		report.TotalPaidQuantity > report.TotalStock {
		log.Fatal("FAILED: Pelanggaran integritas data terdeteksi pasca uji beban!")
	}

	fmt.Println("PASSED: Seluruh invarian stok, kursi, dan idempotensi pembayaran valid.")
}

func verifyEventIntegrity(ctx context.Context, db *sql.DB, eventID string) (IntegrityReport, error) {
	var r IntegrityReport

	// 1. Cek stok negatif atau melampaui total_stock
	err := db.QueryRowContext(ctx, `
		SELECT COUNT(*)
		FROM ticket_tiers
		WHERE event_id = $1
		  AND (available_stock < 0 OR available_stock > total_stock)
	`, eventID).Scan(&r.NegativeStockTiers)
	if err != nil {
		return r, fmt.Errorf("cek stok negatif: %w", err)
	}

	// 2. Cek konservasi stok & ringkasan total paid quantity <= total_stock
	err = db.QueryRowContext(ctx, `
		WITH tier_audit AS (
			SELECT
				t.id,
				t.total_stock,
				t.available_stock,
				COALESCE(SUM(CASE WHEN res.status IN ('ACTIVE', 'COMPLETED') THEN res.quantity ELSE 0 END), 0) AS claimed_qty,
				COALESCE(SUM(CASE WHEN o.status = 'PAID' THEN res.quantity ELSE 0 END), 0) AS paid_qty
			FROM ticket_tiers t
			LEFT JOIN reservations res ON res.tier_id = t.id
			LEFT JOIN orders o         ON o.reservation_id = res.id
			WHERE t.event_id = $1
			GROUP BY t.id, t.total_stock, t.available_stock
		)
		SELECT
			COALESCE(SUM(total_stock), 0),
			COALESCE(SUM(paid_qty), 0),
			COALESCE(SUM(available_stock), 0),
			COUNT(*) FILTER (
				WHERE paid_qty > total_stock
				   OR (available_stock + claimed_qty) <> total_stock
			)
		FROM tier_audit
	`, eventID).Scan(&r.TotalStock, &r.TotalPaidQuantity, &r.TotalAvailableStock, &r.StockMismatchTiers)
	if err != nil {
		return r, fmt.Errorf("cek konservasi stok: %w", err)
	}

	// 3. Cek duplikasi seat_id pada order PAID
	err = db.QueryRowContext(ctx, `
		SELECT COUNT(*) FROM (
			SELECT s.id
			FROM seats s
			JOIN reservations res ON res.id = s.reservation_id
			JOIN orders o         ON o.reservation_id = res.id
			WHERE s.event_id = $1
			  AND o.status = 'PAID'
			GROUP BY s.id
			HAVING COUNT(o.id) > 1
		) dup_seats
	`, eventID).Scan(&r.DuplicatePaidSeats)
	if err != nil {
		return r, fmt.Errorf("cek duplikasi kursi: %w", err)
	}

	// 4. Cek duplikasi payment PAID per order_id (validasi Idempotency-Key)
	err = db.QueryRowContext(ctx, `
		SELECT COUNT(*) FROM (
			SELECT p.order_id
			FROM payments p
			JOIN orders o         ON o.id = p.order_id
			JOIN reservations res ON res.id = o.reservation_id
			WHERE res.event_id = $1
			  AND p.status = 'PAID'
			GROUP BY p.order_id
			HAVING COUNT(*) > 1
		) dup_payments
	`, eventID).Scan(&r.DuplicatePaidPayments)
	if err != nil {
		return r, fmt.Errorf("cek duplikasi payment: %w", err)
	}

	return r, nil
}
```

#### Cara Kerja Kode Verifikasi Integritas Go (`cmd/loadtest-verify/main.go`):
1. **Gerbang Pass/Fail Deterministik (`log.Fatal`)**: Program memeriksa empat invarian wajib secara otomatis lalu mengembalikan *exit code* non-nol jika satu pun pelanggaran ditemukan—sehingga pipeline CI/CD langsung memblokir rilis meski grafik latensi k6 terlihat hijau.
2. **Audit Konservasi Stok (`available_stock + claimed_qty == total_stock`)**: Query `tier_audit` bukan hanya memeriksa `paid_qty <= total_stock` (nol *overselling*), melainkan juga mendeteksi **stok bocor (*stock leak / underselling*)**—yakni ketika `available_stock` berkurang tetapi baris `reservations` gagal tercatat atau tidak pernah dikembalikan setelah *rollback*.
3. **Audit Kursi & Idempotensi Pembayaran**: Dua query terakhir mengonfirmasi bahwa tidak ada satu pun `seat_id` yang dibayar oleh lebih dari satu order (`DuplicatePaidSeats == 0`) dan tidak ada satu pun `order_id` yang memiliki lebih dari satu transaksi `payments` berstatus `PAID` akibat *retry* paralel (`DuplicatePaidPayments == 0`).
4. **Waktu Eksekusi yang Tepat**: Jalankan skrip ini setelah seluruh pesan di antrean RabbitMQ (`ticketing.orders`, `ticketing.webhooks`) selesai diproses (*drained*) agar status `orders` dan `payments` sudah konsisten secara menyeluruh (*eventually consistent*).

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Perbandingan Pendekatan Eksekusi Load Testing

| Pendekatan | Kelebihan Utama | Kekurangan & Batasan | Cocok Untuk |
| :--- | :--- | :--- | :--- |
| **Single-Node k6 (`ramping-vus`)** | Setup sangat cepat (1 perintah CLI), mudah dijalankan di CI/CD dan staging. | Rentan *Coordinated Omission*, mentok di batas *ephemeral port* (~28k–60k) & 1 IP sumber. | Baseline 1.000 VU, regresi kinerja harian, validasi endpoint awal. |
| **Open-Model k6 (`constant-arrival-rate`)** | Mengungkap *queueing delay* sejati tanpa bias *Coordinated Omission*. | Membutuhkan estimasi `preAllocatedVUs`/`maxVUs` yang cermat agar iterasi tidak banyak *dropped*. | Spike test 10.000 VU, pengujian kapasitas tulis aktual (`POST /reservations`). |
| **Distributed k6 Operator (Kubernetes)** | Mampu mensimulasikan 100.000+ VU dengan banyak IP sumber & agregasi Prometheus global. | Biaya infrastruktur staging tinggi, kompleksitas partisi data uji & sinkronisasi waktu antar pod. | Gladi bersih (*dress rehearsal*) konser akbar & validasi arsitektur *multi-layer funnel*. |

### Kelebihan
- **Skrip Sebagai Kode (*Performance Testing as Code*)**: Skrip k6 disimpan di Git berdampingan dengan kode Go Gin, dapat di-*review* lewat Pull Request, dan dijalankan otomatis sebelum event besar.
- **Korelasi Menyeluruh Client-Side + Server-Side**: Menggabungkan `conn_setup_ms`/`ttfb_ms` k6 dengan metrik Prometheus/Grafana Bab 12 mengeliminasi perdebatan tebak-tebakan soal di mana letak *bottleneck*.
- **Validasi Kinerja + Integritas Sekaligus**: Menyatukan eksekusi k6 dengan audit SQL Go memastikan optimasi kecepatan tidak mengorbankan konsistensi stok dan idempotensi pembayaran.

### Kekurangan
- **Biaya Lingkungan *Production-Like***: Uji beban 10.000–100.000 VU hanya bermakna jika infrastruktur staging (jumlah pod, kelas instance PostgreSQL, konfigurasi PgBouncer, Redis) mencerminkan proporsi produksi; mengekstrapolasi secara linier dari 1 node kecil sering meleset akibat *lock contention* non-linier.
- **Ketergantungan pada Mock Pihak Ketiga**: Payment Gateway eksternal di *sandbox* biasanya memiliki rate limit sangat rendah dan tidak boleh dihantam 10.000 RPS; tim harus membangun *mock Payment Gateway* yang meniru distribusi latensi dan *failure rate* dunia nyata (termasuk *webhook delay* dan *duplicate webhook*).

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Sebelum Peluncuran Event Besar / Konser Berkapasitas Tinggi**: Wajib melakukan gladi bersih bertahap (1k -> 10k -> simulasi terdistribusi) minimal 3–7 hari sebelum hari-H agar masih ada waktu memperbaiki *bottleneck*.
- **Setelah Perubahan Arsitektur Kritis**: Setiap kali mengubah skema *locking* database, mode pooling PgBouncer, konfigurasi Nginx, *index* PostgreSQL, atau alur *worker* RabbitMQ.
- **Uji Regresi Otomatis di CI/CD (Skala Kecil–Menengah)**: Menjalankan *smoke/baseline load test* ringan (misalnya 200–1.000 VU) sebelum rilis minor untuk menangkap *N+1 query* atau *memory leak* lebih dini.

### Kapan Jangan Pakai
- **Jangan Pernah Mengarahkan k6 Langsung ke Payment Gateway Produksi atau Sandbox Eksternal**: Anda akan diblokir oleh penyedia pembayaran atau menciptakan ribuan tagihan palsu. Selalu arahkan ke *stub/mock* internal yang mengemulasi latensi realistis.
- **Jangan Menjalankan Uji Beban Skala Besar di Lingkungan Produksi Tanpa Isolasi Total**: Tanpa *traffic shadowing* atau isolasi tenant/data khusus, uji beban langsung di produksi akan mengganggu pengguna nyata dan mencemari metrik bisnis serta tabel `orders`.
- **Jangan Menganggap Lingkungan Laptop/Staging Kecil Bisa Diekstrapolasi Linier ke 100.000 VU**: Jika staging 2-core kuat melayani 500 RPS, **bukan berarti** produksi 20-core otomatis kuat 5.000 RPS—*hot-row lock contention* pada 1 baris `ticket_tiers` bersifat non-linier dan tetap menjadi titik temu serial.

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Untuk membaca hasil pengujian k6 secara akurat bersama dashboard [Bab 12 — Monitoring & Observability](../12-monitoring-and-observability/README.md), tampilkan panel berikut berdampingan dalam satu layar waktu (*time-aligned*):

- **`http_reqs` & `ticketing_reservations_created_total` (Rate / Counter)**: Membandingkan raw HTTP RPS vs laju reservasi bisnis sukses per detik agar lonjakan `429`/`500` tidak disalahartikan sebagai kapasitas checkout.
- **`http_req_duration` (`p50`, `p95`, `p99`) dipecah per tag `endpoint`**: Memantau tail latency terpisah untuk jalur baca (`get_event`), antrean (`join_waiting_room`), dan jalur tulis kritis (`create_reservation`, `create_payment`).
- **`spike_conn_setup_ms` (`blocked + connecting + tls_handshaking`) vs `spike_server_ttfb_ms` (`waiting`)**: Metrik pembeda paling cepat antara kemacetan jaringan/generator/Nginx vs kemacetan pemrosesan aplikasi/database.
- **`dropped_iterations` (k6 Open-Model Counter)**: Pada `constant-arrival-rate`, angka `dropped_iterations > 0` menandakan server terlalu lambat (atau `maxVUs` generator kurang) untuk mengejar laju kedatangan target.
- **`ticketing_server_error_rate` (`5xx` + timeout) vs `spike_outcome_expected_409_429_total`**: Memastikan tingkat error infrastruktur sejati tetap di bawah SLO (misalnya < 0,5%–1%) meskipun 95% request ditolak secara terhormat oleh *sold-out* atau *rate limit*.
- **Panel Korelasi Server (Grafana Bab 12)**: CPU & GC pause pod Go, `pgbouncer_pools_cl_waiting`, `pg_stat_activity` lock waits, CPU single-core Redis, serta *consumer lag* RabbitMQ.

## 9. Studi Kasus Industri Nyata

### Pola Kegagalan Umum yang Terungkap Saat Gladi Bersih Load Testing Ticketing

Alih-alih mengandalkan asumsi teoretis, gladi bersih uji beban di lingkungan *staging* sering menyingkap tiga kelas kegagalan nyata yang luput dari pengujian fungsional biasa:

1. **Kasus A — "Bottleneck Hantu" Akibat Satu IP Generator & Nginx Rate Limit**:
   - **Gejala**: Saat tim menjalankan skrip spike 10.000 VU dari satu VM generator ke Nginx staging, hampir seluruh request langsung mendapat `429 Too Many Requests` dan P99 `http_req_blocked` melonjak tajam sementara CPU pod Go dan PostgreSQL tetap rendah.
   - **Akar Masalah**: Seluruh 10.000 VU keluar melalui satu IP NAT yang langsung dipotong oleh direktif `limit_req` per-IP di Nginx, ditambah kehabisan *ephemeral ports* pada VM generator tunggal.
   - **Perbaikan**: Memindahkan eksekusi ke **k6 Operator terdistribusi** (multi-node/multi-IP) dan memvalidasi aturan rate limit per-user (`ratelimit:user:{user_id}`) secara terpisah dari batas IP edge.

2. **Kasus B — Latensi Terlihat Sehat, Tetapi Audit Pasca-Tes Menemukan Overselling & Stok Bocor**:
   - **Gejala**: Pada pengujian baseline 1.000 VU, metrik k6 menunjukkan latensi rendah dan `0` error `5xx`. Namun ketika tim menjalankan skrip audit SQL pasca-tes (`cmd/loadtest-verify`), ditemukan ketidakcocokan `available_stock + claimed_qty != total_stock` serta beberapa `seat_id` terikat pada lebih dari satu order.
   - **Akar Masalah**: Pengurangan counter Redis (`stock:tier:{tier_id}`) terjadi sebelum transaksi DB gagal melakukan *commit*, tanpa mekanisme kompensasi/rekonsiliasi, dan *unique constraint* pada kursi belum diterapkan secara ketat saat *checkout retry*.
   - **Perbaikan**: Menjadikan `cmd/loadtest-verify` sebagai syarat wajib (*mandatory quality gate*) setelah setiap sesi k6, dan memperkuat *Atomic Conditional Update* + *unique index* PostgreSQL (lihat [Bab 03 — Concurrency Control](../03-concurrency-control/README.md) dan [Bab 09 — Seat Selection & Locking](../09-seat-selection-and-locking/README.md)).

3. **Kasus C — Coordinated Omission Menutupi Antrean PgBouncer**:
   - **Gejala**: Pengujian awal hanya memakai `ramping-vus` (*closed model*) tanpa *arrival rate*; grafik latensi tampak landai karena saat DB mulai melambat, VU k6 ikut melambatkan laju permintaan. Ketika *spike* sesungguhnya dijalankan menggunakan `constant-arrival-rate`, `pgbouncer_pools_cl_waiting` langsung menanjak tajam dan memicu *cascading timeout*.
   - **Perbaikan**: Selalu menyertakan skenario *open-model* (`constant-arrival-rate`) untuk endpoint kritis dan mengkalibrasi batas `MaxActiveCheckoutUsers` pada Waiting Room berdasarkan kapasitas nyata PgBouncer & PostgreSQL hasil pengukuran staging.

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Menjalankan Load Generator di Mesin atau Cluster yang Sama dengan Sistem Target**:
   CPU dan bandwidth jaringan yang dimakan oleh k6 akan berebut sumber daya fisik dengan pod Go Gin, Redis, atau PostgreSQL—membuat hasil pengukuran tidak valid sama sekali.  
   *Solusi*: Selalu tempatkan pod/VM k6 di cluster atau node pool terisolasi yang terpisah dari *System Under Test*.
2. **Menggunakan 1 `user_id` atau 1 `Idempotency-Key` yang Sama untuk Ribuan VU**:
   Jika seluruh VU memakai akun yang sama, Redis Rate Limiter (`ratelimit:user:{user_id}`) atau cache idempotensi langsung memblokir/menyajikan respons cached untuk 99,9% trafik sehingga jalur tulis PostgreSQL sebenarnya tidak pernah teruji!  
   *Solusi*: Gunakan indeks unik per VU/iterasi (dan `K6_INSTANCE_ID` pada mode terdistribusi) agar setiap simulasi mencerminkan populasi pembeli yang realistis.
3. **Menyalahartikan `409 Conflict` & `429 Too Many Requests` Sebagai Kegagalan Sistem**:
   Pada penjualan 5.000 tiket untuk 100.000 user, mayoritas request memang **harus** menerima `409` atau `429`. Jika `http_req_failed` tidak dikonfigurasi dengan `http.setResponseCallback`, seluruh uji beban akan tampak "gagal 95%".  
   *Solusi*: Pisahkan metrik *expected business rejection* (`409`/`429`) dari error infrastruktur sejati (`status === 0` / `5xx`).
4. **Lupa Me-Reset Data & Cache Sebelum Setiap Putaran Pengujian**:
   Menjalankan uji beban putaran kedua tanpa mereset `available_stock`, Redis `stock:tier:*`, `queue:waiting:*`, dan tabel `seats` akan membuat seluruh request langsung menerima `409 Sold Out` dalam 1 ms dari Redis—menghasilkan ilusi throughput super tinggi.  
   *Solusi*: Buat skrip *seeding & reset* otomatis sebelum setiap run (PostgreSQL + Redis flush terarah untuk `event_id` uji) dan pastikan jumlah stok awal tercatat.
5. **Mengabaikan Masalah Coordinated Omission**:
   Menguji *flash sale* hanya dengan `ramping-vus` menyembunyikan lonjakan antrean saat server melambat karena pengguna nyata tidak menunggu pengguna lain selesai sebelum mengklik tombol "Beli".  
   *Solusi*: Kombinasikan `ramping-vus` dengan `constant-arrival-rate` (*open model*) dan pantau metrik `dropped_iterations`.
6. **Tidak Memverifikasi Integritas Data Setelah Uji Beban Selesai**:
   Lolos threshold latensi tidak membuktikan sistem bebas *overselling* atau *double charge*.  
   *Solusi*: Selalu jalankan audit SQL otomatis (`cmd/loadtest-verify`) tepat setelah seluruh antrean RabbitMQ selesai di-*drain*.

## 11. Rangkuman Singkat

1. **Bedakan 4 Tipe Uji Beban**: Gunakan **Load Test** untuk validasi SLO baseline, **Stress Test** untuk mencari *breaking point*, **Spike Test** untuk simulasi `T=00:00:00`, dan **Soak Test** untuk mendeteksi *memory/goroutine/connection leak* jangka panjang.
2. **Ukur Throughput Bisnis & Anatomi Latensi Bersamaan**: Raw HTTP RPS dapat menipu jika didominasi `429`/`500`; pantau `successful_reservations/sec` bersama `P50/P95/P99`, `conn_setup_ms`, dan `TTFB`, serta gunakan `constant-arrival-rate` untuk menghindari *Coordinated Omission*.
3. **Eksekusi Bertahap & Terdistribusi untuk 100k VU**: Mulai dari 1.000 VU (single-node baseline), naik ke 10.000 VU (spike + open model), dan gunakan **k6 Operator terdistribusi di Kubernetes** untuk 100.000 VU karena satu mesin dibatasi ~28k–60k *ephemeral ports*, `ulimit -n`, RAM, dan 1 IP sumber.
4. **Eliminasi Bottleneck Secara Sistematis dari Hulu ke Hilir**: Selalu periksa kesehatan Load Generator terlebih dahulu sebelum menyalahkan Nginx, Go GC/CPU, Redis single-thread, RabbitMQ consumer lag, atau PgBouncer/PostgreSQL—dan ukur hasil riil di staging Anda sendiri tanpa pernah mengandalkan angka asumsi.
5. **Wajib Tutup dengan Verifikasi Integritas Data Otomatis**: Setiap uji beban baru dinyatakan lulus jika audit PostgreSQL memastikan `available_stock >= 0`, `SUM(paid qty) <= total_stock`, konservasi stok utuh, `0` duplikasi `seat_id` terbayar, dan `0` pembayaran ganda per order.
6. **Poin Penting Interview (*Interview Takeaway*)**: Jika ditanya *"Bagaimana cara memvalidasi sistem ticketing Anda sanggup menangani 100.000 user memperebutkan 5.000 tiket sebelum hari-H?"*, jelaskan pendekatan **uji beban bertahap berbasis k6** (1k baseline -> 10k spike dengan `constant-arrival-rate` -> distributed k6 Operator multi-node agar lolos batas *ephemeral port*), pemisahan metrik **409/429 yang sehat vs 5xx**, korelasi **k6 + Grafana per lapisan**, serta **automated SQL data-integrity gate** pasca-tes untuk membuktikan nol *overselling*.

---

**Navigasi Handbook:**
- Sebelumnya: [Bab 12 — Monitoring & Observability](../12-monitoring-and-observability/README.md)
- Daftar Isi: [High-Throughput Ticketing Handbook Roadmap](../README.md)
- Selanjutnya: [Bab 14 — Production System Design Case Study](../14-production-system-design/README.md)
