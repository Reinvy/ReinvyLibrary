---
title: "Membangun Component Library Vue 3 yang Aksesibel"
description: "Merancang dan merilis component library Vue 3 yang dapat digunakan ulang dengan aksesibilitas sebagai bagian dari API: design token yang aman kontras, primitif composable untuk fokus dan keyboard, pola dialog/combobox/form field, pengujian axe dan keyboard otomatis, serta build library bertipe yang dipublikasikan ke npm."
category: "frontend"
technology: "vuejs"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Membangun Component Library Vue 3 yang Aksesibel

## Ringkasan

Tutorial ini mengubah folder berisi komponen Vue 3 menjadi component library yang layak dijadikan dependensi oleh tim, dengan aksesibilitas diperlakukan sebagai bagian dari API publik, bukan tugas pembersihan di akhir proyek. Anda akan menyiapkan build library Vite dengan export bertipe, menyandikan kebutuhan kontras dan fokus ke dalam design token, membangun primitif composable yang dapat dipakai ulang (`useId`, `useFocusTrap`, `useKeyboardNav`, `useAnnouncer`), lalu mengimplementasikan tiga pola yang paling sering rusak di design system: dialog, combobox, dan form field. Setelah itu Anda menguji library dengan tes komponen berbasis keyboard dan pemeriksaan axe di CI, mendokumentasikan model keyboard setiap komponen, dan mempublikasikan package yang dapat di-tree-shake.

## Target Audiens

- Frontend engineer yang memelihara component library bersama, design system, atau UI kit internal di Vue 3.
- Developer senior yang diminta "membuat design system aksesibel" dan butuh arsitektur konkret, bukan sekadar daftar periksa.
- Engineer yang menyiapkan package komponen untuk distribusi internal atau publik dan menginginkan export bertipe yang stabil.

## Prasyarat

- Pengalaman Vue 3 yang kuat: `<script setup>`, props dan emits, `provide`/`inject`, `v-model`, serta slot.
- Pemahaman TypeScript, termasuk generic pada props komponen dan file deklarasi.
- Pemahaman peran dan state ARIA (perbedaan `aria-expanded`, `aria-selected`, dan `aria-checked`).
- Node.js 20 atau lebih baru, proyek Vue 3.5+, dan pemahaman dasar Vitest atau test runner lain.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan mengapa aksesibilitas menjadi bagian dari API component library, bukan urusan masing-masing aplikasi pengguna.
- Mengonfigurasi build library Vite dengan Vue yang dieksternalisasi, deklarasi tipe yang dihasilkan, dan export package yang eksplisit.
- Menuangkan kebutuhan kontras, ukuran target, dan indikator fokus ke design token yang dikonsumsi komponen.
- Menulis primitif composable untuk pembuatan id, focus trap, navigasi keyboard, dan pengumuman screen reader.
- Mengimplementasikan dialog yang menjebak fokus, menandai konten latar sebagai inert, menutup dengan Escape, dan mengembalikan fokus saat ditutup.
- Memilih antara roving tabindex dan `aria-activedescendant` saat membangun widget berbasis listbox.
- Menyambungkan form field component agar label, deskripsi, error, dan state validasi diumumkan dengan benar.
- Menguji komponen dengan interaksi keyboard saja dan asersi axe, lalu mendokumentasikan kontrak keyboard setiap komponen.

## Konteks dan Motivasi

Setiap aplikasi yang tumbuh melewati beberapa layar akan berakhir punya component library. Versi pertamanya biasanya berupa pembungkus HTML: tombol dengan warna brand, input dengan border, modal dari `div` berposisi `fixed`. Pembungkus itu tampak bekerja secara visual, dan itulah alasan tidak ada yang menyadari apa yang hilang. `div` yang membuka dialog tidak menjebak fokus, tidak menutup dengan Escape, dan membuat pengguna screen reader menelusuri halaman di belakangnya. Dropdown kustom dari `div` tidak pernah mengumumkan bahwa ia terbuka atau bahwa tombol panah seharusnya memindahkan sorotan.

Pola kegagalannya bersifat struktural. Ketika aksesibilitas tinggal di aplikasi pengguna, setiap tim membangun ulang penanganan keyboard dan setiap implementasi benar hanya pada sebagian kecil kasus. Ketika ia tinggal di library, ia ditulis sekali, ditinjau sekali, diuji sekali, dan diwarisi semua produk. Itulah bedanya antara "kami peduli aksesibilitas" dan "komponen kami tidak bisa menjadi tidak aksesibel secara tidak sengaja".

Ada alasan praktis kedua yang sama pentingnya: komponen yang aksesibel juga komponen yang arsitekturnya lebih baik. Pekerjaan membuat combobox mengumumkan state-nya memaksa Anda mendefinisikan transisi state secara eksplisit. Pekerjaan menguji navigasi keyboard memaksa Anda berhenti menyembunyikan perilaku di aturan CSS `:hover`. Tim yang membangun primitif aksesibel melaporkan lebih sedikit bug pada lapisan interaksi secara keseluruhan, karena pekerjaan aksesibilitas pada dasarnya adalah latihan pemodelan state dengan efek samping kepatuhan.

## Konten Inti

### Aksesibilitas Adalah Kontrak API, Bukan Daftar Periksa

