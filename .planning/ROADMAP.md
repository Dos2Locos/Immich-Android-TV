# Roadmap: Immich-Android-TV v3 API Compatibility

## Overview

This is a wire-contract migration, not new feature work: the app must keep working end-to-end against Immich 3.0.0+ servers without crashing on new DTO shapes, and without silently regressing search-result correctness. The journey moves from a foundational DTO/error-handling safety net (Phase 1), through the one item that needs a genuine design decision — search visibility (Phase 2) — to a low-risk additive album-listing param change (Phase 3), and closes with live-server regression verification of screensaver/slideshow pagination plus test/doc cleanup (Phase 4). Each phase is independently verifiable against a live v3 server.

## Phases

**Phase Numbering:**

- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [x] **Phase 1: DTO Tolerance & Error-Handling Foundation** - App parses v3 Album/Asset/SearchResponse/error shapes without crashing or regressing existing error UX
- [x] **Phase 2: Search Visibility Correctness** - Recent/random/seasonal/album views return the same visibility scope as before v3, with no silent leaks of archived/trashed content (completed 2026-07-04)
- [x] **Phase 3: Album Listing Params** - `GET /albums` continues to return the same owned+shared set on v3 (completed 2026-07-04)
- [x] **Phase 4: Screensaver/Slideshow Regression Verification & Cleanup** - Screensaver and album slideshow are confirmed working and resilient against a live v3 server (completed 2026-07-04)

## Phase Details

### Phase 1: DTO Tolerance & Error-Handling Foundation

**Goal**: The app never crashes on v3-shaped Album/Asset/SearchResponse JSON or v3-shaped error responses, and existing error-handling behavior (403 detection, generic toast) is preserved
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: DTO-01, DTO-02, ERR-01, ERR-02
**Success Criteria** (what must be TRUE):

  1. App does not crash parsing a v3 album response that omits `owner`/`ownerId` (uses `albumUsers` instead)
  2. App does not crash parsing any v3-shaped `Asset`/`Album`/`SearchResponse` field the app actually reads, verified against real v3 JSON fixtures
  3. A 403 "required permission" error against a v3 server is still detected and surfaces the same user-facing message as before
  4. Error parsing never throws regardless of whether `message` is a string or an array in the v3 error response

**Plans**: 2/2 plans executed

Plans:

- [x] 01-01: DTO nullability audit and fixes for Album/Asset/SearchResponse against v3 shapes
- [x] 01-02: Error parser tolerance for v3 `{message, errors}` shape and string/array `message` variance

### Phase 2: Search Visibility Correctness

**Goal**: Every "normal browsing" search call explicitly controls visibility scope so v3's broader default doesn't leak archived/trashed content, while album-scoped search still returns all in-album assets
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: VIS-01, VIS-02
**Success Criteria** (what must be TRUE):

  1. Recent photos view excludes an archived test asset that is not inside any album
  2. Random, seasonal, and similar-time-period views likewise exclude archived/trashed test assets
  3. An album-scoped search for an album containing an archived test asset still returns that asset

**Plans**: 1/1 plans complete

Plans:

- [x] 02-01-PLAN.md

- [x] 02-01: Add explicit `visibility` param to SearchRequest, thread through recent/random/seasonal/similar/people call sites, verify album-scoped search is unaffected

### Phase 3: Album Listing Params

**Goal**: Album listing shows the same combined owned+shared set on v3 as it did before, using `isShared`/`isOwned` only if needed to preserve that behavior
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: ALB-01
**Success Criteria** (what must be TRUE):

  1. `GET /albums` against a live v3 server returns the same combined owned+shared album list the app showed before the migration
  2. If omitting `isShared`/`isOwned` already preserves that behavior, no unnecessary params are added; if it doesn't, the params are added and verified to restore it

**Plans**: 1 plan

Plans:

- [x] 03-01: Verify `GET /albums` behavior on v3, add `isShared`/`isOwned` params only if needed

### Phase 4: Screensaver/Slideshow Regression Verification & Cleanup

**Goal**: Screensaver and album detail/slideshow are confirmed to load and paginate correctly against a live v3 server, and a real API failure is distinguishable from a normal end-of-pagination in the screensaver's fallback path
**Mode:** mvp
**Depends on**: Phase 1, Phase 2, Phase 3
**Requirements**: SCR-01, SCR-02
**Success Criteria** (what must be TRUE):

  1. Screensaver runs against a v3 server with a large album without crashing, and correctly paginates through all assets
  2. Album detail/slideshow loads and paginates correctly against a v3 server with a large album
  3. A simulated API failure in the screensaver's asset-loading path is logged distinguishably from a normal "no more pages" empty result, instead of being silently swallowed by `getOrElse { emptyList() }`

**Plans**: 1 plan

Plans:

- [x] 04-01: Manual regression pass on screensaver + album detail pagination against live v3 server; add distinguishable error logging to `getOrElse` fallback paths

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. DTO Tolerance & Error-Handling Foundation | 2/2 | Complete | 2026-07-03 |
| 2. Search Visibility Correctness | 1/1 | Complete   | 2026-07-04 |
| 3. Album Listing Params | 1/1 | Complete | 2026-07-04 |
| 4. Screensaver/Slideshow Regression Verification & Cleanup | 1/1 | Complete | 2026-07-04 |
</content>
