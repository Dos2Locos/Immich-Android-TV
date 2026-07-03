# Phase 1 Context: DTO Tolerance & Error-Handling Foundation

**Gathered:** 2026-07-03 (auto mode)
**Status:** Ready for planning

<domain>
## Task Boundary

Make the app resilient to Immich v3's DTO and error-response shape changes at the single existing chokepoint (`ApiUtil.executeAPICall`) without regressing current behavior. Covers requirements DTO-01, DTO-02, ERR-01, ERR-02 from REQUIREMENTS.md.

This phase does NOT touch search visibility (Phase 2), album listing params (Phase 3), or screensaver/slideshow (Phase 4).
</domain>

<decisions>
## Implementation Decisions

Discussed in `--auto` mode: Claude selected the recommended option for each area based on codebase research (see `.planning/research/SUMMARY.md` and `.planning/research/PITFALLS.md`).

### Error parsing strategy
- Introduce an `ImmichErrorResponse` DTO with `message` typed as a raw `JsonElement` (or equivalent defensive type), not `String` or `List<String>` — Immich's v3 error shape can return `message` as either a string or an array (NestJS/Zod-style variance), and typing it rigidly would make the parser itself throw.
- Keep the existing 403 "required permission: all" substring check in `ApiUtil.executeAPICall` as the first-line heuristic (`[auto] Error parsing — Q: "keep existing 403 substring heuristic or replace with structured check?" → Selected: "keep substring check, add structured parsing as a fallback/enrichment" (recommended default, lowest regression risk)`).
- Error parser must never throw while parsing an error body — if `ImmichErrorResponse` parsing fails, fall back to the current raw-string behavior (`"Invalid status code from API: $code..."`) rather than propagating a new exception.

### Correlation ID handling
- Capture the `X-Correlation-ID` response header (case-insensitive, per OkHttp `Headers` semantics) and log it via Timber alongside the error — `[auto] Correlation ID — Q: "surface to UI or log only?" → Selected: "log only via Timber" (recommended default; no UI copy exists for this today, and PROJECT.md scopes UI changes out)`.

### DTO defensive fields
- Current `Album` model (`api/model/Album.kt`) has no `owner`/`ownerId` field today — v3 dropping those server-side is a non-issue for this codebase; no model change needed there, just confirm no code path assumes their presence (none found).
- Current `Asset.deviceAssetId` is already `String?` (nullable) — v3 removing it server-side is safe as-is; Gson will simply set it to `null`. No crash risk identified for existing fields.
- Scope for DTO-02 in this phase: audit `Asset`/`Album`/`SearchResponse`/`SearchAssetResponseDto` fields against the v3 OpenAPI schema (`.planning/research/STACK.md`) and confirm every field the app currently reads is nullable-safe. Do not add speculative new fields (`duration`, `width`, `height`, `isShared`, `isOwned`) in this phase — those belong to Phase 2/3 or are explicitly out of scope per REQUIREMENTS.md.

### Verification approach
- ERR-01/ERR-02 get unit test coverage in this phase using hand-built v3-shaped JSON fixtures (string `message` and array `message` cases) — this is cheap, deterministic, and directly de-risks Pitfall 5 from `.planning/research/PITFALLS.md` (error-shape parsing crashing while trying to report an error).
- DTO-01/DTO-02 are primarily a nullability/absence-of-assumption audit (verified by reading code + a live-server smoke test in a later phase), not something requiring new test infrastructure in Phase 1.

### Claude's Discretion
- Exact `ImmichErrorResponse`/`ImmichValidationError` class placement (likely `api/model/` alongside existing DTOs) and Gson adapter wiring details are left to planning/execution.
- Whether to add a small internal helper for the correlation-id header read (vs. inlining) is an implementation detail.

</decisions>

<specifics>
## Specific Ideas

No specific UI/UX examples given (this phase has no user-visible surface) — behavior must be identical to today except that it no longer crashes on v3's error/DTO shapes.

</specifics>

<canonical_refs>
## Canonical References

- `.planning/research/STACK.md` — verified Immich v3.0.1 error response shape, OpenAPI schema for Album/Asset/SearchResponse
- `.planning/research/PITFALLS.md` — Pitfall 1 (Gson silent field corruption), Pitfall 5 (error-shape parsing crash), Pitfall 6 (version-detection false negative — not this phase, but adjacent)
- `.planning/research/ARCHITECTURE.md` — confirms `ApiUtil.executeAPICall` as the single error-handling chokepoint
- `app/src/main/java/nl/giejay/android/tv/immich/api/util/ApiUtil.kt` — current error handling to extend
- `app/src/main/java/nl/giejay/android/tv/immich/api/model/Album.kt`, `Asset.kt`, `SearchResponse.kt` — current DTOs to audit
- `to3.md` (repo root) — original plan's error model proposal (§8), corrected per STACK.md re: `message`/`path` typing

</canonical_refs>
