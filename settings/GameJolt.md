## What this tab does

The Game Jolt tab handles your Game Jolt sign-in and tracks Game Jolt trophies (achievements) for the games the plugin can match to a Game Jolt game ID.

Signing in is required.
Game Jolt exposes nothing without a session, so only your own unlocked trophies are ever read.

## Options

- **Enable this platform**: Turns Game Jolt tracking on or off.
- **Game Jolt auth card**: Shows whether the current Game Jolt session is ready.
- **Log in**: Opens an in-plugin browser window where you sign in to Game Jolt. Authentication is cookie-based, so there is no API key to enter.
- **Check**: Verifies the current Game Jolt session.
- **Sign out**: Clears the stored Game Jolt session.

## Which games are tracked

Game Jolt trophies are read for two kinds of games:

- Games imported by the separate **Game Jolt Library** Playnite plugin, whose Playnite `GameId` is already the numeric Game Jolt game id.
- Any other game you give a manual Game Jolt game ID through [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides). The override value accepts a numeric Game Jolt game ID and wins over the library plugin's id when both are present.

## What the data looks like

Each refresh reads the full trophy list for the game plus your complete set of unlocked trophies.
Rarity comes from Game Jolt's real global unlock percentage for each trophy, the same percent-based rarity tiers used by Steam and Exophase.
The trophy tier (Bronze, Silver, Gold, or Platinum) is shown as the trophy type.

There is no friends support for Game Jolt.

## Common setup flow

1. Enable the platform.
2. Use **Log in** and sign in to Game Jolt in the browser window.
3. Confirm the auth card, then refresh the games you want to import.
4. For a game that is not from the Game Jolt Library plugin, set its numeric Game Jolt game ID in Manage Achievements -> Overrides before refreshing.

## Related docs

- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Enabling Game Jolt is not enough by itself. Refreshes need a valid sign-in.
- Only your own unlocked trophies are read. Game Jolt does not expose achievements for anyone without a session.
- A game that is neither from the Game Jolt Library plugin nor given a manual Game Jolt game ID cannot be matched, so it will not import trophies.
- The manual override expects the numeric Game Jolt game ID, not a slug or URL.
