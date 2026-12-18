---
title: "Membangun Aplikasi Pemutar Audio Offline dengan Media3 ExoPlayer"
description: "Tutorial praktis membangun pemutar audio Android dengan Jetpack Media3 — ExoPlayer, MediaSessionService untuk pemutaran latar belakang, MediaController, cache disk untuk mendengar offline, dan mini player Compose."
category: "mobile"
technology: "kotlin"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Membangun Aplikasi Pemutar Audio Offline dengan Media3 ExoPlayer

## Ringkasan

Tutorial ini membahas pembangunan pemutar audio lengkap untuk Android menggunakan Jetpack Media3. Anda akan membuat pemutar bergaya podcast yang melakukan streaming episode lewat HTTP, menyimpannya di cache disk untuk didengarkan offline, tetap berputar saat aplikasi berada di latar belakang atau layar mati, serta menyediakan mini player Jetpack Compose yang mengendalikan pemutaran lewat `MediaController`. Aplikasi akhir memakai arsitektur yang sama dengan aplikasi podcast dan audiobook nyata: `ExoPlayer` untuk dekode, `MediaSessionService` untuk eksekusi latar belakang, dan notifikasi serta kontrol lock screen yang dihasilkan Media3 secara otomatis.

## Target Audiens

- Pengembang Android yang sudah nyaman dengan Kotlin, Jetpack Compose, dan penggunaan dasar coroutine.
- Tingkat mahir. Diperlukan pemahaman tentang service Android, model izin Manifest, dan pengelolaan state dengan ViewModel.

## Prasyarat

- Android Studio (Ladybug atau lebih baru) dengan emulator atau perangkat bersistem API 23 ke atas.
- Proyek yang memakai Kotlin 2.x, Compose BOM, `androidx.lifecycle:lifecycle-viewmodel-compose`, dan `androidx.activity:activity-compose`.
- Pengetahuan dasar tentang foreground service dan runtime permission di Android.
- Beberapa berkas audio atau URL MP3 publik untuk pengujian (satu berkas lokal dan satu URL remote adalah kombinasi terbaik).

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menambahkan dependensi Media3 yang tepat dan mendeklarasikan service pemutaran di Manifest.
- Mengonfigurasi `ExoPlayer` dengan atribut audio media, penanganan audio focus, dan penanganan becoming noisy.
- Mengimplementasikan `MediaSessionService` yang bertahan saat activity dihancurkan dan menampilkan notifikasi media.
- Menghubungkan kode UI ke pemutaran melalui `MediaController` dan mengamati state pemutar di `ViewModel`.
- Menambahkan cache disk dengan `SimpleCache` dan `CacheDataSource` agar episode hasil streaming dapat diputar offline.
- Membangun mini player Compose yang mencerminkan dan mengendalikan sesi saat ini.

## Konteks dan Motivasi

Di Android, "sekadar memutar berkas audio" ternyata cukup rumit. Pemutar yang dimulai dari Activity akan mati saat Activity dihancurkan, audio akan bersaing dengan aplikasi lain untuk kanal keluaran kecuali audio focus diminta dengan benar, dan mencabut headset tanpa menangani broadcast noisy akan membuat musik tiba-tiba keluar dari speaker ponsel. Selain itu, pengguna mengharapkan kontrol lock screen, notifikasi media dengan seek bar, dan kemampuan tetap mendengarkan setelah berpindah aplikasi.

Media3 — penerus library ExoPlayer mandiri — menyelesaikan masalah tersebut dengan satu rangkaian API yang koheren. `ExoPlayer` menangani buffering, dekode, dan dukungan format; `MediaSession` mempublikasikan state pemutaran ke sistem; `MediaSessionService` menampung sesi di dalam service sehingga pemutaran berlanjut di latar belakang; dan `MediaController` adalah objek klien yang dipakai UI untuk berbicara dengan service tersebut. Memahami stack ini sekali akan membuka jalan untuk aplikasi podcast, pembaca audiobook, aplikasi musik, bahkan aplikasi video, karena service yang sama bisa merender ke `PlayerView`.

## Konten Inti

### Arsitektur Media3: Player, Session, Service, Controller

Media3 memisahkan pemutaran ke empat objek yang saling bekerja sama. Memahami tanggung jawab masing-masing adalah faktor terbesar untuk menghindari bug lifecycle.

