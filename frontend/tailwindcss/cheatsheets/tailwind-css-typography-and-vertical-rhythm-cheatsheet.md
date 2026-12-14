---
title: "Tailwind CSS Typography and Vertical Rhythm Cheatsheet"
description: "An advanced reference for type in Tailwind CSS: the --text-* scale with paired line-height, tracking, and weight, fluid clamp() headings, text-wrap balance and pretty, multi-line clamping, tabular numbers, measured line length, vertical rhythm between mixed blocks, and font loading fallbacks that avoid layout shift."
category: "frontend"
technology: "tailwindcss"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Tailwind CSS Typography and Vertical Rhythm Cheatsheet

## Quick Reference Table

| Goal | Class | Resulting CSS |
|------|-------|---------------|
| Base body size | `text-base` | `font-size: 1rem; line-height: 1.5rem` |
| Extra-small caption | `text-xs` | `font-size: 0.75rem; line-height: 1rem` |
| Fluid size from a token | `text-display` | resolves `--text-display` plus its paired line-height |
| Size and leading decoupled | `text-sm/6` | `font-size: 0.875rem; line-height: 1.5rem` |
| Absolute leading | `leading-none` | `line-height: 1` |
| Relative leading | `leading-[1.15]` | `line-height: 1.15` |
| Tight tracking | `tracking-tight` | `letter-spacing: -0.025em` |
| Display tracking | `tracking-tighter` | `letter-spacing: -0.05em` |
| Optical weight for headings | `font-semibold` | `font-weight: 600` |
| Balanced headline wrap | `text-balance` | `text-wrap: balance` |
| Avoid orphaned last word | `text-pretty` | `text-wrap: pretty` |
| Single-line ellipsis | `truncate` | `overflow: hidden; text-overflow: ellipsis; white-space: nowrap` |
| Multi-line clamp | `line-clamp-3` | clamps to three lines with an ellipsis |
| Aligned numeric columns | `tabular-nums` | `font-variant-numeric: tabular-nums` |
| Text figures in prose | `proportional-nums` | `font-variant-numeric: proportional-nums` |
| Small caps for labels | `[font-variant-caps:small-caps]` | `font-variant-caps: small-caps` |
| OpenType ligatures | `[font-feature-settings:'ss01']` | `font-feature-settings: 'ss01'` |
| Measured reading width | `max-w-prose` | `max-width: 65ch` |
| Break long identifiers | `break-words` | `overflow-wrap: break-word` |
| Preserve authored whitespace | `whitespace-pre-wrap` | `white-space: pre-wrap` |
| Automatic hyphenation | `hyphens-auto` | `hyphens: auto` |
| First-line indent | `indent-8` | `text-indent: 2rem` |
| Hanging punctuation | `[-webkit-hyphenate-limit-before:3]` | vendor hyphenation limit |
| Logical start alignment | `text-start` | `text-align: start` |
| Justify with hyphenation | `text-justify` | `text-align: justify` |
| Font stack shortcut | `font-mono` | resolves `--font-mono` |
| Brand font from a token | `font-brand` | resolves `--font-brand` |
| Subtle depth on display text | `text-shadow-sm` | `text-shadow: 0 1px 2px rgb(0 0 0 / 0.1)` |

## Common Commands

### Defining a Custom Type Scale

In Tailwind CSS v4 the whole type scale lives in CSS. Each `--text-*` token can carry a paired line-height, tracking, and weight, so a single class name controls the entire ramp:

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

### Verifying Generated Tokens

```bash
# Confirm every custom step survived the build
npx @tailwindcss/cli -i ./src/app.css -o ./dist/app.css --minify
grep -o -- '--text-[a-z]*:' dist/app.css
```

### Adding the Typography Plugin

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

### Auditing Off-Scale Type Classes

```bash
# Find font sizes that bypass the scale and need a token
grep -RInoE 'text-\[[0-9.]+(rem|px)\]' src --include='*.html' --include='*.svelte'

# Find headings missing an explicit leading or tracking pairing
grep -RIn 'font-bold' src --include='*.html'
```

### Loading Self-Hosted Fonts with a Fallback Metric Override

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

`size-adjust`, `ascent-override`, and friends let the fallback font occupy the same box as the webfont, which removes the cumulative layout shift that `font-display: swap` otherwise causes on headings.

## Code Snippets

### Fluid Display Heading with clamp()

```html
<header class="mx-auto max-w-3xl px-6">
  <p class="text-caption font-semibold tracking-[0.14em] text-indigo-600 uppercase">
    Platform engineering
  </p>
  <h1 class="text-display mt-3 text-balance text-gray-900">
    Ship smaller, ship safer, ship on Fridays
  </h1>
  <p class="text-lead mt-5 max-w-prose text-pretty text-gray-600">
    A deployment pipeline that nobody is afraid to press is worth more than one that
    merely moves fast. This guide covers the last mile.
  </p>
</header>
```

One `clamp()` in the theme replaces a stack of `text-2xl md:text-4xl lg:text-6xl` overrides, so the heading scales continuously instead of jumping at three breakpoints.

### Article Body with a Measured Line Length

```html
<article class="prose prose-gray mx-auto max-w-prose px-6 py-12">
  <p>
    Body text inside <code>max-w-prose</code> stays near 65 characters per line at the
    current font size, which is the comfortable range for long-form reading.
  </p>
  <p>
    Narrower columns increase the number of eye movements per paragraph; wider ones make
    it harder for the eye to find the start of the next line.
  </p>
</article>
```

