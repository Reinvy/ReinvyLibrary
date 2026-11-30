---
title: "Flutter Deep Linking and Universal Links"
description: "Implement production-grade deep links in Flutter with go_router, Android App Links, and iOS Universal Links, covering route guards, cold-start redirects, deferred links, and end-to-end verification."
category: "mobile"
technology: "flutter"
difficulty: "intermediate"
type: "tutorial"
locale: "en"
---

# Flutter Deep Linking and Universal Links

## Summary

This tutorial walks through implementing deep links in a Flutter application that work on both Android and iOS. You will wire `go_router` into the platform layer, declare Android App Links and iOS Universal Links with the correct association files, protect routes behind authentication without losing the user's original destination, and verify the whole flow from the command line and from a real device.

The end result is a link such as `https://app.example.com/orders/4821?ref=email` that opens the installed app directly on the order detail screen — even on a cold start, and even when the user has to sign in first.

## Target Audience

- Flutter developers who already ship at least one production app and now need links to work.
- Mobile engineers adding marketing, referral, or notification-triggered navigation to an existing app.
- Backend-leaning developers who need to understand the association-file handshake between a website and a mobile app.

## Prerequisites

- Flutter 3.16 or newer installed, with a working Android emulator or device and an iOS simulator or device.
- Comfort with `Navigator`, named routes, and widget lifecycle basics.
- A `go_router` dependency in `pubspec.yaml` (this tutorial uses version 14 or later).
- A domain you control over HTTPS, with the ability to serve files from `/.well-known/`.
- Access to your Android signing keystore and your Apple Developer team identifier.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain the difference between custom URL schemes, Android App Links, and iOS Universal Links.
- Publish the `assetlinks.json` and `apple-app-site-association` association files correctly.
- Route incoming links through `go_router` with a stable URL schema.
- Preserve the intended destination across a login flow using redirect state.
- Handle both cold starts and warm starts without duplicating navigation.
- Verify link behavior with `adb`, `simctl`, and the Flutter integration test harness.

## Context and Motivation

A deep link is the contract between something outside your app — an email, an SMS, a QR code, a push notification, a search result — and a specific screen inside it. When that contract breaks, the failure is invisible to the team and expensive for the user: the link opens a browser instead of the app, the app opens on the home screen and drops the destination, or the user lands on a "session expired" wall with no way back to what they tapped.

Custom URL schemes (`myapp://orders/4821`) are easy to register and easy to hijack: any other app can claim the same scheme, and on iOS the system may pick an arbitrary claimant. App Links and Universal Links were introduced to solve exactly that problem by binding the scheme to a domain you own, verified by a file on that domain's HTTPS server.

The practical consequence is that deep linking is only ten percent Dart. The other ninety percent is association files, signing configuration, entitlements, and route design that survives the app growing past four screens. This tutorial treats those parts as the main event, because that is where production bugs actually come from.

## Core Content

### The Full Path of a Link

Every deep link traverses the same five stages, and understanding them makes debugging far faster than guessing.

```text
1. Trigger      Email / SMS / QR / push / browser tap
2. OS resolve   Android resolves intent → App Links check; iOS checks AASA → Universal Link
3. App launch   Cold start (process created) or warm start (activity resumed)
4. Framework    Flutter engine receives the initial route or the push notification
5. App route    go_router parses the URI → guard → screen
```

A break at stage 2 looks like "the link opens the browser". A break at stage 3 or 4 looks like "the app opens but ignores the link". A break at stage 5 looks like "the app opens the right screen but with the wrong data". Knowing which stage failed determines whether you debug the manifest, the routing table, or the API.

### Anatomy of a Deep Link

Treat every link as having four independent parts, because each is validated in a different place.

```text
https://app.example.com/orders/4821?ref=email#timeline
└──┬───┘└─────┬────────┘└────┬────┘└────┬────┘└───┬────┘
 scheme     host           path      query    fragment
```

