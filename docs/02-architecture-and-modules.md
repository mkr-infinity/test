# 2. Architecture and Module Map

Sources: decoded `AndroidManifest.xml`, `assets/therouter/routeMap.json`
(114 routes), `assets/appTab.json`. Route strings are evidence that the class
exists in the real (packed) DEX.

## Build shape

- Single-module APK, no split APKs.
- Native Android + Java/Kotlin, AndroidX, Material Components.
- **TheRouter** (`com.therouter`) for inter-module navigation. A JSON route
  map shipped in assets lets modules navigate without compile-time deps —
  typical of a multi-team super-app.
- **Tinker 1.9.15.2** (`com.tencent.tinker`) hotfix framework, with 52 loader
  activities and a custom `com.transsion.tinker.lib` service. TINKER_ID is
  `tinker_id_50020139`.
- `appComponentFactory` + `Application` are ijiami stubs (see doc 1).

## Manifest component counts

| Component | Count | Dominant namespaces |
|---|---|---|
| Activities | 287 | Tencent Tinker loader (52), Transsion ads (44), Transsion user center (25), Hisavana ads (16), ByteDance Pangle (14), Transsion mini-apps (13) |
| Services | 38 | Mini-app IPC (5), Tinker (4), Play services (3), downloads, push, media session, WorkManager |
| Receivers | 19 | Widgets, push, WorkManager, profile installer |
| Providers | 13 | FileProviders, TheRouter, Firebase, Hisavana, Vungle, account sync |

## Product modules (from route table)

| Module | Routes | Representative classes |
|---|---|---|
| Home / discovery | 11 | `MainActivity`, `CategoryActivity`, `FilterActivity`, `RankAllActivity`, `OperateActivity`, UGC hashtag/ranking |
| Movie detail | 3 | `MovieDetailActivity`, `MovieDetailServiceImpl`, `MovieStaffActivity` |
| Video / stream detail | 3 | `StreamDetailActivity`, `StreamDetailServiceImpl`, music detail |
| Short TV | 5 | `ShortTvListActivity`, category, playlist, favorites |
| UGC short video | 2 | `ShortTvListActivity` (pugc), favorites |
| Post / social feed | 9 | `PostDetailActivity`, comments, favorites, feedback, local video |
| Rooms (audio/social) | 8 | create/detail/home/hot/list/my/others, group detail |
| User center | 17 | profile, settings, messages, device management, QR code, kids profiles + PIN |
| Login | 2 | `LoginProvider`, country selector |
| Downloads | 7 | panel, series list, history, transfer, UGC downloads |
| Member / premium | 6 | `MemberActivity`, `MemberPremiumFragment`, points history, ad task |
| Commercialization | 6 | game center, dialogs, game resources, task center, PS link |
| Rewards / fission | 5 | rewards center, claim reward, invitation code |
| Push | 3 | `PushProvider`, `PushApiImpl`, test activity |
| Sports | 4 | match detail, matches, season detail, standings |
| Education | 2 | course list, history |
| Transfer | 4 | status, provider, Wi-Fi create/connect |
| Web / mini-app | 2 | `WebActivity`; `com.cloud.tmc.miniapp` runtime |
| Audio | 2 | audio API, floating player |
| Ads | 1 | `WrapperAdProvider` |

## Mini-app / hybrid runtime

`com.cloud.tmc.miniapp` (Transsion Mini-Cloud?) with IPC services in a
`:mini` process, BLE service, V8 base URL, and offline bundles under
`assets/mini_offline/`. Meta-data shows SDK `12.0.14-mb`, hosts
`api.byte-app.com`, `api.eagllwin.com`, `api.sunnbird.com`,
`api-fat1.dlight-app.com`, CDN on Aliyun EU. This is ByteDance's mini-app
container (Byte-app) white-labelled for Transsion.

`assets/ShellJSBridge/byteh5bridge_v240815.aio.min.js` and
`assets/injectjavascript/byteh5*.js` confirm a WebView JS bridge and
ByteDance H5 monitoring/prefetch/privacy injection.

## Background work

- WorkManager (`androidx.work`) for config refresh, downloads, push.
- `DownloadGuardService` + `ForegroundService` keep downloads alive.
- `MediaService` (foreground, `mediaPlayback`) for playback session.
- `PlatformSchedulerService` (Media3) for episode reminders.
- FCM (`FirebaseMessagingService`) plus Transsion push
  (`com.transsion.push`, `com.transsion.mpush`, `tpush` meta-data).

## Inference

The module split maps cleanly onto teams: home/discovery, detail/player,
UGC/social, rooms, user center, download, monetization, ads, mini-app,
push/platform. A clean-room rebuild should use the same boundaries but a
single Gradle multi-module project rather than TheRouter string routing.
