# Coding Conventions

**Analysis Date:** 2026-07-03

## Naming Patterns

**Files:**
- One top-level public class/interface per file, file name matches the type name (e.g. `ApiUtil.kt` contains `object ApiUtil`, `Asset.kt` contains `data class Asset`).
- Some model files group multiple small related `data class`/extension declarations together (e.g. `ImmichErrorResponse.kt` holds `ImmichValidationError`, `ImmichErrorResponse`, and the `toDisplayMessage()` extension function).

**Classes/Objects:**
- Suffix-based role naming is used consistently:
  - `*Fragment` (24 occurrences) — Leanback UI screens, e.g. `app/src/main/java/nl/giejay/android/tv/immich/album/AlbumDetailsFragment.kt`
  - `*Presenter` (6) — Leanback row/card presenters, e.g. `app/src/main/java/nl/giejay/android/tv/immich/card/CardPresenter.kt`
  - `*Service` (4) — Retrofit API interfaces and Android services, e.g. `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt`, `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt`
  - `*Client` (3) — API wrapper classes, e.g. `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt`
  - `*Util`/`*Util.kt` (3) — stateless helper objects, e.g. `ApiUtil`, `Utils.kt`
  - `*ViewModel` — Android Architecture ViewModels, e.g. `app/src/main/java/nl/giejay/android/tv/immich/shared/viewmodel/KeyEventsViewModel.kt`
  - `*Response`/`*Dto`-style DTOs mirror Immich server response shapes, e.g. `SearchAssetResponseDto`, `SearchResponse`, `AlbumResponseDto` naming lineage in `api/model`
- Stateless helper/utility logic uses Kotlin `object` singletons (`ApiUtil`, not a class with static methods).

**Functions:**
- camelCase, verb-first: `getThumbnailUrl`, `executeAPICall`, `parseErrorBodySafely`, `logCorrelationId`.
- Private helper functions are marked `private fun` and kept file-local (see `ApiUtil.parseErrorBodySafely`, `ApiUtil.logCorrelationId`).

**Variables:**
- camelCase throughout; no Hungarian notation.
- Nullable API/DTO fields are typed with `?` rather than given non-null defaults, matching the "DTO tolerance" pattern established in phase 1 (see `api/model/Asset.kt` — `deviceAssetId: String?`, `people: List<Person>?`, `tags: List<Tag>?`).

**Types (DTOs):**
- Kotlin `data class` per Immich DTO, field names mirror the server JSON field names exactly (no `@SerializedName` remapping observed) so Gson can deserialize by convention.
- Nullable-by-default modeling for any field not proven always-present by the OpenAPI spec (documented precedent in `CLAUDE.md` and enforced by `DtoV3CompatibilityTest`).

## Code Style

**Formatting:**
- No `.editorconfig`, detekt, ktlint, or other linter/formatter config file present in the repo — formatting is not automated or enforced by tooling; follow existing file conventions manually (4-space indent, trailing commas not used, braces on same line as declaration).

**Linting:**
- Android Lint is configured minimally in `app/build.gradle`: `lint { disable "NullSafeMutableLiveData" }`. No ktlint/detekt Gradle plugin present.

## Import Organization

**Order:**
- Imports are alphabetically sorted, one import per line, no wildcard imports observed (`import nl.giejay.android.tv.immich.api.model.Album` style rather than `import nl.giejay.android.tv.immich.api.model.*`).
- No blank-line grouping between stdlib/third-party/project imports — flat alphabetical list per file (see `api/service/ApiService.kt`).

**Path Aliases:**
- None (plain Kotlin/Android package imports; no module aliasing).

## Error Handling

