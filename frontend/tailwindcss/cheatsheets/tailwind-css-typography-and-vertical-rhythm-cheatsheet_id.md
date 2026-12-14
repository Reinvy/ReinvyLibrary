---
title: "Cheat Sheet Tipografi dan Irama Vertikal Tailwind CSS"
description: "Referensi lanjutan untuk tipografi di Tailwind CSS: skala --text-* dengan line-height, tracking, dan weight berpasangan, heading fluid dengan clamp(), text-wrap balance dan pretty, line-clamp multi-baris, tabular-nums, panjang baris terbaca, irama vertikal antar blok campuran, serta pemuatan font dengan fallback yang mencegah pergeseran layout."
category: "frontend"
technology: "tailwindcss"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Tipografi dan Irama Vertikal Tailwind CSS

## Tabel Referensi Cepat

| Tujuan | Kelas | CSS yang Dihasilkan |
|--------|-------|---------------------|
| Ukuran teks dasar | `text-base` | `font-size: 1rem; line-height: 1.5rem` |
| Caption sangat kecil | `text-xs` | `font-size: 0.75rem; line-height: 1rem` |
| Ukuran fluid dari token | `text-display` | memakai `--text-display` beserta line-height pasangannya |
| Ukuran dan leading dipisah | `text-sm/6` | `font-size: 0.875rem; line-height: 1.5rem` |
| Leading absolut | `leading-none` | `line-height: 1` |
| Leading relatif | `leading-[1.15]` | `line-height: 1.15` |
| Tracking rapat | `tracking-tight` | `letter-spacing: -0.025em` |
| Tracking display | `tracking-tighter` | `letter-spacing: -0.05em` |
| Bobot optik untuk heading | `font-semibold` | `font-weight: 600` |
| Pembungkusan headline seimbang | `text-balance` | `text-wrap: balance` |
| Hindari kata yatim di akhir | `text-pretty` | `text-wrap: pretty` |
| Elipsis satu baris | `truncate` | `overflow: hidden; text-overflow: ellipsis; white-space: nowrap` |
| Batas multi-baris | `line-clamp-3` | memotong pada tiga baris dengan elipsis |
| Kolom angka rata | `tabular-nums` | `font-variant-numeric: tabular-nums` |
| Angka proporsional di prosa | `proportional-nums` | `font-variant-numeric: proportional-nums` |
| Small caps untuk label | `[font-variant-caps:small-caps]` | `font-variant-caps: small-caps` |
| Ligatur OpenType | `[font-feature-settings:'ss01']` | `font-feature-settings: 'ss01'` |
| Lebar baca terukur | `max-w-prose` | `max-width: 65ch` |
| Pemotongan identifier panjang | `break-words` | `overflow-wrap: break-word` |
| Pertahankan spasi asli | `whitespace-pre-wrap` | `white-space: pre-wrap` |
| Hyphenation otomatis | `hyphens-auto` | `hyphens: auto` |
| Indentasi baris pertama | `indent-8` | `text-indent: 2rem` |
| Batas hyphenation menggantung | `[-webkit-hyphenate-limit-before:3]` | batas hyphenation vendor |
| Perataan awal logis | `text-start` | `text-align: start` |
| Justify dengan hyphenation | `text-justify` | `text-align: justify` |
| Shortcut font stack | `font-mono` | memakai `--font-mono` |
| Font brand dari token | `font-brand` | memakai `--font-brand` |
| Kedalaman halus pada teks display | `text-shadow-sm` | `text-shadow: 0 1px 2px rgb(0 0 0 / 0.1)` |

## Perintah Umum

### Mendefinisikan Skala Tipografi Kustom

Pada Tailwind CSS v4 seluruh skala tipografi berada di CSS. Setiap token `--text-*` boleh membawa line-height, tracking, dan weight berpasangan, sehingga satu nama kelas mengendalikan seluruh tangga ukuran:

```css
/* app.css */
@import "tailwindcss";

@theme {
  --text-caption: 0.75rem;
  --text-caption--line-height: 1rem;
  --text-caption--letter-spacing: 0.02em;

  --text-body: 1rem;
  --text-body--line-height: 1.6;

  --text-lead: 1.125rem;
  --text-lead--line-height: 1.55;

  --text-heading: 1.75rem;
  --text-heading--line-height: 1.2;
  --text-heading--letter-spacing: -0.02em;
  --text-heading--font-weight: 600;

  --text-display: clamp(2.5rem, 1.4rem + 4vw, 4.5rem);
  --text-display--line-height: 1.05;
  --text-display--letter-spacing: -0.03em;
  --text-display--font-weight: 700;
}
```

### Memverifikasi Token yang Dihasilkan

