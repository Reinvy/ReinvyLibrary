---
title: "Panduan Observabilitas dan Pemantauan Produksi Next.js"
description: "Panduan tingkat produksi untuk menginstrumentasi App Router dengan OpenTelemetry: hook instrumentation, tracing per-request lintas Server Component dan Server Action, log terstruktur, penangkapan error dengan source map, Web Vitals lapangan, alerting burn-rate SLO, dan pembatasan overhead telemetri."
category: "frontend"
technology: "nextjs"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Observabilitas dan Pemantauan Produksi Next.js

## Pendahuluan

Request pada Next.js App Router bukan satu proses yang mengerjakan satu hal. URL yang sama bisa ditangani oleh middleware edge, render React Server Component di Node.js, batas Suspense yang di-stream dalam beberapa potongan, Server Action yang di-POST kembali ke route yang sama, dan lapisan data yang berbicara ke Postgres atau API upstream. Ketika sebuah halaman melambat atau pengguna melaporkan kegagalan, framework hampir tidak memberi apa pun untuk diperiksa: tidak ada request id di HTML, tidak ada rincian timing, dan stack trace yang menunjuk ke chunk ter-minifikasi.

Observabilitas di Next.js karena itu adalah masalah wiring, bukan masalah library. Setelah wiring-nya benar, alatnya adalah OpenTelemetry biasa: trace yang mengikuti request dari proxy melewati render sampai ke lapisan data, log terstruktur yang membawa trace dan span id yang sama, metrik yang menjawab "seberapa sering" bukan "seberapa lambat", Web Vitals lapangan yang menggambarkan pengalaman pengguna nyata, dan alert yang terikat pada tujuan yang dinyatakan alih-alih persentase CPU.

Panduan ini mencakup deployment Next.js 15 App Router yang di-host sendiri (container Node.js di belakang proxy) atau berjalan di platform yang menerima ekspor OTLP. Semua hal yang bergantung pada SDK Node.js disebutkan secara eksplisit, karena runtime edge tidak dapat menjalankan SDK tersebut.

## Praktik Terbaik

- **Instrumentasi prosesnya sekali, bukan setiap halaman.** Satu titik registrasi (`instrumentation.ts`) membuka span untuk setiap request masuk; kode halaman dan lapisan data hanya menambahkan atribut dan child span. Setup per halaman akan melenceng dan terlupakan pada route baru.
- **Beri setiap request sebuah identitas.** Request id yang dibuat di edge dan dikembalikan di header respons membuat pengguna bisa menempelkan satu string ke laporan bug dan membuat Anda bisa menggabungkan log lintas middleware, render, dan Server Action.
- **Tempelkan atribut bisnis, tetapi jaga nama span tetap low-cardinality.** Span bernama `GET /products/[slug]` dengan atribut `product.id` bisa dikelompokkan; span bernama `GET /products/9f3c...` menghasilkan satu baris per produk dan menghancurkan setiap agregasi.
- **Jauhkan nilai high-cardinality dari label metrik.** User id, URL mentah, pesan error, dan istilah pencarian bebas masuk ke log atau atribut span. Label metrik sebaiknya dibatasi pada pola route, method, kelas status, runtime, dan tier tenant.
- **Catat satu objek JSON per baris, dengan `trace_id` dan `span_id`.** Baris log tanpa trace id tidak bisa di-pivot ke trace yang menjelaskannya. Redaksi `authorization`, `cookie`, dan setiap field token di logger, bukan di call site.
- **Perlakukan timing server dan Web Vitals lapangan sebagai dua sinyal terpisah.** Span server menjelaskan mengapa HTML terlambat; metrik pengguna nyata menjelaskan mengapa server cepat tetap terasa lambat. Skor Lighthouse lab adalah alat debugging, bukan sinyal pemantauan.
- **Sampling di head dan jangan pernah buang error.** Mengekspor 100% trace produksi biasanya lebih mahal daripada aplikasinya; sampling head 5-10% ditambah tail sampling di collector mempertahankan semua trace error dan sebagian representatif dari sisanya.
- **Kirim telemetri secara asinkron dan batasi biayanya.** Batch span, kompresi ekspor, filter aset statis dan health check di SDK, lalu kuras exporter saat shutdown. Exporter sinkron di jalur request mengubah gangguan observabilitas menjadi gangguan aplikasi.
- **Alert pada gejala dan burn rate error budget, bukan pada penyebab.** Rasio 5xx, target latensi p95, atau regresi LCP p75 bisa ditindaklanjuti; lonjakan CPU bisa jadi deploy yang bekerja normal di bawah beban.
- **Kirim source map ke error tracker, bukan ke publik.** Stack trace produksi tidak berguna tanpa map dan berbahaya jika publik. Hasilkan map tersembunyi, unggah saat build, dan jaga agar tidak ikut tersaji dalam bundle.

