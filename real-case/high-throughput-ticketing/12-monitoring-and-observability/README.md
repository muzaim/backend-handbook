# 12. Monitoring & Observability pada Sistem Ticketing High-Throughput

> Baca versi bahasa Inggris: [English Version](README.en.md)

## 1. Skenario Sistem Nyata

Saat penjualan **5.000 tiket konser** dibuka pukul 10:00:00 WIB kepada **100.000 pengguna konkuren**, tim engineering memantau server hanya melalui *dashboard* infrastruktur bawaan cloud yang menampilkan rata-rata CPU (*average CPU*) 42% dan *average response time* 85 ms. Dari tampilan sekilas tersebut, sistem tampak sehat.

Namun pada pukul 10:01:30 WIB, media sosial mulai dibanjiri keluhan pembeli yang gagal checkout, layar pembayaran berputar tanpa henti (*infinite spinner*), dan e-ticket tidak kunjung diterima. Saat tim membuka terminal dan mencoba melakukan `kubectl logs` secara manual pada 24 pod Gin API dan 12 pod RabbitMQ worker, ribuan baris teks polos tidak terstruktur mengalir terlalu cepat untuk dibaca:

```text
2026-05-01 10:01:31 ERROR failed to reserve ticket: context deadline exceeded
2026-05-01 10:01:31 INFO user 88412 requested seat A1
2026-05-01 10:01:31 ERROR pq: canceling statement due to lock timeout
2026-05-01 10:01:31 WARN payment webhook retry #3
```

Tanpa observabilitas terpadu, tim terjebak dalam **4 titik buta fatal** di tengah puncak *flash sale*:

1. **Rata-rata Latensi Menipu (*Mean Latency Blindness*)**: *Average latency* terlihat 85 ms karena 92% trafik ditolak sangat cepat (3 ms) oleh Redis Rate Limiter (`429 Too Many Requests`) dan stok habis (`409 Conflict`). Sementara itu, **8% pengguna yang benar-benar lolos ke PostgreSQL** mengalami **P99 latency 6.800 ms** hingga melewati batas timeout gateway.
2. **Error Rate Tercampur (*4xx vs 5xx Noise*)**: Dashboard lama menghitung seluruh status HTTP `>= 400` sebagai "Error Rate 78%". Tim tidak bisa membedakan apakah sistem sedang sehat menolak lonjakan trafik normal (`409 Conflict` karena kursi `A1` sudah dikunci user lain, `429` dari Waiting Room) atau benar-benar rusak akibat `500`/`503`/`504`.
3. **Bottleneck Tak Terlihat di Lapisan Hilir**: CPU pod Go hanya 42% karena goroutine tidak sedang menghitung—melainkan **tertidur menunggu koneksi PgBouncer (`cl_waiting = 185`)** dan antrean `ticketing.orders` di RabbitMQ sudah menumpuk 14.000 pesan dengan ratusan pesan masuk ke Dead Letter Queue (`*.dlq`).
4. **Putusnya Jejak Transaksi Lintas Layanan**: Ketika satu pembeli mengeluh *"saldo terpotong untuk reservasi `res_9f2a`, tapi e-ticket belum muncul"*, tidak ada `trace_id` yang menghubungkan request awal di Gin API -> Redis -> pesan RabbitMQ -> Payment Worker -> query PostgreSQL. Investigasi memakan waktu 45 menit saat seluruh 5.000 tiket seharusnya sudah ludes dalam 5 menit.

**Solusi dengan Observability Tiga Pilar (Metrics + Structured Logs + Distributed Traces):**
Sistem dilengkapi **Prometheus** untuk metrik *time-series* RED/USE secara *real-time*, **Structured JSON Logging (`log/slog`)** yang selalu menyertakan `trace_id` dan `reservation_id`, **OpenTelemetry** untuk propagasi konteks `traceparent` menembus Gin API -> Redis -> AMQP headers RabbitMQ -> Worker -> PostgreSQL, **Grafana Flash-Sale War Room Dashboard** dengan *exemplar drilldown*, serta **Prometheus AlertManager** berbasis gejala (*symptom-based*) yang *actionable* tanpa *alert fatigue*.

---

## 2. Apa Itu dan Buat Apa?

**Monitoring** menjawab pertanyaan *"Apakah sistem saat ini sehat atau bermasalah?"* berdasarkan indikator yang sudah kita ketahui sebelumnya (RPS, latensi, error rate, utilisasi pool). **Observability** melangkah lebih jauh: kemampuan memahami *mengapa* perilaku tak terduga terjadi di dalam sistem terdistribusi hanya dari sinyal telemetri yang dipancarkannya—tanpa perlu men-deploy kode *debugging* baru saat insiden berlangsung.

### A. Tiga Pilar Observability (*The Three Pillars*)

| Pilar | Fokus Utama | Peran pada Ticketing Flash Sale | Alat Standar | Referensi Fondasi |
| :--- | :--- | :--- | :--- | :--- |
| **1. Metrics** | Angka agregat *time-series* berbiaya murah | Mendeteksi lonjakan P99 latency, rasio `5xx`, saturasi `sql.DBStats`, PgBouncer `cl_waiting`, dan *queue lag* RabbitMQ secara *real-time* | **Prometheus + Grafana** | [Prometheus](../../../monitoring-and-observability/prometheus/README.md) & [Grafana](../../../monitoring-and-observability/grafana/README.md) |
| **2. Structured Logs** | Catatan kejadian diskret berformat JSON terindeks | Merekam detail konteks per insiden (`trace_id`, `reservation_id`, `order_id`, `tier_id`, `err_code`) agar mudah difilter dan diaudit | **`log/slog` + Loki / ELK** | [Centralized Logging](../../../monitoring-and-observability/centralized-logging/README.md) |
| **3. Distributed Traces** | Alur kausal 1 request melintasi banyak service | Melacak tepat di *hop* mana waktu terbuang—apakah di validasi Redis (1 ms), tunggu antrean RabbitMQ (1.400 ms), atau `SELECT ... FOR UPDATE` PostgreSQL (820 ms) | **OpenTelemetry + Tempo / Jaeger** | [OpenTelemetry](../../../monitoring-and-observability/opentelemetry/README.md) |

Ketiga pilar ini bekerja sebagai satu kesatuan korelasi (*correlation loop*):
- **Metrics** membunyikan alarm (*"P99 `POST /api/v1/reservations` naik dari 45 ms ke 1.800 ms!"*).
- **Exemplars / Traces** langsung membawa engineer dari grafik lonjakan P99 menuju 1 *trace* spesifik (`trace_id=4bf92f3577b34da6a3ce929d0e0e4736`) yang memperlihatkan span `pg.exec UPDATE ticket_tiers` memakan 1.650 ms.
- **Structured Logs** difilter dengan `trace_id` yang sama untuk membaca detail error bisnis, `reservation_id`, dan kode error PostgreSQL (`55P03` lock not available).

### B. Arsitektur Prometheus, Grafana, & OpenTelemetry

#### 1. Prometheus (Pull Scrape Model & 3 Tipe Metrik Inti)
Prometheus menggunakan **pull model**: server Prometheus secara berkala melakukan HTTP `GET /metrics` ke setiap pod Go (misalnya setiap `15s` di hari normal, atau dipercepat menjadi `5s` selama jendela *flash sale* 30 menit), lalu menyimpan sampel ke TSDB (*Time-Series Database*).

Tiga tipe metrik utama yang wajib dikuasai:
- **Counter** (monotonik hanya naik, reset saat pod restart): Dipakai untuk total request (`http_requests_total`), total reservasi gagal/sukses (`ticketing_reservations_total`), total error DB. Selalu dibaca di PromQL dengan `rate()` atau `increase()`.
- **Gauge** (nilai sesaat yang bisa naik dan turun): Dipakai untuk koneksi DB aktif (`db_sql_in_use_connections`), goroutine berjalan (`go_goroutines`), sisa stok (`ticketing_tier_stock_remaining`), dan kedalaman antrean (`rabbitmq_queue_messages_ready`).
- **Histogram** (mengelompokkan nilai ke dalam *bucket* kumulatif seperti `10ms`, `25ms`, `50ms`, `100ms`, `250ms`, `500ms`, `1s`, `2.5s`): Dipakai untuk mengukur latensi (`http_request_duration_seconds`). Keunggulan besar Histogram dibanding *Summary* adalah **bisa diagregasi lintas 24 pod** menggunakan `histogram_quantile(0.99, sum by (le) (rate(..._bucket[1m])))`.

#### 2. Grafana (Visualisasi War Room & Drilldown)
Grafana bertindak sebagai lapisan visualisasi terpadu yang menarik data dari Prometheus (metrics), Tempo/Jaeger (traces), dan Loki/Elasticsearch (logs). Fitur **Exemplars** di Prometheus + Grafana menempelkan `trace_id` langsung pada titik-titik *bucket* Histogram yang lambat, sehingga engineer cukup mengklik satu titik anomali di grafik P99 untuk membuka *waterfall trace* lengkapnya.

