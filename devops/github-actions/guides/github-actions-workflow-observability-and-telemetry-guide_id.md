---
title: "Panduan Observabilitas dan Telemetri Workflow GitHub Actions"
description: "Menginstrumentasi GitHub Actions sebagai sistem produksi: ringkasan job, anotasi, metrik run dan job dari REST API, webhook workflow_job, trace OpenTelemetry, dashboard, serta peringatan yang menangkap degradasi sebelum menjadi gangguan."
category: "devops"
technology: "github-actions"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Observabilitas dan Telemetri Workflow GitHub Actions

## Pendahuluan

Build yang merah itu berisik. Pipeline yang diam-diam melambat empat puluh persen, mulai mengantre sebelas menit sebelum runner mengambilnya, dan gagal flaky satu dari sembilan run itu senyap — tidak ada yang gagal, jadi tidak ada yang melihat. Biayanya baru terasa berbulan-bulan kemudian: engineer mengulang job karena kebiasaan, rilis mundur sehari, dan tagihan runner naik dua kali lipat tanpa ada perubahan beban kerja.

Observabilitas untuk CI berarti bisa menjawab empat pertanyaan tanpa membuka tab Actions dan menggulir daftar run:

1. Apakah setiap workflow bekerja seperti seharusnya, saat ini?
2. Bagian mana yang melambat, dan waktunya habis di mana — antrean, install, test, upload?
3. Berapa biayanya dalam menit, dan kegagalan mana yang kronis bukan insidental?
4. Commit dan run mana yang mengirim artefak ini ke produksi?

GitHub Actions menyediakan beberapa permukaan telemetri berbeda, dan masing-masing menjawab pertanyaan yang berbeda. Kebanyakan tim hanya memakai satu di antaranya (tanda X merah di pull request) lalu menganggap sisanya tidak tersedia. Tabel berikut adalah petanya.

| Permukaan | Yang diberikannya | Kesegaran | Lokasinya |
| --- | --- | --- | --- |
| Ringkasan job | Laporan ramah manusia yang dirender di halaman run | Langsung | `$GITHUB_STEP_SUMMARY` |
| Workflow command | Anotasi, group log, bagian yang bisa dilipat | Langsung | Output step |
| Log step | stdout/stderr penuh per step | Setelah selesai | Arsip log, retensi terbatas |
| REST API runs dan jobs | Status, conclusion, timestamp, durasi per step | Saat dipoll | `actions/runs`, `actions/runs/{id}/jobs` |
| Webhook `workflow_job` | Waktu antre, identitas runner, mulai dan selesai per step | Beberapa detik setelah setiap transisi | Pengiriman webhook |
| Timing API | Milidetik yang ditagihkan per sistem operasi | Setelah run | `actions/runs/{id}/timing` |
| Trace OpenTelemetry | Span per run, job, step, dan waktu antre | Hampir real time | Backend tracing Anda |

Tiga sifat membuat telemetri CI canggung dan membentuk seluruh isi panduan ini. Pertama, log step bersifat sementara: kedaluwarsa setelah jendela retensi terbatas (default 90 hari, bisa dikonfigurasi turun sampai satu hari pada repositori privat), jadi apa pun yang ingin ditren harus diekstrak selagi run masih segar. Kedua, waktu antre sama sekali tidak ada di REST API — hanya webhook `workflow_job` yang memberi tahu kapan job dibuat versus kapan runner benar-benar memulainya. Ketiga, unit yang menarik bukan satu run, melainkan distribusi: durasi p95, tingkat sukses seratus run, tingkat gagal per nama step.

## Praktik Terbaik

### 1. Pisahkan Laporan untuk Manusia dari Catatan Mesin

