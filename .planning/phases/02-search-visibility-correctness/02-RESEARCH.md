# Phase 2: Search Visibility Correctness - Research

**Researched:** 2026-07-03
**Domain:** Retrofit/Gson request-construction fix + JVM unit testing (Kotlin, no live server)
**Confidence:** HIGH

## Summary

This phase is a narrow, mechanical change with one already-answered design question (per CONTEXT.md) and one genuine testability wrinkle worth planning around. The fix is: add `visibility: String? = null` to `SearchRequest`, and in `ApiClient.listAssets` set it to `"timeline"` when `albumIds` is empty (normal browsing) or leave it `null` when `albumIds` is non-empty (album-scoped search). `listAssetsFromAlbum` needs zero code changes — it already omits `visibility` by relying on `SearchRequest`'s default, which is exactly the desired behavior once the field's default is `null`.

The one thing planning must account for: `ApiClient.listAssets` is not currently unit-testable at the `SearchRequest`-construction boundary, because `ApiClient`'s `service: ApiService` field is `private` and built internally from a real `Retrofit` instance in the constructor — there is no seam to inject a fake/mock `ApiService`, and the project has no `MockWebServer` dependency. The lowest-risk fix is to extract the `SearchRequest`-building logic (just the `visibility` computation plus the existing field mapping) into a small `internal` pure function that the test source set can call directly, with zero network/Retrofit involvement. This matches the project's existing "inline JSON / plain data class, no fixture files" test style (`DtoV3CompatibilityTest`) and requires no new test dependencies.

A second, favorable finding: Gson's default serializer (used here via bare `GsonConverterFactory.create()`, confirmed via grep — no `GsonBuilder`/`serializeNulls()` anywhere in this codebase) **omits** null fields from the JSON body entirely rather than emitting `"visibility": null`. This means the album-scoped case (`visibility = null`) will produce a request body with no `visibility` key at all — which is precisely the "omitted" case Immich's PR #29385 documents as returning the broader, any-permitted-visibility result set (including archived-in-album assets). This is a fortunate alignment: the Kotlin-level "leave it null" decision and the wire-level "omit the key" server behavior are the same thing, with no serialization gotcha to work around.

**Primary recommendation:** Add the field, compute it via an extracted `internal` pure function inside `ApiClient.kt`, unit-test that function directly (two cases: empty albumIds -> `"timeline"`, non-empty albumIds -> `null`), and carry the live-server verification of VIS-02 (and ideally the `random=true` path too) forward as an explicit manual/checkpoint item — do not try to build integration-test infrastructure for it in this phase.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Compute per-call `visibility` value (`"timeline"` vs `null`) | Android Client — API access layer (`ApiClient.listAssets`) | — | Single existing chokepoint; all "normal browsing" call sites (`recentAssets`, `similarAssets`, people, random) already funnel through `listAssets`'s one `SearchRequest` construction |
| Serialize `visibility` into the request body | Android Client — Retrofit/Gson layer (`ApiService`, `GsonConverterFactory`) | — | Pure serialization concern; no app logic needed here, default Gson behavior already does the right thing (omits null) |
| Enforce visibility filtering on returned assets | Immich Server (external, not owned by this repo) | — | Actual archive/trash/timeline filtering happens server-side against the Postgres-backed asset store; the client only controls the request parameter, it cannot filter after the fact for privacy-sensitive content correctly (server already excludes it from the response) |
| Verify request construction is correct | JVM unit test (`app/src/test`) | — | Cheap, fast, no server needed — exactly the CONTEXT.md-locked testing scope for this phase |
| Verify server-side enforcement (VIS-02 assumption) | Manual / live v3 server | — | No test-server infrastructure exists in this project (per TESTING.md); can only be confirmed against a real Immich v3 instance — explicitly deferred per CONTEXT.md |

## Project Constraints (from CLAUDE.md)

