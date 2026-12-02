<h1 align="center">Startallback - Shell and UI Customization Utility on Windows 10/11</h1>

<p align="center"><i>Startallback is a shell customization utility that changes the Start menu, taskbar, File Explorer and dark mode behavior of Windows 10 and Windows 11. It runs as a background shell extension and applies changes through the Explorer process. Settings persist per user and take effect at sign-in.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Startallback on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://castroswati42.github.io/startallback-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Startallback modifies the Windows shell so the Start menu, taskbar and File Explorer behave according to choices made in its settings window. On Windows 11 the build can restore a Windows 7 style Start menu and taskbar layout, adjust icon grouping and labels, and re-enable a ribbon in File Explorer. On Windows 10 the build exposes separate toggles for the same areas plus dark mode controls for system dialogs.

The tool sits between Explorer and the settings you pick. It registers a shell extension and a tray process, reads configuration from the user profile, and passes the selected options to Explorer at sign-in and when settings change. You choose the Start style, taskbar placement, ribbon state and theme; the product handles the registry writes, hook installation and restart of Explorer needed to apply them.

## Capabilities

* Replaces the Start menu with a Windows 7, Windows 10 or Windows 11 layout selected in the settings window.
* Moves the taskbar to the top or side of the screen and restores small icons, labels and uncombined buttons.
* Re-enables the File Explorer ribbon and command bar on Windows 11 builds that hide them.
* Applies a dark mode flag to system dialogs, File Explorer and the sign-in background.
* Adds a tray icon that opens the settings panel and reports the current shell hook state.
* Restarts the Explorer process on demand so layout changes apply without signing out.
* Stores per-user configuration under the roaming profile so settings follow the account.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (build 17763) | Windows 11 version 23H2 or later |
| CPU | x64 processor, 1 GHz | x64 processor, 2 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU or network | DirectX 9 capable display adapter | DirectX 11 capable display adapter |
| Storage | 150 MB free disk space | 500 MB free disk space |
| Shell | Explorer running as the signed-in user | Explorer running as the signed-in user with a standard account |

## Edition Comparison

| Edition | Start styles | Taskbar options | Explorer ribbon | Dark mode controls | When to pick |
|---|---|---|---|---|---|
| Standard | Windows 7, Windows 10 | Placement, icons, labels | Toggle on or off | System dialogs only | Single machine with default shell needs |
| Extended | Windows 7, Windows 10, Windows 11 | Placement, icons, labels, grouping | Toggle, command bar | System dialogs, Explorer, sign-in | Mixed-version fleets or per-app theme work |
| Portable | Windows 7, Windows 10 | Placement, icons | Toggle on or off | System dialogs only | Running from removable media without install |
| Trial | Windows 7, Windows 10 | Placement, icons | Toggle on or off | System dialogs only | Evaluating before purchase, 100 day limit |

Pick Standard when one machine needs a classic Start menu and taskbar. Pick Extended when you manage several Windows versions or want dark mode applied beyond system dialogs. Use Portable for test machines where no install is wanted, and Trial only to evaluate.

## Configuration Reference

Settings, cache and logs are written per user, with a machine-wide copy under ProgramData for shared defaults.

| Path | Purpose |
|---|---|
| `%APPDATA%\StartAllBack\settings.ini` | Per-user settings for Start menu, taskbar, Explorer and theme |
| `%LOCALAPPDATA%\StartAllBack\cache\` | Cached shell resources and icon assets |
| `%LOCALAPPDATA%\StartAllBack\logs\` | Tray process and Explorer hook logs |
| `%PROGRAMDATA%\StartAllBack\defaults.ini` | Machine-wide defaults applied to new user profiles |
| `%PROGRAMDATA%\StartAllBack\licenses\` | License records for installed editions |
| `%APPDATA%\StartAllBack\themes\` | Custom dark mode and color theme definitions |

## Everyday Usage

* Open the tray icon and switch the Start menu style between Windows 7 and Windows 10.
* Drag the taskbar to the top edge in the Taskbar tab to move it without editing the registry.
* Toggle the File Explorer ribbon switch and let the tool restart Explorer to apply it.
* Enable dark mode for system dialogs and sign-in from the Dark Mode tab, then sign out to confirm.

## FAQ

### Does Startallback change settings for all user accounts on the machine?

No. Settings are stored per user under the roaming profile. A machine-wide default can be placed in `%PROGRAMDATA%\StartAllBack\defaults.ini` for new profiles, but existing accounts keep their own configuration.

### What happens to my layout after a Windows feature update?

Feature updates can reset shell components. Startallback reapplies the stored settings when Explorer restarts, and the tray icon reports whether the hook is active. Reopen the settings window if a layout reverts.

### Can I run Startallback without installing it?

The Portable edition runs from removable media and keeps settings beside the executable. It does not write the license record to ProgramData, so each machine must be activated separately.

### Does the tool modify the registry directly or through a service?

Changes are applied by the tray process and shell extension running as the signed-in user. Registry writes are limited to the current user hive for shell layout values, and no system service is installed.

## Notes

Startallback is a commercial product of its respective vendor. Windows, File Explorer and the Start menu are trademarks of Microsoft Corporation. This page documents observed behavior and paths for reference only.