#### 3. OpenTelemetry (Vendor-Neutral Instrumentation & W3C Trace Propagation)
OpenTelemetry (OTel) menyediakan SDK standar untuk menghasilkan *span* dan menyebarkan header W3C `traceparent` (`00-<trace_id>-<span_id>-01`) di setiap batas jaringan:
- **Synchronous HTTP / Redis / SQL**: Propagasi berjalan lewat `context.Context` Go dan HTTP headers.
- **Asynchronous RabbitMQ**: Karena worker berjalan di proses dan waktu terpisah, producer **wajib menyuntikkan (*inject*)** `traceparent` ke `amqp.Publishing.Headers`, lalu consumer **mengekstrak (*extract*)** header tersebut menjadi parent context baru sebelum memproses pesan dan mengeksekusi query PostgreSQL.

### C. Metodologi RED & USE pada Ticketing Flash Sale

Dua kerangka sinyal standar industri ini saling melengkapi:
- **RED Method** (untuk layanan *request-driven* seperti Gin API & Payment Webhook):
  1. **R — Rate**: Jumlah request per detik (RPS) per rute dan per hasil bisnis.
  2. **E — Errors**: Persentase kegagalan **yang memisahkan `5xx` (kerusakan sistem) dari `4xx` normal (`409 Conflict`, `429 Too Many Requests`)**.
  3. **D — Duration**: Distribusi latensi **P50, P95, dan P99** (bukan rata-rata!).
- **USE Method** (untuk sumber daya infrastruktur: CPU, Memori Go, PostgreSQL/PgBouncer, Redis, RabbitMQ):
  1. **U — Utilization**: Persentase kapasitas yang terpakai (CPU pod, heap Go, `in_use / max_open` DB pool).
  2. **S — Saturation**: Panjang antrean pekerjaan yang terpaksa menunggu (`db_sql_wait_count_total`, PgBouncer `cl_waiting`, PostgreSQL lock waits, `rabbitmq_queue_messages_ready`).
  3. **E — Errors**: Error tingkat resource (OOM kill, connection refused, dead-lettered messages di `*.dlq`).

---

## 3. Kenapa Harus Pakai Ini di High-Throughput?

Pada sistem ticketing dengan **100.000 pengguna konkuren memperebutkan 5.000 tiket**:

1. **Jendela Penjualan Sangat Singkat (3–10 Menit)**: Seluruh omzet konser bisa ditentukan dalam 300 detik pertama. Tim tidak punya waktu melakukan *trial-and-error* 30 menit—bottleneck (misalnya PgBouncer saturasi atau worker macet) harus terdeteksi dalam **< 30 detik** sejak gejala pertama muncul.
2. **Distribusi Trafik Sangat Miring (*Bimodal Latency*)**: Sebanyak 95% request ditolak cepat di lapisan Redis/Rate Limiter dalam 2–5 ms, sementara 5% request kritis menyentuh PostgreSQL. Hanya metrik **persentil P95/P99 per rute & per status code** yang mampu menangkap degradasi jalur transaksi pembeli yang sesungguhnya.
3. **Alur Transaksi Bersifat Asinkron & Multi-Hop**: Setelah Bab 06–10 memisahkan pemesanan dan webhook pembayaran lewat RabbitMQ (`ticketing.orders`, `ticketing.reservations`, `ticketing.webhooks`), HTTP `202 Accepted` dari API tidak lagi menjamin tiket berhasil diproses. Tanpa memantau *queue lag*, DLQ, dan *distributed trace* lintas AMQP header, sistem bisa terlihat "200 OK" di API padahal ribuan pembayaran menumpuk macet di worker.
4. **Mencegah *Alert Fatigue* di Ruang War Room**: Jika alert berbunyi setiap kali `409 Conflict` atau `429 Too Many Requests` melonjak saat *flash sale*, channel Slack/PagerDuty tim akan tenggelam oleh ratusan notifikasi palsu tepat ketika alert kritis (`5xx > 1%` atau `DLQ > 0`) justru butuh perhatian seketika.

---

## 4. Cara Kerjanya

### A. Alur End-to-End Telemetri & Propagasi `traceparent` (API -> Redis -> RabbitMQ -> Worker -> PostgreSQL)

Diagram di bawah menunjukkan bagaimana satu request reservasi tiket melintasi seluruh layanan dengan satu `trace_id` utuh sambil secara paralel memancarkan **Metrics** ke Prometheus, **JSON Logs** ke Loki, dan **Spans** ke OTel Collector:

```text
+---------------------------------------------------------------------------------+
|                         CLIENT / BROWSER (100k Users)                           |
+----------------------------------------+----------------------------------------+
                                         | HTTP POST /api/v1/reservations
                                         v
+---------------------------------------------------------------------------------+
|                          NGINX LOAD BALANCER / EDGE                             |
|       Generate/Forward W3C Header: traceparent: 00-4bf92f...-00f067...-01       |
+----------------------------------------+----------------------------------------+
                                         |
                                         v
+---------------------------------------------------------------------------------+
|                         TICKETING API POD (Go + Gin)                            |
|  [OTel Middleware] -> [Prom RED Middleware] -> [slog Context Logger]            |
|  Span 1: HTTP POST /api/v1/reservations (trace_id=4bf92f...)                    |
|     |                                                                           |
|     +---> [Span 2: Redis Lua] DECR stock:tier:VIP & SET lock:seat:ev1:A1        |
|     |                                                                           |
|     +---> [Span 3: AMQP Publish] Exchange: ticketing.orders                     |
|             Inject traceparent into amqp.Publishing.Headers!                    |
+---+---------------------------+-----------------------------------+-------------+
    |                           |                                   |
    | GET /metrics (pull 5-15s) | stdout JSON logs                  | AMQP Message
    | (RED + sql.DBStats + Go)  | {"trace_id":"4bf92f...",          | Headers:
    |                           |  "reservation_id":"res_9f2a"}     | {traceparent:...}
    v                           v                                   v
+---------------+       +---------------+                 +-----------------------+
|  PROMETHEUS   |       | LOKI / ELK    |                 |   RABBITMQ BROKER     |
|  (TSDB +      |       | (Log Index)   |                 | ticketing.orders      |
|  AlertManager)|       +-------+-------+                 | ticketing.webhooks    |
+-------+-------+               |                         | ticketing.dlx (*.dlq) |
        |                       |                         +-----------+-----------+
        | PromQL + Exemplars    | LogQL by trace_id                   |
        v                       v                                     v
+---------------------------------------+                 +-----------------------+
|       GRAFANA WAR ROOM DASHBOARD      |                 |  GO WORKER POD        |
|   Metrics <--> Traces <--> JSON Logs  |                 |  Extract traceparent  |
+-------------------+-------------------+                 |  from amqp.Delivery   |
                    ^                                     |  Span 4: Consume Msg  |
                    | OTLP gRPC (port 4317)               |    |                  |
        +-----------+-----------+                         |    +-> Span 5: PG SQL |
        |  OTEL COLLECTOR       | <-----------------------+    (via PgBouncer)    |
        |  -> Tempo / Jaeger    |   Export spans from API      UPDATE ticket_tiers|
        +-----------------------+   and Worker asynchronously  INSERT reservations|
```

### B. Cara Kerja Korelasi 3 Pilar Saat Investigasi Insiden (< 2 Menit)

```text
1. ALERT FIRES (Prometheus AlertManager -> Slack/PagerDuty)
   [CRITICAL] TicketingHighP99Latency: P99 POST /api/v1/reservations = 1.92s (> 0.5s for 2m)
          |
          v
2. METRICS CHECK (Grafana War Room Dashboard)
   - Row 2 (API): 5xx = 2.4%, 409/429 = normal, P99 spike on POST /api/v1/reservations
   - Row 3 (DB):  db_sql_in_use = 25/25 (100%!), PgBouncer cl_waiting = 140
   - Click Prometheus Exemplar dot on P99 graph --> trace_id = 4bf92f3577b34da6...
          |
          v
3. DISTRIBUTED TRACE WATERFALL (Tempo / Jaeger)
   Span 1: POST /api/v1/reservations       [========================================] 1,920 ms
     Span 2: redis.evalsha (stock check)   [=]                                           2 ms
     Span 3: pgbouncer.acquire_conn        [======================]                  1,120 ms
     Span 4: pg.query SELECT FOR UPDATE    [================]                          785 ms
          |
          v
4. STRUCTURED LOGS DRILLDOWN (Loki: {app="ticketing-api"} | json | trace_id="4bf92f35...")
   {"level":"ERROR","trace_id":"4bf92f35...","reservation_id":"res_9f2a","tier_id":"VIP",
    "route":"/api/v1/reservations","db_wait_ms":1120,"err":"pq: lock timeout"}
          |
          v
5. ROOT CAUSE TERIDENTIFIKASI:
   Satu baris hot ticket_tiers terkunci terlalu lama akibat transaksi lama yang menyertakan
   panggilan HTTP eksternal -> pool PgBouncer saturasi -> tindakan mitigasi langsung diambil!
```

