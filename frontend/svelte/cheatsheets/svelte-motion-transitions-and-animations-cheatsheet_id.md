---
title: "Cheat Sheet Motion, Transisi, dan Animasi Svelte"
description: "Referensi cepat untuk transisi Svelte, animasi daftar keyed, nilai motion spring dan tweened, fungsi easing, serta penanganan reduced motion."
category: "frontend"
technology: "svelte"
difficulty: "intermediate"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Motion, Transisi, dan Animasi Svelte

## Tabel Referensi Cepat

| Direktif / API | Contoh | Fungsinya |
|----------------|--------|-----------|
| Transisi dua arah | `transition:fade` | Memutar transisi saat elemen masuk dan saat elemen keluar |
| Transisi masuk saja | `in:fly={{ y: 24 }}` | Hanya berjalan saat elemen disisipkan |
| Transisi keluar saja | `out:scale={{ start: 0.9 }}` | Hanya berjalan saat elemen dihapus |
| Reveal slide | `transition:slide` | Memotong tinggi sambil menampilkan atau menyembunyikan konten |
| Gambar stroke SVG | `transition:draw` | Menganimasikan path SVG seolah sedang digambar |
| Motion daftar keyed | `animate:flip={{ duration: 300 }}` | Menggeser item keyed yang berubah urutan dari posisi lama ke posisi baru |
| Motion elemen bersama | `crossfade({ duration: 400 })` | Memasangkan elemen keluar dan elemen masuk agar menyatu |
| Nilai berbasis fisika | `new Spring(0, { stiffness: 0.1 })` | Menggerakkan nilai menuju target dengan fisika pegas |
| Nilai berbasis waktu | `new Tween(0, { duration: 400 })` | Menginterpolasi nilai menuju target dalam durasi tetap |
| Query reduced motion | `prefersReducedMotion.current` | Media query boolean yang mengikuti preferensi gerak pengguna |
| Kurva easing kustom | `easing: cubicOut` | Mengganti kurva progres linear bawaan |
| Memutar ulang animasi | `{#key value}` | Menghancurkan lalu membuat ulang blok untuk memicu transisinya lagi |
| Transisi kustom | `in:whoosh={{ duration: 500 }}` | Memanggil fungsi transisi buatan sendiri dengan node elemen |

## Perintah Umum

### Penyiapan Proyek dan Pemeriksaan Versi

```bash
# Svelte 5 menyertakan modul transition, animate, easing, dan motion
npm install -D svelte@latest

# Kelas Spring/Tween membutuhkan 5.8+; prefersReducedMotion membutuhkan 5.7+
npm ls svelte

# Periksa tipe untuk signature transisi dan animasi
npm run check
```

### Peta Import Sekilas

```text
svelte/transition  -> fade, fly, slide, scale, blur, draw, crossfade
svelte/animate     -> flip (plus fungsi animasi kustom)
svelte/easing      -> linear, quad*, cubic*, quart*, quint*, sine*, expo*, circ*,
                      back*, bounce*, elastic* (masing-masing varian In / Out / InOut)
svelte/motion      -> Spring, Tween, prefersReducedMotion (legacy: spring, tweened)
```

### Verifikasi di Browser

```text
DevTools > Rendering > Emulate CSS media feature prefers-reduced-motion
DevTools > Performance > rekam satu transisi untuk memeriksa frame yang terlewat
DevTools > Animations > perlambat animasi ke 25% untuk meninjau kurva waktunya
```

### Menemukan Transisi di Kode

```bash
# Daftar semua direktif transisi dan animasi pada file sumber
grep -rnE "(transition|in|out|animate):" src/routes src/lib
```

## Potongan Kode

### Transisi Masuk dan Keluar Bawaan

```svelte
<script lang="ts">
  import { fade, fly, slide } from 'svelte/transition';

  let open = $state(false);
  let items = $state(['satu', 'dua', 'tiga']);
</script>

<button onclick={() => (open = !open)}>Alihkan panel</button>

{#if open}
  <aside transition:fly={{ y: 16, duration: 240 }}>
    <h2>Inspektur</h2>
    <ul>
      {#each items as item (item)}
        <li in:slide={{ duration: 200 }}>{item}</li>
      {/each}
    </ul>
    <p transition:fade={{ duration: 300 }}>Memudar saat masuk dan keluar</p>
  </aside>
{/if}
```