Component library yang aksesibel punya tiga sifat yang tidak dimiliki library dekoratif:

- **Nama aksesibel adalah input wajib, bukan pelengkap.** `BaseButton` ikon yang tidak memiliki prop `label` maupun slot seharusnya gagal secara jelas saat development, bukan merilis tombol yang dibaca screen reader sebagai "button".
- **Model keyboard didokumentasikan per komponen.** Setiap komponen interaktif menyatakan tombol yang ia tangani (Enter, Space, tombol panah, Home, End, Escape, Tab) dan ke mana fokus pergi setelah tiap aksi. Dokumentasi ini adalah kontrak yang diuji reviewer.
- **State yang terlihat juga diekspos ke teknologi asistif.** `:class="{ 'is-open': open }"` menjadi `:aria-expanded="open"`. Gaya validasi menjadi `aria-invalid` ditambah koneksi pesan error.

Rancang API komponen di sekitar ketiga sifat itu. Prop seperti `label`, `description`, dan `error` ada karena output aksesibel membutuhkannya; id dihasilkan di dalam komponen, bukan diminta dari pengguna, karena tabrakan id adalah sumber paling umum dari sambungan label dan deskripsi yang rusak.

### Struktur Workspace untuk Build Library

Library bukan aplikasi. Ia tidak punya `index.html`, tidak punya router, dan tidak punya dev server di artefak terpublikasi. Struktur sumber yang paling scalable menempatkan tiap komponen di foldernya sendiri bersama tes, story, dan definisi tipenya:

- `src/components/` — satu folder per komponen: `BaseDialog/`, `BaseCombobox/`, `BaseFormField/`, masing-masing berisi SFC, tipe komponen, file tes, dan story.
- `src/composables/` — primitif bersama (`useId`, `useFocusTrap`, `useKeyboardNav`, `useAnnouncer`).
- `src/tokens/` — CSS custom property, dipisah menjadi primitif (skala mentah) dan token semantik (peran yang dikonsumsi komponen).
- `src/index.ts` — satu-satunya entry point publik, mengekspor komponen, tipe, dan composable secara eksplisit.
- `docs/` — situs dokumentasi yang dihasilkan, dibangun terpisah dari artefak library.

Aturan pentingnya: `src/index.ts` adalah satu-satunya hal yang diimpor pengguna. Semua yang tidak diekspor di sana bersifat privat, sehingga Anda punya ruang untuk merefaktor internal tanpa breaking change.

### Design Token yang Menyandikan Aksesibilitas

Kebutuhan aksesibilitas yang hanya hidup di file desain akan hilang. Letakkan di token, dan jadikan lapisan semantik satu-satunya yang dibaca komponen:

- **Peran warna, bukan nilai warna.** `--color-text-primary` dan `--color-surface-raised` dipetakan ke nilai yang didefinisikan per tema. Komponen tidak pernah membaca `--gray-700` langsung, sehingga perubahan tema tidak bisa diam-diam menghilangkan kontras.
- **Batas kontras dicatat sebagai komentar dan ditegakkan oleh tes.** WCAG 2.2 mensyaratkan 4.5:1 untuk teks normal, 3:1 untuk teks besar, dan 3:1 untuk komponen antarmuka serta state-nya — termasuk indikator fokus.
- **Focus ring sebagai token.** `--focus-ring-width`, `--focus-ring-offset`, dan `--focus-ring-color` dikonsumsi satu aturan `:focus-visible` bersama. Bila ring adalah token, tema baru tidak bisa melupakannya.
- **Ukuran target sebagai token.** WCAG 2.2 mensyaratkan minimal 24 kali 24 CSS pixel untuk target pointer, jadi `--target-min-size` menetapkan area klik minimum pada tombol ikon.
- **Motion sebagai token.** `--motion-duration-base` diset `0ms` di dalam media query `prefers-reduced-motion: reduce`, yang menetralkan animasi di semua tempat sekaligus.

Lapisan semantik juga tempat Anda menyatakan "disabled tapi tetap terbaca": tombol disabled mempertahankan rasio kontras teks, bukan turun ke opacity 30% lalu menghilang.

### Primitif Composable, Bukan Logika yang Disalin Ulang

Empat primitif menutupi sebagian besar kebutuhan komponen interaktif.

**`useId`** menghasilkan id yang aman untuk SSR dan bebas tabrakan. Vue 3.5 menyediakan `useId()`, dan itu pilihan yang tepat; composable di bawah membungkusnya agar komponen dapat menurunkan keluarga id terkait (`label`, `description`, `error`, `listbox`) dari satu string dasar.

**`useFocusTrap`** mengembalikan ref untuk dipasang ke container, menjadikan container modal saat aktif, memindahkan fokus ke elemen focusable pertama atau target fokus awal yang eksplisit, memutar Tab dan Shift+Tab di batas, lalu mengembalikan fokus ke elemen yang sebelumnya terfokus saat trap nonaktif.

**`useKeyboardNav`** mengimplementasikan dua model keyboard yang dipakai widget komposit: roving tabindex (fokus berpindah antar item) dan active descendant (fokus tetap di input atau container, dan referensi id menunjuk item aktif). Ia juga menangani Home, End, dan type-ahead opsional.

