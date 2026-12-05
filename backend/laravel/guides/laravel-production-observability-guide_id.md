---
title: "Panduan Observabilitas dan Monitoring Produksi Laravel"
description: "Panduan produksi untuk menginstrumentasi aplikasi Laravel — logging JSON terstruktur dengan correlation ID, deployment Pulse dan Telescope yang dijaga, tracing OpenTelemetry lintas batas HTTP dan queue, endpoint health dan readiness, alerting berbasis SLO, serta pengendalian kardinalitas dan biaya telemetri."
category: "backend"
technology: "laravel"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Observabilitas dan Monitoring Produksi Laravel

## Pendahuluan

Sebagian besar aplikasi Laravel diinstrumentasi untuk pengembangan, bukan untuk produksi. `APP_DEBUG=true` ditambah Telescope ditambah satu berkas log per hari adalah konfigurasi yang sangat memadai di laptop, dan menjadi beban di klaster produksi: log-nya tidak terstruktur sehingga tidak bisa di-query, alat debugging-nya entah dimatikan sepenuhnya di produksi atau justru tidak sengaja terekspos ke internet, tidak ada yang menghubungkan request HTTP yang gagal dengan job antrean yang ia lepaskan, dan satu-satunya alert yang ada adalah notifikasi uptime monitor ketika seluruh situs sudah tumbang.

Observabilitas adalah kemampuan mengajukan pertanyaan baru tentang sistem yang sedang berjalan tanpa harus merilis kode baru. Untuk aplikasi Laravel itu berarti empat jenis sinyal, masing-masing mengerjakan tugas yang tidak bisa dilakukan yang lain. Log menjelaskan satu peristiwa secara rinci. Metrik memberi tahu *seberapa sering* sesuatu terjadi, dengan murah dan konsisten sepanjang waktu. Trace menunjukkan *ke mana waktu pergi* melintasi batas layanan dan antrean. Counter bisnis memberi tahu apakah pengguna berhasil, dan itulah satu-satunya pertanyaan yang benar-benar penting bagi bisnis.

Panduan ini membahas cara merangkai keempatnya ke dalam aplikasi Laravel tanpa membuat tagihan observabilitas menjadi pos pengeluaran infrastruktur terbesar kedua. Asumsinya adalah stack modern — Laravel 11 atau lebih baru, PHP 8.2 atau lebih baru — dan memperlakukan tooling bawaan (Pulse, Telescope, facade `Context`, Monolog) sebagai komponen sebuah pipeline, bukan sebagai fitur yang tinggal dinyalakan.

## Praktik Terbaik

### 1. Instrumentasi Siklus Hidup Request di Tepi, Bukan di Mana-mana

Letakkan instrumentasi di titik di mana tanggung jawab berpindah: di batas HTTP, di batas job, di batas scheduler, dan di batas HTTP keluar atau database. Jangan menaburkan `Log::info()` di seluruh controller dan service untuk merekonstruksi apa yang terjadi. Beberapa instrumen batas yang tepat menghasilkan cerita yang koheren; seratus baris log yang berserakan menghasilkan derau yang mahal untuk disimpan dan lambat untuk di-`grep`.

**Mengapa penting**: setiap baris log, span, dan label metrik memiliki biaya berulang dalam hal penyimpanan, ingest, dan waktu query. Instrumentasi yang dipasang di batas ditulis sekali dan mencakup semua jalur kode di belakangnya, termasuk jalur yang akan ditambahkan pengembang berikutnya.

### 2. Keluarkan Log JSON Terstruktur dengan Correlation ID

Baris log teks biasa seperti `Order failed for user 4821` tidak bisa difilter berdasarkan order ID, diagregasi berdasarkan kelas error, atau di-join dengan apa pun. Baris JSON yang membawa `order_id`, `tenant_id`, `request_id`, `trace_id`, `duration_ms`, dan `outcome` bisa melakukan semuanya. Konfigurasikan formatter JSON sekali dan berhentilah memikirkan parsing log selamanya.

