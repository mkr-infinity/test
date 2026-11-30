# 4. Backend, Auth, and Security Notes

## What is visible statically

The real networking code is inside the packed DEX, so the **primary API
gateway is not yet confirmed**. These hosts are visible in resources and
assets:

| Host | Role (evidence) |
|---|---|
| `pbcdn.aoneroom.com` | Image CDN for tab icons and artwork (`appTab.json`) |
| `test-acdn.aoneroom.com` | Test/alt CDN, referenced in bundled HTML/JS |
| `api.byte-app.com` | Mini-app API base (`MINI_APP_BASE_URL`) |
| `api-static.byte-app.com` | Mini-app static resources |
| `app-oss.byte-app.com` | Mini-app OSS/CDN |
| `api.eagllwin.com` | Mini-app config + ad submit form |
| `api.sunnbird.com` | Mini-app login API |
| `api-fat1.dlight-app.com` | Mini-app upload endpoint |
| `h5.dlight-app.com` | H5 pages |
| `transsion-miniapp-android-cdn.oss-eu-central-1.aliyuncs.com` | Mini-app CDN (meta-data, truncated in manifest) |

`aoneroom.com` is the strongest candidate for the media/CDN brand domain;
`dlight-app.com`, `eagllwin.com`, `sunnbird.com`, and `byte-app.com` belong
to the mini-app stack. **[inference]** The main VOD API is probably a
different host that is only referenced from the encrypted DEX.

## Auth model (partially confirmed)

- Transsion account service is exported:
  `com.transsion.al.ka.AccountService` / `AccountSyncService`, with a
  `AccountSyncContentProvider` bound to
  `com.community.mbox.in.storage.account.sync`. This is the device account
  integration used by Transsion phones.
- Google Sign-In (`com.google.android.gms.auth.api.signin.RevocationBoundService`)
  and Firebase are present.
- Email sign-up exists ("Sign up with Email").
- Login has a country selector (`/loginapi/select_country`).
- Premium is **device-bound until linked**: copy says "Your Premium is now
  active. Link it to an account so you can enjoy it across all your devices
  and never lose access." That implies entitlement is first stored locally
  (or by device ID) and only later attached to an account. **[inference]**
- The client appears to sign API requests with a bundled secret; the exact
  mechanism is inside the packed DEX. **No secret names or values are
  reproduced here.** A clean-room app should use short-lived tokens and
  server-side validation instead.

## Transport security

`res/xml/network_security_config.xml`:

- `<base-config cleartextTrafficPermitted="true">` — HTTP is allowed
  app-wide.
- One `<domain includeSubdomains="true">aoneroom.com</domain>` entry with no
  pinning.
- `<debug-overrides>` trusts user-installed CAs (only active in debuggable
  builds).
- Manifest also sets `android:usesCleartextTraffic="true"`.

**Observation:** cleartext is permitted for all domains. Combined with the
absence of pinning, this is a MITM risk on hostile networks. Do not test
this against live services; it is documented for defensive review only.

## Permissions (high-risk subset)

From the manifest:

- `REQUEST_INSTALL_PACKAGES`, `SYSTEM_ALERT_WINDOW`, `READ_SETTINGS`,
  `WRITE_SETTINGS`
- `CAMERA`, `RECORD_AUDIO`, `ACCESS_FINE_LOCATION`,
  `ACCESS_COARSE_LOCATION`, `ACCESS_MEDIA_LOCATION`
- `GET_ACCOUNTS`, `AUTHENTICATE_ACCOUNTS`
- `READ_CALENDAR`, `WRITE_CALENDAR`
- `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE` (maxSdk 32),
  `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_AUDIO`,
  `READ_MEDIA_VISUAL_USER_SELECTED`
- `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`, `NEARBY_WIFI_DEVICES`,
  `MANAGE_WIFI_NETWORK_SELECTION` (Wi-Fi Direct transfer)
- `POST_NOTIFICATIONS`, `USE_FULL_SCREEN_INTENT`,
  `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`
- `AD_ID` / `ACCESS_ADSERVICES_*`, `BILLING`, `FOREGROUND_SERVICE*`,
  `RECEIVE_BOOT_COMPLETED`
- Custom Transsion permissions: `com.transsion.dataservice.permission.*`,
  `com.transsion.tpush.permission.*`

**Not present:** `MANAGE_EXTERNAL_STORAGE`, `READ_CONTACTS`,
`WRITE_CONTACTS`. The exported `FastCleanerProvider` is named like a
cleaner/contacts integration but the app does not request contacts
permission.

**Oddity:** the manifest declares `android.permission.FPOST_NOTIFICATIONS`,
which is not a real Android permission (typo). It also declares the real
`POST_NOTIFICATIONS`.

**Observation:** the permission surface is much broader than a video player
needs (contacts, calendar, accounts, install packages, overlay). The
`com.transsion.al.ka.FastCleanerProvider` is exported and named like a
contacts/cleaner integration. Treat as privacy-sensitive.

## What is needed to finish this document

1. Unpack the ijiami DEX (device dump or approved unpacking path).
2. Enumerate Retrofit/OkHttp interfaces and interceptors in the real DEX.
3. Capture the request-signing algorithm (defensive documentation only, no
   replay).
4. Map token refresh, device binding, and premium entitlement checks.
