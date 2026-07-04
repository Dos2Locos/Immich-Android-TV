---
phase: 02-search-visibility-correctness
verified: 2026-07-04T08:25:00Z
status: human_needed
score: 5/5 code-level must-haves verified (3/3 roadmap success criteria require live-server confirmation, non-blocking per 02-CONTEXT.md)
behavior_unverified: 0
overrides_applied: 0
human_verification:
  - test: "Archive a test asset inside a test album on a live Immich v3 server (3.0.0+); open that album in the app (album-scoped search)"
    expected: "The archived-but-in-album test asset still appears in the album view — confirms omitting `visibility` alongside `albumIds` preserves archived-in-album assets (VIS-02, ROADMAP Success Criterion 3)"
    why_human: "No test-server/MockWebServer infrastructure exists in this project; only a real Immich v3 instance can confirm the server-side visibility+albumIds interaction. This is server-side behavior external to the client codebase and cannot be proven by grep/unit test."
  - test: "On the same live v3 server, archive a test asset that is NOT in any album. Individually check Recent photos, Random photos (and/or screensaver), Seasonal/similar-time-period, and People views"
    expected: "The archived, non-album test asset never appears in ANY of the four views (ROADMAP Success Criteria 1 and 2) — confirms `POST /search/random` honors `visibility` identically to `POST /search/metadata` across every call site that routes through it"
    why_human: "The random endpoint's server-side DTO schema for `visibility` was not independently spec-verified in research; only live-server behavior can confirm it, and must be checked per-view since a per-view difference could mask a partial failure"
---

# Phase 2: Search Visibility Correctness Verification Report

**Phase Goal:** Every "normal browsing" search call explicitly controls visibility scope so v3's broader default doesn't leak archived/trashed content, while album-scoped search still returns all in-album assets
**Verified:** 2026-07-04T08:25:00Z
**Status:** human_needed
**Re-verification:** No — initial verification

## Goal Achievement

### Observable Truths — ROADMAP Success Criteria (goal-level, requires live server)

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | Recent photos view excludes an archived test asset that is not inside any album | ? UNCERTAIN (code correct; server behavior needs live confirmation) | Code: `recentAssets` → `listAssets(random=true, albumIds=emptyList())` → `buildListAssetsSearchRequest` sets `visibility="timeline"` (confirmed by unit test + code read). Actual server-side exclusion of archived assets on a v3 instance is unverified — no live server available in this environment. Deferred as explicit human-check item in 02-01-PLAN.md Task 2 and tracked in STATE.md Blockers/Concerns. |
| 2 | Random, seasonal, and similar-time-period views likewise exclude archived/trashed test assets | ? UNCERTAIN (code correct; server behavior needs live confirmation) | Same mechanism: `similarAssets` and the `random=true` path (`service.randomAssets`) consume the identical `searchRequest` object built by `buildListAssetsSearchRequest`, confirmed via `grep -n 'searchRequest' ApiClient.kt` showing both `search(searchRequest)` and `service.randomAssets(searchRequest)` reference the same local. Whether `POST /search/random`'s server DTO honors `visibility` identically to `POST /search/metadata` is flagged unverified (RESEARCH.md Open Question 2 / Pitfall 3) and is an explicit human-check item. |
| 3 | An album-scoped search for an album containing an archived test asset still returns that asset | ? UNCERTAIN (code correct; server behavior needs live confirmation) | Code: `buildListAssetsSearchRequest` sets `visibility=null` when `albumIds` non-empty (unit test 2), and `listAssetsFromAlbum` independently confirmed to omit `visibility` via the data class default (unit test 3). Gson's default `GsonConverterFactory.create()` (no `serializeNulls()` anywhere in `api/`, confirmed via grep) omits the null field from the JSON body entirely, reproducing the pre-v3 "omitted visibility" wire behavior. Whether the server specifically preserves archived-in-album assets under this combination is RESEARCH.md's Open Question 1 / Assumption A1 — flagged unverified, explicit human-check item. |

**These three roadmap success criteria describe server round-trip behavior that cannot be verified without a live Immich v3 server.** Per 02-CONTEXT.md's explicit decision (documented in the phase's own planning artifacts, not invented after the fact), the mechanical/client-side fix was shipped now and live-server verification was deliberately deferred as non-blocking. This is tracked in `.planning/STATE.md` under "Blockers/Concerns" (two matching entries) — it is not a silently dropped gap.

