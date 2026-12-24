---
title: "Memanggil Library Native dengan Bun FFI"
description: "Tutorial berbasis proyek tentang memanggil kode native dari Bun memakai bun:ffi — memuat shared library pra-kompilasi lewat dlopen, mengompilasi C saat runtime dengan cc(), memetakan deskriptor FFIType, mengoper struct melalui out-param, menyiarkan progres lewat JSCallback, serta menjaga boundary tetap terukur, teruji, dan sadar-crash."
category: "backend"
technology: "bun"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Memanggil Library Native dengan Bun FFI

## Ringkasan

Dalam tutorial berbasis proyek ini Anda akan membangun **nativekit**, sebuah layanan pemindai byte yang loop panasnya hidup di bahasa C. Anda menulis sendiri kode C-nya, lalu mengikatnya dengan dua cara berbeda — dikompilasi saat runtime memakai `cc()` dan dikompilasi lebih dulu menjadi shared library yang dibuka lewat `dlopen()` — di balik satu API TypeScript. Tutorial ini berfokus pada bagian yang paling sering menggigit: deskriptor FFIType, nilai 64-bit yang datang sebagai BigInt, string berterminasi null, struct yang hanya bisa berjalan lewat out-param, callback JavaScript yang dipanggil dari C, dan fakta bahwa pointer yang salah mematikan proses alih-alih melempar exception. Proyek akhir menyajikan statistik byte, baris, kemunculan, dan CRC-32 lewat `Bun.serve()` serta dilengkapi pengujian yang mengikat tata letak memori C ke pembaca TypeScript.

## Target Audiens

- Backend dan systems developer yang perlu memakai ulang library C, library statis Rust atau Zig, atau loop panas yang tidak bisa ditangani JavaScript murni.
- Developer Bun yang ingin memahami apa yang dilakukan `bun:ffi` di level ABI dan di mana batas kemampuannya.
- Engineer yang nyaman dengan pointer, `size_t`, dan manajemen memori manual di C — ini bukan pengantar bahasa C.

## Prasyarat

- Bun terpasang (`bun --version`) dengan `bun:ffi` tersedia, plus `clang` atau `gcc` untuk bagian `dlopen()`.
- Pengetahuan C yang memadai: aritmetika pointer, buffer `uint8_t *`, `sizeof`, dan kesadaran bahwa pemanggil memiliki panjang buffer.
- Kefasihan TypeScript dengan `ArrayBuffer`, `TypedArray`, dan `DataView`.
- Kebiasaan memakai `bun test` dan skeptisisme yang sehat terhadap benchmark.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan apa yang diekspos `bun:ffi` dan memutuskan kapan addon Node-API jadi pilihan lebih baik.
- Memuat shared library pra-kompilasi dengan `dlopen()` dan mendeklarasikan setiap simbol secara eksplisit.
- Mengompilasi C saat runtime dengan `cc()` dan menjelaskan trade-off yang didapat.
- Menerjemahkan signature C menjadi deskriptor `FFIType`, termasuk tipe mana yang menjadi BigInt.
- Mengirim string JavaScript ke C dan membaca string C kembali tanpa membuat referensi menggantung.
- Mengoper struct C lewat out-param dan membaca field-nya pada offset byte yang benar.
- Menyerahkan fungsi JavaScript ke C dengan `JSCallback` dan membebaskannya setelah pemanggilan selesai.
- Mengukur biaya per panggilan di boundary dan memindahkan pekerjaan native yang memblokir keluar dari event loop.

## Konteks dan Motivasi

Hampir semua library yang layak dipanggil memakai ABI C: codec kompresi, resizer gambar, SQLite, primitif kriptografi, parser protokol. Loop byte yang ketat dengan model biaya yang bisa diprediksi adalah hal yang tidak bisa diekspresikan mesin JavaScript, jadi boundary ini bukan rasa ingin tahu — ini pintu darurat yang dibutuhkan setiap runtime backend serius.

Jawaban Node adalah addon Node-API: satu berkas C++, satu langkah kompilasi, build ulang setiap kali ABI bergerak, dan boilerplate ekstraksi argumen serta reference counting. `bun:ffi` menghapus lapisan tengah itu. JavaScriptCore mengimplementasikan `dlopen`, `linkSymbols`, `CFunction`, dan `JSCallback` secara native, konversi argumen dan boxing hasil terjadi di dalam engine, dan call site yang panas dikompilasi turun lewat tier JIT DFG dan FTL menjadi panggilan native langsung. Benchmark Bun sendiri menempatkan jalur ini sekitar dua hingga enam kali lebih cepat daripada jalur FFI Node.

Kecepatan itu datang dengan catatan eksplisit: `bun:ffi` berstatus **eksperimental**, dengan bug yang sudah diketahui, dan dokumentasi Bun sendiri menyarankan agar tidak mengandalkannya di produksi — dokumentasi merekomendasikan modul Node-API sebagai cara paling stabil menjangkau kode native. Model mental yang berguna: FFI adalah alat tajam dan cepat untuk tool internal, pipeline batch, dan fungsi daun yang kritis performa dan bisa Anda uji ketat; Node-API adalah kontrak tahan lama ketika modul native menjadi API yang diandalkan orang lain. Tutorial ini mengajarkan alat tajamnya dan memperlakukan tepi-tepinya sebagai materi kelas satu.

Jalur bahagia — memanggil `add(1, 2)` — hanya lima baris. Pekerjaannya ada di boundary: string yang bukan string, struct yang tidak bisa dikembalikan by value, integer 64-bit yang berubah menjadi BigInt, callback yang harus dibebaskan, dan pointer yang mengubah bug menjadi segmentation fault alih-alih exception. Di situlah tutorial ini menghabiskan waktunya.

## Konten Inti

