---
title: "Kotlin Android Push Notifications with Firebase Cloud Messaging Guide"
description: "A production guide to push notifications in Kotlin Android apps with Firebase Cloud Messaging — token lifecycle, notification channels, Android 13+ runtime permission, data-only messages, idempotent handling, deep-link routing, and backend sending with OAuth2."
category: "mobile"
technology: "kotlin"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Kotlin Android Push Notifications with Firebase Cloud Messaging Guide

## Introduction

Push notifications look trivial from the outside: call an endpoint, a banner appears. In production they are one of the most failure-prone features in a mobile app, because five independent systems have to agree at the same moment — your backend, Google's FCM infrastructure, the Android notification service, the OEM battery manager, and the user's permission settings. When any one of them says no, the notification silently disappears and the crash-free dashboard stays green.

Firebase Cloud Messaging is the transport, not the feature. FCM guarantees only that a message reaches *some* device process when it can; it does not guarantee ordering, and it explicitly delivers at-least-once. Everything users perceive as "a notification" — the channel, the icon, the tap destination, the dedupe — is code you own.

The request path looks like this:

```text
Your backend ──HTTP v1 + OAuth2 (service account)──> FCM
                                                       │
                                            per-device delivery
                                                       ▼
                                     FirebaseMessagingService.onMessageReceived
                                                       │
                                        ┌──────────────┴──────────────┐
                                        ▼                             ▼
                              persist + dedupe               post notification
                                                                     │
                                                    tap → deep link → screen
```

This guide covers the parts that break: token churn across reinstall and restore, channels that must exist before the first send, the Android 13 runtime permission, data-only versus notification messages, idempotent handlers, safe deep links, and a backend that prunes dead tokens instead of retrying forever.

## Best Practices

### 1. Create Notification Channels at Startup, Never at Send Time

On Android 8.0 (API 26) and above, a notification posted to a channel that does not exist is dropped without an error. Creating the channel lazily inside the message handler means the first push after a cold install can vanish while the handler is still racing the notification service.

Create every channel in `Application.onCreate()`, before any service or activity can post. Treat channel IDs as immutable API: once a user has muted or tuned a channel, changing its ID resets their choice and re-notifies them at full volume. Ship a new ID only when you genuinely intend a new, unmuted category.

### 2. Treat the FCM Registration Token as Volatile State

An FCM token is not a device ID. It rotates on app data clear, reinstall, restore to a new device, and sometimes on its own; `onNewToken` can fire while the app is in the background. Never cache it only in memory, and never assume the token you registered at login is still valid at send time.

The reliable model is: persist the current token, tag it to the authenticated user, and reconcile on every app start. If a user logs out, tell the backend to forget that token — otherwise the next person to sign in on the same device receives the previous user's notifications.

### 3. Send Data Messages and Render the Notification Yourself

A `notification` message is rendered by the system when the app is backgrounded, which means `onMessageReceived` is never called, your custom routing never runs, and the tray entry is whatever the payload said. A `data`-only message always reaches `onMessageReceived` (subject to Doze when priority is normal), so one code path builds every notification — foreground or background, in-app banner or tray entry.

Data-only also keeps the display logic on the client, where localization, per-user formatting, and "do not disturb inside the app" rules live. Use `notification` messages only for simple marketing blasts you are happy to let the system format.

### 4. Request POST_NOTIFICATIONS Contextually, With a Rationale

Since Android 13 (API 33), `POST_NOTIFICATIONS` is a runtime permission. Asking at first launch trains users to deny permanently, and after two denials the dialog stops appearing at all — recovery then requires a trip to system settings.

Ask when the user has just expressed intent: enabling a price alert, joining a chat, subscribing to a topic. Show an in-app explanation first, then launch the system dialog. Check `NotificationManagerCompat.areNotificationsEnabled()` on every start, because the user can revoke the permission from settings at any time without touching your app.

### 5. Keep Server Credentials Off the Device

The FCM HTTP v1 API authenticates with an OAuth2 access token minted from a service account private key. That key must never be bundled in the APK, in `assets/`, or in a build config field — anything shipped in the app can be extracted.

`google-services.json` is different: it contains project identifiers and client API keys that are not secrets in the FCM sense, but it should still stay out of public repositories. The sending path lives exclusively on a server you control.

