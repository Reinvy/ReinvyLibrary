---
title: "Dynamic Resource Allocation untuk GPU di Kubernetes"
description: "Tutorial praktis tentang Dynamic Resource Allocation (DRA) di Kubernetes — memodelkan GPU dan akselerator sebagai device yang dapat diklaim dengan DeviceClass, selector CEL, ResourceClaim, ResourceClaimTemplate, dan driver DRA NVIDIA."
category: "devops"
technology: "kubernetes"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Dynamic Resource Allocation untuk GPU di Kubernetes

## Ringkasan

Selama bertahun-tahun, GPU dan akselerator lain diekspos ke Kubernetes melalui device plugin API, yang hanya menghitung device utuh per container dan mengonfigurasinya per node. Dynamic Resource Allocation (DRA) menggantikan model itu dengan tiga gagasan yang sudah familier: device class (seperti StorageClass), claim (seperti PersistentVolumeClaim), dan claim template. Dalam tutorial ini Anda akan menginstal driver DRA NVIDIA, memeriksa device yang diiklankannya, menulis DeviceClass yang memfilter perangkat keras dengan Common Expression Language (CEL), mengklaim GPU untuk Pod melalui ResourceClaim dan ResourceClaimTemplate, serta membagikan satu GPU di antara beberapa container.

## Target Audiens

- Platform Engineer, SRE, DevOps Engineer, dan engineer infrastruktur ML yang mengoperasikan workload GPU di Kubernetes.
- Ekspektasi tingkat kemampuan: Mahir. Anda seharusnya sudah nyaman dengan `kubectl`, manifest YAML, resource request pada Pod, dan cara scheduler Kubernetes menempatkan Pod.

## Prasyarat

- Klaster Kubernetes versi v1.34 atau lebih baru. API `resource.k8s.io/v1` tersedia mulai v1.34, dan DRA stabil serta tidak dapat dinonaktifkan mulai v1.35.
- Minimal satu node worker dengan GPU NVIDIA, driver NVIDIA 580 atau lebih baru, dan container runtime yang dikonfigurasi memakai CDI (Container Device Interface).
- `kubectl` v1.34 atau lebih baru yang dikonfigurasi ke klaster, serta Helm 3 untuk menginstal driver DRA.
- Klaster tempat Anda dapat memasang resource cluster-scoped dan CRD, atau akses `sudo` pada node GPU jika Anda membangun lab dengan Kind atau k3s.
- Pengetahuan tentang cara device plugin mengalokasikan `nvidia.com/gpu` saat ini, serta perbedaan antara Pod, Node, dan kubelet.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan apa yang ditambahkan DRA ke Kubernetes dan bagaimana ia berbeda dari device plugin API.
- Mendeskripsikan model objek DRA: DeviceClass, ResourceSlice, ResourceClaim, ResourceClaimTemplate, dan field Pod yang memakai claim.
- Menginstal dan memverifikasi driver DRA NVIDIA serta memeriksa device yang diterbitkannya.
- Menulis selector CEL yang memfilter device berdasarkan driver, tipe, dan kapasitas memori.
- Mengklaim satu GPU dengan ResourceClaim dan GPU per-Pod dengan ResourceClaimTemplate.
- Membagikan satu GPU yang telah dialokasikan ke beberapa container dalam satu Pod.
- Mendiagnosis claim yang menggantung dan alokasi yang gagal dengan `kubectl describe` dan keluaran ResourceSlice.

## Konteks dan Motivasi

Device plugin API menyelesaikan satu masalah dengan baik: membuat akselerator dapat ditemukan oleh kubelet dan dihitung oleh scheduler. Ia mengiklankan kapasitas bilangan bulat seperti `nvidia.com/gpu: 4`, dan setiap container meminta jumlah bilangan bulat. Model itu gagal begitu workload nyata membutuhkan sesuatu yang lebih rinci:

