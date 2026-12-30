---
title: "Panduan Rekayasa Layout RTL dan Bidirectional dengan Tailwind CSS"
description: "Panduan lanjutan untuk antarmuka yang bebas arah dengan Tailwind CSS: utilitas properti logis, pengalihan dir di tingkat dokumen, varian rtl:/ltr: secukupnya, komponen tercermin, isolasi data bidirectional, tipografi Arab dan CJK, serta gerbang CI yang menjaga kedua arah tetap benar."
category: "frontend"
technology: "tailwindcss"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Rekayasa Layout RTL dan Bidirectional dengan Tailwind CSS

## Pendahuluan

Merilis locale Arab atau Ibrani bukan berarti "halaman yang sama, dicerminkan". Utilitas spacing, inset, border, dan radius Tailwind dinamai berdasarkan tepi fisik: `ml-4`, `pr-6`, `left-0`, `text-left`, `border-l`, `rounded-tl-lg`. Semuanya tetap mengarah ke sisi kiri viewport ketika dokumen beralih ke `dir="rtl"`. Reaksi yang biasa muncul adalah menempelkan varian `rtl:` pada setiap utilitas itu, yang berarti menggandakan permukaan kelas, rusak begitu ada yang menambah kelas baru, dan tetap menyisakan ketidakselarasan di tempat varian terlupakan.

Tailwind sebenarnya sudah menyediakan jawaban yang lebih baik berupa utilitas logis: `ms-*` dan `me-*` (margin-inline-start / end), `ps-*` dan `pe-*`, `start-*` dan `end-*` untuk inset, `text-start` dan `text-end`, `border-s` / `border-e`, serta `rounded-s-*` / `rounded-se-*`. Semuanya dikompilasi menjadi properti logis CSS yang diselesaikan terhadap arah terhitung elemen, sehingga satu stylesheet melayani kedua arah. Setelah itu ada sekumpulan kecil geometri yang benar-benar tidak punya padanan logis — ikon panah yang harus mengarah ke sisi lain, drawer yang ditranslasi dengan tanda yang harus dibalik, gradien dekoratif yang harus menyapu menjauh dari tepi baca, atau transform-origin popover yang bergeser. Untuk kasus itu, varian `rtl:` dan `ltr:` adalah alat yang tepat.

Panduan ini adalah daftar periksa produksi di atas hierarki tersebut: cara menjadikan arah sebagai fakta tingkat dokumen alih-alih prop per komponen, cara memigrasikan basis kode dari utilitas fisik ke logis tanpa merusak build LTR, komponen mana yang tidak boleh dicerminkan (angka, kode, media, grafik, timeline), cara mengisolasi data bidirectional agar ID pesanan tidak mengacak kalimat, cara menyesuaikan tipografi Arab dan CJK alih-alih menerapkan metrik Latin ke semuanya, dan cara memasang gerbang di CI agar regresi tertangkap sebelum proses review terjemahan. Panduan ini mengasumsikan Tailwind v4 dengan pengaturan CSS-first dan kerangka komponen seperti React atau Svelte — polanya netral terhadap kerangka, contoh kodenya memakai React dan CSS biasa.

## Praktik Terbaik

### 1. Jadikan Arah sebagai Fakta Tingkat Dokumen, Bukan Prop Komponen

Tetapkan `lang` dan `dir` pada elemen `html` dan biarkan setiap komponen mewarisi arah dari cascade. Begitu komponen menerima boolean `isRtl`, Anda menduplikasi logika layout di setiap file, dan file yang lupa meneruskan prop itulah yang rusak di bahasa Arab. Baik utilitas logis maupun varian `rtl:` membaca arah yang diwariskan, jadi tidak ada apa pun di bawah root yang perlu tahu bahasa apa yang aktif.

Aturan praktisnya: jika sebuah komponen perlu mengetahui arah, itu masalah styling yang tempatnya di CSS atau varian, bukan di prop. Pengetahuan arah di sisi JS hanya disisakan untuk dua tempat yang memang memerlukannya — pengalih locale yang menulis atribut, dan widget pihak ketiga yang menerima opsi `dir` alih-alih mewarisinya.

