---
title: "Cheatsheet Kotlin Serialization"
description: "Referensi cepat kotlinx.serialization di Kotlin — codegen @Serializable, konfigurasi Json, serializer kustom, hierarki polimorfik dan sealed, serialisasi kontekstual, integrasi Retrofit dan Ktor, persistensi Room dan DataStore, evolusi skema, serta aturan keep R8."
category: "mobile"
technology: "kotlin"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheatsheet Kotlin Serialization

## Tabel Referensi Cepat

| Aksi | Kode | Deskripsi |
|------|------|-----------|
| Membuat kelas bisa diserialisasi | `@Serializable data class User(...)` | Mengaktifkan pembuatan serializer saat kompilasi |
| Mengganti nama field JSON | `@SerialName("user_id") val id: String` | Memetakan nama properti Kotlin ke nama lain di payload |
| Mengecualikan properti | `@Transient val cache: Any?` | Melewati properti sepenuhnya; wajib punya nilai default |
| Mengecualikan hanya dari JSON | `@EncodeDefault(NEVER) val x: Int = 0` | Properti tetap ada di model tetapi tidak ikut dikodekan |
| Menandai field wajib | `@Required val name: String = ""` | Memaksa field muncul di input meskipun punya nilai default |
| Serialisasi ke string | `Json.encodeToString(user)` | Mengkodekan nilai memakai serializer reified dari tipe statisnya |
| Deserialisasi dari string | `Json.decodeFromString<User>(text)` | Mengurai teks menjadi tipe target yang di-reify |
| Serialisasi dengan serializer eksplisit | `Json.encodeToString(User.serializer(), user)` | Menghindari pencarian reified saat tipe hanya diketahui saat runtime |
| Deserialisasi dari stream | `Json.decodeFromStream<User>(input)` | Membaca langsung dari `InputStream` |
| Serialisasi ke stream | `Json.encodeToStream(user, output)` | Menulis langsung ke `OutputStream` |
| Mengambil serializer runtime | `serializer<User>()` | Menyelesaikan serializer hasil generate dari tipe yang di-reify |
| Serializer untuk tipe generik | `serializer(typeOf<Map<String, User>>())` | Membangun serializer dari `KType` lengkap |
| Mengkodekan ke tree | `Json.encodeToJsonElement(user)` | Menghasilkan pohon `JsonElement`, bukan string |
| Memeriksa sebuah field | `jsonObject["name"]?.jsonPrimitive?.content` | Menelusuri pohon elemen hasil parsing |
| Membuat serializer kustom | `object DateSerializer : KSerializer<LocalDate>` | Mengimplementasikan logika `serialize`/`deserialize` manual |
| Menempelkan serializer tulisan tangan | `@Serializable(with = InstantEpochSerializer::class)` | Mengarahkan kelas atau properti ke `KSerializer` eksplisit |
| Mendaftarkan serializer kontekstual | `Json { serializersModule = m }` | Menerapkan serializer berdasarkan tipe tanpa anotasi di kelas |
| JSON polimorfik sealed | `@Serializable sealed class Event` | Subtipe diserialisasi dengan diskriminator `type` secara default |
| Kunci diskriminator kustom | `Json { classDiscriminator = "kind" }` | Mengganti nama properti diskriminator bawaan |
| Polimorfisme terbuka | `@Polymorphic val payload: Any` | Mengizinkan subtipe didaftarkan saat runtime lewat module |
| Mendaftarkan subclass | `polymorphic(Animal::class) { subclass(Dog::class) }` | Menambahkan subtipe konkret ke serializers module |
| Mengabaikan kunci tak dikenal | `Json { ignoreUnknownKeys = true }` | Mencegah kegagalan saat server menambah field baru |
| Menoleransi field hilang | `Json { coerceInputValues = true }` | Mengganti nilai `null` tidak valid dengan nilai default properti |
| Menerima JSON longgar | `Json { isLenient = true }` | Melonggarkan aturan kutip untuk angka dan kunci tanpa kutip |
| Mengeluarkan null | `Json { explicitNulls = true }` | Mengatur apakah properti null muncul di output |
| Membaca field opsional | `root["key"]?.jsonPrimitive?.intOrNull` | Pembacaan angka yang aman dari elemen JSON |
| Format ProtoBuf | `ProtoBuf.encodeToByteArray(user)` | Format biner ringkas dari serializer yang sama |
| Format CBOR | `Cbor { }` | Format biner self-describing untuk kebutuhan embedded |
| Format Properties | `Properties.encodeToString(config)` | Output properti Java untuk file konfigurasi |
| Membungkus tipe dengan serializer | `@Serializable(with = InstantSerializer::class) val at: Instant` | Menerapkan serializer kustom pada satu properti |

