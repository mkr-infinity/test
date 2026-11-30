# 9. Full Backend Analysis + No-Ads Rebuild — What It Takes

Goal: move from the static surface (manifest, resources, assets, native libs)
to the full behavior — API, auth, catalog, resources, streams, downloads,
entitlements, ads — and then build an original app with **no ads**.

## The blunt summary

Static analysis has hit its ceiling. The real code is ijiami-packed, so the
API layer, signing, and stream resolution are not in the readable DEX. Full
details require **dynamic analysis on a real device + network capture + a
stronger machine**.

Even then, "the backend" means **client-observed API contracts**, not server
source. Server-side logic (recommendations, fraud checks, licensing deals,
CDN origin) stays opaque.

And the no-ads rebuild has a hard truth: removing ads is the easy part. The
hard part is **content rights**. The original is a resource aggregator of
third-party/user files. Cloning that pipeline is still infringement, with or
without ads. A legal rebuild needs licensed, public-domain, or self-owned
media.

## What I need from you

### 1. Dynamic-analysis approval
Static authorization is already recorded. Dynamic instrumentation is a
separate step: attaching Frida, dumping process memory, and intercepting
traffic. Confirm you want that on an app you own.

### 2. A device
Best: an owned **arm64 Android phone, Android 8–14**, USB debugging on,
4+ GB RAM, 10+ GB free. Rooted (Magisk) is preferred so a proxy CA can be
installed as a system certificate. Do not use your daily driver if you can
avoid it.

Alternative: a cloud device (Corellium, Genymotion SaaS, BrowserStack) if
you do not want to root a physical phone. The app may detect emulators, so a
real ARM device is more reliable.

### 3. A test account
Create a throwaway account (email or Google). No real payment, no real card.
Premium flows can be documented without buying.

### 4. Network capture
Laptop + phone on the same Wi-Fi, mitmproxy or Charles. The release build
does not trust user CAs (only `debug-overrides` does), so either:
- root the phone and install the CA as a system cert, or
- hook the TrustManager with Frida (more invasive).

The manifest allows cleartext and has no certificate pinning, which makes
capture easier once the CA is trusted.

### 5. A stronger analysis machine
The laptop has 3.6 GiB RAM. A dumped real DEX is likely 100+ MB, and JADX
needs 4–8 GB heap. Recommended: a temporary cloud VM with 8–16 GB RAM and
20 GB disk. Alternative: a private GitHub Actions runner (the APK and dump
must never go to a public repo).

### 6. A content-source decision
This determines whether the rebuild is legal:
- licensed catalog,
- public-domain / Creative Commons,
- your own media library (Jellyfin/Plex style),
- or user-supplied local files only.

I cannot help replicate the original's unlicensed source aggregation.

## The work plan

### Phase A — Runtime unpack (1–2 days)
- Install the APK on the device and launch it.
- Attach Frida; ijiami checks `TracerPid` in `libijm_linker.so`, so the
  anti-debug path has to be handled. This is anti-tamper evasion and needs
  your explicit approval.
- Dump the decrypted DEX from process memory (map scan + memory read, or
  hook `DexClassLoader`).
- Pull all DEX files, verify `dex\n` headers, run JADX on the cloud VM.
- Output: real package map, Application class, network stack, DI, feature
  modules.

### Phase B — Network map (2–4 days)
- Proxy the device; exercise read-only flows: home, search, detail, play,
  download list, profile, premium page.
- Record endpoints, methods, headers, query/body, response schemas.
- Identify signing: HMAC/gateway secret, device headers, timestamps, nonce,
  token refresh.
- Output: an OpenAPI-style spec and auth sequence diagrams.

### Phase C — Domain model (2–3 days)
- Catalog: titles, seasons, episodes, genres, filters, rankings.
- Resources: source, uploader, size, date, URL, quality, subtitles.
- Streams: protocol (HLS/DASH/MP4), tokens, expiry, DRM or no DRM.
- Entitlements: free/premium, ad quotas, device binding, trial.
- Output: ER diagram and field dictionary.

### Phase D — Playback, downloads, ads (2–3 days)
- Player init, track selection, subtitles, resume, PiP/miniplayer.
- Download queue, file layout, resume, encryption, storage.
- Ad request/response, mediation waterfall, placement IDs, reward
  callbacks.
- Output: sequence diagrams for each flow.

### Phase E — Clean rebuild (weeks)
- Original backend (metadata + signed stream URLs).
- Object storage + CDN + FFmpeg transcoding.
- Android app: Kotlin, Compose, Media3, WorkManager, Play Billing.
- No ad SDKs; no P2P; no resource-uploader surface.
- CI on GitHub Actions only.

## What full analysis can and cannot give

**Can get:**
- All client-side endpoints, schemas, headers, and flags
- Auth/token/device-binding flow
- Resource and stream models
- Player parameters and subtitle/quality logic
- Ad placements, mediation order, reward callbacks
- Payment client flow (Play Billing, TranPay, Palm Store)
- Feature flags and remote config keys

**Cannot get:**
- Server source code or recommendation weights
- Fraud/anti-abuse rules
- Licensing deals and CDN contracts
- Exact revenue or ad fill rates
- Server-side receipt validation internals

**Payment:** document the client flow only. No real purchase, no card data,
no bypass of entitlement checks.

## Risks

- **ijiami anti-debug:** `TracerPid` check in `libijm_linker.so`; Frida may
  be detected. A clean dump may need anti-debug handling, which is a
  separate ethical/legal decision.
- **No debuggable build:** `android:debuggable` is absent; release trust
  store only.
- **HTTPS:** no pinning is visible, but the release build does not trust
  user CAs. Root + system CA or TrustManager hooking is required.
- **Packed DEX:** may be split or decrypted in stages; memory dumps can be
  incomplete.
- **Hardware:** use a cloud VM; do not decompile a 100+ MB DEX on 3.6 GiB.
- **Legal:** dynamic analysis of an owned app is one thing; reproducing the
  content pipeline is another.

## No-ads rebuild: the real blockers

1. **Content rights.** The original aggregates third-party/user files. A
   no-ads clone of that is still infringement. Use licensed, public-domain,
   or self-owned media.
2. **Backend.** Metadata, search, recommendations, encoding, CDN, DRM,
   payments, moderation.
3. **Scale.** Video storage and egress dominate cost; ads are not the hard
   part.
4. **Payments.** Play Billing + server-side receipt validation; no
   multi-rail carrier billing without contracts.
5. **Moderation.** If you allow UGC or uploads, you need review, DMCA
   handling, and abuse controls.

## Three viable paths

**A. Personal / self-hosted (recommended for personal use)**
Jellyfin or Plex server + a clean Android client. Your own media, no ads, no
piracy, no CDN bill.

**B. Commercial licensed service**
License catalog per region, build metadata API + CDN + Media3 app, Play
Billing subscription, no ads. Expensive but clean.

**C. Research-only map**
Document the original for interoperability/security. Do not reuse its
content, assets, or endpoints in a product.

## Decisions needed

1. Approve dynamic analysis? Physical device or cloud device?
2. Is a cloud VM (8–16 GB) acceptable for JADX?
3. Content source for the rebuild: licensed, public-domain, own library, or
   local files?
4. Personal use or commercial product?