### C. Mekanisme Pemisahan Status Code `4xx` vs `5xx` pada Flash Sale

Pada *flash sale* tiket, status HTTP `4xx` tertentu bukanlah kerusakan sistem melainkan **mekanisme pertahanan yang bekerja dengan benar**:

```text
Inbound 20,000 RPS during Flash Sale
   |
   +--> ~12,000 RPS -> HTTP 429 Too Many Requests  (Rate Limiter / Waiting Room bekerja!)
   +--> ~6,500 RPS  -> HTTP 409 Conflict           (Kursi A1 sudah dikunci / stok habis -> normal!)
   +--> ~1,485 RPS  -> HTTP 200 / 201 / 202        (Transaksi valid lolos -> sukses!)
   +--> ~15 RPS     -> HTTP 500 / 502 / 503 / 504  (ERROR KRITIS! DB timeout, panic, broker down)
                                                    --> Hanya grup ini yang memicu Page Critical!
```

---

## 5. Cuplikan Logika Inti (Implementasi di Go, PromQL, & AlertManager)

Seluruh kode di bawah ini menggunakan stack kanonis sistem ticketing (**Go + Gin + `prometheus/client_golang` + `log/slog` + OpenTelemetry SDK + RabbitMQ `amqp091-go` + `database/sql`**) dan dirancang agar siap diintegrasikan langsung ke produksi.

### A. Gin Prometheus Middleware + Business Metrics (Anti High-Cardinality)

```go
package observability

import (
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

// HTTPMetrics menampung sinyal RED (Rate, Errors, Duration) + In-Flight Saturation.
type HTTPMetrics struct {
	RequestsTotal    *prometheus.CounterVec
	RequestDuration  *prometheus.HistogramVec
	RequestsInFlight prometheus.Gauge
	Reservations     *prometheus.CounterVec
}

func NewHTTPMetrics(reg prometheus.Registerer) *HTTPMetrics {
	factory := promauto.With(reg)
	return &HTTPMetrics{
		RequestsTotal: factory.NewCounterVec(
			prometheus.CounterOpts{
				Name: "http_requests_total",
				Help: "Total HTTP requests processed, partitioned by method, route template, status, and class.",
			},
			[]string{"method", "route", "status", "status_class"},
		),
		RequestDuration: factory.NewHistogramVec(
			prometheus.HistogramOpts{
				Name: "http_request_duration_seconds",
				Help: "HTTP request latency distribution in seconds.",
				// Bucket dioptimalkan untuk SLO ticketing (5ms hingga 5s)
				Buckets: []float64{0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0},
			},
			[]string{"method", "route", "status_class"},
		),
		RequestsInFlight: factory.NewGauge(
			prometheus.GaugeOpts{
				Name: "http_requests_in_flight",
				Help: "Current number of HTTP requests actively being served by this pod.",
			},
		),
		Reservations: factory.NewCounterVec(
			prometheus.CounterOpts{
				Name: "ticketing_reservations_total",
				Help: "Business outcome counter for reservation attempts (success, sold_out, seat_locked, rate_limited, error).",
			},
			[]string{"tier_id", "result"},
		),
	}
}

// GinPrometheusMiddleware merekam metrik RED dengan proteksi high-cardinality.
func (m *HTTPMetrics) GinPrometheusMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()
		m.RequestsInFlight.Inc()
		defer m.RequestsInFlight.Dec()

		c.Next()

		// KRITIS: Gunakan c.FullPath() ("/api/v1/events/:event_id/seats/:seat_code"),
		// JANGAN c.Request.URL.Path ("/api/v1/events/ev1/seats/A1") agar tidak terjadi
		// ledakan kardinalitas label di Prometheus TSDB!
		route := c.FullPath()
		if route == "" {
			route = "unmatched"
		}

		statusCode := c.Writer.Status()
		statusStr := strconv.Itoa(statusCode)
		statusClass := strconv.Itoa(statusCode/100) + "xx" // "2xx", "4xx", "5xx"
		duration := time.Since(start).Seconds()

		m.RequestsTotal.WithLabelValues(c.Request.Method, route, statusStr, statusClass).Inc()
		m.RequestDuration.WithLabelValues(c.Request.Method, route, statusClass).Observe(duration)
	}
}
```

#### Penjelasan Cara Kerja Kode (A)
1. **Proteksi Kardinalitas dengan `c.FullPath()`**: Jika kita memakai URL mentah seperti `/api/v1/reservations/res_99182`, 100.000 request akan menciptakan 100.000 *time series* unik di memori Prometheus hingga Prometheus mengalami OOM (*Out of Memory*). `c.FullPath()` selalu mengembalikan pola rute Gin (`/api/v1/reservations/:id`), sehingga jumlah *time series* tetap konstan.
2. **Label `status` & `status_class` Sekaligus**: `status_class` (`2xx`, `4xx`, `5xx`) mempermudah query agregasi global dan menjaga jumlah bucket Histogram tetap kecil, sementara `status` di `http_requests_total` memungkinkan dashboard membedakan secara presisi antara `409` (kursi/stok berebut), `429` (rate limit), dan `500`/`503`/`504`.
3. **Bucket Histogram Terkalibrasi**: Bucket dimulai dari `5ms` (jalur cepat Redis) hingga `5s` (jalur timeout) agar estimasi `histogram_quantile(0.95, ...)` dan `histogram_quantile(0.99, ...)` akurat tanpa interpolasi kasar.
4. **Custom Registry (`prometheus.Registerer`)**: Menerima `reg` lewat *dependency injection* alih-alih global registry memudahkan *unit test* tanpa bentrokan registrasi metrik ganda.

---

### B. Structured JSON Logger (`log/slog`) Terkorelasi dengan `trace_id` & `reservation_id`

```go
package observability

import (
	"context"
	"log/slog"
	"os"
	"time"

	"github.com/gin-gonic/gin"
	"go.opentelemetry.io/otel/trace"
)

type ctxKey string

const (
	ctxKeyReservationID ctxKey = "reservation_id"
	ctxKeyEventID       ctxKey = "event_id"
)

// NewJSONLogger menginisialisasi logger JSON standar produksi ke stdout.
func NewJSONLogger(serviceName, env string) *slog.Logger {
	handler := slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelInfo,
	})
	return slog.New(handler).With(
		slog.String("service", serviceName),
		slog.String("env", env),
	)
}

// WithDomainFields menyisipkan konteks bisnis ke context.Context agar ikut tercetak di log hilir.
func WithDomainFields(ctx context.Context, eventID, reservationID string) context.Context {
	if eventID != "" {
		ctx = context.WithValue(ctx, ctxKeyEventID, eventID)
	}
	if reservationID != "" {
		ctx = context.WithValue(ctx, ctxKeyReservationID, reservationID)
	}
	return ctx
}

// LoggerFromContext otomatis melampirkan trace_id, span_id, event_id, dan reservation_id.
func LoggerFromContext(ctx context.Context, base *slog.Logger) *slog.Logger {
	attrs := make([]any, 0, 8)

	if spanCtx := trace.SpanContextFromContext(ctx); spanCtx.IsValid() {
		attrs = append(attrs,
			slog.String("trace_id", spanCtx.TraceID().String()),
			slog.String("span_id", spanCtx.SpanID().String()),
		)
	}
	if eventID, ok := ctx.Value(ctxKeyEventID).(string); ok && eventID != "" {
		attrs = append(attrs, slog.String("event_id", eventID))
	}
	if resID, ok := ctx.Value(ctxKeyReservationID).(string); ok && resID != "" {
		attrs = append(attrs, slog.String("reservation_id", resID))
	}

	return base.With(attrs...)
}

// GinStructuredLogMiddleware mencetak 1 ringkasan log akses JSON terstruktur per request.
func GinStructuredLogMiddleware(baseLogger *slog.Logger) gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()
		c.Next()

		status := c.Writer.Status()
		latencyMs := float64(time.Since(start).Microseconds()) / 1000.0
		ctx := c.Request.Context()
		logger := LoggerFromContext(ctx, baseLogger)

		level := slog.LevelInfo
		if status >= 500 {
			level = slog.LevelError
		} else if status == 429 || status == 409 {
			// Catatan: Pada beban 100k RPS, pertimbangkan sampling log 409/429 agar biaya log tidak meledak.
			level = slog.LevelWarn
		}

		logger.Log(ctx, level, "http_request_completed",
			slog.String("method", c.Request.Method),
			slog.String("route", c.FullPath()),
			slog.Int("status", status),
			slog.Float64("latency_ms", latencyMs),
			slog.String("client_ip", c.ClientIP()),
		)
	}
}
```

