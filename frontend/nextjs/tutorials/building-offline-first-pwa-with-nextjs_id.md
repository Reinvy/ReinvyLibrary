---
title: "Membangun PWA Offline-First dengan Next.js"
description: "Tutorial praktik untuk mengubah aplikasi App Router menjadi PWA yang dapat dipasang dan tetap berjalan tanpa jaringan: mengirim service worker berversi yang menghormati hash build Next.js, memilih strategi cache sesuai model render, menyediakan rute offline statis, serta memutar ulang mutasi tertunda dengan idempotency key agar pekerjaan pengguna di lapangan tidak pernah hilang."
category: "frontend"
technology: "nextjs"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Membangun PWA Offline-First dengan Next.js

## Ringkasan

Next.js merender di server, tetapi cache browser-lah yang menentukan apakah aplikasi Anda terbuka di dalam kereta tanpa sinyal. Tutorial ini menambahkan service worker yang berada di luar App Router, mem-precache hanya aset yang bertahan setelah deploy, menerapkan strategi cache berbeda untuk setiap jenis permintaan yang dikeluarkan framework, serta menyajikan rute offline statis ketika navigasi gagal. Setelah itu Anda akan menutup celah yang lebih sulit, yaitu operasi tulis, dengan outbox IndexedDB yang memutar ulang mutasi melalui Background Sync API memakai idempotency key, sehingga pengiriman ganda tidak pernah membuat data ganda.

## Target Audiens

- Full-stack developer yang sudah menjalankan aplikasi App Router dan kini membutuhkannya tetap hidup di jaringan yang tidak stabil.
- Engineer yang mendukung petugas lapangan, terminal point-of-sale, atau aplikasi inspeksi yang konektivitasnya memang terputus-putus.
- Ekspektasi tingkat kemampuan: mahir. Anda sebaiknya nyaman membaca output build dan menalar jenis-jenis permintaan.

## Prasyarat

- Node.js 20+ dan proyek Next.js 14/15 yang memakai App Router.
- Satu halaman yang membaca data di sisi server dan satu mutasi (Server Action atau route handler) yang menulis data.
- Chrome atau Edge untuk pengujian, karena Background Sync hanya tersedia di Chromium; tutorial ini menyertakan fallback untuk browser lain.
- Pemahaman dasar Cache API dan IndexedDB, atau kesediaan membaca contoh kode dengan saksama.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Mengirim service worker yang berada di `public/` dan bertahan saat framework diperbarui tanpa ikut dibundel.
- Mengklasifikasikan setiap permintaan yang dikeluarkan Next.js — navigasi, chunk ber-hash, payload RSC, panggilan API — dan memberi masing-masing kebijakan cache yang tepat.
- Mencegah layar putih klasik pasca-deploy yang disebabkan HTML basi yang menunjuk berkas chunk yang sudah hilang.
- Menyajikan rute offline yang dirender statis untuk navigasi yang gagal.
- Mengantrekan mutasi di IndexedDB dan memutarnya ulang secara andal dengan idempotency key saat konektivitas kembali.

## Konteks dan Motivasi

Aplikasi Next.js terlihat tidak ramah offline karena satu alasan sederhana: HTML-nya menyebut berkas chunk dengan hash konten yang berubah setiap deploy. Cache HTML-nya tetapi lewatkan chunk-nya, dan Anda mendapat halaman yang merujuk berkas yang sudah tidak ada. Cache semuanya, dan aplikasi berubah menjadi museum rilis lama. Melakukan offline dengan benar sebagian besar adalah latihan memutuskan, per jenis permintaan, apakah jaringan atau cache yang menjadi sumber kebenaran.

Operasi baca adalah separuhnya yang mudah, dan di situlah sebagian besar tutorial berhenti. Separuh yang benar-benar menghilangkan pekerjaan pengguna adalah operasi tulis. Teknisi yang mengisi formulir di ruang basement tidak peduli bahwa POST gagal; yang ia pedulikan adalah empat puluh menit pengetikannya hilang. Server Action maupun route handler sama-sama gagal secara terprediksi ketika tidak ada jaringan, sehingga aplikasi membutuhkan antrean lokal yang tahan lama dan jalur pemutaran ulang. Itu keputusan desain tentang data, bukan trik caching, dan layak mendapat perhatian yang sama seperti validasi sisi server yang sudah Anda tulis.

