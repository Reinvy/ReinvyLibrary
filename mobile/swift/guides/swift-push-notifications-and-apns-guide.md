---
title: "Swift Push Notifications and APNs Engineering Guide"
description: "A production guide to remote notifications on iOS: token-based APNs authentication, device token lifecycle and rotation, provisional authorization, actionable categories and deep links, notification service extensions for rich media, silent push as a cache hint, payload contracts, and delivery observability."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Swift Push Notifications and APNs Engineering Guide

## Introduction

Push notifications are the part of an iOS app that most teams ship last and hardest to change afterwards. The client code is short — a permission request, a registration call, a delegate method — but the surrounding system is not. A device token is a rotating credential issued by Apple, the payload schema is a contract shared with a backend you may not own, and every behavioural decision (what wakes the app, what shows a banner, what survives Focus modes) is encoded in headers and payload keys rather than in Swift.

The result is a feature that works in a demo and fails in production in ways that are invisible in a simulator: tokens that stop matching after a restore, notifications that arrive but never render, silent pushes that silently do nothing because the payload exceeded 4 KB, or actions that open the app but land on an empty screen.

This guide treats notifications as infrastructure. It covers the token lifecycle, the authorization model, payload design, the server contract, extensions, testing, and the metrics you need to tell a broken pipeline from a quiet user. It assumes an app already shipping on iOS 16 or newer and a backend that speaks HTTP/2 to APNs.

The reference architecture this guide builds toward:

```text
Backend ──HTTP/2 + JWT──► APNs ──┬── alert payload ──► Notification Service Extension ──► banner/UI
                                 └── background payload (content-available) ──► app, throttled

Device ──token──► Backend (upsert, version, prune on 410)
Device ──open/action event──► Analytics (only reliable delivery signal)
```

## Best Practices

### 1. Treat the Device Token as Rotating Credentials, Not a User ID

A device token identifies one app installation on one device, in one environment. It changes after a device restore, an app reinstall, an OS migration, and sometimes without any user action at all. Storing it as a column on the user row and calling it done guarantees that some fraction of your users silently stop receiving anything.

Store tokens in their own table keyed by `(token, topic, environment)` with a `last_seen_at` timestamp, and re-upload on every cold launch. A token is valid until APNs returns `410 Unregistered` for it — that is the only authoritative signal, so your delivery worker must handle it as a normal branch, not an exception.

### 2. Register Categories and Actions Before Your First Notification

Notification categories are registered with `setNotificationCategories(_:)` and take effect for notifications that arrive *after* registration. If the registration happens after a network fetch or inside an onboarding flow, the first notification a user taps will render without its action buttons, and the tap will be decoded as a plain default action.

Register synchronously in `application(_:didFinishLaunchingWithOptions:)`, before any async work. Categories are cheap: a static set of identifiers and titles, no network, no disk.

### 3. Gate Permission Requests on Context, Not on Launch

The system prompt can only be shown once. A user who taps "Don't Allow" while dismissing an unrelated onboarding screen has removed the channel permanently as far as your app is concerned — you cannot re-prompt, only send them to Settings and hope.

Ask at the moment the value is obvious: after the user favourites an item, subscribes to a thread, or confirms an order. Use `UNAuthorizationOptions.provisional` when you want a quiet trial (`provisional` delivers to the Notification Center without a prompt and upgrades to a full prompt the first time the user interacts), and read back `notificationSettings()` before assuming a channel exists.

### 4. Choose the Right Push Type for the Job

`apns-push-type` is not optional on current APNs and the wrong value fails delivery outright. Alert notifications use `alert` and need `apns-priority: 10`; background sync uses `background` and needs `apns-priority: 5`. Using `alert` priority 10 for a cache warm-up burns the user's battery and can be rate-limited, while using `background` for something the user must see produces nothing visible at all.

Pick the type from the user-facing intent, then let the payload follow. A message from a colleague is `alert`. "Your inbox changed, fetch when convenient" is `background`. Live Activity updates are `liveactivity` and use ActivityKit, not the alert path.

### 5. Keep Alert Payloads Small, Stable, and Free of Sensitive Data

A regular remote notification payload is capped at 4 KB. Exceeding it does not truncate gracefully — APNs rejects the request. Long copy, base64 thumbnails, and serialized objects are the usual causes.