- **Scheme and host** must match the domain declared in the association files. A link from `www.example.com` will not open an app that only claims `app.example.com`.
- **Path** should map to a route pattern, not to a screen implementation detail. `/orders/4821` ages better than `/orderDetailV2/4821`.
- **Query parameters** carry attribution and behavior flags (`ref=email`, `utm_source`) that the app may forward to analytics but must never depend on for correctness.
- **Fragment** is the least reliable part. Some Android intent filters strip it before the app sees it, so never put required identifiers there.

### App Links, Universal Links, and Custom Schemes

| Mechanism | Example | Verified | Survives app install? | Best use |
|---|---|---|---|---|
| Custom scheme | `myapp://orders/4821` | No | No | Internal navigation, debug builds |
| Android App Link | `https://app.example.com/orders/4821` | Yes, `assetlinks.json` | Yes | Public links, marketing |
| iOS Universal Link | `https://app.example.com/orders/4821` | Yes, AASA file | Yes | Public links, marketing |

The important operational difference is what happens when the app is not installed. A Universal Link or App Link falls back to the website, which can show the content and prompt the user to install — that is why the website route should exist even if it is a stub. A custom scheme simply fails with an OS error and gives you no fallback at all.

Use a custom scheme in debug builds to iterate quickly without redeploying association files, and ship App Links and Universal Links in release builds.

### Designing a URL Schema Before Writing Routes

The routing table is cheap to change early and expensive to change after links are in the wild, because published links are permanent. Design the schema first with three constraints in mind:

- **Resource-oriented paths.** `/orders/4821`, `/products/sku-99`, `/invites/abc123`. A user looking at the URL can predict the screen.
- **Versionable prefixes.** Reserve `/v1/` thinking even if you never ship it; if you must break a path, add a new one and keep redirecting the old path server-side.
- **No screen names.** `/settings/notifications` is stable; `/notificationSettingsScreen` leaks your widget tree into a public contract.

Keep the scheme flat enough that a single `GoRouter` file can describe it. If the table needs more than roughly forty entries, that is usually a sign the app should compose sub-routers per feature area rather than expanding one list.

### Guards Without Losing the Destination

The most common deep link bug in real apps is the authentication wall. The user taps a link to an order, the app is signed out, the login screen appears, and after signing in the user lands on the home feed. The link is lost.

The fix is to make the redirect return a *return-to* value rather than a boolean. `go_router`'s `redirect` callback receives the requested `GoRouterState`, so you can carry the original location into the login route as a query parameter and consume it once authentication completes.

Two rules keep this safe:

- Only accept relative paths as the return target. Blindly navigating to an attacker-supplied absolute URL turns your app into an open redirect.
- Clear the return target after a single use so a re-render does not bounce the user back into the flow.

### Cold Start vs Warm Start

Flutter exposes initial links and subsequent links through different channels, and mixing them up causes double navigation — the app opens the deep link screen twice, or worse, opens the home screen on top of it.

- **Cold start** means the process did not exist. The OS delivers the link, Flutter surfaces it as the initial route before the first frame.
- **Warm start** means the app is already in memory. The OS delivers a new intent or URL to the running process, and Flutter delivers it as a stream event.

In `go_router`, cold starts are handled by the router reading the platform's initial location; warm starts arrive through `WidgetsBindingObserver` callbacks, most notably `didPushRouteInformation`. Handle them in one place so both paths converge on a single `router.go` call, and guard against re-entrancy with a flag so a replayed intent does not navigate twice.

### Deferred Links and the Install Gap

A link sent to a phone without the app installed has to survive the install. The chain looks like this:

```text
Tap link → website → store listing → install → first launch → restore intended destination
```

Apple and Google both restrict what can be carried across that gap, so most teams either accept a best-effort match (referrer on Android, clipboard or user-selected continuation on iOS) or adopt a deferred deep link service. Whichever route you choose, implement it as a first-launch check that produces a *pending route string*, then route to it after onboarding. Keeping it as a plain string keeps the deferred mechanism swappable.

## Code Examples

### Configure Android App Links

The intent filter must include `autoVerify` so Android checks `assetlinks.json` at install time instead of asking the user to pick an app.