#### Contoh Output Log JSON di Produksi (Siap Diindeks Loki / ELK)
```json
{
  "time": "2026-05-01T10:01:32.418Z",
  "level": "ERROR",
  "msg": "reservation_db_lock_timeout",
  "service": "ticketing-api",
  "env": "production",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "event_id": "ev_concert_2026",
  "reservation_id": "res_9f2a77c1",
  "tier_id": "VIP",
  "error": "pq: canceling statement due to lock timeout"
}
```

#### Penjelasan Cara Kerja Kode (B)
1. **Zero Regex Parsing**: `slog.NewJSONHandler` menghasilkan satu objek JSON valid per baris ke `stdout`. Agen pengumpul log (*Fluent Bit* / *Promtail*) langsung mem-parse field tanpa aturan regex yang rapuh.
2. **Korelasi Otomatis ke OpenTelemetry**: `trace.SpanContextFromContext(ctx)` menarik `trace_id` dan `span_id` aktif dari OpenTelemetry *span* yang sedang berjalan. Developer di lapisan handler/service/repository cukup memanggil `LoggerFromContext(ctx, log).Error(...)` tanpa repot mengoper `trace_id` secara manual di setiap tanda tangan fungsi.
3. **Pengayaan Domain (`WithDomainFields`)**: Begitu ID reservasi dibuat atau diterima, menyimpannya ke `context.Context` memastikan seluruh log di lapisan service, Redis, dan PostgreSQL otomatis membawa `reservation_id` dan `event_id`.

---

### C. OpenTelemetry Tracing: Gin Middleware + Propagasi `traceparent` Lewat RabbitMQ AMQP Headers -> Worker -> PostgreSQL

Bagian paling sering terlupakan dalam sistem berbasis *message queue* adalah **propagasi konteks asinkron**. Tanpa penyuntikan (*inject*) dan ekstraksi (*extract*) header AMQP, *trace* akan terputus di RabbitMQ dan worker hanya akan menghasilkan *trace* yatim piatu yang terpisah dari HTTP request asalnya.

```go
package observability

import (
	"context"
	"fmt"

	"github.com/gin-gonic/gin"
	amqp "github.com/rabbitmq/amqp091-go"
	"go.opentelemetry.io/contrib/instrumentation/github.com/gin-gonic/gin/otelgin"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/codes"
	"go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
	"go.opentelemetry.io/otel/propagation"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.24.0"
	"go.opentelemetry.io/otel/trace"
)

// InitTracer menginisialisasi OpenTelemetry TracerProvider dengan OTLP gRPC exporter.
// Menggunakan ParentBased(TraceIDRatioBased(sampleRatio)) agar overhead tetap rendah saat flash sale.
func InitTracer(ctx context.Context, serviceName, otlpEndpoint string, sampleRatio float64) (*sdktrace.TracerProvider, error) {
	exporter, err := otlptracegrpc.New(ctx,
		otlptracegrpc.WithEndpoint(otlpEndpoint),
		otlptracegrpc.WithInsecure(), // Gunakan TLS di produksi lintas jaringan
	)
	if err != nil {
		return nil, fmt.Errorf("create otlp exporter: %w", err)
	}

	res, err := resource.New(ctx,
		resource.WithAttributes(semconv.ServiceName(serviceName)),
	)
	if err != nil {
		return nil, fmt.Errorf("create otel resource: %w", err)
	}

	tp := sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(exporter), // Kirim span secara batch asinkron, tidak memblokir request
		sdktrace.WithResource(res),
		sdktrace.WithSampler(sdktrace.ParentBased(sdktrace.TraceIDRatioBased(sampleRatio))),
	)

	otel.SetTracerProvider(tp)
	// Wajib daftarkan TraceContext (W3C traceparent) & Baggage sebagai global propagator
	otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
		propagation.TraceContext{},
		propagation.Baggage{},
	))
	return tp, nil
}

// GinTracingMiddleware membungkus middleware resmi otelgin untuk membuat root/child HTTP span.
func GinTracingMiddleware(serviceName string) gin.HandlerFunc {
	return otelgin.Middleware(serviceName)
}

// AMQPHeaderCarrier mengadaptasi amqp.Table agar kompatibel dengan propagation.TextMapCarrier.
type AMQPHeaderCarrier amqp.Table

func (c AMQPHeaderCarrier) Get(key string) string {
	if v, ok := c[key]; ok {
		if s, ok := v.(string); ok {
			return s
		}
	}
	return ""
}

func (c AMQPHeaderCarrier) Set(key, val string) {
	c[key] = val
}

func (c AMQPHeaderCarrier) Keys() []string {
	keys := make([]string, 0, len(c))
	for k := range c {
		keys = append(keys, k)
	}
	return keys
}

// PublishWithTrace menyuntikkan W3C traceparent dari context API ke AMQP headers sebelum publish.
func PublishWithTrace(
	ctx context.Context,
	ch *amqp.Channel,
	exchange, routingKey string,
	body []byte,
	reservationID string,
) error {
	tracer := otel.Tracer("ticketing-api/rabbitmq")
	ctx, span := tracer.Start(ctx, "rabbitmq.publish "+routingKey,
		trace.WithSpanKind(trace.SpanKindProducer),
		trace.WithAttributes(
			attribute.String("messaging.system", "rabbitmq"),
			attribute.String("messaging.destination.name", exchange),
			attribute.String("messaging.rabbitmq.destination.routing_key", routingKey),
			attribute.String("ticketing.reservation_id", reservationID),
		),
	)
	defer span.End()

	headers := amqp.Table{}
	// INJECT: Menulis header "traceparent" & "tracestate" ke dalam AMQP Headers
	otel.GetTextMapPropagator().Inject(ctx, AMQPHeaderCarrier(headers))

	err := ch.PublishWithContext(ctx, exchange, routingKey, false, false, amqp.Publishing{
		ContentType:  "application/json",
		DeliveryMode: amqp.Persistent,
		Headers:      headers,
		Body:         body,
	})
	if err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		return err
	}
	return nil
}

// ConsumeWithTrace mengekstrak traceparent di sisi Worker lalu meneruskan ctx ke PostgreSQL.
func ConsumeWithTrace(
	baseCtx context.Context,
	msg amqp.Delivery,
	queueName string,
	handler func(ctx context.Context, body []byte) error,
) error {
	headers := msg.Headers
	if headers == nil {
		headers = amqp.Table{}
	}
	// EXTRACT: Menghidupkan kembali parent trace_id dari API di dalam proses Worker!
	parentCtx := otel.GetTextMapPropagator().Extract(baseCtx, AMQPHeaderCarrier(headers))

	tracer := otel.Tracer("ticketing-worker/rabbitmq")
	ctx, span := tracer.Start(parentCtx, "rabbitmq.consume "+queueName,
		trace.WithSpanKind(trace.SpanKindConsumer),
		trace.WithAttributes(
			attribute.String("messaging.system", "rabbitmq"),
			attribute.String("messaging.source.name", queueName),
		),
	)
	defer span.End()

	// Di dalam handler, semua query PostgreSQL (via otelsql/otelpgx) dan Redis (via redisotel)
	// yang memakai ctx ini otomatis menjadi child span dari trace_id yang sama!
	if err := handler(ctx, msg.Body); err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		return err
	}
	return nil
}
```

#### Penjelasan Cara Kerja Kode (C)
1. **Batching & Head Sampling (`ParentBased(TraceIDRatioBased)`)**: Pada 20.000 RPS, mengirim 100% trace secara sinkron akan menghabiskan CPU dan bandwidth jaringan. `WithBatcher` mengirim span secara asinkron di background, sementara `sampleRatio = 0.05` (5% saat *flash sale*, ditambah *tail-based sampling* di OTel Collector untuk mempertahankan 100% trace yang error atau > 500 ms) menjaga overhead di bawah 2%.
2. **Jembatan AMQP (`AMQPHeaderCarrier`)**: OpenTelemetry menstandarkan propagasi menggunakan interface `TextMapCarrier` (`Get`, `Set`, `Keys`). Dengan mengadaptasi `amqp.Table`, `Inject()` otomatis menyisipkan kunci `traceparent` saat Gin API menerbitkan pesan ke `ticketing.orders`.
3. **Kesinambungan Trace hingga PostgreSQL**: Di sisi worker, `Extract()` membaca kembali `traceparent` dari `msg.Headers`. Saat `ctx` yang dihasilkan diteruskan ke repository PostgreSQL (menggunakan driver berinstrumentasi seperti `otelsql` atau `otelpgx`), *waterfall trace* di Grafana Tempo menampilkan satu garis waktu utuh: `Gin API -> Redis Lua -> RabbitMQ Publish -> Queue Wait -> Worker Consume -> PostgreSQL UPDATE ticket_tiers`.

---

### D. Custom Prometheus Collector untuk `sql.DBStats()` (PostgreSQL Connection Pool)

Prometheus client bawaan Go mengekspor metrik runtime (`go_goroutines`, `go_memstats_*`), namun **tidak otomatis mengekspor metrik pool koneksi `database/sql`**. Implementasi `prometheus.Collector` berikut membaca `db.Stats()` tepat saat Prometheus melakukan scrape tanpa membutuhkan goroutine polling tambahan:

