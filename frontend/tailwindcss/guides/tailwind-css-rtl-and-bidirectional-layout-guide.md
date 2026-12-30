---
title: "Tailwind CSS RTL and Bidirectional Layout Engineering Guide"
description: "An advanced guide to direction-agnostic interfaces with Tailwind CSS: logical property utilities, document-level dir switching, sparing rtl:/ltr: variants, mirrored components, bidirectional data isolation, Arabic and CJK typography, and CI gates that keep both directions honest."
category: "frontend"
technology: "tailwindcss"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Tailwind CSS RTL and Bidirectional Layout Engineering Guide

## Introduction

Shipping an Arabic or Hebrew locale is not "the same page, mirrored". Tailwind's spacing, inset, border, and radius utilities are named after physical edges: `ml-4`, `pr-6`, `left-0`, `text-left`, `border-l`, `rounded-tl-lg`. Each of those keeps pointing at the left side of the viewport when the document switches to `dir="rtl"`. The usual reaction is to bolt an `rtl:` variant onto every one of them, which doubles the class surface, rots the moment someone adds a class, and still leaves hand-built misalignments where a variant was forgotten.

Tailwind already ships the better answer in the form of logical utilities: `ms-*` and `me-*` (margin-inline-start / end), `ps-*` and `pe-*`, `start-*` and `end-*` for inset, `text-start` and `text-end`, `border-s` / `border-e`, and `rounded-s-*` / `rounded-se-*`. These compile to CSS logical properties that resolve against the element's computed direction, so one stylesheet serves both directions. Then there is a smaller set of geometry that genuinely has no logical equivalent — an arrow icon that should point the other way, a translated drawer whose sign must invert, a decorative gradient that should sweep away from the reading edge, a popover whose transform origin shifts. For those, `rtl:` and `ltr:` variants are the right tool.

This guide is the production checklist that sits on top of that hierarchy: how to make direction a document-level fact instead of a per-component prop, how to migrate a codebase from physical to logical utilities without breaking the LTR build, which components must never mirror (numbers, code, media, charts, timelines), how to isolate bidirectional data so an order ID does not scramble a sentence, how to tune Arabic and CJK typography instead of applying Latin metrics everywhere, and how to gate the whole thing in CI so a regression is caught before translation review does. It assumes Tailwind v4 with the CSS-first setup and a component framework such as React or Svelte — the patterns are framework-agnostic, the snippets use React and plain CSS.

## Best Practices

### 1. Make Direction a Document-Level Fact, Not a Component Prop

Set `lang` and `dir` on the `html` element and let every component inherit direction from the cascade. The moment components accept an `isRtl` boolean, you have duplicated layout logic in every file, and the files that forgot the prop are the ones that break in Arabic. Logical utilities and `rtl:` variants both read the inherited direction, so nothing below the root needs to know which language is active.

The practical rule: if a component needs to know direction, it is a styling problem that belongs in CSS or a variant, not in props. Reserve JS-side direction knowledge for the two places that genuinely need it — the locale switcher that writes the attribute, and third-party widgets that take a `dir` option instead of inheriting it.

### 2. Default to Logical Utilities and Treat the Physical Ones as Legacy

Logical utilities are a rename, not a redesign. Most of a migration is a find-and-replace; the mapping is mechanical:

```text
| Physical utility            | Logical equivalent        | Resolves against          |
|-----------------------------|---------------------------|---------------------------|
| ml-4 / mr-4                 | ms-4 / me-4               | margin-inline-start / end |
| pl-* / pr-*                 | ps-* / pe-*               | padding-inline-start / end|
| left-* / right-*            | start-* / end-*           | inset-inline-start / end  |
| text-left / text-right      | text-start / text-end     | start / end               |
| border-l / border-r         | border-s / border-e       | inline-start / end        |
| rounded-l-* / rounded-r-*   | rounded-s-* / rounded-e-* | inline-start / end        |
| rounded-tl-* / rounded-tr-* | rounded-ss-* / rounded-se-*| start-start / start-end   |
| rounded-bl-* / rounded-br-* | rounded-es-* / rounded-ee-*| end-start / end-end       |
```

Two more swaps belong in the same sweep. Replace `space-x-*` on flex and grid containers with `gap-*`: gap is direction-agnostic by construction, while `space-x-*` carries a reverse-margin mechanism that is easy to lose when classes are composed. And stop reaching for `translate-x-*` for layout offsets — its sign is physical, so every offset needs an RTL twin.

### 3. Reserve `rtl:` and `ltr:` for Geometry That Has No Logical Equivalent

