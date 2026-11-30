# 1. Identity, Packaging, and Protection

## App identity

Confirmed from `apktool-out/apktool.yml` and
`apktool-out/AndroidManifest.xml`:

- Application label: **MovieBox** (`@string/base_app_name`)
- Package: `com.community.mbox.in`
- Version name: `4.0.04.1127.03`; version code: `50020139`
- compileSdk 36, minSdk 24, targetSdk 36
- `android:largeHeap="true"`, `android:extractNativeLibs="true"`,
  `android:requestLegacyExternalStorage="true"`, `usesCleartextTraffic="true"`
- Theme: `Theme.Subroom.NoActionBar`

The real code namespace is **`com.transsion.*` / `com.transsnet.*`**
(Transsion / Transsnet), not `com.community.mbox.in`. Evidence: every class
named in `assets/therouter/routeMap.json` and most manifest components.

`queries` packages reveal intended integration targets: WhatsApp (all three
variants), Instagram, Xender, SHAREit (`com.infinix.xshare`), Telegram,
YouTube, `com.android.vending`, and `com.transsnet.store` (Palm Store).

## Signature and packaging

- Signature schemes v1 + v2 + v3, one signer, same certificate across
  schemes (REA artifact inventory).
- Certificate SHA-256:
  `03d4b741632d136bc23e2de4c6adcdb7712f1980b619c183221801730bbd0410`.
- Structurally valid; **authenticity was not verified** (no source stamp, no
  Play signing lineage checked).
- Single `classes.dex` (68,333,172 bytes) plus `res/` and `lib/`.
- ABI directories present: **`arm64-v8a`** and **`armeabi-v7a`**.
- 72 native libraries under `lib/`; additional ijiami runtime libraries are
  hidden under `assets/VIJYnB91r/{arm64-v8a,armeabi-v7a,x86,x86_64,armeabi}/`.
- `META-INF/com.android.tools.metadata/drm/` contains Play/OPPO/Xiaomi DRM
  metadata stubs — indicates the build pipeline stamped multiple app-store
  DRM wrappers.

## The app is packed with ijiami (爱加密)

This is the most important finding for planning.

**Evidence:**

- The DEX header declares only 4 classes, 58 types, 114 methods, and 212
  strings for a 68 MB file — impossible for a real app of this surface.
- Loader classes are `sqo.tab.jl.Wf6IUMSD` (Application) and
  `sqo.tab.jl.PimnEUQy` (AppComponentFactory), an obfuscated stub.
- `assets/VIJYnB91r/arm64-v8a/libepkp0mbp.so` and `libktsnemy.so` contain the
  strings `ijiami`, `ijiami.dat`, `ijiami SecLLVM compiler 1.7.4.20`.
- The `.so` files are themselves UPX-packed (`$Info: This file is packed with
  the UPX executable packer`).
- Loader references `dalvik.system.DexClassLoader`, `Base64`, file I/O, and
  `ApplicationInfo.sourceDir` — classic runtime DEX decryption/loading.
- Payload-like encrypted assets: `assets/M86223wcj` (9.6 MB),
  `assets/SOZO12HGi` (282 KB), `assets/I3L9Z3YD` (203 KB),
  `assets/V1TthJz` (97 KB), `assets/dic`, `assets/lable_art_xxx.lab`.

**Consequence:** JADX only sees ~6 classes. Static decompilation of business
logic is not possible until the real DEX is dumped from a running process
(requires a device and explicit user approval), or until a supported
ijiami unpacking path is chosen. This is why Phase 2+ is blocked.

**What remains readable without unpacking:**

- Full decoded `AndroidManifest.xml` (components, permissions, meta-data)
- All resources: strings (2,991), layouts, drawables, XML configs
- Plaintext assets: route table, tab config, language list, ad config,
  player JS bridges, mini-app offline bundle
- Native library inventory and exported symbols

## Native stack

`lib/arm64-v8a/` contains:

- **Playback:** `libmpv.so`, `libplayer.so`, `libsaasCorePlayer.so`,
  `libavcodec.so`, `libavformat.so`, `libavutil.so`, `libavfilter.so`,
  `libswscale.so`, `libswresample.so`, `libmediaindex.so`, `libmediatutil.so`,
  `libcaswscale.so`
- **Alibaba Cloud Player:** `libalivcffmpeg.so` + `assets/license.crt` +
  `com.aliyun.alivc_license` meta-data
- **Download:** `libsaasDownloader.so`, `libfile_lock_pgl.so`,
  `libbuffer_pgl.so`, `libpglarmor.so`
- **Codec/image:** `libgav1JNI.so` (AV1), `libglide-webp.so`,
  `libimg_utils.so`
- **Storage:** `libmmkv.so` (Tencent MMKV)
- **ByteDance:** `libtt_ugen_layout.so`, `libtobEmbedPagEncrypt.so`
- **Protection/runtime:** `libijm_linker.so`, `libhoudini_hook.so`,
  `libnms.so`, `libor_signal.so`
- **Observability:** `libcrashlytics*.so`, `libapminsighta/b.so`,
  `libdatastore_shared_counter.so`
