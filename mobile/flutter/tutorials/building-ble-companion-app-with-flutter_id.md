---
title: "Membangun Aplikasi Pendamping Bluetooth Low Energy dengan Flutter"
description: "Bangun aplikasi pendamping Bluetooth Low Energy siap produksi di Flutter dengan flutter_blue_plus: izin platform, pemindaian perangkat, penemuan layanan GATT, dekode karakteristik, notifikasi, dan pengelolaan koneksi yang tangguh."
category: "mobile"
technology: "flutter"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Membangun Aplikasi Pendamping Bluetooth Low Energy dengan Flutter

## Ringkasan

Tutorial ini memandu Anda membangun aplikasi pendamping Flutter yang berkomunikasi dengan sensor lingkungan Bluetooth Low Energy (BLE). Anda akan memindai periferal yang mengiklankan UUID layanan tertentu, terhubung, menemukan pohon GATT, membaca dan berlangganan karakteristik suhu serta kelembapan, mendekode payload little-endian, dan menulis perintah interval pelaporan kembali ke perangkat.

Hasilnya adalah aplikasi dua layar yang ringkas — halaman pindai dan halaman bacaan langsung — dengan seluruh logika BLE terisolasi dalam kelas layanan yang dapat digunakan ulang serta menangani izin, timeout, pemutusan koneksi, dan payload rusak tanpa membocorkan langganan stream.

## Target Audiens

- Pengembang Flutter yang sudah mengirim aplikasi berbasis REST atau Firebase dan kini perlu berkomunikasi dengan perangkat keras melalui BLE.
- Mobile engineer yang membangun aplikasi pendamping untuk wearable, sensor, atau perangkat smart home.
- Ekspektasi tingkat kemampuan: **Mahir** (terbiasa dengan `Stream`, `StreamSubscription`, `StatefulWidget`, dan konfigurasi manifest platform).

## Prasyarat

- Flutter 3.19 atau lebih baru, dengan perangkat Android fisik (API 21+) atau iPhone (iOS 13+). BLE tidak berjalan andal di emulator maupun simulator.
- Periferal BLE fisik untuk pengujian — sensor, development board, atau ponsel kedua yang menjalankan aplikasi server GATT seperti nRF Connect.
- Android Studio dan/atau Xcode yang sudah dikonfigurasi untuk platform target.
- Pemahaman tentang pemrograman async Dart dan metode siklus hidup widget.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan peran central/peripheral pada BLE dan hierarki GATT yang terdiri atas layanan, karakteristik, dan deskriptor.
- Mendeklarasikan izin Android 12+ dan iOS yang benar untuk pemindaian dan koneksi.
- Memindai dengan `flutter_blue_plus`, memfilter berdasarkan UUID layanan, menghapus duplikat hasil, dan menghentikan pemindaian pada saat yang tepat.
- Terhubung ke periferal, menemukan layanan, dan menemukan karakteristik yang dibutuhkan.
- Berlangganan notifikasi karakteristik dan mendekode payload sensor little-endian.
- Menulis perintah konfigurasi kembali ke karakteristik secara andal.
- Menangani perubahan status adapter, pemutusan koneksi, timeout, dan kegagalan izin dengan bersih.
- Memverifikasi integrasi menggunakan nRF Connect dan log perangkat.

## Konteks dan Motivasi

Sebagian besar aplikasi Flutter bertukar data melalui HTTP atau database realtime, tetapi satu kelas produk bergantung pada perangkat keras yang berada beberapa meter dari pengguna: pelacak kebugaran, monitor glukosa, sensor sepeda, kunci pintar, dan probe industri. Perangkat tersebut berbicara dalam Bluetooth Low Energy, dan ponsel berperan sebagai **central** yang mengendalikan setiap interaksi.

BLE bukan protokol request/response seperti HTTP. Periferal mengiklankan dirinya, central memindai, koneksi dinegosiasikan, dan data tersimpan di balik pohon GATT yang ditemukan setelah terhubung. Notifikasi datang secara asinkron, koneksi bisa putus tanpa peringatan, dan Android serta iOS berbeda pendapat soal izin yang diperlukan. Menangani kenyataan tersebut sejak awal adalah pembeda antara demo yang hanya berjalan di satu perangkat uji dan aplikasi pendamping yang bertahan di produksi.

## Konten Inti

### Memahami Peran BLE dan Model GATT

Periferal BLE menyiarkan paket iklan kecil untuk mengumumkan keberadaannya dan, secara opsional, UUID layanan yang diimplementasikannya. **Central** — ponsel Anda — memindai iklan tersebut lalu membuka koneksi. Setelah terhubung, periferal mengekspos datanya sebagai hierarki **GATT** (Generic Attribute Profile):

