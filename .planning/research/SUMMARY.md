# Project Research Summary

**Project:** Immich-Android-TV — Immich v3.0.0+ API compatibility migration
**Domain:** REST API contract migration for an existing Kotlin/Retrofit Android TV client
**Researched:** 2026-07-03
**Confidence:** HIGH

## Executive Summary

This is a wire-contract migration, not a greenfield build: the existing stack (Kotlin, Retrofit, coroutines, Leanback, Arrow `Either`) is correct and stays unchanged. Four parallel research passes — one grounded in the live Immich v3.0.1 OpenAPI spec, one in direct inspection of this repository's actual source, one mapping architecture/build order, one on pitfalls — converge on a single headline finding: **`to3.md`, the pre-written plan this project was scoped from, significantly overestimated the amount of work required.** Direct codebase inspection shows several of its "high-risk" migration items are already non-issues in this specific app (the `Asset` DTO has no `deviceId`/`duration`/`width`/`height` fields to worry about; album detail and the screensaver already load assets via paginated `search/metadata`, not an embedded `album.assets` list, which was to3.md's central assumed problem). Live OpenAPI spec verification also corrected several of to3.md's server-side claims: pagination uses an opaque nullable `nextPage` string token rather than incrementing integers, the legacy `timeline/buckets`/`timeline/bucket` endpoints still work in v3.0.1 (marked `Internal`/unstable for third parties, not removed) — and this app never calls them anyway (dead code), `AlbumResponseDto` also drops `owner`/`ownerId` (replaced by `albumUsers`), which to3.md missed entirely, and `GET /server/version` is a ready-made structured `{major, minor, patch, prerelease}` endpoint for capability detection, removing any need for ad-hoc version-string parsing.

