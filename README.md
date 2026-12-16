# EditDeck

A free, keyboard-first command palette and toolbox for **Adobe Premiere Pro on Windows**.

Press **Alt + Space** in Premiere, type a few letters, press **Enter**: the effect, transition, preset, command or tool
you named is applied to the selected clips or opened. A docked panel adds 16 tools for cutting, motion, graphics and
project chores.

Free for personal use. No account, no licence key, no tracking: everything runs on your PC.

## Download

Get **EditDeck-Setup.exe** from the [latest release](https://github.com/kajeli0/editdeck/releases/latest).
You only need that one file; the others on the release page are for the automatic updater.

## What gets installed

| Part | Where you see it | What it does |
| --- | --- | --- |
| EditDeck Helper | A small tray icon while Premiere is open; starts with Windows | The Alt + Space palette, your shortcuts, audio and video analysis, updates |
| EditDeck panel | Premiere: Window › UXP Plugins › EditDeck | The tools, the Effects and Presets pages, settings |
| Companion | Nothing (works in the background) | A few Premiere jobs the panel can't do itself: audio transitions, cutting all tracks, filling caption templates |

The installer also contains ffmpeg (for reading audio and video). It installs for your Windows user only and needs no
administrator rights.

## Requirements

- Windows 10 or 11, 64-bit
- Adobe Premiere Pro 2025 (25.6) or newer
- The Creative Cloud app, signed in (Premiere plugins install through it)
- Optional, for the AI tools: Python 3.12 (see below)

## Install

1. Close Premiere.
2. Run **EditDeck-Setup.exe**. Windows may say "Windows protected your PC" because the installer isn't code-signed: click **More info**, then **Run anyway**, and go through the setup.
3. EditDeck Helper starts. On its first start it installs the panel through Creative Cloud and adds the companion.
4. Open Premiere, then **Window › UXP Plugins › EditDeck**, and dock the panel.
5. Press **Alt + Space** in Premiere.

Updates install themselves: a new version downloads in the background and installs the next time you close Premiere.

## What's inside

**Palette (Alt + Space).** Search every video and audio effect and transition in Premiere (third-party ones too), your
saved effect presets, the commands and the tools. Enter applies to every selected clip; transitions go on both ends.
Favourites, recent items, sorting, and your own shortcut for any item.

**Commands.** Remove All Effects · Clear Keyframes · Perfect Pitch · Organize Project · Adjustment Layer · Copy Frame ·
Paste to Timeline · Spread to Sync · Clean Up Sync · Un-nest · Undo.

**Tools**

| Section | Tools |
| --- | --- |
| Auto Edit | Auto Podcut (multicam cut by speaker), Angle Picker, Silence Cut, Retake Cut |
| Motion | Anchor, Keyframer (custom easing), Offset, Tracker |
| Graphics and assets | Brand Kit, Emoji, Stock (Pexels, Pixabay, Unsplash, Openverse), Safe Zones |
| Project | Stash, Folder Sync, Batch Export, Animated Captions |

## Optional: AI tools

Retake Cut, Silence Cut's speech check, the "Local AI" source of Animated Captions and the Tracker run locally with
Python; nothing is uploaded. Install Python 3.12 from python.org (tick "Add python.exe to PATH"), then run:

```
pip install faster-whisper opencv-python numpy
```

The first transcription downloads the speech model once (about 1.6 GB).

## Stock

Openverse (public-domain photos) works straight away. For Pexels, Pixabay and Unsplash, create a free account on each
site and paste its API key into Stock › settings.

## Removing EditDeck

Windows Settings › Apps › EditDeck › Uninstall. This removes the helper, the panel and the companion.

## Privacy

EditDeck sends nothing about you or your projects anywhere. It goes online only to check this page for updates and,
when you use Stock, to search and download from the stock sites you pick.
