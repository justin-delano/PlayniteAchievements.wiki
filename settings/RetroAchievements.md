## What This Tab Does

The RetroAchievements tab handles account credentials, rarity and points display preferences, and the scanning or matching rules used when the plugin tries to claim ROM-based and disc-based games.

## Options

- **Enable this platform**: Turns RetroAchievements scanning on or off.
- **Username**: Your RetroAchievements account name.
- **Web API Key**: The API key from your RetroAchievements control panel.
- **Rarity stats**: Each *unlocked* achievement always reports the rarity that matches how you earned it: an achievement earned in hardcore uses the hardcore rarity, and one earned in softcore uses the casual rarity. This setting only controls which rarity is shown for *locked* achievements. Both rarities use the total number of distinct players as the denominator (Casual = all unlockers / total players, Hardcore = hardcore unlockers / total players). Changing it requires a refresh to update cached values.
- **Points Display**: Chooses between standard points and TrueRatio-style scaled points.
- **Enable archive scanning**: Lets the matcher inspect supported archive formats during RetroAchievements lookup.
- **Enable disc hashing**: Enables disc-based hashing paths for platforms that need them.
- **Enable fuzzy name matching**: Makes title fallback more forgiving when RetroAchievements has to match by game name instead of a clean local hash or platform match.
- **Fetch RetroAchievements subsets**: Pulls subset achievement sets alongside the base set and merges them into the same game entry with distinct categories. Each subset category automatically receives the subset's official RetroAchievements game icon as its default category art. The base game category receives the base set's official RetroAchievements icon the same way for every scanned game, regardless of this setting. Per-game Category Art set in Manage Achievements wins over these defaults.
- **Automatically assign capstone from win condition**: When enabled, RetroAchievements achievements marked as win conditions are auto-flagged as capstones during refresh. Manual capstones set in Manage Achievements still take precedence.
- **File Scan Cache Max Age (days)**: Controls how long the cached file scan cache (hash index) can live before the plugin refreshes it.
- **Rebuild File Scan Cache**: Its button deletes the current file scan cache files so the next refresh rebuilds them cleanly.

## Common Setup Flow

1. Enable the platform.
2. Enter your username and Web API key.
3. Pick the rarity-stat mode and points mode you want to see in the UI.
4. Leave archive scanning, disc hashing, and fuzzy name matching on unless you are troubleshooting a specific claim problem.
5. Turn subset scanning off only if you do not want subset data merged into the game.

## Related Docs

- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Changing rarity mode or points mode changes how RetroAchievements data is presented, but cached games still need a refresh to reflect the new choice everywhere.
- Changing automatic capstone assignment also requires a refresh before existing cached RetroAchievements games reflect the new behavior.
- Fuzzy name matching only helps when the plugin falls back to title-based matching. It is not a replacement for a good ROM/disc match.
- Rebuilding the file scan cache is usually a good first step when matching looks stale or obviously wrong.
- If one game still will not match correctly, use the per-game RetroAchievements Game ID override from [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
