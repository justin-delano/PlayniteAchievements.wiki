Theme migration updates an installed theme that was built for SuccessStory so it reads from this plugin instead, with a backup you can revert; read it if you use such a theme.

## Where it lives

The migration page appears in three places: the first-time landing page, the Display tab's **Theme Migration** page, and the Themes tab's **Theme Migration** page.
All of them act on the same state.

## Which themes are listed

The theme picker lists installed desktop and fullscreen themes whose files still reference SuccessStory or bind to `LegacyData.<Name>`, and that have no backup folder yet.
When none qualify the page reads "No themes found that need migrating."

## Modes

- **Limited Migration**: renames the SuccessStory references, including the plugin id, helper, and image bindings, so the theme reads its data and images from this plugin, and leaves the theme's controls as they are.
- **Full Migration**: does everything Limited does and also renames the nine legacy controls to their modern counterparts: PluginButton to AchievementButton, PluginChart to AchievementBarChart, PluginCompactList to AchievementCompactList, PluginCompactLocked to AchievementCompactLockedList, PluginCompactUnlocked to AchievementCompactUnlockedList, PluginList to AchievementDataGrid, PluginProgressBar to AchievementProgressBar, PluginUserStats to AchievementStats, and PluginViewItem to AchievementViewItem. It also rewrites `LegacyData.<Name>` binding paths to `ModernTheme.<Name>`: HasData to HasAchievements, Total to AchievementCount, Unlocked to UnlockedCount, Locked to LockedCount, Percent to ProgressPercentage, Is100Percent to IsCompleted, ListAchievements to AllAchievements, ListAchUnlockDateAsc to AchievementsOldestFirst, and ListAchUnlockDateDesc to AchievementsNewestFirst.
- **Custom**: an expander with a Legacy or Modern switch per control and **All Legacy** and **All Modern** buttons; while it is expanded the Limited and Full buttons are disabled, and **Custom Migration** applies the renames plus only the control swaps you selected. The `LegacyData` binding rewrite always runs in a Custom migration, whichever controls you pick.

Fullscreen themes support Limited only; Full is refused, and the Custom expander closes when a fullscreen theme is selected.

## Backup and revert

Migration copies every file it changes into a `PlayniteAchievements_backup` folder inside the theme folder before writing.
A theme with that folder is not offered for migration again until it is reverted.
The **Revert Theme** section lists themes with a backup; **Revert** restores the backed-up files and deletes the backup folder.
When a migration or revert changed files, a dialog asks you to restart Playnite to apply the changes.

## Automatic re-migration

When a theme you migrated earlier is updated to a new version, the plugin runs a Limited migration on it again at the next Playnite start and shows a "Theme Auto-Migrated" notification naming the theme and asking you to restart Playnite.

See also [Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings) and [Troubleshooting](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting).
