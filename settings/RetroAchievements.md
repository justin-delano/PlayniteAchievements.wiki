## What This Tab Does

The RetroAchievements tab handles account credentials, rarity and points display preferences, and the hashing options used to match ROMs and disc-based games.

## Options

- **Enable provider**: Turns RetroAchievements scanning on or off.
- **Username**: Your RetroAchievements account name.
- **Web API Key**: The API key from your RetroAchievements control panel.
- **Rarity stats**: Chooses which RetroAchievements rarity data to use: Casual, Hardcore, or Combined.
- **Points Display**: Chooses between standard points and TrueRatio-style scaled points.
- **Enable archive scanning**: Lets the matcher inspect supported archive formats during RetroAchievements lookup.
- **Enable disc hashing**: Enables disc-based hashing paths for platforms that need them.
- **Hash index max age (days)**: Controls how long the cached hash index can live before the plugin refreshes it.
- **Rebuild Now**: Deletes the current hash index files so the next refresh rebuilds them cleanly.

## Common Setup Flow

1. Enable the provider.
2. Enter your username and Web API key.
3. Pick the rarity-stat mode and points mode you want to see in the UI.
4. Leave archive scanning and disc hashing on unless you are troubleshooting a specific match issue.

## Related Docs

- [Game Options overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/game-options/Overrides)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Troubleshooting)

## Gotchas

- Changing rarity mode or points mode changes how RetroAchievements data is presented, but cached games still need a refresh to reflect the new choice everywhere.
- Rebuilding the hash index is usually a good first step when matching looks stale or obviously wrong.