### 6. Make Message Handling Idempotent

FCM delivers at-least-once. Retries after a transport failure, device reconnects, and Doze wake-ups can all replay the same message. Without dedupe, users receive the same alert twice, and any "append to inbox" logic duplicates rows.

Put a stable `id` in the data payload from the backend and record processed IDs (in-memory LRU for the session plus a persisted set with a TTL for durability). Dedupe before posting the notification, not after.

### 7. Route Every Tap Through One Deep-Link Handler

Notification taps arrive as `PendingIntent`s and can launch your app cold, warm, or already on screen. If each notification type builds its own `Intent`, you end up with a dozen inconsistent entry points, duplicate activities, and back-stack bugs.

Send a single `deepLink` field, validate it against an allowlist of known hosts and paths, and pass it to one handler — `NavController.handleDeepLink()` or an explicit route resolver. Always set `PendingIntent.FLAG_IMMUTABLE`; mutable pending intents are an intent-redirection vulnerability.

### 8. Use Topics for Broadcast, Tokens for Per-User Targeting

Sending to a topic reaches every subscriber with one API call and no device registry — ideal for announcements, release notes, and content categories. Sending to a token reaches one installation and is the only correct option for personal events (a message, an order, a payment).

Do not build broadcast features on a loop over your token table; that couples your send latency to your user count and multiplies the blast radius of a bug. Topic subscription is client-side and idempotent, so re-subscribing on every start is safe.

### 9. Keep Lock-Screen Previews Free of Sensitive Data

Notification content is visible on the lock screen by default, and since Android 11 the system may redact it only if you mark it sensitive. Never put tokens, OTPs, full account numbers, or message bodies containing personal data in the `title`/`body` fields.

Send a neutral summary ("New message from your account team") and let the app show details after authentication. If the payload must carry sensitive fields, mark the notification with `setVisibility(NotificationCompat.VISIBILITY_PRIVATE)` and provide a redacted public version.

### 10. Verify All Three App States Before Shipping

Foreground, background, and force-stopped behave differently: in the foreground you control the UI and can skip the tray; in the background a data message still arrives but may be deferred under Doze; a force-stopped app receives nothing at all until the user opens it again. Test all three on a physical device, on a battery-optimized OEM build, with the screen off.

Also test the states you cannot fake locally: permission denied, channel muted, token rotated by clearing app data, and a stale token that returns `UNREGISTERED` from the API.

## Implementation Steps

### Step 1: Add the Firebase Messaging Dependencies

Pin the Firebase BOM and the Google Services plugin in the version catalog so every Firebase artifact stays on one version:

```toml
# gradle/libs.versions.toml
[versions]
googleServices = "4.4.2"
firebaseBom = "33.5.1"
coroutinesPlayServices = "1.9.0"

[libraries]
firebase-bom = { module = "com.google.firebase:firebase-bom", version.ref = "firebaseBom" }
firebase-messaging = { module = "com.google.firebase:firebase-messaging" }
play-services-coroutines = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-play-services", version.ref = "coroutinesPlayServices" }

[plugins]
google-services = { id = "com.google.gms.google-services", version.ref = "googleServices" }
```

```kotlin
// app/build.gradle.kts
plugins {
  alias(libs.plugins.google.services)
}

dependencies {
  implementation(platform(libs.firebase.bom))
  implementation(libs.firebase.messaging)
  implementation(libs.play.services.coroutines)
}
```

Place `google-services.json` in `app/`. The plugin fails the build if the file is missing, so keep a CI secret or an artifact download step for it rather than committing a production copy.

### Step 2: Declare the Service and Permission in the Manifest

Declare the notification permission and your own messaging service. The `MESSAGING_EVENT` intent filter is what routes incoming messages to your subclass; `exported="false"` is mandatory on Android 12+ for components with intent filters that no other app should bind.

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<application>
  <service
    android:name=".push.PushMessagingService"
    android:exported="false">
    <intent-filter>
      <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
  </service>
