---
title: "Cheat Sheet Tugas Latar Belakang dan Eksekusi Latar Belakang React Native"
description: "Referensi cepat untuk menjalankan kode JavaScript dan native saat aplikasi React Native berada di latar belakang: Expo BackgroundTask, Headless JS, WorkManager, BGTaskScheduler, notifikasi latar belakang, dan geolokasi."
category: "frontend"
technology: "react-native"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Tugas Latar Belakang dan Eksekusi Latar Belakang React Native

## Tabel Referensi Cepat

| Aksi | Kode / Paket | Deskripsi |
|------|--------------|-----------|
| Definisikan tugas latar belakang | `TaskManager.defineTask(name, fn)` | Harus dijalankan di lingkup modul, di luar komponen apa pun |
| Daftarkan tugas berkala | `BackgroundTask.registerTaskAsync(name, options)` | Menjadwalkan tugas ke OS, bukan lewat timer JS |
| Atur interval jalan | `minimumInterval: 15` | Android membatasi minimal 15 menit; iOS menganggapnya saran |
| Periksa status OS | `BackgroundTask.getStatusAsync()` | Mengembalikan `Restricted` atau `Available` untuk perangkat |
| Hapus pendaftaran tugas | `BackgroundTask.unregisterTaskAsync(name)` | Menghentikan eksekusi berikutnya; definisinya boleh tetap ada |
| Titik masuk headless Android | `AppRegistry.registerHeadlessTask(name, cb)` | Menjalankan JS saat aplikasi tidak punya activity atau UI |
| Identifier tugas iOS | `BGTaskScheduler` identifier | Didaftarkan di `Info.plist` dan di entitlements Xcode |
| Kerja berkala Android | `WorkManager` / `react-native-background-fetch` | Tetap hidup setelah reboot bila dikonfigurasi sebagai permintaan berkala |
| Foreground service Android | `foregroundServiceType` | Android 14+ mewajibkan tipe yang dideklarasikan seperti `location` |
| Handler notifikasi latar belakang | `notifee.onBackgroundEvent` | Harus didaftarkan di lingkup modul pada `index.js` |
| Pesan latar belakang FCM | `messaging().setBackgroundMessageHandler` | Berjalan di konteks headless, bukan di pohon layar |
| Geofencing latar belakang | `react-native-background-geolocation` | Menyalakan foreground service yang menjaga pembaruan GPS |
| Simulasikan peluncuran latar iOS | Properti launch di skema Xcode | Memaksa `BGTaskScheduler` menyala saat sesi debug |
| Periksa tugas Android | `adb shell dumpsys jobscheduler` | Menampilkan tugas WorkManager yang tertunda beserta waktu jalan berikutnya |

## Perintah Umum

### Memasang Paket Tugas Latar Belakang

```bash
# Proyek Expo managed: pakai expo install agar versi cocok dengan SDK
npx expo install expo-task-manager expo-background-task expo-notifications

# Proyek React Native bare: tautkan modul native secara eksplisit
npm install @react-native-async-storage/async-storage react-native-background-fetch
cd ios && pod install

# Notifikasi lokal dengan penanganan event latar belakang
npm install @notifee/react-native

# Geolokasi latar belakang (butuh dev client khusus, bukan Expo Go)
npx expo install react-native-background-geolocation
```

### Menjalankan dan Menyimulasikan Kerja Latar Belakang

```bash
# Android: picu satu pekerjaan sekali jalan untuk pengecekan cepat
adb shell cmd jobscheduler run -f com.myapp 1001

# Android: paksa aplikasi keluar dari foreground agar perilakunya realistis
adb shell input keyevent KEYCODE_HOME

# iOS: simulasikan peluncuran background fetch dari debugger
# Di Xcode, sunting skema, tambahkan argumen peluncuran berikut, lalu jalankan
# -BGTaskSchedulerPermittedIdentifiers com.myapp.refresh

# Pastikan definisi tugas benar-benar masuk ke bundle
npx react-native bundle --platform ios --dev false --entry-file index.js \
  --bundle-output /tmp/main.jsbundle

# Periksa kemampuan background mode pada aplikasi iOS hasil build
plutil -p ios/build/Build/Products/Release-iphoneos/MyApp.app/Info.plist | grep -A 6 UIBackgroundModes
```

### Membaca Batas Eksekusi per Platform

```text
| Platform | Batas bawah kerja berkala | Saat aplikasi dimatikan             | Catatan                                     |
|----------|---------------------------|-------------------------------------|---------------------------------------------|
| Android  | 15 menit                  | WorkManager selamat setelah reboot  | Doze menunda kerja sampai jendela pemeliharaan |
| iOS      | ~15 menit (hanya saran)   | BGTaskScheduler bisa tidak pernah jalan | Aplikasi yang dihentikan paksa tidak dapat waktu latar |
| iOS      | Mode Hemat Daya           | Refresh latar belakang dibatasi     | Perkirakan hitungan jam antar eksekusi      |
| Keduanya | Anggaran runtime tugas    | ~30 detik per bangun               | Kerja panjang butuh checkpoint, bukan loop  |
```

### Memeriksa Kerja Terjadwal di Perangkat

```bash
# Tampilkan catatan tugas WorkManager beserta waktu jalan berikutnya (Android)
adb shell dumpsys jobscheduler | grep -A 12 com.myapp

# Dump daftar tertunda BGTaskScheduler (iOS, build debug)
# Di konsol Xcode, jalankan: _ = BGTaskScheduler.shared
xcrun simctl spawn booted log stream --predicate 'subsystem == "com.apple.BackgroundTasks"'

# Bersihkan semua kerja latar tertunda saat pengujian (Android)
adb shell cmd jobscheduler run -f com.myapp 1001
adb shell pm clear com.myapp
```

