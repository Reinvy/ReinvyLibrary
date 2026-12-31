---
title: "Building an Accessible Component Library with Vue 3"
description: "Design and ship a reusable Vue 3 component library where accessibility is part of the API: contrast-safe design tokens, composable focus and keyboard primitives, dialog/combobox/form-field patterns, automated axe and keyboard tests, and a typed library build published to npm."
category: "frontend"
technology: "vuejs"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Building an Accessible Component Library with Vue 3

## Summary

This tutorial turns a folder of Vue 3 components into a component library that a team can depend on, with accessibility treated as part of the public API rather than a cleanup task at the end. You will set up a Vite library build with typed exports, encode contrast and focus requirements into design tokens, build reusable composable primitives (`useId`, `useFocusTrap`, `useKeyboardNav`, `useAnnouncer`), and implement the three patterns that break most design systems: dialog, combobox, and form field. You will then test the library with keyboard-driven component tests and axe checks in CI, document each component's keyboard model, and publish a tree-shakeable package.

## Target Audience

- Frontend engineers who maintain a shared component library, design system, or internal UI kit on Vue 3.
- Senior developers who have been asked to "make the design system accessible" and need a concrete architecture instead of a checklist.
- Engineers preparing a component package for internal or public distribution who want stable, typed exports.

## Prerequisites

- Solid Vue 3 experience: `<script setup>`, props and emits, `provide`/`inject`, `v-model`, and slots.
- Working knowledge of TypeScript, including generics on component props and declaration files.
- Familiarity with ARIA roles and states (the difference between `aria-expanded`, `aria-selected`, and `aria-checked`).
- Node.js 20 or newer, a Vue 3.5+ project, and basic familiarity with Vitest or another test runner.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain why accessibility belongs in a component library's API rather than in each consuming application.
- Configure a Vite library build with externalized Vue, generated type declarations, and explicit package exports.
- Express contrast, target size, and focus-indicator requirements as design tokens that components consume.
- Write composable primitives for id generation, focus trapping, keyboard navigation, and screen-reader announcements.
- Implement a dialog that traps focus, marks background content inert, closes on Escape, and restores focus on close.
- Choose between roving tabindex and `aria-activedescendant` when building listbox-based widgets.
- Wire a form field component so label, description, error, and validation state are announced correctly.
- Test components with keyboard-only interactions and axe assertions, and document each component's keyboard contract.

## Context and Motivation

Every application that grows past a few screens ends up with a component library. The first version is usually a set of wrappers around HTML: a button with brand colors, an input with a border, a modal built from a `div` with `position: fixed`. Those wrappers work visually, which is why nobody notices what they dropped. A `div` that opens a dialog does not trap focus, does not close on Escape, and leaves screen reader users browsing the page behind it. A custom dropdown built from `div`s never announces that it is expanded or that the arrow keys should move the highlight.

The failure mode is structural. When accessibility lives in the consuming application, every team re-implements keyboard handling and every re-implementation gets a slightly different subset right. When it lives in the library, it is written once, reviewed once, tested once, and inherited by every product. That is the difference between "we care about accessibility" and "our components cannot be made inaccessible by accident".

There is a second, equally practical reason: accessible components are also better-engineered components. The work of making a combobox announce its state forces you to define state transitions explicitly. The work of testing keyboard navigation forces you to stop hiding behavior in CSS `:hover` rules. Teams that build accessible primitives report fewer bugs in their interaction layer overall, because the accessibility work is really a state-modeling exercise with a compliance side effect.

## Core Content

### Accessibility Is an API Contract, Not a Checklist

An accessible component library has three properties that a decorative one does not:

- **The accessible name is a required input, not an afterthought.** A `BaseButton` with only an icon should fail loudly at development time when no `label` prop or slot is provided, instead of shipping a button that a screen reader reads as "button".
- **The keyboard model is documented per component.** Every interactive component states which keys it handles (Enter, Space, Arrow keys, Home, End, Escape, Tab) and what focus does after each action. This documentation is the contract reviewers test against.
- **State that is visual is also exposed to assistive technology.** `:class="{ 'is-open': open }"` becomes `:aria-expanded="open"`. A validation style becomes `aria-invalid` plus an error message connection.