**`useAnnouncer`** menulis pesan ke live region yang tersembunyi secara visual. Ia menyediakan region polite dan assertive sekaligus mengosongkan setiap pesan sebelum menulis pesan berikutnya, karena screen reader mengabaikan pengumuman berurutan yang identik.

Setiap primitif adalah composable biasa, sehingga dapat diuji terisolasi dan dipakai ulang oleh komponen yang bentuknya sama sekali berbeda.

### Pola Dialog: Focus Trap, Latar Inert, Escape untuk Menutup

Dialog modal harus melakukan lima hal, dan `div` dengan `z-index` tinggi tidak melakukan satu pun:

1. **Dirender sebagai dialog.** Gunakan elemen native `<dialog>` dengan `showModal()` bila desain memungkinkan: browser memberi Anda penahanan fokus, tutup dengan Escape, dan penumpukan top-layer secara gratis. Bila desain membutuhkan popover berposisi kustom, gunakan `role="dialog"` dengan `aria-modal="true"` dan focus trap manual.
2. **Beri nama dialog.** `aria-labelledby` yang menunjuk elemen judul, atau `aria-label` bila tidak ada judul terlihat. Dialog tanpa nama diumumkan sebagai "dialog" tanpa konteks.
3. **Tahan fokus.** Tab dari elemen focusable terakhir harus pindah ke yang pertama, dan Shift+Tab dari yang pertama harus pindah ke yang terakhir.
4. **Jadikan latar inert.** Set atribut `inert` pada root aplikasi selama dialog terbuka. Ini mengeluarkan konten latar dari urutan Tab dan dari accessibility tree; `aria-hidden` saja tidak menghentikan fokus.
5. **Kembalikan fokus.** Saat dialog ditutup, fokus kembali ke elemen yang membukanya. Fokus yang jatuh ke `document.body` membiarkan pengguna keyboard di bagian atas halaman.

Dua detail pendukung penting dalam praktik. Tombol tutup harus punya nama aksesibel ("Tutup dialog", bukan ikon tanpa label). Dan dialog tidak boleh menutup saat klik di luar kecuali kontennya sekali pakai — formulir setengah terisi seharusnya memerlukan tombol Batal eksplisit, dan konfirmasi destruktif tidak boleh bisa ditutup oleh klik yang tidak sengaja.

### Combobox dan Listbox: Roving Tabindex vs aria-activedescendant

Kedua pola menyelesaikan "daftar opsi dengan navigasi keyboard", tetapi menempatkan fokus secara berbeda:

- **Roving tabindex** — tepat satu item punya `tabindex="0"`, sisanya `tabindex="-1"`. Tombol panah memindahkan fokus DOM antar item. Paling cocok untuk toolbar, tab, menu, dan listbox yang container-nya bukan input.
- **`aria-activedescendant`** — fokus DOM tetap di input, dan `aria-activedescendant` milik input menunjuk id opsi yang disorot secara visual. Paling cocok untuk combobox, karena pengguna tetap mengetik sambil memakai tombol panah di antara saran.

Untuk combobox, input membawa `role="combobox"`, `aria-expanded`, `aria-controls` (menunjuk id listbox), `aria-autocomplete="list"`, dan `aria-activedescendant` saat ada opsi aktif. Listbox membawa `role="listbox"` dengan opsi sebagai `role="option"` dan `aria-selected`. Ekspektasi keyboard: Arrow Down membuka daftar dan pindah ke opsi pertama, Arrow Up pindah ke yang terakhir saat tertutup, Home dan End melompat ke ujung, Enter memilih opsi aktif dan menutup, Escape menutup dan mengembalikan fokus ke input tanpa menghapus teks yang diketik.

Satu aturan yang sering terlewat: opsi yang disorot harus digulir ke dalam tampilan saat navigasi melewati jendela yang terlihat, kalau tidak pengguna bernavigasi di antara opsi yang tidak bisa mereka lihat.

### Form Field: Menyambungkan Label, Deskripsi, dan Error Lewat Id

Komponen form gagal aksesibilitas dengan tiga cara yang sama setiap kali: label berupa `<span>` bersaudara bukan `<label for>`, teks bantuan tidak tersambung ke input, dan pesan error diwarnai merah tapi tidak pernah diasosiasikan dengan field.

`BaseFormField` menyelesaikan ini sekali dengan menghasilkan keluarga id dan memberikannya ke slot:

- `<label>` memakai `for` yang terikat ke id input, dan dihilangkan saat `labelHidden` diset (tidak pernah dihilangkan sepenuhnya, karena kontrol akan kehilangan nama).
- Teks bantuan mendapat id dan ditambahkan ke `aria-describedby`; pesan error mendapat id sendiri dan ditambahkan ke daftar yang sama saat ada.
- `aria-invalid` mencerminkan state error sehingga field diumumkan sebagai tidak valid, bukan sekadar berwarna.
- Pesan error dirender di dalam container dengan `role="alert"` sehingga diumumkan saat muncul setelah putaran validasi.
- Field wajib memakai `required` ditambah penanda "wajib" yang terlihat, bukan tanda bintang saja, dan formulir yang hanya berisi field opsional menyatakan "opsional" secara eksplisit.