**Mengapa penting**: log terstruktur mengubah pencarian log dari sekadar grep teks menjadi bahasa query. Correlation ID-lah yang membuat baris log itu bisa ditemukan sejak awal — tanpanya Anda tidak bisa berpindah dari "pelanggan melaporkan error pukul 14.32" ke request spesifik yang dimaksud.

### 3. Pisahkan Alat Debugging dari Telemetri Produksi

Pulse dan Telescope adalah alat pengembangan dan diagnostik. Pulse adalah dashboard agregat berbasis sampling yang aman dijalankan di produksi pada skala moderat. Telescope merekam setiap request, query, job, dan payload mail secara penuh — ia adalah selang pemadam kebakaran yang harus berada di balik gerbang otorisasi dan batas retensi, atau lebih baik dimatikan di produksi dan dinyalakan secara sengaja ketika terjadi insiden.

**Mengapa penting**: instance Telescope yang terekspos di produksi membocorkan payload request, identifier sesi, dan query database kepada siapa pun yang menebak jalurnya. Ini salah satu temuan keamanan khas Laravel yang paling sering dijumpai di lapangan.

### 4. Trace Lintas Queue dan Scheduler, Bukan Hanya HTTP

Insiden paling mahal dalam aplikasi Laravel melintasi sebuah batas: request selesai dalam 40 ms dan mengembalikan `202 Accepted`, lalu job yang seharusnya mengerjakan pekerjaan itu tidak pernah berjalan, berjalan dua kali, atau memakan sebelas menit. Trace yang hanya mencakup HTTP berakhir di pemanggilan dispatch dan tidak memberi tahu apa pun tentang hasil akhirnya.

**Mengapa penting**: lag antrean dan eksekusi job ganda tidak terlihat oleh metrik tingkat request. Hanya trace yang membawa konteks masuk ke worker, atau metrik yang mengukur latensi antrean, yang akan memunculkannya sebelum pelanggan melakukannya.

### 5. Sediakan Liveness dan Readiness sebagai Dua Pertanyaan Berbeda

Liveness bertanya "apakah proses ini rusak dan harus di-restart?" Readiness bertanya "apakah proses ini seharusnya menerima trafik sekarang?" Keduanya punya jawaban berbeda. Proses yang connection pool database-nya habis tetap hidup tetapi tidak siap melayani. Proses dengan opcache yang rusak tidak memenuhi keduanya. Menggabungkan keduanya dalam satu endpoint `/health` memaksa orchestrator memilih antara restart loop dan mengarahkan trafik ke instance yang rusak.

**Mengapa penting**: Kubernetes, ECS, dan setiap load balancer membedakan keduanya. Endpoint readiness yang hanya memeriksa bahwa PHP berjalan akan terus mengirim trafik ke instance yang tidak bisa menjangkau Redis.

### 6. Alert Berdasarkan Gejala yang Dirasakan Pengguna, Bukan Grafik Infrastruktur

Buat alert untuk error rate, latensi pada persentil 95 atau 99, umur antrean, dan transaksi bisnis yang gagal. Jangan membangunkan manusia karena grafik CPU melewati 70 persen — CPU tinggi dengan latensi yang sehat berarti server berhasil dimanfaatkan, dan alert semacam itu hanya melatih tim Anda untuk mengabaikan panggilan.

**Mengapa penting**: setiap alert yang tidak memerlukan tindakan menggerus kepercayaan pada sistem alerting. Tujuannya adalah panggilan yang selalu berarti "ada pengguna yang dirugikan saat ini juga."

### 7. Batasi Kardinalitas Sebelum Kardinalitas Membatasi Anda

Metrik yang diberi label path mentah (`/orders/84721`) menciptakan satu time series per order. Metrik yang diberi label *pola route* (`orders.show`) menciptakan satu saja. Beri label dengan user ID dan backend metrik Anda akan tumbang, tagihan Anda berlipat, serta query Anda kehabisan waktu.

**Mengapa penting**: ledakan kardinalitas adalah cara paling umum tagihan Prometheus atau metrik terkelola berubah dari ratusan dolar menjadi puluhan ribu dolar per bulan. Label tak terbatas adalah penyebabnya.

### 8. Lakukan Sampling secara Sengaja dan Simpan Semua Error