```go
package observability

import (
	"database/sql"

	"github.com/prometheus/client_golang/prometheus"
)

// DBStatsCollector mengekspor metrik saturasi & utilisasi connection pool Go database/sql.
type DBStatsCollector struct {
	db              *sql.DB
	dbName          string
	maxOpenDesc     *prometheus.Desc
	openDesc        *prometheus.Desc
	inUseDesc       *prometheus.Desc
	idleDesc        *prometheus.Desc
	waitCountDesc   *prometheus.Desc
	waitDurDesc     *prometheus.Desc
	maxIdleClosed   *prometheus.Desc
	maxLifeClosed   *prometheus.Desc
}

func NewDBStatsCollector(db *sql.DB, dbName string) *DBStatsCollector {
	labels := prometheus.Labels{"db_name": dbName}
	return &DBStatsCollector{
		db:     db,
		dbName: dbName,
		maxOpenDesc: prometheus.NewDesc(
			"db_sql_max_open_connections",
			"Maximum number of open connections configured on the pool.",
			nil, labels,
		),
		openDesc: prometheus.NewDesc(
			"db_sql_open_connections",
			"Current number of established connections both in use and idle.",
			nil, labels,
		),
		inUseDesc: prometheus.NewDesc(
			"db_sql_in_use_connections",
			"Number of connections currently in use by active queries/transactions.",
			nil, labels,
		),
		idleDesc: prometheus.NewDesc(
			"db_sql_idle_connections",
			"Number of idle connections ready in the pool.",
			nil, labels,
		),
		waitCountDesc: prometheus.NewDesc(
			"db_sql_wait_count_total",
			"Total number of times a goroutine had to wait for a free connection from the pool.",
			nil, labels,
		),
		waitDurDesc: prometheus.NewDesc(
			"db_sql_wait_duration_seconds_total",
			"Total cumulative time blocked waiting for a free connection from the pool.",
			nil, labels,
		),
		maxIdleClosed: prometheus.NewDesc(
			"db_sql_max_idle_closed_total",
			"Total number of connections closed due to SetMaxIdleConns.",
			nil, labels,
		),
		maxLifeClosed: prometheus.NewDesc(
			"db_sql_max_lifetime_closed_total",
			"Total number of connections closed due to SetConnMaxLifetime.",
			nil, labels,
		),
	}
}

func (c *DBStatsCollector) Describe(ch chan<- *prometheus.Desc) {
	ch <- c.maxOpenDesc
	ch <- c.openDesc
	ch <- c.inUseDesc
	ch <- c.idleDesc
	ch <- c.waitCountDesc
	ch <- c.waitDurDesc
	ch <- c.maxIdleClosed
	ch <- c.maxLifeClosed
}

// Collect dipanggil oleh Prometheus setiap kali endpoint /metrics di-scrape.
func (c *DBStatsCollector) Collect(ch chan<- prometheus.Metric) {
	stats := c.db.Stats()

	ch <- prometheus.MustNewConstMetric(c.maxOpenDesc, prometheus.GaugeValue, float64(stats.MaxOpenConnections))
	ch <- prometheus.MustNewConstMetric(c.openDesc, prometheus.GaugeValue, float64(stats.OpenConnections))
	ch <- prometheus.MustNewConstMetric(c.inUseDesc, prometheus.GaugeValue, float64(stats.InUse))
	ch <- prometheus.MustNewConstMetric(c.idleDesc, prometheus.GaugeValue, float64(stats.Idle))
	ch <- prometheus.MustNewConstMetric(c.waitCountDesc, prometheus.CounterValue, float64(stats.WaitCount))
	ch <- prometheus.MustNewConstMetric(c.waitDurDesc, prometheus.CounterValue, stats.WaitDuration.Seconds())
	ch <- prometheus.MustNewConstMetric(c.maxIdleClosed, prometheus.CounterValue, float64(stats.MaxIdleClosed))
	ch <- prometheus.MustNewConstMetric(c.maxLifeClosed, prometheus.CounterValue, float64(stats.MaxLifetimeClosed))
}
```

#### Penjelasan Cara Kerja Kode (D)
1. **Pull-on-Scrape (Tanpa Background Goroutine)**: Dengan mengimplementasikan interface `prometheus.Collector` (`Describe` + `Collect`), `c.db.Stats()` hanya dieksekusi tepat saat Prometheus melakukan scrape `/metrics`. Tidak ada *ticker* tambahan dan tidak ada potensi *goroutine leak*.
2. **Sinyal Awal Saturasi (`wait_count` & `wait_duration`)**: Rasio `db_sql_in_use_connections / db_sql_max_open_connections` mengukur **Utilization**, sedangkan kenaikan `rate(db_sql_wait_count_total[1m])` dan `rate(db_sql_wait_duration_seconds_total[1m])` membuktikan **Saturation**—goroutine API sudah mulai mengantre sebelum query sempat menyentuh PgBouncer atau PostgreSQL!
3. **Deteksi Salah Konfigurasi Pool**: Lonjakan `rate(db_sql_max_idle_closed_total[5m])` menandakan `SetMaxIdleConns` disetel terlalu kecil dibandingkan `SetMaxOpenConns`, menyebabkan *connection churn* (TCP + TLS handshake berulang kali saat puncak trafik).

---

### E. Prometheus AlertManager Rules YAML (Actionable & Bebas Alert Fatigue)

```yaml
groups:
  - name: ticketing-flash-sale-alerts
    interval: 15s
    rules:
      # 1. CRITICAL: Hanya hitung 5xx (bukan 409 Conflict / 429 Rate Limit!)
      - alert: TicketingHigh5xxErrorRate
        expr: |
          (
            sum(rate(http_requests_total{service="ticketing-api", status_class="5xx"}[2m]))
            /
            clamp_min(sum(rate(http_requests_total{service="ticketing-api"}[2m])), 1)
          ) > 0.01
        for: 1m
        labels:
          severity: critical
          team: ticketing-core
        annotations:
          summary: "High 5xx server error rate ({{ $value | humanizePercentage }}) on ticketing-api"
          description: "5xx error ratio exceeded 1% for 1m. Normal 409/429 responses are excluded."
          runbook_url: "https://internal.wiki/runbooks/ticketing-high-5xx"

      # 2. CRITICAL: P99 Latency jalur transaksi kritis (reservasi & checkout)
      - alert: TicketingReservationP99LatencyHigh
        expr: |
          histogram_quantile(0.99,
            sum by (le, route) (
              rate(http_request_duration_seconds_bucket{
                service="ticketing-api",
                route=~"/api/v1/reservations.*|/api/v1/orders.*",
                status_class!="4xx"
              }[2m])
            )
          ) > 0.5
        for: 2m
        labels:
          severity: critical
          team: ticketing-core
        annotations:
          summary: "P99 latency > 500ms on {{ $labels.route }} (current: {{ $value | humanizeDuration }})"
          description: "Checkout/reservation path is degrading. Inspect DB lock waits, PgBouncer cl_waiting, and Exemplar traces."
          runbook_url: "https://internal.wiki/runbooks/ticketing-p99-latency"

      # 3. CRITICAL: Saturasi Connection Pool Aplikasi & PgBouncer Waiting Clients
      - alert: TicketingDBPoolSaturated
        expr: |
          (
            sum by (pod) (db_sql_in_use_connections{db_name="ticketing_primary"})
            /
            clamp_min(sum by (pod) (db_sql_max_open_connections{db_name="ticketing_primary"}), 1)
          ) > 0.85
          or
          sum(pgbouncer_pools_client_waiting_connections{database="ticketing"}) > 10
        for: 1m
        labels:
          severity: critical
          team: ticketing-db
        annotations:
          summary: "PostgreSQL / PgBouncer connection pool saturated"
          description: "Pod DB pool utilization > 85% or PgBouncer cl_waiting > 10 for 1m. Risk of cascading 504 timeouts."
          runbook_url: "https://internal.wiki/runbooks/ticketing-db-pool-saturation"

      # 4. CRITICAL: Pesan Masuk Dead Letter Queue (DLQ) -> Potensi Pembeli Kehilangan E-Ticket!
      - alert: TicketingRabbitMQDLQNonEmpty
        expr: |
          sum by (queue) (rabbitmq_queue_messages_ready{queue=~".*\\.dlq"}) > 0
        for: 30s
        labels:
          severity: critical
          team: ticketing-async
        annotations:
          summary: "Dead Letter Queue {{ $labels.queue }} has {{ $value }} failed messages"
          description: "Messages exhausted retries (e.g. payment webhook or order.paid). Inspect poison pills and replay after fix."
          runbook_url: "https://internal.wiki/runbooks/ticketing-dlq-replay"

      # 5. WARNING: RabbitMQ Queue Lag Meningkat (Worker Mulai Tertinggal)
      - alert: TicketingRabbitMQQueueBacklogGrowing
        expr: |
          sum by (queue) (rabbitmq_queue_messages_ready{queue!~".*\\.dlq"}) > 2000
          and
          deriv(sum by (queue) (rabbitmq_queue_messages_ready{queue!~".*\\.dlq"})[3m:]) > 0
        for: 2m
        labels:
          severity: warning
          team: ticketing-async
        annotations:
          summary: "RabbitMQ queue {{ $labels.queue }} backlog growing ({{ $value }} ready messages)"
          description: "Consumer rate is slower than publish rate. Scale worker replicas or inspect DB slow queries."
          runbook_url: "https://internal.wiki/runbooks/ticketing-worker-lag"

      # 6. WARNING: Indikasi Goroutine Leak atau Lonjakan GC Pause di Pod Go
      - alert: TicketingGoRuntimeAnomaly
        expr: |
          max by (pod) (go_goroutines{service="ticketing-api"}) > 15000
          or
          histogram_quantile(0.99, sum by (le, pod) (rate(go_gc_duration_seconds_bucket{service="ticketing-api"}[2m]))) > 0.05
        for: 3m
        labels:
          severity: warning
          team: ticketing-core
        annotations:
          summary: "Go runtime anomaly on pod {{ $labels.pod }} (high goroutines or GC pause > 50ms)"
          description: "Capture pprof heap/goroutine profile before pod OOMKills."
          runbook_url: "https://internal.wiki/runbooks/ticketing-go-pprof"
```

