## What this tab does

The Capstones tab lets you choose the achievement that should count as the game's completion marker. Unlocking a capstone achievement marks the game as completed.
The completed state applies library-wide: summaries, tags, and theme bindings all treat the game as completed.
A capstone unlock shows its own enhanced unlock notification in its own wave, with its own Capstone sound (shared with game completion, and replaceable under Settings > Notifications) and completion-colored glow, and it always bypasses the capture rarity filters.
It does not fire the standalone 100% completion notification, which appears only when every achievement in the game is unlocked.

## What the controls do

- **Current Capstone**: Shows the active capstone selection.
- **Search box**: Filters the achievement list.
- **Marker selector**: Sets the current capstone directly from the list.
- **Rarity and points columns**: Help you pick the right marker when a game has a large list.

## What persists across cache clears

- Manual capstone selection persists across cache clears because it is stored as a per-game override.

## How it interacts with settings

- Provider data affects which achievements are available to pick.
- PSN and RetroAchievements data can already imply a natural capstone, but this tab still lets you replace that choice.
- RetroAchievements can automatically assign capstones from win-condition achievements during refresh when that setting is enabled.

## Related docs

- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)
- [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The tab only works when the game already has cached achievements.
- If the provider data changes and removes the old marker, you may need to pick a new one.
