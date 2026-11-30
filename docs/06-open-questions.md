# 6. Open Questions and Next Steps

## Decisions (2026-11-30)

Answered by the user:

1. **Authorization:** confirmed. The APK is owned/authorized for static
   reverse engineering.
2. **Unpacking:** stay **static-only** for now. No device dump, no Frida.
   The ijiami payload remains unread.
3. **Regional builds:** only the India APK is available.
4. **Next deliverable:** clean-room blueprint + GitHub Actions CI plan
   (done — `07-clean-room-blueprint.md`).
5. **Notes location:** local folder only; no GitHub remote.

## Remaining product questions (rebuild)

1. Backend: original service, or an existing licensed catalog API?
2. Monetization: subscription only, ads only, or both?
3. Launch regions/languages (original ships 100+ locales).
4. DRM: does licensed content require Widevine?
5. Branding: new identity, or licensed white-label?

## Technical next steps (when unblocked)

### A. Static, no device (can do now)
- [ ] Parse all 2,991 strings into a feature/term index.
- [ ] Extract the full permission list and exported-component attack
      surface into a table.
- [ ] Diff `assets/appTab.json` against `routeMap.json` to find dead or
      hidden modules.
- [ ] Inspect `assets/local_mcc.json` and `sdk_country_cc_mcc.json` (MCC /
      calling-code lookup tables used for region and carrier detection) and
      `assets/skulist.json` (member rights; `skuList` is server-driven).
- [ ] Inspect the mini-app offline bundle
      (`assets/mini_offline/1000681057309249536/*.zip`) for the container's
      JS API surface.
- [ ] Document the ijiami loader call graph from the 4 stub classes
      (already partially done via JADX).

### B. Needs device + approval
- [ ] Attach an owned arm64 device, confirm app launches.
- [ ] Dump decrypted DEX from the app process with Frida (approval
      required; no bypass of payments/DRM).
- [ ] Run JADX on the dumped DEX; enumerate Retrofit interfaces, OkHttp
      interceptors, signing code, and entitlement checks.
- [ ] Confirm the real API gateway host and auth headers.
- [ ] Verify whether playback uses DRM or plain HLS.

### C. Clean-room plan (GitHub Actions only)
- [ ] Multi-module Gradle skeleton: `app`, `core:network`, `core:player`,
      `core:download`, `feature:home`, `feature:detail`, `feature:member`,
      `feature:download`, `feature:profile`.
- [ ] Replace TheRouter with type-safe Navigation; replace Tinker with Play
      App Bundles / in-app updates.
- [ ] Use Media3 only (drop mpv/Alivc) unless a codec requirement proves
      otherwise.
- [ ] CI: lint, unit tests, assemble debug on `ubuntu-latest`; no local
      builds.
- [ ] Never import Transsion/Hisavana/Pangle SDKs or proprietary assets.

## Risks / constraints

- Weak laptop: 3.6 GiB RAM. JADX on a full 68 MB DEX would be heavy; the
  real DEX is likely larger. Run one job at a time, cap heap, and monitor
  swap.
- No local emulator; Frida needs a physical device.
- Legal: no payment/DRM/license bypass, no credential use, no asset
  redistribution.