Ringkasan job dan pipeline metrik melayani pembaca yang berbeda. Ringkasan adalah laporan satu layar untuk engineer yang baru saja melihat merah: apa yang berjalan, apa yang gagal, apa yang diklik berikutnya. Catatan mesin adalah time series numerik yang bertahan setelah run selesai. Menulis ringkasan tidak memberi Anda tren, dan menambang ringkasan untuk metrik itu rapuh. Keluarkan keduanya dari step yang sama, dan jangan pernah membiarkan ringkasan menjadi satu-satunya tempat sebuah angka disimpan.

### 2. Keluarkan dari Satu Step `always()`

Telemetri yang ditulis step di tengah pipeline hilang tepat saat paling dibutuhkan: di jalur kegagalan. Letakkan pengumpulan pada satu step terakhir yang dijaga `if: always()` agar run yang dibatalkan, gagal, maupun sukses tetap menghasilkan catatan, dan teruskan hasil step sebelumnya melalui step output. Ini juga menjaga bentuk payload tetap sama antar workflow, dan itulah yang membuat dashboard bersama mungkin dibuat.

### 3. Gunakan UTC, dan Hitung Durasi Sendiri alih-alih Memercayai Jam Dinding

Setiap timestamp di payload adalah ISO 8601 UTC. Konversi saat ditampilkan, jangan pernah di dalam pipeline. Simpan start dan end, hitung durasi di collector, dan jangan menjumlahkan durasi dari job berbeda untuk mengira wall-clock time — job paralel saling tumpang tindih. Jika sebuah step butuh durasi yang tidak bisa dilihatnya, tulis epoch seconds ke `$GITHUB_OUTPUT` dan biarkan step laporan mengurangkannya.

### 4. Instrumentasi Antrean, Bukan Hanya Run

Waktu antre adalah angka yang paling jarang diukur di CI. Test suite yang selesai dalam empat menit tetapi menunggu sembilan menit untuk runner adalah umpan balik empat belas menit, dan mengoptimalkan testnya tidak mengubah apa-apa. `created_at` dan `started_at` dari webhook `workflow_job` adalah satu-satunya sumber yang bisa diandalkan; transisi `queued` dan `in_progress` datang berselang beberapa detik, jadi Anda bisa menghitung waktu tunggu per label runner dan per runner group tanpa polling apa pun.

### 5. Jaga Label Metrik Tetap Ber-Kardinalitas Rendah

Jangan pernah melabeli metrik dengan `run_id`, `sha`, `head_branch`, `actor`, atau `runner_name` bila label itu masuk ke database time series — label seperti itu membuat series baru setiap run dan menghancurkan kardinalitas sekaligus biaya kueri. Dimensi yang boleh dipakai adalah yang kecil dan terbatas: repositori, workflow, nama job, event, conclusion, label runner. Identifier masuk ke trace dan log, tempat setiap rekaman disimpan sendiri dan bisa dicari, bukan diagregasi.

### 6. Beri Peringatan atas Gejala, Bukan Setiap Run Merah

Kegagalan pull request adalah sistem yang bekerja. Insiden yang layak dipanggil adalah yang struktural: tingkat sukses sebuah workflow turun di bawah SLO-nya, durasi p95 melewati anggarannya, waktu antre bertahan tinggi, atau — yang menangkap semua sisanya — workflow yang seharusnya berjalan belum melapor di jendela yang diharapkan. Peringatan tiap run merah melatih orang mengabaikan peringatan; peringatan burn-rate dan stagnasi tidak.

### 7. Batasi Anotasi dan Buat Mereka Bisa Ditindaklanjuti

Workflow command itu kuat dan mudah dibanjiri. Sepuluh anotasi pada satu job melebur menjadi dinding kebisingan, dan anotasi tanpa `file=` dan `line=` memaksa pembaca mencari. Keluarkan sedikit temuan yang bisa ditindaklanjuti, tunjuk lokasi tepatnya, dan dorong daftar lengkapnya ke artefak. Jika teks anotasi bisa memuat konten tak tepercaya, bungkus step itu dengan `::stop-commands::` agar string yang dirancang tidak bisa menyuntikkan command lain.

