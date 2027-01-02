---
title: "Panduan Internasionalisasi dan Lokalisasi React Native"
description: "Panduan praktis untuk menginternasionalisasi aplikasi React Native — deteksi locale, arsitektur i18next, plural ICU, layout RTL dan teks BiDi, format Intl, ganti bahasa saat runtime, dan pengujian terjemahan."
category: "frontend"
technology: "react-native"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Internasionalisasi dan Lokalisasi React Native

## Pendahuluan

Internasionalisasi adalah fitur yang selalu dibutuhkan aplikasi React Native dan hampir selalu tidak direncanakan. String di-hardcode pada sprint pertama, rencana ekspansi ke pasar kedua datang enam bulan kemudian, dan yang seharusnya menjadi proyek terjemahan berubah menjadi refactor seluruh layar. React Native menambahkan komplikasinya sendiri: bundle JavaScript mengirim string secara terpisah dari binary native, runtime-nya Hermes bukan browser penuh, layout lewat Yoga bukan CSS engine, dan perangkat menyimpan dua konsep bahasa (locale perangkat dan preferensi per aplikasi yang bisa ditimpa pengguna di pengaturan sistem).

Panduan ini membahas seluruh jalurnya: menyiapkan runtime i18n yang memuat cepat dan punya fallback yang terprediksi, mendeteksi dan menyimpan locale pengguna, menyusun key terjemahan agar penerjemah bisa bekerja tanpa membaca kode, menangani aturan plural dan gender dengan ICU MessageFormat, memformat tanggal dan mata uang dengan API `Intl` bawaan, mencerminkan layout untuk bahasa kanan-ke-kiri seperti Arab dan Ibrani, mengganti bahasa saat runtime tanpa restart aplikasi, serta menguji locale yang merusak layout. Penekanannya pada pola yang tetap bertahan saat aplikasi tumbuh — menambah bahasa kelima seharusnya perubahan data, bukan perubahan kode.

## Praktik Terbaik

### 1. Perlakukan Terjemahan sebagai Lapisan Data, Bukan String Inline

Setiap string yang terlihat pengguna harus berasal dari katalog resource yang di-key berdasarkan makna, bukan tertanam di dalam JSX. Ini bukan sekadar kosmetik: ia memungkinkan pengiriman paket bahasa baru lewat udara tanpa review app store, mengaudit string yang belum diterjemahkan dengan skrip, dan menyerahkan berkas JSON ke penerjemah alih-alih repository. Aturan praktisnya: satu layar tidak boleh berisi kalimat literal — hanya key, nilai terformat, dan layout.

### 2. Deteksi Locale dari Perangkat, Lalu Beri Pengguna Hak Menimpa

Baca daftar locale perangkat sebagai default, tetapi simpan pilihan eksplisit pengguna yang selalu menang atas pengaturan perangkat. Pengguna mengganti bahasa aplikasi karena alasan yang tidak berhubungan dengan bahasa perangkat — rumah tangga dua bahasa, pembelajar bahasa, ponsel kerja. Jika preferensi dihapus, kembali ke daftar perangkat secara berurutan lalu ke default yang di-hardcode. Jangan pernah menyimpulkan bahasa dari region store build: perangkat `en-US` bisa saja milik pengguna yang membaca bahasa Spanyol.

### 3. Gunakan ICU Message Format untuk Plural dan Gender

`count === 1 ? 'item' : 'items'` salah di bahasa Polandia, Rusia, Arab, dan sekitar seratus bahasa lain karena mereka punya lebih dari dua kategori plural (Arab punya enam). ICU MessageFormat mengodekan aturan plural CLDR yang disediakan `Intl.PluralRules`, sehingga `{count, plural, one {...} few {...} many {...} other {...}}` diselesaikan oleh runtime sesuai locale aktif. Jangan pernah menyambung angka ke dalam kalimat terjemahan sebagai string mentah.

### 4. Jaga Key Tetap Semantik dan Hierarkis

