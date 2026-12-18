---
title: "Building a Bluetooth Low Energy Companion App with Flutter"
description: "Build a production-ready Bluetooth Low Energy companion app in Flutter with flutter_blue_plus: platform permissions, device scanning, GATT service discovery, characteristic decoding, notifications, and resilient connection management."
category: "mobile"
technology: "flutter"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Building a Bluetooth Low Energy Companion App with Flutter

## Summary

This tutorial walks through building a Flutter companion app that talks to a Bluetooth Low Energy (BLE) environmental sensor. You will scan for peripherals advertising a known service UUID, connect, discover the GATT tree, read and subscribe to temperature and humidity characteristics, decode little-endian payloads, and write a report-interval command back to the device.

The result is a small two-screen app — a scan page and a live readings page — with the BLE layer isolated in a reusable service class that handles permissions, timeouts, disconnects, and malformed payloads without leaking subscriptions.

## Target Audience

- Flutter developers who have shipped apps backed by REST or Firebase and now need to talk to hardware over BLE.
- Mobile engineers building companion apps for wearables, sensors, or smart-home devices.
- Expected developer level: **Advanced** (comfortable with `Stream`, `StreamSubscription`, `StatefulWidget`, and platform manifest configuration).

## Prerequisites

- Flutter 3.19 or newer, with a physical Android device (API 21+) or iPhone (iOS 13+). BLE does not work reliably on emulators or simulators.
- A physical BLE peripheral to test against — a sensor, a development board, or a second phone running a GATT server app such as nRF Connect.
- Android Studio and/or Xcode configured for the target platform.
- Working knowledge of Dart async programming and widget lifecycle methods.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain the BLE central/peripheral roles and the GATT hierarchy of services, characteristics, and descriptors.
- Declare the correct Android 12+ and iOS permissions for scanning and connecting.
- Scan with `flutter_blue_plus`, filter by service UUID, deduplicate results, and stop scanning at the right time.
- Connect to a peripheral, discover services, and locate the characteristics you need.
- Subscribe to characteristic notifications and decode little-endian sensor payloads.
- Write configuration commands back to a characteristic reliably.
- Handle adapter state changes, disconnects, timeouts, and permission failures cleanly.
- Verify the integration with nRF Connect and the device logs.

## Context and Motivation

Most Flutter apps exchange data through HTTP or a realtime database, but a whole class of products depends on hardware that sits a few meters away: fitness trackers, glucose monitors, bike sensors, smart locks, and industrial probes. Those devices speak Bluetooth Low Energy, and the phone is the **central** that drives every interaction.

BLE is not a request/response protocol like HTTP. The peripheral advertises, the central scans, connections are negotiated, and data lives behind a GATT tree that is discovered after connecting. Notifications arrive asynchronously, disconnects happen without warning, and Android and iOS disagree about which permissions are required. Handling those realities up front is what separates a demo that works on one test device from a companion app that survives production.

## Core Content

### Understanding BLE Roles and the GATT Model

A BLE peripheral broadcasts small advertisement packets to announce its presence and, optionally, the service UUIDs it implements. A **central** — your phone — scans those advertisements and opens a connection. Once connected, the peripheral exposes its data as a **GATT** (Generic Attribute Profile) hierarchy:

- A **service** groups related functionality and is identified by a UUID (for example `0x181A` for Environmental Sensing).
- A **characteristic** holds a single value inside a service (for example `0x2A6E` for Temperature).
- A **descriptor** describes a characteristic, such as its user-facing name or whether notifications are enabled.

Each characteristic advertises properties that determine the legal operations: `read`, `write`, `writeWithoutResponse`, `notify`, and `indicate`. Sending a command to a characteristic that does not declare `write` fails at the protocol level, so your app should inspect properties before offering an action.

Adopted 16-bit UUIDs are shorthand for the Bluetooth base UUID `0000xxxx-0000-1000-8000-00805F9B34FB`. The demo sensor in this tutorial exposes:

| Characteristic | UUID | Properties | Payload encoding |
|-------------------------|---------------------------|------------------|--------------------------------------------|
| Temperature | `0x2A6E` | Read, Notify | Signed 16-bit little-endian, 0.01 °C units |
| Humidity | `0x2A6F` | Read, Notify | Unsigned 16-bit little-endian, 0.01 %RH |
| Report Interval Command | Vendor 128-bit UUID | Write | Unsigned 16-bit little-endian, seconds |

The vendor command characteristic uses a 128-bit UUID such as `8F560001-2D4C-4B1E-9A55-6C0F2D1C7A10` because no adopted characteristic describes it well. Always confirm the exact UUIDs and byte layout against the peripheral's firmware documentation — guessing endianness or scale factors is the most common source of wrong readings.