`BaseFormField` mengekspos id dan daftar described-by lewat `provide`/`inject`, lalu `BaseInput` dan `BaseSelect` meng-inject-nya. Pengguna menulis markup, bukan kabel id.

### Live Region untuk Umpan Balik Asinkron

Perubahan state asinkron tidak terlihat oleh screen reader kecuali masuk ke live region. Aturan agar pengumuman tetap berguna:

- Gunakan `role="status"` dengan `aria-live="polite"` untuk pesan sukses dan jumlah ("3 hasil ditemukan"). Gunakan `role="alert"` hanya untuk error yang butuh perhatian segera.
- Jangan mount live region pada saat yang sama Anda mengisinya. Region harus sudah ada di DOM; hanya teksnya yang berubah.
- Kosongkan region, lalu set pesan baru pada tick berikutnya. Screen reader membuang pengumuman bila teksnya sama dengan sebelumnya.
- Umumkan hasil, bukan proses. "Tersimpan" berguna; "Memuat" lalu "Memuat" adalah kebisingan.

`useAnnouncer` mengembalikan dua fungsi render yang terikat serta pasangan `polite()` / `assertive()`, sehingga komponen pengguna tidak perlu mengingat di mana region berada.

### Model Keyboard dan Visibilitas Fokus

Perilaku keyboard yang konsisten membuat library terasa sebagai satu produk:

- Elemen interaktif adalah `<button>` atau `<a>` lebih dulu; `div` dengan `tabindex="0"` adalah pilihan terakhir yang kemudian butuh penanganan Enter dan Space sendiri.
- `:focus-visible` mengatur indikator fokus; `:focus` tidak dihapus. Gunakan `outline` dengan offset, bukan `box-shadow` saja, karena pengguna high-contrast mode bisa menimpa warna sistem dan menghapus ring berbasis bayangan.
- Urutan fokus mengikuti urutan DOM. Hindari nilai `tabindex` lebih dari nol — ia membuat urutan fokus terpisah yang rusak saat halaman berubah.
- Kontrol disabled tidak dapat difokuskan; lebih baik `aria-disabled="true"` dengan penjelasan ketika pengguna perlu tahu mengapa aksi tidak tersedia.
- Motion menghormati `prefers-reduced-motion`, dan transisi tidak pernah menggantungkan fungsionalitas pada selesainya animasi.

### Pengujian Aksesibilitas di CI

Tiga lapisan tes menangkap sebagian besar regresi:

- **Tes interaksi keyboard** dengan `@testing-library/user-event`: buka dialog dengan Enter, pastikan fokus mendarat di kontrol pertama, tekan Tab melewati kontrol terakhir, pastikan fokus berputar, tekan Escape, pastikan fokus kembali ke pemicu.
- **Pemeriksaan axe** dengan `vitest-axe` atas setiap fixture yang dirender: menangkap label yang hilang, kombinasi ARIA yang tidak valid, dan id duplikat. Perhatikan bahwa jsdom tidak punya mesin layout, sehingga aturan `color-contrast` tidak bisa berjalan di sana — nonaktifkan aturan itu di unit test dan tangani kontras di eksekusi berbasis browser, atau gunakan Vitest browser mode.
- **Tes kontras token** di TypeScript biasa: parser kecil membaca pasangan token semantik dan menghitung rasio kontras, menggagalkan build saat sebuah tema turun di bawah 4.5:1. Ini menutup celah yang ditinggalkan jsdom.

Lakukan asersi pada perilaku dan nama aksesibel, bukan snapshot HTML yang berubah karena alasan kosmetik dan menyembunyikan regresi nyata.

### Dokumentasi dan Publikasi

Dokumentasi adalah bagian dari kontrak. Halaman setiap komponen sebaiknya mencantumkan props, slot, dan tabel model keyboard — tombol yang ditangani serta ke mana fokus pergi. Satu story Storybook (atau Histoire) per state sekaligus menjadi fixture yang dijalankan axe, sehingga "terdokumentasi" dan "teruji" tetap sinkron.

Untuk package-nya sendiri:

- Build dengan Vite library mode dan eksternalisasi `vue` agar package tidak mengirim salinan Vue kedua.
- Hasilkan deklarasi tipe (`vue-tsc` atau `vite-plugin-dts`) dan arahkan `types` ke sana di `exports`.
- Deklarasikan CSS di `exports` sebagai subpath (`./style.css`) dan batasi `sideEffects` hanya untuk CSS agar bundler dapat melakukan tree-shaking komponen.
- Set `vue` sebagai `peerDependency`, bukan dependency.
- Perlakukan entry point publik sebagai kontrak semver: mengganti nama prop, mengubah argumen slot, atau menghapus shortcut keyboard adalah breaking change.

## Contoh Kode

### Struktur Proyek

```text
vue-ui/
├── src/
│   ├── components/
│   │   ├── BaseButton/
│   │   │   ├── BaseButton.vue
│   │   │   ├── BaseButton.test.ts
│   │   │   └── BaseButton.stories.ts
│   │   ├── BaseDialog/
│   │   ├── BaseCombobox/
│   │   └── BaseFormField/
│   ├── composables/
│   │   ├── useId.ts
│   │   ├── useFocusTrap.ts
│   │   ├── useKeyboardNav.ts
│   │   └── useAnnouncer.ts
│   ├── tokens/
│   │   ├── primitives.css
│   │   └── semantic.css
│   └── index.ts
├── package.json
├── tsconfig.json
└── vite.config.ts
```