## Perintah Umum

### Setup Gradle

```bash
# Terapkan compiler plugin lewat version catalog
# gradle/libs.versions.toml
# [plugins]
# kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }

# Tambahkan artefak runtime dan format
# implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
```

```bash
./gradlew dependencies --configuration debugRuntimeClasspath
```

Periksa versi artefak serialisasi yang berhasil di-resolve untuk memastikan runtime cocok dengan versi compiler plugin.

```bash
./gradlew compileDebugKotlin -Pkotlin.incremental=false
```

Paksa kompilasi bersih tanpa cache inkremental ketika serializer hasil generate tampak basi setelah upgrade plugin.

```bash
./gradlew clean assembleDebug
```

Bangun ulang dari nol setelah mengubah model `@Serializable` — serializer adalah artefak compiler, dan cache basi memunculkan error `SerializerNotFoundException` yang membingungkan saat runtime.

### Verifikasi dan Diagnostik

```bash
grep -rn "@Serializable" app/src/main/kotlin | wc -l
```

Hitung model beranotasi sebagai pemeriksaan kasar bahwa code generation punya bahan untuk diproses.

```bash
./gradlew :app:compileDebugKotlin --info 2>&1 | grep -i serializer
```

Lacak serializer mana yang dihasilkan compiler plugin selama build.

```bash
adb logcat -s Serialization
```

Filter log perangkat untuk kegagalan serialisasi saat pengujian manual.

```bash
./gradlew testDebugUnitTest --tests "*SerializationTest"
```

Jalankan hanya unit test yang berfokus pada serialisasi.

```bash
kotlinc -Xplugin=kotlinx-serialization-compiler-plugin.jar model.kt
```

Kompilasi satu file Kotlin dengan plugin serialisasi di luar Gradle untuk membuat kasus reproduksi cepat.

### Referensi Dependensi

```text
Plugin Kotlin            org.jetbrains.kotlin.plugin.serialization
Runtime JSON             org.jetbrains.kotlinx:kotlinx-serialization-json
Runtime core             org.jetbrains.kotlinx:kotlinx-serialization-core
Format ProtoBuf          org.jetbrains.kotlinx:kotlinx-serialization-protobuf
Format CBOR              org.jetbrains.kotlinx:kotlinx-serialization-cbor
Format Properties        org.jetbrains.kotlinx:kotlinx-serialization-properties
Converter Retrofit       com.jakewharton.retrofit:retrofit2-kotlinx-serialization-converter
Dukungan tipe Room       bawaan lewat TypeConverter
```

### Aturan R8 dan ProGuard

```bash
# Pertahankan serializer hasil generate dan companion object-nya
-keepattributes *Annotation*, InnerClasses
-dontnote kotlinx.serialization.**
-keepclassmembers class **$$serializer { *; }
-keepclasseswithmembers class * {
    kotlinx.serialization.KSerializer serializer(...);
}
-keep,includedescriptorclasses class com.example.**$$serializer { *; }
```

Pencarian serializer sebagian memakai refleksi, jadi build release butuh aturan ini atau deserialisasi hanya gagal di produksi.

### Pemeriksaan Integrasi Berkelanjutan

```bash
./gradlew lint testDebugUnitTest assembleRelease
```

Pastikan model bertahan setelah shrinking. Kerusakan serialisasi adalah kelas kegagalan yang hanya muncul di release, jadi perakitan varian release perlu masuk CI.

```bash
./gradlew --no-daemon :app:compileReleaseKotlin
```

Kompilasi varian release saja untuk menangkap regresi keep rule dengan cepat.

## Potongan Kode

### Model Dasar dan Round Trip

```kotlin
import kotlinx.serialization.Serializable
import kotlinx.serialization.encodeToString
import kotlinx.serialization.json.Json

@Serializable
data class User(
    val id: String,
    @SerialName("display_name") val name: String,
    val roles: List<String> = emptyList(),
    @Transient val sessionToken: String? = null,
)

fun main() {
    val json = Json { prettyPrint = true }
    val user = User(id = "u-1", name = "Ada", roles = listOf("admin"))

    val text = json.encodeToString(user)
    println(text)

    val restored = json.decodeFromString<User>(text)
    println(restored == user)
}
```

### Konfigurasi Json yang Toleran untuk Produksi

```kotlin
val NetworkJson = Json {
    ignoreUnknownKeys = true
    coerceInputValues = true
    explicitNulls = false
    encodeDefaults = true
    isLenient = false
    prettyPrint = false
    classDiscriminator = "kind"
}
```

`ignoreUnknownKeys` bertahan terhadap penambahan field di server, `coerceInputValues` mengubah `null` ilegal menjadi nilai default, dan `explicitNulls = false` menjaga payload tetap kecil.

