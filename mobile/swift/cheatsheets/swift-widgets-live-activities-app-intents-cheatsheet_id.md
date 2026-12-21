---
title: "Cheat Sheet Widget, Live Activity, dan App Intents Swift"
description: "Referensi cepat untuk timeline dan family WidgetKit, widget interaktif, Live Activity ActivityKit dengan layout Dynamic Island, App Intents untuk Siri dan Shortcuts, serta kontrol Control Center."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Widget, Live Activity, dan App Intents Swift

## Tabel Referensi Cepat

| Aksi | Perintah / Kode | Deskripsi |
|------|-----------------|-----------|
| Mendaftarkan widget | `struct DeliveryWidget: Widget` | Titik masuk untuk satu jenis widget |
| Mengelompokkan widget dan activity | `struct DeliveryWidgets: WidgetBundle` | Satu akar `@main` untuk beberapa widget |
| Mendeklarasikan entri timeline | `struct DeliveryEntry: TimelineEntry` | Data snapshot yang dirender widget |
| Sumber data statis | `TimelineProvider` | Kontrol `Timeline` penuh tanpa konfigurasi |
| Sumber data yang dapat dikonfigurasi | `AppIntentTimelineProvider` | Provider async yang digerakkan pilihan pengguna |
| Mengikat intent ke widget | `AppIntentConfiguration(kind:intent:provider:content:)` | Membuat widget dapat dikonfigurasi pengguna |
| Menjadwalkan refresh berikutnya | `Timeline(entries:policy:)` | `.after`, `.atEnd`, atau `.never` |
| Reload dari aplikasi | `WidgetCenter.shared.reloadTimelines(ofKind:)` | Meminta entri baru untuk satu kind |
| Membatasi ukuran yang didukung | `.supportedFamilies([.systemSmall, .systemMedium])` | Membatasi family widget yang tersedia |
| Background wajib iOS 17 | `.containerBackground(for: .widget)` | Mengisi kanvas widget |
| Memilih layout per ukuran | `@Environment(\\.widgetFamily)` | Bercabang berdasarkan family di dalam view |
| Deep link seluruh widget | `.widgetURL(URL(string: "delivery://"))` | Membuka aplikasi pada rute tertentu |
| Deep link subview | `Link(destination:)` | Area yang dapat diketuk di dalam widget |
| Tombol widget interaktif | `Button(intent: CompleteDeliveryIntent())` | Menjalankan intent tanpa membuka aplikasi |
| Mendeklarasikan App Intent | `struct StartDeliveryIntent: AppIntent` | Titik masuk bersama untuk Siri, Shortcuts, widget |
| Meminta input | `@Parameter(title: "Tracking Number")` | Parameter yang muncul di Shortcuts dan konfigurasi |
| Daftar opsi dinamis | `AppEntity` plus `EntityQuery` | Menyediakan nilai pilihan untuk sebuah parameter |
| Menyediakan frasa ucapan | `AppShortcutsProvider` | Aksi Shortcuts dan Siri tanpa setup |
| Mendeklarasikan data Live Activity | `ActivityAttributes` | Atribut statis dengan sebuah `ContentState` |
| Memulai activity | `Activity.request(attributes:content:pushType:)` | Membuat presentasi Lock Screen |
| Memperbarui konten live | `await activity.update(ActivityContent(...))` | Mengirim `ContentState` baru |
| Mengakhiri activity | `await activity.end(_:dismissalPolicy:)` | State akhir plus waktu penutupan |
| Merender activity | `ActivityConfiguration(for:)` | View Lock Screen dengan closure `dynamicIsland` |
| Menerima token APNs | `activity.pushTokenUpdates` | Async sequence token per activity |
| Menyimulasikan push activity | `xcrun simctl push booted <bundle-id> payload.apns` | Menyuntikkan push uji ke simulator |
| Menambah kontrol Control Center | `struct StartDeliveryControl: ControlWidget` | Kontrol di Control Center dan Lock Screen |

## Perintah Umum

### Membangun dan Menjalankan Widget Extension

```bash
# Build target aplikasi bersama widget extension-nya
xcodebuild -scheme Delivery \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  build

# Jalankan aplikasi host agar intent interaktif punya proses berjalan
xcrun simctl launch booted com.example.delivery

# Pastikan bundle identifier widget extension sudah terpasang
xcrun simctl listapps booted | grep -i widget
```

### Streaming Log Widget dan Activity

```bash
# Amati daemon widget saat ia meminta timeline
xcrun simctl spawn booted log stream --predicate 'process == "chronod"'

# Filter pesan WidgetKit berdasarkan subsystem
xcrun simctl spawn booted log stream --predicate 'subsystem == "com.apple.WidgetKit"'

# Amati pembaruan ActivityKit di Lock Screen
xcrun simctl spawn booted log stream --predicate 'subsystem == "com.apple.ActivityKit"'
```

