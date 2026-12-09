# 05. Flash Sale & Traffic Spike Handling

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada pembukaan penjualan tiket konser stadium skala nasional, **100.000 pengguna secara bersamaan mencoba membeli 5.000 tiket konser** tepat pada pukul `T=00:00:00`. Seluruh calon pembeli telah membuka halaman event sejak 10 menit sebelumnya sambil memantau *countdown timer* yang tersinkronisasi ke jam server. Begitu tombol **"Beli Tiket"** aktif, gelombang permintaan (*thundering herd*) menghantam API secara vertikal dalam hitungan detik—bukan kenaikan trafik bertahap (*linear ramp-up*).

Rasio permintaan terhadap ketersediaan adalah **20:1** (95.000 pengguna pasti tidak mendapatkan tiket), belum termasuk lonjakan dari *automated bot*, *multi-device tab*, dan aksi klik ulang (*double-click* / *retry storm*) ketika halaman terasa melambat 1–2 detik saja.

Jika seluruh 100.000 permintaan dibiarkan langsung menembus backend Go Gin menuju PostgreSQL tanpa perlindungan berlapis:
- **PostgreSQL kolaps dalam < 3 detik**: Dengan `max_connections = 200`, 99.800 permintaan langsung menumpuk pada antrean koneksi atau ditolak dengan error `too many clients already`.
- **Cascading timeout & Retry Storm**: Goroutine pada pod Go Gin tertahan menunggu koneksi DB hingga melampaui batas waktu (*timeout*), memicu HTTP `502`/`504`. Pengguna dan klien mobile langsung menekan tombol *refresh*, melipatgandakan beban dari 100.000 menjadi 300.000+ request per menit.
- **Autoscaler terlambat bereaksi**: Horizontal Pod Autoscaler (HPA) Kubernetes biasanya membutuhkan 30–90 detik untuk mendeteksi lonjakan CPU dan mem-boot pod baru—padahal 5.000 tiket konser sudah habis atau sistem sudah mati total dalam 10 detik pertama.

**Solusi Rekayasa:**
Menerapkan **strategi penyaringan corong berlapis (*multi-layer funnel filtering*)**—mulai dari CDN/Edge, Nginx Load Balancer, Distributed Rate Limiter, Virtual Waiting Room dengan Admission Control, Redis Stock Pre-Check, hingga RabbitMQ Bounded Queue dan PgBouncer—sehingga **PostgreSQL tidak pernah menerima 100.000 request secara langsung**, melainkan hanya aliran transaksi tulis yang terukur dan sesuai kapasitasnya.

## 2. Apa Itu dan Buat Apa?

**Flash Sale & Traffic Spike Handling** adalah serangkaian pola arsitektur manajemen trafik untuk menyerap lonjakan permintaan ekstrem yang terjadi secara mendadak (*bursty step-function load*) dan mengonversinya menjadi aliran kerja stabil yang aman bagi lapisan penyimpanan (*downstream protection*).

Komponen inti yang saling melengkapi dalam arsitektur penanganan *flash sale* tiket konser:

1. **Anatomi Traffic Spike (*Thundering Herd*)**:
   Pada *flash sale* terjadwal (`T=00:00:00`), trafik melompat dari ratusan RPS menjadi puluhan ribu RPS dalam < 1 detik. Berbeda dari trafik harian yang naik perlahan, pola *step-function* ini menghancurkan sistem yang hanya mengandalkan autoscaling reaktif.
2. **Load Balancing ([Nginx](../../../tools-and-technologies/nginx/README.md))**:
   Mendistribusikan koneksi masuk ke puluhan pod Go Gin secara merata menggunakan algoritma `least_conn` (mengirim request ke pod dengan koneksi aktif paling sedikit) dan `keepalive` untuk memangkas biaya *TCP/TLS handshake* berulang.
3. **Rate Limiting ([Rate Limiting](../../../traffic-and-edge/rate-limiting/README.md) — Token Bucket vs Leaky Bucket)**:
   Membatasi laju permintaan per IP di edge dan per akun (`ratelimit:user:{user_id}`) di lapisan aplikasi agar satu pengguna atau bot tidak dapat membanjiri API dengan ratusan klik per detik.
4. **Virtual Waiting Room (Antrean Virtual)**:
   Menampung lonjakan 100.000 pengguna di struktur data memori cepat Redis Sorted Set (`queue:waiting:{event_id}`) berdasarkan urutan kedatangan (*FIFO fairness*). Pengguna memantau posisi antrean melalui *jittered polling* atau *Server-Sent Events (SSE)* tanpa menyentuh database.
5. **Request Throttling & Admission Control**:
   Gerbang kendali yang hanya meloloskan kapasitas terkendali—misalnya **1.500–2.000 pengguna aktif** pada satu waktu—ke halaman checkout menggunakan **admission token bertanda tangan kriptografis (JWT/HMAC)** berdurasi singkat.
6. **Horizontal Scaling (Stateless Go Gin Pods + HPA)**:
   Menjalankan pod aplikasi secara 100% *stateless* (tanpa menyimpan sesi atau counter rate limit di memori lokal) agar jumlah pod dapat di-*pre-scale* sebelum `T=00:00:00` dan di-skalakan otomatis oleh Kubernetes HPA untuk ekor trafik.
7. **Database Connection Pooling (Go `sql.DB` + [PgBouncer](../../../tools-and-technologies/pgbouncer/README.md))**:
   Membatasi koneksi per pod via `SetMaxOpenConns` di Go dan melakukan *multiplexing* ratusan koneksi logis aplikasi menjadi 100–200 koneksi fisik PostgreSQL menggunakan **PgBouncer `transaction` pooling**.
8. **Backpressure & Load Shedding**:
   Mekanisme pertahanan saat kapasitas terlampaui: membatasi panjang antrean (*bounded queue*), langsung menolak beban berlebih (*fail-fast*) dengan HTTP `429 Too Many Requests` atau `503 Service Unavailable` disertai header `Retry-After`, serta mematikan fitur non-kritis (*load shedding*) demi menyelamatkan jalur checkout inti.

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Tanpa disiplin pengendalian trafik berlapis pada skenario 100.000 user vs 5.000 tiket:

1. **PostgreSQL Tidak Dirancang untuk 100.000 Koneksi Konkuren**:
   Setiap koneksi fisik PostgreSQL menjalankan proses OS terpisah (~5–10 MB RAM plus beban *context switching* dan *lock contention*). Membuka ribuan koneksi serentak justru menurunkan throughput total (*thrashing*) hingga mendekati nol.
2. **Menjaga Keadilan (*Fairness*) dan Pengalaman Pengguna**:
   Tanpa *Virtual Waiting Room*, pengguna yang berhasil masuk bukan yang datang paling awal, melainkan yang paling agresif melakukan spam klik atau memakai skrip bot. Waiting room mengubah error `504 Gateway Timeout` yang membuat frustrasi menjadi nomor antrean yang transparan dan prediktif.
3. **Mencegah Efek Domino (*Cascading Failure*)**:
   Ketika satu komponen melambat, *backpressure* (`429`/`503` + `Retry-After`) memutus rantai penumpukan goroutine di Go Gin dan mencegah antrean RabbitMQ atau RAM server meledak (*Out of Memory*).
4. **Efisiensi Biaya Infrastruktur**:
   Menyediakan database PostgreSQL yang sanggup menahan 100.000 query langsung tidak realistis secara arsitektural maupun finansial. Menyaring 98% trafik di CDN, Nginx, dan Redis jauh lebih murah—ribuan kali lipat lebih ringan per request dibanding transaksi ACID di disk.

## 4. Cara Kerjanya

### A. Diagram Alur Corong Berlapis (*Multi-Layer Flash Sale Funnel*)

Prinsip utamanya adalah **penyusutan trafik progresif** pada setiap lapisan sehingga PostgreSQL hanya memproses fraksi kecil transaksi yang benar-benar layak:

```
================================================================================
T = 00:00:00  |  100.000 CONCURRENT USERS  -->  5.000 CONCERT TICKETS
================================================================================
                                    |
                                    v
+------------------------------------------------------------------------------+
| LAYER 1: CDN & Edge Caching                                                  |
| - Melayani halaman event statis, gambar panggung, JS/CSS, & metadata event   |
| - Menyerap ~100% trafik read statis sebelum menyentuh origin server          |
+------------------------------------------------------------------------------+
                                    |  (API calls & klik "Beli Tiket")
                                    v
+------------------------------------------------------------------------------+
| LAYER 2: Nginx Load Balancer & Edge Protection                               |
| - TLS termination, HTTP/2, upstream least_conn + keepalive ke 30 pod Go Gin  |
| - Edge IP Rate Limit (Leaky Bucket) & Conn Limit -> blokir bot/scraper       |
| - Tolak cepat: HTTP 429 / 503 + Retry-After                                  |
+------------------------------------------------------------------------------+
                                    |  (~80.000 - 90.000 user manusia valid)
                                    v
+------------------------------------------------------------------------------+
| LAYER 3: Distributed Rate Limiter (Go Gin Middleware + Redis Lua)            |
| - Key: ratelimit:user:{user_id} (Token Bucket: burst kecil, refill stabil)   |
| - Mencegah spam klik berulang dari 1 akun (tolak cepat HTTP 429)             |
+------------------------------------------------------------------------------+
                                    |  (1 request masuk antrean per user)
                                    v
+------------------------------------------------------------------------------+
| LAYER 4: Virtual Waiting Room & Admission Control (Redis Sorted Set)         |
| - ZADD NX queue:waiting:{event_id} <timestamp_ms> <user_id>                  |
| - Polling ber-jitter / SSE untuk cek posisi (ZRANK) tanpa menyentuh DB       |
| - ADMISSION CAP: Hanya meloloskan 1.500 - 2.000 user aktif ke checkout!      |
| - User yang lolos diberi signed HMAC/JWT admission token (TTL 10 menit)      |
+------------------------------------------------------------------------------+
                                    |  (Maksimal 1.500 - 2.000 active buyers)
                                    v
+------------------------------------------------------------------------------+
| LAYER 5: Redis Atomic Stock Pre-Check (Fast-Path Filter)                     |
| - Key: stock:tier:{tier_id} (atomic Lua DECRBY jika stok >= qty)             |
| - Begitu stok 0 -> langsung balas HTTP 409 Sold Out di memori (< 1ms)        |
+------------------------------------------------------------------------------+
                                    |  (<= 5.000 permintaan reservasi valid)
                                    v
+------------------------------------------------------------------------------+
| LAYER 6: RabbitMQ Bounded Queue & Go Worker Pool (Backpressure)              |
| - Queue berbatas (x-max-length) meratakan laju tulis (load leveling)         |
| - Worker mengambil pesan secara terkendali (prefetch count terukur)          |
+------------------------------------------------------------------------------+
                                    |  (Laju tulis stabil, mis. 300-500 TPS)
                                    v
+------------------------------------------------------------------------------+
| LAYER 7: PgBouncer (Transaction Pooling) --> PostgreSQL Primary              |
| - Go sql.DB SetMaxOpenConns(20) x 30 pod = 600 koneksi logis                 |
| - PgBouncer multiplex --> 150 koneksi fisik PostgreSQL                       |
| - Atomic UPDATE ticket_tiers + INSERT reservations (ACID source of truth)    |
+------------------------------------------------------------------------------+
```

### B. Perbandingan Mekanisme Rate Limiting: Token Bucket vs Leaky Bucket

Dua algoritma ini paling sering dipadukan secara komplementer di sistem ticketing:

```
1. TOKEN BUCKET (Dipakai di Redis Lua: ratelimit:user:{user_id})
   +-------------------+
   | Refill: 2 tok/det |---> [ o o o o o ] (Kapasitas burst = 5 token)
   +-------------------+          |
                                  v
   Request datang --> Ambil 1 token. Jika token tersedia: LOLOS (boleh burst!)
                      Jika ember kosong: TOLAK CEPAT (HTTP 429 + Retry-After)

2. LEAKY BUCKET (Dipakai di Nginx limit_req & Queue Shaping)
   Request datang (bursty) ---> \   o o o   / (Antrean berkapasitas terbatas;
                                 \   o o   /   jika meluap -> DROP / HTTP 429)
                                  \__ o __/
                                      |
                                      v (Menetes konstan: tepat 10 req/detik)
                              Upstream / Downstream
```

