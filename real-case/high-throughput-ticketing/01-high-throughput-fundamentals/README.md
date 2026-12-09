# 01. Introduction to High-Throughput Systems

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada pukul 10:00:00 WIB, sebuah platform penjualan tiket konser membuka penjualan **5.000 tiket** (gabungan kategori *General Admission* dan kursi bernomor VIP) secara serentak untuk **100.000 pengguna aktif bersamaan (*concurrent users*)** yang sudah menunggu di halaman *countdown*.

Lima menit sebelumnya (pukul 09:55), trafik sistem masih terlihat normal dengan sekitar 3.000–5.000 *request per second* (RPS) yang didominasi permintaan baca halaman acara. Tepat detik pukul 10:00:00, tombol **"Pesan Tiket"** aktif di 100.000 layar secara bersamaan. Dalam jendela 2 detik, lonjakan trafik langsung menembus **50.000 RPS**—lebih dari 10 kali lipat beban normal—dan ribuan permintaan *write* langsung menghantam baris yang sama di tabel PostgreSQL `ticket_tiers`.

Pada backend CRUD konvensional yang dirancang tanpa pendekatan *high-throughput*, kegagalan berantai langsung terjadi dalam hitungan detik:
- **Latensi P99 melonjak dari 35ms menjadi > 12 detik** akibat antrean panjang pada *database connection pool* dan *row lock*.
- **Connection pool PostgreSQL habis** (300 koneksi aktif langsung penuh) karena setiap request menahan transaksi terlalu lama saat menunggu antrean kunci.
- **Retry storm dari frontend**: pengguna menekan tombol berulang kali dan browser melakukan *retry* saat timeout, menggandakan beban RPS dari 50.000 menjadi > 90.000 RPS hingga seluruh pod backend mengalami *Out-Of-Memory (OOM)* atau *502/504 Gateway Timeout*.

**Solusi dengan Fondasi High-Throughput Systems:**
Sebelum menulis satu baris kode fitur *flash sale* atau memasang Redis/RabbitMQ, engineer harus memahami hubungan matematis antara **throughput, concurrency, parallelism, latency (P50/P95/P99), Little's Law, dan bottleneck sumber daya**. Dengan perhitungan kapasitas (*capacity planning*) dan pembatasan konkurensi (*bounded concurrency / load shedding*) sejak awal, sistem mampu melayani 50.000 RPS secara stabil tanpa meruntuhkan PostgreSQL.

---

## 2. Apa Itu dan Buat Apa?

**High-throughput backend** adalah sistem server yang dirancang untuk memproses ribuan hingga ratusan ribu permintaan atau transaksi per detik secara stabil, dengan latensi ujung-ke-ujung (*end-to-end latency*) yang tetap terkendali serta konsistensi data yang terjaga meski berada di bawah lonjakan trafik ekstrem.

Untuk merancang sistem seperti ini secara akurat, ada lima konsep fundamental yang sering tertukar di praktik sehari-hari tetapi memiliki makna teknis yang sangat berbeda:

### 1. Throughput vs Concurrency vs Parallelism vs Latency

| Konsep | Definisi Teknis | Satuan Umum | Analogi Gerbang Tiket Stadion |
| :--- | :--- | :--- | :--- |
| **Throughput** | Jumlah pekerjaan/request yang berhasil diselesaikan sistem per satuan waktu | RPS (Requests/sec), TPS (Transactions/sec), ops/sec | Berapa banyak penonton yang selesai diperiksa tiketnya setiap menit |
| **Concurrency** | Kemampuan sistem mengelola banyak tugas yang *in-flight* (sedang berjalan tumpang-tindih) dalam satu rentang waktu | Jumlah *in-flight requests* / *goroutines* | Satu petugas gerbang memeriksa tiket Penonton A sambil menunggu Penonton B membuka QR code (bergantian tanpa memblokir) |
| **Parallelism** | Eksekusi beberapa tugas secara fisik bersamaan tepat pada detik yang sama di beberapa CPU core | Jumlah CPU cores / OS threads aktif paralel | 8 gerbang stadion terbuka bersamaan dengan 8 petugas yang masing-masing memeriksa 1 penonton di detik yang sama |
| **Latency** | Durasi waktu yang dibutuhkan untuk menyelesaikan **satu** request dari dikirim klien hingga respons diterima | Milidetik (`ms`) atau mikrodetik (`us`) | Lama waktu tunggu + pemeriksaan untuk 1 penonton dari masuk antrean hingga lolos gerbang |

Catatan penting: **Concurrency adalah tentang struktur (*dealing with lots of things at once*)**, sedangkan **Parallelism adalah tentang eksekusi fisik (*doing lots of things at once*)**. Pada Golang, runtime dapat menjalankan 10.000 *goroutine* secara *concurrent* di atas mesin 4 vCPU, sementara secara fisik maksimal 4 instruksi CPU dieksekusi secara *parallel* pada satu siklus clock.

### 2. Mengapa Rata-rata Latensi Menipu (P50, P95, P99 Tail Latency)

