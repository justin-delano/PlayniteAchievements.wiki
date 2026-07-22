## What this does

Theme migration finds your installed themes, updates them to work better with the current plugin, makes a backup first, and lets you roll back later if needed.
It lives in the **Display** tab of the plugin settings, in the **Theme Migration** group of the page list.
Migration and revert are separate pages in that group.

## Migration page options

- **Theme picker**: Chooses the theme you want to migrate. Only themes that still reference SuccessStory appear here.
- **Limited Migration**: Renames SuccessStory references to PlayniteAchievements while leaving the theme's existing control structures and bindings in place.
- **Full Migration**: Renames those references and also swaps the legacy control elements for their modern equivalents.
- **Custom**: An expander for per-control choices. Each control (Button, Bar Chart, Compact List, Compact Locked List, Compact Unlocked List, Achievement Grid, Progress Bar, Stats, and View Item) has its own Legacy/Modern switch, with **All Legacy** and **All Modern** buttons to set them all at once. The **Custom Migration** button then applies the renaming plus only the control swaps you selected.

## Revert page

- **Revert Theme**: Picks a theme that has a backup. The **Revert** button restores it from that backup and then deletes the backup folder.

## Common setup flow

1. Open the Display tab and select the migration page under Theme Migration.
2. Pick the theme you want to migrate.
3. Start with **Limited Migration** if you want to keep the first pass small.
4. Use **Full Migration** if you want to switch the theme over right away.
5. Use **Custom Migration** if you want to update only selected parts first.
6. Restart Playnite after migration or revert.

## Related docs

- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Theme controls reference](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings)
- [Migrating From Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/Migrating-From-Legacy)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Migration backs up the files it changes before writing to them, but you still want to restart Playnite before judging the result.
- Migration will not run on a theme that already has a backup folder from a previous migration. Revert that theme first (which removes the backup folder), then migrate again.
- Limited and Full are not the same. Limited changes less and is safer for first-time migration. Full changes more and is better when you want to fully move forward.
