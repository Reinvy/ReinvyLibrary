---
title: "Svelte 5 Migration Guide"
description: "A staged, production-safe guide to migrating an existing Svelte 4 and SvelteKit codebase to Svelte 5 — auditing legacy syntax, upgrading the toolchain, running the official codemods, converting props, reactivity, events, slots, and stores to runes, and verifying the rollout with type checks, tests, and rollback safety."
category: "frontend"
technology: "svelte"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Svelte 5 Migration Guide

## Introduction

Svelte 5 replaces the compiler's assignment-based reactivity with runes: explicit `$state`, `$derived`, `$effect`, and `$props` primitives backed by a runtime signal graph. The upside is finer-grained updates, better TypeScript inference, snippets instead of slots, and a smaller runtime — but the migration touches every layer of an application: component inputs, event contracts, template composition, module-level state, and the programmatic component API.

The important part is that Svelte 5 keeps a **legacy mode**. A component that uses no runes compiles exactly as it did in Svelte 4, so you do not have to convert an entire codebase in one commit. This guide treats the migration as two separable projects: upgrading the platform (Svelte 5 installed, SvelteKit 2, Vite, testing libraries) while every component still runs in legacy mode, then converting components to runes in reviewed batches. That sequencing is what keeps the diff reviewable and rollbacks trivial.

The workflow below assumes a real, nontrivial application — dozens to hundreds of `.svelte` files, SvelteKit routes, shared stores, and an existing test suite. Small side projects can skip the batching advice; the syntax conversions still apply.

## Best Practices

### 1. Split the Upgrade into Two Phases

Phase one upgrades dependencies and build configuration and leaves every component in legacy mode. Phase two converts components, one directory or feature at a time, to runes mode. When a bug appears after phase one you know it came from the toolchain; when it appears after a batch in phase two you know which components caused it. Merging the two phases collapses that signal and turns a bad afternoon into a bad week.

### 2. Read the Breaking Changes Before Editing Anything

A handful of Svelte 4 APIs are deprecated or removed in Svelte 5, and knowing the list up front stops you from "fixing" a compile error with a workaround that will be removed later:

- `new Component(...)`, `$set`, `$on`, and `$destroy` are replaced by `mount()` and `unmount()` from `svelte`.
- `createEventDispatcher` is deprecated in favour of callback props.
- `beforeUpdate` and `afterUpdate` are deprecated in favour of `$effect.pre` and `$effect`.
- `<svelte:component>` and `<svelte:self>` are deprecated: components are dynamic by default, and a component can import itself.
- `$$props`, `$$restProps`, and `$$slots` have runes-era equivalents in `$props()`.
- `<slot>` is superseded by snippets and `{@render}`.

### 3. Migrate Leaf Components Before Containers

Convert the components with no children first: buttons, inputs, badges, formatters. Their prop and event contracts are the leaves of the dependency tree, so if you change a child from `createEventDispatcher` to callback props, you only have to update the call sites you already touched. Working top-down means every parent change waits on an unfinished child contract.

### 4. Let the Codemod Do the Mechanical Work, Then Review Every Hunk

`npx sv migrate runes` rewrites `export let` into `$props()`, `$:` statements into `$derived` or `$effect`, and `on:click` into `onclick`. It is a large time saver and it is not a substitute for review. The codemod cannot tell a computed value from a side effect, so it sometimes produces an `$effect` that assigns to state — the single most common way a migrated app ends up with an infinite update loop. Read the diff of each converted file before you commit it.

### 5. Prefer `$derived` to `$effect` for Computed Values

If a value can be computed from other values, it is derived, not an effect. Writing `let total = $state(0); $effect(() => { total = price * qty; });` creates an extra render pass, a state write inside an effect, and a class of ordering bugs that did not exist in Svelte 4. `let total = $derived(price * qty);` is a single reactive read. Reserve `$effect` for genuine side effects: talking to the DOM, logging, subscription management, timers, and third-party widgets.

