---
title: "Svelte Motion, Transitions, and Animations Cheatsheet"
description: "Quick reference for Svelte transitions, keyed list animations, spring and tweened motion values, easing functions, and reduced-motion handling."
category: "frontend"
technology: "svelte"
difficulty: "intermediate"
type: "cheatsheet"
locale: "en"
---

# Svelte Motion, Transitions, and Animations Cheatsheet

## Quick Reference Table

| Directive / API | Example | What It Does |
|-----------------|---------|--------------|
| Bidirectional transition | `transition:fade` | Plays the transition when the element enters and when it leaves |
| In-only transition | `in:fly={{ y: 24 }}` | Runs only when the element is inserted |
| Out-only transition | `out:scale={{ start: 0.9 }}` | Runs only when the element is removed |
| Slide reveal | `transition:slide` | Clips height while revealing or hiding content |
| SVG stroke draw | `transition:draw` | Animates an SVG path as if it were being drawn |
| Keyed list motion | `animate:flip={{ duration: 300 }}` | Slides reordered keyed items between their old and new positions |
| Shared element motion | `crossfade({ duration: 400 })` | Pairs an out element and an in element so they blend into one |
| Physics-based value | `new Spring(0, { stiffness: 0.1 })` | Moves a value toward its target with spring physics |
| Time-based value | `new Tween(0, { duration: 400 })` | Interpolates a value toward its target over a fixed duration |
| Reduced-motion query | `prefersReducedMotion.current` | Boolean media query that tracks the user's motion preference |
| Custom easing curve | `easing: cubicOut` | Replaces the default linear progress curve |
| Replay an animation | `{#key value}` | Destroys and recreates the block to retrigger its transitions |
| Custom transition | `in:whoosh={{ duration: 500 }}` | Calls your own transition function with the element node |

## Common Commands

### Project Setup and Version Checks

```bash
# Svelte 5 ships the transition, animate, easing, and motion modules
npm install -D svelte@latest

# Spring/Tween classes require 5.8+; prefersReducedMotion requires 5.7+
npm ls svelte

# Type-check transition and animation signatures
npm run check
```

### Import Map at a Glance

```text
svelte/transition  -> fade, fly, slide, scale, blur, draw, crossfade
svelte/animate     -> flip (plus custom animation functions)
svelte/easing      -> linear, quad*, cubic*, quart*, quint*, sine*, expo*, circ*,
                      back*, bounce*, elastic* (each in In / Out / InOut variants)
svelte/motion      -> Spring, Tween, prefersReducedMotion (legacy: spring, tweened)
```

### Verification in the Browser

```text
DevTools > Rendering > Emulate CSS media feature prefers-reduced-motion
DevTools > Performance > record a transition to inspect dropped frames
DevTools > Animations > slow animations to 25% to review timing curves
```

### Finding Transitions in a Codebase

```bash
# List every transition and animation directive in source files
grep -rnE "(transition|in|out|animate):" src/routes src/lib
```

## Code Snippets

### Built-in Enter and Leave Transitions

```svelte
<script lang="ts">
  import { fade, fly, slide } from 'svelte/transition';

  let open = $state(false);
  let items = $state(['one', 'two', 'three']);
</script>

<button onclick={() => (open = !open)}>Toggle panel</button>

{#if open}
  <aside transition:fly={{ y: 16, duration: 240 }}>
    <h2>Inspector</h2>
    <ul>
      {#each items as item (item)}
        <li in:slide={{ duration: 200 }}>{item}</li>
      {/each}
    </ul>
    <p transition:fade={{ duration: 300 }}>Fades in and out</p>
  </aside>
{/if}
```

### Splitting in and out Directives

```svelte
<script>
  import { fly, fade } from 'svelte/transition';

  let show = $state(true);
</script>

<button onclick={() => (show = !show)}>Toggle</button>

{#if show}
  <div in:fly={{ x: 40, duration: 250 }} out:fade={{ duration: 150 }}>
    Slides in from the right, fades out in place
  </div>
{/if}
```

### Local and Global Transition Scope