### 8. Unggah Artefak Hanya Saat Gagal, dengan Retensi Pendek

Artefak memakan penyimpanan dan ditagihkan, dan pipeline yang mengunggah output build penuh di setiap run hijau membayarnya selamanya. Batasi unggahan dengan `if: failure()` atau `if: always() && steps.test.outcome == 'failure'`, set `retention-days` eksplisit tiga sampai tujuh hari, dan beri nama artefak yang memuat run id dan attempt agar unduhannya tidak ambigu. Step laporan sebaiknya menautkannya, bukan menumpahkan isinya ke ringkasan.

### 9. Trace Melintasi Batas CI ke Deploy

Jika sebuah job melakukan deploy, catatan deploy-nya harus membawa identifier yang membuatnya bisa ditemukan: `github.run_id`, `github.run_attempt`, dan SHA commit. Itulah yang mengubah "kami mengirim build buruk pukul 14:02" menjadi halaman run yang spesifik. Saat Anda mengeluarkan OpenTelemetry, receiver GitHub menurunkan trace dan span ID secara deterministik dari `run_id`, `run_attempt`, dan `check_run_id` job, sehingga span yang dikeluarkan dari dalam step mendarat di trace yang sama dengan span job milik platform tanpa koordinasi ID apa pun.

### 10. Awasi Pengawasnya

Pipeline telemetri itu sendiri adalah layanan, dan ia gagal secara senyap by design: jika token exporter kedaluwarsa, atau secret webhook dirotasi, atau collector membuang antrean, dashboard mendadak datar dan semua orang membaca "minggu yang tenang". Beri peringatan atas ingest lag dan kegagalan pengiriman webhook, dan simpan metrik kesegaran untuk rekaman terbaru per workflow. Dashboard tanpa data harus terlihat berbeda dari dashboard dengan data bagus.

## Langkah Implementasi

### Langkah 1: Inventarisasi Workflow dan Tulis Kontrak Sinyal

Mulai dengan menuliskan apa yang harus diukur sebelum mengukur apa pun. Untuk setiap workflow, catat pemiliknya, pemicunya, kadensi yang diharapkan, anggaran durasi, dan kegagalan yang hari ini tidak akan disadari.

```text
.github/workflows/ci.yml
  owner:     platform
  triggers:  pull_request, push(main)
  cadence:   setiap PR, saat merge
  budget:    p95 di bawah 8 menit, tingkat sukses di atas 97%
  silent failure: tidak ada — merah terlihat

.github/workflows/release.yml
  owner:     release
  triggers:  workflow_dispatch, tag
  cadence:   sesuai permintaan (harapan 2-5 per minggu)
  budget:    p95 di bawah 15 menit
  silent failure: tidak ada yang sadar sebuah rilis tidak pernah jalan
```

Kolom "silent failure" adalah yang penting: ia menentukan workflow mana yang mendapat peringatan stagnasi di Langkah 8 dan mana yang hanya butuh dashboard tren. Commit file ini di samping workflow agar kontraknya direview bersamanya.

### Langkah 2: Terbitkan Ringkasan Job Terstruktur dari Step `always()`

Laporkan fakta yang dibutuhkan orang dalam satu layar, memakai konteks dan output run itu sendiri yang ditangkap sebelumnya di job yang sama. Jaga agar berupa tabel nilai terukur, bukan prosa.

