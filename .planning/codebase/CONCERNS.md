# Codebase Concerns

**Analysis Date:** 2026-07-03

## Tech Debt

**Pagination token treated as an integer page counter, not the opaque token the v3 API defines:**
- Issue: `SearchAssetResponseDto.nextPage` is documented by Immich's OpenAPI spec as a nullable opaque **string** token (currently a stringified integer, but not guaranteed to stay that way). The client ignores this value entirely and instead does `currentPage++` / increments a local `Int` counter to drive the next request's `page` field.
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt:70-77` (`listAssetsFromAlbum`), `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt:152-181` (`loadNextBuckets`, uses `albumPages[albumId] + 1`), `app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchRequest.kt` (`page: Int`)
- Impact: Works today only because the server happens to encode the token as a plain incrementing integer string. If Immich changes the token encoding (e.g., cursor-based pagination) in a later 3.x release, pagination silently breaks — most visibly in the screensaver (`ScreenSaverService`) and large-album browsing (`AlbumDetailsFragment` via `listAssets`), which must run unattended and degrade gracefully per project constraints.
- Fix approach: Change `SearchRequest.page` to accept the raw token as a `String?` and thread `searchResponse.assets.nextPage` straight through instead of re-deriving a page number. `SearchAssetResponseDto.total` should not be relied on for completion logic (it's marked deprecated in the v3 schema) — current code already only uses `nextPage == null` as the loop-exit condition, which is correct; only the *value passed forward* is wrong.

**No server version/capability detection despite the app straddling Immich 2.x and 3.x API shapes:**
- Issue: There is no call to `GET /server/version` or `/server/about`, and no capability object gating v2 vs v3 behavior anywhere in `app/src/main`.
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt`, `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt`
- Impact: The app currently works by tolerating missing v3 fields (nullable DTOs) rather than adapting behavior per server version. This is fine for the "dual-compat via tolerant parsing" approach but means there's no way to warn users on old/incompatible servers, and no seam for phase 2+ work that needs to branch on version (e.g., a future `isShared`/`isOwned` filter, or a `search/metadata` fallback for timeline).
- Fix approach: Introduce a lightweight version-check call cached per session, exposing a capability object, as previously scoped in project research (`CLAUDE.md` "Version Detection Approach" section).

**Dead/unused `Bucket` and `BucketResponse` models:**
- Issue: `Bucket` and `BucketResponse` are defined and imported into `ApiService.kt`, but no `@GET`/`@POST` endpoint in `ApiService` returns them, and no caller references timeline bucket endpoints (`timeline/buckets`, `timeline/bucket`).
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/model/Bucket.kt`, `app/src/main/java/nl/giejay/android/tv/immich/api/model/BucketResponse.kt`, `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt:6-7`
- Impact: Confusing dead code; a future contributor may assume timeline bucket support exists in the client when it does not. Screensaver's `loadNextBuckets()` function name in `ScreenSaverService.kt:152` is also misleading — it does not call any bucket endpoint, it paginates `search/metadata` per album.
- Fix approach: Either remove the unused models/imports, or (if timeline endpoints are planned per the phase-2 roadmap) wire them up and rename `loadNextBuckets` to something accurate like `loadNextAlbumPage`.

**View/folder endpoints (`getUniquePaths`, `getAssetsForPath`) are unaudited against v3:**
- Issue: `FolderFragment` and `ApiClient.listFolders()` / `listAssetsForFolder()` depend on `GET /view/folder/unique-paths` and `GET /view/folder`, which were not covered by the v3 API contract audit documented in `CLAUDE.md`/`to3.md`.
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt:26-30`, `app/src/main/java/nl/giejay/android/tv/immich/assets/FolderFragment.kt`
- Impact: Unknown whether these endpoints changed shape or were marked internal/deprecated in 3.0.0+; if the response shape changed, folder browsing would fail with no specific handling beyond the generic error path in `ApiUtil.executeAPICall`.
- Fix approach: Add these endpoints to the DTO/contract audit scope for a future phase; add regression tests analogous to `DtoV3CompatibilityTest.kt`.

**`ImmichErrorResponse.errors[].path` typed as `List<JsonElement>` rather than a documented mixed-type model:**
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/model/ImmichErrorResponse.kt`
- Impact: Low — `path` is not currently displayed to the user (only `message` is surfaced via `toDisplayMessage`), so this is intentionally permissive rather than broken, but it is undocumented at the type level why `JsonElement` was chosen over a stricter sealed type.
- Fix approach: A code comment noting "path can mix string field names and integer array indices per Zod's error shape" would prevent a future refactor from "fixing" this to `List<String>` and breaking parsing.

## Known Bugs

**None confirmed via static review beyond the pagination-token issue above** (already fixed for the specific 403 double-read bug in `ApiUtil.executeAPICall` per commit `401850d` — `res.errorBody()?.string()` is read exactly once now, at line `ApiUtil.kt:64`, and reused for both the "all" permission check and structured-error fallback).

## Security Considerations

**"Disable SSL verification" option installs a trust-all TrustManager with no scoping:**
- Risk: `UnsafeOkHttpClient.unsafeOkHttpClient()` disables certificate and hostname validation entirely for the whole `OkHttpClient` when the user toggles `disableSslVerification` in settings. This is a deliberate user-facing feature (for self-signed Immich servers on local networks), but there is no visible UI warning string audited here, and the same client instance is also used for the `debugMode` request/response logging interceptor.
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/util/UnsafeOkHttpClient.kt`, `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClientFactory.kt:11-13`
- Current mitigation: Opt-in only (`disableSslVerification: Boolean` in `ApiClientConfig`, presumably a settings toggle).
- Recommendations: Confirm the settings UI clearly warns this disables MITM protection; consider restricting it to explicitly-flagged "local network" hosts rather than a global toggle if not already scoped that way.

