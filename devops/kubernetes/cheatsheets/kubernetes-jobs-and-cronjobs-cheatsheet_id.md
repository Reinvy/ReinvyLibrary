---
title: "Cheatsheet Kubernetes Jobs dan CronJobs"
description: "Referensi cepat untuk beban kerja batch di Kubernetes: mode penyelesaian Job, paralelisme dan work queue, backoff dan deadline, Indexed Job, pod failure policy, aturan konkurensi CronJob, serta cara mendiagnosis eksekusi yang macet atau gagal."
category: "devops"
technology: "kubernetes"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheatsheet Kubernetes Jobs dan CronJobs

## Tabel Referensi Cepat

| Aksi | Perintah / Kode | Deskripsi |
|------|-----------------|-----------|
| Menampilkan job beserta status penyelesaian | `kubectl get jobs -n <ns>` | Kolom COMPLETIONS menampilkan berhasil/total, ditambah AGE dan durasi |
| Menunggu job selesai | `kubectl wait --for=condition=complete job/<job> -n <ns> --timeout=600s` | Memblokir di dalam skrip; gunakan `condition=failed` untuk jalur kegagalan |
| Melihat alasan job tidak pernah selesai | `kubectl describe job <job> -n <ns>` | Events memuat keputusan controller: terlalu banyak pod gagal, deadline terlampaui |
| Mendaftar pod milik sebuah job | `kubectl get pods -n <ns> -l job-name=<job>` | Label pod adalah selector paling andal; `controller-uid` juga bisa dipakai |
| Membaca exit code dan alasan pod | `kubectl get pod <pod> -n <ns> -o jsonpath='{.status.containerStatuses[0].state.terminated}'` | Membedakan exit 0 yang bersih dari crash atau OOM kill |
| Menghitung pod gagal | `kubectl get pods -n <ns> -l job-name=<job> --field-selector=status.phase=Failed` | Ganti phase menjadi `Succeeded` untuk menghitung sisi lainnya |
| Menampilkan batas retry dan deadline | `kubectl get job <job> -n <ns> -o jsonpath='{.spec.backoffLimit}{" "}{.spec.activeDeadlineSeconds}'` | Deadline kosong berarti job dapat mencoba ulang tanpa batas waktu |
| Mengulang job yang gagal | `kubectl delete job <job> -n <ns> --cascade=foreground` | Spec Job sebagian besar immutable; buat ulang daripada menyuntingnya |
| Menangguhkan job yang sedang berjalan | `kubectl patch job <job> -n <ns> -p '{"spec":{"suspend":true}}'` | Suspend menghapus pod aktif dan menyimpan objek job untuk dilanjutkan |
| Melanjutkan job yang ditangguhkan | `kubectl patch job <job> -n <ns> -p '{"spec":{"suspend":false}}'` | Controller membuat ulang pod sesuai sisa jumlah penyelesaian |
| Mendaftar cronjob dengan jadwal dan status suspend | `kubectl get cronjobs -n <ns>` | Kolom menampilkan SCHEDULE, SUSPEND, ACTIVE, dan LAST SCHEDULE |
| Memicu cronjob segera | `kubectl create job --from=cronjob/<cronjob> <nama-manual> -n <ns>` | Menjalankan pod template yang sama tanpa menunggu jadwal berikutnya |
| Menampilkan hasil run terakhir sebuah cronjob | `kubectl get jobs -n <ns> --sort-by=.metadata.creationTimestamp` | Job milik CronJob membawa `ownerReferences` ke jadwal asalnya |
| Menjeda semua jadwal di satu namespace | `kubectl patch cronjob <cronjob> -n <ns> -p '{"spec":{"suspend":true}}'` | Lebih baik daripada menghapus saat jendela pemeliharaan |
| Mencari job yang meninggalkan pod | `kubectl get pods -n <ns> -l job-name --field-selector=status.phase=Succeeded` | Job tanpa `ttlSecondsAfterFinished` menyimpan pod selesai selamanya |
| Melihat waktu jadwal terakhir | `kubectl get cronjob <cronjob> -n <ns> -o jsonpath='{.status.lastScheduleTime}'` | Bandingkan dengan waktu sekarang untuk memastikan jadwal masih berjalan |

## Perintah Umum

### Inspeksi Siklus Hidup Job

