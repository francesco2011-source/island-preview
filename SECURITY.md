# Security

## Face unlock

Face unlock is a convenience feature and is **less secure than Touch ID**. How to set it up is in [Face unlock](docs/face-unlock.md).

- A Mac camera sees a flat image, without depth.
- Liveness checks look for real movement and for signs of a photo or a screen. They reduce the risk but can't rule out a good video.
- macOS doesn't let other apps approve a login, so Island types your saved password on the Lock Screen.

How your data is protected:

- Camera images are processed in memory and never saved. Island keeps only numeric face descriptors.
- Descriptors and password are encrypted with AES-GCM, with a key protected on your Mac.
- By default the camera looks for a face only when you press the space bar on the Lock Screen. You can also choose to start when the Mac locks or wakes.
- While someone is using a locked Mac, Island may power the camera sensor in advance so the scan starts faster. No image is captured until the scan starts.
- You can delete the face and the password at any time in Settings.

Don't use it on a Mac with sensitive data or where people around you might try to get in.

## Other things to know

- Island uses some private macOS interfaces, for example for the Lock Screen, sensors and displays. A macOS update may break them.
- Accessibility lets an app control your Mac. Island uses it for media keys, windows and face unlock.
- The custom clock installs a small system service, after an administrator password, so the macOS clock returns when Island isn't running.
- The clipboard history keeps passwords you copy, unless you turn on **Settings → Clipboard → Skip passwords**.
- Island is not sandboxed and not notarized by Apple. The bundled `yt-dlp` has no Developer ID signature.

## Report a problem

Please don't describe a vulnerability in a public issue. Contact the owner of this repository privately, with the version, the steps and the effect. Only the latest release gets fixes.
