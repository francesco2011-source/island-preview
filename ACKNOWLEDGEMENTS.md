# Acknowledgements

Island is not open source: its own code is covered by the [Island License](LICENSE). The licenses below apply only to the components made by other people.

Island includes or builds on the projects below. Thank you to everyone who maintains them. License texts are in [`licenses`](licenses) and inside the app, in `Contents/Resources/Licenze`.

Special thanks to Jonathan Zhou, who made [Glance](https://github.com/jonnyoo/glance): Island's face unlock is built on that work.

## Code used in Island

| Project | License | Used for |
|---|---|---|
| [Glance](https://github.com/jonnyoo/glance) | MIT | Face unlock and its animations |
| [SkyLightWindow](https://github.com/Lakr233/SkyLightWindow) | MIT | Windows above the Lock Screen |
| [Stats](https://github.com/exelban/stats) | MIT | System and sensor readings |
| [MonitorControl](https://github.com/MonitorControl/MonitorControl) | MIT | DDC commands for external displays |
| [Prism](https://github.com/FortoGraphy/prism-download-manager) | MIT | Download engine |
| [Softfold](https://github.com/ReffWu/softfold) | MIT | Foldable screen effect and lid sensor |
| Hinge, by Noveum.ai | MIT | Original project behind Softfold |
| [DuoHinge](https://github.com/JoaoFranco03/DuoHinge) | MIT | Fold effect when the lid stops moving |
| [crab-buddy](https://github.com/pvjbuilds/crab-buddy) | MIT | Mascot poses |

## Libraries

| Project | License | Used for |
|---|---|---|
| [Open CASCADE Technology](https://github.com/Open-Cascade-SAS/OCCT) 8.0.2 | LGPL-2.1 with exception | STEP files. Separate, replaceable library |
| [LAME](https://lame.sourceforge.io) | LGPL-2.0 | MP3 encoding |
| [libogg](https://github.com/xiph/ogg), [libvorbis](https://github.com/xiph/vorbis) | BSD-3-Clause | Ogg encoding |
| [libwebp](https://github.com/webmproject/libwebp) | BSD-3-Clause | WebP encoding |

## Programs included as separate processes

| Project | License | Used for |
|---|---|---|
| [FFmpeg and FFprobe](https://ffmpeg.org) 9.1, [static build](https://git.martin-riedl.de/ffmpeg/build-script) | GPL-3.0 | Joining and converting downloaded media |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) 2026.12.22 | Unlicense | Downloading from websites |
| [Deno](https://github.com/denoland/deno) 2.9.10 | MIT | JavaScript for yt-dlp |

## Download engine

Main Rust libraries: [librqbit](https://github.com/ikatson/rqbit), [Tokio](https://github.com/tokio-rs/tokio), [reqwest](https://github.com/seanmonstar/reqwest), [rustls](https://github.com/rustls/rustls), [rusqlite](https://github.com/rusqlite/rusqlite) with [SQLite](https://sqlite.org), [m3u8-rs](https://github.com/rutgersc/m3u8-rs), [suppaftp](https://github.com/veeso/suppaftp), [scraper](https://github.com/rust-scraper/scraper), [zip](https://github.com/zip-rs/zip2) and [UnRAR](https://www.rarlab.com/rar_add.htm). The full list, with licenses, is in [`Download-terze-parti.md`](licenses/Download-terze-parti.md).

UnRAR source code may be used to handle RAR archives, but not to develop a RAR-compatible archiver.

## Face recognition model

ArcFace `w600k_mbf`, from [InsightFace](https://github.com/deepinsight/insightface). The code is MIT, but the trained model is available **for non-commercial research purposes only**.

## Ideas

- [clawd-pet](https://github.com/ItzSkyeYT/clawd-pet) and [mascot-studio](https://github.com/Harriszed/mascot-studio): seasonal and idle mascot scenes
- [flipfile](https://github.com/wcksnrdn/flipfile): removing personal data from photos and reducing videos

## Online services

[LRCLIB](https://lrclib.net) for lyrics, [Open-Meteo](https://open-meteo.com) for weather (CC BY 4.0) and [SponsorBlock](https://sponsor.ajay.app) for video segments.

## Sounds

The lock and unlock sounds were not made for Island. Their authors and licenses are unknown.

## Pictures in this documentation

The mountain used as wallpaper and cover was made for Island. The verses are from the sonnet that Antonio Vivaldi published with *Winter* in 1725, now in the public domain.

## Apple

AirPods animations, SF Symbols and system wallpapers belong to Apple. Island reads the animations from macOS and does not include them.
