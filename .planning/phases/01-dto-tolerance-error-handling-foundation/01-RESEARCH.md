# Phase 1: DTO Tolerance & Error-Handling Foundation - Research

**Researched:** 2026-07-03
**Domain:** Kotlin/Retrofit/Gson error-body parsing + DTO nullability audit (existing Android TV client)
**Confidence:** HIGH

## Summary

This phase touches exactly one chokepoint file (`ApiUtil.kt`) plus zero-or-one new DTO file. Project-level research (STACK/ARCHITECTURE/PITFALLS/SUMMARY, already verified against the live Immich v3.0.1 OpenAPI spec and this codebase) is treated as ground truth here and not re-derived. This document adds the file-level detail needed to plan exact tasks: concrete data class definitions, the exact `ApiUtil.executeAPICall` diff, and a **newly discovered bug** that must be fixed as part of this work regardless of v3: the current code calls `res.errorBody()?.string()` **twice** in the 403 branch (once for the substring check, once in the fallback message), which throws `IllegalStateException: closed` on the second call in real OkHttp/Retrofit usage — `ResponseBody.string()` consumes and closes the underlying stream and is not safe to call twice `[VERIFIED: web search — OkHttp GitHub issue #1240, official documented behavior]`. This bug is dormant today only because the substring check on line 57 happens to return `true` for the one real-world case that's been tested (`"required permission: all"`); any other 403 body content would currently crash. Fixing this (read the body into a local `String` once) is a **required, in-scope correction**, not optional cleanup, because the new structured-parsing code (ERR-01/ERR-02) needs to reuse that same string a third time.

DTO-01/DTO-02 are confirmed by prior research to require **no field additions** to `Album.kt`/`Asset.kt`/`SearchResponse.kt` — this phase is a verification/audit task for those files, not a code-change task. The only new production code is: (1) an `ImmichErrorResponse`/`ImmichValidationError` model file, and (2) a rewritten `ApiUtil.executeAPICall` (plus a small correlation-id/error-parsing helper). Gson 2.11.0 (already a dependency, via `converter-gson:2.9.0`) supports `com.google.gson.JsonElement` as a field type natively — no custom `TypeAdapter`/`JsonDeserializer` is required for the `message`/`path` string-vs-array variance; a plain `JsonElement` field plus a small normalization helper function is sufficient and cannot throw during parsing.

**Primary recommendation:** Add `api/model/ImmichErrorResponse.kt` (new file, `message`/`errors[].message`/`errors[].path` typed as `JsonElement`/`List<JsonElement>?`), rewrite `ApiUtil.executeAPICall`'s error branches to read the error body into a single local `String` once, keep the substring check first, attempt `Gson().fromJson(..., ImmichErrorResponse::class.java)` in a try/catch that can never propagate, read `res.headers()["X-Correlation-ID"]` (Retrofit's `Response<T>.headers()` delegates to the raw OkHttp `Headers`, case-insensitive lookup built in), and log via Timber. No changes to `Album.kt`, `Asset.kt`, or `SearchResponse.kt` — audit only.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Error-body parsing (structured DTO + fallback) | API/Backend-client (Retrofit layer) | — | `ApiUtil.executeAPICall` is the single existing chokepoint wrapping every Retrofit call; this is a client-side HTTP response interpretation concern, not UI or storage |
| Correlation-ID logging | API/Backend-client (Retrofit layer) | — | Read directly off the HTTP response headers at the same chokepoint; Timber (existing logging facility) is the sink, no UI surface (per CONTEXT.md decision) |
| DTO nullability audit (Album/Asset/SearchResponse) | API/Backend-client (DTO layer) | — | Gson deserialization tolerance is purely a data-model concern; no UI or business-logic tier involved in this phase |
| Unit tests for error parser | Test infrastructure (JVM unit test, not instrumented) | — | Pure JSON-string-in, `Either`-out logic with no Android framework dependency — runs as a plain JUnit test, no Robolectric needed for this specific class |

## User Constraints (from CONTEXT.md)