Dalam sistem *high-throughput*, **average latency** menyembunyikan masalah paling berbahaya karena 1% request lambat akan tertutup oleh 99% request cepat. Engineer selalu memantau distribusi persentil (*percentiles*):

- **P50 (Median)**: 50% request selesai lebih cepat dari angka ini (pengalaman pengguna tipikal).
- **P95**: 95% request selesai di bawah angka ini; 5% paling lambat berada di atasnya.
- **P99 (*Tail Latency*)**: 99% request selesai di bawah angka ini; hanya 1% paling lambat yang melebihinya.

Pada trafik **50.000 RPS**, 1% request lambat (di atas P99) berarti ada **500 pengguna setiap detik** yang mengalami layar membeku atau timeout—angka yang sangat besar untuk bisnis penjualan tiket.

### 3. Little's Law (Hukum Dasar Kapasitas Sistem)

Hubungan matematis antara *concurrency* (`L`), *throughput* (`lambda`), dan *rata-rata latency* (`W`) dijelaskan oleh **Little's Law**:

$$L = \lambda \times W$$

Keterangan:
- `L` = rata-rata jumlah request yang sedang diproses bersamaan (*in-flight concurrency*).
- `lambda` = laju kedatangan / throughput (RPS).
- `W` = rata-rata waktu pemrosesan satu request (dalam detik).

**Contoh konkret di sistem ticketing:**
- Jika cluster backend memproses `lambda = 50.000 RPS` dengan rata-rata latensi `W = 20ms (0,02 detik)`, maka jumlah request yang sedang berada di dalam sistem pada satu momen hanyalah:
  `L = 50.000 x 0,02 = 1.000 in-flight requests`.
- Namun jika *lock contention* di PostgreSQL membuat rata-rata latensi membengkak 50 kali lipat menjadi `W = 1.000ms (1,0 detik)`, maka pada trafik RPS yang sama:
  `L = 50.000 x 1,0 = 50.000 in-flight requests`!
- Lonjakan `L` sebesar 50x ini langsung menghabiskan memori RAM, *file descriptor*, dan slot *connection pool* sampai server runtuh.

### 4. RPS (Requests Per Second) vs Concurrent Users

Kesalahan paling umum saat *capacity planning* adalah menyamakan **100.000 concurrent users** dengan **100.000 RPS**. Faktanya, satu pengguna tidak mengirim request setiap milidetik; manusia memiliki jeda berpikir (*think time*), waktu membaca halaman, dan waktu mengetik formulir.

Rumus konversi dasar:

$$\text{RPS} = \frac{\text{Concurrent Users}}{\text{Average Think Time (detik)} + \text{Average Latency (detik)}}$$

Perbandingan konkret pada **100.000 concurrent users**:

| Skenario Perilaku Pengguna | Concurrent Users | Think Time Rata-rata | Estimasi RPS | Karakteristik Beban |
| :--- | :--- | :--- | :--- | :--- |
| Browsing halaman detail konser (normal) | 100.000 | 10 detik | ~10.000 RPS | 99% Read, sangat cocok di-cache di CDN/Redis |
| Membaca peta kursi & memilih kategori | 100.000 | 5 detik | ~20.000 RPS | Read tinggi, payload JSON peta kursi |
| **Detik pembukaan *flash sale* (10:00:00)** | 100.000 | **2 detik** (klik serentak + refresh) | **~50.000 RPS** | Campuran Read (70%) & Write/Reserve (30%) |
| **Panic refresh + auto-retry saat server lambat** | 100.000 | **1 detik** | **~100.000 RPS** | Lonjakan destruktif (*retry storm*) |

### 5. Lima Bottleneck Utama pada Backend

Ketika throughput dinaikkan terus-menerus, sistem tidak pernah gagal secara merata—pasti ada **satu komponen paling sempit (*bottleneck*)** yang mencapai saturasi terlebih dahulu:

1. **CPU Bottleneck**: Pengolahan TLS handshake, serialisasi/deserialisasi JSON berukuran besar, validasi tanda tangan kriptografi (JWT/HMAC), atau hashing password (bcrypt/argon2) yang memakan 100% CPU core sehingga *goroutine scheduler* tertunda (*run-queue latency*).
2. **Database Connections Bottleneck**: PostgreSQL menggunakan arsitektur *process-per-connection* (setiap koneksi memakan RAM ~5–10 MB dan memicu *context switching* OS). Membuka ribuan koneksi langsung dari puluhan pod Go tanpa connection pooler seperti [PgBouncer](../../../tools-and-technologies/pgbouncer/README.md) langsung melumpuhkan database.
3. **Network I/O Bottleneck**: Saturasi bandwidth kartu jaringan (NIC), kehabisan *ephemeral ports* TCP, tidak mengaktifkan HTTP Keep-Alive, atau panggilan sinkron ke API eksternal (misalnya Payment Gateway yang lambat 800ms) yang menahan koneksi tetap terbuka.
4. **Lock Contention Bottleneck**: Ribuan transaksi menulis ke baris yang sama di PostgreSQL (misalnya `ticket_tiers.id = 'CAT-1'`), perebutan `sync.Mutex` global di memori Go, atau *hot key* tunggal di Redis. Semua CPU bisa terlihat menganggur (utilisasi 15%), tetapi throughput mentok karena seluruh request saling menunggu kunci.
5. **Garbage Collection (GC) Bottleneck**: Pada bahasa *garbage-collected* seperti Go, alokasi objek heap yang masif pada *hot path* (misalnya membuat jutaan slice/map/string baru per detik saat parsing JSON) memicu siklus GC agresif dan *GC assist* yang menyebabkan lonjakan tajam pada latensi P99.

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Aplikasi bisnis biasa (ERP, CMS, atau dashboard internal) umumnya memiliki pola trafik **steady / diurnal**—naik perlahan mulai pukul 08:00, memuncak datar di siang hari, lalu turun di malam hari. Arsitektur CRUD standar + autoscaling berbasis CPU (yang butuh 1–3 menit untuk menyalakan pod baru) sudah cukup untuk pola tersebut.