- **Layanan** (service) mengelompokkan fungsi terkait dan diidentifikasi oleh UUID (misalnya `0x181A` untuk Environmental Sensing).
- **Karakteristik** (characteristic) menyimpan satu nilai di dalam layanan (misalnya `0x2A6E` untuk Temperature).
- **Deskriptor** (descriptor) menjelaskan karakteristik, seperti nama yang terlihat pengguna atau apakah notifikasi diaktifkan.

Setiap karakteristik mengiklankan properti yang menentukan operasi yang sah: `read`, `write`, `writeWithoutResponse`, `notify`, dan `indicate`. Mengirim perintah ke karakteristik yang tidak mendeklarasikan `write` akan gagal di tingkat protokol, jadi aplikasi Anda sebaiknya memeriksa properti sebelum menampilkan aksi.

UUID 16-bit yang diadopsi merupakan singkatan dari base UUID Bluetooth `0000xxxx-0000-1000-8000-00805F9B34FB`. Sensor demo dalam tutorial ini mengekspos:

| Karakteristik | UUID | Properti | Encoding payload |
|-------------------------|---------------------------|------------------|--------------------------------------------|
| Temperature | `0x2A6E` | Read, Notify | Signed 16-bit little-endian, satuan 0,01 °C |
| Humidity | `0x2A6F` | Read, Notify | Unsigned 16-bit little-endian, satuan 0,01 %RH |
| Report Interval Command | UUID vendor 128-bit | Write | Unsigned 16-bit little-endian, satuan detik |

Karakteristik perintah vendor memakai UUID 128-bit seperti `8F560001-2D4C-4B1E-9A55-6C0F2D1C7A10` karena tidak ada karakteristik adopsi yang cocok. Selalu cocokkan UUID dan tata letak byte dengan dokumentasi firmware periferal — menebak endianness atau faktor skala adalah sumber kesalahan bacaan yang paling umum.

### Mengonfigurasi Izin Android dan iOS

Android 12 (API 31) memisahkan akses Bluetooth menjadi izin runtime. `BLUETOOTH_SCAN` dan `BLUETOOTH_CONNECT` menggantikan izin lama pada perangkat modern, sedangkan versi lama masih memerlukan `ACCESS_FINE_LOCATION` untuk memindai. Tambahkan berikut ke `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Izin runtime Android 12+ -->
    <uses-permission
        android:name="android.permission.BLUETOOTH_SCAN"
        android:usesPermissionFlags="neverForLocation" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

    <!-- Android 11 dan sebelumnya -->
    <uses-permission
        android:name="android.permission.BLUETOOTH"
        android:maxSdkVersion="30" />
    <uses-permission
        android:name="android.permission.BLUETOOTH_ADMIN"
        android:maxSdkVersion="30" />
    <uses-permission
        android:name="android.permission.ACCESS_FINE_LOCATION"
        android:maxSdkVersion="30" />

    <uses-feature android:name="android.hardware.bluetooth_le" android:required="true" />
    <!-- ... blok application ... -->
</manifest>
```

Menetapkan `neverForLocation` memberi tahu Android bahwa aplikasi Anda tidak menyimpulkan lokasi fisik dari beacon Bluetooth, sehingga tidak perlu meminta izin lokasi pada Android 12+. Jika aplikasi Anda memang memakai BLE untuk menyimpulkan lokasi, hapus flag itu dan minta `ACCESS_FINE_LOCATION`.

