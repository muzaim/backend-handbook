# 12. Monitoring & Observability in a High-Throughput Ticketing System

> Read the Indonesian version: [Versi Bahasa Indonesia](README.md)

## 1. Real-World Scenario

When sales open at 10:00:00 for **5,000 concert tickets** contested by **100,000 concurrent users**, the engineering team watches only default cloud infrastructure dashboards reporting **42% average CPU** and an **85 ms average response time**. At a glance, the cluster looks completely healthy.

Yet by 10:01:30, social media floods with complaints of failed checkouts, endless payment loading spinners, and missing e-tickets. Engineers scramble to run `kubectl logs` across 24 Gin API pods and 12 RabbitMQ worker pods, only to be buried by unstructured plain-text log lines scrolling past too fast to read:

```text
2026-05-01 10:01:31 ERROR failed to reserve ticket: context deadline exceeded
2026-05-01 10:01:31 INFO user 88412 requested seat A1
2026-05-01 10:01:31 ERROR pq: canceling statement due to lock timeout
2026-05-01 10:01:31 WARN payment webhook retry #3
```

Without unified observability, the team hits **four critical blind spots** right at peak flash-sale load:

1. **Mean Latency Blindness**: Average latency looks like a comfortable 85 ms because 92% of traffic is rejected in 3 ms by the Redis Rate Limiter (`429 Too Many Requests`) and sold-out guards (`409 Conflict`). Meanwhile, the **8% of real buyers who actually reach PostgreSQL** suffer a **6,800 ms P99 latency** and hit gateway timeouts.
2. **Blended Error Rate (`4xx` vs `5xx` Noise)**: The legacy dashboard counts every HTTP status `>= 400` as a "78% Error Rate". On-call engineers cannot distinguish expected flash-sale contention (`409 Conflict` when seat `A1` is already locked by another buyer, `429` from the Waiting Room) from genuine server failures (`500`/`503`/`504`).
3. **Invisible Downstream Saturation**: API pod CPU stays at 42% because goroutines are not computing—they are **blocked waiting for PgBouncer connections (`cl_waiting = 185`)**, while the `ticketing.orders` RabbitMQ queue has backed up to 14,000 messages and hundreds of failed messages sit silently in Dead Letter Queues (`*.dlq`).
4. **Broken Transaction Trail Across Services**: When a buyer reports *"my account was charged for reservation `res_9f2a`, but no e-ticket arrived"*, no `trace_id` links the initial Gin API request -> Redis -> RabbitMQ message -> Payment Worker -> PostgreSQL query. Root-cause investigation drags on for 45 minutes during a 5-minute sell-out window.

**Solution with Three-Pillar Observability (Metrics + Structured Logs + Distributed Traces):**
The platform combines **Prometheus** for real-time RED/USE time-series metrics, **Structured JSON Logging (`log/slog`)** automatically tagged with `trace_id` and `reservation_id`, **OpenTelemetry** propagating W3C `traceparent` headers end-to-end across Gin API -> Redis -> RabbitMQ AMQP headers -> Worker -> PostgreSQL, a **Grafana Flash-Sale War Room Dashboard** with exemplar drilldowns, and symptom-based **Prometheus AlertManager** rules engineered to stay actionable without alert fatigue.

---

## 2. What Is It and What Is It For?

**Monitoring** answers *"Is the system healthy or broken right now?"* using known failure indicators (RPS, latency, error rate, pool saturation). **Observability** goes further: it lets engineers understand *why* an unexpected failure is happening inside a distributed system purely from its external telemetry—without shipping debug builds in the middle of an incident.

### A. The Three Pillars of Observability

| Pillar | Core Focus | Role in Ticketing Flash Sales | Standard Tooling | Foundational Guide |
| :--- | :--- | :--- | :--- | :--- |
| **1. Metrics** | Low-cost aggregated time-series numbers | Detect P99 latency spikes, `5xx` error ratios, `sql.DBStats` saturation, PgBouncer `cl_waiting`, and RabbitMQ queue lag in real time | **Prometheus + Grafana** | [Prometheus](../../../monitoring-and-observability/prometheus/README.en.md) & [Grafana](../../../monitoring-and-observability/grafana/README.en.md) |
| **2. Structured Logs** | Indexed discrete JSON event records | Capture per-request forensic context (`trace_id`, `reservation_id`, `order_id`, `tier_id`, `err_code`) for fast filtering and auditing | **`log/slog` + Loki / ELK** | [Centralized Logging](../../../monitoring-and-observability/centralized-logging/README.en.md) |
| **3. Distributed Traces** | Causal execution path of one request across hops | Pinpoint the exact hop burning latency—Redis Lua (1 ms), RabbitMQ queue wait (1,400 ms), or PostgreSQL `SELECT ... FOR UPDATE` (820 ms) | **OpenTelemetry + Tempo / Jaeger** | [OpenTelemetry](../../../monitoring-and-observability/opentelemetry/README.en.md) |