```bash
# Pastikan setiap langkah kustom bertahan melewati proses build
npx @tailwindcss/cli -i ./src/app.css -o ./dist/app.css --minify
grep -o -- '--text-[a-z]*:' dist/app.css
```

### Menambahkan Plugin Typography

```bash
npm install -D @tailwindcss/typography
```

```css
/* app.css */
@import "tailwindcss";
@plugin "@tailwindcss/typography";

@theme {
  --font-body: "Inter", ui-sans-serif, system-ui, sans-serif;
}
```

### Mengaudit Kelas Tipografi di Luar Skala

```bash
# Temukan ukuran font yang melewati skala dan perlu dijadikan token
grep -RInoE 'text-\[[0-9.]+(rem|px)\]' src --include='*.html' --include='*.svelte'

# Temukan heading yang belum punya pasangan leading atau tracking eksplisit
grep -RIn 'font-bold' src --include='*.html'
```

### Memuat Font Self-Hosted dengan Override Metrik Fallback

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-var.woff2") format("woff2");
  font-weight: 100 900;
  font-display: swap;
  size-adjust: 100%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}
```

`size-adjust`, `ascent-override`, dan properti sejenis membuat font fallback menempati kotak yang sama dengan webfont, sehingga menghilangkan cumulative layout shift yang biasanya muncul pada heading saat `font-display: swap` aktif.

## Potongan Kode

### Heading Display Fluid dengan clamp()

```html
<header class="mx-auto max-w-3xl px-6">
  <p class="text-caption font-semibold tracking-[0.14em] text-indigo-600 uppercase">
    Platform engineering
  </p>
  <h1 class="text-display mt-3 text-balance text-gray-900">
    Rilis lebih kecil, lebih aman, termasuk hari Jumat
  </h1>
  <p class="text-lead mt-5 max-w-prose text-pretty text-gray-600">
    Pipeline deployment yang tidak menakutkan jauh lebih bernilai daripada pipeline
    yang hanya cepat. Panduan ini membahas mil terakhirnya.
  </p>
</header>
```

Satu `clamp()` di theme menggantikan tumpukan override `text-2xl md:text-4xl lg:text-6xl`, sehingga heading membesar secara kontinu alih-alih meloncat pada tiga breakpoint.

### Badan Artikel dengan Panjang Baris Terukur

```html
<article class="prose prose-gray mx-auto max-w-prose px-6 py-12">
  <p>
    Teks isi di dalam <code>max-w-prose</code> tetap mendekati 65 karakter per baris pada
    ukuran font saat ini, yang merupakan rentang nyaman untuk bacaan panjang.
  </p>
  <p>
    Kolom terlalu sempit menambah jumlah gerak mata per paragraf; kolom terlalu lebar
    menyulitkan mata menemukan awal baris berikutnya.
  </p>
</article>
```

`max-w-prose` dinyatakan dalam `ch`, bukan piksel, sehingga lebar baca mengikuti ukuran font dan tidak rusak ketika pengguna memperbesar ukuran default browser.

### Headline Seimbang dengan Kutipan yang Rapi

```html
<div class="max-w-md">
  <h2 class="text-heading text-balance text-gray-900">
    Kenapa bundel CSS Anda terus membesar
  </h2>
  <p class="text-body mt-2 text-pretty text-gray-600">
    Lima penyebab menyumbang sebagian besar ukurannya, dan yang terakhir hampir tidak
    pernah berasal dari framework.
  </p>
</div>
```

`text-balance` membagi kata secara merata antar baris tetapi dibatasi browser pada beberapa baris saja, karena itu cocok untuk heading. `text-pretty` justru menarik baris terakhir agar tidak ada satu kata menggantung dan aman dipakai pada teks isi.

### Pemotongan Satu Baris dan Multi-Baris

```html
<!-- Satu baris: label pada menu overflow -->
<td class="max-w-[18rem] truncate text-sm text-gray-700">
  Nama repositori sangat panjang yang jika dibiarkan akan mendorong layout
</td>

<!-- Tiga baris: deskripsi kartu dengan tinggi stabil -->
<p class="line-clamp-3 text-sm leading-6 text-gray-600">
  Deskripsi panjang yang dipadatkan menjadi tiga baris dengan elipsis dan menjaga
  setiap kartu dalam satu baris tetap sama tinggi, meskipun payload API jauh lebih
  kaya daripada yang bisa ditampilkan kartu.