### 2. Utamakan Utilitas Logis dan Perlakukan Utilitas Fisik sebagai Warisan

Utilitas logis hanyalah penggantian nama, bukan desain ulang. Sebagian besar migrasi berupa find-and-replace; pemetaannya mekanis:

```text
| Utilitas fisik              | Padanan logis             | Diselesaikan terhadap      |
|-----------------------------|---------------------------|----------------------------|
| ml-4 / mr-4                 | ms-4 / me-4               | margin-inline-start / end  |
| pl-* / pr-*                 | ps-* / pe-*               | padding-inline-start / end |
| left-* / right-*            | start-* / end-*           | inset-inline-start / end   |
| text-left / text-right      | text-start / text-end     | start / end                |
| border-l / border-r         | border-s / border-e       | inline-start / end         |
| rounded-l-* / rounded-r-*   | rounded-s-* / rounded-e-* | inline-start / end         |
| rounded-tl-* / rounded-tr-* | rounded-ss-* / rounded-se-*| start-start / start-end    |
| rounded-bl-* / rounded-br-* | rounded-es-* / rounded-ee-*| end-start / end-end        |
```

Dua penggantian lain masuk dalam sapuan yang sama. Ganti `space-x-*` pada kontainer flex dan grid dengan `gap-*`: gap bebas arah secara konstruksi, sementara `space-x-*` membawa mekanisme margin terbalik yang mudah hilang ketika kelas dikomposisikan. Dan berhenti memakai `translate-x-*` untuk offset layout — tandanya fisik, sehingga setiap offset membutuhkan kembaran RTL.

### 3. Sisihkan `rtl:` dan `ltr:` untuk Geometri yang Tidak Punya Padanan Logis

Varian ditujukan untuk daftar pengecualian, dan daftarnya pendek: glyph berarah, transform, transform-origin, arah gradien, dan bayangan beroffset. Ikon berarah adalah kasus kanoniknya — satu `rtl:-scale-x-100` pada `svg` mencerminkan semua chevron, panah kembali, dan pemisah breadcrumb sekaligus. Drawer yang meluncur dari `end` ke `end` tidak membutuhkan varian sama sekali bila diposisikan dengan `end-0` dan dianimasikan dengan transform logis; jika dianimasikan dengan `translate-x-full`, ia membutuhkan `rtl:-translate-x-full` di sampingnya.

Jangan mencerminkan kontainer secara utuh. `scale-x-[-1]` pada kartu akan membalik teks, badge, dan gambarnya bersama tata letaknya. Cerminkan anak yang membawa arah, bukan permukaan di sekelilingnya.

### 4. Keluarkan Konten yang Tidak Boleh Dicerminkan dari Aliran Layout

Sebagian konten punya arah intrinsik yang tidak bisa ditawar: angka di tabel, blok kode, glyph pintasan keyboard, timeline media, sumbu grafik, pohon file, dan progress bar. Beri subtree itu `dir="ltr"` dan biarkan kalimat di sekitarnya tetap RTL. Melakukannya di tingkat subtree jauh lebih dapat diprediksi daripada mencoba menambal glyph satu per satu, dan ini juga mencegah algoritma bidi memindahkan tanda baca ke ujung nilai yang salah.

Hal yang sama berlaku untuk input yang nilainya dapat dibaca mesin — nomor telepon, IBAN, nomor kartu, URL, kode kupon. Labelnya adalah prosa dan harus mengikuti arah dokumen; nilai inputnya adalah data dan harus dipatok LTR.

### 5. Isolasi Data Campuran Arah alih-alih Mengandalkan Posisi Tanda Baca

Ketika identifier Latin disisipkan ke dalam kalimat Arab, algoritma bidi menyusun ulang tanda baca dan digit di sekitarnya dengan cara yang terlihat seperti salah ketik: titik dua di akhir melompat ke awal nilai, tanda hubung menghilang di balik angka, tanggal terbaca terbalik. Membungkus nilai dalam elemen `bdi` mengisolasi arah internalnya dari paragraf tanpa mengubah tampilannya.