Di iOS, tambahkan deskripsi penggunaan ke `ios/Runner/Info.plist`:

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>Aplikasi ini terhubung ke sensor lingkungan Anda untuk menampilkan bacaan langsung.</string>
```

Untuk iOS 12 dan yang lebih lama Anda juga perlu menambahkan `NSBluetoothPeripheralUsageDescription`, tetapi Flutter modern mendukung iOS 13 ke atas. Plugin `flutter_blue_plus` memicu dialog izin sistem saat pemindaian atau koneksi dimulai, namun Anda tetap harus menampilkan pesan yang jelas ketika pengguna telah menolak akses secara permanen dan harus mengaktifkannya kembali di Pengaturan.

### Menambahkan flutter_blue_plus ke Proyek

Tambahkan plugin ke `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_blue_plus: ^1.35.0
```

Lalu jalankan:

```bash
flutter pub get
```

Plugin membutuhkan `minSdkVersion` Android 21 atau lebih baru; periksa `android/app/build.gradle` (atau `build.gradle.kts`) dan naikkan bila proyek masih menargetkan 19. Di Android Anda juga dapat meminta ATT MTU yang lebih besar setelah terhubung (`device.requestMtu(247)`) untuk mengurangi jumlah paket pada tulisan yang lebih besar — plugin menegosiasikan 23 byte secara bawaan, yang sudah cukup untuk payload sensor dua byte dalam tutorial ini.

### Memindai Periferal

Pemindaian adalah sebuah stream, bukan pemanggilan tunggal. `FlutterBluePlus.scanResults` memancarkan kumpulan objek `ScanResult` selama pemindaian aktif, dan `FlutterBluePlus.isScanning` melaporkan kapan pemindaian berhenti. Dua aturan menjaga pemindaian tetap andal:

- Sertakan UUID layanan yang Anda pedulikan lewat `withServices`. Filter ini mengurangi kebisingan radio dan, di Android, diterapkan oleh pengaturan pemindaian platform.
- Selalu beri batas waktu singkat (8–10 detik biasanya cukup) dan hentikan pemindaian sebelum terhubung. Membiarkan radio terus memindai saat terhubung menghabiskan baterai dan memperlambat penemuan layanan di banyak perangkat Android.

Karena periferal yang sama dapat muncul di banyak kumpulan hasil dengan RSSI yang berubah, hapus duplikat berdasarkan `device.remoteId` dan simpan entri terbaru, lalu urutkan berdasarkan kekuatan sinyal agar perangkat terdekat muncul lebih dulu.

### Terhubung dan Menemukan Layanan

`device.connect(timeout: ...)` membangun koneksi. Jika periferal berada di luar jangkauan, pemanggilan tersebut melempar `FlutterBluePlusException` setelah timeout — perlakukan itu sebagai status UI yang normal, bukan crash. Segera setelah terhubung, panggil `device.discoverServices()` untuk mengambil pohon GATT. Hasilnya adalah daftar objek `BluetoothService`, masing-masing berisi `characteristics`, dan setiap karakteristik mengekspos `uuid`, `properties`, `read()`, `write()`, `setNotifyValue()`, serta `onValueReceived`.

Temukan layanan berdasarkan UUID, bukan indeks daftar, dan pastikan setiap karakteristik yang dibutuhkan tersedia sebelum mengaktifkan notifikasi. Periferal dengan firmware lama bisa saja mengiklankan layanan tetapi tidak memiliki salah satu karakteristik; gagal lebih awal dengan pesan yang jelas jauh lebih baik daripada crash karena null saat pertama kali dipakai.

### Membaca dan Mendekode Karakteristik Sensor

Pembacaan karakteristik mengembalikan `List<int>` — array byte mentah tanpa informasi tipe. Spesifikasi Environmental Sensing mendefinisikan Temperature (`0x2A6E`) sebagai integer signed 16-bit dengan satuan 0,01 °C, dan Humidity (`0x2A6F`) sebagai integer unsigned 16-bit dengan satuan 0,01 %RH, keduanya terenkode little-endian. Dekode dengan `ByteData.sublistView`:

- Salin daftar masuk ke `Uint8List` agar Anda bisa membuat tampilan `ByteData` di atasnya.
- Periksa `length >= 2` sebelum mendekode; payload yang terlalu pendek sebaiknya memunculkan `FormatException` yang dapat dicatat dan diabaikan.
- Gunakan `getInt16(0, Endian.little)` untuk suhu dan `getUint16(0, Endian.little)` untuk kelembapan.
- Kalikan dengan `0,01` setelah dekode, jangan sebelumnya — aritmetika integer menghindari pergeseran pembulatan.

Bacaan `2315` dari karakteristik suhu menjadi `23,15 °C`; nilai kelembapan `4820` menjadi `48,20 %RH`. Suhu negatif direpresentasikan dalam two's complement, yang sudah ditangani `getInt16` untuk Anda.

### Berlangganan Notifikasi

Polling karakteristik melalui BLE lambat dan boros baterai. Sebagai gantinya, aktifkan notifikasi dengan `characteristic.setNotifyValue(true)` dan dengarkan `characteristic.onValueReceived`. Periferal kemudian mendorong nilai baru setiap kali pengukurannya berubah atau interval pelaporannya tiba — firmware perangkat yang mengatur kadensnya.

Urutan berlangganan yang tangguh terlihat seperti ini:

1. Baca kedua karakteristik sekali untuk mengisi UI segera setelah terhubung.
2. Pasang listener pada `onValueReceived` untuk kedua karakteristik sebelum mengaktifkan notifikasi, agar notifikasi pertama yang cepat tidak hilang.
3. Aktifkan notifikasi pada tiap karakteristik dengan `await setNotifyValue(true)`.
4. Pancarkan `SensorReading` gabungan setiap kali salah satu karakteristik diperbarui, menggunakan nilai terakhir dari karakteristik lainnya.

Perhatikan bahwa `onValueReceived` hanya terpicu untuk notifikasi dan indikasi, bukan untuk nilai hasil `read()`. Karena itu kelas layanan Anda harus menyimpan hasil pembacaan sebagai "nilai terakhir" awal sebelum menyalakan notifikasi.

### Menulis Perintah Konfigurasi

Karakteristik interval pelaporan bersifat hanya-tulis. `characteristic.write(payload, withoutResponse: false)` mengirim byte lalu menunggu respons ATT write, sehingga kegagalan (perangkat terputus, izin hilang, nilai ditolak firmware) muncul sebagai exception. Biarkan `withoutResponse` bernilai `false` untuk perintah yang membutuhkan konfirmasi; `true` lebih cepat tetapi tidak memberi sinyal kesalahan.

Encode payload dengan kehati-hatian yang sama seperti saat mendekode: interval 16-bit dalam detik menjadi dua byte little-endian, dibatasi ke rentang yang diterima firmware (1–3600 detik di sini). Dokumentasikan kontrak byte di samping UUID karakteristik agar pengembang berikutnya tidak perlu merekayasa balik dari kode firmware.

### Mengelola Status Koneksi dan Pembersihan

`device.connectionState` memancarkan `BluetoothConnectionState.connected` dan `disconnected`. Dengarkan stream itu agar UI dapat menampilkan banner saat koneksi putus, dan bersihkan referensi karakteristik yang di-cache saat terputus — menulis ke karakteristik dari koneksi yang sudah mati akan melempar exception. `flutter_blue_plus` juga menyediakan `device.cancelWhenDisconnected(subscription)` untuk otomatis membatalkan listener yang terkait perangkat.

Urutan pembersihan itu penting. Batalkan langganan stream terlebih dahulu, lalu bersihkan referensi karakteristik, kemudian panggil `device.disconnect()`. Jika `StatefulWidget` Anda memiliki layanan tersebut, putuskan koneksi di `dispose()` dan lindungi setiap `setState` dengan pemeriksaan `mounted`, karena pemutusan koneksi bisa selesai setelah halaman ditutup.

### Menguji dengan Sensor Nyata

Pasang nRF Connect (Android/iOS) dan pindai periferal Anda. Buka tabel GATT-nya dan pastikan UUID layanan serta karakteristik cocok dengan konstanta Anda, lalu ketuk ikon notify pada karakteristik suhu dan amati byte mentahnya berubah. Ini memverifikasi sisi perangkat keras sebelum Anda men-debug kode Dart.

Untuk sisi Flutter, jalankan aplikasi di perangkat fisik dan aktifkan log plugin:

```bash
flutter run -d <device-id>
```

```dart
// Di main.dart selama pengembangan
FlutterBluePlus.setLogLevel(LogLevel.verbose);
```

Jika pemindaian tidak menemukan apa pun, periksa dengan urutan berikut: Bluetooth menyala, izin runtime diberikan, periferal sedang mengiklankan diri (bukan sudah terhubung ke ponsel lain), dan filter UUID layanan cocok dengan iklan. Banyak periferal berhenti mengiklankan diri setelah terhubung, jadi putuskan koneksi dari nRF Connect sebelum memindai dari aplikasi Anda.

## Contoh Kode

Aplikasi dipecah menjadi empat berkas di bawah `lib/`. Kelas layanan memuat seluruh logika BLE sehingga widget tetap tipis.

### Implementasi Lengkap SensorBleService

```dart
// lib/ble/sensor_ble_service.dart
import 'dart:async';
import 'dart:typed_data';

