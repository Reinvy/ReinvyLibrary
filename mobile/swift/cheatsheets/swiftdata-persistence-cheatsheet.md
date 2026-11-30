---
title: "SwiftData Persistence Cheat Sheet"
description: "A quick reference for SwiftData models, containers, predicates, relationships, migrations, background writes, and in-memory test stores."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# SwiftData Persistence Cheat Sheet

## Quick Reference Table

| Action | Command / Code | Description |
|--------|----------------|-------------|
| Declare a model | `@Model final class Trip { }` | Marks a class as a persisted SwiftData entity |
| Enforce uniqueness | `@Attribute(.unique) var slug: String` | Rejects duplicate values at the store level |
| Keep a property in memory | `@Transient var isExpanded = false` | Excludes UI-only state from storage |
| Store large blobs outside SQLite | `@Attribute(.externalStorage) var photo: Data?` | Writes binary payloads to separate files |
| Delete children with the parent | `@Relationship(deleteRule: .cascade) var legs: [Leg] = []` | Cascades deletion down the relationship |
| Null out the inverse on delete | `@Relationship(deleteRule: .nullify) var author: Author?` | Keeps the child, clears the reference |
| Set the other side of a relationship | `@Relationship(inverse: \Trip.legs) var trip: Trip?` | Declares a bidirectional link once |
| Build a container | `try ModelContainer(for: Trip.self, Leg.self)` | Opens or creates the on-disk store |
| Attach a container to the scene | `.modelContainer(container)` | Injects the context into the view tree |
| Read the context in a view | `@Environment(\.modelContext) private var context` | Gets the context from the environment |
| Insert a model | `context.insert(trip)` | Tracks a new object in the context |
| Delete a model | `context.delete(trip)` | Marks an object for deletion |
| Persist pending changes | `try context.save()` | Flushes tracked changes to disk |
| Live list query | `@Query(sort: \Trip.startDate) private var trips: [Trip]` | Auto-refreshing fetch bound to the view |
| Filtered live query | `@Query(filter: #Predicate<Trip> { $0.isArchived == false })` | Applies a compile-checked predicate |
| One-shot fetch | `try context.fetch(FetchDescriptor<Trip>())` | Fetches outside the view lifecycle |
| Page large result sets | `descriptor.fetchLimit = 20` | Caps the number of returned rows |
| Prefetch a relationship | `descriptor.relationshipKeyPathsForPrefetching = [\.legs]` | Avoids per-row lazy-load round trips |
| Write off the main actor | `@ModelActor actor ImportWorker { }` | Gives the actor its own context |
| Version the schema | `enum StoreMigrationPlan: SchemaMigrationPlan` | Sequences schema evolution stages |
| Isolate a test store | `ModelConfiguration(isStoredInMemoryOnly: true)` | Keeps tests off the real database |

## Common Commands

### Building and Running Persistence Tests

```bash
# Build the app target that owns the SwiftData schema
xcodebuild -scheme StoreApp -destination 'platform=iOS Simulator,name=iPhone 16' build

# Run only the persistence test suite
xcodebuild test -scheme StoreApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:StoreAppTests/PersistenceTests

# Run the migration suite against a copy of a production store
xcodebuild test -scheme StoreApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:StoreAppTests/MigrationTests
```

### Locating the Store on a Simulator

```bash
# Print the writable data container for the installed app
xcrun simctl get_app_container booted com.example.storeapp data

# List the SwiftData store and its sidecar files
ls -lh "$(xcrun simctl get_app_container booted com.example.storeapp data)/Library/Application Support"

# Launch with SQL logging enabled to watch queries and saves
xcrun simctl launch --console booted com.example.storeapp -com.apple.CoreData.SQLDebug 1
```

### Inspecting the SQLite Backing File

```bash
# Open read-only so the running app keeps its lock
sqlite3 -readonly default.store '.tables'

# Inspect the generated column layout for a model
sqlite3 -readonly default.store '.schema ZTRIP'

# Count rows without going through the app
sqlite3 -readonly default.store 'SELECT COUNT(*) FROM ZTRIP;'

# Verify that a migration added the new column
sqlite3 -readonly default.store 'PRAGMA table_info(ZTRIP);'
```

### Resetting a Corrupted Development Store

