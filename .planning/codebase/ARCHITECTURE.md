<!-- refreshed: 2026-07-03 -->
# Architecture

**Analysis Date:** 2026-07-03

## System Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                    Leanback UI Layer (Fragments)              │
├──────────────────┬──────────────────┬───────────────────────┤
│  HomeFragment     │  GenericAsset*    │   AlbumFragment /     │
│  (Browse rows)    │  Fragment(s)      │   PeopleFragment      │
│ `home/HomeFragment│ `assets/*.kt`     │ `album/*.kt`,         │
│  .kt`             │                   │  `people/*.kt`        │
└────────┬──────────┴────────┬──────────┴──────────┬────────────┘
         │                   │                      │
         ▼                   ▼                      ▼
┌─────────────────────────────────────────────────────────────┐
│         Fragment Base Classes (shared/fragment)                │
│  `shared/fragment/GridFragment.kt` (Leanback grid plumbing)    │
│  `shared/fragment/VerticalCardGridFragment.kt` (generic         │
│   ITEM-typed pagination/adapter/background/navigation logic)   │
└────────┬────────────────────────────────────────────────────┘
         │  suspend loadItems(apiClient, page, pageCount)
         ▼
┌─────────────────────────────────────────────────────────────┐
│                  API Client Layer (single façade)              │
│  `api/ApiClient.kt` — all Immich REST calls, pagination,       │
│  filtering, aggregation. Returns Arrow `Either<String, T>`.    │
└────────┬────────────────────────────────────────────────────┘
         │  Retrofit interface calls
         ▼
┌─────────────────────────────────────────────────────────────┐
│  `api/service/ApiService.kt` (Retrofit interface, endpoints)   │
│  `api/util/ApiUtil.kt` (executeAPICall — status/error handling,│
│   correlation-id logging, URL builders)                        │
│  `api/ApiClientFactory.kt` (OkHttp client: api-key header,     │
│   SSL bypass option, debug logging interceptor)                │
└────────┬────────────────────────────────────────────────────┘
         │  HTTP (Retrofit + Gson) — Immich server REST API
         ▼
┌─────────────────────────────────────────────────────────────┐
│                     Immich Server (external)                   │
└─────────────────────────────────────────────────────────────┘
```

Two other subsystems sit alongside the fragment stack and both call the same `api/ApiClient.kt` directly:

- **Screensaver**: `screensaver/ScreenSaverService.kt` (Android `DreamService`), constructs its own `ApiClient` and drives `mediaslider` module (`nl.giejay.mediaslider`, a separate Gradle module) to render a slideshow.
- **Media viewer / slider navigation**: `assets/GenericAssetFragment.kt` builds a `MediaSliderConfiguration` and navigates via Jetpack Navigation (`nav_graph.xml`) to the slider screen provided by the `mediaslider` module.

## Component Responsibilities

| Component | Responsibility | File |
|-----------|----------------|------|
| `ApiClient` | Single façade over all Immich REST calls; pagination loops, tag-based asset exclusion, album folder tree construction | `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt` |
| `ApiService` | Retrofit interface declaring raw HTTP endpoints | `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt` |
| `ApiUtil` | Response/error handling (`executeAPICall`), thumbnail/original/video URL builders, correlation-id logging | `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt` |
| `ApiClientFactory` | Builds `OkHttpClient` — api-key header interceptor, SSL bypass, debug logging | `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClientFactory.kt` |
| `GridFragment` | Leanback vertical-grid boilerplate (adapter/presenter wiring, entrance transitions) | `app/src/main/java/nl/giejay/android/tv/immich/shared/fragment/GridFragment.kt` |
| `VerticalCardGridFragment<ITEM>` | Generic paginated card-grid controller: fetch/sort/filter items, background image loading, key-event navigation, slider hand-off | `app/src/main/java/nl/giejay/android/tv/immich/shared/fragment/VerticalCardGridFragment.kt` |
| `GenericAssetFragment` | Concrete `VerticalCardGridFragment<Asset>` base for asset-listing screens (photos/random/recent/seasonal/folders) | `app/src/main/java/nl/giejay/android/tv/immich/assets/GenericAssetFragment.kt` |
| `HomeFragment` | Top-level Leanback `BrowseSupportFragment`; wires page rows to feature fragments, edit-mode for hiding rows | `app/src/main/java/nl/giejay/android/tv/immich/home/HomeFragment.kt` |
| `PreferenceManager` | Typed, observable wrapper around `SharedPreferences`; single source for settings/auth state (`isLoggedId()`, host/API key, all feature toggles) | `app/src/main/java/nl/giejay/android/tv/immich/shared/prefs/PreferenceManager.kt` |
| `ScreenSaverService` | Android `DreamService` implementation; independent asset-loading/pagination logic for unattended slideshow | `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt` |
| `MainActivity` | Single-activity host; sets up `NavController`/`NavGraph`, chooses auth vs. home start destination, forwards key events | `app/src/main/java/nl/giejay/android/tv/immich/MainActivity.kt` |
| `ImmichApplication` | App-wide init: Timber logging tree (Crashlytics in release), `PreferenceManager.init`, anonymous user id | `app/src/main/java/nl/giejay/android/tv/immich/ImmichApplication.kt` |
| `mediaslider` module | Standalone Gradle module providing the full-screen photo/video slider/screensaver rendering engine, decoupled from Immich-specific code | `mediaslider/mediaslider/src/main/kotlin/nl/giejay/mediaslider/**` |

## Pattern Overview

**Overall:** Single-Activity, multi-Fragment Android TV app using the Leanback library, with a thin, centralized API client layer. Not MVVM/MVI in the strict sense — there is one `ViewModel` (`KeyEventsViewModel`) used only to broadcast raw TV remote key events across fragments; all other state lives directly in Fragments and in the global `PreferenceManager` singleton.

**Key Characteristics:**
- Generics-based template method pattern for list/grid screens (`VerticalCardGridFragment<ITEM>` subclassed per data type: `Asset`, `Album`, `Person`, etc.)
- Result/error handling via Arrow-kt `Either<String, T>` (see `ApiClient`, `ApiUtil.executeAPICall`) rather than exceptions or a custom `Result` sealed class (a legacy `Result` sealed class exists at `shared/util/Result.kt` but appears superseded by `Either` in the API layer — check usage before extending it).
- Reactive preferences: `PreferenceManager.subscribeMultiple`/`observeKey` push typed preference changes to fragments (e.g. `GenericAssetFragment` re-fetches when sort/filter prefs change).
- Screen navigation via Jetpack Navigation Component (`nav_graph.xml` + generated `*Directions` classes), not fragment transactions directly.
- Fully coroutine-based async I/O; every fragment/service spins its own `CoroutineScope(Job() + Dispatchers.IO)` rather than using `viewModelScope`/`lifecycleScope` for network calls (see Anti-Patterns).

## Layers

**Presentation / Leanback UI:**
- Purpose: Render browse rows, grids, detail screens, settings screens, and the media slider using Leanback widgets.
- Location: `app/src/main/java/nl/giejay/android/tv/immich/{home,album,assets,people,settings,card,slider}`
- Contains: `Fragment` subclasses, Leanback `Presenter`/`PresenterSelector` implementations (`card/CardPresenter.kt`, `home/ImmichRowPresenter.kt`).
- Depends on: `shared/fragment` base classes, `api` layer (via base class), `shared/prefs`.
- Used by: `MainActivity` via `NavGraph`.

**Shared Fragment Infrastructure:**
- Purpose: Reusable Leanback plumbing and generic paginated-grid behavior shared by every list screen.
- Location: `app/src/main/java/nl/giejay/android/tv/immich/shared/fragment`
- Contains: `GridFragment` (low-level Leanback grid setup), `VerticalCardGridFragment<ITEM>` (fetch/paginate/sort/filter/background/navigation template).
- Depends on: `api/ApiClient`, `card/Card`, `shared/prefs`, `shared/viewmodel/KeyEventsViewModel`.
- Used by: `assets/GenericAssetFragment`, `album/*`, `people/*`.

**API / Data Access Layer:**
- Purpose: Talk to the Immich REST server, translate DTOs, paginate, and normalize errors into `Either`.
- Location: `app/src/main/java/nl/giejay/android/tv/immich/api`
- Contains: `ApiClient` (business-shaped calls), `service/ApiService` (raw Retrofit endpoints), `model/*` (Gson DTOs), `util/ApiUtil` (response/error handling, URL builders), `interceptor/ResponseLoggingInterceptor`, `util/UnsafeOkHttpClient`.
- Depends on: Retrofit, OkHttp, Gson, Arrow-kt, `shared/prefs/PreferenceManager` (for host/API key/feature toggles used inside pagination logic).
- Used by: every fragment that fetches data, plus `ScreenSaverService`.

**Preferences / Settings:**
- Purpose: Typed, observable app configuration and auth state persisted via Android `SharedPreferences`.
- Location: `app/src/main/java/nl/giejay/android/tv/immich/shared/prefs`
- Contains: `PreferenceManager` (singleton, `object`), `Pref<T>`/`EnumWithTitle`/`LivePreference`/`LiveSharedPreferences` typed preference abstractions, enum definitions (`ContentType`, `PhotosOrder`, `AlbumsOrder`).
- Depends on: Android `SharedPreferences`.
- Used by: nearly every layer (API client config, fragment behavior toggles, settings UI).

**Media Slider (separate Gradle module):**
- Purpose: Decoupled full-screen photo/video slideshow renderer, reused by both the in-app viewer and the screensaver `DreamService`.
- Location: `mediaslider/mediaslider/src/main/kotlin/nl/giejay/mediaslider`
- Contains: `view/MediaSliderView.kt`, `adapter/*`, `config/MediaSliderConfiguration.kt`, `transformations/*`, `util/LoadMore.kt` (a `suspend () -> List<SliderItem>` load-more callback type consumed by both `GenericAssetFragment` and `ScreenSaverService`).
- Depends on: Media3/ExoPlayer, Glide.
- Used by: `assets/GenericAssetFragment`, `screensaver/ScreenSaverService`, `slider/ImmichMediaSlider.kt` (app-side wrapper fragment).

## Data Flow

### Primary Request Path (asset grid screen)

1. User navigates to a screen (e.g. `AllAssetFragment`) → `VerticalCardGridFragment.onCreate` builds an `ApiClient` from current `PreferenceManager` values (`shared/fragment/VerticalCardGridFragment.kt:82-104`).
2. `fetchInitialItems()` launches on `ioScope`, calls abstract `loadData()` → subclass-provided `loadItems(apiClient, page, pageCount)` (`shared/fragment/VerticalCardGridFragment.kt:152-166`, `283-285`).
3. `ApiClient.listAssets(...)` builds a `SearchRequest`, calls `service.listAssets`/`service.randomAssets` via `ApiUtil.executeAPICall`, applies tag-exclusion and album-exclusion filters (`api/ApiClient.kt:104-137`).
4. `ApiUtil.executeAPICall` inspects the HTTP response: success body → `Either.Right`; 403 → specific "missing permission" or parsed `ImmichErrorResponse` message; other codes → generic `Either.Left` (`api/util/ApiUtil.kt:50-81`).
5. Result flows back as `Either<String, List<Asset>>`; on `Right`, `VerticalCardGridFragment.setupViews`/`setData` converts items to `Card`s (via `createCard`) and populates the Leanback `ArrayObjectAdapter`, paginating in batches of `FETCH_COUNT` (`shared/fragment/VerticalCardGridFragment.kt:264-333`).
6. On `Left`, a `Toast` is shown on the main thread with the error string (`shared/fragment/VerticalCardGridFragment.kt:335-341`).

### Media Slider / Playback Flow

1. User clicks a card in a grid → `GenericAssetFragment.onItemClicked` converts currently-loaded assets to `SliderItem`s and builds a `MediaSliderConfiguration`, including a `LoadMore` suspend lambda that calls back into `loadMoreAssets()` (`assets/GenericAssetFragment.kt:86-120`).
2. Navigation Component routes to the slider destination (`AlbumDetailsFragmentDirections.actionToPhotoSlider`), handled by `slider/ImmichMediaSlider.kt` / the `mediaslider` module's `MediaSliderView`.
3. Screensaver flow is independent: `ScreenSaverService.onDreamingStarted()` builds its own `ApiClient`, loads either album-based or random/recent/seasonal assets, and pushes them into a `MediaSliderView` instance directly (no Navigation Component; `DreamService` owns its own view) (`screensaver/ScreenSaverService.kt:60-100`).

**State Management:**
- No central app-wide state store. Each fragment holds its own `assets: List<ITEM>` and pagination cursors (`currentPage`, `allPagesLoaded`) as instance fields.
- Cross-cutting state (auth, host, feature toggles) lives in the `PreferenceManager` singleton and is read synchronously (`PreferenceManager.get(KEY)`) or observed via `subscribeMultiple`/`observeKey`.
- `KeyEventsViewModel` (`shared/viewmodel/KeyEventsViewModel.kt`) is the only real `ViewModel`; it's a `StateFlow` broadcast of raw remote-control key events, shared at the Activity scope so any active fragment can react (e.g. jump-to-end-of-grid on fast-forward).

## Key Abstractions

**`Either<String, T>` (Arrow-kt) as the error channel:**
- Purpose: Represent "success with data" vs. "failure with human-readable message" for every API call, avoiding thrown exceptions across the fragment/API boundary.
- Examples: `api/ApiClient.kt`, `api/util/ApiUtil.kt`, `shared/fragment/VerticalCardGridFragment.kt` (`abstract suspend fun loadItems(...): Either<String, List<ITEM>>`).
- Pattern: `executeAPICall` centralizes HTTP status/error-body parsing into `Either.Left(message)`; callers `.fold(onLeft, onRight)` or `.map`/`.getOrElse`.

**`VerticalCardGridFragment<ITEM>` generic template:**
- Purpose: One reusable pagination/adapter/background/navigation implementation shared by all card-grid screens, parameterized by item type.
- Examples: `assets/GenericAssetFragment.kt` (`ITEM = Asset`), `album/AlbumFragment.kt` (`ITEM = Album`), `people/PeopleFragment.kt` (`ITEM = Person`).
- Pattern: Template Method — subclasses implement `loadItems`, `createCard`, `sortItems`, `getBackgroundPicture`, `onItemClicked`, `onItemSelected`; base class owns the fetch/paginate/render loop.

**`Pref<T>` typed preference declarations:**
- Purpose: Type-safe, observable settings keys instead of raw string-keyed `SharedPreferences` access.
- Examples: `shared/prefs/Pref.kt`, `shared/prefs/Preferences.kt` (constant declarations like `HOST_NAME`, `API_KEY`, `SLIDER_INTERVAL`).
- Pattern: Sealed/typed preference objects registered in `PreferenceManager.init` via reflection over `Pref::class.sealedSubclasses`.

**`Card` / `ICard`:**
- Purpose: UI-facing view model for any Leanback grid item (asset, album, person), decoupling display data (thumbnail/background URLs, title, selection state) from the underlying API DTO.
- Examples: `card/Card.kt`, `card/ICard.kt`, `card/CardPresenter.kt`, extension functions like `Asset.toCard()` in `shared/util/AssetUtil.kt` (referenced from `GenericAssetFragment.createCard`).

## Entry Points

**`MainActivity`:**
- Location: `app/src/main/java/nl/giejay/android/tv/immich/MainActivity.kt`
- Triggers: Android launcher intent (declared in `AndroidManifest.xml`), or a deep link (`intent.data`, currently unhandled beyond a stub check).
- Responsibilities: Inflate `NavHostFragment`, choose `authFragment` vs. `homeFragment` as start destination based on `PreferenceManager.isLoggedId()`, run one-time metadata-preference migration, forward `onKeyDown` events into `KeyEventsViewModel`.

**`ScreenSaverService` (Android `DreamService`):**
- Location: `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt`
- Triggers: Android TV system screensaver invocation (declared as a `<service>` with `android.service.dreams.DreamService` intent filter in the manifest — independent of `MainActivity`/Navigation).
- Responsibilities: Build its own `ApiClient`, load either album-scoped or random/recent/seasonal assets, drive a standalone `MediaSliderView`.

**`ImmichApplication`:**
- Location: `app/src/main/java/nl/giejay/android/tv/immich/ImmichApplication.kt`
- Triggers: Process start, before any Activity/Service.
- Responsibilities: Initialize `PreferenceManager`, plant Timber logging tree (debug vs. Crashlytics), assign anonymous user id for crash reporting.

## Architectural Constraints

- **Threading:** No shared executor/dispatcher pool — nearly every Fragment and `ScreenSaverService` independently creates `CoroutineScope(Job() + Dispatchers.IO)` for network calls instead of scoping to `lifecycleScope`/`viewLifecycleOwner`. These scopes are never explicitly cancelled in `onDestroy`/`onDestroyView`, so in-flight API calls can continue after a fragment is destroyed and later touch a null/invalid view (mitigated ad hoc by `isAdded` checks, e.g. `VerticalCardGridFragment.kt:294`, `336`).
- **Global state:** `PreferenceManager` (`shared/prefs/PreferenceManager.kt`) is a Kotlin `object` singleton holding `lateinit var sharedPreference`/`liveSharedPreferences` and an in-memory `liveContext` map — effectively app-global mutable state, initialized once in `ImmichApplication.onCreate`. `ApiClient` also caches a single instance via a companion-object `apiClient` variable keyed by config equality (`api/ApiClient.kt:34-45`).
- **Circular imports:** None observed between `api`, `shared`, and feature packages; feature packages (`assets`, `album`, `people`) depend downward into `shared`/`api`/`card`, not vice versa.
- **Duplicated pagination/error logic:** `ScreenSaverService` reimplements asset-loading, filtering (`filterVideos`), and pagination independently of `VerticalCardGridFragment`, rather than sharing the base class (a `DreamService` cannot extend `Fragment`, so this duplication is structurally forced, but the two implementations can drift — e.g. `ScreenSaverService.loadNextBuckets` duplicates album-asset pagination logic already present in `ApiClient.listAssetsFromAlbum`).

## Anti-Patterns

### Unscoped, uncancelled coroutine scopes per Fragment/Service

**What happens:** `VerticalCardGridFragment` and `ScreenSaverService` each create a fresh `CoroutineScope(Job() + Dispatchers.IO)` (and a separate `mainScope` in `VerticalCardGridFragment`) rather than using `lifecycleScope`/`viewLifecycleOwner.lifecycleScope`. These scopes are never cancelled on fragment/service teardown.
**Why it's wrong:** In-flight network calls can complete after the view is destroyed, and there's no automatic cancellation on navigation-away, risking wasted work, leaked closures over `Context`, and UI-state races guarded only by manual `isAdded` checks.
**Do this instead:** Launch inside `lifecycleScope`/`viewLifecycleOwner.lifecycleScope.launch { repeatOnLifecycle(...) }` (already used correctly for `keyEvents.state.collect` in `VerticalCardGridFragment.kt:106-119`) so cancellation is automatic.

### Duplicated data-fetch/pagination logic between UI and screensaver

**What happens:** `ScreenSaverService` (`screensaver/ScreenSaverService.kt`) reimplements paginated asset loading and per-album bucket loading instead of reusing `VerticalCardGridFragment`'s fetch/paginate template.
**Why it's wrong:** Behavior (filtering, page-size, exclusion rules) can silently diverge between the interactive grid screens and the screensaver; bug fixes in one path do not propagate to the other.
**Do this instead:** Extract the "load a page, filter, decide if more pages exist" logic already centralized in `ApiClient` (e.g. `listAssetsFromAlbum`, `listAssets`) as the single source of truth, and keep `ScreenSaverService`/`VerticalCardGridFragment` as thin orchestrators over it (already partially true for single calls, but the multi-page/multi-album loop in `loadNextBuckets` should call into `ApiClient` rather than reimplement page-tracking).

## Error Handling

**Strategy:** Centralized HTTP/response interpretation in `ApiUtil.executeAPICall`, surfaced as `Either<String, T>` (Arrow-kt) up through `ApiClient` to UI layers, which `.fold` into either data population or a `Toast` + `Timber.e` log.

**Patterns:**
- `executeAPICall(expectedStatus, handler)` — single funnel for status-code branching (success/403/other), HTTP exceptions, and generic exceptions (`api/util/ApiUtil.kt:50-81`).
- Structured error body parsing via `ImmichErrorResponse` (Gson) with a `toDisplayMessage` extension, falling back to raw error body text if JSON parsing fails (`api/util/ApiUtil.kt:83-91`, `api/model/ImmichErrorResponse.kt`).
- UI-level errors surfaced as `Toast` on `Dispatchers.Main`, guarded by `isAdded` (`shared/fragment/VerticalCardGridFragment.kt:335-341`, `screensaver/ScreenSaverService.kt:183-195`).

## Cross-Cutting Concerns

**Logging:** Timber throughout (`Timber.i`/`e`/`d`/`w`); `ImmichApplication` plants a debug tree in debug builds and a Crashlytics-forwarding tree in release builds (`ImmichApplication.kt:44-76`). `ResponseLoggingInterceptor` (`api/interceptor/ResponseLoggingInterceptor.kt`) adds OkHttp-level logging when `DEBUG_MODE` preference is enabled.

**Validation:** Minimal client-side input validation; relies on server-side validation and surfaces server error messages verbatim via `ImmichErrorResponse`/`toDisplayMessage`.

**Authentication:** API-key based, not OAuth/session. Key stored via `PreferenceManager` (`API_KEY` pref), injected as `x-api-key` header by an OkHttp interceptor in `ApiClientFactory.getClient` (`api/ApiClientFactory.kt:10-27`). Auth flow UI lives in `auth/AuthFragmentStep1.kt`, `auth/AuthFragmentStep2.kt`, `auth/AuthByPhoneFragment.kt`, calling `api/AuthenticationClient.kt` / `api/service/ImmichAuthenticationService.kt` to validate the key against the server before saving it.

---

*Architecture analysis: 2026-07-03*