```svelte
{#if panel}
  {#if details}
    <!-- Plays only when `details` toggles -->
    <p transition:fade>Local by default</p>

    <!-- Plays when either `panel` or `details` toggles -->
    <p transition:fade|global>Opted into global scope</p>
  {/if}
{/if}
```

### Parameterized Transitions with Easing

```svelte
<script>
  import { slide } from 'svelte/transition';
  import { quintOut } from 'svelte/easing';

  let open = $state(false);
</script>

<button onclick={() => (open = !open)}>Menu</button>

{#if open}
  <nav transition:slide={{ duration: 320, easing: quintOut }}>
    <a href="/docs">Docs</a>
    <a href="/pricing">Pricing</a>
  </nav>
{/if}
```

```text
Easing selection guide for UI motion:

cubicOut    -> fast start, gentle settle       (default for enter)
cubicIn     -> slow start, quick exit          (default for leave)
cubicInOut  -> symmetric ease                  (layout and size changes)
backOut     -> overshoots then settles         (playful confirmations)
elasticOut  -> springy overshoot, long tail    (celebrations only)
sineInOut   -> soft, low-attention            (hover and focus feedback)
linear      -> constant speed                  (progress and loops)
```

### Custom Transitions with CSS Keyframes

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

<button onclick={() => (visible = !visible)}>Open</button>

{#if visible}
  <div in:whoosh={{ duration: 500 }}>Whooshes into view</div>
{/if}
```

### Tick-based Transitions for Text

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

<button onclick={() => (visible = !visible)}>Toggle</button>

{#if visible}
  <p in:typewriter={{ speed: 2 }}>Slowly typed out</p>
{/if}
```

### Keyed Lists with animate:flip

```svelte
<script lang="ts">
  import { flip } from 'svelte/animate';

  type Task = { id: string; label: string };

  let tasks = $state<Task[]>([
    { id: 'a', label: 'Draft outline' },
    { id: 'b', label: 'Record demo' },
    { id: 'c', label: 'Publish notes' }
  ]);

  function reverse() {
    tasks = [...tasks].reverse();
  }
</script>

<button onclick={reverse}>Reverse order</button>

<ul>
  {#each tasks as task (task.id)}
    <li animate:flip={{ duration: 250 }}>{task.label}</li>
  {/each}
</ul>
```

### Custom Animation Functions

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

### Crossfade Between Two Elements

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
    <button transition:send={{ key: item.id }}>Close preview</button>
  {:else}
    <button in:receive={{ key: item.id }} onclick={() => (selected = item.id)}>
      <img src={item.thumbnail} alt={item.title} />
    </button>
  {/if}
{/each}
```

### Spring Values with Physics Parameters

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

### Tween Values with Easing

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

### Respecting Reduced Motion

```svelte
<script lang="ts">
  import { prefersReducedMotion } from 'svelte/motion';
  import { fly } from 'svelte/transition';

  let open = $state(false);

  const distance = $derived(prefersReducedMotion.current ? 0 : 160);
  const duration = $derived(prefersReducedMotion.current ? 0 : 240);
</script>

{#if open}
  <section transition:fly={{ y: distance, duration }}>Details</section>
{/if}
```

### Replaying an Animation with key

```svelte
<script>
  import { scale } from 'svelte/transition';

  let attempts = $state(0);
  let key = $state(0);
</script>

<button onclick={() => { attempts += 1; key += 1; }}>Retry</button>

{#key key}
  <p transition:scale={{ duration: 200 }}>Attempt {attempts}</p>
{/key}
```

### Transition Events and View Transitions

```svelte
<script>
  import { fly } from 'svelte/transition';

  let show = $state(false);
  let status = $state('');
</script>

{#if show}
  <p
    transition:fly={{ y: 12, duration: 200 }}
    onintrostart={() => (status = 'entering')}
    onintroend={() => (status = 'entered')}
    onoutrostart={() => (status = 'leaving')}
    onoutroend={() => (status = 'left')}
  >
    {status}
  </p>
{/if}
```

```js
// src/routes/+layout.js — opt into the browser View Transitions API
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
