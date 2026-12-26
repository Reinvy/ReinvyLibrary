---
title: "Panduan Upgrade Cluster Kubernetes dan Siklus Hidup Versi"
description: "Panduan praktis menjalankan upgrade Kubernetes sebagai proses siklus hidup yang dapat diulang — kebijakan version skew, jendela dukungan rilis, audit API yang deprecated, rollout control plane dan node, snapshot etcd, kompatibilitas add-on, verifikasi, dan rencana rollback."
category: "devops"
technology: "kubernetes"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Upgrade Cluster Kubernetes dan Siklus Hidup Versi

## Pendahuluan

Cluster Kubernetes bukan produk jadi — ia adalah target yang bergerak. Rilis minor baru muncul kira-kira setiap empat bulan, setiap rilis minor didukung sekitar satu tahun, dan proyek hanya memelihara release branch untuk tiga minor terbaru. Artinya cluster yang tertinggal lebih tua dari jendela dukungan bukan "stabil", melainkan tidak terlindungi: perbaikan keamanan berhenti datang, dan upgrade yang akhirnya dilakukan menjadi lompatan multi-minor yang secara eksplisit dilarang oleh mesin API.

Upgrade gagal karena alasan yang bisa diprediksi, dan hampir tidak satu pun di antaranya soal perintah upgrade itu sendiri:

- Sebuah workload masih mengirim resource version yang sudah dihapus dua rilis lalu, sehingga rollout berhenti di tengah proses upgrade control plane.
- Validating admission webhook tidak mampu mendekode field baru yang ditambahkan pada resource yang sudah ada, dan setiap penulisan ke resource tersebut mulai gagal.
- Drain node macet karena PodDisruptionBudget tidak punya replika sehat tersisa, atau karena ada bare pod tanpa controller yang tidak akan pernah dibuat ulang.
- CNI, CSI driver, ingress controller, atau operator tidak pernah dicek terhadap versi target, dan jaringan atau storage menurun setelah kubelet menyusul.
- Snapshot etcd pernah dibuat tetapi belum pernah direstore dalam pengujian, sehingga rencana rollback hanya menjadi dokumen, bukan kemampuan.

Panduan ini memperlakukan upgrade sebagai **disiplin siklus hidup**: mengetahui jendela dukungan, mematuhi matriks version skew, mengaudit deprecation lebih awal, merolling control plane lalu node dalam urutan terkendali, memverifikasi, dan memiliki jalur abort yang sudah dilatih. Panduan ini mengasumsikan Anda sudah menjalankan Kubernetes di produksi — baik self-managed dengan kubeadm maupun managed melalui control plane cloud — dan ingin upgrade menjadi rutinitas terjadwal yang tenang, bukan krisis tahunan.

## Praktik Terbaik

### 1. Perlakukan Jendela Dukungan sebagai Tenggat, Bukan Saran

Proyek Kubernetes memelihara release branch untuk tiga rilis minor terbaru, dan setiap rilis menerima dukungan patch sekitar satu tahun. Versi yang lebih lama tidak menerima perbaikan sama sekali, termasuk perbaikan keamanan.

- Pantau kalender rilis dan pasang pengingat di kalender tim satu minor di belakang rilis terbaru — di titik itulah Anda mulai merencanakan, bukan bereaksi.
- Jangan pernah membiarkan produksi tertinggal lebih dari dua minor dari rilis terbaru. Tertinggal tiga minor berarti Anda tidak bisa menyusul tanpa beberapa jendela upgrade.
- Patch release itu murah: naikkan patch dalam minor yang sama segera setelah patch keamanan keluar. Upgrade minor adalah yang butuh perencanaan.
- Pin versi patch kubelet di image node Anda agar drain-and-replace tidak diam-diam mengubah level patch di luar jendela perubahan Anda.

### 2. Jangan Pernah Melompati Versi Minor

Mesin API tidak mendukung pelompatan minor. `kube-apiserver` harus diupgrade satu minor sekali jalan, bahkan pada cluster single-instance, karena objek yang tersimpan ditulis ulang melalui jalur konversi dan defaulting yang hanya ada untuk versi yang berdekatan.