```yaml
      - name: Record test outcome
        id: test
        run: |
          START_EPOCH=$(date +%s)
          echo "start_epoch=${START_EPOCH}" >> "$GITHUB_OUTPUT"
          set +e
          npm test -- --reporter=json --outputFile=test-results.json
          STATUS=$?
          echo "status=${STATUS}" >> "$GITHUB_OUTPUT"
          echo "end_epoch=$(date +%s)" >> "$GITHUB_OUTPUT"
          exit $STATUS

      - name: Publish summary
        if: always()
        run: |
          DURATION=$(( ${{ steps.test.outputs.end_epoch || 0 }} - ${{ steps.test.outputs.start_epoch || 0 }} ))
          {
            echo "### CI report"
            echo ""
            echo "| Field | Value |"
            echo "| --- | --- |"
            echo "| Workflow | ${GITHUB_WORKFLOW} |"
            echo "| Job | ${GITHUB_JOB} |"
            echo "| Event | ${GITHUB_EVENT_NAME} |"
            echo "| Commit | ${GITHUB_SHA::12} |"
            echo "| Test duration | ${DURATION}s |"
            echo "| Outcome | ${{ steps.test.outputs.status }} |"
            echo "| Run | [${GITHUB_RUN_ID}](${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/actions/runs/${GITHUB_RUN_ID}) |"
          } >> "$GITHUB_STEP_SUMMARY"
```

Dua detail penting. Ringkasan harus tetap dirender walau step test gagal, karena itu step laporan dijaga `always()` dan membaca status yang ditangkap alih-alih `$?`. Dan setiap step bisa menambahkan paling banyak 1 MiB ke ringkasan — cukup untuk tabel, jauh terlalu kecil untuk log, yang merupakan alasan lain menyimpan output lengkap di artefak.

### Langkah 3: Keluarkan Anotasi Bernilai Tinggi dan Group Log

Pakai workflow command untuk sedikit temuan yang layak ditunjuk di pull request, dan bungkus output panjang dalam group yang bisa dilipat agar job yang gagal tetap terbaca.

```bash
# Bungkus bagian berisik agar kegagalan di atasnya tetap terlihat
echo "::group::Dependency install"
npm ci --no-audit --no-fund
echo "::endgroup::"

# Anotasi: sedikit, presisi, bisa ditindaklanjuti
echo "::error file=src/api/client.ts,line=42,col=7,title=Type error::Property 'retry' does not exist on ClientConfig"
echo "::warning file=src/api/client.ts,line=118::Retry loop has no backoff; see docs/ci-telemetry.md"
echo "::notice title=CI report::Full report in the job summary and ci-report artifact"
```

Jika salah satu pesan itu dibangun dari konten commit, respons API, atau input pengguna, jalankan step dengan pemrosesan command dinonaktifkan di sekitar interpolasi tak tepercaya, lalu aktifkan kembali:

```yaml
      - name: Print untrusted output
        run: |
          echo "::stop-commands::${TOKEN}"
          cat untrusted.log
          echo "::${TOKEN}::"
        env:
          TOKEN: ${{ github.run_id }}-${{ github.run_attempt }}
```

### Langkah 4: Ekspor Metrik Run dari Step Pasca-Job

Kirim satu rekaman per job ke collector lewat HTTP. Jaga payload tetap datar dan numerik; kirim label sebagai string dan durasi dalam detik. Berikut exporter minimal tanpa dependensi yang berjalan setelah setiap workflow.

```yaml
      - name: Export telemetry
        if: always()
        env:
          TELEMETRY_URL: ${{ secrets.CI_TELEMETRY_URL }}
          TELEMETRY_TOKEN: ${{ secrets.CI_TELEMETRY_TOKEN }}
        run: |
          python3 .github/scripts/ci_telemetry.py \
            --repo "$GITHUB_REPOSITORY" \
            --workflow "$GITHUB_WORKFLOW" \
            --job "$GITHUB_JOB" \
            --event "$GITHUB_EVENT_NAME" \
            --conclusion "${{ job.status }}" \
            --run-id "$GITHUB_RUN_ID" \
            --attempt "$GITHUB_RUN_ATTEMPT" \
            --sha "$GITHUB_SHA" \
            --endpoint "$TELEMETRY_URL" \
            --token "$TELEMETRY_TOKEN"
```

