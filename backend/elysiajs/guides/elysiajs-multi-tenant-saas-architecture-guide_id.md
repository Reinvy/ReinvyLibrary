---
title: "Panduan Arsitektur SaaS Multi-Tenant Elysia.js"
description: "Panduan arsitektur lanjutan untuk SaaS multi-tenant di Elysia.js — resolusi tenant sebelum logika bisnis berjalan, isolasi row-level di PostgreSQL, plugin dan cache berlingkup tenant, kuota per tenant, background job yang sadar tenant, provisioning, dan pengujian isolasi."
category: "backend"
technology: "elysiajs"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Arsitektur SaaS Multi-Tenant Elysia.js

## Pendahuluan

SaaS multi-tenant melayani banyak pelanggan dari satu deployment: satu basis kode, satu runtime, satu klaster basis data. Keuntungan komersialnya jelas, begitu pula risiko tekniknya. Setiap query, kunci cache, background job, baris log, dan webhook kini menjadi jalur potensial terjadinya kebocoran. Klausa `where tenant_id = ...` yang terlewat bukan sekadar bug yang mengganggu satu pengguna — itu adalah kebocoran data lintas pelanggan yang harus dilaporkan. Tim yang menganggap tenancy sebagai urusan belakangan biasanya baru menyadarinya di saat terburuk: ketika tim support membuat workspace kedua untuk pelanggan yang sama, atau ketika cache bersama mengembalikan payload dasbor milik tenant sebelumnya.

Elysia.js cocok untuk masalah ini karena lifecycle-nya eksplisit. `onRequest`, `derive`, `resolve`, `beforeHandle`, dan handler itu sendiri berjalan dalam urutan yang deterministik, sehingga identitas tenant dapat ditetapkan sekali, dibawa dalam konteks yang bertipe, dan ditegakkan oleh plugin yang gagal tertutup. Dikombinasikan dengan klien SQL, klien Redis, dan primitif Web Crypto bawaan Bun, Anda dapat membangun tiga hal yang sebenarnya dibutuhkan multi-tenancy: konteks tenant yang bisa dipercaya, lapisan data yang tidak mungkin berjalan tanpa cakupan, serta mesin operasional (kuota, metering, provisioning, pekerjaan latar) yang tahu untuk tenant mana ia bekerja.

Panduan ini ditujukan bagi tim yang sudah menjalankan layanan Elysia.js dan kini perlu mengubahnya dari aplikasi satu workspace menjadi produk multi-tenant. Panduan ini membahas model tenancy yang tersedia dan cara memilihnya, cara menentukan tenant dari request sebelum routing atau validasi apa pun berjalan, cara menjadikan row-level security PostgreSQL sebagai lapisan pertahanan terakhir alih-alih satu-satunya, cara membatasi plugin dan cache agar dua tenant tidak pernah berbagi kunci, cara mengukur pemakaian dan menegakkan kuota paket, cara menjalankan background job dengan aman antar-tenant, cara melakukan provisioning dan migrasi tenant tanpa downtime, cara menguji isolasi dengan pengujian negatif, dan apa yang harus dicatat di log agar dugaan kebocoran dapat dibuktikan atau disingkirkan dengan cepat. Contoh kode memakai `SQL` dan `RedisClient` bawaan Bun, tetapi polanya dapat dipindahkan ke driver mana pun.

## Praktik Terbaik

### 1. Tentukan Tenant Sebelum Logika Bisnis Apa Pun Berjalan

Identitas tenant adalah masukan, bukan urusan belakangan. Tentukan di `onRequest` atau `derive` pada plugin yang dipasang di setiap rute, dan lempar error segera ketika penentuan gagal. Jika handler bisa berjalan tanpa tenant di dalam konteks, maka suatu hari ia akan berjalan begitu — biasanya pada rute baru yang ditambahkan seseorang di hari Jumat. Langkah penentuan harus menjadi satu-satunya tempat di mana hostname, header, atau segmen path diubah menjadi rekaman `Tenant`, dan ia harus menolak tenant tak dikenal maupun yang ditangguhkan sebelum menyentuh basis data untuk hal lain.

