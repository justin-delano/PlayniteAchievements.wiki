## What This Tab Does

The Exophase tab controls whether Exophase can claim games automatically, whether you want to log in for authenticated-only features, and which platform groups Exophase should manage by default.

> Screenshot placeholder: [exophase-settings-tab]

## Options

- **Enable provider**: Turns the Exophase provider on or off.
- **Exophase auth card**: Shows the optional login state.
- **Login**: Starts the Exophase login flow.
- **Clear**: Clears the stored Exophase session.
- **Managed Platforms**: Chooses which platform groups Exophase should auto-claim. The current UI exposes Steam, PlayStation, Xbox, GOG, Epic Games, EA App, Battle.net, Nintendo, and RetroAchievements.

## Common Setup Flow

1. Enable the provider.
2. Decide whether you need the optional login for authenticated-only behavior.
3. Check only the platform groups you actually want Exophase to manage.
4. Use Game Options for one-off include or slug overrides when a single game needs different behavior.

## Related Docs

- [Game Options overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/game-options/Overrides)
- [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/game-options/Manual-Tracking)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/guides/Troubleshooting)

## Gotchas

- Exophase can serve public data without a login, so authentication is not the same thing as provider enablement.
- Managed platforms control automatic claiming. You can still force individual games through Exophase from Game Options.





