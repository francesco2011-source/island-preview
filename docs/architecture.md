# How it works

[← Documentation](README.md)

Island is a native macOS app written in Swift with SwiftUI and AppKit. It uses no web views and no server of its own.

## Modules

| Module | Role | Depends on |
|---|---|---|
| `Island` | App entry point and settings window | All below |
| `IslandNotch` | Notch windows, pages, Lock Screen, alerts, tour, preferences | All below |
| `IslandCore` | Models, rules, measurements, translations. No windows, no input or output | Nothing |
| `IslandMedia` | Song playing, lyrics, artwork, audio devices, per-app volume, equalizer, keep awake | `IslandCore` |
| `IslandFile` | Shelf, clipboard history, converter, 3D formats | `IslandCore`, `Codifica` |
| `IslandSistema` | CPU, memory, disk, network, sensors, battery | `IslandCore`, `SistemaC` |
| `IslandSchermi` | Brightness, DDC, resolution, arrangement, virtual displays | `IslandCore`, `SistemaC` |
| `IslandStrumenti` | Capture, scrolling pages, text recognition, translation, dictation, windows, DMGs, lid | `IslandCore` |
| `IslandDownload` | Talks to the download engine | `IslandCore` |
| `IslandVolto` | Face recognition, liveness, encrypted storage | `IslandCore` |
| `SistemaC` | C and Objective-C calls to system interfaces | Nothing |
| `Codifica` | C wrapper for MP3, Ogg and WebP | Bundled libraries |

`IslandCore` holds the logic that can be tested without a screen.

## Processes

| Process | Why it is separate |
|---|---|
| `Island` | The app |
| `island-scarica` | Download engine in Rust. Starts when needed, quits when idle, and can crash without taking the notch with it |
| `libMediaBridge.dylib` in `/usr/bin/perl` | macOS lets only its own programs read the song that is playing. A tiny library loaded by a system program passes it on |
| `island-sensore` | Keeps the camera sensor ready for a few seconds on the Lock Screen. It captures no image |
| `ffmpeg`, `yt-dlp`, `deno` | Unmodified programs, launched for video downloads |

## Windows

Each display has its own transparent panel at the top of the screen, wide enough for the open notch. Mouse events pass through everywhere except on the notch, so apps below keep working.

The notch grows and shrinks inside that fixed panel instead of resizing the window. This is what keeps the animation smooth, together with blur and gradients drawn on the GPU. Pages are created when first opened and stop working when hidden.

On the Lock Screen the same content is shown by windows placed in a system space above it, using private macOS interfaces.

## Scrolling pages

Island does this in four steps. It always works on the whole page, even when you select a part of it: seeing everything is what makes fixed bars and columns recognizable. The selection is cut out at the end.

1. **Warm up.** Scrolls quickly to the end so that images load, then returns to the top.
2. **Scroll and shoot.** Moves by a bit less than half a window and waits until the picture is still. Scroll events are sent at the window's position and the pointer is put back at once, so it never appears to move. Island ignores your own scrolling over that page, and the capture stops if the window in front changes.
3. **Join.** Each row of pixels becomes a short signature of 96 numbers. Comparing the signatures of two pictures gives the distance the page really moved, even among repeated rows.
4. **Clean up.** The scroll bar's slider and the thin line around the window are removed from each picture first. Then every picture is divided into small tiles. A tile that stayed still while the page moved belongs to a fixed bar, a side column or a floating panel, together with its thin border or shadow, and is drawn once in the right place or not at all. Tiles that nothing ever drew take the page's background color.

## Drawing the depth effect

Vision finds the subject of a wallpaper or cover. Island cuts it out with softened edges and draws it above the clock. If the cutout looks unreliable or would hide too much of the time, the clock stays in front.

## Data on disk

Everything is in `~/Library/Application Support/Island`:

| Content | Notes |
|---|---|
| Tray and clipboard | Files and an index |
| Notes, widgets, wallpapers | One file or folder each |
| `Download` | Database of the download engine |
| Face data | Encrypted with AES-GCM. The key is tied to this Mac |

Preferences use the standard macOS system, under `local.isola.app`.

## Language

Island is in English, Italian, Spanish, French, German and Brazilian Portuguese. An automatic test fails if a text has no translation.

## Private interfaces

Some features aren't possible with public interfaces: Lock Screen windows, sensors, display controls, the song playing in any app. A macOS update can break them. Island checks that each one exists before using it, and turns the feature off if it doesn't.
