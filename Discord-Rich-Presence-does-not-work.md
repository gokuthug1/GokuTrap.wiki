# Discord Rich Presence does not work

A checklist, ordered by how often each cause turns out to be the problem.

## 1. Is the Discord **desktop** app running?

This is the most common cause by a wide margin.

Rich Presence uses a local connection between GokuTrap and Discord. The **mobile app cannot work** — there is no desktop client for it to talk to.

* Open the Discord desktop application and leave it running.
* Check the taskbar or system tray; it is easy to have closed.

## 2. Is Rich Presence enabled in GokuTrap?

Under **Integrations**:

* **Use Discord Rich Presence** — master switch, on by default
* **Show game activity** — the game appears on your profile

## 3. Does Discord itself have it disabled?

Discord can disable applications at the account level.

1. Open Discord → **User Settings** → **Activities** (or *Registered Games*).
2. Make sure GokuTrap is listed and switched on.
3. Check that *Activity Privacy* does not hide it from others.

If GokuTrap is not listed there at all, Discord has not seen it connect yet — leave both running for a few seconds and reopen the page.

## 4. Is activity tracking on?

Under **Integrations**, **Enable activity tracking** must be on. Without it GokuTrap does not know what you are playing, so there is nothing to display.

See [[What-is-activity-tracking]].

## 5. Are you actually in a game?

Rich Presence reflects a **joined game**. While you are on the Roblox website or in the app but not in an experience, there may be nothing meaningful to show.

## 6. Are the buttons or status hidden?

* **Hide RPC buttons** is on by default, so the join buttons are not shown. Turn it off if you want them.
* **Discord status display** changes how the status reads; it does not stop it working.

## 7. Server details specifically

**Query server details** needs all three:

* Activity tracking enabled
* **Discord desktop app** installed **and running**
* You are in a game

GokuTrap states these requirements in the UI rather than failing silently.

## Still not working

1. Close both GokuTrap and Discord fully, then reopen Discord first, then GokuTrap.
2. Check [[File-Locations]] for the log folder and look for `RichPresence` entries — they name the specific failure.
3. Try **Show game activity** off and on again to force a reconnect.

## Related

* [[Integrations]] — the settings involved
* [[What-is-activity-tracking]] — what it records and why
* [[Troubleshooting]] — general help