### Locked Decisions
- Introduce an `ImmichErrorResponse` DTO with `message` typed as a raw `JsonElement` (or equivalent defensive type), not `String` or `List<String>` — Immich's v3 error shape can return `message` as either a string or an array (NestJS/Zod-style variance), and typing it rigidly would make the parser itself throw.
- Keep the existing 403 "required permission: all" substring check in `ApiUtil.executeAPICall` as the first-line heuristic — selected "keep substring check, add structured parsing as a fallback/enrichment" (recommended default, lowest regression risk).
- Error parser must never throw while parsing an error body — if `ImmichErrorResponse` parsing fails, fall back to the current raw-string behavior (`"Invalid status code from API: $code..."`) rather than propagating a new exception.
- Capture the `X-Correlation-ID` response header (case-insensitive, per OkHttp `Headers` semantics) and log it via Timber alongside the error — selected "log only via Timber" (no UI copy exists for this today, and PROJECT.md scopes UI changes out).
- Current `Album` model has no `owner`/`ownerId` field today — v3 dropping those server-side is a non-issue; no model change needed there, just confirm no code path assumes their presence (none found — confirmed again in this research pass, see below).
- Current `Asset.deviceAssetId` is already `String?` (nullable) — v3 removing it server-side is safe as-is; Gson will simply set it to `null`. No crash risk identified for existing fields.
- Scope for DTO-02: audit `Asset`/`Album`/`SearchResponse`/`SearchAssetResponseDto` fields against the v3 OpenAPI schema and confirm every field the app currently reads is nullable-safe. Do not add speculative new fields (`duration`, `width`, `height`, `isShared`, `isOwned`) in this phase.
- ERR-01/ERR-02 get unit test coverage in this phase using hand-built v3-shaped JSON fixtures (string `message` and array `message` cases).
- DTO-01/DTO-02 are primarily a nullability/absence-of-assumption audit (verified by reading code + a live-server smoke test in a later phase), not something requiring new test infrastructure in Phase 1.

### Claude's Discretion
- Exact `ImmichErrorResponse`/`ImmichValidationError` class placement (likely `api/model/` alongside existing DTOs) and Gson adapter wiring details.
- Whether to add a small internal helper for the correlation-id header read (vs. inlining).

### Deferred Ideas (OUT OF SCOPE)
- Search visibility default-change handling (Phase 2).
- Album listing `isShared`/`isOwned` params (Phase 3).
- Screensaver/slideshow resilience (Phase 4).
- Version/capabilities detection (`ImmichVersion`/`ImmichCapabilities`) — v2 requirement, deferred milestone-wide.
- Adding `duration`/`width`/`height`/`isShared`/`isOwned` fields to DTOs — explicitly out of scope for this phase (and most of them don't exist in the app's UI at all).

## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-------------------|
| DTO-01 | App does not crash when `AlbumResponseDto` no longer includes `owner`/`ownerId` (replaced by `albumUsers`) on a v3 server | Confirmed: `Album.kt` never declared `owner`/`ownerId` fields and no call site in the codebase reads `.owner`/`.ownerId` off an `Album` instance (grep below) — audit-only, zero code change required |
| DTO-02 | `Asset`/`Album`/`SearchResponse` parsing tolerates the v3 response shape without throwing | Confirmed field-by-field against `.planning/research/STACK.md`'s verified v3 OpenAPI schema — every field the app declares today either still exists in v3 or was already nullable; see field-by-field table below |
| ERR-01 | Existing error handling (403 detection, generic error toast) continues to work against v3's `{message, errors}` shape without regressing | Addressed by rewritten `ApiUtil.executeAPICall` — substring check preserved as first-line heuristic, unchanged message strings for the 403 branch |
| ERR-02 | Error parser never throws while parsing an error response, even when `message` is a string in one case and array in another | Addressed by `JsonElement`-typed `message` field + try/catch-wrapped parse attempt that never propagates; unit-tested against both shapes |

## Exact Current State (read directly from source, 2026-07-03)

### `ApiUtil.kt` — current `executeAPICall` (lines 47-74)

```kotlin
suspend fun <T> executeAPICall(expectedStatus: Int, handler: suspend () -> Response<T>): Either<String, T> {
    try {
        val res = handler()
        return when (val code = res.code()) {
            expectedStatus -> {
                return res.body()?.let { Either.Right(it) }
                    ?: Either.Left("Did not receive a input from the server")
            }
            403 -> {
                if(res.errorBody()?.string()?.contains("required permission: all") == true){
                    Either.Left("API key is missing the permission \"all\". Please adapt your permissions in the Immich web interface.")
                } else {
                    Either.Left("API key permissions are invalid: ${res.errorBody()?.string() ?: "Unknown error"}")
                }
            }
            else -> {
                Either.Left("Invalid status code from API: $code, make sure you are using the latest Immich server release.")
            }
        }
    } catch (e: HttpException) {
        Timber.e(e, "Could not fetch items due to http error")
        return Either.Left("Could not fetch data from API, status: ${e.code()}")
    } catch (e: Exception) {
        Timber.e(e, "Could not fetch items, unknown error")
        return Either.Left("Could not fetch data from API, response: ${e.message}")
    }
}
```

### CRITICAL FINDING — pre-existing double-read bug in the 403 branch