### Apa yang sebenarnya diekspos bun:ffi

Modulnya cukup kecil untuk dihafal:

- `dlopen(name, symbols)` — memuat shared library yang sudah ada (`.so`, `.dylib`, `.dll`) dan menyelesaikan setiap simbol bernama dengan `dlsym`. Mengembalikan objek dengan `symbols` dan `close()`.
- `cc(options)` — mengompilasi sumber ISO C11 dengan TinyCC yang tertanam di Bun saat runtime, menautkannya ke proses, dan mengembalikan bentuk `symbols` plus `close()` yang sama.
- `linkSymbols(symbols)` — membangun objek library dari function pointer yang sudah Anda pegang, tanpa pencarian nama.
- `CFunction` — membungkus satu function pointer mentah menjadi fungsi JavaScript yang bisa dipanggil.
- `JSCallback` — membungkus fungsi JavaScript agar bisa dikirim ke C sebagai function pointer.
- `CString` — membaca string C UTF-8 pada sebuah pointer menjadi string JavaScript, opsional dibatasi panjang byte.
- `ptr`, `read`, `toArrayBuffer`, `toBuffer` — ekstraksi pointer dan pembacaan memori.
- `suffix`, `FFIType` — ekstensi library per platform dan enum tipe.

Dua aturan desain mengikuti daftar itu. Pertama, tidak ada refleksi: setiap simbol yang Anda mau harus dideklarasikan, dan kuncinya harus nama simbol C yang persis. Kedua, tidak ada yang dikelola: Bun mengonversi nilai di boundary panggilan tetapi tidak pernah mengalokasikan atau membebaskan buffer Anda.

### Memuat library pra-kompilasi dengan dlopen

`dlopen()` menerima nama library atau path berkas, plus kamus deskriptor simbol. Nama library boleh nama polos yang diselesaikan loader OS (`"libz"`, `"sqlite3"`) atau path eksplisit seperti `./libfastscan.so`. Karena ekstensinya berbeda per platform, modul mengekspor `suffix`, yang bernilai `"so"`, `"dylib"`, atau `"dll"` sesuai sistem Anda.

Setiap simbol butuh deskriptornya sendiri — tidak ada nilai default untuk argumen, dan entri yang hilang berarti simbol itu tidak ada di `symbols`. Tipe bisa ditulis sebagai anggota enum `FFIType` atau string biasa, dan bentuk string adalah yang paling banyak dipakai karena terbaca seperti prototipe C.

Uji asap singkat terhadap library C sistem menunjukkan seluruh bentuknya, termasuk dua detail penting: nilai balik `usize` datang sebagai BigInt, dan argumen `cstring` menerima string JavaScript secara langsung.

```typescript
import { dlopen, suffix } from "bun:ffi";

const libc = dlopen(suffix === "dylib" ? "libSystem.B.dylib" : "libc.so.6", {
  strlen: { args: ["cstring"], returns: "usize" },
});

console.log(libc.symbols.strlen("hello")); // 5n — BigInt, bukan number
libc.close();
```

Jika simbol tidak ada atau library gagal dimuat, `dlopen()` melempar error. `close()` melepaskan handle; memanggil simbol setelah `close()` adalah undefined behavior, jadi perlakukan handle sebagai scoped per-request atau per-modul dan jangan menyimpan handle beserta referensi fungsi melewati masa hidupnya tanpa alasan.

### Mengompilasi C saat runtime dengan cc()

`cc()` mengompilasi sumber C11 dengan TinyCC dan menautkannya ke proses yang sedang berjalan, artinya Anda bisa mengirim proyek tanpa langkah build sama sekali: ubah berkas C, jalankan ulang `bun run`, dan kode barunya langsung aktif. Sumbernya bisa berupa string path, `BunFile`, atau URL — dalam proyek yang di-bundle, bentuk idiomatisnya adalah import dengan atribut `file`, yang memberi tahu Bun agar memperlakukan berkas sebagai aset alih-alih mencoba mem-parse C sebagai JavaScript:

```typescript
import source from "../fastscan.c" with { type: "file" };
```

Flag kompilator bawaannya adalah `-std=c11 -Wl,--export-all-symbols -g -O2`. Opsi `library` memetakan ke `-l` dan menautkan library sistem (`library: ["sqlite3"]`), `flags` meneruskan flag kompilator mentah (direktori include dan framework), dan `define` menyuntikkan definisi preprosesor seperti `NDEBUG`.

Tiga trade-off menentukan kapan `cc()` adalah alat yang tepat:

- **Biaya startup.** Kompilasi terjadi saat import pertama. Sumber kecil terkompilasi dalam milidetik; beberapa ribu baris C akan terasa setiap proses mulai.
- **Kualitas kode.** TinyCC adalah kompilator satu-lintasan yang cepat, bukan optimizer yang melakukan vektorisasi. Loop yang di-auto-vectorize dan matematika berat yang dikompilasi `clang -O3` terasa jelas lebih cepat daripada sumber yang sama dengan TinyCC.
- **Cakupan bahasa.** Ini C11, bukan C++ dan bukan semua ekstensi GCC. Jika kode Anda memakai intrinsik `immintrin.h` atau template C++, TinyCC tidak akan menolong.

Pola praktisnya, yang dipakai sepanjang sisa tutorial ini, adalah mengembangkan dengan `cc()` lalu mengirim shared library yang dibangun `clang` dan dimuat `dlopen()` — deskriptor TypeScript-nya tetap identik, dan itulah alasan keduanya sebaiknya berada di balik satu modul pembungkus.

Dua perbedaan kemampuan layak dihafal: `buffer_length` bekerja dengan `dlopen()` dan `linkSymbols()` tetapi tidak dengan `cc()`, sedangkan `napi_env` dan `napi_value` hanya bekerja dengan `cc()`.