### Serializer Kustom lewat Tipe Perantara

```kotlin
import kotlinx.serialization.KSerializer
import kotlinx.serialization.Serializable
import kotlinx.serialization.descriptors.PrimitiveKind
import kotlinx.serialization.descriptors.PrimitiveSerialDescriptor
import kotlinx.serialization.descriptors.SerialDescriptor
import kotlinx.serialization.encoding.Decoder
import kotlinx.serialization.encoding.Encoder
import java.time.Instant

object InstantEpochSerializer : KSerializer<Instant> {
    override val descriptor: SerialDescriptor =
        PrimitiveSerialDescriptor("InstantEpoch", PrimitiveKind.LONG)

    override fun serialize(encoder: Encoder, value: Instant) {
        encoder.encodeLong(value.toEpochMilli())
    }

    override fun deserialize(decoder: Decoder): Instant =
        Instant.ofEpochMilli(decoder.decodeLong())
}

@Serializable
data class Session(
    @Serializable(with = InstantEpochSerializer::class) val issuedAt: Instant,
)
```

Pola perantara menghindari penulisan pohon JSON manual: petakan tipe asing ke primitif, string, atau kelas `@Serializable` antara.

### Serializer Kustom lewat Kelas Antara

```kotlin
@Serializable
private data class RangeSurrogate(val start: Int, val end: Int)

object IntRangeSerializer : KSerializer<IntRange> {
    private val surrogate = RangeSurrogate.serializer()

    override val descriptor: SerialDescriptor = surrogate.descriptor

    override fun serialize(encoder: Encoder, value: IntRange) {
        encoder.encodeSerializableValue(surrogate, RangeSurrogate(value.first, value.last))
    }

    override fun deserialize(decoder: Decoder): IntRange {
        val s = decoder.decodeSerializableValue(surrogate)
        return s.start..s.end
    }
}
```

### Hierarki Sealed dengan Diskriminator Bawaan

```kotlin
@Serializable
sealed class Notification {
    @Serializable
    @SerialName("push")
    data class Push(val title: String, val body: String) : Notification()

    @Serializable
    @SerialName("email")
    data class Email(val to: String, val subject: String) : Notification()

    @Serializable
    @SerialName("silent")
    object Silent : Notification()
}

fun decode(payload: String): Notification =
    NetworkJson.decodeFromString<Notification>(payload)
```

Hierarki sealed mengkodekan diskriminator secara otomatis, sehingga varian baru gagal dengan jelas alih-alih kehilangan data secara diam-diam.

### Polimorfisme Terbuka dengan Module

```kotlin
import kotlinx.serialization.modules.SerializersModule
import kotlinx.serialization.modules.polymorphic
import kotlinx.serialization.modules.subclass

val PaymentModule = SerializersModule {
    polymorphic(PaymentMethod::class) {
        subclass(Card::class)
        subclass(BankTransfer::class)
    }
}

val PaymentJson = Json {
    serializersModule = PaymentModule
    ignoreUnknownKeys = true
}

@Serializable
abstract class PaymentMethod

@Serializable
data class Card(val last4: String) : PaymentMethod()

@Serializable
data class BankTransfer(val iban: String) : PaymentMethod()
```

Gunakan polimorfisme terbuka ketika subtipe berada di module yang tidak bisa dilihat kelas dasarnya — sistem plugin, feature module, atau titik ekstensi SDK.

### Serialisasi Kontekstual untuk Tipe Pihak Ketiga

```kotlin
import kotlin.time.Duration
import kotlin.time.Duration.Companion.milliseconds

@Serializable
data class TimeoutConfig(
    @Contextual val timeout: Duration,
)

val DurationJson = Json {
    serializersModule = SerializersModule {
        contextual(Duration::class, DurationMillisSerializer)
    }
}
```

Serializer kontekstual menjaga tipe pustaka (JDK, kotlin.time, SDK pihak ketiga) tetap bebas dari anotasi yang tidak bisa Anda tambahkan.

### Streaming Payload Besar

```kotlin
import kotlinx.serialization.builtins.ListSerializer
import java.io.File

@Serializable
data class Row(val id: Long, val amount: Double)

fun writeRows(rows: List<Row>, file: File) {
    file.outputStream().use { out ->
        NetworkJson.encodeToStream(ListSerializer(Row.serializer()), rows, out)
    }
}

fun readRows(file: File): List<Row> =
    file.inputStream().use { input ->
        NetworkJson.decodeFromStream(ListSerializer(Row.serializer()), input)
    }
```

Varian stream menghindari pembentukan seluruh string di memori — pilihan praktis di atas beberapa megabyte.

### Setup Converter Retrofit

