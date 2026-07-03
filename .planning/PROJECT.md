# Immich-Android-TV — Immich 3.0.0 compatibility

## What This Is

Immich-Android-TV (`giejay/Immich-Android-TV`) is an Android TV client for the Immich self-hosted photo/video server, built with Kotlin, Leanback, and Retrofit. It shows albums, timelines, recent/random/seasonal photos, people, and screensaver slideshows by talking directly to the Immich REST API. This project adapts the app to work correctly against Immich `v3.0.0+` servers, whose API introduces several breaking changes, while keeping reasonable compatibility with `v2.x` installs where feasible.

## Core Value

The app must keep working end-to-end (login, browse albums, view/play assets, slideshow, screensaver) against an Immich 3.0.0+ server without crashing on the new DTO shapes or removed endpoints/fields.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] App compiles and runs against Immich 3.0.0+ servers
- [ ] `GET /albums` uses `isShared`/`isOwned` instead of the removed `shared` param
- [ ] Album asset loading uses `POST /search/metadata` (with pagination) instead of the removed `AlbumResponseDto.assets`
- [ ] `AssetResponseDto` parsing tolerates v3 shape: no `deviceId`/`deviceAssetId`/`unassignedFaces`, `duration` as nullable `Long` (ms), `width`/`height` as `Int`
- [ ] Search calls (recent, random, seasonal, people, albums) send explicit `visibility` where needed to preserve prior behavior
- [ ] Error parsing supports the v3 error shape (`message`/`errors` object) and reads `X-Correlation-ID` from headers
- [ ] Timeline screens fall back to `search/metadata` if legacy `timeline/buckets`/`timeline/bucket` endpoints are removed/unsupported
- [ ] Album-based screensaver is resilient to API failures (fallback to recent/random, cached last-good batch)
- [ ] Album asset pagination implemented (no loading entire large albums at once)
- [ ] Server version/capabilities detection layer for dual v2/v3 compatibility
- [ ] Unit tests cover v3 DTO parsing, query param construction, and error parsing
- [ ] README documents Immich 3.0.0 compatibility and any updated API key permissions

### Out of Scope

- Full Immich 2.x feature parity beyond what dual-compat requires — v2 support is best-effort, not a target platform
- New user-facing features unrelated to the v3 migration — this project is a compatibility adaptation, not a feature milestone
- Non-album screensaver sources beyond recent/random fallback — deeper screensaver redesign is deferred

## Context

- Source plan: `to3.md` (repo root) — a detailed, pre-written migration plan authored outside this session; treated as the canonical technical reference for this project. All phases, DTOs, endpoint signatures, and priority order below are derived from it.
- Stack: Kotlin, Android TV / Leanback, Retrofit-based `ApiService`, Glide-based media loading, coroutines.
- Immich 3.0.0 breaking changes relevant here (from official migration guidance, as summarized in to3.md):
  - `GET /albums`: `shared` → `isShared`, new `isOwned`
  - `AlbumResponseDto.assets` removed — use `POST /search/metadata` with `albumIds`
  - `AssetResponseDto`: removes `deviceId`, `deviceAssetId`, `unassignedFaces`; `duration` becomes nullable numeric ms; `width`/`height` become integers
  - `POST /search/*` default visibility behavior changed — omitting `visibility` now searches broader scope than before (previously defaulted to `timeline`)
  - Validation error format changed to `{message, errors}` object; `correlationId` moved to `X-Correlation-ID` header
  - Legacy mobile timeline endpoints may be removed
- README currently lists album loading, in-album photo viewing, recent/random/seasonal photos, and slideshow as already-implemented features — these are the areas most exposed to the breaking changes.
- API key permissions currently documented: `album.read`, `asset.read`, `asset.view`, `asset.download`, `timeline.read`, `person.read`, `partner.read` — need revalidation against `search/metadata` requirements.

## Constraints

- **Compatibility**: Must not hard-break on Immich 2.x if dual-compat is pursued (see Key Decisions) — Immich-Android-TV has existing users on 2.x.
- **Tech stack**: Stay within existing Kotlin/Retrofit/Leanback architecture — no framework changes.
- **Screensaver reliability**: Screensaver runs unattended; API/parsing failures there must degrade gracefully, not crash.
- **Pagination**: Any replacement for `album.assets` must paginate — large albums can no longer be loaded in one embedded response.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Follow to3.md as the canonical technical plan (DTOs, endpoints, phase order) rather than re-deriving from scratch | Plan was already researched and detailed by the user ahead of this session | — Pending |
| Pursue dual v2/v3 compatibility (to3.md Option B) via an `ImmichCapabilities`/version-detection layer, rather than a v3-only branch | Preserves existing v2.x users and is more upstream-PR friendly, per to3.md tradeoff analysis | — Pending |
| Replace `album.assets` with paginated `POST /search/metadata` calls | Field is removed server-side in v3; this is the officially recommended replacement | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-07-03 after initialization*