### Menyimulasikan Push Update ActivityKit

```bash
# Kirim payload update yang telah disiapkan ke Live Activity yang berjalan
xcrun simctl push booted com.example.delivery activity-update.apns

# Kirim payload end dan amati activity menutup
xcrun simctl push booted com.example.delivery activity-end.apns
```

### Memverifikasi Entitlement dan Metadata Extension

```bash
# Periksa bahwa aplikasi mendeklarasikan dukungan Live Activity
plutil -p "$(xcrun simctl get_app_container booted com.example.delivery app)/Info.plist" | grep -i LiveActivities

# Cetak container App Group yang dipakai bersama widget extension
xcrun simctl get_app_container booted com.example.delivery groups

# Pastikan extension point identifier milik widget extension
plutil -p "$(xcrun simctl get_app_container booted com.example.delivery app)/PlugIns/DeliveryWidget.appex/Info.plist" | grep -A2 NSExtensionPointIdentifier
```

### Menjalankan Pengujian Widget dan Intent

```bash
# Jalankan hanya target pengujian widget extension
xcodebuild test -scheme Delivery \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:DeliveryWidgetTests

# Erase simulator saat snapshot timeline lama terus muncul
xcrun simctl erase "iPhone 16"
```

## Potongan Kode

### Entri Timeline dan TimelineProvider

```swift
import WidgetKit

struct DeliveryEntry: TimelineEntry {
    let date: Date
    let status: DeliveryStatus
    let eta: Date
}

struct DeliveryProvider: TimelineProvider {
    func placeholder(in context: Context) -> DeliveryEntry {
        DeliveryEntry(date: .now, status: .inTransit, eta: .now.addingTimeInterval(1800))
    }

    func getSnapshot(in context: Context, completion: @escaping (DeliveryEntry) -> Void) {
        completion(DeliveryEntry(date: .now, status: .inTransit, eta: .now.addingTimeInterval(600)))
    }

    func getTimeline(in context: Context, completion: @escaping (Timeline<DeliveryEntry>) -> Void) {
        let entry = DeliveryEntry(date: .now, status: .inTransit, eta: .now.addingTimeInterval(1800))
        let refresh = Calendar.current.date(byAdding: .minute, value: 15, to: .now) ?? .now
        completion(Timeline(entries: [entry], policy: .after(refresh)))
    }
}
```

### Konfigurasi Widget Statis dan Family

```swift
struct DeliveryWidget: Widget {
    var body: some WidgetConfiguration {
        StaticConfiguration(kind: "DeliveryWidget", provider: DeliveryProvider()) { entry in
            DeliveryWidgetView(entry: entry)
        }
        .configurationDisplayName("Delivery Status")
        .description("Track the active delivery at a glance.")
        .supportedFamilies([.systemSmall, .systemMedium, .accessoryRectangular])
    }
}
```

### Widget Bundle untuk Widget dan Live Activity

```swift
@main
struct DeliveryWidgets: WidgetBundle {
    var body: some Widget {
        DeliveryWidget()
        DeliveryLiveActivity()
    }
}
```

Hanya satu tipe di dalam extension yang boleh memakai `@main`, dan itu harus bundle-nya ketika extension mengirim lebih dari satu widget atau sebuah activity.

### Widget yang Dapat Dikonfigurasi dengan App Intent Timeline Provider

```swift
struct DeliveryIntentProvider: AppIntentTimelineProvider {
    func placeholder(in context: Context) -> DeliveryEntry {
        DeliveryEntry(date: .now, status: .inTransit, eta: .now.addingTimeInterval(1800))
    }

    func snapshot(for configuration: SelectRouteIntent, in context: Context) async -> DeliveryEntry {
        let status = await RouteCache.shared.status(for: configuration.route.id)
        return DeliveryEntry(date: .now, status: status, eta: .now.addingTimeInterval(900))
    }

    func timeline(for configuration: SelectRouteIntent, in context: Context) async -> Timeline<DeliveryEntry> {
        let status = await RouteCache.shared.status(for: configuration.route.id)
        let entry = DeliveryEntry(date: .now, status: status, eta: .now.addingTimeInterval(900))
        return Timeline(entries: [entry], policy: .after(Date().addingTimeInterval(300)))
    }
}

struct ConfigurableDeliveryWidget: Widget {
    var body: some WidgetConfiguration {
        AppIntentConfiguration(
            kind: "ConfigurableDeliveryWidget",
            intent: SelectRouteIntent.self,
            provider: DeliveryIntentProvider()
        ) { entry in
            DeliveryWidgetView(entry: entry)
        }
        .configurationDisplayName("Route Delivery")
        .description("Pick a route and follow its current delivery.")
        .supportedFamilies([.systemMedium])
    }
}
```

