This page explains how achievement data is fetched: the refresh modes, where each is started, the Custom Refresh dialog, friend refreshes and the progress window.

## What a refresh does

A refresh asks each enabled, signed-in platform for the achievements of the targeted games and stores the result.
Platform enablement and sign-in are set on the Platforms tab (see [Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Settings)); a game is only refreshed by a platform that can serve it.
The first refresh of a game records its current state and shows no notifications, so already-earned achievements do not fire a backlog.
A refresh never removes an unlock already recorded, even when the platform reports it as locked again, so playing offline or resetting stats on the platform cannot make old unlocks notify again.
To start a game over from the platform's current state, use **Clear Platform Data** from the game's Maintenance submenu or the Clear button on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#status-and-actions) tab, then refresh it; **Clear Metadata** refreshes the game by itself so its metadata sources are searched again.
Games excluded from refreshes, through the Overview tab's Game Exclusion dropdown, the game menu, or a saved Playnite filter selected on the General tab's Sync & Updates page, are skipped by the bulk modes.

## Linked files

A refresh reads the [linked files](https://github.com/justin-delano/PlayniteAchievements/wiki/Linked-Files) of the games it covers once its platform work is done: a library-wide refresh reads every linked game, and a refresh of named games reads those.
A linked file is also read when its game stops.
On custom achievements and custom-tracked games a linked file decides the rows it contains, so it can lock an achievement it lists as locked; on a platform's achievements it only adds unlocks.

## Quick modes

| Mode | Targets |
|---|---|
| Recent | The last N played games, with N set by **Recent Games to Refresh** on the General tab's Sync & Updates page |
| Full | The whole library |
| Installed | Installed games |
| Favorites | Playnite favorites |
| Selected | The games selected in the Playnite library |
| Missing | Games with no cached achievement data |
| Single | One game |

Where each is started:

- Playnite's main menu: **Recent Refresh**, **Full Refresh**, **Installed Refresh**, **Favorites Refresh**, **Selected Refresh**, **Missing Refresh** and **Custom Refresh...**.
- The [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window) header dropdown: Recent, Full, Installed, Favorites, Single, Missing and Custom, starting on **Default Overview Refresh Mode**.
- The Playnite game menu: **Refresh Game** for one game and **Refresh Selected Games** for several.
- The first-time landing page: **Begin Refresh** with a mode dropdown that defaults to Installed.
- Game row menus, the Manage Achievements Overview tab's **Refresh** button and the View Achievements summary row menu all refresh a single game.

Bulk modes follow two settings in the Sync & Updates Advanced expander, **Include hidden games in bulk refreshes** and **Include unplayed games**, both on by default.

## Custom Refresh dialog

**Custom Refresh...** builds a one-off refresh from these sections:

- **Presets**: **Load**, **Save**, **Save As** and **Delete** named presets. Selecting a preset applies it, and Load re-applies it after you have changed options.
- **Platforms**: choose which platforms take part; each shows Ready, disabled or not authenticated. Apple and Google Play are served by Exophase and are not separate choices.
- **Game Scope**: **All games**, **Installed**, **Favorites**, **Recent**, **Library selected**, **Missing** or **Explicit only**.
- **Override recent limit** replaces the Recent Games to Refresh count for this run, and **Override include unplayed** replaces the unplayed-games rule for the playtime-filtered scopes.
- **Include / Exclude Games**: search your library and add games to the include or exclude list. Explicit only refreshes the include list alone.
- **Execution**: **Respect user exclusions**, **Explicit includes bypass user exclusions** and **Override parallel platform execution**.

A summary line reports the chosen platforms and the estimated number of targets.
Scoped runs follow the hidden-games setting, while explicit includes and Library selected can still refresh hidden games.
If the dialog reports that no platforms or no games match, change the targeting rather than re-running the same request.

## Friend refreshes

Friend refreshes run separately from your own and are started from the Friends view header dropdown or a friend row's **Refresh Friend** (see [Friends Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends-Overview)).
The scopes are:

- **Recent**: games friends have played recently; with unowned games enabled this includes unowned games they have played.
- **Full**: every game a friend has played, including unowned ones. It is offered only while **Include unowned games in refresh** is on in [Friends](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends) settings; with it off, every friend refresh is limited to games in your library.
- **Shared**: games both you and the friend own.
- **Installed**: your installed games.
- **Selected Game**: the game selected in the Friends view.
- **Custom**: opens the **Custom Friends Refresh** dialog with Platforms, a Scope of Recent, Full, Shared or Installed, a Friends list and a Shared Games list. Leaving a list unselected includes everything, and selections narrow the scope.

Friends marked **Skip Full Scans** in Friends settings stop having new unowned games discovered by bulk runs, though refreshing such a friend directly still runs a full scan.

## Progress window

A running refresh opens a progress window with the current message, a percentage and a note that you can still check progress in the Overview.
**Hide** closes the window while the refresh continues, and **Cancel** stops the refresh.
While it is hidden, the game and main menus offer **[Refresh in Progress]** with **View** to reopen it and **Cancel** (see [Menus and Hotkeys](https://github.com/justin-delano/PlayniteAchievements/wiki/Menus-And-Hotkeys)).
When the refresh finishes, the window offers **Continue** and **View Achievements**.

## Automatic refreshes

Periodic background refreshes, in-game polling and friend background refreshes are configured on the General tab's Sync & Updates page (see [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General)); a background refresh notifies only when a platform fails or needs to be signed in again.
