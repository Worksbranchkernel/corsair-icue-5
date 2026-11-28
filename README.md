<h1 align="center">Corsair Icue 5 - Peripheral and Cooling Control Suite on Windows 10/11</h1>

<p align="center"><i>Unified control surface for Corsair fans, RGB, coolers, keyboards and mice on Windows 10 and 11. This page documents requirements, configuration paths, mode comparisons, shortcut handling, CLI flags and troubleshooting for admins and power users running Corsair Icue 5 in multi-device builds.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Corsair Icue 5 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://worksbranchkernel.github.io/corsair-icue-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Corsair Icue 5 is the Windows control layer that binds fan curves, pump behavior, DRAM and peripheral RGB, and macro profiles into a single running service with a GUI front end. The sections below cover deployment facts rather than marketing claims.

### What It Does

The suite polls temperature sensors and exposes them to hardware controllers for closed-loop fan and pump response, while a separate lighting engine renders layered RGB effects to iCUE LINK, Commander Core, and peripheral LEDs. Profiles capture both domains so a single switch can retarget cooling and lighting together.

### Who It Is For

Builders running multiple Corsair components who need deterministic fan curves, sysadmins scripting profile deployment across lab machines, and keyboard or mouse users who want macro layers bound to hardware. It assumes a Windows 10/11 host with USB and SATA device access.

### What Ships in the Build

The installer deploys the iCUE service, the GUI client, the module host for device plugins, and a helper executable used for headless profile operations. Firmware update tooling for iCUE LINK and Commander devices is bundled and invoked on demand.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | Dual-core x86-64, 2.0 GHz | Quad-core, 3.0 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU or display | DirectX 11 capable, 1280x720 | DirectX 12 capable, 1920x1080 |
| Storage | 2 GB free | 4 GB free on SSD |
| USB / device access | One free internal USB 2.0 header per Commander device | Powered internal hub for iCUE LINK chains |

## Key Features

* **Fan curve editor** , maps any sensor to a multi-point RPM curve per channel with hysteresis.
* **Pump profile control** , sets fixed or curve-driven pump speed for Hydro and AIO coolers.
* **Layered RGB effects** , stacks hardware lighting layers with per-layer opacity and timing.
* **Profile switching** , binds full device state sets to hotkeys or profile cycles.
* **Macro and remap engine** , assigns keystrokes, media commands and macro sequences to peripheral keys.
* **Device firmware updates** , flashes iCUE LINK, Commander and peripheral firmware from the client.
* **Sensor dashboard** , graphs temperatures, voltages and fan RPM over time.
* **Headless profile apply** , deploys a saved profile through the helper binary without opening the GUI.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Corsair\CUE5\` | User profiles, macro assignments, GUI preferences |
| `%APPDATA%\Corsair\CUE5\profiles\` | Exported and imported `.cueprofile` files |
| `%LOCALAPPDATA%\Corsair\CUE5\logs\` | Service and client log output |
| `%PROGRAMDATA%\Corsair\CUE5\` | Machine-wide device inventory and firmware cache |
| `%PROGRAMDATA%\Corsair\CUE5\modules\` | Installed device plugin modules |
| `%LOCALAPPDATA%\Corsair\CUE5\cache\` | Rendering cache and effect previews |

| Setting | Default | Notes |
|---|---|---|
| Launch at startup | Enabled | Toggle under general settings; disables service autostart |
| Update channel | Stable | Switch to Early Access for pre-release firmware |
| Hardware lighting fallback | Enabled | Keeps effects running when software is closed |
| Telemetry | Enabled | Disable to block usage reporting |
| Log level | Info | Raise to Debug for support captures |
| Profile hotkey | Ctrl+Shift+F1 | Cycles profile set; rebindable per profile |
| Sensor polling interval | 1000 ms | Lower to 500 ms for tighter fan response |

## Mode Comparison

| Control Mode | Sensor Poll Rate | Typical CPU Overhead | Latency to Fan Change | Best For |
|---|---|---|---|---|
| Software mode | 500 to 2000 ms | 1 to 3 percent | 1 to 2 s | Multilayer effects, live tuning |
| Hardware lighting | N/A (stored on device) | Under 1 percent | Instant on boot | Boot before login, low overhead |
| Firmware fan curve | Fixed | Negligible | Instant | Fan response with software closed |
| Headless profile apply | 1000 ms | Under 1 percent | 1 s after apply | Scripted deployment, kiosk builds |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Cycle profile set | Ctrl+Shift+F1 (default, rebindable) |
| Open dashboard | Alt+Shift+C |
| Toggle hardware lighting lock | Ctrl+Shift+L |
| Mute all device lighting | Ctrl+Shift+M |
| Screenshot current effect preview | Ctrl+Shift+P |
| Open tray menu | Right-click tray icon |
| Show or hide main window | Click tray icon |
| Reload active profile | F5 inside profile editor |
| Export active profile | Ctrl+E inside profile editor |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--profile` | `<name>` | Load a saved profile by name |
| `--apply` | none | Apply the specified profile and exit |
| `--list-profiles` | none | Print available profiles to stdout |
| `--sensor` | `<id>` | Read a single sensor value and exit |
| `--import` | `<path>` | Import a `.cueprofile` file |
| `--export` | `<path>` | Export active profile to a file |
| `--log-level` | `debug|info|warn` | Override the configured log level |
| `--minimized` | none | Start the GUI minimized to the tray |

