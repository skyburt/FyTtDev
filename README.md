<!--
  README for the DISTRIBUTION repository (binaries only, no source code).
  Before publishing:
    1. Put the screenshots in images/ using the file names below
       (or adjust the paths in the "Screenshots" section).
    2. Create release v1.0.0 with FyTtDev-Setup-x64.exe, the portable zip and SHA256SUMS.txt.
    3. Optionally enable the version badge by replacing ACCOUNT.
  Never copy this file into the source repository.
-->

# FyTtDev

**Hardware monitoring and control for Thermaltake devices and ASUS / MSI motherboards on
Windows:** fans, RGB lighting, LCD screens and profiles, in a single interface.

[**⬇ Download the latest version**](../../releases/latest)

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4)
![Source](https://img.shields.io/badge/source%20code-closed-lightgrey)

<!-- Version badge (enable once the account is filled in):
[![Latest release](https://img.shields.io/github/v/release/ACCOUNT/FyTtDev-Download)](https://github.com/ACCOUNT/FyTtDev-Download/releases/latest)
-->

> ⚠️ **Unofficial project**, not affiliated with Thermaltake, ASUS or MSI. Provided
> **as is, without any warranty**, requires administrator rights and talks directly to
> your hardware: **use at your own risk**. Read the [full disclaimer](#disclaimer)
> before installing.

---

## Download

All files are published in the **[Releases](../../releases/latest)** tab.

| File | Description |
| --- | --- |
| `FyTtDev-Setup-x64.exe` | **Installer** (recommended). Installs to `C:\Program Files\FyTtDev`, adds a Start menu shortcut and an uninstaller. |
| `FyTtDev-Portable-win-x64.zip` | **Portable build** to extract into a folder: nothing is registered on the system. |
| `SHA256SUMS.txt` | SHA-256 hashes of both files, to verify the download. |

> This repository contains **no source code**: it is only used to distribute the
> binaries and the user documentation.

## Screenshots

| Home | Fans |
| --- | --- |
| <img src="images/01-home.png" width="430"> | <img src="images/02-fans.png" width="430"> |
| **Lighting** | **LCD screens** |
| <img src="images/03-lighting.png" width="430"> | <img src="images/04-lcd.png" width="430"> |

## Features

- **Real-time monitoring**: CPU, GPU, memory, disks and power supply.
- **Fans**: fixed speed or PWM curve driven by any sensor (CPU, GPU, motherboard, TT
  sensor), with fan groups sharing a single setting.
- **Lighting**: LED zones, TT RGB Plus effects, Full / ring / LED targets, rotation, and
  lighting groups where an effect travels along a chain of zones.
- **ASUS (Aura) and MSI (Mystic Light) motherboards**: addressable ARGB headers and 12 V
  zone, adjustable chain length, shared effects and profiles.
- **LCD screens**: customizable content (sensors, text, image or GIF), brightness,
  rotation, startup and standby behaviour.
- **Profiles and macros**: Fan / LED / LCD profiles applied in one click, macros combining
  all three domains.
- **Physical identification**: one button blinks the selected fan or LED zone twice in red.
- **External control**: CLI for Stream Deck, Loupedeck or scripts.
- **English and French interface**, either chosen manually or following Windows.

## Supported devices

| Device | VID:PID | Status |
| --- | --- | --- |
| Pacific MX2 Ultra | `264A:2328` | complete |
| Ultra P8 DP-D5 Plus | `264A:232A` | complete |
| 6" LCD Screen Kit | `264A:2347` | complete |
| TT SYNC V2 Controller | `264A:8888` | complete |
| Toughpower iRGB | `264A:2329` | complete |
| LEDFanBox (5 ports) | `264A:2260` / `264A:2261` | implemented (HID) |
| ASUS Aura USB (motherboard) | `0B05:19AF` / `0B05:1AA6` | implemented (ARGB + 12 V) |
| MSI Mystic Light (motherboard) | `1462:7E07` | implemented (ARGB + 12 V) |
| Thermalright Wonder Vision | `87AD:70DB` | detection, handshake and live 1600×720 output |

Devices not listed above are **not** supported. The application still starts without
compatible hardware: device pages simply stay empty.

## Requirements

- Windows 10 version 1809 (build 17763) or later, **x64**.
- **Administrator rights**: required to access HID devices and COM ports. A UAC prompt
  appears on every manual launch.
- No .NET or Windows App SDK installation is needed: the application is
  **self-contained**.
- **TT RGB Plus must be closed** while FyTtDev is running (both fight over the same
  devices).
- Optional: [PawnIO](https://pawnio.eu/) for real CPU temperature and package power.

## Installation

### Installer (recommended)

1. Download `FyTtDev-Setup-x64.exe` from the [Releases](../../releases/latest).
2. Run the file and follow the wizard.
3. Launch **FyTtDev** from the Start menu and accept the UAC prompt.

On first launch Windows may show a **SmartScreen** warning because the program is not
code-signed: click **More info**, then **Run anyway**.

### Portable build

1. Right-click the ZIP → **Properties** → check **Unblock** (if downloaded from the
   internet).
2. Extract the **whole** archive into a folder — do not run the executable from inside
   the ZIP.
3. Run `Demarrer-FyTtDev.cmd` or `FyTtDev.exe`.

Deleting the folder is all it takes to uninstall the portable build.

### First launch

1. A splash screen is shown while the hardware is initialized.
2. Compatible devices are detected automatically, including hot-plug.
3. Without advanced CPU sensors, a banner offers the optional PawnIO installation.
4. The application can minimize to the notification area instead of closing
   (Settings → Preferences).

## Advanced CPU sensors (PawnIO, optional)

Without the extra component the application shows CPU load and an estimated frequency.
**Real temperature and package power** require MSR access, therefore the signed kernel
driver **PawnIO**.

- PawnIO is a third-party project (GPL-2.0): it is **not redistributed** with FyTtDev.
- The application only links to its official website; installation remains manual.
- Without PawnIO, fan curves driven by CPU temperature cannot be applied.

## Your data

No telemetry, no network connection, no account: everything stays on your machine.

| Data | Location |
| --- | --- |
| Settings | `%APPDATA%\FyTtDev\settings.json` |
| Profiles (fans / lighting / LCD / macros) | `%LOCALAPPDATA%\FyTtDev\` |
| Diagnostic logs | `%LOCALAPPDATA%\FyTtDev\logs\` |

To back up your configuration, copy these folders. To start from scratch, close the
application and delete both folders.

**Uninstall**: Control Panel → Programs → FyTtDev → Uninstall. The data above is not
removed automatically.

## Verify the file integrity

Every release publishes a `SHA256SUMS.txt` file. In PowerShell:

```powershell
Get-FileHash .\FyTtDev-Setup-x64.exe -Algorithm SHA256
```

The printed hash must match the one in the `SHA256SUMS.txt` file from the same release.
If it differs, do not run the file and download it again.

## Reporting a problem

Bug reports go through this repository's **[Issues](../../issues)** (no access to the
source code is required). To make a report useful, include:

1. the version in use (shown in the release notes);
2. the hardware involved and the observed behaviour;
3. the **diagnostic bundle** generated by the application: Settings → Debug →
   *Diagnostic bundle* (a ZIP with logs, settings and version).

A screenshot of the **Diagnostic console** (Settings → Debug) helps a lot for detection
or protocol issues.

## Quick troubleshooting

| Problem | What to check |
| --- | --- |
| No device detected | Check the cable and port, close **TT RGB Plus** (device access conflict), look at the Devices page and the logs. |
| CPU temperature is empty | Install PawnIO, then restart the application. |
| A fan curve is not applied | Check that the fan is not a power supply, that its sensor is available, and that the active profile is not a read-only system profile. |
| The LCD screen does not refresh | Check the cable and brightness, and inspect the logs; the firmware may be in standby. |
| Corrupted LCD image | Only one upload stream should be active; check the logs. |
| The application "does not close" | It is probably minimized to the notification area: use **Quit**. |
| Settings seem to be ignored | A read-only **Silence** or **Performance** system profile may be active. |

## Known limitations

- No game, video, desktop or audio synchronization.
- RGB settings are not shared with TT RGB Plus: do not run both programs at the same time
  on the same device.
- LCD profiles do not contain the images themselves (only the configuration).
- Macros must be applied manually; they are not replayed at startup.

---

## Disclaimer

**Unofficial project.** FyTtDev is a personal project, not affiliated with, sponsored by
or endorsed by Thermaltake, ASUS or MSI. Brand and product names are the property of
their respective owners and are used only to describe compatibility.

**Provided "as is".** No warranty of any kind, express or implied, is given: not of
merchantability, fitness for a particular purpose, freedom from errors, or compatibility
with your hardware. You use this software entirely at your own risk.

**Low-level hardware access.** The application requests administrator rights and
communicates directly with HID devices, COM ports and motherboards (writing colours, fan
curves, power supply profiles and LCD media). Incorrect configuration can cause
unexpected hardware behaviour: fans stopped or running at an unsuitable speed, frozen
lighting, a locked LCD screen. Neither the author nor any contributor can be held liable
for hardware damage, data loss, overheating or failure resulting from the use of this
software.

**Unsigned binary.** The installer and the executable are not signed with a code signing
certificate: Windows SmartScreen may warn you, and some antivirus products may flag the
application (low-level hardware access). Verify the SHA-256 hash published in the release
before running the file.

**Closed source.** This software is not open source: the code is not published and cannot
be audited. You therefore have to trust the binaries published here and their hashes. Do
**not** run any file presented as FyTtDev from any other source.

**Third-party components.** Advanced CPU sensors rely on PawnIO (third-party project,
GPL-2.0), which is not redistributed and is installed under your own responsibility.
Vendor Thermaltake DLLs are not redistributed with FyTtDev.

**Usage.** The software is offered free of charge for personal use. Redistributing the
binaries without this notice and without the published SHA-256 hashes is discouraged.
Commercial use, use in critical environments, or use on hardware you do not own is
discouraged and remains your sole responsibility.