- **Hanya granularitas device utuh.** Anda tidak dapat meminta GPU dengan memori minimal 40 GB atau irisan MIG dengan profil tertentu. Scheduler hanya melihat jumlah.
- **Request per-container.** Dua container dalam satu Pod tidak dapat berbagi GPU yang sama melalui satu request; masing-masing butuh request sendiri, dan device plugin tidak mengenal konsep claim yang dibagikan.
- **Konfigurasi per-node.** Pengaturan time-slicing atau MPS berada di ConfigMap tingkat node. Semua workload di node tersebut mewarisinya; tidak ada konfigurasi per-workload.
- **Tidak ada metadata device terstruktur.** Workload tidak dapat menyatakan minat pada atribut seperti model GPU atau fabric jaringan.

DRA merombak ini di sekitar konsep claim, persis seperti cara kerja storage. Driver menerbitkan *ResourceSlice* yang mendeskripsikan device yang menempel pada setiap node beserta atribut dan kapasitasnya. Admin klaster menerbitkan *DeviceClass* yang mengklasifikasikan device dan opsional memfilternya dengan ekspresi CEL. Operator workload membuat *ResourceClaim* (atau *ResourceClaimTemplate*) yang meminta device dari sebuah class. Scheduler mencocokkan claim terhadap slice yang diterbitkan, mengalokasikan device tertentu, lalu menempatkan Pod pada node tempat device tersebut ada. Driver kemudian mengonfigurasi device dan menyerahkannya ke container runtime melalui CDI.

Hasilnya, GPU menjadi resource kelas satu yang dapat ditanyakan — difilter berdasarkan atribut, dibagikan melalui claim, dan dikonfigurasi per workload alih-alih per node.

## Konten Inti

### Dari Device Plugin ke Dynamic Resource Allocation

Device plugin adalah server gRPC yang dihubungi kubelet melalui socket Unix di `/var/lib/kubelet/device-plugins/`. Ia mendaftarkan diri, melaporkan kapasitas per node, dan menjawab permintaan alokasi dengan daftar ID device beserta path host dan environment variable yang dibutuhkan runtime. Kubernetes lalu mengurangi jumlah yang diminta dari extended resource (`nvidia.com/gpu`) dan membiarkan scheduler menjejalkan Pod berdasarkan angka tersebut.

Desain ini membawa tiga keterbatasan struktural. Kapasitas berupa bilangan bulat, jadi tidak ada cara untuk mengatakan "GPU dengan memori 48 GB". Alokasi bersifat per-container, sehingga berbagi device lintas dua container berarti melewati plugin sama sekali. Dan setiap pilihan konfigurasi — MPS, time-slicing, strategi MIG — diterapkan pada tingkat node, sehingga layanan inference yang sensitif latensi dan job training batch tidak dapat menerima konfigurasi device yang berbeda.

DRA memindahkan keputusan ke API server dan scheduler. Alih-alih mengiklankan jumlah, driver menerbitkan deskripsi device yang rinci. Alih-alih meminta angka, workload mengklaim device melalui objek API yang menyebut class, kriteria, dan jumlahnya. Karena claim adalah objek yang dapat diperiksa, device yang dialokasikan, node-nya, dan driver pemiliknya semuanya terlihat dengan `kubectl`.

### Model Objek DRA

Empat jenis API di grup `resource.k8s.io/v1` membawa model ini:

- **DeviceClass** (cluster-scoped) mengklasifikasikan device. `spec.selectors`-nya adalah ekspresi CEL yang dievaluasi terhadap setiap device di ResourceSlice. DeviceClass juga dapat mengatur `extendedResourceName` untuk menghubungkan request extended resource lama ke DRA.
- **ResourceSlice** (cluster-scoped) ditulis oleh driver. Ia mendeskripsikan kumpulan device pada sebuah node: setiap entri device memiliki nama, atribut, dan kapasitas, sementara slice membawa nama driver dan identitas pool.
- **ResourceClaim** (namespaced) menyatakan permintaan: satu atau lebih request bernama, masing-masing menargetkan sebuah DeviceClass dengan selector CEL opsional, mode alokasi, dan jumlah. Setelah scheduler mengalokasikan, `status.allocation.devices.results` pada claim mencantumkan device konkret, driver-nya, pool, dan konfigurasi apa pun yang diterapkan driver.
- **ResourceClaimTemplate** (namespaced) adalah templat untuk claim per-Pod. Ketika sebuah Pod mereferensikannya, Kubernetes membuat ResourceClaim dari templat itu, dimiliki oleh Pod, sehingga setiap replika mendapatkan device sendiri.

