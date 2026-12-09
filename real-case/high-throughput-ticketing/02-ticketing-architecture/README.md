# 02. Ticketing System Architecture

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Pada pukul 10:00:00 WIB, penjualan **5.000 tiket konser** (gabungan kategori *General Admission* dan kursi bernomor VIP seperti `A1`) resmi dibuka di depan **100.000 concurrent users** yang sudah menunggu di aplikasi web dan mobile. Pada konfigurasi arsitektur awal yang serba langsung (*direct synchronous monolith*), seluruh trafik `POST /v1/events/:event_id/reservations` langsung menghantam satu server aplikasi, lalu di dalam satu siklus HTTP request yang sama aplikasi mengecek stok di PostgreSQL, memanggil API eksternal Payment Gateway (latensi 800ms–2.500ms), membuat e-ticket PDF, dan mengirim email konfirmasi.

Dampak kegagalan yang terjadi dalam 10 detik pertama di produksi:
- **Database Connection Pool Exhaustion**: Seluruh slot koneksi PostgreSQL (misalnya 200 koneksi) terkunci menunggu transaksi terbuka yang terhambat panggilan HTTP ke Payment Gateway.
- **Cascading Failure**: Ketika server aplikasi memakan 100% CPU dan goroutine menumpuk, request dari pembeli yang sudah memiliki tiket pun terkena `502 Bad Gateway` dan `504 Gateway Timeout`.
- **Single Point of Failure (SPOF)**: Satu instance Nginx atau satu node PostgreSQL tunggal yang tumbang langsung melumpuhkan seluruh platform ticketing dari halaman katalog hingga proses verifikasi pembayaran.
- **State Hilang Saat Autoscale**: Sesi antrean dan *seat lock* yang sebelumnya disimpan di memori lokal RAM server (`sync.Map`) terpecah antar-instance ketika tim mencoba menambah server darurat, mengakibatkan tiket yang sama terjual ganda (*overselling*).

**Solusi dengan Arsitektur Ticketing Berlapis & Terdekupel (*Decoupled High-Throughput Architecture*):**
Sistem dipecah menjadi pipeline bertahap dengan tanggung jawab tegas di setiap lapisan: `Client -> Nginx Load Balancer -> Rate Limiter -> Waiting Room -> Backend API (Stateless Go + Gin) -> Redis -> Message Queue (RabbitMQ) -> Worker -> PostgreSQL (+ PgBouncer) -> Payment Gateway`. Lapisan depan menyaring lonjakan ekstrem sebelum menyentuh database, lapisan API menjaga respons tetap cepat dan *stateless*, sementara pemrosesan berat yang tidak perlu menahan pengguna dialihkan ke jalur asinkron berbasis RabbitMQ.

## 2. Apa Itu dan Buat Apa?

Arsitektur Sistem Ticketing High-Throughput adalah rancangan topologi backend berlapis yang memisahkan **pengendalian lalu lintas di tepi jaringan (*edge traffic shaping*)**, **eksekusi cepat berbasis memori (*in-memory fast path*)**, **pemrosesan latar belakang asinkron (*asynchronous decoupling*)**, dan **penyimpanan transaksional yang konsisten (*ACID source of truth*)**.

### Fungsi Konkret Masing-Masing Komponen dalam Pipeline

| Urutan | Komponen | Fungsi Konkret di Sistem Ticketing |
| :---: | :--- | :--- |
| 1 | **Client (Web / Mobile App)** | Menampilkan katalog event, peta kursi, menghitung mundur masa reservasi 10 menit, menyertakan token antrean (`X-Queue-Token`) dan `Idempotency-Key` pada setiap permintaan checkout/pembayaran, serta melakukan *polling* status pesanan dengan jeda terkontrol. |
| 2 | **[Nginx Load Balancer](../../../tools-and-technologies/nginx/README.md)** | Melakukan terminasi TLS/HTTPS, mendistribusikan koneksi masuk ke puluhan pod Go + Gin menggunakan algoritma seperti `least_conn` ([Load Balancing](../../../traffic-and-edge/load-balancing/README.md)), memutus koneksi lambat (*timeout protection*), dan menyaring lonjakan awal berbasis IP sebelum masuk ke aplikasi. |
| 3 | **[Rate Limiter](../../../traffic-and-edge/rate-limiting/README.md)** | Menegakkan kuota permintaan per pengguna (`ratelimit:user:{user_id}`) dan per IP menggunakan algoritma Token Bucket/Sliding Window di Redis agar bot *scalper* dan skrip *auto-refresh* ditolak cepat dengan HTTP `429 Too Many Requests`. |
| 4 | **Virtual Waiting Room** | Menampung 100.000 pengguna ke dalam antrean terurut di Redis (`queue:waiting:{event_id}`) dan melepas hanya sekian ribu pengguna per menit (*admission control*) ke jalur pembelian menggunakan tiket akses (*admission token*) bertanda tangan kriptografi agar kapasitas backend tetap stabil. |
| 5 | **Backend API (Stateless Go + Gin)** | Menangani REST API terstruktur (`Handler -> Service -> Repository`), memvalidasi JWT & token antrean, mengeksekusi *fast-path* pengecekan stok/kunci kursi di Redis, menerima webhook Payment Gateway (validasi HMAC lalu langsung balas `200 OK`), dan memublikasikan event ke RabbitMQ. |
| 6 | **[Redis](../../../tools-and-technologies/redis/README.md)** | Berfungsi sebagai lapisan koordinasi dan cache sub-milidetik: menyimpan cache metadata event, *rate-limit counter* (`ratelimit:user:{user_id}`), antrean waiting room (`queue:waiting:{event_id}`), *pre-filter* stok (`stock:tier:{tier_id}`), kunci sementara kursi bernomor (`lock:seat:{event_id}:{seat_code}`), dan *fast-path* idempotency (`idemp:{user_id}:{idempotency_key}`). |
| 7 | **[Message Queue (RabbitMQ)](../../../tools-and-technologies/rabbitmq/README.md)** | Menjadi peredam kejut (*shock absorber*) dan tulang punggung komunikasi asinkron ([Message Queues](../../../async-and-distributed-systems/message-queues/README.md)) melalui exchange kanonik `ticketing.orders`, `ticketing.reservations` (delayed TTL + DLX 10 menit), `ticketing.webhooks`, dan `ticketing.dlx` untuk menangani pesan gagal. |
| 8 | **Worker Pool (Go Consumers)** | Kumpulan proses konsumen asinkron yang menarik pesan dari RabbitMQ secara terkontrol (*prefetch count* terbatas) untuk mengeksekusi persistensi order ke PostgreSQL, merilis reservasi kedaluwarsa, memproses webhook settlement pembayaran, menghasilkan QR e-ticket, dan mengirim notifikasi. |
| 9 | **[PostgreSQL](../../../tools-and-technologies/postgresql/README.md) (+ [PgBouncer](../../../tools-and-technologies/pgbouncer/README.md))** | Sumber kebenaran akhir (*authoritative source of truth*) yang menjamin konsistensi ACID atas tabel `events`, `ticket_tiers` (`CHECK (available_stock >= 0)`), `seats`, `reservations`, `orders`, `payments`, `idempotency_keys`, dan `outbox_events`. PgBouncer memultipleks ribuan koneksi pod Go menjadi ratusan koneksi database yang efisien. |
| 10 | **Payment Gateway (Eksternal)** | Penyedia pemrosesan pembayaran eksternal (kartu kredit, virtual account, e-wallet). Backend membuat sesi pembayaran lewat REST API keluar, lalu Payment Gateway mengirim notifikasi hasil pembayaran secara asinkron kembali ke sistem kita lewat **HTTPS Webhook**. |