| Dimensi | Token Bucket | Leaky Bucket |
| :--- | :--- | :--- |
| **Perilaku terhadap Burst** | **Mengizinkan burst terbatas** sebesar kapasitas ember selama token masih ada | **Meratakan (*smoothing*) output** menjadi laju konstan; burst diantrekan atau langsung di-*drop* |
| **Laju Keluaran (Output Rate)** | Bisa melonjak sesaat lalu kembali ke laju refill rata-rata | Selalu konstan dan sangat prediktif untuk melindungi downstream |
| **Efisiensi Memori di Redis** | Sangat hemat: cukup simpan 2 angka (`tokens`, `last_refill_ms`) per user | Membutuhkan pelacakan antrean/waktu tetesan per bucket |
| **Cocok Digunakan di Lapisan** | **Per-user API Rate Limiter** (`ratelimit:user:{user_id}`) karena user wajar memuat 3–5 request paralel saat membuka halaman checkout | **Nginx Edge (`limit_req`) & Worker Consumer** untuk memastikan aliran ke backend/DB tetap mulus tanpa lonjakan tajam |

### C. Siklus Virtual Waiting Room & Admission Token

1. **Masuk Antrean (`T=00:00:00`)**: User memanggil `POST /api/v1/events/{event_id}/queue/join`. Server mengeksekusi `ZADD queue:waiting:{event_id} NX <now_ms> <user_id>`. Flag `NX` memastikan user yang menekan tombol berkali-kali tetap mempertahankan skor waktu kedatangan awalnya.
2. **Pemantauan Posisi**: Klien menerima nomor posisi via `ZRANK` melalui **SSE** (satu koneksi satu arah yang ringan) atau **polling dengan jitter** (misalnya setiap `5s + random(0..2s)` agar tidak tercipta *synchronized polling wave*).
3. **Promosi Bertahap (*Admission Control*)**: Worker/scheduler admission memeriksa kapasitas sesi checkout aktif (`queue:active:{event_id}`, batas 1.500–2.000 user). Setiap kali ada slot kosong (karena user selesai membayar atau TTL 10 menit habis), sejumlah `N` user terdepan dipindahkan dari `queue:waiting:{event_id}` ke `queue:active:{event_id}` menggunakan `ZPOPMIN`.
4. **Penerbitan Admission Token**: User yang dipromosikan menerima token bertanda tangan **HMAC-SHA256 / JWT** berumur 10 menit. Tanpa token valid ini pada header `X-Admission-Token`, endpoint `POST /api/v1/reservations` langsung menolak request dengan `403`/`429` sebelum menyentuh Redis stok atau database.

## 5. Cuplikan Logika Inti

### 5.1. Konfigurasi Nginx: Load Balancer (`least_conn` + `keepalive`) & Edge Rate Limiting

Konfigurasi di bawah ini bertindak sebagai garda depan untuk 30 pod Go Gin yang sudah di-*pre-warm* sebelum penjualan dimulai:

```nginx
http {
    # 1. Definisi zona Rate Limit (Leaky Bucket) & Connection Limit per IP di shared memory
    limit_req_zone  $binary_remote_addr zone=checkout_ip:50m rate=10r/s;
    limit_req_zone  $binary_remote_addr zone=queue_poll_ip:50m rate=2r/s;
    limit_conn_zone $binary_remote_addr zone=conn_per_ip:20m;

    # 2. Upstream pool Go Gin pods dengan least_conn dan persistent keepalive
    upstream ticketing_api {
        least_conn;

        server go-api-1.internal:8080 max_fails=3 fail_timeout=10s;
        server go-api-2.internal:8080 max_fails=3 fail_timeout=10s;
        server go-api-3.internal:8080 max_fails=3 fail_timeout=10s;
        # Di Kubernetes, diarahkan ke headless service / Ingress endpoint slice (mis. 30 pods)

        keepalive 256;
        keepalive_requests 10000;
        keepalive_timeout 60s;
    }

    server {
        listen 443 ssl http2;
        server_name tickets.example.com;

        # Batasi koneksi TCP serentak per IP untuk menahan bot agresif
        limit_conn conn_per_ip 20;
        limit_conn_status 429;

        # 3. Jalur kritis Checkout / Reservasi: fail-fast & timeout ketat
        location /api/v1/reservations {
            limit_req zone=checkout_ip burst=20 nodelay;
            limit_req_status 429;

            proxy_pass http://ticketing_api;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            proxy_connect_timeout 2s;
            proxy_send_timeout    3s;
            proxy_read_timeout    5s;

            # Hindari retry otomatis pada POST mutasi agar tidak memicu duplikasi beban
            proxy_next_upstream error timeout;
            proxy_next_upstream_tries 2;

            error_page 429 503 = @throttled_response;
        }

        # 4. Jalur SSE Waiting Room: matikan buffering agar update posisi real-time
        location /api/v1/events/ {
            limit_req zone=queue_poll_ip burst=5 nodelay;
            limit_req_status 429;

            proxy_pass http://ticketing_api;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_buffering off;
            proxy_cache off;
            proxy_read_timeout 300s;

            error_page 429 503 = @throttled_response;
        }

        # 5. Respon Backpressure standar dengan header Retry-After
        location @throttled_response {
            default_type application/json;
            add_header Retry-After 3 always;
            return 429 '{"error":"traffic_throttled","message":"Sistem sedang padat, silakan coba lagi dalam beberapa detik."}';
        }
    }
}
```

#### Cara Kerja Konfigurasi Nginx di Atas:
1. **`limit_req_zone` (`checkout_ip` & `queue_poll_ip`)**: Mengalokasikan 50 MB *shared memory* untuk melacak IP secara efisien (`$binary_remote_addr` hanya memakai 4 byte untuk IPv4). Nginx menerapkan varian *Leaky Bucket*; opsi `burst=20 nodelay` mengizinkan lonjakan singkat hingga 20 request lalu langsung mengembalikan HTTP `429` bagi request berlebih tanpa menahannya di memori Nginx.
2. **`upstream ticketing_api` dengan `least_conn` + `keepalive 256`**: Algoritma `least_conn` lebih unggul dari *round-robin* saat flash sale karena request checkout memiliki latensi bervariasi—pod yang sedang sibuk tidak akan terus dikirimi trafik baru. Direktif `keepalive 256` ditambah `proxy_http_version 1.1` dan `proxy_set_header Connection ""` menjaga koneksi TCP tetap terbuka ke pod Go Gin sehingga tidak terjadi *ephemeral port exhaustion*.
3. **Timeout ketat (`proxy_connect_timeout 2s`, `proxy_read_timeout 5s`)**: Memastikan koneksi lambat segera diputus (*fail-fast*) alih-alih menggantung puluhan ribu worker connection di Nginx.
4. **Blok SSE (`proxy_buffering off`)**: Untuk endpoint streaming status antrean, buffering dimatikan agar setiap pembaruan posisi dari Go langsung terkirim ke browser pengguna.
5. **Named location `@throttled_response`**: Mengembalikan payload JSON ringkas disertai header `Retry-After: 3` sehingga klien frontend tahu kapan aman mencoba ulang tanpa memicu *retry storm*.