## Konten Inti

### Mengapa service worker harus berada di public

Apa pun di dalam `app/` dikompilasi oleh bundler. Service worker tidak bisa demikian: ia memerlukan scope tingkat atas yang stabil, harus berjalan sebelum kode aplikasi Anda, dan tidak boleh dipecah menjadi chunk. Tempatkan di `public/sw.js` dan daftarkan dengan `scope: '/'` agar ia mengendalikan navigasi, bukan hanya subpath tertentu.

Konsekuensinya, `public/sw.js` disalin apa adanya sehingga tidak dapat mengimpor dari direktori `lib/`. Duplikasi dua atau tiga konstanta yang Anda perlukan, atau hasilkan berkas itu lewat skrip kecil saat build. Menjaganya tanpa dependensi justru keuntungan: ia satu-satunya berkas di repositori yang harus tetap bekerja ketika semua berkas lain gagal dimuat.

### Menyajikan worker tanpa cache

Browser kini membatasi seberapa agresif mereka memeriksa ulang skrip service worker, dan `sw.js` yang tersimpan di cache HTTP dapat mengunci pengguna pada worker lama selama sehari. Tambahkan header eksplisit agar berkas selalu divalidasi ulang:

```typescript
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: '/sw.js',
        headers: [
          { key: 'Cache-Control', value: 'no-cache, no-store, must-revalidate' },
          { key: 'Service-Worker-Allowed', value: '/' },
        ],
      },
    ]
  },
}

export default nextConfig
```

### Mengklasifikasikan permintaan yang benar-benar dikeluarkan Next.js

Ada empat bentuk berbeda yang mencapai jaringan, dan masing-masing menginginkan kebijakan berbeda.

```text
Permintaan                       Kebijakan cache     Alasan
----------------------------------------------------------------------------------
navigate (dokumen)               network-first       HTML menyebut chunk ber-hash
/_next/static/**                 cache-first, lama   nama berkas ber-hash konten
/_rsc (payload ?_rsc=...)        network-only        merujuk id spesifik build
/api/**                          network-first       segar bila bisa, basi boleh
```

Baris RSC adalah yang paling sering terlewat. Navigasi sisi klien di App Router mengambil payload flight dengan header `RSC: 1` dan parameter kueri `_rsc`. Payload tersebut menyematkan identitas komponen yang terikat pada build tertentu. Simpan satu di cache, lakukan deploy, dan navigasi berikutnya akan melakukan hidrasi pohon komponen yang tidak dapat diselesaikan build saat ini. Membiarkan permintaan RSC jatuh ke jaringan — tanpa `respondWith` sama sekali — menjaga kebenaran navigasi dan tidak merugikan apa pun, karena router React memang sudah mencoba ulang dan beralih ke pemuatan dokumen penuh saat offline.

### Membuat versi cache sesuai deploy

Turunkan nama cache dari string versi yang Anda naikkan setiap rilis, lalu hapus setiap cache yang tidak cocok saat `activate`. Karena chunk ber-hash konten, entri chunk lama menjadi beban mati setelah deploy — ia tidak akan pernah diminta lagi.

Satu entri yang tidak boleh pernah di-precache adalah halaman HTML hasil render. Jika `/dashboard` di-cache saat build lalu rilis berikutnya mengganti nama sebuah chunk, dokumen yang tersimpan akan rusak. Precacche hanya aset yang stabil terhadap build: rute offline, manifest, dan ikon. Sisanya masuk cache saat runtime, selalu bersama respons yang memintanya.

### Rute offline

Beri tempat mendarat bagi navigasi yang gagal. Halaman yang dirender statis tanpa ketergantungan data adalah satu-satunya hal yang dapat Anda jamin ada di cache:

```typescript
// app/offline/page.tsx
export const dynamic = 'force-static'

export default function OfflinePage() {
  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Anda sedang offline</h1>
      <p>Perubahan tertunda Anda tersimpan di perangkat ini dan akan disinkronkan otomatis.</p>
    </main>
  )
}
```

### Jalur tulis: outbox dengan idempotency key

