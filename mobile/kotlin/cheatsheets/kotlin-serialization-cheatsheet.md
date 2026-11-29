---
title: "Kotlin Serialization Cheatsheet"
description: "A quick reference for kotlinx.serialization in Kotlin — @Serializable codegen, Json configuration, custom serializers, polymorphic and sealed hierarchies, contextual serialization, Retrofit and Ktor integration, Room and DataStore persistence, schema evolution, and R8 keep rules."
category: "mobile"
technology: "kotlin"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Kotlin Serialization Cheatsheet

## Quick Reference Table

| Action | Code | Description |
|--------|------|-------------|
| Make a class serializable | `@Serializable data class User(...)` | Opts the class into compile-time serializer generation |
| Rename a JSON field | `@SerialName("user_id") val id: String` | Maps a Kotlin property name to a different wire name |
| Exclude a property | `@Transient val cache: Any?` | Skips the property entirely; it must have a default value |
| Exclude only from JSON | `@EncodeDefault(NEVER) val x: Int = 0` | Keeps the property in the model but drops it during encoding |
| Mark a required field | `@Required val name: String = ""` | Forces the field to appear in input even though it has a default |
| Serialize to string | `Json.encodeToString(user)` | Encodes a value using the reified serializer for its static type |
| Deserialize from string | `Json.decodeFromString<User>(text)` | Decodes into the reified target type |
| Serialize with an explicit serializer | `Json.encodeToString(User.serializer(), user)` | Avoids reified lookup when the type is only known at runtime |
| Deserialize from a stream | `Json.decodeFromStream<User>(input)` | Reads directly from an `InputStream` |
| Serialize to a stream | `Json.encodeToStream(user, output)` | Writes directly to an `OutputStream` |
| Get a runtime serializer | `serializer<User>()` | Resolves the generated serializer from a reified type |
| Serializer for a generic type | `serializer(typeOf<Map<String, User>>())` | Builds a serializer from a full `KType` |
| Encode to a tree | `Json.encodeToJsonElement(user)` | Produces a `JsonElement` tree instead of a string |
| Inspect a field | `jsonObject["name"]?.jsonPrimitive?.content` | Navigates a parsed element tree |
| Build a custom serializer | `object DateSerializer : KSerializer<LocalDate>` | Implements manual `serialize`/`deserialize` logic |
| Attach a hand-written serializer | `@Serializable(with = InstantEpochSerializer::class)` | Points a class or property at an explicit `KSerializer` |
| Register a contextual serializer | `Json { serializersModule = m }` | Applies serializers by type without annotating the class |
| Polymorphic sealed JSON | `@Serializable sealed class Event` | Subtypes serialize with a `type` discriminator by default |
| Custom discriminator key | `Json { classDiscriminator = "kind" }` | Renames the default `type` discriminator property |
| Open polymorphism | `@Polymorphic val payload: Any` | Allows subtypes to be registered at runtime in a module |
| Register a subclass | `polymorphic(Animal::class) { subclass(Dog::class) }` | Adds a concrete subtype to the serializers module |
| Skip unknown input keys | `Json { ignoreUnknownKeys = true }` | Prevents failures when the server adds new fields |
| Tolerate missing fields | `Json { coerceInputValues = true }` | Replaces invalid `null` values with property defaults |
| Accept non-strict JSON | `Json { isLenient = true }` | Relaxes quoting rules for quoted numbers and unquoted keys |
| Emit nulls | `Json { explicitNulls = true }` | Controls whether null properties appear in output |
| Read optional field | `root["key"]?.jsonPrimitive?.intOrNull` | Safe numeric read from a JSON element |
| ProtoBuf format | `ProtoBuf.encodeToByteArray(user)` | Compact binary format from the same serializers |
| CBOR format | `Cbor { }` | Self-describing binary format for embedded use |
| Properties format | `Properties.encodeToString(config)` | Java properties output for config files |
| Wrap a type with a serializer | `@Serializable(with = InstantSerializer::class) val at: Instant` | Applies a custom serializer to a single property |

## Common Commands

### Gradle Setup

```bash
# Apply the compiler plugin in the version catalog
# gradle/libs.versions.toml
# [plugins]
# kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }

# Add the runtime and format artifacts
# implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
```

```bash
./gradlew dependencies --configuration debugRuntimeClasspath
```

Inspect the resolved serialization artifact versions to confirm the runtime matches the compiler plugin version.

```bash
./gradlew compileDebugKotlin -Pkotlin.incremental=false
```

Force a clean compile without incremental caching when serializer generation appears stale after a plugin upgrade.

```bash
./gradlew clean assembleDebug
```

Rebuild from scratch after changing `@Serializable` models — generated serializers are compiler artifacts and stale caches produce confusing `SerializerNotFoundException` errors at runtime.

### Verification and Diagnostics

```bash
grep -rn "@Serializable" app/src/main/kotlin | wc -l
```

Count annotated models as a coarse sanity check that code generation has something to work with.

```bash
./gradlew :app:compileDebugKotlin --info 2>&1 | grep -i serializer
```

Trace which serializers the compiler plugin generated during a build.

```bash
adb logcat -s Serialization
```

Filter device logs for serialization failures during manual testing.

```bash
./gradlew testDebugUnitTest --tests "*SerializationTest"
```

