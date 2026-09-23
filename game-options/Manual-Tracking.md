## What manual tracking does

Manual tracking links a Playnite game to an external achievement source so the plugin can list that source's achievements against the game, and lets you keep your own unlock state and unlock times for them.
You can search Steam and Exophase for a source game to link.

There is no Manual Tracking tab.
Linking is started from the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab's header, and the unlock state of a linked game is edited in the Editor grid like any other achievement data.

## Where the controls are

The Editor tab's header carries them:

- **Manual Tracking**: opens the link wizard in its own window. The same button relinks a game that already has a link.
- **Unlink Manual Tracking**: shown for a linked game, and removes the current link.
- **Provider**: shown for a linked game, and chooses which platform the game displays as.

The **Manual Tracking** button is offered under the same rule the navigation rail used for the old tab.
A game that already has a link always qualifies, so a linked game can always be relinked or unlinked whatever its active provider is.
Without a link, the button appears when **Enable Manual Tracking Override** is on, or when the game is not excluded and has either no cached achievements or no cached data from a non-manual provider.

## The link wizard

The wizard is a window, not a tab, and it covers only the linking:

- **Manual Source**: chooses which manual source to search.
- **Search box and results grid**: finds source games to link against the current Playnite game.
- **Next**: commits the link and runs the refresh that fetches the source's achievements.
- **Cancel**: abandons the search or the running refresh.

The link is persisted as soon as the refresh confirms usable schema data, and the window closes at that point.
The Editor grid then holds the linked game's achievements.

## Recording unlocks

Unlock state and unlock times for a linked game are edited in the Editor grid.
A manually tracked game's rows own their unlock state, which is what makes the **Unlocked** column editable on them where it is not on a real provider's rows, and the **Unlock time** column stores a date and time for each unlocked achievement.
**Select All** and **Deselect All**, the search box, and the four filter drop-downs all narrow the grid first, so a long list can be worked through in pieces.

Edits are saved as they are made, and the link is re-projected onto the game's cached data so counts, summaries and themes see the unlocks without a provider refresh.

The row options menu in the achievement views also offers **Unlocked** on a locked achievement of a manually tracked game, for recording a single unlock without opening the window.

## What persists across cache clears

- The manual link itself persists.
- Stored unlock states and manual unlock times persist.
- The chosen display platform persists with the link, and travels with the game's custom data export and import.
- Unlinking removes the manual link, the manual unlock-time data tied to it, and the chosen display platform, so a fresh link starts at Default.

## How manual games display their provider

- A manually tracked game derives its display provider from the linked source unless you choose one yourself with the **Provider** dropdown in the Editor's header.
- A Steam manual link displays with Steam's provider name, icon, and color.
- An Exophase manual link resolves the platform from the Exophase slug, so for example a `-steam` slug displays as Steam, `-ps5` as PlayStation Network, `-xbox-360` as Xbox, and `-uplay` as Ubisoft.
- If no platform can be resolved from the link, the game keeps displaying as Manual.
- The derived platform is where the game appears in overview and sidebar provider grouping and filters, theme provider grouping, and unlock notifications.
- The game is still tracked as a manual link, so refreshing, relinking, and unlinking work the same way.
- Existing manual links pick this up automatically on their next refresh. No user action is needed.

## Choosing the display platform

- The **Provider** dropdown in the Editor's header overrides the detection above. Its first entry is **Default**, which keeps the derived platform, and the rest of the list is every achievement platform the plugin supports, listed by name.
- Choosing a platform changes display only. The link's source is unchanged, so achievement data still comes from the manual source you linked.
- This is the setting to reach for when an Exophase slug carries no recognizable platform and the game would otherwise stay labeled Manual, or when you want a manual link attributed to the platform you actually play the game on.

## How it interacts with settings

- The [Manual settings page](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual) controls whether the manual provider is enabled at all.
- **Enable Manual Tracking Override** decides whether manual tracking is allowed to replace official provider data for games that already have support.
- **Require Exophase Authentication** controls whether new Exophase manual links use your Exophase sign-in and whether localized Exophase text is guaranteed.
- Steam-related manual workflows can depend on the Steam setup being complete enough to fetch schema data.

## Related docs

- [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor)
- [Manual settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)

## Gotchas

- This is per-game data. Linking one game does not change the rest of the library.
- Manual tracking can replace cached achievement data from another provider when manual override is enabled.
- If you use Exophase as the manual source with authentication disabled, the link can still work, but localized text is not guaranteed.
- Manual games linked to Exophase before the achievement key-format change (legacy name-based keys to stable id-based keys) resolve unlock state through a shared resolver used by both refreshes and the editor, so previously-linked games show and persist as unlocked instead of appearing locked.
- If a linked source has no achievements, there is nothing for the editor to list.
- The **Provider** dropdown is not the same as the platform override on the [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides) tab. This one only changes how the game is displayed; that one forces which provider fetches the data.