All three pillars form one tight **correlation loop**:
- **Metrics** fire the symptom alert (*"P99 `POST /api/v1/reservations` spiked from 45 ms to 1,800 ms!"*).
- **Exemplars / Traces** jump straight from the P99 spike chart into one concrete trace (`trace_id=4bf92f3577b34da6a3ce929d0e0e4736`) showing span `pg.exec UPDATE ticket_tiers` took 1,650 ms.
- **Structured Logs** filtered by that exact `trace_id` expose the domain details (`reservation_id`, `tier_id`) and PostgreSQL error code (`55P03` lock not available).

### B. Prometheus, Grafana, & OpenTelemetry Architecture

#### 1. Prometheus (Pull Scrape Model & 3 Core Metric Types)
Prometheus follows a **pull model**: the Prometheus server periodically issues HTTP `GET /metrics` scrapes to every Go pod (e.g., every `15s` normally, tightened to `5s` during a 30-minute flash-sale window) and stores samples in its TSDB (*Time-Series Database*).

Three essential metric types:
- **Counter** (monotonically increasing, resets on pod restart): Tracks cumulative totals such as `http_requests_total`, `ticketing_reservations_total`, or DB wait counts. Always queried via `rate()` or `increase()`.
- **Gauge** (point-in-time value that goes up or down): Tracks active DB connections (`db_sql_in_use_connections`), active goroutines (`go_goroutines`), remaining ticket stock (`ticketing_tier_stock_remaining`), and queue depth (`rabbitmq_queue_messages_ready`).
- **Histogram** (buckets observations into cumulative latency bounds such as `10ms`, `25ms`, `50ms`, `100ms`, `250ms`, `500ms`, `1s`, `2.5s`): Measures durations (`http_request_duration_seconds`). Unlike client-side *Summaries*, Histograms **aggregate accurately across 24 pods** via `histogram_quantile(0.99, sum by (le) (rate(..._bucket[1m])))`.

#### 2. Grafana (War Room Dashboards & Drilldown)
Grafana serves as the single pane of glass uniting Prometheus (metrics), Tempo/Jaeger (traces), and Loki/Elasticsearch (logs). With **Exemplars** enabled, Prometheus attaches a real `trace_id` to slow Histogram bucket observations, allowing an engineer to click a single dot on a P99 latency spike and land directly on the full trace waterfall.

#### 3. OpenTelemetry (Vendor-Neutral Instrumentation & W3C Trace Propagation)
OpenTelemetry (OTel) provides a vendor-neutral SDK for generating spans and propagating the W3C `traceparent` header (`00-<trace_id>-<span_id>-01`) across every network boundary:
- **Synchronous HTTP / Redis / SQL**: Propagation flows through Go's `context.Context` and standard HTTP headers.
- **Asynchronous RabbitMQ**: Because workers execute in separate processes at a later time, producers **must inject** `traceparent` into `amqp.Publishing.Headers`, and consumers **must extract** it into a new parent `context.Context` before executing PostgreSQL queries.

### C. RED & USE Methodologies for Ticketing Flash Sales

Two complementary signal frameworks cover both user-facing APIs and backing infrastructure:
- **RED Method** (for request-driven services like Gin API & Payment Webhooks):
  1. **R — Rate**: Requests per second (RPS) broken down by route template and business outcome.
  2. **E — Errors**: Failure ratio **strictly separating `5xx` (real service outages) from expected `4xx` (`409 Conflict`, `429 Too Many Requests`)**.
  3. **D — Duration**: **P50, P95, and P99** latency percentiles (never averages).
- **USE Method** (for infrastructure resources: CPU, Go Heap, PostgreSQL/PgBouncer, Redis, RabbitMQ):
  1. **U — Utilization**: Percentage of resource capacity consumed (pod CPU, Go heap, `in_use / max_open` DB pool).
  2. **S — Saturation**: Queued work waiting for a resource (`db_sql_wait_count_total`, PgBouncer `cl_waiting`, PostgreSQL lock waits, `rabbitmq_queue_messages_ready`).
  3. **E — Errors**: Resource-level errors (OOMKills, connection refusals, dead-lettered messages in `*.dlq`).

---

## 3. Why Is It Needed at High Throughput?

At **100,000 concurrent users competing for 5,000 concert tickets**:

1. **Ultra-Short Revenue Window (3–10 Minutes)**: An entire concert's inventory sells out inside the first 300 seconds. Teams cannot afford 30 minutes of manual log digging—bottlenecks such as PgBouncer exhaustion or stalled workers must surface within **< 30 seconds**.
2. **Heavily Skewed Bimodal Latency**: Roughly 95% of requests fail fast at Redis/Rate Limiter in 2–5 ms, while the critical 5% hit PostgreSQL. Only **P95/P99 percentiles partitioned by route and status class** reveal true checkout degradation.
3. **Asynchronous Multi-Hop Workflows**: Once Chapters 06–10 decouple orders and payment webhooks via RabbitMQ (`ticketing.orders`, `ticketing.reservations`, `ticketing.webhooks`), an HTTP `202 Accepted` response no longer proves ticket issuance succeeded. Without queue lag, DLQ alerts, and AMQP trace propagation, API dashboards can stay green while thousands of paid orders pile up unprocessed.
4. **Preventing War-Room Alert Fatigue**: Alerting on every `409 Conflict` or `429 Too Many Requests` burst during a ticket drop floods Slack and PagerDuty with false alarms at the exact moment genuine critical alerts (`5xx > 1%` or `DLQ > 0`) demand instant action.

