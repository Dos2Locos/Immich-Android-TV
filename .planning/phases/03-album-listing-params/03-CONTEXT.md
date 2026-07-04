# Phase 3 Context: Album Listing Params

**Gathered:** 2026-07-04 (auto mode)
**Status:** Ready for planning

<domain>
## Task Boundary

`GET /albums` must continue to return the same combined owned+shared album set on Immich v3 as it did before, using `isShared`/`isOwned` only if omitting them changes results. Covers ALB-01 from REQUIREMENTS.md.
</domain>

<decisions>
## Implementation Decisions

Discussed in `--auto` mode: Claude selected the recommended option based on direct codebase reading (`ApiService.kt`, `ApiClient.kt`).

### Current state (verified by reading code)
- `ApiService.listAlbums(@Query("assetId") assetId: String? = null)` — confirmed there is no `shared` param sent today at all. `ApiClient.listAlbums(assetId)` calls it unchanged. There is nothing to "rename" — to3.md's framing of `shared` → `isShared` is a rename that doesn't apply to this codebase since `shared` was never sent.
- `Album.kt` has no `shared`/`isShared`/`isOwned`/`owner` fields.
- `AlbumFragment` (per Phase-1-era codebase research) renders one flat combined list — there is no "My Albums vs Shared" UI split today.

### Scope for this phase
- `[auto] Q: "Since no shared param is sent today, is there any code change needed for ALB-01 itself, or is this purely a verification task?" → Selected: "purely a verification task — no code change needed for v1 scope" (recommended — matches REQUIREMENTS.md's phrasing: 'add isShared/isOwned params only if omitting them changes results', and ROB-03's isShared/isOwned model groundwork is already deferred to v2)`.
- `[auto] Q: "Should this phase add isShared/isOwned as unused, defensive fields to Album.kt anyway, 'just in case'?" → Selected: "no — that's ROB-03, already deferred to v2; don't pull v2 scope into this phase" (recommended — avoids scope creep per REQUIREMENTS.md's Out of Scope list)`.
- The only verifiable-without-a-live-server work in this phase is a documentation/audit task: explicitly record (in the plan/SUMMARY) that `GET /albums` sends no filter params today, and that per STACK.md's live OpenAPI verification, omitting `isShared`/`isOwned` on v3 is expected to return the same combined set (v3 adds these as optional, additive query params — it doesn't require them).
- Live-server confirmation that album listing is unaffected is captured as a non-blocking `<human-check>` item, following the exact same pattern established in Phase 2 (STATE.md Blockers/Concerns tracks it; it does not block phase completion).

### Claude's Discretion
- Whether the plan documents this as a 1-task "audit + human-check" plan or folds it into existing test coverage — left to planner.

</decisions>

<specifics>
## Specific Ideas

No UI or code changes expected — this phase is expected to conclude that the current code already satisfies ALB-01 by construction, pending live-server confirmation.

</specifics>

<canonical_refs>
## Canonical References

- `.planning/research/STACK.md` — confirms `isShared`/`isOwned` are additive, optional v3 query params (not required replacements for a `shared` param this app never sent)
- `.planning/REQUIREMENTS.md` — ALB-01 definition; ROB-03 (isShared/isOwned model groundwork) explicitly deferred to v2
- `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt` — `listAlbums` signature (line 27)
- `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt` — `listAlbums` (line 83-84)
- `app/src/main/java/nl/giejay/android/tv/immich/api/model/Album.kt`

</canonical_refs>
