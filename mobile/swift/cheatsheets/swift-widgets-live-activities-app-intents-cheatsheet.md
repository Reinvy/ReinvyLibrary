---
title: "Swift Widgets, Live Activities, and App Intents Cheat Sheet"
description: "A quick reference for WidgetKit timelines and families, interactive widgets, ActivityKit Live Activities with Dynamic Island layouts, App Intents for Siri and Shortcuts, and Control Center controls."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Swift Widgets, Live Activities, and App Intents Cheat Sheet

## Quick Reference Table

| Action | Command / Code | Description |
|--------|----------------|-------------|
| Register a widget | `struct DeliveryWidget: Widget` | Entry point for one widget kind |
| Group widgets and activities | `struct DeliveryWidgets: WidgetBundle` | Single `@main` root for several widgets |
| Declare a timeline entry | `struct DeliveryEntry: TimelineEntry` | Snapshot data that a widget renders |
| Static data source | `TimelineProvider` | Full `Timeline` control without configuration |
| Configurable data source | `AppIntentTimelineProvider` | Async provider driven by user choices |
| Bind an intent to a widget | `AppIntentConfiguration(kind:intent:provider:content:)` | Lets users configure the widget |
| Schedule the next refresh | `Timeline(entries:policy:)` | `.after`, `.atEnd`, or `.never` |
| Reload from the app | `WidgetCenter.shared.reloadTimelines(ofKind:)` | Requests fresh entries for one kind |
| Limit supported sizes | `.supportedFamilies([.systemSmall, .systemMedium])` | Restricts available widget families |
| Required iOS 17 background | `.containerBackground(for: .widget)` | Paints the widget canvas |
| Pick layout per size | `@Environment(\\.widgetFamily)` | Branch on family inside the view |
| Deep link the whole widget | `.widgetURL(URL(string: "delivery://"))` | Opens the app at a route |
| Deep link a subview | `Link(destination:)` | Tappable region inside a widget |
| Interactive widget button | `Button(intent: CompleteDeliveryIntent())` | Runs an intent without foregrounding the app |
| Declare an App Intent | `struct StartDeliveryIntent: AppIntent` | Shared entry point for Siri, Shortcuts, widgets |
| Ask for input | `@Parameter(title: "Tracking Number")` | Parameter discovered in Shortcuts and config |
| Dynamic option list | `AppEntity` plus `EntityQuery` | Supplies selectable values for a parameter |
| Offer spoken phrases | `AppShortcutsProvider` | Zero-setup Shortcuts and Siri actions |
| Declare Live Activity data | `ActivityAttributes` | Static attributes with a `ContentState` |
| Start an activity | `Activity.request(attributes:content:pushType:)` | Creates the Lock Screen presentation |
| Update live content | `await activity.update(ActivityContent(...))` | Sends a new `ContentState` |
| End an activity | `await activity.end(_:dismissalPolicy:)` | Final state plus dismissal timing |
| Render an activity | `ActivityConfiguration(for:)` | Lock Screen view with a `dynamicIsland` closure |
| Receive APNs tokens | `activity.pushTokenUpdates` | Async sequence of per-activity tokens |
| Simulate an activity push | `xcrun simctl push booted <bundle-id> payload.apns` | Injects a test push into the simulator |
| Add a Control Center control | `struct StartDeliveryControl: ControlWidget` | Control Center and Lock Screen controls |

## Common Commands

### Building and Launching the Widget Extension

```bash
# Build the app target together with its widget extension
xcodebuild -scheme Delivery \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  build

# Launch the host app so interactive intents have a running process
xcrun simctl launch booted com.example.delivery

# Confirm the widget extension bundle identifier is installed
xcrun simctl listapps booted | grep -i widget
```

### Streaming Widget and Activity Logs

```bash
# Watch the widget daemon as it requests timelines
xcrun simctl spawn booted log stream --predicate 'process == "chronod"'

# Filter WidgetKit messages by subsystem
xcrun simctl spawn booted log stream --predicate 'subsystem == "com.apple.WidgetKit"'

# Watch ActivityKit updates on the Lock Screen
xcrun simctl spawn booted log stream --predicate 'subsystem == "com.apple.ActivityKit"'
```

### Simulating ActivityKit Push Updates

```bash
# Deliver a prepared update payload to a running Live Activity
xcrun simctl push booted com.example.delivery activity-update.apns

# Deliver an end payload and watch the activity dismiss
xcrun simctl push booted com.example.delivery activity-end.apns
```

### Verifying Entitlements and Extension Metadata

```bash
# Check that the app declares Live Activity support
plutil -p "$(xcrun simctl get_app_container booted com.example.delivery app)/Info.plist" | grep -i LiveActivities

# Print the App Group containers shared with the widget extension
xcrun simctl get_app_container booted com.example.delivery groups

# Confirm the extension point identifier of the widget extension
plutil -p "$(xcrun simctl get_app_container booted com.example.delivery app)/PlugIns/DeliveryWidget.appex/Info.plist" | grep -A2 NSExtensionPointIdentifier
```

### Running Widget and Intent Tests

```bash
# Run only the widget extension's test target
xcodebuild test -scheme Delivery \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:DeliveryWidgetTests

# Erase a simulator when stale timeline snapshots keep rendering
xcrun simctl erase "iPhone 16"
```

## Code Snippets

### Timeline Entry and TimelineProvider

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

### Static Widget Configuration and Families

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

### Widget Bundle for Widgets and Live Activities

```swift
@main
struct DeliveryWidgets: WidgetBundle {
    var body: some Widget {
        DeliveryWidget()
        DeliveryLiveActivity()
    }
}
```

Only one type in the extension may carry `@main`, and it has to be the bundle when the extension ships more than one widget or an activity.

### Configurable Widget with an App Intent Timeline Provider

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

### Widget Layout per Family with the widgetFamily Environment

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

### Interactive Widget Button with an App Intent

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

### App Intent with Parameters and perform()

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

Interactive widget buttons run the intent in the app's process, so the intent type has to be compiled into both the app target and the widget extension.

### Dynamic Parameter Options with AppEntity and EntityQuery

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

### App Shortcuts Provider with Spoken Phrases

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

### ActivityAttributes and ContentState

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

### Lock Screen and Dynamic Island Presentation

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

### Starting a Live Activity and Collecting Push Tokens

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

### Updating and Ending a Live Activity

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

### Live Activity Push Payload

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

`event` is `update` or `end`, and the top-level timing fields use Unix epoch seconds. Dates nested inside `content-state` follow the default `JSONEncoder` strategy instead, which counts seconds since the 2001 reference date; model those fields as `Double` or send preformatted strings so the payload matches the decoded shape.

### Control Widget Button for Control Center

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

### SwiftUI Previews for Widgets

```swift
#Preview(as: .systemMedium) {
    DeliveryWidget()
} timeline: {
    DeliveryEntry(date: .now, status: .inTransit, eta: .now.addingTimeInterval(900))
    DeliveryEntry(date: .now, status: .delivered, eta: .now)
}
```

`#Preview(as:)` only accepts the families declared in `supportedFamilies`, so add `.systemMedium` there before previewing that size.