---

## 4. How It Works

### A. End-to-End Telemetry Pipeline & `traceparent` Propagation (API -> Redis -> RabbitMQ -> Worker -> PostgreSQL)

The diagram below traces how a single reservation request preserves one continuous `trace_id` across synchronous and asynchronous hops while emitting **Metrics** to Prometheus, **JSON Logs** to Loki, and **Spans** to the OTel Collector:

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

### B. Three-Pillar Incident Triage Flow (< 2 Minutes to Root Cause)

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
5. ROOT CAUSE CONFIRMED:
   One hot ticket_tiers row is held locked too long by a slow transaction making an external
   HTTP call -> PgBouncer pool saturates -> immediate mitigation applied!
```

### C. Separating Expected `4xx` Contention from Critical `5xx` Failures

During a ticket flash sale, specific `4xx` status codes prove that load-shedding and concurrency defenses are working properly:

```text
Inbound 20,000 RPS during Flash Sale
   |
   +--> ~12,000 RPS -> HTTP 429 Too Many Requests  (Rate Limiter / Waiting Room working!)
   +--> ~6,500 RPS  -> HTTP 409 Conflict           (Seat A1 already locked / sold out -> normal!)
   +--> ~1,485 RPS  -> HTTP 200 / 201 / 202        (Valid checkouts succeeding!)
   +--> ~15 RPS     -> HTTP 500 / 502 / 503 / 504  (CRITICAL ERRORS! DB timeout, panic, broker down)
                                                    --> ONLY this group triggers Critical Pages!
```

---

## 5. Core Logic Snippets (Implementation in Go, PromQL, & AlertManager)

All code snippets below align with the canonical ticketing stack (**Go + Gin + `prometheus/client_golang` + `log/slog` + OpenTelemetry SDK + RabbitMQ `amqp091-go` + `database/sql`**) and follow production safety rules.

### A. Gin Prometheus Middleware + Business Metrics (Cardinality-Safe)

```go
package observability

import (
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

// HTTPMetrics holds RED signals (Rate, Errors, Duration) plus in-flight saturation.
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
				// Buckets calibrated for ticketing SLOs (5ms up to 5s)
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

// GinPrometheusMiddleware records RED metrics while preventing label cardinality explosions.
func (m *HTTPMetrics) GinPrometheusMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()
		m.RequestsInFlight.Inc()
		defer m.RequestsInFlight.Dec()

		c.Next()

		// CRITICAL: Always use c.FullPath() ("/api/v1/events/:event_id/seats/:seat_code"),
		// NEVER c.Request.URL.Path ("/api/v1/events/ev1/seats/A1"), to avoid blowing up
		// Prometheus TSDB memory with unbounded time series!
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

#### Code Walkthrough (A)
1. **Cardinality Guard via `c.FullPath()`**: Using raw paths like `/api/v1/reservations/res_99182` causes 100,000 requests to create 100,000 distinct time series inside Prometheus RAM until the server OOMKills. `c.FullPath()` always resolves to Gin's bounded route pattern (`/api/v1/reservations/:id`), keeping series counts flat.
2. **Dual `status` & `status_class` Labels**: Putting `status_class` (`2xx`, `4xx`, `5xx`) on the Histogram avoids multiplying 10 latency buckets across every HTTP code, while keeping exact `status` on `http_requests_total` allows clean PromQL separation between `409` (contention), `429` (rate limit), and `500`/`503`/`504` (outages).
3. **SLO-Aligned Histogram Buckets**: Starting at `5ms` (Redis fast path) and stepping cleanly up to `5s` (timeout ceiling) keeps `histogram_quantile(0.95, ...)` and `histogram_quantile(0.99, ...)` interpolation sharp around the 100–500 ms SLO zone.
4. **Injected `prometheus.Registerer`**: Accepting a registry instead of mutating the package global avoids duplicate-registration panics in unit tests.

---

### B. Structured JSON Logger (`log/slog`) Correlated with `trace_id` & `reservation_id`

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

// NewJSONLogger creates a production JSON logger writing structured records to stdout.
func NewJSONLogger(serviceName, env string) *slog.Logger {
	handler := slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelInfo,
	})
	return slog.New(handler).With(
		slog.String("service", serviceName),
		slog.String("env", env),
	)
}

// WithDomainFields attaches business identifiers to context.Context for downstream logs.
func WithDomainFields(ctx context.Context, eventID, reservationID string) context.Context {
	if eventID != "" {
		ctx = context.WithValue(ctx, ctxKeyEventID, eventID)
	}
	if reservationID != "" {
		ctx = context.WithValue(ctx, ctxKeyReservationID, reservationID)
	}
	return ctx
}

// LoggerFromContext automatically enriches logs with trace_id, span_id, event_id, and reservation_id.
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

// GinStructuredLogMiddleware emits one structured JSON access log entry per HTTP request.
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
			// Note: Under 100k RPS, sample 409/429 logs to prevent log ingestion cost spikes.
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

#### Sample Production JSON Log Line (Loki / ELK Ready)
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