```typescript
import { Elysia } from 'elysia'

export const tenantResolver = new Elysia({ name: 'tenant-resolver' })
  .derive({ as: 'scoped' }, async ({ request }) => {
    const slug = new URL(request.url).hostname.split('.')[0] ?? ''
    const tenant = await findTenantBySlug(slug) // pencarian ber-cache, lihat Langkah 2
    if (!tenant) throw new TenantNotFound(slug)
    if (tenant.status !== 'active') throw new TenantSuspended(tenant.id)
    return { tenant }
  })
```

### 2. Ikat Token ke Tenant, Bukan Hanya ke Pengguna

Autentikasi menjawab "siapa pengguna ini"; tenancy menjawab "di workspace mana ia bertindak". JWT yang diterbitkan untuk tenant A tidak boleh dipakai ulang terhadap subdomain tenant B. Sertakan id tenant dalam klaim `tid` saat login dan bandingkan dengan tenant yang sudah ditentukan di plugin autentikasi. Tolak ketidakcocokan dengan kode status yang sama seperti token tidak valid agar Anda tidak mengonfirmasi bahwa tenant lain itu ada.

```typescript
if (payload.tid !== tenant.id) throw new UnauthorizedError('token/tenant mismatch')
```

### 3. Buat Setiap Query Berlingkup Tenant secara Konstruktif

Jangan mengandalkan reviewer untuk menemukan predikat yang terlewat. Berikan handle transaksi yang konteks tenant-nya sudah ditetapkan (Langkah 5), dan hanya ekspos fungsi repository yang tanda tangannya mewajibkan `tenantId`. Jika klien `sql` mentah dapat dijangkau dari handler rute, jaminannya hilang. Konvensi yang berguna: klien tanpa cakupan hanya hidup di satu modul (`db/client.ts`), dan semua modul lain mengimpor helper yang menuntut id tenant.

### 4. Perlakukan Row-Level Security sebagai Lapisan Pertahanan Terakhir

Pemfilteran di lapisan aplikasi adalah lini pertama; row-level security (RLS) PostgreSQL adalah lini kedua. Dengan RLS aktif dan dipaksa, query yang lupa predikat tenant akan mengembalikan nol baris alih-alih baris milik semua orang. Role aplikasi tidak boleh menjadi pemilik tabel dan tidak boleh memiliki `BYPASSRLS`, jika tidak kebijakannya hanya hiasan.

```sql
alter table projects enable row level security;
alter table projects force row level security;

create policy tenant_isolation on projects
  using (tenant_id = current_setting('app.tenant_id', true)::uuid)
  with check (tenant_id = current_setting('app.tenant_id', true)::uuid);
```

### 5. Derivasi Konteks Tenant; Jangan Mengopernya Lewat Argumen Fungsi

`derive` milik Elysia menaruh tenant ke dalam konteks handler dengan inferensi tipe penuh. Artinya handler membaca `tenant.id` secara langsung dan helper menerima transaksi berlingkup, bukan string identifier yang mungkin lupa mereka pakai. Jaga objek hasil derivasi tetap ramping — id, slug, paket, status — dan selesaikan hal yang lebih berat (feature flag, hak akses) melalui pencarian ber-cache terpisah agar penentuan tenant tetap murah di setiap request.

### 6. Beri Prefiks Tenant pada Kunci Redis dan Pakai Satu Helper Bersama

Dua tenant menulis ke `project:123` adalah bug cache paling umum di SaaS. Pusatkan pembuatan kunci dalam satu fungsi agar prefiks tidak mungkin terlewat, dan sertakan id tenant di dalam amplop *nilai* juga, sehingga kunci yang salah bangun tetap gagal pada pemeriksaan defensif saat dibaca.

```typescript
export const key = (tenantId: string, ...parts: string[]) =>
  `t:${tenantId}:${parts.join(':')}`
```

### 7. Ukur Pemakaian per Tenant dan Tegakkan Kuota Paket di Tepi

