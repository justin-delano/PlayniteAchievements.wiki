## What This Tab Does

The Theme Migration tab scans installed themes, applies migration rules, creates backups before it writes anything, and lets you revert a migrated theme later.

> Screenshot placeholder: [theme-migration-tab]

## Options

- **Theme picker**: Chooses the theme you want to migrate.
- **Limited Migration**: Runs text replacement only and keeps the existing control structures and binding style.
- **Full Migration**: Replaces legacy controls with native controls and swaps legacy bindings to the newer theme binding surface.
- **Custom Migration**: Lets you choose, per element, what stays legacy and what gets modernized.
- **Custom element switches**: The current custom list includes Button, Bar Chart, Compact List, Compact Locked List, Compact Unlocked List, Achievement Grid, Progress Bar, Stats Panel, View Item, and Theme Bindings.
- **Revert Theme**: Restores a migrated theme from its backup while keeping the backup folder in place.

## Common Setup Flow

1. Pick the theme you want to migrate.
2. Start with **Limited Migration** if you want to keep the first pass small.
3. Use **Full Migration** if you want to switch the theme over right away.
4. Use **Custom Migration** if you need to mix legacy and modern pieces while you test.
5. Restart Playnite after migration or revert.

## Related Docs

- [Theme bindings index](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings)
- [Migrating From Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Migrating-From-Legacy)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Troubleshooting)

## Gotchas

- Migration always creates a backup first, but you still want to restart Playnite before judging the result.
- Limited and Full are not the same thing. Limited keeps more of the original theme structure. Full modernizes both controls and binding usage.