### Memetakan tipe C ke FFIType

Tabel tipenya pendek, tetapi sisi JavaScript-nya penuh kejutan.

| FFIType | Tipe C | Nilai JavaScript |
|---|---|---|
| `char` | `char` | number |
| `i8`, `u8` | `int8_t`, `uint8_t` | number |
| `i16`, `u16` | `int16_t`, `uint16_t` | number |
| `i32`, `u32` | `int32_t`, `uint32_t` | number |
| `i64`, `u64` | `int64_t`, `uint64_t`, `size_t` | BigInt |
| `f32`, `f64` | `float`, `double` | number |
| `bool` | `bool` | boolean |
| `ptr` | `void *` | number |
| `buffer` | `char *` | TypedArray atau DataView |
| `cstring` | `char *` | string, atau pointer |
| `function` | function pointer | function atau `JSCallback` |

Lima aturan menutupi hampir semua bug yang akan Anda temui:

1. **Integer 64-bit adalah BigInt di kedua arah.** Mengirim number biasa ke argumen `u64` atau `usize` bisa melempar atau terpotong diam-diam tergantung jalurnya; tulis `3n`. Mengonversi balik dengan `Number()` aman sampai 2^53 dan salah di atasnya.
2. **`buffer` butuh panjang secara terpisah.** Tipe ini hanya mengirim pointer; argumen `size_t len` pada fungsi C adalah entri deskriptor terpisah yang harus Anda sediakan. Di `dlopen()` Anda bisa mendeklarasikan `buffer_length` sebagai gantinya, yang mengisi panjang unsigned 64-bit dari argumen yang sama — TypedArray yang sama dikirim dua kali, sekali sebagai pointer dan sekali sebagai panjang.
3. **Pointer adalah number.** Number JavaScript menyimpan 53 bit presisi integer, cukup untuk alamat user-space 48 bit. Argumen `ptr` juga menerima TypedArray secara langsung; Bun mengonversi view menjadi alamatnya dan menjaganya tetap hidup sampai fungsi pemanggil selesai.
4. **`bool` tidak melakukan koersi.** Kirim `true` atau `false`; `1` dan `0` ditolak.
5. **`buffer` menolak string polos dan `ArrayBuffer`.** Ia menginginkan `TypedArray` atau `DataView`. Saat perlu tampilan byte, encoding secara eksplisit dengan `new TextEncoder().encode(text)`.

### String bukanlah string JavaScript

String JavaScript adalah UTF-16 atau latin1, immutable, dan membawa panjangnya. String C adalah UTF-8, mutable, dan berakhir pada byte `\0` pertama. `bun:ffi` menjembatani keduanya, tetapi masa hidupnya penting:

- **Mengembalikan string.** `returns: "cstring"` membuat Bun menyalin byte menjadi string JavaScript baru sebelum panggilan kembali. Memori native tetap tanggung jawab sisi native, jadi string yang dikembalikan aman disimpan — dan ia memakan satu salinan setiap panggilan.
- **Mengirim string.** `args: ["cstring"]` menerima string JavaScript *atau* pointer. Saat Anda mengirim string, Bun mentranskode-nya menjadi buffer UTF-8 berterminasi null sementara yang hanya hidup selama panggilan. Jadi jika Anda mendeklarasikan fungsi yang mengembalikan pointer ke argumennya sendiri — `strchr` yang mengembalikan `char *` — deklarasikan nilai baliknya sebagai `cstring`, bukan `ptr`. Nilai balik `ptr` akan menunjuk ke buffer yang dibebaskan begitu panggilan selesai.
- **Membaca pointer milik Anda.** `new CString(ptr, byteOffset, byteLength)` membaca string UTF-8 pada sebuah alamat dan mengembalikan salinan, sehingga tetap valid setelah memori sumbernya dibebaskan. Hilangkan panjangnya untuk membaca sampai byte null pertama; sediakan jika sisi C memberi panjang dan buffer mungkin tidak berterminasi.
- **Byte bukan teks.** Semuanya di jalur ini adalah UTF-8. Jika Anda butuh byte persis — biner sembarang, header protokol — encoding ke `Uint8Array` dan kirim sebagai `buffer`, bukan sebagai string.

### Struct berjalan lewat out-param

`FFIType` tidak punya anggota struct, dan itu bukan kelalaian yang bisa diakali dengan deskriptor pintar: konvensi nilai balik struct by value berbeda antar ABI, jadi `bun:ffi` tidak memodelkannya. Setiap struct yang menyeberangi boundary berjalan lewat memori.

Polanya punya tiga langkah:

1. Tanya C berapa ukuran struct-nya. Ekspor fungsi kecil yang mengembalikan `sizeof(YourStruct)` dan alokasikan tepat sejumlah byte itu di JavaScript.
2. Alokasikan buffer di JavaScript (`new Uint8Array(size)`), kirim ke sana tempat fungsi C menginginkan pointer, dan biarkan C menulis field-nya di tempat. Bagian yang menyenangkan dari pola ini: tanpa `malloc`, tanpa `free`, tanpa kebocoran, karena memori itu milik objek JavaScript yang sudah dilacak garbage collector.
3. Baca field-nya kembali dengan `DataView` di atas buffer yang sama, pada offset yang dipilih kompilator C.

Offset itu menuntut perhatian. Di platform 64-bit (`x86_64`, `arm64`) dengan aturan ABI yang lazim, field 8 byte harus mulai di offset yang habis dibagi 8, dan ukuran totalnya dipad ke alignment terbesar. Struct berisi tiga `uint64_t` lalu satu `uint32_t` adalah 28 byte field plus 4 byte padding ekor, jadi offset 0, 8, 16, dan 24 — dan `sizeof` mengembalikan 32. Tulis offset itu dalam komentar di samping definisi C, baca secara little-endian (`true` sebagai argumen `DataView` pada semua target arus utama), dan kunci ukuran totalnya di pengujian supaya field baru tidak bisa menggeser semuanya diam-diam.

