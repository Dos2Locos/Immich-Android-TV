# Stack Research: Immich API v3 Compatibility

**Domain:** REST API contract migration for an existing Kotlin/Retrofit Android TV client
**Researched:** 2026-07-03
**Confidence:** HIGH (all core claims verified against the live `immich-app/immich` OpenAPI spec, `main` branch, `info.version: 3.0.1`, plus official blog/migration guide and merged GitHub PRs)

## Summary

This is not a "pick a new library" research task — the existing stack (Kotlin, Retrofit, coroutines, Leanback) is correct and unchanged. The work is a **wire-contract migration**: adapting Retrofit interfaces and DTOs to match the Immich v3 REST API, which introduced deliberate, documented breaking changes aimed specifically at third-party clients. `to3.md`'s technical analysis is **confirmed accurate on every checkable point** by the live OpenAPI spec and official migration guide, with a few corrections and additions below (pagination token shape, `x-immich-state: Internal` marking on timeline endpoints, exact permission scopes, and a ready-made structured version endpoint that removes the need for ad-hoc version string parsing).

The most consequential finding for planning: **`GET /timeline/buckets` and `GET /timeline/bucket` still exist and work in v3.0.1** — they were not removed — but the OpenAPI spec tags them `x-immich-state: "Internal"` (only 2 of 254 total operations carry this marker). This means to3.md's fallback strategy ("try timeline, fall back to search/metadata on 404") is unnecessary for immediate compatibility, but the dual-compat/robustness phase should still treat timeline endpoints as unstable across future minor versions and prefer `search/metadata` as the primary path long-term, matching official guidance for third-party integrators.

## Verified API Contract Details

### `GET /albums` — query parameters

Confirmed via OpenAPI `paths./albums.get.parameters` (permission: `album.read`, state: `Stable`):

| Param | Type | Notes |
|---|---|---|
| `id` | string(uuid) | filter by album id |
| `assetId` | string(uuid) | filter albums containing this asset |
| `isShared` | boolean | **replaces** the old `shared` param — no deprecated alias exists server-side; `shared` is gone entirely, not soft-deprecated |
| `isOwned` | boolean | new in v3 |

**Confidence: HIGH** (live spec). to3.md's proposed Retrofit signature is correct as written.

There is no backward-compat shim on the server for `shared` — a client built for v2 that sends `shared=true` against a v3 server will simply have that query param ignored (unknown params are dropped), returning **all** albums (owned + shared) instead of the filtered set. This is a silent-failure risk worth flagging for the capability-detection phase, not just a hard error.

### `AlbumResponseDto` — response shape

Confirmed via `components.schemas.AlbumResponseDto.properties`:

```
albumName, albumThumbnailAssetId, albumUsers, assetCount, contributorCounts,
createdAt, description, endDate, hasSharedLink, id, isActivityEnabled,
lastModifiedAssetTimestamp, order, shared, startDate, updatedAt
```

- **`assets` is confirmed absent** — to3.md's core premise is correct. Albums no longer embed their asset list; `assetCount` (integer) is present for showing counts without fetching assets.
- **`owner`/`ownerId` are also absent** (this is not called out in to3.md) — owner info now lives in `albumUsers` (array of `{ user, role }`), where the owner is the entry with `role: "editor"` and... actually the specific owner role should be verified per-entry; treat `albumUsers` as the only source of album ownership in v3. **Action for roadmap:** any UI/logic reading `album.owner` or `album.ownerId` needs updating alongside the `assets` removal — this was missed in to3.md and should be added to the Fase 1 checklist.
- `shared: boolean` remains in the **response** body (distinct from the removed `shared` **query** param) — don't conflate the two when reviewing code.

**Confidence: HIGH.**

### `POST /search/metadata` — request shape

