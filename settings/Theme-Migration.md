## What This Does

Theme migration finds your installed themes, updates them to work better with the current plugin, makes a backup first, and lets you roll back later if needed.
It lives in the **Display** tab of the plugin settings, in the **Theme Migration** group of the page list.
Migration and revert are separate pages in that group.

## Migration Page Options

- **Theme picker**: Chooses the theme you want to migrate.
- **Limited Migration**: A gentle first pass that keeps your current layout mostly intact.
- **Full Migration**: A complete update to the newer PlayniteAchievements theme setup.
- **Custom Migration**: Lets you choose which parts are updated.
- **Custom element switches**: Pick specific parts such as Button, Bar Chart, Compact List, Compact Locked List, Compact Unlocked List, Achievement Grid, Progress Bar, Stats Panel, View Item, and Theme Data.

## Revert Page

- **Revert Theme**: Restores a migrated theme from its backup while keeping the backup folder in place.

## Common Setup Flow

1. Open the Display tab and select the migration page under Theme Migration.
2. Pick the theme you want to migrate.
3. Start with **Limited Migration** if you want to keep the first pass small.
4. Use **Full Migration** if you want to switch the theme over right away.
5. Use **Custom Migration** if you want to update only selected parts first.
6. Restart Playnite after migration or revert.

## Related Docs

- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Theme controls reference](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings)
- [Migrating From Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/Migrating-From-Legacy)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Migration always creates a backup first, but you still want to restart Playnite before judging the result.
- Limited and Full are not the same. Limited changes less and is safer for first-time migration. Full changes more and is better when you want to fully move forward.