Sebaliknya, **aplikasi ticketing memiliki pola trafik *spiky flash-sale* yang ekstrem**:

1. **Lonjakan Instan 100x–500x dalam 2 Detik**: Kubernetes Horizontal Pod Autoscaler (HPA) tidak sempat bereaksi ketika trafik melonjak dari 200 RPS menjadi 50.000 RPS pada detik 10:00:00. Infrastruktur harus dihitung kapasitasnya di muka (*capacity planning* & *pre-warming*).
2. **Rasio Kontensi Ekstrem (20:1 hingga 100:1)**: Sebanyak 100.000 pengguna memperebutkan hanya 5.000 tiket. Artinya, **95% permintaan reservasi pasti berakhir gagal (stok habis atau masuk antrean)**. Arsitektur *high-throughput* wajib menolak atau menampung 95% trafik gagal tersebut semurah mungkin di lapisan depan (Nginx/Redis/Waiting Room) agar tidak membakar sumber daya PostgreSQL.
3. **Zero Tolerance untuk Inkonsistensi Data**: Berbeda dengan jumlah *like* media sosial yang boleh *eventually consistent*, sistem ticketing tidak boleh menjual 5.001 tiket untuk kapasitas 5.000 kursi (*overselling*) dan tidak boleh menagih kartu kredit dua kali (*double charge*).
4. **Efek Domino Latensi (*Tail Latency Amplification*)**: Ketika satu komponen melambat (misalnya DB lock wait naik dari 5ms ke 500ms), Hukum Little memastikan jumlah request *in-flight* meledak 100x, memicu *cascading failure* ke seluruh pod API.

---

## 4. Cara Kerjanya (Pola Trafik & Perhitungan Kapasitas 100.000 Users -> 5.000 Tiket)

### A. Perbandingan Profil Trafik: Steady CRUD vs Spiky Flash-Sale Ticketing

```
Steady Business App (Diurnal)           Ticketing Flash Sale (10:00:00 Drop)
RPS                                     RPS
 ^                                       ^       50,000 RPS (2s burst!)
 |         .-------.                     |          |
 |       .'         '.                   |          ||
 |     .'             '.                 |          |||
 |   .'                 '.               |          ||||.
 | .'                     '.             |          |||||'.
 +----------------------------> Waktu    +----------++++++'----------> Waktu
 08:00     13:00         20:00           09:55   10:00:00  10:05
 (HPA sempat scale-out perlahan)         (HPA terlambat! Wajib pre-warm &
                                          lindungi DB dengan admission control)
```

### B. Aliran Pengurangan Beban (*Traffic Funneling*) untuk 100.000 Concurrent Users

Agar 50.000 Peak RPS tidak langsung menghantam PostgreSQL, kapasitas tiap lapisan disusun berbentuk corong (*funnel*):

```
+---------------------------------------------------------------------------+
| 100,000 Concurrent Users (Countdown 10:00:00, Think Time ~2s)             |
| --> 50,000 Peak RPS (35,000 Read RPS + 15,000 Write/Reserve RPS)          |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
| Layer 1: CDN + Nginx Edge & Rate Limiter                                  |
| - Aset statis (JS/CSS/Image) 100% di CDN (tidak menyentuh origin)         |
| - Nginx menangani TLS termination & rate limit per IP/User                |
| - Payload JSON origin ~4 KB/req --> ~1.6 Gbps (siapkan >= 5 Gbps NIC)     |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
| Layer 2: Go + Gin Stateless API Cluster (25 Pre-Warmed Pods, 4 vCPU/pod)  |
| - Kapasitas aman: 2,000 RPS/pod (batas nyaman 2,500-3,000 RPS/pod)        |
| - Little's Law: L = 2,000 RPS * 0.02s = 40 in-flight req/pod              |
| - Bounded Concurrency Semaphore menolak surplus secara fail-fast (503)    |
+---------------------------------------------------------------------------+
                        |                                 |
         (35k Read + 15k Pre-check)              (Lolos Admission Control)
                        v                                 v
+--------------------------------------+  +---------------------------------+
| Layer 3: Redis Cluster (3 Shards)    |  | Layer 4: PgBouncer + PostgreSQL |
| - Total: ~110,000 ops/sec            |  | - Admitted Write: 2,000 TPS     |
|   * Rate limit Lua: 50k ops/s        |  |   (3 query/TX = 6,000 QPS)      |
|   * Read cache: 35k ops/s            |  | - PgBouncer: 500 client conns   |
|   * Stock pre-check & queue: 25k/s   |  |   --> 60 active PG server conns |
| - Menolak 13,000/15,000 write gagal  |  | - Kapasitas DB (W=10ms):        |
|   di memori (< 1ms) sebelum ke DB!   |  |   60 / 0.01s = 6,000 TPS (3x    |
+--------------------------------------+  |   headroom aman!)               |
                                          +---------------------------------+
```