#### Penjelasan Cara Kerja Rules AlertManager (E)
1. **Bebas *Alert Fatigue* pada `409`/`429`**: Rule #1 secara eksplisit memfilter `status_class="5xx"` dan Rule #2 mengecualikan `status_class!="4xx"` dari perhitungan P99 agar penolakan cepat stok habis/rate limit tidak menyamarkan ataupun memicu alarm palsu.
2. **`deriv(...) > 0` pada Queue Lag**: Saat puncak *flash sale*, antrean `ticketing.orders` bisa saja sebentar mencapai 2.500 pesan lalu habis dikuras worker dalam 15 detik—itu adalah *buffer* sehat, bukan insiden. Dengan mensyaratkan `deriv(...[3m:]) > 0` selama `2m`, alert hanya berbunyi bila antrean **terus tumbuh tanpa mampu dikejar worker**.
3. **Pemisahan `critical` (Page On-Call) vs `warning` (Slack)**: Hanya kondisi yang langsung mengancam transaksi pengguna (`5xx > 1%`, `P99 > 500ms`, `DB pool saturated`, `DLQ > 0`) yang membangunkan engineer via PagerDuty; kondisi pra-insiden seperti *queue backlog growing* atau *goroutine spike* dikirim ke Slack agar tim bisa melakukan *scale-out* proaktif.

---

## 6. Kelebihan dan Kekurangan (Trade-offs)

### Matriks Perbandingan Tiga Pilar Observability

| Aspek | Metrics (Prometheus) | Structured Logs (`slog` + Loki/ELK) | Distributed Traces (OpenTelemetry) |
| :--- | :--- | :--- | :--- |
| **Biaya Storage & CPU** | Sangat rendah (angka terkompresi) | Sedang–Tinggi (tumbuh linear dengan volume request) | Tinggi jika 100% di-sample; efisien dengan sampling 1–5% + tail sampling |
| **Kekuatan Utama** | Alerting *real-time*, tren jangka panjang, agregasi P95/P99 lintas puluhan pod | Audit detail per transaksi (`reservation_id`, payload error, kode SQL) | Visualisasi bottleneck lintas jaringan (API -> Redis -> RabbitMQ -> Worker -> DB) |
| **Kelemahan Utama** | Tidak boleh memiliki label ber-kardinalitas tinggi (`user_id`, `order_id`) | Lambat untuk agregasi persentil global pada 100k RPS | Memerlukan disiplin propagasi `context.Context` & AMQP headers di seluruh layanan |

### Kelebihan Implementasi Terpadu Ini
- **MTTR (*Mean Time To Resolution*) Turun Drastis**: Dari puluhan menit menebak-nebak log menjadi < 2 menit lewat jalur *Alert -> Dashboard -> Exemplar Trace -> Filtered JSON Log*.
- **Visibilitas End-to-End Asinkron**: Propagasi `traceparent` via RabbitMQ menutup "lubang hitam" antara API producer dan background worker.
- **Proteksi Biaya & Stabilitas**: Pengendalian kardinalitas (`c.FullPath()`), *batch span exporter*, dan sampling membuat stack observabilitas tidak ikut tumbang saat trafik melonjak 50x.

### Kekurangan & Biaya Operasional
- **Overhead Runtime & Jaringan**: Instrumentasi Histogram, logging JSON, dan tracing menambah ~3–8% penggunaan CPU dan alokasi memori jika tidak disetel dengan benar (misalnya lupa sampling log `429` pada 50.000 RPS).
- **Kompleksitas Infrastruktur Tambahan**: Tim perlu mengoperasikan Prometheus, AlertManager, Grafana, Loki/ELK, dan OTel Collector + Tempo/Jaeger (atau layanan *managed*).
- **Risiko *High Cardinality* & Kebocoran PII**: Satu developer yang tidak sengaja memasukkan `user_id` sebagai label Prometheus atau mencetak token kartu kredit ke `slog` dapat melumpuhkan TSDB atau melanggar kepatuhan keamanan.

---

## 7. Kapan Harus Pakai vs Kapan Jangan Pakai

### Kapan Harus Pakai
- **Wajib sejak Hari Pertama Produksi**: Prometheus RED metrics (`http_requests_total`, `http_request_duration_seconds`), `sql.DBStats()` collector, RabbitMQ queue/DLQ exporter, dan Structured JSON Logging (`log/slog`) adalah standar minimal absolut untuk setiap backend ticketing produksi.
- **Wajib OpenTelemetry Tracing**: Segera ketika arsitektur melibatkan > 2 *hop* jaringan atau pemrosesan asinkron (API -> Redis -> RabbitMQ -> Worker -> PostgreSQL -> Payment Gateway), karena log terpisah tidak lagi cukup untuk melacak latensi lintas proses.
- **Percepat Scrape Interval Secara Terukur**: Gunakan `scrape_interval: 5s` khusus selama jendela *flash sale* (atau untuk *target* kritis API/PgBouncer/RabbitMQ) agar lonjakan berdurasi 15 detik tidak terlewatkan oleh *scrape* `60s`.

### Kapan Jangan Pakai
- **Jangan Menjadikan Prometheus Sebagai Penyimpan Data Per-User**: Jangan pernah menaruh `user_id`, `reservation_id`, `email`, atau `seat_code` acak pada label Prometheus—tempat data ber-kardinalitas tinggi adalah **Structured Logs** dan **Trace Attributes**.
- **Jangan Mencetak Log `INFO`/`DEBUG` untuk Setiap Request `429`/`409` pada 100.000 RPS Tanpa Sampling**: Mencetak 100.000 baris JSON per detik (sekitar 40 MB/detik = 2,4 GB/menit) dapat menghabiskan disk I/O node, membuat CPU terbakar untuk serialisasi JSON, dan membengkakkan tagihan penyimpanan log. Hitung `429`/`409` dengan **Counter Prometheus**, dan lakukan *sampling* log (misalnya 1% untuk `409`/`429`, 100% untuk `5xx`).
- **Jangan Menggunakan 100% Head-Based Tracing di Puncak Flash Sale**: Selalu kombinasikan *head sampling* rendah (1–5%) dengan *tail-based sampling* di OTel Collector yang menyimpan 100% trace berstatus `error` atau durasi > `500ms`.

---

## 8. Metrik Kunci & Observabilitas (Desain Dashboard Monitoring Flash Sale)

Bagian ini menyajikan **blueprint konkret Grafana War Room Dashboard** yang diproyeksikan di layar besar tim SRE & Backend saat penjualan **5.000 tiket konser** dibuka kepada **100.000 pengguna konkuren**.

### A. Tata Letak ASCII Dashboard Grafana War Room (5 Baris Terstruktur)