## Langkah Implementasi

### Langkah 1: Pilih jalur ekspor dan pasang dependensi

Ada dua jalur umum. `@vercel/otel` mendaftarkan SDK OpenTelemetry untuk runtime Node.js dan edge dalam beberapa baris lalu mengekspor lewat OTLP. Setup `NodeSDK` manual memberi kendali atas resource, sampler, daftar instrumentasi, dan beberapa exporter, tetapi hanya berjalan di Node.js.

```bash
npm install @vercel/otel @opentelemetry/api
# Hanya perlu untuk jalur NodeSDK manual
npm install @opentelemetry/sdk-node @opentelemetry/sdk-metrics \
  @opentelemetry/sdk-trace-base @opentelemetry/resources \
  @opentelemetry/exporter-trace-otlp-http @opentelemetry/exporter-metrics-otlp-http \
  @opentelemetry/auto-instrumentations-node
```

Konfigurasikan deployment dengan variabel lingkungan OpenTelemetry standar agar konfigurasi exporter berada di luar kode:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="http://collector.internal:4318"
export OTEL_SERVICE_NAME="storefront-web"
export OTEL_RESOURCE_ATTRIBUTES="deployment.environment=production,service.version=${GIT_SHA}"
export OTEL_TRACES_SAMPLER="parentbased_traceidratio"
export OTEL_TRACES_SAMPLER_ARG="0.1"
export OTEL_EXPORTER_OTLP_COMPRESSION="gzip"
```

### Langkah 2: Daftarkan hook instrumentation

`instrumentation.ts` di root proyek (atau di dalam `src/`) berjalan sekali per proses server saat startup. Ini bukan per request, dan dikompilasi untuk kedua runtime, jadi import khusus Node tidak boleh berada di cakupan modul.

```typescript
// instrumentation.ts
import { registerOTel } from "@vercel/otel";