Pod memakai claim melalui dua field: `spec.resourceClaims` mencantumkan entri yang mereferensikan claim yang sudah ada berdasarkan nama atau templat berdasarkan nama, dan `resources.claims` pada setiap container menyebut entri claim yang dipakainya.

### DeviceClass dan Selector CEL

DeviceClass mempersempit device milik driver menjadi kategori yang dapat dipakai. Misalkan klaster Anda memiliki campuran GPU 24 GB dan 80 GB, dan Anda ingin class yang hanya menerima yang besar. Selector beroperasi pada objek `device` di dalam ResourceSlice:

- `device.driver` adalah nama driver, misalnya `gpu.nvidia.com`.
- `device.attributes["gpu.nvidia.com"].type` membaca atribut yang ditentukan driver; kuncinya adalah domain penuh milik driver.
- `device.capacity["gpu.nvidia.com"].memory` membaca nilai kapasitas, yang mendukung perbandingan `compareTo` dengan helper `quantity()`.

Karena selector adalah CEL, Anda dapat menggabungkan pemeriksaan atribut, ambang kapasitas, dan logika boolean. Admin dapat menerbitkan `gpu-large` untuk kelas 80 GB dan `gpu-small` untuk sisanya, lalu setiap workload cukup mengklaim dari class yang tepat alih-alih menulis angka device secara manual.

Ada jalur terpisah untuk tim yang memigrasikan manifest lama. Menetapkan `extendedResourceName: nvidia.com/gpu` pada DeviceClass membuat scheduler memenuhi request `nvidia.com/gpu` biasa melalui DRA. Perilaku ini dijaga oleh feature gate `DRAExtendedResource`, yang aktif secara default mulai Kubernetes v1.36; pada klaster lama, device plugin tradisional masih menjadi pilihan pragmatis.

### Claim: ResourceClaim vs ResourceClaimTemplate

`spec.devices.requests` pada claim adalah daftar request bernama. Setiap entri memiliki nama dan blok alokasi — `exactly` — yang membawa DeviceClass, selector, mode alokasi, dan jumlah. `allocationMode: ExactCount` mengalokasikan tepat `count` device yang cocok (nilai default `count` adalah 1). `allocationMode: All` mengalokasikan setiap device yang cocok untuk situasi ketika class itu sendiri sudah sempit dan workload menginginkan seluruh pool.

Pilihan antara dua jenis objek ini adalah soal masa hidup dan berbagi:

- Gunakan **ResourceClaim** ketika device yang sama harus dibagikan ke beberapa Pod, ketika claim perlu bertahan lebih lama dari satu Pod, atau ketika Anda ingin mengalokasikan device sebelum workload dijalankan.
- Gunakan **ResourceClaimTemplate** ketika setiap Pod membutuhkan device terpisah. Ini pilihan biasa untuk Job dengan `parallelism`, di mana setiap replika harus menerima GPU yang berbeda.

Claim yang dihasilkan dari templat dimiliki oleh Pod yang memicunya dan dihapus bersamanya. ResourceClaim yang dibuat manual bertahan sampai Anda menghapusnya, sehingga dapat direferensikan dari templat Deployment lintas rollout — dengan konsekuensi semua replika berbagi device yang sama.

### Penjadwalan dan Siklus Hidup Claim

Siklus hidupnya memiliki lima tahap yang dapat diamati:

1. Driver menerbitkan ResourceSlice untuk setiap node beserta device yang dikelolanya.
2. Anda menerapkan Pod yang mereferensikan claim atau templat. Untuk templat, control plane membuat ResourceClaim di namespace Pod tersebut.
3. Scheduler mengevaluasi request claim terhadap ResourceSlice yang tersedia. Bila menemukan kecocokan, ia menulis alokasi ke status claim, memilih node tempat device yang dialokasikan menempel, lalu mengikat Pod ke node itu.
4. Kubelet pada node terpilih meminta kubelet plugin milik driver untuk menyiapkan device. Plugin mengonfigurasinya dan menghasilkan spesifikasi CDI.
5. Container runtime menyuntikkan device ke container dengan spesifikasi CDI tersebut. Dari dalam container, GPU tampak sama seperti pada device plugin.

