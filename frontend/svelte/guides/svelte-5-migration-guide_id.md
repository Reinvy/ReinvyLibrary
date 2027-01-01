---
title: "Panduan Migrasi Svelte 5"
description: "Panduan bertahap dan aman untuk produksi untuk memigrasikan basis kode Svelte 4 dan SvelteKit yang sudah ada ke Svelte 5 — mengaudit sintaks legacy, memperbarui toolchain, menjalankan codemod resmi, mengonversi props, reaktivitas, event, slot, dan store ke runes, serta memverifikasi peluncuran dengan type check, pengujian, dan keamanan rollback."
category: "frontend"
technology: "svelte"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Migrasi Svelte 5

## Pendahuluan

Svelte 5 mengganti reaktivitas berbasis penugasan milik compiler dengan runes: primitif `$state`, `$derived`, `$effect`, dan `$props` yang eksplisit, yang dijalankan di atas graph sinyal pada runtime. Keuntungannya adalah pembaruan yang lebih terukur, inferensi TypeScript yang lebih baik, snippet sebagai pengganti slot, dan runtime yang lebih kecil — namun migrasinya menyentuh setiap lapisan aplikasi: input komponen, kontrak event, komposisi template, state tingkat modul, dan API komponen secara programatik.

Bagian yang penting: Svelte 5 mempertahankan **legacy mode**. Komponen yang tidak memakai runes akan dikompilasi persis seperti di Svelte 4, sehingga Anda tidak perlu mengonversi seluruh basis kode dalam satu commit. Panduan ini memperlakukan migrasi sebagai dua proyek yang dapat dipisahkan: memperbarui platform (Svelte 5 terpasang, SvelteKit 2, Vite, pustaka pengujian) sementara semua komponen masih berjalan di legacy mode, lalu mengonversi komponen ke runes dalam batch yang ditinjau satu per satu. Urutan itulah yang membuat diff tetap dapat ditinjau dan rollback menjadi sepele.

Alur kerja di bawah ini mengasumsikan aplikasi nyata yang tidak kecil — puluhan hingga ratusan file `.svelte`, route SvelteKit, store bersama, dan suite pengujian yang sudah ada. Proyek sampingan yang kecil bisa melewati saran batch; konversi sintaksnya tetap berlaku.

## Praktik Terbaik

### 1. Pisahkan Pembaruan Menjadi Dua Fase

Fase satu memperbarui dependensi dan konfigurasi build serta membiarkan setiap komponen berjalan di legacy mode. Fase dua mengonversi komponen, satu direktori atau satu fitur sekaligus, ke runes mode. Saat bug muncul setelah fase satu, Anda tahu sumbernya toolchain; saat muncul setelah satu batch di fase dua, Anda tahu komponen mana penyebabnya. Menggabungkan kedua fase menghapus sinyal tersebut dan mengubah satu siang yang buruk menjadi satu minggu yang buruk.

### 2. Baca Breaking Changes Sebelum Menyentuh Kode

Sejumlah API Svelte 4 sudah deprecated atau dihapus di Svelte 5, dan mengetahui daftarnya sejak awal mencegah Anda "memperbaiki" error kompilasi dengan workaround yang nanti dihapus:

- `new Component(...)`, `$set`, `$on`, dan `$destroy` digantikan oleh `mount()` dan `unmount()` dari `svelte`.
- `createEventDispatcher` deprecated dan digantikan callback props.
- `beforeUpdate` dan `afterUpdate` deprecated dan digantikan `$effect.pre` serta `$effect`.
- `<svelte:component>` dan `<svelte:self>` deprecated: komponen kini dinamis secara default, dan komponen bisa mengimpor dirinya sendiri.
- `$$props`, `$$restProps`, dan `$$slots` punya padanan era runes di `$props()`.
- `<slot>` digantikan snippet dan `{@render}`.

### 3. Migrasikan Komponen Daun Sebelum Kontainer