Ada dua opsi tingkat lebih rendah saat pointer-nya bukan milik Anda. `read.u32(ptr, offset)` dan kerabatnya membaca primitif di sebuah alamat tanpa membuat `DataView`, yang lebih cepat untuk pembacaan sekali dari pointer native. `toArrayBuffer(ptr, offset, length)` membungkus memori native dalam sebuah `ArrayBuffer`, opsional dengan callback deallocator yang dipanggil Bun saat objek JavaScript-nya dikumpulkan — callback itu bisa berjalan di thread GC, jadi tidak boleh memanggil balik ke JavaScript.

### Memanggil balik ke JavaScript dengan JSCallback

Kode C yang melaporkan progres, membandingkan dengan comparator, atau memutuskan pembatalan perlu memanggil ke JavaScript. `new JSCallback(fn, { args, returns })` membangun function pointer native yang trampolin-nya memanggil fungsi Anda:

```typescript
import { JSCallback } from "bun:ffi";

const onChunk = new JSCallback(
  (done: bigint, total: bigint) => (done === total ? 1 : 0),
  { args: ["u64", "u64"], returns: "i32" },
);
```

Empat detail membedakan callback yang bekerja dari callback yang bocor:

- **BigInt lagi.** Argumen `i64`, `u64`, dan `usize` tiba di callback sebagai BigInt. Konversi dengan `Number()` saat Anda butuh aritmetika yang bisa dicetak.
- **Tutup callback-nya.** `JSCallback` mengalokasikan trampolin yang tidak diklaim garbage collector untuk Anda; panggil `close()` saat panggilan native selesai. Properti `ptr`-nya menjadi `null` setelah itu, dan memakai pointer callback yang sudah dibebaskan adalah undefined behavior. Buat per panggilan atau per request dan tutup di blok `finally`.
- **Ia berjalan sinkron di thread JavaScript.** Fungsi native memblokir sampai callback Anda kembali, dan callback Anda memblokir seluruh event loop selama berjalan. Jaga callback tetap pendek; jangan pernah `await` di dalamnya — fungsi async tidak didukung.
- **`.ptr` menghapus satu lompatan.** Mengirim `onChunk.ptr` alih-alih objek pembungkus sedikit lebih cepat, dengan konsekuensi kehilangan pelacakan masa hidup objeknya.

Saat kode native memanggil Anda dari thread yang ia buat sendiri, callback biasa akan crash atau memperingatkan: callback itu milik thread JavaScript yang membuatnya. `JSCallback` punya mode thread-safe eksperimental (`threadsafe: true`) untuk kasus ini. Dalam mode itu panggilan dari C bersifat asinkron dan nilai baliknya tidak ditentukan, jadi sisi C harus memperlakukan callback sebagai mengembalikan `void` terlepas dari apa yang Anda deklarasikan.

### Kepemilikan memori, crash, dan event loop

`bun:ffi` tidak mengelola memori. Yang mengalokasikan, ia yang membebaskan, dan boundary adalah tempat kalimat itu menjadi sulit:

- **Buffer yang Anda kirim.** TypedArray milik JavaScript dikirim berdasarkan alamat dan tetap hidup selama panggilan — Bun menjaga view tetap hidup sampai fungsi pemanggil kembali, menunggu, atau yield. Number pointer yang diperoleh lewat `ptr(view)` tidak memperpanjang masa hidup itu dengan sendirinya, jadi jangan menyimpan number-nya lalu memakainya di giliran berikutnya.
- **Buffer yang dialokasikan C.** Jika fungsi native mengembalikan memori dari `malloc`, bungkus dengan `toArrayBuffer(ptr, offset, length)` dan bebaskan secara eksplisit di `finally` atau lewat callback deallocator. Callback itu berjalan di thread garbage collection dan tidak boleh menyentuh state JavaScript.
- **Callback.** Setiap `JSCallback` butuh `close()`, seperti dijelaskan di atas.
- **Pointer tidak punya pemeriksaan batas.** Mengirim `Uint8Array` empat byte dengan panjang terdeklarasi satu miliar adalah TypeScript yang valid dan undefined behavior di C. Bun menangkap sebagian pointer tidak valid, bukan semuanya: hasil khasnya adalah segmentation fault, yang mematikan seluruh proses — setiap request yang sedang berjalan, setiap koneksi terbuka, seluruh server.

Poin terakhir itu fakta arsitektural, bukan catatan gaya. `try`/`catch` tidak bisa melihat segfault, dan tidak ada jumlah JavaScript defensif di sekitar panggilan yang akan menolong. Pertahanannya bersifat struktural:

- Validasi setiap panjang yang menyeberangi boundary, dan turunkan dari buffer-nya alih-alih dari input klien.
- Utamakan deskriptor `buffer_length` di binding `dlopen()`, karena pointer dan panjangnya dibaca dari TypedArray yang sama pada saat panggilan — keduanya tidak bisa berselisih.
- Jalankan pekerjaan native yang tidak dipercaya di subprocess, karena di sana crash menjadi exit code alih-alih gangguan layanan.
- Jalankan pekerjaan native yang dipercaya tetapi rawan crash di `Worker`, karena di sana crash mematikan worker dan server bisa melahirkan yang baru.
- Flag hardening tersedia: `--no-ffi-cc` menonaktifkan `cc()` sepenuhnya untuk sebuah proses (panggilannya melempar dengan kode `ERR_FFI_CC_DISABLED`), dan worker mewarisi pengaturan itu atau bisa menyetelnya lewat `execArgv`. Dokumentasi Bun juga menyebut kemungkinan versi mendatang menambah flag untuk menonaktifkan `bun:ffi` sepenuhnya.