import 'package:flutter/foundation.dart';
import 'package:flutter_blue_plus/flutter_blue_plus.dart';

/// UUID yang diekspos oleh sensor lingkungan demo.
class SensorUuids {
  static final service = Guid('0000181A-0000-1000-8000-00805F9B34FB');
  static final temperature = Guid('00002A6E-0000-1000-8000-00805F9B34FB');
  static final humidity = Guid('00002A6F-0000-1000-8000-00805F9B34FB');
  static final command = Guid('8F560001-2D4C-4B1E-9A55-6C0F2D1C7A10');
}

class SensorReading {
  const SensorReading({
    required this.temperatureC,
    required this.humidityPercent,
    required this.timestamp,
  });

  final double temperatureC;
  final double humidityPercent;
  final DateTime timestamp;
}

class SensorBleService {
  final _readings = StreamController<SensorReading>.broadcast();
  final _connectionEvents =
      StreamController<BluetoothConnectionState>.broadcast();
  final List<StreamSubscription<dynamic>> _subscriptions = [];

  BluetoothDevice? _device;
  BluetoothCharacteristic? _temperature;
  BluetoothCharacteristic? _humidity;
  BluetoothCharacteristic? _command;
  Uint8List? _lastTemperatureBytes;
  Uint8List? _lastHumidityBytes;