Kuota bukan sekadar penagihan. Kuota adalah mekanisme yang mencegah job liar milik satu tenant menurunkan kualitas semua tenant lain di infrastruktur bersama. Tegakkan batas laju request di hook `onBeforeHandle` dengan penghitung Redis, tegakkan batas entitas (proyek, kursi, penyimpanan) di jalur tulis, dan kembalikan `429` atau `402` terstruktur beserta nama paket dan batasnya agar klien dapat menampilkan ajakan peningkatan paket.

### 8. Jaga Background Job Tetap Berlingkup Tenant dan Idempoten

Worker yang mengambil job dari antrean bersama harus memulihkan konteks tenant sebelum melakukan apa pun. Klaim job dengan `for update skip locked`, simpan `tenant_id` pada baris job, bungkus eksekusinya dengan helper transaksi `withTenant` yang sama dengan jalur HTTP, dan kunci idempotensi pada `(tenant_id, job_key)` alih-alih kunci global.

### 9. Hindari Kardinalitas Tenant Tak Terbatas di Metrik

Id tenant boleh muncul di log dan trace, karena di sanalah Anda mencarinya berdasarkan id. Ia tidak boleh menjadi label pada counter atau histogram Prometheus: beberapa ribu tenant dikalikan rute, metode, dan status adalah ledakan kardinalitas yang bisa menjatuhkan monitoring Anda. Agregasikan metrik berdasarkan `plan` dan `route`, lalu lampirkan id tenant sebagai field log terstruktur.

### 10. Provisioning dan Migrasi Tenant sebagai Kode, Bukan Manual

Tenant baru harus dibuat oleh rutin provisioning yang berjalan dalam transaksi: masukkan baris tenant, buat pengaturan default, isi data referensi, dan antrekan job selamat datang. Perubahan skema harus diterapkan ke semua tenant dalam satu migrasi, dan desain schema-per-tenant membutuhkan runner migrasi yang mengiterasi tenant dalam batch serta mencatat kemajuan per tenant.

## Langkah Implementasi

### Langkah 1: Pilih Model Tenancy

Tiga model mencakup hampir semua SaaS. Pilih dengan sadar, karena berpindah nanti mahal.

```text
| Model                | Isolasi              | Biaya per tenant | Cocok untuk                             |
|----------------------|----------------------|------------------|-----------------------------------------|
| Shared schema        | Disetujui via RLS    | Terendah         | B2B SaaS umum, ribuan tenant            |
| Schema per tenant    | Kuat (schema)        | Sedang           | Pelanggan teregulasi, restore per tenant|
| Database per tenant  | Terkuat              | Tertinggi        | Kontrak enterprise, residensi data      |
```

Sisa panduan ini mengasumsikan model shared-schema dengan RLS, yang merupakan default tepat bagi tim yang memperkirakan lebih dari segelintir tenant. Jika satu pelanggan enterprise menuntut pemisahan fisik, Anda dapat menjalankan kode yang sama ke basis data khusus dengan menukar connection string tenant di resolver — kontrak konteksnya tetap identik.

### Langkah 2: Bangun Penentuan Tenant dengan Cache

Penentuan berbasis subdomain adalah pola yang lazim. Karena berjalan di setiap request, cache pencariannya di Redis (atau in-process dengan TTL pendek) dan jaga cache positif tetap cukup singkat agar penangguhan langsung berlaku.

```typescript
// tenants.repository.ts
import { RedisClient } from 'bun'
import { sql } from './client'

const redis = new RedisClient(process.env.REDIS_URL!)

export type Tenant = {
  id: string
  slug: string
  plan: 'free' | 'pro' | 'enterprise'
  status: 'active' | 'suspended'
}

export async function findTenantBySlug(slug: string): Promise<Tenant | null> {
  const cacheKey = `tenant:slug:${slug}`
  const cached = await redis.get(cacheKey)
  if (cached) return JSON.parse(cached) as Tenant

  const rows = await sql<Tenant[]>`
    select id, slug, plan, status from tenants where slug = ${slug} limit 1
  `
  const tenant = rows[0] ?? null
  if (tenant) {
    await redis.set(cacheKey, JSON.stringify(tenant), 'EX', 60)
  }
  return tenant
}
```

