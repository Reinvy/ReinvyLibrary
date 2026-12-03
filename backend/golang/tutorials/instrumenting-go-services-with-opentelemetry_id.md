---
title: "Instrumentasi Layanan Go dengan OpenTelemetry"
description: "Tutorial praktis untuk menambahkan trace, metrik, dan log berkorelasi ke layanan HTTP Go memakai OpenTelemetry SDK, termasuk konfigurasi collector, sampling, dan flush saat shutdown."
category: "backend"
technology: "golang"
difficulty: "intermediate"
type: "tutorial"
locale: "id"
---

# Instrumentasi Layanan Go dengan OpenTelemetry

## Ringkasan

Tutorial ini melakukan instrumentasi menyeluruh pada layanan HTTP Go kecil dengan OpenTelemetry: menyiapkan penyedia tracer, meter, dan logger, membungkus handler serta client `net/http` dengan paket instrumentasi resmi, membuat span tingkat bisnis, mencatat metrik histogram dengan bucket eksplisit, mengorelasikan keluaran `slog` dengan identifier trace, dan menjalankan OpenTelemetry Collector yang mengirim trace serta metrik ke backend lokal. Pada akhirnya Anda memiliki layanan yang kegagalan checkout-nya bisa dilacak dari request masuk sampai pemanggilan pembayaran di hilir, lengkap dengan baris log yang menyertainya.

## Target Audiens

- Backend developer yang sudah mengirim layanan Go ke produksi dan sekarang butuh telemetri bertaraf produksi.
- Engineer yang mewarisi basis kode Go di mana "debugging di produksi" masih berarti menyisir log tak terstruktur.
- Developer platform atau SRE yang ingin memahami apa yang sebenarnya dilakukan OpenTelemetry SDK antara `otel.Tracer("x")` dan trace yang muncul di UI.

## Prasyarat

- Go 1.22 atau lebih baru dengan module aktif.
- Pemahaman kerja tentang `context.Context`, `net/http`, dan middleware HTTP.
- Docker dan Docker Compose (atau Podman) untuk menjalankan collector serta backend secara lokal.
- Familiar dengan perbedaan span, metrik, dan baris log. Pengalaman OpenTelemetry sebelumnya tidak diperlukan.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Membangun penyedia tracer dan meter dengan resource yang mengidentifikasi layanan, versi, dan environment.
- Membungkus `http.ServeMux` yang sudah ada dan `http.Client` keluar sehingga span serta propagasi terjadi tanpa menyentuh kode bisnis.
- Membuat span dan atribut yang menggambarkan operasi bisnis, bukan sekadar pemanggilan fungsi, termasuk pencatatan error dan penanganan status.
- Mencatat counter dan histogram dengan batas bucket eksplisit serta menyisipkan exemplar.
- Menghasilkan record `slog` yang membawa `trace_id` dan `span_id` aktif sehingga log bergabung dengan trace di backend.
- Memilih strategi sampling dan melakukan flush semua penyedia saat shutdown tanpa membuang batch data terakhir.

## Konteks dan Motivasi

Lapisan observabilitas pertama yang biasanya dimiliki layanan Go adalah satu baris log per request dan mungkin satu counter Prometheus. Cara itu cukup sampai sebuah insiden dimulai: checkout mengembalikan 500, dan log menampilkan `error: context deadline exceeded` tanpa petunjuk dependensi mana yang timeout, siapa pemanggilnya, atau apakah ini terjadi sekali atau empat ribu kali.

Tiga sinyal menjawab pertanyaan berbeda dalam insiden tersebut. Metrik memberi tahu laju dan bentuk kegagalan — latensi p99 pemanggilan pembayaran dan rasio error satu jam terakhir. Trace memberi tahu di mana di dalam satu request waktu habis, termasuk pemanggilan hilir dan induknya. Log memberi tahu nilai spesifik — id pesanan, kode error penyedia — yang tidak seharusnya dibawa atribut span karena batas kardinalitas.