Dua konsekuensi penting secara operasional. Pertama, Pod yang claim-nya tidak dapat dipenuhi akan tetap Pending; scheduler mencatat alasannya pada Pod dan pada ResourceClaim. Kedua, scheduler tidak melakukan preemption untuk resource DRA. Jika semua GPU yang cocok dengan class sedang dipakai, Pod berprioritas lebih tinggi tidak dapat mengusir pemegangnya; ia menunggu sampai device dilepaskan. Perencanaan kapasitas untuk node GPU karenanya harus lebih cermat daripada untuk workload berbasis CPU.

### Berbagi Device dan Konfigurasi per Workload

Berbagi di DRA bersifat eksplisit. Satu ResourceClaim yang muncul di `spec.resourceClaims` dengan sebuah nama dapat direferensikan oleh daftar `resources.claims` pada beberapa container di Pod yang sama, dan oleh Pod lain yang mereferensikan nama claim tersebut. Setiap pemakai menerima device itu, dan driver yang menentukan bagaimana akses bersamaan diatur — untuk GPU NVIDIA di sinilah konfigurasi MPS atau time-slicing diterapkan.

Konfigurasi menempel pada claim, bukan pada node. `spec.devices.config` pada claim menerima blok opaque yang ditentukan driver dan diidentifikasi dengan nama driver. Driver yang menafsirkan parameter itu; untuk driver NVIDIA, di situlah replika time-slicing atau pengaturan MPS per-workload dinyatakan. Karena konfigurasi ikut pada claim, sebuah Job training dan Deployment inference di node yang sama dapat menerima pengaturan device berbeda tanpa menyentuh ConfigMap tingkat node.

### Menyiapkan Klaster: Driver DRA NVIDIA

Driver DRA NVIDIA berjalan sebagai controller ditambah kubelet plugin per node. Ia menerbitkan DeviceClass `gpu.nvidia.com`, `mig.nvidia.com`, dan `vfio.gpu.nvidia.com` serta menjaga ResourceSlice tetap mutakhir saat device ditambahkan atau dikonfigurasi ulang.

Instal dengan Helm dari registry SIG Kubernetes. Dua nilai itu penting: `resources.gpus.enabled` harus disertai `gpuResourcesEnabledOverride=true`, dan `nvidiaDriverRoot` harus menunjuk ke direktori yang memuat driver di host — `/run/nvidia/driver` ketika NVIDIA GPU Operator mengelola driver, `/home/kubernetes/bin/nvidia` di GKE, dan `/` untuk instalasi node biasa.

Sebelum menginstal, hapus atau matikan DaemonSet `nvidia-device-plugin` lama di node GPU. Dokumentasi driver sendiri mencatat bahwa alokasi GPU tidak dapat berjalan berdampingan dengan device plugin standar sampai dukungan extended resource mencapai General Availability, sehingga keduanya tidak boleh berebut device yang sama.

Setelah instalasi, pastikan Pod driver berstatus Running dan DeviceClass serta ResourceSlice sudah ada. Pada titik itu klaster Anda telah beralih dari sekadar menghitung GPU menjadi mendeskripsikannya.

## Contoh Kode

### Contoh 1: Periksa DeviceClass dan ResourceSlice

Langkah pertama pada klaster ber-DRA adalah membaca apa yang telah diterbitkan driver.

```bash
# Daftar class yang telah didaftarkan driver dan admin
kubectl get deviceclasses

# Periksa device yang diiklankan driver NVIDIA per node
kubectl get resourceslices -o yaml | grep -E "driver:|nodeName:|name:|memory:"
```

Anda akan melihat DeviceClass `gpu.nvidia.com` dan satu ResourceSlice per node GPU. Setiap entri device di slice mencantumkan atribut seperti nama produk GPU dan kapasitas seperti memori.

### Contoh 2: Menulis DeviceClass untuk Kelas 80 GB

DeviceClass ini hanya menerima GPU NVIDIA yang melaporkan memori minimal 40 GiB.

```yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  name: gpu-large
spec:
  selectors:
  - cel:
      expression: >-
        device.driver == "gpu.nvidia.com" &&
        device.attributes["gpu.nvidia.com"].type == "gpu" &&
        device.capacity["gpu.nvidia.com"].memory.compareTo(quantity("40Gi")) >= 0
```

