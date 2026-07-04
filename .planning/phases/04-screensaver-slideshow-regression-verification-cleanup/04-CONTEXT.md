# Phase 4 Context: Screensaver/Slideshow Regression Verification & Cleanup

**Gathered:** 2026-07-04 (auto mode)
**Status:** Ready for planning

<domain>
## Task Boundary

Screensaver and album detail/slideshow are confirmed to load and paginate correctly against a live v3 server (verification, not new pagination code — architecture already correct per Phase-1-era research), and a real API failure is made distinguishable from a normal end-of-pagination in the screensaver's `getOrElse { emptyList() }` fallback paths. Covers SCR-01, SCR-02 from REQUIREMENTS.md. This is the final phase of the migration.
</domain>

<decisions>
## Implementation Decisions

Discussed in `--auto` mode: Claude selected the recommended option based on direct reading of `ScreenSaverService.kt`.

### Where the ambiguous getOrElse calls live
- Confirmed by reading `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt`: two call sites swallow errors as empty lists indistinguishably from genuine end-of-content:
  - Line 92 (random/recent/similar path, inside `onDreamingStarted`'s `loadMore` lambda): `val newAssets = loadRandomImages(...).invoke().getOrElse { emptyList() }`
  - Line 165 (album path, inside `loadNextBuckets`): `apiClient.listAssets(...).getOrElse { emptyList() }` per album, inside a `pmap` over `activeAlbums`
- `[auto] Q: "How should a real API failure be distinguished from real end-of-pagination?" → Selected: "log the Either.Left error message via Timber.w/e before falling back to emptyList() at both call sites; keep the UI-facing behavior (graceful degradation to empty/no-more-content) unchanged" (recommended — matches SCR-02's literal wording: 'at minimum via logging', and PROJECT.md's constraint that screensaver work stay resilience-only, not a UX redesign)`.

### Scope: logging only, not new fallback UX
- `[auto] Q: "Should a failed album (all pages failed) trigger a fallback to recent/random, per to3.md §15?" → Selected: "no — that's a UX/behavior change beyond SCR-02's literal scope ('distinguishes... via logging'); REQUIREMENTS.md's Out of Scope list explicitly excludes 'deeper screensaver UX redesign'" (recommended — avoid scope creep; SCR-02 only requires the failure to be observable/diagnosable, not auto-recovered)`.
- Album-scoped `loadNextBuckets`: on error, log which `albumId` failed and the error message, then continue treating it as an empty page for that album this cycle (existing behavior preserved) — do NOT remove the album from `albumPages` on error alone (only remove when `result.size < PAGE_SIZE`, i.e. genuine end-of-content, which is already today's correct behavior for the "no more pages" case).

### Verification approach (SCR-01)
- `[auto] Q: "How to verify screensaver/album detail pagination against a live v3 server without one available during planning?" → Selected: "document as a non-blocking human-check verification item, same pattern as Phases 2 and 3" (recommended — consistent precedent, no live server available in this environment)`.
- Since prior research (Phase-1-era `.planning/codebase/ARCHITECTURE.md` and `.planning/research/ARCHITECTURE.md`) already established that album detail/slideshow and screensaver pagination architecture is correct and unchanged by this migration, SCR-01 is primarily a live-server confirmation task, not new code — mirroring Phase 3's ALB-01 pattern.

### Claude's Discretion
- Exact Timber log level (`w` vs `e`) and message format for the two getOrElse sites — should be consistent with each other and distinguish "API error" from the neighboring "genuinely no more pages" log line, if one is added.
- Whether unit tests can meaningfully cover this (a pure function extraction may be needed, similar to Phase 2's `buildListAssetsSearchRequest` extraction, to test the logging behavior without a live server/album network dependency).

</decisions>

<specifics>
## Specific Ideas

No UI changes. Behavior when a real API error occurs during screensaver operation should look identical to normal end-of-content from the user's perspective — the only difference is a new log line for diagnosability.

</specifics>

<canonical_refs>
## Canonical References

- `.planning/research/PITFALLS.md` — Pitfall 4 (`getOrElse { emptyList() }` masks real API failures as "end of pagination")
- `.planning/research/SUMMARY.md` — Phase 4 rationale (verification-focused, not new pagination code)
- `.planning/codebase/ARCHITECTURE.md` — confirms screensaver/album detail pagination architecture is already correct
- `app/src/main/java/nl/giejay/android/tv/immich/screensaver/ScreenSaverService.kt` — the two `getOrElse` call sites to modify (lines 92, 165)
- `to3.md` (repo root) — §15 screensaver recommendations; the "fallback to recent/random on album failure" idea is explicitly noted here as out of scope for this phase (belongs to a future UX milestone if pursued)

</canonical_refs>