OpenTelemetry memberi ketiga sinyal itu kosakata bersama (span, atribut, resource, propagasi konteks) dan jalur ekspor yang netral vendor. Instrumentasi sekali terhadap SDK, dan kode yang sama mengirim ke Jaeger lokal, APM berbayar, atau collector OTLP yang menyebar ke beberapa backend. Biayanya adalah sedikit disiplin penyiapan, dan itulah yang dibangun tutorial ini.

## Konten Inti

### Mengapa Satu Pipeline untuk Trace, Metrik, dan Log

Nilai OpenTelemetry bukan karena ia bisa memancarkan ketiga jenis sinyal — pustaka terpisah juga bisa. Nilainya adalah ketiganya berbagi `context.Context` yang sama. Span di konteks request membawa trace id; metrik yang dicatat dari konteks itu bisa melampirkan exemplar yang menunjuk trace yang sama; record log yang dibangun dari konteks itu bisa membawa trace id yang sama. Ketika tinjauan insiden dimulai dari alert pada metrik, exemplar menautkan ke trace persisnya, dan trace menautkan ke baris log terkait.

Rancang instrumentasi Anda di sekitar kesinambungan itu. Secara konkret: jangan pernah membuat span dari `context.Background()` di jalur request, jangan pernah mencatat log memakai logger global bila ada logger berlingkup request, dan selalu teruskan `r.Context()` ke bawah.

### Graf Objek SDK: Provider, Processor, Exporter

OpenTelemetry Go SDK punya sedikit komponen, tetapi penamaannya bisa menyamarkan perannya:

- `TracerProvider` memiliki span processor dan sampler. `otel.Tracer("nama")` mendelegasikan ke provider yang terdaftar secara global.
- `SpanProcessor` menentukan apa yang terjadi saat span dimulai dan berakhir. `BatchSpanProcessor` mengantrekan span yang selesai dan mengekspornya dalam batch; `SimpleSpanProcessor` mengekspor secara sinkron dan hanya cocok untuk test serta CLI.
- `MeterProvider` memiliki `Reader`, yang mengatur seberapa sering metrik teragregasi dikumpulkan dan ke mana perginya. `PeriodicReader` adalah default produksi.
- `Exporter` menerjemahkan model internal SDK menjadi OTLP dan mengirimkannya lewat gRPC atau HTTP ke collector.
- `Resource` mendeskripsikan proses yang memancarkan data: nama layanan, versi, id instance, environment deployment. Setiap span dan metrik mewarisinya, dan itulah cara backend mengetahui apa yang menghasilkan data tersebut.

Fungsi registrasi global (`otel.SetTracerProvider`, `otel.SetMeterProvider`, `otel.SetTextMapPropagator`) adalah yang membuat pustaka instrumentasi — `otelhttp`, `otelgrpc`, `otelsql` — bekerja tanpa Anda mengoper provider ke setiap call site. Panggil tepat sekali, di `main`, sebelum melayani trafik.

### Menyiapkan SDK Saat Proses Dimulai

Fungsi `Setup` yang mengembalikan satu closure shutdown membuat `main` tetap terbaca dan menegakkan aturan "satu provider per proses". Tiga detail lebih penting dari kelihatannya:

1. Gabungkan resource default (yang mendeteksi atribut host dan proses) dengan atribut layanan Anda, jangan menggantinya.
2. Pasang OTel error handler, jika tidak kegagalan exporter akan ditelan diam-diam dan Anda akan mengira telemetri mengalir padahal tidak.
3. Kembalikan fungsi shutdown yang menggabungkan error dari setiap provider, sehingga shutdown yang gagal sebagian tetap terlihat.

### Membungkus net/http dengan Handler otelhttp

`otelhttp.NewHandler` membungkus `http.Handler` dan menghasilkan satu span server per request mengikuti konvensi semantik: method, route, status code, dan parent yang dipropagasikan. Bungkus `ServeMux`-nya, bukan handler satu per satu — satu pembungkusan mencakup semua route, termasuk 404 dan health check yang mungkin nanti Anda saring di collector.