The payload is also readable by anyone with the device and often previewed on the lock screen. Never put access tokens, full addresses, or health details in `aps.alert`. Send an identifier and a short display string; let the app (or the service extension) fetch the sensitive part over an authenticated channel.

Finally, version the contract. Add a `schema_version` key and keep unknown keys tolerated by the client, so the backend can roll out a new field without coordinating an app release.

### 6. Use the Notification Service Extension for Media, Not for Business Logic

`mutable-content: 1` routes an alert through your `UNNotificationServiceExtension`, which gives you roughly 30 seconds to mutate the content — typically to download and attach an image. That is the only sanctioned use.

Teams push further: syncing a local database, marking messages read, running analytics. This is fragile. The extension is a separate process with a strict time budget, launched only when a notification arrives, and if it exceeds its budget the system calls `serviceExtensionTimeWillExpire()` and delivers whatever you had. Keep it idempotent and best-effort: always deliver *something*, and treat every failure as a fallback to the original text payload.

### 7. Make Silent Push a Hint, Never a Source of Truth

A `content-available: 1` notification wakes the app in the background without user-visible UI. It is throttled by the system based on how often the app is used, and it is explicitly not guaranteed to be delivered. Delivery may be delayed by hours or skipped entirely on low-power mode.

Therefore the payload must not carry the state the app needs — only the instruction to go get it. The app should treat a silent push as "the server thinks there is something new", perform an authenticated fetch, and remain correct when the push never arrives (which it must anyway, because the user can also just open the app).

### 8. Make Server Delivery Idempotent and Token-Hygienic

Push is a fan-out problem: one logical event, N devices, M retries. Without idempotency you will send duplicates on retry, and without token hygiene you will accumulate dead tokens until a large share of your send volume is discarded.

Set `apns-collapse-id` on notifications that supersede each other (an order status, a chat thread), so a new one replaces the pending one instead of stacking. Set `apns-expiration` so stale alerts do not arrive hours late. Treat `410` as a delete, `400 BadDeviceToken` as a delete, `429` as backoff, and `403` as a configuration alarm — never as something to retry blindly.

### 9. Budget Notification Volume and Respect Interruption Levels

`interruption-level` decides how aggressively a notification interrupts: `passive` (Notification Center only), `active` (default), `time-sensitive` (breaks through Focus, requires the Time Sensitive entitlement), and `critical` (bypasses the mute switch, requires a separate Apple-granted entitlement you will probably not have).

Reserve `time-sensitive` for genuinely time-bound events. An app that marks everything time-sensitive loses the entitlement in review or trains users to disable notifications entirely. Also group related notifications with `thread-id` so a chatty feature collapses into one stack instead of ten banners.

### 10. Instrument Delivery, Open, and Failure Paths End to End

APNs does not give you per-message delivery receipts for alert notifications. "Sent" from your worker means "accepted by Apple", nothing more. The only trustworthy signals are client-side: notification received (service extension or foreground delegate), notification opened (`UNNotificationDefaultActionIdentifier`), action taken, and token pruned.

Emit those events with the notification identifier and the campaign or event key, and track them next to send volume. A sudden drop in the received-to-sent ratio is a certificate, entitlement, or topic problem, not a content problem — and you will only see it if the metric exists.

## Implementation Steps

### Step 1: Enable the Capability and Declare Background Modes

Add the Push Notifications capability to the target (it creates the `aps-environment` entitlement), and add `remote-notification` to `UIBackgroundModes` in `Info.plist` if you use `content-available`. Without the background mode, silent pushes are dropped with no error on the device side.

```xml
<key>UIBackgroundModes</key>
<array>
    <string>remote-notification</string>
</array>
```

If you plan to use `time-sensitive` interruptions, add the Time Sensitive Notifications capability as well; otherwise the interruption level is downgraded to `active` at delivery time.

### Step 2: Model the Notification Surface in One Place

Before writing delegate code, define the identifiers the payload will reference. Keeping them in one enum removes the class of bug where the backend sends `ORDER_UPDATE` and the app registered `ORDER_UPDATES`.

```swift
enum NotificationCategoryID {
    static let message = "MESSAGE"
    static let orderUpdate = "ORDER_UPDATE"
}

enum NotificationActionID {
    static let reply = "REPLY"
    static let markRead = "MARK_READ"
    static let trackOrder = "TRACK_ORDER"
}

enum NotificationUserInfoKey {
    static let schemaVersion = "schema_version"
    static let deepLink = "deeplink"
    static let threadID = "thread_id"
    static let messageID = "message_id"
    static let imageURL = "image_url"
}
```

