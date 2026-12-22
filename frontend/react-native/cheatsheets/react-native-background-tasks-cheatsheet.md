---
title: "React Native Background Tasks and Background Execution Cheatsheet"
description: "A quick reference for running JavaScript and native work while a React Native app is backgrounded: Expo BackgroundTask, Headless JS, WorkManager, BGTaskScheduler, background notifications, and geolocation."
category: "frontend"
technology: "react-native"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# React Native Background Tasks and Background Execution Cheatsheet

## Quick Reference Table

| Action | Code / Package | Description |
|--------|----------------|-------------|
| Define a background task | `TaskManager.defineTask(name, fn)` | Must run at module scope, outside any component |
| Register a periodic task | `BackgroundTask.registerTaskAsync(name, options)` | Schedules the task with the OS, not with JS timers |
| Set the run interval | `minimumInterval: 15` | Android floors this at 15 minutes; iOS treats it as a hint |
| Check the OS status | `BackgroundTask.getStatusAsync()` | Returns `Restricted` or `Available` for the device |
| Unregister a task | `BackgroundTask.unregisterTaskAsync(name)` | Stops future runs; the definition can stay in place |
| Android headless entry point | `AppRegistry.registerHeadlessTask(name, cb)` | Runs JS when the app has no activity or UI |
| iOS task identifier | `BGTaskScheduler` identifier | Declared in `Info.plist` and in the Xcode entitlements |
| Android periodic work | `WorkManager` / `react-native-background-fetch` | Survives reboot when configured with a periodic request |
| Android foreground service | `foregroundServiceType` | Android 14+ requires a declared type such as `location` |
| Background notification handler | `notifee.onBackgroundEvent` | Must be registered at module scope in `index.js` |
| FCM background message | `messaging().setBackgroundMessageHandler` | Runs in a headless context, not in a screen tree |
| Background geolocation | `react-native-background-geolocation` | Starts a foreground service that keeps GPS updates flowing |
| Simulate iOS background launch | Xcode scheme launch property | Forces `BGTaskScheduler` to fire during a debug session |
| Inspect Android jobs | `adb shell dumpsys jobscheduler` | Lists pending WorkManager jobs and their next run time |

## Common Commands

### Installing Background Task Packages

```bash
# Expo managed projects: use expo install so versions match the SDK
npx expo install expo-task-manager expo-background-task expo-notifications

# Bare React Native projects: link the native modules explicitly
npm install @react-native-async-storage/async-storage react-native-background-fetch
cd ios && pod install

# Local notifications with background event handling
npm install @notifee/react-native

# Background geolocation (requires a custom dev client, not Expo Go)
npx expo install react-native-background-geolocation
```

### Running and Simulating Background Work

```bash
# Android: trigger a one-off work item for a quick check
adb shell cmd jobscheduler run -f com.myapp 1001

# Android: force the app to leave the foreground so tasks behave realistically
adb shell input keyevent KEYCODE_HOME

# iOS: simulate a background fetch launch from the debugger
# In Xcode, edit the scheme, add the "Launch" argument below, and run
# -BGTaskSchedulerPermittedIdentifiers com.myapp.refresh

# Verify the task definitions actually shipped in the bundle
npx react-native bundle --platform ios --dev false --entry-file index.js \
  --bundle-output /tmp/main.jsbundle

# Check background mode capability in the built iOS app
plutil -p ios/build/Build/Products/Release-iphoneos/MyApp.app/Info.plist | grep -A 6 UIBackgroundModes
```

### Reading the Platform Execution Limits

```text
| Platform | Floor for periodic work | When the app is killed            | Notes                                    |
|----------|-------------------------|-----------------------------------|------------------------------------------|
| Android  | 15 minutes              | WorkManager survives reboot       | Doze defers work until a maintenance window |
| iOS      | ~15 minutes (hint only) | BGTaskScheduler may never run     | Force-quit apps receive no background time |
| iOS      | Low Power Mode          | Background refresh is throttled   | Expect hours between runs                |
| Both     | Task runtime budget     | ~30 seconds per wake-up           | Long work needs checkpointing, not loops |
```

### Inspecting Scheduled Work on Device

