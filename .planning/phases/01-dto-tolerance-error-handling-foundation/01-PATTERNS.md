# Phase 1: DTO Tolerance & Error-Handling Foundation - Pattern Map

**Mapped:** 2026-07-03
**Files analyzed:** 3 (1 new, 1 modified, 1 new test; DTO audit files unchanged)
**Analogs found:** 3 / 3

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|--------------------|------|-----------|-----------------|----------------|
| `app/src/main/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponse.kt` (NEW) | model (DTO) | transform (JSON→data class) | `app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchResponse.kt` (nested DTO family, no imports, plain data classes) | exact — same package, same "flat data class family in one file" convention |
| `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt` (MODIFIED — `executeAPICall`) | service/utility (HTTP response interpreter) | request-response + error-handling | itself (existing `executeAPICall`, lines 47-74) — this phase extends the same function in place | exact — modifying the existing chokepoint, not creating a new analog-driven file |
| `app/src/test/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponseTest.kt` (NEW) | test (JUnit4, pure-JVM) | transform (JSON string → assertion) | `app/src/test/java/nl/giejay/android/tv/immich/album/AlbumDetailsFragmentTest.kt` (fully commented-out, but only test file in repo showing JUnit4 + backtick-name convention) | partial — only structural/style analog exists (test is inert); no working JUnit test currently compiles in this repo |
| `app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt` (NEW, optional per RESEARCH.md Open Question 2) | test (JUnit4 + Mockito, pure-JVM) | request-response (mocked `Response<T>`) | `app/src/test/java/nl/giejay/android/tv/immich/album/AlbumDetailsFragmentTest.kt` (Mockito `mock(...)`/`when(...)` usage pattern) | partial — same reasoning as above |
| `Album.kt`, `Asset.kt`, `SearchResponse.kt` (AUDIT ONLY — no changes expected) | model (DTO) | transform | n/a — audit, not creation | n/a |

## Pattern Assignments

### `api/model/ImmichErrorResponse.kt` (model, transform) — NEW FILE

**Analog:** `api/model/SearchResponse.kt` (full file, 15 lines) and `api/model/Person.kt` (full file, 12 lines)

**Package/imports pattern** — this package's DTO files use **no imports beyond `java.util.Date`/`java.util.UUID` when needed**, and never import Gson annotations (no `@SerializedName` used anywhere in `api/model/`, confirmed by reading `Album.kt`, `Asset.kt`, `SearchResponse.kt`, `Person.kt` — field names match JSON keys directly, relying on Gson's default reflective field-name matching):
```kotlin
package nl.giejay.android.tv.immich.api.model

// only import what the fields need, e.g.:
import com.google.gson.JsonElement
```

**Core DTO pattern** — plain `data class`, multiple related DTOs co-located in one file when they form a response family (mirrors `SearchResponse.kt`'s `SearchResponse` / `SearchAlbumResponseDto` / `SearchAssetResponseDto` grouping, and `Person.kt`'s `Person` / `PeopleResponse` grouping):
```kotlin
// SearchResponse.kt (verbatim, lines 1-14) — the direct structural analog
package nl.giejay.android.tv.immich.api.model

data class SearchResponse(
    val albums: SearchAlbumResponseDto,
    val assets: SearchAssetResponseDto)

data class SearchAlbumResponseDto(val total: Int,
                                  val count: Int,
                                  val items: List<Album>)

data class SearchAssetResponseDto(val total: Int,
                                  val count: Int,
                                  val items: List<Asset>,
                                  val nextPage: String?)
```
Apply the same convention to `ImmichErrorResponse` + `ImmichValidationError` (both in one file, per RESEARCH.md's exact proposed shape — see RESEARCH.md lines 234-262 for the full concrete definition, already vetted against Gson 2.11.0's native `JsonElement` support). Nullable fields use bare `Type?` (no default `= null` needed for pure DTOs per this codebase's existing style — note `Album.kt`/`Asset.kt`/`Person.kt` never use `= null` defaults on constructor params even for nullable fields), though RESEARCH.md's proposed snippet does use `= null` defaults for the new error DTO — either is acceptable since no analog dictates it either way for a JSON-parse-only DTO; prefer no-default to match the stricter existing convention unless Gson's no-arg-constructor-avoidance requires a default (it doesn't, Gson uses `Unsafe` field-set instantiation regardless).

**Extension/helper function pattern** — no existing analog in `api/model/` for a top-level extension function; this is genuinely new territory for this package, so follow RESEARCH.md's `JsonElement?.toDisplayMessage()` design directly (RESEARCH.md lines 251-263) as the closest thing to ground truth for this file.

---

### `api/util/ApiUtil.kt` — `executeAPICall` (utility, request-response) — MODIFIED IN PLACE

**Analog:** itself — no external analog needed; extend the existing function.