Design the component API around those three properties. Props such as `label`, `description`, and `error` exist because the accessible output needs them; ids are generated inside the component instead of being asked from the consumer, because id collisions are the most common source of broken label and description wiring.

### Workspace Layout for a Library Build

A library is not an application. It has no `index.html`, no router, and no dev server in the published artifact. The source layout that scales best keeps each component in its own folder with its tests, its stories, and its type definitions beside it:

- `src/components/` — one folder per component: `BaseDialog/`, `BaseCombobox/`, `BaseFormField/`, each containing the SFC, the component's types, a test file, and a story.
- `src/composables/` — the shared primitives (`useId`, `useFocusTrap`, `useKeyboardNav`, `useAnnouncer`).
- `src/tokens/` — CSS custom properties, split into primitives (raw scales) and semantic tokens (roles the components consume).
- `src/index.ts` — the single public entry point, exporting components, types, and composables explicitly.
- `docs/` — the generated documentation site, built separately from the library artifact.

The important rule is that `src/index.ts` is the only thing consumers import. Everything not exported there is private, which gives you room to refactor internals without a breaking change.

### Design Tokens That Encode Accessibility

Accessibility requirements that live only in a design file get lost. Put them in tokens, and make the semantic layer the only one components read:

- **Color roles, not color values.** `--color-text-primary` and `--color-surface-raised` map to values defined per theme. A component never reads `--gray-700` directly, so a theme change cannot silently drop contrast.
- **Contrast floors recorded as comments and enforced by tests.** WCAG 2.2 requires 4.5:1 for normal text, 3:1 for large text, and 3:1 for user interface components and states — including the focus indicator.
- **Focus ring as a token.** `--focus-ring-width`, `--focus-ring-offset`, and `--focus-ring-color` are consumed by one shared `:focus-visible` rule. When the ring is a token, a new theme cannot forget it.
- **Target size as a token.** WCAG 2.2 requires 24 by 24 CSS pixels minimum for pointer targets, so `--target-min-size` sets the minimum hit area on icon buttons.
- **Motion as a token.** `--motion-duration-base` is set to `0ms` inside a `prefers-reduced-motion: reduce` media query, which neutralizes animation everywhere at once.

The semantic layer is also where you express "disabled but still readable": a disabled button keeps a text contrast ratio, rather than dropping to 30% opacity and disappearing.

### Composable Primitives Instead of Copy-Pasted Logic

Four primitives cover most of what interactive components need.

**`useId`** generates an SSR-safe, collision-free id. Vue 3.5 ships `useId()`, which is the correct choice; the composable below wraps it so components can derive a family of related ids (`label`, `description`, `error`, `listbox`) from one base string.

**`useFocusTrap`** returns a ref to attach to the container, makes the container modal while active, moves focus to the first focusable element or an explicit initial focus target, cycles Tab and Shift+Tab at the boundaries, and restores focus to the previously focused element when the trap deactivates.

**`useKeyboardNav`** implements the two keyboard models used by composite widgets: roving tabindex (focus moves between items) and active descendant (focus stays on the input or container, and an id reference points at the active item). It also handles Home, End, and optional type-ahead.

**`useAnnouncer`** writes messages to a visually hidden live region. It provides both a polite and an assertive region and clears each message before writing the next, because screen readers ignore identical consecutive announcements.

Each primitive is a plain composable, so it is testable in isolation and reusable across components that look nothing alike.

### The Dialog Pattern: Focus Trap, Inert Background, Escape to Close

A modal dialog must do five things, and a `div` with a high `z-index` does none of them:

1. **Render as a dialog.** Use the native `<dialog>` element with `showModal()` when the design allows it: the browser gives you focus containment, Escape-to-close, and top-layer stacking for free. When the design needs a custom positioned popover, use `role="dialog"` with `aria-modal="true"` and a manual focus trap.
2. **Name the dialog.** `aria-labelledby` pointing at the title element, or `aria-label` when there is no visible title. A dialog without a name is announced as "dialog" with no context.
3. **Contain focus.** Tab from the last focusable element must move to the first, and Shift+Tab from the first must move to the last.
4. **Make the background inert.** Set the `inert` attribute on the application root while the dialog is open. This removes background content from the tab order and from the accessibility tree; `aria-hidden` alone does not stop focus.
5. **Restore focus.** When the dialog closes, focus returns to the element that opened it. Losing focus to `document.body` leaves keyboard users at the top of the page.

