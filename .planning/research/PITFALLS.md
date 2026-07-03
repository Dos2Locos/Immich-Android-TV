# Pitfalls Research

**Domain:** Third-party REST API client migration (Immich Android TV app → Immich server v3.0.0+)
**Researched:** 2026-07-03
**Confidence:** MEDIUM-HIGH (grounded in current codebase inspection + to3.md + general Retrofit/Gson/Kotlin migration experience; LOW confidence items flagged individually where no live v3.0.0 server was available to verify against)

**Codebase baseline used for this analysis** (read directly, not assumed):
- `app/src/main/java/nl/giejay/android/tv/immich/api/model/Asset.kt` — current `Asset` DTO has NO `duration`, `width`, `height`, `deviceId`, or `unassignedFaces` fields at all today. Only `deviceAssetId: String?` (already nullable).
- `app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchRequest.kt` — no `visibility` field exists today.
- `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt` — album assets already loaded via `POST /search` (not `album.assets`), with manual `while(true)` pagination loop in `listAssetsFromAlbum`.
- `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt` — error handling is a raw `errorBody()?.string()` substring check (`contains("required permission: all")`), not a deserialized error DTO. No `X-Correlation-ID` header reading exists today.

This matters: several pitfalls below are *not* hypothetical — they are precise gaps against what's actually in the repo, not against to3.md's illustrative (and partly aspirational) code samples.

---

## Critical Pitfalls

### Pitfall 1: Gson silently drops/nulls fields on type mismatch instead of throwing

**What goes wrong:**
When a Retrofit/Gson field's declared Kotlin type doesn't match the JSON value's actual type, Gson's default `TypeAdapter` behavior varies by type: for `String` fields receiving a JSON number, Gson typically coerces via `toString()` and succeeds silently; for primitive `Int`/`Long` fields receiving a JSON string that isn't numeric, Gson throws `JsonSyntaxException`/`NumberFormatException` at read time — but only when that field is actually deserialized, i.e., lazily, per-object, not per-response. A field typed as non-nullable `Int` in Kotlin that receives `null` from the server does NOT get caught by Gson's own validation — Gson happily assigns Java's default (`0`) into what Kotlin considers a "non-null" `Int`, silently violating Kotlin's null-safety guarantee (Gson uses reflection and bypasses constructor validation for missing/null primitives). This is the single most dangerous failure mode in this migration: it does not crash immediately, it corrupts data with `0`/`false`/empty values that surface only when acted upon later (video player receiving `duration = 0` may not crash but truncate playback silently, for example).

**Why it happens:**
Gson's reflective deserialization doesn't run Kotlin's constructor-level null checks. Kotlin's `data class Asset(val width: Int, ...)` constructor *would* throw `NullPointerException`/`IllegalStateException` if called normally with a null `Int`, but Gson bypasses the constructor via `Unsafe`/reflection field-setting for many adapter paths, so the null-safety contract is not actually enforced the way developers assume it is just because the Kotlin type says `Int` not `Int?`.

**How to avoid:**
1. For every field whose type is changing in v3 (`duration`, `width`, `height`), declare it **nullable** (`Long?`, `Int?`) in the Kotlin DTO — never non-nullable — until proven safe across both v2 and v3 servers.
2. Add a Gson `TypeAdapter`/`JsonDeserializer` only where a field's *JSON type itself* varies release-to-release (e.g., `duration` was a formatted string like `"00:01:23"` in older responses and becomes a millisecond `Long` in v3) — a plain nullable field is not enough here because Gson will throw on `"00:01:23"` into a `Long?` field. Write a custom deserializer that: tries `Long` first, falls back to parsing `HH:mm:ss` string format, falls back to `null` on any parse failure, and logs (not throws) on unexpected shapes.
3. Add a unit test per changed field using a captured/fabricated v3 JSON fixture (see Testing Pitfalls below) asserting the parsed value, and a second test using the *previous* (v2-shaped) fixture asserting no crash.
4. Never leave `width`/`height`/`duration` as non-nullable primitives in the DTO even if "v3 always sends them" — a future v3.x point release, a partially-processed asset (video still transcoding), or a v2 server in dual-compat mode can legitimately omit them.