### Step 3: Register for Remote Notifications and Handle Token Lifecycle

Authorization and remote registration are two separate steps: `requestAuthorization` controls whether the user sees notifications, `registerForRemoteNotifications()` asks APNs for a token. A user can grant permission and still fail to register (no network, simulator without a push-capable runtime), so handle both outcomes.

```swift
import UIKit
import UserNotifications

@MainActor
enum PushRegistrar {
    static func requestAuthorizationAndRegister() async -> Bool {
        let center = UNUserNotificationCenter.current()
        do {
            let granted = try await center.requestAuthorization(
                options: [.alert, .badge, .sound, .provisional]
            )
            guard granted else { return false }
            UIApplication.shared.registerForRemoteNotifications()
            return true
        } catch {
            return false
        }
    }

    static func currentAuthorizationStatus() async -> UNAuthorizationStatus {
        await UNUserNotificationCenter.current().notificationSettings().authorizationStatus
    }
}
```

Call `registerForRemoteNotifications()` again on every cold launch. It is idempotent and cheap, and it is the only way to notice a token that changed while the app was not running.

### Step 4: Build a Token Sync Pipeline with Retry and Versioning

Convert the token to hex once, then push it through a small actor that deduplicates, queues on failure, and retries on the next launch. Uploading on every foreground event is harmless; uploading a stale token after a reinstall is not.

```swift
import Foundation

enum PushEnvironment: String, Codable {
    case sandbox
    case production
}

actor DeviceTokenSync {
    static let shared = DeviceTokenSync()

    private var pending: (token: String, environment: PushEnvironment)?
    private var lastUploadedToken: String?

    func enqueue(_ token: String, environment: PushEnvironment) async {
        pending = (token, environment)
        await flush()
    }

    func flush() async {
        guard let pending, pending.token != lastUploadedToken else { return }
        do {
            try await upload(token: pending.token, environment: pending.environment)
            lastUploadedToken = pending.token
            self.pending = nil
        } catch {
            // Leave the token queued; the next launch or foreground event retries.
        }
    }

    private func upload(token: String, environment: PushEnvironment) async throws {
        var request = URLRequest(url: URL(string: "https://api.example.com/push/devices")!)
        request.httpMethod = "PUT"
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        request.httpBody = try JSONEncoder().encode([
            "token": token,
            "environment": environment.rawValue,
            "topic": Bundle.main.bundleIdentifier ?? ""
        ])
        let (_, response) = try await URLSession.shared.data(for: request)
        guard let http = response as? HTTPURLResponse, (200..<300).contains(http.statusCode) else {
            throw URLError(.badServerResponse)
        }
    }
}
```

The delegate that feeds it lives on the app delegate:

```swift
func application(
    _ application: UIApplication,
    didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
) {
    let hex = deviceToken.map { String(format: "%02x", $0) }.joined()
    let environment: PushEnvironment = Bundle.main.appStoreReceiptURL?
        .lastPathComponent == "sandboxReceipt" ? .sandbox : .production
    Task { await DeviceTokenSync.shared.enqueue(hex, environment: environment) }
}

func application(
    _ application: UIApplication,
    didFailToRegisterForRemoteNotificationsWithError error: Error
) {
    // Expected on simulators without a push-capable runtime; do not surface to the user.
    print("Remote registration failed: \(error.localizedDescription)")
}
```

### Step 5: Configure the App Delegate and Foreground Presentation

Users expect a notification for a screen they are currently looking at to either not appear or appear quietly. Decide that in `willPresent`, based on whether the payload's thread is already on screen.

```swift
final class AppDelegate: UIResponder, UIApplicationDelegate, UNUserNotificationCenterDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil
    ) -> Bool {
        let center = UNUserNotificationCenter.current()
        center.delegate = self
        NotificationCenterRegistry.registerCategories()
        Task { await DeviceTokenSync.shared.flush() }
        return true
    }

    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification
    ) async -> UNNotificationPresentationOptions {
        let userInfo = notification.request.content.userInfo
        let threadID = userInfo[NotificationUserInfoKey.threadID] as? String
        if let threadID, await ChatVisibilityTracker.shared.isVisible(threadID: threadID) {
            return []
        }
        return [.banner, .list, .sound]
    }
}
```

