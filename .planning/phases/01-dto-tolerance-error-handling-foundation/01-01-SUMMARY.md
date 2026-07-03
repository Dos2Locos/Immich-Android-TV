---
phase: 01-dto-tolerance-error-handling-foundation
plan: 01
subsystem: api
tags: [gson, kotlin, dto, retrofit, junit]

# Dependency graph
requires: []
provides:
  - "SearchAssetResponseDto.total as nullable Int? (defensive hardening against v3's Deprecated marker)"
  - "DtoV3CompatibilityTest.kt regression suite proving Album/Asset/SearchResponse tolerate v3-shaped JSON"
  - "Confirmed (via grep) that no call site anywhere reads Album.owner/ownerId"
affects: [01-02-error-handling, phase-2-search-visibility]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "DTO nullability audit against verified OpenAPI schema, backed by hand-written JSON fixture tests rather than code-reading alone"

key-files:
  created: [app/src/test/java/nl/giejay/android/tv/immich/api/model/DtoV3CompatibilityTest.kt]
  modified: [app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchResponse.kt]

key-decisions:
  - "No defensive owner/ownerId field added to Album - the fields don't exist in the DTO today and no call site reads them, so this is a non-issue by absence, not by design"
  - "SearchAssetResponseDto.total changed from Int to Int? - v3 schema marks it Deprecated; zero call sites read .total, making this a zero-risk hardening against future silent Gson non-null-Int corruption (0 default) if the field is ever omitted"
  - "All other Album/Asset/SearchResponse fields confirmed nullable-safe or still-present against the v3 schema per 01-RESEARCH.md's field-by-field audit - no further code changes needed"

patterns-established:
  - "Gson JSON-fixture regression tests (Gson().fromJson against hand-written v3-shaped JSON strings) as the verification method for DTO-tolerance claims"

requirements-completed: [DTO-01, DTO-02]

coverage:
  - id: D1
    description: "SearchAssetResponseDto.total is nullable (Int?), and the project compiles with zero call sites reading .total off SearchAssetResponseDto"
    requirement: "DTO-02"
    verification:
      - kind: unit
        ref: "./gradlew :app:compileDebugKotlin"
        status: pass
    human_judgment: false
  - id: D2
    description: "Parsing a v3-shaped Album JSON (albumUsers instead of owner/ownerId) does not throw"
    requirement: "DTO-01"
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/model/DtoV3CompatibilityTest.kt#parses v3-shaped Album JSON without owner or ownerId"
        status: pass
    human_judgment: false
  - id: D3
    description: "Parsing a v3-shaped Asset JSON missing deviceAssetId does not throw and deviceAssetId resolves to null"
    requirement: "DTO-02"
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/model/DtoV3CompatibilityTest.kt#parses v3-shaped Asset JSON missing deviceAssetId as null"
        status: pass
    human_judgment: false
  - id: D4
    description: "Parsing a SearchAssetResponseDto JSON missing the deprecated total field does not throw and total resolves to null"
    requirement: "DTO-02"
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/model/DtoV3CompatibilityTest.kt#parses SearchAssetResponseDto JSON missing deprecated total as null"
        status: pass
    human_judgment: false
  - id: D5
    description: "Parsing a full v3-shaped nested SearchResponse JSON (albums/assets with items arrays) does not throw"
    requirement: "DTO-02"
    verification:
      - kind: unit
        ref: "app/src/test/java/nl/giejay/android/tv/immich/api/model/DtoV3CompatibilityTest.kt#parses full v3-shaped SearchResponse JSON without throwing"
        status: pass
    human_judgment: false
  - id: D6
    description: "No call site anywhere reads Album.owner/ownerId"
    requirement: "DTO-01"
    verification:
      - kind: other
        ref: "grep -rn '\\.owner\\b\\|\\.ownerId\\b' app/src/main --include='*.kt' (zero matches)"
        status: pass
    human_judgment: false

duration: 25min
completed: 2026-07-03
status: complete
---

# Phase 1 Plan 01: DTO Nullability Audit & SearchAssetResponseDto Hardening Summary

**Confirmed Album/Asset/SearchResponse already tolerate Immich v3's DTO shape via absence-based safety and existing nullability; made SearchAssetResponseDto.total nullable and added 4 Gson-fixture regression tests proving no-crash parsing.**

## Performance

- **Duration:** 25 min
- **Started:** 2026-07-03T21:00:00Z (approx.)
- **Completed:** 2026-07-03T21:23:12Z
- **Tasks:** 2/2
- **Files modified:** 2 (1 modified, 1 created)

