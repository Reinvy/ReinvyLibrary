---
title: "Membangun Aplikasi Pemindai Barcode dengan Kotlin, CameraX, dan ML Kit"
description: "Tutorial praktis membangun pemindai barcode siap produksi dengan Kotlin — mengikat use case CameraX Preview dan ImageAnalysis, mengirim frame ke ML Kit, menangani rotasi, menekan pembacaan ganda, dan melepas resource dengan benar."
category: "mobile"
technology: "kotlin"
difficulty: "intermediate"
type: "tutorial"
locale: "id"
---

# Membangun Aplikasi Pemindai Barcode dengan Kotlin, CameraX, dan ML Kit

## Ringkasan

Tutorial ini membangun fitur pemindai barcode dan QR lengkap untuk Android menggunakan CameraX sebagai penangkap frame dan ML Kit sebagai dekoder on-device. Anda akan mengikat use case preview dan analysis ke satu sesi kamera yang sadar lifecycle, mengubah frame YUV menjadi input ML Kit dengan rotasi yang tepat, membatasi analyzer agar satu barcode tidak dilaporkan puluhan kali per detik, dan menerbitkan hasil ke UI Compose melalui `StateFlow`. Hasil akhirnya adalah fitur pemindaian kode produk dan payload QR tanpa satu pun permintaan jaringan.

## Target Audiens

- Developer Android yang sudah nyaman dengan Compose, coroutine, dan Gradle tetapi belum pernah merangkai pipeline kamera.
- Tingkat menengah. Anda diharapkan sudah bisa membangun dan menjalankan aplikasi Compose multi-layar.

## Prasyarat

- Android Studio dengan Android SDK untuk API 21+ dan perangkat fisik. Emulator menyediakan kamera sintetis yang cukup untuk mengerjakan tata letak, tetapi tidak dapat diandalkan untuk decoding nyata.
- Kotlin 2.x dengan plugin compiler Compose, serta proyek yang sudah memakai Jetpack Compose.
- Dasar penanganan izin (`ActivityResultContracts.RequestPermission`).
- Pemahaman `StateFlow`, `viewModelScope`, dan `LaunchedEffect`.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menambahkan dependensi CameraX dan ML Kit serta menjelaskan perbedaan model barcode bundled dan unbundled.
- Mengikat use case `Preview` dan `ImageAnalysis` ke satu sesi `ProcessCameraProvider` yang terhubung dengan lifecycle owner.
- Mengubah frame `ImageProxy` menjadi `InputImage` dengan metadata rotasi dan format yang benar.
- Menekan deteksi berulang dan menyaring pemindaian duplikat tanpa membuang pemindaian ulang yang sah.
- Melepas analyzer dan resource kamera sehingga pemindai bertahan saat terjadi perubahan konfigurasi maupun perpindahan background/foreground.

## Konteks dan Motivasi

Pemindaian barcode terlihat seperti masalah yang sudah selesai sampai fitur ini dirilis. Versi naif — nyalakan kamera, jalankan deteksi pada setiap frame, tampilkan hasil pertama — gagal dalam tiga pola yang mudah diprediksi. Analisis frame berjalan di executor latar belakang sementara preview berjalan di thread UI, sehingga analyzer yang lambat diam-diam membuang frame atau memblokir preview. Metadata rotasi sering diabaikan, sehingga deteksi berhasil di orientasi portrait dan gagal di landscape. Dan hasil decode yang sukses terulang pada setiap frame berikutnya, sehingga satu pemindaian memicu navigasi "produk ditemukan" puluhan kali.

Aplikasi inventaris gudang, point-of-sale, tiket, dan logistik semuanya bergantung pada fitur ini agar tetap dapat diprediksi dalam pencahayaan buruk dan sudut yang tidak ideal. Selisih antara demo dan pemindai yang layak dirilis hampir seluruhnya ada pada manajemen resource dan pembatasan hasil, bukan pada pemanggilan decoding itu sendiri.

## Konten Inti

### CameraX versus Camera2

`Camera2` mengekspos seluruh camera HAL dan mengharuskan Anda mengelola session, surface, capture request, serta state perangkat sendiri. Itu berarti ratusan baris kode sebelum preview muncul. CameraX adalah library Jetpack di atas Camera2 yang menyediakan tiga use case tingkat tinggi:

- `Preview` merender viewfinder ke dalam `PreviewView`.
- `ImageAnalysis` mengirim frame ke kode Anda untuk diproses.
- `ImageCapture` menangani foto diam, yang tidak dibutuhkan tutorial ini.

CameraX menyelesaikan perbedaan antarperangkat secara internal, termasuk pemilihan kamera depan/belakang, negosiasi resolusi, dan rotasi — itulah alasan CameraX menjadi pilihan tepat untuk pemindai. Anda tetap memegang dua hal: kebijakan eksekusi analyzer dan konversi frame ke model.