### Step 6: Wire Actionable Notifications and Deep Links

Register the categories once, then decode every response — default tap, custom action, dismiss, and text input — through the same router. A notification that opens the app but not the right screen is worse than no notification, because the user has to reconstruct context manually.

```swift
enum NotificationCenterRegistry {
    static func registerCategories() {
        let reply = UNTextInputNotificationAction(
            identifier: NotificationActionID.reply,
            title: "Reply",
            options: [],
            textInputButtonTitle: "Send",
            textInputPlaceholder: "Message"
        )
        let markRead = UNNotificationAction(
            identifier: NotificationActionID.markRead,
            title: "Mark as read",
            options: []
        )
        let trackOrder = UNNotificationAction(
            identifier: NotificationActionID.trackOrder,
            title: "Track order",
            options: [.foreground]
        )

        let message = UNNotificationCategory(
            identifier: NotificationCategoryID.message,
            actions: [reply, markRead],
            intentIdentifiers: [],
            options: [.customDismissAction]
        )
        let order = UNNotificationCategory(
            identifier: NotificationCategoryID.orderUpdate,
            actions: [trackOrder],
            intentIdentifiers: [],
            options: []
        )

        UNUserNotificationCenter.current().setNotificationCategories([message, order])
    }
}

extension AppDelegate {
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse
    ) async {
        let userInfo = response.notification.request.content.userInfo

        switch response.actionIdentifier {
        case NotificationActionID.markRead:
            if let messageID = userInfo[NotificationUserInfoKey.messageID] as? String {
                await InboxStore.shared.markRead(messageID: messageID)
            }
        case NotificationActionID.reply:
            if let text = response as? UNTextInputNotificationResponse {
                await MessageSender.shared.send(text.userText)
            }
        case UNNotificationDefaultActionIdentifier, NotificationActionID.trackOrder:
            if let link = userInfo[NotificationUserInfoKey.deepLink] as? String {
                await DeepLinkRouter.shared.open(link)
            }
        default:
            break
        }
    }
}
```

### Step 7: Add a Notification Service Extension for Rich Media

Create a Notification Service Extension target, then attach the downloaded image. The extension has a hard time budget, so it must always deliver a valid content object — the original text if the download fails.

```swift
import UserNotifications

final class NotificationService: UNNotificationServiceExtension {
    private var contentHandler: ((UNNotificationContent) -> Void)?
    private var bestAttempt: UNMutableNotificationContent?

    override func didReceive(
        _ request: UNNotificationRequest,
        withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void
    ) {
        self.contentHandler = contentHandler
        guard let mutable = request.content.mutableCopy() as? UNMutableNotificationContent else {
            contentHandler(request.content)
            return
        }
        bestAttempt = mutable

        guard let raw = mutable.userInfo[NotificationUserInfoKey.imageURL] as? String,
              let url = URL(string: raw) else {
            contentHandler(mutable)
            return
        }

        URLSession.shared.downloadTask(with: url) { [weak self] location, response, _ in
            guard let self else { return }
            defer { self.deliver() }
            guard let location,
                  (response as? HTTPURLResponse)?.statusCode == 200 else { return }

            let suffix = url.pathExtension.isEmpty ? "jpg" : url.pathExtension
            let destination = URL(fileURLWithPath: NSTemporaryDirectory())
                .appendingPathComponent(UUID().uuidString)
                .appendingPathExtension(suffix)

            do {
                try FileManager.default.moveItem(at: location, to: destination)
                let attachment = try UNNotificationAttachment(
                    identifier: "hero", url: destination, options: nil
                )
                mutable.attachments = [attachment]
            } catch {
                // Keep the text-only payload rather than failing delivery.
            }
        }.resume()
    }

    override func serviceExtensionTimeWillExpire() {
        deliver()
    }

    private func deliver() {
        guard let contentHandler, let bestAttempt else { return }
        self.contentHandler = nil
        contentHandler(bestAttempt)
    }
}
```

Note the `deliver()` guard clearing `contentHandler`: calling it twice is a crash, and both the download completion and the expiry callback can fire.

### Step 8: Harden the Payload Contract and Server Delivery

A production alert payload keeps `aps` minimal and puts your own keys in a sibling object. Use `mutable-content` only when an extension exists, and `interruption-level` only where the intent justifies it.

