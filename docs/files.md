# Files

[← Documentation](README.md)

[Shelf](#shelf) · [Converter](#converter) · [Downloads](#downloads) · [Clipboard](#clipboard) · [Install from DMGs](#install-from-dmgs)

## Shelf

![Shelf](images/files.webp)

Drag files, folders, text or images onto the notch and let go. They stay in the tray until you need them.

- **Take them out** by dragging, one at a time or several together. Select more than one, or use **All**.
- **Share them** with AirDrop, Mail, Messages, iCloud Drive or another app.
- **Look at them** by holding the pointer still for two seconds: Island enlarges the picture, video frame or document page. A click cancels it.
- **Create a folder** from the files in the tray. It reaches the desktop only when you drag it there.

Removing a file from the tray doesn't delete the original.

### Quick actions

While you drag, the notch shows buttons that skip the tray: AirDrop, Convert, Create ZIP, Remove data, Shrink video, Mail, Messages, iCloud Drive or another app. Choose which ones and in what order in **Settings → Shelf**.

### Other ways in

- **Finder menu:** right-click a file and choose **Services → Add to notch**.
- **Watched folders:** new files in the folders you pick appear in the tray by themselves.

### Useful settings

| Setting | Effect |
|---|---|
| Always copy | Dragging out makes a copy and never moves the original |
| Leave the notch when dragged out | Files disappear from the tray once used |
| Remove automatically after | 1 hour, 6 hours, 1 day, 1 week or never |

## Converter

![Converter](images/converter.webp)

Drop one or more files on the converter and click a format. The original is never changed and nothing is overwritten. Everything happens on your Mac.

| You have | You can make |
|---|---|
| Image | PNG, JPEG, HEIC, WebP, PDF, TIFF, AVIF, GIF, BMP, JPEG 2000, ICO, ICNS, Photoshop, TGA, EXR. Animated images also MP4 and MOV |
| Audio | M4A, MP3, WAV, FLAC, AIFF, ALAC, Ogg, AAC, CAF, AU |
| Video | MP4, MOV, M4V, GIF, and all the audio formats |
| PDF | PNG, JPEG, WebP, HEIC, TIFF, text, Word, RTF, OpenDocument, HTML, EPUB |
| Document | PDF, Word, Word 97, RTF, text, OpenDocument, HTML, EPUB, web archive |
| Spreadsheet or table | Excel, CSV, TSV, JSON, PDF, HTML, text |
| Data | JSON, PLIST, CSV, Excel |
| Subtitles | SRT, VTT, text |
| Archive | Extract, or ZIP, 7Z, TAR, TAR.GZ, TAR.BZ2, TAR.XZ, ISO |
| Folder | ZIP, 7Z, TAR, TAR.GZ, TAR.BZ2, TAR.XZ, ISO |
| Font | WOFF to TTF or OTF, TTF and OTF to WOFF |
| 3D model | STL, 3MF, STEP, OBJ, USDC, USDA, PLY, Alembic |

Two more actions appear when they make sense:

- **Remove location & data** strips position, camera details and other personal information from photos.
- **Shrink video** reduces a video to the size chosen in the settings, 1080p to begin with.

### Good to know

- A video can become a GIF only if it lasts up to one minute.
- WebP can't be larger than 16,383 pixels per side.
- Protected PDFs, ebooks and archives can't be converted.
- STL and 3MF describe a surface with triangles. When you turn one into STEP, flat faces come out whole, while curved ones stay faceted. Very detailed models must be simplified first.

Converted files go to the folder set in **Settings → Converter**: a folder you choose, next to the original, or Downloads.

## Downloads

![Downloads](images/downloads.webp)

Paste a link, or just copy one: Island notices it and offers to download it. It handles normal files, videos from many websites, and torrents.

| Tab | What it is for |
|---|---|
| Downloads | The list, with progress, speed, pause and resume |
| From website | Looks inside a page and lists the files it links to |
| Scheduled | Downloads that start later |
| Statistics | How much you have downloaded |

### Files

- Files are split over several connections when the server allows it.
- You can limit the speed, the number of downloads at once and the connections per file.
- Interrupted downloads resume, also after reopening Island if you allow it.
- **Categories** send each type of file to its own folder.
- Archives can be extracted when they finish. Passwords you save are tried on protected ones.

### Videos

Choose quality, format and codec, keep only the audio, and add subtitles, chapters, artwork or title. Playlists can be numbered and saved in their own folder. Sponsored segments can be kept, marked or removed, using the SponsorBlock community database.

### Torrents

Open a `.torrent` file or a magnet link and choose which files to download. You can set a watched folder, a port and extra trackers. Other people in the torrent can see your IP address.

### Where the work happens

The download engine is a separate program inside the app. It starts when you need it and quits when it has nothing to do. Videos use yt-dlp, FFmpeg and Deno, all included. Island can update yt-dlp by itself, since video sites change often.

Download only what you have the right to download.

## Clipboard

A history of what you copy: text, links, images, colors and files, with search and filters by type. It stays on your Mac.

- Press Return or double-click an item to paste it. You can also set this to copy only, or to paste as plain text.
- Pin what you use often, or sort it into categories. Pinned, favorite and categorized items are never removed by the limits.
- Text inside images can be found by searching.

> [!IMPORTANT]
> **Skip passwords is off at first.** Turn it on in **Settings → Clipboard** to ignore what password managers mark as confidential. You can also exclude whole apps.

| Setting | Starts at | Options |
|---|---|---|
| Items to keep | 100 | Up to no limit |
| Keep for | Always | 1 day, 1 week, 1 month, 3 months, always |
| Ignore duplicates | On | |
| Link previews | On | Loads title and image from the web |
| Clear on quit | Off | Keeps pinned and favorite items |

## Install from DMGs

Drop a DMG on the notch and Island installs the app inside it: it opens the disk image, checks the app's signature, copies it to Applications and ejects the disk. If the signature is broken, Island refuses to install it. It keeps the macOS check on first launch. It can also move the DMG to the Trash when it's done.