### Alur Komunikasi Antarservice & Protokol

1. **Client <-> Nginx <-> Backend API (HTTPS / HTTP 1.1 Keep-Alive & REST JSON)**:
   - Komunikasi eksternal terenkripsi TLS di Nginx; komunikasi internal Nginx ke pod Go menggunakan HTTP/1.1 *persistent keep-alive connections* untuk menghindari overhead *TCP handshake* berulang.
   - Endpoint inti meliputi `GET /v1/events/:event_id` (read-heavy, di-cache), `POST /v1/events/:event_id/reservations` (write-critical), `POST /v1/orders` (idempotent checkout), dan `POST /v1/webhooks/payments` (inbound gateway callback).
2. **Backend API / Worker <-> Redis (RESP over TCP Connection Pool)**:
   - Operasi atomik (`EVALSHA` Lua script, `SET NX PX`, `DECRBY`, `ZADD`/`ZPOPMIN`) dieksekusi dengan latensi rata-rata < 1–2ms melalui connection pool persisten di Go (`go-redis`).
3. **Backend API <-> RabbitMQ <-> Worker (AMQP 0-9-1 Persistent Channel Pool)**:
   - API menerbitkan pesan berformat JSON dengan `delivery_mode = 2` (persistent) dan `publisher confirms` ke exchange `ticketing.orders` atau `ticketing.webhooks`.
   - Worker mengonsumsi pesan dengan *manual acknowledgement* (`autoAck = false`) dan `QoS prefetch` agar satu worker tidak kebanjiran pesan yang belum selesai diproses.
4. **Backend API / Worker <-> PgBouncer <-> PostgreSQL (PostgreSQL Wire Protocol / SQL)**:
   - Query baca katalog event diarahkan ke **Read Replica** (jika cache miss), sedangkan mutasi reservasi, stok, order, dan pembayaran selalu diarahkan ke **PostgreSQL Primary** melalui PgBouncer dalam *transaction pooling mode*.
5. **Worker / API <-> Payment Gateway (Outbound HTTPS REST + Inbound Signed Webhook)**:
   - Panggilan keluar dibatasi ketat dengan [Timeouts](../../../resilience-and-fault-tolerance/timeouts/README.md) dan [Circuit Breakers](../../../resilience-and-fault-tolerance/circuit-breakers/README.md).
   - Callback masuk diverifikasi tanda tangan HMAC-SHA256 di endpoint webhook, langsung dimasukkan ke exchange `ticketing.webhooks`, dan dibalas `200 OK` secepat mungkin agar Payment Gateway tidak menganggap pengiriman gagal.

## 3. Kenapa Harus Pakai Ini di High-Throughput?

### 1. Pemisahan Pemrosesan Synchronous vs Asynchronous

Memaksa seluruh proses berjalan sinkron dalam satu HTTP request adalah penyebab utama kehancuran sistem saat flash sale. Arsitektur ticketing memisahkan jalur kerja secara tegas:

| Karakteristik | Jalur Synchronous (Harus Langsung Dibalas) | Jalur Asynchronous (Diproses di Latar Belakang via Worker) |
| :--- | :--- | :--- |
| **Target Latensi** | < 50ms – 300ms (pengguna menunggu di layar) | Detik hingga puluhan detik (tidak memblokir UI checkout) |
| **Contoh Proses di Ticketing** | - Validasi token Waiting Room & Rate Limit<br>- Pengecekan stok cepat & akuisisi kunci kursi `A1`<br>- Pembuatan reservasi tiket (`reservation_id` + countdown 10 menit)<br>- Pembuatan URL/token sesi pembayaran<br>- Verifikasi HMAC webhook & balas `200 OK` | - Penulisan audit log & persistensi lanjutan order dari antrean<br>- Pemrosesan settlement webhook pembayaran (`PAID` / `FAILED`)<br>- Pembuatan file PDF & QR code e-ticket<br>- Pengiriman email / WhatsApp / push notification<br>- Pelepasan otomatis stok reservasi kedaluwarsa (> 10 menit) |
| **Alasan Desain** | Pengguna membutuhkan kepastian instan apakah kursi berhasil dikunci dan berapa sisa waktu bayar agar tidak menekan tombol berulang kali. | Layanan pihak ketiga (SMTP email, generator PDF, sinkronisasi analitik, rekonsiliasi pembayaran) lambat dan rawan gagal sementara; RabbitMQ memungkinkan *retry* terkendali tanpa menggagalkan transaksi pengguna. |

### 2. Backend Wajib Stateless (Mengapa Go + Gin Pods Tidak Boleh Menyimpan State Lokal)

Seluruh pod Backend API Go + Gin dan Worker harus **100% stateless**: tidak boleh ada session pengguna, counter rate limit, antrean waiting room, atau mutex kunci kursi (`sync.Mutex` / `sync.Map`) yang disimpan di RAM lokal pod.

Apa yang rusak jika state disimpan di memori lokal Go?
- **Kunci Kursi Terbelah (*Split-Brain Locking*)**: Jika Pod A mengunci kursi `A1` di `sync.Map` lokalnya, Pod B tidak mengetahui kunci tersebut dan tetap mengizinkan User B membeli kursi `A1` pada detik yang sama.
- **Rate Limiting Bocor**: Jika 20 pod masing-masing menghitung kuota 10 req/detik secara lokal, satu penyerang dapat meloloskan hingga 200 req/detik lewat distribusi load balancer.
- **Data Hilang Saat Rolling Deploy atau Pod Crash**: Ketika Kubernetes melakukan *scale-in* pasca-lonjakan atau mengganti pod yang *OOMKilled*, seluruh sesi dan reservasi di RAM langsung lenyap.

Dengan mengeksternalisasi seluruh *shared state* ke **Redis** (state ephemeral & koordinasi cepat), **PostgreSQL** (state durable), dan **JWT bertanda tangan** (identitas stateless), Nginx dapat mengirim request berikutnya dari pengguna yang sama ke pod Go mana pun tanpa membutuhkan *sticky session*.

### 3. Strategi Horizontal Scaling vs Vertical Scaling

Tidak semua lapisan diskalakan dengan cara yang sama saat trafik melonjak dari 200 RPS normal menjadi 50.000+ RPS:

- **[Horizontal Scaling](../../../architecture-and-scaling/horizontal-scaling/README.md) (Scale-Out — Menambah Jumlah Node/Pod)**:
  - **Nginx Edge Nodes**: Ditambah di belakang DNS / Cloud L4 Load Balancer untuk memecah beban terminasi TLS dan batas file descriptor OS.
  - **Go + Gin API Pods**: Ditambah otomatis (*Horizontal Pod Autoscaler*) dari 4 menjadi 40+ pod berdasarkan metrik CPU, RPS, dan *in-flight requests* karena bersifat stateless.
  - **RabbitMQ Worker Pods**: Ditambah dinamis (misalnya via KEDA) mengikuti kedalaman antrean (*queue depth*) agar backlog order atau pengiriman e-ticket cepat terkuras.
  - **PostgreSQL Read Replicas**: Ditambah untuk menyerap lonjakan query baca (`GET /v1/events`, daftar tier, status pesanan) tanpa mengganggu node primary.
- **[Vertical Scaling](../../../architecture-and-scaling/vertical-scaling/README.md) (Scale-Up — Memperbesar Spesifikasi Mesin)**:
  - **PostgreSQL Primary (Write Node)**: Karena transaksi ACID lintas tabel (`ticket_tiers`, `seats`, `reservations`, `orders`) paling aman dan rendah latensi pada satu primary authoritatif sebelum masuk kompleksitas sharding, jalur pertama adalah menaikkan vCPU, RAM (`shared_buffers`), dan NVMe IOPS sekaligus memasang PgBouncer.
  - **Redis Primary**: Karena eksekusi command inti Redis bersifat *single-threaded*, menaikkan kecepatan clock CPU dan kapasitas RAM (sebelum mempartisi keyspace ke Redis Cluster) memberi peningkatan throughput langsung.

### 4. Eliminasi Single Point of Failure (SPOF) di Setiap Layer

| Layer | Risiko SPOF Jika Hanya 1 Node | Mitigasi High Availability (HA) di Produksi |
| :--- | :--- | :--- |
| **Nginx Load Balancer** | 1 server mati -> 100% trafik masuk putus total. | Jalankan minimal 2–3 node Nginx **Active-Active** di lintas Availability Zone (AZ) di belakang Cloud L4 Load Balancer (NLB) atau Keepalived VRRP. |
| **Backend API & Workers** | 1 instance crash -> API down atau antrean macet total. | Minimal 3 replika pod tersebar di multi-AZ dengan `PodDisruptionBudget`, *readiness/liveness probe*, dan *graceful shutdown* (`SIGTERM`). |
| **Redis** | 1 node Redis mati -> Rate Limiter, Waiting Room, dan Seat Lock lumpuh serentak. | Gunakan **Redis Sentinel** (automatic failover ke replica) atau **Redis Cluster** (multi-shard primary + replica lintas AZ) dengan kebijakan *fail-closed* untuk mutasi stok. |
| **RabbitMQ** | 1 broker mati -> pesanan async dan webhook berhenti terkirim; pesan non-durable hilang. | Cluster minimal **3 node lintas AZ** menggunakan **Quorum Queues** (berbasis konsensus Raft) + pesan persistent (`delivery_mode=2`) + *publisher confirms*. |
| **PostgreSQL & PgBouncer** | Primary mati -> seluruh penulisan reservasi dan pembayaran berhenti. | Deploy **PostgreSQL Primary + Standby Multi-AZ** dengan streaming replication & failover otomatis (Patroni / RDS Multi-AZ) di balik minimal 2 instance PgBouncer stateless. |
| **Payment Gateway (Eksternal)** | Provider pembayaran mengalami degradasi -> checkout ikut timeout. | Pasang *strict timeout*, *circuit breaker*, isolasi melalui worker/antrean untuk rekonsiliasi, dan *multi-provider routing* bila kontrak bisnis mendukung. |

### 5. Identifikasi Bottleneck per Layer

Sebelum melakukan optimasi, engineer harus tahu gejala bottleneck khas pada tiap lapisan:
1. **Nginx / Edge**: `worker_connections` penuh, ephemeral port habis (*TIME_WAIT exhaustion*), atau CPU jenuh akibat TLS handshake massal tanpa HTTP/2 / session resumption.
2. **Rate Limiter & Waiting Room**: *Polling storm* dari 100.000 browser yang memeriksa posisi antrean setiap 500ms secara bersamaan dapat membanjiri API dan Redis jika tidak menggunakan *jitter* atau *Server-Sent Events* / interval adaptif.
3. **Backend API (Go + Gin)**: *Upstream timeout* yang tidak disetel menyebabkan goroutine menumpuk menunggu Redis/DB/Payment Gateway, memicu lonjakan memori dan tekanan Garbage Collector (GC).
4. **Redis**: Satu key super panas (*hot key*, seperti `stock:tier:vip-1`) atau perintah berat (`KEYS *`, Lua script lambat) memblokir *single-threaded event loop* Redis sehingga seluruh request lain ikut melambat.
5. **RabbitMQ**: *Unacknowledged messages* melonjak akibat *prefetch count* terlalu tinggi atau worker lambat, memicu *memory high watermark* sehingga RabbitMQ memblokir seluruh publisher API.
6. **Worker & PostgreSQL Primary**: Ratusan worker secara serentak memutasi baris `ticket_tiers` yang sama menciptakan *row lock contention* dan saturasi `max_connections` jika tidak dibatasi melalui PgBouncer dan concurrency control yang tepat.
7. **Payment Gateway**: Batas *rate limit* API eksternal (misalnya maks 100 TPS dari vendor) dan latensi jaringan publik yang tidak deterministik (200ms–5.000ms).

## 4. Cara Kerjanya (Diagram Arsitektur End-to-End)

### Diagram Mermaid (Alur End-to-End Sync & Async)

```mermaid
flowchart TD
    Client["Client (Web and Mobile App)"] -->|"HTTPS REST + Idempotency-Key"| Nginx["Nginx Load Balancer (HA Edge)"]
    Nginx -->|"Check IP and User Quota"| RateLimiter["Rate Limiter (Token Bucket)"]
    RateLimiter -->|"429 Too Many Requests"| Client
    RateLimiter -->|"Allowed Traffic"| WaitingRoom["Virtual Waiting Room (Admission Control)"]
    WaitingRoom -->|"Hold in Queue (Position and Polling)"| Client
    WaitingRoom -->|"Valid Admission Token"| API["Backend API (Stateless Go + Gin Pods)"]

    subgraph FastPath["In-Memory Coordination Layer"]
        Redis["Redis Cluster / Sentinel (Stock Cache, Seat Lock, Queue, Idempotency)"]
    end

    API <-->|"RESP Atomic Ops and Lua"| Redis

    subgraph AsyncPipeline["Asynchronous Processing Layer"]
        MQ["RabbitMQ Cluster (Quorum Queues: orders, reservations, webhooks, dlx)"]
        Worker["Go Worker Pool (Order, Expiry, Webhook, Notification Consumers)"]
    end

    API -->|"AMQP Publish (Persistent + Confirm)"| MQ
    MQ -->|"AMQP Consume (Manual Ack + Prefetch)"| Worker

    subgraph DataLayer["Authoritative Transactional Data Layer"]
        PgBouncer["PgBouncer Pool (Transaction Mode)"]
        PGPrimary["PostgreSQL Primary (ACID Writes)"]
        PGReplica["PostgreSQL Read Replicas (Catalog Reads)"]
    end

    API -->|"Catalog Read (Cache Miss)"| PGReplica
    API -->|"Sync Reservation Write (via Pool)"| PgBouncer
    Worker -->|"Order, Settlement, Expiry SQL"| PgBouncer
    PgBouncer --> PGPrimary
    PGPrimary -.->|"Streaming Replication"| PGReplica

    subgraph ExternalPayment["External Payment Layer"]
        PGW["Payment Gateway (External Provider)"]
    end

    API -->|"Create Checkout Session (HTTPS + Timeout)"| PGW
    Worker -->|"Reconciliation / Refund API"| PGW
    PGW -->|"Inbound Signed HTTPS Webhook"| Nginx
```