</application>
```

Do not add a meta-data `default_notification_channel_id` unless you also send `notification` messages — with a data-only design it is noise that tempts future contributors into the system-rendered path.

### Step 3: Implement the Messaging Service

Keep the service thin: parse, dedupe, persist, delegate. Work here runs on a background thread with a limited budget, so anything slow belongs in a coroutine or WorkManager job.

```kotlin
// push/PushMessagingService.kt
class PushMessagingService : FirebaseMessagingService() {

  private val container by lazy { (application as PushApplication).container }

  override fun onNewToken(token: String) {
    // Called on a worker thread; persist synchronously, sync with the server later.
    container.pushTokenStore.save(token)
    TokenSyncWorker.enqueue(applicationContext)
  }

  override fun onMessageReceived(message: RemoteMessage) {
    val payload = PushPayload.from(message.data)
    if (payload == null) {
      Log.w(TAG, "Dropped malformed push, messageId=${message.messageId}")
      return
    }

    val key = message.messageId ?: payload.id
    if (!container.processedIds.firstSeen(key)) {
      Log.d(TAG, "Skipping duplicate delivery of $key")
      return
    }

    container.inbox.append(payload)
    container.notifications.show(payload)
  }

  private companion object {
    const val TAG = "PushMessagingService"
  }
}
```

`onNewToken` also fires on first launch after install. Saving unconditionally and letting the sync worker reconcile is simpler than trying to detect "first" versus "rotated".

### Step 4: Build the Notification Channel Manager

Register channels once, from the application scope, before any message can arrive:

```kotlin
// push/PushChannels.kt
object PushChannels {
  const val MESSAGES = "messages_v1"
  const val ANNOUNCEMENTS = "announcements_v1"

  fun register(context: Context) {
    val channels = listOf(
      NotificationChannelCompat
        .Builder(MESSAGES, NotificationManagerCompat.IMPORTANCE_HIGH)
        .setName(context.getString(R.string.channel_messages))
        .setDescription(context.getString(R.string.channel_messages_description))
        .setShowBadge(true)
        .build(),
      NotificationChannelCompat
        .Builder(ANNOUNCEMENTS, NotificationManagerCompat.IMPORTANCE_DEFAULT)
        .setName(context.getString(R.string.channel_announcements))
        .setDescription(context.getString(R.string.channel_announcements_description))
        .setShowBadge(false)
        .build()
    )
    NotificationManagerCompat.from(context).createNotificationChannelsCompat(channels)
  }
}
```

```kotlin
// PushApplication.kt
class PushApplication : Application() {
  lateinit var container: AppContainer
    private set

  override fun onCreate() {
    super.onCreate()
    container = AppContainer(this)
    PushChannels.register(this)   // must run before any send
  }
}
```

Channel importance is owned by the user after first creation: calling `createNotificationChannelsCompat` again with a different importance will not raise a muted channel. If a channel's semantics change, ship a new ID.

### Step 5: Post the Notification Safely

Build the tray entry in one place, guarded by the permission check that Android lint requires and that prevents a `SecurityException` on Android 13+:

```kotlin
// push/NotificationDispatcher.kt
class NotificationDispatcher(private val context: Context) {

  fun show(payload: PushPayload) {
    if (!canPost()) return

    val notification = NotificationCompat.Builder(context, payload.channelId)
      .setSmallIcon(R.drawable.ic_notification)
      .setContentTitle(payload.title)
      .setContentText(payload.body)
      .setStyle(NotificationCompat.BigTextStyle().bigText(payload.body))
      .setCategory(NotificationCompat.CATEGORY_MESSAGE)
      .setPriority(NotificationCompat.PRIORITY_HIGH)
      .setAutoCancel(true)
      .setVisibility(NotificationCompat.VISIBILITY_PRIVATE)
      .setContentIntent(tapIntent(payload))
      .build()

    NotificationManagerCompat.from(context).notify(payload.id.hashCode(), notification)
  }