```bash
kubectl apply -f gpu-large-deviceclass.yaml
kubectl get deviceclass gpu-large -o yaml
```

Selector divalidasi oleh API server, sehingga ekspresi CEL yang salah format ditolak saat apply, bukan saat penjadwalan.

### Contoh 3: Klaim Satu GPU dengan ResourceClaim

ResourceClaim adalah padanan langsung PersistentVolumeClaim: Anda membuatnya dan mereferensikannya dengan nama.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata:
  name: trainer-gpu
  namespace: ml
spec:
  devices:
    requests:
    - name: gpu
      exactly:
        deviceClassName: gpu-large
        allocationMode: ExactCount
        count: 1
```

```bash
kubectl create namespace ml
kubectl apply -f trainer-gpu-claim.yaml
kubectl describe resourceclaim trainer-gpu -n ml
```

Claim yang dibuat sebelum ada Pod akan tetap pending sampai sebuah Pod mereferensikannya. Setelah dialokasikan, bagian `status.allocation.devices.results` menyebut driver, pool, dan device yang diberikan.

### Contoh 4: Meminta GPU per Pod dengan ResourceClaimTemplate

Untuk Job paralel, setiap replika membutuhkan GPU yang berbeda. ResourceClaimTemplate menghasilkan satu claim per Pod.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: training-gpu
  namespace: ml
spec:
  spec:
    devices:
      requests:
      - name: gpu
        exactly:
          deviceClassName: gpu-large
          allocationMode: ExactCount
          count: 1
---
apiVersion: batch/v1
kind: Job
metadata:
  name: fine-tune
  namespace: ml
spec:
  completions: 4
  parallelism: 2
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: trainer
        image: nvcr.io/nvidia/pytorch:25.05-py3
        command: ["python", "train.py", "--epochs", "3"]
        resources:
          claims:
          - name: gpu
      resourceClaims:
      - name: gpu
        resourceClaimTemplateName: training-gpu
```

```bash
kubectl apply -f training-job.yaml
kubectl get resourceclaims -n ml
kubectl get pods -n ml -o wide
```

Dua Pod berjalan bersamaan, dan masing-masing membawa ResourceClaim hasil generasi sendiri. Nama claim diambil dari nama Pod, sehingga claim hasil generasi mudah dikorelasikan dengan Pod-nya.

### Contoh 5: Berbagi Satu GPU di Antara Dua Container

Akses bersama memakai satu entri claim bernama yang direferensikan beberapa container. Pola ini umum untuk container training yang dipasangkan dengan sidecar pembaca telemetri GPU.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-gpu-pod
  namespace: ml
spec:
  resourceClaims:
  - name: shared-gpu
    resourceClaimName: trainer-gpu
  containers:
  - name: trainer
    image: nvcr.io/nvidia/pytorch:25.05-py3
    command: ["python", "train.py"]
    resources:
      claims:
      - name: shared-gpu
  - name: telemetry
    image: nvcr.io/nvidia/dcgm-exporter:4.2.0-4.1.0
    resources:
      claims:
      - name: shared-gpu
```

```bash
kubectl apply -f shared-gpu-pod.yaml
kubectl get pod shared-gpu-pod -n ml -o wide
kubectl exec -n ml shared-gpu-pod -c trainer -- nvidia-smi -L
```

Kedua container melihat device fisik yang sama karena keduanya mereferensikan entri claim yang sama. Jika Anda memakai ResourceClaimTemplate, setiap Pod akan menerima device yang berbeda.

### Contoh 6: Mendiagnosis Claim yang Menggantung

Ketika Pod tidak berjalan, telusuri rantainya: Pod, lalu claim, lalu slice.

```bash
# Mengapa Pod menggantung?
kubectl describe pod -n ml -l job-name=fine-tune | sed -n '/Events/,$p'

# Apa kata claim?
kubectl describe resourceclaims -n ml | sed -n '/Status/,$p'