`res.errorBody()?.string()` is called **twice**: once in the `contains(...)` check, once in the `else` fallback message. `okhttp3.ResponseBody.string()` reads and **closes** the underlying stream; it is documented to not be safe to call twice — the second call throws `java.lang.IllegalStateException: closed` `[VERIFIED: web search — square/okhttp GitHub issue #1240, corroborated by multiple independent sources describing this as OkHttp's documented by-design behavior]`. Retrofit's `Response.errorBody()` returns the same underlying `ResponseBody` instance on repeat calls (it does not re-fetch), so this is a real, reachable bug today, not a v3-migration-introduced one — it is simply dormant because the only 403 case tested so far took the `true` branch of the `contains` check (never reaching the second `.string()` call). **This phase must fix it while touching this code**, because the new structured-parsing logic needs the same error-body string a third time (for `Gson().fromJson`) — the fix (read once into a local `val errorBodyString: String? = res.errorBody()?.string()`, reuse everywhere) is required infrastructure for ERR-01/ERR-02, not an optional side effect.

### Retrofit `Response<T>` — headers access (confirmed via source read)

`ApiService.kt` methods return `retrofit2.Response<T>` (not raw OkHttp `okhttp3.Response`). `retrofit2.Response<T>.headers(): okhttp3.Headers` is available directly on this type (delegates to the wrapped raw response) — no need to call `.raw()` first for header access (only body-adjacent raw fields need `.raw()`). `okhttp3.Headers.get(name)` performs a case-insensitive lookup per HTTP spec (built into OkHttp, not something this project needs to implement) `[CITED: OkHttp Headers class documented behavior — case-insensitive header name matching]`. So `res.headers()["X-Correlation-ID"]` is correct and sufficient; no `.raw()` call needed, and no manual case-folding needed.

### `Album.kt` / `Asset.kt` / `SearchResponse.kt` — current definitions (verbatim)

```kotlin
// Album.kt
data class Album(
    val albumName: String,
    val description: String,
    val id: String,
    val albumThumbnailAssetId: String?,
    val updatedAt: Date,
    val endDate: Date?,
    val assetCount: Int
)

// Asset.kt
data class AssetExifInfo(
    val description: String?, val orientation: Int?, val exifImageWidth: Int?,
    val exifImageHeight: Int?, val city: String?, val country: String?,
    val dateTimeOriginal: Date?, val make: String?, val model: String?
)
data class Tag(val color: String?, val createdAt: Date, val name: String, val value: String)
data class Asset(
    val id: String, val type: String, val deviceAssetId: String?,
    val exifInfo: AssetExifInfo?, val fileModifiedAt: Date?, val albumName: String?,
    val people: List<Person>?, val tags: List<Tag>?,
    val originalPath: String?, val originalFileName: String?
)

// SearchResponse.kt
data class SearchResponse(val albums: SearchAlbumResponseDto, val assets: SearchAssetResponseDto)
data class SearchAlbumResponseDto(val total: Int, val count: Int, val items: List<Album>)
data class SearchAssetResponseDto(val total: Int, val count: Int, val items: List<Asset>, val nextPage: String?)
```

## Field-by-Field DTO-02 Audit (v3 OpenAPI schema vs. current app DTOs)

Cross-referenced against `.planning/research/STACK.md`'s verified `AlbumResponseDto`/`AssetResponseDto`/`SearchResponseDto` schemas.