Dua kebiasaan menutup hampir semua kasus. Pertama, bungkus setiap identifier yang diinterpolasi — nomor pesanan, kode pelacakan, referensi faktur, versi — dalam `bdi` atau komponen yang merendernya. Kedua, beri tampilan numerik `tabular-nums` plus `text-start` agar perataan kolom bertahan saat arah berganti. Untuk string yang harus dipatok ke satu arah terlepas dari isinya, tambahkan `dir="ltr"` pada elemen yang sama.

### 6. Sesuaikan Tipografi per Aksara, Jangan Pakai Satu Konstanta Global

Nilai bawaan Latin secara diam-diam bermusuhan dengan aksara lain. `letter-spacing` positif memutus sambungan huruf Arab dan Persia, sehingga `tracking-wide` pada judul Arab mengubah kata menjadi gugus glyph yang terpisah. `uppercase` dan `capitalize` tidak bermakna dalam bahasa Arab dan mengacaukan sebagian aksara Indic. Bahasa Arab juga membutuhkan line-height yang jauh lebih tinggi daripada Latin agar ascender dan diakritik tidak bertabrakan; CJK membutuhkan aturan pemenggalan baris berbeda dan tidak boleh dihyphen maupun diberi jarak huruf untuk penekanan. Sementara itu, `text-wrap: balance` pada judul dan `leading-relaxed` untuk body copy adalah nilai bawaan yang baik di semua aksara.

Batasi aturan ini dengan `:lang()` di base layer agar aturannya mengikuti bahasa, bukan kelas yang harus diingat. `:lang(ar)` didukung di semua browser saat ini, dan varian arbitrer Tailwind `[&:lang(ar)]:leading-[1.85]` menutup kasus sekali pakai.

### 7. Cerminkan di Tingkat Kontainer lalu Tambal Pengecualian

Karena flexbox dan grid menata sepanjang sumbu inline, kontainer `flex-row` sudah otomatis terbalik di bawah `dir="rtl"` — ikon mendarat di sisi yang benar, tombol tersusun ulang, breadcrumb terbaca dari kanan ke kiri. Itulah alasan memilih layout tingkat kontainer: Anda menulis `flex items-center gap-3` sekali dan ia bekerja di kedua arah. Apa pun yang diposisikan dengan `start-*`/`end-*`, `ms-*`/`me-*`, `text-start`/`text-end`, atau `border-s`/`border-e` sudah netral arah.

Daftar pengecualian dari Praktik Terbaik 3 adalah sisanya yang perlu ditambal, ditambah dua kebiasaan kontainer: pertahankan `text-start` pada blok prosa alih-alih `text-left`, dan pertahankan markup ikon-plus-label sebagai satu kontainer flex alih-alih memosisikan ikon secara absolut ke tepi fisik.

### 8. Jaga Formulir Tetap Konsisten Arah, Termasuk Validasi

Formulir adalah tempat bug RTL menjadi terlihat oleh pelanggan. Input email, telepon, dan kartu harus mempertahankan nilainya LTR sementara label, teks bantuan, dan pesan galat mengikuti arah dokumen. Ikon di depan pergi ke inline-start (`ps-10` untuk menyediakan ruang, ikon di `start-3`); ikon di belakang seperti tombol tampilkan kata sandi atau centang validasi pergi ke inline-end. Pesan galat memakai perataan `ps-1` dengan penanda logis kecil sebelum teks agar arah baca konsisten.

Kontrol native juga butuh sedikit penyesuaian: input tanggal dan waktu merender chrome picker sesuai arah, select mempertahankan indikatornya di inline-end secara otomatis, dan checkbox/radio lebih mudah dibaca bila label berada setelah kontrol dalam urutan DOM dengan `gap-2` alih-alih margin.

### 9. Simpan Arah Bersama Locale dan Jangan Pernah Berkedip Arah yang Salah