Konversi dulu komponen yang tidak punya anak: tombol, input, badge, formatter. Kontrak prop dan event mereka adalah daun dari pohon dependensi, jadi ketika sebuah anak berubah dari `createEventDispatcher` ke callback props, Anda hanya perlu memperbarui call site yang memang sudah Anda sentuh. Bekerja dari atas ke bawah berarti setiap perubahan parent menunggu kontrak anak yang belum selesai.

### 4. Biarkan Codemod Mengerjakan Pekerjaan Mekanis, Lalu Tinjau Setiap Hunk

`npx sv migrate runes` menulis ulang `export let` menjadi `$props()`, pernyataan `$:` menjadi `$derived` atau `$effect`, dan `on:click` menjadi `onclick`. Ini sangat menghemat waktu dan bukan pengganti peninjauan. Codemod tidak bisa membedakan nilai turunan dari efek samping, jadi kadang ia menghasilkan `$effect` yang menulis ke state — cara paling umum aplikasi hasil migrasi berakhir dengan infinite update loop. Baca diff setiap file yang dikonversi sebelum Anda commit.

### 5. Utamakan `$derived` daripada `$effect` untuk Nilai Turunan

Jika sebuah nilai dapat dihitung dari nilai lain, ia derived, bukan effect. Menulis `let total = $state(0); $effect(() => { total = price * qty; });` membuat render pass tambahan, penulisan state di dalam effect, dan kelas bug urutan yang tidak ada di Svelte 4. `let total = $derived(price * qty);` adalah satu pembacaan reaktif. Sisakan `$effect` untuk efek samping yang sungguhan: berinteraksi dengan DOM, logging, manajemen langganan, timer, dan widget pihak ketiga.

### 6. Deklarasikan Input Komponen dengan `$props()`, Termasuk Rest Props

`export let` menjadi satu pernyataan destrukturisasi. Rest props datang dari destrukturisasi yang sama, sehingga `$$restProps` hilang sepenuhnya dan seluruh permukaan input komponen terlihat di satu tempat:

```svelte
<script>
  let { variant = "primary", disabled = false, ...rest } = $props();
</script>
```

Memberi tipe pada props dengan interface memberi Anda pemeriksaan saat kompilasi tanpa deklarasi `$$Props` terpisah.

### 7. Ganti `createEventDispatcher` dengan Callback Props

Callback props bertipe, mudah dicari dengan grep, dan tidak membutuhkan instance dispatcher. Mereka juga berperilaku seperti JavaScript biasa, sehingga tree-shaking, alat refactor, dan type checker semuanya memahaminya. Interaksi dua arah menjadi prop `bindable`, bukan event `change` yang harus dilanggani parent.

### 8. Konversi Slot ke Snippet Secara Progresif

Snippet menggantikan `<slot>` dan kemampuannya lebih luas: bisa diteruskan ke lebih dari satu tempat, dirender secara rekursif, dan diperlakukan sebagai nilai. Konversi dulu slot default ke snippet `children`, lalu slot bernama ke prop snippet bernama, lalu slot yang mengekspos props ke snippet yang menerima parameter. Urutan itu menjaga setiap tinjauan tetap kecil.

### 9. Pertahankan Store untuk State Lintas Modul Sampai Modul Runes Terbukti

Auto-subscription dengan `$store` tetap berfungsi di dalam komponen pada runes mode, jadi arsitektur berbasis store tidak menghalangi migrasi. Konversi state tingkat modul menjadi class di file `.svelte.ts` hanya di tempat Anda butuh reaktivitas di luar komponen, dan lakukan setelah migrasi komponen hijau — bukan dalam batch yang sama.

### 10. Jangan Mencampur Sintaks Legacy dan Runes dalam Satu Komponen

Komponen yang memakai satu rune saja akan dikompilasi dalam runes mode, dan di runes mode fitur legacy menjadi error keras: `export let`, `$:`, `on:click`, `$$props`, dan `<slot>` semuanya gagal dikompilasi. Itu fitur — mencegah file setengah termigrasi — tetapi berarti konversi komponen bersifat semua atau tidak sama sekali. Jika sebuah file terlalu berantakan untuk diselesaikan dalam satu langkah, biarkan di legacy mode dan konversi nanti daripada meninggalkan campuran kedua gaya.

