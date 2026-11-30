# 5. Payments, Entitlements, Downloads, and Playback

## Payment rails (confirmed components, mixed monetization)

The app ships **three payment paths**, which is unusual and region-driven:

### 1. Google Play Billing
- `com.android.vending.BILLING` permission.
- Play Billing client **6.1.0** (`com.google.android.play.billingclient.version`).
- Raw protocol files:
  `res/raw/com_android_billingclient_registration_info.binarypb` and
  `..._heterodyne_info`.
- Copy explicitly describes Play subscription management: "access Google
  Play Store > Avatar > Payment and Subscription > Subscription."
- SKU copy: `member_sku_1_time_payment` = "1-time-payment",
  `member_retention_dialog_default_price` = `$0.99`,
  `member_retention_dialog_default_original_price` = `$2.99`,
  `member_retention_dialog_default_billing_period` = `/week`,
  `member_next_billing_date`.

### 2. Transsion Pay (`com.tn.tranpay`)
- Activities: `PayActivity`, `TranPayTransparentActivity`,
  `TranPayWebActivity`.
- Strings cover amount, payment method, frequently used methods, confirm,
  cancel, "Abandon this transaction?", and **CNIC number** (Pakistani
  national ID). Also "Airtime + Chance to Win Big Prizes" and "complete a
  small top-up to verify your account and redeem this item."
- **[inference]** This is a carrier/airtime and local-wallet rail for
  markets where Play Billing is weak (Pakistan, parts of Africa/Asia).

### 3. Transsion payment library + Palm Store
- `com.transsion.payment.lib.strategy.ui.PayWebActivity` — a strategy-based
  web payment screen.
- Palm Store (`com.transsnet.store`) is queried and used for distribution:
  "Download By Palm Store", "Download in progress in Palm Store".

### SKU / rights config

`assets/skulist.json` ships a `memberRights` list and `skuList: null`:

- "No disturbing ads"
- "Enjoy 720P quality videos"
- "Multi downloads at once"

`skuList` being null confirms that **product IDs and prices are fetched from
the server**, not hardcoded. The three rights match the premium copy exactly.

## Subscription and entitlement model

Module: `com.transsion.member` (6 routes) plus
`com.transsion.room.sub.activity.subscription.*`.

Screens: `MemberActivity`, `MemberFragment`, `MemberPremiumFragment`,
`MemberProvider`, `MemberTaskAdActivity`, `PointsHistoryActivity`,
`SubscriptionActivity`, `SubscriptionListActivity`,
`ResolutionUnlockActivity`.

Confirmed benefit copy:

- `user_premium_purchase_tips`: **"No ads · 720P quality ·
  Multi-downloads"**
- `download_premium_pro_faster`: "Download Faster with Premium Pro"
- `download_unlock_by_member`: "Unlock with membership"
- `long_vod_unlock_720p_up_quality_with_premium`: "Unlock %s+ quality with
  Premium"
- Live sports: premium preview windows (`%d-Min Preview`,
  `%d-Sec Preview`), "Unlock full access to this live",
  "Premium Content Unlocked".
- 1-day free trial: `claimed_succeed_1_day`.
- Retention offer: $0.99/week vs $2.99/week list price.
- Points/coins: claim points, points history, rewards center, lottery,
  invitation/fission codes, "Invite & Earn Free Premium".

**Entitlement shape [inference]:** a `premium` flag plus expiry, cached
locally and linked to the Transsion account; separate booleans for
ad-free, 720p, multi-download, and live sports. Download unlocks are also
metered by a daily rewarded-ad counter, so there are two parallel gates:
**subscription** and **ad quota**.

## Download pipeline

Components:

- `com.transsnet.downloader.DownloadManagerApi` (route `/download/provider`)
- `DownloadPanelActivity`, `DownloadSeriesListActivity`,
  `AllHistoricalPlayRecordActivity`, `TransferActivity`
- `UGCDownloadCollectionListActivity`, `UGCMyDownloadsActivity`
- `ForegroundService`, `DownloadGuardService`
- `com.transsion.player.exo.DemoDownloadService` (Media3/ExoPlayer
  `DownloadService`, foreground type `dataSync`)
- Native: `libsaasDownloader.so`, `libfile_lock_pgl.so`,
  `libbuffer_pgl.so`
- `FileProvider` authority: `com.community.mbox.in.download.fileprovider`

Confirmed behavior from strings:

- Per-episode selection and quality choice with size estimate
  (`download_quality_per_episode_size`, `download_ep_selected_count`).
- Subtitle download ("Subtitles are only available on MovieBox").
- Play while downloading, including partially downloaded files.
- Save to gallery/album; move to album; media permission prompts.
- Transfer from another device over Wi-Fi Direct (`/transfer/*`).
- Ad-gated downloads with a daily limit; premium bypasses/extends the
  limit.
- "Download again", cache display, delete confirmation.

**[inference]** The custom `libsaasDownloader.so` handles segmented HTTP
downloads and DRM-free media caching; ExoPlayer's `DownloadService` covers
the Media3 path. The dual stack suggests a migration in progress or
different content types (VOD vs short TV).

## Playback pipeline

Three players coexist:

1. **mpv/FFmpeg** — `libmpv.so`, `libplayer.so`, `libsaasCorePlayer.so`,
   `libav*`, `libsw*`. Used by `com.transsion.player.*`.
2. **Media3/ExoPlayer** — `MediaService` (foreground `mediaPlayback`),
   `PlatformSchedulerService` (reminders), download service, custom controls
   strings (`exo_controls_*`).
3. **Alibaba Alivc** — `libalivcffmpeg.so`, `assets/license.crt`,
   `com.aliyun.alivc_license.*` meta-data. Likely for live sports/TV.

Player features confirmed by strings/resources:

- Subtitle and audio-track selection, playback speed, 5.1/7.1 labels.
- Miniplayer and PiP (`auto_activate_miniplayer`, floating player route
  `/audio/float`).
- Autoplay policy: always on Wi-Fi; follows toggle on mobile data.
- Continue watching, episode reminders/appointments.
- Long-VOD rewards gate: "Watch ad or go Premium to continue",
  "Popcorn break", skip if no ad available.
- Landscape double-tap seek animations
  (`video_land_double_click_forward/backward.json`).
- `mpv/cacert.pem` bundles a CA store for the player's HTTP stack.

## What is still unknown

- Exact SKU IDs and prices per country (only retention copy is visible).
- Server-side entitlement check logic and receipt validation endpoint.
- Whether TranPay is active in the India build or only enabled for other
  regions via remote config. **[needs confirmation]**
- DRM: no Widevine/PlayReady classes observed in the readable layer. The
  `META-INF/.../drm/` entries are build metadata, not proof of content DRM.
  Playback appears to be DRM-free HLS/MP4. **[inference, verify after
  unpacking]**
