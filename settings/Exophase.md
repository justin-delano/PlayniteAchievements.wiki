## What This Tab Does

The Exophase tab controls how Exophase claims games and how that data is presented in the plugin.

In practice:

- Exophase is the data source when it claims a game.
- The game is still grouped under the effective platform provider (for example Steam, Battle.net, Google Play, Apple, EA, or Xbox) in lists and charts.
- Login is required for Exophase tracking and Exophase manual linking.

> Screenshot placeholder: [exophase-settings-tab]

## Options

- **Enable provider**: Turns the Exophase provider on or off.
- **Exophase auth card**: Shows whether the current Exophase session is ready.
- **Login**: Starts the Exophase login flow.
- **Clear**: Clears the stored Exophase session.
- **Managed Platforms**: Chooses which platform groups Exophase should auto-claim. The current UI exposes Steam, PlayStation, Xbox, GOG, Epic Games, Battle.net, EA, Google Play (Android), Apple, Ubisoft, and RetroAchievements.

## How Claiming Works

Exophase can take over a game when all of the following are true:

1. Exophase is enabled.
2. The game is either explicitly included in Game Options or matches one of your managed platform groups.

Refresh still requires a valid Exophase login.

When Exophase claims a game, the data still lands under its platform group. That keeps provider-based views grouped under Steam, GOG, Epic, Battle.net, EA, Google Play, Apple, PlayStation, Xbox, Ubisoft, or RetroAchievements instead of creating a separate Exophase summary bucket.

## Per-Game Exophase Override

Game Options includes a per-game Exophase override for edge cases.

- The visible control still says **Exophase Game ID Override**.
- In practice, the value is the Exophase slug.
- The field can show the auto-detected slug as a placeholder, and the current saved override is shown below the field.

## Slug Resolution Order

Exophase resolves slugs in this order:

1. Per-game Exophase override from Game Options.
2. Cached slug.
3. Exophase search using normalized game name plus platform token.

If no confident slug is found, the refresh still records the game context so provider grouping stays stable.

## Common Setup Flow

1. Enable the provider.
2. Log in before you expect Exophase refreshes or Exophase manual linking to work.
3. Check only the platform groups you actually want Exophase to manage.
4. Use Game Options for one-off include choices or per-game Exophase overrides when a single game needs different behavior.

## Related Docs

- [Game Options overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Enabling Exophase is not enough by itself. Refreshes and Exophase manual linking still need a valid login.
- Rarity enrichment toggles in RPCS3, ShadPS4, Xenia, and Xbox settings require a valid Exophase login.
- Managed platforms control automatic claiming. You can still force individual games through Exophase from Game Options.
- Provider-based lists stay grouped under the effective platform bucket, not under a separate Exophase bucket.
- Per-game Exophase overrides use slugs in practice, not numeric IDs.






