# Phase 2 Discussion Log: Search Visibility Correctness

**Mode:** `--auto` (no interactive prompts; Claude selected recommended options)
**Date:** 2026-07-03

## Areas Discussed

### Where visibility is threaded through
- Q: Add visibility as a new SearchRequest field, or wrap as a separate call-site concern?
- Selected: Add `visibility: String? = null` field on `SearchRequest`.
- Reason: Matches existing plain-field convention; no new abstraction needed for a single field.

### Default value for normal browsing vs. album-scoped
- Q: What visibility value should recent/random/seasonal/people send?
- Selected: `"timeline"`.
- Q: What should album-scoped search send?
- Selected: omit (null) when `albumIds` is non-empty.
- Reason: VIS-02 requires archived-but-in-album assets to keep appearing; sending "timeline" unconditionally risks excluding them.

### Verification of the album-scoped assumption
- Q: Block this phase on live-server verification, or ship the mechanical change with verification flagged as manual follow-up?
- Selected: Ship the change now; add explicit manual verification step to plan acceptance criteria.
- Reason: No live v3 server available during planning/execution; unit tests can prove request construction, not server-side behavior.

### Testing approach
- Q: Unit-test request construction only, or attempt integration-style testing against a fake server?
- Selected: Unit test SearchRequest/query construction only.
- Reason: No test server infrastructure exists in this project.

## Deferred Ideas

None — no scope creep detected.

## Claude's Discretion

- Exact field placement in SearchRequest's constructor.
- Random-path (`service.randomAssets`) treatment — inherits the same decision since it shares the same SearchRequest object.
