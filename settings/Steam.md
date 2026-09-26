## What this tab does

The Steam tab turns Steam scanning on or off and manages the Steam web authentication session used for achievement refreshes.

## Options

- **Enable this platform**: Turns Steam scanning on or off.
- **Use SteamHunters for Categories**: When enabled, Steam refreshes use SteamHunters groups to fill official achievement category labels and category types, and DLC categories get default category art from the Steam store (replaceable per game in Manage Achievements). A SteamHunters group tied to a Steam DLC types its achievements as `DLC`; a group without one is a post-launch game update, whose achievements are typed as `Base|Update` because an update is free content added to the base game. Ungrouped base-game achievements stay `Base`. Base-game achievements that SteamHunters players have tagged Multiplayer are typed `Base|Multiplayer` and keep the base category label. SteamHunters only reports this tag for base-game achievements, so multiplayer achievements added by DLC or updates are not marked. Achievements SteamHunters moderators mark unobtainable (for example achievements tied to shut-down servers or removed features) are also typed `Unobtainable`; achievements SteamHunters lists as broken but obtainable or conditionally obtainable get no extra type, since they can still be earned.
- **Steam auth card**: Shows whether the current Steam session is valid.
- **Sign in**: Starts the Steam sign-in flow.
- **Check**: Verifies the current Steam session.
- **Sign out**: Clears the stored Steam session data.

## Common setup flow

1. Enable the platform.
2. Click **Sign in** and finish the Steam sign-in flow.
3. Use **Check** to verify the session.
4. Run a refresh after the auth card verifies.

## SteamHunters category art

When **Use SteamHunters for Categories** is enabled, a library refresh downloads one default banner for each DLC category (the categories SteamHunters ties to a Steam DLC), taken from the DLC's Steam store page.
Base-game and update categories get no downloaded art and fall back to the game's own cover or icon, following the display option for categories without art.
Downloaded banners are saved per game, reused on later refreshes, and fetched again after you clear cached images.
Friend refreshes never download them.
Category Art you set per game in [Manage Achievements → Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) always overrides these defaults.

## Friends

Steam friend tracking is configured on the [Friends](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends) settings tab, not here.
That tab discovers Steam friends, adds and merges accounts, and controls whether friend refreshes may scan games you do not own.

## In-game detection

While a Steam game runs, unlocks are read from the Steam client's own local stats file rather than the web, so they are noticed within a second and without a network round trip.

A remote read runs alongside it on the **Poll Interval** you set, covering the cases the local file cannot: a Steam install the plugin cannot locate, a game that has never written stats locally, or a stats file that stops updating mid-session. Games with no readable local stats are served by that remote read alone.

Note that Steam records an achievement's unlock time when the game marks it, but only writes the file — and pops the overlay — when the game commits it. Most games do both at once; one that defers the commit can leave a gap of minutes between the two. The plugin log's `[SteamAch] In-game tracking for '<game>'` line at game start says which path is in use.

## Related docs

- [Manual settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Steam manual tracking and Steam refreshes both depend on the Steam session being valid.
- If Steam starts returning private, unavailable, or signed-out achievement pages, sign out and sign in again.
