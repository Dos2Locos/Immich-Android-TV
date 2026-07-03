# Codebase Structure

**Analysis Date:** 2026-07-03

## Directory Layout

```
Immich-Android-TV/
├── app/                                    # Main Android TV application module
│   ├── src/main/java/nl/giejay/android/tv/immich/
│   │   ├── MainActivity.kt                 # Single Activity, hosts NavHostFragment
│   │   ├── ImmichApplication.kt            # Application class, app-wide init
│   │   ├── api/                            # Retrofit client, DTOs, error handling
│   │   │   ├── interceptor/                # OkHttp interceptors (debug logging)
│   │   │   ├── model/                      # Gson-mapped API DTOs (Album, Asset, Person, ...)
│   │   │   ├── service/                    # Retrofit interfaces (ApiService, auth service)
│   │   │   └── util/                       # executeAPICall, URL builders, unsafe SSL client
│   │   ├── album/                          # Album list + album-detail screens
│   │   ├── assets/                         # Photo/video listing screens (all/random/recent/seasonal/folder)
│   │   ├── auth/                           # Login flow (host + API key entry)
│   │   ├── card/                           # Leanback Card model + Presenter(Selector)
│   │   ├── home/                           # Top-level BrowseSupportFragment + row presenters
│   │   ├── people/                         # People list + per-person asset screen
│   │   ├── screensaver/                    # DreamService implementation (Android TV screensaver)
│   │   ├── settings/                       # Settings screens/dialogs (Leanback GuidedStep-style)
│   │   ├── shared/                         # Cross-cutting reusable code
│   │   │   ├── donate/                     # Donate screen/service
│   │   │   ├── fragment/                   # GridFragment, VerticalCardGridFragment base classes
│   │   │   ├── guidedstep/                 # GuidedStep fragment helpers
│   │   │   ├── prefs/                      # PreferenceManager + typed Pref declarations
│   │   │   ├── presenter/                  # AbstractPresenter base class
│   │   │   ├── util/                       # Misc utilities (Result, Debouncer, AssetUtil, ApiMetaDataProvider)
│   │   │   └── viewmodel/                  # KeyEventsViewModel (remote key event bus)
│   │   └── slider/                         # App-side wrapper around the mediaslider module
│   ├── src/main/res/                       # Android resources (layout, values, navigation graph, drawables)
│   ├── src/test/java/                      # JVM unit tests (mirrors main package structure)
│   └── build.gradle.kts                    # App module Gradle config
├── mediaslider/                            # Separate Gradle module: photo/video slider engine
│   └── mediaslider/src/main/kotlin/nl/giejay/mediaslider/
│       ├── adapter/                        # Slider item adapters, alignment/metadata options
│       ├── config/                         # MediaSliderConfiguration
│       ├── model/                          # Slider domain models (MetaDataType, etc.)
│       ├── transformations/                # Glide image transformations
│       ├── util/                           # LoadMore type, MetaDataConverter, listeners
│       └── view/                           # MediaSliderView (ExoPlayer/Media3-backed)
├── .planning/                              # GSD planning artifacts (phases, research, codebase docs)
├── gradle/, gradlew, settings.gradle       # Gradle wrapper/build config (2 modules: :app, :mediaslider:mediaslider)
└── to3.md                                  # Prior Immich v3.0.0 API-compatibility research notes
```

## Directory Purposes

**`app/src/main/java/nl/giejay/android/tv/immich/api`:**
- Purpose: All communication with the Immich REST server.
- Contains: `ApiClient.kt` (business-level façade), `ApiClientFactory.kt` (OkHttp setup), `AuthenticationClient.kt`, `service/ApiService.kt` (Retrofit endpoint interface), `model/*.kt` (Gson DTOs matching Immich API responses), `util/ApiUtil.kt` (response/error handling + URL builders), `interceptor/ResponseLoggingInterceptor.kt`, `util/UnsafeOkHttpClient.kt` (self-signed cert support).
- Key files: `api/ApiClient.kt`, `api/service/ApiService.kt`, `api/util/ApiUtil.kt`.