- Naik dari 1.34 ke 1.36 berarti dua siklus upgrade penuh: 1.34 → 1.35, lalu 1.35 → 1.36.
- Setiap siklus perlu audit deprecation sendiri, snapshot etcd sendiri, dan verifikasi sendiri.
- Lompatan patch dalam satu minor gratis — 1.35.2 ke 1.35.9 adalah satu langkah, bukan peristiwa siklus hidup.

### 3. Patuhi Matriks Version Skew

Setiap komponen punya batas skew terhadap `kube-apiserver` yang terdokumentasi. Melanggarnya adalah penyebab paling umum dari "upgrade sukses tapi cluster rusak".

- `kubelet` tidak boleh lebih baru dari `kube-apiserver`, dan boleh lebih tua paling banyak **tiga** versi minor (dua minor untuk kubelet yang lebih tua dari 1.25).
- `kube-proxy` mengikuti aturan yang sama terhadap `kube-apiserver`, dan boleh lebih tua atau lebih baru hingga tiga minor dibanding kubelet yang berjalan di sampingnya.
- `kube-controller-manager`, `kube-scheduler`, dan `cloud-controller-manager` tidak boleh lebih baru dari API server yang mereka hubungi, diharapkan sama, dan paling lama satu minor lebih tua.
- Pada control plane HA, `kube-apiserver` terbaru dan tertua harus tetap dalam satu minor satu sama lain — yang juga mempersempit versi kubelet dan kubectl yang dapat diterima selama rollout berlangsung.
- `kubectl` didukung dalam satu minor (lebih tua atau lebih baru) dari `kube-apiserver`, jadi jaga CLI tetap dekat dengan versi cluster di image tooling Anda.

Cluster yang kubelet-nya tertinggal permanen tiga minor di belakang API server tidak dapat mengupgrade control plane lagi — kubelet harus bergerak lebih dulu. Mekanisme itulah yang mengubah satu siklus yang dilewati menjadi cluster yang terkunci.

### 4. Mendarat di Patch Terbaru Sebelum Memulai Upgrade Minor

Proyek menyarankan untuk tiba di patch terbaru dari minor saat ini, lalu pindah ke patch terbaru dari minor target. Perbaikan bug dan regresi yang tertunda menumpuk di patch, dan jalur konversi yang dieksekusi saat upgrade minor adalah jalur yang paling banyak diuji pada patch terbaru di masing-masing branch.

### 5. Audit API yang Deprecated dan Dihapus Sebelum Menyentuh Apa pun

Setiap rilis menghapus API yang sudah di-deprecate pada rilis sebelumnya. Manifest atau Helm chart yang masih memakai versi yang sudah dihapus akan gagal diterapkan begitu API server berhenti menyajikannya.

- Jalankan pemindaian statis pada manifest, Helm chart, dan repositori GitOps sebelum upgrade dimulai.
- Baca metrik API yang dihapus yang diekspos API server untuk melihat apa yang *benar-benar* diminta cluster, bukan hanya apa yang di-commit ke git — ini menangkap controller dan operator yang menulis versi deprecated dari dalam cluster.
- Utamakan API yang sudah stabil satu atau dua rilis; peringatan deprecation di audit log adalah sinyal awal bahwa sesuatu akan rusak di siklus berikutnya.

### 6. Buat Drain Aman Sebelum Anda Memerlukannya

Upgrade node adalah drain yang dilakukan massal. Drain yang macet berarti jendela upgrade yang macet.

- Beri setiap workload PodDisruptionBudget dengan setidaknya satu replika sehat tersedia; PDB yang tidak pernah bisa terpenuhi akan memblokir eviction selamanya.
- Beri setiap pod masa terminasi yang sesuai dengan pekerjaannya, dan pastikan aplikasi menangani SIGTERM sebelum grace period habis.
- Hilangkan bare pod. Pod tanpa controller akan dievict dan tidak pernah dibuat ulang.
- Uji drain pada satu node di staging sebelum jendela sebenarnya — ini menemukan masalah PDB, readiness probe, dan local storage dengan biaya kecil.

### 7. Snapshot etcd dan Latih Restore-nya

Snapshot etcd yang belum pernah direstore adalah keyakinan, bukan cadangan.

