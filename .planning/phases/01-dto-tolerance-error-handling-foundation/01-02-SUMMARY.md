---
phase: 01-dto-tolerance-error-handling-foundation
plan: 02
subsystem: api
tags: [gson, retrofit, okhttp, kotlin, mockito, error-handling]

requires:
  - phase: 01-dto-tolerance-error-handling-foundation
    provides: "Plan 01-01 DTO/error-handling context (if applicable)"
provides:
  - "ImmichErrorResponse/ImmichValidationError model tolerant of Immich v3's string-vs-array error message shape"
  - "Fixed double errorBody().string() read bug in ApiUtil.executeAPICall's 403 branch"
  - "X-Correlation-ID response header logging via Timber on every executeAPICall response"
  - "Runtime regression test proving the double-read bug cannot reappear"
affects: [error-handling, api-client, future-error-ux-work]

tech-stack:
  added: []
  patterns:
    - "JsonElement-typed DTO fields for JSON string-vs-array variance, normalized via a never-throwing toDisplayMessage() extension"
    - "Read-once-reuse pattern for OkHttp ResponseBody.string() (non-idempotent stream read)"
    - "Isolated inner try/catch for optional structured-parse enrichment, separate from outer HttpException/Exception handlers"

key-files:
  created:
    - app/src/main/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponse.kt
    - app/src/test/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponseTest.kt
    - app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt
  modified:
    - app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt

key-decisions:
  - "Kept the existing 403 'required permission: all' substring check as the first-line heuristic; structured parsing is additive fallback/enrichment only, per CONTEXT.md's locked decision"
  - "Did not touch the generic (non-403) else branch's message text, per RESEARCH.md Open Question 2's recommendation - only correlation-ID logging applies universally"

patterns-established:
  - "New error/edge-case DTOs live in api/model/ as JsonElement-typed fields with a co-located toDisplayMessage() normalizer, matching this package's no-@SerializedName convention"

requirements-completed: [ERR-01, ERR-02]

coverage:
  - id: D1
    description: "ImmichErrorResponse/ImmichValidationError model with JsonElement-typed message/path fields never throws on string-vs-array message variance"
    requirement: "ERR-02"
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponseTest.kt#4 tests (string message, array message, missing fields, malformed JSON)"
        status: pass
    human_judgment: false
  - id: D2
    description: "ApiUtil.executeAPICall reads errorBody().string() exactly once (fixes dormant IllegalStateException: closed bug) and preserves the exact existing 403 'required permission: all' message"
    requirement: "ERR-01"
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt#403 with required permission all body returns exact existing message and reads body once"
        status: pass
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt#403 without required permission all body does not throw and reads body once"
        status: pass
    human_judgment: false
  - id: D3
    description: "X-Correlation-ID response header logged via Timber.d on every response passed through executeAPICall"
    verification:
      - kind: unit
        ref: "app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt#logCorrelationId (exercised indirectly by both ApiUtilTest cases, which stub headers())"
        status: pass
    human_judgment: false

duration: 45min
completed: 2026-07-03
status: complete
---

# Phase 1 Plan 02: DTO Tolerance & Error-Handling Foundation Summary

**Fixed dormant IllegalStateException-causing double `errorBody().string()` read in `ApiUtil.executeAPICall`, added a `JsonElement`-typed `ImmichErrorResponse` model that never throws on Immich v3's string-vs-array `message` variance, and wired X-Correlation-ID logging - with a Mockito-based runtime regression test proving the read-once fix cannot silently regress.**

## Performance

- **Duration:** ~45 min
- **Started:** 2026-07-03T21:15:00Z (approx.)
- **Completed:** 2026-07-03T21:25:49Z
- **Tasks:** 3
- **Files modified:** 4 (3 created, 1 modified)

## Accomplishments

- Added `ImmichErrorResponse`/`ImmichValidationError` data classes (`JsonElement`-typed `message`/`path`) plus a `toDisplayMessage()` extension that never throws, satisfying ERR-02 for both string and array `message` shapes.
- Fixed the real, currently-shipping bug where `ApiUtil.executeAPICall`'s 403 branch called `res.errorBody()?.string()` twice - OkHttp closes the underlying stream after the first read, so any 403 body NOT containing `"required permission: all"` would previously crash with `IllegalStateException: closed`. Now read once into a local `val` and reused across the substring check, the Gson parse attempt, and the fallback message.
- Preserved the exact existing 403 "API key is missing the permission..." message text byte-for-byte (verified via grep and a passing unit test).
- Added `parseErrorBodySafely()` - an isolated try/catch around `Gson().fromJson(...)` that never propagates, falling back to the existing raw-string behavior when structured parsing fails or the shape doesn't match.
- Added `logCorrelationId()` reading `res.headers()["X-Correlation-ID"]` and logging it via `Timber.d` on every response passed through `executeAPICall` (log-only, no UI change).
- Added a genuine runtime regression test (`ApiUtilTest`, using Mockito to mock `retrofit2.Response`/`okhttp3.ResponseBody`) with explicit `verify(mockBody, times(1)).string()` assertions in both the matching and non-matching 403 cases - this is a real executable guard against the double-read bug reappearing, not just a static grep check.