**`app/src/main/java/nl/giejay/android/tv/immich/shared/fragment`:**
- Purpose: Generic, reusable Leanback fragment base classes shared across all list/grid screens.
- Contains: `GridFragment.kt` (low-level Leanback vertical grid wiring, adapted from AOSP sample code), `VerticalCardGridFragment.kt` (generic `<ITEM>` fetch/paginate/sort/filter/navigate template).
- Key files: `shared/fragment/VerticalCardGridFragment.kt` — the base class new list screens should extend.

**`app/src/main/java/nl/giejay/android/tv/immich/shared/prefs`:**
- Purpose: Typed, observable settings/auth-state storage on top of Android `SharedPreferences`.
- Contains: `PreferenceManager.kt` (singleton), `Pref.kt`/`EnumWithTitle.kt`/`LivePreference.kt`/`LiveSharedPreferences.kt` (typed preference framework), `Preferences.kt` (all concrete preference key declarations), enums (`ContentType.kt`, `PhotosOrder.kt`, `AlbumsOrder.kt`).
- Key files: `shared/prefs/PreferenceManager.kt`, `shared/prefs/Preferences.kt`.

**Feature packages (`album`, `assets`, `auth`, `home`, `people`, `settings`, `screensaver`, `slider`, `card`):**
- Purpose: One package per user-facing feature/screen area; each contains its `Fragment`(s) and any feature-specific presenter/adapter classes.
- Contains: `*Fragment.kt` classes, feature-local presenters (e.g. `card/CardPresenter.kt`, `home/ImmichRowPresenter.kt`).
- Generated: Navigation directions classes (`*Directions`, `*Args`) are generated by the Jetpack Navigation Gradle plugin from `app/src/main/res/navigation/nav_graph.xml` — not checked in as source but referenced throughout (e.g. `HomeFragmentDirections`, `AlbumDetailsFragmentDirections`).

**`app/src/main/res`:**
- Purpose: Standard Android resources — layouts (Leanback fragment layouts), values (strings, styles), navigation graph, drawables/animators for TV UI.
- Key files: `res/navigation/nav_graph.xml` (all screen routing), `res/layout/*.xml`.

**`app/src/test/java`:**
- Purpose: JVM unit tests, mirroring `src/main/java` package structure. Focus areas found: `api/model` (DTO deserialization/tolerance tests), `api/util` (error handling tests), `coroutines` (async test helpers), `album`.
- Key files: `app/src/test/java/nl/giejay/android/tv/immich/api/util/*Test.kt`, `app/src/test/java/nl/giejay/android/tv/immich/api/model/*Test.kt`.

**`mediaslider/mediaslider`:**
- Purpose: Standalone, Immich-agnostic Gradle module implementing the full-screen photo/video slideshow engine, consumed both by the in-app asset viewer and the `ScreenSaverService`.
- Contains: `view/MediaSliderView.kt` (ExoPlayer/Media3-backed rendering), `config/MediaSliderConfiguration.kt` (all slider behavior parameters), `adapter/*` (slide items, alignment, metadata rendering), `util/LoadMore.kt` (pagination callback contract consumed by app code).
- Key files: `mediaslider/mediaslider/src/main/kotlin/nl/giejay/mediaslider/config/MediaSliderConfiguration.kt`.

**`.planning`:**
- Purpose: GSD workflow planning artifacts — phases, research notes, this codebase documentation.
- Generated: Yes (by GSD tooling). Committed: Yes.

## Key File Locations

**Entry Points:**
- `app/src/main/java/nl/giejay/android/tv/immich/MainActivity.kt`: App launcher Activity, NavGraph host.
- `app/src/main/java/nl/giejay/android/tv/immich/ImmichApplication.kt`: `Application` subclass, process-level init.
- `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt`: Android TV `DreamService` (screensaver) entry point, independent of `MainActivity`.

**Configuration:**
- `app/src/main/java/nl/giejay/android/tv/immich/shared/prefs/Preferences.kt`: All app preference key definitions (host, API key, sorting/filter defaults, slider behavior).
- `app/src/main/AndroidManifest.xml`: Activity/service declarations, permissions, deep-link intent filters.
- `app/build.gradle.kts`, `build.gradle`, `settings.gradle`: Gradle module/dependency configuration.

