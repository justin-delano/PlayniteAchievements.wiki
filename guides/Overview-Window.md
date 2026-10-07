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
Single refreshes the game selected in the Game Summaries grid.
Every mode is explained on [Refreshing](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing).

## Score cards, pie charts and the chart

The top of the Overview view shows the Collection and Prestige score cards and the Completed Games, Platform, Rarity and Trophy pie charts.
Each card and pie can be hidden from the [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) tab's General page, which also sets each score card's badge position, the pie center, pie icons, the pie legend, the locked slice and small-slice handling.
Clicking a score card opens the **Collection and Prestige Scores** dialog, which explains how each score is earned and how levels and tiers advance.
Clicking a slice of the Completed Games or Platform pie, or its legend entry, filters the game list to that slice; clicking it again clears the filter.
Each pie follows the platform, completion and played filters except its own: the clicked pie keeps all its slices and highlights the selection, while the other pies narrow to the filtered games.
The Achievements Over Time chart always counts the whole library, or the selected game.

The **Achievements Over Time** chart counts your unlocks per bar over a time window.
Preset chips choose the window: **7D**, **1M**, **3M**, **6M**, **1Y**, **All** and **Custom**.
Custom opens a popup with **From** and **To** date pickers; a blank To means today, a blank From means your earliest unlock, **Clear** returns to All, and while a custom range is active the chip shows the range itself.
A **Granularity** dropdown sets the bar width to **Automatic**, **Day**, **Week** or **Month**; an entry that would need more bars than the chart can draw for the current window is greyed out.
The window and granularity are remembered between sessions.
Hovering a bar shows its date or date range, and a window with no unlocks reads *No unlocks in this period*.

## Game Summaries grid

The Game Summaries grid lists every game with achievement data.
Its control bar has a search box and **Platform**, **Progress** (Complete, In Progress, No Progress) and **Activity** (Played, Unplayed) filters.
Pressing Enter in the search box applies the search and leaves the box.
Selecting a game fills the Selected Game grid below.

Right-clicking a game row offers:

- **Refresh Game**.
- **Manage Achievements**, which opens the [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements) window for the game.
- **View Captures**, disabled when the game has no captures (see [Captures](https://github.com/justin-delano/PlayniteAchievements/wiki/Captures)).
- **Pin to Showcase**, which adds the game to a pin collection (see [Showcase and Pin Collections](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections)).
- A **Maintenance** submenu with **Clear Data** and the same exclusion toggles as the Playnite game menu (see [Menus and Hotkeys](https://github.com/justin-delano/PlayniteAchievements/wiki/Menus-And-Hotkeys)).
- **Display Settings...**, described below.

## Recent Achievements grid

The Recent Achievements grid lists your latest unlocks across all games.
Its control bar has a search box and a **Platform** filter, and its rows offer the achievement row menu described below.

## Selected Game grid

The Selected Game grid shows the achievements of the game selected in the Game Summaries grid.
Its control bar has a search box, **Type** and **Category** dropdowns, a **Compare** dropdown when a friend has data for the game, **Unlocked**, **Locked** and **Hidden** toggles, and a category mode toggle.
Category mode groups the rows under category rows in the game's category order; the C hotkey toggles it as well.
Right-clicking a category row offers **Manage Categories**, which opens the game's [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) tab.

Right-clicking an achievement row offers:

- **View Captures**, disabled when the achievement has no captures.
- **Pin to Showcase**.
- **Unlocked**, only on a locked achievement whose unlock state you own: one you authored in the Editor, or any achievement of a manually tracked game.
- **Set as Goal**, which marks the achievement as a goal (see [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor)).
- **Set Capstone**, which adds, replaces or removes a capstone (see [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)).
- **Categories**, with **Type**, **Set Label...** and **Clear**.
- **Filters**, with **Filter** and **Filter from Summaries**; filter scopes are explained on [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor).
- **Notes**, with **View** and **Edit**.
- **Display Settings...**.

## Display Settings popup

Every grid in the plugin ends its right-click menu with **Display Settings...**.
It opens a popup with the options that apply to that grid and **Save** and **Cancel** buttons, so each grid keeps its own settings.
Depending on the grid, the popup offers:

- **Use Cover Images Instead of Icons** shows Playnite cover art on game rows.
- **Show Rarity Glow on Unlocked Icons** and **Color Names by Rarity**.
- **Game metadata** toggles for the Platform, Playtime and Region line under game names.
- **Show Name Above Progress Bar** and **Show Rarity Badges Below Progress Bar** for the Progress cell of summary rows.
- **Show Completion Glow** behind the art of completed games and categories.
- **Show Column Headers** and **Show Control Bar**.
- **Start in Category Mode** for single-game achievement grids.
- **Date display**: Date and time, Date only, or Relative (Today, Yesterday, This Week, This Month, This Year, or a year count); sorting always uses the underlying date.
- **Row Height**, **Max Rows** and **Max height**.
- **Sort By** and a sort direction.

**Reset Display Settings** on the Display tab's General page returns every grid's options and column layout to the defaults.

## Column header menu

Right-clicking a column header opens a menu that names the column and lists the grid's columns with visibility toggles.
Under the name, an editable box shows the column's width in pixels; type a number and press Enter, and the neighbouring column absorbs the difference.
The lock button beside it protects the column from drags: its resize grippers disappear and no other column can take its space, while it still scales with the grid.
At least one visible column stays unlocked, so the last unlocked column's lock button is disabled.
While a column boundary is dragged, a pixel label appears above each of the two columns sharing it.

## Compare

The **Compare** dropdown appears in the control bar of a single-game achievement grid when friends features are on and at least one friend has cached data for the game.
It lists the friends with data for that game, with favorites starred and listed first.
Picking a friend adds a second row to every Unlocked cell with the friend's avatar and unlock date, or a dimmed Locked label, while the top row shows your own avatar for the achievement's platform.
Hovering the cell names both sides with their unlock times.
Picking the same friend again clears the comparison, and the choice resets when the selected game changes.

## Grid behaviours

- Clicking a column header cycles ascending, descending and the default sort.
- Cells show tooltips: the description on name cells, counts on progress cells, the exact date on date cells, and the tier or rarity on badge cells.
- Score, points and count cells that are zero render blank.
- The chevron at the right edge of a section header flips **Show Control Bar** for the grid beneath it.
