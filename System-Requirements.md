# System Requirements

## Supported

| Requirement | Detail |
| --- | --- |
| Operating system | **Windows 10 or later**, 64-bit |
| Architecture | x64 |
| Disk | Space for Roblox versions, logs and caches. GokuTrap's own install is a single executable plus small JSON state |
| Network | Needed to download Roblox and check for updates; not needed to run from an existing local installation |
| Roblox | Player is installed and maintained by GokuTrap. Studio is supported but only used if you already have it |

GokuTrap asserts the Windows version at startup and refuses to install on unsupported operating systems rather than failing later in a confusing way.

## Development requirements

Only needed to build GokuTrap from source — see [[Building-from-Source]].

| Requirement | Detail |
| --- | --- |
| .NET SDK | .NET 6.0 or higher. Verified against SDK 10.0.102 |
| Python 3 | Only for `Scripts/GenerateAssets.py`, which regenerates icon packages and showcase images |
| Git | Includes the `wpfui` submodule |

## What GokuTrap will not run on

* **Windows 7 or 8** — not supported, and the installer refuses.
* **32-bit Windows** — GokuTrap is x64 only.
* **Linux or macOS** — this is a Windows application. It uses WPF, WinForms interop and Win32 process/window APIs.

## Optional capabilities with extra prerequisites

These are features, not requirements, but they cannot work without the stated condition:

| Feature | Needs |
| --- | --- |
| [[Integrations#Discord Rich Presence]] | The Discord desktop application installed and running |
| [[Integrations#Query server details]] | Activity tracking enabled and the Discord desktop app running |
| [[Account-Profiles#Validating the desktop session]] | Roblox signed in on the desktop client, **and** explicit cookie access opt-in |
| [[Sound-Packs#Launcher cues]] | A Windows codec able to decode the format you supply. MP3 and WAV are the safest |
| [[Saiyan-Mode#CPU affinity]] | A single processor group with every logical processor representable in a 64-bit affinity mask |
| [[Crosshair-Overlay]] | A display and window manager that allow topmost, click-through windows. Exclusive fullscreen may still hide it |
| [[Community-Hub#Refreshing from the repository]] | Network access to `raw.githubusercontent.com` |

## Performance notes

GokuTrap itself is lightweight and idle outside of launches. Features that do ongoing work are all opt-in:

* **Activity tracking** runs only when enabled in [[Integrations]].
* The **crosshair overlay** exists only while enabled *and* its Roblox Player window is present and in the foreground.
* [[Saiyan-Mode]] applies policy to running Player processes and then idles.

[[Saiyan-Mode#Memory diagnostics]] and [[Sound-Packs]] do nothing until you press their buttons.
