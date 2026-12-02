---
title: "Vue.js Reactivity and Compiler Engineering Syllabus"
description: "An 8-week advanced curriculum on Vue 3 internals: the Proxy-based reactivity system, scheduler and computed semantics, the template compiler pipeline and macros, the vnode patching and block-tree algorithm, custom renderers for non-DOM targets, and reactivity performance debugging — closing with a compiler-driven capstone."
category: "frontend"
technology: "vuejs"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# Vue.js Reactivity and Compiler Engineering Syllabus

## Overview

Most Vue.js material teaches the framework as an API surface: write a component, register a store, mount the app. This 8-week syllabus goes underneath that surface. Participants read and extend the actual machinery — the `Proxy` handler that tracks dependencies, the effect scheduler that decides when `computed`, `watch`, and component re-renders run, the compiler that turns templates into render functions and patch flags, and the vnode layer that turns those render functions into DOM operations.

The course is built for developers who already ship Vue applications and now need to reason about why a component re-renders, why a watcher fires twice, why a custom directive is slow, or how to compile Vue components for a target that is not the browser DOM. Every week pairs an internals reading with a working exercise against the real `@vue/reactivity` and `@vue/compiler-dom` packages, so concepts are verified in code rather than accepted on faith. The final four weeks convert that knowledge into engineering output: custom compiler transforms, a custom renderer, a profiling methodology, and a shipped internal plugin.

Prerequisites are non-negotiable: comfort with the Composition API, TypeScript generics, Vite build configuration, and reading source code across multiple files. This is an internals course, not an introduction.

## Curriculum

### Week 1: The Reactivity System from First Principles
- Why Vue 3 replaced `Object.defineProperty` with `Proxy`: interception of additions, deletions, and index access
- The dependency graph: `targetMap`, `dep` sets, and the `activeEffect` pointer
- `effect()` and `ReactiveEffect`: the `run()`, `stop()`, and `cleanup` lifecycle
- `track()` and `trigger()` — reading the actual implementation and mapping each branch to a scenario
- `reactive()`, `readonly()`, `shallowReactive()`, and `markRaw()`: which traps each variant installs
- `ref` as a wrapper object, the `.value` accessor, and why refs survive destructuring where reactive objects do not
- **Exercise**: Reimplement `reactive`, `effect`, and `computed` in roughly 150 lines from the published design, then swap your implementation into a small Vue app via a test harness and document every behavioral divergence

### Week 2: Computed Values and Scheduler Semantics
- `computed` internals: lazy evaluation, the dirty flag, and cached dependency sets
- Chained computeds and how a deep chain collapses into a single evaluation
- The job queue: `queueJob`, `queuePreFlushCb`, `queuePostFlushCb`, and job deduplication
- Flush timing: `pre`, `post`, and `sync` — what each means for DOM availability and for sibling components
- `watch` versus `watchEffect`: dependency capture differences, deep traversal, and cleanup callbacks
- Stopping work: `effectScope`, `onScopeDispose`, and the leak that happens when a watcher outlives its component
- **Exercise**: Reproduce three real bugs — a watcher that reads stale DOM, a computed that never re-evaluates, and a watcher leak across route changes — then fix each one by reasoning about scheduler position rather than by adding `nextTick`

### Week 3: The Template Compilation Pipeline
- The four stages: parse, transform, codegen, and source-map stitching
- Parser internals: tokenizer, AST node types, attribute and directive parsing, error recovery
- Transform plugins: `transformElement`, `transformText`, `transformIf`, `transformFor`, and how they compose
- The block tree and `dynamicChildren`: how the compiler shrinks the runtime diffing surface
- Patch flags and `PatchFlags` constants: what each flag permits the runtime to skip
- `compiler-core` versus `compiler-dom`: which transforms belong to which package and why
- **Exercise**: Compile a component with `@vue/compiler-dom`, read the emitted render function line by line, annotate every patch flag, then hand-write an equivalent render function and prove output parity with a snapshot test

### Week 4: Compiler Macros and Custom Transforms
- `<script setup>` compilation: `compileScript`, binding metadata, and inline template mode
- Compile-time macros: `defineProps`, `defineEmits`, `defineModel`, and `defineOptions` — what they erase and what they emit
- Props destructuring and how the compiler rewrites reactive references
- Writing a custom transform plugin: node visitors, `createTransformContext`, and hook ordering
- Emitting diagnostics: warnings, errors, and source-located messages
- Publishing a compiler plugin as a Vite plugin, including source-map correctness
- **Exercise**: Build a compiler transform that strips `data-test` attributes in production builds and inlines `import.meta.env` flags at compile time, with source maps verified in browser devtools

### Week 5: The Vnode Layer and the Patch Algorithm
- VNode anatomy: `type`, `shapeFlag`, `patchFlag`, `dynamicProps`, and children encoding
- Mount and patch: `processElement`, `mountElement`, `patchElement`, and the prop diffing loop
- Keyed children diffing: the longest-increasing-subsequence optimization and when it degrades
- `dynamicChildren` patching and the fast path for block-tree components
- `Fragment`, `Teleport`, `Suspense`, and `KeepAlive` as patch-algorithm special cases
- Static hoisting, `cacheHandlers`, and how event handler caching reduces allocations
- **Exercise**: Instrument `patchElement` to log every patched node in a nested list, then restructure a component so the log shrinks without changing rendered output — submit the before/after node counts

