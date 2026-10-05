# Using Roblox icons for your shortcuts

GokuTrap bundles GokuTrap's set of Roblox icons. This page explains how to use them on your own Windows shortcuts.

## Extracting the icons

1. Open **Settings → Shortcuts**.
2. Press **Extract Roblox icons to folder**.
3. Choose a destination folder.

The icons are written out so you can use them anywhere Windows lets you choose an icon — desktop shortcuts, Start Menu entries, or a shortcut's Properties dialog.

## Applying one to a shortcut

1. Right-click the shortcut → **Properties**.
2. Open the **Shortcut** tab.
3. Under *Change Icon*, click **Change…**
4. Browse to the folder you extracted to and pick the icon.
5. Save.

## Using one inside GokuTrap

The same icons are available inside GokuTrap, under **Appearance**:

* **Bootstrapper Icon** — the icon on the bootstrapper window and taskbar
* **Roblox icon** — the icon Roblox itself shows on the taskbar

Choose from the built-in list, or supply your own `.ico`.

### Custom icons

A custom icon must be a **genuine multi-size `.ico`** containing sizes **16 px to 128 px**. A single-image file renamed to `.ico` will not work.

Steps:

1. Select **Custom** as the icon.
2. Set **Custom Icon** to your file.

The bundled icon packs use the same sizes — 16, 24, 32, 48, 64 and 128. If you generate your own, `Scripts/GenerateAssets.py` in the repository produces matching multi-size packs.

## Available icons

| Icon | Source |
| --- | --- |
| GokuTrap | GokuTrap's signature icon |
| GokuTrap (Alt) | Alternate GokuTrap icon |
| 2008, 2011, Early 2015, Late 2015, 2017, 2019, 2022 | Historical Roblox icons |

## Notes

* Extracted icons are provided for **personal use**. Do not redistribute them commercially.
* If an icon looks blurry, it is being drawn from a size that does not match the display. See [[Appearance]] for the multi-size handling.
* Icon changes take effect on the next launch for the bootstrapper window.

## Related

* [[Desktop-Shortcuts]] — creating shortcuts
* [[Appearance]] — icons, titles and theme
* [[Bootstrapper-Styles]] — changing the bootstrapper's appearance
