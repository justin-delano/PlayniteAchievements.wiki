## What This Tab Does

The PSN tab handles the NPSSO-based PlayStation login flow and lets you verify or clear the current authentication state.

## Options

- **Enable provider**: Turns PSN scanning on or off.
- **NPSSO instructions**: Walks you through logging into PlayStation in a browser and pulling the `npsso` cookie from Sony's cookie endpoint.
- **NPSSO field**: Stores the cookie value the plugin uses for PSN authentication.
- **PSN auth card**: Shows whether the current token/session is valid.
- **Check**: Verifies the current PSN state.
- **Login**: Re-runs the PSN flow from the tab.
- **Clear**: Clears the stored PSN authentication state.

## Common Setup Flow

1. Enable the provider.
2. Follow the browser instructions in the tab to get a fresh NPSSO value.
3. Paste it into the NPSSO field.
4. Use **Check** to verify the token, then refresh your PSN library.

## Related Docs

- [Game Options capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/game-options/Capstones)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Troubleshooting)

## Gotchas

- NPSSO is a browser cookie. When it expires or stops validating, you need to fetch a new one.
- Trophy views and capstone behavior for PSN are much better after a full refresh has rebuilt the game's trophy data.