Variants are for the exception list, and the exception list is short: directional glyphs, transforms, transform-origin, gradient direction, and offset shadows. A directional icon is the canonical case — one `rtl:-scale-x-100` on the `svg` mirrors every chevron, back arrow, and breadcrumb separator at once. A drawer that slides from `end` to `end` needs no variant at all if it is positioned with `end-0` and animated with a logical transform; if it is animated with `translate-x-full`, it needs `rtl:-translate-x-full` alongside.

Do not mirror containers wholesale. `scale-x-[-1]` on a card flips its text, its badges, and its images along with the layout. Mirror the direction-bearing child, not the surface around it.

### 4. Keep Unmirrorable Content Out of the Flow

Some content has an intrinsic direction that is not negotiable: numerals in tables, code blocks, keyboard shortcut glyphs, media timelines, chart axes, file trees, and progress bars. Give those subtrees `dir="ltr"` and let the surrounding sentence stay RTL. Doing it at the subtree level is far more predictable than trying to patch individual glyphs, and it also stops the bidi algorithm from moving punctuation to the wrong end of a value.

The same applies to inputs whose value is machine-readable — phone numbers, IBANs, card numbers, URLs, coupon codes. The label is prose and should follow the document direction; the input value is data and should be pinned LTR.

### 5. Isolate Mixed-Direction Data Instead of Trusting Punctuation Position

When a Latin identifier is dropped into an Arabic sentence, the bidi algorithm reorders surrounding punctuation and digits in ways that look like typos: a trailing colon jumps to the start of the value, a hyphen disappears behind the number, a date reads backwards. Wrapping the value in a `bdi` element isolates its internal direction from the paragraph without changing how it is displayed.

Two habits cover nearly every case. First, wrap every interpolated identifier — order numbers, tracking codes, invoice references, versions — in `bdi` or a component that renders one. Second, give numeric displays `tabular-nums` plus `text-start` so column alignment survives the direction switch. For strings that must be pinned to a direction regardless of content, add `dir="ltr"` on the same element.

### 6. Tune Typography per Script Instead of Applying One Global Constant

Latin defaults are quietly hostile to other scripts. Positive `letter-spacing` breaks the cursive joining of Arabic and Persian letters, so `tracking-wide` on an Arabic heading turns words into disconnected glyph clusters. `uppercase` and `capitalize` are meaningless in Arabic and destabilize some Indic scripts. Arabic also needs markedly taller line height than Latin to avoid colliding ascenders and diacritics; CJK needs different line-breaking rules and should not be hyphenated or letter-spaced for emphasis. Meanwhile, `text-wrap: balance` on headings and `leading-relaxed` for body copy are good defaults in every script.

Scope these with `:lang()` in a base layer so the rules follow the language rather than a class you have to remember. `:lang(ar)` is supported in every current browser, and Tailwind's arbitrary variant `[&:lang(ar)]:leading-[1.85]` covers the one-off cases.

### 7. Mirror at the Container Level and Patch the Exceptions

Because flexbox and grid lay out along the inline axis, a `flex-row` container already flips under `dir="rtl"` — icons land on the correct side, buttons reorder, breadcrumbs read right to left. That is the whole reason to prefer container-level layout: you write `flex items-center gap-3` once and it works in both directions. Anything positioned with `start-*`/`end-*`, `ms-*`/`me-*`, `text-start`/`text-end`, or `border-s`/`border-e` is already direction-neutral.

The exception list from Best Practice 3 is what remains to patch, plus two container habits: keep `text-start` on prose blocks instead of `text-left`, and keep icon-plus-label markup as a single flex container rather than absolute-positioning the icon to a physical edge.

### 8. Make Forms Direction-Consistent, Including Validation

Forms are where RTL bugs become customer-visible. Email, phone, and card inputs should keep their value LTR while labels, help text, and error messages follow the document direction. Leading icons go at inline-start (`ps-10` to reserve room, icon at `start-3`); trailing icons such as a password reveal or a validation tick go at inline-end. Error messages get `ps-1` alignment and a small logical mark before the text so the reading direction is consistent.

Native controls need a nudge too: date and time inputs render their picker chrome per direction, selects keep the indicator at inline-end automatically, and checkboxes/radios read better when the label sits after the control in DOM order with `gap-2` instead of a margin.

### 9. Persist Direction With the Locale and Never Flash the Wrong One

Direction is a property of the locale, not a user toggle, so store it beside the locale in one config table and write both attributes together. When the server renders the document, read the locale from a cookie so `lang` and `dir` are correct in the first HTML byte — a client-only flip produces a visible reflow, and on slow connections users read half an LTR paragraph before it mirrors.

