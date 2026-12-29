# Face unlock

[← Documentation](README.md)

> [!WARNING]
> Face unlock is a convenience, not a security upgrade. A Mac camera has no depth sensor, so this is **less secure than Touch ID**. A photo or a video of you may fool it. Read [Security](../SECURITY.md) before turning it on.

It is off until you set it up.

![Face unlock](images/face-unlock.webp)

## How it works

macOS doesn't let other apps approve a login. When Island recognizes you, it types your saved Mac password on the Lock Screen.

## Set it up

1. Go to **Settings → Face ID → Set up**.
2. Allow Camera and Accessibility, and Input Monitoring for the space bar.
3. Slowly move your head to complete the circle. You can add another face later, for example with glasses.
4. Enter your Mac password. It is encrypted and stays on this Mac.
5. Try the liveness check, and choose when the camera should look for you.

## Use it

Press the space bar on the Lock Screen and look at the Mac. Your password and Touch ID always keep working.

macOS asks for your password after a restart, so face unlock works only once you have logged in.

## Options

| Setting | What it does |
|---|---|
| When to look for your face | With the space bar, when the screen turns on, or right after locking |
| Strictness | Low, medium or high. High makes mistakes less likely but may refuse you more often |
| Distance | How far you can be, from near to very far |
| Liveness check | Light, or Strong, which requires a blink or a small movement |
| Search for | How long the camera looks for you |
| Retry once automatically | A second try before stopping |
| Edge light | Lights up the edge of the screen in the dark |
| Camera | Built-in or external. An iPhone can't be used while the Mac is locked |
| Trusted places | Works only on Wi‑Fi networks or in locations you choose |
| Pause if unused for | Turns itself off after a while without use |

After an update, macOS may ask you to confirm the Camera and Accessibility permissions again.

## Remove it

**Settings → Face ID** has a button to delete faces and password. Nothing is kept after that.
