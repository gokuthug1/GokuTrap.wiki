# Roblox crashes or does not launch

Work down this list. Most cases are a wrong configuration rather than a genuine fault.

## 1. Turn off your customisations first

This isolates the cause faster than anything else.

1. **Allow GokuTrap to manage Fast Flags** → off.
2. Clear the `Modifications` folder.
3. Disable any feature tools you enabled in [[Feature-Tools-Overview]].

If it launches now, re-enable one at a time.

## 2. Force a clean reinstall

**Bootstrapper → Force Roblox reinstallation**, then launch. Roblox is installed fresh, which resolves a corrupted version package.

This costs a full re-download but fixes most genuine corruption.

## 3. Check the channel

Under **Deployment**, confirm you are on a channel that exists and is public. A private or mistyped channel reports *"The specified channel either doesn't exist or is private."*

If you have pinned a **version hash**, clear it — you will not receive channel updates while it is set.

## 4. Check the Roblox domain

Under **Deployment**, a modified **Roblox domain** sends Roblox traffic somewhere unexpected. Unless you know why you changed it, restore `roblox.com`.

## 5. Free disk space

Background updates need at least **3 GB** free. If space is tight, turn **Background updates** off.

## 6. Not enough space / WebView2

| Bootstrapper status | Meaning |
| --- | --- |
| **Not enough space** | Clear disk space, then retry |
| **Installing WebView2** | Roblox Studio needs the WebView2 runtime; let it finish |
| **Waiting for other instances** | Another GokuTrap instance holds the update lock — close it |

## 7. Another GokuTrap instance is running

GokuTrap detects duplicate launches and stops the second one rather than corrupting shared state. If launches seem to be ignored, close every GokuTrap window and check the system tray.

## 8. Logs

Almost everything above is explained more precisely in the logs. See [[File-Locations]] for where they are.

Read the log before reporting — it usually names the failing stage directly.

## 9. Legacy styles need extra components

If you are using the 2008, 2011 or Vista bootstrapper styles and see **WMF not found**, those designs depend on Windows Media Foundation components that are not present on every system. Switch to the **GokuTrap** style in [[Bootstrapper-Styles]].

## 10. Roblox's own status

Roblox outages and incidents are external to GokuTrap. A connectivity dialog means GokuTrap could not reach Roblox — check Roblox's status before changing anything locally.

## Still stuck

Open an [issue](https://github.com/gokuthug1/GokuTrap/issues/new/choose) with:

* GokuTrap version and Windows version
* the bootstrapper status text you saw
* the relevant log excerpt
* whether it reproduces with all customisations disabled

## Related

* [[Troubleshooting]] — broader troubleshooting
* [[Deployment-and-Channel]] — channel, hash and domain
* [[Mods]] — client modifications
