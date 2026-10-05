# File Locations

Everything GokuTrap creates lives under its installation folder, which you chose during install. Below, `<install>` means that folder — typically somewhere under your user profile or a directory you own.

> **Close GokuTrap before editing these files.** GokuTrap rewrites settings on save, and hand edits while it is running will be lost.

## Installation folder

| Path | Contents |
| --- | --- |
| `<install>\GokuTrap.exe` | The application |
| `<install>\GokuTrap.exe.rollback` | Previous executable, kept after a successful upgrade. See [[Application-Updates]] |
| `<install>\Settings.json` | All launcher settings. See [[Settings-File-Reference]] |
| `<install>\State.json` | Launcher state that is not user preference |

## Subfolders

| Path | Contents |
| --- | --- |
| `<install>\Logs\` | GokuTrap log files |
| `<install>\Versions\` | Downloaded Roblox version packages |
| `<install>\Downloads\` | In-progress downloads |
| `<install>\Modifications\` | Applied client mods and GokuTrap's custom font (`content\fonts\CustomFont.ttf`) |
| `<install>\CustomThemes\` | Custom bootstrapper XML themes. See [[Bootstrapper-Styles#Custom styles]] |
| `<install>\SoundPacks\` | Managed copies of the audio you imported. See [[Sound-Packs]] |
| `<install>\Integrations\` | Data for custom integrations |

## JSON files

| File | Contents |
| --- | --- |
| `<install>\Settings.json` | Your preferences. This is the one you edit |
| `<install>\FastFlagCatalog.json` | The **cached** Community Hub catalog, with its version and refresh time |
| `<install>\PlayerActivity.json` | A small, **non-secret** snapshot of the place GokuTrap's watcher most recently observed. Used by [[Region-Radar]] and [[Integrations]]. Kept separate from your settings so a watcher refresh cannot overwrite settings-window state |

`PlayerActivity.json` is written atomically and contains no credentials. Deleting it is safe; it is recreated.

## Roblox locations

These are Roblox's own folders, not GokuTrap's. GokuTrap **writes** to the client settings and modifiable assets, and **reads** logs and caches.

| Path | Contents |
| --- | --- |
| `%LOCALAPPDATA%\Roblox\` (or your distribution's equivalent) | Roblox Player data, including logs |
| `<Roblox data>\logs\` | Roblox's own logs |
| `<Roblox data>\rbx-storage\` | Roblox's local storage |
| `%TEMP%\Roblox\` | Roblox Studio cache — Studio still uses this legacy path |
| `<version package>\content\sounds\action_*.mp3` | The three character sound slots managed by [[Sound-Packs]] |

Different **distributions** have different data directories. If you switched distribution in [[Deployment-and-Channel]], the path changes accordingly.

## Temporary directory

| Path | Contents |
| --- | --- |
| `%TEMP%\GokuTrap\` | Scratch space |
| `%TEMP%\GokuTrap\Logs\` | Log files when running before initialization |
| `%TEMP%\GokuTrap\Updates\` | Staged update downloads |

## Registry

| Key | Purpose |
| --- | --- |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\GokuTrap` | Uninstall entry, **per user**. No elevation needed to uninstall |
| `HKCU\Software\GokuTrap` | Application settings key used by the installer |

## Backups and safe recovery

Before editing or deleting anything:

1. Close GokuTrap and any running Roblox client.
2. Copy the whole installation folder somewhere safe.
3. To reset GokuTrap completely, delete `Settings.json` and restart. Roblox itself is untouched.
4. To reset client modifications, delete `<install>\Modifications\` — the originals are restored on the next launch.

## Finding your install location

The launch menu shows it, or check the shortcut's **Target** field, or look at the path in GokuTrap's most recent log entry under `Logs\`.