  private fun canPost(): Boolean {
    val enabled = NotificationManagerCompat.from(context).areNotificationsEnabled()
    val permissionGranted = Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU ||
      ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) ==
      PackageManager.PERMISSION_GRANTED
    return enabled && permissionGranted
  }

  private fun tapIntent(payload: PushPayload): PendingIntent {
    val uri = payload.deepLink?.toUri() ?: "app://inbox/${payload.id}".toUri()
    val intent = Intent(Intent.ACTION_VIEW, uri, context, MainActivity::class.java).apply {
      flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP
    }
    return PendingIntent.getActivity(
      context,
      payload.id.hashCode(),
      intent,
      PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )
  }
}
```

Use a dedicated monochrome small icon. Resource shrinking can strip an icon that is referenced only from code, so add it to `res/raw/keep.xml`; a missing small icon throws at post time on some OEM builds.

### Step 6: Request the Runtime Permission in Compose

Expose permission state as Compose state and trigger the dialog from the moment of intent, not from app start:

```kotlin
// ui/NotificationPermission.kt
class NotificationPermissionState(
  val granted: Boolean,
  val request: () -> Unit
)

@Composable
fun rememberNotificationPermissionState(): NotificationPermissionState {
  val context = LocalContext.current
  var granted by remember {
    mutableStateOf(NotificationManagerCompat.from(context).areNotificationsEnabled())
  }
  val launcher = rememberLauncherForActivityResult(
    ActivityResultContracts.RequestPermission()
  ) { result -> granted = result }

  val lifecycleOwner = LocalLifecycleOwner.current
  DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event ->
      if (event == Lifecycle.Event.ON_RESUME) {
        granted = NotificationManagerCompat.from(context).areNotificationsEnabled()
      }
    }
    lifecycleOwner.lifecycle.addObserver(observer)
    onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
  }

  return NotificationPermissionState(granted) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU && !granted) {
      launcher.launch(Manifest.permission.POST_NOTIFICATIONS)
    }
  }
}
```

```kotlin
@Composable
fun AlertToggleRow(state: NotificationPermissionState, onEnabled: (Boolean) -> Unit) {
  Row(verticalAlignment = Alignment.CenterVertically) {
    Text("Price drop alerts", modifier = Modifier.weight(1f))
    Switch(
      checked = state.granted,
      onCheckedChange = { wanted ->
        if (wanted) state.request() else onEnabled(false)
      }
    )
  }
}
```

Re-read `areNotificationsEnabled()` on `ON_RESUME` so a user returning from system settings sees the switch flip without restarting the app.

### Step 7: Sync Tokens With Your Backend

Store the token locally, then register it against the signed-in user. Enqueue the sync as work so a network failure or a process death between login and upload does not lose the registration:

```kotlin
// push/TokenSyncWorker.kt
class TokenSyncWorker(
  appContext: Context,
  params: WorkerParameters,
  private val api: DeviceApi,
  private val store: PushTokenStore
) : CoroutineWorker(appContext, params) {

  override suspend fun doWork(): Result {
    val token = store.current() ?: FirebaseMessaging.getInstance().token.await()
    store.save(token)

    return try {
      api.register(token, BuildConfig.VERSION_NAME, Locale.getDefault().toLanguageTag())
      Result.success()
    } catch (e: IOException) {
      Result.retry()
    } catch (e: HttpException) {
      if (e.code() in 400..499) Result.failure() else Result.retry()
    }
  }
}
```

The backend contract stays deliberately small:

```json
POST /v1/devices
{
  "token": "fM4x...:APA91bH...",
  "platform": "android",
  "appVersion": "4.2.0",
  "locale": "id-ID"
}
```

On logout, call `DELETE /v1/devices/{token}` before clearing local state. On login, register the current token for the new user — one installation can legitimately hold a token that has been associated with several accounts over its lifetime.

### Step 8: Route Notification Taps to Destinations

Handle the deep link in exactly one place, and handle it twice: once at first composition for a cold start, once for `onNewIntent` when the app is already running.

```kotlin
// MainActivity.kt
class MainActivity : ComponentActivity() {

  private val navController = createNavController()

  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContent { AppTheme { AppNavHost(navController) } }
    handleIntent(intent)
  }

  override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    setIntent(intent)
    handleIntent(intent)
  }

  private fun handleIntent(intent: Intent?) {
    val uri = intent?.data ?: return
    if (!PushDeepLinks.isAllowed(uri)) return   // scheme + host allowlist
    navController.handleDeepLink(intent)
  }
}
```

```kotlin
// push/PushDeepLinks.kt
object PushDeepLinks {
  private val allowedHosts = setOf("inbox", "order", "chat")