`common.save_button` memberi tahu penerjemah persis apa fungsi string itu; `text_042` tidak memberi tahu apa pun dan `save` bentrok dengan judul navigasi. Kelompokkan key berdasarkan fitur dan layar, simpan string sumber bahasa Inggris sebagai nilai katalog `en`, dan jaga bentuk nesting yang sama di setiap berkas locale agar key yang hilang muncul sebagai diff alih-alih crash runtime.

### 5. Rancang Setiap Layar untuk Ekspansi Teks dan RTL

Bahasa Jerman sekitar 30% lebih panjang dari bahasa Inggris, bahasa Finlandia hingga 50% untuk label pendek, dan bahasa Portugis bisa melebihi panjang item tab bar. Sisihkan ruang untuk ekspansi: jangan pasang `width` tetap pada kontainer teks, biarkan jumlah baris bertambah, dan pakai `flexShrink` pada label di dalam tombol alih-alih ellipsis yang menyembunyikan makna. Untuk bahasa kanan-ke-kiri, gunakan properti layout logis (`marginStart`, `start`, `paddingEnd`) di mana pun alih-alih `marginLeft`/`left`, sehingga satu flag `I18nManager.forceRTL` mencerminkan seluruh aplikasi.

### 6. Format Tanggal, Angka, dan Mata Uang dengan API Intl

Biarkan runtime yang memformat, bukan template string. `new Intl.DateTimeFormat(locale, options)` dan `new Intl.NumberFormat(locale, { style: 'currency', currency })` tahu bahwa `1.234,56 €` adalah format Jerman, `1,234.56` format Amerika, dan urutan bahasa Jepang adalah tahun-bulan-hari. Pola `MM/DD/YYYY` yang di-hardcode adalah laporan bug yang menunggu peluncuran internasional pertama. Hermes menyertakan `Intl` sejak React Native 0.70, jadi ini bekerja tanpa polyfill pada versi modern.

### 7. Kirim Terjemahan Melalui Pipeline yang Sama dengan Kode

Katalog terjemahan tinggal di version control berdampingan dengan kode yang memakainya. Ekstrak key di CI, gagalkan build jika sebuah locale kekurangan key yang ada di locale sumber, dan review berkas terjemahan seperti PR lainnya. Katalog juga merupakan payload over-the-air yang alami: ukurannya dokumen JSON kecil, jadi terjemahan yang diperbaiki bisa dikirim tanpa binary baru. Memuatnya dari berkas bawaan saat peluncuran pertama dan dari endpoint pembaruan setelahnya membuat peluncuran pertama tetap bekerja offline.

### 8. Uji Locale yang Merusak Layout

Pengujian berbahasa Inggris hanya menangkap bug berbahasa Inggris. Setiap rilis sebaiknya merender setidaknya satu pseudo-locale (string yang digelembungkan dengan aksen) dan satu locale kanan-ke-kiri di emulator, dan setiap pengujian string sebaiknya memeriksa key atau label aksesibilitas alih-alih kalimat bahasa Inggris. Snapshot test otomatis yang memeriksa teks bahasa Inggris akan gagal karena alasan yang salah begitu penerjemah mengubah satu koma.

## Langkah Implementasi

### Langkah 1: Pasang dan Konfigurasikan Fondasi i18n

Stack yang bekerja baik di Expo maupun React Native bare adalah `i18next` sebagai runtime, `react-i18next` untuk hook, dan `react-native-localize` (atau `expo-localization`) untuk daftar locale perangkat. Runtime menangani interpolasi, pluralisasi, rantai fallback, dan namespace; adapter menangani locale native.

```bash
# Bare React Native
npm install i18next react-i18next react-native-localize
# Expo managed workflow
npx expo install expo-localization

# Both: native Intl support is built into Hermes on RN 0.70+
npx react-native info | grep -i hermes
```

Konfigurasikan Hermes agar mempertahankan `Intl` penuh di build rilis. Pada proyek bare, polyfill `Intl` tidak diperlukan di versi terkini, tetapi data ICU harus ada; flag build `intl` bawaan Hermes sudah mencakup semua locale.