Arah adalah properti locale, bukan tombol pengguna, jadi simpan ia di samping locale dalam satu tabel konfigurasi dan tulis kedua atribut bersama-sama. Ketika server merender dokumen, baca locale dari cookie agar `lang` dan `dir` sudah benar pada byte HTML pertama — pembalikan yang hanya terjadi di klien menghasilkan reflow yang terlihat, dan pada koneksi lambat pengguna membaca separuh paragraf LTR sebelum ia tercermin.

Jika tema, arah, dan locale semuanya disimpan, perbarui ketiganya di satu tempat (satu penulisan cookie plus penetapan atribut) alih-alih tiga efek terpisah yang bisa saling bertabrakan.

### 10. Pasang Gerbang untuk Kedua Arah di CI

Review visual menangkap sebagian bug RTL, tetapi bug yang murah itu regresi secara diam-diam. Tiga gerbang cepat membayar dirinya sendiri: pemeriksaan lint/CI yang menolak utilitas arah fisik yang baru masuk, matriks proyek Playwright yang menjalankan suite di kedua arah, dan asersi screenshot untuk segelintir layar yang pencerminannya penting. Tambahkan juga pemeriksaan terhadap pola asumsi tangan yang sudah diketahui buruk di pengujian komponen bila memungkinkan. Keempatnya murah dan berjalan di pipeline yang sudah ada.

## Langkah Implementasi

### Langkah 1: Tetapkan `lang` dan `dir` pada Elemen Root Dokumen

Mulai dari dokumen yang dirender server. Tabel locale adalah satu-satunya sumber kebenaran untuk kedua atribut:

```ts
// src/config/locales.ts
export const locales = [
  { code: "en", dir: "ltr", label: "English" },
  { code: "ar", dir: "rtl", label: "العربية" },
  { code: "he", dir: "rtl", label: "עברית" },
  { code: "ja", dir: "ltr", label: "日本語" },
] as const;

export type LocaleCode = (typeof locales)[number]["code"];

export function dirFor(locale: LocaleCode) {
  return locales.find((l) => l.code === locale)?.dir ?? "ltr";
}
```

Lalu render atributnya di root layout. Di Next.js App Router, `params.locale` pada level route bekerja baik; untuk kerangka lain, baca cookie atau header request:

```tsx
// app/[locale]/layout.tsx
import { type ReactNode } from "react";
import { cookies } from "next/headers";
import { locales, dirFor, type LocaleCode } from "@/config/locales";

export default async function RootLayout({ children }: { children: ReactNode }) {
  const store = await cookies();
  const requested = store.get("locale")?.value;
  const locale = (locales.find((l) => l.code === requested)?.code ?? "en") as LocaleCode;

  return (
    <html lang={locale} dir={dirFor(locale)} suppressHydrationWarning>
      <body className="bg-white text-slate-900 antialiased">{children}</body>
    </html>
  );
}
```

### Langkah 2: Definisikan Token Sadar-Arah di Tempat yang Memerlukan CSS

Utilitas logis menutup spacing dan inset, tetapi gradien, bayangan, dan posisi latar dideklarasikan sekali di CSS dan membutuhkan penimpaan per arah. Nyatakan sebagai custom property di base layer agar komponen mengonsumsi token alih-alih bercabang:

```css
/* app/globals.css */
@import "tailwindcss";

@layer base {
  :root {
    --surface-shadow: -2px 2px 10px rgb(15 23 42 / 0.08);
    --hero-gradient: linear-gradient(to right, var(--color-sky-50), var(--color-white));
    --scrollbar-edge: left;
  }

  [dir="rtl"] {
    --surface-shadow: 2px 2px 10px rgb(15 23 42 / 0.08);
    --hero-gradient: linear-gradient(to left, var(--color-sky-50), var(--color-white));
  }
}

@utility card-shadow {
  box-shadow: var(--surface-shadow);
}

@utility hero-surface {
  background-image: var(--hero-gradient);
}
```

Komponen kemudian memakai `hero-surface` dan `card-shadow` dan tidak pernah menyebut arah. Jika Anda lebih suka utilitas inline, Tailwind v4 menerima tokennya langsung: `bg-[image:var(--hero-gradient)]`.

