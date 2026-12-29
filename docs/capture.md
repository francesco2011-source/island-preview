# Capture

[← Documentation](README.md)

![Capture](images/capture.webp)

The page has three tabs: **Record**, **Screenshot** and **Text**. The first time, macOS asks for the Screen & System Audio Recording permission.

## Screenshots

Choose the whole screen, a window or an area. The picture appears in the notch, where you can drag it out, copy it or edit it.

| Setting | Starts at | Options |
|---|---|---|
| Format | PNG | PNG, JPEG, HEIC |
| Copy right away | On | Puts each screenshot on the clipboard |
| Window shadow | On | |
| Pointer | Off | |

### Editor

Arrow, rectangle, circle, pen, highlighter, text, numbers and blur. The crop tool can also rotate the picture. Editing is reversible until you save.

## Scrolling pages

Captures a page that is longer than the window, such as an article, a chat or a product page, as one tall picture.

1. Open the page and choose **Long page** in **Screenshot**. The screen dims and a selection is already in place, as in the macOS screenshot tool. It always covers the whole page in front, up to the edge of the window. If you switch to another app or space before you adjust it, it moves to the new page.
2. Adjust it only if you need to: drag an edge or a corner to resize it, or drag inside it to move it. When you let go, it snaps to the window.
3. Click **Start** in the notch.
4. Wait. Island goes to the top of the page, scrolls down to the end, joins the pieces and puts the page back where it was.

To start over, drag outside the selection to draw a new one, or click a window to take its whole page.

Press Esc or right-click to cancel.

### What your selection decides

| Part of the selection | What it does |
|---|---|
| Width | Only what is between the left and right edges ends up in the picture |
| Top | The picture starts there, counted from the top of the page |
| Bottom | It doesn't stop the capture: Island always continues to the end of the page. A bar fixed below the selection is left out |

Scrolling starts by itself. If you turn off **Scroll long pages automatically**, you scroll and Island joins what it sees.

### What Island takes care of

| On the page | In the picture |
|---|---|
| A header that stays at the top | Appears once, at the top |
| A bar fixed at the bottom | Appears once, at the end |
| A side column or gallery that scrolls a little and then sticks | Appears whole, once |
| Section titles that stick one after the other | Each in its own place |
| Images that load only when you reach them | Island passes over them first, so they are loaded |
| Panels fixed at the edge | Left out |
| The scroll bar | Its slider is removed; the page behind it stays, up to the edge |
| The thin light line around the window | Takes the color of the page |
| The window's rounded corners | Filled with the color of the page |
| Tables with identical rows | Joined at the right row |

Your pointer doesn't move while Island scrolls. Scrolling over that page with the mouse or trackpad does nothing until the capture ends, so no row is skipped or repeated. Everywhere else it works as usual.

### Limits

- Very long pages, and those that load new content forever, stop at about 45,000 pixels.
- Moving content, such as a video or an animation, is taken as it was at that moment.
- The selection must be at least 120 × 100 points.
- Don't switch tabs or click links in that window until the capture ends.
- If another window covers the page, or the page's window is moved or closed, the capture stops and keeps what it has so far. If it hadn't started joining yet, Island says it didn't work.

## Screen recording

Record a screen, a window or an area. A countdown starts in the notch, then the time stays there with a button to stop.

| Setting | Starts at | Options |
|---|---|---|
| Format | HEVC, smaller | HEVC, or H.264 for older devices |
| Frames per second | 60 | 30, 60, 120 |
| HDR | Off | With HEVC only |
| Mac audio | On | |
| Microphone | Off | Any connected microphone |
| Pointer | On | |
| Show clicks | Off | |
| Countdown | 3 seconds | None, 3, 5 or 10 seconds |
| Capture the notch too | Off | |

## Text from the screen

Drag over an area and Island reads the text in it, even inside a picture or a video. Recognition uses Apple's Vision framework, on your Mac. Text can be copied as paragraphs or kept line by line.

The first time can take up to half a minute, while macOS prepares its model.

## Where files go

Choose a folder in **Settings → Capture**. With **Keep in the notch**, captures also go to the [tray](files.md#shelf).