```json
{
  "schema_version": 2,
  "aps": {
    "alert": { "title": "Order shipped", "body": "Your order is on the way." },
    "category": "ORDER_UPDATE",
    "thread-id": "order-8472",
    "badge": 1,
    "sound": "default",
    "mutable-content": 1,
    "interruption-level": "active",
    "relevance-score": 0.8
  },
  "deeplink": "myapp://orders/8472",
  "order_id": "8472",
  "image_url": "https://cdn.example.com/orders/8472/hero.jpg"
}
```

On the server, sign a JWT once and reuse it. APNs rejects tokens older than one hour, and Apple asks you not to mint a new one more often than every twenty minutes — so cache it, not per-request.

```python
import time

import jwt


def apns_token(team_id: str, key_id: str, private_key: str) -> str:
    issued_at = int(time.time())
    return jwt.encode(
        {"iss": team_id, "iat": issued_at},
        private_key,
        algorithm="ES256",
        headers={"kid": key_id},
    )
```

Then send over HTTP/2 with the headers that make behaviour explicit:

```bash
curl --http2 \
  --header "authorization: bearer ${APNS_JWT}" \
  --header "apns-topic: com.example.app" \
  --header "apns-push-type: alert" \
  --header "apns-priority: 10" \
  --header "apns-expiration: $(( $(date +%s) + 3600 ))" \
  --header "apns-collapse-id: order-8472" \
  --data @payload.json \
  "https://api.push.apple.com/3/device/${DEVICE_TOKEN}"
```

Response codes carry the whole diagnosis, so branch on them explicitly rather than logging a status number:

```text
200  Accepted                     → count as sent only
400  BadDeviceToken               → delete token, log alert if rate spikes
400  DeviceTokenNotForTopic       → token from another bundle id / environment
403  InvalidProviderToken         → JWT expired, wrong key id, or wrong team
404  BadPath                      → malformed device path
410  Unregistered                 → delete token (reinstall or app removed)
413  PayloadTooLarge              → payload over 4 KB, fix the contract
429  TooManyRequests              → back off per-token, do not retry immediately
```

### Step 9: Test Locally with Simulator Push Payloads and a Staging Environment

You do not need a device to iterate on rendering and routing. `simctl push` delivers a payload straight to a booted simulator, which exercises the service extension, categories, and your response handlers.

```bash
xcrun simctl push booted com.example.app payload.apns
```

Turn `payload.json` into a `.apns` file by adding the target bundle, or keep the JSON and pass the bundle id as an argument. Test at least these four paths: a plain alert, an alert with `mutable-content` and a slow image URL (to hit `serviceExtensionTimeWillExpire`), a background push, and an action tap from a killed state.

For server-side changes, keep a staging APNs key and send to `api.sandbox.push.apple.com` with sandbox tokens. Sandbox tokens do not work against production, and the `DeviceTokenNotForTopic` error is the usual symptom of mixing them.

### Step 10: Roll Out with Metrics, Token Pruning, and Kill Switches

Before enabling the feature for everyone, put the operational pieces in place: a per-event feature flag, a received/open event stream, and a pruning loop driven by APNs responses.

```swift
extension AppDelegate {
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse
    ) async {
        let identifier = response.notification.request.identifier
        let eventKey = response.notification.request.content.userInfo["event_key"] as? String

        Analytics.shared.track("push_opened", properties: [
            "notification_id": identifier,
            "event_key": eventKey ?? "unknown",
            "action": response.actionIdentifier
        ])
    }
}
```

Watch three ratios after launch: accepted-to-received, received-to-opened, and the share of sends discarded as `410`/`BadDeviceToken`. A healthy pipeline keeps the discard share low and stable; a rising one means your token sync is failing somewhere. Add a server-side switch per notification category so a noisy feature can be muted in minutes without an App Store review.

## Conclusion

Push notifications fail quietly. The permission is granted, the request is accepted by APNs, and nothing appears — because the token was stale, the category was never registered, the payload exceeded 4 KB, or the extension never called its content handler.

Treating each of those as an explicit contract removes most of the class: tokens are rotating credentials with a pruning path, categories are registered at launch, payloads are small and versioned, silent push is a hint rather than a transport, and every send outcome is branched on rather than logged. The remaining uncertainty is Apple's scheduling, which you cannot control and should never depend on — the app must stay correct when no notification ever arrives.