### Langkah 3: Audit Basis Kode untuk Utilitas Arah Fisik

Sebelum mengubah apa pun, buat baseline jumlahnya. Sapuan ripgrep ini mendaftar pelanggar yang tidak ambigu; setiap batch yang Anda konversi harus menurunkan angkanya sampai hanya kasus yang memang disengaja tersisa:

```bash
rg -n \
  -e '\b(ml|mr|pl|pr)-' \
  -e '\btext-(left|right)\b' \
  -e '\bborder-[lr]-' \
  -e '\brounded-[lr]-' \
  -e '\b(space-x)-' \
  -e '\b(left|right)-' \
  --glob '!node_modules' \
  --glob '*.{tsx,jsx,svelte,vue,astro,html}' \
  src
```

`left-*` dan `right-*` adalah yang ambigu: bisa jadi utilitas inset, bisa juga bagian dari token yang lebih panjang di nama kelas kustom. Tinjau yang itu secara manual. Sisanya aman diganti namanya secara mekanis.

### Langkah 4: Codemod Penggantian Nama Mekanis

Ganti subset yang aman dengan skrip, lalu baca diff sebelum commit. Dengan menyimpan tabel pemetaan di dalam skrip, migrasi bisa diulang untuk proyek berikutnya, dan regex dibatasi agar hanya mencocokkan token utilitas utuh:

```js
// scripts/migrate-logical-utilities.mjs
import fs from "node:fs";
import path from "node:path";

const RENAMES = [
  [/\bml-/g, "ms-"],
  [/\bmr-/g, "me-"],
  [/\bpl-/g, "ps-"],
  [/\bpr-/g, "pe-"],
  [/\btext-left\b/g, "text-start"],
  [/\btext-right\b/g, "text-end"],
  [/\bborder-l-/g, "border-s-"],
  [/\bborder-r-/g, "border-e-"],
  [/\brounded-tl-/g, "rounded-ss-"],
  [/\brounded-tr-/g, "rounded-se-"],
  [/\brounded-bl-/g, "rounded-es-"],
  [/\brounded-br-/g, "rounded-ee-"],
  [/\brounded-l-/g, "rounded-s-"],
  [/\brounded-r-/g, "rounded-e-"],
  [/\brounded-l\b/g, "rounded-s"],
  [/\brounded-r\b/g, "rounded-e"],
  [/\bspace-x-([0-9.]+)\b/g, "gap-$1"],
];

const root = process.argv[2] ?? "src";
let changed = 0;

for (const entry of fs.readdirSync(root, { recursive: true })) {
  const file = String(entry);
  if (!/\.(tsx?|jsx?|svelte|vue|astro|html)$/.test(file)) continue;
  const full = path.join(root, file);
  const before = fs.readFileSync(full, "utf8");
  let after = before;
  for (const [pattern, replacement] of RENAMES) {
    after = after.replace(pattern, replacement);
  }
  if (after !== before) {
    fs.writeFileSync(full, after);
    changed += 1;
    console.log(`rewrote ${full}`);
  }
}

console.log(`total: ${changed} files`);
```

Dua tindak lanjut yang tidak bisa dilakukan skrip: `space-x-*` pada kontainer non-flex kemungkinan memang bug layout sejak awal, dan setiap `-translate-x-*` atau inset `left-*` tetap butuh keputusan manusia. Periksa juga string kelas yang dikomposisikan — template literal yang menggabungkan `text-` dengan variabel tidak akan cocok, itulah sebabnya gerbang CI di Langkah 10 ada.

### Langkah 5: Bangun Komponen Ikon Sadar-Arah

Glyph berarah menjadi satu komponen yang tahu apakah dirinya dicerminkan. Ikon simetris (pencarian, pengaturan, tutup) lewat tanpa perubahan; ikon berarah (chevron, panah, balas, urungkan) dicerminkan:

