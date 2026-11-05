Custom is the platform behind the games you track yourself in Manage Achievements; it has no sign-in of its own, and this page holds its two switches and the legacy import.
The Enable this platform switch at the top of the page turns the Custom platform on or off.

## Which games it covers

- Games you link to definitions from the Manage Achievements Editor tab, described on [Custom Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Tracking).
- By default only games with no official achievement platform can be linked; the override below opens custom tracking to every game.

## Settings

- **Enable Custom Tracking Override**: allows custom tracking for games that already have official achievement support (off).
- **Require Exophase Authentication**: linking definitions from Exophase uses your Exophase sign-in and can fetch localized achievement text; when off, no sign-in is needed but text may be English only (on).

## Legacy import

- **Legacy folder** with **Browse**: the SuccessStory data folder to import manual links from; the default is the SuccessStory folder under Playnite's ExtensionsData directory.
- **Import Legacy Links**: imports SuccessStory's manual links as custom tracking and shows a summary of how many entries were scanned, imported, skipped and failed to parse. The import is add-only and never overwrites existing linked definitions or cached platform data.
- The full migration path is described on [Migrating-From-Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/Migrating-From-Legacy).

## Notes

- This page configures the platform and the import; linking and editing happen per game in Manage Achievements.
- An Exophase link created without a sign-in keeps working without one; every other link follows the current Require Exophase Authentication setting.