- Ambil snapshot baru tepat sebelum upgrade control plane, dan simpan filenya di luar cluster.
- Restore snapshot itu ke lingkungan scratch minimal sekali per siklus agar tim benar-benar pernah menjalankan prosedurnya.
- Ketahui arah rollback yang mungkin: mengembalikan control plane berarti merestore etcd dan memasang ulang binary lama; downgrade kubelet tidak didukung, jadi node bergerak maju melalui rebuild.
- Simpan konfigurasi kubeadm sebelumnya dan versi paket sebelumnya yang di-pin di image atau repositori Anda agar rebuild bersifat deterministik.

### 8. Validasi Seluruh Graf Dependensi, Bukan Hanya Kubernetes

Cluster adalah jumlah dari add-on-nya. Matriks dukungan versi yang hanya mencakup Kubernetes saja tidak lengkap.

- Cek setiap CNI, CSI driver, ingress controller, service mesh, pipeline metrik, dan operator terhadap minor target sebelum menjadwalkan jendela.
- Pastikan custom resource definition dan controller-nya masih merekonsiliasi setelah control plane bergerak — konversi skema CRD dan versi admission webhook adalah korban yang paling umum.
- Cek admission webhook secara eksplisit: webhook harus menangani field baru dan versi resource baru yang dikirim API server baru kepadanya, dan itulah alasan `matchPolicy: Equivalent` pada konfigurasi webhook penting.
- Catat versi semua yang Anda cek di tiket upgrade — siklus berikutnya dimulai dari daftar itu.

### 9. Upgrade di Cluster Canary atau Staging Terlebih Dahulu

Jangan pernah menjadikan produksi sebagai lingkungan pertama yang menjalankan minor baru. Cluster staging yang mencerminkan topologi produksi (add-on sama, admission webhook sama, node pool sama) mengubah sebagian besar kejutan upgrade menjadi temuan.

- Jalankan runbook yang persis sama di staging, termasuk langkah drain dan rollback.
- Bila memungkinkan, jalankan upgrade di CI pada cluster kind atau k3d sekali pakai per commit — ini menangkap regresi manifest secara kontinu, bukan hanya saat jendela.
- Perlakukan kegagalan staging sebagai penghalang rilis, bukan variabel yang diakali di produksi.

### 10. Roll Node dengan Kapasitas Surge, Bukan In-Place

Upgrade minor kubelet secara in-place tidak didukung. Node harus diperlakukan sebagai cattle: drain, ganti, uncordon.

- Gunakan managed node pool atau image node immutable dengan kapasitas surge agar node pengganti siap sebelum node lama dihapus.
- Upgrade satu node pool sekali waktu dan berhenti sejenak di antara pool untuk memantau tingkat error.
- Jangan pernah drain lebih dari sebagian kecil pool sekaligus — `maxUnavailable` berbasis persentase menjaga radius dampak tetap terbatas.

### 11. Pantau Upgrade, Lalu Verifikasi Setelahnya

Upgrade control plane tidak selesai saat perintah keluar; ia selesai saat cluster sudah diverifikasi.

- Pantau tingkat error API server, latensi admission webhook, latensi dan performa disk etcd, serta jumlah restart controller-manager selama rollout.
- Setelah setiap fase, pastikan workload sehat dan tidak ada yang mulai melaporkan peringatan deprecation.
- Setelah rollout, jalankan ulang pemindaian deprecation — apa pun yang tadinya memberi peringatan sekarang harus sudah dimigrasi atau dilacak secara eksplisit.

### 12. Tulis Rencana Abort Sebelum Jendela, Bukan Saat Jendela

Tentukan kriteria abort di awal: tingkat error berapa, latensi berapa, kegagalan webhook seperti apa yang menghentikan rollout. Lalu pastikan abort dapat dieksekusi — path snapshot etcd, versi paket lama, dan siapa yang berwenang memutuskan.

## Langkah Implementasi

### Langkah 1: Inventarisasi Versi dan Skew

Mulai dari fakta. Catat setiap versi komponen dan bandingkan skew-nya dengan kebijakan yang terdokumentasi.

```bash
kubectl version -o yaml
kubectl get nodes -o custom-columns='NAME:.metadata.name,KUBELET:.status.nodeInfo.kubeletVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion,OS:.status.nodeInfo.osImage'
kubectl -n kube-system get pods -l component=kube-apiserver -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'
```