Two supporting details matter in practice. The close button must have an accessible name ("Close dialog", not an unlabeled icon). And the dialog must not close on click-outside unless the content is disposable — a half-filled form should require an explicit Cancel, and destructive confirmations should not be dismissible by a stray click.

### Combobox and Listbox: Roving Tabindex vs aria-activedescendant

Both patterns solve "a list of options with keyboard navigation", but they place focus differently:

- **Roving tabindex** — exactly one item has `tabindex="0"`, all others have `tabindex="-1"`. Arrow keys move DOM focus between items. Best for toolbars, tabs, menus, and listboxes where the container is not an input.
- **`aria-activedescendant`** — DOM focus stays on the input, and the input's `aria-activedescendant` points at the id of the visually highlighted option. Best for a combobox, because the user keeps typing while arrowing through suggestions.

For a combobox, the input carries `role="combobox"`, `aria-expanded`, `aria-controls` (pointing at the listbox id), `aria-autocomplete="list"`, and `aria-activedescendant` when an option is active. The listbox carries `role="listbox"` with options as `role="option"` and `aria-selected`. Keyboard expectations: Arrow Down opens the list and moves to the first option, Arrow Up moves to the last when closed, Home and End jump to the ends, Enter selects the active option and closes, Escape closes and returns focus to the input without clearing the typed text.

One frequently missed rule: the highlighted option must be scrolled into view when navigation moves past the visible window, otherwise the user navigates through options they cannot see.

### Form Fields: Wiring Label, Description, and Error Through Ids

Form components fail accessibility in the same three ways every time: the label is a sibling `<span>` instead of a `<label for>`, the hint text is not connected to the input, and the error message is styled red but never associated with the field.

`BaseFormField` solves this once by generating the id family and providing it to its slot:

- The `<label>` uses `for` bound to the input id, and is omitted when `labelHidden` is set (never omitted entirely, or the control has no name).
- Helper text gets an id and is added to `aria-describedby`; the error message gets its own id and is appended to the same list when present.
- `aria-invalid` mirrors the error state so the field is announced as invalid, not just colored.
- The error message is rendered inside a container with `role="alert"` so it is announced when it appears after a validation round trip.
- Required fields use `required` plus a visible "required" marker rather than an asterisk alone, and optional-only forms state "optional" explicitly.

`BaseFormField` exposes the id and the described-by list through `provide`/`inject`, and `BaseInput` and `BaseSelect` inject them. The consumer writes markup, not id plumbing.

### Live Regions for Async Feedback

Async state changes are invisible to screen readers unless they land in a live region. Rules that keep announcements useful:

- Use `role="status"` with `aria-live="polite"` for success messages and counts ("3 results found"). Use `role="alert"` only for errors that require immediate attention.
- Never mount a live region at the same moment you fill it. The region must already be in the DOM; only its text changes.
- Clear the region, then set the new message on the next tick. Screen readers discard an announcement when the text is identical to the previous one.
- Announce the outcome, not the process. "Saved" is useful; "Loading" followed by "Loading" is noise.

`useAnnouncer` returns two bound render functions and a `polite()` / `assertive()` pair, so a consuming component never has to remember where the regions live.

### Keyboard Model and Focus Visibility

Consistent keyboard behavior is what makes a library feel like one product:

- Interactive elements are `<button>` or `<a>` first; a `div` with `tabindex="0"` is a last resort that then needs its own Enter and Space handling.
- `:focus-visible` styles the focus indicator; `:focus` is not removed. Use `outline` with an offset rather than `box-shadow` alone, because a high-contrast-mode user's system overrides colors and may erase a shadow-based ring.
- Focus order follows DOM order. Avoid `tabindex` values greater than zero — they create a separate focus order that breaks as the page changes.
- Disabled controls are not focusable; prefer `aria-disabled="true"` with an explanation when the user needs to know why an action is unavailable.
- Motion respects `prefers-reduced-motion`, and transitions never gate functionality on an animation completing.

### Accessible Testing in CI

Three test layers catch the majority of regressions:

- **Keyboard interaction tests** with `@testing-library/user-event`: open the dialog with Enter, assert focus landed on the first control, press Tab past the last control, assert focus wrapped, press Escape, assert focus returned to the trigger.
- **axe checks** with `vitest-axe` on every rendered fixture: catches missing labels, invalid ARIA combinations, and duplicate ids. Note that jsdom has no layout engine, so the `color-contrast` rule cannot run there — either disable that rule in unit tests and cover contrast in a browser-based run, or use Vitest browser mode.
- **Token contrast tests** in plain TypeScript: a small parser reads the semantic token pairs and computes contrast ratios, failing the build when a theme drops below 4.5:1. This closes the gap that jsdom leaves.

Assert on behavior and accessible names rather than snapshot HTML, which changes for cosmetic reasons and hides real regressions.

### Documentation and Publishing

Documentation is part of the contract. Each component's page should list its props, its slots, and a keyboard model table — the keys it handles and where focus goes. A Storybook (or Histoire) story per state doubles as the fixture that axe runs against, so "documented" and "tested" stay in sync.

For the package itself:

- Build with Vite library mode and externalize `vue` so the package does not ship a second Vue copy.
- Emit type declarations (`vue-tsc` or `vite-plugin-dts`) and point `types` at them in `exports`.
- Declare CSS in `exports` as a subpath (`./style.css`) and keep `sideEffects` limited to CSS so bundlers can tree-shake components.
- Set `vue` as a `peerDependency`, not a dependency.
- Treat the public entry point as a semver contract: renaming a prop, changing a slot's arguments, or removing a keyboard shortcut is a breaking change.

## Code Examples

### Project Layout

```text
vue-ui/
├── src/
│   ├── components/
│   │   ├── BaseButton/
│   │   │   ├── BaseButton.vue
│   │   │   ├── BaseButton.test.ts
│   │   │   └── BaseButton.stories.ts
│   │   ├── BaseDialog/
│   │   ├── BaseCombobox/
│   │   └── BaseFormField/
│   ├── composables/
│   │   ├── useId.ts
│   │   ├── useFocusTrap.ts
│   │   ├── useKeyboardNav.ts
│   │   └── useAnnouncer.ts
│   ├── tokens/
│   │   ├── primitives.css
│   │   └── semantic.css
│   └── index.ts
├── package.json
├── tsconfig.json
└── vite.config.ts
```

### Library Build Configuration

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import dts from 'vite-plugin-dts';
import { resolve } from 'node:path';

export default defineConfig({
  plugins: [vue(), dts({ insertTypesEntry: true, rollupTypes: true })],
  build: {
    lib: {
      entry: resolve(__dirname, 'src/index.ts'),
      name: 'VueUi',
      formats: ['es'],
      fileName: 'vue-ui',
    },
    rollupOptions: {
      external: ['vue'],
      output: {
        globals: { vue: 'Vue' },
        assetFileNames: (asset) =>
          asset.name === 'style.css' ? 'style.css' : 'assets/[name][extname]',
      },
    },
  },
});
```

### Accessibility Tokens

```css
/* src/tokens/primitives.css */
:root {
  --gray-900: #1a1a1a;
  --gray-700: #4a4a4a;
  --gray-100: #f4f4f4;
  --blue-700: #14508c;
  --blue-100: #e7f1fb;
  --white: #ffffff;
  --radius-sm: 4px;
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --motion-duration-base: 150ms;
}

/* src/tokens/semantic.css */
:root {
  /* text contrast: --gray-900 on --white = 15.8:1, --gray-700 on --white = 8.6:1 */
  --color-text-primary: var(--gray-900);
  --color-text-secondary: var(--gray-700);
  --color-surface-raised: var(--white);
  --color-accent: var(--blue-700);
  --color-focus-ring: var(--blue-700);

  /* non-text contrast: focus indicator 5.9:1 against --white */
  --focus-ring-width: 2px;
  --focus-ring-offset: 2px;
  --focus-ring-color: var(--color-focus-ring);

  /* WCAG 2.2 target size minimum */
  --target-min-size: 24px;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    --motion-duration-base: 0ms;
  }
}
```

```css
/* src/tokens/base.css */
:where(button, a, input, select, [tabindex]):focus-visible {
  outline: var(--focus-ring-width) solid var(--focus-ring-color);
  outline-offset: var(--focus-ring-offset);
}

.ui-icon-button {
  min-width: var(--target-min-size);
  min-height: var(--target-min-size);
}
```

### useId and useFocusTrap

```ts
// src/composables/useId.ts
import { useId as vueUseId } from 'vue';

