## What this tab does

The Manual Tracking tab links a Playnite game to an external achievement source and lets you store your own unlock state and unlock times. You can search Steam and Exophase for a source game to link.

## What the controls do

- **Manual Source**: Chooses which manual source you want to search.
- **Search box and results grid**: Finds source games to link against the current Playnite game.
- **Next**: Moves from search into the edit stage, where the linked game's achievement list loads for editing.
- **Unlock grid**: Lets you mark achievements unlocked or locked.
- **Unlock time editor**: Lets you store a date and time for unlocked achievements.
- **Select All / Deselect All**: Marks every achievement in the linked list unlocked or locked at once.
- **Filter achievements**: Narrows the edit grid when a linked game has a long list.
- **Save**: Writes the manual unlock state and timestamps.
- **Unlink Manual Tracking**: Removes the current manual link.

## What persists across cache clears

- The manual link itself persists.
- Stored unlock states and manual unlock times persist.
- Unlinking removes the manual link and the manual unlock-time data tied to it.

## How manual games display their provider

- A manually tracked game derives its display provider from the linked source.
- A Steam manual link displays with Steam's provider name, icon, and color.
- An Exophase manual link resolves the platform from the Exophase slug, so for example a `-steam` slug displays as Steam, `-ps5` as PlayStation Network, `-xbox-360` as Xbox, and `-uplay` as Ubisoft.
- If no platform can be resolved from the link, the game keeps displaying as Manual.
- The derived platform is where the game appears in overview and sidebar provider grouping and filters, theme provider grouping, and unlock notifications.
- The game is still tracked as a manual link, so refreshing, this tab, and unlinking work the same way.
- Existing manual links pick this up automatically on their next refresh. No user action is needed.

## How it interacts with settings

- The [Manual settings page](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual) controls whether the manual provider is enabled at all.
- **Enable Manual Tracking Override** decides whether manual tracking is allowed to replace official provider data for games that already have support.
- **Require Exophase Authentication** controls whether new Exophase manual links use your Exophase sign-in and whether localized Exophase text is guaranteed.
- Steam-related manual workflows can depend on the Steam setup being complete enough to fetch schema data.

## Related docs

- [Manual settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)

## Gotchas

- This is per-game data. Linking one game does not change the rest of the library.
- Manual tracking can replace cached achievement data from another provider when manual override is enabled.
- If you use Exophase as the manual source with authentication disabled, the link can still work, but localized text is not guaranteed.
- Manual games linked to Exophase before the achievement key-format change (legacy name-based keys to stable id-based keys) resolve unlock state through a shared resolver used by both refreshes and this tab's editor, so previously-linked games show and persist as unlocked instead of appearing locked.
- If a linked source has no achievements, the edit stage cannot build anything useful.
