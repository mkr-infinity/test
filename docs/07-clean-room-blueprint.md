# 7. Clean-Room Rebuild Blueprint (GitHub Actions Only)

Status: **plan only.** No code from the APK is used. This document describes
behavior and structure; every implementation choice below is original.

## Clean-room rules

1. Implement from this knowledge base's **behavior descriptions**, not from
   decompiled code. Do not copy class names, route strings, resource names,
   layouts, drawables, or assets.
2. Do not reuse MovieBox/Transsion/Hisavana/Pangle/Vungle/Mintegral SDKs,
   keys, certificates, or endpoints.
3. The rebuild must serve content the operator is licensed to distribute.
   Do not scrape or redistribute the original catalog.
4. Do not reproduce the packer, Tinker hotfix, mini-app container, or
   multi-rail payment bypass. Those are liabilities, not features.
5. Builds run on GitHub Actions. No local Gradle/Android builds.

## Product scope

The original is a super-app with 20+ modules. A rebuild should ship a
narrow, coherent MVP and add modules behind feature flags.

### MVP (v1)

- Home with server-driven sections (trending, movies, series)
- Search with history and suggestions
- Title detail (metadata, seasons/episodes, related)
- Playback (HLS, subtitles, audio tracks, resume, PiP)
- Downloads (queue, pause/resume, quality choice, offline playback)
- Account (email or OAuth), profile, device list
- Premium (Play Billing subscription, entitlement sync)
- Settings, language, playback/download preferences

### Later (v2+)

- Live TV / sports (EPG, live entitlements)
- Short vertical drama feed
- UGC posts/comments (moderation required)
- Social rooms (audio/video) — high cost, separate service
- Kids profiles with PIN
- Rewards/coins/invites
- Mini-apps — avoid unless there is a strong product reason

## Architecture

Multi-module Gradle, layered, feature-isolated. Replace TheRouter string
routing with type-safe Navigation; replace the packed monolith with normal
modules.

```
:app
:core:common          coroutines, Result, dispatchers, clock
:core:model           pure Kotlin models (Title, Episode, Stream, Entitlement)
:core:network         Retrofit/OkHttp, auth interceptor, error mapping
:core:database        Room entities/DAOs, migrations
:core:datastore       DataStore preferences, session, download settings
:core:designsystem    Compose theme, tokens, reusable components
:core:player          Media3 wrapper, track/subtitle selection, PiP
:core:download        WorkManager queue, file store, offline playback
:core:testing         fakes, fixtures, test rules
:feature:home
:feature:search
:feature:detail
:feature:player
:feature:downloads
:feature:profile
:feature:member
```

Dependency direction: `feature -> core`, never `feature -> feature`.
`:app` wires navigation and DI only.

### Tech choices

| Concern | Original (observed) | Rebuild |
|---|---|---|
| Language/UI | Java/Kotlin + XML views | Kotlin + Jetpack Compose + Material 3 |
| Navigation | TheRouter string routes | Navigation Compose, type-safe routes |
| DI | unclear (packed) | Hilt |
| Networking | packed, custom signing | Retrofit + OkHttp + kotlinx.serialization |
| Images | Glide + Cronet | Coil |
| Local DB | MMKV + Room present | Room (structured) + DataStore (flags) |
| Playback | mpv + ExoPlayer + Alivc | Media3 ExoPlayer only |
| Downloads | custom native + Exo DownloadService | Media3 `DownloadManager` + WorkManager |
| Payments | Play Billing + TranPay + Palm Store | Play Billing only, server-validated |
| Push | FCM + Transsion push | FCM (optional) |
| Hotfix | Tinker | Play App Bundles / in-app updates |
| Ads | 5 mediated SDKs | none in MVP; one consent-aware SDK later |
| Mini-apps | ByteDance container | not in scope |

### Why drop the exotic pieces

- **mpv/Alivc:** two extra native players add size, CVEs, and codec
  complexity. Media3 covers HLS/DASH, subtitles, and PiP. Add FFmpeg only
  if a measured codec gap appears.
- **TheRouter:** string routes lose compile-time safety. Navigation Compose
  gives type-safe arguments and deep links.
- **Tinker:** Play App Bundles and in-app updates remove the need for a
  custom hotfix loader.
- **Multi-rail payments:** Play Billing is the only rail a clean-room app
  can implement without carrier/store partnerships. Add local rails only
  with real contracts.
- **Ad mediation:** five SDKs mean five privacy disclosures and five
  supply-chain risks. Start with none.

## Data and API contract

Define an original API. Do not reuse observed endpoints or signing
schemes.

```
GET  /v1/home?locale=&page=
GET  /v1/search?q=&type=&page=
GET  /v1/titles/{id}
GET  /v1/titles/{id}/episodes
GET  /v1/streams/{episodeId}        -> manifest URL + expiry
GET  /v1/me
GET  /v1/me/entitlements
POST /v1/auth/login
POST /v1/auth/refresh
POST /v1/billing/verify             -> server validates Play purchase
```

Rules:

- Bearer access token (short-lived) + rotating refresh token.
- Server-side entitlement is the source of truth; the client caches a signed
  snapshot with expiry.
- Stream URLs are short-lived signed URLs; never permanent media links.
- Use TLS only, certificate pinning for the API host, no secrets in the APK.
- Version the API; return stable error codes.

### Entitlement model

```
Entitlement(
  tier: FREE | PREMIUM,
  expiresAt: Instant?,
  features: Set<Feature>,   // AD_FREE, HD_720, MULTI_DOWNLOAD, LIVE_SPORTS
  source: PLAY | PROMO | TRIAL,
  deviceId: String?
)
```

- One server record per account, mirrored to devices.
- Downloads check entitlement offline against the signed snapshot; refresh
  on reconnect.