### 6. Declare Component Inputs with `$props()`, Including Rest Props

`export let` becomes one destructuring statement. Rest props come from the same destructuring, which makes `$$restProps` disappear entirely and makes the component's full input surface visible in one place:

```svelte
<script>
  let { variant = "primary", disabled = false, ...rest } = $props();
</script>
```

Typing the props with an interface gives you compile-time checks without a separate `$$Props` declaration.

### 7. Replace `createEventDispatcher` with Callback Props

Callback props are typed, greppable, and do not require a dispatcher instance. They also behave like normal JavaScript, so tree-shaking, refactoring tools, and type checkers all understand them. Two-way interactions become `bindable` props rather than a `change` event that the parent has to subscribe to.

### 8. Convert Slots to Snippets Progressively

Snippets replace `<slot>` and are strictly more capable: they can be passed to more than one place, rendered recursively, and handed around as values. Convert the default slot to the `children` snippet first, then named slots to named snippet props, then slots that exposed props to snippets that take parameters. Doing it in that order keeps each review small.

### 9. Keep Stores for Cross-Module State Until Runes Modules Are Proven

Auto-subscription with `$store` still works inside components in runes mode, so a store-based architecture does not block the migration. Convert module-level state to a class in a `.svelte.ts` file only where you need reactivity outside components, and convert it after the component migration is green — not in the same batch.

### 10. Never Mix Legacy and Runes Syntax in One Component

A component that uses any rune is compiled in runes mode, and in runes mode legacy features are hard errors: `export let`, `$:`, `on:click`, `$$props`, and `<slot>` all fail to compile. That is a feature — it prevents half-migrated files — but it means a component conversion is all-or-nothing. If a file is too tangled to finish in one pass, leave it in legacy mode and convert it later rather than leaving a mix of both styles.

### 11. Force Runes Mode in CI Before Declaring Victory

While migrating, per-file auto-detection is convenient: a component with no runes silently stays in legacy mode, so nothing breaks. At the end, set `compilerOptions.runes: true` in `svelte.config.js`. That turns every forgotten legacy component into a compile error, which is the only reliable way to find the files nobody touched.

### 12. Treat Type Checking, Tests, and Visual Diffs as the Gate

`$derived` and `$effect` have different timing than `$:` statements, and a component can render identically in a unit test while behaving differently in a browser. Gate each batch on `svelte-check`, the existing Vitest suite, Playwright end-to-end tests, and — for design-system components — screenshot snapshots taken before the batch.

### 13. Keep a Rollback Path

Migrate on a branch per phase, ship the platform upgrade on its own, and avoid bundling feature work into the same release. If the runes migration is behind a feature flag or a route-level split, a regression becomes a revert instead of an incident. Keep the migration commits small enough that `git revert` is a realistic option.

## Implementation Steps

### Step 1: Audit Legacy Syntax

Measure the size of the job before touching code. Count how many components use each legacy construct so you can order the work and estimate it:

```bash
# Component inventory
find src -name "*.svelte" | wc -l

# Legacy constructs, counted per pattern
grep -rl "export let" src --include="*.svelte" | wc -l
grep -rl '\$:' src --include="*.svelte" | wc -l
grep -rl "on:" src --include="*.svelte" | wc -l
grep -rl "createEventDispatcher" src --include="*.svelte" | wc -l
grep -rl "<slot" src --include="*.svelte" | wc -l
grep -rl "svelte:component" src --include="*.svelte" | wc -l
grep -rl '\$\$props\|\$\$restProps\|\$\$slots' src --include="*.svelte" | wc -l
```

Write the numbers down. A codebase with 40 components that use `export let` and no dispatchers is a mechanical afternoon; one with 200 components and a slot-heavy design system is a multi-day project that deserves its own branch and schedule.

Also record the test baseline — `npm run check`, `npm test`, `npm run test:e2e` — so you can tell a pre-existing failure from a migration regression.