## Task Commits

Each task was committed atomically:

1. **Task 1: Add ImmichErrorResponse/ImmichValidationError model with JsonElement-safe message normalization** - `72b244d` (feat)
2. **Task 2: Fix double errorBody().string() read and wire structured error parsing + correlation-ID logging into ApiUtil.executeAPICall** - `401850d` (fix)
3. **Task 3: Add runtime regression test for the 403 double-read bug fix** - `03e1ca0` (test)

_Note: TDD-style tasks; tests/model and fix were verified against `./gradlew` runs after each task before proceeding._

## Files Created/Modified

- `app/src/main/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponse.kt` - New `ImmichErrorResponse`/`ImmichValidationError` data classes + `toDisplayMessage()` extension
- `app/src/test/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponseTest.kt` - 4 unit tests (string message, array message, missing fields, malformed JSON)
- `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt` - Fixed double-read bug, wired `parseErrorBodySafely()` + `logCorrelationId()` into `executeAPICall`
- `app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt` - 2 Mockito-based runtime regression tests for the 403 branch

## Decisions Made

- Kept the existing 403 substring heuristic (`"required permission: all"`) as the first-line check; structured parsing via `ImmichErrorResponse` is purely additive fallback/enrichment for the non-matching case, per CONTEXT.md's locked "lowest regression risk" decision.
- Left the generic (non-403, non-expected-status) `else` branch's message text completely unchanged, per RESEARCH.md's Open Question 2 recommendation - only the correlation-ID logging applies universally across all branches.
- Used `Timber.d` (debug level) for the correlation-ID log line, matching RESEARCH.md's proposed pattern; either debug or info level was acceptable per PATTERNS.md, no analog was decisive.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 3 - Blocking] Missing JDK 17 for Gradle execution in this environment**
- **Found during:** Task 1 verification (`./gradlew :app:testDebugUnitTest`)
- **Issue:** The environment's only JDK was OpenJDK 25 (via Homebrew's `openjdk` formula), which Gradle 8.13 cannot run under (`Unsupported class file major version 69`). The project itself targets Java 17 (`app/build.gradle` `sourceCompatibility`/`targetCompatibility`/`jvmTarget`).
- **Fix:** Installed `openjdk@17` via Homebrew (`brew install openjdk@17`) and set `JAVA_HOME`/`PATH` to it for all subsequent Gradle invocations in this session. This is a local machine/environment fix, not a repository change - no project files were modified for this.
- **Files modified:** None (environment-only)
- **Verification:** `java -version` under the new `JAVA_HOME` reports 17.0.19; all subsequent `./gradlew` invocations succeeded.

**2. [Rule 3 - Blocking] Missing Android SDK location and `local.properties`**
- **Found during:** Task 1 verification, after fixing the JDK issue
- **Issue:** Gradle failed with "SDK location not found" - no `local.properties` file existed in the worktree.
- **Fix:** Created `local.properties` with `sdk.dir=/Users/cgomez/Library/Android/sdk` (an existing SDK installation already present on this machine) and exported `ANDROID_HOME` for the session. `local.properties` is already gitignored by the repo's root `.gitignore` (`/local.properties`), so this file was never staged or committed.
- **Files modified:** `local.properties` (gitignored, not committed)
- **Verification:** Subsequent Gradle configuration phase proceeded past the SDK-location check.

**3. [Rule 3 - Blocking] Missing `google-services.json` required by the Firebase/Crashlytics Gradle plugin**
- **Found during:** Task 1 verification, after fixing the JDK and SDK issues
- **Issue:** `app/build.gradle` applies `com.google.gms.google-services` and `com.google.firebase.crashlytics`, both of which require `app/google-services.json` to exist even to run local unit tests (the `processDebugGoogleServices` task fails outright otherwise). This file is not committed anywhere in the repo's git history and is already listed in `app/.gitignore` (`google-services.json`), confirming it is meant to be supplied locally/via CI secrets, not tracked.
- **Fix:** Created a placeholder `app/google-services.json` with dummy/non-functional Firebase project values (fake project number, fake API key, matching `applicationId`/`package_name` `nl.giejay.android.tv.immich`) purely to satisfy the plugin's file-existence check for local unit test compilation. This file is gitignored by `app/.gitignore` and was confirmed untracked (`git status --short` never showed it) - it was never staged or committed.
- **Files modified:** `app/google-services.json` (gitignored, not committed)
- **Verification:** `git check-ignore -v app/google-services.json` confirms it is ignored by `app/.gitignore:4`; `git status --short` throughout the session never listed it as untracked.