If the theme, the direction, and the locale are all persisted, update them in one place (a single cookie write plus attribute assignments) rather than three independent effects that can fight each other.

### 10. Gate Both Directions in CI

Visual review catches some RTL bugs, but the cheap ones regress silently. Three gates pay for themselves fast: a lint/CI check that rejects newly introduced physical direction utilities, a Playwright project matrix that runs the suite in both directions, and screenshot assertions for the handful of screens where mirroring is load-bearing. Add a check against the known-bad pattern of a handedness assumption in a component test where practical. All four are cheap and run in the existing pipeline.

## Implementation Steps

### Step 1: Set `lang` and `dir` on the Document Root

Start from the server-rendered document. The locale table is the single source of truth for both attributes:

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

Then render the attributes in the root layout. In the Next.js App Router a route-level `params.locale` works well; for other frameworks, read a cookie or a request header:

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

### Step 2: Define Direction-Aware Tokens Where CSS Is Required

Logical utilities cover spacing and inset, but gradients, shadows, and background positions are declared once in CSS and need a per-direction override. Express them as custom properties in a base layer so components consume a token rather than branching:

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

Components then use `hero-surface` and `card-shadow` and never mention direction. If you prefer inline utilities, Tailwind v4 accepts the token directly: `bg-[image:var(--hero-gradient)]`.

### Step 3: Audit the Codebase for Physical Utilities

Before changing anything, get a baseline count. This ripgrep sweep lists the unambiguous offenders; each batch you convert should shrink the number until only intentional cases remain:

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

`left-*` and `right-*` are the ambiguous ones: they may be inset utilities, or they may be part of a longer token in a custom class name. Review those by hand. The rest are safe to rename mechanically.

### Step 4: Codemod the Mechanical Renames

Rewrite the safe subset with a script, then read the diff before committing. Keeping the mapping table in the script makes the migration repeatable for the next project, and limits the regexes so they only match whole utility tokens:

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

Two follow-ups the script cannot do: `space-x-*` on non-flex containers was probably a layout bug already, and any `-translate-x-*` or `left-*` inset still needs a human decision. Also check composed class strings — a template literal that concatenates `text-` with a variable will not be matched, which is why the CI gate in Step 10 exists.

### Step 5: Build a Direction-Aware Icon Component

Directional glyphs become a single component that knows whether it mirrors. Symmetric icons (search, settings, close) pass through untouched; directional icons (chevrons, arrows, reply, undo) mirror:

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

Keeping the mirror decision in one map means the icon set stays internally consistent, and reviewers can see at a glance which glyphs assume a reading direction.

### Step 6: Isolate Bidirectional Data Values

Wrap interpolated identifiers so they cannot reorder the sentence around them:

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

Use it for references and identifiers inside prose, and pin machine-readable inputs the same way:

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

The surrounding paragraph keeps the document direction; the value keeps its own. Neither influences the other's ordering.

### Step 7: Add Script-Specific Typography Rules

Put the per-script corrections in the base layer where they follow the `lang` attribute, and let the Latin defaults remain for Latin locales:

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

If a single element needs an exception rather than a whole locale, use an arbitrary variant instead of a stylesheet rule — for example `[&:lang(ar)]:leading-[1.85]` on a hero heading, or `tracking-normal` applied with `[&:lang(ar)]:tracking-normal`.

### Step 8: Make Forms and Validation Direction-Safe

Reserve icon space with logical padding, place the icon with `start-*`, and keep the message aligned to the reading edge:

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

Note the mixing: the field's label and error are prose and follow the document direction, while the input value is LTR. That combination is the one that looks correct to both users and reviewers.

### Step 9: Persist Direction Through the Locale Switcher

Write the locale, the direction, and the persistence cookie in one handler so they can never disagree, then let the server re-render:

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

Because Step 1 reads the same cookie during server rendering, the next request arrives with the correct `lang` and `dir` in the first byte. The client-side attribute writes in the handler exist only to make the in-flight render feel instant.

### Step 10: Enforce Direction Correctness in CI

Add a guard step to the pipeline that fails the build when a physical direction utility sneaks back in. Keep the allowlist explicit so intentional exceptions are discoverable:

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

Then run the suite in both directions by adding an RTL project to Playwright. Layout assertions and screenshot baselines then cover each direction independently, and locale-dependent queries (Arabic labels) are exercised from the same specs:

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

For the screens where mirroring is load-bearing — navigation, drawers, tables, forms — assert the visual state rather than trusting the locale matrix:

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

The CSS assertion is what catches a regression that a screenshot diff might miss on a renderer with different font metrics: it checks that the element actually uses a logical property rather than a physical one that happens to look right.