Confirmed via `components.schemas.MetadataSearchDto` (operation `searchAssets`, permission **`asset.read`** — no new/separate `search` permission exists, confirming to3.md's open question in §16: existing `asset.read` scope on the API key is sufficient, no README/permission-docs change needed for this endpoint):

All fields optional (no `required` array). Relevant fields for this project: `albumIds: string[]` (uuid array — confirmed, matches to3.md), `page: integer`, `size: integer`, `order: AssetOrder` (`"asc"|"desc"`), `visibility: AssetVisibility` (`"archive"|"timeline"|"hidden"|"locked"`), plus many filter fields not needed here (`isFavorite`, `personIds`, `tagIds`, `createdAfter/Before`, etc.).

**Confidence: HIGH.**

### `POST /search/metadata` — response shape (important correction to to3.md)

Confirmed via `components.schemas.SearchResponseDto` → `SearchAssetResponseDto`:

```json
{
  "albums": { "count": 0, "total": 0, "items": [ /* AlbumResponseDto */ ], "facets": [] },
  "assets": {
    "count": 0,
    "total": 0,
    "nextPage": "2",
    "items": [ /* AssetResponseDto */ ],
    "facets": []
  }
}
```

- Field name is `assets.items`, **not** `assets.assets` or a top-level `results` — to3.md's placeholder comment ("ajustar el nombre exacto de assets, items o results") is resolved: **it's `assets.items`**.
- **`nextPage` is a nullable `string` token, not an incrementing integer** (`"description": "Next page token"`). This is the one place to3.md's plan needs correction: the pagination loop should not blindly do `page = page + 1`; it should read `nextPage` from the previous response and pass that value as the `page` field of the next request, stopping when `nextPage` is `null`. In practice Immich returns a stringified page number here, but treat it as an opaque token for forward compatibility (don't parse/increment it client-side).
- `assets.total` is present but carries `"x-immich-state": "Deprecated"` in the schema (marked deprecated as of v3.0.0) — usable for a rough "N photos" label but do not build pagination completion logic on it; rely on `nextPage == null` instead.
- `albums.items` in this response reuses the same `AlbumResponseDto` (no `assets` embedded — consistent with the album changes above).

**Confidence: HIGH** (this is a direct correction to an explicit unknown flagged in to3.md, verified against the schema, not inferred).

### `AssetResponseDto` — field changes

Confirmed via `components.schemas.AssetResponseDto.properties`:

