# Testing Patterns

**Analysis Date:** 2026-07-03

## Test Framework

**Runner:**
- JUnit 4 (`junit:junit:4.13.2`) via Android Gradle Plugin's `testImplementation` unit test source set — no JUnit 5.
- Robolectric 4.7.3 available (`org.robolectric:robolectric:4.7.3`) for Android-framework-dependent unit tests, though current tests are plain JVM/Kotlin tests (no `@RunWith(RobolectricTestRunner::class)` observed in the sampled files — check individual test files before assuming Robolectric is required).
- Config: `app/build.gradle` — `testOptions.unitTests.includeAndroidResources = true`.

**Assertion Library:**
- Primarily `org.junit.Assert.*` (`assertEquals`, `assertTrue`, `assertNull`, `assertNotNull`) — see `ApiUtilTest.kt`, `DtoV3CompatibilityTest.kt`, `ImmichErrorResponseTest.kt`.
- Google Truth (`com.google.truth:truth:1.1.3`) is a dependency but not used in the sampled test files — prefer `org.junit.Assert` to match current dominant style unless a test needs Truth's richer matchers.

**Run Commands:**
```bash
./gradlew test                         # Run all JVM unit tests (app module)
./gradlew testDebugUnitTest            # Run debug variant unit tests
./gradlew test --tests "*ApiUtilTest*" # Run a single test class
```
No coverage tool (Jacoco, etc.) is configured in `app/build.gradle`.

## Test File Organization

**Location:**
- Two separate test source roots exist under `app/src/test/`:
  - `app/src/test/java/nl/giejay/android/tv/immich/...` — mirrors the main source package structure (standard Android convention).
  - `app/src/test/kotlin/publishToPlayStore.kt` — a legacy/inconsistent single file directly under a `kotlin/` source root rather than `java/`; do not follow this pattern for new tests, use `src/test/java/<package>/...` to match the rest of the suite.
- Package-mirroring: test files live in the same package path as the class under test (e.g. `api/util/ApiUtilTest.kt` tests `api/util/ApiUtil.kt`; `api/model/DtoV3CompatibilityTest.kt` and `api/model/ImmichErrorResponseTest.kt` test classes in `api/model`).

