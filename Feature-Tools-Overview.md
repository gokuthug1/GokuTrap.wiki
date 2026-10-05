# Feature Tools Overview

The **Saiyan & feature tools** page adds seven optional tools to GokuTrap. Sound packs are also reachable from **Mods → Sound packs**.

> **Every one of these tools is off by default.** Opening this page changes nothing. Until you enable a tool and press its apply button, your Roblox client is untouched.

## The seven tools

| Tool | Page | What it actually does |
| --- | --- | --- |
| Saiyan Mode | [[Saiyan-Mode]] | Sets process priority and optionally CPU affinity on verified Roblox Player processes |
| Sound packs | [[Sound-Packs]] | Replaces launcher cues and three Roblox character audio assets with files you supply |
| Accounts | [[Account-Profiles]] | Stores public Roblox profiles and can validate the desktop session's identity |
| Community Hub | [[Community-Hub]] | Applies curated rendering presets from a schema-validated catalog |
| Region radar | [[Region-Radar]] | Reports honest region status and offers manual server discovery |
| Overlay | [[Crosshair-Overlay]] | Draws a click-through crosshair window over Roblox |
| Updates | [[Application-Updates]] | Checks, verifies and installs GokuTrap releases |

## Rules that apply to all seven

### Opt-in

Nothing runs until you enable it. There is no automatic cleaner loop, no automatic working-set trimming, no background preset application, and no covert sign-in polling.

### Reversible

Every tool that changes something can put it back:

* [[Saiyan-Mode]] restores only the fields it changed.
* [[Sound-Packs]] tracks which assets it owns and restores originals.
* [[Community-Hub]] restores previous flag values, conflict-aware.
* [[Crosshair-Overlay]] is removed entirely when disabled.

### Honest state reporting

The tools report what they actually know. Where a value is unavailable — real latency, FPS, a verified city location — the UI says **unavailable / not measured** rather than showing a plausible-looking number. This is a deliberate design rule, not an unfinished feature. See [[Platform-Limits]].

### No credential leakage

Diagnostics, logs and error messages never include authentication cookies, tokens or account credentials. This is enforced by an automated check — see [[Verification-Harness]].

### No elevation

GokuTrap never requests administrator privileges. If Windows denies an action, the tool says so and leaves Roblox running normally rather than prompting for elevation.

## When changes take effect

| Tool | Timing |
| --- | --- |
| [[Saiyan-Mode]] | The existing Roblox Player watcher picks up changes within about **five seconds**. No second runtime is started |
| [[Crosshair-Overlay]] | Within about five seconds, and it hides automatically when its Player is absent, minimised, or not the foreground window |
| [[Sound-Packs]] | Launcher cues immediately; Roblox character assets apply on the **next launch** |
| [[Community-Hub]] | Written to the client settings — restart Roblox to use them |
| [[Account-Profiles]] | Immediately in the UI |
| [[Region-Radar]] | On demand, when you press the button |
| [[Application-Updates]] | On demand, or on the configured automatic cadence |

## Saving

Feature tools save through their own buttons — **Save & apply policy**, **Save & apply overlay**, **Save enabled slots**, **Save check options** and similar — because each changes live state.

The settings window's footer **Save** button is for ordinary launcher settings. You do **not** need to press it to keep a feature-tool change. See [[Settings-Overview]].

## Multiple Roblox instances

* [[Saiyan-Mode]] applies its policy to **every** verified running Player instance.
* The [[Crosshair-Overlay]] follows **one** window.
* Activity context for [[Region-Radar]] and [[Integrations]] comes from the single watched instance.

## On shutdown

Normal shutdown restores captured policies and removes the overlay. **Forced termination cannot guarantee restoration** — if GokuTrap is killed or crashes while managing Roblox, restart Roblox to return to its own defaults.

## Safety and fair play

These tools are for your own client and your own account. Several are likely to breach Roblox's Terms of Service or an experience's own rules — in particular the [[Crosshair-Overlay]]. Use them only where permitted. GokuTrap is not affiliated with Roblox Corporation.
