---
phase: 04-screensaver-slideshow-regression-verification-cleanup
plan: 01
subsystem: screensaver
tags: [kotlin, arrow-core, timber, retrofit, junit4]

requires:
  - phase: 01-dto-tolerance-error-handling-foundation
    provides: Either<String, T>-based API error channel (ApiUtil.executeAPICall) that this plan's getOrElseLogged consumes
provides:
  - "getOrElseLogged helper making real API failures in the screensaver distinguishable from genuine end-of-pagination via Timber logging"
  - "Dead Bucket/BucketResponse model removal"
affects: []

tech-stack:
  added: []
  patterns:
    - "internal top-level extension function above the class that uses it, for unit-testability without instantiating the Android component (mirrors Phase 2's buildListAssetsSearchRequest pattern)"
    - "Custom Timber.Tree planted in @Before / uprooted in @After for dependency-free logging assertions in plain JUnit4 tests"

key-files:
  created:
    - app/src/test/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverServiceLoggingTest.kt
  modified:
    - app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt
    - app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt

key-decisions:
  - "getOrElseLogged uses Timber.w (not .e) — consistent with the plan's guidance that this is a recoverable, already-gracefully-degraded condition, not an app-level error"
  - "SCR-01 live-server confirmation captured as two non-blocking human-check items (screensaver large-album pagination; album detail/slideshow pagination) rather than blocking phase completion, consistent with Phase 2/3 precedent"
  - "Bucket.kt/BucketResponse.kt deleted as confirmed-dead cleanup; verified via full compile + test suite pass"

patterns-established:
  - "Testable logging-wrapper extraction: wrap Either.onLeft { Timber.w(...) }.getOrElse { default } as a small internal top-level function so failure-path logging is unit-testable without live network/Android dependencies"

requirements-completed: [SCR-01, SCR-02]

coverage:
  - id: D1
    description: "Real API failures in the screensaver's random/recent/similar loadMore path are now logged via Timber (distinguishable from genuine end-of-pagination), with UI behavior unchanged"
    requirement: "SCR-02"
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverServiceLoggingTest.kt#Left returns default and logs exactly one message containing the error and context"
        status: pass
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverServiceLoggingTest.kt#Right passthrough returns value unchanged and logs nothing"
        status: pass
    human_judgment: false
  - id: D2
    description: "Real API failures in the screensaver's per-album loadNextBuckets path are logged via Timber including the failing albumId, distinguishable from that album's own genuine end-of-content"
    requirement: "SCR-02"
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverServiceLoggingTest.kt#Left returns default and logs exactly one message containing the error and context"
        status: pass
    human_judgment: false
  - id: D3
    description: "Live-server confirmation that screensaver correctly paginates a large album, and that album detail/slideshow loads and paginates correctly, against a v3 server"
    requirement: "SCR-01"
    verification: []
    human_judgment: true
    rationale: "No live Immich v3 server is available during planning/execution; pagination-through-a-real-large-album behavior can only be observed by actually running the app against one. Captured as two non-blocking human-check items in 04-01-PLAN.md's Task 1 <verify> block."
  - id: D4
    description: "Dead Bucket/BucketResponse model classes removed, with zero behavior change confirmed via full compile + test suite"
    verification:
      - kind: other
        ref: "./gradlew :app:compileDebugKotlin"
        status: pass
      - kind: unit
        ref: "./gradlew :app:testDebugUnitTest (full suite)"
        status: pass
    human_judgment: false

duration: 20min
completed: 2026-07-04
status: complete
---

# Phase 4 Plan 01: Screensaver Error Observability & Dead Model Cleanup Summary

**Extracted a testable `getOrElseLogged` helper wired into both screensaver `getOrElse { emptyList() }` fallback paths so real API failures are now logged distinguishably from genuine end-of-pagination, plus deleted the confirmed-dead `Bucket`/`BucketResponse` models.**

## Performance

- **Duration:** ~20 min
- **Started:** 2026-07-04T10:05:00Z (approx.)
- **Completed:** 2026-07-04T10:47:00Z
- **Tasks:** 2/2 completed
- **Files modified:** 4 (2 modified in Task 1 + 1 created; 2 deleted + 1 modified in Task 2)