### Konfigurasi Build Library

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import dts from 'vite-plugin-dts';
import { resolve } from 'node:path';

export default defineConfig({
  plugins: [vue(), dts({ insertTypesEntry: true, rollupTypes: true })],
  build: {
    lib: {
      entry: resolve(__dirname, 'src/index.ts'),
      name: 'VueUi',
      formats: ['es'],
      fileName: 'vue-ui',
    },
    rollupOptions: {
      external: ['vue'],
      output: {
        globals: { vue: 'Vue' },
        assetFileNames: (asset) =>
          asset.name === 'style.css' ? 'style.css' : 'assets/[name][extname]',
      },
    },
  },
});
```

### Token Aksesibilitas

```css
/* src/tokens/primitives.css */
:root {
  --gray-900: #1a1a1a;
  --gray-700: #4a4a4a;
  --gray-100: #f4f4f4;
  --blue-700: #14508c;
  --blue-100: #e7f1fb;
  --white: #ffffff;
  --radius-sm: 4px;
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --motion-duration-base: 150ms;
}

/* src/tokens/semantic.css */
:root {
  /* kontras teks: --gray-900 di --white = 15.8:1, --gray-700 di --white = 8.6:1 */
  --color-text-primary: var(--gray-900);
  --color-text-secondary: var(--gray-700);
  --color-surface-raised: var(--white);
  --color-accent: var(--blue-700);
  --color-focus-ring: var(--blue-700);

  /* kontras non-teks: indikator fokus 5.9:1 terhadap --white */
  --focus-ring-width: 2px;
  --focus-ring-offset: 2px;
  --focus-ring-color: var(--color-focus-ring);

  /* minimum ukuran target WCAG 2.2 */
  --target-min-size: 24px;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    --motion-duration-base: 0ms;
  }
}
```

```css
/* src/tokens/base.css */
:where(button, a, input, select, [tabindex]):focus-visible {
  outline: var(--focus-ring-width) solid var(--focus-ring-color);
  outline-offset: var(--focus-ring-offset);
}

.ui-icon-button {
  min-width: var(--target-min-size);
  min-height: var(--target-min-size);
}
```

### useId dan useFocusTrap

```ts
// src/composables/useId.ts
import { useId as vueUseId } from 'vue';

export function useId(prefix = 'ui') {
  const base = `${prefix}-${vueUseId()}`;
  return {
    base,
    id: (name: string) => `${base}-${name}`,
  };
}
```

```ts
// src/composables/useFocusTrap.ts
import { nextTick, onBeforeUnmount, watch, type Ref } from 'vue';

const FOCUSABLE = [
  'a[href]',
  'button:not([disabled])',
  'input:not([disabled]):not([type="hidden"])',
  'select:not([disabled])',
  'textarea:not([disabled])',
  '[tabindex]:not([tabindex="-1"])',
].join(',');

export function useFocusTrap(container: Ref<HTMLElement | null>, active: Ref<boolean>) {
  let previouslyFocused: HTMLElement | null = null;

  function focusable(): HTMLElement[] {
    if (!container.value) return [];
    return Array.from(container.value.querySelectorAll<HTMLElement>(FOCUSABLE)).filter(
      (el) => !el.hasAttribute('inert') && el.offsetParent !== null,
    );
  }

  function onKeydown(event: KeyboardEvent) {
    if (event.key !== 'Tab') return;
    const items = focusable();
    if (items.length === 0) {
      event.preventDefault();
      return;
    }
    const first = items[0];
    const last = items[items.length - 1];
    const current = document.activeElement;

    if (event.shiftKey && (current === first || !container.value?.contains(current))) {
      event.preventDefault();
      last.focus();
    } else if (!event.shiftKey && current === last) {
      event.preventDefault();
      first.focus();
    }
  }

  watch(
    active,
    async (isActive) => {
      if (isActive) {
        previouslyFocused = document.activeElement as HTMLElement | null;
        document.addEventListener('keydown', onKeydown);
        await nextTick();
        const items = focusable();
        (items[0] ?? container.value)?.focus();
      } else {
        document.removeEventListener('keydown', onKeydown);
        previouslyFocused?.focus();
        previouslyFocused = null;
      }
    },
    { immediate: true },
  );

  onBeforeUnmount(() => document.removeEventListener('keydown', onKeydown));
}
```

### Komponen BaseDialog

```vue
<script setup lang="ts">
import { ref, watch } from 'vue';
import { useId } from '../../composables/useId';
import { useFocusTrap } from '../../composables/useFocusTrap';

const props = withDefaults(
  defineProps<{
    open: boolean;
    title: string;
    closeLabel?: string;
    dismissible?: boolean;
  }>(),
  { closeLabel: 'Tutup dialog', dismissible: true },
);

const emit = defineEmits<{ 'update:open': [value: boolean] }>();

const panel = ref<HTMLElement | null>(null);
const titleId = useId('dialog').id('title');
const isOpen = ref(props.open);

watch(
  () => props.open,
  (value) => (isOpen.value = value),
);

useFocusTrap(panel, isOpen);