```bash
# Erase the simulator when a schema change left the store unreadable
xcrun simctl erase booted

# Reinstall and relaunch to recreate default.store from scratch
xcrun simctl install booted ./build/StoreApp.app
xcrun simctl launch booted com.example.storeapp
```

### Checking Store Size and Growth

```bash
# Report the size of the store plus its write-ahead log
du -h "$(xcrun simctl get_app_container booted com.example.storeapp data)/Library/Application Support"/*

# Checkpoint the WAL after a bulk import
sqlite3 default.store 'PRAGMA wal_checkpoint(TRUNCATE);'
```

## Code Snippets

### Model Definition with Constraints and Relationships

```swift
import Foundation
import SwiftData

@Model
final class Trip {
    @Attribute(.unique) var slug: String
    var title: String
    var startDate: Date
    var isArchived: Bool

    @Attribute(.externalStorage) var coverPhoto: Data?

    @Relationship(deleteRule: .cascade, inverse: \Leg.trip)
    var legs: [Leg] = []

    @Transient var isExpanded: Bool = false

    init(slug: String, title: String, startDate: Date, isArchived: Bool = false) {
        self.slug = slug
        self.title = title
        self.startDate = startDate
        self.isArchived = isArchived
    }
}

@Model
final class Leg {
    var city: String
    var nights: Int
    var trip: Trip?

    init(city: String, nights: Int) {
        self.city = city
        self.nights = nights
    }
}
```

### Container Setup with an Explicit Store URL

```swift
import SwiftUI
import SwiftData

@main
struct StoreApp: App {
    private let container: ModelContainer

    init() {
        let schema = Schema([Trip.self, Leg.self])
        let configuration = ModelConfiguration(
            schema: schema,
            url: URL.applicationSupportDirectory.appending(path: "default.store"),
            allowsSave: true
        )

        do {
            container = try ModelContainer(
                for: schema,
                migrationPlan: StoreMigrationPlan.self,
                configurations: configuration
            )
        } catch {
            fatalError("Unable to open the SwiftData store: \(error)")
        }
    }

    var body: some Scene {
        WindowGroup {
            TripListView()
        }
        .modelContainer(container)
    }
}
```

### Live Queries with Predicates and Sort Descriptors

```swift
import SwiftUI
import SwiftData

struct TripListView: View {
    @Environment(\.modelContext) private var context

    @Query(
        filter: #Predicate<Trip> { $0.isArchived == false },
        sort: [SortDescriptor(\Trip.startDate, order: .reverse)],
        animation: .default
    )
    private var trips: [Trip]

    var body: some View {
        List(trips) { trip in
            VStack(alignment: .leading) {
                Text(trip.title).font(.headline)
                Text(trip.startDate, format: .dateTime.day().month().year())
                    .font(.caption)
            }
        }
        .overlay {
            if trips.isEmpty {
                ContentUnavailableView("No trips yet", systemImage: "airplane")
            }
        }
    }
}
```

### Paginated Fetches with Relationship Prefetching

```swift
func recentTrips(in context: ModelContext, page: Int = 0, pageSize: Int = 20) throws -> [Trip] {
    var descriptor = FetchDescriptor<Trip>(
        predicate: #Predicate { $0.isArchived == false },
        sortBy: [SortDescriptor(\.startDate, order: .reverse)]
    )
    descriptor.fetchLimit = pageSize
    descriptor.fetchOffset = page * pageSize
    descriptor.relationshipKeyPathsForPrefetching = [\.legs]

    return try context.fetch(descriptor)
}
```

### Insert, Update, and Delete

```swift
func addLeg(to trip: Trip, city: String, nights: Int, in context: ModelContext) throws {
    let leg = Leg(city: city, nights: nights)
    leg.trip = trip
    context.insert(leg)

    do {
        try context.save()
    } catch {
        context.rollback()
        throw error
    }
}

func archive(_ trip: Trip, in context: ModelContext) throws {
    trip.isArchived = true

    do {
        try context.save()
    } catch {
        context.rollback()
        throw error
    }
}

func delete(_ trip: Trip, in context: ModelContext) throws {
    // Cascade rule removes the legs automatically on save
    context.delete(trip)

    do {
        try context.save()
    } catch {
        context.rollback()
        throw error
    }
}
```

### Versioned Schemas and a Migration Plan