</p>
```

`truncate` menghasilkan `white-space: nowrap`, jadi tidak pernah berfungsi pada teks yang seharusnya membungkus. `line-clamp-*` adalah alat yang tepat ketika kontainer harus tetap multi-baris — kelas ini juga menyiratkan `overflow: hidden` dan `display: -webkit-box`.

### Kolom Angka yang Rata pada Tabel

```html
<table class="w-full text-sm">
  <tbody class="divide-y divide-gray-200 tabular-nums">
    <tr>
      <th class="py-2 text-start font-normal text-gray-500">Permintaan</th>
      <td class="py-2 text-end font-medium">1.204.318</td>
    </tr>
    <tr>
      <th class="py-2 text-start font-normal text-gray-500">Latensi p95</th>
      <td class="py-2 text-end font-medium">318 ms</td>
    </tr>
  </tbody>
</table>
```

`tabular-nums` memaksa setiap digit memiliki lebar sama sehingga angka tersusun rapi dalam kolom; tanpanya, digit proporsional membuat angka yang terus diperbarui bergoyang horizontal.

### Irama Vertikal Antar Blok Campuran

```html
<div class="space-y-6 text-body text-gray-700">
  <p>Paragraf pertama.</p>
  <figure class="space-y-2">
    <img class="w-full rounded-xl" src="/chart.png" alt="Latensi sepanjang waktu" />
    <figcaption class="text-caption text-gray-500">Gambar 1 — latensi p95 per minggu.</figcaption>
  </figure>
  <p>Paragraf ketiga.</p>
  <blockquote class="border-s-4 border-indigo-200 ps-4 italic">Kutipan sorotan.</blockquote>
</div>
```

`space-y-*` menerapkan satu margin ke setiap anak kecuali yang pertama, sehingga irama tetap sama baik anaknya paragraf, figure, maupun blok daftar. Gunakan `prose` hanya ketika markup tidak Anda kendalikan.

### Detail Editorial: Small Caps, Ligatur, dan Drop Cap

```html
<article class="max-w-prose space-y-4">
  <p class="[font-variant-caps:small-caps] tracking-[0.08em] text-sm text-gray-500">
    Bab satu
  </p>
  <p class="first-letter:float-start first-letter:me-2 first-letter:text-5xl
            first-letter:font-bold first-letter:leading-none [font-feature-settings:'liga'_1]">
    Detail tipografi yang membedakan halaman editorial yang matang dari template generik
    hampir semuanya tersedia sebagai utility kelas satu.
  </p>
</article>
```

Varian `first-letter:` adalah cara yang didukung untuk membangun drop cap; memadukannya dengan `leading-none` mencegah glyph yang diperbesar mendorong baris pertama ke bawah.

### Teks Terlokalisasi Tanpa Pergeseran Layout

```html
<div class="min-h-14">
  <h3 class="text-lg font-semibold text-balance" data-testid="plan-title">
    Paket Bisnis
  </h3>
  <p class="mt-1 line-clamp-2 text-sm text-gray-600">
    Semua isi paket Starter, ditambah audit log dan single sign-on.
  </p>
</div>
```

Terjemahan dan teks hasil generate jarang memiliki panjang yang sama dengan sumbernya. Menyediakan tinggi dengan `min-h-*` dan membatasi ekor teks dengan `line-clamp-*` menjaga grid kartu tetap rata antar locale, hal ini penting ketika komponen yang sama menampilkan string bahasa Inggris sekaligus bahasa Indonesia.

### Line Height yang Mengikuti Skala Desainer

```html
<h2 class="text-2xl/7 font-semibold tracking-tight">Ukuran inline tetap jujur</h2>
<p class="text-sm/6 text-gray-600">
  Bentuk garis miring menetapkan line-height persis pada kelas yang sama dengan ukuran,
  berguna ketika leading bawaan sebuah langkah tidak cocok untuk permukaan UI padat.
</p>
```

Sintaks garis miring (`text-2xl/7`) hanya menimpa line-height yang berpasangan dengan token ukuran tersebut, tanpa mengubah skala global — praktis untuk dashboard yang blok kontennya rapat namun heading tetap butuh ruang.

### Memverifikasi Tangga Tipografi di Pengujian

```typescript
import { render } from '@testing-library/svelte';
import ArticleHeader from './ArticleHeader.svelte';

const { container } = render(ArticleHeader, {
    props: { title: 'Rilis Hari Jumat' }
});

const heading = container.querySelector('h1');
const styles = getComputedStyle(heading as Element);

console.log(styles.fontSize, styles.letterSpacing);
// Pastikan token benar-benar teresolusi, bukan nilai bawaan browser
if (!styles.fontSize.startsWith('clamp') && parseFloat(styles.fontSize) < 32) {
    throw new Error(`Heading display jatuh ke ${styles.fontSize}`);
}
```

Regresi tipografi jarang menggagalkan build — token yang hilang diam-diam jatuh ke nilai bawaan browser. Memeriksa ukuran dan letter-spacing hasil komputasi menangkap deklarasi `--text-*` yang rusak sebelum sampai ke produksi.