```json
{
  "hermes": {
    "intl": true
  }
}
```

Buat modul konfigurasi dengan rantai fallback dan parser untuk pesan ICU. Mendaftarkan `i18next-icu` adalah yang membuat sintaks `{count, plural, ...}` bekerja alih-alih sufiks `count` milik i18next sendiri.

```typescript
// src/i18n/config.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import ICU from 'i18next-icu';
import en from './locales/en.json';
import id from './locales/id.json';
import ar from './locales/ar.json';

export const SUPPORTED_LOCALES = ['en', 'id', 'ar'] as const;
export type SupportedLocale = (typeof SUPPORTED_LOCALES)[number];

export default function initI18n(locale: SupportedLocale) {
  return i18n
    .use(ICU)
    .use(initReactI18next)
    .init({
      lng: locale,
      fallbackLng: 'en',
      resources: {
        en: { translation: en },
        id: { translation: id },
        ar: { translation: ar },
      },
      interpolation: { escapeValue: false },
      compatibilityJSON: 'v4',
      returnNull: false,
    });
}
```

### Langkah 2: Deteksi dan Simpan Locale Perangkat

Perangkat menyediakan daftar bahasa yang diurutkan berdasarkan preferensi. Cocokkan dengan himpunan yang didukung secara berurutan agar pengguna dengan `['fr-FR', 'id-ID', 'en-US']` mendapat bahasa Indonesia alih-alih fallback Inggris, karena bahasa Prancis tidak didukung. Simpan penimpaan eksplisit pengguna di storage dan biarkan ia selalu menang setelahnya.

```typescript
// src/i18n/detectLocale.ts
import * as RNLocalize from 'react-native-localize';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { SUPPORTED_LOCALES, SupportedLocale } from './config';

const STORAGE_KEY = 'app.language';

function matchSupported(tags: string[]): SupportedLocale | null {
  for (const tag of tags) {
    const base = tag.split('-')[0].toLowerCase();
    const hit = SUPPORTED_LOCALES.find((code) => code === base);
    if (hit) return hit;
  }
  return null;
}

export async function resolveLocale(): Promise<SupportedLocale> {
  const stored = await AsyncStorage.getItem(STORAGE_KEY);
  if (stored && (SUPPORTED_LOCALES as readonly string[]).includes(stored)) {
    return stored as SupportedLocale;
  }
  const deviceTags = RNLocalize.getLocales().map((locale) => locale.languageTag);
  return matchSupported(deviceTags) ?? 'en';
}
```

Panggil `resolveLocale()` sekali saat bootstrap, sebelum render pertama, dan tahan splash screen sampai `initI18n` selesai. Merender layar sebelum katalog dimuat adalah cara pengguna melihat nama key seperti `home.greeting`.

```typescript
// App.tsx
import { useEffect, useState } from 'react';
import * as SplashScreen from 'expo-splash-screen';
import initI18n from './src/i18n/config';
import { resolveLocale } from './src/i18n/detectLocale';

export default function App() {
  const [ready, setReady] = useState(false);

  useEffect(() => {
    SplashScreen.preventAutoHideAsync();
    resolveLocale()
      .then(initI18n)
      .finally(() => {
        setReady(true);
        SplashScreen.hideAsync();
      });
  }, []);

  if (!ready) return null;
  return <RootNavigator />;
}
```

### Langkah 3: Susun Katalog Terjemahan per Fitur

Pisahkan katalog berdasarkan namespace fitur agar penerjemah bisa ditugasi satu irisan dan agar bundle tidak membawa teks marketing untuk layar yang tidak pernah dibuka pengguna. Jaga pohon key yang sama di setiap locale; locale sumber adalah skemanya.

```json
{
  "checkout": {
    "title": "Review your order",
    "pay_button": "Pay {{amount}} now",
    "item_count": "{count, plural, one {# item} other {# items}}",
    "insured_option": "Add insurance for {{price}}",
    "errors": {
      "card_declined": "Your card was declined. Try another payment method."
    }
  }
}
```