**Current full pattern to extend** (`api/util/ApiUtil.kt` lines 47-74, read verbatim in this session):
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
**Bug to fix while extending:** `res.errorBody()?.string()` is called twice (line 57 and line 60 above) — `okhttp3.ResponseBody.string()` closes the stream on first read, so the second call throws `IllegalStateException: closed`. Read once into a local `val bodyString: String? = res.errorBody()?.string()` and reuse for the substring check, the Gson parse attempt, and any fallback message. RESEARCH.md lines 267-321 contains the exact target diff — treat that as the concrete target shape, not just a suggestion, since it was derived directly from this same source read.

**Imports already in file** (`api/util/ApiUtil.kt` lines 1-9) — reuse as-is, add `import com.google.gson.Gson` and `import nl.giejay.android.tv.immich.api.model.ImmichErrorResponse` (plus `.toDisplayMessage` extension import if not same-package... it is same top-level package `api`, but `model` vs `util` are different sub-packages, so an explicit import of the extension function is required):
```kotlin
package nl.giejay.android.tv.immich.api.util

import arrow.core.Either
import nl.giejay.android.tv.immich.shared.prefs.HOST_NAME
import nl.giejay.android.tv.immich.shared.prefs.PreferenceManager
import retrofit2.HttpException
import retrofit2.Response
import timber.log.Timber
import java.util.UUID
```