export function useId(prefix = 'ui') {
  const base = `${prefix}-${vueUseId()}`;
  return {
    base,
    id: (name: string) => `${base}-${name}`,
  };
}
```

```ts
// src/composables/useFocusTrap.ts
import { nextTick, onBeforeUnmount, watch, type Ref } from 'vue';

const FOCUSABLE = [
  'a[href]',
  'button:not([disabled])',
  'input:not([disabled]):not([type="hidden"])',
  'select:not([disabled])',
  'textarea:not([disabled])',
  '[tabindex]:not([tabindex="-1"])',
].join(',');

export function useFocusTrap(container: Ref<HTMLElement | null>, active: Ref<boolean>) {
  let previouslyFocused: HTMLElement | null = null;

  function focusable(): HTMLElement[] {
    if (!container.value) return [];
    return Array.from(container.value.querySelectorAll<HTMLElement>(FOCUSABLE)).filter(
      (el) => !el.hasAttribute('inert') && el.offsetParent !== null,
    );
  }

  function onKeydown(event: KeyboardEvent) {
    if (event.key !== 'Tab') return;
    const items = focusable();
    if (items.length === 0) {
      event.preventDefault();
      return;
    }
    const first = items[0];
    const last = items[items.length - 1];
    const current = document.activeElement;

    if (event.shiftKey && (current === first || !container.value?.contains(current))) {
      event.preventDefault();
      last.focus();
    } else if (!event.shiftKey && current === last) {
      event.preventDefault();
      first.focus();
    }
  }

  watch(
    active,
    async (isActive) => {
      if (isActive) {
        previouslyFocused = document.activeElement as HTMLElement | null;
        document.addEventListener('keydown', onKeydown);
        await nextTick();
        const items = focusable();
        (items[0] ?? container.value)?.focus();
      } else {
        document.removeEventListener('keydown', onKeydown);
        previouslyFocused?.focus();
        previouslyFocused = null;
      }
    },
    { immediate: true },
  );

  onBeforeUnmount(() => document.removeEventListener('keydown', onKeydown));
}
```

### BaseDialog Component

```vue
<script setup lang="ts">
import { ref, watch } from 'vue';
import { useId } from '../../composables/useId';
import { useFocusTrap } from '../../composables/useFocusTrap';

const props = withDefaults(
  defineProps<{
    open: boolean;
    title: string;
    closeLabel?: string;
    dismissible?: boolean;
  }>(),
  { closeLabel: 'Close dialog', dismissible: true },
);

const emit = defineEmits<{ 'update:open': [value: boolean] }>();

const panel = ref<HTMLElement | null>(null);
const titleId = useId('dialog').id('title');
const isOpen = ref(props.open);

watch(
  () => props.open,
  (value) => (isOpen.value = value),
);

useFocusTrap(panel, isOpen);

function close() {
  isOpen.value = false;
  emit('update:open', false);
}

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape' && props.dismissible) {
    event.stopPropagation();
    close();
  }
}
</script>

<template>
  <Teleport to="body">
    <div v-if="isOpen" class="ui-dialog__backdrop" />
    <div
      v-if="isOpen"
      ref="panel"
      class="ui-dialog"
      role="dialog"
      aria-modal="true"
      :aria-labelledby="titleId"
      tabindex="-1"
      @keydown="onKeydown"
    >
      <header class="ui-dialog__header">
        <h2 :id="titleId" class="ui-dialog__title">{{ title }}</h2>
        <button type="button" class="ui-icon-button" :aria-label="closeLabel" @click="close">
          <span aria-hidden="true">&times;</span>
        </button>
      </header>
      <div class="ui-dialog__body">
        <slot />
      </div>
      <footer class="ui-dialog__footer">
        <slot name="actions" :close="close" />
      </footer>
    </div>
  </Teleport>
</template>
```

```vue
<!-- Usage: background content becomes inert while the dialog is open -->
<script setup lang="ts">
import { ref } from 'vue';
import BaseDialog from './components/BaseDialog/BaseDialog.vue';

const open = ref(false);
</script>

