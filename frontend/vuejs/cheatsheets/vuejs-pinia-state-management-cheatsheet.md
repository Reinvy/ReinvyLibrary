---
title: "Vue.js Pinia State Management Cheatsheet"
description: "A quick reference for defining Pinia stores, preserving reactivity with storeToRefs, patching and subscribing to state, composing stores, persistence plugins, SSR hydration, and testing."
category: "frontend"
technology: "vuejs"
difficulty: "intermediate"
type: "cheatsheet"
locale: "en"
---

# Vue.js Pinia State Management Cheatsheet

## Quick Reference Table

| Action | Code | Description |
|--------|------|-------------|
| Define a setup store | `defineStore('cart', () => {...})` | Function-based store; returns refs, computeds, and functions |
| Define an options store | `defineStore('cart', { state, getters, actions })` | Object-based store mirroring the classic Options API shape |
| Use a store | `const cart = useCartStore()` | Instantiates or reuses the singleton store for the active app |
| Keep reactivity on destructure | `const { items } = storeToRefs(cart)` | Returns refs for state and getters; actions are omitted |
| Patch with an object | `cart.$patch({ open: false })` | Shallow merge of top-level keys |
| Patch with a function | `cart.$patch((state) => {...})` | Mutate several fields in one atomic update |
| Replace the whole state | `cart.$state = { items: [], open: false }` | Overwrites state and triggers subscription observers |
| Reset an options store | `cart.$reset()` | Restores the initial state returned by `state()` |
| Watch state changes | `cart.$subscribe((mutation, state) => {...})` | Callback fires after mutations, including direct ones |
| Watch actions | `cart.$onAction(({ name, args, after, onError }) => {...})` | Intercepts action calls; `after` and `onError` hook the result |
| Remove a store | `cart.$dispose()` | Tears down the store and its subscriptions for that pinia instance |
| Register a plugin | `pinia.use(({ store }) => {...})` | Extends every store created after registration |
| Map stores in Options API | `mapStores(useCartStore)` | Exposes `cartStore` as a computed property to the component |
| Test a store | `setActivePinia(createPinia())` | Gives store composables an active pinia instance inside tests |

## Common Commands

### Project Scaffolding with Pinia

```bash
# Create a Vue 3 project with Pinia selected in the prompts
npm create vue@latest my-app

# Non-interactive scaffold with TypeScript, Router, Pinia, and Vitest
npm create vue@latest my-app -- --typescript --router --pinia --vitest

cd my-app
npm install
npm run dev
```

### Installing Pinia in an Existing App

```bash
# Pinia for Vue 3
npm install pinia

# Testing helpers for store-aware component tests
npm install -D @pinia/testing

# Nuxt module (auto-imports defineStore and use* helpers)
npm install @pinia/nuxt
```

### Running Store-Aware Tests

```bash
# Run the whole Vitest suite once
npx vitest run

# Watch mode for a single store spec
npx vitest watch src/stores/cart.spec.ts

# Coverage focused on the stores directory
npx vitest run --coverage --coverage.include='src/stores/**'
```

### Type Checking Store Definitions

```bash
# Type-check templates and store inference together
npm run type-check

# Standalone check with vue-tsc
npx vue-tsc --noEmit
```

## Code Snippets

### Setup Store Definition

```javascript
// src/stores/cart.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCartStore = defineStore('cart', () => {
  // State
  const items = ref([])
  const coupon = ref(null)

  // Getters
  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.quantity, 0)
  )
  const isEmpty = computed(() => items.value.length === 0)

  // Actions
  function addItem(product, quantity = 1) {
    const existing = items.value.find((item) => item.id === product.id)
    if (existing) {
      existing.quantity += quantity
      return
    }
    items.value.push({ ...product, quantity })
  }

  async function checkout(api) {
    const response = await api.post('/orders', { items: items.value, coupon: coupon.value })
    items.value = []
    return response.data
  }

  return { items, coupon, total, isEmpty, addItem, checkout }
})
```

### Options Store Definition

```javascript
// src/stores/cart.js
import { defineStore } from 'pinia'

export const useCartStore = defineStore('cart', {
  state: () => ({
    items: [],
    coupon: null,
    loading: false
  }),
  getters: {
    total: (state) => state.items.reduce((sum, item) => sum + item.price * item.quantity, 0),
    isEmpty() {
      return this.items.length === 0
    }
  },
  actions: {
    addItem(product, quantity = 1) {
      const existing = this.items.find((item) => item.id === product.id)
      if (existing) {
        existing.quantity += quantity
        return
      }
      this.items.push({ ...product, quantity })
    },
    async checkout(api) {
      this.loading = true
      try {
        const response = await api.post('/orders', { items: this.items })
        this.items = []
        return response.data
      } finally {
        this.loading = false
      }
    }
  }
})
```