### 11. Paksa Runes Mode di CI Sebelum Menyatakan Selesai

Selama migrasi, deteksi otomatis per file praktis: komponen tanpa runes diam-diam tetap di legacy mode, jadi tidak ada yang rusak. Di akhir, set `compilerOptions.runes: true` di `svelte.config.js`. Itu mengubah setiap komponen legacy yang terlupakan menjadi error kompilasi, satu-satunya cara andal menemukan file yang tidak tersentuh siapa pun.

### 12. Jadikan Type Check, Pengujian, dan Visual Diff sebagai Gerbang

`$derived` dan `$effect` punya timing berbeda dari pernyataan `$:`, dan sebuah komponen bisa tampak identik di unit test namun berperilaku berbeda di browser. Lewatkan setiap batch hanya jika `svelte-check`, suite Vitest yang ada, pengujian end-to-end Playwright, dan — untuk komponen design system — snapshot screenshot yang diambil sebelum batch, semuanya hijau.

### 13. Pertahankan Jalur Rollback

Migrasikan di branch per fase, rilis pembaruan platform secara terpisah, dan hindari menggabungkan pekerjaan fitur dalam rilis yang sama. Jika migrasi runes berada di belakang feature flag atau pemisahan level route, regresi menjadi revert, bukan insiden. Jaga commit migrasi cukup kecil agar `git revert` menjadi opsi yang realistis.

## Langkah Implementasi

### Langkah 1: Audit Sintaks Legacy

Ukur besarnya pekerjaan sebelum menyentuh kode. Hitung berapa banyak komponen memakai setiap konstruksi legacy agar Anda bisa mengurutkan pekerjaan dan memperkirakannya:

```bash
# Inventaris komponen
find src -name "*.svelte" | wc -l

# Konstruksi legacy, dihitung per pola
grep -rl "export let" src --include="*.svelte" | wc -l
grep -rl '\$:' src --include="*.svelte" | wc -l
grep -rl "on:" src --include="*.svelte" | wc -l
grep -rl "createEventDispatcher" src --include="*.svelte" | wc -l
grep -rl "<slot" src --include="*.svelte" | wc -l
grep -rl "svelte:component" src --include="*.svelte" | wc -l
grep -rl '\$\$props\|\$\$restProps\|\$\$slots' src --include="*.svelte" | wc -l
```

Catat angkanya. Basis kode dengan 40 komponen yang memakai `export let` tanpa dispatcher adalah pekerjaan mekanis satu sore; basis kode dengan 200 komponen dan design system yang berat slot adalah proyek beberapa hari yang layak mendapat branch dan jadwal sendiri.

Catat juga baseline pengujian — `npm run check`, `npm test`, `npm run test:e2e` — agar Anda bisa membedakan kegagalan yang sudah ada sebelumnya dari regresi migrasi.

### Langkah 2: Perbarui Toolchain dalam Legacy Mode

Pasang versi baru tanpa menyentuh kode komponen. SvelteKit 2 membutuhkan Vite 5 dan Node 18.17 atau lebih baru, dan pustaka pengujian membutuhkan mayor yang cocok:

```bash
npm install -D svelte@latest svelte-check@latest
npm install -D @sveltejs/kit@latest @sveltejs/vite-plugin-svelte@latest vite@latest
npm install -D @testing-library/svelte@latest vitest@latest
npm install
npm run check
```

Pada titik ini setiap komponen masih dikompilasi dalam legacy mode. Perbaiki hanya apa yang rusak karena pembaruan toolchain — konfigurasi Vite, opsi plugin, import adapter, sesekali peringatan `svelte:component` — lalu commit sebagai perubahan tersendiri. Jika pengujian hijau, pembaruan platform selesai dan sisa panduan ini murni tambahan.

### Langkah 3: Jalankan Migration CLI Resmi

CLI `sv` menyertakan dua migrasi yang relevan di sini. `svelte-5` memperbarui scaffolding proyek dan menulis ulang sintaks yang tidak ambigu; `runes` mengonversi komponen satu per satu:

```bash
npx sv migrate svelte-5
npx sv migrate runes
```

Baca keluaran CLI dengan cermat: ia mendaftar file yang tidak bisa dikonversi otomatis dan mencetak langkah manual untuk masing-masing. Commit keluaran codemod sebagai satu commit terisolasi agar kebisingannya tidak bercampur dengan perbaikan Anda sendiri.

### Langkah 4: Aktifkan Runes Mode per File Selama Konversi

Deteksi otomatis adalah default di Svelte 5 — komponen yang memakai runes berada di runes mode, yang tidak memakainya di legacy mode. Jika Anda ingin sinyal eksplisit saat mengonversi permukaan yang besar, paksa runes per komponen dengan opsi komponen:

```svelte
<!-- src/lib/components/Badge.svelte -->
<svelte:options runes={true} />

<script>
  let { label, tone = "neutral" } = $props();
</script>
```

Lalu, di akhir migrasi, tegakkan untuk seluruh proyek:

```js
// svelte.config.js
export default {
  compilerOptions: {
    runes: true
  }
};
```

Dengan flag global menyala, komponen mana pun yang masih memakai `export let`, `$:`, atau `on:` akan gagal build alih-alih diam-diam dikompilasi di legacy mode.

### Langkah 5: Konversi Props, Rest Props, dan Nilai Bindable

Konversi deklarasi `export let` menjadi satu destrukturisasi `$props()`, dan tandai nilai yang boleh di-bind oleh parent dengan `$bindable()`:

```svelte
<!-- Sebelum -->
<script>
  export let value = 0;
  export let label;
  export let disabled = false;
</script>
```

```svelte
<!-- Sesudah -->
<script>
  let {
    value = $bindable(0),
    label,
    disabled = false,
    ...rest
  } = $props();
</script>

<label>
  <input type="number" bind:value disabled={disabled} {...rest} />
  {label}
</label>
```

Dua detail kecil penting. Prop `$bindable()` membutuhkan nilai default agar komponen tetap berfungsi saat parent tidak melakukan bind; dan `$$restProps` menjadi pola rest `...rest` yang lalu kita sebar ke elemen — `<input {...rest} />`. Props bertipe biasanya diletakkan dalam interface:

```ts
<script lang="ts">
  interface Props {
    value?: number;
    label: string;
    disabled?: boolean;
  }

  let { value = $bindable(0), label, disabled = false }: Props = $props();
</script>
```

### Langkah 6: Tulis Ulang Pernyataan Reaktif

Setiap pernyataan `$:` adalah nilai turunan atau efek samping, dan codemod hanya menduganya. Pilah sendiri:

```svelte
<!-- Sebelum -->
<script>
  export let items = [];
  export let query = "";

  $: filtered = items.filter((item) =>
    item.name.toLowerCase().includes(query.toLowerCase())
  );

  $: total = filtered.reduce((sum, item) => sum + item.price, 0);

  $: console.log("filter changed", filtered.length);
</script>
```

```svelte
<!-- Sesudah -->
<script>
  let { items = [], query = "" } = $props();

  const filtered = $derived(
    items.filter((item) =>
      item.name.toLowerCase().includes(query.toLowerCase())
    )
  );

  const total = $derived.by(() => {
    let sum = 0;
    for (const item of filtered) sum += item.price;
    return sum;
  });

  $effect(() => {
    console.log("filter changed", filtered.length);
  });
</script>
```

Gunakan `$derived.by()` saat perhitungannya lebih dari sekadar ekspresi. Gunakan `$effect.pre()` saat efek samping harus berjalan sebelum DOM diperbarui. Dan saat sebuah effect membaca nilai yang tidak boleh menjadi dependensi, bungkus pembacaan itu dengan `untrack()`:

```svelte
<script>
  import { untrack } from "svelte";

  let { startingValue = 0 } = $props();
  let count = $state(0);

  $effect(() => {
    // Hanya reset saat startingValue berubah, tanpa melacak count
    count = untrack(() => startingValue);
  });
</script>
```

Jika codemod menghasilkan effect yang hanya tugasnya menugaskan state, ganti dengan `$derived` sebelum melanjutkan.

