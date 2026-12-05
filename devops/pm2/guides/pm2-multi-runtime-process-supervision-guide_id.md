---
title: "Panduan Supervisi Proses Multi-Runtime dengan PM2"
description: "Cara mengawasi binary Go, worker Python, konsumer antrean PHP, dan job shell memakai PM2: penimpaan interpreter, penanganan sinyal per runtime, logging tanpa buffer, anggaran memori, serta probe kesehatan tanpa wait_ready."
category: "devops"
technology: "pm2"
difficulty: "intermediate"
type: "guide"
locale: "id"
---

# Panduan Supervisi Proses Multi-Runtime dengan PM2

## Pendahuluan

PM2 diperkenalkan sebagai process manager Node.js, tetapi tidak ada bagian dari supervisornya yang khusus Node. Ia melakukan fork pada proses anak, menangkap stdout dan stderr-nya, memantau exit code, menjalankan ulang proses saat mati, lalu menampilkan seluruhnya lewat satu `pm2 list`. Kontrak itu berlaku sama untuk layanan Go hasil kompilasi, konsumer Python yang menarik pesan dari antrean, worker PHP, atau job shell yang merapikan berkas.

Tim memilih pendekatan ini karena alternatifnya adalah supervisor berbeda untuk tiap runtime: systemd untuk binary Go, supervisord untuk worker Python, dan loop `while true` buatan sendiri untuk konsumer PHP. Masing-masing punya format log sendiri, kebijakan restart sendiri, dan cara sendiri untuk dijalankan saat boot. Menyatukannya di bawah PM2 memberi satu permukaan status, satu pipeline log, satu mekanisme boot lewat `pm2 save`, dan satu primitif reload.

Biayanya adalah default PM2 mengasumsikan Node. Tebakan `interpreter` dari ekstensi berkas, cluster mode yang diam-diam tidak berpengaruh di luar Node, `wait_ready` yang tidak mungkin dipanggil aplikasi non-Node, dan stdout Python yang memakai buffer blok semuanya adalah mode kegagalan yang terlihat seperti "PM2 rusak" padahal salah konfigurasi. Panduan ini membahas konfigurasi yang dibutuhkan tiap runtime, beserta pola supervisi pengganti fitur yang hanya tersedia di Node.

## Praktik Terbaik

### 1. Nyatakan Interpreter Secara Eksplisit, Jangan Bergantung pada Tebakan

Saat menjalankan `pm2 start ./bin/worker`, PM2 menyimpulkan interpreter dari ekstensi skrip dan jatuh ke `node` bila ekstensinya tidak dikenali. Binary hasil kompilasi tanpa ekstensi, konsumer `.php`, atau skrip Python yang dijalankan dengan flag keliru akan diserahkan ke Node, gagal seketika, lalu masuk loop restart yang di `pm2 list` hanya tampak sebagai penghitung restart yang naik.

Setel `interpreter` untuk setiap aplikasi non-Node. Gunakan `"none"` untuk binary hasil kompilasi dan untuk skrip yang baris shebang-nya sudah memilih runtime.

```javascript
{
  name: "ingest-go",
  script: "./bin/ingest",
  interpreter: "none",
  exec_mode: "fork",
}
```

Nilai `"none"` berarti "jalankan berkas ini langsung". Itu setelan yang benar untuk binary Go, Rust, dan C, serta untuk apa pun yang punya baris shebang valid.

### 2. Paksa `exec_mode: "fork"` di Luar Node

Opsi `instances` dan cluster mode ada karena Node menjalankan satu event loop per proses, sehingga PM2 membungkus modul `cluster` bawaan untuk melakukan fork worker yang berbagi listening socket. Go, Python, dan PHP tidak punya modul semacam itu. Menyetel `instances: 4` pada binary Go tidak menghasilkan empat worker yang berbagi port; tergantung versi dan konfigurasi, ia menjalankan empat proses independen yang berebut port yang sama, atau mengabaikan setelan tersebut.