Mutasi yang harus bertahan saat jaringan mati memerlukan tiga sifat. Ia harus tersimpan sebelum permintaan dicoba, harus membawa kunci buatan klien agar server dapat melakukan deduplikasi saat pemutaran ulang, dan hanya boleh dihapus setelah server mengonfirmasi — termasuk kasus "sudah diterapkan".

Hasilkan kunci di klien, simpan bersama payload, dan kirim sebagai header. Server menyimpan indeks unik pada nilai header itu; percobaan kedua dengan kunci yang sama mengembalikan sukses alih-alih membuat baris kedua. Ini mengubah transportasi at-least-once menjadi efek exactly-once, satu-satunya cara jujur untuk menjanjikan bahwa pemutaran ulang aman.

Antreannya sendiri sengaja dibuat sederhana: object store IndexedDB dengan auto-increment, dikosongkan sesuai urutan penyisipan, dan berhenti pada kegagalan pertama agar urutan per perangkat tetap terjaga.

### Memutar ulang tanpa Background Sync

Background Sync adalah pemicu ideal — browser mencoba ulang saat konektivitas kembali, bahkan jika tab sudah ditutup. Ia hanya tersedia di Chromium, jadi perlakukan sebagai peningkatan dan selalu pertahankan listener `online` sebagai basis. Kedua jalur memanggil fungsi `drain()` yang sama, dan `drain()` ditulis agar pemanggil bersamaan tidak dapat mengirim ganda: ia memakai flag kunci di memori dan langsung kembali jika drain lain sedang berjalan.

## Contoh Kode

### Manifest

```typescript
// app/manifest.ts
import type { MetadataRoute } from 'next'

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: 'Field Console',
    short_name: 'Field',
    start_url: '/dashboard',
    display: 'standalone',
    background_color: '#0b0b0f',
    theme_color: '#0b0b0f',
    icons: [
      { src: '/icons/192.png', sizes: '192x192', type: 'image/png' },
      { src: '/icons/512.png', sizes: '512x512', type: 'image/png' },
      { src: '/icons/maskable-512.png', sizes: '512x512', type: 'image/png', purpose: 'maskable' },
    ],
  }
}
```

### Service worker

```javascript
// public/sw.js — disalin apa adanya oleh Next.js, jadi jaga tetap tanpa dependensi.
const VERSION = 'v7'
const SHELL_CACHE = `shell-${VERSION}`
const API_CACHE = `api-${VERSION}`
const PRECACHE = ['/offline', '/manifest.webmanifest', '/icons/192.png']

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(SHELL_CACHE).then((cache) => cache.addAll(PRECACHE))
  )
})

self.addEventListener('activate', (event) => {
  event.waitUntil(
    (async () => {
      const keep = new Set([SHELL_CACHE, API_CACHE])
      const names = await caches.keys()
      await Promise.all(names.filter((name) => !keep.has(name)).map((name) => caches.delete(name)))
      await self.clients.claim()
    })()
  )
})

self.addEventListener('fetch', (event) => {
  const { request } = event
  if (request.method !== 'GET') return

  const url = new URL(request.url)
  if (url.origin !== self.location.origin) return

  // Payload flight menyematkan id spesifik build. Jangan pernah di-cache.
  if (url.searchParams.has('_rsc') || request.headers.get('RSC') === '1') return

  if (request.mode === 'navigate') {
    event.respondWith(networkFirst(request, SHELL_CACHE, true))
    return
  }
  if (url.pathname.startsWith('/_next/static/') || url.pathname.startsWith('/icons/')) {
    event.respondWith(cacheFirst(request, SHELL_CACHE))
    return
  }
  if (url.pathname.startsWith('/api/')) {
    event.respondWith(networkFirst(request, API_CACHE, false))
  }
})

async function cacheFirst(request, cacheName) {
  const cache = await caches.open(cacheName)
  const hit = await cache.match(request)
  if (hit) return hit
  const response = await fetch(request)
  if (response.ok) await cache.put(request, response.clone())
  return response
}

async function networkFirst(request, cacheName, isNavigation) {
  const cache = await caches.open(cacheName)
  try {
    const response = await fetch(request)
    if (response.ok) await cache.put(request, response.clone())
    return response
  } catch (error) {
    const hit = await cache.match(request)
    if (hit) return hit
    if (isNavigation) return (await caches.match('/offline')) ?? Response.error()
    return new Response('{"error":"offline"}', {
      status: 503,
      headers: { 'content-type': 'application/json' },
    })
  }
}

self.addEventListener('sync', (event) => {
  if (event.tag === 'outbox-sync') event.waitUntil(self.drainOutbox())
})
```