### Layout Widget per Family dengan Environment widgetFamily

```swift
struct DeliveryWidgetView: View {
    @Environment(\.widgetFamily) private var family
    let entry: DeliveryEntry

    var body: some View {
        switch family {
        case .accessoryInline:
            Text("\(entry.status.label) · \(entry.eta, style: .time)")
        case .accessoryRectangular:
            VStack(alignment: .leading) {
                Label(entry.status.label, systemImage: entry.status.symbol)
                Text(entry.eta, style: .timer)
            }
        case .systemSmall:
            VStack(alignment: .leading, spacing: 4) {
                Image(systemName: entry.status.symbol)
                    .font(.title2)
                Text(entry.status.label)
                    .font(.caption)
            }
        default:
            HStack {
                Label(entry.status.label, systemImage: entry.status.symbol)
                Spacer()
                Text(entry.eta, style: .timer)
            }
        }
    }
}
```

### Tombol Widget Interaktif dengan App Intent

```swift
struct DeliveryActionView: View {
    let entry: DeliveryEntry

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Label(entry.status.label, systemImage: entry.status.symbol)
                .font(.headline)
            Text(entry.eta, style: .timer)
                .font(.caption)
                .foregroundStyle(.secondary)
            Spacer(minLength: 0)
            Button(intent: CompleteDeliveryIntent(trackingNumber: "A-1042")) {
                Label("Delivered", systemImage: "checkmark.circle")
            }
            .buttonStyle(.bordered)
        }
        .containerBackground(.fill.tertiary, for: .widget)
        .widgetURL(URL(string: "delivery://order/A-1042"))
    }
}
```

### App Intent dengan Parameter dan perform()

```swift
import AppIntents

struct CompleteDeliveryIntent: AppIntent {
    static var title: LocalizedStringResource = "Complete Delivery"
    static var description = IntentDescription("Marks a delivery as delivered and refreshes the widget.")

    @Parameter(title: "Tracking Number")
    var trackingNumber: String

    func perform() async throws -> some IntentResult {
        try await DeliveryStore.shared.markDelivered(trackingNumber)
        WidgetCenter.shared.reloadTimelines(ofKind: "DeliveryWidget")
        return .result()
    }
}
```

Tombol widget interaktif menjalankan intent di proses aplikasi, jadi tipe intent harus dikompilasi ke target aplikasi sekaligus widget extension.

### Opsi Parameter Dinamis dengan AppEntity dan EntityQuery

```swift
struct RouteEntity: AppEntity {
    static var typeDisplayRepresentation = TypeDisplayRepresentation(name: "Route")
    static var defaultQuery = RouteEntityQuery()

    let id: String

    var displayRepresentation: DisplayRepresentation {
        DisplayRepresentation(title: "Route \(id)")
    }
}

struct RouteEntityQuery: EntityQuery {
    func entities(for identifiers: [String]) async throws -> [RouteEntity] {
        await RouteCache.shared.routes().filter { identifiers.contains($0.id) }
    }

    func suggestedEntities() async throws -> [RouteEntity] {
        await RouteCache.shared.routes()
    }

    func defaultResult() async -> RouteEntity? {
        await RouteCache.shared.routes().first
    }
}

struct SelectRouteIntent: WidgetConfigurationIntent {
    static var title: LocalizedStringResource = "Select Route"

    @Parameter(title: "Route")
    var route: RouteEntity
}
```

### App Shortcuts Provider dengan Frasa Ucapan

```swift
struct StartDeliveryIntent: AppIntent {
    static var title: LocalizedStringResource = "Start Next Delivery"

    func perform() async throws -> some IntentResult & ProvidesDialog {
        let route = try await DeliveryStore.shared.startNextRoute()
        return .result(dialog: "Started route \(route.id).")
    }
}

struct DeliveryShortcuts: AppShortcutsProvider {
    static var appShortcuts: [AppShortcut] {
        AppShortcut(
            intent: StartDeliveryIntent(),
            phrases: [
                "Start the next delivery in \(.applicationName)",
                "Start route in \(.applicationName)"
            ],
            shortTitle: "Start Delivery",
            systemImageName: "shippingbox"
        )
    }
}
```

### ActivityAttributes dan ContentState

```swift
import ActivityKit

struct DeliveryActivityAttributes: ActivityAttributes {
    struct ContentState: Codable, Hashable {
        var status: DeliveryStatus
        var eta: Date
    }

    let orderId: String
    let courierName: String
}
```

### Presentasi Lock Screen dan Dynamic Island