Lakukan sampling request sukses secara agresif — satu dari sepuluh atau satu dari seratus sudah cukup untuk persentil latensi. Jangan pernah melakukan sampling error. Tail sampling (simpan semua trace dengan status 5xx atau exception) memberi Anda data kegagalan yang lengkap dengan sebagian kecil volume.

**Mengapa penting**: trace yang Anda butuhkan saat insiden selalu trace yang sudah terbuang oleh sampling. Retensi yang berbobot error menyimpan separuh data yang berguna.

### 9. Instrumentasi Hasil Bisnis di Samping Infrastruktur

Lacak peristiwa domain, bukan hanya respons HTTP: order yang dibuat per menit, pembayaran yang ditolak berdasarkan alasan, pendaftaran yang selesai, job yang masuk dead letter. Dashboard yang menampilkan ketersediaan 100 persen dan nol order adalah dashboard yang berguna; dashboard yang hanya menampilkan kotak infrastruktur hijau adalah rasa aman yang palsu.

**Mengapa penting**: ketersediaan itu perlu tetapi tidak cukup. Mode kegagalan yang lolos dari semua pemeriksaan infrastruktur adalah "kode berjalan dan menghasilkan hasil yang salah."

### 10. Perlakukan Telemetri sebagai Pusat Biaya dengan Anggaran

Tentukan sejak awal berapa volume log, volume trace, dan kardinalitas metrik yang sanggup Anda bayar, lalu tegakkan dengan sampling, tier retensi, dan level log. Telemetri yang tumbuh tanpa batas pada akhirnya akan dipotong seluruhnya, dan pemotongan itu selalu terjadi setelah sebuah insiden.

**Mengapa penting**: tim yang tidak bisa menyebutkan anggaran telemetrinya berakhir dengan tagihan log 4.000 dolar dan, secara paradoks, visibilitas yang lebih buruk daripada tim disiplin yang menghabiskan 200 dolar.

## Langkah Implementasi

### Langkah 1: Tentukan Sinyal yang Benar-benar Anda Butuhkan

Mulailah dengan menuliskan pertanyaan yang perlu dijawab, lalu petakan masing-masing ke jenis sinyal. Ini mencegah instrumentasi kurang maupun berlebih.

```text
Pertanyaan                                    Sinyal
--------------------------------------------  ------------------------------
Apakah request gagal saat ini?                Metrik: rate 5xx per route
Route mana yang lambat?                       Metrik: latensi p95 per route
Mengapa request spesifik ini gagal?           Log: entri terstruktur + request_id
Di mana request ini menghabiskan waktu?       Trace: span HTTP -> span DB/Redis
Apakah job yang di-dispatch benar berhasil?   Trace: span job terhubung ke request
Apakah antrean tertinggal?                    Metrik: umur job tertua, kedalaman
Apakah pengguna menyelesaikan checkout?       Metrik: counter bisnis per hasil
Tenant mana yang menghasilkan error?          Field log: tenant_id (bukan label)
```

Perhatikan asimetri pada dua baris terakhir: tenant adalah field log tetapi bukan label metrik, karena jumlah tenant bertambah seiring pertumbuhan basis pelanggan Anda.

### Langkah 2: Standarkan Logging Terstruktur

Konfigurasikan formatter JSON untuk stack produksi agar setiap record log dapat diparse mesin. Pertahankan formatter satu baris yang mudah dibaca manusia untuk pengembangan lokal.

```php
// config/logging.php
return [
    'default' => env('LOG_CHANNEL', 'stack'),

    'channels' => [
        'stack' => [
            'driver' => 'stack',
            'channels' => ['json'],
            'ignore_exceptions' => false,
        ],

        'json' => [
            'driver' => 'monolog',
            'handler' => Monolog\Handler\StreamHandler::class,
            'handler_with' => [
                'stream' => 'php://stdout',
            ],
            'formatter' => Monolog\Formatter\JsonFormatter::class,
            'formatter_with' => [
                'includeStacktraces' => true,
            ],
            'level' => env('LOG_LEVEL', 'info'),
        ],
    ],
];
```