Untuk panggilan keluar, `otelhttp.NewTransport` membungkus `http.RoundTripper`. Client yang dibangun di atas transport itu membuat span client, menyuntikkan header W3C `traceparent`, dan mencatat status respons. Di sinilah kebanyakan tim mengalami "aha" pertamanya: layanan hilir tidak perlu perubahan kode selain propagasi agar trace berlanjut, selama SDK-nya sendiri sudah disiapkan.

Satu catatan yang layak diinternalisasi sejak awal: nama span harus berkardinalitas rendah. `otelhttp` menurunkan nama span dari pola route bila tersedia, tetapi `r.URL.Path` mentah dengan id tertanam menghasilkan satu nama span per request, yang menghancurkan agregasi di backend.

### Propagasi Antar Batas Layanan

Konteks span berjalan di header HTTP, dengan default format W3C `tracecontext` dan `baggage`. Di sisi server `otelhttp` mengekstraknya; di sisi client ia menyuntikkannya. Propagator harus terdaftar secara global atau tidak ada yang diekstrak:

```go
otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
    propagation.TraceContext{},
    propagation.Baggage{},
))
```

Dua mode kegagalan sering berulang di sini. Pertama, layanan yang menyiapkan tracing tetapi tidak pernah mendaftarkan propagator menghasilkan trace yang berhenti di tepinya sendiri — setiap panggilan hilir memulai trace baru. Kedua, proxy atau gateway yang membuang header tak dikenal (sebagian melakukannya, demi alasan keamanan) memutus rantai meskipun kedua layanan terinstrumentasi dengan benar. Ketika trace tiba-tiba berhenti di tengah request, periksa header di sambungan itu sebelum menyentuh kode.

Baggage terpisah dari konteks trace: ia adalah data key-value sembarang yang dipropagasikan ke setiap hop hilir. Gunakan dengan hemat dan jangan pernah untuk rahasia atau nilai berkardinalitas tinggi; ia berjalan pada setiap request dan, di kebanyakan backend, tidak terindeks.

### Span yang Menjelaskan Operasi Bisnis

Instrumentasi otomatis memberi tahu bahwa `POST /checkout` memakan 480ms. Ia tidak memberi tahu penyedia mana yang lambat, apakah ada retry, atau tenant mana pemilik request. Itu memerlukan span manual di sekitar operasi bisnis, dengan atribut yang dipilih untuk kardinalitas stabil.

Gunakan span untuk unit kerja yang bisa gagal secara independen: sekelompok query database, pemanggilan penyedia pembayaran, fan-out ke tiga layanan inventaris. Jaga jumlah span per request dalam kisaran puluhan, bukan ribuan, dan beri nama sesuai operasi (`charge-card`, `reserve-inventory`) bukan sesuai fungsi (`handler.checkout`).

Penanganan error punya dua bagian berbeda di OpenTelemetry, dan hanya melakukan salah satunya adalah kesalahan umum:

- `span.RecordError(err)` melampirkan error sebagai event span beserta tipe dan pesannya.
- `span.SetStatus(codes.Error, "...")` menandai span sebagai gagal sehingga dihitung sebagai error oleh backend dan aturan alerting.

Hasil bisnis yang terduga — kartu ditolak — bisa dibilang bukan error pada tingkat transport; catat sebagai atribut plus event span dan biarkan status tidak diset. Timeout atau 500 adalah error dan butuh keduanya.

### Metrik dengan Histogram dan Bucket

Counter menjawab "berapa banyak"; histogram menjawab "seberapa lambat", dan latensi hampir selalu yang Anda butuhkan saat insiden. Dua aturan membuat histogram berguna:

- Pilih batas bucket eksplisit yang selaras dengan SLO Anda. Batas default SDK bersifat generik; layanan dengan SLO 150ms butuh bucket di sekitar 50ms, 100ms, 150ms, 250ms, dan seterusnya, jika tidak p99 Anda hanya derau interpolasi.
- Jaga atribut berkardinalitas rendah. `http.method`, `http.route`, dan `status.code` aman. `user.id` atau URL mentah tidak — setiap kombinasi unik menciptakan deret waktu baru dan akhirnya akan menjatuhkan backend metrik.

Metrik dicatat terhadap `context.Context` agar exemplar dapat merujuk span aktif. Tautan itulah yang memungkinkan Anda melompat dari "p99 melonjak pukul 14:02" ke trace yang lambat.

### Mengorelasikan Log dengan Identifier Trace

Structured logging dan tracing saling tumpang tindih, dan jawaban pragmatisnya adalah mempertahankan log tetapi melampirkan identifier. Dengan `log/slog`, logger berlingkup request yang dibangun dari konteks span memberi setiap baris `trace_id` yang sama, sehingga kueri log bisa berpindah ke tampilan trace.

Suntikkan id di batas request (middleware), bukan di setiap call site: teruskan `*slog.Logger` turunan melalui konteks, atau pakai `slog.With` di middleware dan serahkan hasilnya ke handler. Simpan nilai berkardinalitas tinggi (id pesanan, alamat email) di atribut log alih-alih atribut span — log diindeks untuk pencarian, atribut span dimaksudkan untuk agregasi.

Juga hindari mencatat hal yang sama dua kali. Event span dan baris log yang menutupi retry yang sama adalah duplikasi yang menggandakan biaya dan memangkas kejelasan; pilih sinyal yang sesuai dengan cara Anda akan menguerinya.

### Strategi Sampling: Head Sekarang, Tail Nanti

Head sampling memutuskan saat span dibuat, hanya memakai informasi yang tersedia di root. `ParentBased(TraceIDRatioBased(0.1))` mempertahankan 10% trace baru dan semua trace yang parent-nya sudah disampling — inilah yang menjaga koherensi ujung-ke-ujung antar layanan. Layanan anak harus menghormati flag sampled; jika tidak, trace putus di tengah.

Keterbatasannya jelas: head sampling tidak bisa mempertahankan semua error, karena ia memutuskan sebelum tahu apakah request gagal. Di situlah tail sampling processor di collector berperan — ia menyangga trace lengkap dan mempertahankan yang berisi error atau latensi tinggi. Mulai dengan head sampling deterministik di SDK (murah, tanpa infrastruktur tambahan), lalu pindahkan keputusan ke collector begitu Anda sanggup menyangga trace di sana.

Jangan pernah menyetel `AlwaysSample` di layanan bertrafik tinggi "sementara". Tagihan dan backpressure collector datang lebih cepat daripada pembersihannya.

### Shutdown dan Drainase Exporter

Exporter berbasis batch menyimpan data di memori. Proses yang dimatikan dengan `os.Exit`, atau `main` yang kembali tanpa mematikan provider, akan membuang batch terakhir — yang secara tidak proporsional cenderung berisi span dari crash yang sedang Anda selidiki.

Panggil fungsi shutdown dengan timeout terbatas, setelah server HTTP berhenti menerima request baru dan sebelum proses keluar:

```go
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err := providers.Shutdown(ctx); err != nil {
    slog.Error("telemetry shutdown failed", "error", err)
}
```

Kasus `error` itu penting: error shutdown biasanya berarti collector tidak terjangkau, dan itu sendiri adalah sinyal yang Anda inginkan di log alih-alih dibuang diam-diam.

## Contoh Kode

### Struktur Proyek

```text
checkout-api/
├── go.mod
├── main.go
├── internal/
│   ├── observability/
│   │   └── setup.go
│   ├── checkout/
│   │   └── handler.go
│   └── payments/
│       └── client.go
└── deploy/
    ├── collector.yaml
    └── docker-compose.yaml
```

### Paket Penyiapan