```swift
struct DeliveryLiveActivity: Widget {
    var body: some WidgetConfiguration {
        ActivityConfiguration(for: DeliveryActivityAttributes.self) { context in
            HStack {
                Label(context.state.status.label, systemImage: context.state.status.symbol)
                Spacer()
                Text(context.state.eta, style: .timer)
                    .monospacedDigit()
            }
            .padding()
            .activityBackgroundTint(.black.opacity(0.6))
            .activitySystemActionForegroundColor(.white)
        } dynamicIsland: { context in
            DynamicIsland {
                DynamicIslandExpandedRegion(.leading) {
                    Label("Courier", systemImage: "truck.box")
                }
                DynamicIslandExpandedRegion(.trailing) {
                    Text(context.state.eta, style: .timer)
                        .monospacedDigit()
                }
                DynamicIslandExpandedRegion(.bottom) {
                    Text(context.attributes.courierName)
                        .font(.caption)
                }
            } compactLeading: {
                Image(systemName: context.state.status.symbol)
            } compactTrailing: {
                Text(context.state.eta, style: .timer)
                    .monospacedDigit()
            } minimal: {
                Image(systemName: context.state.status.symbol)
            }
            .widgetURL(URL(string: "delivery://order/\(context.attributes.orderId)"))
            .keylineTint(.orange)
        }
    }
}
```

### Memulai Live Activity dan Mengumpulkan Push Token

```swift
final class LiveActivityController {
    private var tokenTasks: [Task<Void, Never>] = []

    func start(orderId: String, courier: String, eta: Date) throws {
        let attributes = DeliveryActivityAttributes(orderId: orderId, courierName: courier)
        let state = DeliveryActivityAttributes.ContentState(status: .confirmed, eta: eta)
        let activity = try Activity.request(
            attributes: attributes,
            content: ActivityContent(state: state, staleDate: eta),
            pushType: .token
        )

        tokenTasks.append(Task {
            for await token in activity.pushTokenUpdates {
                let hex = token.map { String(format: "%02x", $0) }.joined()
                await PushRegistry.shared.register(activityId: activity.id, token: hex)
            }
        })
    }
}
```

### Memperbarui dan Mengakhiri Live Activity

```swift
extension LiveActivityController {
    func update(orderId: String, status: DeliveryStatus, eta: Date) async {
        guard let activity = Activity<DeliveryActivityAttributes>.activities
            .first(where: { $0.attributes.orderId == orderId }) else { return }

        let state = DeliveryActivityAttributes.ContentState(status: status, eta: eta)
        await activity.update(ActivityContent(state: state, staleDate: Date().addingTimeInterval(900)))
    }

    func finish(orderId: String, eta: Date) async {
        guard let activity = Activity<DeliveryActivityAttributes>.activities
            .first(where: { $0.attributes.orderId == orderId }) else { return }

        let state = DeliveryActivityAttributes.ContentState(status: .delivered, eta: eta)
        await activity.end(
            ActivityContent(state: state, staleDate: nil),
            dismissalPolicy: .after(Date().addingTimeInterval(120))
        )
    }
}
```

### Payload Push Live Activity

```json
{
  "aps": {
    "event": "update",
    "timestamp": 1766376000,
    "content-state": {
      "status": "inTransit",
      "eta": 1766377800
    },
    "stale-date": 1766379600,
    "relevance-score": 100,
    "alert": {
      "title": "Delivery updated",
      "body": "The courier is one stop away."
    }
  }
}
```

`event` bernilai `update` atau `end`, dan field waktu di level teratas memakai detik epoch Unix. Tanggal yang bersarang di dalam `content-state` justru mengikuti strategi `JSONEncoder` bawaan, yang menghitung detik sejak tanggal referensi 2001; modelkan field tersebut sebagai `Double` atau kirim string yang sudah diformat agar payload cocok dengan bentuk hasil decode.

### Tombol Control Widget untuk Control Center

```swift
import WidgetKit
import AppIntents

struct StartDeliveryControl: ControlWidget {
    var body: some ControlWidgetConfiguration {
        StaticControlConfiguration(kind: "com.example.delivery.control.start") {
            ControlWidgetButton(action: StartDeliveryIntent()) {
                Label("Start Delivery", systemImage: "shippingbox")
            }
        }
        .displayName("Start Delivery")
        .description("Starts the next queued delivery.")
    }
}
```

### Preview SwiftUI untuk Widget

```swift
#Preview(as: .systemMedium) {
    DeliveryWidget()
} timeline: {
    DeliveryEntry(date: .now, status: .inTransit, eta: .now.addingTimeInterval(900))
    DeliveryEntry(date: .now, status: .delivered, eta: .now)
}
```

`#Preview(as:)` hanya menerima family yang dideklarasikan di `supportedFamilies`, jadi tambahkan `.systemMedium` di sana sebelum mem-preview ukuran tersebut.