### Diagram Alur ASCII Pendamping (Batas Sync vs Async)

```
================================================================================
                        JALUR SYNCHRONOUS (LATENSI RENDAH)
================================================================================
[Client: 100k Users]
         |
         | (1) HTTPS Request + X-Queue-Token + Idempotency-Key
         v
[Nginx Load Balancer (Active-Active HA)] ---> TLS Termination & least_conn
         |
         v
[Rate Limiter (Redis Token Bucket)] --------> Bot/Spam? -> HTTP 429 Fail-Fast
         |
         v
[Virtual Waiting Room (queue:waiting)] -----> Belum Giliran? -> HTTP 202 Queue
         | (lolos admission control)
         v
[Backend API: Stateless Go + Gin Pods] <====> [Redis Sentinel/Cluster]
         |                                    - stock:tier:{tier_id}
         |                                    - lock:seat:{event_id}:{seat_code}
         |                                    - idemp:{user_id}:{key}
         |
         +---(Read Catalog Cache Miss)------> [PostgreSQL Read Replica]
         |
         +---(Fast Reservation / Order)-----> [PgBouncer] ---> [PostgreSQL Primary]
         |
         +---(Create Payment Session)-------> [Payment Gateway API]
         |                                           |
         | (2) Publish Event (Non-Blocking)          | (Webhook Callback:
         v                                           |  HMAC Verified -> Enqueue
=====================================================|===== -> 200 OK Fast) ====
                       JALUR ASYNCHRONOUS (DECOUPLED)|
=====================================================v==========================
[RabbitMQ 3-Node Cluster (Quorum Queues)]
  |-- ticketing.orders        (order.created, order.paid)
  |-- ticketing.reservations  (reservation.expired via 10m TTL + DLX)
  |-- ticketing.webhooks      (payment.webhook.received)
  +-- ticketing.dlx           (dead-letter queues untuk investigasi & replay)
         |
         | (Manual Ack + Bounded Prefetch)
         v
[Go Worker Pool (Autoscale via Queue Depth)]
  |-- Order & Ticket Worker   --> Persistensi / Generate QR E-Ticket / Email
  |-- Expiration Worker       --> Release stok & kursi jika > 10 menit belum bayar
  +-- Webhook Worker          --> Update tabel payments & orders -> PAID/FAILED
         |
         v
[PgBouncer] ---> [PostgreSQL Primary (ACID Source of Truth)]
```

## 5. Cuplikan Logika Inti (Konfigurasi Nginx & Arsitektur Berlapis Go + Gin)

Bagian ini memperlihatkan dua fondasi implementasi produksi untuk arsitektur di atas: (1) konfigurasi Nginx sebagai Load Balancer, Edge Rate Limiter, dan pelindung koneksi upstream, serta (2) *wiring* Layered Architecture Go + Gin (`handler -> service -> repository`) yang *stateless* dan terhubung ke Redis, RabbitMQ, dan PostgreSQL.

### 1. Konfigurasi Nginx Upstream Load Balancer & Edge Protection

```nginx
# /etc/nginx/conf.d/ticketing-api.conf

# Zona rate limit di lapisan edge berbasis IP klien (10 MB ~ 160.000 alamat IP)
limit_req_zone $binary_remote_addr zone=edge_reserve_limit:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=edge_conn_per_ip:10m;

# Pool pod stateless Go + Gin (di Kubernetes dapat diarahkan ke headless service / Ingress controller)
upstream ticketing_api_pool {
    least_conn; # Kirim request ke pod dengan koneksi aktif paling sedikit

    server 10.0.1.11:8080 max_fails=3 fail_timeout=15s;
    server 10.0.1.12:8080 max_fails=3 fail_timeout=15s;
    server 10.0.1.13:8080 max_fails=3 fail_timeout=15s;

    # Pertahankan pool koneksi TCP tetap hangat ke upstream Go untuk memangkas overhead handshake
    keepalive 256;
    keepalive_requests 10000;
    keepalive_timeout 60s;
}

server {
    listen 443 ssl http2;
    server_name api.ticketing.example.com;

    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;
    ssl_session_cache   shared:SSL:20m;
    ssl_session_timeout 10m;

    # Proteksi dasar terhadap slowloris & payload tak wajar
    client_max_body_size 1m;
    client_body_timeout  5s;
    send_timeout         10s;

    # Endpoint reservasi tiket (kritis saat flash sale)
    location ~ ^/v1/events/[^/]+/reservations$ {
        # Izinkan burst singkat 20 request lalu tolak sisanya langsung dengan 429 (nodelay)
        limit_req zone=edge_reserve_limit burst=20 nodelay;
        limit_req_status 429;
        limit_conn edge_conn_per_ip 20;

        proxy_pass http://ticketing_api_pool;
        proxy_http_version 1.1;
        proxy_set_header Connection ""; # Wajib kosong agar upstream keepalive aktif!
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Request-ID $request_id;

        # Timeout ketat: gagal cepat lebih baik daripada menggantung worker Nginx
        proxy_connect_timeout 1s;
        proxy_send_timeout    3s;
        proxy_read_timeout    5s;

        # PENTING: Jangan retry otomatis untuk POST non-idempotent pada timeout,
        # hanya retry jika koneksi TCP gagal sebelum request dikirim.
        proxy_next_upstream error;
        proxy_next_upstream_tries 2;
    }

    # Endpoint webhook Payment Gateway (tanpa rate-limit IP agresif, dilindungi allowlist + HMAC di Go)
    location = /v1/webhooks/payments {
        # Batasi hanya IP resmi Payment Gateway (contoh CIDR)
        allow 203.0.113.0/24;
        deny all;

        proxy_pass http://ticketing_api_pool;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Request-ID $request_id;

        proxy_connect_timeout 1s;
        proxy_read_timeout    3s;
    }

    # Health check endpoint untuk L4 Load Balancer / Kubernetes probe
    location = /healthz {
        proxy_pass http://ticketing_api_pool;
        access_log off;
    }
}
```