  Stream<SensorReading> get readings => _readings.stream;

  Stream<BluetoothConnectionState> get connectionEvents =>
      _connectionEvents.stream;

  Future<List<ScanResult>> scan({
    Duration timeout = const Duration(seconds: 8),
  }) async {
    final seen = <DeviceIdentifier, ScanResult>{};
    final subscription = FlutterBluePlus.scanResults.listen((batch) {
      for (final result in batch) {
        if (result.advertisementData.advName.isNotEmpty) {
          seen[result.device.remoteId] = result;
        }
      }
    });

    try {
      await FlutterBluePlus.startScan(
        timeout: timeout,
        withServices: [SensorUuids.service],
        androidUsesFineLocation: false,
      );
      // startScan langsung kembali; tunggu sampai timeout menghentikan pemindaian.
      await FlutterBluePlus.isScanning.where((scanning) => !scanning).first;
    } finally {
      await subscription.cancel();
      await FlutterBluePlus.stopScan();
    }

    final results = seen.values.toList()
      ..sort((a, b) => b.rssi.compareTo(a.rssi));
    return results;
  }

  Future<void> connect(BluetoothDevice device) async {
    await disconnect();

    await device.connect(
      timeout: const Duration(seconds: 15),
      autoConnect: false,
    );
    _device = device;

    _subscriptions.add(device.connectionState.listen((state) {
      _connectionEvents.add(state);
      if (state == BluetoothConnectionState.disconnected) {
        _clearCharacteristics();
      }
    }));

    try {
      final services = await device.discoverServices();
      BluetoothService? sensing;
      for (final service in services) {
        if (service.uuid == SensorUuids.service) {
          sensing = service;
          break;
        }
      }
      if (sensing == null) {
        throw StateError('Layanan environmental sensing tidak ditemukan');
      }

      for (final characteristic in sensing.characteristics) {
        if (characteristic.uuid == SensorUuids.temperature) {
          _temperature = characteristic;
        } else if (characteristic.uuid == SensorUuids.humidity) {
          _humidity = characteristic;
        } else if (characteristic.uuid == SensorUuids.command) {
          _command = characteristic;
        }
      }

      if (_temperature == null || _humidity == null) {
        throw StateError('Karakteristik suhu atau kelembapan tidak ada');
      }

      // Pasang listener sebelum menyalakan notifikasi agar tidak ada nilai terlewat.
      _subscriptions.add(_temperature!.onValueReceived.listen(_onTemperature));
      _subscriptions.add(_humidity!.onValueReceived.listen(_onHumidity));

      // Isi nilai awal agar UI langsung punya data setelah terhubung.
      _lastTemperatureBytes = Uint8List.fromList(await _temperature!.read());
      _lastHumidityBytes = Uint8List.fromList(await _humidity!.read());
      _emitReading();

      await _temperature!.setNotifyValue(true);
      await _humidity!.setNotifyValue(true);
    } catch (error) {
      await disconnect();
      rethrow;
    }
  }

  void _onTemperature(List<int> bytes) {
    _lastTemperatureBytes = Uint8List.fromList(bytes);
    _emitReading();
  }

  void _onHumidity(List<int> bytes) {
    _lastHumidityBytes = Uint8List.fromList(bytes);
    _emitReading();
  }

  void _emitReading() {
    final temperatureBytes = _lastTemperatureBytes;
    final humidityBytes = _lastHumidityBytes;
    if (temperatureBytes == null || humidityBytes == null) {
      return;
    }
    try {
      _readings.add(SensorReading(
        temperatureC: decodeTemperature(temperatureBytes),
        humidityPercent: decodeHumidity(humidityBytes),
        timestamp: DateTime.now(),
      ));
    } on FormatException catch (error) {
      debugPrint('Mengabaikan payload sensor yang rusak: $error');
    }
  }

  static double decodeTemperature(List<int> bytes) =>
      _decodeSigned16(bytes) * 0.01;

  static double decodeHumidity(List<int> bytes) =>
      _decodeUnsigned16(bytes) * 0.01;