| Komponen | Tanggung jawab | Berjalan di |
|----------|----------------|-------------|
| `ExoPlayer` | Mengambil, melakukan buffer, mendekode, dan merender audio | Proses `PlaybackService` |
| `MediaSession` | Mengekspos pemutar ke sistem dan ke controller | Proses `PlaybackService` |
| `MediaSessionService` | Memiliki sesi dan naik ke foreground saat memutar | Service Android |
| `MediaController` | Mengirim perintah dan menerima pembaruan state | Activity atau ViewModel |

Konsekuensi pentingnya adalah Activity tidak pernah menyentuh pemutar secara langsung. Activity membuat `MediaController` yang terikat ke service, mengirim perintah seperti play, pause, dan setMediaItems, lalu mendengarkan callback. Saat Activity dihancurkan dan dibuat ulang, service beserta `ExoPlayer`-nya tetap berjalan dan Activity baru terhubung kembali ke sesi yang sama.

### Penyiapan Gradle dan Kebutuhan Manifest

Tambahkan modul Media3 yang diperlukan. `media3-exoplayer` membawa pemutar dan extractor bawaan, `media3-session` membawa session service dan controller, sedangkan `media3-datasource` menyediakan data source yang sadar cache.

```kotlin
dependencies {
    val media3Version = "1.5.1"
    implementation("androidx.media3:media3-exoplayer:$media3Version")
    implementation("androidx.media3:media3-session:$media3Version")
    implementation("androidx.media3:media3-datasource:$media3Version")
    implementation("androidx.media3:media3-ui:$media3Version")
    implementation("androidx.navigation:navigation-compose:2.8.4")
}
```

Deklarasikan service dan izin foreground playback. Sejak Android 14, service pemutaran media wajib mendeklarasikan tipe foreground service `mediaPlayback`, dan pada Android 13 ke atas aplikasi harus meminta `POST_NOTIFICATIONS` saat runtime sebelum notifikasi media dapat muncul.

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.WAKE_LOCK" />

<application>
    <service
        android:name=".playback.PlaybackService"
        android:exported="true"
        android:foregroundServiceType="mediaPlayback">
        <intent-filter>
            <action android:name="androidx.media3.session.MediaSessionService" />
        </intent-filter>
    </service>
</application>
```

Action `androidx.media3.session.MediaSessionService` memungkinkan sistem serta pendamping Android Auto atau Wear OS menemukan dan terikat ke sesi. Menandai service `exported="true"` diperlukan untuk controller eksternal; aplikasi Anda sendiri tetap bisa terikat memakai nama komponen eksplisit.

### Media Lokal vs Stream Remote dengan Cache

Media3 memutar berkas lokal dan stream jaringan melalui API `MediaItem` yang sama. Yang berbeda adalah data source di bawahnya. Secara bawaan `DefaultDataSource` memilih sumber yang tepat dari skema URI: `file://`, `content://`, `asset://`, atau `http(s)://`. Untuk mendukung pemutaran offline atas audio hasil streaming, bungkus sumber HTTP dengan `CacheDataSource` yang didukung direktori `SimpleCache`.

Pilih kebijakan eviction dan anggaran ukuran secara sengaja. `LeastRecentlyUsedCacheEvictor` membatasi cache pada jumlah byte tertentu, yang cocok untuk perangkat mobile dengan penyimpanan terbatas. `CacheDataSource.FLAG_IGNORE_CACHE_ON_ERROR` memerintahkan Media3 kembali ke jaringan jika cache rusak atau tidak terbaca, alih-alih menggagalkan pemutaran. Karena cache dikunci berdasarkan URL, mengubah URL (misalnya menambahkan token berotasi) akan menghasilkan entri cache baru — jaga agar URL bertanda tangan tetap stabil selama satu episode.

### Antrean Pemutaran dengan MediaItem

Sebuah `MediaItem` membawa URI ditambah metadata yang ditampilkan di notifikasi dan lock screen. Selalu set `mediaId` yang stabil, karena itulah yang diterima kode controller di `onMediaItemTransition` dan yang menjadi kunci logika cache unik serta resume. Buat item dengan `MediaItem.Builder`, set `setUri`, lalu lampirkan `MediaMetadata` berisi title, artist, album title, dan URI artwork.