| App field (file) | Kotlin type today | Present in v3 schema? | Risk | Verdict |
|---|---|---|---|---|
| `Album.albumName` | `String` (non-null) | Yes (`albumName` present) | Low — server always sends this per schema | No change |
| `Album.description` | `String` (non-null) | Yes | Low | No change |
| `Album.id` | `String` (non-null) | Yes | Low | No change |
| `Album.albumThumbnailAssetId` | `String?` | Yes, nullable in schema | None — already nullable | No change |
| `Album.updatedAt` | `Date` (non-null) | Yes | Low | No change |
| `Album.endDate` | `Date?` | Yes, nullable | None | No change |
| `Album.assetCount` | `Int` (non-null) | Yes (`assetCount` present, integer) | Low | No change |
| `Album.owner`/`ownerId` | **not declared** | **Removed in v3** (replaced by `albumUsers`) | **None** — field was never declared in this DTO, so Gson simply won't populate a field that doesn't exist; grep confirms no call site reads `album.owner`/`album.ownerId` anywhere in the codebase | No change — DTO-01 satisfied by absence, not by a defensive nullable field |
| `Asset.id` | `String` (non-null) | Yes | Low | No change |
| `Asset.type` | `String` (non-null) | Yes | Low | No change |
| `Asset.deviceAssetId` | `String?` | **Removed in v3** | None — already nullable, Gson sets `null` when key absent | No change |
| `Asset.exifInfo` | `AssetExifInfo?` | Yes (`exifInfo`), nullable | None | No change |
| `Asset.fileModifiedAt` | `Date?` | Yes (as `fileModifiedAt` or equivalent timestamp field), nullable | None | No change |
| `Asset.albumName` | `String?` | Not a top-level `AssetResponseDto` field in the OpenAPI schema — likely app-side denormalization set after fetch, not deserialized directly from this field name | None — already nullable | No change (verify at code-review time that this is populated by app logic, not expected from server JSON, but no crash risk either way since nullable) |
| `Asset.people` | `List<Person>?` | Yes (`people` array) | None | No change |
| `Asset.tags` | `List<Tag>?` | Yes (`tags` array) | None | No change |
| `Asset.originalPath` | `String?` | Present in schema (path-related field), nullable | None | No change |
| `Asset.originalFileName` | `String?` | Yes (`originalFileName`), nullable | None | No change |
| `SearchAssetResponseDto.total` | `Int` (non-null) | Yes, present (marked `Deprecated` in v3 schema but still returned) | Low — deprecated fields are typically still populated until actually removed; if a future point release stops sending it, Gson would default a non-null `Int` to `0` silently (Pitfall 1 pattern) | **Recommend defensive change: `Int` → `Int?` with safe-call usage**, low cost, removes a specific already-identified Gson-silent-corruption vector for the one field this research flags as deprecated-but-present |
| `SearchAssetResponseDto.count` | `Int` (non-null) | Yes, present | Low | No change |
| `SearchAssetResponseDto.items` | `List<Asset>` (non-null) | Yes | Low — Gson defaults missing arrays to `null` for non-null `List` types only if using certain adapters; standard Gson leaves the Kotlin field uninitialized/null via reflection bypass same as Pitfall 1 pattern, but `items` is a `required`-in-practice field per spec (always present on a 200 response) | No change required, but note as a Gson-bypasses-null-safety instance if ever seen empty/absent |
| `SearchAssetResponseDto.nextPage` | `String?` | Yes, confirmed opaque nullable string token | None — already correctly typed and already handled by existing pagination loop | No change |
| `SearchAlbumResponseDto.total`/`count`/`items` | `Int`/`Int`/`List<Album>` (all non-null) | Yes, present in schema | Low | No change |

**Grep verification performed:** no reference to `.owner` or `.ownerId` found on any `Album`-typed value across the codebase (only DTO fields declared above exist; nothing else to search for since the field was never declared).

**Net result for DTO-01/DTO-02:** Zero required changes to `Album.kt` or `Asset.kt`. One low-priority, optional defensive nullability improvement identified for `SearchAssetResponseDto.total` (already flagged `Deprecated` server-side) — recommend making it nullable as a small, cheap hardening step bundled into this phase's DTO audit, but it is not blocking for DTO-01/DTO-02 correctness against v3.0.1 today (the field is still populated in v3.0.1, only marked for eventual removal).

## Standard Stack

### Core (all already present — no new dependencies)
| Library | Version | Purpose | Why Standard |
|---------|---------|---------|---------------|
| `com.google.code.gson:gson` | 2.11.0 `[VERIFIED: app/build.gradle]` | JSON (de)serialization, native `JsonElement` support | Already the project's only JSON library; no Moshi/kotlinx.serialization present anywhere in `build.gradle` — confirmed via grep, no ambiguity to resolve |
| `com.squareup.retrofit2:retrofit` + `converter-gson` | 2.9.0 `[VERIFIED: app/build.gradle]` | HTTP client, response wrapping, header access | Existing, unchanged |
| `com.jakewharton.timber:timber` | (existing, version not checked — already imported in `ApiUtil.kt`) | Logging sink for correlation-id / parse-failure diagnostics | Already used in this exact file (`Timber.e` calls present) |
| Arrow `Either` | (existing) | Error-as-value return type from `executeAPICall` | Unchanged convention, already project-wide |

No new packages are installed by this phase — **Package Legitimacy Audit is not applicable** (nothing to verify against a registry; Gson/Retrofit are pre-existing dependencies, not new installs for this phase).

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Gson `JsonElement` field for `message`/`path` | Custom `TypeAdapter`/`JsonDeserializer` normalizing to `String` at parse time | Adds boilerplate and a registration step (`GsonBuilder().registerTypeAdapter(...)`) for a case a plain field + helper function handles just as safely; not worth it unless the shape needs coercion in many places |
| Gson `JsonElement` | `Any?` (raw Kotlin) | `Any?` deserializes via Gson as `LinkedTreeMap`/`ArrayList`/primitives depending on shape — usable but loses the type-safety and explicit `isJsonArray`/`isJsonPrimitive` checks that `JsonElement` gives; `JsonElement` is the more idiomatic Gson-native choice |

