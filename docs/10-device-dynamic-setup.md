# 10. Dynamic Analysis — Device Setup

This is the checklist for the runtime phase: unpack the ijiami payload,
capture API traffic, and map the backend. Static analysis is already done;
this phase needs a device you own.

## What we are doing

1. Install the APK on an owned Android device.
2. Attach Frida and dump the decrypted DEX from process memory.
3. Proxy traffic through mitmproxy and exercise read-only flows.
4. Record endpoints, auth, schemas, and stream resolution.

No payments, no real card data, no DRM/license bypass, no region-lock
bypass.

## Recommended: rooted physical device

Best reliability. A spare phone is ideal because unlocking the bootloader
wipes it.

- arm64 Android phone, Android 8–14
- 4+ GB RAM, 10+ GB free
- USB debugging enabled
- Rooted (Magisk) so we can:
  - run `frida-server` as root
  - install the proxy CA into the system trust store
  - read process memory for the DEX dump

### Laptop side (already installed)

- `frida` 17.29.0 (`~/.local/bin/frida`)
- `mitmproxy` 12.3.1 (`~/.local/bin/mitmdump`, `mitmweb`)
- `adb`
- `gh` 2.106.0 for the repo workflow

### Device side

1. Enable Developer Options → USB debugging. On Transsion/Infinix, also
   disable "Permission monitoring" if present.
2. Connect USB, accept the RSA fingerprint.
3. Verify:

```bash
adb devices -l
adb shell getprop ro.product.cpu.abi
adb shell getprop ro.build.version.release
```

4. Download `frida-server` matching the Frida version and ABI:

```text
https://github.com/frida/frida/releases/download/17.29.0/frida-server-17.29.0-android-arm64.xz
```

5. Push and start it as root:

```bash
adb push frida-server-17.29.0-android-arm64 /data/local/tmp/frida-server
adb shell su -c "chmod 755 /data/local/tmp/frida-server"
adb shell su -c "/data/local/tmp/frida-server &"
adb forward tcp:27042 tcp:27042
frida-ps -U
```

6. Install the APK:

```bash
adb install -r moviebox-in-v-4.0.04.1127.03.apk
```

7. Launch and attach:

```bash
frida -U -f com.community.mbox.in
```

## Proxy setup

1. Find the laptop's LAN IP:

```bash
ip -4 addr show | grep -oP 'inet \K[\d.]+' | grep -v 127.0.0.1
```

2. Start mitmproxy:

```bash
mitmweb --listen-host 0.0.0.0 --listen-port 8080
```

3. On the phone, set Wi-Fi proxy to `<laptop-ip>:8080`.

4. Install the CA:
   - Rooted: install the mitmproxy CA into the system store (Magisk module
     or manual `/system/etc/security/cacerts` with the correct hash).
   - Non-root: install as a user CA, then hook the app's TrustManager with
     Frida. The release build only trusts system CAs, so user CA alone is
     not enough.

5. Verify with a browser: `https://example.com` should load through the
   proxy without a certificate warning.

## Non-root device

`frida-server` needs root. Without root, the options are:

- a cloud device with root (Corellium, Genymotion SaaS), or
- a repackaged APK with `frida-gadget` — likely to trip ijiami's integrity
  checks, and it changes the artifact under analysis.

Recommendation: root a spare phone or use a cloud device.

## What may block us

- **ijiami anti-debug:** `libijm_linker.so` reads `TracerPid`. Frida may be
  detected. We will test a normal attach first. If it blocks, we decide
  between a cloud device and handling the anti-debug check. Handling it is
  anti-tamper evasion and needs an explicit decision.
- **Root detection:** the app may refuse to run on a rooted device. A
  Magisk DenyList may be needed; that is also a separate decision.
- **No debuggable build:** `android:debuggable` is absent. We cannot use
  `run-as` or a debugger without root.
- **CA trust:** release builds ignore user CAs. Root + system CA is the
  reliable path.
- **Packed DEX:** the payload may be split or decrypted in stages. Dumps can
  be incomplete; we verify `dex\n` headers and class counts.

## What I need from you

1. Connect the phone and authorize USB debugging.
2. Tell me: model, Android version, ABI (`arm64-v8a` expected), rooted or
   not.
3. Confirm it is a spare/owned device and that a bootloader unlock/data
   wipe is acceptable if we need root.
4. Create a throwaway app account (email or Google). No payment.
5. Keep the phone on the same Wi-Fi as the laptop.

Once `adb devices -l` shows the phone, we start Phase A.