### C. Ringkasan Perhitungan Kapasitas Sistem Konkret (100.000 Users -> 5.000 Tiket)

Berikut tabel perhitungan *back-of-the-envelope* yang akan digunakan sebagai patokan arsitektur dari Bab 02 hingga Bab 14:

| Komponen / Metrik | Asumsi & Rumus Perhitungan | Estimasi Hasil | Catatan Rekayasa |
| :--- | :--- | :--- | :--- |
| **Peak Total RPS** | `100.000 concurrent users / 2s burst window` | **50.000 RPS** | 70% Read (`35.000 RPS`) + 30% Write/Reserve (`15.000 RPS`) |
| **Jumlah Pod Go/Gin** | `50.000 RPS / 2.000 RPS per pod` (spec 4 vCPU, 4 GB RAM, 30% headroom) | **25 Pods** | Wajib *pre-warmed* 15 menit sebelum 10:00:00 (jangan tunggu HPA) |
| **In-Flight Concurrency (`L`)** | Little's Law: `50.000 RPS * 0,02s` (target avg latency 20ms) | **1.000 req** (40/pod) | Pasang batas aman *in-flight* misal `150–200 req/pod` (*load shedding*) |
| **Network Bandwidth (Origin)** | `50.000 RPS * 4 KB JSON` = `200 MB/s` = `1,6 Gbps` (+15% TLS) | **~1,84 Gbps** | Sediakan kapasitas `>= 5 Gbps`; seluruh aset media wajib di CDN |
| **Redis Ops/sec** | `50k` (rate limit) + `35k` (read cache) + `25k` (waiting room & stock Lua) | **~110.000 ops/sec** | Gunakan Redis Cluster (3 shard primary + replica) agar CPU < 50% |
| **PostgreSQL Admitted QPS** | Waiting Room + Redis meloloskan `2.000` checkout/sec x `3` SQL/TX | **6.000 QPS** (`2.000 TPS`) | 86%+ write berlebih ditolak/diantrekan sebelum menyentuh PostgreSQL |
| **PostgreSQL Pool Sizing** | Server 16 vCPU NVMe -> `60` koneksi aktif DB (`W = 10ms` -> `6.000 TPS`) | **60 PG Server Conns** | `25 pods x 20 max open conns = 500` koneksi ke PgBouncer (`transaction` mode) |
| **Durasi Habis Tiket** | `5.000 tiket / ~2 tiket per order = 2.500 order sukses` pada `500–2.000 TPS` | **2–10 detik** (reservasi) | Pembayaran berlangsung asinkron dalam jendela TTL 10 menit (Bab 07) |

---

## 5. Cuplikan Logika Inti (Bounded Concurrency Guard & Telemetry Middleware di Go/Gin)

Salah satu implementasi paling langsung dari **Little's Law** di backend Golang (Gin) adalah **Bounded Concurrency Middleware (Load Shedding)** yang membatasi jumlah request *in-flight* (`L`) per pod secara deterministik sambil merekam metrik throughput (RPS) dan latensi (*P95/P99 observation*) tanpa membiarkan pod kolaps saat database melambat.

