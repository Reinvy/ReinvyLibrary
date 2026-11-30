---
title: "Cheat Sheet Persistensi SwiftData"
description: "Referensi cepat untuk model SwiftData, container, predicate, relasi, migrasi, penulisan di background, dan store in-memory untuk pengujian."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Persistensi SwiftData

## Tabel Referensi Cepat

| Aksi | Perintah / Kode | Deskripsi |
|------|-----------------|-----------|
| Mendeklarasikan model | `@Model final class Trip { }` | Menandai sebuah kelas sebagai entitas SwiftData yang dipersistensi |
| Menegakkan keunikan | `@Attribute(.unique) var slug: String` | Menolak nilai duplikat di level store |
| Menyimpan properti di memori saja | `@Transient var isExpanded = false` | Mengeluarkan state khusus UI dari penyimpanan |
| Menyimpan blob besar di luar SQLite | `@Attribute(.externalStorage) var photo: Data?` | Menulis payload biner ke file terpisah |
| Menghapus anak bersama induk | `@Relationship(deleteRule: .cascade) var legs: [Leg] = []` | Meneruskan penghapusan ke relasi turunan |
| Mengosongkan invers saat hapus | `@Relationship(deleteRule: .nullify) var author: Author?` | Mempertahankan anak, mengosongkan referensi |
| Menetapkan sisi lain relasi | `@Relationship(inverse: \Trip.legs) var trip: Trip?` | Mendeklarasikan tautan dua arah satu kali |
| Membuat container | `try ModelContainer(for: Trip.self, Leg.self)` | Membuka atau membuat store di disk |
| Memasang container ke scene | `.modelContainer(container)` | Menyuntikkan context ke pohon view |
| Membaca context di view | `@Environment(\.modelContext) private var context` | Mengambil context dari environment |
| Menyisipkan model | `context.insert(trip)` | Melacak objek baru di context |
| Menghapus model | `context.delete(trip)` | Menandai objek untuk dihapus |
| Mempersistensi perubahan tertunda | `try context.save()` | Menulis perubahan terlacak ke disk |
| Query live untuk daftar | `@Query(sort: \Trip.startDate) private var trips: [Trip]` | Fetch yang menyegarkan diri dan terikat ke view |
| Query live dengan filter | `@Query(filter: #Predicate<Trip> { $0.isArchived == false })` | Menerapkan predicate yang diperiksa compiler |
| Fetch sekali jalan | `try context.fetch(FetchDescriptor<Trip>())` | Mengambil data di luar siklus hidup view |
| Membagi hasil besar per halaman | `descriptor.fetchLimit = 20` | Membatasi jumlah baris yang dikembalikan |
| Prefetch sebuah relasi | `descriptor.relationshipKeyPathsForPrefetching = [\.legs]` | Menghindari round trip lazy-load per baris |
| Menulis di luar main actor | `@ModelActor actor ImportWorker { }` | Memberi aktor context-nya sendiri |
| Membuat versi skema | `enum StoreMigrationPlan: SchemaMigrationPlan` | Menyusun tahapan evolusi skema |
| Mengisolasi store pengujian | `ModelConfiguration(isStoredInMemoryOnly: true)` | Menjauhkan pengujian dari database nyata |

## Perintah Umum

### Build dan Menjalankan Pengujian Persistensi

```bash
# Build target aplikasi yang memiliki skema SwiftData
xcodebuild -scheme StoreApp -destination 'platform=iOS Simulator,name=iPhone 16' build

# Jalankan hanya suite pengujian persistensi
xcodebuild test -scheme StoreApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:StoreAppTests/PersistenceTests

# Jalankan suite migrasi terhadap salinan store produksi
xcodebuild test -scheme StoreApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:StoreAppTests/MigrationTests
```

### Menemukan Lokasi Store di Simulator