Kendala terakhir adalah event loop. Panggilan native menahan thread tempat ia berjalan; server HTTP Bun menjalankan handler di thread utama. Pemindaian 200 ms adalah macet 200 ms untuk setiap request lain. Apa pun yang lebih lama dari beberapa milidetik layak masuk `Worker`, dan boundary worker juga boundary crash, jadi dua masalah itu diselesaikan oleh langkah yang sama.

## Contoh Kode

### Struktur proyek

```text
nativekit/
├── fastscan.c
├── package.json
├── src/
│   ├── native.ts
│   ├── scan-worker.ts
│   └── server.ts
├── scripts/
│   ├── build.sh
│   └── crash-probe.ts
└── tests/
    └── fastscan.test.ts
```

### Kode sumber C: fastscan.c

Sisi C-nya satu berkas: struct statistik, rutin CRC-32, penghitung byte, pencari pola, dan satu fungsi yang menyatukan semuanya serta melaporkan progres lewat callback.

```c
#include <stddef.h>
#include <stdint.h>
#include <string.h>

/* Dicerminkan di TypeScript sebagai offset 0, 8, 16, 24 (little-endian).
   8 + 8 + 8 + 4 byte field, plus 4 byte padding ekor = 32. */
typedef struct {
  uint64_t bytes;
  uint64_t lines;
  uint64_t matches;
  uint32_t crc;
  uint32_t _pad;
} ScanStats;

typedef int (*progress_cb)(uint64_t done, uint64_t total);

static uint32_t crc32_update(uint32_t crc, const uint8_t *buf, size_t len) {
  crc = ~crc;
  for (size_t i = 0; i < len; i++) {
    crc ^= (uint32_t)buf[i];
    for (int bit = 0; bit < 8; bit++) {
      uint32_t mask = (uint32_t)(-(int32_t)(crc & 1u));
      crc = (crc >> 1) ^ (0xEDB88320u & mask);
    }
  }
  return ~crc;
}

size_t scan_stats_size(void) {
  return sizeof(ScanStats);
}

uint64_t scan_count(const uint8_t *buf, size_t len, uint8_t needle) {
  uint64_t count = 0;
  for (size_t i = 0; i < len; i++) {
    if (buf[i] == needle) count++;
  }
  return count;
}

/* Pekerjaan sama, dengan panjang diisi oleh tipe buffer_length milik bun:ffi. */
uint64_t scan_count_auto(const uint8_t *buf, uint64_t len, uint8_t needle) {
  return scan_count(buf, (size_t)len, needle);
}

int64_t scan_find(const uint8_t *hay, size_t haylen, const uint8_t *needle, size_t needlelen) {
  if (needlelen == 0 || needlelen > haylen) return -1;
  uint8_t first = needle[0];
  size_t limit = haylen - needlelen;
  for (size_t i = 0; i <= limit; ) {
    const uint8_t *p = memchr(hay + i, first, limit - i + 1);
    if (p == NULL) return -1;
    size_t pos = (size_t)(p - hay);
    if (needlelen == 1 || memcmp(hay + pos + 1, needle + 1, needlelen - 1) == 0) {
      return (int64_t)pos;
    }
    i = pos + 1;
  }
  return -1;
}

int scan_stats(const uint8_t *buf, size_t len, uint8_t needle, progress_cb on_progress, ScanStats *out) {
  if (out == NULL) return -1;
  uint32_t crc = crc32_update(0, buf, len);
  uint64_t matches = 0;
  uint64_t lines = 0;
  const size_t step = 4u * 1024u * 1024u;
  for (size_t i = 0; i < len; i++) {
    uint8_t b = buf[i];
    if (b == needle) matches++;
    if (b == (uint8_t)'\n') lines++;
    if (on_progress != NULL && ((i + 1) % step) == 0) {
      if (on_progress((uint64_t)(i + 1), (uint64_t)len) != 0) return 1;
    }
  }
  if (on_progress != NULL) {
    if (on_progress((uint64_t)len, (uint64_t)len) != 0) return 1;
  }
  out->bytes = (uint64_t)len;
  out->lines = lines;
  out->matches = matches;
  out->crc = crc;
  return 0;
}
```

Perhatikan tiga konvensi nilai balik yang sengaja ditaruh dalam satu berkas: `scan_stats` mengembalikan status `int` dengan payload ditulis lewat `out`; `scan_find` mengembalikan `int64_t` dengan `-1` sebagai penanda; `scan_count` mengembalikan hitungan unsigned 64-bit. Ketiganya memetakan ke `i32`, `i64`, dan `u64` — tiga tipe hasil JavaScript yang berbeda.

### Mengikat library dengan cc()

Modul pembungkus mendeklarasikan setiap simbol sekali dan mengekspor ulang API bertipe:

```typescript
import { cc, FFIType, JSCallback } from "bun:ffi";
import source from "../fastscan.c" with { type: "file" };

export const native = cc({
  source,
  define: { NDEBUG: "1" },
  symbols: {
    scan_stats_size: { args: [], returns: "u64" },
    scan_count: { args: ["buffer", "u64", "u8"], returns: "u64" },
    scan_find: { args: ["buffer", "u64", "buffer", "u64"], returns: "i64" },
    scan_stats: {
      args: ["buffer", "u64", "u8", "function", "ptr"],
      returns: "i32",
    },
  },
});
```