Menulis ke `php://stdout` alih-alih ke berkas yang dirotasi adalah pilihan yang disengaja. Stdout sebuah container dikumpulkan oleh platform (Docker, ECS, Kubernetes) dan dikirim keluar dari mesin, yang berarti satu baris log bertahan meskipun instance yang menghasilkannya mati. Berkas di disk ephemeral container tidak.

Selanjutnya pastikan pemanggilan log Anda membawa data, bukan prosa:

```php
// Lemah: field-nya terjebak di dalam kalimat
Log::warning("Payment declined for order {$order->id}: {$reason}");

// Kuat: field-nya bisa di-query
Log::warning('payment.declined', [
    'order_id' => $order->id,
    'tenant_id' => $order->tenant_id,
    'gateway' => $order->gateway,
    'reason' => $reason,
    'amount_cents' => $order->amount_cents,
    'currency' => $order->currency,
]);
```

Menggunakan kunci pesan bertitik yang stabil (`payment.declined`) sebagai argumen pertama memberi Anda dimensi berkardinalitas rendah untuk dikelompokkan, sementara array konteks membawa detail berkardinalitas tinggi yang pantas masuk log tetapi tidak pernah pantas menjadi label metrik.

### Langkah 3: Tambahkan Correlation ID di Batas HTTP dan Queue

Hasilkan request ID di tepi sistem, hormati ID masuk ketika proksi tepercaya atau layanan hulu menyediakannya, dan lampirkan ke facade `Context` milik Laravel. Laravel secara otomatis menyertakan data `Context` dalam record log, sehingga setiap baris log berikutnya dalam request itu membawanya tanpa perlu perpipaan tambahan.

```php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AssignRequestContext
{
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = $request->headers->get('X-Request-Id') ?: (string) Str::uuid();

        Context::add([
            'request_id' => $requestId,
            'route' => optional($request->route())->getName() ?? 'unmatched',
            'method' => $request->method(),
        ]);

        if ($user = $request->user()) {
            Context::add('user_id', $user->getAuthIdentifier());
        }

        $response = $next($request);

        // Kembalikan agar klien atau layanan hulu bisa mengutipnya di laporan bug.
        $response->headers->set('X-Request-Id', $requestId);

        return $response;
    }
}
```

Payload antrean berada di proses terpisah, jadi konteks harus diserialisasi ke dalam job. `Queue::createPayloadUsing` berjalan ketika payload dibangun dan memberi Anda tempat untuk mencapnya:

```php
// app/Providers/AppServiceProvider.php
use Illuminate\Queue\Events\JobProcessing;
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Facades\Queue;

public function boot(): void
{
    Queue::createPayloadUsing(function () {
        return ['request_id' => Context::get('request_id')];
    });

    Queue::before(function (JobProcessing $event) {
        $requestId = $event->job->payload()['request_id'] ?? null;

        if ($requestId) {
            Context::add('request_id', $requestId);
        }
    });
}
```

Dengan ini terpasang, baris log sebuah job berbagi request ID dengan request HTTP yang melepasnya, sehingga Anda bisa berpindah dari request ke job dan kembali dalam satu query.

### Langkah 4: Pasang dan Jaga Laravel Pulse

Pulse memberi Anda pandangan agregat atas request lambat, query lambat, throughput antrean, cache hit rate, dan metrik server tanpa merekam payload individual. Pasang, lalu batasi aksesnya secara eksplisit.

```bash
composer require laravel/pulse
php artisan vendor:publish --provider="Laravel\Pulse\PulseServiceProvider"
php artisan migrate
```

```php
// app/Providers/AppServiceProvider.php
use Laravel\Pulse\Facades\Pulse;

public function boot(): void
{
    Pulse::user(fn ($user) => [
        'name' => $user->name,
        'extra' => $user->email,
        'avatar' => $user->avatar_url,
    ]);

    // Hanya staf yang boleh melihat dashboard, dan tidak di ruang path publik.
    Pulse::authorize(fn ($request) => $request->user()?->isStaff() ?? false);
}
```

