---
title: "Next.js Metadata and SEO Cheatsheet"
description: "A quick reference for the Next.js Metadata API and technical SEO: static and dynamic metadata, title templates, metadataBase, Open Graph and Twitter cards, generated OG images, sitemaps, robots, manifests, canonical and hreflang alternates, JSON-LD structured data, and viewport exports."
category: "frontend"
technology: "nextjs"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Next.js Metadata and SEO Cheatsheet

## Quick Reference Table

| Action | Code / Config | Description |
|--------|---------------|-------------|
| Static metadata | `export const metadata: Metadata = {}` | Declared in a `layout.tsx` or `page.tsx`; applies to that segment and below |
| Dynamic metadata | `export async function generateMetadata()` | Same segment, cannot coexist with a `metadata` export |
| Resolve relative URLs | `metadataBase: new URL('https://acme.example')` | Required for relative canonical, canonical alternates, and OG image paths |
| Title template | `title: { template: '%s — Acme', default: 'Acme' }` | Layout supplies the template; child pages set a plain string |
| Absolute title | `title: { absolute: 'Post 42' }` | Skips the parent template for that route |
| Canonical URL | `alternates: { canonical: '/blog/hello' }` | Resolved against `metadataBase` and rendered as a link rel canonical tag |
| Language alternates | `alternates: { languages: { 'id-ID': '/id/blog' } }` | Emits hreflang links for each locale variant |
| Social card fields | `openGraph: { title, images, type }` | Twitter uses `twitter: { card, images }` |
| Per-page noindex | `robots: { index: false, follow: false }` | Removes a route from the index without touching robots.txt |
| Generated OG image | `app/opengraph-image.tsx` | File convention; default export returns an `ImageResponse` |
| Static OG image | `app/opengraph-image.png` | 1200x630 recommended, alt text from the sibling `.alt.txt` file |
| Sitemap | `app/sitemap.ts` | Served at `/sitemap.xml`; static by default |
| Robots file | `app/robots.ts` | Served at `/robots.txt` |
| Web manifest | `app/manifest.ts` | Served at `/manifest.webmanifest` |
| Icons | `app/icon.tsx`, `app/apple-icon.png` | Generated or static, picked up by the file convention |
| Structured data | `<script type="application/ld+json">` | Rendered server-side inside the page component |
| Viewport fields | `export const viewport: Viewport` | `themeColor` and `colorScheme` live here, not in `metadata` |
| Blocking metadata for bots | `htmlLimitedBots: /.*/` | Makes metadata stream-blocking for every client |
| Check rendered head | `curl -s localhost:3000/blog/hello` | Read the `<title>` and meta tags straight from the HTML response |
| Revalidate after edits | `revalidatePath('/sitemap.xml')` | Refreshes a cached metadata route without a redeploy |

## Common Commands

### Inspecting Metadata Files

```bash
# Every metadata route and file convention in the app directory
find src/app -maxdepth 3 \( -name "opengraph-image.*" -o -name "twitter-image.*" -o -name "sitemap.ts" -o -name "robots.ts" -o -name "manifest.ts" -o -name "icon.*" \)

# Type-check metadata and viewport exports
npx tsc --noEmit

# Build and read the prerender summary for the metadata routes
npx next build
```

### Local Inspection

```bash
# Rendered title tag
curl -s http://localhost:3000/blog/hello | grep -o '<title>[^<]*</title>'

# Open Graph tags
curl -s http://localhost:3000/blog/hello | grep -o '<meta property="og:[^>]*>'

# Canonical and hreflang alternates
curl -s http://localhost:3000/en/blog/hello | grep -o '<link rel="alternate"[^>]*>'

# Generated metadata routes
curl -s http://localhost:3000/robots.txt
curl -s http://localhost:3000/sitemap.xml
curl -s http://localhost:3000/manifest.webmanifest

# Confirm the JSON-LD block is present
curl -s http://localhost:3000/blog/hello | grep -o 'application/ld+json'
```

### Verifying the OG Image Endpoint

```bash
# Headers first: status, content type, and size
curl -sI http://localhost:3000/opengraph-image

# Per-article image generated from the route segment
curl -sI http://localhost:3000/blog/hello/opengraph-image

# Save the image for a manual look at the layout
curl -s http://localhost:3000/blog/hello/opengraph-image -o /tmp/og.png
```

### Cache and Revalidation Checks

```bash
# The sitemap, robots, and manifest routes should appear as static in the build output
npx next build 2>&1 | grep -A2 "sitemap"

# Development loop: edit the route file and reload to re-render metadata
touch src/app/sitemap.ts
```

