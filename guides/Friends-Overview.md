This page describes the Friends view of the Overview window and the Friends' Achievements window, for anyone tracking friends' progress alongside their own.
Friends features are on by default and controlled by **Enable Friends Features** on the General tab; which friends are tracked, merged or ignored is set on the [Friends](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends) settings tab.

## The Friends view

The Friends view is the second view of the [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window).
Its header has its own refresh dropdown offering Recent, Full, Shared, Installed, Selected Game and Custom; Full appears only while **Include unowned games in refresh** is on in Friends settings.
The scopes are explained on [Refreshing](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing).
The view stacks a friend list, a game list and, once both a friend and a game are selected, their achievements.

### Friends grid

The friend list shows each friend with avatar, name and counts.
Its control bar has a search box, a **Favorites** toggle that keeps only favorite friends, and **Sort By**, and its Filters panel holds a **Platform** multi-select that filters by the friend's platform; control bars work as described on [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window#control-bars).
Friends marked as favorites in Friends settings carry a star in a star column that collapses when no listed friend is a favorite.
Selecting a friend scopes the Games grid to that friend.

Right-clicking a friend offers:

- **Refresh Friend** refreshes that friend now.
- **Ignore Friend** deletes the friend's cached data and skips them during friend refreshes; the item reads **Unignore Friend** for an ignored friend.
- **Clear Friend** deletes the cached data, which is fetched again on the next friend refresh.

### Games grid

The game list shows the games your friends have played, for all friends or for the selected friend.
Its control bar has a search box and **Sort By**, and its Filters panel holds **Platform** and **Ownership**, with **Owned** and **Unowned**.
Selecting a game scopes the friend list to that game.

Right-clicking a game offers a refresh and the mapping actions **Map to Playnite Game**, **Change Playnite Mapping** and **Clear Playnite Mapping**, which tie a friend's game to a game in your library when the two are not matched on their own.
A Playnite game on a different platform than the friend's game is refused.
A game in your library also gets the Maintenance submenu of the Playnite game menu (see [Menus and Hotkeys](https://github.com/justin-delano/PlayniteAchievements/wiki/Menus-And-Hotkeys)), and an unowned game gets **Clear Platform Data**, which deletes that game's cached data for every friend after a confirmation.

### Selection titles

When a game is selected the friend list is titled with that game, and when a friend is selected the game list is titled with that friend; each title ends in a clear button.
With both selected, the achievements section is headed with both names and a clear button that clears both selections.

### Pair view

The pair view lists the selected friend's achievements in the selected game.
Its control bar has **Compare**, **Unlocked**, **Locked** and **Hidden** toggles, shown when the grid has rows in both states, and **Sort By**, and its Filters panel holds **Rarity** and **Trophy**.
The toggles are remembered across selections and Playnite restarts.
**Rarity** lists the four tiers and **Capstone**, which keeps only the capstones among the chosen tiers or every capstone when no tier is chosen; **Trophy** appears only when the game has trophy grades.
Compare lists the other friends with data for the game and, when the game is in your library with cached progress, you as the first entry, labelled with your platform username for that platform or **Me**.
Picking an entry overlays their avatar and unlock date, or a dimmed Locked label, as a second row in each Unlocked cell under the selected friend's avatar; picking the same entry again clears it.
Compare is also on the achievements grid with only a friend selected, only a game selected, or nothing selected, where it lists the other friends (those with data for the game when one is selected) and you, and the second row sits under each row's own friend on the unlocks of games the compared side has data for.
Each of the four views remembers its own pick across selections and Playnite restarts; where that entry is not on offer, Compare still shows it selected and draws no second row.
Completion glow appears only in grids scoped to a single friend.
Details of achievements you have not earned yourself stay masked on friend rows until **Show friend spoilers** is on (Display tab, Spoilers page).

## View Friends' Achievements window

**View Friends' Achievements** in the Playnite game menu opens a window for one game.
A friends list pane titled with the game sits on the left.
The summary row above the achievements shows all friends aggregated or, once a friend is selected, that friend, and its right-click menu matches the [View Achievements window](https://github.com/justin-delano/PlayniteAchievements/wiki/View-Achievements-Window) summary row without View Captures.
When a friend is selected, the achievements grid offers a **Categories** toggle with a breadcrumb, shows **Avatar** and **Friend** columns, and carries the same Compare filter as the pair view; the header shows the friend's name with a clear button.
With no friend selected, Compare lists every friend with data for the game and you, and the all-friends view and the selected-friend view each remember their own pick.
Achievement grids with a **Friend** column sort by friend name from its header or from **Sort By**.
Friend rows cannot be pinned to the Showcase and never show a Captures column.