Run only the serialization-focused unit tests.

```bash
kotlinc -Xplugin=kotlinx-serialization-compiler-plugin.jar model.kt
```

Compile a standalone Kotlin file with the serialization plugin outside of Gradle for a quick reproduction case.

### Dependency Reference

```text
Kotlin plugin id       org.jetbrains.kotlin.plugin.serialization
Runtime JSON           org.jetbrains.kotlinx:kotlinx-serialization-json
Runtime core           org.jetbrains.kotlinx:kotlinx-serialization-core
Format ProtoBuf        org.jetbrains.kotlinx:kotlinx-serialization-protobuf
Format CBOR            org.jetbrains.kotlinx:kotlinx-serialization-cbor
Format Properties      org.jetbrains.kotlinx:kotlinx-serialization-properties
Retrofit converter     com.jakewharton.retrofit:retrofit2-kotlinx-serialization-converter
Room type support      built in via TypeConverter
```

### R8 and ProGuard Rules

```bash
# Keep generated serializers and their companion objects
-keepattributes *Annotation*, InnerClasses
-dontnote kotlinx.serialization.**
-keepclassmembers class **$$serializer { *; }
-keepclasseswithmembers class * {
    kotlinx.serialization.KSerializer serializer(...);
}
-keep,includedescriptorclasses class com.example.**$$serializer { *; }
```

Serializer lookup is reflective in places, so release builds need these rules or deserialization fails only in production.

### Continuous Integration Checks

```bash
./gradlew lint testDebugUnitTest assembleRelease
```

Assert that models survive shrinking. Serialization breakage is a release-only failure class, so the release assembly belongs in CI.

```bash
./gradlew --no-daemon :app:compileReleaseKotlin
```

Compile the release variant alone to catch keep-rule regressions quickly.

## Code Snippets

### Basic Model and Round Trip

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

### Production-Tolerant Json Configuration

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

`ignoreUnknownKeys` survives additive server changes, `coerceInputValues` turns illegal `null` into property defaults, and `explicitNulls = false` keeps payloads small.

### Custom Serializer via Surrogate Type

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

The surrogate pattern avoids hand-writing JSON trees: map the foreign type to a primitive, a string, or an intermediate `@Serializable` class.

### Custom Serializer Through an Intermediate Class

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

### Sealed Hierarchy with Default Discriminator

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

Sealed hierarchies encode a discriminator automatically, so new variants fail loudly instead of silently losing data.

### Open Polymorphism with a Module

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

Use open polymorphism when subtypes live in modules the base class cannot see — plugin systems, feature modules, SDK extension points.

### Contextual Serialization for Third-Party Types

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

Contextual serializers keep library types (JDK, kotlin.time, third-party SDKs) free of annotations you cannot add.

### Streaming Large Payloads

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

Stream variants avoid building the whole string in memory — the practical choice above a few megabytes.

### Retrofit Converter Setup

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

The kotlinx converter respects your `Json` instance, unlike converters that build their own strict configuration internally.

### Ktor Client Content Negotiation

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

### Room TypeConverter over Serialization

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

Reusing one `Json` instance for database columns keeps the persistence and network representations in agreement.

### TypeConverter with a Custom Class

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

Passing the generated serializer explicitly keeps the converter allocation-free and avoids reflective lookups on every row read.

### Versioned Schema Evolution

```kotlin
@Serializable
data class Profile(
    val name: String,
    val schemaVersion: Int = 2,
    val locale: String = "en-US",
    val marketingOptIn: Boolean = false,
)
```

Defaults are the migration mechanism: any field added with a default is backward compatible, and `coerceInputValues` covers values the server sends as `null`.

### Explicit Serializer for Generic Collections

```kotlin
import kotlin.reflect.typeOf
import kotlinx.serialization.serializer

val mapSerializer = serializer<Map<String, List<User>>>()
val typed = NetworkJson.decodeFromString(mapSerializer, payload)
```

Reified overloads only see erased types at call sites that know them; `serializer(typeOf())` covers the runtime case.

### Dynamic Key Access Without a Model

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

Use `JsonElement` when the shape is genuinely unknown at compile time — feature flags, webhook bodies, plugin manifests.

### Binary Formats from the Same Models

```kotlin
import kotlinx.serialization.cbor.Cbor
import kotlinx.serialization.protobuf.ProtoBuf

val binary = ProtoBuf { encodeDefaults = false }.encodeToByteArray(user)
val compact = Cbor { preferCborBytes = true }.encodeToByteArray(user)
```

ProtoBuf needs stable field numbering across model revisions; CBOR is better for self-describing payloads where both ends evolve together.

### Unit Testing Serialization

```kotlin
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFailsWith

class UserSerializationTest {
    @Test
    fun `unknown keys are ignored`() {
        val payload = """{"id":"u-1","display_name":"Ada","extra":true}"""
        val user = NetworkJson.decodeFromString<User>(payload)
        assertEquals("Ada", user.name)
    }

    @Test
    fun `missing required field fails`() {
        assertFailsWith<SerializationException> {
            NetworkJson.decodeFromString<User>("""{"display_name":"Ada"}""")
        }
    }
}
```

Assert both the tolerant path and the strict path — tolerance settings are the most common source of silent production bugs.