```bash
# Cetak container data yang bisa ditulis untuk aplikasi terpasang
xcrun simctl get_app_container booted com.example.storeapp data

# Tampilkan store SwiftData beserta file pendampingnya
ls -lh "$(xcrun simctl get_app_container booted com.example.storeapp data)/Library/Application Support"

# Jalankan dengan logging SQL aktif untuk memantau query dan save
xcrun simctl launch --console booted com.example.storeapp -com.apple.CoreData.SQLDebug 1
```

### Memeriksa File SQLite di Baliknya

```bash
# Buka read-only agar aplikasi yang berjalan tetap memegang lock
sqlite3 -readonly default.store '.tables'

# Periksa tata letak kolom yang dihasilkan untuk sebuah model
sqlite3 -readonly default.store '.schema ZTRIP'

# Hitung baris tanpa melalui aplikasi
sqlite3 -readonly default.store 'SELECT COUNT(*) FROM ZTRIP;'

# Pastikan migrasi benar-benar menambahkan kolom baru
sqlite3 -readonly default.store 'PRAGMA table_info(ZTRIP);'
```

### Mereset Store Pengembangan yang Rusak

```bash
# Hapus isi simulator ketika perubahan skema membuat store tidak terbaca
xcrun simctl erase booted

# Pasang ulang lalu jalankan agar default.store dibuat dari awal
xcrun simctl install booted ./build/StoreApp.app
xcrun simctl launch booted com.example.storeapp
```

### Memeriksa Ukuran dan Pertumbuhan Store

```bash
# Laporkan ukuran store beserta write-ahead log-nya
du -h "$(xcrun simctl get_app_container booted com.example.storeapp data)/Library/Application Support"/*

# Checkpoint WAL setelah impor massal
sqlite3 default.store 'PRAGMA wal_checkpoint(TRUNCATE);'
```

## Potongan Kode

### Definisi Model dengan Constraint dan Relasi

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

### Setup Container dengan URL Store Eksplisit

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
            fatalError("Gagal membuka store SwiftData: \(error)")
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

### Query Live dengan Predicate dan Sort Descriptor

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
                ContentUnavailableView("Belum ada perjalanan", systemImage: "airplane")
            }
        }
    }
}
```

### Fetch Berhalaman dengan Prefetch Relasi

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

### Insert, Update, dan Delete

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
    // Aturan cascade menghapus leg secara otomatis saat save
    context.delete(trip)

    do {
        try context.save()
    } catch {
        context.rollback()
        throw error
    }
}
```

### Skema Berversi dan Rencana Migrasi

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

### Migrasi Kustom Ketika Perlu Backfill

```swift
static let migrateV1toV2 = MigrationStage.custom(
    fromVersion: StoreSchemaV1.self,
    toVersion: StoreSchemaV2.self,
    willMigrate: { context in
        let legacy = try context.fetch(FetchDescriptor<StoreSchemaV1.Trip>())
        print("Memigrasikan \(legacy.count) perjalanan ke skema v2")
    },
    didMigrate: { context in
        let migrated = try context.fetch(FetchDescriptor<StoreSchemaV2.Trip>())
        for trip in migrated where trip.title.isEmpty {
            trip.title = "Perjalanan tanpa judul"
        }
        try context.save()
    }
)
```

### Penulisan di Background dengan ModelActor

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

### Menangani Konflik Save pada Atribut Unik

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
        // Penulis lain lebih dulu menyisipkan slug yang sama; baca ulang lalu coba lagi
        context.rollback()
        throw error
    }
}
```

### Pengujian dengan Store In-Memory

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

### Menyemai Data Contoh untuk Preview

```swift
#Preview {
    let configuration = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try! ModelContainer(for: Trip.self, Leg.self, configurations: configuration)
    let context = container.mainContext

    let sample = Trip(slug: "preview", title: "Perjalanan Contoh", startDate: .now)
    context.insert(sample)

    return TripListView()
        .modelContainer(container)
}
```