```go
package observability

import (
    "context"
    "errors"
    "os"
    "time"

    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
    "go.opentelemetry.io/otel/propagation"
    "go.opentelemetry.io/otel/sdk/metric"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.26.0"
)

type Providers struct {
    shutdown []func(context.Context) error
}

func Setup(ctx context.Context) (*Providers, error) {
    res, err := resource.Merge(
        resource.Default(),
        resource.NewWithAttributes(
            semconv.SchemaURL,
            semconv.ServiceName("checkout-api"),
            semconv.ServiceVersion(os.Getenv("GIT_SHA")),
            semconv.DeploymentEnvironment("production"),
        ),
    )
    if err != nil {
        return nil, err
    }

    otel.SetErrorHandler(otel.ErrorHandlerFunc(func(err error) {
        // Kegagalan exporter dan processor tidak akan terlihat tanpa ini.
        slog.Error("otel error", "error", err)
    }))

    traceExporter, err := otlptracegrpc.New(ctx)
    if err != nil {
        return nil, err
    }

    tracerProvider := sdktrace.NewTracerProvider(
        sdktrace.WithResource(res),
        sdktrace.WithBatcher(traceExporter,
            sdktrace.WithBatchTimeout(5*time.Second),
            sdktrace.WithMaxExportBatchSize(512),
        ),
        sdktrace.WithSampler(sdktrace.ParentBased(
            sdktrace.TraceIDRatioBased(0.1),
        )),
    )
    otel.SetTracerProvider(tracerProvider)

    metricExporter, err := otlpmetricgrpc.New(ctx)
    if err != nil {
        return nil, err
    }

    meterProvider := metric.NewMeterProvider(
        metric.WithResource(res),
        metric.WithReader(metric.NewPeriodicReader(metricExporter,
            metric.WithInterval(15*time.Second),
        )),
    )
    otel.SetMeterProvider(meterProvider)

    otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
        propagation.TraceContext{},
        propagation.Baggage{},
    ))

    return &Providers{
        shutdown: []func(context.Context) error{
            tracerProvider.Shutdown,
            meterProvider.Shutdown,
        },
    }, nil
}

func (p *Providers) Shutdown(ctx context.Context) error {
    var errs []error
    for _, fn := range p.shutdown {
        errs = append(errs, fn(ctx))
    }
    return errors.Join(errs...)
}
```

### Handler HTTP

```go
package checkout

import (
    "encoding/json"
    "log/slog"
    "net/http"

    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
    "go.opentelemetry.io/otel/codes"
    "go.opentelemetry.io/otel/metric"
    "go.opentelemetry.io/otel/trace"
)

var (
    tracer = otel.Tracer("checkout-api/checkout")
    meter  = otel.Meter("checkout-api/checkout")

    orderCounter, _ = meter.Int64Counter("checkout.orders",
        metric.WithDescription("Number of checkout attempts"),
        metric.WithUnit("{order}"),
    )

    chargeLatency, _ = meter.Float64Histogram("checkout.charge.duration",
        metric.WithDescription("Payment provider latency"),
        metric.WithUnit("s"),
        metric.WithExplicitBucketBoundaries(0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5),
    )
)

type Handler struct {
    payments *http.Client
}

func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    var req struct {
        OrderID string  `json:"order_id"`
        Amount  float64 `json:"amount"`
    }
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "invalid payload", http.StatusBadRequest)
        return
    }

    ctx, span := tracer.Start(ctx, "checkout",
        trace.WithAttributes(
            attribute.String("order.id", req.OrderID),
            attribute.Float64("checkout.amount", req.Amount),
        ),
    )
    defer span.End()

    orderCounter.Add(ctx, 1, metric.WithAttributes(
        attribute.String("checkout.currency", "usd"),
    ))

    start := time.Now()
    err := h.charge(ctx, req.OrderID, req.Amount)
    chargeLatency.Record(ctx, time.Since(start).Seconds())

    if err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, "payment charge failed")
        slog.ErrorContext(ctx, "charge failed",
            "order_id", req.OrderID, "error", err)
        http.Error(w, "payment failed", http.StatusBadGateway)
        return
    }

    w.WriteHeader(http.StatusOK)
}

func (h *Handler) charge(ctx context.Context, orderID string, amount float64) error {
    ctx, span := tracer.Start(ctx, "charge-card",
        trace.WithSpanKind(trace.SpanKindClient),
        trace.WithAttributes(
            attribute.String("payment.provider", "acme"),
            attribute.String("order.id", orderID),
        ),
    )
    defer span.End()
    _ = ctx

    // h.payments dibangun di atas otelhttp.NewTransport, sehingga panggilan ini
    // menghasilkan span client sendiri dan menyuntikkan traceparent.
    resp, err := h.payments.Post("https://payments.internal/charge", "application/json", nil)
    if err != nil {
        return err
    }
    defer resp.Body.Close()

    if resp.StatusCode >= 500 {
        span.AddEvent("provider_error",
            trace.WithAttributes(attribute.Int("http.status_code", resp.StatusCode)))
        return fmt.Errorf("payment provider returned %d", resp.StatusCode)
    }
    return nil
}
```