**Error-handling pattern already established** (lines 67-73 above) — `HttpException` caught separately from generic `Exception`, both funnel to `Timber.e(e, "<message>")` then `Either.Left(...)`. New `parseErrorBodySafely` try/catch must be a **separate, inner** try/catch (per RESEARCH.md's anti-pattern warning) — do not fold it into these two outer catch blocks, since a JSON-parse failure inside the 403/else branches must not escape as an uncaught exception to the outer catch (which would be technically safe but changes the returned message text/semantics unexpectedly).

**Timber call-site convention (project-wide)** — from `HomeFragment.kt:42`, `MainActivity.kt:29`, `screensaver/ScreenSaverService.kt:146`, `auth/AuthByPhoneFragment.kt:145`:
```kotlin
Timber.i("Loaded Home")                                    // info, no exception
Timber.e(e, "Could not fetch assets from Immich for Screensaver")  // error, exception + message
Timber.e("Could not fetch qr", e)                          // note: this file uses (message, e) order — inconsistent in codebase
```
This codebase is inconsistent on `Timber.e(e, message)` vs `Timber.e(message, e)` argument order across files; **follow `ApiUtil.kt`'s own existing convention** (`Timber.e(e, "message")` — exception first) for any new log lines in this file, since consistency within the file being modified matters more than matching a different file. For the correlation-ID log (info-level, no exception object), match the `Timber.i("message")` pattern from `HomeFragment.kt`/`MainActivity.kt`: `Timber.d("X-Correlation-ID: $correlationId")` (RESEARCH.md uses `Timber.d`; `Timber.i` is equally consistent with project convention — either level is acceptable, no analog dictates debug vs info for this specific case).

---

### `api/model/ImmichErrorResponseTest.kt` (test, transform) — NEW FILE

**Analog:** `app/src/test/java/nl/giejay/android/tv/immich/album/AlbumDetailsFragmentTest.kt` (structural/style analog only — entire file is commented out, does not currently compile/run)

**Style pattern extracted** (lines 1-82, commented-out but shows conventions):
```kotlin
package nl.giejay.android.tv.immich.album

import arrow.core.Either
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.test.runTest
import nl.giejay.android.tv.immich.api.ApiClient
import nl.giejay.android.tv.immich.api.model.Asset
import org.junit.Assert.*
import org.junit.Before
import org.junit.Test
import org.mockito.Mockito.*

@OptIn(ExperimentalCoroutinesApi::class)
class AlbumDetailsFragmentTest {
    @Before
    fun setUp() { /* ... */ }

    @Test
    fun `loadItems returns assets for valid bucket`() = runTest {
        // Arrange / Act / assertTrue(...) / assertEquals(...)
    }
}
```
Conventions to carry forward: backtick-quoted descriptive test names (`` `parses string message without throwing` ``), `org.junit.Assert.*` static imports, one `@Test` per behavior. Since this is a pure-JVM JSON parsing test with no coroutines/fragment/Android dependency, `@OptIn(ExperimentalCoroutinesApi::class)` and `runTest` are NOT needed — RESEARCH.md's proposed test file (lines 363-413) is the correct, more minimal shape to follow; use it directly as the primary template since the AlbumDetailsFragmentTest analog contributes only naming/assertion style, not structure (it's Android/coroutine-flavored, this new test isn't).

**Test dependencies already available** (`app/build.gradle`, confirmed present): `junit:4.13.2`, `mockito-core:4.4.0`, `mockito-inline:4.4.0`, `robolectric:4.7.3`, `kotlinx-coroutines-test:1.6.0-native-mt`. No new dependency needed — `Gson` itself is a main-scope dependency already usable from `src/test`.

**Recommended location:** `app/src/test/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponseTest.kt` (new package path under `src/test`, mirrors the main-source package `api/model` — no existing test currently lives under `src/test/.../api/`, this establishes that subtree).

---

### `api/util/ApiUtilTest.kt` (test, request-response) — NEW FILE, OPTIONAL

**Analog:** same as above (`AlbumDetailsFragmentTest.kt`'s Mockito usage: `mock(ApiClient::class.java)`, `` `when`(apiClient.foo()).thenReturn(...) ``)

**Mockito pattern to reuse:**
```kotlin
apiClient = mock(ApiClient::class.java)
`when`(apiClient.getAssetsForBucket("album1", "bucket1", PhotosOrder.NEWEST_OLDEST))
    .thenReturn(Either.Right(listOf(asset)))
```
Apply the same `mock(Response::class.java)` + stub `.code()`/`.errorBody()`/`.headers()`/`.body()` pattern to test `executeAPICall`'s branch logic directly, per RESEARCH.md's Open Question 2 recommendation (planner should decide whether this file is in scope for Phase 1 — CONTEXT.md's locked decision only explicitly requires unit tests for ERR-01/ERR-02 via `ImmichErrorResponseTest.kt`; this second file is a "nice to have" per RESEARCH.md, not a locked requirement).

---

## Shared Patterns

### DTO file style (package/no-annotation convention)
**Source:** `api/model/Album.kt`, `api/model/Asset.kt`, `api/model/SearchResponse.kt`, `api/model/Person.kt` (all read in full)
**Apply to:** `ImmichErrorResponse.kt`
- Package declaration only, minimal imports (only what's needed for field types — `java.util.Date`, `java.util.UUID`, and now `com.google.gson.JsonElement`)
- No `@SerializedName` Gson annotations anywhere in this package — field names match server JSON keys verbatim; keep this convention (`message`, `error`, `statusCode`, `errors`, `code`, `path` all match Immich's v3 field names directly per STACK.md)
- Multiple related DTOs in one file when they form one response family

### Timber logging (error + info call sites)
**Source:** `api/util/ApiUtil.kt` lines 67-73 (existing, in the exact file being modified); `screensaver/ScreenSaverService.kt:146`; `home/HomeFragment.kt:42`
**Apply to:** the rewritten `executeAPICall` — correlation-ID log line and the new parse-failure warning log
```kotlin
Timber.e(e, "Could not fetch items due to http error")   // existing exception-first convention in this file
Timber.i("Loaded Home")                                   // existing info-level, no-exception convention elsewhere
```
Use `Timber.w(e, "Could not parse structured error response, falling back to raw message")` for the parse-failure branch (warn level, exception-first, matches this file's existing `Timber.e(e, "...")` argument order) and `Timber.d("X-Correlation-ID: $correlationId")` or `Timber.i(...)` for the correlation-ID line (either level acceptable, no analog is decisive).

### Error-as-value return convention (Arrow `Either`)
**Source:** `api/util/ApiUtil.kt` (existing, unchanged by this phase)
**Apply to:** no new files need this beyond `ApiUtil.kt` itself — `Either.Left(String)` / `Either.Right(T)` remains the return contract; do not introduce a new error type in this phase (CONTEXT.md/RESEARCH.md scope `ImmichErrorResponse` as an internal parsing detail, not a change to `executeAPICall`'s public return type).

## No Analog Found

| File | Role | Data Flow | Reason |
|------|------|-----------|--------|
| `ImmichErrorResponse.kt`'s `toDisplayMessage()` extension function | utility (pure function) | transform | No top-level Kotlin extension function exists today in `api/model/` or `api/util/`; this is genuinely new — follow RESEARCH.md's proposed implementation directly (RESEARCH.md lines 251-263), it was derived from first principles against Gson's `JsonElement` API, not from a codebase analog |
| A currently-working (non-commented-out) JUnit test in this repo | test | n/a | `AlbumDetailsFragmentTest.kt` is the only test file with real assertions, and it is entirely commented out (`publishToPlayStore.kt` and the Robolectric properties file are not test-logic analogs). Treat RESEARCH.md's proposed `ImmichErrorResponseTest.kt` (lines 363-413) as the primary template instead of this repo's own history for this one file. |

## Metadata

**Analog search scope:** `app/src/main/java/nl/giejay/android/tv/immich/api/` (model, util), `app/src/test/java/nl/giejay/android/tv/immich/` (all test files), `app/build.gradle` (dependency confirmation)
**Files scanned:** `ApiUtil.kt`, `Album.kt`, `Asset.kt`, `SearchResponse.kt`, `Person.kt`, `AlbumDetailsFragmentTest.kt`, plus grep across ~10 files for Timber call-site conventions
**Pattern extraction date:** 2026-07-03