### Memisahkan Direktif in dan out

```svelte
<script>
  import { fly, fade } from 'svelte/transition';

  let show = $state(true);
</script>

<button onclick={() => (show = !show)}>Alihkan</button>

{#if show}
  <div in:fly={{ x: 40, duration: 250 }} out:fade={{ duration: 150 }}>
    Masuk meluncur dari kanan, keluar memudar di tempat
  </div>
{/if}
```

### Cakupan Transisi Lokal dan Global

```svelte
{#if panel}
  {#if details}
    <!-- Hanya berjalan saat `details` berubah -->
    <p transition:fade>Lokal secara bawaan</p>

    <!-- Berjalan saat `panel` atau `details` berubah -->
    <p transition:fade|global>Aktif dengan cakupan global</p>
  {/if}
{/if}
```

### Transisi Berparameter dengan Easing

```svelte
<script>
  import { slide } from 'svelte/transition';
  import { quintOut } from 'svelte/easing';

  let open = $state(false);
</script>

<button onclick={() => (open = !open)}>Menu</button>

{#if open}
  <nav transition:slide={{ duration: 320, easing: quintOut }}>
    <a href="/docs">Dokumentasi</a>
    <a href="/harga">Harga</a>
  </nav>
{/if}
```

```text
Panduan pemilihan easing untuk motion UI:

cubicOut    -> mulai cepat, mendarat lembut      (pilihan bawaan untuk masuk)
cubicIn     -> mulai lambat, keluar cepat        (pilihan bawaan untuk keluar)
cubicInOut  -> ease simetris                     (perubahan layout dan ukuran)
backOut     -> melewati target lalu kembali      (konfirmasi yang playful)
elasticOut  -> pantulan pegas dengan ekor panjang (hanya untuk perayaan)
sineInOut   -> halus dan tidak menarik perhatian  (umpan balik hover dan fokus)
linear      -> kecepatan konstan                 (progress dan loop)
```

### Transisi Kustom Berbasis CSS Keyframes

```svelte
<script lang="ts">
  import { elasticOut } from 'svelte/easing';

  let visible = $state(false);

  function whoosh(node: HTMLElement, params: { duration?: number } = {}) {
    const existing = getComputedStyle(node).transform.replace('none', '');
    return {
      duration: params.duration ?? 400,
      easing: elasticOut,
      css: (t: number) => `transform: ${existing} scale(${t})`
    };
  }
</script>

<button onclick={() => (visible = !visible)}>Buka</button>

{#if visible}
  <div in:whoosh={{ duration: 500 }}>Masuk dengan efek whoosh</div>
{/if}
```

### Transisi Berbasis tick untuk Teks

```svelte
<script>
  function typewriter(node, { speed = 1 }) {
    const text = node.textContent;

    return {
      duration: text.length / (speed * 0.01),
      tick: (t) => {
        node.textContent = text.slice(0, Math.trunc(text.length * t));
      }
    };
  }

  let visible = $state(false);
</script>

<button onclick={() => (visible = !visible)}>Alihkan</button>

{#if visible}
  <p in:typewriter={{ speed: 2 }}>Diketik perlahan</p>
{/if}
```

### Daftar Keyed dengan animate:flip

```svelte
<script lang="ts">
  import { flip } from 'svelte/animate';

  type Task = { id: string; label: string };

  let tasks = $state<Task[]>([
    { id: 'a', label: 'Susun kerangka' },
    { id: 'b', label: 'Rekam demo' },
    { id: 'c', label: 'Terbitkan catatan' }
  ]);

  function reverse() {
    tasks = [...tasks].reverse();
  }
</script>

<button onclick={reverse}>Balik urutan</button>

<ul>
  {#each tasks as task (task.id)}
    <li animate:flip={{ duration: 250 }}>{task.label}</li>
  {/each}
</ul>
```