### StoreToRefs and Losing Reactivity

```vue
<script setup>
import { storeToRefs } from 'pinia'
import { useCartStore } from '@/stores/cart'

const cart = useCartStore()

// Broken: destructuring a reactive store drops reactivity
const { items, total } = cart // items and total are dead snapshots

// Correct: state and getters stay reactive, actions still come from the store
const { items: cartItems, total: cartTotal } = storeToRefs(cart)
const { addItem, checkout } = cart

addItem({ id: 1, name: 'Keyboard', price: 89 }, 2)
</script>

<template>
  <p>{{ cartItems.length }} items — total {{ cartTotal }}</p>
</template>
```

### Getters with Arguments

```javascript
// src/stores/catalog.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCatalogStore = defineStore('catalog', () => {
  const products = ref([])

  // Getter returning a function: accepts arguments but is NOT cached
  const getById = computed(() => (id) => products.value.find((p) => p.id === id))

  // Cached alternative for a single active item
  const activeId = ref(null)
  const activeProduct = computed(() =>
    products.value.find((p) => p.id === activeId.value) ?? null
  )

  return { products, getById, activeId, activeProduct }
})
```

```javascript
// Options store getter with an argument
getters: {
  search: (state) => {
    return (query) =>
      state.products.filter((p) => p.name.toLowerCase().includes(query.toLowerCase()))
  }
}
```

### Actions and Async Actions

```javascript
// src/stores/user.js
import { ref } from 'vue'
import { defineStore } from 'pinia'

export const useUserStore = defineStore('user', () => {
  const profile = ref(null)
  const error = ref(null)

  async function loadProfile(api, id) {
    error.value = null
    try {
      const { data } = await api.get(`/users/${id}`)
      profile.value = data
      return data
    } catch (err) {
      error.value = err.message
      throw err
    }
  }

  return { profile, error, loadProfile }
})
```

```javascript
// Calling an action from a component
const user = useUserStore()
await user.loadProfile(api, 42) // actions are plain async functions
```

### Patching State Safely

```javascript
const cart = useCartStore()

// Object patch: shallow merge of top-level state keys
cart.$patch({ coupon: 'SPRING20', loading: false })

// Function patch: atomic update of several nested fields
cart.$patch((state) => {
  state.items.push({ ...product, quantity: 1 })
  state.items[0].price = 79
  state.coupon = null
})

// Full replacement: resets any keys missing from the object
cart.$state = { items: [], coupon: null, loading: false }
```

### Subscribing to State Changes

```javascript
// Fires after direct mutations and $patch calls
const stopSubscription = cart.$subscribe(
  (mutation, state) => {
    console.log(mutation.type, mutation.storeId, mutation.payload)
    localStorage.setItem('cart', JSON.stringify(state))
  },
  { detached: true, flush: 'sync' }
)

// Later: remove the subscription explicitly
stopSubscription()
```

```text
mutation.type values
----------------------
direct    state mutated outside $patch (via proxy)
patch     object patch: { key: 'coupon', oldValue, newValue }
patch     function patch: payload is the returned value
```

### Listening to Actions with onAction

```javascript
// Wrap every action call in the store with logging and error capture
const stop = cart.$onAction(({ name, args, after, onError }) => {
  console.log(`[cart] ${name} called with`, args)

  after((result) => {
    console.log(`[cart] ${name} finished`, result)
  })

  onError((error) => {
    console.error(`[cart] ${name} failed`, error)
  })
})

await cart.addItem(product)
// stop() removes this listener; pass true as the second argument to detach it too
stop()
```

### Resetting and Disposing Stores

```javascript
// Options stores only: back to the state() snapshot
cart.$reset()

// Setup stores: implement your own reset through an action
export const useCartStore = defineStore('cart', () => {
  const items = ref([])

  function reset() {
    items.value = []
  }

  return { items, reset }
})

// Tear down a store for the current pinia instance
cart.$dispose()
```

### Composing Stores Together

```javascript
// src/stores/checkout.js
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'
import { useCartStore } from './cart'
import { useUserStore } from './user'

export const useCheckoutStore = defineStore('checkout', () => {
  const cart = useCartStore()
  const user = useUserStore()
  const step = ref('details')

  // Stores can be read inside getters and actions
  const canSubmit = computed(() => Boolean(user.profile) && !cart.isEmpty)

  function nextStep() {
    step.value = step.value === 'details' ? 'payment' : 'review'
  }

  return { cart, user, step, canSubmit, nextStep }
})
```

