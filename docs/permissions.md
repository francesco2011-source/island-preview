# Permissions

[← Documentation](README.md)

macOS asks before Island can use protected features. Island asks only when you turn on something that needs them. To change your mind, go to **System Settings → Privacy & Security**.

| Permission | Used for | Without it |
|---|---|---|
| Accessibility | Volume and brightness keys, moving windows, pasting from the clipboard, dictating into other apps, typing the password for face unlock | Those features stop. The macOS overlays appear instead |
| Screen & System Audio Recording | Screenshots, recording, scrolling pages, text from the screen, streaming a display | Capture doesn't work |
| System audio | Live waveform, equalizer, volume per app | The waveform moves on its own; mixer and equalizer are off |
| Camera | Face unlock and mirror | Both are off |
| Microphone | Dictation, and recordings with your voice | Recordings have no voice |
| Speech Recognition | Dictation | Dictation is off |
| Input Monitoring | Noticing the space bar on the Lock Screen | Face unlock must start another way |
| Bluetooth | Battery of nearby devices | Only devices macOS already reports are shown |
| Calendar | Upcoming events and reminders | The calendar page is empty |
| Location | Local weather, trusted places for face unlock | Weather is off |
| Automation (Music, Spotify, browsers) | Shuffle, repeat, favorites, recognizing music sites | Those buttons are hidden |
| Files and folders, Photos | Measuring used space, saving downloads, watched folders | Those folders are left out |
| Administrator password | Custom clock on the Lock Screen, asked once | The macOS clock stays |

If a feature doesn't work even though its permission is on, turn the permission off and on again, then reopen Island. This can happen after an update.
