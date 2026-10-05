# Troubleshooting

Start with the symptom that matches yours.

## Before anything else

1. **Check the log.** GokuTrap's most recent log is in `<install>\Logs\`. See [[File-Locations]]. Most failures are explained there with more precision than the UI gives.
2. **Note your versions** — GokuTrap and Windows. See [[About]].
3. **Close other GokuTrap instances.** Duplicate instances are the cause of a surprising number of update and lock problems.

## Installation

### The installer will not start, or reports an invalid location

GokuTrap needs a folder it can **write to**, and it never requests elevation. A location such as `C:\Program Files\...` will fail for a standard user. Choose a folder under your user profile.

The installer performs a write test before accepting a location.

### "Not installed, launching the installer"

GokuTrap could not find its installation folder. Usually this means the folder was moved or deleted while the per-user uninstall registration remained. Either restore the folder or run the executable again to reinstall.

### The executable is locked and cannot be overwritten

Another GokuTrap instance, or Roblox, is holding the file. Close both and retry.

## Launching

### Roblox will not launch

| Check | Where |
| --- | --- |
| Channel and domain are sane | [[Deployment-and-Channel]] |
| Try a forced reinstall | [[Bootstrapper-Behaviour]] |
| Confirm you are on a published channel | A private or typo'd channel reports *"doesn't exist or is private"* |

### Roblox starts but ignores my configuration

1. **Allow GokuTrap to manage Fast Flags** must be on. See [[FastFlags]].
2. Roblox may be ignoring the flag because it is **not on the allowlist**. See [[Platform-Limits]].
3. FastFlags and [[Global-Basic-Settings]] are applied **at launch** — a client started before you saved will not have them.
4. **Set as Read-Only** in [[Global-Basic-Settings]] can prevent Roblox writing back your settings, and vice versa can cause Roblox to overwrite them.

### The bootstrapper window is unreadable

You may have selected a broken custom theme. Switch back to the **GokuTrap** style in [[Appearance]].

## Feature tools

### Saiyan Mode says no Player was found

> *"No accessible installed Roblox Player instance was found."*

The policy is only applied to processes verified as Roblox Player **and** verified to run from an installed location. An unusual install path, or a Player started some other way, will not match. Launch Roblox through GokuTrap and retry.

### Windows denied the scheduling change

> *"Windows denied or could not perform the action. No elevation was requested; Roblox can continue normally."*

GokuTrap never elevates. If your account or a security product blocks it, that is the end of it — do not run GokuTrap as administrator to work around it.

### Roblox scheduling was not restored after a crash

**Restart Roblox.** Forced termination means GokuTrap cannot restore what it captured. Roblox applies its own defaults on a fresh start. See [[Feature-Tools-Overview#On shutdown]].

### Sound preview is silent

> *"Audio preview could not be decoded."*

Windows has no codec for that format. Use **MP3** or **WAV**, which are supported everywhere. Note that the three Roblox character slots require MP3 regardless. See [[Sound-Packs]].

### A sound slot did not apply

GokuTrap reports how many slots failed and why — missing asset, permission, or a conflicting mod you own. Conflicting mods are **preserved, not overwritten**. Remove the conflict and save again.

Character slots only apply on the **next launch**.

### Account validation says the session is unavailable

The desktop client is not signed in, or its session expired. Use the **official sign-in handoff**, complete sign-in **in the Roblox desktop client**, then refresh. See [[Account-Profiles]].

> Signing in on the website may not authenticate the desktop client — they can hold different sessions.

Remember that validation status resets every time GokuTrap starts. That is deliberate.

### The Community Hub shows the bundled catalog after refreshing

Likely offline, rate-limited, or a 404. GokuTrap keeps the last valid catalog and tells you which one you have. See [[Community-Hub]].

### Region radar says there is no observed place

Discovery needs to know which place you want a server for. Join an experience with activity tracking enabled, then retry. See [[Integrations#Activity tracking]].

### Region radar finds nothing

Only the **first 100** public servers Roblox's API returns are checked, and there is a 30 second cooldown between searches. *"No matching public server with capacity was verified"* means exactly that — your current session was **not** changed.

### The crosshair overlay is invisible

| Cause | Fix |
| --- | --- |
| Feature off | Enable it and press **Save & apply overlay** |
| Roblox not foreground | The overlay hides unless its Player is the foreground window |
| Exclusive fullscreen | Switch to borderless or windowed. See [[Crosshair-Overlay]] |
| Antivirus blocked it | Some security software blocks topmost transparent windows |
| Hotkey does nothing | Invalid or conflicting hotkey — check the message in the tab |

### Updates cannot install

| Message | Fix |
| --- | --- |
| *"Another update operation is running."* | Wait for it to finish, or close other instances |
| Handoff failed | Close **all** GokuTrap instances and retry |
| *"Update check failed."* | Offline or rate-limited. The installation is untouched — retry later |
| Digest mismatch | The install was refused. Do not retry blindly; report it |

### Recovering from a bad update

Copy `<install>\GokuTrap.exe.rollback` over `GokuTrap.exe`. This is **manual** — GokuTrap is not a crash detector. See [[Application-Updates#Rollback]].

## Appearance

### Acrylic does nothing

Acrylic does not work on **Windows 11**. The option remains available but has no effect there.

### My language change did not take effect

A **relaunch is required**. See [[Localization]].

Some text may still be English — that is an untranslated string falling back, not a failure.

## Integrations

### Discord activity is not showing

* The **Discord desktop app** must be installed and **running** — the mobile app is not enough.
* Activity tracking must be enabled.
* See the "Not working?" link in the UI.

### Server details are unavailable

Requires activity tracking **and** the Discord desktop app running. GokuTrap states this rather than failing silently.

## Still stuck

Open an [issue](https://github.com/gokuthug1/GokuTrap/issues/new/choose) with:

* GokuTrap version and Windows version
* the relevant log excerpt from `<install>\Logs\`
* what you expected, and what happened instead

If the problem involves a feature tool, also say whether you were able to reproduce it with that tool **disabled** — that isolates the cause quickly.