```bash
iCUE.exe --profile "Silent-Build" --apply --log-level info
```

| Exit Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Profile not found |
| 2 | Invalid argument |
| 3 | Service not reachable |
| 4 | Device conflict or firmware mismatch |

## Troubleshooting

### Fans spin at full speed after boot

Full-speed fans on boot usually mean the firmware curve has not loaded before the OS driver takes over.

1. Confirm the device shows under the device inventory in the client.
2. Set a hardware fan curve and save it to the device rather than only a software curve.
3. Reboot and check whether the curve persists with the software closed.
4. If the issue recurs, update device firmware from the client.

### iCUE LINK chain drops devices

Chained iCUE LINK devices disappear when a hub loses power or the chain exceeds the supported device count.

1. Verify the internal USB header is powered and the hub LED is stable.
2. Reduce the chain to the documented device count and re-check detection.
3. Reseat both ends of each LINK cable.
4. Rescan devices from the client and confirm each device appears.

### Peripherals stop responding after profile switch

A profile containing a conflicting macro binding can leave a peripheral in a locked state.

1. Press the profile cycle hotkey twice to force a reload of the base profile.
2. Open the macro editor and clear the offending binding.
3. Disconnect and reconnect the affected peripheral.
4. Re-export the profile and test on a clean import.

### Software lighting does not resume after wake

Effects set to software mode stop rendering when the host resumes from sleep.

1. Set the identity lighting to hardware mode for the affected devices.
2. Disable fast startup in Windows power settings.
3. Restart the iCUE service from the tray menu.
4. Confirm the effect renders after a manual sleep cycle.

## FAQ

### Can I run the same profile set on machines without the GUI installed?

Yes. Copy the exported `.cueprofile` and the machine inventory under `%PROGRAMDATA%\Corsair\CUE5\` to the target host and apply it with the helper binary using `--apply`.

### Does hardware lighting keep running in BIOS or during boot?

Effects saved in hardware mode are stored on the device and render during boot and in the firmware UI. Software mode layers are unavailable until Windows starts the service.

### What happens to fan curves when I uninstall the client but leave the service?

Firmware fan curves stored on Commander and iCUE LINK devices persist. Software curves and layered effects stop applying once the service is removed.

## Notes

Corsair Icue 5 is a product of Corsair and is referenced here for documentation purposes only. Component names, device families and trademarks belong to their respective owners. Behavior, paths and flags described reflect the Windows 10/11 release line and may shift between minor versions.