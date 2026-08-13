## What this tab does

The ShadPS4 tab enables ShadPS4 trophy scanning and takes one ShadPS4 root folder. From that root, the plugin detects both legacy and newer trophy layouts. The default is `%AppData%\shadPS4`.

## Options

- **Enable this platform**: Turns ShadPS4 trophy scanning on or off.
- **Root Folder**: Your ShadPS4 root path.
- **Browse**: Opens a folder picker for the root path.
- **Use Exophase for Metadata**: Keeps native achievement data but fills missing metadata from Exophase. This requires an Exophase sign-in.

The status card above the path shows whether the plugin can detect a supported trophy layout from that root.

## Common setup flow

1. Enable the platform.
2. Set the **Root Folder** to either:
	- your emulator install root (for portable layouts), or
	- your data root (for `%AppData%\\shadPS4` style layouts).
3. If your setup uses a nested `user` folder (for example `C:\Users\<name>\AppData\Local\shadps4\user\home`), either of these paths can be used:
	- `C:\Users\<name>\AppData\Local\shadps4`
	- `C:\Users\<name>\AppData\Local\shadps4\user`
4. Existing configurations that point directly to `user/game_data` still work.
5. Confirm the status card, then refresh the affected games.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- You do not need to choose between old and new folder types manually.
- The plugin supports both the old `user/game_data` format and the newer AppData-based trophy format from one root input.
- If the status card is red, fix the folder or layout first. Refreshing will not repair a bad path or missing trophy files.
- Games added through the EmuLibrary add-on can be refreshed while uninstalled: the plugin uses the game's EmuLibrary id to locate its source files, for example on the original drive or network share.
- A refresh that cannot locate a game's trophy data leaves previously fetched achievements in place instead of clearing them.
- Trophy names and descriptions follow the **Language** setting on the [General page](https://github.com/justin-delano/PlayniteAchievements/wiki/General), not ShadPS4's own console language. A game only has the languages its trophy pack shipped with; anything else falls back to the pack's default language. Changing the language takes effect on the next refresh of that game.
- Exophase metadata requires the [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) to be signed in.