### Configuring Android and iOS Permissions

Android 12 (API 31) split Bluetooth access into runtime permissions. `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` replace the old install-time permissions on modern devices, while older versions still require `ACCESS_FINE_LOCATION` to scan. Add the following to `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Android 12+ runtime permissions -->
    <uses-permission
        android:name="android.permission.BLUETOOTH_SCAN"
        android:usesPermissionFlags="neverForLocation" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

    <!-- Android 11 and below -->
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
    <!-- ... application block ... -->
</manifest>
```

Setting `neverForLocation` tells Android your app does not derive physical location from Bluetooth beacons, which avoids requesting location permission on Android 12+. If your app does use BLE to infer location, remove that flag and request `ACCESS_FINE_LOCATION` instead.

On iOS, add a usage description to `ios/Runner/Info.plist`:

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>This app connects to your environmental sensor to display live readings.</string>
```

For iOS 12 and older you would also add `NSBluetoothPeripheralUsageDescription`, but modern Flutter supports iOS 13 and above. The `flutter_blue_plus` plugin triggers the system permission dialogs when scanning or connecting begins, but you should still surface a clear message when the user has permanently denied access and must re-enable it in Settings.

### Adding flutter_blue_plus to the Project

Add the plugin to `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_blue_plus: ^1.35.0
```

Then run:

```bash
flutter pub get
```

The plugin requires Android `minSdkVersion` 21 or newer; check `android/app/build.gradle` (or `build.gradle.kts`) and raise it if the project still targets 19. On Android you can also request a larger ATT MTU after connecting (`device.requestMtu(247)`) to reduce the number of packets needed for larger writes — the plugin negotiates 23 bytes by default, which is plenty for the two-byte sensor payloads in this tutorial.

### Scanning for Peripherals

Scanning is a stream, not a single call. `FlutterBluePlus.scanResults` emits batches of `ScanResult` objects while a scan is active, and `FlutterBluePlus.isScanning` reports when the scan has stopped. Two rules keep scans reliable:

- Pass the service UUID you care about via `withServices`. The filter reduces radio noise and, on Android, is applied by the platform's scan settings.
- Always give the scan a short timeout (8–10 seconds is typical) and stop scanning before connecting. Keeping the radio scanning while connected wastes battery and slows discovery on many Android devices.

Because the same peripheral can appear in many result batches with a changing RSSI, deduplicate by `device.remoteId` and keep the latest entry, then sort by signal strength so the closest device appears first.

### Connecting and Discovering Services

`device.connect(timeout: ...)` establishes the connection. If the peripheral is out of range it throws a `FlutterBluePlusException` after the timeout — treat that as a normal UI state, not a crash. Immediately after connecting, call `device.discoverServices()` to retrieve the GATT tree. The result is a list of `BluetoothService` objects, each containing `characteristics`, each of which exposes `uuid`, `properties`, `read()`, `write()`, `setNotifyValue()`, and `onValueReceived`.

Find the service by UUID rather than by list index, and verify that every required characteristic exists before enabling notifications. A peripheral running older firmware may advertise the service while missing a characteristic; failing early with a clear error is far better than a null-check crash on first use.

### Reading and Decoding Sensor Characteristics

Characteristic reads return `List<int>` — a raw byte array with no type information. The Environmental Sensing specification defines Temperature (`0x2A6E`) as a signed 16-bit integer in units of 0.01 °C, and Humidity (`0x2A6F`) as an unsigned 16-bit integer in units of 0.01 %RH, both encoded little-endian. Decode them with `ByteData.sublistView`:

- Copy the incoming list into a `Uint8List` so you can build a `ByteData` view over it.
- Check `length >= 2` before decoding; a short payload should raise a `FormatException` you can log and drop.
- Use `getInt16(0, Endian.little)` for temperature and `getUint16(0, Endian.little)` for humidity.
- Multiply by `0.01` after decoding, never before — integer arithmetic avoids rounding drift.

A reading of `2315` from the temperature characteristic becomes `23.15 °C`; a humidity value of `4820` becomes `48.20 %RH`. Negative temperatures are represented in two's complement, which `getInt16` handles for you.

### Subscribing to Notifications

Polling characteristics over BLE is slow and battery-hungry. Instead, enable notifications with `characteristic.setNotifyValue(true)` and listen to `characteristic.onValueReceived`. The peripheral then pushes new values whenever its measurement changes or its report interval elapses — the device's firmware controls the cadence.

A robust subscription sequence looks like this:

1. Read both characteristics once to seed the UI immediately after connecting.
2. Attach listeners to `onValueReceived` for both characteristics before enabling notifications, so a fast first notification is not lost.
3. Enable notifications on each characteristic with `await setNotifyValue(true)`.
4. Emit a combined `SensorReading` whenever either characteristic updates, using the most recent value of the other.

Note that `onValueReceived` fires only for notifications and indications, not for values returned by `read()`. Your service class should therefore store the read result as the initial "last value" before turning notifications on.

### Writing Configuration Commands

The report interval characteristic is write-only. `characteristic.write(payload, withoutResponse: false)` sends the bytes and waits for the ATT write response, so failures (disconnected device, missing permission, value rejected by firmware) surface as exceptions. Keep `withoutResponse` at `false` for commands where confirmation matters; `true` is faster but gives you no error signal.

Encode the payload with the same care you use when decoding: a 16-bit interval in seconds becomes two little-endian bytes, clamped to the range the firmware accepts (1–3600 seconds here). Document the byte contract beside the characteristic UUID so the next developer does not have to reverse-engineer it from firmware source.

### Managing Connection State and Teardown

`device.connectionState` emits `BluetoothConnectionState.connected` and `disconnected`. Listen to it so the UI can show a banner when the link drops, and clear cached characteristic references on disconnect — writing to a characteristic from a dead connection throws. `flutter_blue_plus` also offers `device.cancelWhenDisconnected(subscription)` to automatically cancel listeners tied to the device.

Teardown order matters. Cancel streaming subscriptions first, then clear stored characteristic references, then call `device.disconnect()`. If your `StatefulWidget` owns the service, disconnect in `dispose()` and guard every `setState` with a `mounted` check, because a disconnect can complete after the page has been popped.

### Testing Against a Real Sensor

Install nRF Connect (Android/iOS) and scan for your peripheral. Open its GATT table and confirm the service and characteristic UUIDs match your constants, then tap the notify icon on the temperature characteristic and watch the raw bytes update. This verifies the hardware side before you debug Dart code.

For the Flutter side, run the app on a physical device and enable plugin logging:

```bash
flutter run -d <device-id>
```

```dart
// In main.dart during development
FlutterBluePlus.setLogLevel(LogLevel.verbose);
```

If a scan finds nothing, check in this order: Bluetooth is on, runtime permissions are granted, the peripheral is advertising (not already connected to another phone), and the service UUID filter matches the advertisement. Many peripherals stop advertising once connected, so disconnect from nRF Connect before scanning from your app.

## Code Examples

The app is split into four files under `lib/`. The service class contains all BLE logic so the widgets stay thin.

### Complete SensorBleService Implementation

```dart
// lib/ble/sensor_ble_service.dart
import 'dart:async';
import 'dart:typed_data';

