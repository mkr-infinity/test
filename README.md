# MovieBox Research & Clean-Room

Original reverse-engineering notes for the MovieBox Android app
(`com.community.mbox.in`) and a clean-room blueprint for an **ad-free
personal media app**.

This repository contains **original analysis and design only**. It does not
contain the APK, decompiled code, memory dumps, extracted assets, keys,
tokens, or credentials.

## What is here

| Path | Contents |
|---|---|
| `docs/01-identity-and-protection.md` | Package identity, signature, ABIs, ijiami packing |
| `docs/02-architecture-and-modules.md` | Manifest surface, TheRouter routes, module map |
| `docs/03-features.md` | Feature inventory (VOD, live, UGC, rooms, kids, rewards) |
| `docs/04-backend-auth-and-security.md` | Visible hosts, auth model, permissions |
| `docs/05-payments-downloads-playback.md` | Play Billing, TranPay, Palm Store, downloads, players |
| `docs/06-open-questions.md` | Decisions, blockers, next steps |
| `docs/07-clean-room-blueprint.md` | Module graph, tech choices, API/entitlement design, CI |
| `docs/08-how-movies-load-and-play.md` | Resource aggregator pipeline, player UI, ads |
| `docs/09-full-backend-analysis-plan.md` | Dynamic-analysis kit, phases, limits |
| `docs/10-device-dynamic-setup.md` | Device, Frida, and mitmproxy setup steps |

## Scope

- Static analysis of an APK the owner is authorized to examine.
- The real code is packed with **ijiami**; dynamic analysis is planned on an
  owned device and is documented in docs 9–10.
- The clean-room target is **personal use** with the owner's own media
  library. No unlicensed content aggregation, no payment/DRM bypass, no
  region-lock bypass.

## Build policy

Android builds run on **GitHub Actions only**. No local Gradle/Android
builds, no emulator, no SDK assembly on the analysis laptop.

## Legal

This is interoperability and security research on an owned artifact.
Proprietary code, assets, and credentials are not redistributed. The
clean-room app must use licensed, public-domain, or self-owned media.