export function register() {
    registerOTel({
        serviceName: process.env.OTEL_SERVICE_NAME ?? "storefront-web",
        instrumentationConfig: {
            fetch: {
                // chunk statis dan request image optimizer menambah bising, bukan sinyal
                ignoreUrls: [/\/_next\/static\//, /\/_next\/image/],
            },
        },
    });
}
```

Hook ini eksperimental di Next.js 14 (`experimental.instrumentationHook`) dan stabil di Next.js 15. Jika tidak ada span yang muncul sama sekali, file ini adalah yang pertama diperiksa — `instrumentation.ts` yang salah lokasi akan dilewati tanpa pesan.

### Langkah 3: Ambil kendali manual dengan NodeSDK

Pakai varian ini ketika Anda butuh resource khusus, sampler tertentu, atau pipeline metrik. Pemeriksaan runtime itu penting: mengimpor `@opentelemetry/sdk-node` saat build edge akan menggagalkan build itu sendiri.

```typescript
// instrumentation.ts
export async function register() {
    // runtime edge tidak punya Node SDK; keluar sebelum dynamic import
    if (process.env.NEXT_RUNTIME !== "nodejs") return;

    const { NodeSDK } = await import("@opentelemetry/sdk-node");
    const { BatchSpanProcessor } = await import("@opentelemetry/sdk-trace-base");
    const { PeriodicExportingMetricReader } = await import("@opentelemetry/sdk-metrics");
    const { resourceFromAttributes } = await import("@opentelemetry/resources");
    const { OTLPTraceExporter } = await import("@opentelemetry/exporter-trace-otlp-http");
    const { OTLPMetricExporter } = await import("@opentelemetry/exporter-metrics-otlp-http");
    const { getNodeAutoInstrumentations } = await import("@opentelemetry/auto-instrumentations-node");

    const sdk = new NodeSDK({
        resource: resourceFromAttributes({
            "service.name": process.env.OTEL_SERVICE_NAME ?? "storefront-web",
            "deployment.environment": process.env.NODE_ENV ?? "development",
        }),
        spanProcessors: [new BatchSpanProcessor(new OTLPTraceExporter())],
        metricReaders: [
            new PeriodicExportingMetricReader({
                exporter: new OTLPMetricExporter(),
                exportIntervalMillis: 60_000,
            }),
        ],
        instrumentations: [
            getNodeAutoInstrumentations({
                "@opentelemetry/instrumentation-fs": { enabled: false },
                "@opentelemetry/instrumentation-http": {
                    ignoreIncomingRequestHook: (req) => req.url === "/api/health",
                },
            }),
        ],
    });

    sdk.start();

    // kuras buffer sebelum orkestrator mematikan container
    process.once("SIGTERM", () => {
        void sdk.shutdown().finally(() => process.exit(0));
    });
}
```

SDK 2.x menerima `spanProcessors` dan `metricReaders`; SDK 1.x memakai `traceExporter` dan `metricReader`. Pilih satu gaya dan jangan mencampurnya saat upgrade.

### Langkah 4: Tambahkan helper span dan pakai di lapisan data

Kode aplikasi tidak boleh memanggil `tracer.startActiveSpan` langsung di dua puluh tempat. Satu helper menjaga penamaan span, pencatatan error, dan penutupan span tetap konsisten.

```typescript
// lib/telemetry.ts
import { SpanStatusCode, trace, type Span } from "@opentelemetry/api";

const tracer = trace.getTracer("storefront-web");

export async function withSpan<T>(
    name: string,
    attributes: Record<string, string | number | boolean>,
    fn: (span: Span) => Promise<T>,
): Promise<T> {
    return tracer.startActiveSpan(name, { attributes }, async (span) => {
        try {
            return await fn(span);
        } catch (error) {
            span.recordException(error as Error);
            span.setStatus({
                code: SpanStatusCode.ERROR,
                message: error instanceof Error ? error.message : "unknown error",
            });
            throw error;
        } finally {
            span.end();
        }
    });
}
```

```typescript
// lib/products.ts
import { withSpan } from "@/lib/telemetry";

export async function getProducts(tenantId: string) {
    return withSpan("db.query.products", { "app.tenant_id": tenantId }, async (span) => {
        const rows = await db.product.findMany({ where: { tenantId } });
        span.setAttribute("db.rows_returned", rows.length);
        return rows;
    });
}
```

Karena `startActiveSpan` menetapkan span pada context yang aktif, span driver database (dibuat oleh auto-instrumentation) otomatis menjadi anak dari `db.query.products`, dan log apa pun yang ditulis di dalam callback mendapat `trace_id` yang sama.

### Langkah 5: Teruskan request id dari middleware

Buat id sekali di middleware lalu teruskan lewat request header agar Server Component, Route Handler, dan Server Action melihat nilai yang sama. Kembalikan juga di respons supaya browser dan log proxy bisa bergabung ke request yang sama.

```typescript
// middleware.ts
import { NextResponse, type NextRequest } from "next/server";

export function middleware(request: NextRequest) {
    const requestId = request.headers.get("x-request-id") ?? crypto.randomUUID();

    const requestHeaders = new Headers(request.headers);
    requestHeaders.set("x-request-id", requestId);

    const response = NextResponse.next({ request: { headers: requestHeaders } });
    response.headers.set("x-request-id", requestId);
    return response;
}

export const config = {
    matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
};
```

Baca kembali nilainya dengan `headers()` dari `next/headers` di tempat yang membutuhkannya. Perhatikan batas runtime: secara default middleware berjalan di runtime edge, tempat SDK Node tidak bisa berjalan, jadi jangan berharap middleware membuka span induk dari render server. Rilis Next.js yang lebih baru memungkinkan middleware dipindah ke runtime Node.js, sehingga SDK Node menginstrumentasinya dan trace tersambung ujung ke ujung. Pada runtime edge default, request id adalah kunci korelasi yang menjahit lintas runtime.

### Langkah 6: Trace Route Handler dan Server Action

Instrumentasi HTTP sudah membuka span untuk setiap request masuk, termasuk yang berakhir di Route Handler. Pakai span itu alih-alih membuat span kedua; tambahkan pola route dan atribut routing lainnya, lalu biarkan pekerjaan handler menjadi child span.

```typescript
// app/api/orders/route.ts
import { trace } from "@opentelemetry/api";
import { withSpan } from "@/lib/telemetry";

export async function POST(request: Request) {
    const span = trace.getActiveSpan();
    span?.updateName("POST /api/orders");
    span?.setAttribute("http.route", "/api/orders");

    const body = await request.json();

    const order = await withSpan("orders.create", { "app.order_items": body.items.length }, async () => {
        return createOrder(body);
    });

    return Response.json({ id: order.id }, { status: 201 });
}
```

Server Action tidak punya URL sendiri: setiap action adalah `POST` ke route yang sedang aktif, dibedakan oleh header `Next-Action`. Artinya nama span masuk adalah route halaman, menyesatkan saat triage insiden. Bungkus isi action dengan span sendiri bernama action tersebut, dan catat kegagalan validasi sebagai span event alih-alih exception, karena form yang ditolak bukan error aplikasi.

```typescript
// app/checkout/actions.ts
"use server";

import { withSpan } from "@/lib/telemetry";

export async function submitOrder(formData: FormData) {
    return withSpan("server-action.submit-order", { "app.action": "submitOrder" }, async (span) => {
        const parsed = orderSchema.safeParse(Object.fromEntries(formData));
        if (!parsed.success) {
            span.addEvent("validation_failed", { issues: parsed.error.issues.length });
            return { ok: false, message: "Periksa kembali kolom yang ditandai." };
        }
        const order = await createOrder(parsed.data);
        span.setAttribute("app.order_id", order.id);
        return { ok: true, orderId: order.id };
    });
}
```

### Langkah 7: Tulis log terstruktur yang membawa konteks trace

Log terstruktur adalah yang mengubah trace menjadi penjelasan. Buat logger membaca span aktif pada setiap pemanggilan supaya tidak ada call site yang harus ingat mengirim identifier, dan redaksi field yang membawa kredensial sekali di konfigurasi logger.

```typescript
// lib/logger.ts
import pino from "pino";
import { trace } from "@opentelemetry/api";

export const logger = pino({
    level: process.env.LOG_LEVEL ?? "info",
    base: { service: process.env.OTEL_SERVICE_NAME ?? "storefront-web" },
    mixin() {
        const spanContext = trace.getActiveSpan()?.spanContext();
        return spanContext ? { trace_id: spanContext.traceId, span_id: spanContext.spanId } : {};
    },
    redact: {
        paths: ["req.headers.authorization", "req.headers.cookie", "*.password", "*.token"],
        censor: "[redacted]",
    },
});
```

```typescript
// app/products/[slug]/page.tsx
import { headers } from "next/headers";
import { logger } from "@/lib/logger";
import { getProducts } from "@/lib/products";

export default async function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
    const requestId = (await headers()).get("x-request-id") ?? "unknown";
    const startedAt = performance.now();
    const product = await getProductBySlug((await params).slug);
    logger.info(
        { requestId, route: "/products/[slug]", durationMs: Math.round(performance.now() - startedAt) },
        "product page rendered",
    );
    return <ProductView product={product} />;
}
```

Dua aturan menjaga volume log tetap wajar: catat satu event selesai per request alih-alih satu baris per fungsi, dan jangan pernah mencatat baris untuk GET statis yang sehat. Jika volume tetap mengganggu, sampling log level info di logger dan biarkan warn serta error tanpa sampling.

### Langkah 8: Tangkap error saat dilempar dan saat muncul ke permukaan

Next.js 15 menambahkan hook `onRequestError` pada `instrumentation.ts`. Hook ini terpicu untuk error yang dilempar di Server Component, Route Handler, dan Server Action, dan menerima path route serta tipe route — persis konteks yang dibutuhkan untuk mengelompokkan kegagalan per route.

```typescript
// instrumentation.ts
import { SpanStatusCode, trace } from "@opentelemetry/api";
import { logger } from "@/lib/logger";