---

### 5.2. Go Gin Middleware: Distributed Token Bucket (Redis Lua Script)

Di belakang Nginx, setiap pengguna terautentikasi dibatasi secara akurat lintas 30 pod Go Gin menggunakan key kanonik `ratelimit:user:{user_id}` dengan Lua Script atomik di Redis:

```go
package middleware

import (
	"context"
	"fmt"
	"math"
	"net/http"
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/redis/go-redis/v9"
)

// tokenBucketLua mengeksekusi refill dan pemotongan token secara atomik di server Redis.
// Menggunakan redis.call("TIME") agar bebas dari perbedaan jam (clock skew) antar pod Go.
var tokenBucketLua = redis.NewScript(`
local key        = KEYS[1]
local capacity   = tonumber(ARGV[1])
local refillRate = tonumber(ARGV[2]) -- token per detik
local requested  = tonumber(ARGV[3])

local redisTime = redis.call("TIME")
local nowMs     = (tonumber(redisTime[1]) * 1000) + math.floor(tonumber(redisTime[2]) / 1000)

local bucket = redis.call("HMGET", key, "tokens", "last_refill_ms")
local tokens = tonumber(bucket[1])
local lastMs = tonumber(bucket[2])

if tokens == nil or lastMs == nil then
    tokens = capacity
    lastMs = nowMs
else
    local elapsedSec = math.max(0, (nowMs - lastMs) / 1000.0)
    tokens = math.min(capacity, tokens + (elapsedSec * refillRate))
    lastMs = nowMs
end

local allowed = 0
local retryAfterMs = 0

if tokens >= requested then
    tokens = tokens - requested
    allowed = 1
else
    local deficit = requested - tokens
    retryAfterMs = math.ceil((deficit / refillRate) * 1000)
end

-- Simpan state terbaru dengan TTL otomatis agar key user idle tidak menumpuk di RAM
local ttlMs = math.max(60000, math.ceil((capacity / refillRate) * 2000))
redis.call("HSET", key, "tokens", tostring(tokens), "last_refill_ms", tostring(lastMs))
redis.call("PEXPIRE", key, ttlMs)

return {allowed, math.floor(tokens), retryAfterMs}
`)

// TokenBucketLimiter membuat Gin middleware berbasis Redis Token Bucket per user_id.
func TokenBucketLimiter(rdb *redis.Client, capacity float64, refillPerSec float64) gin.HandlerFunc {
	return func(c *gin.Context) {
		userID := c.GetString("user_id")
		if userID == "" {
			c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "unauthorized"})
			return
		}

		// Timeout ketat agar gangguan Redis tidak menyandera goroutine Gin
		ctx, cancel := context.WithTimeout(c.Request.Context(), 150*time.Millisecond)
		defer cancel()

		key := fmt.Sprintf("ratelimit:user:%s", userID)
		res, err := tokenBucketLua.Run(ctx, rdb, []string{key}, capacity, refillPerSec, 1).Int64Slice()
		if err != nil {
			// Fail-closed (backpressure) pada jalur tulis flash sale untuk melindungi PostgreSQL
			c.Header("Retry-After", "2")
			c.AbortWithStatusJSON(http.StatusServiceUnavailable, gin.H{
				"error":   "rate_limiter_unavailable",
				"message": "Layanan antrean sedang sibuk, silakan coba beberapa detik lagi.",
			})
			return
		}

		allowed, remaining, retryAfterMs := res[0], res[1], res[2]
		c.Header("X-RateLimit-Remaining", strconv.FormatInt(remaining, 10))

		if allowed == 0 {
			retryAfterSec := int(math.Ceil(float64(retryAfterMs) / 1000.0))
			if retryAfterSec < 1 {
				retryAfterSec = 1
			}
			c.Header("Retry-After", strconv.Itoa(retryAfterSec))
			c.AbortWithStatusJSON(http.StatusTooManyRequests, gin.H{
				"error":       "rate_limit_exceeded",
				"retry_after": retryAfterSec,
			})
			return
		}

		c.Next()
	}
}
```

#### Cara Kerja Kode Token Bucket Middleware:
1. **Eksekusi Atomik Single-Threaded di Redis (`tokenBucketLua`)**: Seluruh siklus baca saldo token, hitung penambahan token sejak permintaan terakhir, kurangi 1 token, dan perbarui TTL berjalan dalam satu skrip Lua tanpa *race condition* meskipun 1 akun mengirim 20 request paralel ke 10 pod Go berbeda.
2. **Bebas *Clock Skew* (`redis.call("TIME")`)**: Alih-alih mengirim jam lokal dari masing-masing pod Go yang bisa meleset beberapa puluh milidetik, waktu diambil langsung dari server Redis.
3. **Pembersihan Memori Otomatis (`PEXPIRE`)**: Setelah user berhenti mengakses API, key `ratelimit:user:{user_id}` otomatis kadaluarsa sehingga 100.000 user flash sale tidak meninggalkan sampah memori permanen di Redis.
4. **Kebijakan *Fail-Closed* Ber-Backpressure**: Jika Redis mengalami timeout (> 150ms), middleware langsung mengembalikan HTTP `503 Service Unavailable` dengan `Retry-After: 2`. Pada jalur checkout *flash sale*, memilih *fail-closed* mencegah 100.000 request meluncur tanpa rem langsung menghantam PostgreSQL.
5. **Header Standar (`Retry-After` & `X-RateLimit-Remaining`)**: Memberi sinyal eksplisit kepada aplikasi frontend/mobile berapa detik harus menunggu sebelum mengizinkan tombol ditekan lagi.

---

### 5.3. Waiting Room (`queue:waiting:{event_id}`), Admission Control (HMAC Token), Stock Pre-Check, & DB Pooling