```kotlin
import com.jakewharton.retrofit2.converter.kotlinx.serialization.asConverterFactory
import okhttp3.MediaType.Companion.toMediaType
import retrofit2.Retrofit

private val json = Json {
    ignoreUnknownKeys = true
    explicitNulls = false
}

val retrofit: Retrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .addConverterFactory(
        json.asConverterFactory("application/json".toMediaType()),
    )
    .build()
```

Converter kotlinx menghormati instance `Json` Anda, berbeda dari converter yang membangun konfigurasi ketatnya sendiri di internal.

### Content Negotiation Ktor Client

```kotlin
import io.ktor.client.HttpClient
import io.ktor.client.plugins.contentnegotiation.ContentNegotiation
import io.ktor.serialization.kotlinx.json.json

val client = HttpClient {
    install(ContentNegotiation) {
        json(NetworkJson)
    }
}
```

### TypeConverter Room di Atas Serialization

```kotlin
import androidx.room.TypeConverter

class Converters {
    private val json = NetworkJson

    @TypeConverter
    fun fromTags(tags: List<String>): String = json.encodeToString(tags)

    @TypeConverter
    fun toTags(raw: String): List<String> = json.decodeFromString(raw)
}
```

Memakai satu instance `Json` untuk kolom database menjaga representasi persistensi dan jaringan tetap konsisten.

### TypeConverter dengan Kelas Kustom

```kotlin
@Serializable
data class Address(
    val line1: String,
    val city: String,
    val postalCode: String,
)

class AddressConverters {
    private val json = NetworkJson
    private val serializer = Address.serializer()

    @TypeConverter
    fun fromAddress(value: Address?): String? =
        value?.let { json.encodeToString(serializer, it) }

    @TypeConverter
    fun toAddress(raw: String?): Address? =
        raw?.let { json.decodeFromString(serializer, it) }
}
```

Mengoper serializer hasil generate secara eksplisit menghindari pencarian reflektif pada setiap pembacaan baris.

### Evolusi Skema Berversi

```kotlin
@Serializable
data class Profile(
    val name: String,
    val schemaVersion: Int = 2,
    val locale: String = "en-US",
    val marketingOptIn: Boolean = false,
)
```

Nilai default adalah mekanisme migrasinya: field apa pun yang ditambahkan dengan default bersifat kompatibel mundur, dan `coerceInputValues` menangani nilai yang dikirim server sebagai `null`.

### Serializer Eksplisit untuk Koleksi Generik

```kotlin
import kotlin.reflect.typeOf
import kotlinx.serialization.serializer

val mapSerializer = serializer<Map<String, List<User>>>()
val typed = NetworkJson.decodeFromString(mapSerializer, payload)
```

Overload reified hanya melihat tipe yang terhapus di call site yang mengetahuinya; `serializer(typeOf())` menangani kasus runtime.

### Akses Kunci Dinamis tanpa Model

```kotlin
import kotlinx.serialization.json.JsonObject
import kotlinx.serialization.json.jsonPrimitive
import kotlinx.serialization.json.stringOrNull

fun featureFlags(payload: String): Set<String> {
    val root = NetworkJson.parseToJsonElement(payload) as JsonObject
    val flags = root["flags"] as? JsonObject ?: return emptySet()
    return flags.filter { it.value.jsonPrimitive.stringOrNull == "on" }.keys
}
```

Gunakan `JsonElement` ketika bentuk data benar-benar tidak diketahui saat kompilasi — feature flag, body webhook, manifes plugin.

### Format Biner dari Model yang Sama

```kotlin
import kotlinx.serialization.cbor.Cbor
import kotlinx.serialization.protobuf.ProtoBuf

val binary = ProtoBuf { encodeDefaults = false }.encodeToByteArray(user)
val compact = Cbor { preferCborBytes = true }.encodeToByteArray(user)
```

ProtoBuf memerlukan penomoran field yang stabil antar revisi model; CBOR lebih cocok untuk payload self-describing ketika kedua sisi berevolusi bersamaan.

### Unit Test untuk Serialisasi

```kotlin
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFailsWith

class UserSerializationTest {
    @Test
    fun `kunci tak dikenal diabaikan`() {
        val payload = """{"id":"u-1","display_name":"Ada","extra":true}"""
        val user = NetworkJson.decodeFromString<User>(payload)
        assertEquals("Ada", user.name)
    }

    @Test
    fun `field wajib yang hilang gagal`() {
        assertFailsWith<SerializationException> {
            NetworkJson.decodeFromString<User>("""{"display_name":"Ada"}""")
        }
    }
}
```

Uji jalur toleran dan jalur ketat sekaligus — pengaturan toleransi adalah sumber bug produksi senyap yang paling sering.