Untuk memulai antrean, panggil `setMediaItems(items, startIndex, startPositionMs)`, lalu `prepare()`, lalu `play()`. `prepare()` mulai melakukan buffer dan bersifat asinkron; `play()` saja tidak memulai pemutaran. Mode repeat (`REPEAT_MODE_ONE`, `REPEAT_MODE_ALL`) dan `shuffleModeEnabled` diatur pada pemutar atau controller yang sama dan bertahan selama service hidup.

### Pemutaran Latar Belakang dengan MediaSessionService

`MediaSessionService` adalah bound service yang tugasnya hanya menampung `MediaSession` dan mengembalikannya dari `onGetSession`. Saat pemutar sedang memutar, service naik ke foreground dan menampilkan notifikasi media yang dihasilkan Media3 — tombol play/pause, seek, next, dan previous tersedia secara bawaan. Saat pemutaran berhenti, service turun dari foreground sehingga Android bisa menghentikannya ketika memori menipis.

Anda tidak perlu mengimplementasikan `onStartCommand` atau membangun notifikasi secara manual. Jika ingin menyetel perilaku notifikasi, ganti notification provider bawaan pada service; jika memerlukan tata letak kustom, gunakan helper notifikasi `MediaStyle` di `media3-ui`. Override `onDestroy` dan lepaskan sesi maupun pemutar; melepas sesi lebih dulu lalu pemutar menghindari race saat callback controller menyentuh pemutar yang sudah dilepas.

### Audio Focus dan Becoming Noisy

Meminta audio focus adalah cara aplikasi memberi tahu Android bahwa ia ingin menjadi aplikasi yang mengeluarkan suara. Memberikan `true` sebagai argumen kedua `ExoPlayer.Builder.setAudioAttributes(attributes, handleAudioFocus = true)` membuat Media3 meminta dan melepas focus di sekitar play dan pause, menjeda saat panggilan telepon masuk, serta melakukan duck atau pause terhadap pemutar lain sesuai kontrak focus. Setel content type ke `C.AUDIO_CONTENT_TYPE_MUSIC` atau `C.AUDIO_CONTENT_TYPE_SPEECH` sesuai konten agar sistem menerapkan aturan ducking yang tepat.

`setHandleAudioBecomingNoisy(true)` mendaftarkan receiver untuk broadcast becoming noisy, yang terkirim saat headset dicabut atau perangkat Bluetooth terputus. Tanpa itu, pemutaran langsung berlanjut melalui speaker ponsel. Kedua flag builder ini menggantikan cukup banyak kode defensif yang dulu harus ditulis manual oleh pemutar lama.

## Contoh Kode

### Mendefinisikan Repository Playlist

Buat repository kecil yang menghasilkan `MediaItem` dari berkas lokal bawaan dan dari URL remote, sehingga Anda dapat membandingkan perilaku offline dan stream ber-cache secara berdampingan.

```kotlin
package com.example.audioplayer.data

import android.content.Context
import android.net.Uri
import androidx.media3.common.MediaItem
import androidx.media3.common.MediaMetadata
import java.io.File

object EpisodeRepository {

    fun episodes(context: Context): List<MediaItem> {
        val localFile = File(context.filesDir, "audio/ep-100.mp3")
        val localUri: Uri = if (localFile.exists()) Uri.fromFile(localFile) else Uri.EMPTY

        return listOf(
            MediaItem.Builder()
                .setMediaId("ep-100")
                .setUri(localUri)
                .setMediaMetadata(
                    MediaMetadata.Builder()
                        .setTitle("Episode 100 — Bundled Sample")
                        .setArtist("Reinvy Radio")
                        .setAlbumTitle("Season 4")
                        .build()
                )
                .build(),
            MediaItem.Builder()
                .setMediaId("ep-101")
                .setUri("https://cdn.example.com/podcast/ep-101.mp3")
                .setMediaMetadata(
                    MediaMetadata.Builder()
                        .setTitle("Episode 101 — Offline First")
                        .setArtist("Reinvy Radio")
                        .setAlbumTitle("Season 4")
                        .setArtworkUri(Uri.parse("https://cdn.example.com/art/ep-101.jpg"))
                        .build()
                )
                .build()
        )
    }
}
```

