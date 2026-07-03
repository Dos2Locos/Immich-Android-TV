# Architecture Research

**Domain:** Android TV client (Kotlin/Leanback/Retrofit) adapting to Immich server v3.0.0+ API
**Researched:** 2026-07-03
**Confidence:** HIGH (all findings verified by reading actual source, not to3.md's assumptions)

## Critical Correction to to3.md

to3.md was written without reading this codebase. Several of its proposed "new" pieces
**already exist**, and one of its core assumptions (legacy timeline usage) is **wrong**.
This changes the safe build order substantially — see "Reality vs to3.md" below before
using to3.md's Section 19 order.

## Current Architecture (as verified)

### System Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│  UI Layer (Leanback Fragments)                                        │
│  AlbumFragment, AlbumDetailsFragment, GenericAssetFragment,           │
│  RecentAssetsFragment, RandomAssetsFragment, PersonAssetsFragment,    │
│  ScreenSaverService (DreamService, not a Fragment)                   │
├──────────────────────────────────────────────────────────────────────┤
│  Pagination base class                                                │
│  VerticalCardGridFragment<ITEM>  (shared/fragment/)                  │
│    - owns currentPage, allPagesLoaded, FETCH_PAGE_COUNT=50            │
│    - abstract loadItems(apiClient, page, pageCount): Either<String,   │
│      List<ITEM>>  <-- every screen implements this hook               │
├──────────────────────────────────────────────────────────────────────┤
│  Single "repository" class: ApiClient (api/ApiClient.kt)              │
│    - NOT split into ImmichRepository/AlbumRepository/AssetRepository  │
│    - all UI-facing methods live here: listAlbums, listPeople,         │
│      listAssetsFromAlbum, recentAssets, similarAssets, listAssets,    │
│      listFolders, listAssetsForFolder                                 │
│    - returns Either<String, T> (Arrow) everywhere — errors are        │
│      already a first-class return type, not exceptions                │
├──────────────────────────────────────────────────────────────────────┤
│  Retrofit interface: ApiService (api/service/ApiService.kt)          │
│    - listAssets -> POST search/metadata (ALREADY search-based)        │
│    - randomAssets -> POST search/random                               │
│    - listAlbums -> GET albums (only ?assetId= today, no shared param) │
│    - listPeople -> GET people                                         │
│    - getUniquePaths / getAssetsForPath -> GET view/folder/*           │
├──────────────────────────────────────────────────────────────────────┤
│  DTOs: api/model/*.kt (Album, AlbumDetails, Asset, SearchRequest,     │
│  SearchResponse, Person, Folder, Bucket, BucketResponse)              │
├──────────────────────────────────────────────────────────────────────┤
│  Error handling: ApiUtil.executeAPICall (api/util/ApiUtil.kt)         │
│    - wraps every Retrofit call, returns Either<String, T>              │
│    - only parses raw error body as a substring check for 403           │
│    - no JSON error-body parsing, no X-Correlation-ID handling today   │
└──────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities (exact files)

| Component | File | Responsibility |
|-----------|------|-----------------|
| `ApiService` | `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt` | Retrofit interface. 6 methods only: `listAssets` (search/metadata), `randomAssets` (search/random), `listAlbums` (GET albums), `listPeople`, `getUniquePaths`, `getAssetsForPath`. Imports `Bucket`/`BucketResponse` but **defines no endpoint using them** — dead imports. |
| `ApiClient` | `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt` | The de facto repository layer today. Builds Retrofit/OkHttp, holds a singleton per `ApiClientConfig`, exposes all data-access methods UI calls directly. `listAssetsFromAlbum` loops pages until `nextPage == null`, loading the **entire album into memory** (used only for the "exclude assets in album" preference filter, not for the album-detail screen). |
| `ApiClientConfig` | same file | Value class: hostName, apiKey, disableSslVerification, debugMode. No server-version field yet. |
| `SearchRequest` | `app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchRequest.kt` | **Already exists** with `page, size, albumIds, order, type, personIds, takenBefore, takenAfter, withExif`. No `visibility` field. |
| `SearchResponse` | `app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchResponse.kt` | **Already exists**: `SearchResponse(albums: SearchAlbumResponseDto, assets: SearchAssetResponseDto)`, with `SearchAssetResponseDto(total, count, items, nextPage)`. |
| `Album` | `app/src/main/java/nl/giejay/android/tv/immich/api/model/Album.kt` | `albumName, description, id, albumThumbnailAssetId, updatedAt, endDate, assetCount`. **No `assets` field today** — album detail was never populated from an embedded `assets` list; nothing to remove here. |
| `AlbumDetails` | `.../api/model/AlbumDetails.kt` | Smaller album shape; unused by any call site found (only `Album` is used in `listAlbums`). |
| `Asset` | `app/src/main/java/nl/giejay/android/tv/immich/api/model/Asset.kt` | `id, type, deviceAssetId, exifInfo, fileModifiedAt, albumName, people, tags, originalPath, originalFileName`. **No `deviceId`, `unassignedFaces`, `duration`, `width`, `height` fields exist at all** — nothing to strip, nothing at risk from the v3 field removals. |
| `Bucket` / `BucketResponse` | `.../api/model/Bucket.kt`, `BucketResponse.kt` | Dead code. Imported into `ApiService.kt` but no `@GET("timeline/...")` method is defined anywhere. The app **does not call the legacy timeline endpoints today** — contradicts to3.md's Section 7 assumption. |
| `ApiUtil` | `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt` | `executeAPICall<T>` centralizes all error handling (single chokepoint — good news for adding an error-body parser). Also builds thumbnail/asset/person URLs from `HOST_NAME` pref. |
| `VerticalCardGridFragment<ITEM>` | `app/src/main/java/nl/giejay/android/tv/immich/shared/fragment/VerticalCardGridFragment.kt` | Generic paginated grid base class. **Pagination for album detail already exists** here (`FETCH_PAGE_COUNT = 50`, recursive `loadMoreAssets()`, `loadNextItemsIfNeeded` triggered by grid scroll position). Every asset/album screen subclasses this and only implements `loadItems()`. |
| `GenericAssetFragment` | `app/src/main/java/nl/giejay/android/tv/immich/assets/GenericAssetFragment.kt` | Base for all asset-grid screens; adds sort/filter prefs, slider navigation. |
| `AlbumDetailsFragment` | `app/src/main/java/nl/giejay/android/tv/immich/album/AlbumDetailsFragment.kt` | `extends GenericAssetFragment`. `loadItems()` calls `apiClient.listAssets(page, pageCount, albumIds = listOf(albumId), ...)` — **already uses search/metadata with pagination, not `album.assets`.** |
| `AlbumFragment` | `app/src/main/java/nl/giejay/android/tv/immich/album/AlbumFragment.kt` | Album list screen. `loadItems()` calls `apiClient.listAlbums()` with a comment `"no pagination possible yet!"` — **`GET /albums` has no pagination today, not even album count paging.** |
| `ScreenSaverService` | `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt` | `DreamService`, not a Fragment. See dedicated section below. |
| `AuthenticationClient` / `ImmichAuthenticationService` | `.../api/AuthenticationClient.kt`, `.../api/service/ImmichAuthenticationService.kt` | Handles the phone-pairing `register-device` / `config/{code}` flow only. **No server-info/version endpoint call exists anywhere in the codebase.** Version/capabilities detection must be built from scratch. |

### Data Flow (album detail, current — already matches to3.md's "recommended new flow")

```
AlbumDetailsFragment.loadItems(page, pageCount)
    → ApiClient.listAssets(page, pageCount, albumIds=[albumId], contentType, order)
        → builds SearchRequest(page, size, albumIds, order, type, personIds, dates)
        → ApiUtil.executeAPICall { ApiService.listAssets(searchRequest) }   [POST search/metadata]
        → maps SearchResponse.assets.items -> List<Asset>
        → filters by exclude-tag, excluded-albums prefs
    ← Either<String, List<Asset>>
VerticalCardGridFragment renders cards, requests next page on scroll threshold
```

This is the same flow to3.md proposes to "introduce" — it is already implemented for the
album-detail screen. **The only genuinely missing piece for album listing is `isShared`/
`isOwned` on `GET /albums`**, and pagination for the *albums list itself* (currently
comment-flagged as impossible/unimplemented, separate from asset pagination).

## Answers to Research Questions

### 1. Current API-access architecture

- Retrofit interface: `api/service/ApiService.kt` (6 methods, see table above).
- DTOs: `api/model/*.kt` — flat data classes, no versioning, no nullability strategy for
  forward-compat (fields are declared non-null where the server has always sent them,
  e.g. `Asset.type: String`, `Album.albumName: String`).
- There **is** a repository-like abstraction already: `ApiClient`. It is a single class,
  not split by domain (no `AlbumRepository`/`AssetRepository`). UI fragments call
  `ApiClient` methods directly (constructed via `ApiClient.getClient(config)` singleton in
  `VerticalCardGridFragment.onCreate` and in `ScreenSaverService.onDreamingStarted`) — they
  do **not** call `ApiService` directly. So the boundary to preserve is UI → `ApiClient` →
  `ApiService`.
- Error handling is centralized in `ApiUtil.executeAPICall`, returning `Either<String, T>`
  (Arrow). This is already a clean chokepoint for adding v3 JSON error-body parsing.

### 2. Integrating to3.md's proposed additions

| to3.md proposal | Reality | Integration point |
|---|---|---|
| Create `SearchRequest`/`SearchResponse` + `POST search/metadata` endpoint | **Already exists**, already used for album detail, recent, random, similar. Only gap: no `visibility` field. | Add `visibility: String? = null` to existing `SearchRequest` in `api/model/SearchRequest.kt`. Thread it through `ApiClient.listAssets(...)` as an optional param, default `null`/`"timeline"` per capabilities flag. |
| `getAlbumAssets(albumId)` repository function | **Already exists** as `ApiClient.listAssetsFromAlbum` (all-pages) and via `AlbumDetailsFragment.loadItems` (paginated, one page at a time through `ApiClient.listAssets`). No new function needed — reuse `listAssets(albumIds=...)`. | No new file. Extend existing `ApiClient.listAssets` signature only if `visibility` is added. |
| `ImmichErrorResponse`/`ImmichValidationError` parser | Genuinely new. | New file `api/model/ImmichErrorResponse.kt`. Wire into `ApiUtil.executeAPICall`'s `else -> ...` branch and 403 branch: attempt `Gson().fromJson(errorBody, ImmichErrorResponse::class.java)`, fall back to today's substring/generic message if parsing fails (v2 error shape or malformed body). Also read `X-Correlation-ID` from `res.headers()` there and pass into the log line. |
| `ImmichCapabilities`/`ImmichVersion` detection | Genuinely new — no existing server-info call at all. | New file(s) `api/ImmichVersion.kt`, `api/ImmichCapabilities.kt`. Needs a new Retrofit call: Immich exposes `GET /server-info` or `GET /server/version` (verify exact path against target server — not present in this codebase to cross-check; treat as **LOW confidence / needs live-server verification**, flagged already in to3.md too). Store resolved `ImmichCapabilities` on `ApiClient` (computed once per session, e.g. lazily on first successful call, cached alongside the existing `apiClient` singleton in its companion object). |
| `ImmichRepository`/`AlbumRepository`/`AssetRepository` layering | **Partially exists** as the single `ApiClient` god-object. Full 3-way split is a larger refactor than to3.md implies, and isn't required to fix v3 compatibility — recommend **not** doing this split as part of the compatibility milestone; it's a nice-to-have refactor to defer. If pursued, it should be additive: keep `ApiClient` as the low-level Retrofit+error wrapper, introduce thin `AlbumRepository`/`AssetRepository` façades over it later without touching fragment call sites yet. | Not required for this milestone; flag as out-of-scope / future refactor. |
| Album listing param rename `shared`→`isShared` | Misdescribed by to3.md as a rename — **there is no `shared` param today at all**. `ApiService.listAlbums` only has `assetId`. This is a **pure addition**, not a migration. | Add `isShared: Boolean? = null, isOwned: Boolean? = null` query params to `ApiService.listAlbums` and thread through `ApiClient.listAlbums`. `AlbumFragment` currently calls `apiClient.listAlbums()` with no filter args at all (shows one combined list) — decide whether to keep combined-list behavior (pass both null) or split into "my albums"/"shared albums" UI, which is a product decision, not just a DTO change. |
| Asset DTO field changes (`duration`, `width`, `height`, drop `deviceId`/`unassignedFaces`) | **None of these fields exist in the current `Asset` DTO.** Nothing to remove, nothing at risk. If added for future video-metadata use, they're pure additions with no back-compat risk since Gson silently ignores missing/extra fields. | No action required for compatibility. Only add `width`/`height`/`duration` if a new feature needs them — not part of the v3 fix. |
| Timeline fallback (`timeline/buckets`/`timeline/bucket` → search/metadata) | **Moot.** The app has never called these endpoints in production code — `Bucket`/`BucketResponse` are unused dead models referenced only via imports in `ApiService.kt` with no matching `@GET` method. All "recent/random/similar/timeline-like" screens (`RecentAssetsFragment`, `RandomAssetsFragment`, `SimilarTimeAssetsFragment`) already go through `ApiClient.recentAssets`/`similarAssets`/`listAssets`, which use `search/metadata` and `search/random`. | Safe to delete `Bucket.kt`/`BucketResponse.kt` and their dead imports as cleanup; no fallback logic needed. |
| Pagination for album detail / slideshow / screensaver | Album detail: **already paginated** via `VerticalCardGridFragment` (page size 50, incremental). Screensaver album mode: **already paginated per-album** in `ScreenSaverService.loadNextBuckets` (page size 20, `albumPages: MutableMap<String, Int>` tracks per-album cursor, stops per-album when a page returns fewer than `PAGE_SIZE`). What's missing: `AlbumFragment` (the *albums list*, not album contents) has no pagination (`"no pagination possible yet!"` comment) — only relevant if `GET /albums` becomes paginated server-side, which to3.md doesn't actually claim. | No new pagination code needed for album detail or screensaver. Only worth revisiting if `GET /albums` itself gains a page param in v3 (not documented in to3.md as a listAlbums change beyond `isShared`/`isOwned`). |

### 3. Safest build order (dependency graph)

Because much of "step (b)" and "step (h)" in the prompt's list is already done, the real
remaining work is smaller and mostly independent. Dependency graph:

```
(a) New/extended DTOs (SearchRequest.visibility, ImmichErrorResponse, ImmichValidationError)
        │
        ├──> (e) Error parser wiring in ApiUtil.executeAPICall  [depends on ImmichErrorResponse DTO]
        │
        ├──> (c) Album listing: add isShared/isOwned to ApiService.listAlbums + ApiClient.listAlbums
        │         (independent of everything else — additive query params, default null)
        │
        └──> (b*) visibility param threaded through ApiClient.listAssets/recentAssets/similarAssets
                  (independent of (c); touches same file (ApiClient.kt) so do sequentially,
                   not in parallel, to avoid merge conflicts, but no functional dependency)

(g) Version/capabilities detection (ImmichVersion, ImmichCapabilities)
        - fully independent of (a)/(c)/(b*) — needs its own new endpoint call
        - BUT (c) and (b*) should read from (g)'s ImmichCapabilities flags
          (usesIsSharedParam, searchDefaultVisibilityChanged) once (g) lands,
          so (g) should land BEFORE (c)/(b*) are made conditional —
          however (c)/(b*) can be built and tested unconditionally first,
          then gated behind capabilities once (g) exists.

(d) Asset DTO field changes — NO-OP for this codebase (fields don't exist). Skip or defer
    to a separate feature milestone. Not a dependency for anything else.

(f) Timeline fallback — NO-OP for this codebase (timeline endpoints never called).
    Recommend: delete dead Bucket/BucketResponse models instead. Not a dependency for
    anything else.

(h) Pagination in album detail/slideshow/screensaver — already implemented. No work item.
    Only verify against a live v3 server that existing pagination still works once (b*)/(c)
    land (regression risk, not new-build risk).
```

**Recommended build order:**

1. **`ImmichErrorResponse`/`ImmichValidationError` DTOs** (new file, zero dependencies) —
   build and unit-test JSON parsing in isolation first.
2. **Wire error parser into `ApiUtil.executeAPICall`** — single chokepoint, touches one
   file, immediately improves diagnostics for every subsequent step's manual testing
   against a real v3 server (better error messages while testing everything else).
3. **`GET /albums` `isShared`/`isOwned`** — additive query params on `ApiService`/
   `ApiClient`; independently testable against a live server; no other code depends on it.
4. **`SearchRequest.visibility` field + threading through `ApiClient`** — additive field
   with default `null`; test that omitting it still matches old behavior on v2, and check
   real behavior change on v3 (this is where "search now defaults broader" risk surfaces).
5. **Version/capabilities detection (`ImmichVersion`, `ImmichCapabilities`)** — build last
   among the functional pieces because it depends on knowing the real server-info endpoint
   shape (needs live-server verification, see gap below) and because steps 3–4 can ship
   and work correctly unconditionally (sending `isShared`/`isOwned`/`visibility` explicitly
   is harmless on v3 and only needs to be *conditional* if v2 dual-compat requires omitting
   them — confirm during manual v2 testing whether v2 tolerates unknown query params before
   deciding capabilities-gating is even necessary).
6. **Cleanup: delete dead `Bucket`/`BucketResponse` models** — no dependency, can happen
   any time, purely subtractive.
7. **Manual regression pass on screensaver + album detail pagination** — not new code, but
   the highest-risk area to verify didn't regress from steps 3–5 (see below).

Steps 1–2 must precede everything else (shared error-handling chokepoint). Steps 3, 4, and
6 are mutually independent and can be built in parallel/either order. Step 5 should come
last functionally, but nothing blocks starting it early in parallel — it's independent
code, just lower-value until 3–4 exist to gate.

### 4. Screensaver — where it lives and current risk profile

**File:** `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt`
(a `DreamService`, Android's screensaver API — runs fully unattended, no visible Activity).

**Current asset sourcing, by screensaver type** (`PreferenceManager.get(SCREENSAVER_TYPE)`,
enum in `ScreenSaverType.kt`):

- **`ALBUMS`** mode: `loadImagesFromAlbums(albums)` → `loadNextBuckets()`. Iterates all
  configured album IDs in parallel (`activeAlbums.pmap { ... }`), calling
  `apiClient.listAssets(page, pageCount=20, albumIds=[albumId])` per album — i.e. it
  **already goes through the same search/metadata path** as everything else, already
  paginated per-album (own cursor in `albumPages`), already resilient to a single album's
  page-fetch failure via `.getOrElse { emptyList() }` (a failed album silently contributes
  zero assets for that round rather than crashing).
- **`RECENT`/`SIMILAR_TIME_PERIOD`/other (random)** modes: `loadRandomImages(type)` calls
  `apiClient.recentAssets`/`similarAssets`/`listAssets(random=true)`.

**Real gaps vs to3.md's screensaver risk callouts** (to3.md's concerns are directionally
right but the specific claims about "no error handling" are partly outdated):

- `getOrElse { emptyList() }` on a per-album fetch **masks real API errors as "album has no
  more pages"** — a transient 5xx or v3-breaking-change error looks identical to
  end-of-pagination (`result.size < PAGE_SIZE` removes the album from `albumPages` either
  way). This is the actual risk: a v3 incompatibility (e.g. broken `visibility` default)
  could silently starve the screensaver of assets without any visible error, rather than
  showing the "could not load assets" toast that exists for the *initial* load
  (`loadImagesFromAlbums`'s try/catch only guards the very first batch, not subsequent
  `loadNextBuckets()` calls triggered later via `LoadMore`).
- There is **no fallback from album-mode to recent/random** if all configured albums fail —
  matches to3.md's flagged risk; genuinely not implemented today.
- There is **no caching of "last known good batch"** across dream-service instantiations —
  each `onDreamingStarted()` starts from zero; also matches to3.md's flagged risk.
- The initial-load try/catch (`loadImagesFromAlbums`) does show a toast and calls `finish()`
  on total failure, which is reasonable but only covers the very first fetch, not the
  ongoing `LoadMore` callback path used during playback.

**Recommendation:** Any screensaver hardening (fallback to recent/random, distinguishing
real errors from end-of-pagination, caching last-good batch) should be scoped as its own
small, isolated change to `ScreenSaverService.kt` + `ApiClient` (e.g. have `listAssets`
return a tri-state instead of collapsing errors via `getOrElse`), done **after** the
album/search API changes (steps 3–4 above) land and are verified against v3, so the
screensaver work is tested against the final v3-compatible API shape rather than twice.

## Anti-Patterns to Avoid in This Migration

### Anti-Pattern 1: Rebuilding what already exists
to3.md's Section 11 proposes a from-scratch `api/`, `repository/`, `compat/` folder
structure as if none of it exists. Building brand-new `SearchRequest`/`SearchResponse`/
`AlbumRepository`/`AssetRepository` from the proposed snippets would create **duplicate,
conflicting DTOs** alongside the real ones already imported throughout `ApiClient.kt` and
every fragment. Always grep for the exact class name in `api/model/` and `api/service/`
before creating a "new" model — most of Section 4/5/6 in to3.md is already implemented.

### Anti-Pattern 2: Treating `getOrElse { emptyList() }` as adequate error handling
This pattern appears repeatedly (`ScreenSaverService`, `ApiClient.listAssets`'s excluded-
albums filter) and silently converts *any* failure (network, 403, 500, v3 schema break)
into "no items". It is convenient for pagination termination but dangerous for surfacing
real v3-migration breakage during manual testing. When adding the `ImmichErrorResponse`
parser, prefer surfacing distinguishable error states at least in logs, even where the UI
still degrades gracefully to an empty list.

## Sources

- Direct reading of `app/src/main/java/nl/giejay/android/tv/immich/**` (all files cited
  above read in full) — HIGH confidence, this is ground truth for the current codebase.
- `to3.md` (repo root) — treated as a hypothesis to verify, not a source of truth; several
  of its factual claims about the codebase (timeline usage, `shared` param existing,
  `Asset` having `duration`/`width`/`height`/`deviceId`) did not match the actual code and
  are corrected above.
- `.planning/PROJECT.md` — milestone framing, active requirements list.
- Immich server-side v3 API changes (endpoint renames, `search/metadata` recommendation,
  error-shape change) are taken as reported by to3.md/PROJECT.md; **not independently
  re-verified against live Immich 3.0.0 server or official changelog in this research
  pass** — flag as MEDIUM confidence on the server-side claims themselves, HIGH confidence
  on everything stated about this client codebase.

---
*Architecture research for: Immich-Android-TV v3.0.0 compatibility milestone*
*Researched: 2026-07-03*