```tsx
// src/components/directional-icon.tsx
type Name = "chevron-right" | "arrow-left" | "search" | "close";

const MIRRORS: Record<Name, boolean> = {
  "chevron-right": true,
  "arrow-left": true,
  search: false,
  close: false,
};

const PATHS: Record<Name, string> = {
  "chevron-right": "M9 6l6 6-6 6",
  "arrow-left": "M19 12H5m0 0l6-6m-6 6l6 6",
  search: "M11 19a8 8 0 100-16 8 8 0 000 16zm10 2l-4.35-4.35",
  close: "M6 6l12 12M18 6L6 18",
};

export function DirectionalIcon({ name, className = "" }: { name: Name; className?: string }) {
  const mirror = MIRRORS[name] ? "rtl:-scale-x-100" : "";
  return (
    <svg
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      strokeWidth={2}
      strokeLinecap="round"
      aria-hidden="true"
      className={`size-5 shrink-0 ${mirror} ${className}`}
    >
      <path d={PATHS[name]} />
    </svg>
  );
}
```

Menyimpan keputusan pencerminan di satu peta berarti set ikon tetap konsisten secara internal, dan reviewer bisa melihat sekilas glyph mana yang mengasumsikan arah baca.

### Langkah 6: Isolasi Nilai Data Bidirectional

Bungkus identifier yang diinterpolasi agar tidak bisa menyusun ulang kalimat di sekitarnya:

```tsx
// src/components/bdi-value.tsx
export function BdiValue({
  value,
  numeric = false,
  className = "",
}: {
  value: string;
  numeric?: boolean;
  className?: string;
}) {
  return (
    <bdi dir={numeric ? "ltr" : undefined} className={`${numeric ? "tabular-nums" : ""} ${className}`}>
      {value}
    </bdi>
  );
}
```

Pakai untuk referensi dan identifier di dalam prosa, dan patok input yang dapat dibaca mesin dengan cara yang sama:

```tsx
<p className="text-start">
  رقم الطلب <BdiValue value="ORD-2026-00418" /> تم الشحن.
</p>

<input
  dir="ltr"
  inputMode="tel"
  autoComplete="tel"
  className="w-full rounded-lg border border-slate-300 px-3 py-2 text-start"
/>
```

Paragraf di sekitarnya mempertahankan arah dokumen; nilainya mempertahankan arahnya sendiri. Tidak ada yang memengaruhi urutan yang lain.

### Langkah 7: Tambahkan Aturan Tipografi Khusus Aksara

Tempatkan koreksi per aksara di base layer agar mengikuti atribut `lang`, dan biarkan nilai bawaan Latin tetap untuk locale Latin:

```css
@layer base {
  :lang(ar) {
    line-height: 1.85;
    letter-spacing: 0;
    font-family: "Noto Naskh Arabic", "Segoe UI", system-ui, sans-serif;
  }

  :lang(ar, fa, ur) :where(h1, h2, h3, h4) {
    text-transform: none;
    letter-spacing: 0;
  }

  :lang(ja, zh, ko) {
    line-break: strict;
    word-break: normal;
    hyphens: none;
  }

  :where(h1, h2, h3) {
    text-wrap: balance;
  }
}
```

Jika satu elemen butuh pengecualian alih-alih satu locale penuh, gunakan varian arbitrer alih-alih aturan stylesheet — misalnya `[&:lang(ar)]:leading-[1.85]` pada judul hero, atau `tracking-normal` yang diterapkan dengan `[&:lang(ar)]:tracking-normal`.

### Langkah 8: Buat Formulir dan Validasi Aman terhadap Arah

Sediakan ruang ikon dengan padding logis, letakkan ikon dengan `start-*`, dan pertahankan pesan selaras dengan tepi baca:

```tsx
<fieldset className="space-y-2 text-start">
  <label htmlFor="phone" className="block text-sm font-medium text-slate-700">
    رقم الهاتف
  </label>
  <div className="relative">
    <span className="pointer-events-none absolute inset-y-0 start-0 grid w-10 place-items-center text-slate-400">
      <DirectionalIcon name="search" />
    </span>
    <input
      id="phone"
      name="phone"
      aria-describedby="phone-error"
      dir="ltr"
      inputMode="tel"
      className="w-full rounded-lg border border-slate-300 ps-10 pe-3 py-2 text-start"
    />
  </div>
  <p id="phone-error" className="ps-1 text-sm text-red-600">
    أدخل رقم هاتف صحيح.
  </p>
</fieldset>
```