  fun isAllowed(uri: Uri): Boolean =
    uri.scheme == "app" && uri.host in allowedHosts && uri.pathSegments.isNotEmpty()
}
```

Validation is not decoration. A payload that lets a server choose an arbitrary `Intent` URI is a redirect into activities you never intended to expose, and `FLAG_IMMUTABLE` alone does not stop a hostile URI from being delivered.

### Step 9: Send a Test Push From the Backend

Verify the whole path with a single message before wiring a producer. The HTTP v1 API needs an OAuth2 access token with the `firebase.messaging` scope:

```bash
PROJECT_ID="shop-prod-4f21"
ACCESS_TOKEN=$(gcloud auth print-access-token \
  --scopes=https://www.googleapis.com/auth/firebase.messaging)

cat > /tmp/push.json <<'JSON'
{
  "message": {
    "token": "fM4x...:APA91bH...",
    "data": {
      "id": "ord_8812",
      "title": "Order shipped",
      "body": "Your package left the warehouse.",
      "deepLink": "app://order/8812",
      "channel": "messages_v1"
    },
    "android": { "priority": "high", "ttl": "3600s" }
  }
}
JSON

curl -s -X POST \
  "https://fcm.googleapis.com/v1/projects/${PROJECT_ID}/messages:send" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d @/tmp/push.json
```

A successful response is `{"name": "projects/.../messages/<id>"}`. A production sender needs more than this: fan-out in batches, retry only on 5xx and `UNAVAILABLE`, and delete tokens that come back `UNREGISTERED` or `INVALID_ARGUMENT` instead of retrying them forever.

```javascript
// push-sender.js (server side, firebase-admin)
async function sendBatch(tokens, payload) {
  const response = await messaging.sendEachForMulticast({
    tokens,
    data: payload,
    android: { priority: 'high', ttl: 3600 * 1000 },
  });

  const dead = [];
  response.responses.forEach((result, index) => {
    if (result.success) return;
    const code = result.error?.code ?? '';
    if (code.includes('unregistered') || code.includes('invalid-argument')) {
      dead.push(tokens[index]);
    }
  });

  if (dead.length > 0) await deviceStore.deleteMany(dead);
  return { sent: response.successCount, failed: response.failureCount, pruned: dead.length };
}
```

### Step 10: Debug and Verify

Symptoms map to a small set of causes. Check them in this order — each step rules out everything below it:

```text
| Symptom                                  | Likely cause                                   | Fix                                        |
|------------------------------------------|------------------------------------------------|--------------------------------------------|
| onMessageReceived never called           | Payload uses "notification", not "data"         | Send data-only messages                    |
| Nothing appears, no exception            | Channel ID missing or muted                     | Register channels at startup; check settings|
| Nothing appears on Android 13+           | POST_NOTIFICATIONS denied                       | Request contextually, deep link to settings |
| Delivered but duplicated                 | at-least-once redelivery, no dedupe             | Dedupe on messageId/payload id              |
| Tap does nothing                         | PendingIntent missing or deep link rejected     | Single handler + allowlist check            |
| Works foreground, not background         | Normal priority deferred under Doze             | Use priority high for user-facing events    |
| send returns UNREGISTERED                | Token rotated or app uninstalled                | Prune token, re-register on next launch     |
```

Inspect the client directly with logcat and the notification dump; both work without a debugger attached:

```bash
adb shell setprop log.tag.FirebaseMessaging DEBUG
adb logcat -s FirebaseMessaging:V PushMessagingService:V

# Confirm the channel exists and inspect its importance
adb shell dumpsys notification --noredact | grep -A 6 "messages_v1"

# Post a local notification to isolate rendering from delivery
adb shell cmd notification post -S bigtext -t "Local check" tag_check "Rendered by the system"
```

If the local post renders but the push does not, the problem is delivery or permission — not your notification builder. That single split saves most debugging sessions.

## Conclusion

A push notification is the visible end of a chain: a service-account token on your backend, a per-device registration token the client keeps reconciled, a channel that exists before the first send, a runtime permission the user granted on purpose, and a handler that survives duplicate delivery. FCM moves bytes; the product behaviour is the code around it. Build the chain in that order, test the three app states on real hardware, and notifications become a reliable feature rather than an intermittent one.