### Langkah 7: Ganti Handler Event dan Dispatcher

Atribut event menggantikan direktif `on:`, dan modifier menjadi kode inline di dalam handler:

```svelte
<!-- Sebelum -->
<form on:submit|preventDefault={handleSubmit}>
  <button type="button" on:click|stopPropagation={() => (open = false)}>Tutup</button>
</form>
```

```svelte
<!-- Sesudah -->
<form onsubmit={(event) => { event.preventDefault(); handleSubmit(event); }}>
  <button type="button" onclick={(event) => { event.stopPropagation(); open = false; }}>Tutup</button>
</form>
```

Event komponen menjadi callback props. Anak yang melakukan dispatch `select` kini menjadi anak dengan prop `onSelect`:

```svelte
<!-- Anak: sebelum -->
<script>
  import { createEventDispatcher } from "svelte";
  export let item;
  const dispatch = createEventDispatcher();
</script>
<button on:click={() => dispatch("select", { id: item.id })}>
  {item.name}
</button>
```

```svelte
<!-- Anak: sesudah -->
<script>
  let { item, onSelect } = $props();
</script>
<button onclick={() => onSelect?.(item.id)}>
  {item.name}
</button>
```

```svelte
<!-- Parent -->
<ItemButton {item} onSelect={(id) => (selectedId = id)} />
```

Penggantian nama yang sama berlaku untuk `<svelte:window>`, `<svelte:document>`, dan `<svelte:body>`: `on:keydown` menjadi `onkeydown`. Jika Anda masih perlu memancarkan event DOM dari anak, kirim langsung dengan `element.dispatchEvent(new CustomEvent(...))` alih-alih dispatcher yang sudah deprecated.

### Langkah 8: Ubah Slot Menjadi Snippet

Mulai dari slot default. Snippet `children` adalah nama konvensionalnya, dan merendernya cukup satu ekspresi `{@render}`:

```svelte
<!-- Card.svelte: sebelum -->
<div class="card">
  <header><slot name="header" /></header>
  <div class="card-body"><slot /></div>
</div>
```

```svelte
<!-- Card.svelte: sesudah -->
<script>
  let { header, children } = $props();
</script>

<div class="card">
  <header>{#if header}{@render header()}{/if}</header>
  <div class="card-body">{@render children()}</div>
</div>
```

Call site mengirim snippet dengan cara yang sama seperti mengirim konten slot:

```svelte
<Card>
  {#snippet header()}
    <h2>Tagihan</h2>
  {/snippet}
  <p>Invoice Anda sudah siap.</p>
</Card>
```

Slot yang mengekspos props menjadi snippet yang menerima parameter, dan `<svelte:fragment slot="row">` menjadi `{#snippet row(item)}`:

```svelte
<!-- Parent: sebelum -->
<List {rows} let:item>
  <svelte:fragment slot="row">
    <span>{item.label}</span>
  </svelte:fragment>
</List>
```

```svelte
<!-- Parent: sesudah -->
<List {rows}>
  {#snippet row(item)}
    <span>{item.label}</span>
  {/snippet}
</List>
```

Di anak, render snippet dengan argumennya: `{@render row(item)}`. Saat komponen sebelumnya memakai `$$slots.row` untuk memutuskan apakah area opsional dirender, periksa keberadaan prop snippet-nya: `{#if row}{@render row(item)}{/if}`.

### Langkah 9: Perbaiki API Komponen, Komponen Dinamis, dan Mounting Programatik

`<svelte:component this={Selected} />` tidak lagi diperlukan — nilai komponen bisa dirender langsung — dan `<svelte:self>` digantikan impor komponen di blok script-nya sendiri:

```svelte
<!-- Sebelum -->
<svelte:component this={Selected} {item} />
```

```svelte
<!-- Sesudah -->
<Selected {item} />
```

```svelte
<!-- Tree.svelte: referensi diri -->
<script>
  import Tree from "./Tree.svelte";
  let { node } = $props();
</script>

{#if node.children?.length}
  {#each node.children as child (child.id)}
    <Tree node={child} />
  {/each}
{/if}
```