## Code Snippets

### Site-Wide Metadata with a Title Template (app/layout.tsx)

```tsx
import type { Metadata } from 'next';

const siteUrl = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://acme.example';

export const metadata: Metadata = {
  metadataBase: new URL(siteUrl),
  title: {
    default: 'Acme Engineering',
    template: '%s | Acme Engineering',
  },
  description: 'Field notes on building reliable web applications.',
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

### Static Page Title and Canonical (app/blog/page.tsx)

```tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Blog',
  description: 'Every article published by the Acme engineering team.',
  alternates: {
    canonical: '/blog',
    languages: {
      'en-US': '/en/blog',
      'id-ID': '/id/blog',
    },
  },
};
```

### Dynamic Metadata from Data (app/blog/[slug]/page.tsx)

```tsx
import type { Metadata } from 'next';
import { getPost } from '@/lib/posts';

type Props = { params: Promise<{ slug: string }> };

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);

  if (!post) {
    return { title: 'Post not found', robots: { index: false, follow: false } };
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

### Reading the Parent Metadata Promise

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
    description: `Article about ${slug}`,
    // Useful when you need to inherit resolved images or alternate locales
    openGraph: { images: parentMetadata.openGraph?.images ?? [] },
    // Parent title is often a template object, so log it during development
    keywords: typeof parentTitle === 'string' ? [parentTitle] : undefined,
  };
}
```

### Keeping Draft Previews Out of the Index

```tsx
import type { Metadata } from 'next';
import { draftMode } from 'next/headers';

export async function generateMetadata(): Promise<Metadata> {
  const { isEnabled } = await draftMode();

  return {
    title: isEnabled ? 'Draft preview' : 'Acme Engineering',
    robots: isEnabled
      ? { index: false, follow: false }
      : { index: true, follow: true },
  };
}
```

### Generated Open Graph Image (app/blog/[slug]/opengraph-image.tsx)

```tsx
import { ImageResponse } from 'next/og';
import { getPost } from '@/lib/posts';

export const size = { width: 1200, height: 630 };
export const contentType = 'image/png';
export const alt = 'Article cover image';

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

### Multiple OG Images per Route

```tsx
type Props = { params: Promise<{ slug: string }> };

export function generateImageMetadata({ params }: Props) {
  return [
    { id: 'wide', alt: 'Wide article cover', size: { width: 1200, height: 630 }, contentType: 'image/png' },
    { id: 'square', alt: 'Square social card', size: { width: 1200, height: 1200 }, contentType: 'image/png' },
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
        {isSquare ? 'Square card' : 'Wide cover'}
      </div>
    ),
    { width: 1200, height: isSquare ? 1200 : 630 },
  );
}
```

### Sitemap with Locale Alternates (app/sitemap.ts)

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
    // Per-entry alternates are supported from Next.js 15 onward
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

### Robots Route with Crawler Rules (app/robots.ts)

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
    description: 'Field notes on building reliable web applications.',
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

### JSON-LD Structured Data on an Article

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

### Viewport Export (app/layout.tsx)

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

### File-Based Metadata Conventions

```text
app/
├── layout.tsx
├── robots.ts                     -> /robots.txt
├── sitemap.ts                    -> /sitemap.xml
├── manifest.ts                   -> /manifest.webmanifest
├── icon.tsx                      -> generated favicon
├── apple-icon.png                -> /apple-icon.png
├── opengraph-image.png           -> default /opengraph-image
├── opengraph-image.alt.txt       -> alt text for the static image
└── blog/
    ├── page.tsx
    └── [slug]/
        ├── page.tsx
        ├── opengraph-image.tsx   -> per-article OG image
        └── twitter-image.tsx     -> optional Twitter-specific card
```

### Deferring Metadata Until Render Is Complete

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  // Next.js streams metadata for most clients so the HTML shell can flush
  // early; bots matched here wait for the metadata before receiving HTML.
  // Use /.*/ to make every client wait.
  htmlLimitedBots: /Googlebot|bingbot|GPTBot/i,
};

export default nextConfig;
```

### Refreshing Cached Metadata After a Content Edit

```ts
import { revalidatePath } from 'next/cache';

export async function publishPost(slug: string) {
  await savePost({ slug, status: 'published' });
  revalidatePath(`/blog/${slug}`);
  revalidatePath('/blog');
  revalidatePath('/sitemap.xml');
}
```
