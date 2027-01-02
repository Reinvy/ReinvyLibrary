---
title: "React Native Internationalization and Localization Guide"
description: "A practical guide to internationalizing React Native apps — locale detection, i18next architecture, ICU plurals, RTL layout and BiDi text, Intl formatting, runtime language switching, and translation testing."
category: "frontend"
technology: "react-native"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# React Native Internationalization and Localization Guide

## Introduction

Internationalization is the one feature every React Native app needs and almost none plan for. Strings get hardcoded during the first sprint, an expansion into a second market arrives six months later, and what should be a translation project turns into a refactor of every screen. React Native adds its own complications on top of the usual ones: the JavaScript bundle ships its strings separately from the native binary, the runtime is Hermes rather than a full browser, layout runs through Yoga rather than the CSS engine, and the device holds two notions of language (the device locale and the per-app preference the user can override in system settings).

This guide covers the whole path: setting up an i18n runtime that loads fast and falls back predictably, detecting and persisting the user's locale, structuring translation keys so translators can work without reading your code, handling plural and gender rules with ICU MessageFormat, formatting dates and currency with the built-in `Intl` API, mirroring layout for right-to-left languages such as Arabic and Hebrew, switching languages at runtime without an app restart, and testing the locales that break layouts. The emphasis is on patterns that survive growth — adding a fifth language should be a data change, not a code change.

## Best Practices

### 1. Treat Translation as a Data Layer, Not Inline Strings

Every user-visible string should come from a resource catalog keyed by meaning, not embedded in JSX. This is not just cosmetic: it lets you ship new language packs over the air without an app store review, audit untranslated strings with a script, and hand translators a JSON file instead of a repository. The rule of thumb is that a screen should never contain a literal sentence — only keys, formatted values, and layout.

### 2. Detect Locale From the Device, Then Let the User Override

Read the device locale list as the default, but persist an explicit user choice that wins over the device setting forever. Users change their app language for reasons unrelated to the device language — a bilingual household, a language learner, a work phone. If the preference is cleared, fall back to the device list in order and then to a hardcoded default. Never infer the language from the store region of a build: an `en-US` device belongs to a user who may read Spanish.

### 3. Use ICU Message Format for Plurals and Gender

`count === 1 ? 'item' : 'items'` is wrong in Polish, Russian, Arabic, and about a hundred other languages because they have more plural categories than two (Arabic has six). ICU MessageFormat encodes the CLDR plural rules `Intl.PluralRules` provides, so `{count, plural, one {...} few {...} many {...} other {...}}` is resolved by the runtime against the active locale. Never concatenate a number into a translated sentence as a raw string.

### 4. Keep Keys Semantic and Hierarchical

`common.save_button` tells a translator exactly what the string does; `text_042` tells them nothing and `save` collides with a navigation title. Group keys by feature and screen, keep the English source string as the value of the `en` catalog, and keep the same nesting shape across every locale file so missing keys surface as a diff rather than a runtime crash.

### 5. Design Every Screen for Text Expansion and RTL

German runs roughly 30% longer than English, Finnish up to 50% for short labels, and Portuguese grows past the length of a tab bar item. Budget the layout for expansion: never fix a `width` on text containers, let number of lines grow, and use `flexShrink` on the label inside buttons rather than an ellipsis that hides meaning. For right-to-left languages, use logical layout properties (`marginStart`, `start`, `paddingEnd`) everywhere instead of `marginLeft`/`left`, so a single `I18nManager.forceRTL` flag mirrors the whole app.

### 6. Format Dates, Numbers, and Currency with the Intl API

Let the runtime format, never the template string. `new Intl.DateTimeFormat(locale, options)` and `new Intl.NumberFormat(locale, { style: 'currency', currency })` know that `1.234,56 €` is German, that `1,234.56` is American, and that the Japanese order is year-month-day. A hardcoded `MM/DD/YYYY` pattern is a bug report waiting for the first international launch. Hermes ships `Intl` since React Native 0.70, so this works without a polyfill on modern versions.

### 7. Ship Translations Through the Same Pipeline as Code

Translation catalogs belong in version control next to the code that uses them. Extract keys in CI, fail the build when a locale is missing a key that exists in the source locale, and review translation files like any other PR. Catalogs are also a natural over-the-air payload: they are small JSON documents, so a corrected translation can ship without a new binary. Loading them from a bundled file on first launch and from an update endpoint afterwards keeps the first launch working offline.

### 8. Test the Locales That Break Layouts

English tests catch English bugs. Every release should render at least one pseudo-locale (inflated strings with accents) and one right-to-left locale in the emulator, and every string test should assert on a key or an accessible label rather than an English sentence. Automated snapshot tests that assert on English text fail for the wrong reason the moment a translator edits a comma.

## Implementation Steps

### Step 1: Install and Configure the i18n Foundation

The stack that works across Expo and bare React Native is `i18next` for the runtime, `react-i18next` for the hooks, and `react-native-localize` (or `expo-localization`) for the device locale list. The runtime handles interpolation, pluralization, fallback chains, and namespaces; the adapter handles the native locale.

```bash
# Bare React Native
npm install i18next react-i18next react-native-localize
# Expo managed workflow
npx expo install expo-localization

# Both: native Intl support is built into Hermes on RN 0.70+
npx react-native info | grep -i hermes
```

Configure Hermes to keep full `Intl` in release builds. In a bare project, the `Intl` polyfill is not required on current versions, but the ICU data must be present; the default Hermes `intl` build flag covers every locale.

```json
{
  "hermes": {
    "intl": true
  }
}
```

Create the configuration module with the fallback chain and the parser for ICU messages. Registering `i18next-icu` is what makes `{count, plural, ...}` syntax work instead of i18next's own `count` suffixes.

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

