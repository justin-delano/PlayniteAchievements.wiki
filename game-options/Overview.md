## What this tab does

The Overview tab is the status page for one game. It shows the active provider, library source, last update time, completion state, capstone state, manual tracking state, exclusions, provider overrides, and Custom Data tools.

## What the controls do

- **Provider and Library Source**: Show where the current achievement data came from.
- **Last Updated (Local)**: Shows the most recent local update time for cached data.
- **Source page**: Opens the provider source page when one is available.
- **Clear cached game data**: Removes this game's cached achievement data so the next refresh rebuilds it.
- **Refresh**: Refreshes just this game.
- **View Achievements**: Opens the View Achievements window for the game.
- **Completion**: Shows completion summary and completion percent.
- **Current Capstone**: Names one capstone — the first the game's achievement list holds — or reads `None` when the game has none. A game can hold one capstone per category, so this row shows only one of them, and it is the only place that names the active capstone outright; the full set is visible in the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab's Capstone column.
- **Manual Tracking**: Shows whether the game has a manual link.
- **Playnite Game ID**: Shows the current Playnite game ID.
- **Exclusion status**: Shows whether the game is excluded from bulk refreshes or summaries.
- **Provider Override status**: Shows the current provider override state.
- **Custom Data**: Exports this game's stored custom data as a `.pa` file, imports a `.pa` file, or clears the game's stored custom data.

## What persists across cache clears

- The tab itself is mostly a status page.
- Per-game custom data persists across cache clears. That includes manual links, the achievement edits made on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab (names, descriptions, icon overrides, custom order, categories, filters, goals, capstones, notes, and authored achievements), category changes, provider overrides, and locked-icon overrides.

## Custom Data files

- A `.pa` file is a zip package bundling the game's custom data with its local image files — icon overrides, category art, and per-game notification images — so images always travel with the export.
- The per-game notification images cover all eleven image slots: the background, the five notification badge images, and the five screenshot-frame badge images. Packages exported before per-surface notification styling do not contain the frame badge images, so those slots stay empty after import.
- Import applies the file to the current game; legacy exports named `.pa.zip` still import.
- A custom-achievements `.pa` exported from the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) can be imported here too; it merges its achievements by ID instead of replacing the game's custom data.
- Category art from packages exported before the single Category Art slot existed is not imported; re-set it in [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).
- Bulk-refresh exclusions and summary exclusions are never exported and are never changed by import.

## Related docs

- [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor)
- [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking)
- [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)
- [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)

## Gotchas

- **Current Capstone** follows an edit made elsewhere in the window by naming the achievement just nominated, or `None` when one was removed. On a game with several capstones, removing one leaves the row reading `None` until the Overview tab reloads and picks up a remaining capstone.
- **Clear cached game data** targets cached achievement data for this game, not your whole plugin state.
- **Clear Custom Data** removes stored per-game custom data, but it does not wipe cached achievement data.
- If a game has never been refreshed, some status rows will stay sparse until cache exists.
