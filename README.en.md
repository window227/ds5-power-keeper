# DualSense Power Keeper

**v0.1.0 — first public test release**

> **What problem does it solve?** A PS5 DualSense controller connected to a PC won't go to sleep on its own the way it does on a PlayStation, and there's no way to power it off manually — so it just keeps draining the battery. That's why many people find their controller won't charge at all when plugged into a PC. DualSense Power Keeper watches for idle time and automatically powers the controller off over Bluetooth or puts it into charge mode over USB, so the controller can actually charge while connected to a PC. It also shows the controller's battery level in real time in the system tray.

[中文](README.md) · English

A single-file, portable, no-install utility for charging and sleeping DualSense controllers. Written in native C++ — **no .NET / VCRedist required, no bundled DLLs**.

- Project: https://github.com/window227/ds5-power-keeper
- Download: [Releases](https://github.com/window227/ds5-power-keeper/releases/latest)
- Main program: `DualSensePowerKeeper.exe` (~487 KB)
- Supported OS: Windows 10 / 11 (32-bit and 64-bit)

![Screenshot](preview.png)

## Quick start

| Action | Effect |
| --- | --- |
| Double-click `DualSensePowerKeeper.exe` | Start with saved settings (**background monitoring by default**; opens the system tray and main window) |
| `DualSensePowerKeeper.exe --instant` | One-shot: send the sleep/charge command immediately, then exit |
| `DualSensePowerKeeper.exe --monitor` | Force background monitoring mode |
| `DualSensePowerKeeper.exe --ui` | Force the GUI when configured for one-shot mode (to switch back to other modes) |
| `DualSensePowerKeeper.exe --list` | Only list controllers and their connection types; send no commands |
| `DualSensePowerKeeper.exe --help` | Show help |

> If you previously chose one-shot mode (double-click runs once and exits), start with `--ui` or `--monitor` to get back to the settings window.

## Features

- **Two modes**: background monitoring (automatic) / one-shot (run once and exit).
- **Sleep delay**: 10 seconds (test) / 1 minute / 5 minutes / 10 minutes, shared by Bluetooth and USB, 5 minutes by default.
- **Idle detection**: input activity, handle usage, or both (default) — a program actively using the controller is not mistaken for idle.
- **Tray battery icon**: phone-style battery icon showing controller charge in real time. ≥50% green, 20–50% yellow, <20% red; the in-app battery badge uses the same colors.
- **Pause/resume monitoring**: toggle at the top-right of the status card, synced with the tray menu.
- **Bilingual (Chinese / English)**, follows the system light/dark theme, high-DPI aware.
- **Single instance**: double-clicking again will not start a second copy.

## UI overview

- Top: title, language switch (中 / EN).
- Status card: controller state, idle countdown, connection badge, battery badge, monitoring toggle.
- Run mode: background monitoring / one-shot.
- Sleep delay: four presets.
- Idle strategy: input activity / handle usage / combined.
- Bottom buttons: **Sleep now**, **Buy the author a cola :)**.

The toggle in the top-right of the status card pauses or resumes background monitoring at any time. Minimizing or closing the window sends it to the system tray; right-click the tray icon to open the main window, sleep now, pause/resume monitoring, switch language, or exit.

## The two modes

**Background monitoring (default)**

Stays in the tray with low overhead. Once the controller has been idle longer than the sleep delay:

- Bluetooth → powers the Bluetooth radio off, putting the controller to sleep (press PS to reconnect)
- USB → sends a sleep command, putting the controller into the orange charging state

Timing restarts on app launch, controller plug-in, or reconnect. After handling, the command is not sent again until there is new input activity, handle usage, or a disconnect/reconnect.

**One-shot**

Runs once on launch: USB enters charge mode, Bluetooth powers off to sleep, then the app exits.

## Sleep delay

Set `DelayIndex` in `config.ini`:

| Index | Duration |
| --- | --- |
| 0 | 10 seconds (test only) |
| 1 | 1 minute |
| 2 | 5 minutes (default) |
| 3 | 10 minutes |

For daily use, pick 1 minute or longer to avoid frequent power cycles.

## Idle detection strategies

- **Input activity only**: most reliable, needs no administrator rights.
- **Handle usage only (experimental)**: checks which process holds the controller, ignoring whitelisted programs.
- **Combined (default)**: input activity first, handle usage as a veto — covers cutscenes with no input while a game still holds the controller.

## Compatibility

- Coexists with ZerkSense5, DS4Windows and Steam: opens shared handles, sends a command only at the trigger moment, only touches the physical controller, and never simulates input.
- With a bridge, if the physical controller is on Bluetooth, sleeping powers Bluetooth off and disconnects the bridge; press PS to reconnect.
- With HidHide, the physical controller may be hidden. When blocked, the tool shows a one-time administrator prompt (UAC) and adds itself to the HidHide whitelist; you can also retry from the "Add to whitelist" button on the status card. The tool only reads input reports and never emulates a controller.

## Configuration

`config.ini` sits next to the exe and is generated on first run: `Mode / DelayIndex / Strategy / Lang / ShowBalloon / StartMinimized`.

## Privacy & license

- Free to use — no ads, no in-app purchases, no telemetry, and no controller or system data is uploaded.
- Binaries are provided "as is", without warranty.
- The "Buy the author a cola :)" entry embeds a real WeChat QR code for a ¥3 sponsor.

## Version history

- **v0.1.0**: First public test release. Two modes, unified 4-step sleep delay, tray battery icon, pause/resume monitoring, Chinese/English UI, automatic HidHide whitelist registration, WeChat QR code, on-screen version number.