The recommended approach: treat this as a small, sequential set of additive DTO/param changes layered onto a single existing chokepoint (`ApiUtil.executeAPICall`) and a single existing repository-like class (`ApiClient`), not a from-scratch `repository/`+`compat/` folder restructure as to3.md's Section 11 proposes. The one item that is a **genuinely real, still-open risk** — not resolved by "the code already does this" — is that the app currently sends no `visibility` field on any search request at all. Immich v3's broader default-visibility behavior (omitting `visibility` now returns any-visibility-permitted results, not just `timeline`, per confirmed PR #29385) is therefore a real silent-regression risk: archived/trashed content could silently leak into recent/random/seasonal/screensaver views with zero errors or crashes. This needs an explicit design decision (what value to send, and whether album-scoped search needs different handling than timeline-scoped search) rather than a mechanical DTO fix, and should be one of the very first things built and tested against a live v3 server.

Key risks and mitigations: (1) Gson silently coercing non-null Kotlin primitives to `0`/`false` on unexpected null/type-mismatched fields — mitigate by declaring every v3-changed field nullable and testing against real JSON fixtures, not just "it didn't crash in manual testing"; (2) the `visibility` regression above — mitigate with an explicit test asset (archived/trashed) verified absent from recent/random after the fix; (3) `getOrElse { emptyList() }` patterns in the screensaver and elsewhere masking real API breakage as "no more pages" — mitigate by distinguishing real errors from end-of-pagination in logs even if the UI still degrades gracefully. None of these require new architecture; they require careful, narrow, well-tested changes to code that mostly already exists and already works correctly.

## Key Findings

### Recommended Stack

No new libraries or frameworks are needed. Kotlin/Retrofit/Gson/coroutines/Leanback/Arrow `Either` remain correct as-is. The only "new" piece of infrastructure is a single Retrofit call to `GET /server/version` (returns a structured `{major, minor, patch, prerelease}` object) if dual v2/v3 compatibility is pursued — this is strictly better than to3.md's vague "find some server-info endpoint" suggestion, since it requires no string parsing or regex.

**Core technologies (unchanged):**
- Kotlin data classes + Gson — DTO layer; requires disciplined nullability, not a new serialization library
- Retrofit + OkHttp — existing `ApiService` interface; only additive query params/fields needed
- Arrow `Either<String, T>` — already the error-handling convention in `ApiClient`/`ApiUtil`; good foundation for the new structured error parser
- `GET /server/version` — new, single-purpose call for capability detection (only needed if dual v2/v3 support is pursued)

### Expected Features

**Must have (table stakes — preserve existing behavior, don't regress):**
- Album listing continues showing the same combined (owned+shared) set with no UI change
- Album detail / slideshow continues loading and paginating correctly (architecture already correct — verification only)
- Screensaver (album and random/recent modes) runs without crashing on a v3 server
- Recent/random/seasonal/similar-time-period views return only "normal" (non-archived/trashed) photos — **this requires new logic** (explicit `visibility` param), not just verification
- People screen and video playback continue working (both largely unaffected by documented v3 changes)
- Existing API key permissions continue to work against `search/metadata` (verification task — `asset.read` already confirmed sufficient, no new `search` permission scope exists)
- Baseline error handling (403 "required permission" detection, generic error toast) doesn't regress under v3's `{message, errors}` shape

**Should have (differentiators — safe, optional, additive while touching this code):**
- Structured `{message, errors}` error parsing + `X-Correlation-ID` header logging for better diagnostics
- `ImmichCapabilities`/version-detection layer, valuable only if dual v2/v3 compat is pursued
- `isShared`/`isOwned` fields added to the `Album` model as groundwork (unused by UI for now)
- Replacing the one eager-load call (`listAssetsFromAlbum`, used only for the "exclude album" filter) with paginated iteration

**Defer (explicitly out of scope for this migration):**
- New "My Albums" vs "Shared Albums" UI split (the API now makes it easy, but it's a product decision unrelated to fixing breakage)
- Video duration display (no `duration` field exists in the app today; v3 exposing it cleanly is not a reason to add new UI)
- Deeper screensaver redesign beyond resilience (new sources, richer error UI, new transitions)
- Full 3-way `ImmichRepository`/`AlbumRepository`/`AssetRepository` refactor (to3.md's Section 11) — larger than required, defer to a future refactor milestone
- Deleting dead `Bucket`/`BucketResponse` models is fine as cleanup but is not required for compatibility

### Architecture Approach

The existing architecture is sound and should be extended, not replaced: UI Fragments → `ApiClient` (the de facto single repository class) → `ApiService` (Retrofit interface) → DTOs (`api/model/*.kt`), with `ApiUtil.executeAPICall` as the single error-handling chokepoint already returning `Either<String, T>`. Album detail already flows through `POST /search/metadata` with real pagination via `VerticalCardGridFragment` (page size 50); the screensaver already does per-album lazy pagination (`loadNextBuckets`, page size 20, `albumPages` cursor map). The genuinely missing/new work is narrow: add `visibility`/`isShared`/`isOwned` fields, add an `ImmichErrorResponse` parser, and optionally add a version/capabilities layer — all additive changes to existing files, not new folders or repository splits.

**Major components (existing, to be extended in place):**
1. `ApiService` (Retrofit interface, 6 methods) — add `isShared`/`isOwned` query params to `listAlbums`; no new endpoints needed for search (already exists)
2. `ApiClient` (repository-equivalent) + `SearchRequest`/`SearchResponse` models — add `visibility: String?` field, thread through `listAssets`/`recentAssets`/`similarAssets`
3. `ApiUtil.executeAPICall` — wire in new `ImmichErrorResponse`/`ImmichValidationError` DTOs (parse defensively via `JsonElement`, never let error-parsing itself throw) and `X-Correlation-ID` header capture
4. New, independent: `ImmichVersion`/`ImmichCapabilities` (only if dual v2/v3 compat is pursued) — built once per session, gates nothing that doesn't already work unconditionally on v3

### Critical Pitfalls

1. **Gson silently corrupts non-null Kotlin fields on unexpected null/type-mismatched JSON** (not a crash — a `0`/`false`/empty default silently substituted) — avoid by declaring every v3-affected field nullable and testing against real v3-shaped JSON fixtures, not just live manual testing.
2. **Search `visibility` default change silently leaks archived/trashed assets into recent/random/seasonal** — the single highest-risk item; explicitly send `visibility="timeline"` on every "normal browsing" call site and add a dedicated regression test (archive a test photo, confirm it does not appear).
3. **Removed/repurposed fields compile clean but cause silent logic errors at runtime** — e.g. code depending on `deviceAssetId` as a stable key would silently misbehave once it's always null; audit every reference before assuming "nullable = safe."
4. **`getOrElse { emptyList() }` masks real API failures as "end of pagination"** in the screensaver and elsewhere — a v3-breaking error looks identical to a normally-exhausted album; add distinguishable logging even where UI degrades gracefully.
5. **Error-shape parsing crashes while trying to report an error** — NestJS-style backends can return `message` as either a string or an array; model as raw `JsonElement` and normalize defensively so the error parser itself never throws.
6. **Version-detection false negative is worse than no detection** — if capability detection fails/misparses and falls back to "assume v2," the app sends v2-era params/expectations against a v3 server, reproducing exactly the bugs this migration prevents; default detection failures to the newest known compat mode, not the oldest, and add a response-shape-based fallback probe independent of version detection.

## Corrected / Superseded to3.md Claims

| to3.md claim | Correction |
|---|---|
| Legacy timeline endpoints will need a 404-fallback strategy (S7, S20 "riesgo medio") | This app never calls `timeline/buckets`/`timeline/bucket` in production code at all (`Bucket`/`BucketResponse` are dead imports) — moot. Separately, live spec confirms these endpoints still work in v3.0.1 (marked `Internal`, not removed) — fallback logic is future-proofing insurance for Phase 2, not a Phase 1 requirement either way. |
| `Asset` DTO needs `duration`/`width`/`height`/`deviceId`/`unassignedFaces` migration work | None of these fields exist in this app's current `Asset.kt` today. Nothing to remove or convert — a non-issue for this specific codebase. |
| `Album.assets` needs to be replaced by `POST /search/metadata` (framed as the biggest, riskiest change) | Album detail and screensaver already use `search/metadata` with pagination — this is the app's existing architecture, not a change to be made. |
| Pagination should track `page = page + 1` (S14 pseudocode implies integer increment) | Live spec confirms `nextPage` is an opaque nullable **string** token, not an incrementing integer — must be passed through verbatim, never recomputed. The existing `listAssetsFromAlbum` loop already does this correctly; new incremental-pagination code must reuse the same pattern. |
| `AlbumResponseDto` changes are just `assets` removal | Live spec shows `owner`/`ownerId` are also removed, replaced by `albumUsers` — missed entirely by to3.md; should be added to the DTO-tolerance checklist. |
| Version detection: "buscar endpoint existente" (vague) | `GET /server/version` is a confirmed, purpose-built, structured endpoint (`{major, minor, patch, prerelease}`) — no string parsing needed. |
| Error model: `errors[].path` as `List<String>` | Confirmed via merged PR: `path` is a typed array that can mix strings and array indices (e.g. `["ids", 0]`) — use `List<Any>`/`JsonElement`, not `List<String>`. |
| Full `repository/`+`compat/` folder restructure (S11) | Not required for compatibility; `ApiClient` already serves as the repository layer. Recommend deferring this refactor rather than bundling it into the compat migration. |

## Recommended Scope (what's actually needed vs. to3.md's over-scoping)

**Actually needed (Phase 1 — correctness against v3):**
- DTO nullability audit for any fields that do exist and could change shape (mostly a non-issue here, but confirm `Album`/`SearchResponse` field tolerance)
- `AlbumResponseDto` `owner`/`ownerId` removal awareness (new finding, add to checklist)
- Explicit `visibility` param threaded through all search call sites — the one genuinely new logic requirement
- `GET /albums` `isShared`/`isOwned` params added (purely additive; there's no `shared` param today to "migrate")
- Baseline error-handling regression check (existing 403 detection keeps working against v3 error shape)

**Worth doing but lower urgency (Phase 2 — robustness):**
- Structured `{message, errors}` + `JsonElement`-based defensive error parsing, `X-Correlation-ID` logging
- Unit test fixtures for v3-shaped and v2-shaped JSON per changed field
- Version/capabilities detection layer — only if dual v2/v3 compat is a real goal
- Timeline fallback logic — insurance only, since timeline endpoints are confirmed still functional and unused by this app anyway

**Explicitly not needed for this migration (do not build):**
- Any `Asset` DTO changes for `duration`/`width`/`height`/`deviceId` — fields don't exist in this app
- Timeline endpoint migration/fallback as a Phase 1 blocker — dead code path, not called today
- Full repository-layer restructure (`ImmichRepository`/`AlbumRepository`/`AssetRepository` split)
- New pagination architecture for album detail or screensaver — already correctly implemented
- "My Albums vs Shared" UI, video duration display, screensaver UX redesign — all explicitly out of scope per PROJECT.md

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: DTO tolerance & error-handling foundation
**Rationale:** Error parsing wiring is a single chokepoint (`ApiUtil.executeAPICall`) touched by nothing else yet, and DTO nullability is foundational — every other screen reads through the same `Asset`/`Album`/`SearchResponse` models, so a single unhandled field breaks everything downstream simultaneously. Building/testing error parsing first also improves diagnostics for manual testing every subsequent phase against a real v3 server.
**Delivers:** `ImmichErrorResponse`/`ImmichValidationError` DTOs (JsonElement-based, defensively typed), wired into `ApiUtil.executeAPICall`; confirmed DTO tolerance for `Album`'s `owner`/`ownerId` removal.
**Addresses:** Baseline error-handling regression check, error diagnosability (FEATURES.md P1/P2 items)
**Avoids:** Pitfall 6 (error-shape parsing crash), Pitfall 1 (Gson silent corruption) — foundational, not yet the visibility fix

### Phase 2: Search visibility correctness (the real risk)
**Rationale:** This is the one item in the whole migration that requires a genuine design decision, not mechanical DTO/param updates — and it's a silent, high-user-trust-impact regression if missed. Should be isolated so it gets focused design attention and a dedicated regression test rather than being buried inside a larger DTO-cleanup phase.
**Delivers:** `visibility` field added to `SearchRequest`, threaded through `ApiClient.listAssets`/`recentAssets`/`similarAssets`, explicit `visibility="timeline"` sent on all "normal browsing" call sites; verified behavior for album-scoped search (archived-but-in-album assets must remain visible).
**Addresses:** Recent/random/seasonal/screensaver correctness (FEATURES.md P1 "Explicit visibility scope")
**Avoids:** Pitfall 4 (visibility default-change silent leak) — the highest-priority pitfall in the whole research set

### Phase 3: Album listing params (isShared/isOwned)
**Rationale:** Purely additive, independent of Phase 2's changes (touches `ApiService.listAlbums`/`ApiClient.listAlbums` only), low risk, easy to verify against a live server in isolation.
**Delivers:** `isShared`/`isOwned` query params added; confirmed that omitting both preserves today's combined-list behavior.
**Addresses:** Album listing table-stakes preservation (FEATURES.md)
**Uses:** Live-verified `GET /albums` param behavior (STACK.md)

### Phase 4: Version/capabilities detection (only if dual v2/v3 compat is pursued)
**Rationale:** Fully independent of Phases 1-3 functionally; those phases' changes are safe to send unconditionally against v3 (and likely harmless against v2, pending verification). This phase should come last among functional work since it's lower-value until there's something to gate, and its correctness depends on live-server verification of `GET /server/version`'s exact behavior on older servers.
**Delivers:** `ImmichVersion`/`ImmichCapabilities`, built once per session from `GET /server/version`; a response-shape-based fallback probe as a safety net independent of version detection (e.g., empty `album.assets` under an assumed-v2 path -> retry via search/metadata).
**Implements:** Capability-gated behavior only where dual-compat requires it — most Phase 1-3 changes don't need gating at all.
**Research flag:** Needs live-server verification against both a v2.x and v3.x install before finalizing detection-failure fallback behavior.

### Phase 5: Regression verification & cleanup
**Rationale:** Not new code — the highest-risk verification pass, since album detail/slideshow/screensaver pagination architecture is claimed-correct by research but must be confirmed unregressed after Phases 1-4 land.
**Delivers:** Manual regression pass on screensaver + album detail pagination against a live v3 server; unit test fixtures for v3/v2-shaped DTOs and query construction; optional cleanup of dead `Bucket`/`BucketResponse` models.
**Addresses:** "Looks done but isn't" checklist items from PITFALLS.md (DTO nullability, visibility handling, error parsing, pagination)

### Phase Ordering Rationale

- Error-handling chokepoint first because it's low-risk, single-file, and improves every subsequent phase's manual-testing experience.
- Visibility fix isolated into its own phase because it's the one item requiring a real decision, not a mechanical change — bundling it with routine DTO work risks it being under-designed or under-tested.
- Album listing params ordered after visibility only because they're lower-risk and fully independent — could be swapped or parallelized without issue.
- Version/capabilities detection deliberately last among functional work: it's the most speculative piece (needs live-server verification, only matters if dual-compat is pursued) and gates nothing that isn't already safe to ship unconditionally.
- Verification/regression phase last because research strongly suggests the pagination architecture is already correct — the risk is regression during Phases 1-4, not new-build risk.

### Research Flags

Needs research during planning:
- **Phase 2 (visibility):** needs live v3-server verification of album-scoped search behavior specifically (archived-but-in-album assets) — flagged as unresolved by STACK.md/PITFALLS.md, not just an implementation detail.
- **Phase 4 (version detection):** needs live-server verification against both v2.x and v3.x servers for `GET /server/version` behavior/absence, and confirmation of whether v2 servers tolerate unknown query params (`isShared`/`isOwned`/`visibility`) — determines whether capability-gating is even necessary.

Phases with standard, well-documented patterns (skip research-phase):
- **Phase 1 (error handling):** pattern is well-understood (JsonElement-based defensive parsing), confirmed via merged PRs.
- **Phase 3 (album listing params):** fully confirmed via live OpenAPI spec, purely additive.
- **Phase 5 (verification/cleanup):** standard regression-testing practice, no open unknowns.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Verified directly against the live Immich v3.0.1 OpenAPI spec, official migration guide, and merged GitHub PRs — not inferred or secondhand. |
| Features | HIGH | Grounded in direct inspection of this repository's actual source files, not assumptions from to3.md; server-side change claims inherited from to3.md but cross-checked against STACK.md's independent spec verification. |
| Architecture | HIGH | All findings verified by reading actual source files in full; to3.md's proposed structure explicitly checked against and found to already exist in most cases. |
| Pitfalls | MEDIUM-HIGH | Codebase-grounded findings are HIGH confidence; general Gson/Kotlin/NestJS behavioral claims are HIGH confidence from well-established library behavior but not independently re-verified against Immich's actual server source in this pass. |

**Overall confidence:** HIGH

### Gaps to Address

- **Album-scoped `visibility` behavior**: whether sending `visibility="timeline"` alongside `albumIds` incorrectly excludes archived-but-in-album assets is not yet empirically verified — flag for manual testing against a live v3 server in Phase 2, before finalizing the default value sent on album-scoped calls.
- **v2 server tolerance for new v3-oriented params**: whether a v2.x server ignores unknown query params like `isShared`/`isOwned`/`visibility` gracefully (vs. erroring) is assumed based on typical REST/query-param behavior but not independently confirmed against a live v2.x Immich server — needed to decide if Phase 4's capability-gating is even necessary, or if Phases 2-3's changes can simply ship unconditionally.
- **Non-validation error response shape** (404/401/generic 500 after "redundant `error`/`statusCode` fields removed"): confirmed via v3.0.0 release notes that the fields were removed, but the exact resulting JSON shape is not given verbatim in the source PR text — MEDIUM confidence; recommend keeping `error`/`statusCode` as nullable/optional in the Kotlin model regardless so parsing degrades gracefully either way.
- **`GET /server/version` availability on older/self-hosted/forked servers**: assumed present based on the v3.0.1 spec; not verified against a v2.x server, which by definition predates this endpoint — Phase 4 should treat call failure as expected-and-handled, not exceptional.

## Sources

### Primary (HIGH confidence)
- Immich OpenAPI spec (raw.githubusercontent.com/immich-app/immich/main/open-api/immich-openapi-specs.json, info.version: 3.0.1) — primary source for all schema/parameter/permission claims in STACK.md
- Immich v3.0.0 Migration Guide (immich.app/blog/v3-migration) — official
- Immich v3.0.0 Blog Release / GitHub Release v3.0.0 — official
- Merged PRs: #28139 (correlationId -> header), #28204 (structured validation errors), #29385 (search visibility default change), #26597 (Zod migration context)
- Direct inspection of this repository's source (all files read in full, 2026-07-03): `ApiService.kt`, `ApiClient.kt`, `ApiUtil.kt`, `Album.kt`, `Asset.kt`, `SearchRequest.kt`, `SearchResponse.kt`, `AlbumFragment.kt`, `AlbumDetailsFragment.kt`, `ScreenSaverService.kt`, `VerticalCardGridFragment.kt`, `GenericAssetFragment.kt`

### Secondary (MEDIUM confidence)
- General Gson/Kotlin data-class interop behavior (Gson bypasses Kotlin constructor null-checks via reflective field access) and OkHttp `Headers` case-insensitivity — well-established library behavior, not independently re-verified via docs in this pass
- NestJS/class-validator `message` string-vs-array error shape — common, well-documented NestJS behavior; Immich's specific serialization not independently re-verified against server source

### Tertiary (LOW confidence, needs validation)
- `to3.md` (repo root, pre-written prior analysis) — used throughout as the initial hypothesis and cross-checked against all sources above; confirmed accurate on most checkable claims, corrected on several (see "Corrected / Superseded to3.md Claims" above); its remaining unverified claims (e.g., exact non-validation error shape) inherit only MEDIUM/LOW confidence

---
*Research completed: 2026-07-03*
*Ready for roadmap: yes*
