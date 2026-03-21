## What This Tab Does

The Exophase tab controls how Exophase claims games and how that data is presented in the plugin.

In practice:

- Exophase is the data source when it claims a game.
- The game is still grouped under the target platform provider (for example Steam or Xbox) in lists and charts.
- Login is optional, but unlocks authenticated-only Exophase behavior.

> Screenshot placeholder: [exophase-settings-tab]

## Options

- **Enable provider**: Turns the Exophase provider on or off.
- **Exophase auth card**: Shows the optional login state.
- **Login**: Starts the Exophase login flow.
- **Clear**: Clears the stored Exophase session.
- **Managed Platforms**: Chooses which platform groups Exophase should auto-claim. The current UI exposes Steam, PlayStation, Xbox, GOG, Epic Games, and RetroAchievements.

## How Claiming Works

Exophase claims a game when all of the following are true:

1. Exophase is enabled.
2. The game is either explicitly included in Game Options or matches one of your managed platform groups.

When Exophase claims a game, the internal provider is Exophase, but the effective platform provider key is set from the game context (or resolved game ID). That keeps your provider-based views grouped under Steam/GOG/Epic/PSN/Xbox/Retro instead of showing a separate Exophase bucket.

## Game ID Resolution Order

Exophase resolves game IDs in this order:

1. Manual game ID override (if set in Game Options).
2. Cached game ID.
3. Exophase search using normalized game name plus platform token.

If no confident game ID is found, the refresh still records the game context so provider grouping remains stable.

## Common Setup Flow

1. Enable the provider.
2. Decide whether you need the optional login for authenticated-only behavior.
3. Check only the platform groups you actually want Exophase to manage.
4. Use Game Options for one-off include or game ID overrides when a single game needs different behavior.

## Related Docs

- [Game Options overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Exophase can serve public data without a login, so authentication is not the same thing as provider enablement.
- Managed platforms control automatic claiming. You can still force individual games through Exophase from Game Options.
- Game Options include/override always win over automatic matching.