### Outbox di sisi klien

```typescript
// lib/outbox.ts
const DB_NAME = 'field-console'
const STORE = 'outbox'

type PendingWrite = {
  id?: number
  url: string
  method: 'POST' | 'PATCH' | 'DELETE'
  body: unknown
  idempotencyKey: string
  createdAt: number
}

function openDb(): Promise<IDBDatabase> {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(DB_NAME, 1)
    request.onupgradeneeded = () => {
      request.result.createObjectStore(STORE, { keyPath: 'id', autoIncrement: true })
    }
    request.onsuccess = () => resolve(request.result)
    request.onerror = () => reject(request.error)
  })
}

export async function enqueue(write: Omit<PendingWrite, 'id' | 'idempotencyKey' | 'createdAt'>) {
  const db = await openDb()
  const record: PendingWrite = {
    ...write,
    idempotencyKey: crypto.randomUUID(),
    createdAt: Date.now(),
  }
  await new Promise<void>((resolve, reject) => {
    const tx = db.transaction(STORE, 'readwrite')
    tx.objectStore(STORE).add(record)
    tx.oncomplete = () => resolve()
    tx.onerror = () => reject(tx.error)
  })
  const registration = await navigator.serviceWorker.ready
  const sync = registration as ServiceWorkerRegistration & { sync?: { register(tag: string): Promise<void> } }
  await sync.sync?.register('outbox-sync')
  return record.idempotencyKey
}

let draining = false

export async function drain(): Promise<{ sent: number; remaining: number }> {
  if (draining) return { sent: 0, remaining: -1 }
  draining = true
  let sent = 0
  try {
    const db = await openDb()
    const pending = await new Promise<PendingWrite[]>((resolve, reject) => {
      const tx = db.transaction(STORE, 'readonly')
      const request = tx.objectStore(STORE).getAll()
      request.onsuccess = () => resolve(request.result)
      request.onerror = () => reject(request.error)
    })

    for (const item of pending) {
      let response: Response
      try {
        response = await fetch(item.url, {
          method: item.method,
          headers: {
            'content-type': 'application/json',
            'idempotency-key': item.idempotencyKey,
          },
          body: JSON.stringify(item.body),
        })
      } catch {
        break // Offline lagi: sisanya tetap dalam antrean, urutan terjaga.
      }
      // 409 berarti server sudah menerapkan kunci ini pada percobaan sebelumnya.
      if (!response.ok && response.status !== 409) break
      await new Promise<void>((resolve, reject) => {
        const tx = db.transaction(STORE, 'readwrite')
        tx.objectStore(STORE).delete(item.id)
        tx.oncomplete = () => resolve()
        tx.onerror = () => reject(tx.error)
      })
      sent += 1
    }

    const remaining = await new Promise<number>((resolve, reject) => {
      const tx = db.transaction(STORE, 'readonly')
      const request = tx.objectStore(STORE).count()
      request.onsuccess = () => resolve(request.result)
      request.onerror = () => reject(request.error)
    })
    return { sent, remaining }
  } finally {
    draining = false
  }
}
```

### Registrasi dan fallback non-Chromium

```tsx
// app/_components/service-worker-registrar.tsx
'use client'

import { useEffect } from 'react'
import { drain } from '@/lib/outbox'

export function ServiceWorkerRegistrar() {
  useEffect(() => {
    if (!('serviceWorker' in navigator)) return

    const register = async () => {
      const registration = await navigator.serviceWorker.register('/sw.js', { scope: '/' })
      if (registration.waiting) registration.waiting.postMessage({ type: 'SKIP_WAITING' })
    }

    void register()
    void drain()

    const onOnline = () => void drain()
    const onVisible = () => {
      if (document.visibilityState === 'visible') void drain()
    }

    window.addEventListener('online', onOnline)
    document.addEventListener('visibilitychange', onVisible)
    return () => {
      window.removeEventListener('online', onOnline)
      document.removeEventListener('visibilitychange', onVisible)
    }
  }, [])

  return null
}
```