export async function onRequestError(
    error: unknown,
    request: { path: string; method: string },
    context: { routerKind: string; routePath: string; routeType: string },
) {
    const span = trace.getActiveSpan();
    if (span && error instanceof Error) {
        span.recordException(error);
        span.setStatus({ code: SpanStatusCode.ERROR, message: error.message });
    }

    logger.error(
        { err: error, routePath: context.routePath, routeType: context.routeType, path: request.path },
        "request error",
    );
}
```

Kegagalan yang dirender di klien muncul di `error.tsx`, yang merupakan Client Component. Build produksi menyembunyikan pesan server dan hanya menyediakan `digest`; catat digest itu bersama error di sisi server agar kedua catatan bisa digabungkan nanti.

```typescript
// app/error.tsx
"use client";

import { useEffect } from "react";

export default function ErrorBoundary({
    error,
    reset,
}: {
    error: Error & { digest?: string };
    reset: () => void;
}) {
    useEffect(() => {
        void fetch("/api/client-errors", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ message: error.message, digest: error.digest, path: location.pathname }),
            keepalive: true,
        });
    }, [error]);

    return (
        <div role="alert">
            <p>Terjadi kesalahan. Referensi: {error.digest ?? "n/a"}</p>
            <button onClick={() => reset()}>Coba lagi</button>
        </div>
    );
}
```

### Langkah 9: Kirim source map ke error tracker, bukan ke browser

Stack trace dari bundle produksi menunjuk ke `chunk-4f2a.js:1:88213`. Memperbaikinya butuh source map yang dihasilkan saat build dan diunggah ke alat yang merender trace, tanpa menyajikannya ke publik. Menyetel `productionBrowserSourceMaps: true` menerbitkan kode sumber Anda ke siapa pun yang membuka dev tools.

```javascript
// next.config.mjs
const nextConfig = {
    webpack: (config, { isServer }) => {
        if (!isServer && process.env.UPLOAD_SOURCEMAPS === "true") {
            // komentar sourceMappingURL tidak ditulis, sehingga browser tidak bisa mengambil map
            config.devtool = "hidden-source-map";
        }
        return config;
    },
};