**Naming:**
- `<ClassUnderTest>Test.kt` for classes with a clear 1:1 target (`ApiUtilTest`, `ImmichErrorResponseTest`).
- Cross-cutting/scenario-based test classes are named after the scenario, not a single class, when testing a compatibility concern spanning multiple DTOs: `DtoV3CompatibilityTest` covers `Album`, `Asset`, `SearchAssetResponseDto`, and `SearchResponse` together.
- Test method names use backtick-quoted, full-sentence descriptions (Kotlin's backtick method name syntax), not camelCase: `` fun `403 with required permission all body returns exact existing message and reads body once`() ``. This is the established convention — always use full descriptive backtick-quoted names for new tests, not `testXyz()` or `shouldDoXyz()`.

**Structure:**
```
app/src/test/java/nl/giejay/android/tv/immich/
├── album/AlbumDetailsFragmentTest.kt
├── api/model/DtoV3CompatibilityTest.kt
├── api/model/ImmichErrorResponseTest.kt
├── api/util/ApiUtilTest.kt
└── coroutines/CoroutinesTestRule.kt      # shared test rule, not a test itself
```

## Test Structure

**Suite Organization:**
```kotlin
class ApiUtilTest {

    @Test
    fun `403 with required permission all body returns exact existing message and reads body once`(): Unit = runBlocking {
        // arrange: build mocks
        val mockBody = mock(ResponseBody::class.java)
        `when`(mockBody.string()).thenReturn("required permission: all")
        // act
        val result = ApiUtil.executeAPICall(200) { response }
        // assert
        assertTrue(result.isLeft())
        assertEquals(expected, (result as arrow.core.Either.Left).value)
        verify(mockBody, times(1)).string()
    }
}
```

**Patterns:**
- No shared `@Before`/`@After` setup blocks in the sampled tests — each test builds its own mocks inline (arrange/act/assert within the single test function body).
- Suspend/coroutine-based production code is tested by wrapping the test body in `runBlocking { ... }` and typing the function `(): Unit = runBlocking { ... }` — this is the standard pattern for testing `suspend fun` code in this codebase (see `ApiUtilTest`).
- A dedicated JUnit `TestWatcher` rule, `CoroutinesTestRule` (`app/src/test/java/nl/giejay/android/tv/immich/coroutines/CoroutinesTestRule.kt`), exists for tests that need to control `Dispatchers.Main` via `kotlinx-coroutines-test`'s `TestCoroutineDispatcher` — apply as a JUnit `@get:Rule` when testing ViewModel/LiveData code that dispatches on `Dispatchers.Main`.
- Arrow `Either` results are asserted via `.isLeft()`/`.isRight()` then cast to `Either.Left`/`Either.Right` to extract `.value` — this is the idiomatic pattern for asserting on functions that return `Either<String, T>`.

## Mocking

**Framework:** Mockito (`org.mockito:mockito-core:4.4.0`, `org.mockito:mockito-inline:4.4.0` for mocking final classes/Kotlin classes without `open`).

**Patterns:**
```kotlin
val mockBody = mock(ResponseBody::class.java)
`when`(mockBody.string()).thenReturn("required permission: all")

val response = mock(Response::class.java) as Response<String>
`when`(response.code()).thenReturn(403)
`when`(response.errorBody()).thenReturn(mockBody)
`when`(response.headers()).thenReturn(Headers.of())

verify(mockBody, times(1)).string()
```
- Static-style `mock(Class::class.java)` + backtick `` `when`(...) `` (backticks required because `when` is a Kotlin keyword) is the standard Mockito-in-Kotlin idiom used throughout.
- `verify(mock, times(n))` is used to assert call counts, notably to lock in fixed regressions (e.g. "response body read exactly once" — this pattern should be reused any time a bug fix involves ensuring a side-effecting call happens exactly N times).
- Real `okhttp3.Headers.of()` is used directly rather than mocked, since it's a plain value object — prefer real objects over mocks for simple value types (Headers, data classes) and reserve Mockito for interfaces/classes with real I/O or complex behavior (`ResponseBody`, `Response`).

**What to Mock:**
- Retrofit `Response<T>` and OkHttp `ResponseBody`/`Headers` boundary objects when testing API-layer error handling (`ApiUtilTest`).

**What NOT to Mock:**
- DTOs (`Asset`, `Album`, `SearchResponse`, `ImmichErrorResponse`) are never mocked — they're plain data classes tested via real Gson deserialization (see Fixtures section below). Mocking data classes would defeat the purpose of a deserialization/compatibility test.

## Fixtures and Factories

**Test Data:**
- No shared fixture files or factory functions/builders observed — JSON test fixtures are inlined as Kotlin triple-quoted strings (`"""{...}""".trimIndent()`) directly inside each test method, one JSON literal per scenario.
```kotlin
val json = """
    {
        "id": "asset-1",
        "type": "IMAGE",
        "exifInfo": null,
        ...
    }
""".trimIndent()
val asset = gson.fromJson(json, Asset::class.java)
```
- Each `DtoV3CompatibilityTest`/`ImmichErrorResponseTest` method constructs its own `Gson()` instance (`private val gson = Gson()` field, one per test class) — matches production code's use of plain `Gson()` (no custom `GsonBuilder` type adapters observed for these DTOs).

**Location:**
- No `src/test/resources/` fixtures directory in use — all fixture JSON lives inline in test source files. Follow this pattern (inline JSON literals) for new DTO compatibility tests rather than introducing external fixture files, to stay consistent.

## Coverage

**Requirements:** None enforced — no Jacoco or coverage-gate plugin configured in `app/build.gradle`.

**Current breadth:** Only 6 test files exist project-wide against 110 total Kotlin files (main + test) — test coverage is narrow, concentrated on the Immich v3 API-compatibility surface (`api/model`, `api/util`) and one fragment (`AlbumDetailsFragmentTest`). Most fragments, presenters, and UI code (`shared/fragment`, `card`, `screensaver`, `slider`) have no unit tests.

**View Coverage:**
No coverage report tooling configured; would need to add a Jacoco Gradle plugin to generate one.

## Test Types

**Unit Tests:**
- Primary and only test type present. Focus areas observed:
  - DTO/Gson deserialization tolerance against Immich v3 server response shapes (`DtoV3CompatibilityTest`, `ImmichErrorResponseTest`) — regression-style tests that assert parsing does not throw and nullable/missing fields degrade gracefully.
  - API-layer error-handling/status-code branching logic (`ApiUtilTest`) — regression tests for specific bug fixes (403 double-read-of-body bug).

**Integration Tests:**
- None observed — no tests exercise Retrofit against a real/mock HTTP server (no MockWebServer dependency in `app/build.gradle`), no Room/database integration tests, no multi-class integration flow tests.

**E2E Tests:**
- Not used. No Espresso/UI Automator instrumented test files found under `app/src/androidTest` in the areas explored; `androidx.test:*` and `androidx.test.ext:junit` dependencies are present in `testImplementation` (unit test scope) rather than `androidTestImplementation`, suggesting these support Robolectric-based unit testing rather than on-device instrumented UI tests.

## Common Patterns

**Async Testing:**
```kotlin
fun `403 with required permission all body returns exact existing message and reads body once`(): Unit = runBlocking {
    // suspend function under test invoked directly inside runBlocking
    val result = ApiUtil.executeAPICall(200) { response }
    assertTrue(result.isLeft())
}
```
For ViewModel/`Dispatchers.Main`-dependent async code, pair with `@get:Rule val coroutinesRule = CoroutinesTestRule()` (`app/src/test/java/nl/giejay/android/tv/immich/coroutines/CoroutinesTestRule.kt`) to swap in a `TestCoroutineDispatcher`.

**Error Testing:**
```kotlin
val result = ApiUtil.executeAPICall(200) { response }
assertTrue(result.isLeft())
assertTrue((result as arrow.core.Either.Left).value.contains("API key permissions are invalid"))
```
Assert on the `Either.Left` error message content with `.contains(...)` when the exact string isn't the point of the test, or `assertEquals` with the exact expected string when locking in a specific user-facing message (see the two 403-handling tests in `ApiUtilTest` for both styles side by side).

**Malformed input testing:**
```kotlin
val result = try {
    gson.fromJson(json, ImmichErrorResponse::class.java)
} catch (e: Exception) {
    null
}
assertEquals(null, result)
```
When testing that malformed/unexpected input degrades gracefully rather than crashing, wrap the call under test in try/catch inside the test itself and assert on the fallback value — matching the "never crash on unexpected server data" reliability constraint from `CLAUDE.md`.

---

*Testing analysis: 2026-07-03*