import 'package:flutter/foundation.dart';
import 'package:flutter_blue_plus/flutter_blue_plus.dart';

/// UUIDs exposed by the demo environmental sensor.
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
      // startScan returns immediately; wait until the timeout stops the scan.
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
        throw StateError('Environmental sensing service not found');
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
        throw StateError('Temperature or humidity characteristic missing');
      }

      // Attach listeners before enabling notifications so no value is missed.
      _subscriptions.add(_temperature!.onValueReceived.listen(_onTemperature));
      _subscriptions.add(_humidity!.onValueReceived.listen(_onHumidity));

      // Seed values so the UI has data immediately after connecting.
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
      debugPrint('Dropping malformed sensor payload: $error');
    }
  }

  static double decodeTemperature(List<int> bytes) =>
      _decodeSigned16(bytes) * 0.01;

  static double decodeHumidity(List<int> bytes) =>
      _decodeUnsigned16(bytes) * 0.01;

  static int _decodeSigned16(List<int> bytes) {
    if (bytes.length < 2) {
      throw const FormatException('Expected at least 2 bytes for sint16');
    }
    return ByteData.sublistView(Uint8List.fromList(bytes))
        .getInt16(0, Endian.little);
  }

  static int _decodeUnsigned16(List<int> bytes) {
    if (bytes.length < 2) {
      throw const FormatException('Expected at least 2 bytes for uint16');
    }
    return ByteData.sublistView(Uint8List.fromList(bytes))
        .getUint16(0, Endian.little);
  }

  Future<void> setReportInterval(Duration interval) async {
    final characteristic = _command;
    if (characteristic == null) {
      throw StateError('Command characteristic is not available');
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
        debugPrint('Ignoring disconnect error: $error');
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

### Scan Page Widget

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
            _message = 'Bluetooth is off. Enable it and scan again.';
          });
        }
        return;
      }

      final results = await widget.ble.scan();
      if (!mounted) return;
      setState(() {
        _results = results;
        if (results.isEmpty) {
          _message = 'No matching sensors found. Move closer and retry.';
        }
      });
    } on FlutterBluePlusException catch (error) {
      if (mounted) {
        setState(() => _message = 'Scan failed: ${error.description}');
      }
    } catch (error) {
      if (mounted) {
        setState(() => _message = 'Scan failed: $error');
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
        SnackBar(content: Text('Could not connect: $error')),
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
      appBar: AppBar(title: const Text('Sensor Scanner')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: Row(
              children: [
                Expanded(
                  child: Text(
                    _message ?? 'Scan for nearby environmental sensors.',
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
                  label: Text(_scanning ? 'Scanning' : 'Scan'),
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

### Live Readings Page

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
          _commandError = 'Could not update report interval: $error';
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
              title: Text(connected ? 'Connected' : 'Disconnected'),
              subtitle: Text(widget.device.remoteId.str),
            ),
          ),
          const SizedBox(height: 16),
          if (reading == null)
            const Text('Waiting for the first sensor payload...')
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
            Text('Updated ${reading.timestamp.toLocal()}'),
          ],
          const SizedBox(height: 24),
          Text('Report interval: ${_interval.inSeconds} s'),
          Slider(
            value: _interval.inSeconds.toDouble(),
            min: 1,
            max: 60,
            divisions: 59,
            label: '${_interval.inSeconds} s',
            onChanged: (value) {
              setState(() => _interval = Duration(seconds: value.round()));
            },
          ),
          FilledButton(
            onPressed: connected ? _sendInterval : null,
            child: const Text('Apply interval'),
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

### Application Entry Point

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

## Key Insights

- **Filter scans by service UUID and stop scanning before connecting.** A scan that runs during connection setup competes with the connection procedure for the radio and slows service discovery, especially on Android.
- **Read once, then notify.** `onValueReceived` never fires for `read()` results, so seed the last-known values with a read before enabling notifications or the UI stays empty until the device's next report interval.
- **Treat permission denial and Bluetooth-off as UI states.** Checking `FlutterBluePlus.adapterState` before scanning produces a helpful message instead of an opaque plugin exception; `FlutterBluePlusException` carries a `description` that is safe to show or log.
- **Decode bytes with explicit endianness and width.** The Environmental Sensing spec uses little-endian 16-bit values with 0.01 scale factors. A wrong `Endian.big` or `getUint16` on a signed value silently produces plausible-looking garbage.
- **Prefer `withoutResponse: false` for configuration writes.** The ATT response is your only confirmation the firmware accepted the value; fire-and-forget writes hide rejections and disconnect races.
- **Cancel subscriptions before disconnecting.** Cancelling a `device.connectionState` listener after calling `disconnect()` can race with the disconnect event; the service in this tutorial cancels all subscriptions first and clears characteristic references on disconnect.
- **Use `device.cancelWhenDisconnected(subscription)` for long-lived listeners.** It lets `flutter_blue_plus` cancel a subscription automatically when the connection ends, which is convenient for notification listeners that outlive a single screen.
- **Request a larger MTU only when you need it.** `device.requestMtu(247)` reduces packet fragmentation for larger writes, but not every peripheral accepts the request; check the returned MTU instead of assuming it succeeded.

## Next Steps

- Read the [Flutter platform channels and native integration guide](../guides/flutter-platform-channels-native-integration-guide.md) when you need capabilities beyond published plugins, such as custom native BLE filters.
- Review the [Flutter security hardening guide](../guides/flutter-security-hardening-guide.md) for protecting sensitive device data and pairing credentials.
- Continue with the [Flutter production engineering syllabus](../syllabi/flutter-production-engineering-syllabus.md) to cover release, monitoring, and crash reporting for hardware-connected apps.
- Practice by adding a second service to the app — for example Battery Service (`0x180F`) — and displaying the peripheral's battery level alongside the sensor readings.

## Conclusion

You now have a complete BLE companion app in Flutter: platform permissions declared for Android 12+ and iOS, a scan flow filtered by service UUID, GATT discovery with validation, little-endian decoders for signed and unsigned sensor values, notification subscriptions seeded by an initial read, a reliable configuration write, and a connection lifecycle that tears down cleanly. The BLE logic lives in one service class, so you can reuse it with a different sensor simply by changing the UUIDs and decoder scale factors. From here, add reconnect-with-backoff logic and background scanning only if your product truly needs them — both add complexity and platform restrictions that are best justified by a concrete use case.
