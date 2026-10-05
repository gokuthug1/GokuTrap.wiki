# Command Line and Handoff

## Arguments GokuTrap accepts

| Argument | Purpose |
| --- | --- |
| `-upgrade` | **Internal.** Signals a relaunched instance to take over an update. Set by the updater, not intended for manual use |
| `-ide "<path>"` | Registered for the Roblox Studio file association so opening a place file hands off to Studio |

GokuTrap does not publish a documented, user-facing command-line surface. There is no supported `--silent`, `--install` or `--config` flag.

> If you are scripting GokuTrap, use the **shortcut** and its properties rather than inventing arguments. Unknown arguments are not guaranteed to be rejected loudly, so relying on them is fragile.

## Handoffs between GokuTrap instances

### Single instance

GokuTrap guards against duplicate launches. If another instance already holds the log, the second instance detects it, writes a "possible duplicate launch detected" message and terminates rather than corrupting shared state.

### Update handoff

1. The running instance verifies a staged download and passes checks.
2. It starts a **new** GokuTrap process with `-upgrade`.
3. The new instance performs an **atomic** `File.Replace` of `GokuTrap.exe`, keeping the previous file as `GokuTrap.exe.rollback`.
4. Dispatcher-marshalled inter-process locks ensure the handoff is ordered correctly and are cleaned up **independently of progress state**, so a cancelled download cannot leave a stale lock.

If another GokuTrap instance has the executable open, the handoff fails cleanly and says so. See [[Application-Updates#Rollback]].

## Roblox Studio file association

During install, GokuTrap registers the Studio executable so that double-clicking a `.rbxl` place file launches Roblox Studio, passing the file path as `-ide "%1"`. This makes Studio behave like a normal registered application.

The registration is per-user, under `HKCU`.

## Launch modes and the version flag

The launch mode is passed in by whatever started GokuTrap:

| Mode | Result |
| --- | --- |
| `Unknown` | The bootstrapper decides. Only meaningful when a version flag is set |
| `Player` | Launch Roblox Player |
| `Studio` | Launch Roblox Studio |
| `StudioAuth` | Launch Studio for an authenticated session |

See [[Launch-Menu]].

## Exit codes

GokuTrap terminates with an error code for a small number of conditions — most visibly an install failure. These are internal signals, not a stable public API, and are not documented for external tooling.

## Environment

| Variable | Effect |
| --- | --- |
| None required | GokuTrap needs no environment variables to run |

The install folder is discovered through the per-user uninstall registration and the running executable's location — not through an environment variable. See [[File-Locations]].

## Related

* [[Application-Updates]] — the updater and rollback
* [[File-Locations]] — registry keys and folders
* [[Troubleshooting]] — "another instance is already running"