```go
package middleware

import (
	"net/http"
	"sync/atomic"
	"time"

	"github.com/gin-gonic/gin"
)

// CapacityMetrics melacak jumlah request in-flight, total selesai, dan total ditolak (load shed).
type CapacityMetrics struct {
	InFlightRequests atomic.Int64
	CompletedTotal   atomic.Int64
	RejectedTotal    atomic.Int64
	LatencySumMicros atomic.Int64
}

// CapacityGuard menerapkan batas konkurensi (L_max) berdasarkan Little's Law.
// Jika L = lambda * W melebihi kapasitas pod, request surplus ditolak cepat (HTTP 503).
type CapacityGuard struct {
	sem     chan struct{}
	maxWait time.Duration
	metrics *CapacityMetrics
}

// NewCapacityGuard menghitung batas in-flight dari target RPS dan target latensi,
// ditambah faktor burst agar fluktuasi singkat tidak langsung memicu penolakan.
func NewCapacityGuard(targetRPS int, targetLatency time.Duration, burstFactor float64, maxWait time.Duration) *CapacityGuard {
	// Little's Law: L = lambda * W
	baseConcurrency := float64(targetRPS) * targetLatency.Seconds()
	maxInFlight := int(baseConcurrency * burstFactor)
	if maxInFlight < 1 {
		maxInFlight = 1
	}

	return &CapacityGuard{
		sem:     make(chan struct{}, maxInFlight),
		maxWait: maxWait,
		metrics: &CapacityMetrics{},
	}
}

// Middleware melindungi endpoint Gin (misal POST /api/v1/events/:event_id/reservations)
// agar latensi P99 tidak meledak saat terjadi lonjakan trafik atau perlambatan DB.
func (g *CapacityGuard) Middleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		timer := time.NewTimer(g.maxWait)
		defer timer.Stop()

		// 1. Coba ambil slot concurrency (semaphore) dengan batas waktu tunggu singkat
		select {
		case g.sem <- struct{}{}:
			// Slot diperoleh; pastikan dilepas kembali setelah handler selesai
			defer func() { <-g.sem }()
		case <-timer.C:
			// Pod sedang penuh -> fail-fast (Load Shedding) agar request yang sudah masuk tetap cepat
			g.metrics.RejectedTotal.Add(1)
			c.Header("Retry-After", "2")
			c.AbortWithStatusJSON(http.StatusServiceUnavailable, gin.H{
				"error":   "server_overloaded",
				"message": "Antrean sistem sedang penuh, silakan coba beberapa detik lagi.",
			})
			return
		case <-c.Request.Context().Done():
			// Klien sudah memutus koneksi sebelum sempat diproses
			g.metrics.RejectedTotal.Add(1)
			c.AbortWithStatus(499) // Client Closed Request
			return
		}

		// 2. Catat jumlah request in-flight & mulai timer latensi
		g.metrics.InFlightRequests.Add(1)
		start := time.Now()
		defer func() {
			elapsed := time.Since(start)
			g.metrics.InFlightRequests.Add(-1)
			g.metrics.CompletedTotal.Add(1)
			g.metrics.LatencySumMicros.Add(elapsed.Microseconds())
		}()

		// 3. Eksekusi handler bisnis berikutnya
		c.Next()
	}
}

// Snapshot mengembalikan kondisi kapasitas pod saat ini untuk endpoint /health atau Prometheus.
func (g *CapacityGuard) Snapshot() map[string]any {
	completed := g.metrics.CompletedTotal.Load()
	var avgLatencyMs float64
	if completed > 0 {
		avgLatencyMs = float64(g.metrics.LatencySumMicros.Load()) / float64(completed) / 1000.0
	}

	return map[string]any{
		"max_in_flight":   cap(g.sem),
		"in_flight":       g.metrics.InFlightRequests.Load(),
		"completed_total": completed,
		"rejected_total":  g.metrics.RejectedTotal.Load(),
		"avg_latency_ms":  avgLatencyMs,
	}
}
```

Contoh pemasangan pada router Gin untuk konfigurasi per pod (`targetRPS = 2000`, `targetLatency = 20ms`, `burstFactor = 4.0` -> `maxInFlight = 160` slot):

```go
package main

import (
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"ticketing/internal/middleware"
)

func main() {
	router := gin.New()
	router.Use(gin.Recovery())

	// Little's Law per pod: 2.000 RPS * 0,02s = 40 in-flight normal.
	// Dengan burstFactor 4.0, pod membatasi maksimal 160 in-flight concurrent requests.
	guard := middleware.NewCapacityGuard(2000, 20*time.Millisecond, 4.0, 25*time.Millisecond)

	api := router.Group("/api/v1")
	api.Use(guard.Middleware())
	{
		api.POST("/events/:event_id/reservations", func(c *gin.Context) {
			// Di Bab 03-07, handler ini memanggil Redis pre-check + Reservation Service
			c.JSON(http.StatusAccepted, gin.H{"status": "reservation_accepted"})
		})
	}

	router.GET("/internal/capacity", func(c *gin.Context) {
		c.JSON(http.StatusOK, guard.Snapshot())
	})

	srv := &http.Server{
		Addr:              ":8080",
		Handler:           router,
		ReadHeaderTimeout: 2 * time.Second,
		ReadTimeout:       5 * time.Second,
		WriteTimeout:      10 * time.Second,
		IdleTimeout:       60 * time.Second,
	}
	_ = srv.ListenAndServe()
}
```

### Penjelasan Cara Kerja Kode (Langkah demi Langkah)

1. **Menghitung `maxInFlight` dari Little's Law (`NewCapacityGuard`)**:
   Dengan `targetRPS = 2000` dan `targetLatency = 20ms (0,02s)`, konkurensi normal per pod adalah `L = 2000 * 0.02 = 40`. Mengalikannya dengan `burstFactor = 4.0` menghasilkan kapasitas buffered channel `sem` sebesar `160` slot. Angka ini cukup lega untuk menyerap fluktuasi normal, tetapi cukup ketat untuk mencegah puluhan ribu goroutine menumpuk ketika PostgreSQL melambat.
2. **Akuisisi Slot Tanpa Memblokir Selamanya (`select` + `maxWait`)**:
   Setiap request masuk mencoba mengirim token ke `g.sem`. Jika 160 slot sedang terisi penuh dan tidak ada slot yang bebas dalam `25ms` (`maxWait`), middleware langsung membatalkan request dengan `HTTP 503 Service Unavailable` + header `Retry-After: 2`. Pendekatan *fail-fast* ini menjaga 160 request yang sudah masuk tetap selesai cepat alih-alih membuat 10.000 request semuanya timeout bersamaan.