Instansiasi komponen secara programatik juga berubah. Semua yang memanggil `new Widget({ target })` — pengujian, widget island, manajer modal — berpindah ke API mount:

```ts
// Sebelum
import Widget from "./Widget.svelte";
const widget = new Widget({ target: document.getElementById("root"), props: { count: 0 } });
widget.$destroy();

// Sesudah
import { mount, unmount } from "svelte";
import Widget from "./Widget.svelte";
const widget = mount(Widget, { target: document.getElementById("root"), props: { count: 0 } });
unmount(widget);
```

### Langkah 10: Migrasikan Store dan State Bersama

Auto-subscription `$store` tetap berfungsi di dalam komponen, jadi biarkan state berbasis store sampai batch komponen hijau. Di luar komponen — handler event, modul helper, pembungkus API — Anda tidak bisa memakai prefix `$`. Baca nilainya dengan `get()` atau lakukan langganan eksplisit:

```ts
import { get } from "svelte/store";
import { session } from "$lib/stores/session";

export function authorizationHeader(): string {
  const token = get(session)?.token;
  return token ? `Bearer ${token}` : "";
}
```

Di tempat Anda ingin state reaktif bersama tanpa store, gunakan class di modul `.svelte.ts`. Runes berfungsi di scope modul pada file dengan ekstensi tersebut:

```ts
// src/lib/state/cart.svelte.ts
export class Cart {
  items = $state<CartItem[]>([]);

  count = $derived(this.items.length);
  total = $derived(this.items.reduce((sum, item) => sum + item.price * item.qty, 0));

  add(item: CartItem) {
    const existing = this.items.find((entry) => entry.id === item.id);
    if (existing) {
      existing.qty += item.qty;
    } else {
      this.items.push(item);
    }
  }
}

export const cart = new Cart();
```

Konsumen mengimpor `cart` dan membaca `cart.total` — tanpa boilerplate langganan. Pertahankan versi store sampai migrasi komponen selesai agar Anda tidak men-debug dua sistem reaktif sekaligus.

### Langkah 11: Perbarui Tipe TypeScript

Ganti tipe komponen legacy dengan padanan Svelte 5. `SvelteComponent` deprecated dan digantikan `Component`, sementara tipe prop komponen diekstrak dengan `ComponentProps`:

```ts
import type { Component, ComponentProps } from "svelte";
import Button from "$lib/components/Button.svelte";

type ButtonProps = ComponentProps<typeof Button>;

let buttonRef: Component<ButtonProps> | undefined = $state();
```

Jika sebuah komponen mendeklarasikan prop `$bindable()`, tandai opsional di interface hanya bila komponen menyediakan default — jika tidak, `bind:` milik parent akan gagal type check dengan pesan yang jelas tentang binding yang hilang. Komponen generik tetap memakai atribut `<script lang="ts" generics="T">` dan memberi tipe pada pemanggilan `$props()` dengan generic tersebut:

```svelte
<script lang="ts" generics="T">
  let { items, onPick }: { items: T[]; onPick: (item: T) => void } = $props();
</script>
```

### Langkah 12: Verifikasi dengan Type Check, Pengujian, dan Visual Diff

Jalankan semua gerbang pada setiap batch sebelum commit:

```bash
npm run check
npx vitest run
npx playwright test
```

Untuk design system atau pustaka komponen bersama, tambahkan snapshot screenshot — `toHaveScreenshot()` dari Playwright sudah cukup — dan bandingkan dengan baseline yang diambil sebelum batch. Perbedaan timing adalah regresi migrasi yang paling umum: nilai yang dulu diperbarui dalam satu microtask lewat `$:` mungkin kini diperbarui dalam dua lewat sinyal, yang mengubah jumlah render tetapi seharusnya tidak mengubah apa yang dilihat pengguna.

Jika sebuah pengujian mengimpor komponen dan memeriksa `$$slot` atau melakukan dispatch event lewat `component.$on`, perbarui harness pengujian ke API baru — `mount()`, callback props, dan `ComponentProps` — daripada mempertahankan shim kompatibilitas hanya untuk pengujian.

