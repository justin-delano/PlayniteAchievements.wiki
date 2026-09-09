## What this tab does

The Manual Tracking tab links a Playnite game to an external achievement source and lets you store your own unlock state and unlock times. You can search Steam and Exophase for a source game to link.

## When the tab is shown

The tab stays in the navigation rail for any game that already has a manual link, whatever the game's active provider is and whether or not **Enable Manual Tracking Override** is on.
Without a link, the tab is shown when **Enable Manual Tracking Override** is on, or when the game is not excluded and has either no cached achievements or no cached data from a non-manual provider.
So a linked game keeps the tab that inspects, edits, or unlinks the link even after another provider becomes the game's active provider.

## What the controls do

- **Manual Source**: Chooses which manual source you want to search.
- **Search box and results grid**: Finds source games to link against the current Playnite game.
- **Next**: Moves from search into the edit stage, where the linked game's achievement list loads for editing.
- **Unlock grid**: Lets you mark achievements unlocked or locked.
- **Unlock time editor**: Lets you store a date and time for unlocked achievements.
- **Select All / Deselect All**: Marks every achievement in the linked list unlocked or locked at once.
- **Filter achievements**: Narrows the edit grid when a linked game has a long list.
- **Platform**: Chooses which platform the game displays as. It sits in the footer, between the manual source label and the Unlink button.
- **Save**: Writes the manual unlock state, timestamps, and the chosen display platform.
- **Unlink Manual Tracking**: Removes the current manual link.

## What persists across cache clears

- The manual link itself persists.
- Stored unlock states and manual unlock times persist.
- The chosen display platform persists with the link, and travels with the game's custom data export and import.
- Unlinking removes the manual link, the manual unlock-time data tied to it, and the chosen display platform, so a fresh link starts at Default.

## How manual games display their provider

- A manually tracked game derives its display provider from the linked source unless you choose one yourself with the **Platform** dropdown.
- A Steam manual link displays with Steam's provider name, icon, and color.
- An Exophase manual link resolves the platform from the Exophase slug, so for example a `-steam` slug displays as Steam, `-ps5` as PlayStation Network, `-xbox-360` as Xbox, and `-uplay` as Ubisoft.
- If no platform can be resolved from the link, the game keeps displaying as Manual.
- The derived platform is where the game appears in overview and sidebar provider grouping and filters, theme provider grouping, and unlock notifications.
- The game is still tracked as a manual link, so refreshing, this tab, and unlinking work the same way.
- Existing manual links pick this up automatically on their next refresh. No user action is needed.

## Choosing the display platform

- The **Platform** dropdown overrides the detection above. Its first entry is **Default**, which keeps the derived platform, and the rest of the list is every achievement platform the plugin supports, listed by name.
- The choice applies when you press Save. Canceling out of the edit stage discards it along with any other unsaved edits, and no refresh is needed for it to take effect.
- Choosing a platform changes display only. The link's source is unchanged, so achievement data still comes from the manual source you linked.
- This is the setting to reach for when an Exophase slug carries no recognizable platform and the game would otherwise stay labeled Manual, or when you want a manual link attributed to the platform you actually play the game on.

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
- The **Platform** dropdown is not the same as the platform override on the [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides) tab. This one only changes how the game is displayed; that one forces which provider fetches the data.
