## What this tab does

The GOG tab turns GOG scanning on or off and manages the stored GOG sign-in session.

## Options

- **Enable this platform**: Turns GOG scanning on or off.
- **GOG auth card**: Shows whether the current GOG session is valid.
- **Sign in**: Starts the GOG sign-in flow.
- **Sign out**: Clears the stored GOG session.

## Common setup flow

1. Enable this platform.
2. Click **Sign in** and finish the browser flow.
3. Verify the auth card, then include GOG in your next refresh.

## In-game detection

While a GOG game runs, unlocks are read from GOG Galaxy's own local database rather than the web.
Galaxy writes an unlock to that database roughly 20-30 seconds after its overlay notification, so the plugin's notification arrives on that delay; Galaxy records the exact unlock time, though, so unlock clips and screenshots still capture the actual gameplay moment.
This requires GOG Galaxy at its standard install location and the game running through Galaxy, since Galaxy is what records the unlock locally.
A remote read runs alongside it on the **Poll Interval** you set, covering the cases the database cannot: Galaxy not installed, or a game launched without it.
The plugin log's `[GogAch] In-game tracking for '<game>'` line at game start says which path is in use.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- This tab has no options beyond sign-in. If GOG stops working, sign in again, or sign out and start over.






