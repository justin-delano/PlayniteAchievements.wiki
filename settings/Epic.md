## What This Tab Does

The Epic tab manages Epic authentication and exposes both the normal embedded login flow and the alternative code-based login flow.

## Options

- **Enable provider**: Turns Epic scanning on or off.
- **Epic auth card**: Shows whether the current Epic session is valid.
- **Login**: Starts the normal embedded Epic login flow.
- **Alternative Login**: Opens the browser-based fallback flow and asks for the returned `authorizationCode`.
- **Clear**: Clears the stored Epic session and tokens.

## Common Setup Flow

1. Enable the provider.
2. Try the normal **Login** flow first.
3. If the embedded browser flow fails, use **Alternative Login** and paste the returned code.
4. Verify the status card, then run a refresh.

## Related Docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Troubleshooting)

## Gotchas

- If the embedded login window does not behave, use the alternative flow instead of trying to force the normal one.
- Clearing the Epic session is the fastest way to reset a bad token state.