### Step 2: Detect and Persist the Device Locale

The device exposes a ranked list of preferred languages. Match it against the supported set in order so a user with `['fr-FR', 'id-ID', 'en-US']` gets Indonesian rather than the English fallback, because French is not supported. Persist the user's explicit override in storage and let it win forever after.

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

Call `resolveLocale()` once during bootstrap, before the first render, and hold the splash screen until `initI18n` has resolved. Rendering a screen before the catalog loads is how users see key names such as `home.greeting`.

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

### Step 3: Organize Translation Catalogs by Feature

Split catalogs by feature namespace so translators can be assigned a slice and so the bundle does not carry marketing copy for a screen the user never opens. Keep the same key tree in every locale; the source locale is the schema.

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

Enforce the schema in CI with a flat-key diff against the source locale. Missing keys fail the build; extra keys warn so a stale translation does not block a release.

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

### Step 4: Compose Translations in Components

Use the `useTranslation` hook and keep the key inside the component, the markup around it. Pass interpolation values as an object rather than building the sentence in JavaScript — the word order differs by language, so `{{count}} items in {{cart}}` is correct in English and still correct when a translator puts the cart first.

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

For strings that are also accessibility labels or test targets, translate once and reuse the value, so the spoken label and the visible label never drift apart.

```tsx
const payLabel = t('checkout.pay_button', { amount: total });
return (
  <Pressable accessibilityLabel={payLabel} onPress={onPay}>
    <Text>{payLabel}</Text>
  </Pressable>
);
```

### Step 5: Handle Plurals and Context with ICU

ICU handles plural categories, ordinals, and gender selection. Write one message per language instead of branching in code; the catalog carries the branching. Wrap the key in a translation context so each number renders natively.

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

Two rules avoid nearly every plural bug. First, never pass a negative count to a plural message — take `Math.abs()` and put the minus sign in an outer message if needed. Second, never mix `count` interpolation into a message that also uses `select` on the same value; give the branches distinct messages so the ICU parser does not have to resolve a nested selection in a formatter that does not support it.

### Step 6: Format Dates, Numbers, Currency, and Relative Time

Format through `Intl` and pass the active language tag, not the bare language code, when you need a specific region's conventions. Cache formatter instances at module scope — constructing an `Intl.DateTimeFormat` on every render is measurably expensive on a list screen.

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

Relative time is a separate API and is usually the right choice for activity feeds and timestamps.

```typescript
const rtf = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' });
const minutesAgo = Math.round((sentAt.getTime() - Date.now()) / 60000);
const label = rtf.format(minutesAgo, 'minute');
```

Store money as integer minor units in the database and format at the edge. Currency symbols, separators, and even the position of the minus sign are locale data, not application logic.

### Step 7: Enable RTL Layout and BiDi Text

React Native mirrors layouts automatically when the app is in a right-to-left locale, but only if your styles use logical properties. Replace `marginLeft`/`marginRight` with `marginStart`/`marginEnd`, `paddingLeft`/`paddingRight` with `paddingStart`/`paddingEnd`, and absolute `left`/`right` with `start`/`end`. Then drive the RTL flag from the resolved locale.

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

Changing direction requires a native reload — React Native does not re-mirror an already-mounted tree. Prompt the user and call `RNRestart.Restart()` (bare) or `Updates.reloadAsync()` (Expo) after persisting the choice.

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

Wrap mixed-direction content — a Latin brand name inside an Arabic sentence, a phone number, a URL — with a directional isolate so the paragraph does not reorder around it. React Native does not expose the Unicode isolate characters through a component, so insert them around the interpolated value.

```tsx
const isolate = (text: string) => `\u2068${text}\u2069`; // FSI ... PDI

<Text>{t('order.assigned_to', { name: isolate(courierName) })}</Text>
```

Set `writingDirection: 'rtl'` explicitly only on text that must stay right-aligned regardless of app direction, such as a password field or a phone number input, and never mirror icons that communicate meaning (a play button, a checkmark) — only directional chrome such as back arrows.

### Step 8: Switch Languages at Runtime Without Hammering the Bundle

For languages loaded lazily, add the resource bundle on demand instead of shipping every catalog in the initial bundle. This keeps the startup cost flat as the language count grows and lets a corrected catalog be fetched from your CDN.

```typescript
export async function addLocaleBundle(locale: SupportedLocale) {
  if (i18n.hasResourceBundle(locale, 'translation')) return;
  const response = await fetch(`${CDN_BASE}/locales/${locale}.json`);
  if (!response.ok) throw new Error(`Catalog ${locale} unavailable`);
  i18n.addResourceBundle(locale, 'translation', await response.json(), true, true);
  await AsyncStorage.setItem(CACHE_KEY(locale), JSON.stringify(await response.json()));
}
```

Order the steps so the UI never renders a half-loaded catalog: fetch the bundle, add it to the runtime, then call `i18n.changeLanguage(locale)`. Keep the previous locale's bundle in memory for the duration of the transition so a failed fetch leaves the app on a working language instead of falling back to English mid-session.

### Step 9: Test Locales and Catch Missing Keys

Two automated checks catch most localization regressions before a device is involved. First, assert that every locale renders without falling back to a key: run the component under each locale and assert on the rendered text not matching the key pattern. Second, run a pseudo-locale in development where every string is wrapped in brackets and lengthened by 40%, which makes truncation and layout overflow visible.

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

For layout checks, run the app once per release in the emulator with an RTL locale and the pseudo-locale enabled behind a developer flag, and take screenshots of the navigation-heavy screens: tab bars, headers with long titles, and any button whose label was designed at a fixed width.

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

Wire the pseudo catalog into `resources` only when `__DEV__` is true and `LANGUAGE === 'pseudo'`, so production bundles never carry the inflated strings.