#### Penjelasan Langkah demi Langkah Konfigurasi Nginx
1. **`limit_req_zone` & `limit_conn_zone`**: Menyaring banjir koneksi dan *request flood* per IP langsung di memori Nginx sebelum menyentuh pod Go atau Redis. Pengaturan `burst=20 nodelay` menyerap lonjakan sah dari jaringan NAT kantor/kampus sambil langsung membalas `429 Too Many Requests` untuk trafik berlebih tanpa menahan antrean di Nginx.
2. **`upstream ticketing_api_pool` dengan `least_conn` + `keepalive 256`**: Algoritma `least_conn` lebih akurat dibanding *round-robin* saat durasi tiap endpoint berbeda (baca katalog 5ms vs reservasi 40ms). Direktif `keepalive 256` dipasangkan wajib dengan `proxy_http_version 1.1` dan `proxy_set_header Connection ""` agar koneksi TCP ke pod Go dipakai ulang dan tidak kehabisan *ephemeral ports*.
3. **`proxy_next_upstream error` (bukan `timeout`)**: Pada endpoint mutasi `POST /reservations`, melakukan retry otomatis ketika terjadi `timeout` berisiko menggandakan request ke pod lain padahal pod pertama sedang memproses transaksi. Retry hanya aman ketika koneksi TCP awal gagal terbentuk (`error`).
4. **Isolasi Route `/v1/webhooks/payments`**: Endpoint webhook dipisahkan dari rate limiter IP agresif agar ribuan callback pembayaran dari blok IP resmi Payment Gateway tidak ikut terblokir `429`, melainkan diamankan melalui IP allowlist + verifikasi tanda tangan HMAC di aplikasi Go.

---

### 2. Go + Gin Layered Architecture Wiring (`Handler -> Service -> Repository` + Redis & RabbitMQ)

Kode berikut mendemonstrasikan bagaimana satu pod stateless Go + Gin merakit *dependency injection* secara bersih dan memisahkan jalur sinkron (validasi, *fast-path* Redis, persistensi reservasi PostgreSQL) dari jalur asinkron (publikasi event ke RabbitMQ):

```go
package main

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/google/uuid"
	amqp "github.com/rabbitmq/amqp091-go"
	"github.com/redis/go-redis/v9"
)

// ==================== DOMAIN & CONTRACTS ====================

var (
	ErrQueueTokenInvalid = errors.New("token waiting room tidak valid atau sudah kedaluwarsa")
	ErrSoldOut           = errors.New("stok tiket tier ini sudah habis")
)

type ReserveRequest struct {
	TierID   string `json:"tier_id" binding:"required"`
	Quantity int    `json:"quantity" binding:"required,min=1,max=4"`
}

type Reservation struct {
	ID        string    `json:"reservation_id"`
	EventID   string    `json:"event_id"`
	TierID    string    `json:"tier_id"`
	UserID    string    `json:"user_id"`
	Quantity  int       `json:"quantity"`
	Status    string    `json:"status"`
	ExpiresAt time.Time `json:"expires_at"`
}

type ReservationRepository interface {
	CreateReservationTx(ctx context.Context, r *Reservation) error
}

type FastStockCoordinator interface {
	VerifyAdmissionToken(ctx context.Context, eventID, userID, token string) (bool, error)
	DecrementStockFastPath(ctx context.Context, tierID string, qty int) (int64, error)
	RollbackStockFastPath(ctx context.Context, tierID string, qty int) error
}

type EventPublisher interface {
	PublishOrderEvent(ctx context.Context, routingKey string, payload any) error
}

// ==================== REPOSITORY LAYER (PostgreSQL) ====================

type PostgresReservationRepo struct {
	db *sql.DB
}

func (p *PostgresReservationRepo) CreateReservationTx(ctx context.Context, r *Reservation) error {
	tx, err := p.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	// Lindungi pool koneksi dari lock wait berkepanjangan
	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
		return fmt.Errorf("set lock_timeout: %w", err)
	}

	// 1. Authoritative atomic conditional update pada tabel kanonik ticket_tiers
	var remaining int
	err = tx.QueryRowContext(ctx, `
		UPDATE ticket_tiers
		SET available_stock = available_stock - $1,
		    updated_at = NOW()
		WHERE id = $2
		  AND available_stock >= $1
		RETURNING available_stock
	`, r.Quantity, r.TierID).Scan(&remaining)
	if errors.Is(err, sql.ErrNoRows) {
		return ErrSoldOut
	}
	if err != nil {
		return fmt.Errorf("deduct ticket_tiers stock: %w", err)
	}

	// 2. Simpan reservasi dengan masa berlaku kanonik 10 menit
	_, err = tx.ExecContext(ctx, `
		INSERT INTO reservations (id, event_id, tier_id, user_id, quantity, status, expires_at, created_at)
		VALUES ($1, $2, $3, $4, $5, 'ACTIVE', $6, NOW())
	`, r.ID, r.EventID, r.TierID, r.UserID, r.Quantity, r.ExpiresAt)
	if err != nil {
		return fmt.Errorf("insert reservation: %w", err)
	}

	return tx.Commit()
}

// ==================== REDIS COORDINATION ADAPTER ====================

type RedisCoordinator struct {
	rdb *redis.Client
}

// atomicDecrScript mencegah stok cache di Redis turun di bawah nol secara atomik
var atomicDecrScript = redis.NewScript(`
local current = tonumber(redis.call("GET", KEYS[1]) or "-1")
local qty = tonumber(ARGV[1])
if current < qty then
	return -1
