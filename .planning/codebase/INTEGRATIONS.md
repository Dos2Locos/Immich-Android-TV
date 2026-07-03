# External Integrations

**Analysis Date:** 2026-07-03

## APIs & External Services

**Immich Server (primary integration):**
- Self-hosted/remote Immich photo server REST API — the app's entire purpose is to consume this API
  - SDK/Client: Retrofit 2.9.0 + Gson converter, hand-written service interfaces
  - Client setup: `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt`, `app/src/main/java/nl/giejay/android/tv/immich/api/ApiClientFactory.kt`
  - Service interfaces: `app/src/main/java/nl/giejay/android/tv/immich/api/service/ApiService.kt` (albums, people, search/metadata, search/random, view/folder endpoints), plus `ImmichAuthenticationService` used by `AuthenticationClient.kt`
  - DTO models: `app/src/main/java/nl/giejay/android/tv/immich/api/model/` (e.g. `Album`, `AlbumDetails`, `Asset`, `Bucket`, `BucketResponse`, `PeopleResponse`, `SearchRequest`, `SearchResponse`)
  - Auth: `x-api-key` HTTP header injected via OkHttp interceptor (`ApiClientFactory.interceptor`, `AuthenticationClient.interceptor`); API key and server URL are user-supplied at runtime, stored via `shared/prefs/Preferences.kt`
  - Base URL is dynamic (per-user Immich instance), not hardcoded — server address entered/scanned by the user (QR-based device pairing supported, see `custom-qr-generator` dependency and `AuthenticationClient.registerDevice()` / `getConfig()`)
  - TLS: optional "disable SSL verification" mode routes through a trust-all/hostname-ignoring client — `app/src/main/java/nl/giejay/android/tv/immich/api/util/UnsafeOkHttpClient.kt` (security-relevant, opt-in only)
  - Logging: request/response logging interceptor at `app/src/main/java/nl/giejay/android/tv/immich/api/interceptor/ResponseLoggingInterceptor.kt`, only attached when `debugMode` is true

**Google Play Billing:**
- In-app donation purchases via Google Play Billing Library
  - SDK: `com.android.billingclient:billing-ktx:8.0.0`
  - Implementation: `app/src/main/java/nl/giejay/android/tv/immich/shared/donate/DonateFragment.kt`, `DonateService.kt`

## Data Storage

**Databases:**
- None — no local database (Room/SQLite) or remote database driver detected. The app is a thin client over the Immich REST API; the Immich server owns persistent photo/album/people data.

**File Storage:**
- Local filesystem only, for Android app-level caching (Glide disk cache) and preferences; no cloud storage SDK integration.

**Caching:**
- Glide's built-in image disk/memory cache (`com.github.bumptech.glide:glide`, `okhttp3-integration`) for thumbnails/media.
- No separate caching service (Redis, etc.) — not applicable to a mobile client.

## Authentication & Identity

**Auth Provider:**
- Custom, against the user's own Immich server — no third-party OAuth/identity provider for app login.
  - API-key based auth: user enters/pastes/scans an Immich API key, stored locally, sent as `x-api-key` header (`AuthenticationClient.kt`, `ApiClientFactory.kt`)
  - QR/device-pairing flow: `AuthenticationClient.registerDevice()` and `getConfig(code)` hit `authentication_url` (configured resource string) to support scan-to-pair login, using `custom-qr-generator` for QR rendering.
- Google Play Services Auth (`play-services-auth:21.3.0`) is present as a dependency but is standard Play Services identity plumbing (commonly required transitively, e.g. by Billing/Firebase) rather than a user-facing "Sign in with Google" flow — no explicit Google Sign-In code path was found in `app/src/main/java`.

## Monitoring & Observability

**Error Tracking:**
- Firebase Crashlytics (`com.google.firebase:firebase-crashlytics`, plugin `com.google.firebase.crashlytics`) — crash reporting, configured via `app/google-services.json`.

**Analytics:**
- Firebase Analytics (`com.google.firebase:firebase-analytics`).

**Logs:**
- Timber 5.0.1 used as the logging facade across `app` and `mediaslider` modules; no remote log shipping detected beyond Crashlytics' automatic crash/log capture.

## CI/CD & Deployment

**Hosting:**
- Not applicable (Android TV client app, not a server) — Immich server itself is self-hosted by end users, out of scope for this repo.

**CI Pipeline:**
- `.github/` directory present (GitHub Actions likely configured — not enumerated in detail during this scan; check `.github/workflows/` for exact pipeline steps).
- Release automation scripts: `create-release.sh`, `get-version.sh` at repo root, used to build and version the release APK (`ImmichTV-<versionName>.apk`).
- Test-only dependencies referencing Google Play publishing (`google-api-services-androidpublisher`, `google-auth-library-oauth2-http`, `google-api-client`, `org.eclipse.jgit`) in `app/build.gradle` `testImplementation` suggest automated/tested Play Store release publishing logic exists somewhere in the test suite — worth checking `app/src/test` for a publishing-validation test if modifying release flow.

## Environment Configuration

**Required env vars (build-time, for signed release builds only):**
- `RELEASE_KEYSTORE_PATH`, `RELEASE_KEYSTORE_PASSWORD`, `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD` (`app/build.gradle`) — fall back to dummy/debug values if unset, so unsigned/dev builds work without them.

**Required runtime config (user-supplied, not env vars):**
- Immich server URL and API key, entered by the end user on first run and stored via Android `SharedPreferences` (`app/src/main/java/nl/giejay/android/tv/immich/shared/prefs/Preferences.kt`).

**Secrets location:**
- `app/google-services.json` (Firebase project credentials/config) — present in the repo; treat as sensitive, do not print contents.
- No `.env` files detected in the repo.
- Release signing secrets are expected to be injected via CI environment variables, not committed.

## Webhooks & Callbacks

**Incoming:**
- None — Android client app, does not expose any server endpoints.

**Outgoing:**
- None beyond the Immich REST API calls described above (no outbound webhook dispatch found).

---

*Integration audit: 2026-07-03*
