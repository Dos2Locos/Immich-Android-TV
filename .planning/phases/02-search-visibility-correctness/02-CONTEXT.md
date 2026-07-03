# Phase 2 Context: Search Visibility Correctness

**Gathered:** 2026-07-03 (auto mode)
**Status:** Ready for planning

<domain>
## Task Boundary

Every "normal browsing" search call must explicitly control visibility scope so Immich v3's broader default (omitting `visibility` now returns any-permitted-visibility results, not just `timeline`) doesn't leak archived/trashed content into recent/random/seasonal/similar/people views — while album-scoped search must keep returning all in-album assets, including archived ones. Covers VIS-01, VIS-02 from REQUIREMENTS.md.

This is the one item in the whole migration that needs an actual design decision, not a mechanical DTO/param fix (per `.planning/research/SUMMARY.md`).
</domain>

<decisions>
## Implementation Decisions

Discussed in `--auto` mode: Claude selected the recommended option based on direct codebase reading (`ApiClient.kt`, `SearchRequest.kt`) and prior project research.

### Where visibility is threaded through
- Single chokepoint confirmed: `ApiClient.listAssets(...)` builds every `SearchRequest` used by recent (`recentAssets`), random (via `random=true` → `service.randomAssets`), similar/seasonal (`similarAssets`), and album-scoped browsing (`albumIds` param) — plus `listAssetsFromAlbum` builds its own `SearchRequest` directly in a separate loop.
- `[auto] Q: "Add visibility as a new SearchRequest field, or wrap it as a separate call-site concern?" → Selected: "add visibility: String? = null field on SearchRequest" (recommended — matches this file's existing plain-field convention, no new abstraction needed)`.

### Default value for "normal browsing" vs album-scoped
- `[auto] Q: "What visibility value should recent/random/seasonal/people send?" → Selected: "timeline" (recommended — matches to3.md §6 and RESEARCH.md's recommendation to pin the pre-v3 default so archived/trashed/locked assets don't newly appear)`.
- `[auto] Q: "What should album-scoped search (albumIds non-empty) send for visibility?" → Selected: "omit it (null) when albumIds is non-empty" (recommended — VIS-02 requires archived-but-in-album assets to keep showing; sending "timeline" unconditionally would risk excluding them, per the open question flagged in PITFALLS.md/STACK.md)`.
- Concretely: in `ApiClient.listAssets`, set `visibility = if (albumIds.isEmpty()) "timeline" else null` when constructing the `SearchRequest`. `listAssetsFromAlbum` (used only for the "exclude assets in album" preference filter) is always album-scoped, so it also omits `visibility` (null).

### Verification of the album-scoped assumption (VIS-02)
- This assumption — that omitting `visibility` on an album-scoped search still returns archived-in-album assets on a live v3 server — is flagged as **unverified** by prior research (STACK.md/PITFALLS.md open question). `[auto] Q: "Block this phase on live-server verification, or ship the mechanical change and flag verification as a manual follow-up?" → Selected: "ship the change; add an explicit manual verification step to the plan's acceptance criteria, don't block on a live server being available during planning/execution" (recommended — matches how Phase 1 also shipped code-level correctness first; unit tests can prove the parameter is sent correctly, but only a live server can prove server-side behavior)`.

### Testing approach
- `[auto] Q: "Unit-test only the request construction, or also attempt an integration-style test against a fake server?" → Selected: "unit test SearchRequest/query construction only (confirm visibility=timeline vs null is set correctly per call site); document the live-server check as a manual verification item" (recommended — no test server infrastructure exists in this project, per PATTERNS.md from Phase 1)`.

### Claude's Discretion
- Exact placement of the `visibility` field in `SearchRequest`'s constructor (likely appended, matching the existing trailing-nullable-fields style).
- Whether `random=true` (via `service.randomAssets`) needs identical treatment to the non-random path — yes, since it shares the same `searchRequest` object built in `listAssets`; no separate decision needed.

</decisions>

<specifics>
## Specific Ideas

No UI-facing behavior changes — this phase is purely about which assets appear in existing screens, matching current (pre-v3) behavior exactly. No specific mockups or examples needed.

</specifics>

<canonical_refs>
## Canonical References

- `.planning/research/SUMMARY.md` — flags this as the one genuine open risk requiring a design decision; Pitfall 4 in `.planning/research/PITFALLS.md`
- `.planning/research/STACK.md` — confirms v3's search visibility default change via merged PR #29385; flags album-scoped visibility behavior as unverified against a live server
- `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt` — `listAssets`, `recentAssets`, `similarAssets`, `listAssetsFromAlbum` — all call sites to update
- `app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchRequest.kt` — DTO to extend with `visibility: String? = null`
- `to3.md` (repo root) — §6 original visibility recommendation (`defaultTimelineVisibility = "timeline"`), corrected/sharpened per research to be conditional on `albumIds`

</canonical_refs>
