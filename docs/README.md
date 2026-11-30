# MovieBox (India) — Reverse Engineering Knowledge Base

Private, evidence-backed notes for `com.community.mbox.in` ("MovieBox",
India build). This repo contains **original analysis only** — no APK, no
decompiled source, no extracted assets or secrets.

## Target

| Field | Value |
|---|---|
| File | `moviebox-in-v-4.0.04.1127.03.apk` |
| Size | 84,273,434 bytes |
| SHA-256 | `5dbcb4b62570bf36ec8aeb1d577fce3a8503127e4c2252cba2558c76665abbf9` |
| Package | `com.community.mbox.in` |
| Version | `4.0.04.1127.03` (versionCode `50020139`) |
| minSdk / targetSdk | 24 / 36 |
| Signer cert SHA-256 | `03d4b741632d136bc23e2de4c6adcdb7712f1980b619c183221801730bbd0410` |

All analysis is static unless a document says otherwise. Any claim tagged
**[inference]** is reasoning, not confirmed fact.

## Evidence sources

- `apktool` decode of the APK → `~/.cache/moviebox-analysis/apktool-out/`
- `assets/therouter/routeMap.json` (route → class table inside the APK)
- `assets/appTab.json`, `assets/builddatas.json`, `assets/sub_def_la.json`
- `res/values/strings.xml` (~2,991 strings, 100+ locales)
- `AndroidManifest.xml` (decoded), `apktool.yml`
- REA 7.0.0 artifact inventory and JADX headless provider

Locations under `~/.cache` are working copies; they are not part of this
repo and must never be published.

## Documents

1. [Identity, packaging, and protection](01-identity-and-protection.md)
2. [Architecture and module map](02-architecture-and-modules.md)
3. [Feature inventory](03-features.md)
4. [Backend, auth, and security notes](04-backend-auth-and-security.md)
5. [Payments, entitlements, downloads, playback](05-payments-downloads-playback.md)
6. [Open questions and next steps](06-open-questions.md)
7. [Clean-room rebuild blueprint and CI](07-clean-room-blueprint.md)
8. [How movies load, play, and show up](08-how-movies-load-and-play.md)
9. [Full backend analysis plan](09-full-backend-analysis-plan.md)
10. [Dynamic analysis device setup](10-device-dynamic-setup.md)

## One-paragraph summary

MovieBox India is a native Android app built by Transsion/Transsnet (the
`com.transsion.*` and `com.transsnet.*` namespaces) and distributed as a
single APK with `arm64-v8a` and `armeabi-v7a` libraries. The shipped
`classes.dex` is not the real application:
it is a 4-class **ijiami (爱加密)** shell that decrypts and loads the real
code at runtime, with per-ABI ijiami runtime libraries hidden under
`assets/VIJYnB91r/`. Everything visible statically — the 287-activity
manifest, 114-entry TheRouter route table, 2,991 strings, and ~100 locale
sets — describes a large super-app: VOD and live TV, short video, UGC/social
rooms, sports, music, education, kids, mini-apps, rewards, and a multi-rail
premium subscription.