Batalkan `tenant:slug:<slug>` dari endpoint admin yang menangguhkan tenant atau mengubah paketnya. TTL 60 detik adalah pengaman jika invalidasi terlewat; itulah juga alasan pemeriksaan penangguhan ada di resolver, bukan hanya saat login.

### Langkah 3: Pasang Resolver dan Plugin Autentikasi

Pasang resolver sebagai plugin berlingkup pada aplikasi root, lalu biarkan plugin auth memakai tenant yang sudah ditentukan. Menurunkan `tenant` sebelum `user` menjaga arah dependensi tetap jelas: Anda tahu sedang berada di workspace mana, lalu memverifikasi siapa yang meminta.

```typescript
// app.ts
import { Elysia } from 'elysia'
import { tenantResolver } from './plugins/tenant-resolver'
import { auth } from './plugins/auth'
import { projects } from './modules/projects'

export const app = new Elysia()
  .use(tenantResolver)
  .use(auth)          // memverifikasi JWT dan payload.tid === tenant.id
  .use(projects)
  .onError(({ code, error, set }) => {
    if (code === 'TENANT_NOT_FOUND') {
      set.status = 404
      return { error: 'workspace_not_found' }
    }
    if (code === 'TENANT_SUSPENDED') {
      set.status = 402
      return { error: 'workspace_suspended' }
    }
  })
```

Penentuan berbasis subdomain membutuhkan DNS wildcard dan TLS untuk `*.domainanda.com`. Jika Anda belum bisa menyediakan sertifikat wildcard, tentukan dari segmen path pertama dan pertahankan antarmuka plugin yang sama — sisa sistem tidak perlu tahu skema mana yang Anda pilih.

### Langkah 4: Buat Helper Transaksi Berlingkup

Helper ini adalah engsel seluruh desain. Ia membuka transaksi, menetapkan `app.tenant_id` secara lokal hanya untuk transaksi tersebut, lalu menyerahkan transaksi itu ke pemanggil. Karena penetapannya `is_local`, koneksi dari pool tidak pernah membocorkan konteks satu tenant ke request berikutnya.

```typescript
// db/tenant.ts
import { type TransactionSQL } from 'bun'
import { sql } from './client'

export async function withTenant<T>(
  tenantId: string,
  fn: (tx: TransactionSQL) => Promise<T>,
): Promise<T> {
  return sql.begin(async (tx) => {
    await tx`select set_config('app.tenant_id', ${tenantId}, true)`
    return fn(tx)
  }) as Promise<T>
}
```

Dua aturan mengikuti hal ini: semua yang membaca data tenant menerima `TransactionSQL`, dan tidak ada yang lain yang mengekspos objek `sql` mentah. Di TypeScript, aturan pertama dapat ditegakkan dengan hanya mengekspor `withTenant` dari `db/tenant.ts` dan mengimpor klien secara eksklusif di dalam file itu dan skrip migrasi.

### Langkah 5: Tambahkan Row-Level Security dan Verifikasi

Aktifkan RLS pada setiap tabel milik tenant, tambahkan kebijakan dari Praktik Terbaik 4, dan pastikan aplikasi terhubung sebagai role yang bukan pemilik tabel.

```sql
create role app_rw login password 'change-me';
grant select, insert, update, delete on all tables in schema public to app_rw;
grant usage on schema public to app_rw;
alter default privileges in schema public
  grant select, insert, update, delete on tables to app_rw;
```

Lalu buktikan kebijakannya bekerja dengan pengujian yang berjalan sebagai `app_rw`:

```sql
-- Sebagai app_rw, tanpa penetapan tenant: harus mengembalikan 0 baris
select count(*) from projects;

-- Di dalam helper transaksi berlingkup, query yang sama hanya mengembalikan baris tenant ini
begin;
select set_config('app.tenant_id', '6f6a1f2e-5c1b-4f0e-9d5a-2a9c1b7e4d10', true);
select count(*) from projects;
commit;
```

