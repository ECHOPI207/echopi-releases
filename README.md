# Echo Pi — Android app releases

The Android app for the [Echo Pi](https://echopi314.com) learning platform.
Each release here carries one APK, its SHA-256 and its version code. The app's
source is not in this repository.

**Latest release:** see [Releases](https://github.com/ECHOPI207/echopi-releases/releases/latest).

## What you need

| | |
|---|---|
| Android | **7.0 (API 24)** or newer |
| Package | `com.echopi.app` |
| Built against | Android 16 (API 36) |
| Size | about 55 MB |

The APKs are signed with APK Signature Scheme v2 only, with no v1 (JAR)
signature, so Android 6 and older cannot install them whatever the manifest
says.

## Install

1. Open the [latest release](https://github.com/ECHOPI207/echopi-releases/releases/latest)
   and download the `.apk`.
2. Your phone will ask to allow installing apps from your browser or file
   manager. That prompt is Android's, and it is normal for an app installed
   outside Google Play.
3. Open the downloaded file and install.

## Check what you downloaded, before you install it

Every release gives the APK's SHA-256. Compare it with the file you have:

```bash
sha256sum echopi-v2.2.1.apk        # Linux
shasum -a 256 echopi-v2.2.1.apk    # macOS
certutil -hashfile echopi-v2.2.1.apk SHA256   # Windows
```

If it does not match the release notes, the file is not the one published —
delete it and download again.

To check who signed it, not just that the bytes are intact:

```bash
apksigner verify --print-certs echopi-v2.2.1.apk
```

From v2.1.0 onward the signing certificate is:

```
Subject: C=EG, L=Cairo, O=Echo Pi, OU=Platform, CN=Echo Pi
SHA-256: 5A:1D:58:14:3D:32:1D:2F:20:A5:AA:18:35:F0:41:CC:27:16:ED:89:D3:B1:FD:49:0F:A0:08:EE:7B:A4:03:CD
```

Anything that claims to be Echo Pi and shows a different certificate was not
built by us.

## Updating from v2.0.1 or earlier

**v2.0.1 and every release before it were signed with Android's debug key, not
the Echo Pi key.** Android refuses an update when the signing certificate
changes, so installing v2.1.0 or newer over one of them fails with "App not
installed" or `INSTALL_FAILED_UPDATE_INCOMPATIBLE`.

If you have one of those versions, uninstall the app first and then install the
new one. **Uninstalling deletes the app's local data**, so anything kept only on
the device is lost; what is stored in your Echo Pi account comes back when you
sign in.

This applies once. From v2.1.0 onward every release uses the same key, so
updates install over each other normally.

## Permissions the app declares

Read from the v2.2.0 manifest. This is what each permission lets an Android app
do; it is not a statement about which Echo Pi feature uses it.

| Permission | What it allows |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | Network access, and reading whether the device is online |
| `POST_NOTIFICATIONS` | Showing notifications |
| `USE_BIOMETRIC`, `USE_FINGERPRINT` | Asking for a fingerprint or face check |
| `READ_MEDIA_IMAGES` | Reading images the user picks |
| `VIBRATE` | Vibrating the device |
| `WAKE_LOCK` | Keeping the device awake |
| `RECEIVE_BOOT_COMPLETED` | Running once after the device restarts |
| `DETECT_SCREEN_CAPTURE` | Being told when the screen is being recorded |
| `REQUEST_INSTALL_PACKAGES` | Asking the user to install an APK |
| `com.google.android.c2dm.permission.RECEIVE` | Receiving Firebase push messages |
| Launcher badge permissions (Samsung, Huawei, Oppo, HTC, Sony and others) | Setting the unread count on the launcher icon |

`REQUEST_INSTALL_PACKAGES` is the one worth knowing about: it lets the app
prompt you to install another APK, which is how an app distributed outside
Google Play updates itself.

## Versions

Each release's notes list the change, the APK's SHA-256, its size in bytes and
its Android version code. The version code increases by one each release:
v1.0.0 is 1 and v2.2.1 is 7.

## Support

- hello@echopi314.com — general
- support@echopi314.com — problems with the app

## Note

This repository holds published builds only. It has no source, no issues
workflow and no licence covering the app itself; the APKs are provided for
Echo Pi learners to install.
