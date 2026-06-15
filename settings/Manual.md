## What This Tab Does

The Manual tab controls the manual provider itself, the override that lets manual tracking replace official provider data, the Exophase-auth rule for manual links, and the import path used to bring manual links over from a legacy setup.

## Options

- **Enable this platform**: Turns the manual provider on or off.
- **Enable Manual Tracking Override**: Lets manual tracking take over even when a game already has an official provider.
- **Require Exophase Authentication**: Controls whether Exophase manual linking requires a logged-in Exophase session. When enabled, localized text is possible. When disabled, new Exophase manual links can work without authentication, but localization is not guaranteed.
- **Legacy folder**: Stores the folder used for legacy manual-link import.
- **Browse**: Picks the legacy import folder.
- **Import Legacy Manual Links**: Runs the add-only importer and shows a summary of what was imported or skipped.
- **Import status panel**: Shows running state, completion summary, skip counts, and failure reasons.

## Common Setup Flow

1. Enable the provider.
2. Decide whether you want Exophase manual links to require authentication.
3. If you are migrating old manual links, import them before you start refreshing everything else.
4. Turn on **Enable Manual Tracking Override** only if you deliberately want manual data to replace provider data on some games.
5. Do the actual game-by-game linking from Manage Achievements.

## Related Docs

- [Manual Tracking tab](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking)
- [Migrating From Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/Migrating-From-Legacy)
- [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The importer is add-only. It does not overwrite existing manual links or cached provider data.
- The tab configures the provider and import path. Actual manual linking and editing happens per game in Manage Achievements.
- Existing Exophase manual links can keep the auth mode they were created with. If you change this setting later, new or re-linked Exophase entries are the ones that clearly follow the new rule.