Jika salah satu pembacaan mengembalikan baris yang seharusnya tidak, berhenti dan perbaiki grant role sebelum menulis kode aplikasi lebih banyak. Role superuser atau pemilik tabel melewati RLS, dan pengujian yang berjalan sebagai role itu akan memberi keyakinan palsu.

### Langkah 6: Tulis Repository yang Mewajibkan Tenant

Beri setiap fungsi repository argumen `tenancy` yang eksplisit atau serahkan transaksi berlingkup beserta id tenant sebagai pasangan. Hindari helper yang menerima "filter tenant opsional" — filter opsional akan menjadi filter yang terlewat.

```typescript
// modules/projects/projects.repository.ts
import type { TransactionSQL } from 'bun'

export function createProjectRepository(tx: TransactionSQL, tenantId: string) {
  return {
    async list(limit = 50) {
      return tx`
        select id, name, created_at from projects
        where tenant_id = ${tenantId}
        order by created_at desc
        limit ${limit}
      `
    },
    async findById(id: string) {
      const rows = await tx`
        select id, name, created_at from projects
        where tenant_id = ${tenantId} and id = ${id}
        limit 1
      `
      return rows[0] ?? null
    },
    async create(name: string) {
      const [row] = await tx`
        insert into projects (tenant_id, name)
        values (${tenantId}, ${name})
        returning id, name, created_at
      `
      return row
    },
  }
}
```

Mengembalikan `null` untuk rekaman yang ada di tenant lain menjaga API tetap jujur: `404 Not Found` tidak berbeda dari "milik orang lain", dan itulah yang Anda inginkan.

### Langkah 7: Batasi Cache dan Invalidasinya per Tenant

Dengan helper kunci di tempatnya, pembacaan cache menjadi membosankan dan aman. Bagian yang halus adalah invalidasi: perubahan paket, penangguhan, atau impor massal dapat membatalkan nilai turunan untuk seluruh tenant, jadi simpan kunci turunan itu di bawah satu namespace yang dapat Anda pindai atau beri versi.

```typescript
import { RedisClient } from 'bun'

const redis = new RedisClient(process.env.REDIS_URL!)

export const key = (tenantId: string, ...parts: string[]) =>
  `t:${tenantId}:${parts.join(':')}`

export async function cachedProject(
  tenantId: string,
  projectId: string,
  load: () => Promise<Project | null>,
) {
  const cacheKey = key(tenantId, 'project', projectId)
  const hit = await redis.get(cacheKey)
  if (hit) {
    const envelope = JSON.parse(hit) as { tenantId: string; data: Project }
    if (envelope.tenantId === tenantId) return envelope.data
  }
  const project = await load()
  if (project) {
    await redis.set(
      cacheKey,
      JSON.stringify({ tenantId, data: project }),
      'EX',
      300,
    )
  }
  return project
}
```

Jika Anda lebih suka namespace per tenant, Anda juga dapat memberi versi: simpan epoch cache tenant di `t:<tenantId>:epoch` dan sertakan di kunci. Menaikkan epoch akan membatalkan setiap entri turunan untuk tenant itu sekaligus, dan itu persis yang seharusnya dilakukan perintah "bersihkan cache workspace ini".

### Langkah 8: Tegakkan Kuota Request dengan Penghitung Redis

Penghitung fixed-window cukup untuk pembatasan tingkat paket dan hanya membutuhkan satu `INCR` plus satu `EXPIRE`. Terapkan di `onBeforeHandle` agar validasi dan pekerjaan basis data tidak pernah berjalan untuk request yang sudah melewati anggaran, dan kunci penghitungnya per tenant *dan* kelas rute agar endpoint laporan yang mahal tidak dapat menghabiskan seluruh jatah.

