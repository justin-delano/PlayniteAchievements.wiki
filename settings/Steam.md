## What This Tab Does

The Steam tab turns Steam scanning on or off and manages the Steam web authentication session used for achievement refreshes.

## Options

- **Enable this platform**: Turns Steam scanning on or off.
- **Use SteamHunters for Categories**: When enabled, Steam refreshes use SteamHunters groups to fill official achievement category labels and Base/DLC types, and DLC categories get default category art from the Steam store (replaceable per game in Manage Achievements).
- **Steam auth card**: Shows whether the current Steam session is valid.
- **Sign in**: Starts the Steam sign-in flow.
- **Check**: Verifies the current Steam session.
- **Sign out**: Clears the stored Steam session data.

## Common Setup Flow

1. Enable the platform.
2. Click **Sign in** and finish the Steam sign-in flow.
3. Use **Check** to verify the session.
4. Run a refresh after the auth card verifies.

## SteamHunters Category Art

When **Use SteamHunters for Categories** is enabled, library refreshes download one default art image for each DLC category (categories with a Steam DLC app id from SteamHunters).
The art is the DLC's wide Steam store banner: the store header art, falling back to the store's hashed banner asset, then to the library portrait art when the earlier assets are missing.
Base-game and update categories receive no downloaded art and fall back to the game's own cover or icon per the display option for categories without art.
Downloaded images are cached on disk per game inside the plugin's icon cache; they are skipped if already present and re-downloaded after an image cache clear.
Friend refreshes never download these images.
Per-game Category Art set in [Manage Achievements → Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) always wins over these defaults.

## Friends

The Friends table lists every Steam friend, whether active or ignored, and lets you manage two per-friend settings.

- **Refresh Friends List**: Fetches the latest friend roster from Steam and repopulates the table. This is a lightweight roster-only refresh; it does not scan ownership or achievements.
- **Full Library**: A per-friend toggle controlling which of that friend's games are considered during broad friend refreshes.
  - *Shared Library* (default, toggle off): Only games you both own are tracked, i.e. the intersection of your libraries.
  - *Full Library* (toggle on): The friend's entire Steam library is discovered, including games you do not own, surfacing their achievements as provider-only data. The first time you enable this for any friend, a one-time warning explains the additional data it caches.
- **Ignore / Unignore**: Ignored friends are skipped during refreshes and their cached data is removed. They remain in the table so you can unignore them later.

The Full Library scope only affects the Recent and Full friend refresh scopes; the Shared, Installed, and Selected Game scopes always use shared games regardless of the toggle. You can also toggle Full/Shared Library from the right-click menu on a friend in the Friends Overview.

Scanning unowned friend games also requires the Friends tab's **Include unowned games in refresh** checkbox (off by default). While it is off, the Full refresh scope is hidden everywhere, right-click friend refreshes are clamped to shared games, and scheduled friend refreshes never scan unowned games.

## Related Docs

- [Manual settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Steam manual tracking and Steam refreshes both depend on the Steam session being valid.
- If Steam starts returning private, unavailable, or signed-out achievement pages, sign out and sign in again.