### Deduplikasi di sisi server

```typescript
// app/api/visits/route.ts
import { NextResponse } from 'next/server'
import { db } from '@/lib/db'

export async function POST(request: Request) {
  const key = request.headers.get('idempotency-key')
  if (!key) return NextResponse.json({ error: 'missing idempotency key' }, { status: 400 })

  const existing = await db.visit.findUnique({ where: { idempotencyKey: key } })
  if (existing) return NextResponse.json({ id: existing.id }, { status: 409 })

  const payload = await request.json()
  const visit = await db.visit.create({ data: { ...payload, idempotencyKey: key } })
  return NextResponse.json({ id: visit.id }, { status: 201 })
}
```

`idempotencyKey` memerlukan indeks unik pada skema. Tanpanya, perlombaan antara dua pemutaran ulang konkuren akan meninggalkan duplikat.

## Insight Penting

- Nama cache harus berversi per rilis, dan `activate` harus menghapus apa pun yang tidak cocok. URL chunk ber-hash konten berarti entri basi tidak pernah dipakai lagi, hanya dihapus.
- Jangan pernah mem-precache halaman HTML hasil render server. Cache-lah saat runtime dari navigasi yang hidup, sehingga dokumen dan chunk yang dirujuknya selalu tertangkap bersama.
- Permintaan flight RSC terikat build. Mengecualikannya dari `respondWith` lebih aman daripada kebijakan cache apa pun yang bisa Anda rancang untuknya.
- Simpan sebelum mengirim, bukan sesudahnya. Jika penulisan outbox dan panggilan jaringan tidak berurutan, kegagalan jaringan di tengah jalan akan diam-diam menghilangkan pekerjaan pengguna.
- Idempotency key mengubah pengiriman at-least-once menjadi efek exactly-once. Perlakukan respons "sudah diterapkan" sebagai sukses — 409 yang membiarkan item tetap di antrean akan menciptakan loop pemutaran ulang tanpa akhir.
- Drain harus single-flight. Dua pemanggil bersamaan — event `online` dan event sync yang menyala berbarengan — jika tidak, akan mengirim rekaman yang sama dua kali.
- Tidak adanya Background Sync bukan mode kegagalan. Listener `online` dan `visibilitychange` mencakup Safari dan Firefox, dan hanya berbiaya sepuluh baris.
- Jangan meng-cache GET API terautentikasi tanpa batas. Utamakan network-first dengan cache pendek, dan bersihkan cache API saat sign-out agar data satu pengguna tidak pernah dirender untuk pengguna lain di perangkat bersama.

## Langkah Berikutnya

- Tambahkan indikator sinkronisasi yang terlihat, digerakkan oleh jumlah outbox, agar pengguna dapat melihat tulisan tertunda alih-alih menebak.
- Lengkapi antrean dengan penghitung percobaan ulang per rekaman dan backoff eksponensial alih-alih berhenti pada kegagalan pertama.
- Baca cheatsheet caching dan revalidasi Next.js di repositori ini untuk separuh sisi server dari gambaran ini, serta silabus self-hosting untuk sisi deployment.
- Ukur dengan audit PWA Lighthouse dan bagian Cache Storage serta Background Sync di panel Application sebelum memercayai semua ini di produksi.

## Kesimpulan

Dukungan offline di Next.js adalah dua masalah berbeda yang memakai satu nama. Jalur baca adalah pertanyaan kebijakan cache: klasifikasikan setiap permintaan, precache hanya aset yang stabil terhadap build, beri versi pada setiap nama cache, dan biarkan payload flight langsung menuju jaringan. Jalur tulis adalah pertanyaan ketahanan data: simpan mutasi secara lokal, tandai dengan idempotency key buatan klien, putar ulang dari drain single-flight, dan hapus hanya setelah server mengonfirmasi atau melakukan deduplikasi. Jika kedua separuh benar, aplikasi terbuka di dalam kereta, menerima pekerjaan tanpa sinyal, dan menyinkronkan tanpa membuat satu pun baris duplikat.
