---
phase: 02-search-visibility-correctness
plan: 01
subsystem: api
tags: [kotlin, retrofit, gson, search-visibility, unit-testing]

requires:
  - phase: 01-dto-tolerance-error-handling
    provides: DTO tolerance/error-handling foundation ApiClient.kt and its test conventions (DtoV3CompatibilityTest, ApiUtilTest) build on
provides:
  - "SearchRequest.visibility: String? = null field"
  - "ApiClient.buildListAssetsSearchRequest pure function computing visibility per call site"
  - "SearchRequestVisibilityTest with 3 passing unit tests locking in the visibility=timeline/null behavior"
affects: [02-02, phase-2-uat, screensaver, album-browsing, recent-random-seasonal-people-views]

tech-stack:
  added: []
  patterns:
    - "Extracted internal top-level pure function in ApiClient.kt to make Retrofit-adjacent request construction unit-testable without a Retrofit/MockWebServer seam"

key-files:
  created:
    - app/src/test/java/nl/giejay/android/tv/immich/api/SearchRequestVisibilityTest.kt
  modified:
    - app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchRequest.kt
    - app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt

key-decisions:
  - "visibility field added as trailing nullable String on SearchRequest, matching the file's existing trailing-nullable-fields convention"
  - "visibility computation extracted into internal fun buildListAssetsSearchRequest (top-level in ApiClient.kt) rather than made a private ApiClient method, so app/src/test can call it directly with zero Retrofit/network involvement"
  - "listAssetsFromAlbum left completely unmodified — its existing SearchRequest(page, size, albumIds) construction already yields visibility=null once the data class default exists, confirmed by a dedicated 3rd unit test rather than by inspection alone"
  - "Two live-server-only assumptions (VIS-02 archived-in-album preservation; POST /search/random visibility-schema parity across Recent/Random/Seasonal/People) are captured as non-blocking human-check items per 02-CONTEXT.md's decision to ship the mechanical fix now rather than block on live-server access"

patterns-established:
  - "When ApiClient/Retrofit has no constructor seam for a fake service, extract request-construction logic into an internal top-level pure function testable directly from app/src/test"

requirements-completed: [VIS-01, VIS-02]

coverage:
  - id: D1
    description: "SearchRequest gains an explicit visibility: String? = null field"
    requirement: VIS-01
    verification:
      - kind: unit
        ref: "app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchRequest.kt (grep: val visibility: String? = null)"
        status: pass
    human_judgment: false
  - id: D2
    description: "buildListAssetsSearchRequest sets visibility=\"timeline\" for normal browsing (empty albumIds) and null for album-scoped search (non-empty albumIds), wired into ApiClient.listAssets"
    requirement: VIS-01
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/SearchRequestVisibilityTest.kt#listAssets search request sends timeline visibility when no albumIds are set"
        status: pass
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/SearchRequestVisibilityTest.kt#listAssets search request omits visibility when albumIds is non-empty"
        status: pass
    human_judgment: false
  - id: D3
    description: "listAssetsFromAlbum requires zero code changes — its own SearchRequest construction already omits visibility via the data class default"
    requirement: VIS-02
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/SearchRequestVisibilityTest.kt#listAssetsFromAlbum search request omits visibility by relying on the default"
        status: pass
    human_judgment: false
  - id: D4
    description: "The random=true path (service.randomAssets) shares the identical fixed SearchRequest object as the non-random path (search(searchRequest)), so the VIS-01 fix applies to random/screensaver views with no separate code path"
    requirement: VIS-01
    verification:
      - kind: unit
        ref: "grep -n 'searchRequest' app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt — both search(searchRequest) and service.randomAssets(searchRequest) reference the same local val"
        status: pass
    human_judgment: false
  - id: D5
    description: "VIS-02's archived-in-album preservation assumption verified against a live Immich v3 server"
    verification: []
    human_judgment: true
    rationale: "No MockWebServer/test-server infrastructure exists in this project (per 02-RESEARCH.md); only a real Immich v3.0.0+ instance can confirm the server-side visibility+albumIds interaction. No live server was available in this execution environment."
  - id: D6
    description: "POST /search/random honors visibility identically to POST /search/metadata across Recent, Random, Seasonal/similar, and People views"
    verification: []
    human_judgment: true
    rationale: "The random endpoint's server-side DTO schema for visibility was not independently spec-verified in research; only live-server behavior across all four views can confirm it. No live server was available in this execution environment."

duration: 5min
completed: 2026-07-04
status: complete
---

# Phase 2 Plan 01: Search Visibility Field + Extracted Request Builder Summary

