# GTA V Auto Radio — Quick Start Guide

Welcome to the **GTA V Auto Radio** — a Bluetooth music player that mimics the iconic in-game radio experience. This guide explains everything you need to get listening.

---

## What You Need

- The GTA V Auto Radio device (two small boards pre-wired together)
- A microSD card (FAT32 formatted)
- A Bluetooth speaker or headphones
- Your music files in `.wav` format

---

## Step 1 — Prepare Your SD Card

Your music is organised into **radio stations**. Each station is a folder on the SD card containing one audio track.

### Folder Structure

```
SD card root/
├── Radio Los Santos/
│   ├── track.wav
│   └── cover.cover       ← optional album art
├── Non-Stop-Pop FM/
│   ├── track.wav
│   └── cover.cover
└── Vinewood Boulevard Radio/
    └── track.wav
```

### Rules

- Each folder = one radio station
- Each folder must contain **one `.wav` file** (44100 Hz, 16-bit stereo)
- Folder names don't appear on screen — use them to keep yourself organised
- Maximum of **20 stations**

### Optional Album Art

To show artwork on the player screen, add a `.cover` file to the folder. This must be a **240×240 pixel, 1-bit (black & white) bitmap** in a specific raw format. If no `.cover` file is present, the art area stays blank.

---

## Step 2 — Power On

1. Insert the SD card into the player board
2. Power on the device
3. The screen shows the **loading splash** while it starts up

> If you see a **"No SD Card"** screen, the SD card was not detected. Power off, reseat the card, and try again.

---

## Step 3 — Connect a Bluetooth Speaker or Headphones

The device **sends audio to your speaker** — it works as a Bluetooth audio source, similar to a phone playing music.

### Automatic Connection

If you have previously paired a device, the radio will try to reconnect automatically every 10 seconds. You'll see the **Bluetooth connected icon** (top of screen) when it succeeds.

### First-Time Pairing

1. Make sure your speaker/headphones are in **pairing mode**
2. On the radio, **long-press the button** to open the Bluetooth screen
3. The device scans for nearby Bluetooth devices
4. Use the **encoder knob** to scroll through the list
5. Press the **button** to select and pair with your device
6. Press **long-press** again to return to the player screen

### Bluetooth Status Icons

| Icon | Meaning |
|---|---|
| Connected icon (solid) | Audio link active — music plays through your speaker |
| Disconnected icon | No speaker connected — keep the device nearby and wait |

---

## Step 4 — Listen

Once connected, playback starts automatically. The player screen shows:

- **Album art** (if a `.cover` file was found)
- **Bluetooth connection status**

The radio simulates the GTA experience: each station plays as if it has been running in the background since you powered on. You won't always start at the beginning of a track — that's intentional!

---

## Controls

The device has two controls: a **rotary encoder knob** (twist left/right + click) and a **push button**.

### Player Screen

| Action | What Happens |
|---|---|
| Turn knob **left** | Previous station |
| Turn knob **right** | Next station |
| **Single click** button | Skip forward ~2 minutes in the track |
| **Double click** button | Skip back ~2 minutes in the track |
| **Long press** button | Open Bluetooth device list |

### Bluetooth Screen

| Action | What Happens |
|---|---|
| Turn knob **left** | Move selection up |
| Turn knob **right** | Move selection down |
| **Single click** button | Pair with / remove selected device |
| **Double click** button | Rescan for Bluetooth devices |
| **Long press** button | Close and return to player |

---

## Screen Overview

| Screen | When It Appears |
|---|---|
| **Loading / Splash** | Device is starting up or lost connection between its two boards |
| **Player** | Normal playback — your main screen |
| **Bluetooth List** | When you long-press to manage speaker pairing |
| **No SD Card** | SD card is missing or unreadable |

---

## Troubleshooting

### No sound
- Check the Bluetooth connected icon — your speaker must be linked first
- Ensure your speaker volume is turned up
- Try turning the speaker off and on again; the radio will reconnect within 10 seconds

### SD card not detected
- Power off, remove and reinsert the card firmly
- Make sure the card is FAT32 formatted
- Verify at least one folder contains a `.wav` file

### Stuck on the loading screen
- The two internal boards communicate over a short cable; check that both are powered on
- After a few seconds, if the connection is established, the player screen will appear automatically

### Music won't play / silence after changing station
- Allow a moment for the station to load from the SD card
- If still silent, the track may be in an unsupported format — re-encode it as 44100 Hz, 16-bit stereo WAV

### Bluetooth device not showing in list
- Make sure your speaker is powered on and in pairing mode before scanning
- Double-click the button to trigger a fresh scan
- Move your speaker closer to the device

### Want to forget a paired device
- Open the Bluetooth screen (long press)
- Select the device and press the button to remove it

---

## Quick Reference Card

```
KNOB LEFT / RIGHT  →  change station
SINGLE CLICK       →  skip forward 2 min
DOUBLE CLICK       →  skip back 2 min
LONG PRESS         →  open / close Bluetooth screen
```

---

*Enjoy your ride.*
