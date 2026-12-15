---
title: "Cheatsheet Manajemen State Pinia untuk Vue.js"
description: "Referensi cepat untuk mendefinisikan store Pinia, menjaga reaktivitas dengan storeToRefs, melakukan patch dan subscribe pada state, menyusun store bertingkat, plugin persistensi, hidrasi SSR, dan pengujian."
category: "frontend"
technology: "vuejs"
difficulty: "intermediate"
type: "cheatsheet"
locale: "id"
---

# Cheatsheet Manajemen State Pinia untuk Vue.js

## Tabel Referensi Cepat

| Aksi | Kode | Deskripsi |
|------|------|-----------|
| Mendefinisikan setup store | `defineStore('cart', () => {...})` | Store berbasis fungsi; mengembalikan ref, computed, dan fungsi |
| Mendefinisikan options store | `defineStore('cart', { state, getters, actions })` | Store berbasis objek yang meniru bentuk Options API klasik |
| Memakai store | `const cart = useCartStore()` | Membuat atau memakai ulang store singleton untuk aplikasi aktif |
| Menjaga reaktivitas saat destructuring | `const { items } = storeToRefs(cart)` | Mengembalikan ref untuk state dan getter; action tidak disertakan |
| Patch dengan objek | `cart.$patch({ open: false })` | Penggabungan dangkal pada key state tingkat atas |
| Patch dengan fungsi | `cart.$patch((state) => {...})` | Mengubah beberapa field dalam satu pembaruan atomik |
| Mengganti seluruh state | `cart.$state = { items: [], open: false }` | Menimpa state dan memicu observer subscription |
| Mereset options store | `cart.$reset()` | Mengembalikan state awal yang dihasilkan `state()` |
| Memantau perubahan state | `cart.$subscribe((mutation, state) => {...})` | Callback dipanggil setelah mutasi, termasuk mutasi langsung |
| Memantau action | `cart.$onAction(({ name, args, after, onError }) => {...})` | Mencegat pemanggilan action; `after` dan `onError` mengaitkan hasil |
| Menghapus store | `cart.$dispose()` | Membongkar store beserta subscription-nya untuk instance pinia tersebut |
| Mendaftarkan plugin | `pinia.use(({ store }) => {...})` | Memperluas setiap store yang dibuat setelah registrasi |
| Memetakan store di Options API | `mapStores(useCartStore)` | Menyediakan `cartStore` sebagai computed property komponen |
| Menguji store | `setActivePinia(createPinia())` | Memberi composable store instance pinia aktif di dalam test |

## Perintah Umum

### Scaffolding Proyek dengan Pinia

```bash
# Membuat proyek Vue 3 dengan Pinia dipilih pada prompt
npm create vue@latest my-app

# Scaffold non-interaktif dengan TypeScript, Router, Pinia, dan Vitest
npm create vue@latest my-app -- --typescript --router --pinia --vitest

cd my-app
npm install
npm run dev
```

### Memasang Pinia di Aplikasi yang Sudah Ada

```bash
# Pinia untuk Vue 3
npm install pinia

# Helper pengujian untuk test komponen yang sadar store
npm install -D @pinia/testing

# Modul Nuxt (auto-import defineStore dan helper use*)
npm install @pinia/nuxt
```

### Menjalankan Test yang Sadar Store

```bash
# Menjalankan seluruh suite Vitest sekali jalan
npx vitest run

# Mode watch untuk satu spec store
npx vitest watch src/stores/cart.spec.ts

# Coverage yang difokuskan ke direktori stores
npx vitest run --coverage --coverage.include='src/stores/**'
```

### Pemeriksaan Tipe Definisi Store

```bash
# Memeriksa tipe template dan inferensi store sekaligus
npm run type-check

# Pemeriksaan mandiri dengan vue-tsc
npx vue-tsc --noEmit
```

## Potongan Kode

### Definisi Setup Store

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

### Definisi Options Store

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

### StoreToRefs dan Reaktivitas yang Hilang

```vue
<script setup>
import { storeToRefs } from 'pinia'
import { useCartStore } from '@/stores/cart'

const cart = useCartStore()

// Salah: destructuring store reaktif menghilangkan reaktivitas
const { items, total } = cart // items dan total menjadi snapshot statis

// Benar: state dan getter tetap reaktif, action tetap diambil dari store
const { items: cartItems, total: cartTotal } = storeToRefs(cart)
const { addItem, checkout } = cart

addItem({ id: 1, name: 'Keyboard', price: 89 }, 2)
</script>

<template>
  <p>{{ cartItems.length }} item — total {{ cartTotal }}</p>
</template>
```

### Getter dengan Argumen

```javascript
// src/stores/catalog.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCatalogStore = defineStore('catalog', () => {
  const products = ref([])

  // Getter yang mengembalikan fungsi: menerima argumen tetapi TIDAK di-cache
  const getById = computed(() => (id) => products.value.find((p) => p.id === id))

  // Alternatif ter-cache untuk satu item aktif
  const activeId = ref(null)
  const activeProduct = computed(() =>
    products.value.find((p) => p.id === activeId.value) ?? null
  )

  return { products, getById, activeId, activeProduct }
})
```

```javascript
// Getter options store dengan argumen
getters: {
  search: (state) => {
    return (query) =>
      state.products.filter((p) => p.name.toLowerCase().includes(query.toLowerCase()))
  }
}
```

### Action dan Async Action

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
// Memanggil action dari komponen
const user = useUserStore()
await user.loadProfile(api, 42) // action adalah fungsi async biasa
```

### Melakukan Patch State dengan Aman

```javascript
const cart = useCartStore()