**API key is logged in debug mode:**
- Risk: `ResponseLoggingInterceptor` is attached whenever `debugMode` is true; combined with the `x-api-key` header interceptor, full request/response logs (including the API key header) may be written to Logcat.
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClientFactory.kt:16-18`, `app/src/main/java/nl/giejay/android/tv/immich/api/interceptor/ResponseLoggingInterceptor.kt` (not yet audited in detail)
- Current mitigation: Debug mode is presumably opt-in.
- Recommendations: Audit `ResponseLoggingInterceptor` to confirm it redacts the `x-api-key` header before logging; this was not verified in this pass.

## Performance Bottlenecks

**`listAssets` with an active "exclude assets in album" preference triggers a full extra album fetch per call:**
- Problem: Every call to `ApiClient.listAssets` that has `EXCLUDE_ASSETS_IN_ALBUM` configured re-fetches *all* assets in the excluded album(s) via `listAssetsFromAlbum` (paginating in full, 100 at a time) just to build an exclusion `Set<String>`, then filters the current page against it.
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt:129-140`
- Cause: No caching of the excluded-album asset ID set across calls; for the screensaver (`loadNextBuckets`, called repeatedly during a long-running slideshow) and for `recentAssets`/`similarAssets` (which themselves call `listAssets` per-year in a loop for `similarAssets`), this multiplies into many redundant full-album fetches per session.
- Improvement path: Cache excluded-album asset IDs with a TTL or invalidate-on-settings-change strategy instead of re-fetching on every `listAssets` call.

**`similarAssets` fans out N sequential-ish `listAssets` calls (one per year back), each with its own excluded-album refetch (see above), compounding the cost:**
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt:91-104`
- Improvement path: Fix the excluded-album caching first; this bottleneck is a multiplier on it, not independent.

## Fragile Areas

**Version-shape tolerance in DTOs relies entirely on Gson's default lenient/nullable behavior with no schema-level contract test beyond `DtoV3CompatibilityTest.kt`:**
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/model/Asset.kt`, `Album.kt`, `AlbumDetails.kt`, `SearchResponse.kt`
- Why fragile: Every field is a plain non-defaulted `val`; Gson silently assigns `null` for missing JSON fields on nullable types but will throw if a `non-null val` (e.g., `Album.albumName: String`, `Asset.id: String`) is missing from the response. There is no defensive `?: ""`/default handling — if Immich renames or drops a currently-non-nullable field in a future release, this becomes a hard crash on every screen touching that DTO (including the screensaver, which per project constraints must degrade gracefully rather than crash).
- Safe modification: When adding new DTO fields for future Immich versions, default to nullable unless a field is provably guaranteed present across both 2.x and 3.x; extend `DtoV3CompatibilityTest.kt` for every new/changed field.
- Test coverage: `DtoV3CompatibilityTest.kt` (123 lines) covers `Album`, `Asset`, `SearchAssetResponseDto`, `SearchResponse` for the specific v3 removals already identified (owner, deviceAssetId, total). It does not cover `AlbumDetails`, `PeopleResponse`, `Person`, `Bucket`/`BucketResponse`, or the folder-view response shapes.