end
return redis.call("DECRBY", KEYS[1], qty)
`)

func (rc *RedisCoordinator) VerifyAdmissionToken(ctx context.Context, eventID, userID, token string) (bool, error) {
	key := fmt.Sprintf("queue:waiting:%s:admitted:%s", eventID, userID)
	val, err := rc.rdb.Get(ctx, key).Result()
	if errors.Is(err, redis.Nil) {
		return false, nil
	}
	if err != nil {
		return false, err
	}
	return val == token, nil
}

func (rc *RedisCoordinator) DecrementStockFastPath(ctx context.Context, tierID string, qty int) (int64, error) {
	key := fmt.Sprintf("stock:tier:%s", tierID)
	return atomicDecrScript.Run(ctx, rc.rdb, []string{key}, qty).Int64()
}

func (rc *RedisCoordinator) RollbackStockFastPath(ctx context.Context, tierID string, qty int) error {
	key := fmt.Sprintf("stock:tier:%s", tierID)
	return rc.rdb.IncrBy(ctx, key, int64(qty)).Err()
}

// ==================== RABBITMQ PUBLISHER ADAPTER ====================

type RabbitMQPublisher struct {
	ch *amqp.Channel
}

func (p *RabbitMQPublisher) PublishOrderEvent(ctx context.Context, routingKey string, payload any) error {
	body, err := json.Marshal(payload)
	if err != nil {
		return fmt.Errorf("marshal event payload: %w", err)
	}

	return p.ch.PublishWithContext(
		ctx,
		"ticketing.orders", // Exchange kanonik
		routingKey,
		false,
		false,
		amqp.Publishing{
			ContentType:  "application/json",
			DeliveryMode: amqp.Persistent, // Tahan terhadap restart broker pada quorum queue
			Timestamp:    time.Now().UTC(),
			Body:         body,
		},
	)
}

// ==================== SERVICE LAYER (Business Logic) ====================

type ReservationService struct {
	repo      ReservationRepository
	redis     FastStockCoordinator
	publisher EventPublisher
	logger    *slog.Logger
}

func (s *ReservationService) ReserveTickets(
	ctx context.Context,
	eventID, userID, queueToken string,
	req ReserveRequest,
) (*Reservation, error) {
	// 1. Pastikan pengguna telah lolos Virtual Waiting Room
	admitted, err := s.redis.VerifyAdmissionToken(ctx, eventID, userID, queueToken)
	if err != nil {
		return nil, fmt.Errorf("verify admission token: %w", err)
	}
	if !admitted {
		return nil, ErrQueueTokenInvalid
	}

	// 2. Fast-path pre-filtering di Redis (menolak 95%+ request sold-out tanpa menyentuh PostgreSQL)
	remaining, err := s.redis.DecrementStockFastPath(ctx, req.TierID, req.Quantity)
	if err != nil {
		return nil, fmt.Errorf("redis stock pre-check: %w", err)
	}
	if remaining < 0 {
		return nil, ErrSoldOut
	}

	// 3. Authoritative write ke PostgreSQL (source of truth) dengan TTL reservasi 10 menit
	res := &Reservation{
		ID:        uuid.NewString(),
		EventID:   eventID,
		TierID:    req.TierID,
		UserID:    userID,
		Quantity:  req.Quantity,
		Status:    "ACTIVE",
		ExpiresAt: time.Now().UTC().Add(10 * time.Minute),
	}

	if err := s.repo.CreateReservationTx(ctx, res); err != nil {
		// Kompensasi counter Redis jika transaksi DB gagal / ditolak
		if rbErr := s.redis.RollbackStockFastPath(ctx, req.TierID, req.Quantity); rbErr != nil {
			s.logger.Error("gagal rollback counter stok redis", "tier_id", req.TierID, "err", rbErr)
		}
		return nil, err
	}

	// 4. Jalur Asinkron: kirim event untuk timer kedaluwarsa & pemrosesan latar belakang
	//    (Di Bab 10, pola ini diperkuat dengan Transactional Outbox agar bebas dual-write failure)
	if err := s.publisher.PublishOrderEvent(ctx, "order.created", res); err != nil {
		s.logger.Warn("gagal publish event order.created, akan ditangani rekonsiliasi", "reservation_id", res.ID, "err", err)
	}

	return res, nil
}

// ==================== HANDLER LAYER (HTTP / Gin) ====================

type ReservationHandler struct {
	svc *ReservationService
}

func (h *ReservationHandler) Reserve(c *gin.Context) {
	var req ReserveRequest
	if err := c.ShouldBindJSON(&req); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "payload reservasi tidak valid"})
		return
	}

	eventID := c.Param("event_id")
	userID := c.GetString("auth_user_id") // Diisi oleh JWT middleware stateless
	queueToken := c.GetHeader("X-Queue-Token")

	// Batasi total durasi eksekusi request agar tidak melebihi timeout Nginx
	ctx, cancel := context.WithTimeout(c.Request.Context(), 3*time.Second)
	defer cancel()

	res, err := h.svc.ReserveTickets(ctx, eventID, userID, queueToken, req)
	if err != nil {
		switch {
		case errors.Is(err, ErrQueueTokenInvalid):
			c.JSON(http.StatusForbidden, gin.H{"error": err.Error()})
		case errors.Is(err, ErrSoldOut):
			c.JSON(http.StatusConflict, gin.H{"error": err.Error()})
		default:
			c.JSON(http.StatusInternalServerError, gin.H{"error": "layanan sedang sibuk, silakan coba lagi"})
		}
		return
	}

	c.JSON(http.StatusCreated, res)
}

// ==================== APPLICATION BOOTSTRAP (main) ====================

func NewRouter(handler *ReservationHandler, authMiddleware gin.HandlerFunc) *gin.Engine {
	gin.SetMode(gin.ReleaseMode)
	r := gin.New()
	r.Use(gin.Recovery())

	r.GET("/healthz", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "ok"})
	})

	v1 := r.Group("/v1")
	v1.Use(authMiddleware)
	{
		v1.POST("/events/:event_id/reservations", handler.Reserve)
	}
	return r
}

func startServer(router *gin.Engine) {
	srv := &http.Server{
		Addr:              ":8080",
		Handler:           router,
		ReadHeaderTimeout: 2 * time.Second,
		ReadTimeout:       5 * time.Second,
		WriteTimeout:      10 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	go func() {
		if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
			slog.Error("server listen gagal", "err", err)
			os.Exit(1)
		}
	}()

	// Graceful shutdown saat pod menerima SIGTERM dari Kubernetes
	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	<-quit

	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
	defer cancel()
	_ = srv.Shutdown(ctx)
}
```

#### Penjelasan Langkah demi Langkah Kode Go + Gin
1. **Pemisahan Kontrak Interface (`ReservationRepository`, `FastStockCoordinator`, `EventPublisher`)**: Service layer tidak pernah terikat langsung ke `*sql.DB`, `*redis.Client`, atau `*amqp.Channel`. Struktur ini membuat logika bisnis mudah diuji dengan unit test/mock dan memungkinkan pertukaran implementasi tanpa merombak endpoint HTTP.
2. **Alur Stateless pada `Handler -> Service`**: `ReservationHandler` hanya mengekstrak input HTTP (`event_id`, `auth_user_id` dari JWT middleware, header `X-Queue-Token`), menyetel `context.WithTimeout` 3 detik agar selaras dengan `proxy_read_timeout` Nginx, lalu mendelegasikan proses ke `ReservationService`. Tidak ada satu pun variabel state global di memori pod.
3. **Pertahanan Berlapis Redis + PostgreSQL**:
   - Pertama, `VerifyAdmissionToken` memastikan request sudah lolos antrean Virtual Waiting Room (`queue:waiting:...`).
   - Kedua, `DecrementStockFastPath` menjalankan Lua script atomik di Redis pada key `stock:tier:{tier_id}` untuk menyaring puluhan ribu permintaan saat tiket sudah habis agar tidak membebani database.
   - Ketiga, `CreateReservationTx` tetap melakukan pemotongan atomik `WHERE available_stock >= $1` di PostgreSQL sebagai sumber kebenaran mutlak (*authoritative source of truth*), dengan `RollbackStockFastPath` sebagai kompensasi jika transaksi DB gagal.
4. **Decoupling via RabbitMQ + Graceful Shutdown**: Setelah reservasi `ACTIVE` tersimpan, panggilan `PublishOrderEvent` menerbitkan pesan persistent ke exchange `ticketing.orders` sehingga pengiriman notifikasi dan pemrosesan lanjutan dikerjakan worker di latar belakang. Saat Kubernetes menurunkan skala pod (`SIGTERM`), `srv.Shutdown(ctx)` memberi waktu 15 detik agar transaksi yang sedang berjalan tuntas tanpa memutus koneksi klien secara kasar.

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Matriks Perbandingan Arsitektur