#### Code Walkthrough (B)
1. **Zero Brittle Regex Parsing**: `slog.NewJSONHandler` writes one valid JSON line per event to `stdout`, letting Fluent Bit or Promtail index fields cleanly without fragile regex pipelines.
2. **Automatic OpenTelemetry Correlation**: `trace.SpanContextFromContext(ctx)` pulls the active `trace_id` and `span_id` from the OpenTelemetry span in `ctx`. Service and repository code simply calls `LoggerFromContext(ctx, log).Error(...)` without threading `trace_id` parameters through every function signature.
3. **Domain Enrichment (`WithDomainFields`)**: Once a `reservation_id` or `event_id` is parsed or generated, storing it in `context.Context` guarantees every downstream Redis, RabbitMQ, and PostgreSQL log line carries the exact same correlation keys.

---

### C. OpenTelemetry Tracing: Gin Middleware + `traceparent` Propagation Across RabbitMQ AMQP Headers -> Worker -> PostgreSQL

The most common observability gap in queue-backed architectures is **asynchronous context propagation**. Without explicitly injecting and extracting W3C headers across AMQP messages, traces break at RabbitMQ and workers emit disconnected orphan traces.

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

// InitTracer configures the OpenTelemetry TracerProvider with an async OTLP gRPC exporter.
// ParentBased(TraceIDRatioBased(sampleRatio)) keeps tracing overhead low during flash sales.
func InitTracer(ctx context.Context, serviceName, otlpEndpoint string, sampleRatio float64) (*sdktrace.TracerProvider, error) {
	exporter, err := otlptracegrpc.New(ctx,
		otlptracegrpc.WithEndpoint(otlpEndpoint),
		otlptracegrpc.WithInsecure(), // Enable TLS in cross-network production deployments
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
		sdktrace.WithBatcher(exporter), // Async batched span export; never blocks request path
		sdktrace.WithResource(res),
		sdktrace.WithSampler(sdktrace.ParentBased(sdktrace.TraceIDRatioBased(sampleRatio))),
	)

	otel.SetTracerProvider(tp)
	// Register W3C TraceContext (traceparent) & Baggage as global propagators
	otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
		propagation.TraceContext{},
		propagation.Baggage{},
	))
	return tp, nil
}

// GinTracingMiddleware wraps the official otelgin middleware to create HTTP server spans.
func GinTracingMiddleware(serviceName string) gin.HandlerFunc {
	return otelgin.Middleware(serviceName)
}

// AMQPHeaderCarrier adapts amqp.Table to satisfy OpenTelemetry's propagation.TextMapCarrier.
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

// PublishWithTrace injects W3C traceparent from the API context into AMQP message headers.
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
	// INJECT: Writes "traceparent" and "tracestate" keys into AMQP headers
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

// ConsumeWithTrace extracts traceparent inside the Worker and forwards ctx into PostgreSQL calls.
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
	// EXTRACT: Restores the API's original parent trace_id inside the Worker process!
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

	// Inside handler, every PostgreSQL query (via otelsql/otelpgx) and Redis command (via redisotel)
	// passing this ctx automatically becomes a child span under the exact same trace_id!
	if err := handler(ctx, msg.Body); err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		return err
	}
	return nil
}
```

#### Code Walkthrough (C)
1. **Async Batching & Smart Sampling**: At 20,000 RPS, synchronously exporting 100% of traces would saturate pod CPU and network bandwidth. `WithBatcher` ships spans asynchronously in batches, while `sampleRatio = 0.05` (5% head sampling during flash sales, paired with tail-based sampling in the OTel Collector to retain 100% of error or `> 500ms` traces) keeps runtime overhead under 2%.
2. **AMQP Bridge (`AMQPHeaderCarrier`)**: OpenTelemetry standardizes header injection/extraction through `TextMapCarrier` (`Get`, `Set`, `Keys`). Wrapping `amqp.Table` lets `Inject()` serialize `traceparent` directly into RabbitMQ message headers when publishing to `ticketing.orders`.
3. **Unbroken End-to-End Trace Through PostgreSQL**: On the consumer side, `Extract()` reconstructs the parent `SpanContext` from `msg.Headers`. Passing the resulting `ctx` into instrumented PostgreSQL (`otelsql` / `otelpgx`) and Redis (`redisotel`) clients produces one continuous waterfall in Grafana Tempo: `Gin API -> Redis Lua -> RabbitMQ Publish -> Queue Wait -> Worker Consume -> PostgreSQL UPDATE ticket_tiers`.

---

### D. Custom Prometheus Collector for `sql.DBStats()` (PostgreSQL Connection Pool)

Go's default Prometheus collectors expose runtime metrics (`go_goroutines`, `go_memstats_*`), but **do not automatically export `database/sql` connection pool stats**. Implementing `prometheus.Collector` reads `db.Stats()` on demand during each scrape with zero extra background goroutines:

```go
package observability

import (
	"database/sql"

	"github.com/prometheus/client_golang/prometheus"
)