`max-w-prose` is expressed in `ch`, not pixels, so the measure follows the font size instead of breaking when a user raises their browser's default size.

### Balanced Headline with a Pretty Excerpt

```html
<div class="max-w-md">
  <h2 class="text-heading text-balance text-gray-900">
    Why your CSS bundle keeps growing
  </h2>
  <p class="text-body mt-2 text-pretty text-gray-600">
    Five causes account for most of it, and the last one is almost never the framework.
  </p>
</div>
```

`text-balance` distributes words evenly across lines but is capped by the browser at a handful of lines, which is why it suits headings. `text-pretty` instead pulls the last line up to avoid a single orphaned word and is safe for body copy.

### Truncation and Multi-Line Clamping

```html
<!-- One line: overflow menu label -->
<td class="max-w-[18rem] truncate text-sm text-gray-700">
  Very long repository name that would otherwise push the layout
</td>

<!-- Three lines: card description with a stable height -->
<p class="line-clamp-3 text-sm leading-6 text-gray-600">
  Long description text that collapses to three lines with an ellipsis and
  keeps every card in the row at the same height, even when the underlying
  API payload is far richer than the card can display.
</p>
```

`truncate` emits `white-space: nowrap`, so it never works on text that should wrap. `line-clamp-*` is the right tool whenever the container must stay multi-line — it also implies `overflow: hidden` and `display: -webkit-box`.

### Number Columns That Align in Tables

```html
<table class="w-full text-sm">
  <tbody class="divide-y divide-gray-200 tabular-nums">
    <tr>
      <th class="py-2 text-start font-normal text-gray-500">Requests</th>
      <td class="py-2 text-end font-medium">1,204,318</td>
    </tr>
    <tr>
      <th class="py-2 text-start font-normal text-gray-500">Latency p95</th>
      <td class="py-2 text-end font-medium">318 ms</td>
    </tr>
  </tbody>
</table>
```

`tabular-nums` forces every digit to one advance width so figures stack into readable columns; without it proportional digits make a refresh of live numbers jitter horizontally.

### Vertical Rhythm Between Mixed Blocks

```html
<div class="space-y-6 text-body text-gray-700">
  <p>Paragraph one.</p>
  <figure class="space-y-2">
    <img class="w-full rounded-xl" src="/chart.png" alt="Latency over time" />
    <figcaption class="text-caption text-gray-500">Figure 1 — p95 latency by week.</figcaption>
  </figure>
  <p>Paragraph three.</p>
  <blockquote class="border-s-4 border-indigo-200 ps-4 italic">A pull quote.</blockquote>
</div>
```

`space-y-*` applies a single margin to every child except the first, which keeps the rhythm identical whether the children are paragraphs, figures, or list blocks. Reach for `prose` only when you do not control the markup.

### Editorial Details: Small Caps, Ligatures, and a Drop Cap

```html
<article class="max-w-prose space-y-4">
  <p class="[font-variant-caps:small-caps] tracking-[0.08em] text-sm text-gray-500">
    Chapter one
  </p>
  <p class="first-letter:float-start first-letter:me-2 first-letter:text-5xl
            first-letter:font-bold first-letter:leading-none [font-feature-settings:'liga'_1]">
    The typographic details that separate a polished editorial page from a generic
    template are almost all available as first-class utilities.
  </p>
</article>
```

`first-letter:` variants are the supported way to build a drop cap; combining it with `leading-none` stops the enlarged glyph from pushing the first line down.

### Localized Copy Without Layout Shift

```html
<div class="min-h-14">
  <h3 class="text-lg font-semibold text-balance" data-testid="plan-title">
    Business plan
  </h3>
  <p class="mt-1 line-clamp-2 text-sm text-gray-600">
    Everything in Starter, plus audit logs and single sign-on.
  </p>
</div>
```

Translations and generated copy rarely share the source length. Reserving height with `min-h-*` and capping the tail with `line-clamp-*` keeps card grids aligned across locales, which matters when the same component renders both English and Indonesian strings.

### Line Height That Follows the Designers' Scale

```html
<h2 class="text-2xl/7 font-semibold tracking-tight">Inline sizes stay honest</h2>
<p class="text-sm/6 text-gray-600">
  The slash form pins an exact line-height in the same class as the size, which is
  useful when a step's default leading is wrong for a dense UI surface.
</p>
```

The slash syntax (`text-2xl/7`) overrides only the line-height paired with that size token, leaving the global scale untouched — handy for dashboards where content blocks are tight but headings still need room.

### Verifying the Rendered Ramp in Tests

```typescript
import { render } from '@testing-library/svelte';
import ArticleHeader from './ArticleHeader.svelte';

const { container } = render(ArticleHeader, {
    props: { title: 'Ship on Fridays' }
});

const heading = container.querySelector('h1');
const styles = getComputedStyle(heading as Element);

console.log(styles.fontSize, styles.letterSpacing);
// Assert the token resolved rather than a browser default
if (!styles.fontSize.startsWith('clamp') && parseFloat(styles.fontSize) < 32) {
    throw new Error(`Display heading fell back to ${styles.fontSize}`);
}
```

Typographic regressions rarely fail a build — a missing token silently falls back to the browser default. Asserting the computed size and letter-spacing catches a broken `--text-*` declaration before it reaches production.
