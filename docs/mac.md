# Your Mac

[← Documentation](README.md)

[System](#system) · [Storage](#storage) · [Mixer and equalizer](#mixer-and-equalizer) · [Displays](#displays) · [Keep awake](#keep-awake) · [Batteries and devices](#batteries-and-devices) · [Volume, brightness and Focus](#volume-brightness-and-focus)

## System

![System](images/system.webp)

| Reading | What you see |
|---|---|
| CPU | Use, per core if you like, with the busiest apps |
| Memory | Use, split into app, wired and compressed, with pressure and swap |
| Network | Speed in both directions, totals, interface, addresses |
| Disk | Free space, reading and writing, health |
| GPU | Use |
| Sensors | Temperatures, fans and power |
| Battery | Charge, health and power |

Click a reading for its details. Each one can be a graph, a ring or a number. In **Settings → System** you can also:

- show two values beside the closed notch;
- put any reading in the menu bar as a value, graph, bars or ring;
- set **alerts**, such as CPU above a level, high temperature, disk almost full, or connection lost. They are off at first;
- choose how often to refresh, every 2 seconds at first. Slower uses less power.

Your public IP address is hidden at first. If you turn it on, Island asks ipify.org for it.

## Storage

![Storage](images/storage.webp)

What is using your disk: apps, photos, movies, music, documents, downloads, macOS and the rest. Click **List** to see the largest items in a category. The first check reads many folders and can take a while; macOS may ask for access to some of them.

Island only measures. It never deletes anything.

## Mixer and equalizer

![Mixer](images/mixer.webp)

### Apps

Each app that plays sound has its own volume, mute, equalizer and output. Choices are remembered. Apps you pin stay in the list even when closed.

- **Maximum volume** can be raised above 100% for quiet apps.
- **Equalizer** has ready-made curves, and you can save your own. It can apply to one app or to everything.
- **Several outputs at once:** send the same app to speakers and headphones together. Island adjusts the delay so they stay in time.

### Outputs

Volume of each speaker, headphone or display. You can rename them, hide the ones you don't use, and turn on **Synced volumes** to move them together.

Per-app volume needs access to system audio. Sound is handled live and never recorded.

## Displays

![Displays](images/displays.webp)

| Group | What you can change |
|---|---|
| Brightness | Each display separately, or synced. Below the screen's own minimum, down to black. Above the normal maximum on displays that support it |
| Resolution | Slider or list, HiDPI, refresh rate, favorites |
| Arrangement | Drag displays on the map, extend or mirror, rotate, choose the main one |
| Color | Color profile, HDR, Night Shift, True Tone, dark mode, grayscale |
| Image | Contrast, gain, gamma, color temperature, inverted colors |
| Monitor controls | Contrast, volume, mute, input source and power, on monitors that accept DDC commands |
| Extra screens | Virtual displays, streaming one display into a window, picture in picture |

**Configuration protection** restores your choices if something else changes them.

External monitors differ a lot. If yours doesn't accept commands through its cable, Island dims the picture in software instead.

## Keep awake

![Keep awake](images/keep-awake.webp)

Stops your Mac from sleeping, for 1 minute to 5 hours, or until you turn it off. You can also darken one or more displays while the Mac keeps working. This doesn't lock the Mac: a tap wakes the screen.

| Setting | Starts at |
|---|---|
| Turn on when Island opens | Off |
| Turn off on manual sleep | On |
| Keep apps active | On. Avoids the "away" status |

## Batteries and devices

Up to five batteries at once: the Mac, both AirPods with their case, other Bluetooth devices, and an iPhone, iPad or Apple Watch nearby.

![Charging](images/charging.webp)

Short alerts appear when:

- the charger is connected or disconnected;
- a battery falls to 20%, 10% and 5%, once each;
- headphones, a speaker, mouse, keyboard, controller, USB device or display connects or disconnects;
- you change listening mode on AirPods, or the audio output changes.

![AirPods listening mode](images/airpods.webp)

AirPods turn in 3D, using animations read from macOS. Choose which devices show alerts, how long they last and their style in **Settings → Devices**.

## Volume, brightness and Focus

Island can show volume, brightness and Caps Lock inside the notch instead of the macOS overlay. This needs Accessibility. An alert also appears when a Focus turns on or off, and you can choose which other alerts may appear during a Focus.
