# Requirements: Immich-Android-TV v3 compatibility

**Defined:** 2026-07-03
**Core Value:** The app must keep working end-to-end (login, browse albums, view/play assets, slideshow, screensaver) against an Immich 3.0.0+ server without crashing on the new DTO shapes or removed endpoints/fields.

Scope note: research (`.planning/research/SUMMARY.md`) found the original `to3.md` plan significantly overestimated the work — several assumed risks (asset `duration`/`width`/`height`/`deviceId`, `album.assets` removal) are non-issues in this codebase because the current architecture already paginates via `search/metadata`. Requirements below reflect the verified, corrected scope, not to3.md's original estimate.

## v1 Requirements

### DTO & Error Foundation

- [x] **DTO-01**: App does not crash when `AlbumResponseDto` no longer includes `owner`/`ownerId` (replaced by `albumUsers`) on a v3 server
- [x] **DTO-02**: `Asset`/`Album`/`SearchResponse` parsing tolerates the v3 response shape without throwing (defensive nullability audit on any fields the app actually reads)
- [x] **ERR-01**: Existing error handling (403 "required permission" detection, generic error toast) continues to work against Immich v3's `{message, errors}` error shape without regressing current behavior
- [x] **ERR-02**: Error parser never throws while parsing an error response, even when `message` is a string in one case and an array in another (NestJS/Zod-style variance)

### Search Visibility

- [x] **VIS-01**: Recent, random, seasonal, and similar-time-period views return only non-archived/non-trashed assets, matching pre-v3 default behavior (explicit `visibility` param sent, not relying on server default)
- [x] **VIS-02**: Album-scoped searches (`albumIds` present) still return all assets that belong to the album, including any that are archived within that album (the `visibility` fix must not accidentally exclude in-album assets)

### Album Listing

- [x] **ALB-01**: `GET /albums` continues to return the same combined owned+shared album set as before v3, verified against a live v3 server (add `isShared`/`isOwned` params only if omitting them changes results)

### Screensaver & Slideshow Resilience

- [x] **SCR-01**: Screensaver and album detail/slideshow load and paginate correctly against a v3 server with a large album (verification of existing pagination architecture, not new pagination code)
- [x] **SCR-02**: Screensaver distinguishes a real API failure from "no more pages" in its `getOrElse { emptyList() }` fallback path, at minimum via logging, so a v3 breakage doesn't silently look like a normally-empty album

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Robustness

- **ROB-01**: Structured `ImmichErrorResponse`/`ImmichValidationError` model (JsonElement-based `message`/`path`) with `X-Correlation-ID` header logged for diagnostics
- **ROB-02**: Unit test fixtures for v3-shaped and v2-shaped DTO parsing, `SearchRequest` query construction, and error parsing
- **ROB-03**: `isShared`/`isOwned` fields added to the `Album` model as groundwork (unused by UI)
- **ROB-04**: `ImmichVersion`/`ImmichCapabilities` layer built from `GET /server/version`, only if dual v2/v3 compatibility is pursued as an explicit goal
- **ROB-05**: Timeline-endpoint fallback to `search/metadata` as insurance (legacy `timeline/buckets`/`timeline/bucket` are confirmed still functional in v3.0.1 and unused by this app today — precautionary only)

## Out of Scope

| Feature | Reason |
|---------|--------|
| Asset `duration`/`width`/`height`/`deviceId` DTO migration | These fields don't exist anywhere in the current `Asset` model or UI — nothing to change |
| Replacing `album.assets` with `search/metadata` | Already the app's existing architecture for album detail and screensaver — not a to-do |
| "My Albums" vs "Shared Albums" UI split | Product/UX decision unrelated to fixing v3 breakage; `isShared`/`isOwned` becoming available doesn't obligate building this now |
| Video duration display | No `duration` field is read or shown anywhere today; v3 exposing it isn't a reason to add new UI |
| Deeper screensaver UX redesign (new sources, transitions, richer error UI) | PROJECT.md explicitly scopes screensaver work to resilience only |
| Full `ImmichRepository`/`AlbumRepository`/`AssetRepository` folder restructure | Larger than required for compatibility; `ApiClient` already serves as the repository layer — defer to a future refactor milestone |
| Places/tags view, album/asset search | Pre-existing README backlog items, unrelated to the v3 API migration |
| Full Immich 2.x feature parity | v2 support is best-effort only, not a target platform for this milestone |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| DTO-01 | Phase 1 | Complete |
| DTO-02 | Phase 1 | Complete |
| ERR-01 | Phase 1 | Complete |
| ERR-02 | Phase 1 | Complete |
| VIS-01 | Phase 2 | Complete |
| VIS-02 | Phase 2 | Complete |
| ALB-01 | Phase 3 | Complete |
| SCR-01 | Phase 4 | Complete |
| SCR-02 | Phase 4 | Complete |

**Coverage:**

- v1 requirements: 9 total
- Mapped to phases: 9
- Unmapped: 0 ✓

---
*Requirements defined: 2026-07-03*
*Last updated: 2026-07-03 after initial definition*