```bash
# Semua job di namespace beserta progres penyelesaiannya
kubectl get jobs -n batch -o custom-columns=NAME:.metadata.name,COMPLETIONS:.status.succeeded,ACTIVE:.status.active,FAILED:.status.failed,AGE:.metadata.creationTimestamp

# Blok status lengkap untuk satu job, termasuk penghitung kegagalan
kubectl get job report-builder -n batch -o yaml

# Pod milik sebuah job beserta phase dan node-nya
kubectl get pods -n batch -l job-name=report-builder -o wide

# Container mana yang sudah selesai di dalam pod multi-container
kubectl get pod report-builder-x7k2p -n batch -o jsonpath='{range .status.containerStatuses[*]}{.name}{" "}{.state.terminated.exitCode}{"\n"}{end}'

# Memblokir pipeline sampai job mencapai status terminal
kubectl wait --for=condition=complete job/report-builder -n batch --timeout=900s

# Memastikan job sudah dibersihkan oleh TTL-nya
kubectl get job report-builder -n batch
```

### Diagnosis Kegagalan dan Retry

```bash
# Alasan controller berhenti mencoba ulang
kubectl describe job report-builder -n batch | sed -n '/Events/,$p'

# Log dari percobaan terakhir yang gagal saja
kubectl logs -n batch -l job-name=report-builder --tail=80 --previous

# Exit code dari setiap pod yang dibuat job
kubectl get pods -n batch -l job-name=report-builder -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.containerStatuses[0].state.terminated.exitCode}{" "}{.status.containerStatuses[0].state.terminated.reason}{"\n"}{end}'

# Mendeteksi OOM kill yang tampak seperti kegagalan aplikasi
kubectl get pods -n batch -l job-name=report-builder -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.containerStatuses[0].lastState.terminated.reason}{"\n"}{end}'

# Memeriksa apakah deadline habis sebelum pekerjaan selesai
kubectl get job report-builder -n batch -o jsonpath='{.status.conditions[?(@.type=="Failed")].reason}'
```

### Operasi Penjadwalan CronJob

```bash
# Jadwal beserta status suspend dan waktu run terakhir
kubectl get cronjobs -n batch -o custom-columns=NAME:.metadata.name,SCHEDULE:.spec.schedule,SUSPEND:.spec.suspend,ACTIVE:.status.active,LAST:.status.lastScheduleTime

# Riwayat lengkap job yang dibuat oleh satu jadwal
kubectl get jobs -n batch -o jsonpath='{range .items[?(@.metadata.ownerReferences[0].name=="nightly-etl")]}{.metadata.name}{" "}{.status.succeeded}{" "}{.metadata.creationTimestamp}{"\n"}{end}'

# Menjalankan jadwal sekali sekarang juga untuk debugging
kubectl create job --from=cronjob/nightly-etl nightly-etl-manual-01 -n batch

# Memeriksa ekspresi cron dan waktu run terakhir menurut cluster
kubectl get cronjob nightly-etl -n batch -o jsonpath='{.spec.schedule}{"\n"}{.status.lastScheduleTime}{"\n"}'

# Menghentikan jadwal tanpa kehilangan definisinya
kubectl patch cronjob nightly-etl -n batch -p '{"spec":{"suspend":true}}'

# Mengaktifkannya kembali setelah jendela pemeliharaan
kubectl patch cronjob nightly-etl -n batch -p '{"spec":{"suspend":false}}'
```

### Pembersihan dan Retensi

```bash
# Job yang selesai tetapi tidak pernah dibersihkan
kubectl get jobs -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,COMPLETIONS:.status.succeeded,TTL:.spec.ttlSecondsAfterFinished

# Menghapus job beserta pod-nya secara foreground
kubectl delete job report-builder -n batch --cascade=foreground

# Menghapus semua job yang berhasil, menyisakan yang gagal untuk diperiksa
kubectl delete jobs -n batch --field-selector=status.successful=1

# Menghapus riwayat satu cronjob tanpa menyentuh jadwalnya
kubectl delete job -n batch -l cronjob-name=nightly-etl

# Mengaudit cronjob yang berbagi jadwal (berguna untuk mendeteksi rebutan resource)
kubectl get cronjobs -n batch -o jsonpath='{range .items[*]}{.spec.schedule}{" "}{.metadata.name}{"\n"}{end}' | sort
```

