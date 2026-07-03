# Phase 1 Discussion Log: DTO Tolerance & Error-Handling Foundation

**Mode:** `--auto` (no interactive prompts; Claude selected recommended options)
**Date:** 2026-07-03

## Areas Discussed

### Error parsing strategy
- Q: Keep existing 403 substring heuristic or replace with structured check?
- Selected: Keep substring check, add structured `ImmichErrorResponse` (JsonElement-typed `message`) parsing as fallback/enrichment.
- Reason: Lowest regression risk; preserves exact current UX for the one error case that's already handled.

### Correlation ID handling
- Q: Surface `X-Correlation-ID` to UI or log only?
- Selected: Log only via Timber.
- Reason: No existing UI copy for this; PROJECT.md scopes new UI out of this migration.

### DTO defensive fields
- Q: Add new fields (owner/ownerId removal awareness, isShared/isOwned, duration/width/height) now, or scope to nullability audit only?
- Selected: Nullability/absence-of-assumption audit only; no speculative new fields.
- Reason: `Album`/`Asset` models already don't reference the fields v3 removes; adding fields for Phase 2/3 concerns here would blur phase boundaries.

### Verification approach
- Q: Unit tests in Phase 1, or defer all testing to later regression phase?
- Selected: Unit tests for ERR-01/ERR-02 (string vs. array `message` fixtures) in Phase 1; DTO-01/DTO-02 verified via code audit + later live-server smoke test.
- Reason: Cheap, deterministic, directly de-risks the highest-severity "error parser crashes while reporting an error" pitfall.

## Deferred Ideas

None raised — no scope creep detected in this phase's auto-discussion.

## Claude's Discretion

- Exact `ImmichErrorResponse`/`ImmichValidationError` class placement and Gson adapter wiring.
- Whether to inline or extract the correlation-id header read.
