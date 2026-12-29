# Privacy

Island has no account, no analytics and no server of its own. Your files, clipboard, notes, calendar, camera images and voice are not sent anywhere.

## What stays on your Mac

- **Files, clipboard, notes and downloads:** in `~/Library/Application Support/Island`, or where you save them.
- **Face data and password:** encrypted on this Mac. See [SECURITY.md](SECURITY.md).
- **Dictation, translation and text recognition:** done by macOS on your Mac.
- **App audio:** read live to draw the waveform and apply the equalizer. It is never recorded, unless you start a recording.
- **Coding assistants:** Island reads local log and usage files. It never uses your sign-in.

> The clipboard history includes passwords you copy, unless you turn on **Settings → Clipboard → Skip passwords**. It never leaves your Mac.

## What Island requests from the internet

Each service sees your IP address, as with any web request.

| Service | When | What is sent |
|---|---|---|
| LRCLIB | Lyrics are shown | Title, artist, album, duration |
| Apple Music, iTunes | High-quality or animated artwork | Title, artist, album |
| Deezer | "Explicit" label | Title, artist |
| Spotify | Artwork | The song's public link |
| Open-Meteo | Weather is on | Rounded location |
| ipify | Your public IP is shown in the network details | Nothing else |
| Apple | You choose a macOS wallpaper to download | The file requested |
| Sites you download from | You start a download, or Island shows its preview | The link |
| SponsorBlock | Skipping sponsored parts of a video is on | Video identifier |
| GitHub and tool sites | yt-dlp updates, or a missing download tool | The file requested |

Torrents connect you directly to other people, who can see your IP address.

## Permissions

macOS asks you before Island can use the camera, microphone, calendar, location and other protected data. You can change your choice at any time in **System Settings → Privacy & Security**. The full list is in [Permissions](docs/permissions.md).