```php
// config/pulse.php (kutipan)
'enabled' => env('PULSE_ENABLED', true),

'recorders' => [
    \Laravel\Pulse\Recorders\SlowRequests::class => [
        'threshold' => 1000, // milidetik
        'sample_rate' => 1,
    ],
    \Laravel\Pulse\Recorders\Queues::class => [
        'sample_rate' => 0.1, // 1 dari 10 job sudah cukup untuk throughput
    ],
],
```

Jalankan dua daemon yang membuat Pulse tetap berguna: `php artisan pulse:check` untuk metrik tingkat server dan `php artisan pulse:work` jika Anda memakai kartu berbasis antrean (query lambat, job lambat, request keluar lambat). Keduanya berada di bawah supervisor seperti konfigurasi supervisor Horizon atau unit systemd, bukan di jalur request.

Sampling dikonfigurasi per recorder melalui `sample_rate`, tuas termurah yang Anda miliki untuk menahan pertumbuhan penyimpanan Pulse itu sendiri. Mulai dari 1 untuk request lambat dan error, lalu turunkan ke 0,1 atau lebih rendah untuk recorder bervolume tinggi seperti query dan job.

### Langkah 5: Rangkai Tracing OpenTelemetry

Tracing adalah yang menghubungkan sebuah request HTTP dengan query yang dijalankannya dan job yang dilepaskannya. Ekstensi auto-instrumentation PHP menangani Laravel, PDO, Redis, dan Guzzle secara langsung, itulah sebabnya konfigurasinya hampir seluruhnya berupa variabel environment.

```bash
composer require open-telemetry/sdk \
    open-telemetry/exporter-otlp \
    open-telemetry/opentelemetry-auto-laravel

pecl install opentelemetry
```

```text
# .env (produksi)
OTEL_PHP_AUTOLOAD_ENABLED=true
OTEL_SERVICE_NAME=laravel-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
OTEL_RESOURCE_ATTRIBUTES=deployment.environment=production,service.version=2.14.0
```

Sampler `parentbased_traceidratio` adalah bagian pentingnya: ia mengambil sampel sepuluh persen request *akar* tetapi menyimpan setiap span anak dari trace yang sudah disampling, sehingga sebuah trace tidak pernah terekam setengah. Prefiks `parentbased_` juga berarti ketika layanan hulu yang sudah menyalin request memanggil Anda, keputusan mereka diteruskan alih-alih Anda mengundi ulang.

Arahkan exporter ke sebuah collector, jangan pernah langsung ke endpoint vendor. Collector adalah tempat Anda menambahkan tail sampling, penyaringan atribut, batching, dan exporter kedua — semuanya akan Anda butuhkan dalam sebulan dan tidak satu pun bisa diekspresikan lewat variabel environment tingkat aplikasi.

### Langkah 6: Instrumentasi Job Antrean dan Tugas Terjadwal

Auto-instrumentation mencakup eksekusi job tetapi tidak dua hal yang sebenarnya sering gagal pada antrean: berapa lama job menunggu sebelum mulai, dan apakah ia berhasil. Rekam keduanya secara eksplisit.

```php
namespace App\Jobs\Concerns;

use Illuminate\Support\Facades\Log;
use Throwable;

trait ObservesJobLifecycle
{
    public function middleware(): array
    {
        return [new \Illuminate\Queue\Middleware\WithoutOverlapping($this->uniqueId())];
    }

    public function handleObserved(callable $work): void
    {
        $startedAt = microtime(true);
        $enqueuedAt = $this->enqueuedAtTimestamp();

        Log::info('job.started', [
            'job' => static::class,
            'queue' => $this->queue,
            'attempt' => $this->attempts(),
            'wait_ms' => $enqueuedAt ? (int) (($startedAt - $enqueuedAt) * 1000) : null,
        ]);

        try {
            $work();
        } catch (Throwable $e) {
            Log::error('job.failed', [
                'job' => static::class,
                'exception' => $e::class,
                'message' => $e->getMessage(),
                'duration_ms' => (int) ((microtime(true) - $startedAt) * 1000),
            ]);

            throw $e;
        }

        Log::info('job.completed', [
            'job' => static::class,
            'duration_ms' => (int) ((microtime(true) - $startedAt) * 1000),
        ]);
    }

    abstract protected function enqueuedAtTimestamp(): ?float;
}
```