# Apakah device yang cocok benar-benar ada di sebuah node?
kubectl get resourceslices -o wide
kubectl get deviceclass gpu-large -o jsonpath='{.spec.selectors[0].cel.expression}'
```

Penyebab umumnya adalah selector yang menyingkirkan semua device (kunci atribut salah, atau kapasitas dengan satuan keliru), klaster yang driver-nya terpasang tetapi Pod kubelet plugin-nya tidak Running di node GPU, dan sekadar kehabisan kapasitas — semua GPU yang cocok sedang dialokasikan ke claim lain.

## Insight Penting

- **Claim adalah objek, bukan request.** Karena alokasi dicatat di status ResourceClaim, Anda dapat mengaudit Pod mana memegang GPU fisik mana dengan perintah `kubectl` biasa alih-alih menanyakan daemon vendor.
- **Tidak ada preemption untuk resource DRA.** Scheduler tidak akan mengusir pemegang GPU demi Pod berprioritas lebih tinggi. Jika Anda mengandalkan prioritas untuk workload GPU, padukan DRA dengan antrean (misalnya Kueue) alih-alih berasumsi preemption akan membebaskan kapasitas.
- **Templat untuk replika, claim bernama untuk berbagi.** Memakai ResourceClaimTemplate dengan `parallelism: 2` memberi Anda dua GPU; mereferensikan satu ResourceClaim bernama memberi Anda dua Pod yang berebut satu GPU. Pilih dengan sadar.
- **Claim dari templat mati bersama Pod-nya; claim manual tidak.** ResourceClaim yang dibuat manual bertahan setelah Pod dihapus dan dapat direferensikan lagi. Hapus secara eksplisit ketika selesai, jika tidak device yang dialokasikan tetap dipesan.
- **Jangan menjalankan device plugin dan driver DRA pada node GPU yang sama.** Sampai dukungan extended resource tersedia umum, kedua mekanisme mengiklankan perangkat keras yang sama dan akan berkonflik.
- **Periksa `nvidiaDriverRoot` lebih dulu.** Kegagalan instalasi tersering di klaster terkelola adalah driver root yang tidak sesuai dengan lokasi driver host, yang membuat ResourceSlice kosong meski Pod driver tampak sehat.
- **Semua dapat dijadwalkan, tidak ada yang di-bin-pack.** Alokasi DRA digerakkan oleh penempatan node dan pencocokan device; skoring scheduler tidak sadar kapasitas untuk berbagi device. Jika Anda memakai time-slicing, kapasitas yang diiklankan tidak mencerminkan kontensi — pantau pemanfaatan GPU yang sebenarnya.

## Langkah Berikutnya

- Tinjau [panduan autoscaling Kubernetes](../../guides/kubernetes-autoscaling-guide_id.md) untuk menghubungkan permintaan GPU dengan autoscaling node.
- Baca [panduan penjadwalan dan penempatan Kubernetes](../../guides/kubernetes-scheduling-and-placement-guide_id.md) untuk taint, affinity, dan pertimbangan topologi pada node akselerator.
- Pelajari [silabus Advanced Kubernetes](../../syllabi/advanced-kubernetes-syllabus_id.md) untuk konteks rekayasa platform di sekitarnya: admission control, operator, dan keamanan rantai pasok.
- Jelajahi [cheatsheet storage dan persistent volume Kubernetes](../cheatsheets/kubernetes-storage-and-persistent-volumes-cheatsheet_id.md) untuk melihat bagaimana claim, class, dan provisioning berbasis API bekerja pada storage.
- Untuk klaster yang menjalankan NVIDIA GPU Operator, migrasikan device plugin ke driver DRA yang dikelola operator melalui resource `GPUCluster`.

## Kesimpulan

Anda telah memindahkan alokasi GPU di Kubernetes dari sekadar menghitung device menjadi mengklaimnya. Anda menginstal driver DRA NVIDIA, memeriksa ResourceSlice yang diterbitkannya, menulis DeviceClass dengan selector CEL, membuat ResourceClaim dan ResourceClaimTemplate, membagikan satu alokasi ke dua container, serta mempelajari cara menelusuri Pod yang menggantung sampai ke selector atau pool yang penuh. Model objeknya sengaja sejajar dengan storage — class, claim, template — sehingga model mentalnya langsung dapat dipindahkan, sementara selector berbasis CEL dan konfigurasi per claim-lah yang menjadikan DRA benar-benar selangkah di atas device plugin API.