Skripnya sendiri harus membosankan dan defensif: bangun rekaman, tambahkan `timestamp`, `started_at`, `completed_at` dan durasi dari nilai yang ditangkap Langkah 2, lalu kirim dengan timeout pendek dan retry. Kegagalan telemetri tidak boleh menggagalkan job — bungkus POST-nya agar respons non-2xx mencetak peringatan dan keluar nol.

```python
#!/usr/bin/env python3
"""Minimal CI telemetry exporter: one POST per job, never fails the build."""
import json
import os
import sys
import time
import urllib.error
import urllib.request


def post(url, token, record, attempts=3):
    payload = json.dumps(record).encode()
    for attempt in range(attempts):
        req = urllib.request.Request(
            url,
            data=payload,
            headers={
                "Content-Type": "application/json",
                "Authorization": f"Bearer {token}",
            },
            method="POST",
        )
        try:
            with urllib.request.urlopen(req, timeout=5) as resp:
                if 200 <= resp.status < 300:
                    return True
        except (urllib.error.URLError, TimeoutError, OSError) as exc:
            print(f"telemetry attempt {attempt + 1} failed: {exc}", file=sys.stderr)
            time.sleep(2 ** attempt)
    return False


def main():
    record = {
        "name": "gha_job_completed",
        "repo": os.environ.get("GITHUB_REPOSITORY", ""),
        "workflow": os.environ.get("GITHUB_WORKFLOW", ""),
        "job": os.environ.get("GITHUB_JOB", ""),
        "event": os.environ.get("GITHUB_EVENT_NAME", ""),
        "conclusion": os.environ.get("JOB_CONCLUSION", "unknown"),
        "run_id": os.environ.get("GITHUB_RUN_ID", ""),
        "attempt": os.environ.get("GITHUB_RUN_ATTEMPT", ""),
        "sha": os.environ.get("GITHUB_SHA", ""),
        "runner_label": os.environ.get("RUNNER_LABEL", "unknown"),
    }
    ok = post(
        os.environ["TELEMETRY_URL"],
        os.environ.get("TELEMETRY_TOKEN", ""),
        record,
    )
    if not ok:
        print("::warning title=Telemetry::job record was not accepted", file=sys.stderr)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Langkah 5: Normalisasi di Collector, Bukan di Workflow

Normalisasi adalah urusan satu tempat: collector atau fungsi ingest yang menerima rekaman. Ganti nama ke skema metrik yang konsisten, buang identifier, debounce riwayat, dan tegakkan kardinalitas di sana agar workflow baru tidak sengaja membuat ribuan series.

```text
recording masuk     ->  metrik                      label
--------------------    -------------------------     ------------------------------------
gha_job_completed   ->  gha_job_duration_seconds    repo, workflow, job, event, conclusion
gha_job_completed   ->  gha_job_success             repo, workflow, job, event
workflow_job event  ->  gha_job_queue_seconds       repo, workflow, job, runner_label
workflow_job event  ->  gha_job_runner_seconds      repo, workflow, runner_group_name
```

Simpan durasi per step dari array `steps[]` webhook sebagai histogram terpisah berlabel nama step. Nama step terbatas kalau Anda memberinya nama secara sengaja (`Run unit tests`, bukan `Run npm test --runInBand --reporter...`), dan itu alasan untuk menjaga nama step tetap pendek dan stabil di YAML workflow. Apa pun yang harus membawa identifier — tautan run, commit — ditaruh di trace atau baris log, bukan di metrik.

### Langkah 6: Berlangganan `workflow_job` untuk Waktu Antre dan Waktu Step

Webhook menyala pada `queued`, `in_progress`, `waiting`, dan `completed`. Payload membawa `created_at` dan `started_at` untuk waktu antre, `completed_at` untuk waktu jalan, identitas runner (`runner_name`, `runner_group_name`, `labels`), dan array `steps[]` dengan timestamp per step. Verifikasi signature sebelum parsing, dan deduplikasi pada delivery ID.

```python
import hashlib
import hmac
import json

from flask import Flask, request, abort  # contoh handler, framework apa pun bisa