Catat versi control plane, rentang versi kubelet di setiap node pool, versi kube-proxy, dan versi kubectl yang dipakai CI. Tandai node pool mana pun yang sudah berada di batas skew — pool itu harus diupgrade sebelum control plane bisa bergerak lagi.

### Langkah 2: Pilih Target dan Bekukan Runbook

Pilih minor target (minor saat ini plus satu, kecuali cluster tertinggal — maka minor berikutnya dalam urutan), pastikan patch terbaru untuk minor saat ini maupun minor target, lalu tulis runbook ke catatan perubahan.

```text
Runbook upgrade — cluster: prod-eu-1
Saat ini:  v1.34.6   Target: v1.35.9   (sebelumnya: patch terbaru 1.34)
Jendela:   Selasa 02:00-05:00 UTC
Fase:      1 control plane -> 3 peer control plane -> node pool sistem -> pool umum
Add-on:    Cilium 1.16 (siap 1.35 sejak 1.15+) | ingress-nginx 1.11 | CSI v2.9
Abort bila: 5xx apiserver > 0,5% selama 5 menit, atau ada kegagalan webhook di audit log
Rollback:  snapshot etcd snap-2026-12-24 + pasang ulang paket 1.34.6
```

### Langkah 3: Snapshot etcd dan Cadangkan Kondisi Cluster

Ambil snapshot sebelum ada perubahan control plane, dan simpan filenya di luar cluster.

```bash
kubectl -n kube-system exec etcd-prod-eu-1-control-plane-0 -- \
  etcdctl --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    snapshot save /var/lib/etcd-backup/snap-$(date +%Y%m%d).db

kubectl -n kube-system exec etcd-prod-eu-1-control-plane-0 -- etcdctl snapshot status /var/lib/etcd-backup/snap-$(date +%Y%m%d).db
```

Ekspor juga manifest yang akan Anda rekonsiliasi sesudahnya — konfigurasi kubeadm, manifest static pod yang sudah dipatch, dan versi add-on saat ini.

### Langkah 4: Audit API yang Deprecated dan Dihapus

Pindai baik yang di-commit di git maupun yang benar-benar dilayani cluster.

```bash
# Pemindaian statis manifest dan chart
kubent --exclude-namespaces kube-system
pluto detect-files -d ./manifests --target-versions k8s=v1.35.0

# Apa yang benar-benar diminta dari API server
kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis
```

Setiap series non-nol pada metrik API deprecated menyebutkan versi resource, grup, dan komponen yang memanggilnya. Migrasikan pemanggilnya — Helm chart di repositori GitOps, operator, atau controller — sebelum jendela upgrade dibuka. Bila versi resource sudah dihapus di minor target, upgrade akan gagal melayani permintaan tersebut begitu control plane bergerak.

### Langkah 5: Upgrade Control Plane

Pada cluster kubeadm, upgrade paket di node control plane pertama dan biarkan kubeadm mengatur urutan etcd, API server, controller manager, dan scheduler.

```bash
# Node control plane pertama
apt-get update && apt-get install -y --only-upgrade kubeadm
kubeadm upgrade plan
kubeadm upgrade apply v1.35.9

kubectl drain prod-eu-1-control-plane-0 --ignore-daemonsets --delete-emptydir-data
apt-get install -y --only-upgrade kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon prod-eu-1-control-plane-0
```

Untuk node control plane lainnya, jalankan `kubeadm upgrade node` alih-alih `upgrade apply` — objek tingkat cluster sudah dimigrasi.

```bash
# Setiap node control plane tambahan
apt-get install -y --only-upgrade kubeadm
kubeadm upgrade node
kubectl drain prod-eu-1-control-plane-1 --ignore-daemonsets --delete-emptydir-data
apt-get install -y --only-upgrade kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon prod-eu-1-control-plane-1
```

Jika etcd bersifat eksternal, bukan stacked, upgrade etcd itu sendiri setelah control plane bergerak dan sebelum Anda mulai pada kubelet, dengan menjaga setiap anggota etcd dalam satu minor dari anggota lainnya.

### Langkah 6: Rolling Node Pool

Drain, upgrade, uncordon satu node sekali waktu — atau biarkan node pool mengganti node dengan image baru bila platform Anda mendukung surge.

