This page describes the Overview window, the plugin's main view of your whole library, for anyone who wants to know what each panel, filter and menu in it does.

## Opening the window

- The **Playnite Achievements** sidebar item shows the Overview inside Playnite's main window.
- The top-panel button and the Ctrl+Alt+O hotkey open it as a separate window.
- In fullscreen mode, the main menu item **Achievements Overview** opens it.

The separate window never shows the first-time landing page; the sidebar shows it until setup is finished (see [First Setup](https://github.com/justin-delano/PlayniteAchievements/wiki/First-Setup)).

## Views

The window has an **Overview** view, a **Friends** view and a **Showcase** view, chosen at the top of the window.
Friends appears only while friends features are on, so the Showcase is the second view otherwise.
In fullscreen mode, the controller's left and right triggers move between the views, and on the Showcase the left and right bumpers change pages.
The Friends view is described on [Friends Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends-Overview) and the Showcase on [Showcase and Pin Collections](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections).

## Header refresh controls

The header holds a refresh mode dropdown and a **Refresh** button that becomes **Cancel** while a refresh runs; both are hidden on the Showcase view.
The dropdown offers Recent, Full, Installed, Favorites, Single, Missing and Custom, and starts on the mode set by **Default Overview Refresh Mode** on the General tab's Sync & Updates page.
Single refreshes the game selected in the Games grid.
Every mode is explained on [Refreshing](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing).

## Score cards

The header of the Overview view has two score cards, Collection and Prestige by default; **Score Cards** on the [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) tab's General page shows or hides each one.
Right-clicking a card and choosing **Widget settings** opens that card's settings dialog, and each card keeps its own settings:

- **Type**: Collection, Prestige or one of the points cards below (Collection for the first card, Prestige for the second).
- **Badge Position**: puts the rank badge or platform icon on the Left or Right (Left).
- **Show Total Points**: shows the points earned out of the total, or the points earned alone, while the bar fills by earned out of total either way (on); shown only for points cards.
- **Show Rarity Badges Below Progress Bar**: shows the unlocks per rarity tier of the card's platform games under the bar (off); shown only for points cards.
- **Icon for one game**: replaces the platform icon with the game's Cover or Game icon while the card's filters keep one game (Platform icon); shown only for points cards.
- **Platform**, **Game** and **Progress**: narrow the games a points card counts its points from, listing only the card's own platforms' games (all games); shown only for points cards.
- **Use Custom Rarity Colors**: draws the card in the **Badge colors** set on the Display tab instead of the shipped colors (off); shown only for Collection and Prestige.

Clicking the Collection or Prestige card opens the **Score System** dialog, which explains how each score is earned and how levels and tiers advance.

Collection and Prestige score your whole library, and each points card adds up one platform family's own points:

- **Collection** gives each unlock fixed points by its rarity tier.
- **Prestige** weights rare unlocks far above common ones.
- **Gamerscore** adds up the Gamerscore of your Xbox and Xenia games, including Xbox games tracked through Exophase.
- **Epic XP** adds up the XP of your Epic games.
- **RetroAchievements Points** adds up the points of your hardcore RetroAchievements unlocks.
- **PlayStation Points** adds up the points of your PSN, RPCS3, ShadPS4 and Vita3K games.
- **_Platform_ Points** adds up the points of one other platform, with one card per platform, custom providers included.

A points card shows the points earned out of the points its games hold, such as 10,000/40,000, with a bar filled to that share.
The platform's icon fills the card's height on the badge side, and the bar and points text are drawn in the platform's color from the Display tab's **Platform colors**, including after every point is earned.
A points card has no badge, rank or level and does not open the dialog.
The earned figure counts every unlocked point of each game in its family, and the total counts the points of every achievement in those games, unlocked or not; both include point values edited in Manage Achievements and the points of custom achievements.
A RetroAchievements achievement unlocked in softcore counts toward the total but not toward the points earned.
Custom-only games with no custom provider count toward no points card.
The **Type** picker always lists Gamerscore, Epic XP and RetroAchievements Points, plus every other points card your library has points to earn; a card already picked stays listed even when its total is zero.

Collection and Prestige each climb 25 ranks from Bronze V through Silver, Gold and Platinum to Master I, with 10 levels per rank.
Completing Master I earns a Mastery and starts the ranks again from Bronze V while the level and score keep counting.

## Control bars

Every grid in the plugin has a control bar above it holding the search box and then, by default in this order, **Expand All** and **Collapse All** (in a category list with nested categories), **Compare**, the toggle buttons (category mode, **Unlocked**, **Locked** and **Hidden**, or the friend grids' **Favorites**), **Sort By**, and a **Filters** button.
**Filters** drops down a panel with one labeled row per dropdown filter of the grid, such as **Platform**, **Tags**, **Category**, **Rarity**, **Ownership** or the date range, and a **Clear** button that clears every filter in the panel.
The button reads **Filters**, or **Filters (n)** while n of those filters narrow the rows.
The panel closes on a click outside it, on the button, or on Escape.

**Sort By** is a dropdown of every sortable column the grid's column header menu lists, hidden columns included, joined to a button that flips between ascending and descending.
Picking a column sorts the grid as clicking its header does, and clicking a header updates **Sort By**.
Picking the checked column again, or clicking a header a third time, returns the rows to the grid's starting sort with no column marked: the header arrow clears and the box reads **Sort By**.
When the grid opens, **Sort By** shows the starting sort set in its Display Settings, and it hides while the grid is in category mode.

Items unchecked in a grid's Display Settings are left out of its bar and its Filters panel, and the **Filters** button hides when no filter is left in the panel.
Unchecking **Filters** itself removes the button and shows the dropdown filters on the bar.
The same Display Settings set the order of the items on the bar and of the rows in the Filters panel.

## Games grid

The Games grid on the left lists every game with achievement data.
Its control bar has a search box and **Sort By**, and its Filters panel holds **Platform**, **Progress** (Mythic, Platinum, Completed, In Progress, No Progress) and **Activity** (Played, Unplayed).
The grid keeps its **Progress** and **Activity** picks across Playnite restarts, while the Overview's other search, filter and sort choices start fresh each session.
The finished choices sort each finished game under the badge it shows, which the [Achievement styles](https://github.com/justin-delano/PlayniteAchievements/wiki/General#general-page) decide, and come in their order; a choice is offered only while some game shows that badge, so Mythic is missing while Rarity comes ahead of Points for every finished game.
The **Platform** filter's Custom entry holds games made only of custom achievements together with [custom-tracked](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Tracking) games whose linked definitions name no platform.
While the Achievements grid's date range, **Rarity**, **Trophy** or **Tags** filter is set, the Games grid keeps only games with at least one matching unlock.
Pressing Enter in the search box applies the search and leaves the box.
Selecting a game shows its achievements in the Selected Game grid on the right.
The **Date Added**, **Release Date** and **Locked** columns, off by default, show when the game entered your Playnite library, its release date and how many of its achievements are still locked, and the grid can be sorted by any of them or by Playtime.
The **Last Unlock** column, offered on every game grid in the plugin, shows the date of the game's newest unlock, and game grids start sorted by it, newest first, unless their Display Settings set another starting sort.

Right-clicking a game row offers:

- **Refresh Game**.
- **Manage Achievements**, which opens the [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements) window for the game.
- **View Captures**, disabled when the game has no captures (see [Captures](https://github.com/justin-delano/PlayniteAchievements/wiki/Captures)).
- **Pin to Showcase**, which adds the game to a pin collection (see [Showcase and Pin Collections](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections)).
- A **Maintenance** submenu with the same clears and exclusion toggles as the Playnite game menu (see [Menus and Hotkeys](https://github.com/justin-delano/PlayniteAchievements/wiki/Menus-And-Hotkeys)).
- **Display Settings...**, described below.

## Achievements grid

While no game is selected, the right side shows the Achievements grid, which lists your unlocks across all games, newest first unless its Display Settings set another starting sort.
It lists only unlocks from games the Games grid currently shows, so the Games grid's search and filters narrow it too.
Its control bar has a search box, **Compare** when friends features are on and you have friends, and **Sort By**, and its Filters panel holds a date range and **Rarity**, **Trophy** and **Tags**; the Trophy filter appears only when some unlock has a trophy grade.
**Rarity** lists the four tiers and **Capstone**; choosing Capstone keeps only the capstone unlocks among the chosen tiers, or every capstone unlock when no tier is chosen.
The date range dropdown reads **All Time** until a range is set, and opens a popup with **From** and **To** date pickers.
Either date alone makes a one-way range, shown as **Since** or **Until** the date; each date has its own × button to clear it, and **Clear** removes both.
**Rarity** and **Trophy** keep the unlocks of the chosen tiers, Capstone or grades, and **Tags** lists the global tags and keeps the unlocks carrying any chosen tag. All three show each option's badge (a tag's badge is its icon) and, once options are chosen, show their badges comma separated in place of their names, unless a chosen tag has no icon.
Its rows offer the achievement row menu described below.

## Selected Game grid

The Selected Game grid shows the achievements of the game selected in the Games grid.
Its control bar has a search box, **Compare** when friends features are on and you have friends, a category mode toggle, **Unlocked**, **Locked** and **Hidden** toggles and **Sort By**, and its Filters panel holds **Tags**, **Category**, **Rarity** and **Trophy**.
The **Unlocked**, **Locked** and **Hidden** toggles are remembered across games and Playnite restarts, while the Filters panel picks clear when you select another game.
**Rarity** and **Trophy** work as in the Achievements grid; the Trophy filter appears only when the game has trophy grades.
**Tags** lists the category types and achievement tags the game's achievements carry, tags with their icons (see [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)), and the **Tags** column shows each achievement's tags.
The **Tags** column sorts by how many tags each achievement has, and hovering a cell lists its tags by name.
Category mode groups the rows under category rows in the game's category order; the C hotkey toggles it as well.
The **Type** column, off by default in both the achievement rows and the category rows, shows the category type (Base, DLC, Update or Subset) and sorts in that order.
Right-clicking a category row offers **Rename**, **Make subcategory of** (a submenu listing the game's categories as a tree), **Make top level**, **Merge into** (a submenu that includes Default), **Duplicate** and **Delete**, then **Manage Categories**, which opens the game's [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) tab, and **Display Settings...**.
Rename asks for a new name and refuses one containing `::`; Delete asks for confirmation when the category or its subcategories hold achievements, which move back to Default.
The Default row offers only **Manage Categories** and **Display Settings...**, and the friend grids on [Friends Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends-Overview) offer no category edit actions.

Right-clicking an achievement row offers:

- **View Captures**, disabled when the achievement has no captures.
- **Pin to Showcase**.
- **Unlocked**, only on a locked achievement whose unlock state you own: one you authored in the Editor, or any achievement of a custom-tracked game.
- **Set as Goal**, which marks the achievement as a goal (see [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor)).
- **Set Capstone**, which adds, replaces or removes a capstone (see [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)).
- **Categories**, with **Tags**, **Set Label...** and **Clear**.
- **Filters**, with **Filter** and **Filter from Summaries**; filter scopes are explained on [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor).
- **Notes**, with **View** and **Edit**.
- **Display Settings...**.

## Mini showcase

Below the grids, the mini showcase holds one row of widgets linked to the Overview; **Show Mini Showcase** on the Display tab's General page hides it.
By default it holds Completions, Platform, Rarity and Trophy pie charts followed by a Timeline twice as wide.
It accepts four widget kinds, Pie Chart, Timeline, Overall Statistics and Activity Calendar, with the options described on [Showcase and Pin Collections](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections), except that no widget has a custom title.
A pie's own control bar, when shown, narrows what it counts further than the Overview's filters do.

Every widget follows the Games grid's search, **Platform**, **Progress** and **Activity** filters and the Achievements grid's date range, **Rarity**, **Trophy** and **Tags** filters, except the filter it sets itself, and changes together with the grids when a filter is picked.
The Completions pie and a Platform pie showing Completed games count whole games, so they ignore the **Rarity**, **Trophy** and **Tags** filters, which pick achievements rather than games; the other pies, the Timeline, the Activity Calendar and Overall Statistics count only the matching unlocks.
While the date range is set, those game-counting pies show only the completions finished inside it, with no Incomplete slice and no center percentage: a game with capstones counts each capstone unlocked in the range, and a game without counts once if it reached completion in the range.
The Platform pie keeps every platform and highlights the selected ones, the Completions pie keeps every slice and highlights the picked **Progress** choices, and the Rarity and Trophy pies highlight the selected tiers or grades.
Selecting a game narrows the Timeline, the Activity Calendar and Overall Statistics to that game, the Rarity and Trophy pies too when the game has rarity or trophy data, and a Tag pie, which then offers that game's tags.
A widget's title, in small text over its top-left corner, names the game it is narrowed to, otherwise the platforms selected in the **Platform** filter, and is blank when neither applies.
A linked Activity Calendar shows only the weeks its unlocks span.

Clicking in a widget filters the Overview:

- A Platform pie slice toggles that platform in the **Platform** filter.
- A Completions pie slice keeps only its own choice in the **Progress** filter on the first click, and later clicks toggle that choice.
- A Rarity or Trophy pie slice toggles that tier or grade in the Achievements grid's **Rarity** or **Trophy** filter.
- A Tag pie slice toggles that tag in the Achievements grid's **Tags** filter, and while a game is selected it picks or drops the tag in the Selected Game grid's **Tags** filter too.
- A Locked slice clears that pie's filter.
- A Timeline column or Activity Calendar day sets the Achievements grid's date range to its days, and clicking it again clears the range.

While the date range matches a Timeline column, that column stays at full color with an outline and the others fade; the Activity Calendar outlines the matching day.

Right-click the mini showcase and choose **Edit** to change its layout, then choose **View** or press Esc to finish.
Editing works as on the Showcase page editor, limited to one row: the + button in an empty block adds a widget, cutting along column lines splits a block, the edge chevrons merge blocks, and each widget's gear button opens its settings and its trash button deletes it.
Drag widgets to move or swap them; Ctrl+C, Ctrl+X, Ctrl+V, Ctrl+Z and Ctrl+Y copy, cut, paste, undo and redo.
Drag a column border, or type a width into a column's size label, to resize columns, and right-click a column's edge strip to insert or delete columns.
Drag the handles on the strip's top corners, or type a height into the size label on its left edge, to set the row's height; the widgets fit it.
The mini showcase has no pages, templates, import, export or Workshop actions.

## Display Settings popup

Every grid in the plugin ends its right-click menu with **Display Settings...**.
It opens a popup with the options that apply to that grid and **Save** and **Cancel** buttons, so each grid keeps its own settings.
Depending on the grid, the popup offers:

- **Use Cover Images Instead of Icons** shows Playnite cover art on game rows.
- **Show Rarity Glow on Unlocked Icons** and **Color Rarity Text by Rarity**.
- **Name Color** on achievement grids colors achievement names by Rarity, by Trophy grade, or by Tag, which takes the color of the first tag in tag list order that has one; rows without a grade or a colored tag keep plain text (None).
- **Detail Before Name** and **Detail Before Description** on achievement grids put a rarity, trophy or points badge in front of each achievement's name or description, showing the first of the [Achievement styles](https://github.com/justin-delano/PlayniteAchievements/wiki/General#general-page) the achievement has (off).
- **Tags** on achievement grids is a multi-select for the Tags column: Icons shows each tag's icon with its name as a tooltip, keeping the name for a tag without an icon, and Colors draws each tag in its tag color; with neither, tags show as plain names (Icons).
- **Status Color** on achievement grids colors the status icon: Missable and Unobtainable colors the lock of locked achievements with either tag in that tag's color, or red when the tag has no color, and All colors every locked achievement's lock with its first colored tag and every unlocked check mark with its first colored tag other than Missable and Unobtainable (Missable and Unobtainable).
- **Game metadata** toggles for the line under game names: Platform, Playtime and Region (on), and Total, the game's total achievement count, Points, its total points, Collection Score and Prestige Score, its total Collection and Prestige score (off); category grids offer Total, Points, Collection Score and Prestige Score for the line under category names (off).
- **Show Name Above Progress Bar** and **Show Rarity Badges Below Progress Bar** for the Progress cell of game rows.
- **Show Tree Only** on category grids hides category names and leaves only the tree lines in the name column, with the full path on hover; a category without tree lines, as in a flat, searched or sorted list, leaves the cell blank (off).
- **Show Completion Glow** behind the art of completed games and categories.
- **Show Completion Frame** on game grids with a Cover column draws a frame in the completed-game gradient along the edge of the cover of each game that shows a completion badge, with that badge (the completed badge, the platinum trophy or the mythic star, as set by the [Achievement styles](https://github.com/justin-delano/PlayniteAchievements/wiki/General#general-page)) between laurel branches along the bottom of the cover (off).
- **Show Column Headers**, and **Show Control Bar** with a row under it for each item in the grid's control bar and its Filters panel, **Sort By** and **Filters** included, holding a checkbox (on) and move earlier and move later buttons, except on Showcase grid widgets, whose bar and its items are turned on in the widget's settings (see [Showcase and Pin Collections](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections)).
- **Start in Category Mode** for single-game achievement grids.
- **Date display**: Date and time, Date only, or Relative (Today, Yesterday, or how many days, weeks, months or years ago); sorting always uses the underlying date.
- **Row Height**, **Max Rows** and **Max height**.
- **Sort By** and a sort direction, which set the grid's starting sort.

Unchecking a control bar item leaves it out of that grid's bar or Filters panel and clears its filter, so **Unlocked**, **Locked** and **Hidden** turn back on and **Favorites** turns back off.
Unchecking **Filters** shows the dropdown filters on the bar itself instead of in the panel.
The move buttons shift an item one place among the items on the bar, or one row among the rows of the Filters panel; the search box keeps its place.
The item checkboxes are greyed out while **Show Control Bar** is off, and a bar with every item unchecked does not show.
Hiding the search box also hides the category search in category mode.

**Reset Display Settings** on the Display tab's General page returns every grid's options and column layout to the defaults.

## Column header menu

Right-clicking a column header opens a menu that names the column and lists the grid's columns with visibility toggles.
Under the name, an editable box shows the column's width in pixels; type a number and press Enter, and the neighbouring column absorbs the difference.
The lock button beside it protects the column from drags: its resize grippers disappear and no other column can take its space, while it still scales with the grid.
At least one visible column stays unlocked, so the last unlocked column's lock button is disabled.
The eye button in the row below hides the column's header text for that grid only; the header keeps its size and sort arrow, and clicking it still sorts.
While a column boundary is dragged, a pixel label appears above each of the two columns sharing it.

## Compare

The **Compare** dropdown appears on the control bar of a single-game achievement grid, by default to the left of the toggle buttons, when friends features are on and you have friends.
It lists every friend, favorites starred and first, then friends with data for the game, with friends who have no data for the game dimmed.
Picking a friend adds a second row to every Unlocked cell with the friend's avatar and their unlock date, Unlocked when they have it with no date on record, a dimmed Locked label, or a dimmed N/A when the friend has no data for the game, while the top row shows your own avatar for the achievement's platform.
A side with no avatar image shows a person icon, and your own side is named **Me** on a platform with no stored account name.
The two avatars sit at the left of the cell, and the text beside them follows the column's alignment.
Hovering the cell names both sides with their unlock times.
Picking the same friend again clears the comparison.
The Overview's Achievements grid and its selected game's grid share one pick, and the View Achievements window keeps its own; each is remembered across games and Playnite restarts.
On the Achievements grid, which spans your games, the second row reads N/A on the unlocks of games the friend neither owns nor has an unlock in.

## Grid behaviours

- Clicking a column header cycles ascending, descending, then back to the starting sort.
- Cells show tooltips: the description on name cells, counts on progress cells, the exact date on date cells, and the tier or rarity on badge cells.
- Score, points and count cells that are zero render blank.
- A game has rarity when its platform supplies unlock percentages or its own tiers, such as trophy grades or Gamerscore, or when one of its custom achievements sets a percent or tier; each refresh settles this again.
- A game without rarity shows no **Rarity**, **Rarity Tier** or **Rarity Percent** column in its single-game achievement grids, including the theme achievement grid, and no rarity badges under its progress bar, while trophy badges still show.
- The chevron at the right edge of a section header flips **Show Control Bar** for the grid beneath it.