export default nextConfig;
```

Unggah file `.map` yang dihasilkan dari job rilis di CI dan kaitkan dengan identifier rilis, lalu tandai span dan error dengan identifier yang sama sebagai atribut resource (`service.version`). Tanpa tag versi, error yang sudah diperbaiki tetap terlihat rusak di deployment lama.

### Langkah 10: Ubah Web Vitals lapangan menjadi metrik dengan label terbatas

Panduan optimasi performa sudah memasang hook `useReportWebVitals` dan mengirim sampel ke sebuah endpoint. Di sini perhatiannya adalah bentuk datanya: catat histogram dengan route, nama metrik, dan rating — jangan pernah user id atau path mentah — dan sampling beacon-nya supaya bukan menjadi sumber trafik terbesar di aplikasi.

```typescript
// app/api/vitals/route.ts
import { metrics } from "@opentelemetry/api";

const vitals = metrics.getMeter("storefront-web").createHistogram("web.vitals.value", {
    description: "Field Core Web Vitals yang dilaporkan browser nyata",
    unit: "ms",
});

export async function POST(request: Request) {
    const body = await request.json();

    // CLS tanpa satuan; catat di instrumen terpisah alih-alih mencampur satuan
    if (body.name === "CLS") {
        return new Response(null, { status: 204 });
    }

    vitals.record(Number(body.value), {
        metric: String(body.name),
        rating: String(body.rating),
        route: String(body.route),
    });
    return new Response(null, { status: 204 });
}
```

Baca angka ini sebagai persentil per route dan kelas perangkat, karena begitulah pengguna mengalaminya: LCP p75 sebesar 2,5 detik di mobile untuk `/products/[slug]` adalah angka yang penting, bukan rata-rata seluruh situs yang menyembunyikannya.

### Langkah 11: Turunkan metrik latensi dari span sebelum instrumentasi manual

Laju request, laju error, dan durasi per route bisa diturunkan dari span yang sudah Anda keluarkan memakai connector span metrics pada OpenTelemetry Collector. Ini menjaga satu sumber kebenaran: atribut route pada span menjadi label pada metrik, dan tidak ada route yang terlewat karena seseorang lupa memasang counter.

```yaml
# otel-collector.yaml (sebagian)
connectors:
  span_metrics:
    dimensions:
      - http.route
      - http.method
      - http.response.status_code
    histogram:
      explicit:
        buckets: [50ms, 100ms, 250ms, 500ms, 1s, 2s, 5s]

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/tempo, span_metrics]
    metrics:
      receivers: [otlp, span_metrics]
      exporters: [prometheus]