**Patterns:**
- Network/API-layer errors use `arrow.core.Either<String, T>` (Arrow's functional Either) rather than exceptions for expected failure paths — 19 files reference `arrow.core.Either`. Canonical example: `ApiUtil.executeAPICall()` in `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt`, which returns `Either.Left(message)` for non-2xx/permission errors and `Either.Right(body)` on success.
- `try/catch` is used sparingly (13 occurrences project-wide) and reserved for genuinely exceptional/unexpected conditions (parsing failures, IO, JSON errors), not for expected HTTP error codes — those are handled via the `when (code)` branch structure in `ApiUtil.executeAPICall`.
- Response bodies are read exactly once. `ApiUtil.executeAPICall` explicitly guards the 403 case to call `res.errorBody()?.string()` a single time and reuse the string — a regression test locks this in (`ApiUtilTest` — "reads body once").
- JSON parsing failures during error-body parsing are caught and degrade to a fallback string rather than propagating (`ApiUtil.parseErrorBodySafely` swallows `Exception`, logs via `Timber.w`, returns `null`).
- Structured Immich v3 validation errors (`{message, errors[]}`) are modeled with `JsonElement?`/`List<ImmichErrorResponse>` typed loosely (not strict `String`/`List<String>`), then normalized through the `JsonElement?.toDisplayMessage()` extension in `api/model/ImmichErrorResponse.kt`, which safely handles primitive, array, null, and unexpected-object shapes without throwing.
- Generic `catch (e: Exception)` blocks always log via `Timber` before swallowing or converting to a user-facing message — never silently swallowed without a log line (see `ApiUtil.executeAPICall`, `ScreenSaverService.kt:145`).

## Logging

**Framework:** `timber.log.Timber` (36 call sites across `app/src/main`).

**Patterns:**
- `Timber.e(exception, "message")` for caught exceptions that represent failures (e.g. `ApiUtil.executeAPICall`'s catch blocks).
- `Timber.w(exception, "message")` for recoverable/expected parse failures (`ApiUtil.parseErrorBodySafely`).
- `Timber.d("message")` for diagnostic/trace-level info, e.g. logging the `X-Correlation-ID` response header (`ApiUtil.logCorrelationId`).
- No direct `Log.*` (android.util.Log) calls should be introduced — always go through Timber for consistency with existing call sites.

## Comments

**When to Comment:**
- Comments are sparse and reserved for non-obvious rationale, not restating code. Existing code has almost no inline comments; new code should follow the project CLAUDE.md guidance ("only add comments when the WHY is non-obvious").
- License headers (Apache 2.0, "Copyright 2020 Google LLC") appear at the top of several files carried over from the Android TV Leanback sample template (e.g. `build.gradle`, `CoroutinesTestRule.kt`) — do not remove from files that already have them; do not add to new files unless following the same historical pattern.

**KDoc:**
- Minimal usage; one example is a `/** ... */` block doc comment on `CoroutinesTestRule` explaining its purpose. Not a widespread convention — most classes/functions have no doc comments.

## Function Design

**Size:** Functions are generally short and single-purpose (most under ~20 lines); `ApiUtil.executeAPICall` is a representative "larger" function at ~25 lines due to the branching error-handling logic.

**Parameters:** Suspend functions and lambdas are used for API call wrapping, e.g. `executeAPICall(expectedStatus: Int, handler: suspend () -> Response<T>)` — generic `<T>` typed wrapper around Retrofit calls, avoiding per-endpoint duplication of status/error handling.

**Return Values:** Prefer `Either<String, T>` over throwing for API-layer functions that can fail in an expected way (auth errors, permission errors, wrong status codes); prefer nullable types (`T?`) for "may not be present" data fields rather than sentinel values.

## Module Design

**Package structure:** Feature-based packages under `nl.giejay.android.tv.immich` (e.g. `album`, `assets`, `auth`, `people`, `screensaver`, `settings`, `slider`, `home`, `card`), plus cross-cutting `api` (network layer: `api/model`, `api/service`, `api/util`, `api/interceptor`) and `shared` (cross-feature utilities: `shared/util`, `shared/viewmodel`, `shared/prefs`, `shared/presenter`, `shared/fragment`, `shared/guidedstep`, `shared/donate`).

**Exports:** No explicit public API surface/barrel files — Kotlin visibility modifiers (`private`, default `public`) are used directly; `object` singletons (`ApiUtil`, `PreferenceManager`) act as the de facto module entry points for utility functions.

**DTOs vs domain models:** API DTOs in `api/model` are used directly as the app's working data model in most fragments/presenters (no separate domain-model mapping layer observed) — when adding new DTO fields, ensure nullability matches the actual Immich v3 OpenAPI contract rather than assuming presence.

---

*Convention analysis: 2026-07-03*