- **Tech stack:** Stay within existing Kotlin/Retrofit/Leanback architecture — no framework changes. (Satisfied: this phase only adds a DTO field and a small internal helper function, no new libraries.)
- **Compatibility:** Must not hard-break on Immich 2.x if dual-compat is pursued. (Adding an optional `visibility: String? = null` field is additive and Gson-omits-when-null, so a v2.x server that doesn't recognize `visibility` at all will simply see it absent when `null`, and will see `"timeline"` when non-null — v2.x's own pre-existing default was already `timeline`-equivalent per PITFALLS.md, so this should not regress v2.x behavior, though this specific v2.x claim is `[ASSUMED]`, not independently verified this session.)
- **Screensaver reliability:** Not directly implicated by this phase (screensaver's own pagination is Phase 4 scope), but `ScreenSaverService` does call into the same `ApiClient` asset-loading paths, so the `visibility` fix benefits it "for free" once `ApiClient.listAssets` is fixed.
- No repo-specific testing-tool mandate beyond what TESTING.md documents (JUnit4 + Mockito, no MockWebServer, no Espresso) — this phase's test plan must work within that, not introduce new test infra.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

- Single chokepoint confirmed: `ApiClient.listAssets(...)` builds every `SearchRequest` used by recent (`recentAssets`), random (via `random=true` -> `service.randomAssets`), similar/seasonal (`similarAssets`), and album-scoped browsing (`albumIds` param) — plus `listAssetsFromAlbum` builds its own `SearchRequest` directly in a separate loop.
- Add `visibility: String? = null` field on `SearchRequest` (matches this file's existing plain-field convention, no new abstraction needed).
- Normal browsing (recent/random/seasonal/people) sends `visibility = "timeline"`.
- Album-scoped search (`albumIds` non-empty) omits `visibility` (sends `null`) — VIS-02 requires archived-but-in-album assets to keep showing; sending `"timeline"` unconditionally would risk excluding them.
- Concretely: in `ApiClient.listAssets`, set `visibility = if (albumIds.isEmpty()) "timeline" else null` when constructing the `SearchRequest`. `listAssetsFromAlbum` (used only for the "exclude assets in album" preference filter) is always album-scoped, so it also omits `visibility` (null) — via `SearchRequest`'s default, no code change needed there.
- The album-scoped assumption (omitting `visibility` on a live v3 server still returns archived-in-album assets) is **unverified** — ship the mechanical change now; add an explicit manual verification step to the plan's acceptance criteria; do not block planning/execution on live-server access.
- Testing approach: unit-test `SearchRequest`/query construction only (confirm `visibility=timeline` vs `null` is set correctly per call site); document the live-server check as a manual verification item. No test-server infrastructure exists in this project.

### Claude's Discretion

- Exact placement of the `visibility` field in `SearchRequest`'s constructor (likely appended, matching the existing trailing-nullable-fields style).
- Whether `random=true` (via `service.randomAssets`) needs identical treatment to the non-random path — yes, since it shares the same `searchRequest` object built in `listAssets`; no separate decision needed.

### Deferred Ideas (OUT OF SCOPE)

- None recorded in CONTEXT.md for this phase beyond what's captured above.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| VIS-01 | Recent, random, seasonal, and similar-time-period views return only non-archived/non-trashed assets, matching pre-v3 default behavior (explicit `visibility` param sent, not relying on server default) | Confirmed single chokepoint (`ApiClient.listAssets`) and exact code diff below; confirmed Gson will send `"timeline"` as a real, non-omitted string value for these call sites (no serialization surprise for the non-null case) |
| VIS-02 | Album-scoped searches (`albumIds` present) still return all assets that belong to the album, including any that are archived within that album (the `visibility` fix must not accidentally exclude in-album assets) | Confirmed Gson omits `null` fields entirely (verified: Gson docs + grep of this codebase's Retrofit/Gson setup), so `visibility = null` reproduces the exact "omitted" wire behavior that PR #29385 documents as returning broader (any-permitted-visibility) results — matches VIS-02's intent structurally; **live-server confirmation of the specific archived-in-album case remains an open, flagged assumption** (see Open Questions) |
</phase_requirements>

## Standard Stack

No new libraries needed. This phase touches only:

| Component | Version | Purpose | Why unchanged |
|-----------|---------|---------|----------------|
| Kotlin data classes | (project's existing Kotlin version) | `SearchRequest` DTO | Plain field addition, existing convention |
| Retrofit + `GsonConverterFactory` | (project's existing versions) | Serializes `SearchRequest` to JSON body | Default Gson behavior (omit-null) already does what's needed — confirmed via grep, no `GsonBuilder`/`serializeNulls()` override anywhere in `app/src/main/.../api/` |
| JUnit4 + Mockito (existing `testImplementation`) | 4.13.2 / 4.4.0 | Unit test for request construction | Matches `ApiUtilTest`/`DtoV3CompatibilityTest` conventions already in the repo; no new test dependency required |

**Installation:** None required — no new dependencies for this phase.

## Package Legitimacy Audit

Not applicable — this phase installs no new external packages (no new Gradle dependencies).

## Architecture Patterns

### System Architecture Diagram

```text
 UI screens (Recent / Random / Seasonal / People / Album detail)
        │  suspend loadItems(apiClient, page, pageCount)
        ▼
 ApiClient.recentAssets / similarAssets / listAssets(random=true) ─┐
        │                                                           │  all funnel through
        ▼                                                           │
 ApiClient.listAssets(...)                                          │
        │  computes: visibility = if (albumIds.isEmpty()) "timeline" else null
        ▼
 SearchRequest(..., visibility = <computed>)   <── NEW FIELD, THIS PHASE
        │
        ├──> random == true ──> service.randomAssets(searchRequest)  [POST /search/random]
        └──> random == false ─> service.listAssets(searchRequest)    [POST /search/metadata]
        │
        ▼
 Gson serialization (GsonConverterFactory.create(), default — no serializeNulls())
   visibility = "timeline"  -> JSON key present: "visibility":"timeline"
   visibility = null        -> JSON key OMITTED entirely (not "visibility":null)
        │
        ▼
 Immich v3 server: omitted visibility -> broad "any-permitted-visibility" result set
                   explicit "timeline" -> pre-v3-equivalent restricted result set
        │
        ▼
 Response flows back as Either<String, List<Asset>> (unchanged, existing error handling)

 ── separate, already-correct path ──
 ApiClient.listAssetsFromAlbum(albumIds) builds its own
 SearchRequest(page=N, size=100, albumIds=albumIds)  <- visibility left at default (null)
   -> no code change needed here; already matches the album-scoped decision
```

### Recommended Code Change

**`SearchRequest.kt`** — append the new field, matching the existing trailing-nullable-fields style:

```kotlin
// Source: existing file convention, this project
package nl.giejay.android.tv.immich.api.model

import java.util.UUID

data class SearchRequest(val page: Int = 0,
                         val size: Int = 100,
                         val albumIds: List<String> = emptyList(),
                         val order: String = "desc",
                         val type: String? = null,
                         val personIds: List<UUID> = emptyList(),
                         val takenBefore: String? = null,
                         val takenAfter: String? = null,
                         val withExif: Boolean = true,
                         val visibility: String? = null   // NEW: null omits the key (Gson default), server then returns broadest-permitted set
)
```

**`ApiClient.kt`** — `listAssets` currently builds `SearchRequest` via positional args (no `visibility` field exists yet):

```kotlin
// BEFORE (current code, ApiClient.kt:104-121)
suspend fun listAssets(page: Int,
                       pageCount: Int,
                       random: Boolean = false,
                       order: String = "desc",
                       personIds: List<UUID> = emptyList(),
                       fromDate: LocalDateTime? = null,
                       endDate: LocalDateTime? = null,
                       contentType: ContentType,
                       albumIds: List<String> = emptyList()): Either<String, List<Asset>> {
    val searchRequest = SearchRequest(page,
        pageCount,
        albumIds,
        order,
        // null for all content
        if (contentType == ContentType.ALL) null else contentType.toString(),
        personIds,
        endDate?.format(dateTimeFormatter),
        fromDate?.format(dateTimeFormatter))
    ...
```

```kotlin
// AFTER — recommended diff
suspend fun listAssets(page: Int,
                       pageCount: Int,
                       random: Boolean = false,
                       order: String = "desc",
                       personIds: List<UUID> = emptyList(),
                       fromDate: LocalDateTime? = null,
                       endDate: LocalDateTime? = null,
                       contentType: ContentType,
                       albumIds: List<String> = emptyList()): Either<String, List<Asset>> {
    val searchRequest = buildListAssetsSearchRequest(
        page = page,
        pageCount = pageCount,
        albumIds = albumIds,
        order = order,
        type = if (contentType == ContentType.ALL) null else contentType.toString(),
        personIds = personIds,
        endDate = endDate?.format(dateTimeFormatter),
        fromDate = fromDate?.format(dateTimeFormatter)
    )
    ...
```

Add the extracted, independently testable function (top-level in `ApiClient.kt`, outside the class, or as a companion-object function — either works; top-level is simplest and matches the file's existing style of having no other top-level functions, so a companion-object function may read more cohesively — Claude's discretion at plan time):

```kotlin
// NEW — internal so app/src/test can call it directly without instantiating ApiClient/Retrofit
internal fun buildListAssetsSearchRequest(
    page: Int,
    pageCount: Int,
    albumIds: List<String>,
    order: String,
    type: String?,
    personIds: List<UUID>,
    endDate: String?,
    fromDate: String?
): SearchRequest = SearchRequest(
    page = page,
    size = pageCount,
    albumIds = albumIds,
    order = order,
    type = type,
    personIds = personIds,
    takenBefore = endDate,
    takenAfter = fromDate,
    // "timeline" reproduces pre-v3 default for normal browsing; album-scoped search
    // omits it so archived-in-album assets keep showing (VIS-02)
    visibility = if (albumIds.isEmpty()) "timeline" else null
)
```

**`listAssetsFromAlbum`** — no change required. It already constructs `SearchRequest(page = currentPage, size = 100, albumIds = albumIds)`, and once `visibility` defaults to `null`, this call site automatically omits it, matching the album-scoped decision with zero additional code:

```kotlin
// UNCHANGED — ApiClient.kt:71, confirmed correct as-is once SearchRequest.visibility defaults to null
val searchResponse = search(SearchRequest(page = currentPage, size = 100, albumIds = albumIds))
```

### Why `internal fun`, not a private method on `ApiClient`

`ApiClient`'s `service: ApiService` field is `private val`, built in the constructor from a real `Retrofit.Builder()...build().create(ApiService::class.java)` — there is no constructor seam to inject a fake `ApiService`, and the project has no `MockWebServer` dependency (confirmed: no `mockwebserver` in `app/build.gradle`). Making the request-building logic a standalone `internal` function (not a method on `ApiClient`) means:
- Unit tests can call it directly with zero `ApiClient`/`Retrofit`/network involvement.
- `internal` visibility is accessible from the `app/src/test/java/...` source set (same Gradle module/compilation unit as `main`), so no visibility change beyond `internal` is needed — it stays inaccessible to other Gradle modules (e.g. `mediaslider`).
- This is a pure extraction, not a new abstraction layer — it doesn't contradict CONTEXT.md's "no new abstraction needed" decision, which was about the `visibility` *field* placement, not about test seams.

### Anti-Patterns to Avoid

- **Testing via a live network call to a real Retrofit `ApiService.listAssets`:** `ApiClient`'s constructor is safe to call in a unit test (building a `Retrofit`/proxy does no I/O), but *invoking* `listAssets(...)` would attempt a real HTTP call and either hang or throw inside `executeAPICall`'s generic exception handler — flaky and slow. Don't do this; test the extracted pure function instead.
- **Sending `visibility = "timeline"` unconditionally (including album-scoped calls):** This is exactly the bug CONTEXT.md's decision avoids — it would risk excluding archived-but-in-album assets, breaking VIS-02.
- **Modeling `visibility` as an enum instead of `String?`:** Unnecessary for this phase's scope — only two concrete values (`"timeline"`, `null`/omitted) are ever produced by this app; PITFALLS.md's Security Mistakes table also recommends keeping such values hardcoded/internal, not a free-text passthrough, which a plain `String?` with no user-facing input path already satisfies.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Faking a Retrofit `ApiService` to unit-test request construction | A hand-rolled `ApiService` fake implementation, or adding `MockWebServer` as a new test dependency | Extract the `SearchRequest`-building logic into a small `internal` pure function and test that directly | No live-server/network dependency to fake; zero new test infra; matches CONTEXT.md's "unit test SearchRequest/query construction only" decision exactly |
| Verifying server-side visibility enforcement | A local mock server standing in for Immich's visibility logic | A manual verification checklist item against a real v3 server (see below) | Server-side enum/filter semantics for `AssetVisibility` are Immich's implementation detail, not something a client-side fake can meaningfully validate — a fake would only prove "we called the fake correctly," not "the real server behaves as expected" |

**Key insight:** The correctness risk here is bifurcated — request construction (fully testable, deterministic, in-process) vs. server-side filtering semantics (only verifiable against the real thing). Don't blur these into one test type; keep them as two explicitly separate verification steps in the plan.

## Common Pitfalls

### Pitfall 1: Assuming `visibility = null` sends a literal JSON `null`

**What goes wrong:** A planner or reviewer might assume the album-scoped case sends `{"visibility": null, ...}` and worry the server's Zod/NestJS validation treats an explicit `null` differently from an absent key (a real distinction in some schema validators).
**Why it happens:** Confusing "Kotlin nullable field" with "JSON explicit null value" — they're not the same thing once Gson serialization is considered.
**How to avoid:** This project's Retrofit setup uses `GsonConverterFactory.create()` with no `GsonBuilder`/`serializeNulls()` override (confirmed via grep of `ApiClient.kt`, `AuthenticationClient.kt`, and the rest of `api/`) — Gson's default behavior omits null fields from serialized JSON entirely `[VERIFIED: Gson project docs — howtodoinjava.com/gson/serialize-null-values, google/gson GitHub issue #1558 confirms the same default]`. So `visibility = null` in Kotlin produces a request body with **no `visibility` key at all** — exactly the "omitted" case PR #29385 describes, not a distinct "explicit null" case.
**Warning signs:** If someone later adds a `GsonBuilder().serializeNulls()` anywhere in this app's Retrofit setup (e.g. for an unrelated fix), this phase's behavior would silently change — worth a one-line comment at the `visibility` field or the `GsonConverterFactory.create()` call site flagging this dependency, if the planner wants extra defensiveness (optional, not required for this phase).

### Pitfall 2: Forgetting `service.randomAssets` shares the exact same `SearchRequest`

**What goes wrong:** Fixing `visibility` only for the `search(searchRequest)` (non-random) branch of `listAssets`, missing that `random == true` calls `service.randomAssets(searchRequest)` with the *same* `searchRequest` object.
**Why it happens:** The two branches are visually separated by an `if (random) { ... } else { ... }` a few lines below the `SearchRequest` construction, easy to think of as "two different request-building paths" when they're actually one.
**How to avoid:** Confirmed by reading `ApiClient.kt:113-126` directly: `searchRequest` is built once, then passed to whichever branch executes — fixing it once fixes both. No separate code path needed (already locked in CONTEXT.md's discretion section).
**Warning signs:** A unit test that only asserts on the non-random path's request could give false confidence; consider one assertion that's agnostic to random/non-random since it's the same object either way — or explicitly note in the plan that this is inherently covered by testing `buildListAssetsSearchRequest` alone (the branch happens after request construction, not before).

### Pitfall 3: `POST /search/random`'s DTO schema may not accept `visibility` at all

**What goes wrong:** STACK.md's OpenAPI verification explicitly confirmed the `visibility` field exists on `MetadataSearchDto` (used by `POST /search/metadata`) but did not separately confirm the same field exists (and behaves identically) on whatever DTO backs `POST /search/random`. If the random-assets endpoint's schema silently ignores unrecognized fields (common REST server behavior) or requires a different field name, sending `visibility` there could be a no-op — meaning the "random" screen's VIS-01 fix could be incomplete even though the Kotlin code compiles and the field is sent.
**Why it happens:** Prior research (STACK.md) focused on `search/metadata`'s schema in depth since that was the primary endpoint researched; `search/random` was not independently spec-verified for this specific field in this research pass.
**How to avoid:** Flag as an open assumption (see below) and fold into the same manual live-server verification pass already planned for VIS-02 — specifically also test Recent, Random (and/or screensaver), Seasonal/similar, and People views individually with an archived test asset, not just "album". Note: `recentAssets`, `similarAssets`, and person-filtered browsing in `ApiClient.kt` all call `listAssets(..., random = true, ...)`, so this pitfall affects 4 of the 5 relevant views (everything except plain "all assets"), not just the literal "Random" screen.
**Warning signs:** During manual verification, if an archived test photo appears in Recent/Random/Seasonal/People but correctly stays hidden in a plain "all assets" browse, that's this exact gap surfacing.

## Code Examples

### Unit test structure (recommended)

Following this repo's established conventions exactly (backtick-quoted full-sentence test names, `org.junit.Assert.*`, no shared fixture files, per TESTING.md):

```kotlin
// Source: pattern matches app/src/test/java/nl/giejay/android/tv/immich/api/model/DtoV3CompatibilityTest.kt
package nl.giejay.android.tv.immich.api

import org.junit.Assert.assertEquals
import org.junit.Assert.assertNull
import org.junit.Test

class SearchRequestVisibilityTest {

    @Test
    fun `listAssets search request sends timeline visibility when no albumIds are set`() {
        val request = buildListAssetsSearchRequest(
            page = 0, pageCount = 30, albumIds = emptyList(), order = "desc",
            type = null, personIds = emptyList(), endDate = null, fromDate = null
        )

        assertEquals("timeline", request.visibility)
    }

    @Test
    fun `listAssets search request omits visibility when albumIds is non-empty`() {
        val request = buildListAssetsSearchRequest(
            page = 0, pageCount = 30, albumIds = listOf("album-1"), order = "desc",
            type = null, personIds = emptyList(), endDate = null, fromDate = null
        )

        assertNull(request.visibility)
    }

    @Test
    fun `listAssetsFromAlbum search request omits visibility by relying on the default`() {
        // Confirms no code change is needed in listAssetsFromAlbum: the SearchRequest
        // it constructs directly already gets visibility = null from the data class default.
        val request = nl.giejay.android.tv.immich.api.model.SearchRequest(
            page = 1, size = 100, albumIds = listOf("album-1")
        )

        assertNull(request.visibility)
    }
}
```

Place this at `app/src/test/java/nl/giejay/android/tv/immich/api/SearchRequestVisibilityTest.kt` (mirrors `ApiClient.kt`'s package, matching the "test files live in the same package path as the class under test" convention from TESTING.md).

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|---------------|--------|
| Omitting `visibility` on search calls implicitly meant "timeline only" | Omitting `visibility` now means "any visibility the session can access" | Immich v3.0.0, PR #29385 (merged) | Every "normal browsing" search call must now set `visibility` explicitly to preserve old behavior — this phase's entire scope |

**Deprecated/outdated:** N/A — no library APIs are being deprecated in this phase, only a server-side default-value change being compensated for client-side.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | Omitting `visibility` alongside a non-empty `albumIds` on a live Immich v3 server returns archived-in-album assets (not just "broader visibility in general" but specifically compatible with the `albumIds` filter combination) | Summary, Phase Requirements (VIS-02), Common Pitfalls | If wrong, VIS-02's success criteria ("album-scoped search for an album containing an archived test asset still returns that asset") fails silently after this phase ships — already flagged by CONTEXT.md/STACK.md/PITFALLS.md as needing live-server verification; not a new risk introduced by this research, just carried forward |
| A2 | `POST /search/random`'s request DTO schema accepts and honors a `visibility` field with the same default-change semantics as `POST /search/metadata`'s `MetadataSearchDto` | Common Pitfalls (Pitfall 3), Phase Requirements (VIS-01) | If the random-assets endpoint ignores or doesn't support `visibility`, the "random photos" screen could keep leaking archived/trashed assets even after this phase ships, while "recent"/"seasonal" (which use the same field but via the non-random path) are fixed — an inconsistent, easy-to-miss partial fix |
| A3 | A v2.x Immich server ignores an unrecognized `visibility` query/body field gracefully (rather than erroring), preserving dual-compat per CLAUDE.md's constraint | Project Constraints | Low risk given `visibility` is a body field (not a query param) sent via Gson to a JSON POST endpoint — most REST frameworks (NestJS/Zod included) ignore unrecognized JSON body properties by default, but this specific case wasn't independently verified against a live v2.x server this session |

## Open Questions

1. **Does album-scoped search + omitted visibility return archived-in-album assets on a real v3 server?**
   - What we know: Gson will omit the `visibility` key entirely when `null` (verified this session); PR #29385 documents that "omitted visibility" broadens the result set generally.
   - What's unclear: Whether that broadening specifically preserves archived assets when combined with the `albumIds` filter, as opposed to some other interaction (e.g., album membership filtering happening independently of visibility, or some precedence rule not documented in the merged PR text).
   - Recommendation: Ship the mechanical fix now (per CONTEXT.md); add an explicit manual verification step to the plan (archive a test asset inside a test album, run album-scoped search, confirm it's still returned) as a `checkpoint:human-verify`-style task, not a blocking automated test.

2. **Does the random-assets endpoint (`POST /search/random`) honor `visibility` the same way as `search/metadata`?**
   - What we know: Both endpoints receive the exact same `SearchRequest` Kotlin object (same fields serialize identically to both request bodies) — confirmed via `ApiService.kt`'s method signatures (`@Body searchRequest: SearchRequest` on both `listAssets` and `randomAssets`).
   - What's unclear: Whether Immich's server-side `RandomSearchDto` (or equivalent) schema declares/honors a `visibility` field identically to `MetadataSearchDto` — not independently spec-verified in prior research passes.
   - Recommendation: Extend the manual verification pass to check Recent, Random (and/or screensaver), Seasonal/similar, and People views individually — all four route through `service.randomAssets` via `ApiClient.listAssets(..., random = true, ...)` and share this identical unverified risk — using the same archived test asset each time.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| JVM unit test runner (Gradle `./gradlew test`) | Automated `SearchRequestVisibilityTest` | Yes | Existing project setup (JUnit4 4.13.2) | — |
| Live Immich v3 server | Manual verification of VIS-02 (and the random-path check from Open Question 2) | Not confirmed available during planning | — | Defer as an explicit manual/checkpoint follow-up task in the plan; does not block shipping the mechanical code change |

**Missing dependencies with no fallback:** None — the automated portion of this phase needs nothing beyond what's already in the project.

**Missing dependencies with fallback:** Live v3 server for manual VIS-02/random-path verification — fallback is to document this explicitly as a deferred manual verification item (see Open Questions and recommendation below), not to block phase completion on it.

## Security Domain

`security_enforcement` is absent from `.planning/config.json` (treated as enabled per protocol), but this phase has essentially no security surface:

| ASVS Category | Applies | Standard Control |
|---------------|---------|-------------------|
| V2 Authentication | No | Unaffected — existing API-key auth flow untouched |
| V3 Session Management | No | Unaffected |
| V4 Access Control | No | `visibility` value is server-enforced (Immich itself decides what the API-key session can see); the client only requests a scope, it does not implement access control |
| V5 Input Validation | Yes (minimal) | `visibility` is always one of two hardcoded literal values (`"timeline"` or `null`) computed internally from `albumIds.isEmpty()` — never derived from free-text user input, so no injection/validation surface exists. Matches PITFALLS.md's Security Mistakes guidance: "keep `visibility` as an internal, hardcoded enum-backed value per call site, never a free-text passthrough." |
| V6 Cryptography | No | Unaffected |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|----------------------|
| A future feature exposing `visibility` as a free-text/user-controlled setting (e.g. "show hidden photos" toggle) bypassing intended filtering | Elevation of Privilege | Not applicable to this phase's scope, but noted for future — if ever built, allow-list the exact set of valid `AssetVisibility` enum values rather than passing user input straight through |

## Sources

### Primary (HIGH confidence)
- Direct reading of this repository's source (2026-07-03): `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt`, `api/model/SearchRequest.kt`, `api/service/ApiService.kt` — ground truth for current structure, the `listAssets`/`listAssetsFromAlbum` chokepoints, and the Retrofit/Gson wiring.
- `app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt`, `api/model/DtoV3CompatibilityTest.kt` — ground truth for this project's established test conventions (naming, mocking style, no fixture files, `Gson()` default usage).
- `.planning/research/STACK.md` (this project, 2026-07-03) — PR #29385 (merged) confirming the v3 search-visibility default-behavior change; verified against the live Immich OpenAPI spec.
- Gson default null-serialization behavior — `[VERIFIED: Gson project docs]` https://howtodoinjava.com/gson/serialize-null-values/ and https://github.com/google/gson/issues/1558 (confirms default `Gson()` omits null fields; `serializeNulls()` required to opt into literal `null` output) — cross-checked against this project's actual Retrofit setup via `grep` (no `GsonBuilder`/`serializeNulls()` found anywhere in `api/`).

### Secondary (MEDIUM confidence)
- `.planning/research/PITFALLS.md` (this project, 2026-07-03) Pitfall 4 — codebase-grounded finding on the `visibility` regression, cross-referenced with the same PR #29385 citation; the album-scoped interaction specifically remains flagged unverified there too.
- `.planning/research/SUMMARY.md` (this project, 2026-07-03) — corroborates phase scope and the "one genuine open risk" framing.

### Tertiary (LOW confidence, needs validation)
- Whether `POST /search/random`'s DTO independently honors `visibility` identically to `search/metadata` — not independently spec-verified in any prior research pass or this one; see Open Question 2 / Assumption A2.
- v2.x server tolerance of an unrecognized `visibility` field — inherited assumption from PITFALLS.md/STACK.md, not re-verified this session; see Assumption A3.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — no new libraries, existing Gson/Retrofit behavior independently confirmed via docs + grep this session.
- Architecture: HIGH — single chokepoint confirmed by direct file reading; extracted-function testability approach is a novel-but-standard recommendation for this session, low risk.
- Pitfalls: MEDIUM-HIGH — the Gson-omits-null finding is newly verified HIGH confidence; the album-scoped-server-behavior and random-endpoint-schema questions remain genuinely open (inherited, correctly still flagged, not resolved by this research pass).

**Research date:** 2026-07-03
**Valid until:** 30 days (stable domain — Kotlin/Retrofit/Gson behavior doesn't change; the only decay risk is if Immich ships another server-side change to `/search/random` or `/search/metadata` visibility semantics before this phase executes)