app = Flask(__name__)
SECRET = b"replace-with-the-webhook-secret"


@app.post("/hooks/github")
def github_hook():
    signature = request.headers.get("X-Hub-Signature-256", "")
    digest = "sha256=" + hmac.new(SECRET, request.get_data(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(signature, digest):
        abort(401)

    delivery = request.headers.get("X-GitHub-Delivery", "")
    if request.headers.get("X-GitHub-Event") != "workflow_job":
        return "", 204

    payload = json.loads(request.get_data())
    job = payload["workflow_job"]
    if job["status"] != "completed":
        return "", 204  # queued/in_progress tidak membawa durasi final

    record = {
        "delivery": delivery,
        "repo": payload["repository"]["full_name"],
        "workflow": job.get("workflow_name"),
        "job": job["name"],
        "conclusion": job["conclusion"],
        "runner_label": (job.get("labels") or ["unknown"])[0],
        "runner_group": job.get("runner_group_name") or "default",
        "queue_seconds": _epoch(job["started_at"]) - _epoch(job["created_at"]),
        "run_seconds": _epoch(job["completed_at"]) - _epoch(job["started_at"]),
        "steps": [
            {
                "name": step["name"],
                "conclusion": step["conclusion"],
                "seconds": _epoch(step["completed_at"]) - _epoch(step["started_at"])
                if step.get("started_at")
                else 0,
            }
            for step in job.get("steps", [])
        ],
    }
    store(record)  # idempoten pada `delivery`
    return "", 204
```

Tiga catatan operasional. Job yang dibatalkan punya `completed_at` tidak null tetapi `started_at` bisa null, jadi jaga kasus itu sebelum mengurangkan. Webhook dikirim minimal sekali dan bisa tertunda atau diulang, jadi buat `store()` idempoten pada GUID delivery. Dan endpoint webhook harus merespons cepat — enqueue rekamannya lalu kembalikan 204, jangan agregasi di tempat.

### Langkah 7: Ubah Event yang Sama menjadi Trace OpenTelemetry

Distribusi contrib OpenTelemetry Collector menyertakan receiver GitHub yang mengonsumsi pengiriman `workflow_job` dan `workflow_run` lalu mengeluarkan span untuk workflow, setiap job, setiap step, dan waktu antre. Karena trace dan span ID diturunkan secara deterministik dari `run_id`, `run_attempt`, dan `check_run_id` job, span yang dikeluarkan dari dalam step bergabung ke trace yang sama dengan span platform tanpa konfigurasi tambahan.

```yaml
receivers:
  github:
    webhook:
      endpoint: 0.0.0.0:19418
      secret: replace-with-the-webhook-secret
      path: /events
    api:
      token: ${env:GITHUB_TOKEN}

processors:
  batch: {}

exporters:
  otlp:
    endpoint: tempo:4317
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [github]
      processors: [batch]
      exporters: [otlp]
```

Arahkan webhook repositori ke listener collector, berlangganan `workflow_job` dan `workflow_run`, maka waktu antre menjadi span sungguhan alih-alih langkah aritmetika. Dari sana, job deploy bisa membuat span anak yang membawa SHA commit dan tautan run, dan itulah yang membuat "run mana yang men-deploy ini" cukup satu pencarian trace.

### Langkah 8: Dashboard, SLO, dan Peringatan yang Menyala pada Hal yang Tepat

Tiga panel menutupi hampir semua yang biasa ditanyakan: tingkat sukses per workflow selama 30 hari, kuantil durasi per job, dan waktu antre per label runner. Definisikan SLO sebagai angka dengan jendela waktu dan taruh di dashboard, bukan di dokumen.

```text
panel                    kueri                                                                  peringatan
-----------------------  ---------------------------------------------------------------------  ---------------------------------
Tingkat sukses workflow  sum(rate(gha_job_success{workflow="ci"}[1h]))                          di bawah 95% selama 6 jam (SLO)
                         / sum(rate(gha_job_completed_total{workflow="ci"}[1h]))                  jendela burn-rate cepat
Durasi p95 job           histogram_quantile(0.95, sum by (le, job)                             di atas anggaran selama 1 jam
                         (rate(gha_job_duration_seconds_bucket[1h])))                            (tiket, bukan panggilan)
Antre p95                histogram_quantile(0.95, sum by (le, runner_label)                      di atas 120 detik selama 30 menit
                         (rate(gha_job_queue_seconds_bucket[15m])))
Workflow mandek          time() - max(gha_job_last_completed_timestamp{workflow="release"})     di atas 7 hari (panggilan)
```

Peringatan kemandekan adalah yang membiayai seluruh pipeline ini: ia menangkap scheduler yang menjatuhkan run, secret yang dirotasi, workflow yang dihapus, dan salah ketik di ekspresi cron dengan aturan yang sama. Beri setiap workflow dengan baris "silent failure" di Langkah 1 sebuah max-age dan periksa dengan timer.

```yaml
name: CI Telemetry Watchdog

on:
  schedule:
    - cron: "41 */4 * * *"
  workflow_dispatch:

permissions:
  actions: read
  issues: write

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Query last completed run per workflow
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          for wf in ci.yml release.yml nightly-reconciliation.yml; do
            gh api "repos/${GITHUB_REPOSITORY}/actions/workflows/${wf}/runs?status=completed&per_page=1" \
              --jq "[.workflow_runs[0].conclusion, .workflow_runs[0].updated_at] | @tsv"
          done
```

Bandingkan setiap hasil dengan kontrak dari Langkah 1 dan buka satu issue pelacakan saat sebuah workflow membisu, lalu tutup saat run sukses berikutnya muncul. Itu menjaga volume peringatan sebanding dengan masalah yang nyata.

### Langkah 9: Rekonsiliasi Biaya dan Tutup Lingkarannya

Metrik yang tidak pernah mengubah keputusan hanyalah hiasan. Tutup lingkarannya dengan review mingguan yang membaca data yang sama: tiga job paling lambat berdasarkan p95, tiga step paling sering gagal, waktu antre per label, dan menit yang ditagihkan dari timing API.

```bash
# Waktu tagihan per run, dipecah per sistem operasi
gh api "repos/${GITHUB_REPOSITORY}/actions/runs/${RUN_ID}/timing" \
  --jq '.billable | to_entries[] | "\(.key): \(.value.total_ms / 1000)s"'

# Pemakaian tingkat org untuk bulan ini, untuk menangkap workflow yang lepas kendali
gh api "orgs/${ORG}/settings/billing/actions" \
  --jq '{used: .total_minutes_used, included: .included_minutes, breakdown: .minutes_used_breakdown}'
```

Setiap temuan menjadi aksi dengan pemilik: step yang gagal sepuluh persen waktu dikarantina atau diperbaiki, job yang p95-nya berlipat diprofil atau di-cache, label runner dengan waktu antre tinggi ditambah kapasitas. Lalu ukur lagi setelah sepekan — review hanya berguna kalau item minggu lalu terlihat jelas sudah ditutup.

## Kesimpulan

Observabilitas workflow lebih sedikit soal perkakas eksotis dan lebih banyak soal mengumpulkan empat angka secara konsisten: hasil, durasi, waktu antre, dan biaya — per workflow, per job, per pool runner. Keluarkan dari satu step `always()`, jauhkan identifier dari label metrik, ambil waktu antre dari webhook `workflow_job` karena tidak ada tempat lain yang memilikinya, dan beri peringatan atas sinyal yang mandek atau memburuk alih-alih setiap run merah. Dua belas baris YAML plus skrip yang tidak pernah menggagalkan build sudah cukup untuk mendapat pipeline di mana "apakah CI sehat?" adalah dashboard, bukan gulungan sembilan puluh run.