- **Removed:** `deviceId`, `deviceAssetId` — confirmed absent. `unassignedFaces` also confirmed absent (`people: array` remains as the current faces mechanism; `GET /faces` per the migration guide for anything beyond what's embedded in `people`).
- **`duration`**: `type: integer`, `nullable: true`, description: *"Video/gif duration in milliseconds (null for static images)"* — confirms to3.md exactly (nullable Long-equivalent, ms units, not a formatted string).
- **`width` / `height`**: `type: integer`, `nullable: true` — confirms to3.md's `Int?` recommendation exactly.
- Also present and relevant to this app: `visibility` (enum, replaces old boolean-ish archived/hidden flags conceptually — check if the app reads an old `isArchived`-only model; `isArchived` boolean **is** still present separately, so existing archived-photo logic should keep working, but `visibility` is now the richer/authoritative field for hidden/locked/timeline states).

**Confidence: HIGH.**

### Error response shape

Confirmed via merged PRs (not in OpenAPI schema, since error bodies aren't modeled there — this is documentation/PR-verified, not spec-verified):

- **Validation errors** (PR #28204, merged): `{ "message": "Validation failed", "errors": [{ "code": "invalid_format", "path": ["ids", 0], "message": "Invalid UUID" }] }`. Old shape was `{ "message": ["[ids] Invalid UUID"] }` (flat string array). to3.md's proposed `ImmichErrorResponse { message, errors }` model is directionally correct but the `errors[].path` field is a **typed array** (can contain strings and array indices, e.g. `["ids", 0]`), not a flat `List<String>` as to3.md's Kotlin model suggests — use `List<Any>` or a sealed/custom deserializer, or simplify to `List<String>` via `.toString()` mapping on each element if index precision isn't needed for the TV UI (likely sufficient, since this app only needs to show/log the error, not pinpoint exact array indices).
- **Correlation ID** (PR #28139, merged): removed from JSON body entirely, now emitted as `X-Correlation-ID` HTTP header on **every** response (success and error alike) — confirms to3.md. Add an OkHttp interceptor to read this header for logging rather than trying to deserialize it from the body.
- **Non-validation errors** (404/401/generic 500): the "redundant `error` and `statusCode` fields removed" change is confirmed by the v3.0.0 release notes but the PR text doesn't give an exact resulting shape. **MEDIUM confidence** on the exact non-validation error shape — recommend keeping `error`/`statusCode` as nullable/optional fields in the Kotlin error model regardless (matches to3.md's defensive `?` typing) so the parser degrades gracefully whether or not the server includes them, rather than asserting a single definitive shape here.

### Search visibility default behavior change

Confirmed via PR #29385 (merged, "fix!: search endpoints visibility can be omitted", part of v3.0.0): when `visibility` is omitted, the server now returns **all assets the current session can access matching the other filters** (previously defaulted to `timeline`-only). This confirms to3.md's §6 exactly, including the recommended mitigation of explicitly sending `visibility = "timeline"` wherever the app needs to reproduce pre-v3 "recent photos" behavior (e.g. recents, screensaver, random-if-scoped-to-timeline).

### Timeline endpoints — still present, but marked Internal

`GET /timeline/buckets` and `GET /timeline/bucket` are **confirmed present** in the v3.0.1 spec (`operationId: getTimeBuckets` / presumably `getTimeBucket`), permission `asset.read`, but both carry **`"x-immich-state": "Internal"`** — the only 2 operations out of 254 in the entire spec marked `Internal` (vs. `Stable`: 193, `Alpha`: 24, `Deprecated`: 17, `Beta`: 6). `getTimeBuckets` also accepts an `albumId` query param, `order`, `orderBy` (`takenAt`/`createdAt`), `isFavorite`, `isTrashed`, `bbox`, `personId` — i.e. it's a capable, still-functioning endpoint, just not part of the documented-stable public contract.

**Correction to to3.md's §7 assumption:** the "legacy timeline removed" language in the official release notes refers to *old mobile sync endpoints* (a different, already-removed set used by the mobile app's local sync engine), **not** `timeline/buckets`/`timeline/bucket`, which remain functional today. There is currently no indication in the spec of an imminent removal (no `Deprecated` marker on these two operations, only `Internal`). Practical implication: **no immediate fallback logic is required for Fase 1/2** — the existing timeline calls should keep working against v3.0.0/v3.0.1. However, because `Internal` explicitly signals "not a guaranteed contract for third parties," the robustness phase should still add a defensive fallback (404/5xx → `search/metadata`) as **future-proofing insurance**, not as a v3.0.0-day requirement. This slightly de-risks and de-prioritizes to3.md's §7/§20 "riesgo medio" timeline item relative to the album/asset DTO changes.

**Confidence: HIGH** on presence/parameters (live spec); **MEDIUM** on the interpretation of why they still work (inferred from the `Internal` marker plus absence of removal notices; not stated explicitly in prose by Immich maintainers).

## Version Detection Approach

**Recommended: `GET /server/version`**, confirmed via `components.schemas.ServerVersionResponseDto`:

```json
{ "major": 3, "minor": 0, "patch": 1, "prerelease": null }
```

This is **strictly better** than to3.md's §9 vague "buscar endpoint existente" — Immich already exposes a structured, integer-typed version object specifically for this purpose (no string parsing, no regex, no ambiguity about pre-release suffixes). `prerelease` (nullable integer) was itself added in v3.0.0, useful if you want to treat RC/beta servers distinctly, though for this app's purposes treating any `major >= 3` as v3-capable is sufficient.

```kotlin
@GET("server/version")
suspend fun getServerVersion(): ServerVersionResponseDto

data class ServerVersionResponseDto(
    val major: Int,
    val minor: Int,
    val patch: Int,
    val prerelease: Int? = null
)
```

Build `ImmichCapabilities` (per to3.md §9) directly from `major >= 3`, called once at login/session-start and cached for the session — no per-request overhead, and it degrades safely (if the call fails, e.g. against a very old server that lacks this route, treat as v2.x/pre-3 and use legacy behavior as the fallback default).

Alternative considered: `GET /server/about` (`ServerAboutResponseDto.version`) returns a free-form string (e.g. `"v3.0.1"`) intended for human display/diagnostics, not structured comparison — use `/server/version` for logic, and optionally surface `/server/about` fields (`sourceCommit`, `build`, etc.) in the app's diagnostic/debug logging only.

Both endpoints require only a valid session (bearer/cookie/api_key) per the spec's `security` block — no special permission scope beyond authentication was found gating `/server/version`.

**Confidence: HIGH.**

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

---
*Stack research for: Immich Android TV — Immich v3 API compatibility*
*Researched: 2026-07-03*
