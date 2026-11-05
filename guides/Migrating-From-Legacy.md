This page is for users coming from the SuccessStory plugin and explains what carries over and what does not.

## Achievement data

SuccessStory's cached achievement data is not imported.
Run a normal refresh after installing and the plugin rebuilds your data from the platforms; see [Refreshing](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing).
The first refresh of each game records its state without notifications.

## Manual links

The one import is of SuccessStory's manual links for Steam and Exophase, which become custom tracking with linked definitions.
Open [Custom settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom) and use the **Legacy Import** card: the **Legacy folder** defaults to SuccessStory's folder under Playnite's `ExtensionsData`, and **Import Legacy Links** reads its manual entries.
The import is add-only and never overwrites existing linked definitions or cached platform data.
The summary reports scanned, imported, skipped and parse-failed counts.
An entry is skipped when it is not a manual entry, the game is ignored or missing from your library, the file name is invalid, the game already has linked definitions, the game already has cached platform data, the source is unsupported, or the source ID cannot be resolved.
Fix the blocking condition and run the import again if the skipped entries matter.

## Themes

Themes written for SuccessStory keep working through the plugin's Legacy theme controls and can be migrated to the Modern controls.
Theme migration is offered on the first-time landing page and on both the Display tab and the Themes tab of the settings; see [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration) for the modes and the revert.
Restart Playnite after migrating before judging the result.

## Per-game customization

Capstones, custom order, icons, notes, categories and platform overrides are all set in [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements); nothing of that kind is imported.
