## What This Tab Does

The ShadPS4 tab enables ShadPS4 trophy scanning and lets you provide one ShadPS4 root folder. From that root, the plugin automatically discovers both legacy and newer trophy layouts.

## Options

- **Enable this platform**: Turns ShadPS4 trophy scanning on or off.
- **Use Exophase for Metadata**: Keeps native achievement data but uses Exophase to fill missing metadata. This requires Exophase authentication.
- **Root Folder**: Stores your ShadPS4 root path.
- **Browse**: Opens a folder picker for the root path.
- **Status card**: Shows whether the plugin can discover a supported trophy layout from that root.

## Common Setup Flow

1. Enable the provider.
2. Set the **Root Folder** to either:
	- your emulator install root (for portable layouts), or
	- your data root (for `%AppData%\\shadPS4` style layouts).
3. If your setup uses a nested `user` folder (for example `C:\Users\<name>\AppData\Local\shadps4\user\home`), either of these paths can be used:
	- `C:\Users\<name>\AppData\Local\shadps4`
	- `C:\Users\<name>\AppData\Local\shadps4\user`
4. Existing configurations that point directly to `user/game_data` still work.
5. Verify the status card, then refresh the affected games.

## Related Docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- You do not need to choose between old and new folder types manually.
- The plugin supports both the old `user/game_data` format and the newer AppData-based trophy format from one root input.
- If the status card is red, fix the folder/layout first. Refreshing will not repair a bad path or missing trophy files.
- Games added through the EmuLibrary add-on can be refreshed while uninstalled: the plugin decodes the game's EmuLibrary id to locate its source files (for example on the original drive or network share).
- A refresh that cannot locate a game's trophy data leaves previously fetched achievements in place instead of clearing them.
- Exophase metadata requires [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) to be authenticated.






