# DC Unchained 1.2.1 — offline APK with old-Unity compatibility fixes

Download the APK from the [Releases](../../releases/tag/v1.2.1-a16fix) page.

Unofficial compatibility rebuild of the DC Unchained 1.2.1 offline-patched APK (original offline patch by GooglyBlox / notaspider archive). Built for 32-bit-capable Android devices that crash on launch due to legacy Unity 2017 behavior on newer Android/Samsung firmware (tested target: Galaxy A16 5G / Exynos 1330, Android 14–16).

## Changes vs. the original offline APK
- Manifest: added `android:allowNativeHeapPointerTagging="false"`, `android:memtagMode="off"`, `android:gwpAsanMode="never"`; kept `usesCleartextTraffic="true"` for the in-app loopback server.
- `bitter.jnibridge.JNIBridge`: wrapped native bridge invocation with a `NoSuchMethodError` handler and Android 16 3-argument `ServiceConnection.onServiceConnected` fallback.
- Legacy Google Play Games/GMS (`com.google.android.gms.common.internal.zze`): replaced the fatal `"A fatal developer error has occurred"` throw with `return-void` so a re-signed APK doesn't crash on `DEVELOPER_ERROR`.
- Rebuilt with apktool 2.11.1, zip-aligned and signed with a debug key (v1/v2/v3).

## Install
1. Uninstall any existing DC Unchained install (signature differs).
2. Disable Samsung Auto Blocker if needed.
3. Install `DCUnchained-1.2.1-offline-a16fix.apk` (1,395,773,594 bytes).
4. Requires a phone that still runs 32-bit ARM apps (`armeabi-v7a`). Not for 64-bit-only phones (Pixel 7+, Galaxy S24+).

## Checksums
- Original offline APK: `50f2cbd57fae250f72c1dd7a64e9c78ab53ae1dec7bb693f16602b7eba24f676`
- This build: `03cf22fec4c987f53a5a37f19abcf568a1c039c14afa7bfdd83c2e0ed4f26893`

## Notes
- Not tested on physical hardware by the builder; fixes target known old-Unity launch crashes on Android 14–16. If it still crashes, capture `adb logcat -b crash -d`.
- Original game © FourThirtyThree / Thumbage; offline patch by GooglyBlox. Preservation build only.