### Model ML Kit bundled versus unbundled

ML Kit menyediakan pemindaian barcode dalam dua varian:

- Model bundled (`com.google.mlkit:barcode-scanning`) dikompilasi ke dalam APK Anda. Ia bekerja offline sejak peluncuran pertama dan menambah beberapa megabyte pada unduhan.
- Model unbundled (`com.google.android.gms:play-services-mlkit-barcode-scanning`) dikirim melalui Google Play services. APK tetap kecil, tetapi pemindaian pertama di suatu perangkat dapat menunggu model terunduh, dan perangkat tanpa Play services tidak dapat memindai sama sekali.

Pilih bundled bila pemindaian adalah fitur inti pada aplikasi ritel, gudang, atau lapangan. Pilih unbundled bila pemindaian hanya fitur sampingan dan ukuran APK menjadi batasan keras.

### Pipeline pemindaian

Pipeline terdiri dari empat tahap, dan setiap tahap punya mode kegagalan yang layak diantisipasi sejak desain:

```text
Frame ImageAnalysis CameraX (YUV_420_888)
        |
        v
ImageProxy -> InputImage.fromMediaImage(image, rotationDegrees)
        |
        v
BarcodeScanner.process() ML Kit pada executor latar belakang
        |
        v
MutableStateFlow<ScanState> -> UI Compose (hasil pindai / duplikat diabaikan)
```

Image proxy wajib ditutup setelah diproses, jika tidak kamera akan macet setelah sekitar selusin frame — ini bug paling umum pada kode pemindai. `process()` milik ML Kit mengembalikan `Task`, sehingga penutupan harus dilakukan baik pada jalur sukses maupun gagal.

### Memilih strategi analisis

`STRATEGY_KEEP_ONLY_LATEST` menyimpan tepat satu frame tertunda dan membuang frame yang lebih lama. Untuk pemindaian, ini hampir selalu benar: frame basi tidak bernilai, dan memproses setiap frame akan menumpuk antrean. `STRATEGY_BLOCK_PRODUCER` dipakai ketika setiap frame penting, seperti perekaman video, dan akan memperlambat kamera bila analyzer lambat.

Pasangkan strategi tersebut dengan target resolusi. ML Kit tidak memerlukan frame 4K untuk membaca barcode 30 mm; `ResolutionSelector` pada 1280x720 justru lebih cepat dan lebih andal pada jarak dekat dibanding resolusi maksimum sensor.

### Rotasi dan pemetaan koordinat

`InputImage.fromMediaImage()` membutuhkan rotasi frame relatif terhadap orientasi natural perangkat. CameraX melaporkannya sebagai `imageProxy.imageInfo.rotationDegrees`, yang sudah memperhitungkan rotasi layar dan pencerminan kamera depan. Memberikan nilai `0` secara hard-code adalah penyebab banyak pemindai bekerja di portrait tetapi diam-diam gagal di landscape.

Bila Anda menggambar kotak overlay di atas preview, ingat bahwa overlay berada di koordinat view sementara sudut barcode datang dalam koordinat image. Skalakan dengan rasio viewport terhadap resolusi analisis, lalu rotasikan dengan derajat yang sama.

### Pembatasan deteksi dan penyaringan duplikat

Deteksi berulang pada setiap frame selama kode masih terlihat. Saring dalam dua lapis:

- Normalisasi dan tolak nilai kosong pada batas analyzer, lalu terbitkan hanya ketika payload berbeda dari payload terakhir yang diterbitkan.
- Tambahkan jendela cooldown (sekitar 1,5 sampai 2 detik) agar produk yang sama yang sengaja dipindai ulang tetap diterima setelah pengguna menjauh lalu kembali.

Cooldown berada di ViewModel, bukan di analyzer. Analyzer harus tetap menjadi penerjemah frame ke hasil yang murni sehingga mudah diuji dan tidak menyimpan state di antara restart kamera.

## Contoh Kode

### Dependensi

```kotlin
// app/build.gradle.kts
dependencies {
    val cameraxVersion = "1.4.1"
    implementation("androidx.camera:camera-core:$cameraxVersion")
    implementation("androidx.camera:camera-camera2:$cameraxVersion")
    implementation("androidx.camera:camera-lifecycle:$cameraxVersion")
    implementation("androidx.camera:camera-view:$cameraxVersion")

    // Model bundled: offline, menambah beberapa MB pada APK.
    implementation("com.google.mlkit:barcode-scanning:17.3.0")

    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0")
}
```

Deklarasikan izin kamera di manifest. Fitur ini bukan kebutuhan keras, jadi tandai demikian agar filter Play Store tetap ramah perangkat tanpa kamera:

```xml
<uses-feature android:name="android.hardware.camera.any" android:required="false" />
<uses-permission android:name="android.permission.CAMERA" />
```

### Analyzer frame

```kotlin
package com.example.scanner.camera

import androidx.camera.core.ImageAnalysis
import androidx.camera.core.ImageProxy
import com.google.mlkit.vision.barcode.BarcodeScanner
import com.google.mlkit.vision.barcode.BarcodeScannerOptions
import com.google.mlkit.vision.barcode.BarcodeScanning
import com.google.mlkit.vision.barcode.common.Barcode
import com.google.mlkit.vision.common.InputImage

class BarcodeAnalyzer(
    private val onResult: (String) -> Unit,
    private val onFailure: (Throwable) -> Unit = {},
) : ImageAnalysis.Analyzer {

    // Batasi format: setiap format tambahan menambah sedikit latensi per frame.
    private val scanner: BarcodeScanner = BarcodeScanning.getClient(
        BarcodeScannerOptions.Builder()
            .setBarcodeFormats(
                Barcode.FORMAT_EAN_13,
                Barcode.FORMAT_EAN_8,
                Barcode.FORMAT_UPC_A,
                Barcode.FORMAT_CODE_128,
                Barcode.FORMAT_QR_CODE,
            )
            .build()
    )

    override fun analyze(imageProxy: ImageProxy) {
        val mediaImage = imageProxy.image ?: run {
            imageProxy.close()
            return
        }

        val input = InputImage.fromMediaImage(mediaImage, imageProxy.imageInfo.rotationDegrees)

        scanner.process(input)
            .addOnSuccessListener { barcodes ->
                barcodes.firstNotNullOfOrNull { it.rawValue }?.let(onResult)
            }
            .addOnFailureListener(onFailure)
            .addOnCompleteListener {
                // Selalu tutup, apa pun hasilnya. Melewati ini membuat kamera macet.
                imageProxy.close()
            }
    }

    fun shutdown() {
        scanner.close()
    }
}
```

### Mengikat use case

```kotlin
package com.example.scanner.camera

import android.content.Context
import androidx.camera.core.CameraSelector
import androidx.camera.core.ImageAnalysis
import androidx.camera.core.Preview
import androidx.camera.core.resolutionselector.ResolutionSelector
import androidx.camera.core.resolutionselector.ResolutionStrategy
import androidx.camera.lifecycle.ProcessCameraProvider
import androidx.camera.view.PreviewView
import androidx.core.content.ContextCompat
import androidx.lifecycle.LifecycleOwner
import java.util.concurrent.Executors

class CameraController(context: Context) {

    private val executor = Executors.newSingleThreadExecutor()
    private var analyzer: BarcodeAnalyzer? = null
    private var provider: ProcessCameraProvider? = null

    fun start(
        lifecycleOwner: LifecycleOwner,
        previewView: PreviewView,
        onBarcode: (String) -> Unit,
    ) {
        val providerFuture = ProcessCameraProvider.getInstance(previewView.context)

        providerFuture.addListener({
            val cameraProvider = providerFuture.get()
            provider = cameraProvider

            val preview = Preview.Builder()
                .build()
                .also { it.surfaceProvider = previewView.surfaceProvider }

            val analysis = ImageAnalysis.Builder()
                .setResolutionSelector(
                    ResolutionSelector.Builder()
                        .setResolutionStrategy(
                            ResolutionStrategy(
                                android.util.Size(1280, 720),
                                ResolutionStrategy.FALLBACK_RULE_CLOSEST_HIGHER_THEN_LOWER,
                            )
                        )
                        .build()
                )
                .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
                .build()

            val localAnalyzer = BarcodeAnalyzer(onResult = onBarcode)
            analyzer = localAnalyzer
            analysis.setAnalyzer(executor, localAnalyzer)

            cameraProvider.unbindAll()
            cameraProvider.bindToLifecycle(
                lifecycleOwner,
                CameraSelector.DEFAULT_BACK_CAMERA,
                preview,
                analysis,
            )
        }, ContextCompat.getMainExecutor(previewView.context))
    }

    fun stop() {
        provider?.unbindAll()
        provider = null
        analyzer?.shutdown()
        analyzer = null
        executor.shutdown()
    }
}
```

Mengikat use case analisis ke lifecycle owner adalah yang membuat aplikasi melepas kamera saat masuk background dan mengikatnya kembali secara otomatis saat kembali.

### ViewModel dengan penekanan duplikat

