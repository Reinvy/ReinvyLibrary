---
title: "Silabus Rekayasa Reaktivitas dan Compiler Vue.js"
description: "Kurikulum lanjutan 8 minggu tentang internal Vue 3: sistem reaktivitas berbasis Proxy, semantik scheduler dan computed, pipeline compiler template beserta macro-nya, algoritma patching vnode dan block tree, custom renderer untuk target non-DOM, serta debugging performa reaktivitas — ditutup dengan proyek akhir yang digerakkan oleh compiler."
category: "frontend"
technology: "vuejs"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Rekayasa Reaktivitas dan Compiler Vue.js

## Ringkasan

Sebagian besar materi Vue.js mengajarkan framework ini sebagai permukaan API: tulis komponen, daftarkan store, mount aplikasi. Silabus 8 minggu ini masuk ke lapisan di bawahnya. Peserta membaca dan memperluas mesin yang sebenarnya bekerja — handler `Proxy` yang melacak dependensi, scheduler effect yang menentukan kapan `computed`, `watch`, dan re-render komponen dijalankan, compiler yang mengubah template menjadi render function beserta patch flag, serta lapisan vnode yang menerjemahkan render function tersebut menjadi operasi DOM.

Kursus ini dirancang untuk pengembang yang sudah mengirim aplikasi Vue ke produksi dan kini perlu menjelaskan mengapa sebuah komponen melakukan re-render, mengapa watcher menyala dua kali, mengapa sebuah custom directive lambat, atau bagaimana mengompilasi komponen Vue untuk target yang bukan DOM browser. Setiap minggu memasangkan bacaan internal dengan latihan nyata memakai paket asli `@vue/reactivity` dan `@vue/compiler-dom`, sehingga konsep diverifikasi lewat kode, bukan diterima begitu saja. Empat minggu terakhir mengubah pemahaman tersebut menjadi keluaran rekayasa: transform compiler kustom, renderer kustom, metodologi profiling, dan plugin internal yang benar-benar dirilis.

Prasyarat bersifat wajib: nyaman dengan Composition API, generik TypeScript, konfigurasi build Vite, dan terbiasa membaca source code lintas banyak berkas. Ini kursus internal, bukan pengantar.

## Kurikulum

### Minggu 1: Sistem Reaktivitas dari Prinsip Dasar
- Mengapa Vue 3 mengganti `Object.defineProperty` dengan `Proxy`: intersepsi penambahan, penghapusan, dan akses indeks
- Graf dependensi: `targetMap`, kumpulan `dep`, dan pointer `activeEffect`
- `effect()` dan `ReactiveEffect`: siklus hidup `run()`, `stop()`, dan `cleanup`
- `track()` dan `trigger()` — membaca implementasi aslinya dan memetakan setiap cabang ke skenario nyata
- `reactive()`, `readonly()`, `shallowReactive()`, dan `markRaw()`: trap apa yang dipasang masing-masing varian
- `ref` sebagai objek pembungkus, akses `.value`, dan mengapa ref bertahan saat didestrukturisasi sedangkan objek reactive tidak
- **Latihan**: Menulis ulang `reactive`, `effect`, dan `computed` dalam sekitar 150 baris berdasarkan desain yang dipublikasikan, lalu menukar implementasi tersebut ke aplikasi Vue kecil melalui test harness dan mendokumentasikan setiap perbedaan perilaku

### Minggu 2: Nilai Computed dan Semantik Scheduler
- Internal `computed`: evaluasi lazy, dirty flag, dan kumpulan dependensi yang di-cache
- Computed berantai dan bagaimana rantai panjang runtuh menjadi satu evaluasi
- Antrean job: `queueJob`, `queuePreFlushCb`, `queuePostFlushCb`, dan deduplikasi job
- Waktu flush: `pre`, `post`, dan `sync` — artinya bagi ketersediaan DOM dan bagi komponen bersaudara
- `watch` versus `watchEffect`: perbedaan penangkapan dependensi, penelusuran mendalam, dan callback pembersihan
- Menghentikan pekerjaan: `effectScope`, `onScopeDispose`, dan kebocoran yang terjadi saat watcher hidup lebih lama dari komponennya
- **Latihan**: Mereproduksi tiga bug nyata — watcher yang membaca DOM basi, computed yang tidak pernah dievaluasi ulang, dan kebocoran watcher antar perpindahan rute — lalu memperbaiki masing-masing dengan penalaran posisi scheduler, bukan dengan menambahkan `nextTick`

