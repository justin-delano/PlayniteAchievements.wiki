## What This Tab Does

The Steam tab turns Steam scanning on or off and manages the Steam web authentication session used for achievement refreshes.

## Options

- **Enable this platform**: Turns Steam scanning on or off.
- **Steam auth card**: Shows whether the current Steam session is valid.
- **Login**: Starts the Steam login flow.
- **Check**: Verifies the current Steam session.
- **Clear**: Clears the stored Steam session data.

## Common Setup Flow

1. Enable the platform.
2. Run the Steam login flow.
3. Use **Check** to verify the session.
4. Run a refresh after the auth card verifies.

## Friends

The Friends table lists every Steam friend, whether active or ignored, and lets you manage two per-friend settings.

- **Refresh Friends List**: Fetches the latest friend roster from Steam and repopulates the table. This is a lightweight roster-only refresh; it does not scan ownership or achievements.
- **Full Library**: A per-friend toggle controlling which of that friend's games are considered during broad friend refreshes.
  - *Shared Library* (default, toggle off): Only games you both own are tracked, i.e. the intersection of your libraries.
  - *Full Library* (toggle on): The friend's entire Steam library is discovered, including games you do not own, surfacing their achievements as provider-only data. The first time you enable this for any friend, a one-time warning explains the additional data it caches.
- **Ignore / Unignore**: Ignored friends are skipped during refreshes and their cached data is removed. They remain in the table so you can unignore them later.

The Full Library scope only affects the Recent and Full friend refresh scopes; the Shared, Installed, and Selected Game scopes always use shared games regardless of the toggle. You can also toggle Full/Shared Library from the right-click menu on a friend in the Friends Overview.

## Related Docs

- [Manual settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Steam manual tracking and Steam refreshes both depend on the Steam session being valid.
- If Steam starts returning private, unavailable, or logged-out achievement pages, clear the session and log in again.