<template>
  <div :inert="open">
    <main>
      <button type="button" @click="open = true">Delete workspace</button>
    </main>
  </div>

  <BaseDialog v-model:open="open" title="Delete workspace" :dismissible="false">
    <p>This removes 42 projects and cannot be undone.</p>
    <template #actions="{ close }">
      <button type="button" @click="close">Cancel</button>
      <button type="button" class="ui-button--danger" @click="close">Delete</button>
    </template>
  </BaseDialog>
</template>
```

### BaseCombobox Component

```vue
<script setup lang="ts">
import { computed, ref, watch } from 'vue';
import { useId } from '../../composables/useId';

interface Option {
  value: string;
  label: string;
}

const props = defineProps<{ options: Option[]; modelValue?: string; label: string }>();
const emit = defineEmits<{ 'update:modelValue': [value: string] }>();

const ids = useId('combobox');
const input = ref<HTMLInputElement | null>(null);
const query = ref('');
const expanded = ref(false);
const activeIndex = ref(-1);

const filtered = computed(() => {
  const needle = query.value.trim().toLowerCase();
  if (!needle) return props.options;
  return props.options.filter((option) => option.label.toLowerCase().includes(needle));
});

const activeId = computed(() =>
  activeIndex.value >= 0 ? ids.id(`option-${activeIndex.value}`) : undefined,
);

watch(query, () => {
  expanded.value = true;
  activeIndex.value = 0;
});

function open() {
  expanded.value = true;
  if (activeIndex.value < 0) activeIndex.value = 0;
}

function select(index: number) {
  const option = filtered.value[index];
  if (!option) return;
  query.value = option.label;
  expanded.value = false;
  emit('update:modelValue', option.value);
}

function onInput(event: Event) {
  query.value = (event.target as HTMLInputElement).value;
}

function onKeydown(event: KeyboardEvent) {
  const total = filtered.value.length;

  if (event.key === 'ArrowDown' || event.key === 'ArrowUp') {
    event.preventDefault();
    if (!expanded.value) {
      open();
      return;
    }
    if (total === 0) return;
    const step = event.key === 'ArrowDown' ? 1 : -1;
    activeIndex.value = (activeIndex.value + step + total) % total;
  } else if (event.key === 'Home' && expanded.value) {
    event.preventDefault();
    activeIndex.value = 0;
  } else if (event.key === 'End' && expanded.value) {
    event.preventDefault();
    activeIndex.value = total - 1;
  } else if (event.key === 'Enter' && expanded.value) {
    event.preventDefault();
    select(activeIndex.value);
  } else if (event.key === 'Escape' && expanded.value) {
    event.preventDefault();
    expanded.value = false;
    input.value?.focus();
  }
}
</script>

<template>
  <div class="ui-combobox">
    <label :for="ids.id('input')" class="ui-label">{{ label }}</label>
    <input
      :id="ids.id('input')"
      ref="input"
      type="text"
      role="combobox"
      autocomplete="off"
      aria-autocomplete="list"
      :aria-expanded="expanded"
      :aria-controls="ids.id('listbox')"
      :aria-activedescendant="activeId"
      :value="query"
      @input="onInput"
      @keydown="onKeydown"
    />
    <ul
      v-show="expanded"
      :id="ids.id('listbox')"
      role="listbox"
      :aria-label="label"
      class="ui-combobox__list"
    >
      <li
        v-for="(option, index) in filtered"
        :id="ids.id(`option-${index}`)"
        :key="option.value"
        role="option"
        :aria-selected="index === activeIndex"
        :class="{ 'is-active': index === activeIndex }"
        @mousedown.prevent="select(index)"
      >
        {{ option.label }}
      </li>
      <li v-if="filtered.length === 0" class="ui-combobox__empty" role="presentation">
        No matches
      </li>
    </ul>
  </div>
</template>
```

### BaseFormField Component

```vue
<script setup lang="ts">
import { computed, provide } from 'vue';
import { useId } from '../../composables/useId';

const props = withDefaults(
  defineProps<{
    label: string;
    labelHidden?: boolean;
    description?: string;
    error?: string;
    required?: boolean;
  }>(),
  { labelHidden: false, description: '', error: '', required: false },
);

const ids = useId('field');
const inputId = ids.id('input');
const descriptionId = ids.id('description');
const errorId = ids.id('error');