### Observable Truths — PLAN must_haves (code-level, mechanically verifiable)

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 4 | Recent/similar/seasonal/people search requests (built via `ApiClient.listAssets` with empty `albumIds`) set `visibility="timeline"` | ✓ VERIFIED | `SearchRequestVisibilityTest#listAssets search request sends timeline visibility when no albumIds are set` — freshly executed, passed (see Behavioral Spot-Checks below). `ApiClient.kt:35-56` `buildListAssetsSearchRequest` computes `visibility = if (albumIds.isEmpty()) "timeline" else null`; `listAssets` (line 137) calls it directly. |
| 5 | Album-scoped search requests (`albumIds` non-empty) omit `visibility` entirely | ✓ VERIFIED | `SearchRequestVisibilityTest#listAssets search request omits visibility when albumIds is non-empty` — passed. Same function, `albumIds=listOf("album-1")` branch confirmed. |
| 6 | `listAssetsFromAlbum`'s `SearchRequest` also omits `visibility` via the data class default, zero code changes needed | ✓ VERIFIED | `SearchRequestVisibilityTest#listAssetsFromAlbum search request omits visibility by relying on the default` — passed. `ApiClient.kt:95` confirms `listAssetsFromAlbum` still constructs `SearchRequest(page=currentPage, size=100, albumIds=albumIds)` unchanged — no `visibility` argument passed, defaults to `null`. |
| 7 | The `random=true` path (`service.randomAssets`) receives the identical fixed `SearchRequest` object as the non-random path | ✓ VERIFIED | `grep -n 'searchRequest' ApiClient.kt` (lines 137, 148, 150): `val searchRequest = buildListAssetsSearchRequest(...)` is constructed once; both `service.randomAssets(searchRequest)` (line 148, random branch) and `search(searchRequest)` (line 150, non-random branch) consume the same local — no separate/divergent code path exists. |
| 8 | The two live-server assumptions are captured as explicit, non-blocking manual-verification items, not silently dropped | ✓ VERIFIED | Present in `02-01-PLAN.md` Task 2's `<verify><human-check>` blocks (2 items), carried into `02-01-SUMMARY.md` as coverage items D5/D6 (`human_judgment: true`), and independently tracked in `.planning/STATE.md`'s "Blockers/Concerns" section (2 matching entries). Three independent artifacts agree — not a single unverified claim. |

