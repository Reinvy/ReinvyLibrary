---
title: "Cheatsheet Metadata dan SEO Next.js"
description: "Referensi cepat untuk Metadata API Next.js dan SEO teknis: metadata statis dan dinamis, template judul, metadataBase, kartu Open Graph dan Twitter, gambar OG yang dihasilkan, sitemap, robots, manifest, canonical dan alternatif hreflang, data terstruktur JSON-LD, serta ekspor viewport."
category: "frontend"
technology: "nextjs"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheatsheet Metadata dan SEO Next.js

## Tabel Referensi Cepat

| Aksi | Kode / Konfigurasi | Deskripsi |
|------|--------------------|-----------|
| Metadata statis | `export const metadata: Metadata = {}` | Dideklarasikan di `layout.tsx` atau `page.tsx`; berlaku untuk segmen tersebut ke bawah |
| Metadata dinamis | `export async function generateMetadata()` | Segmen yang sama, tidak bisa berdampingan dengan ekspor `metadata` |
| Menyelesaikan URL relatif | `metadataBase: new URL('https://acme.example')` | Wajib untuk canonical relatif, alternatif canonical, dan path gambar OG |
| Template judul | `title: { template: '%s — Acme', default: 'Acme' }` | Layout menyediakan template; halaman anak cukup memberi string biasa |
| Judul absolut | `title: { absolute: 'Post 42' }` | Melewati template induk untuk rute tersebut |
| URL canonical | `alternates: { canonical: '/blog/hello' }` | Diselesaikan terhadap `metadataBase` dan dirender sebagai tag link rel canonical |
| Alternatif bahasa | `alternates: { languages: { 'id-ID': '/id/blog' } }` | Menghasilkan tautan hreflang untuk setiap varian locale |
| Field kartu sosial | `openGraph: { title, images, type }` | Twitter memakai `twitter: { card, images }` |
| Noindex per halaman | `robots: { index: false, follow: false }` | Mengeluarkan satu rute dari indeks tanpa menyentuh robots.txt |
| Gambar OG hasil generate | `app/opengraph-image.tsx` | Konvensi file; ekspor default mengembalikan `ImageResponse` |
| Gambar OG statis | `app/opengraph-image.png` | Disarankan 1200x630, teks alt berasal dari file `.alt.txt` di sebelahnya |
| Sitemap | `app/sitemap.ts` | Disajikan di `/sitemap.xml`; statis secara default |
| File robots | `app/robots.ts` | Disajikan di `/robots.txt` |
| Web manifest | `app/manifest.ts` | Disajikan di `/manifest.webmanifest` |
| Ikon | `app/icon.tsx`, `app/apple-icon.png` | Hasil generate atau statis, dikenali lewat konvensi file |
| Data terstruktur | `<script type="application/ld+json">` | Dirender di sisi server di dalam komponen halaman |
| Field viewport | `export const viewport: Viewport` | `themeColor` dan `colorScheme` tinggal di sini, bukan di `metadata` |
| Metadata blocking untuk bot | `htmlLimitedBots: /.*/` | Membuat metadata memblokir streaming untuk semua klien |
| Cek head yang dirender | `curl -s localhost:3000/blog/hello` | Baca tag `<title>` dan meta langsung dari respons HTML |
| Revalidasi setelah edit | `revalidatePath('/sitemap.xml')` | Menyegarkan rute metadata yang ter-cache tanpa redeploy |

## Perintah Umum

### Memeriksa File Metadata

```bash
# Semua rute metadata dan konvensi file di direktori app
find src/app -maxdepth 3 \( -name "opengraph-image.*" -o -name "twitter-image.*" -o -name "sitemap.ts" -o -name "robots.ts" -o -name "manifest.ts" -o -name "icon.*" \)

# Cek tipe untuk ekspor metadata dan viewport
npx tsc --noEmit

# Build dan baca ringkasan prerender untuk rute metadata
npx next build
```

### Inspeksi Lokal

```bash
# Tag title yang dirender
curl -s http://localhost:3000/blog/hello | grep -o '<title>[^<]*</title>'

# Tag Open Graph
curl -s http://localhost:3000/blog/hello | grep -o '<meta property="og:[^>]*>'

# Canonical dan alternatif hreflang
curl -s http://localhost:3000/en/blog/hello | grep -o '<link rel="alternate"[^>]*>'

# Rute metadata yang dihasilkan
curl -s http://localhost:3000/robots.txt
curl -s http://localhost:3000/sitemap.xml
curl -s http://localhost:3000/manifest.webmanifest

# Pastikan blok JSON-LD muncul
curl -s http://localhost:3000/blog/hello | grep -o 'application/ld+json'
```

### Memverifikasi Endpoint Gambar OG

```bash
# Header dulu: status, content type, dan ukuran
curl -sI http://localhost:3000/opengraph-image

# Gambar per artikel yang dihasilkan dari segmen rute
curl -sI http://localhost:3000/blog/hello/opengraph-image

# Simpan gambar untuk melihat tata letaknya secara manual
curl -s http://localhost:3000/blog/hello/opengraph-image -o /tmp/og.png
```

