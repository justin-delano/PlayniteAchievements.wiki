## What This Tab Does

The ShadPS4 tab enables ShadPS4 trophy scanning, lets you point the plugin at the older `user/game_data` layout, and verifies whether either supported trophy layout is available.

## Options

- **Enable provider**: Turns ShadPS4 trophy scanning on or off.
- **Game Data Folder**: Stores the path to the older `user/game_data` folder layout.
- **Browse**: Opens a folder picker for the old-format game-data folder.
- **Status card**: Shows whether the plugin can use either the old `user/game_data` layout or the newer `%AppData%\\shadPS4` trophy layout.

## Common Setup Flow

1. Enable the provider.
2. If you use the older or portable ShadPS4 layout, point the tab at `user/game_data`.
3. If you use the newer AppData layout, you can often leave the manual path empty as long as the normal `%AppData%\\shadPS4` trophy folders exist.
4. Verify the status card, then refresh the affected games.

## Related Docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- This tab wants the old data folder, not the emulator executable.
- The plugin now supports both the old `user/game_data` format and the newer AppData-based trophy format.
- If the status card is red, fix the folder/layout first. Refreshing will not repair a bad path or missing trophy files.