Bagian ini mengimplementasikan gerbang antrean virtual yang membatasi hanya **1.500 user aktif** pada satu waktu di halaman checkout, memverifikasi token admission secara kriptografis, melakukan *pre-check* stok di `stock:tier:{tier_id}`, serta mengonfigurasi *connection pooling* Go + PgBouncer:

```go
package waitingroom

import (
	"context"
	"crypto/hmac"
	"crypto/sha256"
	"database/sql"
	"encoding/base64"
	"errors"
	"fmt"
	"net/http"
	"strconv"
	"strings"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/redis/go-redis/v9"
)

const (
	MaxActiveCheckoutUsers = 1500            // Batas admission: maks 1.500 user aktif di checkout
	AdmissionWindowTTL     = 10 * time.Minute // Sesuai TTL reservasi 10 menit
)

type Service struct {
	rdb        *redis.Client
	hmacSecret []byte
}

func NewService(rdb *redis.Client, secret string) *Service {
	return &Service{rdb: rdb, hmacSecret: []byte(secret)}
}

// 1. JoinWaitingRoom mendaftarkan user ke Redis Sorted Set tanpa menimpa posisi jika sudah antre (NX).
func (s *Service) JoinWaitingRoom(ctx context.Context, eventID, userID string) (rank int64, total int64, err error) {
	queueKey := fmt.Sprintf("queue:waiting:%s", eventID)
	score := float64(time.Now().UnixMilli())

	// ZADD NX: klik ulang tidak mengubah timestamp kedatangan asli user
	if err = s.rdb.ZAddArgs(ctx, queueKey, redis.ZAddArgs{
		NX:      true,
		Members: []redis.Z{{Score: score, Member: userID}},
	}).Err(); err != nil {
		return 0, 0, fmt.Errorf("gagal masuk antrean: %w", err)
	}

	rank, err = s.rdb.ZRank(ctx, queueKey, userID).Result()
	if err != nil {
		return 0, 0, fmt.Errorf("gagal membaca posisi antrean: %w", err)
	}
	total, err = s.rdb.ZCard(ctx, queueKey).Result()
	return rank + 1, total, err
}

// 2. PromoteBatch dijalankan periodik oleh background admission controller (mis. tiap 1 detik).
// Memindahkan user dari waiting room ke active checkout sesuai slot tersisa (<= MaxActiveCheckoutUsers).
var promoteBatchLua = redis.NewScript(`
local waitingKey = KEYS[1]
local activeKey  = KEYS[2]
local nowSec     = tonumber(ARGV[1])
local maxActive  = tonumber(ARGV[2])
local expireAt   = tonumber(ARGV[3])

-- Bersihkan sesi checkout yang sudah kedaluwarsa (> 10 menit)
redis.call("ZREMRANGEBYSCORE", activeKey, "-inf", nowSec)

local activeCount = redis.call("ZCARD", activeKey)
local openSlots   = maxActive - activeCount
if openSlots <= 0 then
    return {}
end

-- Ambil maksimal 250 user per tick agar lonjakan checkout tetap halus
local batchSize = math.min(openSlots, 250)
local popped = redis.call("ZPOPMIN", waitingKey, batchSize)

local admitted = {}
for i = 1, #popped, 2 do
    local userID = popped[i]
    redis.call("ZADD", activeKey, expireAt, userID)
    table.insert(admitted, userID)
end
return admitted
`)

func (s *Service) PromoteBatch(ctx context.Context, eventID string) ([]string, error) {
	waitingKey := fmt.Sprintf("queue:waiting:%s", eventID)
	activeKey := fmt.Sprintf("queue:active:%s", eventID)
	now := time.Now().Unix()
	expireAt := now + int64(AdmissionWindowTTL.Seconds())

	return promoteBatchLua.Run(ctx, s.rdb,
		[]string{waitingKey, activeKey},
		now, MaxActiveCheckoutUsers, expireAt,
	).StringSlice()
}

// 3. IssueAdmissionToken membuat token HMAC-SHA256 ringkas untuk user yang sudah lolos ke active set.
func (s *Service) IssueAdmissionToken(eventID, userID string, expUnix int64) string {
	payload := fmt.Sprintf("%s:%s:%d", eventID, userID, expUnix)
	mac := hmac.New(sha256.New, s.hmacSecret)
	mac.Write([]byte(payload))
	sig := base64.RawURLEncoding.EncodeToString(mac.Sum(nil))
	return payload + "." + sig
}

// 4. VerifyAdmissionMiddleware memvalidasi token HMAC, keanggotaan active set, dan fast-path stok Redis.
func (s *Service) VerifyAdmissionMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		token := c.GetHeader("X-Admission-Token")
		userID := c.GetString("user_id")
		eventID := c.Param("event_id")
		tierID := c.Query("tier_id")

		if err := s.verifyToken(token, eventID, userID); err != nil {
			c.AbortWithStatusJSON(http.StatusForbidden, gin.H{
				"error":   "admission_token_invalid",
				"message": "Silakan masuk melalui waiting room terlebih dahulu.",
			})
			return
		}

		// Verifikasi user masih berada di active checkout set (belum expired/revoked)
		ctx, cancel := context.WithTimeout(c.Request.Context(), 150*time.Millisecond)
		defer cancel()

		activeKey := fmt.Sprintf("queue:active:%s", eventID)
		expScore, err := s.rdb.ZScore(ctx, activeKey, userID).Result()
		if errors.Is(err, redis.Nil) || int64(expScore) < time.Now().Unix() {
			c.AbortWithStatusJSON(http.StatusForbidden, gin.H{
				"error": "admission_expired",
			})
			return
		}
		if err != nil {
			c.Header("Retry-After", "2")
			c.AbortWithStatusJSON(http.StatusServiceUnavailable, gin.H{"error": "queue_check_unavailable"})
			return
		}

		// Fast-path stock pre-check pada stock:tier:{tier_id} agar tidak menyentuh DB saat stok sudah 0
		if tierID != "" {
			stockKey := fmt.Sprintf("stock:tier:%s", tierID)
			stockVal, err := s.rdb.Get(ctx, stockKey).Int()
			if err == nil && stockVal <= 0 {
				c.AbortWithStatusJSON(http.StatusConflict, gin.H{
					"error":   "sold_out",
					"message": "Stok tiket untuk kategori ini telah habis.",
				})
				return
			}
		}

		c.Next()
	}
}

func (s *Service) verifyToken(token, expectedEventID, expectedUserID string) error {
	parts := strings.Split(token, ".")
	if len(parts) != 2 {
		return errors.New("format token tidak valid")
	}
	payload, providedSig := parts[0], parts[1]

	mac := hmac.New(sha256.New, s.hmacSecret)
	mac.Write([]byte(payload))
	expectedSig := base64.RawURLEncoding.EncodeToString(mac.Sum(nil))
	if !hmac.Equal([]byte(providedSig), []byte(expectedSig)) {
		return errors.New("signature HMAC tidak cocok")
	}

	fields := strings.Split(payload, ":")
	if len(fields) != 3 {
		return errors.New("payload token korup")
	}
	eventID, userID := fields[0], fields[1]
	expUnix, err := strconv.ParseInt(fields[2], 10, 64)
	if err != nil || eventID != expectedEventID || userID != expectedUserID || time.Now().Unix() > expUnix {
		return errors.New("token tidak cocok atau kedaluwarsa")
	}
	return nil
}

// 5. Konfigurasi Connection Pool Go -> PgBouncer (Transaction Pooling) -> PostgreSQL
func ConfigureDBPool(db *sql.DB) {
	// Misal 30 pod Go Gin x 20 koneksi logis = 600 koneksi klien ke PgBouncer
	// PgBouncer lalu mem-multiplex 600 koneksi tersebut ke 150 koneksi fisik PostgreSQL
	db.SetMaxOpenConns(20)
	db.SetMaxIdleConns(10)
	db.SetConnMaxLifetime(15 * time.Minute)
	db.SetConnMaxIdleTime(5 * time.Minute)
}
```