Entri lokal dilewati pada perangkat yang tidak memiliki berkasnya, tetapi entri remote selalu memakai URL stabil sehingga cache dapat digunakan kembali antar sesi.

### Mengimplementasikan Service Pemutaran

Service memiliki pemutar, sesi, dan cache. Perhatikan anotasi yang diperlukan karena kelas cache masih ditandai tidak stabil pada permukaan API Media3.

```kotlin
package com.example.audioplayer.playback

import android.app.PendingIntent
import android.content.Context
import androidx.annotation.OptIn
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.util.UnstableApi
import androidx.media3.database.StandaloneDatabaseProvider
import androidx.media3.datasource.DefaultHttpDataSource
import androidx.media3.datasource.cache.CacheDataSource
import androidx.media3.datasource.cache.LeastRecentlyUsedCacheEvictor
import androidx.media3.datasource.cache.SimpleCache
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.exoplayer.source.DefaultMediaSourceFactory
import androidx.media3.session.MediaSession
import androidx.media3.session.MediaSessionService
import java.io.File

class PlaybackService : MediaSessionService() {

    private var mediaSession: MediaSession? = null
    private var cache: SimpleCache? = null

    @OptIn(UnstableApi::class)
    override fun onCreate() {
        super.onCreate()

        val simpleCache = SimpleCache(
            File(cacheDir, "media-cache"),
            LeastRecentlyUsedCacheEvictor(256L * 1024 * 1024),
            StandaloneDatabaseProvider(this)
        )
        cache = simpleCache

        val dataSourceFactory = createCachedDataSourceFactory(this, simpleCache)

        val player = ExoPlayer.Builder(this)
            .setMediaSourceFactory(DefaultMediaSourceFactory(dataSourceFactory))
            .setAudioAttributes(
                AudioAttributes.Builder()
                    .setContentType(C.AUDIO_CONTENT_TYPE_MUSIC)
                    .setUsage(C.USAGE_MEDIA)
                    .build(),
                /* handleAudioFocus = */ true
            )
            .setHandleAudioBecomingNoisy(true)
            .build()

        mediaSession = MediaSession.Builder(this, player)
            .setSessionActivity(launchIntent())
            .build()
    }

    private fun launchIntent(): PendingIntent? {
        val intent = packageManager.getLaunchIntentForPackage(packageName) ?: return null
        return PendingIntent.getActivity(
            this,
            0,
            intent,
            PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
        )
    }

    override fun onGetSession(controllerInfo: MediaSession.ControllerInfo): MediaSession? = mediaSession

    override fun onDestroy() {
        mediaSession?.let { session ->
            session.player.release()
            session.release()
        }
        mediaSession = null
        cache?.release()
        cache = null
        super.onDestroy()
    }
}
```

`setSessionActivity` adalah intent yang diluncurkan sistem saat pengguna mengetuk artwork notifikasi media, sehingga intent tersebut harus membuka Activity yang menampung UI pemutar Anda.

### Menyambungkan Data Source Ber-cache

Helper ini menyusun sumber bawaan dengan lapisan cache dan sumber HTTP dengan timeout eksplisit. Letakkan di berkas terpisah agar service tetap mudah dibaca.

```kotlin
package com.example.audioplayer.playback

import android.content.Context
import androidx.annotation.OptIn
import androidx.media3.common.util.UnstableApi
import androidx.media3.datasource.DataSource
import androidx.media3.datasource.DefaultDataSource
import androidx.media3.datasource.DefaultHttpDataSource
import androidx.media3.datasource.cache.CacheDataSource
import androidx.media3.datasource.cache.SimpleCache

@OptIn(UnstableApi::class)
fun createCachedDataSourceFactory(
    context: Context,
    cache: SimpleCache
): DataSource.Factory {
    val upstream = DefaultHttpDataSource.Factory()
        .setConnectTimeoutMs(15_000)
        .setReadTimeoutMs(15_000)
        .setAllowCrossProtocolRedirects(true)

    return DefaultDataSource.Factory(
        context,
        CacheDataSource.Factory()
            .setCache(cache)
            .setUpstreamDataSourceFactory(upstream)
            .setFlags(CacheDataSource.FLAG_IGNORE_CACHE_ON_ERROR)
    )
}
```