| Dimensi | Arsitektur Monolitik Sinkron Langsung | Arsitektur Ticketing Berlapis & Terdekupel |
| :--- | :--- | :--- |
| **Daya Tahan Lonjakan (100k Users)** | Kolaps cepat (DB connection pool habis dalam detik) | Tinggi; lonjakan diredam di Edge, Rate Limiter, Waiting Room, dan RabbitMQ |
| **Latensi Checkout Pengguna** | Tinggi & tidak stabil (menunggu gateway & email) | Rendah & terprediksi (hanya jalur kritis yang sinkron) |
| **Kompleksitas Operasional** | Rendah (1 binary + 1 database) | Tinggi (Nginx HA, Redis Cluster/Sentinel, RabbitMQ, PgBouncer, multi-worker) |
| **Model Konsistensi Data** | Strong consistency sederhana di 1 transaksi | Hibrida: Strong consistency di reservasi/stok, *eventual consistency* di notifikasi & proyeksi order |
| **Kemudahan Debugging** | Mudah dilacak lewat 1 file log | Wajib menggunakan distributed tracing (`X-Request-ID` / OpenTelemetry) lintas API & Worker |

### Kelebihan
- **Isolasi Kegagalan (*Blast Radius Containment*)**: Jika layanan email, generator PDF e-ticket, atau analitik tumbang, transaksi reservasi dan pembayaran tiket tetap berjalan normal karena pesan tertahan aman di RabbitMQ.
- **Skalabilitas Independen per Layer**: Tim dapat menambah jumlah pod Go API saat puncak klik tombol beli, lalu menambah jumlah Worker saat lonjakan webhook pembayaran terjadi 5 menit kemudian, tanpa harus membesarkan seluruh sistem secara seragam.
- **Perlindungan Database Maksimal**: PostgreSQL Primary hanya menerima trafik yang sudah lolos validasi autentikasi, rate limit, waiting room, dan *pre-filter* stok Redis.

### Kekurangan
- **Biaya Infrastruktur & Maintenance Lebih Tinggi**: Mengelola cluster Redis HA, RabbitMQ 3-node, dan PgBouncer menuntut otomatisasi infrastruktur, monitoring aktif, dan prosedur failover yang teruji.
- **Risiko Ketidaksinkronan Sementara (*Dual-Write & Cache Drift*)**: Menulis ke Redis/PostgreSQL dan memublikasikan ke RabbitMQ secara terpisah dapat memicu selisih state jika pod crash di antara dua langkah tersebut (solusi tuntas melalui **Transactional Outbox Pattern** dibahas di Bab 10).
- **Kompleksitas UX pada Jalur Asinkron**: Frontend tidak lagi menerima file e-ticket secara langsung dalam satu respons HTTP, melainkan harus mengelola status sementara (`ACTIVE -> PENDING_PAYMENT -> PAID`) melalui polling atau WebSocket/SSE.

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Event dengan Rasio Permintaan vs Stok Ekstrem**: Konser stadion, pertandingan final, atau flash sale dengan rasio > 5:1 hingga 20:1 (misalnya 100.000 pengguna memperebutkan 5.000 tiket dalam hitungan menit).
- **Keterlibatan Sistem Eksternal Lambat**: Ketika alur pembelian melibatkan Payment Gateway pihak ketiga, verifikasi anti-fraud, pencetakan QR/PDF, dan notifikasi multi-kanal yang tidak boleh memblokir HTTP thread.
- **Kebutuhan Zero-Overselling dengan SLA Ketersediaan Tinggi**: Bisnis yang tidak dapat menoleransi kegagalan total akibat satu node mati (SPOF) atau konflik kursi ganda.

### Kapan Jangan Pakai
- **Sistem Tiketing Internal / Skala Kecil (< 50 RPS puncak)**: Misalnya pendaftaran seminar kampus atau acara kantor dengan 300 peserta. Monolith Go + PostgreSQL tunggal dengan *Atomic Conditional Update* jauh lebih cepat dibangun, murah, dan mudah dirawat daripada mengelola Waiting Room + RabbitMQ Cluster + Redis Sentinel.
- **Tim Tanpa Kesiapan Observabilitas**: Mengadopsi arsitektur terdistribusi asinkron tanpa centralized logging, metrik queue lag, dan dead-letter queue alert justru membuat insiden produksi jauh lebih sulit didiagnosis dibanding arsitektur sederhana.

## 8. Metrik Kunci & Observabilitas (Monitoring Dashboard)

Untuk memantau kesehatan seluruh pipeline secara real-time (detail implementasi Prometheus, Grafana, dan OpenTelemetry dibahas lengkap di Bab 12 dan panduan [Prometheus](../../../monitoring-and-observability/prometheus/README.md) serta [OpenTelemetry](../../../monitoring-and-observability/opentelemetry/README.md)):

- **Edge & Nginx**: `nginx_http_requests_total` (berdasarkan status `2xx/429/502/504`), `nginx_connections_active`, serta `nginx_upstream_response_time_seconds` (P95/P99). Lonjakan `502/504` menunjukkan pod Go kewalahan atau timeout upstream terlampaui.
- **Rate Limiter & Waiting Room**: Rasio penolakan `429 Too Many Requests`, panjang antrean aktif `queue:waiting:{event_id}`, dan *admission release rate* (user dilepas per menit).
- **Backend API (Go + Gin)**: Request latency P50/P95/P99 per route, error rate `5xx`, jumlah goroutine aktif (`go_goroutines`), dan durasi pause Garbage Collector.
- **Redis**: Command latency P99 (harus < 2ms), rasio *cache hit/miss*, penggunaan memori terhadap `maxmemory`, dan metrik `evicted_keys` (harus `0` untuk cluster yang menyimpan lock/queue).
- **RabbitMQ & Worker**: `rabbitmq_queue_messages_ready` (kedalaman backlog), `rabbitmq_queue_messages_unacked`, laju konsumsi (*consumer throughput*), dan jumlah pesan masuk ke Dead Letter Queue (`*.dlq` — wajib memicu alert jika > 0).
- **PgBouncer & PostgreSQL**: Utilisasi pool PgBouncer (`cl_waiting` harus mendekati `0`), `pg_stat_activity` koneksi yang tertahan pada wait event `Lock`, lag replikasi Read Replica (`pg_stat_replication` dalam milidetik), dan CPU/IOPS disk Primary.
- **Payment Gateway**: Latensi panggilan outbound ke vendor, rasio timeout/error API eksternal, dan selisih waktu antara pengiriman webhook hingga status order berubah menjadi `PAID`.

## 9. Studi Kasus Industri Nyata

### Evolusi Arsitektur Platform Ticketing dari Monolith Sinkron ke Pipeline 100.000 Concurrent Users

- **Tantangan Rekayasa Riil (The Problem)**:
  Sebuah platform ticketing konser mengoperasikan 6 server backend monolitik di balik 1 instance Nginx tunggal yang terhubung langsung ke 1 server PostgreSQL Primary (batas 250 koneksi). Ketika penjualan 5.000 tiket konser internasional dibuka pukul 10:00 WIB dan 100.000 pengguna mengakses sistem bersamaan:
  1. Pada detik ke-3, seluruh 250 koneksi PostgreSQL habis terpakai karena setiap request reservasi menahan transaksi sambil memanggil API Payment Gateway (rata-rata 1,2 detik).
  2. Pada detik ke-12, satu-satunya node Nginx mengalami saturasi *ephemeral ports* dan CPU 100% akibat TLS handshake tanpa *upstream keepalive*, menghasilkan 78% respons `502/504`.
  3. Tim mencoba menambah 10 server baru secara darurat, tetapi kunci kursi yang tersimpan di RAM lokal gagal tersinkronisasi sehingga memicu puluhan kasus kursi ganda.