Bacalah deskriptornya berdampingan dengan prototipe C: `scan_count` menerima `const uint8_t *` sebagai `buffer`, `size_t` sebagai `u64`, `uint8_t` sebagai `u8`, dan mengembalikan `u64`. `scan_stats` menerima callback progres sebagai `function` dan out-param sebagai `ptr`, karena `Uint8Array` yang dikirim ke argumen `ptr` otomatis dikonversi menjadi alamatnya.

Kompilasi dan uji asap:

```bash
bun -e 'const { native } = await import("./src/native.ts"); const bytes = new TextEncoder().encode("banana"); console.log(native.symbols.scan_count(bytes, bytes.byteLength, 0x61));'
```

Keluarannya `3n` — BigInt, sesuai tipe balik `u64`.

### Mengikat C yang sama dengan dlopen dan buffer_length

Kompilasi sumber yang identik menjadi shared library:

```bash
#!/usr/bin/env bash
set -euo pipefail

cc_bin="${CC:-clang}"
if [ "$(uname -s)" = "Darwin" ]; then
  "$cc_bin" -O3 -shared -fPIC -Wall -Wextra -o libfastscan.dylib fastscan.c
else
  "$cc_bin" -O3 -shared -fPIC -Wall -Wextra -o libfastscan.so fastscan.c
fi
```

Lalu ikat, dengan menambahkan satu deskriptor yang tidak bisa diekspresikan `cc()`:

```typescript
import { dlopen, suffix } from "bun:ffi";

export const fastscan = dlopen(`./libfastscan.${suffix}`, {
  scan_stats_size: { args: [], returns: "u64" },
  scan_count: { args: ["buffer", "u64", "u8"], returns: "u64" },
  scan_count_auto: { args: ["buffer", "buffer_length", "u8"], returns: "u64" },
  scan_find: { args: ["buffer", "u64", "buffer", "u64"], returns: "i64" },
  scan_stats: {
    args: ["buffer", "u64", "u8", "function", "ptr"],
    returns: "i32",
  },
});
```

`scan_count_auto` mendeklarasikan `buffer_length` alih-alih `u64` untuk argumen keduanya, jadi panjang dibaca dari buffer pada saat panggilan dan keduanya tidak bisa berselisih. Panggilan JavaScript mengirim view yang sama dua kali:

```typescript
const bytes = new TextEncoder().encode("banana");
console.log(fastscan.symbols.scan_count_auto(bytes, bytes, 0x61)); // 3n
```

Kedua binding mengekspos empat fungsi yang sama, jadi `src/native.ts` bisa memilih di antara keduanya saat startup — `cc()` ketika belum ada langkah build, shared library ketika sudah. Menjaga deskriptornya identik adalah yang membuat penukaran itu mekanis.

### Membaca struct statistik tanpa menyalin

Sekarang API TypeScript-nya, dengan out-param, callback, dan pembacaan struct di satu tempat:

```typescript
import { JSCallback } from "bun:ffi";
import { native } from "./native";

const STATS_SIZE = Number(native.symbols.scan_stats_size());

export interface ScanStats {
  bytes: number;
  lines: number;
  matches: number;
  crc: number;
}

export function scanStats(
  input: Uint8Array,
  needle: number,
  onProgress?: (done: number, total: number) => boolean,
): ScanStats {
  const out = new Uint8Array(STATS_SIZE);
  const callback = new JSCallback(
    (done: bigint, total: bigint) =>
      onProgress && onProgress(Number(done), Number(total)) ? 1 : 0,
    { args: ["u64", "u64"], returns: "i32" },
  );

  try {
    const status = native.symbols.scan_stats(
      input,
      input.byteLength,
      needle,
      callback,
      out,
    );
    if (status !== 0) {
      throw new Error(status === 1 ? "scan cancelled" : "native call failed");
    }

    const view = new DataView(out.buffer, out.byteOffset, out.byteLength);
    return {
      bytes: Number(view.getBigUint64(0, true)),
      lines: Number(view.getBigUint64(8, true)),
      matches: Number(view.getBigUint64(16, true)),
      crc: view.getUint32(24, true),
    };
  } finally {
    callback.close();
  }
}
```

Tiga hal untuk diperhatikan. Buffer output-nya `Uint8Array` biasa — C menulis ke memori heap JavaScript, dan `DataView` membaca hasilnya tanpa salinan. Panjang byte diturunkan dari `input.byteLength` di sisi JavaScript, jadi loop C tidak akan pernah diberi tahu untuk membaca lebih dari yang ditampung view. Dan `callback.close()` berada di `finally` sehingga exception yang dilempar tidak bisa membocorkan trampolin.

### Menyiarkan progres lewat JSCallback

Dengan pembungkus di tempatnya, progres dan pembatalan tinggal argumen fungsi:

```typescript
const input = new Uint8Array(await Bun.file("access.log").arrayBuffer());

let reported = 0;
const stats = scanStats(input, "4".charCodeAt(0), (done, total) => {
  const percent = total === 0 ? 100 : Math.floor((done / total) * 100);
  if (percent >= reported + 25) {
    reported = percent;
    console.log(`scanned ${percent}%`);
  }
  return false; // kembalikan true untuk membatalkan: C mengembalikan 1 dan scanStats melempar
});

console.log(`${stats.matches} matches, crc32 ${stats.crc.toString(16)}`);
```

Callback menyala setelah setiap blok 4 MiB dan sekali di akhir. Karena callback berjalan di thread JavaScript di dalam panggilan native, baris `console.log` itu adalah satu-satunya hal yang bisa dilakukan event loop selama pemindaian — dan itulah alasan bagian berikutnya memindahkan pekerjaannya ke worker.

### Melayani pemindaian lewat HTTP dengan Bun.serve()

Server menerima body, menurunkan needle dari query string, dan mengembalikan statistik beserta waktunya:

```typescript
import { scanStats } from "./native";

export default {
  port: Number(Bun.env.PORT ?? 3000),
  async fetch(req: Request): Promise<Response> {
    const url = new URL(req.url);
    if (req.method !== "POST" || url.pathname !== "/scan") {
      return new Response("POST /scan?needle=a with a request body", { status: 404 });
    }

    const param = url.searchParams.get("needle") ?? "a";
    const needle = param.charCodeAt(0) & 0xff;
    const body = new Uint8Array(await req.arrayBuffer());

    const started = Bun.nanoseconds();
    const stats = scanStats(body, needle);
    const elapsedMs = (Bun.nanoseconds() - started) / 1_000_000;

    return Response.json({ ...stats, ms: elapsedMs });
  },
};
```

Jalankan dengan `bun run src/server.ts` dan uji:

```bash
curl -s -X POST "http://localhost:3000/scan?needle=a" --data-binary @access.log
```

Ini bekerja, dan punya satu cacat yang layak diperbaiki sebelum keluar dari laptop Anda: pemindaian memblokir thread HTTP. Unggahan besar membekukan setiap request lain selama itu berlangsung. Perbaikannya adalah worker, dan tambahannya kecil:

```typescript
// src/scan-worker.ts
import { scanStats } from "./native";

self.onmessage = (event: MessageEvent<{ bytes: Uint8Array; needle: number }>) => {
  const { bytes, needle } = event.data;
  self.postMessage(scanStats(bytes, needle));
};
```

```typescript
// di dalam handler fetch
const worker = new Worker(new URL("./scan-worker.ts", import.meta.url));

function scanInWorker(bytes: Uint8Array, needle: number): Promise<unknown> {
  return new Promise((resolve, reject) => {
    worker.onmessage = (event) => resolve(event.data);
    worker.onerror = (event) => reject(new Error(event.message));
    worker.postMessage({ bytes, needle }, [bytes.buffer]);
  });
}
```

Transfer list memindahkan buffer alih-alih menyalinnya, dan segfault di dalam worker mematikan worker alih-alih server — boundary crash dan boundary event loop adalah boundary yang sama.

### Mengukur biaya boundary

Sebelum mengoptimalkan, ukur berapa biaya satu panggilan yang hampir tidak melakukan apa pun:

```typescript
import { native } from "./native";

const one = new Uint8Array([0x61]);

function bench(label: string, iterations: number, fn: () => void): void {
  const start = Bun.nanoseconds();
  for (let i = 0; i < iterations; i++) fn();
  const ms = (Bun.nanoseconds() - start) / 1_000_000;
  console.log(`${label}: ${ms.toFixed(2)} ms for ${iterations} calls`);
}

bench("native scan_count on 1 byte", 1_000_000, () => {
  native.symbols.scan_count(one, 1, 0x61);
});

bench("javascript loop on 1 byte", 1_000_000, () => {
  let count = 0;
  for (let i = 0; i < one.length; i++) if (one[i] === 0x61) count++;
});
```

Versi native kalah telak pada satu byte per panggilan — overhead per panggilan, termasuk alokasi BigInt untuk nilai balik `u64`, jauh melebihi satu perbandingan. Sekarang jalankan percobaan yang sama pada buffer satu megabyte dan gambarnya berbalik sepenuhnya. Itulah satu-satunya hasil benchmark yang penting di sini: **boundary murah per panggilan dan mahal per penyeberangan**, jadi aturan desainnya adalah menyeberang sekali dengan buffer besar, jangan pernah sekali per elemen.

### Pengujian yang menjaga kesepakatan ABI

Tata letak C dan pembaca TypeScript adalah dua deskripsi independen atas memori yang sama. Pengujianlah yang menjaga keduanya tidak bergeser:

```typescript
import { describe, expect, test } from "bun:test";
import { native, scanStats } from "../src/native";

const STATS_SIZE = Number(native.symbols.scan_stats_size());

describe("fastscan", () => {
  test("C struct size matches the offsets the reader uses", () => {
    expect(STATS_SIZE).toBe(32);
  });

  test("counts matches and newlines", () => {
    const input = new TextEncoder().encode("banana\nbandana\n");
    const stats = scanStats(input, 0x61);
    expect(stats.bytes).toBe(input.byteLength);
    expect(stats.lines).toBe(2);
    expect(stats.matches).toBe(6);
  });

  test("crc32 agrees with Bun.hash.crc32", () => {
    const input = new TextEncoder().encode("the quick brown fox");
    expect(scanStats(input, 0x20).crc).toBe(Bun.hash.crc32(input));
  });

  test("scan_find returns -1 when the needle is absent", () => {
    const hay = new TextEncoder().encode("banana");
    const needle = new TextEncoder().encode("xyz");
    const at = native.symbols.scan_find(hay, hay.byteLength, needle, needle.byteLength);
    expect(at).toBe(-1n);
  });

  test("cancelling from the callback surfaces as an error", () => {
    const input = new TextEncoder().encode("banana");
    expect(() => scanStats(input, 0x61, () => true)).toThrow("scan cancelled");
  });
});
```

Pengujian kedua adalah yang paling berjasa. Menambah field ke `ScanStats` mengubah `sizeof` dan menggeser setiap offset; asersi ukuran langsung gagal alih-alih membiarkan pembacanya mengembalikan angka yang masuk akal tetapi salah di produksi.

### Mengisolasi crash dalam subprocess

Karena crash native tidak bisa ditangkap di dalam proses, cara menguji mode kegagalannya adalah menjalankannya di tempat lain:

```typescript
// scripts/crash-probe.ts
import { dlopen, suffix } from "bun:ffi";

const lib = dlopen(`./libfastscan.${suffix}`, {
  scan_count: { args: ["buffer", "u64", "u8"], returns: "u64" },
});

const buffer = new Uint8Array(4);
// TypeScript valid, undefined behavior di C: panjangnya mengklaim satu gigabyte.
lib.symbols.scan_count(buffer, 1_000_000_000, 0x61);
console.log("survived");
```