Membungkus cache di dalam `DefaultDataSource.Factory` membuat URI lokal `file://` dan `content://` tetap bekerja tanpa perubahan, sementara permintaan HTTP remote melewati cache terlebih dahulu.

### Menghubungkan MediaController dari Compose

ViewModel membangun `MediaController` secara asinkron, berlangganan event pemutar, dan mengekspos `StateFlow` yang dapat dikoleksi Compose. Karena controller hidup di ViewModel, ia bertahan melewati perubahan konfigurasi dan terhubung kembali setelah proses dibuat ulang.

```kotlin
package com.example.audioplayer.ui

import android.app.Application
import android.content.ComponentName
import androidx.lifecycle.AndroidViewModel
import androidx.media3.common.MediaItem
import androidx.media3.common.Player
import androidx.media3.session.MediaController
import androidx.media3.session.SessionToken
import com.example.audioplayer.playback.PlaybackService
import com.google.common.util.concurrent.ListenableFuture
import com.google.common.util.concurrent.MoreExecutors
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update

class PlayerViewModel(application: Application) : AndroidViewModel(application) {

    data class UiState(
        val connected: Boolean = false,
        val isPlaying: Boolean = false,
        val title: String = "",
        val artist: String = "",
        val durationMs: Long = 0L
    )

    private val _state = MutableStateFlow(UiState())
    val state: StateFlow<UiState> = _state.asStateFlow()

    private val controllerFuture: ListenableFuture<MediaController>
    private var pendingItems: List<MediaItem>? = null

    init {
        val token = SessionToken(
            application,
            ComponentName(application, PlaybackService::class.java)
        )
        controllerFuture = MediaController.Builder(application, token).buildAsync()
        controllerFuture.addListener(
            { onControllerReady(controllerFuture.get()) },
            MoreExecutors.directExecutor()
        )
    }

    private fun onControllerReady(controller: MediaController) {
        controller.addListener(object : Player.Listener {
            override fun onPlaybackStateChanged(playbackState: Int) {
                _state.update { it.copy(connected = true) }
            }

            override fun onIsPlayingChanged(isPlaying: Boolean) {
                _state.update { it.copy(isPlaying = isPlaying) }
            }

            override fun onMediaItemTransition(mediaItem: MediaItem?, reason: Int) {
                _state.update {
                    it.copy(
                        title = mediaItem?.mediaMetadata?.title?.toString().orEmpty(),
                        artist = mediaItem?.mediaMetadata?.artist?.toString().orEmpty(),
                        durationMs = controller.duration.coerceAtLeast(0L)
                    )
                }
            }
        })

        pendingItems?.let { items ->
            pendingItems = null
            controller.setMediaItems(items, 0, 0L)
        }
    }

    fun play(items: List<MediaItem>, startIndex: Int = 0) {
        if (!controllerFuture.isDone) {
            pendingItems = items
            return
        }
        controllerFuture.get().apply {
            setMediaItems(items, startIndex, 0L)
            prepare()
            play()
        }
    }

    fun togglePlayPause() {
        val controller = controllerFuture.get()
        if (controller.isPlaying) controller.pause() else controller.play()
    }

    override fun onCleared() {
        MediaController.releaseFuture(controllerFuture)
        super.onCleared()
    }
}
```

Memanggil `releaseFuture` di `onCleared` memutus controller setelah ViewModel selesai, sementara service tetap memutar sampai pengguna atau sistem menghentikannya.

### Merender Mini Player

Layar mengoleksi state flow dan merender bar berisi judul, artis, dan tombol play/pause. Pemutaran dimulai sekali saat layar pertama kali dikomposisikan.