```typescript
import { Elysia } from 'elysia'
import { RedisClient } from 'bun'

const redis = new RedisClient(process.env.REDIS_URL!)

const limits = { free: 60, pro: 600, enterprise: 6000 } as const
const costs = { read: 1, write: 2, export: 10 } as const

export const quota = new Elysia({ name: 'quota' }).onBeforeHandle(
  { as: 'scoped' },
  async ({ tenant, request, set }) => {
    const minute = Math.floor(Date.now() / 60_000)
    const routeClass = request.headers.get('x-route-class') ?? 'read'
    const cost = costs[routeClass as keyof typeof costs] ?? 1
    const counterKey = `quota:${tenant.id}:${routeClass}:${minute}`
    const used = await redis.incrby(counterKey, cost)
    if (used === cost) await redis.expire(counterKey, 120)
    const budget = limits[tenant.plan] ?? limits.free
    if (used > budget) {
      set.status = 429
      set.headers['retry-after'] = String(60 - Math.floor((Date.now() % 60_000) / 1000))
      return {
        error: 'quota_exceeded',
        plan: tenant.plan,
        limit: budget,
        retryAfterSeconds: Number(set.headers['retry-after']),
      }
    }
  },
)
```

Untuk kuota entitas (proyek per paket, kursi, penyimpanan), hitung di dalam transaksi tulis dan tolak dengan `402` sebelum insert. Menempatkan kuota entitas di transaksi yang sama dengan penulisan menghindari balapan di mana dua pembuatan bersamaan sama-sama lolos pemeriksaan batas.

### Langkah 9: Jalankan Background Job dalam Konteks Tenant

Gunakan tabel outbox agar status job hidup berdampingan dengan data yang menghasilkannya, dan biarkan satu loop worker mengklaim pekerjaan dengan `skip locked`. Worker harus masuk kembali ke `withTenant` untuk setiap job; ia tidak boleh memakai satu transaksi untuk beberapa tenant.

```typescript
export async function runOutboxBatch(batchSize = 20) {
  const jobs = await sql<Job[]>`
    select id, tenant_id, kind, payload, attempts
    from outbox
    where status = 'pending' and run_at <= now()
    order by run_at
    limit ${batchSize}
    for update skip locked
  `

  for (const job of jobs) {
    await withTenant(job.tenant_id, async (tx) => {
      await handlers[job.kind](tx, job.payload)
      await tx`update outbox set status = 'done', attempts = attempts + 1 where id = ${job.id}`
    }).catch(async (error) => {
      await withTenant(job.tenant_id, async (tx) => {
        await tx`
          update outbox
          set attempts = attempts + 1,
              status = ${job.attempts + 1 >= 5 ? 'failed' : 'pending'},
              run_at = now() + interval '1 minute'
          where id = ${job.id}
        `
      })
      console.error({ jobId: job.id, tenantId: job.tenant_id, error })
    })
  }
}
```

Dua detail penting di sini. Pertama, handler kegagalan berjalan dalam transaksi berlingkup tenant sendiri sehingga pembaruan status gagal itu pun tunduk pada RLS. Kedua, kunci idempotensi berada di dalam handler dan harus menyertakan id tenant, karena "email selamat datang terkirim" untuk tenant A tidak berarti apa pun bagi tenant B.

### Langkah 10: Provisioning Tenant Baru secara Transaksional

Provisioning adalah alur kerja, bukan satu insert. Lakukan dalam satu transaksi agar workspace setengah jadi tidak mungkin terjadi, lalu antrekan pekerjaan lanjutan (pengisian data, email selamat datang, backfill analitik) lewat outbox.

```typescript
export async function provisionTenant(input: { slug: string; name: string }) {
  return sql.begin(async (tx) => {
    const [tenant] = await tx<Tenant[]>`
      insert into tenants (slug, name, plan, status)
      values (${input.slug}, ${input.name}, 'free', 'active')
      returning id, slug, plan, status
    `
    await tx`insert into tenant_settings (tenant_id) values (${tenant.id})`
    await tx`
      insert into outbox (tenant_id, kind, payload)
      values (${tenant.id}, 'tenant.seed', ${JSON.stringify({ slug: input.slug })}::jsonb)
    `
    return tenant
  }) as Promise<Tenant>
}
```

Tegakkan keunikan pada `tenants.slug` agar dua pendaftaran bersamaan tidak sama-sama mengklaim subdomain; insert kedua gagal dengan bersih dan Anda bisa mengembalikan error validasi yang ramah.

### Langkah 11: Uji Isolasi dengan Pengujian Negatif

