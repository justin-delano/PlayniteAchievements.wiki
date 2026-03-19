## What This Tab Does

The Overview tab is the status page for one game. It is the fastest way to see which provider is in charge, when the game last updated, what the current completion state looks like, and whether manual tracking or capstone data is in play.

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
- **RetroAchievements override status**: Shows the current RetroAchievements override state when the game is RA-capable.

## What Persists Across Cache Clears

- The tab itself is mostly a status surface.
- The data it shows can still reflect persisted choices such as capstones, manual links, exclusions, summary exclusions, and RetroAchievements overrides after cache data is rebuilt.

## How It Interacts With Global Settings

- Provider setup determines whether a refresh from this tab can succeed.
- Display settings affect how the follow-up achievement views render after you open them.
- Manual provider, Exophase provider, and RetroAchievements settings change which status fields appear here.

## Related Docs

- [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/game-options/Manual-Tracking)
- [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/game-options/Capstones)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/game-options/Overrides)
- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/settings/General)

## Gotchas

- **Clear** targets cached data for this game, not your whole plugin state.
- If a game has never been refreshed, some status rows will stay sparse until cache exists.





