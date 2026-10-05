# Crosshair Overlay

An **external** crosshair window drawn on top of Roblox.

> **Disabled by default.**
>
> **Use only where the game and platform permit overlays.** An external crosshair is likely to breach Roblox's Terms of Service or an experience's rules. Use at your own risk, on content you are permitted to play.

## What it is not

GokuTrap's overlay deliberately does **not**:

* inject into the Roblox client,
* hook graphics APIs,
* read game memory,
* detect or aim at anything,
* automate input,
* or provide any aiming assistance.

It is a second, ordinary Windows window positioned over your screen.

## Options

| Setting | Range | Notes |
| --- | --- | --- |
| **Enable external overlay** | on/off | Off by default |
| **Crosshair style** | Cross, Dot, Circle | Static shapes |
| **Color** | `#RRGGBB` or `#AARRGGBB` | Hexadecimal only. Invalid input is rejected with a specific message |
| **Size** | 6–96 DIPs | Clamped automatically |
| **Opacity** | 0.1–1.0 | Clamped automatically |
| **Horizontal crosshair offset** | ±2000 DIPs | Clamped automatically |
| **Vertical crosshair offset** | ±2000 DIPs | Clamped automatically |
| **Toggle hotkey** | e.g. `Ctrl+Shift+X` | Blank disables |
| **Show truthful telemetry-unavailable notice** | on/off | See below |

## How the window behaves

| Property | Behaviour |
| --- | --- |
| Click-through | Yes — `WS_EX_TRANSPARENT` |
| Focus | Never activated — `WS_EX_NOACTIVATE` |
| Z-order | Topmost |
| Positioning | Set with native `SetWindowPos` in real screen coordinates |

Because it never activates, clicking "through" it reaches Roblox normally.

**It hides automatically** when its Roblox Player is absent, minimised, or **not the foreground window**. You will not see a floating crosshair over your desktop when Roblox is in the background.

## The toggle hotkey

A valid hotkey requires **at least one modifier plus a non-modifier key** — `Ctrl+Shift+X` is valid.

Rejected as invalid:

| Input | Why |
| --- | --- |
| `Ctrl+Shift` alone | Modifiers only — not a usable trigger |
| `X` alone | Gameplay single-key shortcuts are rejected so the overlay cannot fire during play |
| Anything else malformed | Reported as invalid |

If the hotkey is disabled, invalid, or already in use, the overlay reports:

> *"Overlay configured, but toggle hotkey is disabled, invalid or already in use."*

**Hide & disable now** removes the overlay immediately and turns the feature off.

## FPS and frametime

> **FPS/frametime unavailable: no integrated non-invasive telemetry source.**

GokuTrap has no bundled non-invasive frame-time capture (no PresentMon or ETW consumer), so it does not display a frame rate. The **Show truthful telemetry-unavailable notice** option displays that statement instead of a fabricated or invented number.

It would be easy to show a plausible FPS figure. It would also be a lie. See [[Platform-Limits]].

## Exclusive fullscreen

The overlay is **not guaranteed to appear over exclusive fullscreen**. In exclusive fullscreen, the graphics device takes exclusive control of the display and topmost windows are typically not composited.

If the overlay vanishes in a game, switch to **borderless** or **windowed** mode. Roblox enables Direct3D exclusive fullscreen via Alt+Enter by default — see [[FastFlags]].

## Disabling

**Hide & disable now** destroys the window at once. Turning the feature off in settings and pressing **Save & apply overlay** also removes it.

## Troubleshooting the overlay

| Symptom | Likely cause |
| --- | --- |
| Not visible at all | The feature is off, or its Player is not the foreground window |
| Not visible in a game | Exclusive fullscreen. Use borderless or windowed |
| Off-centre | Adjust the horizontal and vertical offsets |
| Hotkey does nothing | Invalid hotkey, or it conflicts with another app — see the message above |
| Blocked by antivirus | Some security software blocks topmost transparent windows. Allow GokuTrap if you trust your own installation |

Changes are picked up by the existing Roblox Player watcher within about **five seconds**. See [[Feature-Tools-Overview#When changes take effect]].