Untuk tugas terjadwal, bungkus `Schedule::run` dalam event listener alih-alih menduplikasi logging di setiap command. `ScheduledTaskFinished` dan `ScheduledTaskFailed` keduanya membawa command tugas dan exit code, yang persis dibutuhkan alert "apakah rekonsiliasi malam tadi berjalan".

Dua aturan operasional melengkapi instrumentasi ini. Pertama, selalu setel `retry_after` pada koneksi antrean lebih besar secara ketat daripada `$timeout` job; worker yang mengambil kembali job di tengah jalan menghasilkan efek samping ganda yang tampak persis seperti bug kode. Kedua, pantau *umur job tertua*, bukan hanya kedalaman antrean — antrean dengan sepuluh job yang tertuanya berumur dua jam lebih buruk daripada antrean dengan seribu job yang mengalir normal.

### Langkah 7: Bangun Endpoint Health dan Readiness

Pisahkan kedua endpoint dan buat masing-masing menjawab pertanyaannya sendiri. Daftarkan keduanya di luar grup middleware `web` agar tidak terpengaruh sesi, cookie, atau CSRF.

```php
// routes/health.php
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Redis;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\Cache;

Route::get('/healthz', function () {
    // Liveness: apakah proses PHP mampu melayani sama sekali?
    return response()->json(['status' => 'ok']);
});

Route::get('/readyz', function () {
    $checks = [];

    try {
        DB::select('select 1');
        $checks['database'] = 'ok';
    } catch (\Throwable $e) {
        $checks['database'] = 'fail';
    }

    try {
        Redis::connection()->ping();
        $checks['redis'] = 'ok';
    } catch (\Throwable $e) {
        $checks['redis'] = 'fail';
    }

    try {
        Cache::store('redis')->put('health:probe', '1', 5);
        $checks['cache'] = Cache::store('redis')->get('health:probe') === '1' ? 'ok' : 'fail';
    } catch (\Throwable $e) {
        $checks['cache'] = 'fail';
    }

    // Penumpukan worker adalah masalah readiness bagi endpoint berbasis antrean.
    $checks['queue'] = (bool) Cache::get('health:queue-stale', false) ? 'fail' : 'ok';

    $healthy = ! in_array('fail', $checks, true);

    return response()->json(
        ['status' => $healthy ? 'ok' : 'degraded', 'checks' => $checks],
        $healthy ? 200 : 503,
    );
});
```

```text
# Pemasangan probe Kubernetes
livenessProbe:
  httpGet: { path: /healthz, port: 8080 }
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet: { path: /readyz, port: 8080 }
  periodSeconds: 5
  failureThreshold: 2
```

Jaga pemeriksaan readiness tetap murah. Probe readiness berjalan setiap beberapa detik pada setiap pod; jika ia menjalankan tiga query agregat dan satu penulisan cache, Anda baru saja menambahkan sumber beban permanen yang berskala mengikuti jumlah replika. Baca-tulis cache di atas sudah berada di batas yang dapat diterima — ganti dengan `PING` jika klien Redis Anda mendukungnya dengan murah.

### Langkah 8: Tetapkan SLO dan Arahkan Alert

Tuliskan objektifnya sebelum menulis aturan alert, karena alert hanya bermakna relatif terhadap sebuah objektif. Rangkaian awal yang wajar untuk API Laravel:

```text
Objektif                        Target        Jendela   Alert ketika
------------------------------  ------------  --------  -----------------------------
Ketersediaan (non-5xx)          99,9%         30 hari   Burn rate > 14x selama 1 jam
Latensi p95 < 400 ms            99% dari 5m   30 hari   p95 > 400 ms selama 10 menit
Umur antrean < 60 s             99%           7 hari    Umur job tertua > 300 s
Tingkat sukses pembayaran       > 98%         1 hari    Rate < 97% selama 15 menit
```

Nyatakan alert terhadap objektifnya, bukan terhadap infrastruktur mentah:

```yaml
# prometheus/rules/laravel.yml
groups:
  - name: laravel-api
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{service="laravel-api",status=~"5.."}[5m]))
            /
          sum(rate(http_requests_total{service="laravel-api"}[5m])) > 0.01
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "Rate 5xx di atas 1% selama 10 menit"
          runbook: "https://runbooks.internal/laravel/high-error-rate"

      - alert: QueueAgeHigh
        expr: laravel_queue_oldest_job_age_seconds{queue="default"} > 300
        for: 5m
        labels:
          severity: page
        annotations:
          summary: "Antrean default tertinggal lebih dari 5 menit"

      - alert: QueueWorkersDown
        expr: sum(laravel_queue_workers_running) by (queue) == 0
        for: 2m
        labels:
          severity: page
        annotations:
          summary: "Tidak ada worker berjalan untuk antrean yang punya backlog"
```

Setiap alert membutuhkan tautan runbook dan pemilik yang disebutkan namanya. Alert tanpa pemilik menjadi masalah semua orang, dan karena itu bukan masalah siapa pun.

### Langkah 9: Verifikasi Pipeline dari Ujung ke Ujung

Instrumentasi yang tidak diverifikasi hanyalah dekorasi. Setelah semuanya terpasang, buktikan setiap jalur bekerja dengan sengaja merusaknya di lingkungan staging:

```bash
# 1. Log terstruktur dengan correlation ID
curl -s -H "X-Request-Id: verify-123" https://staging.example.com/api/v1/orders/1 \
  -o /dev/null -D - | grep -i x-request-id

# 2. Baris log harus JSON dan membawa request_id yang sama
kubectl logs -l app=laravel-api --tail=100 | grep 'verify-123'

# 3. Readiness harus gagal ketika dependensi mati
kubectl exec deploy/redis -- redis-cli SHUTDOWN NOSAVE || true
curl -s -o /dev/null -w '%{http_code}\n' https://staging.example.com/readyz

# 4. Trace harus mencakup batas job
artisan tinker --execute="dispatch(new App\Jobs\ReconcileLedger);"
```

Setiap pemeriksaan punya kegagalan spesifik yang harus dicari. Jika `X-Request-Id` dikembalikan tetapi tidak muncul di log, middleware `Context` terdaftar setelah kanal log di-resolve, atau grup middleware-nya tidak terpasang. Jika `/readyz` mengembalikan 200 saat Redis dimatikan, probe-nya ter-cache di suatu tempat atau melewati store. Jika job tidak menghasilkan span, ekstensi OpenTelemetry sebenarnya tidak termuat di container worker — image yang berbeda dari container web adalah penyebab yang paling sering.

Terakhir, tambahkan pemeriksaan ini ke CI sebagai contract test terhadap stack compose. Regresi observabilitas bersifat senyap secara alami; pengujian yang menegaskan "sebuah request menghasilkan tepat satu baris log JSON berisi request_id dan satu trace" adalah asuransi murah terhadap refactor yang diam-diam menghapus keduanya.

### Langkah 10: Tinjau Anggaran Sinyal Setiap Kuartal

Observabilitas mengalami drift. Route berganti nama dan meninggalkan deret metrik yatim, sebuah baris log debug sementara bertahan sampai produksi, dan recorder yang berguna saat insiden terus menulis 40 GB per bulan. Jadwalkan tinjauan berulang dengan tiga pertanyaan: alert mana yang menyala dan adakah yang sekadar derau, field log mana yang tidak pernah di-query, dan label metrik mana yang bertambah kardinalitasnya sejak kuartal lalu.

Perlakukan hasilnya sebagai perubahan kode di repositori — hapus baris log mati, buang label yang tak terpakai, turunkan sample rate — sehingga tinjauan menghasilkan diff, bukan opini. Tooling yang dibahas di sini — Monolog, `Context`, Pulse, OpenTelemetry — sebagian besar dapat dipertukarkan. Disiplin untuk bertanya "pertanyaan apa yang akan ini jawab pukul 3 pagi" adalah yang sebenarnya menjaga aplikasi Laravel tetap terbaca saat menanggung beban.