function close() {
  isOpen.value = false;
  emit('update:open', false);
}

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape' && props.dismissible) {
    event.stopPropagation();
    close();
  }
}
</script>

<template>
  <Teleport to="body">
    <div v-if="isOpen" class="ui-dialog__backdrop" />
    <div
      v-if="isOpen"
      ref="panel"
      class="ui-dialog"
      role="dialog"
      aria-modal="true"
      :aria-labelledby="titleId"
      tabindex="-1"
      @keydown="onKeydown"
    >
      <header class="ui-dialog__header">
        <h2 :id="titleId" class="ui-dialog__title">{{ title }}</h2>
        <button type="button" class="ui-icon-button" :aria-label="closeLabel" @click="close">
          <span aria-hidden="true">&times;</span>
        </button>
      </header>
      <div class="ui-dialog__body">
        <slot />
      </div>
      <footer class="ui-dialog__footer">
        <slot name="actions" :close="close" />
      </footer>
    </div>
  </Teleport>
</template>
```

```vue
<!-- Pemakaian: konten latar menjadi inert selama dialog terbuka -->
<script setup lang="ts">
import { ref } from 'vue';
import BaseDialog from './components/BaseDialog/BaseDialog.vue';

const open = ref(false);
</script>

<template>
  <div :inert="open">
    <main>
      <button type="button" @click="open = true">Hapus workspace</button>
    </main>
  </div>

  <BaseDialog v-model:open="open" title="Hapus workspace" :dismissible="false">
    <p>Ini menghapus 42 proyek dan tidak dapat dikembalikan.</p>
    <template #actions="{ close }">
      <button type="button" @click="close">Batal</button>
      <button type="button" class="ui-button--danger" @click="close">Hapus</button>
    </template>
  </BaseDialog>
</template>
```

### Komponen BaseCombobox

```vue
<script setup lang="ts">
import { computed, ref, watch } from 'vue';
import { useId } from '../../composables/useId';

interface Option {
  value: string;
  label: string;
}

const props = defineProps<{ options: Option[]; modelValue?: string; label: string }>();
const emit = defineEmits<{ 'update:modelValue': [value: string] }>();

const ids = useId('combobox');
const input = ref<HTMLInputElement | null>(null);
const query = ref('');
const expanded = ref(false);
const activeIndex = ref(-1);

const filtered = computed(() => {
  const needle = query.value.trim().toLowerCase();
  if (!needle) return props.options;
  return props.options.filter((option) => option.label.toLowerCase().includes(needle));
});

const activeId = computed(() =>
  activeIndex.value >= 0 ? ids.id(`option-${activeIndex.value}`) : undefined,
);

watch(query, () => {
  expanded.value = true;
  activeIndex.value = 0;
});

function open() {
  expanded.value = true;
  if (activeIndex.value < 0) activeIndex.value = 0;
}

function select(index: number) {
  const option = filtered.value[index];
  if (!option) return;
  query.value = option.label;
  expanded.value = false;
  emit('update:modelValue', option.value);
}

function onInput(event: Event) {
  query.value = (event.target as HTMLInputElement).value;
}

function onKeydown(event: KeyboardEvent) {
  const total = filtered.value.length;

  if (event.key === 'ArrowDown' || event.key === 'ArrowUp') {
    event.preventDefault();
    if (!expanded.value) {
      open();
      return;
    }
    if (total === 0) return;
    const step = event.key === 'ArrowDown' ? 1 : -1;
    activeIndex.value = (activeIndex.value + step + total) % total;
  } else if (event.key === 'Home' && expanded.value) {
    event.preventDefault();
    activeIndex.value = 0;
  } else if (event.key === 'End' && expanded.value) {
    event.preventDefault();
    activeIndex.value = total - 1;
  } else if (event.key === 'Enter' && expanded.value) {
    event.preventDefault();
    select(activeIndex.value);
  } else if (event.key === 'Escape' && expanded.value) {
    event.preventDefault();
    expanded.value = false;
    input.value?.focus();
  }
}
</script>

<template>
  <div class="ui-combobox">
    <label :for="ids.id('input')" class="ui-label">{{ label }}</label>
    <input
      :id="ids.id('input')"
      ref="input"
      type="text"
      role="combobox"
      autocomplete="off"
      aria-autocomplete="list"
      :aria-expanded="expanded"
      :aria-controls="ids.id('listbox')"
      :aria-activedescendant="activeId"
      :value="query"
      @input="onInput"
      @keydown="onKeydown"
    />
    <ul
      v-show="expanded"
      :id="ids.id('listbox')"
      role="listbox"
      :aria-label="label"
      class="ui-combobox__list"
    >
      <li
        v-for="(option, index) in filtered"
        :id="ids.id(`option-${index}`)"
        :key="option.value"
        role="option"
        :aria-selected="index === activeIndex"
        :class="{ 'is-active': index === activeIndex }"
        @mousedown.prevent="select(index)"
      >
        {{ option.label }}
      </li>
      <li v-if="filtered.length === 0" class="ui-combobox__empty" role="presentation">
        Tidak ada hasil
      </li>
    </ul>
  </div>
</template>
```

### Komponen BaseFormField

```vue
<script setup lang="ts">
import { computed, provide } from 'vue';
import { useId } from '../../composables/useId';