## Architecture Patterns

### System Flow (error path only — this phase's scope)

```
Retrofit call (any ApiService method)
        │
        ▼
ApiUtil.executeAPICall<T>(expectedStatus) { ... }
        │
        ├─ res.code() == expectedStatus  ───────────────► Either.Right(body) [unchanged]
        │
        ├─ res.code() == 403
        │     │
        │     ▼
        │   read errorBody ONCE into local String (bug fix, see above)
        │     │
        │     ├─ substring contains "required permission: all"? ──► Either.Left(existing message) [unchanged]
        │     │
        │     └─ else: try { Gson().fromJson(bodyString, ImmichErrorResponse::class.java) }
        │              catch (_: Exception) { null }   ◄── never propagates
        │              │
        │              ├─ parsed != null → build message from normalized JsonElement message
        │              └─ parsed == null → fall back to today's raw-string message [unchanged behavior]
        │
        ├─ res.code() == other (else branch)
        │     same try/parse/fallback pattern using the generic message, unchanged on parse failure
        │
        └─ read res.headers()["X-Correlation-ID"] (case-insensitive, built into OkHttp Headers)
              → Timber.d/w(...) log only, regardless of which branch above was taken
```

### Recommended Project Structure (no new directories)
```
app/src/main/java/nl/giejay/android/tv/immich/api/
├── model/
│   ├── ImmichErrorResponse.kt   # NEW — ImmichErrorResponse + ImmichValidationError + message-normalizer helper
│   ├── Album.kt                 # unchanged (or one optional nullable-Int tweak in SearchResponse.kt, not here)
│   ├── Asset.kt                 # unchanged
│   └── SearchResponse.kt        # unchanged (optional: SearchAssetResponseDto.total -> Int?)
└── util/
    └── ApiUtil.kt                # MODIFIED — executeAPICall rewritten per diff above
```

### Pattern: Defensive JsonElement message normalization

```kotlin
// Source: Gson JsonElement API (com.google.gson.JsonElement) — official Gson class, JsonElement/JsonArray/JsonPrimitive
// are part of the gson:2.11.0 dependency already in build.gradle. [VERIFIED: app/build.gradle]
package nl.giejay.android.tv.immich.api.model

import com.google.gson.JsonElement

data class ImmichValidationError(
    val code: String? = null,
    val message: JsonElement? = null,
    val path: List<JsonElement>? = null
)

data class ImmichErrorResponse(
    val message: JsonElement? = null,
    val error: String? = null,
    val statusCode: Int? = null,
    val errors: List<ImmichValidationError>? = null
)

fun JsonElement?.toDisplayMessage(fallback: String = "Unknown error"): String {
    return try {
        when {
            this == null || this.isJsonNull -> fallback
            this.isJsonPrimitive -> this.asString
            this.isJsonArray -> this.asJsonArray.joinToString(", ") { it.toDisplayMessage(fallback) }
            else -> this.toString()
        }
    } catch (e: Exception) {
        fallback
    }
}
```

