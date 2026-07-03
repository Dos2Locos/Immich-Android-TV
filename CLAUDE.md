<!-- GSD:project-start source:PROJECT.md -->
## Project

**Immich-Android-TV — Immich 3.0.0 compatibility**

Immich-Android-TV (`giejay/Immich-Android-TV`) is an Android TV client for the Immich self-hosted photo/video server, built with Kotlin, Leanback, and Retrofit. It shows albums, timelines, recent/random/seasonal photos, people, and screensaver slideshows by talking directly to the Immich REST API. This project adapts the app to work correctly against Immich `v3.0.0+` servers, whose API introduces several breaking changes, while keeping reasonable compatibility with `v2.x` installs where feasible.

**Core Value:** The app must keep working end-to-end (login, browse albums, view/play assets, slideshow, screensaver) against an Immich 3.0.0+ server without crashing on the new DTO shapes or removed endpoints/fields.

### Constraints

- **Compatibility**: Must not hard-break on Immich 2.x if dual-compat is pursued (see Key Decisions) — Immich-Android-TV has existing users on 2.x.
- **Tech stack**: Stay within existing Kotlin/Retrofit/Leanback architecture — no framework changes.
- **Screensaver reliability**: Screensaver runs unattended; API/parsing failures there must degrade gracefully, not crash.
- **Pagination**: Any replacement for `album.assets` must paginate — large albums can no longer be loaded in one embedded response.
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## Summary
## Verified API Contract Details
### `GET /albums` — query parameters
| Param | Type | Notes |
|---|---|---|
| `id` | string(uuid) | filter by album id |
| `assetId` | string(uuid) | filter albums containing this asset |
| `isShared` | boolean | **replaces** the old `shared` param — no deprecated alias exists server-side; `shared` is gone entirely, not soft-deprecated |
| `isOwned` | boolean | new in v3 |
### `AlbumResponseDto` — response shape
- **`assets` is confirmed absent** — to3.md's core premise is correct. Albums no longer embed their asset list; `assetCount` (integer) is present for showing counts without fetching assets.
- **`owner`/`ownerId` are also absent** (this is not called out in to3.md) — owner info now lives in `albumUsers` (array of `{ user, role }`), where the owner is the entry with `role: "editor"` and... actually the specific owner role should be verified per-entry; treat `albumUsers` as the only source of album ownership in v3. **Action for roadmap:** any UI/logic reading `album.owner` or `album.ownerId` needs updating alongside the `assets` removal — this was missed in to3.md and should be added to the Fase 1 checklist.
- `shared: boolean` remains in the **response** body (distinct from the removed `shared` **query** param) — don't conflate the two when reviewing code.
### `POST /search/metadata` — request shape
### `POST /search/metadata` — response shape (important correction to to3.md)
- Field name is `assets.items`, **not** `assets.assets` or a top-level `results` — to3.md's placeholder comment ("ajustar el nombre exacto de assets, items o results") is resolved: **it's `assets.items`**.
- **`nextPage` is a nullable `string` token, not an incrementing integer** (`"description": "Next page token"`). This is the one place to3.md's plan needs correction: the pagination loop should not blindly do `page = page + 1`; it should read `nextPage` from the previous response and pass that value as the `page` field of the next request, stopping when `nextPage` is `null`. In practice Immich returns a stringified page number here, but treat it as an opaque token for forward compatibility (don't parse/increment it client-side).
- `assets.total` is present but carries `"x-immich-state": "Deprecated"` in the schema (marked deprecated as of v3.0.0) — usable for a rough "N photos" label but do not build pagination completion logic on it; rely on `nextPage == null` instead.
- `albums.items` in this response reuses the same `AlbumResponseDto` (no `assets` embedded — consistent with the album changes above).
### `AssetResponseDto` — field changes
- **Removed:** `deviceId`, `deviceAssetId` — confirmed absent. `unassignedFaces` also confirmed absent (`people: array` remains as the current faces mechanism; `GET /faces` per the migration guide for anything beyond what's embedded in `people`).
- **`duration`**: `type: integer`, `nullable: true`, description: *"Video/gif duration in milliseconds (null for static images)"* — confirms to3.md exactly (nullable Long-equivalent, ms units, not a formatted string).
- **`width` / `height`**: `type: integer`, `nullable: true` — confirms to3.md's `Int?` recommendation exactly.
- Also present and relevant to this app: `visibility` (enum, replaces old boolean-ish archived/hidden flags conceptually — check if the app reads an old `isArchived`-only model; `isArchived` boolean **is** still present separately, so existing archived-photo logic should keep working, but `visibility` is now the richer/authoritative field for hidden/locked/timeline states).
### Error response shape
- **Validation errors** (PR #28204, merged): `{ "message": "Validation failed", "errors": [{ "code": "invalid_format", "path": ["ids", 0], "message": "Invalid UUID" }] }`. Old shape was `{ "message": ["[ids] Invalid UUID"] }` (flat string array). to3.md's proposed `ImmichErrorResponse { message, errors }` model is directionally correct but the `errors[].path` field is a **typed array** (can contain strings and array indices, e.g. `["ids", 0]`), not a flat `List<String>` as to3.md's Kotlin model suggests — use `List<Any>` or a sealed/custom deserializer, or simplify to `List<String>` via `.toString()` mapping on each element if index precision isn't needed for the TV UI (likely sufficient, since this app only needs to show/log the error, not pinpoint exact array indices).
- **Correlation ID** (PR #28139, merged): removed from JSON body entirely, now emitted as `X-Correlation-ID` HTTP header on **every** response (success and error alike) — confirms to3.md. Add an OkHttp interceptor to read this header for logging rather than trying to deserialize it from the body.
- **Non-validation errors** (404/401/generic 500): the "redundant `error` and `statusCode` fields removed" change is confirmed by the v3.0.0 release notes but the PR text doesn't give an exact resulting shape. **MEDIUM confidence** on the exact non-validation error shape — recommend keeping `error`/`statusCode` as nullable/optional fields in the Kotlin error model regardless (matches to3.md's defensive `?` typing) so the parser degrades gracefully whether or not the server includes them, rather than asserting a single definitive shape here.
### Search visibility default behavior change
### Timeline endpoints — still present, but marked Internal
## Version Detection Approach
## Alternatives Considered
| Recommended | Alternative | When to Use Alternative |
|---|---|---|
| `GET /server/version` (structured major/minor/patch) for capability gating | Parsing `/server/about`'s `version` string (e.g. `"v3.0.1"`) with regex | Never for logic — only if you need the raw display string for UI/logs alongside the structured check |
| Capability object built once per session from a single version call | Per-endpoint runtime probing (try v3 shape, catch failure, retry v2 shape) | Only if a future server intentionally returns ambiguous/inconsistent version info (not currently the case) — probing adds request overhead and complicates error handling for the screensaver's unattended-reliability requirement |
| Treat `timeline/buckets`/`timeline/bucket` as currently-working, add fallback only in Fase 2 | Immediately porting all timeline usage to `search/metadata` in Fase 1 | If the roadmap prefers a v3-only branch (to3.md's "Option A") rather than dual-compat — in that case front-loading the search/metadata port everywhere is simpler and this OpenAPI nuance becomes less relevant |
## What NOT to Do
| Avoid | Why | Use Instead |
|---|---|---|
| Assuming `shared` query param on `/albums` degrades gracefully to old behavior against v3 | It's silently dropped (unknown param), returning unfiltered album lists rather than erroring — a silent-failure bug, not a hard crash, so it's easy to miss in testing | Explicit capability check before choosing `isShared`/`isOwned` vs. legacy `shared` |
| Building pagination on `assets.total` from `search/metadata` | Marked `x-immich-state: "Deprecated"` in the schema itself as of v3.0.0 | Loop until `assets.nextPage == null`; use `total` only for a cosmetic "showing X of ~Y" label if desired |
| Parsing/incrementing `nextPage` as an integer | It's typed and documented as an opaque nullable **string** token in the schema, even though it currently contains a stringified page number | Pass the raw `nextPage` value straight into the next request's `page` field; treat as opaque |
| Modeling validation error `path` as `List<String>` | Zod's `path` array can contain mixed string/number entries (e.g. field name + array index) | Use `List<Any>`/`List<JsonElement>`, or map each element via `.toString()` if only display/logging fidelity is needed |
| Adding a fallback to `search/metadata` as a Fase 1 blocker for timeline screens | Timeline endpoints are confirmed still functional in v3.0.1; premature investment here delays the higher-risk album/asset DTO work | Sequence timeline fallback into Fase 2 (robustness), per to3.md's own phase split, now with confirmed lower urgency |
## Sources
- **OpenAPI spec** (`raw.githubusercontent.com/immich-app/immich/main/open-api/immich-openapi-specs.json`, `info.version: 3.0.1`) — HIGH confidence, primary source for all schema/parameter/permission claims above (fetched and parsed directly, not summarized secondhand).
- [Immich v3.0.0 Migration Guide](https://immich.app/blog/v3-migration) — official, HIGH confidence — confirms albums param rename, `assets`/`owner` removal, AssetResponseDto changes, error format change, search visibility default change.
- [Immich v3.0.0 Blog Release](https://immich.app/blog/v3.0.0-release) and [GitHub Release v3.0.0](https://github.com/immich-app/immich/releases/tag/v3.0.0) — official, HIGH confidence — corroborate breaking-changes list, confirm "third-party tools" framing.
- [PR #28139 — move correlationId to X-Correlation-ID header](https://github.com/immich-app/immich/pull/28139) — merged, HIGH confidence.
- [PR #28204 — structured Zod validation error responses](https://github.com/immich-app/immich/pull/28204) — merged, HIGH confidence — exact before/after JSON shapes.
- [PR #29385 — search endpoints visibility can be omitted](https://github.com/immich-app/immich/pull/29385) — merged, HIGH confidence — exact new default behavior.
- [PR #26597 — migrate class-validator to Zod](https://github.com/immich-app/immich/pull/26597) — merged, context for error format change.
- `to3.md` (project-provided prior analysis) — used as hypothesis, cross-checked against all sources above; confirmed accurate on every checkable claim except the two corrections called out (pagination `nextPage` token shape, and the "Internal but still functional" nuance on timeline endpoints).
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