**Score:** 5/8 truths VERIFIED programmatically (all 5 code-level PLAN must-haves); 3/8 (the ROADMAP success criteria themselves) require live-server human confirmation and are deliberately, transparently deferred — not FAILED, not silently dropped.

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchRequest.kt` | `visibility: String? = null` trailing field | ✓ VERIFIED | Line 14: `val visibility: String? = null` — final constructor parameter, matches file's existing trailing-nullable-fields convention. |
| `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt` | `buildListAssetsSearchRequest` function wired into `listAssets` | ✓ VERIFIED | Lines 35-56: `internal fun buildListAssetsSearchRequest(...)` top-level function, computes `visibility` conditionally. Line 137: `listAssets` calls it. `awk` scoped check confirms 1 call site inside `listAssets`'s body. |
| `app/src/test/java/nl/giejay/android/tv/immich/api/SearchRequestVisibilityTest.kt` | 3 unit tests covering all three cases | ✓ VERIFIED | File contains exactly 3 `@Test` methods (lines 10, 20, 30). Fresh execution (see below) confirms all 3 pass. |

### Key Link Verification

| From | To | Via | Status | Details |
|------|-----|-----|--------|---------|
| `ApiClient.kt` (`listAssets`) | `ApiClient.kt` (`buildListAssetsSearchRequest`) | direct function call constructing `searchRequest` local | ✓ WIRED | Line 137: `val searchRequest = buildListAssetsSearchRequest(...)`. |
| `ApiClient.kt` (`buildListAssetsSearchRequest`) | `SearchRequest.kt` | `visibility = if (albumIds.isEmpty()) "timeline" else null` passed to constructor | ✓ WIRED | Line 55 of `ApiClient.kt`: `visibility = if (albumIds.isEmpty()) "timeline" else null` passed directly into `SearchRequest(...)`. |
| `ApiClient.kt` (`listAssets`, `random=true` branch) | `ApiClient.kt` (`listAssets`, non-random branch) | shared `searchRequest` local | ✓ WIRED | Lines 148, 150 both reference the single `searchRequest` val computed at line 137 — no divergent path. |

### Behavioral Spot-Checks

| Behavior | Command | Result | Status |
|----------|---------|--------|--------|
| `:app:compileDebugKotlin` succeeds (forced fresh run, `--rerun`) | `JAVA_HOME=... ./gradlew :app:compileDebugKotlin --rerun` | `BUILD SUCCESSFUL` (1 task executed, not cached) | ✓ PASS |
| `SearchRequestVisibilityTest` — all 3 tests pass (forced fresh run, `--rerun`) | `JAVA_HOME=... ./gradlew :app:testDebugUnitTest --tests "nl.giejay.android.tv.immich.api.SearchRequestVisibilityTest" --rerun` | JUnit XML report (`TEST-...SearchRequestVisibilityTest.xml`, timestamp `2026-07-04T08:21:40.872Z`): `tests="3" skipped="0" failures="0" errors="0"` — all 3 named tests present and passing | ✓ PASS |
| No debt markers (TBD/FIXME/XXX/TODO/HACK/PLACEHOLDER) in the 3 modified/created files | `grep -n -E "TBD\|FIXME\|XXX\|TODO\|HACK\|PLACEHOLDER"` across `SearchRequest.kt`, `ApiClient.kt`, `SearchRequestVisibilityTest.kt` | No matches | ✓ PASS |

Note: initial `./gradlew` invocations without `--rerun` reported `UP-TO-DATE` (Gradle's incremental build cache). Per the adversarial-verification mandate, the compile and test tasks were re-run with `--rerun` to force fresh execution rather than trusting a cached result, and the JUnit XML report's timestamp confirms the tests actually executed during this verification session, not merely that a prior cached pass exists.

### Requirements Coverage

| Requirement | Source Plan | Description | Status | Evidence |
|--------------|------------|--------------|--------|----------|
| VIS-01 | 02-01 | Recent/random/seasonal/similar views send explicit `visibility` param, not relying on server default | ✓ SATISFIED (code-level) | `buildListAssetsSearchRequest` sets `visibility="timeline"` for all non-album-scoped calls; wired into the single `listAssets` chokepoint used by `recentAssets`/`similarAssets`/random path. Live-server confirmation that this actually excludes archived/trashed content is the deferred human-check item above — REQUIREMENTS.md marking VIS-01 "Complete" reflects the code-level fix, consistent with 02-CONTEXT.md's decision to ship the mechanical change first. |
| VIS-02 | 02-01 | Album-scoped search still returns archived-in-album assets | ✓ SATISFIED (code-level) | `visibility=null` (omitted by Gson) when `albumIds` non-empty, both in `buildListAssetsSearchRequest` and `listAssetsFromAlbum`'s untouched default. Live-server confirmation of the specific archived-in-album interaction is the other deferred human-check item — same reasoning as VIS-01. |

No orphaned requirements found for Phase 2 (VIS-01, VIS-02 both claimed in `02-01-PLAN.md` frontmatter and match REQUIREMENTS.md's Phase 2 mapping).

### Anti-Patterns Found

None. Scanned all 3 modified/created files for debt markers, empty implementations, hardcoded stub returns, and console-log-only handlers — no matches.

### Human Verification Required

Both items below are **pre-existing, deliberately-scoped deferrals** documented in `02-01-PLAN.md` (Task 2's `<verify><human-check>` blocks), `02-01-SUMMARY.md` (coverage items D5/D6), and `.planning/STATE.md` (Blockers/Concerns section) — they are not gaps discovered by this verification, and per 02-CONTEXT.md's explicit decision they do not block phase completion. They are reported here per the standard verification decision tree (any human-verification item routes the overall status to `human_needed` rather than `passed`), so they remain visible until closed out.

### 1. VIS-02 archived-in-album preservation

**Test:** Archive a test asset inside a test album on a live Immich v3 server (3.0.0+); open that album in the app (album-scoped search)
**Expected:** The archived-but-in-album test asset still appears in the album view
**Why human:** No test-server/MockWebServer infrastructure exists in this project; only a real Immich v3 instance can confirm the server-side visibility+albumIds interaction

### 2. `POST /search/random` visibility-schema parity across views

**Test:** On the same live v3 server, archive a test asset that is NOT in any album. Individually check Recent, Random (and/or screensaver), Seasonal/similar, and People views
**Expected:** The archived, non-album test asset never appears in any of the four views
**Why human:** The random endpoint's server-side DTO schema for `visibility` was not independently spec-verified in research; only live-server behavior can confirm it, checked per-view since a per-view difference could mask a partial failure

## Gaps Summary

No code-level gaps. All 5 PLAN-level must-haves (field addition, request-builder extraction and wiring, `listAssetsFromAlbum` zero-change confirmation, random-path parity, and explicit non-blocking capture of the two live-server assumptions) are verified against the actual codebase, not just SUMMARY.md's claims — confirmed via fresh (`--rerun`, not cached) compile and test execution, direct code reading of `ApiClient.kt` and `SearchRequest.kt`, and cross-referencing three independent artifacts (PLAN, SUMMARY, STATE.md) for the deferred items.

The only open items are the three ROADMAP success criteria's server-side behavioral confirmation, which is inherently outside what a codebase-only verification pass (or even this project's own test infrastructure) can prove — this was a known, explicitly-scoped limitation from CONTEXT.md's planning decision, not something the execution missed. Status is set to `human_needed` (not `passed`) so these items stay visible in the standard verification pipeline until a live v3 server is available to close them out; it is not `gaps_found` because no artifact is missing, stub, unwired, or contradicted by the code.

---

_Verified: 2026-07-04T08:25:00Z_
_Verifier: Claude (gsd-verifier)_