```text
+=========================================================================================+
|  GRAFANA WAR ROOM: CONCERT FLASH SALE (5,000 TICKETS / 100,000 CONCURRENT USERS)        |
|  Time Range: [Last 15m]   Refresh: [5s]   Event: [ev_concert_2026]   Env: [production]  |
+=========================================================================================+
| ROW 1: EXECUTIVE FLASH-SALE PULSE & TICKET FUNNEL (Status Bisnis Real-Time)             |
| +-------------------+ +-------------------+ +-------------------+ +-------------------+ |
| | Remaining Stock   | | Active Waiting    | | Paid Orders       | | Critical 5xx Rate | |
| | VIP:   112 / 1000 | | Room Queue        | | 3,842 / 5,000     | |    0.04%  [OK]    | |
| | CAT1:  410 / 2000 | |   48,210 users    | | Conv: 76.8%       | | (SLO < 1.00%)     | |
| | GA:    636 / 2000 | |                   | |                   | |                   | |
| +-------------------+ +-------------------+ +-------------------+ +-------------------+ |
+-----------------------------------------------------------------------------------------+
| ROW 2: API RED SIGNALS (Rate, Errors 4xx vs 5xx, P50/P95/P99 Duration)                  |
| +-----------------------------------------+ +-----------------------------------------+ |
| | RPS by Outcome (Stacked Time Series)    | | Latency P50 / P95 / P99 (Non-4xx Paths) | |
| | 20k |    /\   [429 Rate Limited]        | | 1.0s|                . (Exemplar Trace) | |
| | 10k |   /  \  [409 Sold Out/Locked]     | | 0.5s|---SLO THRESHOLD-------------------| |
| |  2k |__/____\_[2xx Valid Checkout]      | | 0.2s|   ___/---\____  P99 = 185 ms      | |
| |   0 +----------------------------> t    | | 0.05|  /            \ P95 =  72 ms      | |
| |     *5xx line pinned on right axis*     | | 0.01|_/______________\P50 =  18 ms      | |
| +-----------------------------------------+ +-----------------------------------------+ |
+-----------------------------------------------------------------------------------------+
| ROW 3: DATABASE & PGBOUNCER SATURATION (PostgreSQL Health)                              |
| +---------------------------+ +---------------------------+ +-------------------------+ |
| | Go sql.DB Pool per Pod    | | PgBouncer Client Waiting  | | PG Lock Waits & Slow Tx | |
| | in_use: 14 / 25 (56%)     | | cl_active:  118 / 200     | | waiting on Lock: 2      | |
| | wait_rate: 0.0 /s  [OK]   | | cl_waiting:   0   [OK]    | | idle_in_tx > 5s: 0 [OK] | |
| +---------------------------+ +---------------------------+ +-------------------------+ |
+-----------------------------------------------------------------------------------------+
| ROW 4: REDIS & RABBITMQ ASYNC PIPELINE (Queue Lag & DLQ Safety)                         |
| +---------------------------+ +---------------------------+ +-------------------------+ |
| | Redis Latency & Hit Rate  | | RabbitMQ Queue Depth      | | Dead Letter Queue (DLQ) | |
| | P99 Lua eval:  1.8 ms     | | ticketing.orders:   340   | | orders.dlq:    0  [OK]  | |
| | Cache Hit:     99.2%      | | ticketing.webhooks: 120   | | webhooks.dlq:  0  [OK]  | |
| | Mem Used:      41%        | | Pub: 420/s | Ack: 415/s   | | (Any > 0 = RED ALERT!)  | |
| +---------------------------+ +---------------------------+ +-------------------------+ |
+-----------------------------------------------------------------------------------------+
| ROW 5: GO RUNTIME & POD RESOURCES (CPU, Heap, Goroutines, GC Pause)                     |
| +---------------------------+ +---------------------------+ +-------------------------+ |
| | Pod CPU & Memory (Use)    | | Active Go Goroutines      | | Go GC Pause P99         | |
| | CPU:  62% / 100%          | | Max Pod: 3,420            | | P99 STW: 1.4 ms   [OK]  | |
| | Heap: 380 MB / 1 GB       | | Avg Pod: 2,890            | | Alloc:   45 MB/s        | |
| +---------------------------+ +---------------------------+ +-------------------------+ |
+=========================================================================================+
```

### B. Kumpulan Query PromQL Konkret untuk Setiap Panel War Room

Berikut adalah query PromQL yang langsung dipakai untuk mengisi panel-panel di atas:

#### 1. RPS Total & Per Rute (Rate)
```promql
# Total RPS dipecah berdasarkan status HTTP (memisahkan 2xx, 409, 429, dan 5xx)
sum by (status) (
  rate(http_requests_total{service="ticketing-api"}[1m])
)

# RPS khusus jalur transaksi per rute template
sum by (route) (
  rate(http_requests_total{service="ticketing-api", route=~"/api/v1/(reservations|orders|webhooks).*"}[1m])
)
```

#### 2. Distribusi Latensi P50, P95, & P99 (Duration)
```promql
# P50 Latency (median) untuk transaksi lolos validasi (mengecualikan 4xx fail-fast)
histogram_quantile(0.50,
  sum by (le, route) (
    rate(http_request_duration_seconds_bucket{service="ticketing-api", status_class!="4xx"}[1m])
  )
)

# P95 Latency
histogram_quantile(0.95,
  sum by (le, route) (
    rate(http_request_duration_seconds_bucket{service="ticketing-api", status_class!="4xx"}[1m])
  )
)

# P99 Latency (aktifkan "Exemplars" di panel Grafana untuk 1-click drilldown ke Trace!)
histogram_quantile(0.99,
  sum by (le, route) (
    rate(http_request_duration_seconds_bucket{service="ticketing-api", status_class!="4xx"}[1m])
  )
)
```

#### 3. Error Rate Terpisah: `5xx` Kritis vs `409`/`429` Kontensi Normal
```promql
# Persentase Error 5xx Kritis (SLO target < 0.5% - 1%)
100 * (
  sum(rate(http_requests_total{service="ticketing-api", status_class="5xx"}[1m]))
  /
  clamp_min(sum(rate(http_requests_total{service="ticketing-api"}[1m])), 1)
)

# Persentase Kontensi Bisnis & Load Shedding (409 Conflict + 429 Too Many Requests)
100 * (
  sum(rate(http_requests_total{service="ticketing-api", status=~"409|429"}[1m]))
  /
  clamp_min(sum(rate(http_requests_total{service="ticketing-api"}[1m])), 1)
)
```

#### 4. Utilisasi & Saturasi Database (`sql.DBStats`, PgBouncer, & PostgreSQL Lock Waits)
```promql
# Persentase pemakaian connection pool Go per pod
100 * (
  db_sql_in_use_connections{db_name="ticketing_primary"}
  /
  clamp_min(db_sql_max_open_connections{db_name="ticketing_primary"}, 1)
)

# Rata-rata waktu tunggu goroutine Go untuk memperoleh koneksi dari pool (detik)
rate(db_sql_wait_duration_seconds_total{db_name="ticketing_primary"}[1m])
/
clamp_min(rate(db_sql_wait_count_total{db_name="ticketing_primary"}[1m]), 1)

# Jumlah client yang mengantre di PgBouncer (target: 0; > 0 berarti saturasi pool DB!)
sum by (database) (pgbouncer_pools_client_waiting_connections{database="ticketing"})

# Jumlah sesi PostgreSQL yang terblokir menunggu row/table lock (postgres_exporter)
sum(pg_stat_activity_count{datname="ticketing", wait_event_type="Lock"})
```

#### 5. RabbitMQ Queue Lag, Consumer Throughput, & DLQ Depth
```promql
# Jumlah pesan menumpuk siap proses (Queue Depth / Lag) per antrean aktif
sum by (queue) (rabbitmq_queue_messages_ready{queue!~".*\\.dlq"})

# Perbandingan laju masuk (publish) vs laju selesai (ack) per detik
sum by (queue) (rate(rabbitmq_queue_messages_published_total[1m]))
sum by (queue) (rate(rabbitmq_queue_messages_acked_total[1m]))

# Alarm Mutlak: Total pesan di seluruh Dead Letter Queue (*.dlq)
sum by (queue) (rabbitmq_queue_messages_ready{queue=~".*\\.dlq"})
```

#### 6. CPU, Memori Go Heap, Goroutine Count, & GC Pause
```promql
# Utilisasi CPU pod Go (cores used per pod)
sum by (pod) (rate(process_cpu_seconds_total{service="ticketing-api"}[1m]))

# Memori Heap Go yang sedang digunakan (bytes)
go_memstats_heap_inuse_bytes{service="ticketing-api"}

# Jumlah Goroutine aktif per pod (mendeteksi goroutine leak / blocking I/O)
go_goroutines{service="ticketing-api"}

# P99 Stop-The-World GC Pause Go (detik)
histogram_quantile(0.99,
  sum by (le, pod) (rate(go_gc_duration_seconds_bucket{service="ticketing-api"}[2m]))
)
```

---

## 9. Studi Kasus Industri Nyata

### A. "Rata-Rata Latensi 60 ms" yang Menyembunyikan 504 Timeout Massal Pembeli VIP
- **Skenario Kegagalan**: Pada pembukaan penjualan **5.000 tiket konser**, dashboard lama hanya menampilkan *average HTTP latency* sebesar 62 ms. Pada menit ke-2, pembeli kategori VIP melaporkan checkout terus gagal `504 Gateway Timeout`, padahal grafik rata-rata tidak pernah melewati 100 ms.
- **Akar Masalah**: 89% request ke API langsung ditolak dalam 3 ms oleh Redis Rate Limiter (`429`) dan validasi stok habis (`409`). Secara matematis, `(0.89 * 3ms) + (0.11 * 540ms) ≈ 62ms`, sehingga penderitaan pembeli VIP yang menembus PostgreSQL tenggelam total dalam angka rata-rata.
- **Perbaikan**: Dashboard diganti ke kurva **P50/P95/P99** dengan filter `status_class!="4xx"` serta dilengkapi *Exemplars*. Pada uji beban berikutnya, lonjakan P99 langsung tampak di detik ke-15 dan *trace* menunjukkan query `SELECT ... FOR UPDATE` tanpa indeks komposit pada tabel `seats`.

