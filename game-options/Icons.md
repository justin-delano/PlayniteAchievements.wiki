## What This Tab Does

The Icons tab lets you set per-achievement unlocked and locked icon overrides for one game.
Use it when provider icons are missing, mismatched, or you want custom images for specific achievements.

## What The Controls Do

- **Achievement rows**: Show each cached achievement with its current name, description, and API name.
- **Unlocked and Locked previews**: Show live previews of how each icon variant will render.
- **Unlocked and Locked override fields**: Accept absolute `http://` or `https://` URLs, managed local files, and local images you drag in.
- **Browse (`...`)**: Opens a file picker for supported local image files.
- **Clear field button**: Clears the current unlocked or locked override value for that row.
- **Revert Changes**: Discards unsaved edits and restores the last saved override state.
- **Clear Overrides**: Blanks all override values in the current editing session.
- **Save**: Writes the current override set for this game.
- **Open Icons Folder**: Opens this game's managed icons folder under the plugin data path.

## What Persists Across Cache Clears

- Saved icon overrides persist as per-game custom data.
- Local file overrides are copied into plugin-managed storage, so they still work if the original source file moves.
- Unsaved edits do not persist.
- Clearing this game's custom data removes saved icon overrides.

## How It Interacts With Global Settings

- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) still control global icon behavior such as separate locked icons and cache strategy.
- Per-game icon overrides from this tab take precedence for the achievements you override.
- Export and import behavior follows the custom-data workflow on [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview): `.PA` is link-only and `.PA.ZIP` carries local image packages.

## Related Docs

- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)

## Gotchas

- This tab needs cached achievements for the current game; if none are cached, there are no rows to edit.
- Override values must be valid absolute `http://` or `https://` URLs, or valid managed local files.
- Selecting a local file copies it into plugin-managed storage immediately.
- **Clear Overrides** only stages removals until you click **Save**.
- **Open Icons Folder** requires a valid extension data path.