**Core Logic:**
- `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt`: All Immich REST business logic (search, albums, people, folders, pagination, filtering).
- `app/src/main/java/nl/giejay/android/tv/immich/shared/fragment/VerticalCardGridFragment.kt`: Generic paginated grid controller reused by most screens.

**Testing:**
- `app/src/test/java/nl/giejay/android/tv/immich/`: JVM unit tests, package-mirrored to `src/main/java`.

## Naming Conventions

**Files:**
- One public class/object per file, file name matches the type name exactly (standard Kotlin convention) — e.g. `ApiClient.kt` contains `class ApiClient`.
- Fragment files suffixed `Fragment` (`AlbumFragment.kt`, `PeopleFragment.kt`, `HomeFragment.kt`).
- Presenter files suffixed `Presenter`/`PresenterSelector` (`CardPresenter.kt`, `CardPresenterSelector.kt`, `ImmichRowPresenter.kt`).
- Test files suffixed `Test` and placed in the mirrored package under `src/test/java` (e.g. `ApiUtilTest.kt` pattern under `api/util`).

**Directories:**
- Lowercase, singular-or-plural feature nouns matching the domain concept (`album`, `assets`, `people`, `auth`, `settings`) — not always consistently singular/plural, follow the existing sibling directory's convention when adding a new feature area.
- `shared/` holds cross-feature reusable code, further subdivided by concern (`fragment`, `prefs`, `presenter`, `util`, `viewmodel`, `guidedstep`, `donate`).

## Where to Add New Code

**New Feature Screen (list/grid of items):**
- Primary code: new package under `app/src/main/java/nl/giejay/android/tv/immich/<feature>/`, with a `Fragment` extending `shared.fragment.VerticalCardGridFragment<ITEM>` (or `GenericAssetFragment` if `ITEM = Asset`).
- Wire into navigation: add a destination to `app/src/main/res/navigation/nav_graph.xml` and, if reachable from the home screen, add a `Header` entry in `home/HomeFragment.kt`'s `HEADERS` list.
- Tests: `app/src/test/java/nl/giejay/android/tv/immich/<feature>/`.

**New API Endpoint:**
- Add the Retrofit method to `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt`.
- Add any new DTOs to `app/src/main/java/nl/giejay/android/tv/immich/api/model/`.
- Add a business-level wrapper method to `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt`, using `ApiUtil.executeAPICall` for consistent error handling.
- Tests: `app/src/test/java/nl/giejay/android/tv/immich/api/model/` (DTO parsing) and `api/util/` (error-path behavior).

**New Preference/Setting:**
- Declare the typed key in `app/src/main/java/nl/giejay/android/tv/immich/shared/prefs/Preferences.kt`, following the existing `Pref<T>` declarations.
- Read via `PreferenceManager.get(KEY)`; observe via `PreferenceManager.subscribeMultiple`/`observeKey` if the UI needs to react to changes live.

**Utilities:**
- Shared, feature-agnostic helpers: `app/src/main/java/nl/giejay/android/tv/immich/shared/util/`.
- Slider-specific helpers belong in the `mediaslider` module (`mediaslider/mediaslider/src/main/kotlin/nl/giejay/mediaslider/util/`), not in `app`.

## Special Directories

**`app/src/main/res/navigation`:**
- Purpose: Single Jetpack Navigation graph (`nav_graph.xml`) defining every screen destination and the generated `*Directions`/`*Args` classes used throughout the app for navigation.
- Generated: `*Directions`/`*Args` classes are generated at build time from this XML (not checked in as `.kt` source).
- Committed: The XML itself is committed; generated Kotlin classes are not.

**`app/build/`, `mediaslider/mediaslider/build/`, `.gradle/`, `.kotlin/`:**
- Purpose: Gradle/Kotlin build output and caches.
- Generated: Yes.
- Committed: No (build artifacts; not for source review).

**`.planning/codebase`:**
- Purpose: This directory — GSD-generated architecture/structure/tech/quality reference docs for AI-assisted planning.
- Generated: Yes (by `/gsd-map-codebase`).
- Committed: Yes.

---

*Structure analysis: 2026-07-03*