Tegakkan skema di CI dengan diff key yang diratakan terhadap locale sumber. Key yang hilang menggagalkan build; key berlebih memberi peringatan agar terjemahan basi tidak memblokir rilis.

```bash
# scripts/check-locales.mjs — compare every locale against en.json
node scripts/check-locales.mjs --source en --fail-on missing
```

```javascript
// scripts/check-locales.mjs (core of the check)
import fs from 'node:fs';

const flatten = (obj, prefix = '') =>
  Object.entries(obj).flatMap(([key, value]) =>
    value && typeof value === 'object'
      ? flatten(value, prefix ? `${prefix}.${key}` : key)
      : [prefix ? `${prefix}.${key}` : key]
  );

const source = flatten(JSON.parse(fs.readFileSync('src/i18n/locales/en.json', 'utf8')));
for (const locale of ['id', 'ar']) {
  const target = flatten(JSON.parse(fs.readFileSync(`src/i18n/locales/${locale}.json`, 'utf8')));
  const missing = source.filter((key) => !target.includes(key));
  if (missing.length) {
    console.error(`${locale}: ${missing.length} missing keys`, missing);
    process.exitCode = 1;
  }
}
```

### Langkah 4: Susun Terjemahan di Komponen

Gunakan hook `useTranslation` dan simpan key di dalam komponen, markup di sekitarnya. Kirim nilai interpolasi sebagai objek alih-alih menyusun kalimat di JavaScript — urutan kata berbeda per bahasa, jadi `{{count}} items in {{cart}}` benar dalam bahasa Inggris dan tetap benar ketika penerjemah menaruh cart di depan.

```tsx
import { View, Text, Pressable } from 'react-native';
import { useTranslation } from 'react-i18next';

export function CheckoutSummary({ count, total, onPay }: Props) {
  const { t } = useTranslation();

  return (
    <View style={styles.card}>
      <Text style={styles.title}>{t('checkout.title')}</Text>
      <Text style={styles.count}>{t('checkout.item_count', { count })}</Text>
      <Pressable style={styles.button} onPress={onPay}>
        <Text style={styles.buttonText} numberOfLines={2}>
          {t('checkout.pay_button', { amount: total })}
        </Text>
      </Pressable>
    </View>
  );
}
```

Untuk string yang sekaligus menjadi label aksesibilitas atau target pengujian, terjemahkan sekali lalu pakai ulang nilainya, agar label yang diucapkan dan label yang terlihat tidak pernah berbeda.

```tsx
const payLabel = t('checkout.pay_button', { amount: total });
return (
  <Pressable accessibilityLabel={payLabel} onPress={onPay}>
    <Text>{payLabel}</Text>
  </Pressable>
);
```

### Langkah 5: Tangani Plural dan Konteks dengan ICU

ICU menangani kategori plural, ordinal, dan pemilihan gender. Tulis satu pesan per bahasa alih-alih bercabang di kode; katalog yang membawa percabangannya. Bungkus key dengan konteks terjemahan agar setiap angka dirender sesuai kaidah bahasanya.

```json
{
  "inbox": {
    "messages": "{count, plural, =0 {No messages} one {# new message} other {# new messages}}",
    "rank": "{position, selectordinal, one {#st} two {#nd} few {#rd} other {#th}} place",
    "invited": "{gender, select, female {She invited you} male {He invited you} other {They invited you}}"
  }
}
```

```tsx
const { t } = useTranslation();

<Text>{t('inbox.messages', { count: unread })}</Text>
<Text>{t('inbox.rank', { position: rank })}</Text>
<Text>{t('inbox.invited', { gender: invitee.gender ?? 'other' })}</Text>
```

Dua aturan mencegah hampir semua bug plural. Pertama, jangan pernah mengirim angka negatif ke pesan plural — ambil `Math.abs()` dan taruh tanda minus di pesan luar jika perlu. Kedua, jangan mencampur interpolasi `count` ke pesan yang juga memakai `select` pada nilai yang sama; beri cabang pesan yang berbeda agar parser ICU tidak harus menyelesaikan seleksi bersarang di formatter yang tidak mendukungnya.

