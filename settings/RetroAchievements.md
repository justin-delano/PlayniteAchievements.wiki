## What this tab does

The RetroAchievements tab handles your account credentials, rarity and points display preferences, and the scanning rules used when the plugin matches your local ROM-based and disc-based games to RetroAchievements.

## Options

- **Enable this platform**: Turns RetroAchievements scanning on or off.
- **Username**: Your RetroAchievements account name.
- **Web API Key**: The API key from your RetroAchievements control panel.
- **Rarity stats**: Each *unlocked* achievement always reports the rarity that matches how you earned it: an achievement earned in hardcore uses the hardcore rarity, and one earned in softcore uses the casual rarity. This setting only controls which rarity is shown for *locked* achievements. Both rarities use the total number of distinct players as the denominator (Casual = all unlockers / total players, Hardcore = hardcore unlockers / total players). Changing it takes effect after a refresh.
- **Points Display**: Chooses between Standard Points and TrueRatio (Scaled), which weights points by achievement rarity so harder achievements count for more.
- **Enable archive scanning**: Lets the plugin look inside supported archive formats (.zip/.7z/.rar/.rvz/.cso/.ciso) when matching a game.
- **Enable disc hashing**: Lets the plugin hash disc-based games for consoles that need them.
- **Enable fuzzy name matching**: Makes name-based matching more forgiving when the plugin falls back to matching by game name instead of a file hash.
- **Fetch RetroAchievements subsets**: Pulls subset achievement sets alongside the base set and merges them into the same game with distinct categories. Subset achievements are flagged with the canonical `Subset` category type, while base-set achievements are left unchanged. Each subset category receives the subset's official RetroAchievements game icon as its default category art. The base game category receives the base set's official RetroAchievements icon the same way for every scanned game, regardless of this setting. Per-game Category Art set in Manage Achievements wins over these defaults.
- **Automatically assign capstone from win condition**: When enabled, RetroAchievements achievements marked as win conditions are flagged as capstones during refresh. Manual capstones set in Manage Achievements still take precedence.
- **File Scan Cache Max Age (days)**: How long the file scan cache can live before the plugin rebuilds it.
- **Rebuild File Scan Cache**: The **Rebuild Now** button deletes the current file scan cache so the next refresh rebuilds it.

## Common setup flow

1. Enable the platform.
2. Enter your username and Web API key.
3. Pick the rarity-stat mode and points mode you want to see.
4. Leave archive scanning, disc hashing, and fuzzy name matching on unless you are troubleshooting a specific matching problem.
5. Turn subset scanning off only if you do not want subset data merged into the game.

## Related docs

- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Changing rarity mode or points mode changes how RetroAchievements data is shown, but cached games still need a refresh to reflect the new choice everywhere.
- Changing automatic capstone assignment also requires a refresh before existing cached RetroAchievements games reflect the new behavior.
- Fuzzy name matching only helps when the plugin falls back to name-based matching. It is not a replacement for a good ROM or disc match.
- Rebuilding the file scan cache is a good first step when matching looks stale or wrong.
- If one game still will not match correctly, use the per-game RetroAchievements Game ID override from [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
