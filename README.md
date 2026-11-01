# Fold 2048 0.2.0 — Android test prerelease

A playable offline 2048 game with a separately authenticated, Amarok-based file-visibility utility and an in-app photo/video gallery. This is a provisional test candidate. Use disposable media only until the behavior has been checked on your device.

## Implemented

- 2048 with saved board/best score, undo, pause, win/continue, new-game confirmation, and optional sound/haptics/reduced motion.
- Normal game Settings. Hold the small Fold mark in About, then complete Android biometric/device-credential authentication to open the private area.
- Separate private Home, folder selection, and original-file Hide/Unhide using Amarok-compatible hidden filenames. New hides change filenames, not media bytes. This is obfuscation, not encryption.
- Private thumbnail gallery and horizontal photo/video paging, with bottom video controls and remembered loop preference. Internal viewing does not globally Unhide files.
- Optional floating Hide control and best-effort screen-off auto-hide. Enable these only through the app's genuine Android permission/setup screens.
- Earlier Fold encrypted copies remain a separate compatibility collection. No automatic migration or original deletion is performed.

## Important limitations

This optimized APK has not been installed or runtime-tested by the build agent on an Android phone or emulator. Real authentication, screenshot/recents protection, Gallery/MediaStore refresh, codec playback, overlay behavior, background restrictions and touch performance remain unverified. Minification is also not device-tested.

The intended screenshot policy allows capture in the public game/Settings and protects authentication/private screens. Leaving private content is intended to stop playback, cover it and lock.

Photo pan/zoom bounds and camera EXIF orientation/mirroring still need correction. A panned photo may need to be reopened to reset its position, and some camera photos may display with the wrong orientation. Do not treat this as a finished gallery or security certification.

Hide affects regular files in explicitly selected local folders, including subfolders. The initial backend supports primary local storage only, not cloud locations, an entire storage root or Android app-data folders. Do not select a personal-media folder or an only copy for initial testing. Another Gallery can retain thumbnails, open file descriptors or cloud copies after a filename change. Hide cannot recall those copies.

Auto-hide is best effort: a killed process, force-stop, revoked permission or OS scheduling can prevent or delay it. App locking and file hiding are separate actions. App hiding, root/Shizuku/Xposed integrations and portable backup/restore are not included.

Existing encrypted copies and legacy-transformation rollback records depend on installation-bound keys. Do not uninstall or clear data to upgrade; key loss can make those records inaccessible. Filename obfuscation does not protect against a file manager with access or a compromised device.

## Validation and identity

46 deterministic JVM core checks and 4 Robolectric host tests passed. Host review covered production Views, custom game states, rapid swipe/cancel dispatch, modal input blocking, contrast, and compact 320 dp layouts with 1.3x text. These are host tests, not phone evidence or measured frame rate.

- Package: `dev.paper.vault`; version 0.2.0, version code 3.
- Minimum Android 11 / API 30; target Android 15 / API 35.
- APK: 1,885,649 bytes; debugging disabled; APK signature scheme v2 verified.
- SHA-256: `972fe600aa21ce5b033d0e2106fbd3e354dce169c4bdff5c46e76bcc29e594e9`.
- Certificate SHA-256: `b33178ae6305c6776f3971fda246c7f4738200830e5ad1d1709983b3c855ab63`.

The existing Android Debug signing certificate is retained so this can update earlier Fold candidates. No new signing key was created. No INTERNET permission, accounts, ads, analytics, automatic uploads or network sharing are included. Standard AndroidX scheduling adds normal boot, wake-lock and network-state permissions; optional original-file/overlay operations require explicit Android access.

## Upstream attribution

Adapted from [Amarok-Hider](https://github.com/deltazefiro/Amarok-Hider), revision `64c1079b960fc516effc820d47816f1f90c35aa2`, Apache-2.0, copyright DeltaZero and contributors. The adaptation retains filename-marker/selected-folder hiding and quick-hide concepts, adds scoped journaling, collision/recovery checks, the game and gallery, and removes privileged app-hider integrations, networking and Amarok branding. No Amarok logo or art is packaged.

Full upstream and dependency licences/notices are bundled in the APK and accompany this packet. This public packet contains the binary and documentation only; it does not publish private source, signing material or user data. See TESTING.md before trying it.