Konfigurasi pendamping pada **`pgbouncer.ini`** (lihat panduan mendalam di [PgBouncer](../../../tools-and-technologies/pgbouncer/README.md)):

```ini
[databases]
ticketing = host=pg-primary.internal port=5432 dbname=ticketing

[pgbouncer]
listen_port = 6432
pool_mode = transaction          # Wajib 'transaction' untuk throughput tinggi
max_client_conn = 2000           # Menampung 30 pod Go + worker pool
default_pool_size = 150          # Koneksi fisik aktif ke PostgreSQL Primary
reserve_pool_size = 20
reserve_pool_timeout = 2
server_idle_timeout = 30
query_wait_timeout = 5           # Fail-fast jika antrean pool tunggu > 5 detik
```

#### Cara Kerja Kode Waiting Room, Admission Control, & DB Pooling:
1. **`JoinWaitingRoom` (`ZADD NX`)**: Setiap user dari 100.000 pengunjung masuk ke `queue:waiting:{event_id}` dengan skor timestamp milidetik. Opsi `NX` sangat krusial: jika user melakukan refresh atau klik ulang, posisinya tidak akan mundur ke belakang antrean maupun menduplikasi entri.
2. **`PromoteBatch` (Admission Cap Atomik)**: Skrip Lua `promoteBatchLua` pertama-tama menggusur sesi checkout kedaluwarsa dari `queue:active:{event_id}`, menghitung `openSlots = 1500 - activeCount`, lalu memindahkan maksimal `250` user per *tick* menggunakan `ZPOPMIN`. Pembatasan batch (`250`/detik) mencegah terciptanya *micro-thundering herd* kedua di jalur checkout.
3. **Verifikasi Token HMAC (`VerifyAdmissionMiddleware`)**: Token divalidasi di CPU Go menggunakan `hmac.Equal` (*constant-time comparison*) sehingga request ilegal tanpa tiket antrean langsung ditolak `403` dalam hitungan mikrodetik. Pengecekan ke `queue:active:{event_id}` mencegah token bekas digunakan kembali setelah sesi dicabut.
4. **Fast-Path Pre-Check (`stock:tier:{tier_id}`)**: Sebelum menulis ke RabbitMQ atau database, middleware mengecek counter stok di Redis. Begitu 5.000 tiket terjual habis, ribuan request tersisa langsung mendapat `409 Conflict` dari RAM Redis tanpa membebani PgBouncer dan PostgreSQL.
5. **Connection Multiplexing (Go `sql.DB` + PgBouncer)**: 30 pod Go Gin yang masing-masing membuka `SetMaxOpenConns(20)` menghasilkan 600 koneksi logis, yang diringkas oleh PgBouncer `pool_mode = transaction` menjadi hanya **150 koneksi fisik PostgreSQL**. Parameter `query_wait_timeout = 5` bertindak sebagai *circuit breaker* agar permintaan tidak mengantre tanpa batas saat DB penuh.

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Perbandingan Pendekatan Penanganan Traffic Spike

| Strategi | Dampak ke PostgreSQL | Pengalaman Pengguna (UX) | Kompleksitas Operasional |
| :--- | :--- | :--- | :--- |
| **Tanpa Proteksi (Langsung DB + HPA)** | Kolaps (`max_connections` penuh < 3 detik) | Error `502`/`504` acak, memicu spam refresh | Rendah di awal, sangat mahal saat insiden |
| **Rate Limit Saja (Tanpa Waiting Room)** | Masih menerima lonjakan ribuan user berbeda sekaligus | Pengguna terus mendapat `429` dan harus adu cepat klik | Sedang |
| **Multi-Layer Funnel + Virtual Waiting Room + PgBouncer** | Sangat stabil (< 150 koneksi aktif, laju tulis rata) | Transparan (posisi antrean & estimasi waktu tunggu jelas) | Tinggi (perlu sinkronisasi Redis, Nginx, SSE/polling, & worker) |

### Kelebihan
- **PostgreSQL Terlindungi Sepenuhnya**: Database tidak pernah terekspos langsung pada 100.000 concurrent users; pemanfaatan CPU dan koneksi tetap berada pada zona aman.
- **Keadilan & Stabilitas Checkout**: Pengguna yang lolos ke tahap pembayaran (`1.500–2.000` orang) menikmati latensi rendah karena tidak berebut sumber daya dengan 98.000 pengguna lain yang masih menunggu.
- **Degradasi Terkendali (*Graceful Degradation*)**: Jika beban melampaui estimasi, sistem secara sadar menolak kelebihan trafik dengan `429`/`503` + `Retry-After` alih-alih mati total (*blackout*).

