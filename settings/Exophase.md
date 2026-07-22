## What this tab does

The Exophase tab controls how Exophase claims games and how Exophase-backed data is presented in the plugin.

In practice:

- Exophase is the data source when it claims a game.
- The game is still grouped under the effective platform provider, such as Steam, Battle.net, Google Play, Apple, EA, Xbox, Ubisoft, or RetroAchievements.
- Signing in is required for Exophase tracking and Exophase manual linking.

## Options

- **Enable this platform**: Turns the Exophase provider on or off.
- **Exophase auth card**: Shows whether the current Exophase session is ready.
- **Sign in**: Starts the Exophase sign-in flow.
- **Check**: Verifies the current Exophase session.
- **Sign out**: Clears the stored Exophase session.
- **Managed Platforms**: Chooses which platform groups Exophase should auto-claim. The current UI exposes Steam, PlayStation, Xbox, GOG, Epic Games, Battle.net, EA, Google Play, Apple, Ubisoft, and RetroAchievements.

## How claiming works

Exophase can take over a game when all of the following are true:

1. Exophase is enabled.
2. The game is either explicitly included in Manage Achievements or matches one of your managed platform groups.
3. The Exophase session is valid.

When Exophase claims a game, the data still lands under its platform group. That keeps provider-based views grouped under Steam, GOG, Epic, Battle.net, EA, Google Play, Apple, PlayStation, Xbox, Ubisoft, or RetroAchievements instead of creating a separate Exophase summary bucket.

## Per-game Exophase override

Manage Achievements includes a provider override for edge cases.

- Choose **Exophase** in [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides) to force a single game through Exophase.
- The override value accepts an Exophase game ID or slug.
- Unchecked managed platforms can still be included one game at a time through Manage Achievements.

## How friend refreshes work

Exophase friend data comes from Exophase's public JSON API rather than page scraping:

- Each refresh renders the friend's profile page once to resolve their numeric profile ID (and refresh their display name and avatar), then fetches their full game library through the paginated games-list API. Every game row carries earned/total counts, so unlock hints are available for all games, not just the ones the profile page happened to render a progress badge for.
- Per-game unlocks come from the earned-awards endpoint with exact unlock timestamps, matched to achievement definitions by stable award IDs. Matching no longer depends on display names, so friends using a different Exophase language work correctly.
- Achievement schemas (names, descriptions, icons, rarity) are fetched from the game page once per game and shared across all friends. Full and selected-game refreshes re-fetch schemas for every discovered game, which also refreshes rarity percentages; lighter scopes reuse the cached schema. The refresh commands in the Friends overview force a schema re-fetch on demand.
- If a friend owns several trophy lists for the same game (for example PS4 and PS5 versions), the list with the most unlocks is merged onto your library entry and the other list is shown as a separate friend-only game.

## Common setup flow

1. Enable the provider.
2. Sign in before you expect Exophase refreshes or Exophase manual linking to work.
3. Check only the platform groups you actually want Exophase to manage automatically.
4. Use Manage Achievements for one-off include choices or per-game Exophase overrides when a single game needs different behavior.

## Related docs

- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Enabling Exophase is not enough by itself. Refreshes and Exophase manual linking still need a valid sign-in.
- Metadata toggles in EA, RPCS3, ShadPS4, Xenia, and Xbox settings require a valid Exophase sign-in.
- Apple, Google Play, and Ubisoft are configured here, not in standalone settings pages.
- Provider-based lists stay grouped under the effective platform bucket, not under a separate Exophase bucket.