### Fungsi Animasi Kustom

```svelte
<script lang="ts">
  import { cubicOut } from 'svelte/easing';

  function whizz(node: HTMLElement, { from, to }: { from: DOMRect; to: DOMRect }) {
    const dx = from.left - to.left;
    const dy = from.top - to.top;
    const distance = Math.sqrt(dx * dx + dy * dy);

    return {
      duration: Math.sqrt(distance) * 120,
      easing: cubicOut,
      css: (t: number, u: number) =>
        `transform: translate(${u * dx}px, ${u * dy}px)`
    };
  }
</script>

{#each entries as entry (entry.id)}
  <li animate:whizz>{entry.title}</li>
{/each}
```

### Crossfade Antar Dua Elemen

```svelte
<script>
  import { crossfade } from 'svelte/transition';

  const [send, receive] = crossfade({
    duration: 300,
    fallback(node) {
      return { css: (t) => `opacity: ${t}` };
    }
  });

  let selected = $state(null);
</script>

{#each gallery as item (item.id)}
  {#if selected === item.id}
    <button transition:send={{ key: item.id }}>Tutup pratinjau</button>
  {:else}
    <button in:receive={{ key: item.id }} onclick={() => (selected = item.id)}>
      <img src={item.thumbnail} alt={item.title} />
    </button>
  {/if}
{/each}
```

### Nilai Spring dengan Parameter Fisika

```svelte
<script lang="ts">
  import { Spring } from 'svelte/motion';

  let { initial = 0 } = $props();

  const knob = new Spring(initial, {
    stiffness: 0.12,
    damping: 0.6,
    precision: 0.01
  });
</script>

<input type="range" bind:value={knob.target} />
<div style:transform="translateX({knob.current}px)">Knob</div>

<button onclick={() => knob.set(0, { instant: true })}>Reset</button>
```

### Nilai Tween dengan Easing

```svelte
<script lang="ts">
  import { Tween } from 'svelte/motion';
  import { cubicOut } from 'svelte/easing';

  let { open = false } = $props();

  const width = new Tween(240, { duration: 320, easing: cubicOut });

  $effect(() => {
    width.target = open ? 420 : 240;
  });
</script>

<aside style:width="{width.current}px">Panel</aside>
```

### Menghormati Reduced Motion

```svelte
<script lang="ts">
  import { prefersReducedMotion } from 'svelte/motion';
  import { fly } from 'svelte/transition';

  let open = $state(false);

  const distance = $derived(prefersReducedMotion.current ? 0 : 160);
  const duration = $derived(prefersReducedMotion.current ? 0 : 240);
</script>

{#if open}
  <section transition:fly={{ y: distance, duration }}>Detail</section>
{/if}
```

### Memutar Ulang Animasi dengan key

```svelte
<script>
  import { scale } from 'svelte/transition';

  let attempts = $state(0);
  let key = $state(0);
</script>

<button onclick={() => { attempts += 1; key += 1; }}>Coba lagi</button>

{#key key}
  <p transition:scale={{ duration: 200 }}>Percobaan {attempts}</p>
{/key}
```

### Event Transisi dan View Transition

```svelte
<script>
  import { fly } from 'svelte/transition';

  let show = $state(false);
  let status = $state('');
</script>

{#if show}
  <p
    transition:fly={{ y: 12, duration: 200 }}
    onintrostart={() => (status = 'masuk')}
    onintroend={() => (status = 'selesai masuk')}
    onoutrostart={() => (status = 'keluar')}
    onoutroend={() => (status = 'selesai keluar')}
  >
    {status}
  </p>
{/if}
```

```js
// src/routes/+layout.js — aktifkan View Transitions API bawaan browser
import { onNavigate } from '$app/navigation';

onNavigate((navigation) => {
    if (!document.startViewTransition) return;

    return new Promise((resolve) => {
        document.startViewTransition(async () => {
            resolve();
            await navigation.complete;
        });
    });
});
```