### B. Hilangnya Jejak 120 Pembayaran di Antara Webhook API dan Worker RabbitMQ
- **Skenario Kegagalan**: Payment Gateway menerima `200 OK` untuk seluruh 4.800 webhook pembayaran, namun 120 pembeli tidak kunjung menerima e-ticket setelah 10 menit. Log di pod `ticketing-api` bersih tanpa error, sementara tim harus mencari manual di 16 pod `ticketing-worker` menggunakan timestamp perkiraan.
- **Akar Masalah**: Tidak ada propagasi W3C `traceparent` melalui `amqp.Publishing.Headers` dan tidak ada alert untuk `rabbitmq_queue_messages_ready{queue=~".*\\.dlq"} > 0`. Ternyata 120 pesan webhook dari bank tertentu memiliki format field *metadata* baru yang gagal di-unmarshal di worker dan langsung mendarat diam-diam di `ticketing.webhooks.dlq`.
- **Perbaikan**: Menerapkan `AMQPHeaderCarrier` untuk menyambungkan *trace* lintas RabbitMQ, menambahkan field `reservation_id` + `trace_id` ke `slog`, serta mengaktifkan alert critical `TicketingRabbitMQDLQNonEmpty` (`> 0` selama 30 detik). Insiden serupa di acara berikutnya terdeteksi dalam 35 detik dan seluruh pesan DLQ berhasil di-replay setelah *hotfix* parser.

### C. Prometheus Server OOMKill Tepat di Menit Pertama Flash Sale (Label Cardinality Explosion)
- **Skenario Kegagalan**: Sepuluh menit setelah merilis metrik baru untuk memantau kursi terpopuler, tim memantau *flash sale* besar. Tepat 90 detik setelah gerbang dibuka, server Prometheus jatuh (*OOMKilled*) dan seluruh dashboard Grafana berubah menjadi `No Data` selama masa paling kritis!
- **Akar Masalah**: Developer mendaftarkan label `seat_code` (5.000 nilai) dan `user_id` (100.000 nilai) pada metrik `http_requests_total`, serta memakai `c.Request.URL.Path` mentah alih-alih `c.FullPath()`. Dalam 90 detik, jumlah *active time series* meledak dari 45.000 menjadi **> 8 juta seri**, menghabiskan 32 GB RAM Prometheus seketika.
- **Perbaikan**: Menegakkan *code review checklist* & aturan relabeling Prometheus untuk melarang label ber-kardinalitas tak terbatas (`user_id`, `order_id`, `reservation_id`, URL mentah), menggantinya dengan `c.FullPath()` dan label ber-domain sempit (`tier_id`, `status_class`, `result`), serta memindahkan detail per-user/per-kursi sepenuhnya ke **Structured JSON Logs** dan **OpenTelemetry Span Attributes**.

---

## 10. Jebakan Umum di Lingkungan Produksi (Gotchas)

1. **High-Cardinality Labels di Prometheus (`user_id`, `reservation_id`, `c.Request.URL.Path`)**:
   Setiap kombinasi nilai label unik menciptakan *time series* baru di memori Prometheus. Memasukkan UUID atau URL mentah akan menjatuhkan Prometheus tepat saat trafik puncak.  
   *Mitigasi*: Wajib gunakan `c.FullPath()` di Gin, batasi label hanya pada nilai diskret terbatas (`method`, `route`, `status_class`, `tier_id`), dan pindahkan UUID ke log JSON / span attributes.
2. **Mencampur `409 Conflict` & `429 Too Many Requests` ke Dalam Alert Error Rate**:
   Saat 100.000 user memperebutkan 5.000 tiket, rasio `409`/`429` bisa mencapai 80–95% secara normal. Alert yang menghitung `status >= 400` akan selalu merah dan menciptakan *alert fatigue* kronis.  
   *Mitigasi*: Pisahkan secara tegas rasio `5xx` (alert critical) dari rasio `409`/`429` (panel metrik bisnis/kapasitas).
3. **Menghitung "Rata-Rata dari P99" (`avg(p99_per_pod)`)**:
   Secara matematis, rata-rata persentil tidak valid dan menyembunyikan pod yang sakit.  
   *Mitigasi*: Selalu agregasi *bucket* Histogram terlebih dahulu lintas seluruh pod baru hitung kuantilnya: `histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[1m])))`.
4. **Lupa Propagasi `traceparent` Lewat Header RabbitMQ**:
   Mengaktifkan `otelgin` dan `otelsql` saja membuat *trace* berhenti di `rabbitmq.publish` sementara worker menciptakan ribuan *root trace* terpisah.  
   *Mitigasi*: Bungkus seluruh fungsi publish/consume dengan *helper* `Inject` & `Extract` ke `amqp.Table` headers.
5. **Mencetak Data Sensitif (PII / Token) atau Logging Tanpa Sampling di Jalur Panas**:
   Mencetak nomor kartu, token JWT, atau log `INFO` penuh pada 100.000 RPS tidak hanya melanggar keamanan, tetapi juga membuat CPU Go habis untuk serialisasi JSON dan membanjiri disk.  
   *Mitigasi*: Buat *allowlist* field log (hanya ID buram seperti `reservation_id`, `order_id`, `trace_id`), jangan pernah log header `Authorization` / body mentah pembayaran, dan terapkan sampling log untuk respons `429`/`409`.
6. **Scrape Interval Terlalu Lambat (`60s`) & Lupa Memantau `db_sql_wait_count_total`**:
   *Flash sale* dapat mencapai saturasi pool dalam 15 detik. Jika *scrape* hanya setiap 60 detik atau `sql.DBStats()` tidak diekspor, tim tidak akan melihat antrean koneksi sebelum `504` membanjiri pengguna.  
   *Mitigasi*: Gunakan `scrape_interval: 5s`–`15s`, daftarkan `DBStatsCollector` di seluruh service Go, dan pantau beriringan dengan `pgbouncer_pools_client_waiting_connections`.

---

## 11. Rangkuman Singkat

1. **Korelasikan Tiga Pilar Observability**: Gunakan **Prometheus Metrics** untuk deteksi cepat RED/USE, **OpenTelemetry Traces** untuk melihat bottleneck lintas layanan, dan **Structured JSON Logs (`log/slog`)** dengan `trace_id` & `reservation_id` untuk investigasi akar masalah.
2. **Ukur Sinyal yang Jujur Saat Flash Sale**: Selalu pantau **P50/P95/P99 latency** (bukan *average*), pisahkan **`5xx` kritis** dari **`409`/`429` normal**, serta gabungkan metrik API dengan **saturasi DB (`sql.DBStats` + PgBouncer `cl_waiting` + PG lock waits)**, **RabbitMQ queue lag + DLQ**, dan **Go runtime (heap, goroutines, GC pause)**.
3. **Sambungkan Trace Menembus Batas Asinkron**: Suntikkan W3C `traceparent` ke `amqp.Publishing.Headers` di producer Gin API dan ekstrak di RabbitMQ worker agar satu *trace* utuh melintasi `Gin API -> Redis -> RabbitMQ -> Worker -> PostgreSQL`.
4. **Bangun Alert yang Actionable & Lindungi Kardinalitas**: Hindari *alert fatigue* dengan rule berbasis gejala (`5xx > 1%`, `P99 > 500ms`, `DB pool saturated`, `DLQ > 0`, `queue deriv > 0`), dan selalu pakai `c.FullPath()` agar Prometheus tidak tumbang oleh ledakan kardinalitas.
5. **Interview Takeaway**: *"Untuk mengamati sistem ticketing flash sale secara efektif, saya menggabungkan metrik RED/USE di Prometheus, structured JSON logs (`slog`) berlabel `trace_id` dan `reservation_id`, serta OpenTelemetry dengan propagasi W3C `traceparent` menembus header AMQP RabbitMQ hingga PostgreSQL. Kuncinya adalah selalu memakai P95/P99 (bukan rata-rata), memisahkan error kritis `5xx` dari `409 Conflict`/`429 Rate Limit` yang normal saat war tiket, mengekspor `sql.DBStats()` plus PgBouncer `cl_waiting` dan RabbitMQ DLQ, serta menjaga kardinalitas label Prometheus dengan route template agar stack observabilitas tetap hidup di puncak trafik."*

---

**Navigasi Bab:**
- Bab Sebelumnya: [11. Database Optimization](../11-database-optimization/README.md)
- Bab Selanjutnya: [13. Load Testing & Performance Benchmarking](../13-load-testing/README.md)
- Kembali ke Peta Kurikulum: [High-Throughput Ticketing Handbook](../README.md)