```kotlin
package com.example.scanner.ui

import androidx.lifecycle.ViewModel
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow

sealed interface ScanState {
    data object Idle : ScanState
    data class Detected(val code: String) : ScanState
    data class Error(val message: String) : ScanState
}

class ScannerViewModel : ViewModel() {

    private val _state = MutableStateFlow<ScanState>(ScanState.Idle)
    val state: StateFlow<ScanState> = _state.asStateFlow()

    private var lastCode: String? = null
    private var lastSeenAt: Long = 0L
    private val cooldownMs = 1_800L

    fun onBarcode(raw: String) {
        val code = raw.trim()
        if (code.isEmpty()) return

        val now = System.currentTimeMillis()
        val isRepeat = code == lastCode && now - lastSeenAt < cooldownMs
        lastCode = code
        lastSeenAt = now
        if (isRepeat) return

        _state.value = ScanState.Detected(code)
    }

    fun onAnalyzerFailure(error: Throwable) {
        _state.value = ScanState.Error(error.message ?: "Pemindaian gagal")
    }

    fun reset() {
        lastCode = null
        lastSeenAt = 0L
        _state.value = ScanState.Idle
    }
}
```

### Layar Compose

```kotlin
@Composable
fun ScannerScreen(
    viewModel: ScannerViewModel = viewModel(),
    onCodeScanned: (String) -> Unit,
) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current

    val cameraController = remember { CameraController(context) }
    var hasPermission by remember {
        mutableStateOf(
            ContextCompat.checkSelfPermission(context, Manifest.permission.CAMERA) ==
                PackageManager.PERMISSION_GRANTED
        )
    }
    val permissionLauncher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted -> hasPermission = granted }

    LaunchedEffect(hasPermission) {
        if (!hasPermission) permissionLauncher.launch(Manifest.permission.CAMERA)
    }

    Box(Modifier.fillMaxSize()) {
        if (hasPermission) {
            AndroidView(
                factory = { ctx ->
                    PreviewView(ctx).also { previewView ->
                        cameraController.start(lifecycleOwner, previewView, viewModel::onBarcode)
                    }
                },
                modifier = Modifier.fillMaxSize(),
            )
        } else {
            Text("Izin kamera diperlukan untuk memindai kode.")
        }

        (state as? ScanState.Detected)?.let { detected ->
            LaunchedEffect(detected.code) { onCodeScanned(detected.code) }
        }
    }

    DisposableEffect(Unit) {
        onDispose { cameraController.stop() }
    }
}
```

## Insight Penting

- Selalu tutup `ImageProxy`, dan lakukan di `addOnCompleteListener` alih-alih di callback sukses. Proxy yang bocor membuat `ImageAnalysis` macet setelah sejumlah frame, dan gejalanya tampak seperti kamera yang membeku, bukan bug logika.
- Kirim `imageInfo.rotationDegrees` ke `InputImage`. Rotasi nol yang di-hard-code adalah penyebab paling umum laporan "berjalan di ponsel saya, gagal di tablet".
- `STRATEGY_KEEP_ONLY_LATEST` ditambah executor single-thread adalah default yang tepat. Analyzer multi-thread menghabiskan baterai tanpa tambahan akurasi, karena frame duplikat tetap dibuang.
- Lakukan pembatasan duplikat di ViewModel, bukan di analyzer. Analyzer tidak boleh mengakumulasi state, jika tidak restart kamera setelah background dapat memunculkan nilai terakhir yang basi.
- Batasi `setBarcodeFormats` ke format yang memang Anda terima. Memindai semua format menambah latensi per frame, dan kecocokan format yang tidak diinginkan (misalnya kode PDF417 pada kemasan) dapat mengambil alih hasil.
- Jangan menjalankan ML Kit di main thread. Bahkan model bundled memerlukan puluhan milidetik per frame, cukup untuk membuat preview tersendat.

## Langkah Berikutnya

- Lengkapi pipeline dengan overlay kamera yang menggambar bounding box hasil deteksi, dengan skala koordinat image ke koordinat view.
- Tambahkan jalur cadangan memakai pengenalan teks on-device `androidx.mlkit` untuk nomor seri yang tercetak, bukan terkode.
- Pelajari silabus Kotlin Android performance engineering untuk profiling waktu frame dan pembuatan baseline profile.
- Baca panduan Kotlin Java interop and migration bila Anda memindahkan modul pemindai berbasis Java yang sudah ada ke Kotlin.

## Kesimpulan

Pemindai barcode yang bekerja terdiri dari empat bagian yang berkolaborasi: sesi CameraX yang mengikat preview dan analisis ke lifecycle, analyzer yang mengubah frame menjadi `InputImage` dengan rotasi benar dan selalu menutup proxy, klien ML Kit yang dibatasi pada format yang Anda butuhkan, serta ViewModel yang menekan deteksi duplikat. Selebihnya — alur izin, koordinat overlay, pemilihan format — adalah penyempurnaan di atas kerangka itu. Benahi siklus hidup resource terlebih dahulu, dan fitur ini akan cukup andal untuk dipakai staf gudang di perangkat murah dengan pencahayaan seadanya.