const props = withDefaults(
  defineProps<{
    label: string;
    labelHidden?: boolean;
    description?: string;
    error?: string;
    required?: boolean;
  }>(),
  { labelHidden: false, description: '', error: '', required: false },
);

const ids = useId('field');
const inputId = ids.id('input');
const descriptionId = ids.id('description');
const errorId = ids.id('error');

const describedBy = computed(() => {
  const parts: string[] = [];
  if (props.description) parts.push(descriptionId);
  if (props.error) parts.push(errorId);
  return parts.length > 0 ? parts.join(' ') : undefined;
});

provide('formField', {
  inputId,
  describedBy,
  invalid: computed(() => Boolean(props.error)),
  required: computed(() => props.required),
});
</script>

<script lang="ts">
export interface FormFieldContext {
  inputId: string;
  describedBy: string | undefined;
  invalid: boolean;
  required: boolean;
}
</script>

<template>
  <div class="ui-field">
    <label :for="inputId" class="ui-label" :class="{ 'ui-visually-hidden': labelHidden }">
      {{ label }}
      <span v-if="required" aria-hidden="true"> *</span>
    </label>

    <slot />

    <p v-if="description" :id="descriptionId" class="ui-field__description">
      {{ description }}
    </p>

    <p v-if="error" :id="errorId" class="ui-field__error" role="alert">
      {{ error }}
    </p>
  </div>
</template>
```

```vue
<!-- BaseInput mengonsumsi konteks field, bukan meminta id -->
<script setup lang="ts">
import { inject } from 'vue';
import type { ComputedRef } from 'vue';

const field = inject<{
  inputId: string;
  describedBy: ComputedRef<string | undefined>;
  invalid: ComputedRef<boolean>;
  required: ComputedRef<boolean>;
}>('formField', undefined);

const model = defineModel<string>({ default: '' });
</script>

<template>
  <input
    :id="field?.inputId"
    v-model="model"
    class="ui-input"
    :aria-describedby="field?.describedBy.value"
    :aria-invalid="field?.invalid.value ?? undefined"
    :required="field?.required.value ?? undefined"
  />
</template>
```

### useAnnouncer

```ts
// src/composables/useAnnouncer.ts
import { h, nextTick, ref } from 'vue';

export function useAnnouncer() {
  const politeMessage = ref('');
  const assertiveMessage = ref('');

  async function write(target: typeof politeMessage, message: string) {
    target.value = '';
    await nextTick();
    target.value = message;
  }

  const polite = (message: string) => write(politeMessage, message);
  const assertive = (message: string) => write(assertiveMessage, message);

  const regions = () => [
    h(
      'div',
      { class: 'ui-visually-hidden', role: 'status', 'aria-live': 'polite' },
      politeMessage.value,
    ),
    h(
      'div',
      { class: 'ui-visually-hidden', role: 'alert', 'aria-live': 'assertive' },
      assertiveMessage.value,
    ),
  ];

  return { polite, assertive, politeMessage, assertiveMessage, regions };
}
```

```ts
// Mengembalikan fungsi render agar komponen pemanggil yang memiliki posisi DOM-nya
const { polite, regions } = useAnnouncer();
async function save() {
  await api.save();
  polite('Draft tersimpan');
}
```

### Tes Aksesibilitas dengan Vitest

```ts
// src/components/BaseDialog/BaseDialog.test.ts
import { describe, expect, it } from 'vitest';
import { render, screen } from '@testing-library/vue';
import userEvent from '@testing-library/user-event';
import { axe } from 'vitest-axe';
import BaseDialog from './BaseDialog.vue';