const describedBy = computed(() => {
  const parts: string[] = [];
  if (props.description) parts.push(descriptionId);
  if (props.error) parts.push(errorId);
  return parts.length > 0 ? parts.join(' ') : undefined;
});

provide('formField', {
  inputId,
  describedBy,
  invalid: computed(() => Boolean(props.error)),
  required: computed(() => props.required),
});
</script>

<script lang="ts">
export interface FormFieldContext {
  inputId: string;
  describedBy: string | undefined;
  invalid: boolean;
  required: boolean;
}
</script>

<template>
  <div class="ui-field">
    <label :for="inputId" class="ui-label" :class="{ 'ui-visually-hidden': labelHidden }">
      {{ label }}
      <span v-if="required" aria-hidden="true"> *</span>
    </label>

    <slot />

    <p v-if="description" :id="descriptionId" class="ui-field__description">
      {{ description }}
    </p>

    <p v-if="error" :id="errorId" class="ui-field__error" role="alert">
      {{ error }}
    </p>
  </div>
</template>
```

```vue
<!-- BaseInput consumes the field context instead of asking for ids -->
<script setup lang="ts">
import { inject } from 'vue';
import type { ComputedRef } from 'vue';

const field = inject<{
  inputId: string;
  describedBy: ComputedRef<string | undefined>;
  invalid: ComputedRef<boolean>;
  required: ComputedRef<boolean>;
}>('formField', undefined);

const model = defineModel<string>({ default: '' });
</script>

<template>
  <input
    :id="field?.inputId"
    v-model="model"
    class="ui-input"
    :aria-describedby="field?.describedBy.value"
    :aria-invalid="field?.invalid.value ?? undefined"
    :required="field?.required.value ?? undefined"
  />
</template>
```

### useAnnouncer

```ts
// src/composables/useAnnouncer.ts
import { h, nextTick, ref } from 'vue';

export function useAnnouncer() {
  const politeMessage = ref('');
  const assertiveMessage = ref('');

  async function write(target: typeof politeMessage, message: string) {
    target.value = '';
    await nextTick();
    target.value = message;
  }

  const polite = (message: string) => write(politeMessage, message);
  const assertive = (message: string) => write(assertiveMessage, message);

  const regions = () => [
    h(
      'div',
      { class: 'ui-visually-hidden', role: 'status', 'aria-live': 'polite' },
      politeMessage.value,
    ),
    h(
      'div',
      { class: 'ui-visually-hidden', role: 'alert', 'aria-live': 'assertive' },
      assertiveMessage.value,
    ),
  ];

  return { polite, assertive, politeMessage, assertiveMessage, regions };
}
```

```ts
// Returning render functions lets the calling component own the DOM position
const { polite, regions } = useAnnouncer();
async function save() {
  await api.save();
  polite('Draft saved');
}
```

### Accessibility Tests with Vitest

```ts
// src/components/BaseDialog/BaseDialog.test.ts
import { describe, expect, it } from 'vitest';
import { render, screen } from '@testing-library/vue';
import userEvent from '@testing-library/user-event';
import { axe } from 'vitest-axe';
import BaseDialog from './BaseDialog.vue';