```bash
# List WorkManager job records with their next run times (Android)
adb shell dumpsys jobscheduler | grep -A 12 com.myapp

# Dump the BGTaskScheduler pending list (iOS, debug builds)
# In the Xcode console, run: _ = BGTaskScheduler.shared
xcrun simctl spawn booted log stream --predicate 'subsystem == "com.apple.BackgroundTasks"'

# Clear all pending background work for the app during testing (Android)
adb shell cmd jobscheduler run -f com.myapp 1001
adb shell pm clear com.myapp
```

## Code Snippets

### Define a Task at Module Scope

```typescript
// index.js or a dedicated tasks.ts imported before the app component renders.
// TaskManager rejects definitions registered inside components because the OS can
// launch the JS runtime without mounting any screen.
import * as TaskManager from 'expo-task-manager';

export const SYNC_TASK = 'background-sync';

TaskManager.defineTask(SYNC_TASK, async ({ error }) => {
  if (error) {
    return;
  }

  const pending = await loadPendingMutations();
  await flushPendingMutations(pending);
});
```

### Register a Periodic Background Task with Expo

```typescript
import * as BackgroundTask from 'expo-background-task';
import { SYNC_TASK } from './tasks';

export async function enableBackgroundSync() {
  const status = await BackgroundTask.getStatusAsync();
  if (status === BackgroundTask.BackgroundTaskStatus.Restricted) {
    // Device policy or Low Power Mode blocks background execution entirely
    return false;
  }

  await BackgroundTask.registerTaskAsync(SYNC_TASK, {
    minimumInterval: 30, // minutes; Android enforces a 15-minute floor
  });

  return true;
}

export async function disableBackgroundSync() {
  const registered = await TaskManager.isTaskRegisteredAsync(SYNC_TASK);
  if (registered) {
    await BackgroundTask.unregisterTaskAsync(SYNC_TASK);
  }
}
```

### Android Headless JS Task

```typescript
// Android only. The task runs inside a ReactContext with no Activity, so any
// component tree, navigation, or theme dependency will fail here.
import { AppRegistry } from 'react-native';

AppRegistry.registerHeadlessTask('SyncHeadlessTask', () => async (taskData) => {
  const { jobId } = taskData;
  await runSyncJob(jobId);
});
```

```kotlin
// android/app/src/main/java/com/myapp/SyncHeadlessService.kt
class SyncHeadlessService : HeadlessJsTaskService() {
  override fun getTaskConfig(intent: Intent?): HeadlessJsTaskConfig {
    return HeadlessJsTaskConfig(
      "SyncHeadlessTask",
      Arguments.createMap().apply { putString("jobId", intent?.getStringExtra("jobId")) },
      30_000L, // hard timeout in milliseconds
      true,    // allow the task to run while the app is in the foreground
    )
  }
}
```

### Native WorkManager Worker (Kotlin)

```kotlin
// Periodic work that wakes the JS runtime even after a cold start.
class SyncWorker(
  context: Context,
  params: WorkerParameters,
) : ReactNativeWorker(context, params) {

  override fun doWork(): Result {
    return try {
      // ReactContext is available here through the React Native worker bridge
      Result.success()
    } catch (error: Exception) {
      Result.retry()
    }
  }
}

// Scheduling: 15 minutes is the smallest accepted periodic interval
val request = PeriodicWorkRequestBuilder<SyncWorker>(15, TimeUnit.MINUTES)
  .setConstraints(
    Constraints.Builder()
      .setRequiredNetworkType(NetworkType.CONNECTED)
      .setRequiresBatteryNotLow(true)
      .build(),
  )
  .build()

WorkManager.getInstance(context).enqueueUniquePeriodicWork(
  "sync-work",
  ExistingPeriodicWorkPolicy.KEEP,
  request,
)
```

### iOS BGTaskScheduler Registration (Swift)