## Potongan Kode

### Manifest Job Sekali Jalan

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report-builder
  namespace: batch
spec:
  backoffLimit: 4
  activeDeadlineSeconds: 1800
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: builder
          image: registry.example.com/reports:2.4.1
          command: ["/bin/sh", "-c", "generate-report --month=$(MONTH)"]
          env:
            - name: MONTH
              value: "2026-11"
          resources:
            requests:
              cpu: 500m
              memory: 512Mi
            limits:
              memory: 1Gi
```

`restartPolicy: Never` memberi setiap percobaan pod sendiri sehingga exit code tetap terbaca. `OnFailure` melakukan restart di dalam pod yang sama dan menyembunyikan batas antarpercobaan.

### Job Paralel dengan Work Queue

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: thumbnail-backfill
  namespace: batch
spec:
  completions: 200
  parallelism: 10
  completionMode: NonIndexed
  backoffLimit: 6
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: worker
          image: registry.example.com/thumbs:1.8.0
          command: ["/app/worker"]
          env:
            - name: QUEUE_URL
              value: "redis://cache.batch.svc.cluster.local:6379/0"
```

Setiap worker mengambil item dari antrean sampai kosong lalu keluar dengan kode 0. Controller hanya menghitung pod yang sukses, jadi antrean kosong tetap harus menghasilkan exit bersih atau job akan berhenti di bawah jumlah penyelesaian.

### Indexed Job untuk Pekerjaan Terpecah

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: table-vacuum
  namespace: batch
spec:
  completions: 8
  parallelism: 4
  completionMode: Indexed
  backoffLimitPerIndex: 2
  maxFailedIndexes: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: vacuum
          image: registry.example.com/db-tools:5.2.0
          command: ["/app/vacuum-shard", "--shard=$(JOB_COMPLETION_INDEX)"]
```

Controller menyuntikkan `JOB_COMPLETION_INDEX` dari 0 sampai jumlah penyelesaian dikurangi satu, sehingga setiap pod memegang satu bagian tetap. `backoffLimitPerIndex` dan `maxFailedIndexes` mencegah satu bagian yang bermasalah menghabiskan kuota retry seluruh job.

### CronJob dengan Kebijakan Konkurensi

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-etl
  namespace: batch
spec:
  schedule: "15 2 * * *"
  timeZone: "Asia/Jakarta"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 900
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 5400
      ttlSecondsAfterFinished: 86400
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: etl
              image: registry.example.com/etl:3.1.0
              args: ["--window=yesterday"]
```

`Forbid` melewati jadwal bila run sebelumnya masih aktif, dan ini adalah default yang benar untuk pipeline yang tidak boleh tumpang tindih. `Replace` mematikan run yang sedang berjalan, sedangkan `Allow` membiarkannya menumpuk.

### Pod Failure Policy

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: media-transcode
  namespace: batch
spec:
  backoffLimit: 10
  podFailurePolicy:
    rules:
      - action: Ignore
        onPodConditions:
          - type: DisruptionTarget
      - action: FailJob
        onExitCodes:
          operator: In
          values: [42]
      - action: FailIndex
        onExitCodes:
          operator: In
          values: [43]
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: transcode
          image: registry.example.com/transcode:2.0.0
```

Eviction akibat drain node diabaikan dan tidak dihitung sebagai kegagalan aplikasi, exit code khusus untuk input rusak langsung menggagalkan seluruh job, dan kode error per bagian hanya menggagalkan index tersebut.

### Menangguhkan dan Melanjutkan CronJob

```bash
# Menjeda jadwal selama jendela pemeliharaan
kubectl patch cronjob nightly-etl -n batch -p '{"spec":{"suspend":true}}'

# Memastikan tidak ada job baru saat ditangguhkan
kubectl get jobs -n batch -l cronjob-name=nightly-etl

# Melanjutkan dan memverifikasi jadwal berikutnya berjalan
kubectl patch cronjob nightly-etl -n batch -p '{"spec":{"suspend":false}}'
kubectl get cronjob nightly-etl -n batch -o jsonpath='{.status.lastScheduleTime}{"\n"}'
```

Menangguhkan CronJob tidak menghentikan job yang sudah dibuatnya. Hapus job tersebut secara terpisah bila jendela pemeliharaan menuntut namespace yang benar-benar sepi.