```xml
<!-- android/app/src/main/AndroidManifest.xml -->
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:launchMode="singleTop">

    <!-- Public links -->
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" />
        <data android:host="app.example.com" />
        <data android:pathPrefix="/orders" />
        <data android:pathPrefix="/products" />
        <data android:pathPrefix="/invites" />
    </intent-filter>

    <!-- Debug-only custom scheme for fast iteration -->
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="exampleapp" android:host="open" />
    </intent-filter>
</activity>
```

`launchMode="singleTop"` matters here: without it, a warm start can create a second copy of `MainActivity` and you will see duplicated navigation.

The corresponding association file must be served at `https://app.example.com/.well-known/assetlinks.json` with content type `application/json` and no redirects.

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.app",
      "sha256_cert_fingerprints": [
        "AA:BB:CC:DD:EE:FF:00:11:22:33:44:55:66:77:88:99:AA:BB:CC:DD:EE:FF:00:11:22:33:44:55:66:77:88:99"
      ]
    }
  }
]
```

Include the fingerprint of every signing key that ships builds — the upload key *and* the Play App Signing key. A missing Play fingerprint is the single most frequent reason App Links verify in debug and fail in production.

### Configure iOS Universal Links

Two files are required: the associated-domains entitlement and the AASA file on the domain.

```text
# ios/Runner/Runner.entitlements
com.apple.developer.associated-domains
    applinks:app.example.com
```

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["ABCDE12345.com.example.app"],
        "components": [
          { "/": "/orders/*", "comment": "Order detail" },
          { "/": "/products/*", "comment": "Product detail" },
          { "/": "/invites/*", "comment": "Invite acceptance" },
          { "/": "/", "exclude": true, "comment": "Home page stays on web" }
        ]
      }
    ]
  }
}
```

Serve the AASA file at `https://app.example.com/.well-known/apple-app-site-association` with content type `application/json` and no `.json` extension. Unlike Android, iOS caches this file aggressively — after changing it, delete the app from the device and reinstall, or the old rules will keep applying for hours.

### Define Routes with go_router

The router is the single place where link strings become screens.

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

final router = GoRouter(
  initialLocation: '/',
  redirect: (context, state) {
    final session = SessionScope.of(context);
    final loggingIn = state.matchedLocation == '/login';
    final target = state.uri.toString();

    if (!session.isAuthenticated && !loggingIn && _isProtected(target)) {
      // Preserve the destination, but only as a relative path.
      final returnTo = Uri.encodeComponent(
        state.uri.path + (state.uri.hasQuery ? '?${state.uri.query}' : ''),
      );
      return '/login?returnTo=$returnTo';
    }

    if (session.isAuthenticated && loggingIn) {
      return _safeReturnTo(state);
    }

    return null;
  },
  routes: [
    GoRoute(path: '/', builder: (_, __) => const HomeScreen()),
    GoRoute(path: '/login', builder: (context, state) => LoginScreen(
      returnTo: state.uri.queryParameters['returnTo'],
    )),
    GoRoute(
      path: '/orders/:id',
      builder: (context, state) => OrderDetailScreen(
        orderId: state.pathParameters['id']!,
        referral: state.uri.queryParameters['ref'],
      ),
    ),
    GoRoute(
      path: '/products/:sku',
      builder: (context, state) => ProductScreen(sku: state.pathParameters['sku']!),
    ),
  ],
);

bool _isProtected(String location) =>
    location.startsWith('/orders') || location.startsWith('/invites');

String _safeReturnTo(GoRouterState state) {
  final raw = state.uri.queryParameters['returnTo'];
  if (raw == null || raw.isEmpty) return '/';
  // Reject absolute URLs and protocol-relative paths to avoid open redirects.
  if (raw.startsWith('http') || raw.startsWith('//')) return '/';
  return raw.startsWith('/') ? raw : '/$raw';
}
```

`_safeReturnTo` is the security boundary. Without it, `?returnTo=https://evil.example` becomes a redirect primitive that phishing campaigns can use against your own users.