```kotlin
package com.example.audioplayer.ui

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Pause
import androidx.compose.material.icons.filled.PlayArrow
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.audioplayer.data.EpisodeRepository

@Composable
fun PlayerScreen(viewModel: PlayerViewModel = viewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    val context = LocalContext.current
    val episodes = remember { EpisodeRepository.episodes(context) }

    LaunchedEffect(Unit) {
        viewModel.play(episodes)
    }

    Column(modifier = Modifier.padding(16.dp)) {
        MiniPlayer(state = state, onTogglePlay = viewModel::togglePlayPause)
    }
}

@Composable
fun MiniPlayer(
    state: PlayerViewModel.UiState,
    onTogglePlay: () -> Unit
) {
    Row(
        modifier = Modifier.fillMaxWidth(),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Column(modifier = Modifier.weight(1f)) {
            Text(
                text = state.title.ifBlank { "Nothing playing" },
                style = MaterialTheme.typography.bodyLarge,
                maxLines = 1
            )
            Text(
                text = state.artist.ifBlank { "Reinvy Radio" },
                style = MaterialTheme.typography.labelSmall,
                maxLines = 1
            )
        }
        IconButton(onClick = onTogglePlay) {
            Icon(
                imageVector = if (state.isPlaying) Icons.Filled.Pause else Icons.Filled.PlayArrow,
                contentDescription = if (state.isPlaying) "Pause" else "Play"
            )
        }
    }
}
```

Ikon `Icons.Filled.Pause` berasal dari `material-icons-extended`; tambahkan dependensi itu atau ganti dengan tombol teks bila ingin menjaga daftar dependensi tetap ringkas.

## Insight Penting

- Simpan pemutar di service, bukan di Activity. `MediaController` murah untuk dihubungkan kembali, sedangkan `ExoPlayer` yang terikat Activity akan bocor atau mati bersamanya.
- Lepaskan sesi sebelum pemutar di `onDestroy`. Controller masih bisa mengirim callback saat teardown, dan pemutar yang sudah dilepas akan melempar exception pada panggilan tersebut.
- `SimpleCache` dikunci berdasarkan URL. URL bertanda tangan yang berotasi tiap beberapa menit akan mematikan cache offline — tanda tangani URL episode dengan masa berlaku panjang atau lakukan cache berdasarkan ID stabil lewat `DataSource` kustom.
- Batasi cache dengan evictor yang ukurannya sesuai anggaran penyimpanan nyata. Anggaran 256 MB menampung sekitar enam jam audio 96 kbps dan aman untuk perangkat berpenyimpanan kecil.
- Minta audio focus dan tangani becoming noisy meskipun aplikasi Anda sederhana. Tanpa penanganan focus, panggilan telepon tidak akan menjeda stream Anda; tanpa penanganan noisy, pemutaran melonjak ke speaker saat headset dicabut.
- Pada Android 13 ke atas, minta `POST_NOTIFICATIONS` sebelum memulai pemutaran, jika tidak notifikasi media akan disembunyikan diam-diam padahal service tetap berjalan.
- String action service di Manifest bersifat wajib untuk controller eksternal seperti Android Auto dan Wear OS. Salah ketik di sana menghasilkan aplikasi yang bekerja lokal tetapi tidak terlihat oleh sistem.

## Langkah Berikutnya

- Tambahkan pemutar layar penuh dengan seek bar, daftar antrean, dan swipe-to-dismiss memakai `media3-ui` atau tata letak Compose kustom yang terikat ke controller yang sama.
- Simpan posisi pemutaran per `mediaId` dan kirimkan sebagai `startPositionMs` ke `setMediaItems` agar episode dilanjutkan dari tempat pendengar berhenti.
- Pelajari `MediaLibraryService` untuk mengekspos katalog Anda ke Android Auto dan Wear OS.
- Gabungkan pemutar ini dengan panduan coroutines dan Flow Kotlin di repositori untuk antrean unduhan, serta dengan silabus Kotlin Android testing and quality engineering untuk pengujian pemutaran berinstrumen.
- Baca silabus Kotlin Android performance engineering untuk penyetelan waktu startup dan anggaran memori di sekitar media session.

## Kesimpulan

Anda telah membangun pemutar audio yang bertahan saat aplikasi ke latar belakang, menghormati audio focus, melakukan cache episode hasil streaming untuk didengarkan offline, dan mengekspos UI Compose melalui `MediaController`. Pola intinya — service yang memiliki pemutar dan sesi, plus controller ringan untuk setiap permukaan UI — langsung bisa diskalakan ke aplikasi video, karena Media3 merender lewat `PlayerView` tanpa mengubah lapisan sesi. Dari sini, tambahan paling bernilai adalah penyimpanan posisi resume dan layar antrean yang layak; keduanya dibangun langsung di atas `MediaController` yang sudah Anda sambungkan.
