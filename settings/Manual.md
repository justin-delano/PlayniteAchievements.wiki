Manual is the platform behind the per-game manual links you create in Manage Achievements; it has no sign-in of its own, and this page holds its two switches and the legacy import.
The Enable this platform switch at the top of the page turns the Manual platform on or off.

## Which games it covers

- Games you link on the Manage Achievements Manual Tracking tab, described on [Manual-Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking).
- By default only games with no official achievement platform can be linked; the override below opens manual tracking to every game.

## Settings

- **Enable Manual Tracking Override**: allows manual tracking for games that already have official achievement support (off).
- **Require Exophase Authentication**: manual linking uses your Exophase sign-in and can fetch localized achievement text; when off, no sign-in is needed but text may be English only (on).

## Legacy manual import

- **Legacy folder** with **Browse**: the SuccessStory data folder to import manual links from; the default is the SuccessStory folder under Playnite's ExtensionsData directory.
- **Import Legacy Manual Links**: runs the import and shows a summary of how many entries were scanned, imported, skipped and failed to parse. The import is add-only and never overwrites existing manual links or cached platform data.
- The full migration path is described on [Migrating-From-Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/Migrating-From-Legacy).

## Notes

- This page configures the platform and the import; linking and editing happen per game in Manage Achievements.
- An Exophase manual link created without a sign-in keeps working without one; every other link follows the current Require Exophase Authentication setting.
