# Information on Roblox app localisation

There are **two different languages** in play, and confusing them causes most of the confusion here.

| Which | What it controls | Where you change it |
| --- | --- | --- |
| **GokuTrap's interface language** | GokuTrap's own windows | [[Appearance]] → Language |
| **Roblox client language** | The language inside Roblox | [[Bootstrapper-Behaviour]] → *Allow use of unsupported Roblox languages*, or in Roblox itself |

They are independent. Changing one does not change the other.

## Changing GokuTrap's interface language

**Appearance → Language**, then relaunch. A restart is required for the change to take effect.

There are 35 locales. If a string has not been translated into your chosen language, GokuTrap shows the **English** text rather than a resource key or an empty control.

> Some text may still appear in English after you switch. That is an untranslated string falling back, not a failure. See [[Localization]].

## Roblox's own language restrictions

Roblox's **website** only offers a subset of the languages its client supports. This means some languages are visible on the site but not selectable in the app.

**Allow use of unsupported Roblox languages**, under **Bootstrapper**, passes those languages through.

> This only applies to games launched from the Roblox website.

## Why does my language keep resetting?

* Roblox itself may reset the client language when the account setting disagrees with it.
* Some experiences force a language.
* **Force Roblox reinstallation** rewrites the client configuration, which resets it — expect to re-select afterwards.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| GokuTrap is partly English | An untranslated string — expected, and it falls back correctly |
| GokuTrap language did not change | You did not relaunch |
| A language is missing from the Roblox language list | Unsupported by the website — enable *Allow use of unsupported Roblox languages* |
| Roblox keeps reverting | Roblox's own account setting, or an experience forcing it |

## Related

* [[Localization]] — how GokuTrap's translations work
* [[Appearance]] — the language setting
* [[Bootstrapper-Behaviour]] — Roblox language passthrough
