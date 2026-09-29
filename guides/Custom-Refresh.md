## What it is

Custom Refresh is the one-off refresh builder. Use it when the built-in quick commands are close to what you want but not precise enough.

## What you can control

- **Presets**: Load, save, save-as, and delete named refresh presets. Selecting a preset applies it immediately; **Load** stays available as an explicit way to re-apply the selected preset after tweaking individual options.
- **Platforms**: Pick exactly which enabled providers should participate. The dialog shows whether each provider is ready, disabled, or not authenticated.
- **Game Scope**: Choose from All games, Installed, Favorites, Recent, Library selected, Missing, or Explicit only.
- **Recent limit override**: Replace the normal recent-game limit just for this run.
- **Include unplayed override**: Replaces the normal unplayed-game rule for playtime-filtered scopes. In practice this matters for All, Installed, Favorites, Recent, and Missing.
- **Include / Exclude lists**: Search library entries and build an explicit target set.
- **Respect user exclusions**: Keeps excluded games out unless you deliberately bypass that rule.
- **Explicit includes bypass user exclusions**: Lets hand-picked games still run.
- **Parallel execution override**: Forces or disables parallel provider execution for this run.

## Good uses

- Refresh only newly added games from two providers.
- Rebuild a small set of broken games without touching the whole library.
- Keep a saved preset for a heavy weekend refresh and a different one for daily quick passes.

## Related docs

- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Settings tabs](https://github.com/justin-delano/PlayniteAchievements/wiki/Settings)
- [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Custom Refresh uses the same provider enablement and authentication rules as a normal refresh.
- Apple, Google Play, and Ubisoft are managed through Exophase, so they do not appear as separate platform choices here.
- Include unplayed override changes playtime-filtered scope selection. It does not change games you add explicitly.
- Scoped runs follow the General setting for hidden Playnite games. Explicit includes and Library selected targets can still refresh hidden games, and there is no per-run hidden-game override.
- Friend refreshes have their own scope picker (Recent, Full, Shared, Installed, Selected Game). The Full scope only appears when **Include unowned games in refresh** is enabled in the Friends settings tab; with it off, every friend refresh is limited to games in your library. With it on, the Recent scope also covers unowned games a friend has played since the last refresh. Friends marked **Skip Full Scans** in the Friends settings tab stop having new unowned games discovered by Full and Recent runs (games in your library and unowned games already tracked still refresh), though refreshing such a friend directly still runs a real Full scan.
- If the dialog says no providers or no games match, fix the targeting instead of retrying the same request.
- A refresh adds and updates unlocks but never removes one the plugin has already recorded, so a platform that is briefly behind (after offline play, for instance) cannot wipe your progress or make old unlocks notify again. Use **Clear Data** on a game to start it over from the platform's current state.