// DBStatsCollector exports Go database/sql connection pool utilization and saturation metrics.
type DBStatsCollector struct {
	db            *sql.DB
	dbName        string
	maxOpenDesc   *prometheus.Desc
	openDesc      *prometheus.Desc
	inUseDesc     *prometheus.Desc
	idleDesc      *prometheus.Desc
	waitCountDesc *prometheus.Desc
	waitDurDesc   *prometheus.Desc
	maxIdleClosed *prometheus.Desc
	maxLifeClosed *prometheus.Desc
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

// Collect is invoked by Prometheus whenever /metrics is scraped.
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

#### Code Walkthrough (D)
1. **Pull-on-Scrape (Zero Extra Goroutines)**: Implementing `prometheus.Collector` (`Describe` + `Collect`) ensures `c.db.Stats()` runs strictly on Prometheus `/metrics` scrapes—eliminating polling tickers and leak risks.
2. **Early Saturation Indicators (`wait_count` & `wait_duration`)**: `db_sql_in_use_connections / db_sql_max_open_connections` measures **Utilization**, whereas rising `rate(db_sql_wait_count_total[1m])` and `rate(db_sql_wait_duration_seconds_total[1m])` prove **Saturation**—goroutines are already queuing locally before a query even reaches PgBouncer or PostgreSQL.
3. **Detecting Pool Misconfiguration**: A climbing `rate(db_sql_max_idle_closed_total[5m])` reveals that `SetMaxIdleConns` is too low relative to `SetMaxOpenConns`, causing unnecessary TCP/TLS connection churn under burst load.

---

### E. Prometheus AlertManager Rules YAML (Actionable & Free of Alert Fatigue)

```yaml
groups:
  - name: ticketing-flash-sale-alerts
    interval: 15s
    rules:
      # 1. CRITICAL: Measure ONLY 5xx server failures (exclude expected 409 Conflict / 429 Rate Limit!)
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
          description: "5xx error ratio exceeded 1% for 1m. Expected 409/429 flash-sale responses are excluded."
          runbook_url: "https://internal.wiki/runbooks/ticketing-high-5xx"

      # 2. CRITICAL: P99 Latency on critical transaction routes (reservation & checkout)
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

      # 3. CRITICAL: App DB Pool Saturation & PgBouncer Waiting Clients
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

      # 4. CRITICAL: Dead Letter Queue (DLQ) Non-Empty -> Paid Buyers Risk Missing E-Tickets!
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

      # 5. WARNING: RabbitMQ Queue Backlog Steadily Growing (Workers Falling Behind)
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

      # 6. WARNING: Go Runtime Anomaly (Goroutine Leak or Elevated GC Pause)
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

#### AlertManager Rules Walkthrough (E)
1. **Zero Alert Fatigue from `409`/`429`**: Rule #1 isolates `status_class="5xx"` and Rule #2 filters `status_class!="4xx"` on the latency Histogram so normal sold-out rejections and rate limiting never mask real slowdowns or trigger false pages.
2. **Trend-Aware Queue Lag (`deriv(...) > 0`)**: During a flash-sale burst, `ticketing.orders` may briefly hold 2,500 messages and drain completely in 15 seconds—that is healthy load leveling, not an outage. Requiring `deriv(...[3m:]) > 0` for `2m` alerts only when consumers are genuinely falling further behind.
3. **Clear Severity Routing (`critical` vs `warning`)**: Only direct user-impacting or data-loss risks (`5xx > 1%`, `P99 > 500ms`, `DB pool saturated`, `DLQ > 0`) page on-call engineers via PagerDuty; early capacity warnings (`queue backlog growing`, `goroutine anomaly`) route to Slack for proactive scale-out.

---

## 6. Pros and Cons (Trade-offs)

### Comparison Matrix of the Three Observability Pillars

| Dimension | Metrics (Prometheus) | Structured Logs (`slog` + Loki/ELK) | Distributed Traces (OpenTelemetry) |
| :--- | :--- | :--- | :--- |
| **Storage & CPU Cost** | Very low (compressed numeric samples) | Moderate–High (scales linearly with request volume) | High at 100% sampling; cost-effective at 1–5% head + tail sampling |
| **Primary Strength** | Real-time alerting, long-term trends, cross-pod P95/P99 aggregation | Exact per-transaction audit (`reservation_id`, SQL errors, payload context) | Visual bottleneck attribution across hops (API -> Redis -> RabbitMQ -> Worker -> DB) |
| **Primary Weakness** | Must never hold high-cardinality labels (`user_id`, `order_id`) | Slow for global percentile aggregation at 100k RPS | Requires strict `context.Context` & AMQP header propagation discipline |

### Pros of This Unified Stack
- **Dramatically Lower MTTR**: Compresses incident diagnosis from 30+ minutes of log grepping down to < 2 minutes via *Alert -> Dashboard -> Exemplar Trace -> Correlated JSON Log*.
- **Full Async Visibility**: Propagating `traceparent` through RabbitMQ headers closes the blind spot between API producers and background workers.
- **Cost & Stability Safeguards**: Cardinality discipline (`c.FullPath()`), async span batching, and sampling keep the observability stack standing even under 50x traffic surges.

### Cons & Operational Overhead
- **Runtime & Network Overhead**: Histogram observation, JSON serialization, and trace span recording add ~3–8% CPU/memory overhead if misconfigured (such as logging every `429` at 50,000 RPS without sampling).
- **Additional Infrastructure Footprint**: Operating Prometheus, AlertManager, Grafana, Loki/ELK, and OTel Collector + Tempo/Jaeger adds deployment and retention management (unless outsourced to managed observability platforms).
- **Cardinality & PII Governance Risk**: A single engineer adding `user_id` as a Prometheus label or logging payment card metadata in `slog` can take down TSDB memory or violate compliance standards.

---

## 7. When to Use vs When Not to Use

### When to Use
- **Mandatory from Day One in Production**: Prometheus RED metrics (`http_requests_total`, `http_request_duration_seconds`), `sql.DBStats()` pool exports, RabbitMQ queue/DLQ exporters, and structured JSON logging (`log/slog`) are non-negotiable baseline infrastructure for any production ticketing backend.
- **Mandatory OpenTelemetry Tracing**: Essential as soon as requests span more than 2 network hops or cross asynchronous queues (API -> Redis -> RabbitMQ -> Worker -> PostgreSQL -> Payment Gateway), where isolated service logs cannot show cross-hop latency.
- **Tightened Scrape Intervals for Events**: Drop Prometheus `scrape_interval` to `5s` during scheduled flash-sale windows (at least for API, PgBouncer, and RabbitMQ targets) so 15-second saturation spikes never disappear between `60s` scrapes.

### When Not to Use
- **Do Not Use Prometheus as a Per-User Event Store**: Never put `user_id`, `reservation_id`, `email`, or unbounded `seat_code` values in Prometheus labels—high-cardinality identifiers belong exclusively in **Structured Logs** and **Trace Attributes**.
- **Do Not Emit Unsampled `INFO`/`DEBUG` Logs for Every `429`/`409` at 100,000 RPS**: Writing 100,000 JSON lines/sec (~40 MB/s or 2.4 GB/min) saturates node disk I/O, burns Go CPU on JSON marshaling, and inflates log ingestion bills. Count `429`/`409` with **Prometheus Counters**, and sample their log records (e.g., 1% for `409`/`429`, 100% for `5xx`).
- **Do Not Run 100% Head-Based Tracing During Peak Flash Sales**: Combine low head sampling (1–5%) in Go SDKs with tail-based sampling in the OTel Collector that always preserves 100% of error traces and slow traces (`> 500ms`).

---

## 8. Key Metrics & Observability (Flash-Sale Monitoring Dashboard Design)

This section provides a **concrete Grafana War Room Dashboard blueprint** built for SRE and Backend engineers monitoring the launch of **5,000 concert tickets** contested by **100,000 concurrent users**.

### A. Grafana War Room Dashboard ASCII Layout (5 Structured Rows)

```text
+=========================================================================================+
|  GRAFANA WAR ROOM: CONCERT FLASH SALE (5,000 TICKETS / 100,000 CONCURRENT USERS)        |
|  Time Range: [Last 15m]   Refresh: [5s]   Event: [ev_concert_2026]   Env: [production]  |
+=========================================================================================+
| ROW 1: EXECUTIVE FLASH-SALE PULSE & TICKET FUNNEL (Real-Time Business Health)           |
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

### B. Concrete PromQL Queries for Every War Room Panel

Use the following PromQL expressions directly inside the Grafana panels above:

#### 1. Total & Per-Route RPS (Rate)
```promql
# Total RPS broken down by exact HTTP status (separating 2xx, 409, 429, and 5xx)
sum by (status) (
  rate(http_requests_total{service="ticketing-api"}[1m])
)

# RPS specifically across transactional endpoints by route template
sum by (route) (
  rate(http_requests_total{service="ticketing-api", route=~"/api/v1/(reservations|orders|webhooks).*"}[1m])
)
```

#### 2. Latency Percentiles P50, P95, & P99 (Duration)
```promql
# P50 Latency (median) for requests passing edge guards (excluding fast-fail 4xx)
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

# P99 Latency (enable "Exemplars" in Grafana panel settings for 1-click Trace drilldown!)
histogram_quantile(0.99,
  sum by (le, route) (
    rate(http_request_duration_seconds_bucket{service="ticketing-api", status_class!="4xx"}[1m])
  )
)
```

#### 3. Separated Error Rates: Critical `5xx` vs Normal `409`/`429` Contention
```promql
# Critical 5xx Error Percentage (SLO target < 0.5% - 1%)
100 * (
  sum(rate(http_requests_total{service="ticketing-api", status_class="5xx"}[1m]))
  /
  clamp_min(sum(rate(http_requests_total{service="ticketing-api"}[1m])), 1)
)

# Business Contention & Load-Shedding Percentage (409 Conflict + 429 Too Many Requests)
100 * (
  sum(rate(http_requests_total{service="ticketing-api", status=~"409|429"}[1m]))
  /
  clamp_min(sum(rate(http_requests_total{service="ticketing-api"}[1m])), 1)
)
```

#### 4. Database Utilization & Saturation (`sql.DBStats`, PgBouncer, & PostgreSQL Lock Waits)
```promql
# Go application DB connection pool utilization percentage per pod
100 * (
  db_sql_in_use_connections{db_name="ticketing_primary"}
  /
  clamp_min(db_sql_max_open_connections{db_name="ticketing_primary"}, 1)
)

# Average goroutine wait time to acquire a connection from the Go DB pool (seconds)
rate(db_sql_wait_duration_seconds_total{db_name="ticketing_primary"}[1m])
/
clamp_min(rate(db_sql_wait_count_total{db_name="ticketing_primary"}[1m]), 1)

# Waiting clients queued at PgBouncer (target: 0; > 0 confirms DB pool saturation!)
sum by (database) (pgbouncer_pools_client_waiting_connections{database="ticketing"})

# Active PostgreSQL sessions blocked waiting on row/table locks (postgres_exporter)
sum(pg_stat_activity_count{datname="ticketing", wait_event_type="Lock"})
```

#### 5. RabbitMQ Queue Lag, Consumer Throughput, & DLQ Depth
```promql
# Ready messages waiting to be consumed (Queue Depth / Lag) per active queue
sum by (queue) (rabbitmq_queue_messages_ready{queue!~".*\\.dlq"})

# Publish rate vs consumer ACK rate per second
sum by (queue) (rate(rabbitmq_queue_messages_published_total[1m]))
sum by (queue) (rate(rabbitmq_queue_messages_acked_total[1m]))

# Hard Alarm: Total messages stranded in any Dead Letter Queue (*.dlq)
sum by (queue) (rabbitmq_queue_messages_ready{queue=~".*\\.dlq"})
```

#### 6. CPU, Go Heap Memory, Goroutine Count, & GC Pause
```promql
# Go pod CPU utilization (cores used per pod)
sum by (pod) (rate(process_cpu_seconds_total{service="ticketing-api"}[1m]))

# Go heap memory actively in use (bytes)
go_memstats_heap_inuse_bytes{service="ticketing-api"}

# Active Goroutines per pod (spots goroutine leaks or blocked downstream I/O)
go_goroutines{service="ticketing-api"}

# P99 Go Stop-The-World GC Pause duration (seconds)
histogram_quantile(0.99,
  sum by (le, pod) (rate(go_gc_duration_seconds_bucket{service="ticketing-api"}[2m]))
)
```

---

## 9. Real-World Industry Case Studies

### A. The "60 ms Average Latency" That Masked Mass VIP 504 Timeouts
- **Failure Scenario**: During the launch of **5,000 concert tickets**, a legacy dashboard displayed a healthy **62 ms average HTTP latency**. Two minutes in, VIP tier buyers reported constant `504 Gateway Timeout` errors while the average latency curve never crossed 100 ms.
- **Root Cause**: 89% of inbound traffic was rejected in 3 ms by Redis Rate Limiting (`429`) and sold-out checks (`409`). Arithmetically, `(0.89 * 3ms) + (0.11 * 540ms) ≈ 62ms`, completely hiding severe PostgreSQL slowdowns experienced by the 11% of buyers who passed edge guards.
- **Fix**: Replaced mean charts with **P50/P95/P99** percentiles filtered by `status_class!="4xx"` and enabled Prometheus Exemplars. During the next load test, the P99 spike surfaced within 15 seconds and traces pinpointed an unindexed `SELECT ... FOR UPDATE` on `seats`.

### B. 120 Paid Webhooks Disappearing Between the API and RabbitMQ Workers
- **Failure Scenario**: Payment Gateways received `200 OK` for all 4,800 payment webhooks, yet 120 buyers waited over 10 minutes without receiving e-tickets. `ticketing-api` pod logs showed zero errors, forcing engineers to hunt manually across 16 `ticketing-worker` pods using rough timestamps.
- **Root Cause**: No W3C `traceparent` propagation existed across `amqp.Publishing.Headers`, and no alert watched `rabbitmq_queue_messages_ready{queue=~".*\\.dlq"} > 0`. In reality, 120 webhook payloads from one bank included a new metadata schema that failed JSON unmarshaling in the worker and silently dead-lettered into `ticketing.webhooks.dlq`.
- **Fix**: Deployed `AMQPHeaderCarrier` to link traces end-to-end across RabbitMQ, standardized `trace_id` + `reservation_id` fields in `slog`, and enabled the critical `TicketingRabbitMQDLQNonEmpty` alert (`> 0` for 30s). A similar partner payload change at a later event was detected in 35 seconds and cleanly replayed from the DLQ after a hotfix.

### C. Prometheus OOMKill One Minute Into a Flash Sale (Label Cardinality Explosion)
- **Failure Scenario**: Ten minutes after shipping a new metric to track popular seats, a major concert sale opened. Exactly 90 seconds after gates opened, the Prometheus server crashed (`OOMKilled`), turning every Grafana War Room panel into `No Data` during peak traffic.
- **Root Cause**: An engineer added `seat_code` (5,000 values) and `user_id` (100,000 values) as labels on `http_requests_total` and logged raw `c.Request.URL.Path` instead of `c.FullPath()`. Active time series exploded from 45,000 to **> 8 million** in 90 seconds, exhausting 32 GB of Prometheus RAM.
- **Fix**: Enforced code-review and Prometheus relabeling guardrails prohibiting unbounded labels (`user_id`, `order_id`, `reservation_id`, raw URLs), standardized `c.FullPath()` plus bounded labels (`tier_id`, `status_class`, `result`), and moved all per-user and per-seat context into **Structured JSON Logs** and **OpenTelemetry Span Attributes**.

---

## 10. Production Gotchas

1. **High-Cardinality Prometheus Labels (`user_id`, `reservation_id`, `c.Request.URL.Path`)**:
   Every unique label combination creates a brand-new time series in Prometheus memory. Putting UUIDs or raw URLs in metric labels crashes Prometheus right when you need it most.  
   *Mitigation*: Always use Gin's `c.FullPath()`, restrict labels to small bounded enums (`method`, `route`, `status_class`, `tier_id`), and place UUIDs in JSON logs or trace attributes.
2. **Bundling `409 Conflict` & `429 Too Many Requests` into Error-Rate Alerts**:
   When 100,000 users chase 5,000 tickets, `409`/`429` ratios routinely sit at 80–95% by design. Any alert checking `status >= 400` fires nonstop and causes chronic alert fatigue.  
   *Mitigation*: Separate `5xx` server errors (critical page) from `409`/`429` business contention and load shedding (capacity/funnel dashboard panel).
3. **Averaging Per-Pod Percentiles (`avg(p99_per_pod)`)**:
   Mathematically, averaging quantiles is invalid and hides a single degraded pod behind healthy peers.  
   *Mitigation*: Always sum raw Histogram buckets across all pods first, then compute the quantile: `histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[1m])))`.
4. **Forgetting `traceparent` Propagation Across RabbitMQ Headers**:
   Adding `otelgin` and `otelsql` alone stops traces at `rabbitmq.publish` while consumers generate disconnected root traces.  
   *Mitigation*: Wrap all AMQP publish/consume helpers with OpenTelemetry `Inject` and `Extract` over `amqp.Table`.
5. **Logging PII/Secrets or Unsampled High-Volume Traffic on Hot Paths**:
   Logging card numbers, JWT tokens, or full `INFO` records at 100,000 RPS creates both security violations and severe JSON marshaling CPU/disk contention.  
   *Mitigation*: Enforce an explicit field allowlist (opaque IDs like `reservation_id`, `order_id`, `trace_id`), never log `Authorization` headers or raw payment bodies, and sample `429`/`409` access logs.
6. **Slow Scrape Intervals (`60s`) & Blindness to `db_sql_wait_count_total`**:
   A flash sale can saturate a DB pool in 15 seconds. Scraping once a minute—or failing to export `sql.DBStats()`—leaves engineers blind until `504` errors cascade.  
   *Mitigation*: Use a `5s`–`15s` scrape interval during events, register `DBStatsCollector` on every Go service, and watch it alongside `pgbouncer_pools_client_waiting_connections`.

---

## 11. Key Takeaways

1. **Correlate All Three Observability Pillars**: Pair **Prometheus Metrics** for real-time RED/USE detection, **OpenTelemetry Traces** for cross-hop bottleneck visibility, and **Structured JSON Logs (`log/slog`)** carrying `trace_id` and `reservation_id` for rapid root-cause forensics.
2. **Track Honest Flash-Sale Signals**: Always monitor **P50/P95/P99 latency** (never averages), isolate critical **`5xx`** failures from normal **`409`/`429`** contention, and combine API RED signals with **DB saturation (`sql.DBStats` + PgBouncer `cl_waiting` + PG lock waits)**, **RabbitMQ queue lag + DLQ**, and **Go runtime health (heap, goroutines, GC pause)**.
3. **Preserve Traces Across Asynchronous Boundaries**: Inject W3C `traceparent` into `amqp.Publishing.Headers` in the Gin API producer and extract it in RabbitMQ workers so one unbroken trace spans `Gin API -> Redis -> RabbitMQ -> Worker -> PostgreSQL`.
4. **Engineer Actionable Alerts & Protect Cardinality**: Eliminate alert fatigue with symptom-based rules (`5xx > 1%`, `P99 > 500ms`, `DB pool saturated`, `DLQ > 0`, `queue deriv > 0`), and always use `c.FullPath()` so Prometheus survives peak flash-sale traffic.
5. **Interview Takeaway**: *"To observe a flash-sale ticketing system reliably, I combine RED/USE metrics in Prometheus, structured JSON logs (`slog`) enriched with `trace_id` and `reservation_id`, and OpenTelemetry propagating W3C `traceparent` through RabbitMQ AMQP headers all the way into PostgreSQL. The critical disciplines are measuring P95/P99 instead of averages, separating `5xx` outages from normal `409 Conflict`/`429 Rate Limit` traffic, exporting `sql.DBStats()` alongside PgBouncer `cl_waiting` and RabbitMQ DLQ depth, and guarding Prometheus label cardinality with route templates so observability stays up under peak load."*

---

**Chapter Navigation:**
- Previous Chapter: [11. Database Optimization](../11-database-optimization/README.en.md)
- Next Chapter: [13. Load Testing & Performance Benchmarking](../13-load-testing/README.en.md)
- Back to Curriculum Roadmap: [High-Throughput Ticketing Handbook](../README.en.md)
