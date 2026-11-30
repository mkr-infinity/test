# 8. How Movies Load, Play, and Show Up

Answer to: *where does the content come from, how does it load, and how is it
shown to the user?*

Short version: MovieBox is not a single video service. It is a **resource
aggregator**. The backend returns a list of "resources" (files) per title,
each with a source name, uploader, size, date, and URL. The user picks one,
the app resolves a stream, and a custom mpv/ExoPlayer surface plays it. Ads
are injected around that flow by Hisavana mediation.

Everything below is static evidence. The exact API host and media URLs are
inside the ijiami-packed DEX, so they are marked **unknown**.

## Pipeline

```
[Transsion/MovieBox backend]
        |  catalog: titles, posters, episodes
        v
[Detail screen: MovieDetailActivity / fragment_movie_detail_v2]
        |  "Resources are loading..." -> list of resources
        v
[Resource object: source, uploader, size, date, URL]
        |  user taps a resource / episode
        v
[StreamDetailActivity + StreamDetailServiceImpl]
        |  resolve play URL, quality list, subtitles
        v
[ORLongVodPlayerView]
   |-- mpv (is.xyz.mpv.MPVLib) -> Surface
   |-- Media3/ExoPlayer (some paths)
   |-- Alibaba Alivc (live/sports)
        |
        v
[Screen: video + subtitles + controls + ads]
```

## Stage 1 — Catalog and metadata

- The home screen is driven by `assets/appTab.json`: 3 bottom tabs and 12
  home sub-tabs (Football, Trending, Movie, TV, TV Channel, Anime, ShortTV,
  Kids, Education, Music, Game, FightZone). Tab names/icons can be changed
  server-side.
- Posters and artwork come from `https://pbcdn.aoneroom.com/...` (confirmed
  in `appTab.json`; test assets use `test-acdn.aoneroom.com`).
- The detail screen is `MovieDetailActivity`, route `/movie/detail`, with
  `MovieDetailServiceImpl` at `/movie/details`.
- The detail layout `fragment_movie_detail_v2_layout.xml` contains a player
  area (`fl_player`, `fl_full_player_container`), a download button, a
  premium panel (`flPremiumGroup`, `flPortraitPremium`), and a
  `resourceDetectorGroup`.

## Stage 2 — The resource list (the key to "where it takes it from")

This is the most important part of the answer.

The detail page does **not** receive one video URL. It receives a list of
**resources**. Evidence:

- `fragment_episode.xml` has a `resourceRv` RecyclerView, a
  `video_detail_resources` title, `movie_uploaded_by`, and `llLanguage`.
- Strings: `video_detail_resources` = "Resources",
  `movie_detail_select_resources` = "Select resources",
  `movie_detail_res_loading` = "Resources are loading, please wait",
  `sources` = "%d Sources", `name_resource` = "Resource".
- `dialog_resource_detector_layout.xml` shows the fields of one resource:
  - `tvUrl` — the resource URL
  - `base_ui_source` — "Source："
  - `base_ui_uploaded_by` — "The Source is uploaded by"
  - `base_ui_size` — "Size："
  - `base_ui_date` — "Date："