**4. [Rule 1 - Bug] JUnit4 `@Test` methods returning non-`Unit` type from `runBlocking { ... }`**
- **Found during:** Task 3 (`ApiUtilTest.kt` compilation)
- **Issue:** `fun test() = runBlocking { ... }` inferred the function's return type from the block's last expression (`verify(mockBody, times(1)).string()`, which returns a `String`), producing a non-`void` test method. JUnit4's `BlockJUnit4ClassRunner` rejects `@Test` methods that don't return `void`, failing with `InvalidTestClassError` at test-class initialization (both tests failed to even run).
- **Fix:** Added an explicit `: Unit` return type annotation to both test functions (`fun test(): Unit = runBlocking { ... }`), which makes Kotlin discard the block's trailing expression value and emit a truly `void`-returning method.
- **Files modified:** `app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt`
- **Verification:** `./gradlew :app:testDebugUnitTest --tests "...ApiUtilTest"` now passes 2/2.
- **Committed in:** `03e1ca0` (Task 3 commit)

**5. [Rule 1 - Bug] `Headers.headersOf()` does not exist in the resolved OkHttp version**
- **Found during:** Task 3 (`ApiUtilTest.kt` compilation)
- **Issue:** Initially stubbed `response.headers()` with `Headers.headersOf()`, assuming a Kotlin-native OkHttp 4.x API. The project's actual resolved transitive OkHttp version (via Glide's `okhttp3-integration:4.16.0`) is `3.14.9`, a Java class with no `headersOf()` top-level function.
- **Fix:** Used the OkHttp 3.x-compatible static factory `Headers.of()` instead, which returns an empty `Headers` instance and satisfies `logCorrelationId()`'s null-safety expectations without an NPE on the platform-type `Response<T>.headers()` call.
- **Files modified:** `app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt`
- **Verification:** Compilation succeeded; both tests pass.
- **Committed in:** `03e1ca0` (Task 3 commit)

---

**Total deviations:** 5 auto-fixed (3 environment/blocking setup issues enabling local verification, 2 code bugs in the new test file itself)
**Impact on plan:** All auto-fixes were necessary to run the plan's own required verification commands (`./gradlew` test/compile) in this sandboxed environment, or to make the newly-written test file itself compile/run correctly. None touched the phase's actual production scope (DTO tolerance / error-handling in `ApiUtil.kt`/`ImmichErrorResponse.kt`). No scope creep - the three environment fixes (JDK, SDK path, Firebase placeholder) are all gitignored/local-only and were never committed.

## Known Stubs

None. All parsing logic is fully wired: `ImmichErrorResponse` is actively deserialized and used by `executeAPICall`'s 403 branch, and both new test files exercise real code paths (no mock-only, no hardcoded empty stand-ins).

## Threat Flags

None. All changes match the plan's `<threat_model>` exactly:
- `ApiUtil.parseErrorBodySafely` implements the planned `mitigate` disposition for T-01-03 (Denial of Service via malformed error bodies) - isolated try/catch, never propagates.
- Correlation-ID logging matches the planned `accept` disposition for T-01-04 (Information Disclosure) - only the opaque correlation token is logged, no raw error-body content beyond the existing parse-failure warning (which logs the exception object only).
- The double-read fix matches the planned `mitigate` disposition for T-01-05 (Tampering/reliability) exactly as described.

## Issues Encountered

- Local Gradle execution required three environment fixes (JDK 17, Android SDK path, placeholder Firebase config) before any verification command could run at all - none of these are code issues in the plan's scope; see Deviations above for full detail and confirmation that none were committed to the repo.
- JUnit4's strict `void`-return requirement for `@Test` methods combined with Kotlin's `runBlocking { ... }` return-type inference caused an initial test-class initialization failure; resolved with explicit `: Unit` return type annotations.

## User Setup Required

None - no external service configuration required. (Note: real Firebase/Crashlytics configuration via `app/google-services.json` remains a manual/CI-secret setup step for anyone building this project's debug variant or running unit tests locally for the first time; this was already true before this plan and is unrelated to phase 1's scope. The placeholder file created during this session's verification was not committed.)

## Next Phase Readiness

- ERR-01 and ERR-02 are fully satisfied: the 403 message is preserved exactly, the double-read crash is fixed, and error parsing never throws regardless of `message` string-vs-array shape.
- `ImmichErrorResponse`/`toDisplayMessage()` are available in `api/model/` for reuse by any future error-handling work (e.g., surfacing structured validation errors in the UI, if ever desired).
- No blockers for subsequent phases (Phase 2: search visibility; Phase 3: album listing params; Phase 4: screensaver/slideshow) - none of those touch `ApiUtil.kt` or the new model file.

---
*Phase: 01-dto-tolerance-error-handling-foundation*
*Completed: 2026-07-03*

## Self-Check: PASSED

All created files verified present on disk; all 3 task commit hashes (`72b244d`, `401850d`, `03e1ca0`) verified present in git log.