**Warning signs:**
- Video assets play with `duration = 0` or `00:00` displayed instead of crashing — this is the silent-corruption case, much harder to catch than a crash.
- Thumbnails/grid layouts show 1x1 or stretched aspect ratios (indicates `width`/`height` defaulted to `0`).
- Crash reports show `JsonSyntaxException` only for a subset of assets (points to a format that varies per-asset, e.g., photos vs. videos having different `duration` shapes).

**Phase to address:** Phase 1 (minimal compat) — DTO nullability is foundational; must be correct before anything else is built on top. Custom deserializer for `duration` format-variance (if confirmed) can be Phase 2 if v2 support is being kept.

---

### Pitfall 2: Removed fields (`deviceId`, `deviceAssetId`, `unassignedFaces`) compile clean but crash or silently misbehave at runtime, not compile time

**What goes wrong:**
Kotlin's compiler cannot warn you that a server-driven field will stop appearing in JSON. If `deviceAssetId: String?` remains in the DTO (already nullable in this codebase) and the server simply omits the key, Gson leaves it `null` — this is actually the *safe* case since the type was already nullable and no code assumes non-null. The real risk is in code that *uses* `deviceAssetId` for business logic assuming it's always populated (e.g., de-duplication keys, cache keys, "same device" grouping logic) — that code compiles fine, runs fine, and silently produces wrong results (e.g., treats all v3 assets as being from the "same device" because the key is now always `null`, or a `null`-keyed map collapses multiple assets into one entry).

**Why it happens:**
Kotlin nullable types only protect against NPEs, not against "value is present but semantically meaningless now." A field going from `String` (populated) to `String?` (always null under v3) is not a type error, so nothing signals the change. `unassignedFaces` disappearing entirely is safer (compile error if referenced) *unless* it was typed as `List<Person>? = null` with a default, in which case removing the field from JSON just means it stays at its Kotlin default forever — again silent, not a crash.