3. **Deteksi Klien Putus Lebih Awal (`c.Request.Context().Done()`)**:
   Saat pengguna menutup tab atau Nginx memutus koneksi karena timeout, `select` menangkap pembatalan context sehingga slot semaphore tidak terbuang untuk memproses request yang hasilnya tidak lagi ditunggu siapa pun.
4. **Pelacakan Metrik Bebas Lock (`atomic.Int64`)**:
   Penghitung `InFlightRequests`, `CompletedTotal`, `RejectedTotal`, dan `LatencySumMicros` menggunakan operasi atomik `sync/atomic` alih-alih `sync.Mutex`. Pada 2.000–5.000 RPS per pod, menghindari global mutex di middleware mencegah *lock contention* di level CPU cache (*cache-line bouncing*).
5. **Pengaturan Timeout pada `http.Server`**:
   Di fungsi `main`, server dipasang menggunakan `http.Server` eksplisit dengan `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, dan `IdleTimeout` (bukan `router.Run()` polos). Ini melindungi pod dari *slowloris attack* dan koneksi zombie yang diam-diam menguras *file descriptor* OS.

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Perbandingan Pendekatan Desain Kapasitas

| Dimensi | Backend CRUD Standar (Unbounded) | High-Throughput Backend (Bounded & Layered) |
| :--- | :--- | :--- |
| **Perilaku Saat Beban 2x–10x** | Latensi meroket eksponensial hingga OOM / 504 total | Throughput stabil di puncak kapasitas; surplus ditolak cepat (`429`/`503`) |
| **Kompleksitas Infrastruktur** | Rendah (1 API + 1 DB) | Menengah–Tinggi (CDN, Nginx, Redis, Waiting Room, PgBouncer, Worker) |
| **Biaya Infrastruktur Awal** | Murah saat trafik rendah | Lebih tinggi karena *pre-warming* pod & cluster Redis sebelum *drop* |
| **Prediktabilitas P99 Latency** | Buruk (sangat sensitif terhadap *noisy neighbor* & GC) | Tinggi (terjaga oleh *admission control*, caching, dan *load shedding*) |

### Kelebihan
- **Stabilitas di Bawah Beban Ekstrem (*Graceful Degradation*)**: Ketika permintaan melampaui kapasitas, sistem tetap melayani porsi trafik yang valid secara cepat alih-alih lumpuh total untuk semua pengguna (*goodput* tetap tinggi).
- **Perencanaan Biaya & Skala Berbasis Data**: Dengan rumus RPS, Little's Law, dan estimasi bandwidth, tim tidak lagi menebak-nebak jumlah server ("asal tambah pod") yang sering kali justru memperparah saturasi PostgreSQL.
- **Identifikasi Bottleneck Lebih Cepat**: Memisahkan masalah CPU, DB connections, network I/O, lock contention, dan GC membuat tim tahu persis lapisan mana yang harus dioptimasi.

### Kekurangan
- **Over-Engineering Jika Salah Konteks**: Menerapkan arsitektur berlapis (Redis Cluster, PgBouncer, load shedding, pre-warming) untuk sistem bertrafik rendah menambah beban pemeliharaan tanpa manfaat bisnis yang sepadan.
- **Konfigurasi Threshold Perlu Kalibrasi Berkala**: Nilai `maxInFlight` atau ukuran connection pool yang terlalu kecil akan menolak request sah (*false rejection*), sedangkan nilai terlalu besar akan menghilangkan fungsi proteksi.
- **Menuntut Observabilitas Matang**: Tanpa metrik P99, *in-flight gauge*, dan profil DB yang akurat, perhitungan kapasitas di atas kertas bisa meleset dari realitas produksi.

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Event dengan lonjakan serentak (*synchronized traffic spikes*)**: Penjualan tiket konser/olahraga, *flash sale* e-commerce, registrasi kuota beasiswa/CPNS, atau klaim voucher terbatas.
- **Sistem dengan rasio kontensi tinggi pada sumber daya terbatas**: Ribuan pengguna memperebutkan stok/kursi/kuota yang jumlahnya jauh lebih kecil daripada jumlah peminat.
- **Layanan dengan SLA latensi ketat**: API pembayaran, *edge gateway*, atau layanan autentikasi inti di mana lonjakan P99 langsung berdampak pada hilangnya pendapatan.

### Kapan Jangan Pakai
- **Aplikasi internal atau back-office bertrafik stabil rendah (< 50 RPS)**: Sistem laporan admin, manajemen konten internal, atau CRUD standar cukup menggunakan PostgreSQL tunggal yang terindeks baik tanpa lapisan Redis/waiting room yang kompleks.
- **Tahap validasi MVP awal sebelum ada *product-market fit***: Lakukan optimasi dasar yang murah (indeks DB, `http.Server` timeout, connection pool sehat), lalu terapkan *pre-warming* dan *load shedding* kompleks saat profil trafik benar-benar membutuhkannya.
- **Menambah pod aplikasi secara membabi buta saat bottleneck ada di PostgreSQL**: Jika bottleneck berada di *row lock* atau *connection pool* DB, menambah pod Go dari 25 menjadi 100 justru mempercepat kejatuhan database (pelajari lebih lanjut di [Horizontal Scaling](../../../architecture-and-scaling/horizontal-scaling/README.md) dan [Database Concurrency Control](../../../performance-and-data/database-concurrency-control/README.md)).

---

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Untuk memantau kesehatan fondasi *high-throughput* secara *real-time* (dibahas mendalam di Bab 12 dan panduan [Prometheus](../../../monitoring-and-observability/prometheus/README.md)), dashboard utama wajib menampilkan **USE & RED Metrics** berikut:

- **`http_requests_total` by `status` & `route` (Counter -> `rate()` = RPS)**: Memisahkan *goodput* (`2xx`), penolakan terkendali (`429`/`503`), dan kegagalan sistem (`500`/`502`/`504`).
- **`http_request_duration_seconds` P50, P95, P99 (Histogram)**: Mendeteksi pelebaran *tail latency*. Jika P50 tetap 15ms tetapi P99 melonjak dari 40ms ke 1.200ms, biasanya ada *GC pause*, *lock contention*, atau sebagian shard Redis/DB melambat.
- **`http_in_flight_requests` (Gauge)**: Implementasi langsung variabel `L` dari Little's Law. Jika grafik naik vertikal sementara RPS datar, sistem sedang memasuki fase *congestion collapse*.
- **`db_pool_wait_count` & `db_pool_wait_duration_seconds` (`sql.DBStats`)**: Menunjukkan seberapa sering goroutine Go mengantre menunggu koneksi bebas dari pool—indikator awal paling jelas sebelum *timeout* massal terjadi.
- **`go_goroutines` & `go_gc_duration_seconds` (Gauge / Summary)**: Mendeteksi kebocoran goroutine (*goroutine leak*) akibat panggilan jaringan tanpa timeout serta tekanan alokasi heap terhadap Garbage Collector.
- **`container_cpu_cfs_throttled_periods_total` (Counter)**: Di Kubernetes, pod Go yang terkena *CPU limit throttling* akan mengalami lonjakan P99 drastis meskipun rata-rata CPU terlihat di bawah 70%.

---

## 9. Studi Kasus Industri Nyata

### Kegagalan "Autoscaling + Tambah Pod" Saat Penjualan 5.000 Tiket Festival Musik

- **Tantangan Rekayasa Riil (The Problem)**:
  Sebuah platform ticketing menjadwalkan penjualan 5.000 tiket *early bird* dengan estimasi 80.000–100.000 peminat serentak. Tim operasional hanya mengandalkan Kubernetes HPA (target CPU 60%, min 4 pod, max 40 pod) dan mengonfigurasi setiap pod Go dengan `SetMaxOpenConns(50)` langsung ke PostgreSQL primary (`max_connections = 300`) tanpa PgBouncer, tanpa Redis pre-check, dan tanpa batas *in-flight* per pod. Tepat pukul 10:00:00, trafik melonjak menjadi ~42.000 RPS dalam 3 detik:
  1. Empat pod awal langsung dibanjiri > 10.000 RPS/pod; latensi melonjak dari 25ms ke 9.000ms (*Little's Law explosion*).
  2. HPA baru mulai menyalakan pod baru pada detik ke-45. Saat pod bertambah dari 4 menjadi 12 pod, total permintaan koneksi ke PostgreSQL melampaui batas `300` (`12 x 50 = 600` koneksi), memicu error `pq: sorry, too many clients already`.
  3. Pengguna yang mendapat error `500` terus menekan tombol refresh, menciptakan *retry storm* yang melumpuhkan layanan selama 18 menit penuh.

- **Implementasi Solusi Industri (The Architectural Solution)**:
  1. **Pre-Warming Berbasis Capacity Math**: 20 menit sebelum *drop*, cluster Go langsung di-scale secara manual/terjadwal menjadi **25 pod** (4 vCPU/pod) dengan target aman 2.000 RPS/pod, bukan mengandalkan HPA reaktif.
  2. **PgBouncer Transaction Pooling**: Seluruh 25 pod dihubungkan ke [PgBouncer](../../../tools-and-technologies/pgbouncer/README.md) (`default_pool_size = 60` ke PostgreSQL 16 vCPU) sehingga koneksi fisik PostgreSQL selalu stabil di <= 60 meski ada 500 koneksi dari pod aplikasi.
  3. **Redis Pre-Filter + Bounded Concurrency Middleware**: Permintaan baca dilayani Redis cache, pemotongan stok awal disaring melalui atomic counter `stock:tier:{tier_id}` di Redis, dan setiap pod Go dipasang *Capacity Guard* (`maxInFlight = 160`) agar surplus request langsung mendapat `503` + `Retry-After` secara bersih.

- **Dampak & Hasil Sistem (The Engineering Outcome)**:
  - Pada gelombang penjualan berikutnya dengan **100.000+ concurrent users** (~48.000 Peak RPS), seluruh 5.000 tiket ter-reservasi bersih tanpa satu pun kejadian `too many clients already` atau OOM crash.
  - Latensi P99 untuk request yang lolos ke layanan reservasi bertahan di bawah **65ms** (turun dari > 9.000ms).
  - Utilisasi CPU PostgreSQL primary terjaga di bawah **45%** sepanjang puncak *flash sale*.

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Mengandalkan Rata-rata Latensi (*Average*) Alih-alih P95/P99**:
   Jika 99% request selesai dalam 10ms dan 1% request memakan 10 detik, rata-rata terlihat hanya ~110ms—padahal 500 pengguna per detik sedang mengalami timeout.
   *Solusi*: Selalu jadikan **P95 dan P99** sebagai acuan SLO (*Service Level Objective*) dan pemicu alert.
2. **Menyamakan Jumlah Concurrent Users dengan RPS Saat Load Testing**:
   Tim menembak server dengan 100.000 RPS konstan padahal skenario nyatanya 100.000 user dengan *think time* 2–5 detik (20.000–50.000 RPS), atau sebaliknya hanya menguji 1.000 RPS rata-rata tanpa menyimulasikan lonjakan 2 detik saat *countdown* selesai.
   *Solusi*: Selalu definisikan asumsi *think time*, rasio Read:Write, dan *burst profile* secara eksplisit (dibahas praktis dengan k6 di Bab 13).
3. **Menambah Pod Aplikasi Tanpa Mengatur Pool Database**:
   Menambah pod Go dari 10 menjadi 50 sambil mempertahankan `SetMaxOpenConns(50)` menggandakan koneksi database dari 500 menjadi 2.500, menghancurkan PostgreSQL akibat *context switching* dan *lock contention*.
   *Solusi*: Gunakan rumus pool berbasis inti CPU DB + pasang PgBouncer di mode `transaction` pooling.
4. **Mengabaikan Go `GOMAXPROCS` di Dalam Container Kubernetes**:
   Jika sebuah pod Kubernetes diberi `limits.cpu: 2`, tetapi node host memiliki 64 vCPU, runtime Go tanpa konfigurasi `GOMAXPROCS` (atau library `automaxprocs`) akan membuat 64 OS thread yang saling berebut kuota 2 CPU—memicu *CFS CPU throttling* parah dan lonjakan P99.
   *Solusi*: Sesuaikan `GOMAXPROCS` dengan CPU limit container (misalnya via `uber-go/automaxprocs` atau env `GOMAXPROCS`).
5. **Tidak Membatasi `http.Server` & `http.Client` Timeout**:
   `http.DefaultClient` di Go tidak memiliki timeout bawaan (menunggu selamanya!). Satu panggilan ke layanan eksternal yang menggantung akan mengunci goroutine secara permanen hingga memori pod habis.
   *Solusi*: Selalu set `Timeout` eksplisit pada `http.Client`, `http.Server`, serta gunakan `context.WithTimeout` pada setiap query DB dan Redis.

---

## 11. Rangkuman Singkat

1. **Pahami Empat Metrik Fondasi & Little's Law**: Bedakan dengan tegas antara **Throughput (RPS)**, **Concurrency (`L`)**, **Parallelism (CPU cores)**, dan **Latency (P50/P95/P99)**. Hukum Little (`L = lambda * W`) membuktikan bahwa kenaikan latensi akan langsung meledakkan jumlah request *in-flight* meski RPS tidak berubah.
2. **Konversikan Concurrent Users ke RPS Secara Realistis**: 100.000 concurrent users tidak otomatis berarti 100.000 RPS. Gunakan `RPS = Concurrent Users / (Think Time + Latency)` dan pisahkan profil Read RPS vs Write RPS saat *flash sale*.
3. **Kenali dan Lindungi Bottleneck Paling Sempit**: Dalam aplikasi ticketing, **PostgreSQL connection pool dan row lock contention** hampir selalu menjadi bottleneck pertama sebelum CPU Go habis. Lindungi DB dengan corong kapasitas (*CDN -> Nginx -> Go Bounded Concurrency -> Redis/Waiting Room -> PgBouncer -> PostgreSQL*).
4. **Hitung Kapasitas Sebelum Hari-H (*Pre-Warming*)**: Untuk 100.000 concurrent users memperebutkan 5.000 tiket (~50.000 Peak RPS), siapkan 25 pod Go *pre-warmed*, Redis Cluster (~110k ops/sec), PgBouncer dengan ~60 koneksi aktif PostgreSQL, serta headroom bandwidth `>= 5 Gbps`.
5. **Perspektif Interview**: Ketika pewawancara bertanya *"Bagaimana Anda memperkirakan jumlah server untuk 100.000 user saat war tiket?"*, jangan langsung menyebut angka server secara acak—mulai dengan mengonversi concurrent users ke Peak RPS lewat asumsi *think time*, pisahkan Read vs Write, terapkan Little's Law untuk menghitung *in-flight concurrency* dan kapasitas koneksi PostgreSQL, lalu jelaskan bagaimana lapisan depan (CDN/Redis/Waiting Room) memangkas beban sebelum menyentuh database.

---

### Navigasi Kurikulum
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
- Bab Selanjutnya: [02. Ticketing System Architecture](../02-ticketing-architecture/README.md)