Jalankan satu proses PM2 per proses OS untuk aplikasi non-Node, dan lakukan scaling dengan `pm2 scale` hanya bila setiap instance mengikat port sendiri atau mengambil pesan dari antrean bersama. Kedua pola diperlihatkan pada Langkah 2.

### 3. Tangani Sinyal Sesuai Kebiasaan Tiap Runtime

Jalur graceful PM2 adalah `SIGINT` pada `pm2 reload` dan `stop`, lalu `SIGKILL` setelah `kill_timeout` yang default-nya 1600 ms. Aplikasi Node yang mendengarkan `SIGINT` akan menguras pekerjaan dengan rapi. Default yang sama di runtime lain merusak dengan cara berbeda:

- Program Go tanpa penangan sinyal langsung mati, memutus request yang sedang berjalan dan meninggalkan port TCP dalam keadaan `TIME_WAIT`.
- Worker Python tanpa penangan akan memunculkan `KeyboardInterrupt` di titik mana pun ia sedang dieksekusi, yang bisa memotong acknowledgement pesan dan menggandakan pekerjaan.
- Konsumer PHP tanpa `pcntl_signal` akan terus berputar sampai kernel mematikannya, dan tidak pernah menyelesaikan pesan yang sedang diproses.

Setiap runtime butuh rutinitas drain sendiri, dan `kill_timeout` harus lebih besar dari drain terpanjang yang diizinkan aplikasi. Praktik 3 ini menjadi Langkah 4 dalam penerapannya.

### 4. Ganti `wait_ready` dengan Probe Eksternal

`wait_ready: true` membuat PM2 menahan status "online" sampai aplikasi memanggil `process.send('ready')`. Itu pesan IPC yang hanya bisa dikirim proses Node. Aplikasi non-Node tidak pernah mengirimnya, sehingga PM2 menunggu sampai `listen_timeout` habis lalu memutuskan aplikasi online juga, yang menghapus manfaatnya dan menambah penalti tetap pada setiap reload.

Untuk runtime non-Node, buang `wait_ready` dan periksa kesiapan dari luar: endpoint HTTP lokal, pemeriksaan Unix socket, atau berkas heartbeat yang disentuh worker setelah inisialisasi. Langkah 5 membangun skrip probe yang berlaku untuk keempat runtime.

### 5. Salurkan Flag Runtime Lewat `interpreter_args` atau Wrapper

Argumen untuk program masuk ke `args`, argumen untuk interpreter masuk ke `interpreter_args`. Menukar keduanya adalah kesalahan umum: `args: "-u"` pada aplikasi Python mengirim `-u` ke argv skrip Anda, bukan ke interpreter, sehingga buffering tidak pernah dimatikan.

```javascript
{
  name: "queue-python",
  script: "worker.py",
  interpreter: "python3",
  interpreter_args: "-u",
  args: "--queue emails --concurrency 4",
}
```

Bila daftar flag tumbuh melewati dua atau tiga item, gunakan skrip wrapper kecil. Wrapper menjaga berkas ecosystem tetap terbaca dan memberi satu tempat untuk menambahkan `exec` agar runtime menggantikan shell, bukan menjadi anak proses yang tidak bisa diberi sinyal oleh PM2.

### 6. Anggarkan Memori per Proses, dan Ingat Apa yang Tidak Dihitung

`max_memory_restart` memantau resident set size proses yang diawasi. Untuk binary Go itu berarti seluruh aplikasi, karena goroutine hidup dalam satu proses. Untuk Python, angka itu tidak mencakup apa pun yang di-fork dengan `multiprocessing`, dan untuk PHP tidak mencakup anak proses yang dijalankan oleh loop supervisor. Anak-anak itu tetap memegang memori setelah PM2 me-restart induknya — itulah cara sebuah host kehabisan memori sementara setiap aplikasi PM2 terbaca 180 MB.

Anggarkan seluruh pohon proses, bukan hanya proses yang dipantau: setel `max_memory_restart` sekitar 60-70 persen dari limit cgroup atau kontainer per aplikasi, dan tegakkan sisanya di level cgroup.