## Accomplishments
- Audited `Album.kt`, `Asset.kt`, `SearchResponse.kt` against the verified Immich v3 OpenAPI schema (per 01-RESEARCH.md's field-by-field table) — confirmed every field the app declares today is either still present in v3 or was already nullable, and that `Album` never declared `owner`/`ownerId` in the first place (so v3 dropping those server-side, replaced by `albumUsers`, is a non-issue)
- Hardened `SearchAssetResponseDto.total` from `Int` (non-null) to `Int?` since v3's schema marks this field `Deprecated` — closes a latent Gson silent-corruption vector (a non-null `Int` field defaults to `0` if the server ever omits the key) with zero call-site impact (grep confirmed no code reads `.total` off `SearchAssetResponseDto` anywhere in `app/src/main`)
- Added `DtoV3CompatibilityTest.kt` with 4 passing JUnit tests, each parsing a hand-written v3-shaped JSON fixture via `Gson().fromJson` and asserting no exception is thrown, proving the DTO-01/DTO-02 tolerance claims with concrete fixtures rather than code-reading alone

## Task Commits

Each task was committed as a single atomic commit (both tasks landed together since Task 1's grep/inspection produced no additional file changes beyond the one hardening edit, and Task 2 built directly on it):

1. **Task 1 + Task 2: SearchResponse.kt hardening + DtoV3CompatibilityTest.kt** - `942d65b` (feat)

**Plan metadata commit:** pending (orchestrator handles docs commit)

## Files Created/Modified
- `app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchResponse.kt` - `SearchAssetResponseDto.total: Int` -> `Int?`
- `app/src/test/java/nl/giejay/android/tv/immich/api/model/DtoV3CompatibilityTest.kt` - New JUnit4 test class, 4 tests, pure Gson/JVM (no Robolectric/coroutines), proving v3-shaped JSON (missing owner/ownerId, deviceAssetId, total) parses without throwing

## Decisions Made
- No defensive `owner`/`ownerId` field added to `Album` — confirmed via grep (`grep -rn '\.owner\b\|\.ownerId\b' app/src/main --include='*.kt'` returns zero matches) that no code path reads these off an `Album` instance; adding speculative fields not present in the DTO today and never read would be out of scope per 01-CONTEXT.md
- `SearchAssetResponseDto.total` made nullable as the one identified defensive hardening — v3 schema explicitly marks it `Deprecated`; leaving it non-null risks a future silent `0`-default if the server stops sending it (Gson/Kotlin non-null-primitive corruption pattern, per 01-RESEARCH.md Pitfall C)
- `SearchAlbumResponseDto.total`/`count`/`items` and `SearchAssetResponseDto.count`/`items`/`nextPage` left unchanged — 01-RESEARCH.md's field-by-field audit confirms these remain safe as-is against the v3 schema

## Deviations from Plan

None - plan executed exactly as written. Task 1's audit confirmed the plan's premise (no code changes needed beyond the one `total: Int?` hardening) and Task 2's test file matches the plan's specified 4 behaviors exactly.

**Environment note (not a plan deviation, but relevant to reproducibility):** This machine's default `java` (Temurin 25) is incompatible with the project's pinned Gradle 8.13 (`Unsupported class file major version 69`). Verification commands were run with `JAVA_HOME` pointed at Android Studio's bundled JBR (`/Applications/Android Studio.app/Contents/jbr/Contents/Home`, OpenJDK 21.0.10), which matches the project's CI (`java-version: '17'` in `.github/workflows/*.yml`, both well within Gradle 8.13/AGP 8.11.2's supported JDK range). Additionally, `app/google-services.json` (gitignored, required by the Google Services Gradle plugin) was populated from the project's own `app/google-services.example` fallback — matching the exact fallback logic already documented in `.github/workflows/*.yml` for CI runs without the `GOOGLE_SERVICES_BASE64` secret — and `local.properties` (gitignored) was created pointing at the local Android SDK. None of these are code changes; they are local build-environment setup, not committed (both files remain gitignored), and do not affect the plan's deliverables.

## Issues Encountered
- Initial `./gradlew :app:compileDebugKotlin` run failed with `Unsupported class file major version 69` because the default system `java` resolves to Temurin 25, which Gradle 8.13 cannot parse. Resolved by setting `JAVA_HOME`/`-Dorg.gradle.java.home` to Android Studio's bundled JBR 21, which is within Gradle 8.13's supported range and matches this project's CI Java version family.
- Following that, the build failed on `:app:processDebugGoogleServices` due to a missing `app/google-services.json`. Resolved per the project's own documented CI fallback (`.github/workflows/*.yml`): copied `app/google-services.example` to `app/google-services.json` (gitignored, not committed).

## Next Phase Readiness
- DTO-01 and DTO-02 requirements satisfied with concrete fixture-based proof (4/4 passing tests) plus a static grep-based confirmation of the owner/ownerId absence claim.
- `SearchResponse.kt`'s `SearchAssetResponseDto.total` is now nullable, closing the one identified defensive gap: no further DTO changes anticipated for Album/Asset/SearchResponse in this milestone.
- Ready for Plan 01-02 (error-handling/`ApiUtil.kt` rewrite) — no dependency on this plan's changes, but both land in the same phase and package.
- No blockers identified for Phase 2 (search visibility) as a result of this plan's work.

---
*Phase: 01-dto-tolerance-error-handling-foundation*
*Completed: 2026-07-03*

## Self-Check: PASSED

- FOUND: app/src/main/java/nl/giejay/android/tv/immich/api/model/SearchResponse.kt
- FOUND: app/src/test/java/nl/giejay/android/tv/immich/api/model/DtoV3CompatibilityTest.kt
- FOUND: commit 942d65b