// Patch objek: penggabungan dangkal pada key state tingkat atas
cart.$patch({ coupon: 'SPRING20', loading: false })

// Patch fungsi: pembaruan atomik untuk beberapa field bersarang
cart.$patch((state) => {
  state.items.push({ ...product, quantity: 1 })
  state.items[0].price = 79
  state.coupon = null
})

// Penggantian penuh: mereset key yang tidak ada di objek
cart.$state = { items: [], coupon: null, loading: false }
```

### Berlangganan Perubahan State

```javascript
// Dipanggil setelah mutasi langsung maupun pemanggilan $patch
const stopSubscription = cart.$subscribe(
  (mutation, state) => {
    console.log(mutation.type, mutation.storeId, mutation.payload)
    localStorage.setItem('cart', JSON.stringify(state))
  },
  { detached: true, flush: 'sync' }
)

// Nanti: hapus subscription secara eksplisit
stopSubscription()
```

```text
Nilai mutation.type
-------------------
direct    state diubah di luar $patch (lewat proxy)
patch     patch objek: { key: 'coupon', oldValue, newValue }
patch     patch fungsi: payload adalah nilai yang dikembalikan
```

### Mendengarkan Action dengan onAction

```javascript
// Bungkus setiap pemanggilan action di store dengan logging dan penangkap error
const stop = cart.$onAction(({ name, args, after, onError }) => {
  console.log(`[cart] ${name} dipanggil dengan`, args)

  after((result) => {
    console.log(`[cart] ${name} selesai`, result)
  })

  onError((error) => {
    console.error(`[cart] ${name} gagal`, error)
  })
})

await cart.addItem(product)
// stop() melepas listener ini; argumen kedua true melepasnya dari scope komponen
stop()
```

### Mereset dan Membongkar Store

```javascript
// Khusus options store: kembali ke snapshot state()
cart.$reset()

// Setup store: implementasikan reset sendiri lewat action
export const useCartStore = defineStore('cart', () => {
  const items = ref([])

  function reset() {
    items.value = []
  }

  return { items, reset }
})

// Bongkar store untuk instance pinia saat ini
cart.$dispose()
```

### Menyusun Store Satu Sama Lain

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

  // Store bisa dibaca di dalam getter dan action
  const canSubmit = computed(() => Boolean(user.profile) && !cart.isEmpty)

  function nextStep() {
    step.value = step.value === 'details' ? 'payment' : 'review'
  }

  return { cart, user, step, canSubmit, nextStep }
})
```

### Plugin Persistensi dengan localStorage

```javascript
// src/stores/pinia.js
import { createPinia } from 'pinia'

const pinia = createPinia()

pinia.use(({ store, options }) => {
  const key = options.persist === undefined ? null : `store:${store.$id}`
  if (!key) return

  // Pulihkan sebelum store dibaca komponen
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
// Aktifkan untuk satu store lewat opsinya
defineStore('cart', {
  state: () => ({ items: [] }),
  persist: true
})
```

### Template Plugin Generik

```javascript
// Context menyediakan app, store, options, dan pinia
pinia.use(({ app, store, options, pinia }) => {
  store.registeredAt = new Date().toISOString()

  store.$onAction(({ name }) => {
    app.config.globalProperties.$lastAction = `${store.$id}:${name}`
  })
})
```

### Hidrasi SSR dengan Nuxt

```javascript
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@pinia/nuxt']
})
```

```javascript
// stores/theme.ts — di-auto-import oleh @pinia/nuxt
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
Aturan SSR
----------
Buat satu instance pinia per request di server, jangan singleton di module scope.
@pinia/nuxt menyerialisasi state store ke payload lalu menghidrasinya di klien.
Vite SSR biasa: const pinia = createPinia(); createApp(App).use(pinia) di tiap request.
Akses state mentah untuk debugging dengan pinia.state.value atau store.$state.
```

### Menguji Store dengan createPinia

```javascript
// src/stores/cart.spec.js
import { beforeEach, describe, expect, it } from 'vitest'
import { createPinia, setActivePinia } from 'pinia'
import { useCartStore } from './cart'

describe('cart store', () => {
  beforeEach(() => {
    // Pinia baru untuk setiap test menjaga store tetap terisolasi
    setActivePinia(createPinia())
  })

  it('menambahkan item dan menghitung total', () => {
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
// Test komponen dengan @pinia/testing yang men-stub action secara otomatis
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

### Memetakan Store di Options API

```javascript
import { mapStores, mapState, mapActions } from 'pinia'
import { useCartStore } from '@/stores/cart'

export default {
  computed: {
    // Menyediakan this.cartStore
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

### HMR dan Pembaruan Panas Store

```javascript
// src/stores/cart.js — pertahankan state saat Vite hot reload
import { acceptHMRUpdate, defineStore } from 'pinia'

export const useCartStore = defineStore('cart', {
  state: () => ({ items: [] })
})

if (import.meta.hot) {
  import.meta.hot.accept(acceptHMRUpdate(useCartStore, import.meta.hot))
}
```

```text
Checklist jebakan store
-----------------------
- Beberapa defineStore dengan id sama akan bentrok: pastikan id unik.
- Memanggil useXStore() di luar setup butuh pinia aktif: panggil setActivePinia() dulu.
- Jangan simpan instance store di module scope renderer server: state pengguna bocor.
- Setup store tidak punya $reset(); sediakan action reset sendiri.
- storeToRefs membuang action secara desain; panggil action langsung dari objek store.
- Getter yang mengembalikan fungsi tidak di-cache — utamakan computed untuk satu item.
```