  static int _decodeSigned16(List<int> bytes) {
    if (bytes.length < 2) {
      throw const FormatException('Butuh minimal 2 byte untuk sint16');
    }
    return ByteData.sublistView(Uint8List.fromList(bytes))
        .getInt16(0, Endian.little);
  }

  static int _decodeUnsigned16(List<int> bytes) {
    if (bytes.length < 2) {
      throw const FormatException('Butuh minimal 2 byte untuk uint16');
    }
    return ByteData.sublistView(Uint8List.fromList(bytes))
        .getUint16(0, Endian.little);
  }

  Future<void> setReportInterval(Duration interval) async {
    final characteristic = _command;
    if (characteristic == null) {
      throw StateError('Karakteristik perintah tidak tersedia');
    }
    final seconds = interval.inSeconds.clamp(1, 3600).toInt();
    final payload = Uint8List.fromList([
      seconds & 0xFF,
      (seconds >> 8) & 0xFF,
    ]);
    await characteristic.write(payload, withoutResponse: false);
  }

  Future<void> disconnect() async {
    for (final subscription in _subscriptions) {
      await subscription.cancel();
    }
    _subscriptions.clear();
    _clearCharacteristics();

    final device = _device;
    _device = null;
    if (device != null) {
      try {
        await device.disconnect();
      } catch (error) {
        debugPrint('Mengabaikan error saat memutus koneksi: $error');
      }
    }
  }

  void _clearCharacteristics() {
    _temperature = null;
    _humidity = null;
    _command = null;
    _lastTemperatureBytes = null;
    _lastHumidityBytes = null;
  }

  Future<void> dispose() async {
    await disconnect();
    await _readings.close();
    await _connectionEvents.close();
  }
}
```

### Widget Halaman Pindai

```dart
// lib/ble/scan_page.dart
import 'package:flutter/material.dart';
import 'package:flutter_blue_plus/flutter_blue_plus.dart';

import 'device_page.dart';
import 'sensor_ble_service.dart';

class ScanPage extends StatefulWidget {
  const ScanPage({super.key, required this.ble});

  final SensorBleService ble;

  @override
  State<ScanPage> createState() => _ScanPageState();
}

class _ScanPageState extends State<ScanPage> {
  List<ScanResult> _results = const [];
  bool _scanning = false;
  String? _message;

  Future<void> _startScan() async {
    setState(() {
      _scanning = true;
      _message = null;
    });

    try {
      final adapterState = await FlutterBluePlus.adapterState
          .firstWhere((state) => state != BluetoothAdapterState.unknown)
          .timeout(
            const Duration(seconds: 3),
            onTimeout: () => BluetoothAdapterState.unknown,
          );

      if (adapterState != BluetoothAdapterState.on &&
          adapterState != BluetoothAdapterState.unknown) {
        if (mounted) {
          setState(() {
            _message = 'Bluetooth nonaktif. Aktifkan lalu pindai lagi.';
          });
        }
        return;
      }

      final results = await widget.ble.scan();
      if (!mounted) return;
      setState(() {
        _results = results;
        if (results.isEmpty) {
          _message = 'Tidak ada sensor yang cocok. Dekatkan lalu coba lagi.';
        }
      });
    } on FlutterBluePlusException catch (error) {
      if (mounted) {
        setState(() => _message = 'Pemindaian gagal: ${error.description}');
      }
    } catch (error) {
      if (mounted) {
        setState(() => _message = 'Pemindaian gagal: $error');
      }
    } finally {
      if (mounted) {
        setState(() => _scanning = false);
      }
    }
  }