**Added `SearchRequest.visibility` and extracted `ApiClient.buildListAssetsSearchRequest` so normal-browsing search sends `visibility="timeline"` while album-scoped search omits it, with 3 passing unit tests locking in both cases plus `listAssetsFromAlbum`'s zero-change default.**

## Performance

- **Duration:** ~5 min
- **Started:** 2026-07-04T08:11:00Z (approx)
- **Completed:** 2026-07-04T08:16:18Z
- **Tasks:** 2
- **Files modified:** 3 (1 created, 2 modified)

## Accomplishments
- `SearchRequest` now has an explicit `visibility: String? = null` trailing field
- `ApiClient.kt` gained a new top-level `internal fun buildListAssetsSearchRequest(...)` that computes `visibility = if (albumIds.isEmpty()) "timeline" else null`, wired into `listAssets`
- Confirmed (via a dedicated unit test, not just inspection) that `listAssetsFromAlbum` needs zero code changes — its existing `SearchRequest(page, size, albumIds)` construction already gets `visibility=null` from the data class default
- Confirmed the `random=true` path (`service.randomAssets(searchRequest)`) and the non-random path (`search(searchRequest)`) both consume the identical `searchRequest` local, so the fix covers Recent/Random/Seasonal/People uniformly with no separate code path
- 3 passing unit tests in new `SearchRequestVisibilityTest.kt`

## Task Commits

Each task was committed atomically:

1. **Task 1: Add visibility field to SearchRequest and extract buildListAssetsSearchRequest into ApiClient** - `9dce132` (feat)
2. **Task 2: Audit listAssetsFromAlbum and the random path, add the confirming test, and capture manual visibility-verification items** - `769eb00` (test)

## Files Created/Modified
- `app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchRequest.kt` - added trailing `visibility: String? = null` field
- `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt` - added `internal fun buildListAssetsSearchRequest(...)`; `listAssets` now calls it instead of constructing `SearchRequest` via positional args
- `app/src/test/java/nl/giejay/android/tv/immich/api/SearchRequestVisibilityTest.kt` - new file, 3 `@Test` methods covering empty-albumIds→timeline, non-empty-albumIds→null, and listAssetsFromAlbum-style construction→null-by-default

## Decisions Made
- Kept `visibility` computation as a single, independently unit-testable `internal` top-level function rather than a private `ApiClient` method, since `ApiClient.service` has no constructor seam for a fake `ApiService` and the project has no `MockWebServer` dependency (matches 02-RESEARCH.md's recommendation exactly).
- Left `listAssetsFromAlbum` untouched per plan — confirmed correct via a dedicated test rather than assuming correctness from prior research alone.

## Deviations from Plan

None - plan executed exactly as written. Both tasks' `<action>` blocks were followed verbatim; no auto-fixes, no blocking issues, no architectural questions arose.

One environment-setup note (not a plan deviation, required to run `./gradlew` at all in this sandboxed environment): created `local.properties` (`sdk.dir=...`) and copied `app/google-services.example` to `app/google-services.json` — both are gitignored and were not committed, per the environment note in the execution prompt.

## Issues Encountered

None.

## Human-Check Items (Deferred — Non-Blocking)

Per Task 2's `<verify>` block and 02-CONTEXT.md's decision to ship the mechanical fix now rather than block on live-server access, two manual verification items are **explicitly deferred** — not attempted in this execution because no live Immich v3 server is available in this environment:

1. **VIS-02 archived-in-album preservation:** Archive a test asset inside a test album on a live Immich v3 server (3.0.0+); open that album in the app (album-scoped search). Expected: the archived-but-in-album test asset still appears. Confirms omitting `visibility` alongside `albumIds` preserves archived-in-album assets.
2. **`POST /search/random` visibility-schema parity:** On the same live v3 server, archive a test asset that is NOT in any album, then individually check Recent, Random (and/or screensaver), Seasonal/similar, and People views (all four route through `ApiClient.listAssets(..., random = true, ...)` → `POST /search/random`). Expected: the archived, non-album test asset never appears in any of the four views.

These are tracked as `human_judgment: true` coverage items (D5, D6) above for end-of-phase UAT collection and are not failures of this plan.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Code-level fix for VIS-01/VIS-02 is complete and unit-tested; ready for phase-level UAT once a live Immich v3 server is available to close out the two deferred human-check items.
- No blockers for subsequent Phase 2 plans (if any) or Phase 3.

---
*Phase: 02-search-visibility-correctness*
*Completed: 2026-07-04*

## Self-Check: PASSED

All created/modified files verified present on disk; both task commits (9dce132, 769eb00) verified present in git log.
