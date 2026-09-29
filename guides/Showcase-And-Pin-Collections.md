# Showcase and Pin Collections

Showcase is the third tab in the PlayniteAchievements Overview window. It supports named dashboard pages built from responsive widgets. The same widgets can also be added individually through the StartPage extension.

## Pin collections

Achievement pins and game pins use separate named collections. An achievement or game may be present in several collections, but it appears only once within any single collection.

To manage membership, open the context menu on one of your achievement rows or a PlayniteAchievements game-summary row and select **Pin to Showcase**:

- Select a collection row to add or remove the current item. A check mark shows its current membership.
- Select the pencil beside a collection to rename it. Names are trimmed, cannot be empty, and must be unique for that pin type regardless of capitalization.
- Select the trash button to clear the protected Default collection or to confirm deletion of another collection.
- Select **New Collection…** to name a collection. The current item is pinned into it immediately.

Friend-owned achievement and game-summary rows cannot be pinned. Showcase does not add an action to Playnite's native library-game context menu; pin games from PlayniteAchievements game-summary rows instead.

There is always one protected Default collection for achievements and one for games. Default collections may be renamed or cleared, but cannot be deleted. If a widget refers to a collection that no longer exists, it displays Default. Deleting any other collection also switches affected widgets to Default.

## Selecting a collection in a widget

Open a widget's options and choose **Pin collection** for any of these collection-aware sources:

- Pinned Achievements
- Favorite Games when its source is Showcase Pins
- Icon Mosaic when its source is Pinned
- Game Mosaic when its source is Pinned

Favorite Games and Game Mosaic ignore pin collections while their source is Playnite Favorites.

## Mosaic sources and sort

The Mosaic widget has a **Mode** option that switches it between Achievements and Games, and each mode has its own **Source** list.
Achievement mode offers Recent achievements, Rarest achievements, Capstone achievements, Pinned achievements, and Unlock next; the Capstone achievements source shows your unlocked capstone achievements, newest unlock first.
Game mode offers Completed games, All games, Pinned games, Playnite favorites, and Finish next.

Each mode also has **Sort By** and **Sort Direction**.
Achievement mode sorts by Default, Unlock Time, or Rarity, and game mode sorts by Default, Last Unlock, Last Played, Total, Progress, or Name.
Default keeps whatever order the chosen Source produced, so a mosaic left on Default looks exactly as it did before the sort options existed.
Sort Direction chooses Descending or Ascending and applies to every mode except Default.

The two modes share one stored sort option, so switching a mosaic between Achievements and Games leaves it on Default until you pick a sort belonging to the new mode.

## Control bars

**Show Control Bar** adds a search and filter bar above a mosaic, the same bar the grid widgets offer.
In achievement mode it has a search box and a **Platform** dropdown; in game mode it also has the Progress and Activity dropdowns of the game grids.
The bar filters the whole source before the mosaic's count applies, so a search can find tiles beyond the ones shown before searching, and the sort then arranges what matched.
Each widget saves its own search and filter choices, so they come back after restarting Playnite, and they also carry through the bar being hidden, a change of mode or source, and leaving the Showcase and coming back; the filters stay in effect while the bar is hidden.
Grid widgets keep their control bar choices the same way.
The **Platform** dropdown lists every provider and platform in your library, not only the ones the widget currently shows, so a platform can be picked before any of its games or achievements appear there.

The Pinned Achievements and Recent Achievements grids also have a **Platform** dropdown in their control bar, which filters achievements by the provider and platform of the game they belong to.
In any control bar, pressing Enter in the search box applies the search immediately and leaves the box.

## Time windows

The Timeline, Scores, and Activity Calendar widgets, and the **Played within** filter described below, share one time window picker.
It offers preset chips for the last seven days (**7D**), month (**1M**), three months (**3M**), six months (**6M**), year (**1Y**), and **All**, and, in the widget settings dialogs, a **From** and a **To** date picker on the line below the chips (the labels are tooltips).
A blank picker shows a dash. Leaving **To** blank means up to today (the range then reads "… – Today"), so the window rolls forward at midnight; leaving **From** blank starts the window at your earliest recorded unlock; **Clear** returns to All, and picking any preset chip clears the dates.
**From** must be on or before **To**, otherwise an inline error appears, and dates after today cannot be picked.
The earlier **14D** preset is gone; a widget already set to 14 days keeps that window until you change it.

The Timeline widget, the Scores widget's score-over-time line, and the Activity Calendar all take their window from the **Range** option in their settings dialogs; the widgets themselves carry no controls.
The Timeline settings dialog also has a **Granularity** option (Automatic, Day, Week, or Month) for the width of its bars; an entry that cannot fit the chosen window is greyed out, and the widget falls back to the next wider unit on its own.
Under Automatic the bars group unlocks by day, week, month, quarter, or year depending on the window length, aiming for about 24 bars, with weeks starting on Monday.
Axis labels sit on calendar boundaries such as Mondays, month starts, quarter starts, and January; hovering a bar shows its full date or date range; the Y axis uses whole-number gridlines; and a window with no unlocks reads *No unlocks in this period* rather than showing a blank chart.
The Timeline and the Activity Calendar count unlocks by your local calendar day rather than the UTC date, so an unlock late in the evening no longer appears on the next day.
Clicking a day in the Activity Calendar opens a list of the achievements unlocked that day, in unlock order, each with its game and time; clicking a row opens that achievement in the View Achievements window, right-clicking a row opens the achievement menu, and clicking anywhere else or pressing Escape closes the list.
The Overview window's **Achievements Over Time** chart uses the same picker and grouping; see [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display).