### Langkah 6: Format Tanggal, Angka, Mata Uang, dan Waktu Relatif

Format melalui `Intl` dan kirim tag bahasa aktif, bukan sekadar kode bahasa, ketika Anda membutuhkan kaidah region tertentu. Cache instance formatter di level modul — membuat `Intl.DateTimeFormat` setiap render terbukti mahal pada layar daftar.

```typescript
// src/i18n/formatters.ts
const formatterCache = new Map<string, Intl.DateTimeFormat>();

export function formatDate(value: Date, locale: string): string {
  const key = `${locale}:date`;
  let formatter = formatterCache.get(key);
  if (!formatter) {
    formatter = new Intl.DateTimeFormat(locale, {
      year: 'numeric',
      month: 'short',
      day: 'numeric',
    });
    formatterCache.set(key, formatter);
  }
  return formatter.format(value);
}

export function formatCurrency(minorUnits: number, currency: string, locale: string): string {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
    maximumFractionDigits: 2,
  }).format(minorUnits / 100);
}
```

Waktu relatif adalah API terpisah dan biasanya pilihan yang tepat untuk activity feed serta timestamp.

```typescript
const rtf = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' });
const minutesAgo = Math.round((sentAt.getTime() - Date.now()) / 60000);
const label = rtf.format(minutesAgo, 'minute');
```

Simpan uang sebagai satuan minor integer di database dan format di tepi. Simbol mata uang, pemisah, bahkan posisi tanda minus adalah data locale, bukan logika aplikasi.

### Langkah 7: Aktifkan Layout RTL dan Teks BiDi

React Native mencerminkan layout secara otomatis saat aplikasi berada di locale kanan-ke-kiri, tetapi hanya jika style Anda memakai properti logis. Ganti `marginLeft`/`marginRight` dengan `marginStart`/`marginEnd`, `paddingLeft`/`paddingRight` dengan `paddingStart`/`paddingEnd`, dan `left`/`right` absolut dengan `start`/`end`. Lalu kendalikan flag RTL dari locale yang terselesaikan.

```typescript
// src/i18n/applyDirection.ts
import { I18nManager } from 'react-native';

const RTL_LOCALES = new Set(['ar', 'he', 'fa', 'ur']);

export function applyDirection(locale: string): boolean {
  const shouldBeRTL = RTL_LOCALES.has(locale.split('-')[0]);
  if (I18nManager.isRTL !== shouldBeRTL) {
    I18nManager.forceRTL(shouldBeRTL);
    I18nManager.allowRTL(true);
    // The native tree only re-mirrors after a reload.
    return true;
  }
  return false;
}
```

Mengubah arah membutuhkan reload native — React Native tidak mencerminkan ulang pohon yang sudah terpasang. Minta pengguna mengonfirmasi lalu panggil `RNRestart.Restart()` (bare) atau `Updates.reloadAsync()` (Expo) setelah menyimpan pilihan.

```tsx
const { t, i18n } = useTranslation();

async function changeLanguage(next: SupportedLocale) {
  await AsyncStorage.setItem('app.language', next);
  if (applyDirection(next)) {
    await Updates.reloadAsync();
    return;
  }
  await i18n.changeLanguage(next);
}
```

Bungkus konten campur-arah — nama merek Latin di dalam kalimat Arab, nomor telepon, URL — dengan isolate arah agar paragraf tidak mengurutkan ulang di sekitarnya. React Native tidak mengekspos karakter isolate Unicode lewat komponen, jadi sisipkan di sekitar nilai yang diinterpolasi.

```tsx
const isolate = (text: string) => `\u2068${text}\u2069`; // FSI ... PDI

<Text>{t('order.assigned_to', { name: isolate(courierName) })}</Text>
```

