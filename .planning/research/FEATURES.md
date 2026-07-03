# Feature Research

**Domain:** Existing-app API-compatibility migration (Android TV Immich client → Immich v3.0.0+ server)
**Researched:** 2026-07-03
**Confidence:** HIGH (grounded directly in current codebase, not just the training-data description of Immich's API changes)

## Grounding: What The App Actually Does Today

Before categorizing, a few codebase facts materially change the risk profile assumed by `to3.md`:

- **Album listing already ignores `shared`.** `ApiService.listAlbums()` (`app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt`) only sends `assetId`, no `shared` param at all. `AlbumFragment` renders one flat list of all albums the API key can see — there is no "My Albums" vs "Shared Albums" UI split today. `Album.kt` has no `shared`/`isShared`/`isOwned`/`owner` field.
- **Album detail/slideshow is already paginated via `search/metadata`**, not `album.assets`. `AlbumDetailsFragment.loadItems()` calls `apiClient.listAssets(page, pageCount, albumIds=[albumId])`, which is page-cursor driven by the Leanback grid (`GridFragment`/`VerticalCardGridFragment`), not an eager load-everything call. `to3.md`'s core "album.assets removed" migration item is **already the app's existing architecture** — this considerably reduces effort/risk versus what `to3.md` assumes for this specific codebase.
- **One eager exception exists:** `ApiClient.listAssetsFromAlbum()` loops all pages into memory in one call. It is used only for the "exclude assets in album" preference filter (an internal helper, not user-facing browsing/slideshow) — low visibility, low urgency to re-architect.
- **Screensaver already does incremental, per-album lazy pagination** (`ScreenSaverService.loadNextBuckets()`, page size 20, one page fetched per album per "batch," tracked via `albumPages` map, backed by `MediaSliderView`'s `LoadMore` callback contract). This is exactly the "prefetch next page before slideshow reaches the end" pattern `to3.md` recommends — it already exists.
- **No `duration` field exists anywhere in the app.** `Asset.kt` has no `duration` property, and no `duration` is read/displayed/rendered anywhere in the codebase (`grep` for `duration` returns zero Kotlin hits). Video playback uses ExoPlayer/media3 with the video URL only; the player derives its own duration from the media stream, not from the API DTO. **The v3 `duration` nullable-numeric-ms change is a non-issue for this app** unless a new duration display is desired (out of scope for a compat migration).
- **No visibility/archived/trashed filtering exists today.** No `isArchived`, `isTrashed`, or `visibility` field/param is referenced anywhere in the codebase. Today's behavior is whatever the pre-v3 server defaulted to for `search/*` without an explicit `visibility` param (historically: timeline-only, excluding archived/trashed). This means the v3 default-visibility-widening change is a **silent regression risk**, not a hypothetical one — nothing in the app currently guards against it.
- **Error handling today is a raw string match on the response body**, not JSON parsing (`ApiUtil.executeAPICall`): it does `res.errorBody()?.string()?.contains("required permission: all")` for a 403, and otherwise surfaces `"Invalid status code from API: $code"` or an exception message. There is no `{message, errors}` object parsing and no `X-Correlation-ID` header capture at all today.

## Feature Landscape

### Table Stakes (Must Work Identically After Migration)

These are existing user-facing behaviors that must not regress. "Complexity" here is the cost to preserve current behavior under the v3 API, not to build net-new.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Album listing shows the same set of albums as before (owned + shared, undifferentiated) | Existing behavior; users have never had a "my albums vs shared" split | LOW | No `isShared`/`isOwned` UI change needed. Confirm `GET /albums` with no filter params still returns the full visible set on v3 (i.e. omitting `isShared`/`isOwned` behaves like omitting the old `shared` param — likely, but verify against a live v3 server since this is an inference, not confirmed via docs). If it does not, add `isOwned=null`/no filter explicitly, not a UI redesign. |
| Album detail screen loads and paginates assets correctly | Core browsing feature; already implemented via `search/metadata` | LOW–MEDIUM | Architecture unchanged; only the `Asset`/`SearchResponse` DTO field shapes need updating (removed fields tolerated as nullable, `width`/`height` as `Int`). Verify `nextPage` cursor semantics unchanged in v3 (`SearchAssetResponseDto.nextPage`). |
| Slideshow over an album plays smoothly for large albums (100s–1000s of assets) | Users with large libraries expect slideshow to start fast and not stall/OOM | LOW | Already lazy-paginated by the Leanback grid feeding the slider; no new prefetch logic required. Main risk is a DTO parse crash killing the whole request, not a pagination redesign — see Pitfall in dependencies below. |
| Screensaver (album-based and random/recent-based) runs without crashing on a v3 server | Screensaver runs unattended; a crash there is the worst-case failure mode named explicitly in PROJECT.md constraints | LOW–MEDIUM | Pagination/prefetch already correct (`loadNextBuckets`, page size 20). Needs: (a) DTO tolerance for v3 `Asset`/`Album` shape, (b) confirm error fallback path (`catch (e: Exception)` → toast + `finish()`) still triggers cleanly on v3 error responses instead of throwing an unhandled parse exception first. |
| Recent / random / seasonal / similar-time-period photos return "normal" photos only | Users have never seen archived/trashed/locked assets in these views; introducing them post-migration would look like a bug ("why is this old deleted photo in random?") | MEDIUM | Requires **actively deciding and sending an explicit visibility scope** on `search/metadata` and `search/random` calls (e.g. equivalent of old `timeline` default) since v3 no longer defaults there. This is a required behavior-preservation change, not optional — flagged as the single most important "table stakes" item most likely to be silently missed. |
| People screen still returns named people/faces the same way | Existing feature | LOW | `GET /people` endpoint untouched by the documented v3 changes; only downstream `Asset.people` field parsing needs DTO tolerance. |
| Video assets keep playing back correctly (playback URL, sound toggle) | Existing feature; core UX | LOW | No `duration` field used in-app, so the nullable-ms change is irrelevant. Verify only that `/assets/{id}/video/playback` URL construction and asset `type` field remain unchanged in v3 (both are untouched per the documented breaking changes). |
| App key permission the app is granted still works for every existing screen | Silent 403s or "invalid permission" would break the whole app for existing users on upgrade | LOW–MEDIUM | Confirm `search/metadata`/`search/random` calls are still covered by `asset.read` (or whatever scope covers search) on v3 — `to3.md` flags this as unconfirmed. Update README permission table only if scopes changed; this is a documentation/verification task, not new code. |
| Errors surface *something* useful instead of crashing or hanging | TV UX: remote-only input, no way to "read a stack trace" or retype text | MEDIUM | Minimum bar: parse the v3 `{message, errors}` shape well enough that the existing `"required permission: all"` string-match heuristic still fires (or replace it with a structured check), and any other error still degrades to the existing generic `"Invalid status code from API: $code"` / toast pattern. Not required: a new error-detail UI. |

### Differentiators (Nice-to-Have Improvements While Touching This Code)

Legitimate, low-risk improvements that naturally fall out of touching this code for the migration — but are optional polish, not required for correctness.

| Feature | Value Proposition | Complexity | Notes |
|---------|--------------------|------------|-------|
| Structured error parsing (`{message, errors}` → typed model) with `X-Correlation-ID` capture in logs | Better bug reports/diagnostics from users; correlationId lets maintainers match a user's crash to server-side logs | LOW–MEDIUM | Purely additive: replace the raw-string `executeAPICall` error path with a Gson-parsed `ImmichErrorResponse`, log the header. Does not need to change any UI-facing text beyond what exists today. |
| `ImmichCapabilities`/server-version detection layer | Enables clean dual v2/v3 support without scattering `if (serverVersion...)` checks; also lets diagnostics log "detected server v3.2.0" for support requests | MEDIUM | Valuable if dual v2/v3 compat (Key Decision in PROJECT.md) is pursued; skip if going v3-only. |
| Explicit `isOwned`/`isShared` fields plumbed into `Album` model (even if UI doesn't yet split them) | Cheap groundwork for a future "My Albums / Shared" filter or sort option, without committing to build the UI now | LOW | Add fields as nullable, unused by UI. Do not build filtering UI in this migration — see Anti-Features. |
| Replace eager `listAssetsFromAlbum()` (used for excluded-album filtering) with paginated iteration | Removes the one remaining unbounded "load everything" call in the codebase, consistent with the rest of the app | LOW–MEDIUM | Only matters if a user's excluded album is itself very large (1000s of assets); low real-world frequency, safe to defer. |

### Anti-Features (Do NOT Build Now)

Things that would be reasonable feature work in a *different* milestone but are explicitly out of scope for a v3-compat migration, per PROJECT.md's Out of Scope section and the "adaptation, not feature release" framing.

| Feature | Why It's Tempting | Why Problematic Right Now | Alternative |
|---------|--------------------|----------------------------|-------------|
| New "My Albums" vs "Shared Albums" UI split, now that `isShared`/`isOwned` are independently available | The API finally makes this easy/natural to build | Scope creep on a compat milestone; changes existing navigation/UX that current users are used to; needs design decisions (what happens to an album that's both owned and shared — one list or two?) that have nothing to do with fixing breakage | Add the fields to the DTO (Differentiator above) but leave album listing UI exactly as-is; revisit as its own feature milestone later |
| Displaying video duration in the UI | v3 conveniently exposes a clean `Long?` ms field, "might as well show it" | Not a compat requirement (nothing broke — the field was never used); adds new UI surface, string formatting, and edge cases (null duration, live/motion photos) unrelated to migration risk | Leave to a future "video UX polish" milestone |
| Deeper screensaver redesign (e.g. new fallback sources, richer error UI, new transition types) | Already touching screensaver code for DTO/error fixes, tempting to "improve while in there" | PROJECT.md explicitly calls this out of scope; screensaver reliability work should be resilience-only (don't crash, degrade gracefully) not new UX | Fix parsing/error resilience only; file UX ideas as separate backlog items |
| Full `places`/`tags` view, album search, or other README "Todo" items | Adjacent, already-tracked backlog items in README | Unrelated to v3 breakage; conflates migration PR with feature PR, harder to review/merge upstream | Keep as separate future PRs, as README already implies |
| Rebuilding pagination/prefetch architecture for album browsing or screensaver from scratch | "While we're in here, let's make it more robust" | Both are already correctly paginated/lazy — a rewrite risks introducing new bugs for no behavior change | Only patch DTO parsing and error handling within the existing pagination code paths |
| Exposing archived/trashed/locked assets anywhere in recent/random/seasonal as a "new feature" | v3's broader default visibility makes this newly possible with zero extra code | Users have never seen these assets in these views; silently changing this is a regression, not a feature, in a compat migration | Explicitly pin the pre-v3 visibility scope (see Table Stakes) so behavior is unchanged; if broader visibility is wanted later, make it an opt-in preference in a future milestone |

## Feature Dependencies

```
DTO tolerance (Asset/Album/SearchResponse v3 shape)
    └──blocks──> Album detail loading, slideshow, screensaver, recent/random/seasonal, people
                     (all read through the same Asset/Album models — one broken field crashes all of them)

Explicit visibility param on search/metadata + search/random
    └──required-for──> Recent/random/seasonal/similar-time-period behaving identically to pre-v3
                     (this is the one *new* behavior decision needed; everything else is DTO/parsing hygiene)

Error parsing update (structured {message, errors})
    └──enhances──> Screensaver crash resilience (its existing catch-all `Exception` handler
                     depends on parse failures not happening upstream in unexpected ways)
    └──enhances──> Permission-misconfiguration detection (existing 403 string-match heuristic)

isShared/isOwned field addition to Album model
    └──independent-of──> Album listing UI (no dependency — UI doesn't consume these fields today)
    └──enables (future, out of scope now)──> "My Albums vs Shared" UI split

Server version/capabilities detection layer
    └──enables──> Dual v2/v3 compatibility (only needed if that Key Decision is pursued)
    └──not required for──> v3-only correctness
```

### Dependency Notes

- **DTO tolerance blocks everything downstream:** because `Asset`/`Album`/`SearchResponse` are shared models consumed by album browsing, slideshow, screensaver, recent/random/seasonal, and people, a single unhandled removed/renamed field (e.g. Gson choking on an unexpected type for `width`/`height`) breaks nearly every screen in the app simultaneously. This should be the first phase and gets the broadest regression-test coverage.
- **Visibility scope is the one place genuinely new logic is required**, not just parsing hygiene — everything else in this migration is "make the existing DTOs/params match the new server contract," but default visibility requires an explicit design decision (what scope to pin) rather than a mechanical rename.
- **Error parsing enhances but does not block** screensaver/other resilience — the existing `catch (e: Exception)` fallbacks already exist and will catch a Gson parse failure; better error parsing just makes failures more diagnosable, it doesn't newly enable a currently-broken flow.
- **Capabilities/version-detection is only a dependency of the dual-compat decision**, not of v3 correctness itself — if the project chooses "v3-only branch" (to3.md Option A) this entire item drops out of scope for this milestone.

## MVP Definition

### Launch With (Phase 1 — compiles and runs correctly against Immich v3.0.0+)

- [ ] DTO tolerance for `Asset`, `Album`, `SearchResponse`/`SearchAssetResponseDto` v3 shapes (nullable removed fields, `width`/`height` as `Int`) — prevents crashes across every screen
- [ ] Explicit visibility scope sent on `search/metadata` and `search/random` calls so recent/random/seasonal/similar/album/people results match pre-v3 behavior (no archived/trashed/locked leakage)
- [ ] Album listing (`GET /albums`) verified to return the same album set with no/appropriate `isShared`/`isOwned` params — confirm no behavior change needed; add params only if omission changes results on a live v3 server
- [ ] Screensaver and album detail/slideshow verified against a real v3 server with a large album (findings above suggest architecture already correct — this is verification, not new code)
- [ ] Baseline error handling doesn't regress: existing 403/"required permission: all" detection and generic error toast still work against v3's `{message, errors}` shape

### Add After Validation (Phase 2 — robustness)

- [ ] Structured `{message, errors}` error model + `X-Correlation-ID` logging
- [ ] Unit tests: v3 DTO parsing, `SearchRequest` query construction, error parser (v2 and v3 shapes)
- [ ] `isShared`/`isOwned` added to `Album` model (unused by UI, groundwork only)
- [ ] Server version/capabilities detection layer, if dual v2/v3 compat is pursued

### Future Consideration (Later milestone, not this one)

- [ ] "My Albums" vs "Shared" UI split using `isShared`/`isOwned`
- [ ] Video duration display
- [ ] Screensaver UX redesign (new sources, transitions, richer error display)
- [ ] Places/tags view, album/asset search (pre-existing README backlog, unrelated to v3)

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|----------------------|----------|
| DTO tolerance (Asset/Album/SearchResponse) | HIGH (app-breaking if missed) | LOW–MEDIUM | P1 |
| Explicit visibility scope on search calls | HIGH (silent regression otherwise) | LOW–MEDIUM | P1 |
| Album listing isShared/isOwned verification | MEDIUM (likely no-op, but must verify) | LOW | P1 |
| Baseline error-handling regression check | HIGH (screensaver crash risk) | LOW | P1 |
| Structured error parsing + correlationId logging | MEDIUM (diagnosability) | LOW–MEDIUM | P2 |
| Unit test coverage for v3 parsing/error/query construction | MEDIUM (prevents future regressions) | MEDIUM | P2 |
| Capabilities/version detection layer | LOW–MEDIUM (only if dual-compat pursued) | MEDIUM | P2 |
| isShared/isOwned model groundwork | LOW (no UI value yet) | LOW | P3 |
| My Albums/Shared UI split | MEDIUM (future feature) | MEDIUM | P3 (defer) |
| Video duration display | LOW | LOW | P3 (defer) |

## Sources

- Direct codebase inspection (HIGH confidence, this repo, read 2026-07-03):
  - `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt`
  - `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt`
  - `app/src/main/java/nl/giejay/android/tv/immich/api/model/Album.kt`, `Asset.kt`, `SearchRequest.kt`, `SearchResponse.kt`
  - `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt`
  - `app/src/main/java/nl/giejay/android/tv/immich/album/AlbumFragment.kt`, `AlbumDetailsFragment.kt`
  - `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt`
  - `app/src/main/java/nl/giejay/android/tv/immich/slider/ImmichMediaSlider.kt`
  - `app/src/main/java/nl/giejay/android/tv/immich/shared/fragment/GridFragment.kt`
- `to3.md` (repo root) — pre-written migration analysis of Immich v3.0.0 breaking changes; treated as MEDIUM confidence for the *server-side* API changes (not independently re-verified against Immich's official v3 changelog in this research pass, since the task specifically asked for codebase-grounded feature categorization) but used as the source of truth for what changed API-side, per PROJECT.md's explicit instruction to treat it as canonical.
- `README.md` (repo root) — current feature list and documented API key permissions.
- `.planning/PROJECT.md` — milestone scope, constraints, out-of-scope boundaries.

---
*Feature research for: Immich-Android-TV v3 compatibility migration*
*Researched: 2026-07-03*