## Accomplishments
- `ScreenSaverService.kt` now routes both former silent `getOrElse { emptyList() }` swallow points (random/recent/similar `loadMore` lambda, and per-album `loadNextBuckets` `pmap` block) through a new internal `getOrElseLogged(logContext, default)` helper, which logs a `Timber.w` warning (including the failing `albumId` for the album path) via `Either.onLeft` before falling back — UI-facing degrade-to-empty behavior is byte-for-byte unchanged.
- Added `ScreenSaverServiceLoggingTest.kt` with 2 passing JUnit4 unit tests (no Robolectric, no network) proving: (1) a `Right` value passes through unchanged with zero log lines, and (2) a `Left` value returns the default and emits exactly one log line containing both the error and the log context.
- Deleted the confirmed-dead `Bucket.kt` and `BucketResponse.kt` model classes and removed their now-dangling imports from `ApiService.kt`; verified via `compileDebugKotlin` success and a full `testDebugUnitTest` pass, confirming zero behavior impact.
- SCR-01's live-server pagination confirmation is captured as two non-blocking human-check items in the plan (screensaver large-album pagination; album detail/slideshow pagination), consistent with Phase 2/3 precedent — this is the final phase of the v3 API compatibility migration.

## Task Commits

Each task was committed atomically:

1. **Task 1: Extract a testable getOrElseLogged helper and wire distinguishable error logging into both screensaver getOrElse fallback paths** - `fc2e17e` (feat)
2. **Task 2: Delete dead Bucket/BucketResponse models as safe cleanup** - `b4f5a7e` (chore)

**Plan metadata:** pending final `docs(04-01)` commit (see below)

## Files Created/Modified
- `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt` - Added `internal fun <T> Either<String, T>.getOrElseLogged(logContext, default): T` top-level helper; both former `getOrElse { emptyList() }` call sites now use it
- `app/src/test/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverServiceLoggingTest.kt` - New file, 2 unit tests covering the helper's success-passthrough and failure-logs-and-defaults behavior via a planted test `Timber.Tree`
- `app/src/main/java/nl/giejay/android/tv/immich/api/model/Bucket.kt` - Deleted (dead model, unreferenced by any endpoint)
- `app/src/main/java/nl/giejay/android/tv/immich/api/model/BucketResponse.kt` - Deleted (dead model, unreferenced by any endpoint)
- `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt` - Removed the two now-dangling imports for the deleted models

## Decisions Made
- Used `Timber.w` (not `.e`) for the new log line — this is a recoverable condition where the app already gracefully degrades to an empty page, not an unrecoverable app error, consistent with `04-CONTEXT.md`'s locked decision to keep this observability-only (no new fallback UX).
- `internal` visibility on `getOrElseLogged` (mirroring Phase 2's `buildListAssetsSearchRequest` convention) so `app/src/test` can call it directly without instantiating `ScreenSaverService` or mocking `ApiClient`/Android framework classes.
- No fallback-to-recent/random UX added on album failure — out of scope per `04-CONTEXT.md`'s locked decision; only observability was added, per SCR-02's literal wording.
- Confirmed via direct read of `ApiService.kt` and grep across `app/` and `mediaslider/` that no live code path referenced `Bucket`/`BucketResponse` before deleting them (the only other repo hits were already-commented-out lines in `AlbumDetailsFragmentTest.kt` referencing an unrelated, never-implemented API surface).

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None. `local.properties` and `app/google-services.json` were created locally per the plan's `<environment_note>` to enable Gradle test execution (both are gitignored via `.gitignore`/`app/.gitignore` and were never staged or committed).

## User Setup Required

None - no external service configuration required.

## Known Stubs

None.

## Threat Flags

None - this plan only adds a `Timber.w` log line to an existing, already-classified `Either.Left` error channel (see 04-01-PLAN.md's `<threat_model>`, disposition `mitigate`/`accept`, both addressed as designed) and deletes unreferenced dead code with no runtime/wire-format surface.

## Next Phase Readiness

This is the final phase of the Immich v3 API compatibility migration. All v1 requirements (DTO-01/02, ERR-01/02, VIS-01/02, ALB-01, SCR-01/02) are now addressed:
- SCR-02 is fully code-complete and unit-tested (this plan).
- SCR-01 is architecture-confirmed correct (per `.planning/research/ARCHITECTURE.md` and `.planning/codebase/ARCHITECTURE.md`) with live-server confirmation captured as two non-blocking human-check items for end-of-phase/milestone UAT, matching the precedent set by Phase 2 (VIS-02) and Phase 3 (ALB-01).
- No blockers for milestone completion; remaining items are all non-blocking human-check/UAT verification against a live Immich v3 server, deferred consistent with prior phases.

---
*Phase: 04-screensaver-slideshow-regression-verification-cleanup*
*Completed: 2026-07-04*

## Self-Check: PASSED

- FOUND: app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt
- FOUND: app/src/test/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverServiceLoggingTest.kt
- CONFIRMED DELETED: app/src/main/java/nl/giejay/android/tv/immich/api/model/Bucket.kt
- CONFIRMED DELETED: app/src/main/java/nl/giejay/android/tv/immich/api/model/BucketResponse.kt
- FOUND commit: fc2e17e
- FOUND commit: b4f5a7e