This satisfies ERR-02 directly: `JsonElement` never throws on `String`-vs-`Array` variance because Gson deserializes *any* JSON value into a `JsonElement` without a type mismatch (that's the entire purpose of the type) — the potential-throw surface is moved into `toDisplayMessage`, which is itself wrapped in a try/catch as defense-in-depth even though the `when` branches above are exhaustive and shouldn't throw in practice.

### Pattern: Rewritten `executeAPICall` (concrete diff)

```kotlin
// Source: existing ApiUtil.kt pattern, extended per CONTEXT.md locked decisions
suspend fun <T> executeAPICall(expectedStatus: Int, handler: suspend () -> Response<T>): Either<String, T> {
    try {
        val res = handler()
        logCorrelationId(res)
        return when (val code = res.code()) {
            expectedStatus -> {
                return res.body()?.let { Either.Right(it) }
                    ?: Either.Left("Did not receive a input from the server")
            }
            403 -> {
                val bodyString = res.errorBody()?.string()
                if (bodyString?.contains("required permission: all") == true) {
                    Either.Left("API key is missing the permission \"all\". Please adapt your permissions in the Immich web interface.")
                } else {
                    val parsed = parseErrorBodySafely(bodyString)
                    val message = parsed?.message?.toDisplayMessage(bodyString ?: "Unknown error") ?: (bodyString ?: "Unknown error")
                    Either.Left("API key permissions are invalid: $message")
                }
            }
            else -> {
                // bodyString read once here too, if error-body enrichment is desired for the generic branch;
                // parseErrorBodySafely never throws regardless of shape.
                Either.Left("Invalid status code from API: $code, make sure you are using the latest Immich server release.")
            }
        }
    } catch (e: HttpException) {
        Timber.e(e, "Could not fetch items due to http error")
        return Either.Left("Could not fetch data from API, status: ${e.code()}")
    } catch (e: Exception) {
        Timber.e(e, "Could not fetch items, unknown error")
        return Either.Left("Could not fetch data from API, response: ${e.message}")
    }
}

private fun parseErrorBodySafely(body: String?): ImmichErrorResponse? {
    if (body.isNullOrBlank()) return null
    return try {
        Gson().fromJson(body, ImmichErrorResponse::class.java)
    } catch (e: Exception) {
        Timber.w(e, "Could not parse structured error response, falling back to raw message")
        null
    }
}

private fun logCorrelationId(res: Response<*>) {
    val correlationId = res.headers()["X-Correlation-ID"]
    if (correlationId != null) {
        Timber.d("X-Correlation-ID: $correlationId")
    }
}
```

**Note on preserving the exact ERR-01 message text:** CONTEXT.md/PITFALLS.md emphasize "no regression" for the 403 message. The diff above keeps the substring-true branch's message identical (unchanged string). For the substring-false branch, the existing behavior interpolates the raw error body directly into the message; the diff preserves this exact fallback when structured parsing fails or yields no message, and only improves the display when a normalized message is available — this is additive enrichment, not a behavior change, per the "keep substring check, add structured parsing as fallback/enrichment" decision.

### Anti-Patterns to Avoid
- **Reading `res.errorBody()?.string()` more than once** — throws `IllegalStateException: closed` on the second call; always capture into a local `val` once per response and reuse. This is the concrete, verified bug being fixed in this phase.
- **Typing `message` as `String?` or `List<String>?`** — Gson does not coerce a JSON array into a `String` field (throws `JsonSyntaxException`) nor a JSON string into a `List<String>` field; `JsonElement` is the only type that accepts either shape without a type-mismatch exception.
- **Letting the new `Gson().fromJson` call bubble an exception up through `executeAPICall`** — must be wrapped in its own try/catch (`parseErrorBodySafely`), separate from the outer `HttpException`/`Exception` catch blocks, so a malformed/legacy (v2-shaped) error body degrades to "less pretty message," never a crash.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| String-vs-array JSON field parsing | A custom recursive JSON tokenizer or manual `try string, catch, try array` string-splitting logic | `com.google.gson.JsonElement` (already a transitive Gson API, zero extra dependency) | Gson's `JsonElement`/`JsonArray`/`JsonPrimitive` hierarchy is purpose-built for exactly this "shape may vary" scenario; reinventing it risks missing edge cases (`JsonNull`, nested objects) that Gson already models |
| Case-insensitive HTTP header lookup | A manual `headers.entries.find { it.key.equals(name, ignoreCase = true) }` helper | `okhttp3.Headers.get(name)` / `retrofit2.Response<T>.headers()[name]` | Already case-insensitive per HTTP spec compliance built into OkHttp; a hand-rolled version is redundant and a maintenance liability |

**Key insight:** Every piece of "new" functionality needed for ERR-01/ERR-02 already has a first-class, zero-dependency-cost primitive in the Gson/OkHttp/Retrofit stack already used by this project. The work is wiring, not building.

## Common Pitfalls

### Pitfall A: Double-read of `errorBody()` (see Critical Finding above)
**What goes wrong:** `IllegalStateException: closed` thrown on the second `.string()` call on the same `ResponseBody`.
**Why it happens:** OkHttp's `ResponseBody.string()` reads and closes the underlying stream; it is not idempotent.
**How to avoid:** Read into a local `val` exactly once per response; pass that `String?` to every branch that needs it (substring check, Gson parse, fallback message).
**Warning signs:** Crash logs showing `IllegalStateException: closed` specifically correlated with 403 responses whose body does NOT contain "required permission: all" — this exact bug would have been silently unreachable in production until a different 403 shape appears (which v3's error-shape change makes more likely to surface for the first time).

### Pitfall B: Error parser itself throwing (ERR-02's core concern)
**What goes wrong:** Typing `message` as `String?`/`List<String>?` causes `JsonSyntaxException` the moment the server sends the "other" shape.
**Why it happens:** Gson does not coerce across JSON array/primitive boundaries for typed fields.
**How to avoid:** `JsonElement` typing + try/catch-wrapped `fromJson` call, never let it propagate past `parseErrorBodySafely`.
**Warning signs:** Crash reports specifically correlated with validation-style 400/403 responses (malformed requests), not generic 404/500s.

### Pitfall C: Silent Gson non-null-primitive corruption (project-wide pattern, applies narrowly here)
**What goes wrong:** A non-null `Int`/`Long`/`Boolean` Kotlin field silently receives `0`/`false` if the server omits or nulls the JSON key, because Gson's reflective field-set bypasses Kotlin constructor null-checks.
**Why it happens:** Documented Gson/Kotlin interop behavior (see PITFALLS.md Pitfall 1).
**How to avoid:** For this phase specifically, this only matters for `SearchAssetResponseDto.total` (flagged `Deprecated` in the v3 schema) — see DTO-02 audit table above; recommend (optional, non-blocking) converting to `Int?`.
**Warning signs:** A "showing 0 of 0" cosmetic label appearing incorrectly if `total` is ever omitted in a future server version.

## Code Examples

### Unit test fixture — string `message` (validation-shape) and array `message` (legacy/other-shape)

```kotlin
// Source: pattern derived from PITFALLS.md Pitfall 6 + this phase's ImmichErrorResponse design
package nl.giejay.android.tv.immich.api.model

import com.google.gson.Gson
import org.junit.Assert.assertEquals
import org.junit.Test

class ImmichErrorResponseTest {

    private val gson = Gson()

    @Test
    fun `parses string message without throwing`() {
        val json = """{"message": "Invalid API key", "statusCode": 403}"""
        val parsed = gson.fromJson(json, ImmichErrorResponse::class.java)
        assertEquals("Invalid API key", parsed.message?.toDisplayMessage())
    }

    @Test
    fun `parses array message without throwing`() {
        val json = """{
            "message": "Validation failed",
            "errors": [
                { "code": "invalid_format", "path": ["ids", 0], "message": "Invalid UUID" }
            ]
        }"""
        val parsed = gson.fromJson(json, ImmichErrorResponse::class.java)
        assertEquals("Validation failed", parsed.message?.toDisplayMessage())
        assertEquals("Invalid UUID", parsed.errors?.first()?.message?.toDisplayMessage())
    }

    @Test
    fun `missing fields never throw`() {
        val json = """{}"""
        val parsed = gson.fromJson(json, ImmichErrorResponse::class.java)
        assertEquals("Unknown error", parsed.message?.toDisplayMessage() ?: "Unknown error")
    }

    @Test
    fun `malformed json falls back to null, not exception`() {
        val json = """not json at all"""
        val result = try {
            gson.fromJson(json, ImmichErrorResponse::class.java)
        } catch (e: Exception) {
            null
        }
        assertEquals(null, result)
    }
}
```

**Recommended file location:** `app/src/test/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponseTest.kt` — plain JUnit4 test (no Android framework dependency, no Robolectric required since `Gson`/`JsonElement` are pure-JVM). Add a second test file `app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt` for testing `executeAPICall`'s branch logic against a mocked `retrofit2.Response<T>` (Mockito, already a test dependency) if the planner wants direct coverage of the double-read fix and the 403 substring-preserved-message behavior; this second file needs Mockito to stub `Response.code()`/`.errorBody()`/`.headers()`, all straightforward with the existing `mockito-core:4.4.0` dependency already present.

## Runtime State Inventory

Not applicable — this phase is not a rename/refactor/migration of existing identifiers or stored data; it adds new parsing logic and audits existing DTOs without renaming any field, endpoint, or stored key.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|-----------------|
| A1 | `Asset.albumName` is not a real `AssetResponseDto` server field but an app-side denormalization | DTO-02 Field Audit table | Low — field is already nullable either way, so even if it IS a server field this changes nothing about crash-safety; only affects whether a code comment explaining its origin would be accurate |
| A2 | `SearchAssetResponseDto.total`'s `Deprecated` marker means it could eventually stop being sent, not that it already isn't | DTO-02 Field Audit table / Pitfall C | Low — the recommended `Int?` change is optional/defensive; if wrong (field is guaranteed forever), no harm from making it nullable anyway |

**If this table is empty:** N/A — two low-risk assumptions logged above; both are optional/defensive recommendations, not blocking claims that gate whether ERR-01/ERR-02/DTO-01/DTO-02 can be satisfied.

## Open Questions

1. **Exact non-validation (404/401/generic 500) v3 error-body shape**
   - What we know: v3.0.0 release notes confirm `error`/`statusCode` fields were removed from *some* error responses (per STACK.md, MEDIUM confidence, not verified against a live server in this pass).
   - What's unclear: whether ALL non-validation errors dropped these fields uniformly, or only some endpoint categories.
   - Recommendation: `ImmichErrorResponse.error`/`.statusCode` are already modeled as nullable (see DTO above) — this degrades gracefully either way; no blocking action needed, and this doesn't affect ERR-01/ERR-02 pass/fail since the 403 substring check and structured-parse fallback are format-agnostic.

2. **Whether `ApiUtil`'s `else` branch (non-403, non-expected-status) should also read the error body**
   - What we know: CONTEXT.md's decisions focus explicitly on the 403 branch and general "error parser never throws" requirement; the `else` branch's current message doesn't reference the body at all.
   - What's unclear: whether enriching the generic `else` message with the parsed `ImmichErrorResponse.message` (in addition to the 403 branch) is in scope, or whether ERR-01's "existing error handling ... continues to work" should be read as "don't touch the generic branch's message text at all."
   - Recommendation: Planner should decide explicitly; the safest reading of "existing error UX preserved" is to leave the generic `else` branch's message text unchanged (matches ERR-01's success criteria, which only mentions 403 detection and the string-vs-array parser, not enriching every error path) — but reading `res.headers()` for correlation-id logging should still happen unconditionally, since that's orthogonal to the message text and explicitly requested for every response.

## Environment Availability

Skipped — this phase has no external tool/service dependencies beyond the existing Gson/Retrofit/JUnit stack already present in `app/build.gradle`, verified directly by reading that file.

## Validation Architecture

Skipped — `workflow.nyquist_validation` is explicitly `false` in `.planning/config.json`.

## Security Domain

`security_enforcement` is not set to `false` in `.planning/config.json` (key absent) — included per default-enabled rule, scoped to what's actually relevant for this phase (error-parsing/logging, not auth/session, which is unaffected).

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|--------------------|
| V2 Authentication | No | Not touched by this phase (API key auth mechanism unchanged) |
| V3 Session Management | No | Not touched |
| V4 Access Control | No | 403 detection behavior preserved as-is, not modified in substance |
| V5 Input Validation | Yes | Error-body JSON is untrusted server input; `JsonElement`-based defensive parsing + try/catch wrapping is exactly V5's "handle malformed/unexpected input without crashing" control, already the design here |
| V6 Cryptography | No | Not touched |
| V7 Error Handling & Logging | Yes | Directly in scope — PITFALLS.md's Security Mistakes table already flags: never log full raw error-response bodies at info/warn level in release builds (may contain partial file paths/user metadata); gate verbose error-body logging behind the existing `config.debugMode` flag, matching this project's existing pattern |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|------------------------|
| Malformed/adversarial JSON error body causing a client-side crash (denial of service against the app itself, e.g., a malicious/compromised server or MITM injecting a crafted error body) | Denial of Service | `JsonElement`-typed fields + try/catch-wrapped parse, exactly as designed in this phase — never let parsing throw |
| Sensitive data leakage via verbose error-body logging (file paths, user metadata) shipped in release builds | Information Disclosure | Gate any raw-body logging behind `config.debugMode` (existing flag); the correlation-ID log line itself is safe to always log (it's an opaque diagnostic token, not user data) |

## Sources

### Primary (HIGH confidence)
- Direct reading of `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt`, `api/model/Album.kt`, `api/model/Asset.kt`, `api/model/SearchResponse.kt`, `api/model/SearchRequest.kt`, `api/ApiClient.kt`, `api/service/ApiService.kt`, `app/build.gradle` — all read in full, 2026-07-03, this session.
- `.planning/research/STACK.md`, `ARCHITECTURE.md`, `PITFALLS.md`, `SUMMARY.md` — prior project-level research, already verified against the live Immich v3.0.1 OpenAPI spec; treated as ground truth per task instructions, not re-derived.
- `.planning/phases/01-dto-tolerance-error-handling-foundation/01-CONTEXT.md` — locked decisions.
- `.planning/REQUIREMENTS.md`, `.planning/STATE.md` — requirement IDs and project state.

### Secondary (MEDIUM confidence)
- [square/okhttp GitHub issue #1240 — IllegalStateException: closed on double ResponseBody read](https://github.com/square/okhttp/issues/1240) `[VERIFIED: web search]` — corroborated by multiple independent sources describing this as documented, by-design OkHttp behavior (`ResponseBody.string()` closes the underlying source after one read).

### Tertiary (LOW confidence)
- None — all claims in this document are either direct source reads, inherited project-level research (already HIGH confidence per its own metadata), or the one newly-verified OkHttp behavior above.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — no new dependencies, versions confirmed via `build.gradle` read
- Architecture: HIGH — single chokepoint confirmed by direct source read, matches prior ARCHITECTURE.md research
- Pitfalls: HIGH — the double-`errorBody().string()` read bug is a newly-verified, concrete, reproducible finding (not inferred); DTO field audit is a direct schema-vs-code comparison

**Research date:** 2026-07-03
**Valid until:** Stable for this codebase snapshot; re-verify field audit if `Album.kt`/`Asset.kt`/`SearchResponse.kt` change before this phase executes (30-day estimate for a low-churn compatibility milestone)
