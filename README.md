# Fold 2048

An offline Android 2048 game with an optional, separately authenticated area for hiding and browsing selected local media.

<p align="center">
  <img src="assets/fold-2048-game.png" width="300" alt="Fold 2048 game screen showing a two-tile board" />
</p>
<p align="center"><em>Host-rendered preview of the game screen.</em></p>

[Download the Android test prerelease (v0.2.0)](https://github.com/FrancisGiann/fold2048-releases/releases/tag/v0.2.0-test) · Android 11 or newer

## Play and explore

- Swipe to merge matching tiles in 2048 with saved progress, best score, undo, pause, and optional sound, haptics, and reduced motion.
- Authenticate with Android biometrics or device credentials to open the separate media area.
- Hide or restore files in selected local folders using filename obfuscation.
- Browse thumbnails and view photos or videos in the app without restoring the files first.

Filename obfuscation does not encrypt media. This is a test prerelease, and some Android device flows have not been runtime-verified. The gallery still has known photo pan/zoom-bound and camera EXIF orientation/mirroring issues. Review [TESTING.md](TESTING.md) before installing, and see [ATTRIBUTIONS.txt](ATTRIBUTIONS.txt) for upstream and dependency notices.