### 7. Pastikan Setiap Runtime Menulis ke stdout Tanpa Buffer

PM2 menangkap stdout dan stderr dengan mem-pipe-nya ke berkas log. Pipe bukan terminal, jadi runtime yang line-buffer di TTY akan beralih ke buffer blok saat keluarannya berupa pipe. Python adalah kasus klasiknya: `pm2 logs` tidak menampilkan apa pun selama beberapa menit lalu mengeluarkan ledakan 4 KB. Output buffering PHP dan penulis `bufio` Go berperilaku serupa.

Aktifkan mode tanpa buffer milik runtime (`python3 -u` atau `PYTHONUNBUFFERED=1`), lakukan flush eksplisit pada loop berjalan lama, dan jangan pernah menulis ke berkas log PM2 dari dalam aplikasi. Satu penulis per berkas, dan itu PM2.

### 8. Biarkan PM2 Pemilik PID, Bukan systemd

Proses yang diawasi systemd sekaligus PM2 akan restart dua kali lebih cepat dan menulis log di dua tempat, karena dua supervisor sama-sama merasa memiliki exit code-nya. Pilih satu pemilik per proses. Pembagian yang lazim: systemd menyalakan daemon PM2 sekali saat boot (`pm2 startup` plus `pm2 save`), dan PM2 menjalankan semua aplikasi — termasuk unit systemd lama untuk binary Go yang kini seharusnya dikelola PM2.

Hapus unit lama saat memindahkan proses ke bawah PM2. Dua supervisor pada satu PID lebih buruk daripada salah satunya saja.

### 9. Jauhkan Pekerjaan Sekali-Jalan dari Supervisor

PM2 mengharapkan proses berumur panjang. Skrip yang keluar setelah tugasnya selesai akan dijalankan ulang selamanya, dan `restart_delay` hanya memperlambat serta memperbanyak kebisingan loop itu. Setel `autorestart: false` untuk pekerjaan sekali-jalan yang sah, atau biarkan pekerjaan berbentuk cron tetap di systemd timer tempatnya berada. Proses yang disupervisi seharusnya bisa menjawab pertanyaan "apa artinya proses ini hidup?" — job malam hari tidak bisa.

### 10. Reload Menggantikan Restart untuk Semua Runtime, Termasuk Non-Node

`pm2 reload` mengirim `SIGINT`, menunggu `kill_timeout`, lalu menyalakan pengganti. Pada fork mode tidak ada serah-terima socket, jadi reload tetap menyisakan jeda singkat; namun ia memberi proses lama kesempatan menguras pekerjaan, yang tidak diberikan `restart`. Gunakan `reload` untuk konsumer antrean dan layanan Go yang memegang koneksi, dan pasangkan dengan probe kesiapan agar load balancer berhenti mengirim trafik sebelum jeda itu terbuka.

## Langkah Implementasi

### Langkah 1: Inventarisasi Proses dan Tentukan Batas Supervisi

Daftar dulu apa yang benar-benar berjalan di host sebelum menulis konfigurasi: runtime, perintah start, apakah ia mengikat port, apa yang ditulisnya, dan siapa yang me-restart-nya hari ini. Pindahkan satu runtime per siklus deploy, jangan menukar semuanya sekaligus, agar kegagalan bisa dilacak.

```bash
# Apa yang berjalan, dan di bawah supervisor mana?
systemctl list-units --type=service --state=running | grep -v systemd
ps -eo pid,ppid,comm,rss,args --sort=-rss | head -20
pm2 list
```

Catat untuk setiap proses apakah ia berumur panjang, apakah instance ganda aman (konsumer antrean ya, server yang mengikat port tidak), dan berapa lama shutdown bersihnya. Waktu drain itulah `kill_timeout`.

### Langkah 2: Tulis Berkas Ecosystem Multi-Runtime

Setiap aplikasi menyatakan interpreter, mode eksekusi, anggaran drain, dan batas memori. Perhatikan bahwa kedua konsumer antrean melakukan scaling per instance karena broker memberi setiap worker pesan berbeda; API Go tidak, karena ia mengikat port.

