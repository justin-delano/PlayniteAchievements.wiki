## What This Tab Does

The Overview tab is the status page for one game. It is the fastest way to see which provider is in charge, when the game last updated, what the current completion state looks like, whether manual tracking or capstone data is in play, and now where the game's portable custom-data tools live.

## What The Controls Do

- **Provider and Library Source chips**: Show where the current achievement data came from.
- **Last updated**: Shows the most recent local update time for the cached data.
- **Clear**: Removes this game's cached achievement data so the next refresh rebuilds it.
- **Refresh**: Refreshes just this game.
- **View Achievements**: Opens the achievement view for the game.
- **Completion card**: Shows completion summary and completion percent.
- **Current Capstone**: Shows the current capstone marker for the game.
- **Manual Tracking**: Shows whether the game has a manual link.
- **Game ID**: Shows the Playnite game ID.
- **Exclusion status**: Shows whether the game is excluded from tracking.
- **RetroAchievements override status**: Shows the current RetroAchievements override state when the game exposes RA override support.
- **Custom Data card**: Exports this game's stored custom data as `.PA` or `.PA.ZIP`, imports `.PA` or `.PA.ZIP` data back into the current game, or clears the game's stored custom data.

## What Persists Across Cache Clears

- The tab itself is mostly a status surface.
- The data it shows can still reflect persisted choices such as capstones, manual links, exclusions, summary exclusions, provider overrides, custom icon overrides, and imported custom data after cache data is rebuilt.

## How It Interacts With Global Settings

- Provider setup determines whether a refresh from this tab can succeed.
- Display settings affect how the follow-up achievement views render after you open them.
- Manual provider, Exophase provider, and RetroAchievements settings change which status fields or follow-up workflows matter here.

## Related Docs

- [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking)
- [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons)
- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)

## Gotchas

- **Clear** targets cached data for this game, not your whole plugin state.
- **Clear Custom Data** is different. It removes stored per-game custom data such as manual links, capstones, order/category changes, overrides, and other Playnite Achievements custom state, but it does not wipe cached achievement data.
- `.PA` export is link-only. Use `.PA.ZIP` if you want portable image packages too.
- Bulk-refresh exclusions and summary exclusions are not exported and are not changed by custom-data import.
- If a game has never been refreshed, some status rows will stay sparse until cache exists.






