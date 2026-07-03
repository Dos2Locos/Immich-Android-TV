# Technology Stack

**Analysis Date:** 2026-07-03

## Languages

**Primary:**
- Kotlin 1.9.22 (Kotlin Gradle Plugin 2.1.0 applied at root) - all application code under `app/src/main/java` and `mediaslider/mediaslider/src`

**Secondary:**
- Java 17 - `sourceCompatibility`/`targetCompatibility` and `kotlinOptions.jvmTarget` set to `17` in `app/build.gradle` and `mediaslider/mediaslider/build.gradle`
- XML - Android resources/layouts/manifest under `app/src/main/res`, `app/src/main/AndroidManifest.xml`

## Runtime

**Environment:**
- Android (Android TV / Leanback profile only, `android.software.leanback` required in `app/src/main/AndroidManifest.xml`)
- `compileSdk = 36`, `minSdkVersion = 24`, `targetSdkVersion = 36` (`app/build.gradle`)
- Core library desugaring enabled (`coreLibraryDesugaringEnabled true`) for Java 8 APIs (e.g. `java.time`) on minSdk 24

**Package Manager / Build Tool:**
- Gradle 8.13 (`gradle/wrapper/gradle-wrapper.properties`)
- Android Gradle Plugin (AGP) 8.11.2 (`build.gradle` buildscript classpath)
- Lockfile: not applicable (Gradle dependency resolution, no lockfile committed)

## Frameworks

**Core:**
- AndroidX Leanback 1.2.0 - TV-oriented UI framework (`androidx.leanback:leanback`, `androidx.leanback:leanback-preference`), primary UI paradigm (browse/details/rows fragments)
- AndroidX Navigation 2.9.1 (`nav_version`) with Safe Args (`androidx.navigation.safeargs.kotlin` plugin) - fragment navigation graph in `app/src/main/res/navigation`
- AndroidX Fragment 1.8.8, AppCompat 1.7.1, Core KTX 1.16.0
- RxJava3 3.1.8 + RxAndroid 3.0.2 - used alongside Kotlin coroutines in some flows
- Arrow-kt 1.2.0 (`io.arrow-kt:arrow-core`) - functional error-handling primitives (Either, etc.)
- ExoPlayer / Media3 1.7.1 (app), 1.10.0 (mediaslider module) - video/photo playback (`androidx.media3:media3-exoplayer`, `-dash`, `-ui`)
- Glide 4.16.0 (+ `okhttp3-integration`) - image loading, with Glide annotation processor via `kapt`
- Custom local module `mediaslider:mediaslider` (namespace `com.zeuskartik.mediaslider`) - photo/video slider component, vendored as a Gradle subproject with its own `build.gradle`

**Testing:**
- JUnit 4.13.2 (unit tests), AndroidX Test (`core`, `rules`, `runner`, `ext:junit`)
- Robolectric 4.7.3 - Android unit testing without an emulator
- Mockito 4.4.0 + `mockito-inline`
- Google Truth 1.1.3 - fluent assertions
- Kotlinx Coroutines Test 1.6.0-native-mt
- Additional test-only deps for release automation tooling: `google-api-services-androidpublisher`, `org.eclipse.jgit`, `google-auth-library-oauth2-http`, `google-api-client` (used by scripts/tests validating Play Store publishing, not app runtime)

**Build/Dev:**
- Spotless 5.1.0 with ktlint 0.37.2 - Kotlin formatting/lint, applied to all subprojects (`build.gradle`), enforces `max_line_length: 100` and license header (`copyright.kt`)
- `kotlin-kapt` - annotation processing (Glide compiler)
- `kotlin-parcelize` - Parcelable code generation

## Key Dependencies

**Critical:**
- Retrofit 2.9.0 + `converter-gson` 2.9.0 - HTTP client for the Immich REST API (`app/src/main/java/nl/giejay/android/tv/immich/api/ApiClient.kt`, `ApiClientFactory.kt`, `AuthenticationClient.kt`)
- OkHttp (via Retrofit/Glide integration) - underlying HTTP transport; custom trust-all client in `app/src/main/java/nl/giejay/android/tv/immich/api/util/UnsafeOkHttpClient.kt` (used when "disable SSL verification" is enabled)
- Gson 2.11.0 - JSON (de)serialization for API DTOs in `app/src/main/java/nl/giejay/android/tv/immich/api/model`
- Timber 5.0.1 - logging facade, used across both `app` and `mediaslider` modules

**Infrastructure:**
- Firebase BoM 33.16.0 (`com.google.firebase:firebase-bom`) with `firebase-crashlytics` and `firebase-analytics` - crash reporting and analytics, configured via `app/google-services.json` and the `com.google.firebase.crashlytics` / `com.google.gms.google-services` Gradle plugins
- Google Play Billing (`com.android.billingclient:billing-ktx:8.0.0`) - in-app donation purchases (`app/src/main/java/nl/giejay/android/tv/immich/shared/donate/DonateFragment.kt`, `DonateService.kt`)
- Google Play Services Auth 21.3.0 (`play-services-auth`) - identity/sign-in support
- `custom-qr-generator` 1.6.2 (jitpack) - QR code generation, used for device-pairing/login-by-QR flow

## Configuration

**Environment:**
- Release signing configured entirely via environment variables with dummy fallbacks: `RELEASE_KEYSTORE_PATH`, `RELEASE_KEYSTORE_PASSWORD`, `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD` (`app/build.gradle` `signingConfigs.release`)
- Runtime app configuration (server URL, API key) is entered by the user at runtime and persisted via `SharedPreferences`-backed preference helpers in `app/src/main/java/nl/giejay/android/tv/immich/shared/prefs/` (`Preferences.kt`, `PreferenceManager.kt`, `LiveSharedPreferences.kt`), not build-time secrets
- `local.properties` present (standard Android SDK path file, not committed contents inspected — gitignored per Android convention)
- `app/google-services.json` present (Firebase project config) — existence noted only, not treated as secret content but should not be assumed safe to publish in a public fork

**Build:**
- Root `build.gradle`: plugin/version catalog constants (`kotlin_version`, `nav_version`), Spotless config, repository declarations (`google()`, `mavenCentral()`, `maven { url 'https://jitpack.io' }`)
- `settings.gradle`: module includes — `:app`, `:mediaslider:mediaslider`
- `gradle.properties`: AndroidX flags, Jetifier enabled, Gradle daemon JVM args (`-Xmx2048m`)
- `mediaslider/` is a nested Gradle project with its own `settings.gradle`/`build.gradle` (git submodule per `.gitmodules`), consumed by `app` via `implementation project(path: ':mediaslider:mediaslider')`

## Platform Requirements

**Development:**
- JDK 17
- Android SDK with `compileSdk`/`targetSdk` 36 installed
- Gradle 8.13 (via wrapper, no local Gradle install required)

**Production:**
- Android TV devices, `minSdkVersion 24` (Android 7.0) and up
- Requires network access to a self-hosted or remote Immich server (no bundled backend)
- Distributed as APK (`ImmichTV-<versionName>.apk`, see `create-release.sh`, `get-version.sh`)

---

*Stack analysis: 2026-07-03*
