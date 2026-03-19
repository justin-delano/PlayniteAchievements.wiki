## What This Tab Does

The Manual tab controls the manual provider itself, the override that lets manual tracking replace official provider data, and the import path used to bring manual links over from a legacy setup.

## Options

- **Enable provider**: Turns the manual provider on or off.
- **Enable Manual Tracking Override**: Lets manual tracking take over even when a game already has an official provider.
- **Legacy folder**: Stores the folder used for legacy manual-link import.
- **Browse**: Picks the legacy import folder.
- **Import Legacy Manual Links**: Runs the add-only importer and shows a summary of what was imported or skipped.
- **Import status panel**: Shows running state, completion summary, skip counts, and failure reasons.

## Common Setup Flow

1. Enable the provider.
2. If you are migrating old manual links, import them before you start refreshing everything else.
3. Turn on **Enable Manual Tracking Override** only if you deliberately want manual data to replace provider data on some games.
4. Do the actual game-by-game linking from Game Options.

## Related Docs

- [Manual Tracking tab](https://github.com/justin-delano/PlayniteAchievements/wiki/game-options/Manual-Tracking)
- [Migrating From Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Migrating-From-Legacy)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Troubleshooting)

## Gotchas

- The importer is add-only. It does not overwrite existing manual links or cached provider data.
- The tab configures the provider and import path. Actual manual linking and editing happens per game in Game Options.





