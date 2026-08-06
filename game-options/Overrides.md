## What this tab does

The Overrides tab is where you fix cases that do not belong in a global setting. It handles game-level exclusions, summary exclusions, separate locked-icon behavior, and provider overrides.

## What the controls do

- **Exclude from tracking**: Removes the game from bulk tracking and lets you include it again later. Exclusion also suppresses in-game polling for the game, the refresh that runs when the game closes, and the auto-refresh of newly imported games; a manual single-game refresh can still force an excluded game.
- **Exclude from summaries**: Keeps the game out of Overview and all-games summary data without removing per-game tracking entirely.
- **Always use separate locked icons for this game**: Forces this game to download and use separate locked icons when providers expose them. If you leave it off, the game follows the global Display setting.
- **Provider Override**: Forces this game to use one supported achievement provider, or clears the override to use automatic matching.
- **Provider value**: Stores the provider-specific ID or slug when the selected override needs one.

## Provider override values

Most providers take an ID or slug you type in. A couple take a fixed selection, and FFXIV takes no value at all.

ID or slug:

- **Steam**: Steam App ID.
- **RetroAchievements**: RetroAchievements Game ID.
- **Epic**: Epic Game ID.
- **GOG**: GOG Product ID.
- **PSN**: PSN NP Communication ID (for example, NPWR12345_00).
- **Xbox**: Xbox Title ID (8-character hex or decimal).
- **EA**: EA Offer ID.
- **Game Jolt**: Game Jolt Game ID (numeric). A per-game override wins over the game id supplied by the Game Jolt Library plugin.
- **ShadPS4**: ShadPS4 Match ID.
- **RPCS3**: RPCS3 NP Communication ID.
- **Xenia**: Xenia Title ID.
- **Exophase**: Exophase Game ID or Slug (leave empty to auto-detect by name).

Pick a title from a list:

- **HoYoverse**: choose Genshin Impact, Honkai: Star Rail, or Zenless Zone Zero. The chosen title must still be enabled with an export path in HoYoverse settings.
- **Battle.net**: choose World of Warcraft or StarCraft II. The chosen title still relies on its account-level settings (WoW region/realm/character, or SC2 credentials and profile).

No value:

- **FFXIV**: forces the game to be treated as Final Fantasy XIV (data comes from your configured character).

## What persists across cache clears

- Tracking exclusions persist.
- Summary exclusions persist.
- Separate locked-icon overrides persist.
- Provider overrides persist.

## How it interacts with settings

- The [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General) tab can globally include or skip hidden Playnite games during bulk refreshes, but it does not change this game's exclusion state.
- The [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) tab controls the global default for separate locked icons before a per-game override steps in.
- The [Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons) tab controls per-achievement image overrides for this game.
- The [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) tab decides which platform groups Exophase auto-claims before a per-game override steps in.
- Provider settings still control account-level behavior even when a game-specific override exists.

## Related docs

- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons)
- [Filters](https://github.com/justin-delano/PlayniteAchievements/wiki/Filters)
- [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase)
- [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)

## Gotchas

- Summary exclusion is not the same as full exclusion. The game can still keep data and show up in direct per-game contexts.
- Per-achievement filtering lives in [Filters](https://github.com/justin-delano/PlayniteAchievements/wiki/Filters), not here.
- Provider override decides which provider fetches the data. Changing only the platform a manually tracked game is displayed as lives on [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking), not here.
- Custom data import and export live on [Manage Achievements -> Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview).
- Use game-specific overrides sparingly. They are best for edge cases, not normal provider setup.