- Strings `resource_detector` / `resources_detector` = "Resources Detector",
  and `resource_request` lets a user ask for missing content ("Tap Give Me
  it... We will find it for you asap").
- `movie_detail_upload_by` / `movie_uploaded_by` = "Resource uploaded by".

**What this means:** each title has multiple files/sources, and some are
attributed to an uploader. The app is a discovery and playback layer over
third-party or user-supplied files, not a single licensed catalog. The
resource object includes the URL, and the "Resources Detector" dialog can
display it.

**What is still unknown:** the actual hostnames inside those URLs. They are
returned by the API at runtime and are not present in resources or native
libraries. The only first-party CDN visible statically is `aoneroom.com`
(artwork).

## Stage 3 — Stream resolution

- Route `/stream/details` → `StreamDetailServiceImpl`.
- `StreamDetailActivity` (`/playvideo/detail`) is the playback screen.
- The player view is `com.transsion.player.ui.longvideo.ORLongVodPlayerView`
  (`long_vod_view_player.xml`).
- `libsaasCorePlayer.so` is the SaaS player wrapper; `libplayer.so` exports
  the mpv JNI surface (`Java_is_xyz_mpv_MPVLib_*`), confirming the
  open-source mpv-android core is used for rendering.
- The player UI keeps a quality/bitrate indicator (`tv_land_bitrate`) and a
  resolution panel (`flResolution`, 298dp side panel in landscape) fed by
  the stream response.

## Stage 4 — How it is shown to humans

### Detail screen

- Poster, title, metadata, seasons/episodes, resource list, language,
  subtitles count, download button, "Confirm and Watch".
- A content warning gate for adult material (`movie_detail_restrict_tips`).
- Premium upsell panel and a "Resources Detector" entry.

### Player screen (`ORLongVodPlayerView`)

- 16:9 video surface with a black background and poster fallback.
- Custom subtitle view (`com.avery.subtitle.widget.SimpleSubtitleView`) with
  top/bottom lines.
- Middle and landscape control bars: play/pause, seek, speed, lock, scale,
  float/PiP, next episode, subtitle settings, language, bitrate, download,
  HD unlock, premium entry.
- Landscape side panel: resolution/quality list (`flResolution`) and a
  premium panel (`flLandscapePremium`).
- Mobile-data warning (`vs_mobile_data`), replay, load-fail, and toast
  stubs.
- Player settings dialog currently exposes auto-miniplayer.

### Playback ads

`playback_intercept_ad_layout.xml` is the in-player ad overlay:

- `flLoadingContainer` — ad loading spinner
- `enter_ad_tip` — `AdInterceptTimerView` countdown before/around content
- `flPauseAdGroup` — 219x123dp native card shown on pause, with close button
- `flLandAdGroup` — fullscreen landscape ad with `AdCountDownView`,
  close button, and rotate/fullscreen button
- `NativeWrapperAdView` — the actual ad container

Other ad surfaces confirmed by layouts:

- Splash: `activity_hisavana_splash.xml`, `activity_palm_store_splash.xml`
- Interstitial: `activity_t_ad_interstitial_*`, `layout_interstitial_ad_video_view.xml`
- Feed native cards: `native_home_tab_apps_grid_layout.xml`,
  `search_result_native_ad_layout.xml`, `adapter_download_item_ad.xml`,
  `post_list_item_native_ad_layout.xml`, `trending_floating_native_ad_layout.xml`
- Detail dialog native ad: `video_detail_dialog_native_ad_layout.xml`
- Download unlock: `dialog_download_intercept_v2_layout.xml`,
  `download_intercept_ad_layout.xml`, `long_vod_dialog_ad_intercept_layout.xml`
- Resolution unlock: `view_resolution_ad_layout.xml`,
  `resolution_ad_native_layout.xml`, `video_resolution_ratio_intercept_layout.xml`

### Ad flow in the player

1. User taps play on a resource.
2. `PlaybackInterceptAdView` may show a pre-roll or "enter ad" countdown.
3. During playback, pause can show a native card
   (`flPauseAdGroup`); landscape can show a fullscreen ad
   (`flLandAdGroup`); a separate ad group container
   (`fl_playing_10_ad_group`) is reserved for an in-playback slot (the ID
   suggests around the 10-minute mark — **[inference]**).
4. Free users may be throttled (`long_vod_cdn_throttle_tip` = "Faster
   Streaming with Premium") and offered Premium or a rewarded ad
   ("Popcorn break", "Watch ad or go Premium to continue").
5. Rewarded ads also gate downloads and HD resolution
   (`co_download_intercept_dialog_*`, `long_vod_reward_intercept_*`).

## Stage 5 — Delivery: CDN, DCDN, and idle sharing

Confirmed:

- Artwork is served from `aoneroom.com` CDNs.
- `long_vod_cdn_throttle_tip` proves the app deliberately throttles free
  streaming and upsells Premium for speed.
- `assets/mpv/cacert.pem` is a bundled CA store, so the player's HTTP stack
  uses its own TLS trust roots.
- `idle_data_share` setting: "Allow the use of your device's idle resources
  and IP address to download public network data from the internet." This
  is a **P2P / DCDN bandwidth-sharing client**.
- `assets/hisavana_ab_data.json` contains an `isSupportDcdn` A/B flag
  (`false`/`true`), confirming DCDN is a real delivery mode in the ad stack.

**Inference:** content delivery can mix a central CDN with peer-assisted
DCDN. The app may fetch parts of a stream from other devices' idle
bandwidth, which lowers CDN cost and can improve speed in dense regions.
The exact split (content vs ads) is not confirmed statically.

## Where the ads come from

- **Hisavana mediation 3.6.8.2** (`com.cloud.hisavana.sdk`,
  `com.hisavana.mediation`) is the primary ad layer. It is Transsion's own
  mediation platform.
- Demand sources present in the APK:
  - **ByteDance Pangle 7.1.1.4** (`com.bytedance.sdk.openadsdk`)
  - **Vungle** (`com.vungle.ads`)
  - **Mintegral / MBridge** (`com.mbridge.msdk`)
  - **Google Ads** (`ACCESS_ADSERVICES_*`, `AD_ID`)
- `assets/hisavana_ab_data.json` holds project/layer/experiment IDs and
  country/language/version targeting, including the DCDN flag.
- The app asks Hisavana for a placement; mediation picks a network and
  returns a native/video/rewarded ad; `NativeWrapperAdView` renders it.
- Placements observed in layouts: splash, interstitial, home feed, search
  results, download list, detail dialog, player pre-roll/pause/landscape,
  download unlock, resolution unlock, and rewards.

## Why the exact source hosts are not visible

The real networking code is inside the ijiami-encrypted payload
(`classes.dex` is only a 4-class shell; see doc 1). Static analysis can see
the **shape** of the flow (resources, fields, UI, ad slots) but not the
API responses or the media hostnames. Confirming those needs a runtime
capture on an owned device, which is outside the current static-only scope.

## Clean-room takeaway

If you rebuild this, do **not** copy the aggregator model. Use a licensed
catalog with a single controlled origin:

- One metadata API you own.
- One signed stream URL per episode, short expiry.
- One CDN (plus optional standard HTTP caching), no P2P client.
- One ad stack or none; no five-SDK mediation.
- No "resource uploader" surface unless you have rights clearance and
  moderation.
