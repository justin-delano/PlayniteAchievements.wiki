Steam tracks achievements for games from the Steam library plugin and needs a Steam sign-in; read this page to sign in and to set the two Steam options.
The Enable this platform switch at the top of the page turns Steam tracking on or off.

## Which games it covers

- Games imported by the Steam library plugin.
- Any other game given a Steam App ID through the platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.

## Sign in

- **Sign in** opens an embedded Steam sign-in window; finish signing in there.
- **Check** re-tests the stored session and updates the status card.
- **Sign out** clears the stored session.

## Settings

- **Steam Install Path Override**: the Steam installation whose local files are read for instant in-game unlock detection and for offline refreshes; leave it empty to detect Steam from the registry (empty).
- **Use SteamHunters for Categories**: fills achievement categories, category kinds and tags from SteamHunters during Steam refreshes, with default DLC category art taken from the Steam store (off). How kinds and tags are assigned and how art is replaced per game is described on [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).

## Notes

- Refreshes need a Steam sign-in; when the Steam website cannot be reached, a refresh falls back to the local Steam files, which needs a previous sign-in and a Steam install the plugin can locate.
- While a Steam game runs, unlocks are read from the Steam client's local stats file, so they are noticed without waiting for the next poll; a game with no readable local stats is covered by the regular poll instead.
- Steam is a friends source; friend discovery and friend options live on the [Friends](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends) page.
- If Steam starts returning private or signed-out pages, sign out and sign in again.