### Step 2: Upgrade the Toolchain in Legacy Mode

Pin the new versions without touching component code. SvelteKit 2 requires Vite 5 and Node 18.17 or newer, and the testing library needs a matching major:

```bash
npm install -D svelte@latest svelte-check@latest
npm install -D @sveltejs/kit@latest @sveltejs/vite-plugin-svelte@latest vite@latest
npm install -D @testing-library/svelte@latest vitest@latest
npm install
npm run check
```

At this point every component still compiles in legacy mode. Fix only what the toolchain upgrade broke — Vite config, plugin options, adapter imports, the occasional `svelte:component` warning — and commit this as its own change. If tests are green, the platform upgrade is done and the rest of this guide is purely additive.

### Step 3: Run the Official Migration CLI

The `sv` CLI ships two migrations that matter here. `svelte-5` upgrades the project scaffolding and rewrites unambiguous syntax; `runes` converts individual components:

```bash
npx sv migrate svelte-5
npx sv migrate runes
```

Read the CLI output carefully: it lists files it could not convert automatically and prints the manual steps for each. Commit the codemod output as a single, isolated commit so its noise never mixes with your own fixes.

### Step 4: Enable Runes Mode Per File While Converting

Auto-detection is the default in Svelte 5 — a component that uses runes is in runes mode, one that does not is in legacy mode. If you want an explicit signal while converting a large surface, force runes per component with a component option:

```svelte
<!-- src/lib/components/Badge.svelte -->
<svelte:options runes={true} />

<script>
  let { label, tone = "neutral" } = $props();
</script>
```

Then, at the end of the migration, enforce it project-wide:

```js
// svelte.config.js
export default {
  compilerOptions: {
    runes: true
  }
};
```

With the global flag on, any component still using `export let`, `$:`, or `on:` fails the build instead of quietly compiling in legacy mode.

### Step 5: Convert Props, Rest Props, and Bindable Values

Convert `export let` declarations to a single `$props()` destructuring, and mark values the parent may bind with `$bindable()`:

```svelte
<!-- Before -->
<script>
  export let value = 0;
  export let label;
  export let disabled = false;
</script>
```

```svelte
<!-- After -->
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

Two subtleties matter. A `$bindable()` prop needs a default value so the component works when the parent does not bind; and `$$restProps` becomes the `...rest` rest pattern, which you then spread on the element — `<input {...rest} />`. Typed props usually belong in an interface:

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

### Step 6: Rewrite Reactive Statements

Every `$:` statement is either a derived value or a side effect, and the codemod guesses. Sort them yourself:

```svelte
<!-- Before -->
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
<!-- After -->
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

Use `$derived.by()` when the calculation is more than an expression. Use `$effect.pre()` when the side effect has to run before the DOM updates. And when an effect reads a value that must not become a dependency, wrap that read in `untrack()`:

```svelte
<script>
  import { untrack } from "svelte";

  let { startingValue = 0 } = $props();
  let count = $state(0);

  $effect(() => {
    // Resets only when startingValue changes, without tracking count
    count = untrack(() => startingValue);
  });
</script>
```

If the codemod produced an effect whose only job is assigning state, replace it with `$derived` before moving on.

### Step 7: Replace Event Handlers and Dispatchers

Event attributes replace `on:` directives, and modifiers become inline code inside the handler:

```svelte
<!-- Before -->
<form on:submit|preventDefault={handleSubmit}>
  <button type="button" on:click|stopPropagation={() => (open = false)}>Close</button>
</form>
```

```svelte
<!-- After -->
<form onsubmit={(event) => { event.preventDefault(); handleSubmit(event); }}>
  <button type="button" onclick={(event) => { event.stopPropagation(); open = false; }}>Close</button>
</form>
```

Component events become callback props. A child that dispatched `select` becomes a child with an `onSelect` prop:

```svelte
<!-- Child: before -->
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
<!-- Child: after -->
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

The same rename applies to `<svelte:window>`, `<svelte:document>`, and `<svelte:body>`: `on:keydown` becomes `onkeydown`. If you still need to fire a DOM event from a child, dispatch it directly with `element.dispatchEvent(new CustomEvent(...))` instead of the deprecated dispatcher.

### Step 8: Turn Slots into Snippets

Start with the default slot. The `children` snippet is the conventional name, and rendering it is a single `{@render}` expression:

```svelte
<!-- Card.svelte: before -->
<div class="card">
  <header><slot name="header" /></header>
  <div class="card-body"><slot /></div>
</div>
```

```svelte
<!-- Card.svelte: after -->
<script>
  let { header, children } = $props();
</script>

<div class="card">
  <header>{#if header}{@render header()}{/if}</header>
  <div class="card-body">{@render children()}</div>
</div>
```

Call sites pass snippets the same way they passed slotted content:

```svelte
<Card>
  {#snippet header()}
    <h2>Billing</h2>
  {/snippet}
  <p>Your invoice is ready.</p>
</Card>
```

Slots that exposed props become snippets that take parameters, and `<svelte:fragment slot="row">` becomes `{#snippet row(item)}`:

```svelte
<!-- Parent: before -->
<List {rows} let:item>
  <svelte:fragment slot="row">
    <span>{item.label}</span>
  </svelte:fragment>
</List>
```

```svelte
<!-- Parent: after -->
<List {rows}>
  {#snippet row(item)}
    <span>{item.label}</span>
  {/snippet}
</List>
```

In the child, render the snippet with the argument: `{@render row(item)}`. When a component previously used `$$slots.row` to decide whether to render an optional region, check the snippet prop's truthiness instead — `{#if row}{@render row(item)}{/if}`.

### Step 9: Fix Component APIs, Dynamic Components, and Programmatic Mounting

`<svelte:component this={Selected} />` is no longer necessary — a component value can be rendered directly — and `<svelte:self>` is replaced by importing the component in its own script block:

```svelte
<!-- Before -->
<svelte:component this={Selected} {item} />
```

```svelte
<!-- After -->
<Selected {item} />
```

```svelte
<!-- Tree.svelte: self-reference -->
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

Programmatic component instantiation changes too. Anything that called `new Widget({ target })` — tests, widget islands, modal managers — moves to the mount API:

```ts
// Before
import Widget from "./Widget.svelte";
const widget = new Widget({ target: document.getElementById("root"), props: { count: 0 } });
widget.$destroy();

// After
import { mount, unmount } from "svelte";
import Widget from "./Widget.svelte";
const widget = mount(Widget, { target: document.getElementById("root"), props: { count: 0 } });
unmount(widget);
```

### Step 10: Migrate Stores and Shared State

`$store` auto-subscriptions continue to work inside components, so leave store-backed state alone until the component batch is green. Outside components — event handlers, helper modules, API wrappers — you cannot use the `$` prefix. Read the value with `get()` or subscribe explicitly:

```ts
import { get } from "svelte/store";
import { session } from "$lib/stores/session";

export function authorizationHeader(): string {
  const token = get(session)?.token;
  return token ? `Bearer ${token}` : "";
}
```

Where you want shared reactive state without a store, use a class in a `.svelte.ts` module. Runes work at module scope in files with that extension:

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

Consumers import `cart` and read `cart.total` — no subscription boilerplate. Keep the store version until the component migration is finished so you are not debugging two reactive systems at once.

### Step 11: Update TypeScript Types

Replace legacy component types with the Svelte 5 equivalents. `SvelteComponent` is deprecated in favour of `Component`, and component prop types are extracted with `ComponentProps`:

```ts
import type { Component, ComponentProps } from "svelte";
import Button from "$lib/components/Button.svelte";

type ButtonProps = ComponentProps<typeof Button>;

let buttonRef: Component<ButtonProps> | undefined = $state();
```

If a component declares `$bindable()` props, mark them optional in the interface only if the component supplies a default — otherwise the parent's `bind:` will fail type checking with a clear message about the missing binding. Generic components keep their `<script lang="ts" generics="T">` attribute and type the `$props()` call with the generic:

```svelte
<script lang="ts" generics="T">
  let { items, onPick }: { items: T[]; onPick: (item: T) => void } = $props();
</script>
```

### Step 12: Verify with Type Checks, Tests, and Visual Diffs

Run every gate on each batch before committing:

```bash
npm run check
npx vitest run
npx playwright test
```

For a design system or shared component library, add screenshot snapshots — Playwright's `toHaveScreenshot()` is enough — and compare them against a baseline captured before the batch. Timing differences are the usual migration regression: a value that updated in one microtask via `$:` may now update in two via a signal, which changes the number of renders but should not change what the user sees.

If a test imports a component and asserts on a `$$slot` or dispatches events with `component.$on`, update the test harness to the new APIs — `mount()`, callback props, and `ComponentProps` — rather than keeping a compatibility shim alive just for tests.

### Step 13: Flip the Global Flag and Delete the Escape Hatches

With every component converted, set `compilerOptions.runes: true` in `svelte.config.js`, delete any `<svelte:options runes={...} />` overrides, and remove leftover compatibility helpers such as wrappers around `createEventDispatcher`. Then rerun the full verification:

```bash
npm run check
npm test
npm run build
```

The build is the real test of the global flag: every forgotten legacy file becomes a compile error. Fix the stragglers one at a time — they are typically low-traffic components such as error pages, email templates, or demo sandboxes.

### Step 14: Roll Out and Watch for Runes-Specific Regressions

Ship the platform upgrade and the runes conversion separately, then watch the first release for the failure modes that unit tests miss:

- **Effects that never settle.** An `$effect` that writes to a value it also reads can loop. Look for repeated network calls or warnings about infinite updates.
- **Effects do not run during server-side rendering.** `$effect` is browser-only; if a value was previously computed in `$:`, compute it with `$derived` instead, or move the work into a load function.
- **Proxy semantics on `$state`.** Objects in `$state` are proxied, which breaks identity checks with `===` against the original object and can confuse third-party libraries. Use `$state.raw` for values you will not mutate deeply, and `$state.snapshot` when handing state to `structuredClone`, `postMessage`, or a non-reactive API.
- **Class instances losing methods.** Deep proxying of class instances keeps prototypes, but comparing two copies with `===` no longer works the way it did; use `$state.is()` when that comparison matters.

Add or reuse client error reporting for the first release after the switch so a runtime regression surfaces in hours rather than in the next sprint. If something goes badly wrong, revert the conversion commits — the platform upgrade alone is still a valid release.

## Next Steps

- Re-read the runes cheatsheet before converting a second codebase: the incantations for `$derived.by`, `$effect.pre`, `$state.raw`, and `$state.snapshot` are the parts people get wrong twice.
- Pair the conversion with the SvelteKit performance optimization guide — removing redundant `$effect` writes usually shows up as a measurable drop in renders per interaction.
- For team rollouts, schedule the migration in the same shape for every repository so review checklists and codemod flags can be shared across projects.
- Keep the Svelte 5 migration guide from the official documentation open next to this one; it is the authoritative list of removed APIs and is updated with each minor release.

## Conclusion

A Svelte 5 migration is not one large change but a sequence of small, reversible ones: upgrade the toolchain while legacy mode still holds everything together, convert leaf components first, review every codemod hunk, replace reactive statements with `$derived` and effects only where side effects belong, turn dispatchers into callback props and slots into snippets, then let `compilerOptions.runes: true` find whatever you missed. The result is a codebase whose reactivity is explicit, whose component contracts are typed and greppable, and whose tests exercise the same APIs production uses — with every step small enough to revert if the release goes wrong.
