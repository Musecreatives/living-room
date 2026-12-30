# Living room box notes

Notes for maintaining ShaddaiTV (`com.livingroom.tv`) on the living room Android TV box.

## The box

- Model reports `Z1_MAX`. Allwinner H616/H618, real base Android 10 (claims 15), uncertified, dev-keys, SELinux permissive, ships SuperSU.
- 32-bit userspace: install the **armeabi-v7a** APK.
- Hardware decode: H.264, HEVC, VP9 and more. No AV1, no Dolby Vision, no Dolby/DTS audio decoders.

## Vendor app "TV Manager" (`com.ff.smartupdate`)

The firmware ships a system updater, internally `com.xtreamz.xupdate`, running as uid 1000. It contains a residential-proxy SDK (Appsalt) and a Honeygain bandwidth-sharing consent screen. It also installs Netflix, Disney+ and Shahid without asking and turns Play Protect off at boot.

**Do not uninstall it.** The firmware's modified `UserController` (line 609) starts `com.ff.smartupdate/com.ff.honeygain.ConsentActivity` itself. If the package is missing, `system_server` crashes and Android restarts. `com.yui.bluetoothpair` (remote pairing) also crashes without it.

Current setup is **installed and suspended**:

```sh
adb shell pm install-existing --user 0 com.ff.smartupdate
adb shell pm suspend com.ff.smartupdate
```

- The suspension makes the box show **"TV Manager isn't available. This is managed by Shell."** every 30 minutes. That dialog is the blocked Honeygain consent screen, reopened by `ConsentForegroundService` at start-up and then every 30 minutes. Choosing Decline on the real screen (2026-12-30) did not stop it. The launcher's `PopupCloser` accessibility service now closes the dialog automatically. Do not unsuspend TV Manager.
- Shell cannot disable its individual components (`SecurityException`), and `pm disable-user` is undone within seconds.
- Its services (`ConsentForegroundService`, `NetflixWatcherService`) still start at boot. `adb shell am force-stop com.ff.smartupdate` stops them, and the dialog, until the next reboot.
- Play Protect: `adb shell settings put global package_verifier_enable 1` works only until the next boot.
- Its update server is blocked at the network level.

The real fix is replacing the box with a certified Android TV device.

## ADB

- The box advertises adb over mDNS on port 5555. A long-running `adb` server on a PC will auto-connect to it.
- The box can lose its trusted keys. When that happens, an **"Allow USB debugging?"** prompt appears on the TV with no obvious cause. Compare the fingerprint with your PC's key before allowing:

```sh
python -c "import base64,hashlib,os;k=open(os.path.expanduser('~/.android/adbkey.pub')).read().split()[0];h=hashlib.md5(base64.b64decode(k)).hexdigest().upper();print(':'.join(h[i:i+2] for i in range(0,32,2)))"
```

  If it doesn't match a PC you own, press Cancel.

## Updating ShaddaiTV from upstream Wholphin

```sh
git fetch upstream --tags
git merge vX.Y.Z            # on living-room-theme
export ORG_GRADLE_PROJECT_WholphinExtensionsUsername=$(gh api user -q .login)
export ORG_GRADLE_PROJECT_WholphinExtensionsPassword=$(gh auth token)
./gradlew assembleRelease
adb install -r app/build/outputs/apk/default/release/Wholphin-default-release-*-armeabi-v7a.apk
```

- Without the extension credentials the APK builds without mpv/ffmpeg (~15 MB instead of ~42 MB).
- A full release build takes ~15 min. One build failed once inside the Kotlin compiler and succeeded on retry. Check for `BUILD SUCCESSFUL`, not the exit code of a piped command.

## Log

- 2026-11-28: merged Wholphin v1.1.2 (favorite seasons, subtitles kept on next episode, AV1 only reported for hardware decoders). Installed as `1.1.2-12-gdf2ba10d`.
- 2026-11-28: confirmed that uninstalling TV Manager restarts the box. Reinstalled and suspended it.
- 2026-12-30: found that the TV Manager dialog repeats every 30 minutes, not once per boot. The box's LAN address changed from 192.168.18.7 to 192.168.18.8. Installed ShaddaiTV 1.1.2-13 and launcher 0.3.0.
- 2026-12-30: ShaddaiTV backdrops were empty for items without a backdrop image (many have only a poster and a landscape thumb). Backdrop now falls back to the thumb. Installed as 1.1.2-16.
