## What This Tab Does

The Overview tab is the status page for one game. It shows the active provider, library source, last update time, completion state, capstone state, manual tracking state, exclusions, provider overrides, and custom-data tools.

## What The Controls Do

- **Provider and Library Source**: Show where the current achievement data came from.
- **Last Updated (Local)**: Shows the most recent local update time for cached data.
- **Source page**: Opens the provider source page when one is available.
- **Clear cached game data**: Removes this game's cached achievement data so the next refresh rebuilds it.
- **Refresh**: Refreshes just this game.
- **View Achievements**: Opens the View Achievements window for the game.
- **Completion**: Shows completion summary and completion percent.
- **Current Capstone**: Shows the current capstone marker for the game.
- **Manual Tracking**: Shows whether the game has a manual link.
- **Playnite Game ID**: Shows the current Playnite game ID.
- **Exclusion status**: Shows whether the game is excluded from bulk refreshes or summaries.
- **Provider Override status**: Shows the current provider override state.
- **Custom Data**: Exports this game's stored custom data as `.PA` or `.PA.ZIP`, imports `.PA` or `.PA.ZIP` data, or clears the game's stored custom data.

## What Persists Across Cache Clears

- The tab itself is mostly a status surface.
- Per-game custom data persists across cache clears. That includes manual links, capstones, category changes, filters, notes, custom order, icon overrides, provider overrides, and locked-icon overrides.

## Custom Data Files

- `.PA` export is link-only. It stores references and text custom data but omits local image files.
- `.PA.ZIP` export includes the custom data plus local image packages for icon overrides and category art.
- Import applies the file to the current game.
- Category art from `.PA.ZIP` files exported before the single Category Art slot existed is not imported; re-set it in [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).
- Bulk-refresh exclusions and summary exclusions are never exported and are never changed by import.

## Related Docs

- [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking)
- [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)
- [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)
- [Filters](https://github.com/justin-delano/PlayniteAchievements/wiki/Filters)
- [Notes](https://github.com/justin-delano/PlayniteAchievements/wiki/Notes)
- [Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)

## Gotchas

- **Clear cached game data** targets cached achievement data for this game, not your whole plugin state.
- **Clear Custom Data** removes stored per-game custom data, but it does not wipe cached achievement data.
- If a game has never been refreshed, some status rows will stay sparse until cache exists.