Pengujian positif membuktikan fitur bekerja. Isolasi dibuktikan oleh pengujian yang menegaskan sebuah tenant *tidak dapat* menjangkau data tenant lain. Bangun fixture sebagai dua tenant independen dengan satu pengguna masing-masing, dan tegaskan `404` (bukan `403`) pada pembacaan, pembaruan, dan penghapusan lintas tenant.

```typescript
import { describe, expect, it, beforeAll } from 'bun:test'
import { app } from '../src/app'

describe('tenant isolation', () => {
  let projectA: string
  let tokenB: string

  beforeAll(async () => {
    const res = await app.handle(
      new Request('http://acme.localhost/projects', {
        method: 'POST',
        headers: {
          'content-type': 'application/json',
          authorization: `Bearer ${process.env.TEST_TOKEN_A}`,
        },
        body: JSON.stringify({ name: 'Acme roadmap' }),
      }),
    )
    projectA = (await res.json()).id

    const login = await app.handle(
      new Request('http://globex.localhost/auth/login', {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({ email: process.env.TEST_USER_B, password: process.env.TEST_PASS_B }),
      }),
    )
    tokenB = (await login.json()).accessToken
  })

  it('rejects cross-tenant reads with 404', async () => {
    const res = await app.handle(
      new Request(`http://globex.localhost/projects/${projectA}`, {
        headers: { authorization: `Bearer ${tokenB}` },
      }),
    )
    expect(res.status).toBe(404)
  })

  it('does not allow a tenant B token on tenant A subdomain', async () => {
    const res = await app.handle(
      new Request('http://acme.localhost/projects', {
        headers: { authorization: `Bearer ${tokenB}` },
      }),
    )
    expect(res.status).toBe(401)
  })
})
```

Jalankan suite ini terhadap basis data di mana role aplikasi tunduk pada RLS, bukan sebagai superuser. Lalu tambahkan satu pengujian yang sengaja melewati predikat aplikasi (query mentah di dalam `withTenant`) dan memastikan RLS tetap membatasi hasilnya — itulah pengujian yang menangkap kebijakan yang belum pernah diterapkan pada tabel baru.

### Langkah 12: Catat Konteks Tenant dan Audit Percobaan Lintas Tenant

Lampirkan id tenant ke setiap baris log terstruktur dan span, serta pancarkan event audit setiap kali tenant pada token tidak cocok dengan tenant yang ditentukan, atau ketika pencarian meleset di dalam cakupan tenant itu sendiri. Keduanya adalah dua sinyal yang mendahului laporan kebocoran.

```typescript
export const requestLog = new Elysia({ name: 'request-log' }).onAfterHandle(
  { as: 'scoped' },
  ({ tenant, request, set }) => {
    console.log(
      JSON.stringify({
        msg: 'request',
        tenantId: tenant.id,
        plan: tenant.plan,
        method: request.method,
        path: new URL(request.url).pathname,
        status: set.status ?? 200,
        requestId: request.headers.get('x-request-id'),
      }),
    )
  },
)
```

Jauhkan `tenantId` dari label metrik (Praktik Terbaik 9) dan dari apa pun yang dapat dibaca tenant itu sendiri. Saat Anda membutuhkan dasbor per tenant, agregasikan dari penyimpanan analitik append-only di mana id tenant adalah filter query, bukan nama stream.

## Kesimpulan

Multi-tenancy adalah masalah integritas data yang memakai kostum arsitektur. Pola-pola dalam panduan ini menumpuk pertahanan sehingga satu kesalahan tidak menjadi kebocoran: penentuan tenant terjadi sebelum routing, token terikat pada tenant, repository tidak dapat berjalan tanpa cakupan, RLS PostgreSQL menolak mengembalikan baris tenant lain, kunci cache dibangun oleh satu helper, kuota mengisolasi tetangga yang berisik, background job masuk kembali ke konteks tenant, dan pengujian negatif menjaga seluruh rantai tetap jujur. Terapkan dalam urutan itu; masing-masing mempersempit radius dampak dari semua yang datang setelahnya.