```

Simpan instrumen tulis-tangan untuk hal yang tidak bisa diekspresikan span: rasio cache hit, kedalaman antrean, pemakaian kuota upstream, dan counter bisnis seperti jumlah order per menit.

### Langkah 12: Tetapkan SLO dan alert pada burn rate

Tentukan objektifnya dulu, baru turunkan alert. Objektif ketersediaan 99,9% selama 30 hari menyisakan sekitar 43 menit kegagalan; alert burn-rate menyala ketika budget itu terpakai lebih cepat dari ambang, jauh lebih berguna daripada alert pada jumlah error mentah.

```text
| Objective                          | Target | Alert when                                  |
|------------------------------------|--------|---------------------------------------------|
| Availability (non-5xx responses)   | 99.9%  | 14.4x burn over 1h, or 6x burn over 6h      |
| Server latency p95                 | 400ms  | p95 stays above target for 10m              |
| LCP p75, mobile, per route         | 2.5s   | p75 above target for 24h on a route         |
| Server Action failure rate         | 1%     | failure rate above target for 2 windows     |
```

Alert tingkat route harus per pola route, bukan seluruh situs, supaya `/checkout` yang rusak tidak tersembunyi di balik halaman depan yang sehat. Setiap alert butuh entri runbook yang menyebutkan dashboard pertama yang dibuka dan query pertama yang dijalankan.

### Langkah 13: Verifikasi pipeline ujung ke ujung

Instrumentasi yang tidak diverifikasi hanya hiasan. Sebelum mempercayai dashboard apa pun, jalankan perjalanan penuh:

- Picu jalur lambat yang diketahui dan temukan di backend trace berdasarkan request id; pastikan span membentuk pohon dari request masuk melewati render server sampai span lapisan data.
- Salin `trace_id` dari satu baris log dan buka trace-nya; id yang sama harus bisa diresolusi.
- Paksa exception di sebuah Server Component dan pastikan muncul sekali, berstatus error, dengan stack trace yang terpetakan ke file sumber Anda.
- Periksa histogram Web Vitals memiliki nilai dengan label route yang diharapkan setelah menelusuri beberapa halaman.
- Deploy dan pastikan span tetap terkirim saat rolling restart, yang membuktikan flush SIGTERM bekerja.
- Bandingkan latensi p95 dengan `OTEL_SDK_DISABLED=true` disetel dan tidak, untuk memastikan overhead masih di dalam budget yang Anda sepakati.

### Langkah 14: Jaga overhead tetap terbatas

Telemetri punya biaya pada CPU, jaringan, dan penyimpanan, dan biaya itu tumbuh diam-diam. Tetapkan batas eksplisit: sampling head 5-10% dengan parent-based sampling, ekspor batch dengan jeda jadwal dalam satuan detik (bukan milidetik), kompresi pada exporter OTLP, filter aset statis dan health check di SDK, serta batas jumlah atribut per span. Setel `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` dan `OTEL_BSP_SCHEDULE_DELAY` dari environment alih-alih hard-code, dan jangan pernah menjalankan console exporter di luar pengembangan lokal. Jika collector tidak terjangkau, batch processor membuang span setelah antreannya penuh — itu mode kegagalan yang benar, selama aplikasinya sendiri tetap melayani.