### Kekurangan
- **Penambahan Kompleksitas State**: Tim harus mengelola siklus hidup `queue:waiting:{event_id}`, `queue:active:{event_id}`, rotasi kunci HMAC, dan *reconciliation* jika Redis mengalami *failover*.
- **Latensi Tambahan untuk Pengguna Akhir**: Pengguna di belakang antrean harus menunggu beberapa menit di waiting room, dan *polling* yang didesain buruk tetap bisa menyedot bandwidth edge yang besar.
- **Keterbatasan PgBouncer `transaction` Pooling**: Fitur PostgreSQL berbasis sesi seperti *session-level prepared statements* (kecuali dikonfigurasi eksplisit di versi PgBouncer terbaru / *simple protocol*), `LISTEN/NOTIFY`, dan *advisory session locks* tidak kompatibel dengan mode transaksi.

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Penjualan Terjadwal dengan Rasio Permintaan >> Stok**: Konser musik populer, tiket pertandingan final, *limited-edition product drop*, atau *flash sale* e-commerce dengan potensi lonjakan > 10x trafik normal dalam hitungan detik.
- **Endpoint Write-Heavy yang Mahal**: Setiap operasi pemesanan tiket melibatkan kunci stok, validasi kursi, pembuatan reservasi, dan integrasi Payment Gateway yang tidak bisa diselesaikan hanya lewat cache baca.
- **Arsitektur Multi-Pod Stateless**: Saat menjalankan puluhan pod Go Gin di Kubernetes yang semuanya berbagi satu cluster PostgreSQL Primary.

### Kapan Jangan Pakai
- **Event Skala Kecil dengan Trafik Stabil**: Jika konser lokal hanya dikunjungi 200 user per menit untuk 2.000 tiket, memasang Virtual Waiting Room justru menambah gesekan UX tanpa manfaat teknis.
- **Workload Read-Only (Katalog & Pencarian Event)**: Halaman daftar konser, jadwal, dan harga tiket cukup dilayani oleh CDN + Redis Cache-Aside tanpa perlu masuk antrean virtual.
- **Mengandalkan HPA Reaktif sebagai Pengganti Pre-Warming**: Jangan mengandalkan HPA saja untuk `T=00:00:00`. Untuk acara terjadwal, lakukan **scheduled pre-scaling** 15–30 menit sebelum penjualan dibuka, lalu biarkan HPA menangani ekor lonjakan.

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Untuk memantau kesehatan seluruh lapisan corong selama menit-menit krusial *flash sale*:

- **`nginx_http_requests_total{status=~"429|503"}` (Counter / Rate)**: Rasio permintaan yang ditolak di edge. Lonjakan tinggi pada `T=00:00:00` menandakan serangan bot atau klien yang mengabaikan `Retry-After`.
- **`ticketing_waiting_room_depth{event_id}` (Gauge)**: Nilai `ZCARD queue:waiting:{event_id}`. Harus memuncak pada detik pertama lalu menurun stabil seiring laju promosi admission.
- **`ticketing_active_checkout_users{event_id}` (Gauge)**: Nilai `ZCARD queue:active:{event_id}`. Wajib selalu berada di bawah batas *admission cap* (`<= 1.500`).
- **`ticketing_admission_wait_seconds` (Histogram p50/p95/p99)**: Durasi aktual yang dihabiskan user dari `ZADD` hingga menerima token admission.
- **`ticketing_ratelimit_rejected_total{layer="edge|app"}` (Counter)**: Membedakan trafik yang ditahan di Nginx vs yang ditahan di middleware Go Token Bucket (`ratelimit:user:{user_id}`).
- **`pgbouncer_pools_cl_waiting` & `pgbouncer_pools_sv_active` (Gauge)**: Jumlah klien yang menunggu slot di PgBouncer dan koneksi aktif ke PostgreSQL. Jika `cl_waiting > 0` secara berkepanjangan, artinya `MaxActiveCheckoutUsers` masih terlalu besar untuk kapasitas DB saat ini dan harus diturunkan secara dinamis.

## 9. Studi Kasus Industri Nyata

### Kegagalan & Pemulihan Arsitektur Flash Sale 100.000 User vs 5.000 Tiket Konser

- **Skenario Kegagalan Produksi (*Real Failure & Edge Cases*)**:
  1. **Insiden 1 — *Thundering Herd* Menghabisi DB dalam 4 Detik**: Pada simulasi awal penjualan 5.000 tiket, tim hanya memasang Nginx *round-robin* ke 20 pod Go Gin tanpa Waiting Room dan tanpa PgBouncer (`SetMaxOpenConns(50)` per pod = 1.000 koneksi). Begitu `T=00:00:00` tiba, 100.000 user menekan tombol beli serentak. PostgreSQL (`max_connections = 200`) langsung menolak 800 koneksi baru; pod Go membalas `500`/`504`, lalu frontend otomatis melakukan retry setiap 1 detik (*Retry Storm*), melumpuhkan seluruh API bahkan untuk halaman login.
  2. **Insiden 2 — *Bypass* Waiting Room & *Synchronized Polling Wave***: Setelah Waiting Room ditambahkan, tim menemukan dua *edge case* berbahaya: pertama, bot langsung menembak endpoint `POST /api/v1/reservations` tanpa melewati halaman antrean karena belum ada validasi token HMAC; kedua, 95.000 browser melakukan *polling* posisi antrean secara serentak tepat setiap 3,000 detik sekali, menciptakan gelombang 31.000 RPS berulang di Redis.

- **Implementasi Solusi Produksi**:
  1. **Corong 7 Lapis Penuh**: Memasang CDN untuk halaman statis, Nginx `least_conn` + `keepalive` + IP rate limit, Go Token Bucket (`ratelimit:user:{user_id}`), Virtual Waiting Room (`queue:waiting:{event_id}`), Admission Control bertoken HMAC-SHA256 dengan batas dinamis `1.500` active checkout users, fast-path pre-check `stock:tier:{tier_id}`, RabbitMQ bounded queue, serta PgBouncer `transaction` pooling (`default_pool_size = 150`).
  2. **Menghilangkan Gelombang Polling**: Mengubah pembaruan posisi antrean menjadi **SSE** dengan fallback **polling ber-jitter** (`interval = 5s + rand(0..3s)`) sehingga trafik baca antrean tersebar merata sepanjang waktu.
  3. **Pre-Scaling Terjadwal**: Menaikkan replika Go Gin dari 6 pod menjadi 30 pod pada `T-20 menit` sebelum penjualan dibuka agar tidak menunggu waktu reaksi HPA.