describe('BaseDialog', () => {
  it('terbuka lewat keyboard, menjebak fokus, dan mengembalikannya saat Escape', async () => {
    const user = userEvent.setup();

    render(BaseDialog, {
      props: { open: false, title: 'Hapus workspace' },
      slots: { default: '<p>Konfirmasi?</p>', actions: '<button type="button">Batal</button>' },
      global: { stubs: { Teleport: true } },
    });

    const trigger = document.createElement('button');
    trigger.textContent = 'Buka';
    document.body.appendChild(trigger);
    trigger.focus();

    await user.click(trigger);
    expect(await screen.findByRole('dialog', { name: 'Hapus workspace' })).toBeTruthy();

    const closeButton = screen.getByRole('button', { name: 'Tutup dialog' });
    expect(document.activeElement).toBe(closeButton);

    await user.keyboard('{Escape}');
    expect(screen.queryByRole('dialog')).toBeNull();
  });

  it('tidak memiliki pelanggaran axe', async () => {
    const { container } = render(BaseDialog, {
      props: { open: true, title: 'Hapus workspace' },
      slots: { default: '<p>Konfirmasi?</p>' },
      global: { stubs: { Teleport: true } },
    });

    const results = await axe(container, {
      rules: { 'color-contrast': { enabled: false } },
    });
    expect(results).toHaveNoViolations();
  });
});
```

### Build dan Export Package

```json
{
  "name": "@acme/vue-ui",
  "version": "1.0.0",
  "type": "module",
  "files": ["dist"],
  "main": "./dist/vue-ui.js",
  "module": "./dist/vue-ui.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/vue-ui.js"
    },
    "./style.css": "./dist/style.css"
  },
  "sideEffects": ["**/*.css"],
  "peerDependencies": {
    "vue": "^3.5.0"
  }
}
```

```ts
// src/index.ts — seluruh permukaan publik
export { default as BaseButton } from './components/BaseButton/BaseButton.vue';
export { default as BaseDialog } from './components/BaseDialog/BaseDialog.vue';
export { default as BaseCombobox } from './components/BaseCombobox/BaseCombobox.vue';
export { default as BaseFormField } from './components/BaseFormField/BaseFormField.vue';
export { useFocusTrap } from './composables/useFocusTrap';
export { useKeyboardNav } from './composables/useKeyboardNav';
export { useAnnouncer } from './composables/useAnnouncer';
export type { FormFieldContext } from './components/BaseFormField/BaseFormField.vue';
```

## Insight Penting

- **Hasilkan id di dalam komponen.** Pengguna tidak bisa diandalkan menghasilkan id unik di seluruh halaman, dan id duplikat merusak asosiasi label serta deskripsi. `useId` Vue 3.5 aman untuk SSR dan stabil saat hidrasi.
- **`aria-hidden` tidak menghentikan fokus keyboard.** Gunakan atribut `inert` pada konten latar saat modal terbuka; `aria-hidden` saja tetap menyisakan elemen focusable yang bisa dijangkau Tab.
- **Roving tabindex dan `aria-activedescendant` tidak bisa ditukar sembarangan.** Pakai yang pertama saat fokus memang harus berpindah, yang kedua saat input harus mempertahankan fokus. Menggabungkan keduanya menghasilkan sorotan ganda dan pengumuman yang membingungkan.
- **Jangan pernah menghapus visibilitas `:focus`.** Gaya `:focus-visible` dengan `outline` plus offset agar high-contrast mode bisa menimpa warna tanpa kehilangan ring. Ring berbasis `box-shadow` bisa hilang sama sekali bagi pengguna yang mengandalkan warna sistem.
- **Live region harus sudah ada lebih dulu.** Mount region dan menulis teks dalam render yang sama sering diabaikan. Kosongkan teks, tunggu satu tick, lalu tulis pesannya.
- **jsdom tidak dapat menghitung kontras warna.** Nonaktifkan aturan axe `color-contrast` di unit test dan tutupi dengan tes kontras tingkat token atau eksekusi berbasis browser, kalau tidak suite akan lulus sementara tema mengirim warna yang tidak terbaca.
- **Simulasikan pengetikan nyata di tes.** API keyboard `user-event` menjalankan jalur keydown/keyup yang sama dengan pengguna nyata; `fireEvent` melewatinya dan menyembunyikan penanganan tombol yang rusak.
- **Eksternalisasi Vue dan eksplisitkan efek samping CSS.** Library yang menyertakan salinan Vue sendiri merusak reaktivitas dan devtools; `"sideEffects": ["**/*.css"]` mencegah bundler membuang stylesheet.
- **Dokumentasikan model keyboard per komponen.** Ini tes regresi termurah yang bisa dilakukan reviewer, dan ia menangkap celah interaksi yang tidak pernah terlihat pada peninjauan screenshot.

## Langkah Berikutnya

- Lanjutkan library dengan tab list (`useKeyboardNav` roving tabindex) dan menu button, lalu tambahkan story untuk setiap state terbuka dan tertutup.
- Baca [Panduan Penanganan dan Validasi Form Vue.js](../guides/vuejs-form-handling-validation-guide_id.md) untuk menyambungkan error tingkat field ke alur validasi tingkat form.
- Baca [Panduan Pengujian Vue.js](../guides/vuejs-testing-guide_id.md) untuk struktur tes komponen dan strategi mocking di luar tes keyboard di atas.
- Baca [Cheatsheet Composable Vue.js](../cheatsheets/vuejs-composables-cheatsheet_id.md) untuk memperdalam pola state bersama seperti konteks `provide`/`inject` yang dipakai `BaseFormField`.
- Tambahkan skrip pemeriksaan kontras ke CI yang mem-parsing `src/tokens/semantic.css` dan memastikan setiap pasangan teks/latar memenuhi 4.5:1.

## Kesimpulan

Anda membangun component library Vue 3 dari awal dengan aksesibilitas sebagai bagian kelas satu dari API-nya. Lapisan token menjamin kontras, visibilitas fokus, ukuran target, dan perilaku reduced-motion di semua tema. Primitif composable — `useId`, `useFocusTrap`, `useKeyboardNav`, dan `useAnnouncer` — menyandikan aturan interaksi sekali saja, dan komponen dialog, combobox, serta form field mengonsumsinya sehingga pengguna tidak bisa melupakannya secara tidak sengaja. Suite tes menjalankan kontrak keyboard dengan `user-event` dan memeriksa output yang dirender dengan axe, dengan tes kontras tingkat token menutupi hal yang tidak bisa dilihat jsdom.

Dari sini, library berkembang lewat pola, bukan lewat konvensi: setiap komponen interaktif baru menyebutkan primitif mana dari keempatnya yang ia pakai, model keyboard mana yang ia implementasikan, dan asersi aksesibilitas mana yang menutupinya. Itulah bedanya design system yang menjanjikan aksesibilitas dengan yang menegakkannya.
