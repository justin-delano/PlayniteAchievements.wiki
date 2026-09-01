## What this tab does

The Epic tab manages Epic sign-in and offers both the normal embedded sign-in flow and an alternative code-based flow for when the embedded one fails.

## Options

- **Enable this platform**: Turns Epic scanning on or off.
- **Epic auth card**: Shows whether the current Epic session is valid.
- **Sign in**: Starts the normal embedded Epic sign-in flow.
- **Alternative Sign-In**: Opens the browser-based fallback flow, has you sign in to Epic in your default browser, and asks you to paste the `authorizationCode` value from the page.
- **Sign out**: Clears the stored Epic session and tokens.

## Common setup flow

1. Enable this platform.
2. Try the normal **Sign in** flow first.
3. If the embedded browser flow fails, use **Alternative Sign-In** and paste the returned code.
4. Verify the status card, then run a refresh.

## In-game detection

Epic keeps no unlock data on disk, so while an Epic game runs the plugin polls Epic's player-achievement endpoint roughly every five seconds — a single small request per poll — and raises unlock notifications from that feed.
The normal refresh on the **Poll Interval** you set still runs alongside it as the backstop.
Both require a valid Epic session.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- If the embedded sign-in window does not behave, use the alternative flow instead of trying to force the normal one.
- Clearing the Epic session is the fastest way to reset a bad token state.