## Unlock next and Finish next

Every other mosaic source shows achievements you have already earned.
Unlock next is the exception: it fills the mosaic with *locked* achievements worth going after, and Finish next does the same for games, showing the unfinished games closest to being done.

Unlock next replaces Sort By and Sort Direction with **Hunt for**, because the choice decides which achievements are offered rather than only the order they appear in:

- *Next in line* takes the next achievement in each game's own list, following your custom achievement order where you have set one.
- *Easiest to get* takes the achievements the largest share of players have already unlocked. Achievements with no known global percentage are never treated as easy.
- *Closest to completion* leads with the games nearest to being finished.

Three more options apply to Unlock next:

- **Played within** restricts it to games whose last play session falls inside a time window: the last week, month, three months, or year, your whole library (All), or a custom **From**/**To** range chosen with the time window picker described above, in which case the game's last-played day must fall inside that range. It defaults to the last month, so a newly added widget is about what you are playing now. A game Playnite has never recorded a play session for is excluded by any window other than All.
- **Most per game** caps how many tiles a single game contributes, so one long grind cannot fill the mosaic. It defaults to one per game.
- **Include hidden achievements** brings secret achievements in. They still respect your global hidden-achievement settings, so they stay masked unless you have chosen to reveal hidden achievements everywhere.

Finish next offers the same Played within filter, including the custom range, and it applies to the Icon Mosaic in both modes as well as to the Achievements Grid's Unlock next source and the Game Summaries Grid's Finish next source.

Two things worth knowing.
Unlock next draws from a bounded pool the plugin builds from your most recently played and closest-to-completion games, so "easiest to get" means easiest among those games rather than across your entire library.
And if you have turned locked achievement icons off in the display settings, these tiles render as hidden icons like locked achievements do everywhere else.

## Screenshot viewer info panel

The Screenshot Slideshow widget can show the details of the achievement a screenshot was taken for, next to the image.
**Info panel** is off by default and otherwise docks the panel to the **Left**, **Right**, or **Bottom** of the image.

The panel shows the achievement's icon, name, description, and game, along with its unlock time, rarity, category path, type, points, and trophy type.
Fields your platform does not provide are left out rather than shown empty, so a Steam screenshot shows no points or trophy row while a PlayStation one shows both.
Hidden achievements stay masked in the panel exactly as they do elsewhere.
While the panel is showing the achievement's name, the caption under the image drops it so the two do not repeat each other.

Left and Right read as one tall column beside the image.
Bottom instead puts the icon and name in their own column and spreads the remaining fields across two columns next to it, so the strip reads across rather than down and stays shallow.

The panel takes a share of the widget and hides itself on a tile too small to leave the image usable, so a small screenshot widget keeps behaving as it always did.

Screenshots are matched to achievements by the game and achievement name they were filed under.
An achievement renamed since its screenshot was taken, or one whose game has left your library, still shows its name and game but none of the remaining details.

The widget's **Fit** option also defaults to Fit rather than Fill, so a screenshot is shown whole instead of being cropped to the frame.
Existing widgets keep whichever fit they were already set to.

## Independent widget instances

Pinned Achievements and Favorite Games allow multiple placements in Showcase and multiple StartPage instances. Each placement stores its own display mode, visible columns, column widths/order, and selected collection. Changing one instance does not change another instance's grid presentation.

Pin, unpin, reorder, collection rename, clear, and delete actions are saved immediately and refresh all open Showcase and StartPage instances. Reordering or removing a pin affects only the collection selected by that widget.

## Showcase layout basics

Use **Edit layout** to select blocks, assign widgets, split or merge regions, and drag widgets to move or swap targets. Dashboard pages can be created from blank, analytics, or collection templates and may be duplicated, renamed, reordered, reset, or deleted. Controller bumpers switch between pages.

A duplicated page is fully independent of its source: every widget on the copy, including a profile card's name, subtitle, avatar, background, and links, is edited on its own. Pinned grids and mosaics on the copy keep pointing at the same pin collection as the original, since collections are shared across the whole showcase.

## Profile card images

The avatar and background you pick for a profile card are copied into the extension's data folder (`showcase\images`), so moving or deleting the original file does not break the card. Files are named by their content; two cards that use the same image share one copy, and a copy is removed once no card refers to it.

## Exporting and importing pages

**Export page** writes the current page to a `.pashowcase` file holding the layout, each widget's appearance settings, and the background image of any profile card on the page. Pin collections, search and filter state, and a profile card's name, subtitle, avatar, and links are left out so the file carries no account details. **Import page** adds the file's page after the current one under fresh ids, points pinned widgets at your default collections, and stores the bundled background images in your own `showcase\images` folder. A file exported by a newer version of the extension is refused with a message asking you to update.