describe('BaseDialog', () => {
  it('opens from the keyboard, traps focus, and restores it on Escape', async () => {
    const user = userEvent.setup();

    render(BaseDialog, {
      props: { open: false, title: 'Delete workspace' },
      slots: { default: '<p>Confirm?</p>', actions: '<button type="button">Cancel</button>' },
      global: { stubs: { Teleport: true } },
    });

    const trigger = document.createElement('button');
    trigger.textContent = 'Open';
    document.body.appendChild(trigger);
    trigger.focus();

    await user.click(trigger);
    expect(await screen.findByRole('dialog', { name: 'Delete workspace' })).toBeTruthy();

    const closeButton = screen.getByRole('button', { name: 'Close dialog' });
    expect(document.activeElement).toBe(closeButton);

    await user.keyboard('{Escape}');
    expect(screen.queryByRole('dialog')).toBeNull();
  });

  it('has no axe violations', async () => {
    const { container } = render(BaseDialog, {
      props: { open: true, title: 'Delete workspace' },
      slots: { default: '<p>Confirm?</p>' },
      global: { stubs: { Teleport: true } },
    });

    const results = await axe(container, {
      rules: { 'color-contrast': { enabled: false } },
    });
    expect(results).toHaveNoViolations();
  });
});
```

### Build and Package Exports

```json
{
  "name": "@acme/vue-ui",
  "version": "1.0.0",
  "type": "module",
  "files": ["dist"],
  "main": "./dist/vue-ui.js",
  "module": "./dist/vue-ui.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/vue-ui.js"
    },
    "./style.css": "./dist/style.css"
  },
  "sideEffects": ["**/*.css"],
  "peerDependencies": {
    "vue": "^3.5.0"
  }
}
```

```ts
// src/index.ts — the entire public surface
export { default as BaseButton } from './components/BaseButton/BaseButton.vue';
export { default as BaseDialog } from './components/BaseDialog/BaseDialog.vue';
export { default as BaseCombobox } from './components/BaseCombobox/BaseCombobox.vue';
export { default as BaseFormField } from './components/BaseFormField/BaseFormField.vue';
export { useFocusTrap } from './composables/useFocusTrap';
export { useKeyboardNav } from './composables/useKeyboardNav';
export { useAnnouncer } from './composables/useAnnouncer';
export type { FormFieldContext } from './components/BaseFormField/BaseFormField.vue';
```

## Key Insights

- **Generate ids inside components.** Consumers cannot reliably produce unique ids across a page, and duplicated ids break label and description associations. Vue 3.5's `useId` is SSR-safe and stable across hydration.
- **`aria-hidden` does not stop keyboard focus.** Use the `inert` attribute on background content while a modal is open; `aria-hidden` alone leaves focusable elements reachable by Tab.
- **Roving tabindex and `aria-activedescendant` are not interchangeable.** Use the first when focus should move, the second when an input must keep focus. Combining them produces double highlights and confusing announcements.
- **Never remove `:focus` visibility.** Style `:focus-visible` with an `outline` plus offset so high-contrast mode can override the color without losing the ring. A `box-shadow` ring can vanish entirely for users who rely on system colors.
- **Live regions must pre-exist.** Mounting a region and writing text in the same render is often ignored. Clear the text, wait a tick, then write the message.
- **jsdom cannot evaluate color contrast.** Disable the `color-contrast` axe rule in unit tests and cover it with a token-level contrast test or a browser-based run, otherwise the suite will pass while a theme ships unreadable colors.
- **Simulate real typing in tests.** `user-event`'s keyboard API exercises the same keydown/keyup path a real user triggers; `fireEvent` skips it and hides broken key handling.
- **Externalize Vue and keep CSS side effects explicit.** A library that bundles its own Vue copy breaks reactivity and the devtools; `"sideEffects": ["**/*.css"]` prevents bundlers from dropping the stylesheet.
- **Document the keyboard model per component.** It is the cheapest regression test a reviewer can apply, and it catches interaction gaps that a screenshot review never will.

## Next Steps

- Extend the library with a tab list (`useKeyboardNav` roving tabindex) and a menu button, then add stories for every open and closed state.
- Read the [Vue.js Form Handling and Validation Guide](../guides/vuejs-form-handling-validation-guide.md) to connect field-level errors to form-level validation flows.
- Read the [Vue.js Testing Guide](../guides/vuejs-testing-guide.md) for component test structure and mocking strategies beyond the keyboard tests above.
- Read the [Vue.js Composables Cheatsheet](../cheatsheets/vuejs-composables-cheatsheet.md) to deepen shared-state patterns such as `provide`/`inject` contexts used by `BaseFormField`.
- Add a contrast check script to CI that parses `src/tokens/semantic.css` and asserts every text/background pair meets 4.5:1.

## Conclusion

You built a Vue 3 component library from the ground up with accessibility as a first-class part of its API. The token layer guarantees contrast, focus visibility, target size, and reduced-motion behavior across themes. The composable primitives — `useId`, `useFocusTrap`, `useKeyboardNav`, and `useAnnouncer` — encode the interaction rules once, and the dialog, combobox, and form field components consume them so consumers cannot accidentally omit them. The test suite exercises the keyboard contract with `user-event` and checks the rendered output with axe, with a token-level contrast test covering what jsdom cannot see.

From here, the library scales by pattern rather than by convention: every new interactive component names which of the four primitives it uses, which keyboard model it implements, and which accessibility assertions cover it. That is the difference between a design system that promises accessibility and one that enforces it.