```swift
import SwiftData

enum StoreSchemaV1: VersionedSchema {
    static var versionIdentifier: Schema.Version { Schema.Version(1, 0, 0) }
    static var models: [any PersistentModel.Type] { [Trip.self] }

    @Model
    final class Trip {
        var title: String
        var startDate: Date

        init(title: String, startDate: Date) {
            self.title = title
            self.startDate = startDate
        }
    }
}

enum StoreSchemaV2: VersionedSchema {
    static var versionIdentifier: Schema.Version { Schema.Version(2, 0, 0) }
    static var models: [any PersistentModel.Type] { [Trip.self] }

    @Model
    final class Trip {
        var title: String
        var startDate: Date
        var isArchived: Bool

        init(title: String, startDate: Date, isArchived: Bool = false) {
            self.title = title
            self.startDate = startDate
            self.isArchived = isArchived
        }
    }
}

enum StoreMigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] {
        [StoreSchemaV1.self, StoreSchemaV2.self]
    }

    static var stages: [MigrationStage] {
        [migrateV1toV2]
    }

    static let migrateV1toV2 = MigrationStage.lightweight(
        fromVersion: StoreSchemaV1.self,
        toVersion: StoreSchemaV2.self
    )
}
```

### Custom Migration When a Backfill Is Required

```swift
static let migrateV1toV2 = MigrationStage.custom(
    fromVersion: StoreSchemaV1.self,
    toVersion: StoreSchemaV2.self,
    willMigrate: { context in
        let legacy = try context.fetch(FetchDescriptor<StoreSchemaV1.Trip>())
        print("Migrating \(legacy.count) trips to schema v2")
    },
    didMigrate: { context in
        let migrated = try context.fetch(FetchDescriptor<StoreSchemaV2.Trip>())
        for trip in migrated where trip.title.isEmpty {
            trip.title = "Untitled trip"
        }
        try context.save()
    }
)
```

### Background Writes with a ModelActor

```swift
import SwiftData

struct TripPayload: Sendable {
    let slug: String
    let title: String
    let startDate: Date
}

@ModelActor
actor ImportWorker {
    func importTrips(from payloads: [TripPayload]) throws {
        for payload in payloads {
            let trip = Trip(slug: payload.slug, title: payload.title, startDate: payload.startDate)
            modelContext.insert(trip)
        }

        do {
            try modelContext.save()
        } catch {
            modelContext.rollback()
            throw error
        }
    }
}

func runImport(container: ModelContainer, payloads: [TripPayload]) async throws {
    let worker = ImportWorker(modelContainer: container)
    try await worker.importTrips(from: payloads)
}
```

### Handling Save Conflicts on a Unique Attribute

```swift
func upsert(_ payload: TripPayload, in context: ModelContext) throws {
    let slug = payload.slug
    let existing = try context.fetch(
        FetchDescriptor<Trip>(predicate: #Predicate { $0.slug == slug })
    ).first

    if let trip = existing {
        trip.title = payload.title
        trip.startDate = payload.startDate
    } else {
        context.insert(Trip(slug: payload.slug, title: payload.title, startDate: payload.startDate))
    }

    do {
        try context.save()
    } catch {
        // A concurrent writer inserted the same slug first; re-read and retry
        context.rollback()
        throw error
    }
}
```

### Testing Against an In-Memory Store

```swift
import Testing
import SwiftData
@testable import StoreApp

@MainActor
struct TripStoreTests {
    let container: ModelContainer
    let context: ModelContext

    init() throws {
        let configuration = ModelConfiguration(isStoredInMemoryOnly: true)
        container = try ModelContainer(for: Trip.self, Leg.self, configurations: configuration)
        context = ModelContext(container)
    }

    @Test func cascadingDeleteRemovesLegs() throws {
        let trip = Trip(slug: "java-2026", title: "Java 2026", startDate: .now)
        let leg = Leg(city: "Bandung", nights: 2)
        leg.trip = trip

        context.insert(trip)
        context.insert(leg)
        try context.save()

        context.delete(trip)
        try context.save()

        let remaining = try context.fetch(FetchDescriptor<Leg>())
        #expect(remaining.isEmpty)
    }
}
```

### Seeding a Preview with Sample Data

```swift
#Preview {
    let configuration = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try! ModelContainer(for: Trip.self, Leg.self, configurations: configuration)
    let context = container.mainContext

    let sample = Trip(slug: "preview", title: "Preview Trip", startDate: .now)
    context.insert(sample)

    return TripListView()
        .modelContainer(container)
}
```