Setel `writingDirection: 'rtl'` secara eksplisit hanya pada teks yang harus tetap rata kanan terlepas dari arah aplikasi, seperti kolom kata sandi atau input nomor telepon, dan jangan pernah mencerminkan ikon yang menyampaikan makna (tombol play, tanda centang) — hanya chrome berarah seperti panah kembali.

### Langkah 8: Ganti Bahasa saat Runtime Tanpa Membebani Bundle

Untuk bahasa yang dimuat malas, tambahkan bundle resource sesuai permintaan alih-alih mengirim semua katalog di bundle awal. Ini menjaga biaya startup tetap datar seiring bertambahnya jumlah bahasa dan memungkinkan katalog yang diperbaiki diambil dari CDN Anda.

```typescript
export async function addLocaleBundle(locale: SupportedLocale) {
  if (i18n.hasResourceBundle(locale, 'translation')) return;
  const response = await fetch(`${CDN_BASE}/locales/${locale}.json`);
  if (!response.ok) throw new Error(`Catalog ${locale} unavailable`);
  i18n.addResourceBundle(locale, 'translation', await response.json(), true, true);
  await AsyncStorage.setItem(CACHE_KEY(locale), JSON.stringify(await response.json()));
}
```

Urutkan langkahnya agar UI tidak pernah merender katalog yang setengah dimuat: ambil bundle, tambahkan ke runtime, lalu panggil `i18n.changeLanguage(locale)`. Simpan bundle locale sebelumnya di memori selama transisi agar kegagalan fetch membiarkan aplikasi pada bahasa yang bekerja alih-alih jatuh ke bahasa Inggris di tengah sesi.

### Langkah 9: Uji Locale dan Tangkap Key yang Hilang

Dua pemeriksaan otomatis menangkap sebagian besar regresi lokalisasi sebelum perangkat terlibat. Pertama, pastikan setiap locale merender tanpa fallback ke key: jalankan komponen di setiap locale dan periksa teks yang dirender tidak sesuai pola key. Kedua, jalankan pseudo-locale di development di mana setiap string dibungkus tanda kurung siku dan diperpanjang 40%, yang membuat pemotongan dan overflow layout terlihat.

```typescript
// src/i18n/__tests__/catalogs.test.ts
import en from '../locales/en.json';
import id from '../locales/id.json';
import ar from '../locales/ar.json';

const flatten = (obj: Record<string, unknown>, prefix = ''): string[] =>
  Object.entries(obj).flatMap(([key, value]) =>
    value && typeof value === 'object'
      ? flatten(value as Record<string, unknown>, prefix ? `${prefix}.${key}` : key)
      : [prefix ? `${prefix}.${key}` : key]
  );

test.each([
  ['id', id],
  ['ar', ar],
])('%s has every key from the source catalog', (_name, catalog) => {
  const sourceKeys = flatten(en as Record<string, unknown>);
  const localeKeys = new Set(flatten(catalog as Record<string, unknown>));
  expect(sourceKeys.filter((key) => !localeKeys.has(key))).toEqual([]);
});
```

Untuk pemeriksaan layout, jalankan aplikasi sekali per rilis di emulator dengan locale RTL dan pseudo-locale diaktifkan di balik flag developer, lalu ambil tangkapan layar pada layar yang berat navigasi: tab bar, header dengan judul panjang, dan tombol apa pun yang labelnya dirancang dengan lebar tetap.

```typescript
// src/i18n/pseudoLocale.ts — development only
export function pseudo(english: Record<string, unknown>): Record<string, unknown> {
  const out: Record<string, unknown> = {};
  for (const [key, value] of Object.entries(english)) {
    if (typeof value === 'string') {
      out[key] = `[${value.replace(/[aeiou]/gi, (v) => 'ë')}..........]`;
    } else if (value && typeof value === 'object') {
      out[key] = pseudo(value as Record<string, unknown>);
    }
  }
  return out;
}
```

Hubungkan katalog pseudo ke `resources` hanya ketika `__DEV__` bernilai true dan `LANGUAGE === 'pseudo'`, agar bundle produksi tidak pernah membawa string yang digelembungkan.