### Minggu 3: Pipeline Kompilasi Template
- Empat tahap: parse, transform, codegen, dan penyambungan source map
- Internal parser: tokenizer, tipe node AST, parsing atribut dan direktif, pemulihan dari error
- Plugin transform: `transformElement`, `transformText`, `transformIf`, `transformFor`, dan cara keduanya dikomposisikan
- Block tree dan `dynamicChildren`: bagaimana compiler memperkecil area diffing saat runtime
- Patch flag dan konstanta `PatchFlags`: apa yang boleh dilewati runtime karena setiap flag
- `compiler-core` versus `compiler-dom`: transform mana milik paket mana dan alasannya
- **Latihan**: Mengompilasi komponen dengan `@vue/compiler-dom`, membaca render function hasilnya baris per baris, menganotasi setiap patch flag, lalu menulis render function ekuivalen secara manual dan membuktikan paritas keluarannya lewat snapshot test

### Minggu 4: Compiler Macro dan Transform Kustom
- Kompilasi `<script setup>`: `compileScript`, metadata binding, dan mode template inline
- Macro waktu kompilasi: `defineProps`, `defineEmits`, `defineModel`, dan `defineOptions` — apa yang dihapus dan apa yang dihasilkan
- Destrukturisasi props dan bagaimana compiler menulis ulang referensi reaktifnya
- Menulis plugin transform kustom: visitor node, `createTransformContext`, dan urutan hook
- Memancarkan diagnostik: warning, error, dan pesan yang menyertakan lokasi sumber
- Merilis plugin compiler sebagai plugin Vite, termasuk kebenaran source map
- **Latihan**: Membuat transform compiler yang menghapus atribut `data-test` pada build produksi dan meng-inline flag `import.meta.env` saat kompilasi, dengan source map yang diverifikasi di devtools browser

### Minggu 5: Lapisan Vnode dan Algoritma Patch
- Anatomi VNode: `type`, `shapeFlag`, `patchFlag`, `dynamicProps`, dan encoding children
- Mount dan patch: `processElement`, `mountElement`, `patchElement`, dan loop diffing props
- Diffing children ber-key: optimasi longest increasing subsequence dan kapan optimasi itu merosot
- Patching `dynamicChildren` dan jalur cepat untuk komponen block tree
- `Fragment`, `Teleport`, `Suspense`, dan `KeepAlive` sebagai kasus khusus algoritma patch
- Static hoisting, `cacheHandlers`, dan bagaimana caching event handler menekan alokasi
- **Latihan**: Menginstrumentasi `patchElement` untuk mencatat setiap node yang di-patch pada list bersarang, lalu merestrukturisasi komponen sehingga catatan mengecil tanpa mengubah keluaran render — kumpulkan jumlah node sebelum dan sesudah

### Minggu 6: Custom Renderer dan Target Non-DOM
- Kontrak `createRenderer`: antarmuka operasi host, tipe node, dan semantik penyisipan
- Mengimplementasikan operasi host untuk target canvas atau scene graph 2D
- Menangani text node, fragment, dan event pada host yang tidak punya sistem event DOM
- Reaktivitas di luar komponen: `effectScope` untuk runtime non-komponen
- Vue Vapor mode: apa yang berubah saat lapisan vnode dikompilasi habis, dan apa yang tidak berubah
- Pertukaran dengan alternatif: kode canvas imperatif, kompilasi SFC ke web component, dan rendering khusus SSR
- **Latihan**: Membangun aplikasi Todo yang berjalan dan dirender ke canvas HTML melalui `createRenderer`, termasuk penanganan fokus keyboard dan jalur resize, lalu menulis perbandingan satu halaman terhadap implementasi DOM

### Minggu 7: Performa Reaktivitas dan Debugging Memori
- Profiling render dengan timeline Vue devtools dan `vite-plugin-vue-devtools`
- Mendiagnosis over-rendering: dependensi berisik, batas `shallowRef`, dan pembungkusan `readonly` yang terlalu dini
- Kebocoran memori dalam praktik: effect yang tertahan, DOM terlepas dari `Teleport`, dan cache tanpa batas di composable
- Internal hidrasi: deteksi mismatch, `data-server-rendered`, dan mengapa bug hidrasi muncul sebagai re-render senyap
- Mengukur alih-alih menebak: harness benchmark yang dapat diulang dengan warm-up dan pelaporan variansi
- Instrumentasi yang aman dirilis: penghitung khusus dev di balik `import.meta.env.DEV`
- **Latihan**: Mengambil komponen tabel yang sengaja dibuat lambat, membuat profil, mengidentifikasi tiga jalur reaktif paling mahal, memperbaikinya, lalu melaporkan waktu frame sebelum dan sesudah dengan skrip benchmark yang dapat direproduksi