## Potongan Kode

### Mendefinisikan Tugas di Lingkup Modul

```typescript
// index.js atau tasks.ts yang diimpor sebelum komponen aplikasi dirender.
// TaskManager menolak definisi di dalam komponen karena OS bisa membangunkan
// runtime JS tanpa me-mount layar apa pun.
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

### Mendaftarkan Tugas Latar Berkala dengan Expo

```typescript
import * as BackgroundTask from 'expo-background-task';
import { SYNC_TASK } from './tasks';

export async function enableBackgroundSync() {
  const status = await BackgroundTask.getStatusAsync();
  if (status === BackgroundTask.BackgroundTaskStatus.Restricted) {
    // Kebijakan perangkat atau Mode Hemat Daya memblokir eksekusi latar sepenuhnya
    return false;
  }

  await BackgroundTask.registerTaskAsync(SYNC_TASK, {
    minimumInterval: 30, // menit; Android menegakkan batas bawah 15 menit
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

### Tugas Headless JS Android

```typescript
// Khusus Android. Tugas berjalan di ReactContext tanpa Activity, jadi
// pohon komponen, navigasi, atau tema apa pun akan gagal di sini.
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
      30_000L, // batas waktu keras dalam milidetik
      true,    // izinkan tugas berjalan saat aplikasi di foreground
    )
  }
}
```

### Worker WorkManager Native (Kotlin)

```kotlin
// Kerja berkala yang membangunkan runtime JS bahkan setelah cold start.
class SyncWorker(
  context: Context,
  params: WorkerParameters,
) : ReactNativeWorker(context, params) {

  override fun doWork(): Result {
    return try {
      // ReactContext tersedia di sini lewat jembatan worker React Native
      Result.success()
    } catch (error: Exception) {
      Result.retry()
    }
  }
}

// Penjadwalan: 15 menit adalah interval berkala terkecil yang diterima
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

### Registrasi BGTaskScheduler iOS (Swift)

```swift
// AppDelegate.swift — daftarkan handler sebelum aplikasi selesai diluncurkan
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

    // Selalu jadwalkan kemunculan berikutnya sebelum menyelesaikan yang sekarang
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

### Handler Notifikasi Latar Belakang dengan Notifee

```typescript
// index.js — handler harus didaftarkan sebelum AppRegistry.registerComponent
import notifee from '@notifee/react-native';

notifee.onBackgroundEvent(async ({ type, detail }) => {
  if (type === EventType.PRESS) {
    // Ketukan pada notifikasi yang meluncurkan aplikasi dari kondisi mati
    await recordNotificationOpen(detail.notification?.id ?? 'unknown');
  }

  if (type === EventType.DISMISSED) {
    await clearPendingReminder(detail.notification?.id ?? 'unknown');
  }
});
```

### Handler Pesan Latar Belakang FCM

```typescript
// Handler latar belakang berjalan di konteks headless: tidak ada komponen React,
// tidak ada navigasi, dan tidak ada Context provider di dalamnya.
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

### Geolokasi Latar Belakang dengan Foreground Service

```typescript
import BackgroundGeolocation from 'react-native-background-geolocation';

export async function startTracking() {
  await BackgroundGeolocation.ready({
    desiredAccuracy: BackgroundGeolocation.DESIRED_ACCURACY_HIGH,
    distanceFilter: 25,
    stopOnTerminate: false,          // tetap melacak setelah aplikasi digeser keluar
    startOnBoot: true,               // lanjut setelah perangkat reboot
    foregroundService: {
      notificationTitle: 'Perekaman perjalanan aktif',
      notificationText: 'Pembaruan lokasi dikirim selama Anda bepergian.',
    },
  });

  await BackgroundGeolocation.start();
}
```

```xml
<!-- android/app/src/main/AndroidManifest.xml — Android 14+ mewajibkan tipe yang dideklarasikan -->
<service
    android:name="com.transistorsoft.locationmanager.service.TrackingService"
    android:foregroundServiceType="location" />
```

### Memeriksa Status dan Menghapus Pendaftaran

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

### Jebakan Umum

```typescript
// Salah: didefinisikan di dalam komponen, sehingga OS tidak bisa menemukannya saat cold launch
function Screen() {
  TaskManager.defineTask('sync', async () => { /* tidak pernah menyala */ });
  return null;
}

// Benar: didefinisikan di lingkup modul, diimpor sebelum aplikasi dirender
import './tasks';
```

```typescript
// Salah: menganggap tugas mendapat seluruh jendela latar untuk unggahan panjang
await uploadLargeArchive(); // dimatikan di tengah oleh anggaran OS

// Benar: simpan checkpoint agar bangun berikutnya melanjutkan, bukan mengulang
const resumeAt = await loadCheckpoint('archive-upload');
await uploadLargeArchive({ resumeAt });
await saveCheckpoint('archive-upload', await readOffset());
```

```typescript
// Salah: timer dan interval tidak bertahan setelah aplikasi ke latar
setInterval(syncPending, 5 * 60 * 1000);

// Benar: biarkan OS memutuskan kapan tugas dibangunkan
await BackgroundTask.registerTaskAsync(SYNC_TASK, { minimumInterval: 15 });
```