- Ad-gated quotas (if ads exist) are server counters, not local flags.

## Playback design

- Media3 `ExoPlayer` with `DefaultMediaSourceFactory`; HLS first.
- Track selection UI for audio/subtitles; subtitle side-loading.
- `MediaSessionService` for background audio and notification controls.
- PiP via `PictureInPictureParams`; miniplayer as a Compose overlay bound to
  the same player instance.
- Resume positions stored per profile in Room, synced best-effort.
- If content is licensed with DRM, use Widevine via Media3; otherwise do not
  pretend to have DRM.

## Download design

- `WorkManager` unique work per episode, constrained on network.
- Media3 `DownloadManager` for segmented media; Room for queue state.
- Quality selection with size estimate; Wi-Fi-only default.
- Pause/resume, retry with backoff, storage-low handling.
- Files in app-scoped storage; optional export to MediaStore with consent.
- Offline playback reads the same `MediaItem` from the download index.
- Entitlement check before enqueue and before playback.

## Payments design

- Play Billing `BillingClient` with monthly/annual base plans.
- Purchase token sent to `POST /v1/billing/verify`; server calls Google Play
  Developer API and stores the entitlement.
- Handle pending purchases, acknowledgement, grace period, account hold,
  revocation, and restore.
- No card data ever touches the app.
- Promo/trial codes are server-issued and rate-limited.

## Security baseline

- No hardcoded secrets; use Play App Signing and CI secrets.
- `network_security_config` with cleartext disabled and pinning for API.
- Minimal permissions: INTERNET, ACCESS_NETWORK_STATE, POST_NOTIFICATIONS,
  FOREGROUND_SERVICE_MEDIA_PLAYBACK, FOREGROUND_SERVICE_DATA_SYNC. No
  install-packages, overlay, settings, contacts, or calendar.
- Exported components only where required, with permissions.
- R8/ProGuard for release; no debug logging of tokens.
- Dependency and secret scanning in CI.

## Repository layout

```
cleanroom/
  settings.gradle.kts
  build.gradle.kts
  gradle/libs.versions.toml
  app/
  core/{common,model,network,database,datastore,designsystem,player,download,testing}/
  feature/{home,search,detail,player,downloads,profile,member}/
  .github/workflows/android.yml
```

## GitHub Actions CI

Use one workflow for PR checks and one for release. Cache Gradle, pin the
JDK, upload reports and artifacts. No signing material in the repo.

```yaml
name: android-ci
on:
  pull_request:
  push:
    branches: [main]
    tags: ["v*"]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
      - uses: gradle/actions/setup-gradle@v4
        with:
          cache-read-only: ${{ github.event_name == 'pull_request' }}
      - name: Lint
        run: ./gradlew lintDebug --no-daemon
      - name: Unit tests
        run: ./gradlew testDebugUnitTest --no-daemon
      - name: Assemble debug
        run: ./gradlew assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: reports
          path: |
            **/build/reports/lint-results-debug.*
            **/build/reports/tests/
      - uses: actions/upload-artifact@v4
        with:
          name: app-debug
          path: app/build/outputs/apk/debug/*.apk

  release:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: build
    runs-on: ubuntu-latest
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
      - uses: gradle/actions/setup-gradle@v4
      - name: Decode keystore
        env:
          KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
        run: echo "$KEYSTORE_BASE64" | base64 -d > "$RUNNER_TEMP/release.keystore"
      - name: Bundle release
        env:
          KEYSTORE_PATH: ${{ runner.temp }}/release.keystore
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
        run: ./gradlew bundleRelease --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: app-release-aab
          path: app/build/outputs/bundle/release/*.aab
```

Notes:

- `gradle/actions/setup-gradle@v4` handles caching and the wrapper.
- Keep `--no-daemon` on small runners to avoid memory surprises.
- Add `concurrency` to cancel superseded PR runs.
- Add a nightly dependency/vulnerability scan only after the module graph is
  stable.

## Milestones

1. **M0 — skeleton (week 1):** Gradle modules, CI green, empty Compose app,
   theme, navigation, DI.
2. **M1 — catalog (weeks 2–4):** API contract, home, search, detail, Coil,
   paging, error/empty states.
3. **M2 — playback (weeks 5–6):** Media3, HLS, tracks, subtitles, PiP,
   resume, media session.
4. **M3 — downloads (weeks 7–9):** WorkManager queue, quality selection,
   offline playback, storage management.
5. **M4 — accounts + premium (weeks 10–12):** auth, entitlement sync, Play
   Billing, receipt validation, restore.
6. **M5 — polish:** accessibility, RTL, 100+ locale readiness, performance,
   crash-free target, store listing.

## Effort shape

- 1 Android engineer: MVP in ~12–16 weeks.
- 2 engineers (app + backend): ~8–10 weeks for M0–M4.
- Add a designer and a QA engineer for store readiness.
- Live sports, UGC, rooms, and mini-apps each add a separate backend team;
  do not bundle them into the first release.

## What not to reproduce

- ijiami packing, SecLLVM, UPX loader, encrypted asset payloads
- TheRouter route strings and class names
- Tinker hotfix loader
- Transsion account/push/Palm Store integrations
- Hisavana/Pangle/Vungle/Mintegral ad mediation
- Hardcoded gateway/push/license keys
- Cleartext traffic and exported cleaner/account providers
- The exact tab names, icons, copy, and artwork
- The dual/triple player stack

## Open decisions for the user

- Backend: build original, or integrate an existing licensed catalog API?
- Monetization: subscription only, ads only, or both?
- Regions/languages for launch (the original ships 100+ locales; start with
  2–3).
- DRM: licensed content may require Widevine; confirm before M2.
- Branding: new name and assets, or a licensed white-label?