### Minggu 8: Tooling Compiler, Integrasi Devtools, dan Awal Proyek Akhir
- Pipeline diagnostik compiler: menampilkan warning transform kustom di output `vite` dan di editor
- Vue language tools: bagaimana `vue-tsc` dan language server mengonsumsi binding hasil kompilasi
- Menulis plugin devtools: state inspector kustom, event timeline, dan hook
- Stabilitas API: paket internal mana yang aman dijadikan dependensi dan cara mengunci versinya
- Pengemasan dan rilis plugin internal: types, dual build ESM/CJS, dan disiplin changelog
- **Pekerjaan Proyek Akhir**: Membekukan cakupan proyek akhir, menyatukan transform compiler dan custom renderer dalam satu repositori, dan menerbitkan ADR yang membenarkan setiap ketergantungan pada API internal

## Proyek Akhir

Peserta membangun **runtime laporan reaktif yang digerakkan compiler** — satu repositori berisi tiga hasil yang terintegrasi:

- **Transform compiler**: plugin `@vue/compiler-dom` kustom yang menulis ulang elemen deklaratif `<report>` menjadi pemanggilan render function, memancarkan diagnostik untuk kombinasi atribut yang tidak valid, dan mempertahankan source map pada build produksi
- **Custom renderer**: implementasi `createRenderer` yang menargetkan permukaan chart SVG atau canvas, dengan navigasi fokus dan keyboard yang berfungsi di dalam pohon hasil render
- **Lapisan data reaktif**: store yang dibangun di atas primitif `@vue/reactivity` mentah (tanpa komponen) dengan langganan yang dikelola `effectScope`, pembuangan eksplisit saat teardown, dan graf dependensi yang terdokumentasi
- **Laporan performa**: benchmark yang dapat diulang yang membandingkan custom renderer dengan implementasi DOM ekuivalen, mencakup waktu mount, waktu update pada dataset 1.000 baris, dan memori yang tertahan setelah teardown
- **Dokumentasi**: satu ADR per ketergantungan API internal, README plugin compiler berisi catatan migrasi, serta penjelasan tertulis untuk setiap patch flag yang dipakai render function hasil kompilasi
- **Pengujian**: unit test untuk kasus tepi lapisan reaktivitas (key yang dihapus, penetapan indeks array, scope bersarang), snapshot test untuk keluaran kompilasi, dan integration test yang me-mount custom renderer secara headless

## Kriteria Penilaian

- **Tugas Mingguan (30%)**: Dinilai berdasarkan kedalaman penalaran internal — latihan yang berjalan tetapi tidak bisa menjelaskan alasannya mendapat nilai rendah. Perilaku benar dengan justifikasi scheduler yang salah dianggap gagal.
- **Proyek Akhir (50%)**: Dievaluasi atas kebenaran transform compiler (termasuk source map), kelengkapan renderer terhadap kontrak host, tidak adanya kebocoran effect pada siklus mount/teardown berulang, kekakuan benchmark (warm-up, variansi, skrip yang dapat direproduksi), dan kualitas dokumentasi ADR.
- **Code Review dan Diskusi Internal (20%)**: Peserta meninjau keluaran kompilasi dan jejak render satu sama lain, menyerahkan kritik tertulis atas satu berkas sumber Vue upstream setiap dua minggu, dan mempertahankan keputusan desain dalam walkthrough yang direkam.

## Referensi

- [Reaktivitas Vue.js Secara Mendalam](https://vuejs.org/guide/extras/reactivity-in-depth.html)
- [Mekanisme Rendering Vue.js](https://vuejs.org/guide/extras/rendering-mechanism.html)
- [Repositori Sumber Vue.js](https://github.com/vuejs/core)
- [Paket @vue/reactivity](https://www.npmjs.com/package/@vue/reactivity)
- [Dokumentasi @vue/compiler-dom](https://www.npmjs.com/package/@vue/compiler-dom)
- [Vue Compiler Explorer (playground)](https://play.vuejs.org/)
- [RFC Vue Vapor Mode](https://github.com/vuejs/rfcs)
- [API Plugin Vite](https://vite.dev/guide/api-plugin.html)
- [API Plugin Vue Devtools](https://devtools.vuejs.org/plugin/plugins-guide.html)
- [Membangun Custom Renderer (panduan Vue 3)](https://vuejs.org/api/custom-renderer.html)
- [Panduan Performa Vue.js](https://vuejs.org/guide/best-practices/performance.html)