### Client Hilir Terinstrumentasi

```go
func NewPaymentsClient() *http.Client {
    return &http.Client{
        Timeout: 3 * time.Second,
        Transport: otelhttp.NewTransport(http.DefaultTransport),
    }
}
```

Merangkai server dan client di `main`:

```go
func main() {
    ctx := context.Background()

    providers, err := observability.Setup(ctx)
    if err != nil {
        slog.Error("telemetry setup failed", "error", err)
        os.Exit(1)
    }

    mux := http.NewServeMux()
    mux.Handle("/checkout", &checkout.Handler{payments: NewPaymentsClient()})

    srv := &http.Server{
        Addr:              ":8080",
        Handler:           otelhttp.NewHandler(mux, "checkout-api"),
        ReadHeaderTimeout: 5 * time.Second,
    }

    go func() {
        if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            slog.Error("server failed", "error", err)
        }
    }()

    stop := make(chan os.Signal, 1)
    signal.Notify(stop, os.Interrupt, syscall.SIGTERM)
    <-stop

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
    defer cancel()

    _ = srv.Shutdown(shutdownCtx)
    if err := providers.Shutdown(shutdownCtx); err != nil {
        slog.Error("telemetry shutdown failed", "error", err)
    }
}
```

### Konfigurasi Collector

Collector menerima OTLP, menambahkan metadata host, mempertahankan setiap trace error plus sebagian sisanya, lalu mengekspor ke Tempo dan Prometheus:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow
        type: latency
        latency: { threshold_ms: 500 }
      - name: baseline
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }

exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true
  prometheus:
    endpoint: 0.0.0.0:9464

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, tail_sampling, batch]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [prometheus]
```

### Tumpukan Docker Compose

```yaml
services:
  collector:
    image: otel/opentelemetry-collector-contrib:0.111.0
    command: ["--config=/etc/otel/collector.yaml"]
    volumes:
      - ./collector.yaml:/etc/otel/collector.yaml:ro
    ports:
      - "4317:4317"
      - "4318:4318"
      - "9464:9464"

  tempo:
    image: grafana/tempo:2.6.0
    command: ["-config.file=/etc/tempo.yaml"]
    volumes:
      - ./tempo.yaml:/etc/tempo.yaml:ro

  prometheus:
    image: prom/prometheus:v2.54.1
    volumes:
      - ./prometheus.yaml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"
```

### Memverifikasi Trace Ujung ke Ujung

Jalankan API dengan endpoint collector terkonfigurasi, kirim request, lalu pastikan span tiba:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_SERVICE_NAME=checkout-api

go run ./... &
curl -s -X POST localhost:8080/checkout \
  -H 'Content-Type: application/json' \
  -d '{"order_id":"ord_123","amount":42.50}'
```