  Future<void> _connect(BluetoothDevice device) async {
    showDialog<void>(
      context: context,
      barrierDismissible: false,
      builder: (_) => const Center(child: CircularProgressIndicator()),
    );

    try {
      await widget.ble.connect(device);
      if (!mounted) return;
      Navigator.of(context).pop();
      await Navigator.of(context).push(MaterialPageRoute<void>(
        builder: (_) => DevicePage(ble: widget.ble, device: device),
      ));
    } catch (error) {
      if (!mounted) return;
      Navigator.of(context).pop();
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Tidak bisa terhubung: $error')),
      );
    }
  }

  String _deviceLabel(ScanResult result) {
    final advertisedName = result.advertisementData.advName;
    if (advertisedName.isNotEmpty) return advertisedName;
    final platformName = result.device.platformName;
    if (platformName.isNotEmpty) return platformName;
    return result.device.remoteId.str;
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Pemindai Sensor')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: Row(
              children: [
                Expanded(
                  child: Text(
                    _message ?? 'Pindai sensor lingkungan di sekitar Anda.',
                  ),
                ),
                const SizedBox(width: 12),
                FilledButton.icon(
                  onPressed: _scanning ? null : _startScan,
                  icon: _scanning
                      ? const SizedBox(
                          width: 16,
                          height: 16,
                          child: CircularProgressIndicator(strokeWidth: 2),
                        )
                      : const Icon(Icons.bluetooth_searching),
                  label: Text(_scanning ? 'Memindai' : 'Pindai'),
                ),
              ],
            ),
          ),
          const Divider(height: 1),
          Expanded(
            child: ListView.builder(
              itemCount: _results.length,
              itemBuilder: (context, index) {
                final result = _results[index];
                return ListTile(
                  title: Text(_deviceLabel(result)),
                  subtitle: Text('RSSI ${result.rssi} dBm'),
                  trailing: const Icon(Icons.chevron_right),
                  onTap: () => _connect(result.device),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

### Halaman Bacaan Langsung

```dart
// lib/ble/device_page.dart
import 'dart:async';

import 'package:flutter/material.dart';
import 'package:flutter_blue_plus/flutter_blue_plus.dart';

import 'sensor_ble_service.dart';

class DevicePage extends StatefulWidget {
  const DevicePage({super.key, required this.ble, required this.device});

  final SensorBleService ble;
  final BluetoothDevice device;

  @override
  State<DevicePage> createState() => _DevicePageState();
}

class _DevicePageState extends State<DevicePage> {
  StreamSubscription<SensorReading>? _readingSubscription;
  StreamSubscription<BluetoothConnectionState>? _connectionSubscription;

  SensorReading? _latest;
  BluetoothConnectionState _connectionState =
      BluetoothConnectionState.connected;
  Duration _interval = const Duration(seconds: 5);
  String? _commandError;

  @override
  void initState() {
    super.initState();
    _readingSubscription = widget.ble.readings.listen((reading) {
      if (mounted) setState(() => _latest = reading);
    });
    _connectionSubscription =
        widget.ble.connectionEvents.listen((state) {
      if (mounted) setState(() => _connectionState = state);
    });
  }

  @override
  void dispose() {
    _readingSubscription?.cancel();
    _connectionSubscription?.cancel();
    widget.ble.disconnect();
    super.dispose();
  }

  Future<void> _sendInterval() async {
    try {
      await widget.ble.setReportInterval(_interval);
      if (mounted) setState(() => _commandError = null);
    } catch (error) {
      if (mounted) {
        setState(() {
          _commandError = 'Tidak bisa memperbarui interval laporan: $error';
        });
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    final connected =
        _connectionState == BluetoothConnectionState.connected;
    final reading = _latest;
    final name = widget.device.platformName;

    return Scaffold(
      appBar: AppBar(title: Text(name.isEmpty ? 'Sensor' : name)),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          Card(
            child: ListTile(
              leading: Icon(
                connected
                    ? Icons.bluetooth_connected
                    : Icons.bluetooth_disabled,
                color: connected ? Colors.green : Colors.red,
              ),
              title: Text(connected ? 'Terhubung' : 'Terputus'),
              subtitle: Text(widget.device.remoteId.str),
            ),
          ),
          const SizedBox(height: 16),
          if (reading == null)
            const Text('Menunggu payload sensor pertama...')
          else ...[
            Text(
              '${reading.temperatureC.toStringAsFixed(1)} °C',
              style: Theme.of(context).textTheme.headlineMedium,
            ),
            Text(
              '${reading.humidityPercent.toStringAsFixed(1)} %RH',
              style: Theme.of(context).textTheme.headlineMedium,
            ),
            const SizedBox(height: 8),
            Text('Diperbarui ${reading.timestamp.toLocal()}'),
          ],
          const SizedBox(height: 24),
          Text('Interval laporan: ${_interval.inSeconds} dtk'),
          Slider(
            value: _interval.inSeconds.toDouble(),
            min: 1,
            max: 60,
            divisions: 59,
            label: '${_interval.inSeconds} dtk',
            onChanged: (value) {
              setState(() => _interval = Duration(seconds: value.round()));
            },
          ),
          FilledButton(
            onPressed: connected ? _sendInterval : null,
            child: const Text('Terapkan interval'),
          ),
          if (_commandError != null) ...[
            const SizedBox(height: 8),
            Text(
              _commandError!,
              style: const TextStyle(color: Colors.red),
            ),
          ],
        ],
      ),
    );
  }
}
```

### Titik Masuk Aplikasi

```dart
// lib/main.dart
import 'package:flutter/material.dart';
import 'package:flutter_blue_plus/flutter_blue_plus.dart';

import 'ble/scan_page.dart';
import 'ble/sensor_ble_service.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  FlutterBluePlus.setLogLevel(LogLevel.info);
  runApp(const SensorCompanionApp());
}

class SensorCompanionApp extends StatelessWidget {
  const SensorCompanionApp({super.key});

  @override
  Widget build(BuildContext context) {
    final ble = SensorBleService();
    return MaterialApp(
      title: 'BLE Sensor Companion',
      home: ScanPage(ble: ble),
    );
  }
}
```

## Insight Penting

- **Filter pemindaian berdasarkan UUID layanan dan hentikan sebelum terhubung.** Pemindaian yang terus berjalan selama proses koneksi bersaing dengan prosedur koneksi untuk memperebutkan radio dan memperlambat penemuan layanan, terutama di Android.
- **Baca sekali, lalu andalkan notifikasi.** `onValueReceived` tidak pernah terpicu untuk hasil `read()`, jadi isi nilai terakhir dengan pembacaan sebelum mengaktifkan notifikasi, atau UI akan tetap kosong sampai interval laporan perangkat berikutnya.
- **Perlakukan penolakan izin dan Bluetooth mati sebagai status UI.** Memeriksa `FlutterBluePlus.adapterState` sebelum memindai menghasilkan pesan yang membantu alih-alih exception plugin yang samar; `FlutterBluePlusException` membawa `description` yang aman ditampilkan atau dicatat.
- **Dekode byte dengan endianness dan lebar yang eksplisit.** Spesifikasi Environmental Sensing memakai nilai 16-bit little-endian dengan faktor skala 0,01. `Endian.big` atau `getUint16` pada nilai signed yang salah akan diam-diam menghasilkan angka sampah yang tampak masuk akal.
- **Utamakan `withoutResponse: false` untuk penulisan konfigurasi.** Respons ATT adalah satu-satunya konfirmasi bahwa firmware menerima nilai; penulisan fire-and-forget menyembunyikan penolakan dan balapan pemutusan koneksi.
- **Batalkan langganan sebelum memutus koneksi.** Membatalkan listener `device.connectionState` setelah memanggil `disconnect()` dapat balapan dengan peristiwa pemutusan; layanan dalam tutorial ini membatalkan semua langganan terlebih dahulu dan membersihkan referensi karakteristik saat terputus.
- **Gunakan `device.cancelWhenDisconnected(subscription)` untuk listener berumur panjang.** Fitur ini membuat `flutter_blue_plus` otomatis membatalkan langganan saat koneksi berakhir, praktis untuk listener notifikasi yang hidup lebih lama dari satu layar.
- **Minta MTU lebih besar hanya saat diperlukan.** `device.requestMtu(247)` mengurangi fragmentasi paket untuk tulisan yang lebih besar, tetapi tidak semua periferal menerima permintaan itu; periksa MTU yang dikembalikan alih-alih menganggapnya berhasil.

## Langkah Berikutnya

- Baca [panduan platform channel dan integrasi native Flutter](../guides/flutter-platform-channels-native-integration-guide_id.md) bila Anda butuh kemampuan di luar plugin yang tersedia, seperti filter BLE native kustom.
- Tinjau [panduan pengerasan keamanan Flutter](../guides/flutter-security-hardening-guide_id.md) untuk melindungi data perangkat sensitif dan kredensial pairing.
- Lanjutkan dengan [silabus rekayasa produksi Flutter](../syllabi/flutter-production-engineering-syllabus_id.md) untuk membahas rilis, pemantauan, dan pelaporan crash bagi aplikasi yang terhubung ke perangkat keras.
- Berlatih dengan menambahkan layanan kedua ke aplikasi — misalnya Battery Service (`0x180F`) — dan menampilkan level baterai periferal di samping bacaan sensor.

## Kesimpulan

Anda kini memiliki aplikasi pendamping BLE lengkap di Flutter: izin platform dideklarasikan untuk Android 12+ dan iOS, alur pindai yang difilter berdasarkan UUID layanan, penemuan GATT dengan validasi, dekoder little-endian untuk nilai sensor signed dan unsigned, langganan notifikasi yang diisi pembacaan awal, penulisan konfigurasi yang andal, serta siklus hidup koneksi yang dibersihkan dengan benar. Logika BLE berada dalam satu kelas layanan, sehingga Anda dapat memakainya ulang dengan sensor lain cukup dengan mengubah UUID dan faktor skala dekoder. Dari sini, tambahkan logika sambung ulang dengan backoff dan pemindaian latar belakang hanya jika produk Anda benar-benar membutuhkannya — keduanya menambah kompleksitas dan pembatasan platform yang sebaiknya dibenarkan oleh kebutuhan nyata.