- **Hasil Rekayasa**:
  - PostgreSQL tidak pernah menerima lebih dari **150 koneksi fisik aktif** sepanjang gelombang 100.000 user.
  - Seluruh 5.000 tiket berhasil direservasi secara bersih dengan **0 kejadian *overselling*** dan **0 error `504 Gateway Timeout`** bagi pengguna yang sudah masuk ke tahap checkout.
  - 95.000 pengguna yang tidak kebagian tiket menerima status `Sold Out` secara cepat dan terhormat melalui fast-path Redis dalam hitungan detik setelah tiket terakhir habis.

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Hanya Mengandalkan HPA Kubernetes Tanpa Pre-Warming**:
   HPA membutuhkan metrik scraping (15–30s), evaluasi cooldown, penarikan image container, dan *readiness probe*. Pada flash sale `T=00:00:00`, lonjakan terjadi dalam 1 detik—pod baru baru siap setelah sistem terlanjur tumbang.  
   *Solusi*: Gunakan *scheduled scaling* (CronHPA / manual pre-scale) 15–30 menit sebelum waktu pembukaan, dan gunakan HPA hanya sebagai pengaman tambahan.
2. **Polling Waiting Room Tanpa Jitter (*Synchronized Polling Stampede*)**:
   Jika 90.000 klien memuat halaman bersamaan pada `T=00:00:00` dan semuanya diprogram `setInterval(poll, 3000)`, server akan dihantam gelombang 90.000 request setiap 3 detik sekali.  
   *Solusi*: Gunakan SSE atau tambahkan *random jitter* (`baseInterval + random(0, jitterMax)`) dan patuhi header `Retry-After` dari server.
3. **Menyimpan State Rate Limiter di Memori Lokal Pod Go**:
   Memakai `golang.org/x/time/rate` lokal per pod dengan 30 pod aktif berarti batas 5 req/detik secara efektif membengkak menjadi 150 req/detik per user, dan ter-reset tiap kali pod restart.  
   *Solusi*: Selalu gunakan store terpusat seperti Redis Lua (`ratelimit:user:{user_id}`) untuk *per-user rate limiting*, dan sisakan limiter lokal hanya sebagai pelindung darurat per-pod.
4. **Lupa Menggunakan `ZADD NX` pada Waiting Room**:
   Tanpa flag `NX`, user yang tidak sengaja menekan tombol "Masuk Antrean" dua kali akan menimpa skor timestamp awalnya dengan waktu terbaru dan terlempar ke urutan paling belakang (atau sebaliknya bisa dimanipulasi klien).  
   *Solusi*: Selalu gunakan `ZADD NX` dan pastikan skor timestamp selalu dihasilkan oleh server, bukan dari payload request klien.
5. **Mengaktifkan PgBouncer `transaction` Pooling Tanpa Menyesuaikan Driver PostgreSQL Go**:
   Driver `pgx` atau `lib/pq` secara default dapat mengandalkan *prepared statement* per sesi yang akan memicu error `prepared statement already exists` saat koneksi fisik diputar antar transaksi oleh PgBouncer.  
   *Solusi*: Konfigurasikan `QueryExecModeSimpleProtocol` (atau mode `Exec` yang kompatibel dengan PgBouncer `max_prepared_statements`) serta uji di lingkungan staging sebelum hari-H.
6. **Admission Token Tanpa Bind ke `user_id` & `event_id` (Token Scalping)**:
   Jika token admission hanya berupa kode acak global tanpa terikat ke `user_id`, calo/bot dapat mengumpulkan ribuan posisi antrean lalu menjual atau memindahkan token lolos antrean ke akun lain.  
   *Solusi*: Ikat payload HMAC/JWT secara ketat pada pasangan `(event_id, user_id, exp)` dan verifikasi kesesuaiannya dengan identitas autentikasi request.

## 11. Rangkuman Singkat

1. **Jangan Pernah Biarkan 100.000 Request Menyentuh PostgreSQL Langsung**: Terapkan penyaringan corong berlapis (*CDN -> Nginx -> Rate Limiter -> Waiting Room -> Redis Stock Pre-Check -> RabbitMQ Bounded Queue -> PgBouncer -> PostgreSQL*).
2. **Padukan Leaky Bucket & Token Bucket**: Gunakan Leaky Bucket di Nginx (`limit_req`) untuk meratakan laju trafik per IP dan Token Bucket berbasis Redis Lua (`ratelimit:user:{user_id}`) untuk batas per akun yang toleran terhadap burst wajar.
3. **Virtual Waiting Room + Admission Control adalah Kunci Stabilitas**: Tampung lonjakan di `queue:waiting:{event_id}` dengan `ZADD NX`, lalu loloskan hanya **1.500–2.000 pengguna aktif** per waktu menggunakan token HMAC/JWT bertanda tangan.
4. **Terapkan Backpressure & Connection Multiplexing**: Kembalikan HTTP `429`/`503` + `Retry-After` secara *fail-fast*, batasi `SetMaxOpenConns` di Go, dan gunakan PgBouncer `transaction` pooling agar koneksi fisik PostgreSQL selalu terkendali.
5. **Poin Penting Interview (*Interview Takeaway*)**: Jika ditanya *"Bagaimana menangani 100.000 user berebut 5.000 tiket di T=00:00:00?"*, tekankan bahwa Anda **tidak men-scale PostgreSQL untuk 100.000 RPS**, melainkan **mengubah spike vertikal menjadi aliran terkontrol** lewat *pre-scaled stateless pods*, *multi-layer rate limiting*, *Redis virtual waiting room dengan admission control*, *fast-path stock pre-check*, *bounded queue backpressure*, dan *PgBouncer transaction pooling*.

---

**Navigasi Handbook:**
- Sebelumnya: [Bab 04 — Redis & Caching Strategy](../04-redis-and-caching/README.md)
- Daftar Isi: [High-Throughput Ticketing Handbook Roadmap](../README.md)
- Selanjutnya: [Bab 06 — Message Queue & Asynchronous Processing](../06-message-queue-and-worker/README.md)