Kueri API Tempo untuk trace terbaru layanan, dengan trace id yang dipantulkan handler pada deployment nyata:

```bash
curl -s 'http://localhost:3200/api/search?tags=service.name%3Dcheckout-api' > /tmp/traces.json
python3 -m json.tool /tmp/traces.json | head -40
```

Hasil yang sehat menampilkan span server `checkout` dengan anak `charge-card`, dan `traceparent` terlihat pada request keluar di log proxy Anda. Bila span anak hilang, pembungkusan transport belum ada. Bila anak muncul sebagai trace root terpisah, propagasi belum terdaftar. Bila tidak ada yang tiba sama sekali, periksa endpoint collector dan keluaran error handler exporter terlebih dahulu — SDK sudah mencatatnya.

## Insight Penting

- Instrumentasi sekali di batas, lalu perkaya. Pembungkusan `otelhttp` dan propagator memberi 80% telemetri yang bisa ditindaklanjuti; span manual harus menggambarkan operasi bisnis, bukan mengulang nama handler.
- Kardinalitas adalah anggaran sesungguhnya. Setiap kombinasi atribut unik menciptakan deret waktu; satu atribut `user.id` pada histogram bisa mengalikan penyimpanan sebesar ukuran basis pengguna Anda. Jaga atribut span pada enum dan route, dan taruh identifier di log.
- `RecordError` saja tidak menandai span gagal. Panggil juga `SetStatus(codes.Error, ...)`, atau dashboard error-rate Anda akan tetap hijau padahal setiap request gagal.
- Registrasi propagator adalah penyebab paling umum trace terputus. Daftarkan `TraceContext` dan `Baggage` sebelum request pertama, dan verifikasi header di setiap sambungan jaringan.
- Head sampling tidak bisa mempertahankan semua kegagalan. Mulai dengan `ParentBased(TraceIDRatioBased(...))`, lalu pindahkan keputusan berbasis error dan latensi ke tail sampler di collector tempat trace lengkap terlihat.
- Flush saat shutdown atau kehilangan data yang paling menarik. Shutdown terbatas sepuluh detik yang menggabungkan error provider tidak memakan biaya dan menyelamatkan batch terakhir saat crash dan deploy.
- Batas histogram harus mencerminkan SLO Anda. Bucket 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, dan 2.5s jauh lebih baik dalam meresolusikan p99 di sekitar 150ms dibanding default generik.

## Langkah Berikutnya

- Tambahkan instrumentasi database dengan `otelsql` agar waktu tunggu connection pool muncul sebagai span, bukan latensi misterius.
- Baca panduan testing dan benchmarking Go untuk menguji span memakai `tracetest.SpanRecorder` di unit test.
- Pelajari panduan pola konkurensi Go untuk mempropagasikan konteks dengan benar melalui worker pool dan fan-out, prasyarat bagi span yang koheren di kode konkuren.
- Pindahkan keputusan sampling ke tail sampler collector dan tambahkan span metrics agar data latensi turunan trace masuk ke Prometheus.

## Kesimpulan

Anda kini memiliki layanan Go yang memancarkan gambaran koheren tentang dirinya: satu span server per request, span anak untuk pemanggilan pembayaran dan dependensi lain, histogram dengan bucket yang meresolusikan SLO Anda, serta log yang membawa trace id penyatu semuanya. Instrumentasinya berada di tiga batas — handler server, transport keluar, dan shutdown — sehingga kode bisnis tetap terbaca sementara telemetri tetap konsisten.

Langkah berikutnya dalam kematangan bukan instrumentasi yang lebih banyak, melainkan pertanyaan yang lebih baik: span mana yang benar-benar akan Anda buka saat insiden, dan metrik mana yang seharusnya memanggil Anda sebelum pelanggan menyadarinya? Instrumentasikan ke arah itu, dan biarkan sisanya tetap tersampling.
