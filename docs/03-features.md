# 3. Feature Inventory

Sources: `assets/appTab.json`, `routeMap.json`, `res/values/strings.xml`
(2,991 strings), decoded manifest. Strings are product copy and therefore
strong evidence of shipped behavior.

## Navigation

Three bottom tabs (`appTab.json`):

1. **Home** (`BT_HOME`) — 12 sub-tabs: Football, Trending, Movie, TV, TV
   Channel, Anime, ShortTV, Kids, Education, Music, Game, FightZone
   (Wrestling). All `displayType: REDIRECT`, driven server-side.
2. **Downloads** (`BT_DOWNLOADS`)
3. **Me** (`BT_ME`)

`isUgcEnabled` and `version`/`badgeVer` in the same file mean tabs, icons,
and badges are remotely configurable.

## Content types

- Movies, TV series, anime, short TV (vertical drama), live TV channels,
  live sports, music, education courses, kids content.
- UGC: posts, short videos, comments, likes, favorites, hashtags, local
  video upload, film reviews, location tagging.
- Social "rooms": create/join audio or video rooms, hot rooms, group detail,
  room messages.
- Mini-apps and games via the ByteDance-style container.

## Playback

- Custom **mpv/FFmpeg** player (`libmpv.so`, `libplayer.so`,
  `libsaasCorePlayer.so`) plus **Media3/ExoPlayer** for downloads/reminders.
- Alibaba Cloud Player (Alivc) FFmpeg + license for certain streams.
- Strings confirm: subtitle selection and download, audio track selection,
  playback speed, 5.1/7.1 surround labels, PiP/miniplayer
  (`auto_activate_miniplayer`), autoplay (Wi-Fi vs mobile data), continue
  watching, episode reminders (`appointment_*`), cast/float player routes.
- "Download & Play" supports playing a partially downloaded file
  (`download_playing_downloading_tips`).

## Downloads

- Download panel, series list, per-episode selection, quality choice,
  estimated size per episode, subtitle download.
- Play history and "transfer from other device" (Wi-Fi Direct transfer
  module: create/connect/status).
- Save to gallery/album, FileProvider at
  `com.community.mbox.in.download.fileprovider`.
- **Ad-gated downloads**: `download_ad_unlock_limit_reached` — daily ad
  unlock limit, upgrade to Premium for more.
- Premium download perks: `download_premium_pro_faster`,
  "Multi-downloads", 720P+ quality (`user_premium_purchase_tips`).
- Native `libsaasDownloader.so` + `libfile_lock_pgl.so` suggest a custom
  multi-threaded downloader with file locking, not just ExoPlayer's
  DownloadManager.

## Accounts and identity

- Transsion account (`com.transsion.al.ka.AccountService`, exported),
  Google Sign-In (`RevocationBoundService`), email sign-up
  (`login_premium_sign_up_email`).
- Country selection at login; 100+ locales; `sub_def_la.json` lists 13
  primary languages (English, Hindi, French, Indonesian, Portuguese, Arabic,
  Urdu, Bengali, Punjabi, Hausa, Swahili, Chinese, Russian).
- Premium is device-bound until linked: "Link it to an account so you can
  enjoy it across all your devices" (`login_premium_secure_*`).
- Kids profiles with PIN management.
- Device management screen (logged-in devices).

## Monetization surfaces

- Premium subscription (weekly/monthly; see doc 5).
- Rewards center, points history, daily tasks, lottery, invitation codes,
  "Invite & Earn Free Premium".
- Rewarded ads to unlock downloads and long-VOD playback ("Popcorn break").
- Game center and "task center" (play games / install apps for coins).
- Palm Store cross-promotion ("Download By Palm Store").

## Ads

- **Hisavana** mediation 3.6.8.2 (Transsion's own ad platform) — 42 string
  hits, 16 activities, config provider.
- **ByteDance Pangle** 7.1.1.4.
- **Vungle**, **Mintegral** (MBridge), **Google Ads** (AD_ID permission,
  `INTEGRATION_MANAGER=webview`).
- Wrapper/native ad views, store-mark views, ad choice overlays.

## Platform integrations

- Push: FCM + Transsion push/mpush.
- Widgets: hot subject, play, sport schedule.
- Share targets: WhatsApp, Instagram, Xender, SHAREit, Telegram.
- Deep links / queries for YouTube, Palm Store, Play Store.
- Wi-Fi Direct transfer between devices.
- Cast/float player route (`/audio/float`).

## Inference

The feature set is a "super-app" pattern: one install that can be steered
server-side into different regional products (movies vs short drama vs
sports vs UGC) without an app update. The remote tab config plus TheRouter
routes plus mini-app container are the three mechanisms that enable this.