### Pemeriksaan Cache dan Revalidasi

```bash
# Rute sitemap, robots, dan manifest harus tampil statis di output build
npx next build 2>&1 | grep -A2 "sitemap"

# Loop development: ubah file rute lalu muat ulang untuk merender metadata lagi
touch src/app/sitemap.ts
```

## Potongan Kode

### Metadata Seluruh Situs dengan Template Judul (app/layout.tsx)

```tsx
import type { Metadata } from 'next';

const siteUrl = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://acme.example';

export const metadata: Metadata = {
  metadataBase: new URL(siteUrl),
  title: {
    default: 'Acme Engineering',
    template: '%s | Acme Engineering',
  },
  description: 'Catatan lapangan tentang membangun aplikasi web yang andal.',
  applicationName: 'Acme Engineering',
  openGraph: {
    type: 'website',
    siteName: 'Acme Engineering',
    locale: 'en_US',
    url: '/',
  },
  twitter: {
    card: 'summary_large_image',
    creator: '@acme',
  },
  robots: {
    index: true,
    follow: true,
    googleBot: { index: true, follow: true, 'max-image-preview': 'large' },
  },
};
```

### Judul Halaman Statis dan Canonical (app/blog/page.tsx)

```tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Blog',
  description: 'Semua artikel yang diterbitkan tim engineering Acme.',
  alternates: {
    canonical: '/blog',
    languages: {
      'en-US': '/en/blog',
      'id-ID': '/id/blog',
    },
  },
};
```

### Metadata Dinamis dari Data (app/blog/[slug]/page.tsx)

```tsx
import type { Metadata } from 'next';
import { getPost } from '@/lib/posts';

type Props = { params: Promise<{ slug: string }> };

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);

  if (!post) {
    return { title: 'Post tidak ditemukan', robots: { index: false, follow: false } };
  }

  const path = `/blog/${post.slug}`;

  return {
    title: post.title,
    description: post.excerpt,
    alternates: {
      canonical: path,
      languages: {
        'en-US': `/en${path}`,
        'id-ID': `/id${path}`,
      },
    },
    openGraph: {
      type: 'article',
      title: post.title,
      description: post.excerpt,
      publishedTime: post.publishedAt,
      url: path,
      images: [{ url: `${path}/opengraph-image`, width: 1200, height: 630 }],
    },
  };
}
```

### Membaca Promise Metadata Induk

```tsx
import type { Metadata, ResolvingMetadata } from 'next';

type Props = { params: Promise<{ slug: string }> };

export async function generateMetadata(
  { params }: Props,
  parent: Promise<ResolvingMetadata>,
): Promise<Metadata> {
  const { slug } = await params;
  const parentMetadata = await parent;
  const parentTitle = parentMetadata.title;

  return {
    title: `${slug} notes`,
    description: `Artikel tentang ${slug}`,
    // Berguna saat Anda perlu mewarisi gambar atau locale alternatif yang sudah diselesaikan
    openGraph: { images: parentMetadata.openGraph?.images ?? [] },
    // Judul induk biasanya berupa objek template, jadi log nilainya saat development
    keywords: typeof parentTitle === 'string' ? [parentTitle] : undefined,
  };
}
```

### Menjaga Pratinjau Draft dari Indeks

```tsx
import type { Metadata } from 'next';
import { draftMode } from 'next/headers';

export async function generateMetadata(): Promise<Metadata> {
  const { isEnabled } = await draftMode();

  return {
    title: isEnabled ? 'Pratinjau draft' : 'Acme Engineering',
    robots: isEnabled
      ? { index: false, follow: false }
      : { index: true, follow: true },
  };
}
```

### Gambar Open Graph Hasil Generate (app/blog/[slug]/opengraph-image.tsx)

```tsx
import { ImageResponse } from 'next/og';
import { getPost } from '@/lib/posts';

export const size = { width: 1200, height: 630 };
export const contentType = 'image/png';
export const alt = 'Gambar sampul artikel';

export default async function Image({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getPost(slug);
  const title = post?.title ?? 'Acme Engineering';

  return new ImageResponse(
    (
      <div
        style={{
          display: 'flex',
          flexDirection: 'column',
          justifyContent: 'space-between',
          width: '100%',
          height: '100%',
          padding: 64,
          background: '#0B1020',
          color: '#F8FAFC',
          fontSize: 64,
        }}
      >
        <span style={{ fontSize: 28, opacity: 0.7 }}>acme.example</span>
        <span>{title}</span>
      </div>
    ),
    size,
  );
}
```

### Beberapa Gambar OG per Rute

