## What This Tab Does

The Overrides tab is where you fix cases that do not belong in a global setting. It handles per-game exclusions, summary exclusions, separate locked-icon behavior, RetroAchievements ID overrides, and Exophase routing choices.

## What The Controls Do

- **Exclude from tracking**: Removes the game from tracking and lets you include it again later.
- **Exclude from summaries**: Keeps the game out of sidebar and all-games summary data without removing per-game tracking entirely.
- **Always use separate locked icons for this game**: Forces this game to download and use separate locked icons when providers expose them. If you leave it off, the game follows the global Display setting.
- **Per-achievement custom icon overrides**: Use the [Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons) tab for unlocked and locked image overrides.
- **RetroAchievements Game ID override**: Lets you apply or clear a manual RA game ID when auto-detection, platform metadata, or local matching is wrong.
- **Use Exophase for this game**: Forces Exophase on for the current game when available.
- **Exophase Game ID Override**: Lets you apply or clear a per-game Exophase override. The visible label says Game ID, but the value is the Exophase slug in practice.

## What Persists Across Cache Clears

- Tracking exclusions persist.
- Summary exclusions persist.
- Separate locked-icon overrides persist.
- RetroAchievements game ID overrides persist.
- Exophase per-game include choices and slug-based overrides persist.

## How It Interacts With Global Settings

- The [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General) tab can globally include or skip hidden Playnite games during bulk refreshes, but it does not change this game's exclusion state.
- The [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) tab controls the global default for separate locked icons before a per-game override steps in.
- The [Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons) tab controls per-achievement image overrides for this game.
- The [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) tab decides which platform groups Exophase auto-claims before a per-game override steps in.
- The [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements) tab still controls account-level RA behavior even when a game-specific override exists.

## Related Docs

- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons)
- [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase)
- [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)

## Gotchas

- Summary exclusion is not the same as full exclusion. The game can still keep data and show up in direct per-game contexts.
- The Exophase override field can show the auto-detected slug as a placeholder. If you save an override, the current value is shown below the field.
- Custom data import and export is no longer on this tab. Those tools now live on [Game Options -> Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview).
- Use game-specific overrides sparingly. They are best for edge cases, not normal provider setup.