```javascript
// ecosystem.config.js
module.exports = {
  apps: [
    {
      name: "ingest-go",
      script: "./bin/ingest",
      interpreter: "none",
      exec_mode: "fork",
      instances: 1,
      kill_timeout: 15000,
      max_memory_restart: "400M",
      env: { APP_ENV: "production", HTTP_ADDR: ":8080" },
    },
    {
      name: "queue-python",
      script: "worker.py",
      interpreter: "python3",
      interpreter_args: "-u",
      args: "--queue emails --concurrency 4",
      exec_mode: "fork",
      instances: 2,
      kill_timeout: 30000,
      max_memory_restart: "700M",
      exp_backoff_restart_delay: 200,
      min_uptime: "20s",
      max_restarts: 15,
      env: { PYTHONUNBUFFERED: "1", APP_ENV: "production" },
    },
    {
      name: "billing-php",
      script: "bin/consumer.php",
      interpreter: "php",
      args: "--queue billing --max-messages=0",
      exec_mode: "fork",
      instances: 1,
      kill_timeout: 20000,
      max_memory_restart: "300M",
      env: { APP_ENV: "production" },
    },
    {
      name: "report-sweeper",
      script: "scripts/sweep-reports.sh",
      interpreter: "bash",
      exec_mode: "fork",
      autorestart: false,
      cron_restart: "0 3 * * *",
      env: { APP_ENV: "production" },
    },
  ],
};
```

`cron_restart` pada aplikasi sekali-jalan berarti PM2 menjalankannya sesuai jadwal dan membiarkannya berhenti di antaranya ketika `autorestart` bernilai false. Itu menangani kasus "job malam hari" tanpa unit timer terpisah, dan log-nya berakhir di tempat yang sama dengan yang lain.

### Langkah 3: Pastikan Setiap Runtime Melakukan Flush Keluarannya

Verifikasi per runtime, jangan diasumsikan. Uji penerimaannya: satu baris log muncul dalam hitungan detik setelah kejadian.

```bash
# Python: -u berasal dari interpreter_args di atas; pastikan berlaku
pm2 restart queue-python --update-env
pm2 logs queue-python --lines 5 --nostream

# Pemeriksaan satu baris bahwa buffering mati, dijalankan di luar PM2 sebagai pembanding
python3 -c "import sys; print(sys.stdout.isatty())"
```

Untuk Go, flush buffer eksplisit dengan memakai `log` atau `fmt.Fprintln(os.Stdout, ...)` pada jalur panas, atau panggil `bufio.Writer.Flush()` di akhir setiap unit pekerjaan. Untuk PHP, panggil `flush()` setelah penulisan bila `ob_start()` aktif, dan setel `output_buffering = 0` pada konfigurasi CLI. Worker yang mengelompokkan log demi performa sebaiknya melakukan flush pada interval hitungan detik, bukan saat buffer penuh.

### Langkah 4: Terapkan Rutinitas Drain di Setiap Runtime

Setiap runtime butuh shutdown tiga fase yang sama: berhenti menerima pekerjaan baru, selesaikan yang sedang berjalan, keluar dengan kode nol. Versi Go mengikat `Shutdown` server HTTP ke konteks sinyal.

```go
// ingest-go: drain graceful pada SIGINT/SIGTERM
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

srv := &http.Server{Addr: os.Getenv("HTTP_ADDR"), Handler: mux}

go func() {
    if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
        log.Fatalf("listen: %v", err)
    }
}()

<-ctx.Done()
log.Println("draining")

shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()

if err := srv.Shutdown(shutdownCtx); err != nil {
    log.Printf("forced close: %v", err)
}
log.Println("stopped")
```

Worker Python melakukan acknowledge pesan yang sedang diproses sebelum keluar, sehingga proses yang dimatikan tidak menggandakan pekerjaan.