### Langkah 13: Nyalakan Flag Global dan Hapus Jalur Keluar Legacy

Setelah semua komponen dikonversi, set `compilerOptions.runes: true` di `svelte.config.js`, hapus setiap override `<svelte:options runes={...} />`, dan buang helper kompatibilitas yang tersisa seperti pembungkus `createEventDispatcher`. Lalu jalankan verifikasi penuh:

```bash
npm run check
npm test
npm run build
```

Build adalah ujian sesungguhnya untuk flag global: setiap file legacy yang terlupakan menjadi error kompilasi. Perbaiki satu per satu — biasanya komponen berlalu lintas rendah seperti halaman error, template email, atau sandbox demo.

### Langkah 14: Luncurkan dan Pantau Regresi Khusus Runes

Rilis pembaruan platform dan konversi runes secara terpisah, lalu pantau rilis pertama untuk mode kegagalan yang lolos dari unit test:

- **Effect yang tidak pernah tenang.** `$effect` yang menulis ke nilai yang juga dibacanya dapat berputar terus. Cari panggilan jaringan berulang atau peringatan tentang infinite update.
- **Effect tidak berjalan saat server-side rendering.** `$effect` hanya berjalan di browser; jika sebuah nilai dulu dihitung di `$:`, hitung dengan `$derived`, atau pindahkan pekerjaannya ke load function.
- **Semantik proxy pada `$state`.** Objek di `$state` diproksi, yang memutus pemeriksaan identitas dengan `===` terhadap objek asli dan dapat membingungkan pustaka pihak ketiga. Gunakan `$state.raw` untuk nilai yang tidak akan Anda mutasi dalam, dan `$state.snapshot` saat menyerahkan state ke `structuredClone`, `postMessage`, atau API non-reaktif.
- **Instance class kehilangan method.** Proksi dalam pada instance class mempertahankan prototipe, tetapi membandingkan dua salinan dengan `===` tidak lagi seperti sebelumnya; gunakan `$state.is()` saat perbandingan itu penting.

Tambahkan atau gunakan kembali pelaporan error sisi klien untuk rilis pertama setelah pengalihan agar regresi runtime terlihat dalam hitungan jam, bukan sprint berikutnya. Jika ada yang salah, revert commit konversi — pembaruan platformnya sendiri tetap rilis yang valid.

## Langkah Berikutnya

- Baca ulang cheatsheet runes sebelum mengonversi basis kode kedua: mantra untuk `$derived.by`, `$effect.pre`, `$state.raw`, dan `$state.snapshot` adalah bagian yang paling sering salah dua kali.
- Pasangkan konversi ini dengan panduan optimasi performa SvelteKit — menghapus penulisan `$effect` yang berlebihan biasanya terlihat sebagai penurunan jumlah render per interaksi yang terukur.
- Untuk peluncuran tim, jadwalkan migrasi dengan bentuk yang sama di setiap repositori agar checklist tinjauan dan flag codemod bisa dipakai bersama antar proyek.
- Simpan panduan migrasi Svelte 5 resmi di samping panduan ini; itu adalah daftar otoritatif API yang dihapus dan diperbarui setiap rilis minor.

## Kesimpulan

Migrasi Svelte 5 bukan satu perubahan besar melainkan rangkaian perubahan kecil yang dapat dikembalikan: perbarui toolchain selagi legacy mode masih menopang semuanya, konversi komponen daun lebih dulu, tinjau setiap hunk codemod, ganti pernyataan reaktif dengan `$derived` dan pakai effect hanya di tempat efek samping memang berada, ubah dispatcher menjadi callback props dan slot menjadi snippet, lalu biarkan `compilerOptions.runes: true` menemukan apa pun yang terlewat. Hasilnya adalah basis kode yang reaktivitasnya eksplisit, kontrak komponennya bertipe dan mudah dicari dengan grep, serta pengujiannya memakai API yang sama dengan produksi — dengan setiap langkah cukup kecil untuk di-revert jika rilis bermasalah.