**How to avoid:**
1. Grep the entire codebase for every reference to `deviceId`, `deviceAssetId`, and `unassignedFaces` before touching the DTO — this repo currently only has `deviceAssetId` in `Asset.kt`; confirm no other file reads it for logic (dedup, sort keys, cache keys). If any consumer treats it as a stable identifier, replace with `id` (the asset's own UUID) which is guaranteed present in both v2 and v3.
2. When a field becomes permanently `null` under v3, don't just leave it silently present in the DTO — either remove it from the Kotlin model entirely (forcing a compile error at every call site, which is the *desired* loud failure) or rename it clearly (e.g., `deviceAssetIdLegacy`) so future readers understand it's dead under v3.
3. Add a runtime assertion/log (debug builds only) if `deviceAssetId` is null but code path assumed it wouldn't be — helps catch latent assumptions during the v2→v3 test matrix pass.

**Warning signs:**
- Slideshow/screensaver shows duplicate photos or skips photos (symptom of a dedup/grouping key silently collapsing to `null` for all items).
- "Same device" or grouping-by-device features (if any) show everything grouped together under v3.

**Phase to address:** Phase 1 — must audit and either remove or convert to `id`-based logic before other v3 work builds on top of it. Phase 3 (PR quality) should include a comment/doc note on why the field was removed, for future maintainers.

---

### Pitfall 3: TV slideshow pagination — prefetch/backward-navigation race producing duplicates, gaps, or blank frames

**What goes wrong:**
This app already implements manual pagination for album assets (`listAssetsFromAlbum` loops `while(true)` accumulating pages 1..N into one list before returning) — that pattern is *not* a slideshow-time pagination pitfall today because it loads the whole album eagerly before starting playback. The actual pitfall arises when Phase 2 introduces **true incremental pagination** for large albums (per to3.md §14, "load next page as slideshow nears the end") to avoid loading e.g. a 5,000-photo album into memory on TV hardware (limited RAM, often 1-2GB usable on budget Android TV boxes/Fire TV Stick-class devices). Once pagination becomes lazy/incremental, three concrete failure modes appear:
1. **Off-by-one at page boundary:** if "page" is 1-indexed vs. the slideshow's internal 0-indexed position tracker, the last item of page N and first item of page N+1 can either duplicate or be skipped depending on which index math is used to decide "have we consumed this page."
2. **Backward navigation race:** TV remote D-pad "previous" pressed near a page boundary while "load next page" is in-flight can cause the incoming page's items to be appended after the user has already navigated backward past where they were, producing a jarring jump-forward when the fetch resolves, or duplicate slides if the append logic doesn't check "are these IDs already in the list."
3. **`nextPage` cursor semantics:** `SearchAssetResponseDto.nextPage` (already in this codebase as a `String?` cursor, not a page number) must be carried forward verbatim, not recomputed as `currentPage + 1` — the existing `listAssetsFromAlbum` loop actually does the correct cursor-following via `nextPage == null` termination, but any *new* incremental-pagination code for the slideshow must reuse that cursor field, not reintroduce integer-page increment logic (which to3.md's own pseudocode in §14 implies with "size 100, page N+1" language — this is a subtle regression risk if copied literally).

**Why it happens:**
Slideshow/carousel UI state (current index) and data-loading state (which pages are fetched) are two different state machines; without a single source of truth (e.g., dedup by asset `id` on every append, and a monotonic "furthest loaded position" rather than "current page number"), they drift under concurrent user input and async fetches — which is exactly the kind of interaction that's easy on a phone touch UI (no continuous D-pad repeat) but common on a TV remote where users hold the "rewind" button through several items rapidly.

**How to avoid:**
- Always dedup by `Asset.id` when appending a new page's items to the in-memory list (`if (!existingIds.contains(it.id))`) — cheap insurance against any race producing a duplicate.
- Use the `nextPage` cursor returned by the API (already modeled), never reconstruct pagination from a locally-incremented integer.
- Debounce/guard "load next page" so only one fetch is in-flight at a time (e.g., a `Mutex` or an `isLoading` flag checked before triggering a new fetch); ignore fast repeated triggers from rapid remote-control input.
- Cap prefetch to 1 page ahead (not "load everything within N pages") on TV — memory pressure from Glide-decoded bitmaps for images that are pre-fetched-but-not-yet-shown is a bigger risk on TV hardware than the network round-trip cost of fetching one page at a time.
- For backward navigation, keep already-loaded pages in memory (don't evict) rather than trying to re-derive a "previous page" fetch — TV slideshows are typically bounded in total size (recent/random/album), so keeping all loaded assets metadata (not full-res bitmaps) in memory is usually cheap; only decoded images need eviction (handled by Glide's own cache, not app pagination logic).

**Warning signs:**
- Same photo appears twice in a row during slideshow playback.
- Slideshow appears to "skip" a photo when crossing a page-size boundary (test with a page size deliberately small, e.g., 5, against an album with 12+ items, to force multiple boundary crossings quickly).
- Rapid remote button-mashing (fast-forward/rewind) during a slideshow near a boundary causes a visible stutter/blank frame.

**Phase to address:** Phase 2 (robust compatibility) — this only becomes a real risk once true incremental pagination replaces the current eager-load-then-play pattern. Phase 1 can ship with the existing eager-load approach for albums up to a reasonable size cap (document the cap) without hitting this pitfall at all; flag pagination-during-playback as deferred to Phase 2 explicitly so Phase 1 isn't blocked trying to solve it prematurely.

---

### Pitfall 4: Search `visibility` default-behavior change silently includes archived/trashed/locked assets

**What goes wrong:**
Confirmed against this codebase: `SearchRequest.kt` today has **no `visibility` field at all**. Every current search call — recent, random, seasonal, people, album assets — omits `visibility` entirely. Per Immich's v3 migration guidance (as summarized in to3.md §6), the pre-v3 default when `visibility` was omitted was `timeline` (i.e., archived/trashed assets excluded by default); the v3 default when omitted is "any visibility the caller is permitted to see" (broader, only excluding `locked` assets when the API-key session isn't elevated). This means: the moment the server is upgraded to v3, with zero code changes on the app side, "recent photos," "random photos," and "seasonal photos" screens can start silently surfacing archived and/or trashed assets that the user explicitly hid — a behavior regression that ships without any error, crash, or exception. This is arguably the highest silent-risk item in the whole migration precisely because nothing breaks — it just becomes wrong.

**Why it happens:**
Server-side default value changes are invisible to client code that never set the parameter explicitly in the first place — there is no compiler, type system, or runtime signal that a server-side default changed. The client has to know to ask.

**How to avoid:**
- Add `visibility: String? = null` to `SearchRequest` in this migration, and explicitly pass `visibility = "timeline"` for every call site that represents "normal photo browsing" (recent, random, seasonal, folder browsing, screensaver) to reproduce pre-v3 behavior.
- Explicitly decide (don't default-assume) what album asset listing should send: to3.md flags this as untested ("probar si `albumIds` necesita o no `visibility`") — verify empirically that sending `visibility="timeline"` alongside `albumIds` doesn't exclude assets that were deliberately archived-but-kept-in-an-album (a real Immich usage pattern), since album membership and archive status are orthogonal in Immich's data model.
- For any future "show archived" or "show trashed" feature (if ever added), require `visibility` to be set explicitly per call, never rely on omission-as-a-filter.

**Warning signs / concrete test cases to catch this:**
1. **Archived-asset leak test:** archive a distinctive test photo on the Immich server, then hit "recent photos" / "random photos" screens — the archived photo must NOT appear. This is a functional regression test, not just a unit test — requires a live server (or a mocked `search/metadata` response fixture where the mock server asserts the request body contains `visibility: "timeline"` and returns a fixture excluding the archived item; a second fixture representing "what if we forgot to send visibility" that includes the archived item, used to assert the *request*, not just parse the response).
2. **Trashed-asset leak test:** same as above but with a soft-deleted (trashed, not yet permanently deleted) asset.
3. **Unit test on request construction:** assert every existing call site (`recentAssets`, `similarAssets`/seasonal, `listAssets` for people, `listAssetsFromAlbum`) builds a `SearchRequest` with `visibility` explicitly non-null — a static/unit-level check that's cheap to run in CI without a live server, and would have caught this class of bug immediately.

**Phase to address:** Phase 1 (minimal compat) — this is not a "nice to have for robustness," it's a data-correctness regression that would embarrass the app on day one of talking to a real v3 server. Should be one of the very first changes, alongside DTO nullability.

---

### Pitfall 5: Server version detection — false positives/negatives and unknown-future-version handling

**What goes wrong:**
Two distinct failure directions:
1. **False negative (treating v3 as v2):** if version detection parses only `major.minor` and a server reports something unexpected (missing `/server-info`/`/server/version` endpoint response shape, a build with a non-semver tag, or a self-hosted fork/proxy that mangles the response), the app may fall back to "assume v2," sending the old `shared` param and old (embedded-assets) album flow against a v3 server that has already removed those fields — producing the exact crashes/silent-corruption bugs this migration is meant to prevent, but now gated behind a *wrong* detection result instead of missing compat code entirely. This is worse than having no detection layer, because it creates false confidence ("we have version detection, so we're safe") while the detection itself is the weak link.
2. **False positive / unknown-future-version (v3.1, v4.0 not yet seen):** if capability flags are derived from a hardcoded `if (major >= 3)` check (as in to3.md §9's proposed `ImmichCapabilities` logic), this is actually the *safer* direction — a future v3.1/v3.2 minor bump correctly continues to match `major >= 3` and inherits v3 capabilities, which is very likely correct since minor versions shouldn't reintroduce v2-era breaking changes. The real unknown is **v4.0**: a hardcoded `major >= 3` check will silently treat a hypothetical v4 server as "just v3 compat," which may or may not be safe depending on what v4 changes — the app has no way to know it's making an assumption here.

**How to avoid:**
- Do NOT gate capability flags on exact version-string matching (fragile to any format quirk) — use numeric major-version comparison (`major >= 3`) as to3.md proposes, which degrades gracefully forward (future minors/majors keep the newest known capability set rather than crashing or reverting to old behavior).
- On version-detection *failure* (endpoint unreachable, unparseable response, network error), do **not** silently default to v2-compat — that's the dangerous direction (old code path against a new server). Instead, default to the **newest known compat mode** (v3) with a warning logged, since a modern self-hosted Immich install is far more likely going forward than an old v2.x holdout, and the v3 code path degrades more gracefully if wrong (e.g., a v2 server ignoring an unknown `isOwned` query param usually just ignores it, vs. a v3 server given `shared` receiving an unrecognized param that may or may not error).
- Actually verify the assumption above against the real API before committing to it — Immich's Retrofit `@Query` params are typically ignored if unrecognized (query params, not body fields), but the `album.assets`-removed case is NOT similarly forgiving: if the app assumes v2 and expects `album.assets` in the response but talks to a v3 server, that field is simply absent (nullable-safe) and album detail would render empty rather than crash — this is actually a *silent empty state*, not a crash, and needs its own explicit "album has 0 assets in response AND server appears to support search/metadata → try that as fallback" logic rather than trusting version detection alone.
- Add a "capabilities probe" fallback in addition to (not instead of) version-number detection: if a v2-code-path album-assets response comes back with `assets` absent/null, immediately retry via `search/metadata` before showing an empty album to the user. This makes the app resilient to version-detection mistakes rather than fully dependent on getting detection right.
- Log detected version + derived capability flags at startup (debug/verbose) so field reports of "wrong behavior" can be correlated to what the app *thought* the server was.

**Warning signs:**
- Empty album detail screens against a server that's known (manually verified) to have assets in it — points to a version-detection-driven wrong code path being taken silently.
- Server info endpoint occasionally returns unexpected schema for beta/RC server builds (Immich pre-releases sometimes ship ahead of stable version-string conventions) — worth testing against an RC/beta tag if available, not just stable major.0.0 releases.

**Phase to address:** Phase 2 (robust compat) for the full capability-flag system and fallback probing; Phase 1 can ship with a v3-only path (per to3.md Option A) with no version detection at all, deferring the dual-compat complexity — this is a legitimate, lower-risk way to hit a Phase 1 milestone without building the detection layer prematurely.

---

### Pitfall 6: Error-body parsing assumes a shape (`message` as string vs. list) and header lookup assumes case

**What goes wrong:**
Confirmed against this codebase: today's error handling in `ApiUtil.executeAPICall` does NOT deserialize the error body into any DTO — it does a raw substring `contains()` check on the error body text. This is actually accidentally safe against the `message`-type-change problem (a string-vs-list JSON shape) because no structural parsing happens yet. The pitfall is introduced the moment Phase 2 adds a structured `ImmichErrorResponse` DTO (per to3.md §8) with a `message: String?` field: NestJS-family backends (which Immich's server is built on, per its Nest.js + class-validator architecture) commonly return `message` as a `string` for simple errors but as a `string[]` (array) for `class-validator` validation errors (one message per failed field) — if the DTO types `message` as `String?` and Gson receives a JSON array for that field, this throws `JsonSyntaxException` (Gson does NOT coerce array→string), which is a **loud** crash, but it happens specifically on the validation-error path — meaning your error handling code crashes while trying to report an error to the user, which is a particularly bad user experience (double failure) and easy to miss in manual testing since triggering validation errors requires deliberately malformed requests, not everyday usage.

Separately, HTTP header lookups: OkHttp's `Headers` class **is** case-insensitive by design (`Headers.get(name)` performs case-insensitive lookup per HTTP spec, confirmed OkHttp behavior) — so `response.headers()["X-Correlation-ID"]` vs `response.headers()["x-correlation-id"]` both work correctly in OkHttp itself. The actual pitfall is not case-sensitivity in OkHttp, but (a) forgetting the header may be entirely **absent** on non-v3 servers or on responses that didn't go through the correlation-ID-injecting middleware (e.g., a raw network-level failure that never reaches the app-level interceptor, or a reverse-proxy stripping non-standard headers), and (b) reading it only from `errorBody`/exception paths and forgetting to also capture it on the *successful*-but-slow-diagnostic-value cases, or reading it from the wrong `Response` object when Retrofit's `Response<T>` wraps both a raw OkHttp response and a parsed body (must call `.raw().headers()` or `.headers()` on the Retrofit `Response`, not attempt to read it off the parsed body model).

**How to avoid:**
- Model `message` as `JsonElement` (raw, Gson-native type) rather than `String?` or `List<String>?`, then write a small helper that normalizes: `JsonArray` → join with `", "` or take first; `JsonPrimitive` → `.asString`; anything else → `"Unknown error"`. This avoids ever throwing on this specific field, regardless of which shape the server sends, present or future.
- Never let error-response parsing itself throw an unhandled exception — wrap the error-body deserialization in its own try/catch that falls back to the current raw-string behavior (`errorBody()?.string()`) on any parse failure, so a change in error shape degrades to "less pretty error message" rather than "crash while showing an error."
- Read `X-Correlation-ID` off the Retrofit `Response<T>.headers()` (or `.raw().headers()` if using OkHttp interceptor directly), treat absence as expected/normal (nullable, log only if present), not as a bug.
- Keep the existing 403-specific substring check as a fallback/first-pass filter before attempting structured parsing (cheap, already proven to work), rather than replacing it outright — layer the new structured parser underneath as an enhancement.

**Warning signs:**
- Crash reports/ANRs specifically correlated with form-validation-style server errors (e.g., malformed search request during dual-compat testing against a server that rejects an unrecognized param) rather than generic 4xx/5xx.
- `X-Correlation-ID` always logged as null even against a confirmed-v3 server — check you're reading from the right `Response` object, not the deserialized body.

**Phase to address:** Phase 2 (robust compat, when structured error parsing is introduced) — but the `JsonElement`-based defensive typing decision should be locked in from the start of that work, not retrofitted after a crash is reported. Phase 3 should add a regression test fixture with a `message` array response specifically, since this is the one shape most likely to be missed in ad-hoc manual testing.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|-----------------|------------------|
| v3-only branch (to3.md Option A), dropping v2 support | Much less conditional logic, faster to ship Phase 1 | Breaks existing users still on Immich 2.x with no upgrade path from the app side | Acceptable for an initial personal-use release; not acceptable if the goal is an upstream PR to `giejay/Immich-Android-TV` (existing user base likely spans both versions) |
| Leaving `deviceAssetId` in the DTO instead of removing it, since it's already nullable | Zero code changes, no compile errors to chase down | Field becomes permanently `null` under v3 but still exists as a foot-gun for future contributors who assume it's populated | Acceptable only if no code currently reads it for logic (verified in this pass — grep and confirm before deciding) |
| Skipping the `visibility` capability check for album asset listing (assume `"timeline"` works everywhere) | Saves one round of manual testing against a real v3 server | Could silently exclude archived-but-in-album assets, a real and known Immich usage pattern (archiving a photo doesn't remove it from albums) | Never acceptable without at least one manual verification against a real v3 server before shipping Phase 1 |
| Eager-load-then-paginate for album playback (current pattern) instead of true lazy pagination | Simpler code, already implemented and working | Memory spike on very large albums (1000+ assets) on constrained TV hardware | Acceptable for Phase 1 with a documented size cap (e.g., warn/cap at 500-1000 assets); revisit in Phase 2 |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|--------------|------------------|--------------------|
| Immich REST API (Retrofit + Gson) | Trusting Kotlin non-null types as a deserialization guarantee | Always model server-driven fields as nullable; validate with fixture-based unit tests per DTO field that changes shape |
| Immich `search/metadata`/`search` visibility filter | Omitting `visibility` and assuming server default matches prior behavior | Always send `visibility` explicitly for every search call; verify per-endpoint (album search may differ from timeline search) |
| Immich server-info/version endpoint | Treating version-detection failure as "assume oldest supported version" | Default failure mode to newest known compat set with logging, and layer response-shape-based fallback probes (e.g., empty `album.assets` → retry via search) independent of version detection |
| Immich error response shape | Assuming `message` field type is stable across error categories (validation vs. generic) | Parse as raw `JsonElement`, normalize defensively; never let error-parsing itself throw |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|-----------|-------------|------------------|
| Eager-loading all pages of a large album before starting slideshow | Long delay before slideshow starts on large albums; possible OOM on constrained TV boxes | Cap eager-load size in Phase 1; move to true lazy/incremental pagination in Phase 2 | Albums beyond roughly 500-1000 assets on lower-end Android TV hardware (1-2GB RAM class devices) |
| Over-eager prefetch (loading N pages ahead "just in case") once lazy pagination is added | Memory pressure, dropped frames, Glide cache thrashing during slideshow | Prefetch exactly 1 page ahead; rely on Glide's own bitmap cache/eviction, not app-level image retention | Any TV device once prefetch depth exceeds ~1-2 pages worth of full-res images held in memory simultaneously |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|-------------|
| Logging full error response bodies (which may include partial file paths or user metadata) at verbose/debug level shipped to production builds | Leaks user file paths/metadata into device logs accessible via `adb logcat` on rooted/debuggable TV boxes | Gate verbose error-body logging behind a debug-build flag (repo's `config.debugMode` already exists — reuse it), never log raw response bodies at info/warn level in release builds |
| Sending `visibility` values based on unvalidated user input (if ever exposed as a setting) without allow-listing | Could enable a user or malformed value to bypass expected filtering (e.g., accidentally requesting `locked` visibility) | Keep `visibility` as an internal, hardcoded enum-backed value per call site, never a free-text passthrough |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-------------------|
| Archived/trashed photos silently reappearing in "recent"/"random" after a server upgrade (Pitfall 4) | User perceives the app as having "un-archived" their private/hidden photos — a trust-damaging bug, worse than a crash | Fix `visibility` handling in Phase 1 before any public release against v3 servers; add the explicit regression test described above |
| Screensaver going blank or erroring when album-based screensaver hits a v3 API change | Screensaver runs unattended; a blank/black screen or crash loop is highly visible and hard to diagnose remotely for a self-hosted user | Cache last-known-good asset batch (already recommended in to3.md §15) and fall back to recent/random on any album-load failure, exactly as already planned — verify this fallback is actually wired to the *new* search/metadata-based album loading path, not just the old one |
| Slideshow duplicate/skip at page boundaries (Pitfall 3) once lazy pagination ships | Jarring, looks like a bug even though functionally harmless | Dedup by asset `id` on every page append; test explicitly with small page sizes to force frequent boundary crossings |

## "Looks Done But Isn't" Checklist

- [ ] **DTO nullability for `duration`/`width`/`height`:** Often looks done because it "compiles and doesn't crash in a quick manual test" — verify with an actual v3-shaped JSON fixture (not just a real server, which may not exercise the edge cases like a video mid-transcode or a truly absent field) in a unit test.
- [ ] **`visibility` handling:** Often looks done because "recent photos still shows photos" — verify specifically that an archived/trashed test asset does NOT appear, using a dedicated test asset created for this purpose, not just eyeballing the existing library.
- [ ] **Version detection fallback:** Often looks done because "it correctly identifies my test v3.0.0 server" — verify the failure path too: point the app at an unreachable/malformed server-info endpoint and confirm it doesn't silently regress to v2-only behavior against what might actually be a v3 server.
- [ ] **Error parsing for validation errors:** Often looks done because "generic 404/500 errors show a message" — specifically trigger a validation-style 400 (e.g., malformed date range or invalid enum value in a search request) to confirm the `message`-as-array case doesn't crash the error handler itself.
- [ ] **Album asset pagination during slideshow:** Often looks done because "album loads and plays fine" with the current eager-load-then-play pattern — this masks the entire class of pagination-race pitfalls (Pitfall 3), which only manifest once loading becomes truly lazy/incremental; don't assume Phase 2 pagination work is "just adding more of the same" without re-testing boundary behavior from scratch.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|-----------------|-------------------|
| Non-nullable field silently defaulted to `0`/`false` in production (Pitfall 1) | MEDIUM | Audit which fields are non-nullable primitives in DTOs touched by this migration; add fixture-based regression tests retroactively; ship a patch release once found — no data is permanently lost since the server remains source of truth, only display/derived state was wrong |
| Archived/trashed leak into recent/random (Pitfall 4) shipped to users | LOW-MEDIUM | Ship a hotfix adding explicit `visibility` param; no data corruption occurred (server-side archive state was never actually changed), only a display-layer trust issue — communicate clearly in release notes since users may have noticed and been alarmed |
| Wrong version-detection causing v2 code path against v3 server (Pitfall 5) | MEDIUM | Add the response-shape-based fallback probe (independent of version detection) as a safety net; this makes the specific wrong-detection instance self-healing without needing to fix detection logic itself first |
| Slideshow duplicate/skip at pagination boundary (Pitfall 3) | LOW | Add id-based dedup at the append site; this is a localized, low-risk fix with no data model implications |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|-------------------|-----------------|
| Gson silent type coercion / non-null primitive corruption (Pitfall 1) | Phase 1 | Unit tests with v3-shaped and v2-shaped JSON fixtures per changed field (`duration`, `width`, `height`); assert no exception and correct nullable values |
| Removed-field runtime misuse (`deviceAssetId` etc.) (Pitfall 2) | Phase 1 | Grep-based audit checked into a code comment/PR description confirming no logic depends on the field; if any found, migrate to `id`-based logic and add a test asserting dedup/grouping still works with `deviceAssetId = null` |
| Slideshow pagination races (Pitfall 3) | Phase 2 | Test with artificially small page size against an album with 12+ assets; verify no duplicate/skip via id-sequence assertion in an instrumented or manual test; Phase 1 avoids this entirely via eager-load-with-cap |
| `visibility` default-change silent leak (Pitfall 4) | Phase 1 | Manual regression test: archive/trash a distinctive test asset, confirm absence from recent/random screens; unit test asserting every search call site sets `visibility` explicitly |
| Version-detection false positive/negative (Pitfall 5) | Phase 2 (Phase 1 may ship v3-only, deferring this entirely) | Test against unreachable/malformed server-info response, confirm fallback to newest-known compat + response-shape probing rather than silent v2 regression |
| Error-shape parsing crash (`message` string vs. array) (Pitfall 6) | Phase 2 | Fixture test with `message` as a JSON array (validation-error shape) asserting no exception thrown and a readable fallback message produced |

## Sources

- Direct inspection of this repository's current code: `Asset.kt`, `SearchRequest.kt`, `SearchResponse.kt`, `Album.kt`, `ApiClient.kt`, `ApiUtil.kt` (paths under `app/src/main/java/nl/giejay/android/tv/immich/api/`) — HIGH confidence, ground truth for "what exists today."
- `to3.md` (repo root) — pre-written migration plan; treated as canonical for what Immich v3.0.0 changes server-side. MEDIUM confidence on the exact v3 breaking-change details (not independently re-verified against a live Immich v3.0.0 server or its official changelog in this research pass) — recommend validating the `visibility` default-behavior claim and the `duration`/`width`/`height` type-change claim against the official Immich v3.0.0 release notes/API docs before Phase 1 execution, since this pitfalls research inherits its factual basis on "what changed" from to3.md rather than independently re-confirming it.
- General Gson/Kotlin data-class interop behavior (Gson bypasses Kotlin constructor null-checks via reflective field access) and OkHttp `Headers` case-insensitivity — HIGH confidence, well-established library behavior from training knowledge; not independently re-verified via Context7/official docs in this pass (recommend a quick doc check of `com.google.code.gson:gson` and `com.squareup.okhttp3:okhttp` current versions if this becomes a point of contention during implementation).
- NestJS/class-validator `message` string-vs-array error shape — MEDIUM confidence, common and well-documented NestJS behavior; Immich's backend is Nest.js-based per public knowledge of the project, but this specific claim about Immich's own error serialization was not independently re-verified against Immich's server source in this pass — cross-check to3.md's own DTO sample (`ImmichErrorResponse`) against an actual v3.0.0 error response before finalizing the deserializer.

---
*Pitfalls research for: Immich-Android-TV v3.0.0 API migration*
*Researched: 2026-07-03*
