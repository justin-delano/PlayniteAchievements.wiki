## What This Tab Does

The Steam tab handles Steam web authentication, the Steam Web API key, and the stored Steam user ID used by the plugin.

## Options

- **Enable provider**: Turns Steam scanning on or off.
- **Steam auth card**: Shows whether the tab considers Steam fully configured.
- **Check**: Verifies the current Steam session.
- **Reauthenticate**: Opens the login flow again.
- **Clear**: Clears the stored Steam session data.
- **Steam Web API Key**: Stores the API key used for Steam features that depend on the Web API.
- **Steam User ID**: Read-only field showing the resolved Steam account ID the plugin is using.

## Common Setup Flow

1. Enable the provider.
2. Run the Steam login flow.
3. Paste your Steam Web API key.
4. Verify the status card, then run a refresh.

## Related Docs

- [Manual settings](https://github.com/justin-delano/PlayniteAchievements/wiki/settings/Manual)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Troubleshooting)

## Gotchas

- The Steam status card is meant to turn green when both the web session and API key are in place.
- Some Steam-adjacent workflows, including parts of manual tracking, depend on the API key even if basic scanning already works for you.