```python
# worker.py: selesaikan pesan saat ini, lalu keluar
import signal
import sys
import threading

stopping = threading.Event()


def handle_signal(signum, frame):
    print(f"sinyal {signum} diterima, menyelesaikan pesan saat ini", flush=True)
    stopping.set()


signal.signal(signal.SIGINT, handle_signal)
signal.signal(signal.SIGTERM, handle_signal)

while not stopping.is_set():
    message = broker.fetch(timeout=5)
    if message is None:
        continue
    try:
        process(message)
        broker.ack(message)
    except Exception as exc:
        print(f"pesan gagal {message.id}: {exc}", flush=True)
        broker.nack(message, requeue=True)

print("drained", flush=True)
sys.exit(0)
```

Konsumer PHP memakai `pcntl_async_signals` agar sinyal dikirim di antara statement, bukan pada panggilan blocking berikutnya yang mungkin tidak pernah datang.

```php
<?php
// bin/consumer.php
declare(strict_types=1);

$running = true;

pcntl_async_signals(true);
pcntl_signal(SIGINT, function () use (&$running): void {
    fwrite(STDOUT, "sinyal diterima, menyelesaikan pesan saat ini\n");
    $running = false;
});
pcntl_signal(SIGTERM, function () use (&$running): void {
    $running = false;
});

while ($running) {
    $message = $broker->reserve(5);
    if ($message === null) {
        continue;
    }
    try {
        $handler->handle($message);
        $broker->ack($message);
    } catch (Throwable $e) {
        fwrite(STDERR, "pesan gagal: {$e->getMessage()}\n");
        $broker->release($message);
    }
}

fwrite(STDOUT, "drained\n");
exit(0);
```

Setel `kill_timeout` di atas anggaran drain masing-masing: Go 15 detik untuk shutdown server 10 detik, Python 30 detik untuk fetch 5 detik plus pemrosesan, PHP 20 detik untuk reserve 5 detik. PM2 mengirim `SIGKILL` ketika anggaran habis, dan kill itulah yang menghasilkan pekerjaan setengah jadi.

### Langkah 5: Periksa Kesiapan dari Luar

Karena `wait_ready` tidak tersedia, sediakan probe yang bisa dipenuhi runtime mana pun dan biarkan status PM2 sendiri menjadi sumbernya. Untuk layanan HTTP, probe-nya adalah endpoint kesehatan. Untuk konsumer antrean, hidup berarti prosesnya ada dan log-nya bergerak baru-baru ini.

```bash
#!/usr/bin/env bash
# scripts/pm2-health.sh — keluar 0 bila semua aplikasi online dan segar
set -euo pipefail

# PM2 mengeluarkan JSON; tidak perlu pipe untuk membacanya
pm2 jlist > /tmp/pm2-state.json

python3 - <<'PY'
import json
import sys
import time

state = json.load(open("/tmp/pm2-state.json"))
now = time.time() * 1000
bad = []

for app in state:
    env = app.get("pm2_env", {})
    name = env.get("name", "?")
    status = env.get("status")
    restarts = env.get("restart_time", 0)
    if status != "online":
        bad.append(f"{name}: status={status}")
        continue
    if restarts > 20:
        bad.append(f"{name}: restart_time={restarts}")
    uptime_start = env.get("pm_uptime")
    if uptime_start and now - uptime_start > 0:
        pass  # uptime hanya informatif di sini, bukan sinyal kesehatan

if bad:
    print("tidak sehat:", "; ".join(bad))
    sys.exit(1)

print("semua aplikasi online")
PY
```

Jalankan probe ini dari sistem monitoring pada interval satu menit dan beri alert saat exit code bernilai 1. Penghitung restart yang terus naik setelah deploy adalah sinyal paling awal bahwa sebuah aplikasi sedang crash-loop di bawah runtime yang tidak ia pahami.

Untuk konsumer antrean yang seharusnya sibuk, tambahkan pemeriksaan staleness terhadap baris log terakhir, bukan sekadar keberadaan proses:

```bash
# Beri alert bila konsumer tidak menghasilkan output 10 menit sementara antrean berisi
LAST=$(stat -c %Y /opt/data/logs/queue-python-out.log 2>/dev/null || echo 0)
AGE=$(( $(date +%s) - LAST ))
if [ "$AGE" -gt 600 ]; then
  echo "queue-python diam selama ${AGE} detik" >&2
  exit 1
fi
```