```bash
NODE=prod-eu-1-worker-general-04
kubectl drain "$NODE" --ignore-daemonsets --delete-emptydir-data --timeout=300s
apt-get update && apt-get install -y --only-upgrade kubeadm kubelet kubectl
kubeadm upgrade node
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon "$NODE"
```

Pastikan node melaporkan versi kubelet baru sebelum lanjut ke node berikutnya, dan berhenti sejenak setelah node pertama di setiap pool untuk memeriksa tingkat error. Gunakan `--timeout` agar drain yang macet muncul di dalam jendela, bukan diam-diam menghabiskan jendela.

### Langkah 7: Rekonsiliasi Add-On dan Manifest

Banyak add-on mengirim manifest yang di-pin ke versi Kubernetes tertentu, dan komponen berbasis DaemonSet (CNI, plugin node CSI, kube-proxy, pengumpul log) perlu di-apply ulang tersendiri.

```bash
kubectl -n kube-system get daemonsets -o wide
kubectl apply -f addons/cilium-1.16.yaml
kubectl rollout status -n kube-system daemonset/cilium --timeout=5m
kubectl rollout restart -n kube-system deployment/coredns
```

Periksa juga lanskap CRD dan webhook sebagai bagian dari langkah ini: apply ulang CRD dari chart yang ter-versi, dan pastikan setiap `ValidatingWebhookConfiguration` serta `MutatingWebhookConfiguration` masih menerima permintaan dari versi API server baru.

### Langkah 8: Verifikasi Cluster

Verifikasi adalah daftar periksa, bukan perasaan.

```bash
kubectl get nodes -o wide
kubectl get --raw='/readyz?verbose' | tail -20
kubectl -n kube-system logs -l component=kube-apiserver --tail=200
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp | tail -30
```

Lalu pastikan hal-hal yang rusak secara diam-diam: workload bisa dijadwalkan di setiap pool, service resolve antar node, persistent volume masih bisa attach dan mount, dan metrik API deprecated tidak menampilkan series baru setelah rollout. Setiap event bertingkat warning yang muncul selama jendela layak diperiksa sebelum perubahan ditutup.

### Langkah 9: Otomatiskan Rutinitas untuk Upgrade Managed dan Berulang

Untuk control plane managed, versi control plane adalah sebuah field dan node pool di-roll terpisah — disiplin yang sama berlaku, dengan kata kerja berbeda.

```bash
# Control plane dulu, lalu node pool (rollout surge)
eksctl upgrade cluster --name prod-eu-1 --version 1.35 --approve
eksctl upgrade nodegroup --cluster prod-eu-1 --name general --kubernetes-version 1.35
```

Pada setup berbasis GitOps, upgrade menjadi pull request: naikkan definisi cluster, biarkan CI merender chart add-on terhadap versi baru, dan kaitkan merge pada lolosnya runbook staging. Otomatisasi tidak menghapus kebutuhan audit di Langkah 4 — ia membuatnya bisa diulang.

### Langkah 10: Tutup Lingkaran dan Rencanakan Jendela Berikutnya

Langkah terakhir sebuah upgrade adalah menjadwalkan upgrade berikutnya. Catat apa yang sebenarnya dilakukan upgrade: deprecation mana yang dimigrasi, add-on mana yang kompatibel, workaround apa yang diperlukan, dan berapa lama setiap fase berlangsung. Perpanjangan sertifikat, drift konfigurasi kubeadm, dan kesegaran image node ikut terbawa dalam catatan ini — cluster yang baru menyelesaikan siklus bersih adalah momen terbaik untuk memperbaiki hal-hal kecil yang jika tidak akan mengadang siklus berikutnya.

## Kesimpulan

Upgrade adalah detak pemeliharaan sebuah platform Kubernetes: siklus yang dapat diprediksi terdiri dari patch, audit, snapshot, roll, verifikasi, dan pencatatan. Perintah teknisnya singkat; semua yang membuatnya aman adalah persiapan — tetap di dalam jendela dukungan, tidak pernah melompati minor, mematuhi matriks skew, dan tahu sebelumnya apa yang akan dilakukan bila rollout berperilaku buruk. Tim yang menjalankan siklus ini sekali per rilis minor menghabiskan waktunya untuk fitur; tim yang membiarkan tiga atau empat rilis menumpuk menghabiskan waktunya untuk penanganan insiden.