**`ApiUtil.executeAPICall`'s error handling is a single large `when` on HTTP status with only `expectedStatus`, `403`, and a catch-all branch:**
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt:52-78`
- Why fragile: Any non-200/403 status (401, 404, 422, 500, etc.) falls into the generic `"Invalid status code from API: $code..."` branch with no structured-error parsing, even though `ImmichErrorResponse`/`parseErrorBodySafely` already exist and are only wired up for the 403 case. A v3 validation error (400, per PR #28204's Zod-based shape) returned from e.g. a malformed search request would show a generic unhelpful message instead of the structured `errors[].message` detail this same file already knows how to parse.
- Safe modification: Extend the catch-all branch to also attempt `parseErrorBodySafely` + `toDisplayMessage` before falling back to raw status code text.
- Test coverage: `ApiUtilTest.kt` (53 lines) and `ImmichErrorResponseTest.kt` (48 lines) exist but scope not fully audited for non-403 codes in this pass — likely a gap given the 403-only wiring in source.

**`mediaslider` module's `TouchImageView.kt` (1541 lines) and `MediaSliderView.kt` (496 lines) are large, low-level, gesture/rendering-heavy classes:**
- Files: `mediaslider/mediaslider/src/main/kotlin/nl/giejay/mediaslider/view/TouchImageView.kt`, `mediaslider/mediaslider/src/main/kotlin/nl/giejay/mediaslider/view/MediaSliderView.kt`
- Why fragile: Not touched by the v3 API migration work but by far the largest and most complex files in the codebase (touch/zoom/pan matrix math, ExoPlayer view lifecycle). No unit tests found for this module (`find` for `*.test.*`/`*Test.kt` under `mediaslider/` returned nothing in this pass). High risk if screensaver/slider behavior needs to change alongside API changes (e.g., asset URL shape changes).
- Safe modification: Treat as out-of-scope for the current Immich-3.0.0-compat milestone unless a specific bug surfaces there; avoid opportunistic refactors without added test coverage first.

## Scaling Limits

**In-memory unbounded asset accumulation for full-album loads:**
- Current capacity: `listAssetsFromAlbum` (`ApiClient.kt:70-77`) loads an entire album's assets into a single `mutableListOf<Asset>()` before returning, paginating at 100/page with no upper bound.
- Limit: For very large albums (thousands of assets), this holds the full list in memory at once; combined with the "exclude assets in album" feature being called from multiple screens (see Performance section), this could produce sustained memory pressure on Android TV hardware, which is typically memory-constrained.
- Scaling path: Stream/lazy-evaluate or cap the excluded-album ID set fetch, and consider a bounded LRU cache instead of full materialization for exclusion-only use cases (the exclusion path only needs asset **IDs**, not full `Asset` objects with EXIF/tags/people).

## Dependencies at Risk

**Gson (`GsonConverterFactory`) as the sole JSON deserialization layer with no custom type adapters for the new v3 error/validation shapes:**
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt:47-49`
- Risk: Gson's default reflection-based parsing is why non-nullable `val` fields crash on absence (see Fragile Areas above). No `@SerializedName` usage found, meaning any future Immich field rename requires a matching Kotlin property rename with no translation layer.
- Impact: Every future Immich API shape change requires a direct Kotlin model edit and redeploy; no adapter/versioning layer exists to cushion this.
- Migration plan: Not necessary to change libraries, but consider introducing `@SerializedName` mappings and nullable-by-default DTO conventions going forward (already partially adopted per the `01-01`/`01-02` phase work on DTO tolerance).

## Missing Critical Features

**No `isShared`/`isOwned` album filtering support:**
- Problem: `ApiService.listAlbums` only exposes `assetId` as a query param (`GET /albums`); the v3 `isShared`/`isOwned` replacements for the removed `shared` param are not implemented anywhere.
- Blocks: If any existing 2.x-era feature relied on filtering albums by shared status via the old `shared` query param, it was silently dropped already (2.x app code was not present in this repo state to confirm), and no v3-equivalent has been added. Grep for `isShared`/`isOwned`/`"shared"` across `app/src/main` returned zero matches.
- Note: This may be intentional/out-of-scope (no UI currently exposes a "shared albums only" filter), but it is called out explicitly in project instructions (`CLAUDE.md` "What NOT to Do" table) as an easy-to-miss silent-failure risk if such a filter is ever added without the version-aware param switch.

## Test Coverage Gaps

**Folder-view endpoints (`getUniquePaths`, `getAssetsForPath`) have no DTO regression tests:**
- What's not tested: Response shape tolerance for `GET /view/folder/unique-paths` and `GET /view/folder` against v3.
- Files: `app/src/main/java/nl/giejay/android/tv/immich/assets/FolderFragment.kt`, `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt:26-30`
- Risk: Folder browsing could break silently on a v3 server with no test signal.
- Priority: Medium — depends on whether folder browsing is a primary supported flow for this app's user base.

**`ScreenSaverService` and `mediaslider` module have no automated test coverage found:**
- What's not tested: Screensaver pagination/error-degradation behavior (`ScreenSaverService.kt`), and all of `TouchImageView.kt`/`MediaSliderView.kt`/`ExoPlayerView.kt`.
- Files: `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt`, `mediaslider/mediaslider/src/main/kotlin/nl/giejay/mediaslider/**`
- Risk: Screensaver reliability is an explicit project constraint ("must degrade gracefully, not crash"), yet it is the least-tested area of the codebase.
- Priority: High — directly tied to a stated core project constraint.

**Non-403 structured error paths untested:**
- What's not tested: Whether `ApiUtil.executeAPICall`'s generic-status branch (non-200/non-403) surfaces structured `ImmichErrorResponse` details, given the code only wires structured parsing into the 403 branch.
- Files: `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt:52-78`, `app/src/test/java/nl/giejay/android/tv/immich/api/util/ApiUtilTest.kt`
- Risk: Users see unhelpful generic error text for validation failures (400) or other statuses instead of the specific server-provided message.
- Priority: Medium — UX quality issue, not a crash risk.

---

*Concerns audit: 2026-07-03*