### Langkah 6: Setel Kebijakan Restart per Runtime

Perilaku restart default memperlakukan crash cepat sebagai kejadian normal dan langsung menjalankan ulang, yang mengubah interpreter keliru menjadi loop rapat yang memenuhi disk dengan stack trace. Setiap runtime mendapat kebijakan yang cocok dengan lamanya ia menjadi berguna.

```javascript
{
  name: "queue-python",
  min_uptime: "20s",
  max_restarts: 15,
  restart_delay: 0,
  exp_backoff_restart_delay: 200,
}
```

`min_uptime` mendefinisikan apa yang dihitung sebagai start berhasil, `max_restarts` membatasi berapa kegagalan dalam jendela itu yang ditoleransi PM2 sebelum aplikasi ditandai `errored`, dan `exp_backoff_restart_delay` membuat percobaan ulang makin lambat alih-alih menghantam dependensi yang sedang mati. Untuk binary Go yang memuat model besar saat boot, naikkan `min_uptime` ke 60 detik agar start yang lambat tetapi bekerja tidak dihitung sebagai crash.

### Langkah 7: Sambungkan Persistensi Boot dan Rotasi Log

Cerita boot PM2 adalah unit systemd yang menyalakan daemon dan memutar ulang daftar proses tersimpan. Tidak ada yang lain di host ini yang boleh menyalakan proses-proses tersebut.

```bash
pm2 start ecosystem.config.js
pm2 save
pm2 startup systemd -u app --hp /home/app
# Pasang pm2-logrotate sekali per host, lalu setel kebijakannya
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 50M
pm2 set pm2-logrotate:retain 10
pm2 set pm2-logrotate:compress true
```

Rotasi berdasarkan ukuran untuk konsumer yang berisik dan berdasarkan waktu untuk yang sepi. Worker PHP yang mencatat satu baris per pesan bisa menghasilkan gigabyte dalam sehari, dan rotasi berbasis ukuran adalah satu-satunya kebijakan yang bereaksi cukup cepat.

### Langkah 8: Jalankan Drill Reload Sebelum Memercayai Setelan

Rutinitas drain yang belum pernah diuji hanyalah dugaan. Paksa reload saat ada beban dan amati apa yang benar-benar dilakukan aplikasi: apakah pekerjaan yang sedang berjalan selesai, apakah port dilepas, dan apakah log menampilkan pesan drain alih-alih stack trace.

```bash
# Mulai reload saat aplikasi memiliki pekerjaan berjalan
pm2 reload ingest-go --wait-ready

# Pastikan proses lama menguras, bukan mati
pm2 logs ingest-go --lines 20 --nostream

# Verifikasi tidak ada proses yatim yang memegang port atau reservasi antrean
ss -lntp | grep 8080
ps -eo pid,ppid,etime,args | grep -E "ingest|worker.py|consumer.php" | grep -v grep
```

Lakukan hal yang sama untuk `pm2 stop` dan jalur `SIGKILL` saja (`kill -9` pada proses anak) untuk melihat apa yang dilakukan supervisor saat grace tidak tersedia. Perkirakan penghitung restart bergerak; pastikan aplikasi kembali tanpa `pm2 delete` manual.

Bila drill lolos, setelan selesai. PM2 bisa mengawasi executable apa pun, tetapi ia mengonfigurasi dirinya seolah semua executable adalah Node — menyatakan `interpreter` dan `exec_mode` secara eksplisit, menerapkan rutinitas drain dalam idiom tiap runtime, mematikan output buffering, dan mengganti `wait_ready` dengan probe eksternal menutup empat celah yang membuat supervisi multi-runtime terlihat tidak andal. Begitu runtime-runtime itu berbagi satu berkas ecosystem, `pm2 list` menjadi inventaris host yang nyata dan `pm2 reload` menjadi satu primitif drain alih-alih empat perilaku shutdown berbeda.