### Persistence Plugin with localStorage

```javascript
// src/stores/pinia.js
import { createPinia } from 'pinia'

const pinia = createPinia()

pinia.use(({ store, options }) => {
  const key = options.persist === undefined ? null : `store:${store.$id}`
  if (!key) return

  // Restore before the store is read by components
  if (typeof window !== 'undefined') {
    const saved = window.localStorage.getItem(key)
    if (saved) store.$patch(JSON.parse(saved))
  }

  store.$subscribe(
    (mutation, state) => {
      if (typeof window === 'undefined') return
      window.localStorage.setItem(key, JSON.stringify(state))
    },
    { detached: true }
  )
})

export default pinia
```

```javascript
// Opt a single store in through its options
defineStore('cart', {
  state: () => ({ items: [] }),
  persist: true
})
```

### Generic Plugin Template

```javascript
// Context exposes app, store, options, and pinia
pinia.use(({ app, store, options, pinia }) => {
  store.registeredAt = new Date().toISOString()

  store.$onAction(({ name }) => {
    app.config.globalProperties.$lastAction = `${store.$id}:${name}`
  })
})
```

### SSR Hydration with Nuxt

```javascript
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@pinia/nuxt']
})
```

```javascript
// stores/theme.ts — auto-imported by @pinia/nuxt
export const useThemeStore = defineStore('theme', {
  state: () => ({ mode: 'light' }),
  actions: {
    toggle() {
      this.mode = this.mode === 'light' ? 'dark' : 'light'
    }
  }
})
```

```text
SSR rules
---------
Create one pinia instance per request on the server, never a module-level singleton.
@pinia/nuxt serializes store state into the payload and hydrates it on the client.
Plain Vite SSR: const pinia = createPinia(); createApp(App).use(pinia) inside each request.
Access raw state for debugging with pinia.state.value or store.$state.
```

### Testing a Store with createPinia

```javascript
// src/stores/cart.spec.js
import { beforeEach, describe, expect, it } from 'vitest'
import { createPinia, setActivePinia } from 'pinia'
import { useCartStore } from './cart'

describe('cart store', () => {
  beforeEach(() => {
    // Fresh pinia for every test keeps stores isolated
    setActivePinia(createPinia())
  })

  it('adds items and computes the total', () => {
    const cart = useCartStore()
    cart.addItem({ id: 1, name: 'Keyboard', price: 89 }, 2)
    cart.addItem({ id: 1, name: 'Keyboard', price: 89 }, 1)

    expect(cart.items).toHaveLength(1)
    expect(cart.items[0].quantity).toBe(3)
    expect(cart.total).toBe(267)
  })
})
```

```javascript
// Component test with @pinia/testing stubs actions automatically
import { mount } from '@vue/test-utils'
import { createTestingPinia } from '@pinia/testing'
import CartButton from './CartButton.vue'

const wrapper = mount(CartButton, {
  global: {
    plugins: [
      createTestingPinia({
        initialState: { cart: { items: [{ id: 1, price: 10, quantity: 2 }] } },
        stubActions: false
      })
    ]
  }
})
```

### Mapping Stores in Options API

```javascript
import { mapStores, mapState, mapActions } from 'pinia'
import { useCartStore } from '@/stores/cart'

export default {
  computed: {
    // Exposes this.cartStore
    ...mapStores(useCartStore),
    ...mapState(useCartStore, ['items', 'coupon']),
    ...mapState(useCartStore, {
      itemCount: 'items.length'
    })
  },
  methods: {
    ...mapActions(useCartStore, ['addItem', 'checkout'])
  }
}
```

### HMR and Store Hot Updates

```javascript
// src/stores/cart.js — keep state across Vite hot reloads
import { acceptHMRUpdate, defineStore } from 'pinia'

export const useCartStore = defineStore('cart', {
  state: () => ({ items: [] })
})

if (import.meta.hot) {
  import.meta.hot.accept(acceptHMRUpdate(useCartStore, import.meta.hot))
}
```

```text
Store pitfalls checklist
------------------------
- Multiple defineStore calls with the same id throw or shadow each other: keep ids unique.
- Calling useXStore() outside setup requires an active pinia: call setActivePinia() first.
- Never keep a store instance in module scope of a server renderer: it leaks users' state.
- Setup stores have no $reset(); expose a reset action instead.
- storeToRefs drops actions by design; call them on the store object directly.
- Getters that return functions are not cached — prefer a computed over a signature getter.
```