```typescript
// jalankan dari pengujian atau skrip
const proc = Bun.spawn([process.execPath, "scripts/crash-probe.ts"], {
  stderr: "pipe",
});

const code = await proc.exited;
console.log(code === 0 ? "native call survived" : `process died with exit code ${code}`);
```

Apakah probe benar-benar mati bergantung pada apakah pembacaan berlebihnya mendarat di memori yang terpetakan — dan justru itu sebabnya ini subprocess, bukan unit test. Di mesin Linux biasa prosesnya mati dengan kode non-nol dan stderr membawa segmentation fault; proses yang mencetak tetap hidup dan laporannya menjadi data yang bisa ditindaklanjuti.

## Insight Penting

- **Amortisasi penyeberangan, bukan panggilannya.** Boundary memakan puluhan nanodetik per pemanggilan plus satu alokasi BigInt untuk nilai balik 64-bit; loop native menang hanya ketika satu panggilan melakukan cukup banyak pekerjaan. Kirim seluruh buffer.
- **Ketidakcocokan deskriptor adalah korupsi diam-diam.** Tidak ada yang memvalidasi bahwa `u32` Anda cocok dengan `uint64_t` di C, atau bahwa argumen panjang dipasangkan dengan buffer yang benar. Tabel tipe adalah kontraknya, dan pengujian yang dikunci ke `sizeof` adalah penegakannya.
- **BigInt adalah harga dari 64-bit.** `u64`, `i64`, dan `usize` mengembalikan BigInt. Untuk jalur panas, kembalikan `u32` dan naikkan hanya saat datanya benar-benar butuh 64 bit.
- **String adalah salinan, bukan referensi.** Nilai balik `cstring` adalah klon, jadi aman disimpan; string JavaScript yang dikirim sebagai argumen `cstring` adalah sementara yang mati bersama panggilannya, jadi jangan pernah mengembalikan pointer ke dalamnya sebagai `ptr`.
- **Struct hanya bergerak lewat memori milik Anda.** Alokasikan di JavaScript, kirim pointer, baca dengan `DataView` pada offset yang dipilih kompilator C — dan ekspos `sizeof` dari C alih-alih menuliskannya secara manual.
- **Setiap `JSCallback` harus ditutup.** Trampolin-nya tidak dikumpulkan garbage collector; buat per panggilan dan tutup di `finally`, atau bocorkan sedikit memori native pada setiap request.
- **Crash adalah urusan arsitektur.** Pointer yang salah adalah segfault, bukan exception. Validasi panjang di sisi JavaScript, utamakan `buffer_length` bila tersedia, dan taruh pekerjaan native berisiko di worker atau subprocess supaya radius ledakannya satu worker atau satu exit code.
- **Event loop juga tidak mendapat exception.** Panggilan native apa pun yang lebih lama dari beberapa milidetik layak masuk worker; langkah yang sama juga mengisolasi crash, jadi ia menyelesaikan dua masalah sekaligus.
- **`bun:ffi` eksperimental menurut dokumentasinya sendiri.** Pakailah ketika Anda bisa menguji dengan ketat dan menerapkannya secara sempit; pakailah modul Node-API ketika boundary native adalah kontrak bagi orang lain.

## Langkah Berikutnya

- Tambahkan binding kedua ke library yang bukan Anda tulis sendiri — `libz` untuk kompresi atau `libsqlite3` untuk cek versi basis data nyata — dan bandingkan `dlopen()` dengan jalur `cc()` di mesin yang sama.
- Pindahkan pemindai ke C non-SIMD yang dikompilasi `cc()`, lalu bandingkan dengan build `clang -O3` dari sumber yang sama yang dimuat `dlopen()` untuk melihat berapa biaya TinyCC.
- Ganti callback progres dengan flag pembatalan yang ditulis ke struct out-param supaya loop C bisa membaca byte bersama alih-alih memanggil balik setiap blok.
- Pelajari panduan worker threads dan paralelisme Bun di repositori ini untuk merancang worker pool yang dibutuhkan proyek ini.
- Baca silabus Bun lanjutan untuk internal runtime yang berada di bawah boundary ini — binding engine JSC, manajemen memori, dan addon native.
- Baca panduan optimasi performa Bun di repositori ini untuk memprofil jalur panggilan native dengan `bun --inspect` dan profiler CPU.

## Kesimpulan

Anda membangun pemindai byte di C, mengikatnya dua kali — sekali dikompilasi saat runtime dengan `cc()`, sekali sebagai shared library yang dibuka dengan `dlopen()` — dan menyajikannya dari `Bun.serve()` dengan statistik yang tetap jujur karena sebuah pengujian mengikat tata letak struct C ke pembaca TypeScript. Sepanjang jalan Anda menangani empat hal yang membuat FFI bekerja: deskriptor FFIType yang eksplisit, BigInt pada 64 bit, string yang disalin alih-alih direferensikan, dan struct yang harus berjalan lewat memori milik Anda.

Kebiasaan yang layak dibawa adalah yang tentang boundary: menyeberang sekali dengan buffer besar, memvalidasi setiap panjang di sisi ini, menutup setiap callback, dan memasukkan apa pun yang bisa crash atau macet ke worker. Empat aturan itu mengubah API eksperimental yang tajam menjadi komponen yang bisa Anda pikirkan dengan tenang. Dari sini, langkah alami berikutnya adalah memutuskan apakah boundary native Anda adalah trik performa pribadi atau kontrak yang dipublikasikan — yang pertama tetap di `bun:ffi`, dan yang kedua layak menjadi addon Node-API.