```swift
// AppDelegate.swift — register handlers before the app finishes launching
import BackgroundTasks

func registerBackgroundTasks() {
  BGTaskScheduler.shared.register(
    forTaskWithIdentifier: "com.myapp.refresh",
    using: nil
  ) { task in
    guard let refreshTask = task as? BGAppRefreshTask else {
      task.setTaskCompleted(success: false)
      return
    }

    // Always schedule the next occurrence before completing the current one
    scheduleNextRefresh()

    let operation = SyncOperation()
    refreshTask.expirationHandler = {
      operation.cancel()
    }

    operation.completionBlock = { success in
      refreshTask.setTaskCompleted(success: success)
    }
    operation.resume()
  }
}

func scheduleNextRefresh() {
  let request = BGAppRefreshTaskRequest(identifier: "com.myapp.refresh")
  request.earliestBeginDate = Date(timeIntervalSinceNow: 30 * 60)
  try? BGTaskScheduler.shared.submit(request)
}
```

### Background Notification Handler with Notifee

```typescript
// index.js — the handler must be registered before AppRegistry.registerComponent
import notifee from '@notifee/react-native';

notifee.onBackgroundEvent(async ({ type, detail }) => {
  if (type === EventType.PRESS) {
    // Tapping a notification that launched the app from a killed state
    await recordNotificationOpen(detail.notification?.id ?? 'unknown');
  }

  if (type === EventType.DISMISSED) {
    await clearPendingReminder(detail.notification?.id ?? 'unknown');
  }
});
```

### FCM Background Message Handler

```typescript
// The background handler runs in a headless context: no React components,
// no navigation, no Context providers are available inside it.
import messaging from '@react-native-firebase/messaging';

messaging().setBackgroundMessageHandler(async (remoteMessage) => {
  await NotificationStore.enqueue({
    messageId: remoteMessage.messageId,
    title: remoteMessage.notification?.title,
    body: remoteMessage.notification?.body,
    data: remoteMessage.data,
  });
});
```

### Background Geolocation with Foreground Service

```typescript
import BackgroundGeolocation from 'react-native-background-geolocation';

export async function startTracking() {
  await BackgroundGeolocation.ready({
    desiredAccuracy: BackgroundGeolocation.DESIRED_ACCURACY_HIGH,
    distanceFilter: 25,
    stopOnTerminate: false,          // keep tracking after the app is swiped away
    startOnBoot: true,               // resume after a device reboot
    foregroundService: {
      notificationTitle: 'Trip recording active',
      notificationText: 'Location updates are being sent while you travel.',
    },
  });

  await BackgroundGeolocation.start();
}
```

```xml
<!-- android/app/src/main/AndroidManifest.xml — Android 14+ requires a declared type -->
<service
    android:name="com.transistorsoft.locationmanager.service.TrackingService"
    android:foregroundServiceType="location" />
```

### Checking Status and Unregistering

```typescript
import * as BackgroundTask from 'expo-background-task';
import * as TaskManager from 'expo-task-manager';
import { SYNC_TASK } from './tasks';

export async function backgroundSyncState() {
  const registered = await TaskManager.isTaskRegisteredAsync(SYNC_TASK);
  const status = await BackgroundTask.getStatusAsync();
  const lastRun = await TaskManager.getTaskLastRunTimeAsync(SYNC_TASK);

  return {
    registered,
    allowed: status === BackgroundTask.BackgroundTaskStatus.Available,
    lastRun: lastRun ? new Date(lastRun) : null,
  };
}
```

### Common Pitfalls

```typescript
// Wrong: defined inside a component, so the OS cannot find it on a cold launch
function Screen() {
  TaskManager.defineTask('sync', async () => { /* never fires */ });
  return null;
}

// Right: defined at module scope, imported before the app renders
import './tasks';
```

```typescript
// Wrong: assuming a task gets the full background window for a long upload
await uploadLargeArchive(); // killed mid-flight by the OS budget

// Right: checkpoint progress so the next wake-up resumes instead of restarting
const resumeAt = await loadCheckpoint('archive-upload');
await uploadLargeArchive({ resumeAt });
await saveCheckpoint('archive-upload', await readOffset());
```

```typescript
// Wrong: timers and intervals do not survive backgrounding
setInterval(syncPending, 5 * 60 * 1000);

// Right: let the OS decide when to wake the task
await BackgroundTask.registerTaskAsync(SYNC_TASK, { minimumInterval: 15 });
```