### Handle Cold Start and Warm Start in One Place

Rather than spreading navigation calls across `initState` hooks, funnel every incoming link through a single listener.

```dart
class DeepLinkHandler extends StatefulWidget {
  const DeepLinkHandler({super.key, required this.router, required this.child});

  final GoRouter router;
  final Widget child;

  @override
  State<DeepLinkHandler> createState() => _DeepLinkHandlerState();
}

class _DeepLinkHandlerState extends State<DeepLinkHandler>
    with WidgetsBindingObserver {
  String? _lastHandled;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
  }

  @override
  void didPushRouteInformation(RouteInformation routeInformation) {
    final location = routeInformation.uri.toString();
    if (location == _lastHandled) return; // Re-entrancy guard
    _lastHandled = location;
    widget.router.go(location);
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => widget.child;
}
```

The `_lastHandled` guard is not defensive padding. Android re-delivers intents on configuration changes and iOS can deliver the same URL twice when a scene reconnects, so duplicated navigation is the default behavior, not an edge case.

### Verify the Links from the Command Line

Never trust a manual tap in the browser as your only test. Drive the platform directly.

```bash
# Android: confirm the domain verified successfully
adb shell pm get-app-links com.example.app

# Android: simulate a link that resolves to your host
adb shell am start -a android.intent.action.VIEW \
  -d "https://app.example.com/orders/4821?ref=test" com.example.app

# Android: debug-mode custom scheme for fast routing iteration
adb shell am start -a android.intent.action.VIEW \
  -d "exampleapp://open/orders/4821"

# iOS: open a Universal Link from the simulator
xcrun simctl openurl booted "https://app.example.com/orders/4821?ref=test"
```

`pm get-app-links` prints a verification state per domain. `verified` is the only acceptable value in a release build; `none` or `legacy_failure` means the fingerprint or the file serving is wrong, and no amount of Dart debugging will help until it is fixed.

## Key Insights

- Deep linking is a domain-ownership problem, not a navigation problem. If the association files are wrong, the routing code is irrelevant.
- Serve association files from the exact hostname you link to. Redirects from `www` to apex, or from `http` to `https`, are not followed during verification.
- Keep a debug-only custom scheme. It decouples route development from deployment of association files and lets you iterate in seconds rather than reinstalls.
- Carry the destination through authentication as a relative path only, and validate it against an allowlist. Treat `returnTo` as untrusted input.
- Guard against duplicate navigation explicitly. Warm-start intents can repeat, and the resulting double navigation is intermittent and hard to reproduce.
- Expect different fallback behavior per platform. Unverified App Links open the browser; unverified Universal Links may still be offered to the user or silently open Safari.
- Association files are cached by the OS. After an edit, uninstall and reinstall the app before concluding the change did not work, and clear any CDN cache in front of `.well-known`.
- Log the resolved route and the triggering URL together during development. When a user reports "the link didn't work", that single log line tells you which of the five stages failed.

## Next Steps

- Add attribution plumbing so `ref` and `utm_*` parameters reach your analytics pipeline without leaking into route handling.
- Build a deferred deep link flow for the install gap, and test it against a store build rather than a debug build.
- Extend the same routing table to handle push notification payloads so notifications and links converge on one navigation entry point.
- Read the Flutter localization guide before shipping links with locale prefixes, since `/en/orders/1` and `/orders/1` need consistent handling in the redirect layer.
- For a wider roadmap that places deep linking alongside release engineering, offline support, and observability, see the Flutter production engineering syllabus.

## Conclusion

Deep links work when four things are true at once: the domain serves valid association files, the app declares the matching intent filters and entitlements, the router maps stable paths to screens, and authentication preserves the destination. Each of those lives in a different layer, which is why link bugs are so often misdiagnosed.

Build the flow in this order — association files first, verified on a device with `pm get-app-links` and `simctl openurl`, then routing, then guards. When the verification state is `verified` and the router logs a single navigation per tap, the rest of the behavior follows predictably.
