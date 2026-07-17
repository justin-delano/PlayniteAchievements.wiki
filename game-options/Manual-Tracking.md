## What This Tab Does

The Manual Tracking tab links a Playnite game to an external achievement source and lets you store your own unlock state and unlock times. The current manual-source layer includes Steam and Exophase-backed search sources.

## What The Controls Do

- **Manual Source**: Chooses which manual source you want to search.
- **Search box and results grid**: Finds source games to link against the current Playnite game.
- **Next**: Moves from search into the schema refresh and edit flow.
- **Unlock grid**: Lets you mark achievements unlocked or locked.
- **Unlock time editor**: Lets you store a date and time for unlocked achievements.
- **Unlock All / Lock All**: Bulk edits the current linked schema.
- **Filter achievements**: Narrows the edit grid when a linked game has a long list.
- **Save**: Writes the manual unlock state and timestamps.
- **Unlink Manual Tracking**: Removes the current manual link.

## What Persists Across Cache Clears

- The manual link itself persists.
- Stored unlock states and manual unlock times persist.
- Unlinking removes the manual link and the manual unlock-time data tied to it.

## How Manual Games Display Their Provider

- A manually tracked game derives its display provider from the linked source.
- A Steam manual link displays with Steam's provider name, icon, and color.
- An Exophase manual link resolves the platform from the Exophase slug, so for example a `-steam` slug displays as Steam, `-ps5` as PlayStation Network, `-xbox-360` as Xbox, and `-uplay` as Ubisoft.
- If no platform can be resolved from the link, the game keeps displaying as Manual.
- The derived platform is where the game appears in overview and sidebar provider grouping and filters, theme integration provider buckets, and unlock toasts.
- Internally the game still belongs to the manual provider, so refresh targeting, this tab, and unlink flows are unchanged.
- Existing manual links pick this up automatically on their next refresh. No migration or user action is needed.

## How It Interacts With Settings

- The [Manual settings page](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual) controls whether the manual provider is enabled at all.
- **Enable Manual Tracking Override** decides whether manual tracking is allowed to replace official provider data for games that already have support.
- **Require Exophase Authentication** controls whether new Exophase manual links use your Exophase sign-in and whether localized Exophase text is guaranteed.
- Steam-related manual workflows can depend on the Steam setup being complete enough to fetch schema data.

## Related Docs

- [Manual settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)

## Gotchas

- This is per-game data. Linking one game does not change the rest of the library.
- Manual tracking can replace cached achievement data from another provider when manual override is enabled.
- If you use Exophase as the manual source with authentication disabled, the link can still work, but localized text is not guaranteed.
- If a linked source has no achievements, the edit stage cannot build anything useful.
