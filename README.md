# DC Unchained 1.2.1 — offline APKs with old-Unity compatibility fixes

Unofficial compatibility rebuilds of the DC Unchained 1.2.1 offline-patched APK (original offline patch by GooglyBlox / notaspider archive). Built for 32-bit-capable Android devices that crash on launch due to legacy Unity 2017 behavior on newer Android/Samsung firmware (tested target: Galaxy A16 5G / Exynos 1330, Android 14–16).

## Downloads

| Variant | Release | APK file | Size | SHA-256 |
|---|---|---|---|---|
| Standard | [v1.2.1-a16fix](../../releases/tag/v1.2.1-a16fix) | `DCUnchained-1.2.1-offline-a16fix.apk` | 1,395,773,594 bytes | `03cf22fec4c987f53a5a37f19abcf568a1c039c14afa7bfdd83c2e0ed4f26893` |
| **Unlimited** | [v1.2.1-unlimited-a16fix](../../releases/tag/v1.2.1-unlimited-a16fix) | `DCUnchained-1.2.1-unlimited-a16fix.apk` | 1,395,814,622 bytes | `624a8d65ec6f4e0133405a71ba4a6430ac764d5a0de5a56a42de234f15d59a3e` |

The Unlimited build is rebuilt from the archive's actual Unlimited APK (`DCUnchained-1.2.1-unlimited.apk`, SHA-256 `401738c6…e4e7b`), which differs from the Standard offline APK only by the `assets/dcsrv/unlimited` marker (1-byte file `1`) that enables unlimited mode in the in-app offline server. It also fixes a fresh-install bug: the stock server returned zero balances in the very first login response and only pinned currencies afterwards, so the new build pins them before the first `SA_Login` reply (verified on the desktop JVM harness: first login returns Gold/Gems/etc. = 99,999,999).

## Changes vs. the original offline APKs
- Manifest: added `android:allowNativeHeapPointerTagging="false"`, `android:memtagMode="off"`, `android:gwpAsanMode="never"`; kept `usesCleartextTraffic="true"` for the in-app loopback server.
- `bitter.jnibridge.JNIBridge`: wrapped native bridge invocation with a `NoSuchMethodError` handler and Android 16 3-argument `ServiceConnection.onServiceConnected` fallback.
- Legacy Google Play Games/GMS (`com.google.android.gms.common.internal.zze`): replaced the fatal `"A fatal developer error has occurred"` throw with `return-void` so a re-signed APK doesn't crash on `DEVELOPER_ERROR`.
- Rebuilt with apktool 2.11.1 (only `AndroidManifest.xml` and `classes.dex` are replaced in the original offline APK; all assets and native libs stay byte-identical), zip-aligned and signed with a debug key (v1/v2/v3).
- Unlimited-only fix: injected `Unlimited.before(game)` into `HLogin$1.run` right after a new account is created, so the first login response already carries pinned currency instead of zeros.

## Install
1. Uninstall any copy installed from the original archive APK (its signature differs from these builds). The Standard and Unlimited builds here share the same debug certificate, so they install over each other and keep the save.
2. Disable Samsung Auto Blocker if needed.
3. Install the APK from the release page (Standard or Unlimited).
4. Requires a phone that still runs 32-bit ARM apps (`armeabi-v7a`). Not for 64-bit-only phones (Pixel 7+, Galaxy S24+).

## Original offline checksums
- Original Standard offline APK: `50f2cbd57fae250f72c1dd7a64e9c78ab53ae1dec7bb693f16602b7eba24f676`
- Original Unlimited offline APK: `401738c653640ab03d0ed1648b3dc95907fc385f6b3611346f59fedfa5e1fb72`

## Notes
- Not tested on physical hardware by the builder; fixes target known old-Unity launch crashes on Android 14–16. If it still crashes, capture `adb logcat -b crash -d`.
- Original game © FourThirtyThree / Thumbage; offline patch by GooglyBlox. Preservation build only.