- **Implementasi Solusi Industri (The Architectural Solution)**:
  1. **Edge HA & Pengendalian Lonjakan**: Nginx di-deploy menjadi 3 node Active-Active di belakang Cloud NLB dengan `least_conn`, `keepalive 256`, dan edge rate limiting. Di belakangnya, ditambahkan Redis Token Bucket per user dan Virtual Waiting Room yang membatasi laju masuk ke jalur checkout pada 1.500 pengguna per menit.
  2. **Backend Stateless + Fast-Path Redis**: Aplikasi Go + Gin direfaktor menjadi 100% stateless dengan Layered Architecture (`Handler -> Service -> Repository`). Seluruh kunci kursi dan counter stok cepat dipindahkan ke Redis Sentinel lintas AZ.
  3. **Pemisahan Sync/Async dengan RabbitMQ & PgBouncer**: Pembuatan reservasi + pengurangan stok dilakukan dalam transaksi singkat (< 10ms) via PgBouncer ke PostgreSQL Primary Multi-AZ. Pemrosesan webhook pembayaran, pembuatan e-ticket PDF, email, dan pelepasan reservasi kedaluwarsa 10 menit dipindahkan seluruhnya ke cluster RabbitMQ 3-node (Quorum Queues) dan Go Worker Pool.

- **Dampak & Hasil Sistem (The Engineering Outcome)**:
  - Penjualan penuh 5.000 tiket di bawah tekanan 100.000 concurrent users berjalan mulus tanpa *downtime* (`0` kejadian `502/504` pada pengguna yang lolos waiting room).
  - Utilisasi koneksi PostgreSQL Primary terjaga stabil di bawah 40% sepanjang puncak penjualan berkat PgBouncer dan penyaringan Redis.
  - Kasus *overselling* dan kursi ganda turun menjadi **0 tiket**, sementara pengiriman 5.000 e-ticket selesai diproses secara asinkron oleh worker pool tanpa sedikit pun memperlambat jalur checkout.

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **Mengaktifkan Nginx `keepalive` Tanpa `proxy_http_version 1.1` dan `Connection ""`**:
   Secara bawaan Nginx memakai HTTP/1.0 ke upstream dan meneruskan header `Connection: close`. Akibatnya, direktif `keepalive 256` tidak pernah bekerja dan server kehabisan *ephemeral ports* (`TIME_WAIT`) saat lonjakan tinggi.  
   *Solusi*: Selalu pasangkan `keepalive` di blok `upstream` dengan `proxy_http_version 1.1;` dan `proxy_set_header Connection "";` di blok `location`.
2. **Menyembunyikan Kebocoran State Lokal di Balik Sticky Session**:
   Mengaktifkan `ip_hash` atau cookie *sticky session* di Nginx untuk mengakali sesi/lock yang tersimpan di RAM pod. Ini membuat beban antar-pod timpang (karena banyak pengguna berada di balik 1 IP NAT operator seluler) dan seluruh state tetap hilang saat pod di-restart.  
   *Solusi*: Hapus seluruh *in-memory state* dari pod Go, pindahkan ke Redis/PostgreSQL, dan gunakan algoritma `least_conn`.
3. **Memanggil API Payment Gateway di Dalam Transaksi Database**:
   Menahan `BEGIN ... COMMIT` PostgreSQL sambil menunggu respons HTTP Payment Gateway membuat satu jeda jaringan 3 detik mengunci slot koneksi dan baris stok bagi ribuan pengguna lain.  
   *Solusi*: Selesaikan transaksi reservasi lokal dan `COMMIT` terlebih dahulu, baru panggil Payment Gateway di luar transaksi (dan proses settlement secara asinkron via webhook + RabbitMQ).
4. **Menjadikan Redis atau PgBouncer sebagai SPOF Baru**:
   Tim sudah membuat Go API dan PostgreSQL Multi-AZ, tetapi lupa bahwa seluruh trafik melewati 1 node Redis tunggal atau 1 kontainer PgBouncer tunggal. Saat satu node itu restart, seluruh platform lumpuh.  
   *Solusi*: Pastikan setiap komponen infrastruktur di jalur kritis (Nginx, Redis, RabbitMQ, PgBouncer, PostgreSQL) berjalan multi-node lintas AZ dengan mekanisme failover otomatis yang rutin diuji.
5. **Menyamakan Redis Eviction Policy untuk Cache dan State Kritis**:
   Menempatkan cache katalog event (`allkeys-lru`) di instance Redis yang sama dengan kunci kursi (`lock:seat:*`) dan antrean waiting room (`queue:waiting:*`). Saat RAM penuh, Redis bisa menggusur (*evict*) kunci kursi aktif secara diam-diam!  
   *Solusi*: Pisahkan instance/cluster Redis untuk **Cache** (`allkeys-lru`) dari Redis untuk **Coordination/Lock/Queue** (`noeviction`).

## 11. Rangkuman Singkat

1. **Pipeline Berlapis Menjaga Database Tetap Hidup**: Alur `Client -> Nginx -> Rate Limiter -> Waiting Room -> Stateless Go API -> Redis -> RabbitMQ -> Worker -> PostgreSQL (+ PgBouncer) -> Payment Gateway` memastikan hanya trafik valid dan terukur yang menyentuh database transaksional.
2. **Tegas Memisahkan Jalur Sync dan Async**: Pertahankan jalur sinkron hanya untuk respons kritis pengguna (validasi antrean, reservasi + countdown 10 menit, fast-ack webhook), dan serahkan proses lambat/rawan gagal (settlement, PDF e-ticket, email, expiry) ke RabbitMQ Worker.
3. **Stateless Memungkinkan Horizontal Scaling Sejati**: API Go + Gin dan Worker diskalakan horizontal (*scale-out*) karena seluruh shared state dieksternalisasi ke Redis dan PostgreSQL, sedangkan PostgreSQL Primary dimulai dengan *scale-up* + PgBouncer + Read Replica untuk bacaan.
4. **Eliminasi SPOF di Setiap Lapisan**: High availability tidak cukup hanya di level aplikasi; Nginx HA, Redis Sentinel/Cluster, RabbitMQ Quorum Queues, multi-PgBouncer, dan PostgreSQL Primary-Standby Multi-AZ wajib berjalan bersamaan.
5. **Interview Takeaway**: Saat diminta merancang arsitektur ticketing di interview senior backend, mulailah dengan menjelaskan *mengapa* trafik 100.000 pengguna tidak boleh langsung menghantam PostgreSQL, tunjukkan batas tegas **Sync vs Async**, jelaskan syarat **stateless backend**, dan tutup dengan cara menghilangkan **SPOF serta bottleneck** di setiap layer.

---

**Navigasi Bab:**
- Bab Sebelumnya: [01. Introduction to High-Throughput Systems](../01-high-throughput-fundamentals/README.md)
- Bab Selanjutnya: [03. Concurrency Control & Race Condition](../03-concurrency-control/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
