## What This Tab Does

The Overrides tab is where you fix cases that do not belong in a global setting. It handles per-game exclusions, summary exclusions, RetroAchievements ID overrides, and Exophase routing choices.

## What The Controls Do

- **Exclude from tracking**: Removes the game from tracking and lets you include it again later.
- **Exclude from summaries**: Keeps the game out of sidebar and all-games summary data without removing per-game tracking entirely.
- **RetroAchievements Game ID override**: Lets you apply or clear a manual RA game ID when auto-detection is wrong.
- **Use Exophase for this game**: Forces Exophase on for the current game when available.
- **Exophase slug override**: Lets you apply or clear a manual Exophase game slug.

## What Persists Across Cache Clears

- Tracking exclusions persist.
- Summary exclusions persist.
- RetroAchievements game ID overrides persist.
- Exophase per-game include choices and slug overrides persist.

## How It Interacts With Global Settings

- The [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/settings/General) tab can auto-exclude hidden games globally.
- The [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/settings/Exophase) tab decides which platform groups Exophase auto-claims before a per-game override steps in.
- The [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/settings/RetroAchievements) tab still controls account-level RA behavior even when a game-specific override exists.

## Related Docs

- [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/settings/Exophase)
- [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/settings/RetroAchievements)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/game-options/Overview)

## Gotchas

- Summary exclusion is not the same as full exclusion. The game can still keep data and show up in direct per-game contexts.
- Use game-specific overrides sparingly. They are best for edge cases, not normal provider setup.





