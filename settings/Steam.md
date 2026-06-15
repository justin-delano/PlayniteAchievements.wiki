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

## Related Docs

- [Manual settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Steam manual tracking and Steam refreshes both depend on the Steam session being valid.
- If Steam starts returning private, unavailable, or logged-out achievement pages, clear the session and log in again.