### Week 6: Custom Renderers and Non-DOM Targets
- The `createRenderer` contract: the host operation interface, node types, and insertion semantics
- Implementing host operations for a canvas or 2D scene graph target
- Handling text nodes, fragments, and events where the host has no DOM event system
- Reactivity outside components: `effectScope` for non-component runtimes
- Vue Vapor mode: what compiling away the vnode layer changes and what it does not
- Trade-offs against alternatives: imperative canvas code, SFC-to-web-component compilation, and SSR-only rendering
- **Exercise**: Build a working Todo application rendered to an HTML canvas through `createRenderer`, including keyboard focus handling and a resize path, then write a one-page comparison against a DOM implementation

### Week 7: Reactivity Performance and Memory Debugging
- Profiling renders with the Vue devtools timeline and Vite's `vite-plugin-vue-devtools`
- Diagnosing over-rendering: noisy dependencies, `shallowRef` boundaries, and premature `readonly` wrapping
- Memory leaks in practice: retained effects, detached DOM from `Teleport`, and unbounded caches in composables
- Hydration internals: mismatch detection, `data-server-rendered`, and why hydration bugs surface as silent re-renders
- Measuring instead of guessing: a repeatable benchmark harness with warm-up runs and variance reporting
- Instrumentation that ships safely: dev-only counters behind `import.meta.env.DEV`
- **Exercise**: Take a deliberately slow table component, produce a profile, identify the three highest-cost reactive paths, fix them, and report before/after frame timings with a reproducible benchmark script

### Week 8: Compiler Tooling, Devtools Integration, and Capstone Kickoff
- Compiler diagnostics pipelines: surfacing custom transform warnings in `vite` output and editors
- Vue language tools: how `vue-tsc` and the language server consume compiled bindings
- Writing a devtools plugin: custom inspector state, timeline events, and hooks
- API stability: which internal packages are safe to depend on and how to pin them
- Packaging and releasing an internal plugin: types, ESM/CJS dual build, and changelog discipline
- **Capstone Work**: Freeze the capstone scope, wire the compiler transform and custom renderer into one repository, and publish an ADR justifying each internal API dependency

## Final Project

Participants build **a compiler-driven reactive report runtime** — a single repository containing three integrated deliverables:

- **Compiler transform**: a custom `@vue/compiler-dom` plugin that rewrites a declarative `<report>` element into render-function calls, emits diagnostics for invalid attribute combinations, and preserves source maps in a production build
- **Custom renderer**: a `createRenderer` implementation targeting an SVG or canvas chart surface, with working focus and keyboard navigation through the rendered tree
- **Reactive data layer**: a store built on raw `@vue/reactivity` primitives (no component required) with `effectScope`-managed subscriptions, explicit disposal on teardown, and a documented dependency graph
- **Performance report**: a repeatable benchmark comparing the custom renderer against the equivalent DOM implementation, covering mount time, update time on a 1,000-row dataset, and retained memory after teardown
- **Documentation**: an ADR per internal API dependency, a compiler-plugin README with migration notes, and a written explanation of every patch flag the emitted render function relies on
- **Testing**: unit tests for the reactivity layer's edge cases (deleted keys, array index assignment, nested scopes), snapshot tests for compiled output, and an integration test that mounts the custom renderer headlessly

## Assessment Criteria

- **Weekly Assignments (30%)**: Graded on depth of internal reasoning — a working exercise that cannot explain why it works scores low. Correct behavior with a wrong scheduler justification is treated as a failure.
- **Final Project (50%)**: Evaluated on compiler-transform correctness (including source maps), renderer completeness against the host contract, absence of effect leaks under repeated mount/teardown cycles, benchmark rigor (warm-up, variance, reproducible script), and documentation quality of the ADRs.
- **Code Review and Internals Discussions (20%)**: Participants review each other's compile output and render traces, submit written critiques of one upstream Vue source file per fortnight, and defend design trade-offs in a recorded walkthrough.

## References

- [Vue.js Reactivity in Depth](https://vuejs.org/guide/extras/reactivity-in-depth.html)
- [Vue.js Rendering Mechanism](https://vuejs.org/guide/extras/rendering-mechanism.html)
- [Vue.js Source Repository](https://github.com/vuejs/core)
- [@vue/reactivity Package](https://www.npmjs.com/package/@vue/reactivity)
- [@vue/compiler-dom Documentation](https://www.npmjs.com/package/@vue/compiler-dom)
- [Vue Compiler Explorer (playground)](https://play.vuejs.org/)
- [Vue Vapor Mode RFC](https://github.com/vuejs/rfcs)
- [Vite Plugin API](https://vite.dev/guide/api-plugin.html)
- [Vue Devtools Plugin API](https://devtools.vuejs.org/plugin/plugins-guide.html)
- [Building a Custom Renderer (Vue 3 guide)](https://vuejs.org/api/custom-renderer.html)
- [Vue.js Performance Guide](https://vuejs.org/guide/best-practices/performance.html)
