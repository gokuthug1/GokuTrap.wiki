# Integrations

The Integrations page configures functionality that runs alongside Roblox.

## Activity tracking

| Setting | Default | Description |
| --- | --- | --- |
| **Enable activity tracking** | On | Lets GokuTrap detect which Roblox game you are playing |

Some features require this. If you turn it off, [[Region-Radar]] and server details have no place context and will report that they are unavailable rather than guessing.

## Discord Rich Presence

| Setting | Default | Description |
| --- | --- | --- |
| **Use Discord Rich Presence** | On | Shows your current Roblox activity on your Discord profile |
| **Discord status display** | — | How the status is presented: by **Name** or similar display modes |
| **Show game activity** | On | The Roblox game you are playing appears on your profile |
| **Allow activity joining** | On | Lets anybody join the game you are in from your Discord profile |
| **Show Roblox account** | Off | Shows the Roblox account you are playing with |

> **Requirement**
> Rich Presence needs the **Discord desktop application installed and running**. The mobile app is not sufficient.

The Discord **buttons** (join, deep link) are hidden by default; you can enable them in settings.

## Query server details

When in game, shows where your server is located, using [rovalra.com](https://rovalra.com), together with additional server information.

> **Requires** activity tracking to be enabled **and** the Discord desktop app installed and running. GokuTrap states this in the UI rather than failing silently.

## Roblox app settings

| Setting | Description |
| --- | --- |
| **Roblox app theme** | Light or dark theme inside the Roblox desktop app |
| **Don't exit to desktop app** | Roblox fully closes when you leave a game instead of returning to the app. **This breaks some things** — enable only if you want it |
| **Let Roblox run in the background** | Roblox starts with Windows and stays in the notification area after you close it |
| **Enable Borderless Fullscreen for Vulkan** | Uses a borderless-fullscreen workaround while the Vulkan renderer is active |

## Window manipulation

| Setting | Description |
| --- | --- |
| **Enable window manipulation** | Allows GokuTrap to access Roblox's window handle, enabling further customisation |

Several other options are gated behind this. If an option tells you it *"requires window manipulation"*, enable it first.

## Custom integrations

Launch other programs alongside Roblox.

1. **New Integration** — give it a **Name** and choose an **Application Location** (browse for the executable).
2. Optionally set **Launch Arguments**. The placeholder shows *"Roblox is running!"*.
3. **Auto close when Roblox closes** — automatically terminate the integration when Roblox exits.

**Delete** removes an integration. With none selected, the page says *"No integration selected, please select or add a new one"*.

> Custom integrations launch arbitrary programs you configure. GokuTrap runs them with the arguments you supply — do not point this at something you do not trust.

## Related

* [[Region-Radar]] — the other feature that depends on activity context
* [[Security-and-Privacy]] — what Discord integration sends
* [[Platform-Limits]] — why some server information is unavailable