Perhatikan campurannya: label dan galat bidang adalah prosa dan mengikuti arah dokumen, sementara nilai input LTR. Kombinasi itu yang terlihat benar bagi pengguna maupun reviewer.

### Langkah 9: Simpan Arah melalui Pengalih Locale

Tulis locale, arah, dan cookie persistensi dalam satu handler agar ketiganya tidak pernah berbeda, lalu biarkan server merender ulang:

```tsx
// src/components/locale-switcher.tsx
"use client";

import { useRouter } from "next/navigation";
import { locales, type LocaleCode } from "@/config/locales";

export function LocaleSwitcher({ current }: { current: LocaleCode }) {
  const router = useRouter();

  function change(next: LocaleCode) {
    const entry = locales.find((l) => l.code === next);
    if (!entry) return;

    document.cookie = `locale=${entry.code}; path=/; max-age=31536000; samesite=lax`;
    document.documentElement.lang = entry.code;
    document.documentElement.dir = entry.dir;
    router.refresh();
  }

  return (
    <select
      defaultValue={current}
      onChange={(event) => change(event.target.value as LocaleCode)}
      className="rounded-md border border-slate-300 bg-white px-3 py-1.5 text-start"
    >
      {locales.map((l) => (
        <option key={l.code} value={l.code}>
          {l.label}
        </option>
      ))}
    </select>
  );
}
```

Karena Langkah 1 membaca cookie yang sama saat render server, request berikutnya datang dengan `lang` dan `dir` yang benar pada byte pertama. Penulisan atribut di sisi klien pada handler hanya ada agar render yang sedang berjalan terasa instan.

### Langkah 10: Tegakkan Kebenaran Arah di CI

Tambahkan langkah penjaga ke pipeline yang menggagalkan build ketika utilitas arah fisik menyelinap masuk lagi. Pertahankan allowlist secara eksplisit agar pengecualian yang disengaja tetap dapat ditemukan:

```yaml
- name: Guard physical direction utilities
  run: |
    if rg -n \
      -e '\b(ml|mr|pl|pr)-' \
      -e '\btext-(left|right)\b' \
      -e '\bborder-[lr]-' \
      -e '\brounded-[lr]-' \
      -e '\b(space-x)-' \
      src; then
      echo "Found physical direction utilities. Use logical utilities (ms, me, ps, pe, start, end)."
      exit 1
    fi
```

Lalu jalankan suite di kedua arah dengan menambahkan proyek RTL ke Playwright. Asersi layout dan baseline screenshot kemudian mencakup setiap arah secara independen, dan query yang bergantung locale (label Arab) diuji dari spec yang sama:

```ts
// playwright.config.ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  projects: [
    {
      name: "ltr",
      use: { ...devices["Desktop Chrome"], locale: "en-US" },
    },
    {
      name: "rtl",
      use: { ...devices["Desktop Chrome"], locale: "ar-SA" },
    },
  ],
});
```

Untuk layar yang pencerminannya penting — navigasi, drawer, tabel, formulir — asersi keadaan visual alih-alih memercayai matriks locale:

```ts
import { test, expect } from "@playwright/test";

test.describe("Arabic layout", () => {
  test.use({ locale: "ar-SA" });

  test("navigation reflects the reading direction", async ({ page }) => {
    await page.goto("/ar/pricing");
    await expect(page.locator("html")).toHaveAttribute("dir", "rtl");
    await expect(page.getByRole("navigation")).toHaveScreenshot("nav-rtl.png");
    await expect(page.getByRole("button", { name: /ابدأ/ })).toHaveCSS("margin-inline-start", "0px");
  });
});
```

Asersi CSS-lah yang menangkap regresi yang mungkin terlewat oleh diff screenshot pada renderer dengan metrik font berbeda: ia memeriksa bahwa elemen benar-benar memakai properti logis alih-alih properti fisik yang kebetulan tampak benar.