```tsx
type Props = { params: Promise<{ slug: string }> };

export function generateImageMetadata({ params }: Props) {
  return [
    { id: 'wide', alt: 'Sampul artikel lebar', size: { width: 1200, height: 630 }, contentType: 'image/png' },
    { id: 'square', alt: 'Kartu sosial persegi', size: { width: 1200, height: 1200 }, contentType: 'image/png' },
  ];
}

export default async function Image({ id }: { id: string }) {
  const isSquare = id === 'square';
  return new ImageResponse(
    (
      <div
        style={{
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
          width: '100%',
          height: '100%',
          background: '#0B1020',
          color: '#F8FAFC',
          fontSize: 56,
        }}
      >
        {isSquare ? 'Kartu persegi' : 'Sampul lebar'}
      </div>
    ),
    { width: 1200, height: isSquare ? 1200 : 630 },
  );
}
```

### Sitemap dengan Alternatif Locale (app/sitemap.ts)

```ts
import type { MetadataRoute } from 'next';
import { getAllPosts } from '@/lib/posts';

const base = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://acme.example';

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getAllPosts();

  const postEntries: MetadataRoute.Sitemap = posts.map((post) => ({
    url: `${base}/blog/${post.slug}`,
    lastModified: post.updatedAt,
    changeFrequency: 'weekly',
    priority: 0.7,
    // Alternatif per entri didukung sejak Next.js 15
    alternates: {
      languages: {
        en: `${base}/en/blog/${post.slug}`,
        id: `${base}/id/blog/${post.slug}`,
      },
    },
  }));

  return [
    { url: base, lastModified: new Date(), changeFrequency: 'daily', priority: 1 },
    ...postEntries,
  ];
}
```

### Rute Robots dengan Aturan Crawler (app/robots.ts)

```ts
import type { MetadataRoute } from 'next';

const base = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://acme.example';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      { userAgent: '*', allow: '/', disallow: ['/admin', '/api/', '/preview'] },
      { userAgent: 'GPTBot', disallow: '/' },
    ],
    sitemap: `${base}/sitemap.xml`,
    host: base,
  };
}
```

### Web App Manifest (app/manifest.ts)

```ts
import type { MetadataRoute } from 'next';

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: 'Acme Engineering',
    short_name: 'Acme',
    description: 'Catatan lapangan tentang membangun aplikasi web yang andal.',
    start_url: '/',
    display: 'standalone',
    background_color: '#0B1020',
    theme_color: '#0B1020',
    icons: [
      { src: '/icon-192.png', sizes: '192x192', type: 'image/png' },
      { src: '/icon-512.png', sizes: '512x512', type: 'image/png' },
    ],
  };
}
```

### Data Terstruktur JSON-LD pada Artikel

```tsx
import { getPost } from '@/lib/posts';

export default async function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getPost(slug);
  if (!post) return null;

  const jsonLd = {
    '@context': 'https://schema.org',
    '@type': 'BlogPosting',
    headline: post.title,
    description: post.excerpt,
    datePublished: post.publishedAt,
    dateModified: post.updatedAt,
    author: { '@type': 'Person', name: post.author },
    mainEntityOfPage: `https://acme.example/blog/${post.slug}`,
  };

  return (
    <article>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
      />
      <h1>{post.title}</h1>
      <p>{post.excerpt}</p>
    </article>
  );
}
```

### Ekspor Viewport (app/layout.tsx)

```tsx
import type { Viewport } from 'next';

export const viewport: Viewport = {
  width: 'device-width',
  initialScale: 1,
  colorScheme: 'light dark',
  themeColor: [
    { media: '(prefers-color-scheme: light)', color: '#ffffff' },
    { media: '(prefers-color-scheme: dark)', color: '#0B1020' },
  ],
};
```

### Konvensi Metadata Berbasis File

```text
app/
├── layout.tsx
├── robots.ts                     -> /robots.txt
├── sitemap.ts                    -> /sitemap.xml
├── manifest.ts                   -> /manifest.webmanifest
├── icon.tsx                      -> favicon hasil generate
├── apple-icon.png                -> /apple-icon.png
├── opengraph-image.png           -> /opengraph-image default
├── opengraph-image.alt.txt       -> teks alt untuk gambar statis
└── blog/
    ├── page.tsx
    └── [slug]/
        ├── page.tsx
        ├── opengraph-image.tsx   -> gambar OG per artikel
        └── twitter-image.tsx     -> kartu khusus Twitter (opsional)
```

### Menahan Metadata Sampai Render Selesai

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  // Next.js men-stream metadata untuk sebagian besar klien agar shell HTML
  // bisa dikirim lebih awal; bot yang cocok di sini menunggu metadata dulu.
  // Pakai /.*/ agar semua klien menunggu.
  htmlLimitedBots: /Googlebot|bingbot|GPTBot/i,
};

export default nextConfig;
```

### Menyegarkan Metadata Ter-cache Setelah Edit Konten

```ts
import { revalidatePath } from 'next/cache';

export async function publishPost(slug: string) {
  await savePost({ slug, status: 'published' });
  revalidatePath(`/blog/${slug}`);
  revalidatePath('/blog');
  revalidatePath('/sitemap.xml');
}
```
