# Disposable-device testing

1. Verify the APK SHA-256 against SHA256SUMS.txt. Install as an update over an existing Fold candidate when appropriate; do not uninstall or clear data as an upgrade step.
2. Use a dedicated primary-storage folder containing only synthetic or disposable copies. Keep a verified copy on another device/computer. Do not select an entire Downloads/DCIM folder or personal media.
3. Play 2048: rapid swipes, undo, pause/resume, restart confirmation, persistence, sound/haptics and reduced motion. Check that public game and ordinary Settings screenshots work.
4. In Settings hold the small About mark and authenticate with a secure Android lock. Check that authentication, private Home, private settings, gallery and viewer are protected against OS screenshots/recents previews. Home/app switching should cover content, stop audio and lock.
5. Grant storage access only through the explicit Android setup screen. Choose the dedicated folder. Returning from the folder picker or permission screen should require fresh authentication and retain a valid pending selection.
6. Hide should rename selected originals in place. Check that selected test album specifically; do not confuse another duplicate copy or a cached thumbnail with an unchanged original path. Check partial/error messages and Gallery refresh. Unhide should restore filenames and exact bytes; compare with your kept hashes/copies.
7. View hidden photos/videos privately without Unhide. Swipe across both types, test playback/scrubbing/loop and verify previous-page audio stops. Photo pan/zoom and EXIF orientation have known remaining limitations described in README.md.
8. Test cancellation, denied/revoked permissions, name collisions and interruption with disposable data. Existing destinations must not be overwritten and failures must not be reported as complete success.
9. Enable floating Hide only if wanted; Android overlay/notification permission is optional. Test movement, dismissal, lock and revocation. Auto-hide is best effort and cannot be relied on after force-stop or process death.

Report Android version, device model and reproducible steps. Do not publish personal media, private filenames, keys, journals or encrypted test stores with a bug report. This checklist does not establish that any native flow has passed.
