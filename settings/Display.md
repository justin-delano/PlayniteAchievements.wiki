## What This Tab Changes

The Display tab controls how every plugin surface renders: the Overview, the Friends Overview, the View Friends Achievements window, the View Achievements window, StartPage widgets, and the shared desktop theme controls.
It uses a searchable page list on the left.
The ungrouped pages are General, Appearance, Overview, Friends Overview, Friends Achievements, View Achievements Window, and StartPage.
The Friends Achievements page only appears when friends features are enabled.
Below them, a **Desktop Theme Integration** group has one page per shared theme control, and a **Theme Migration** group holds the migration and revert pages.

## The Grid Options Editor

Most pages configure their grids through the same repeated options block.
Each surface (each grid) gets its own copy, so a setting like row height on the Overview does not affect the StartPage.
Depending on the surface, the block offers:

- **Use cover images instead of icons**: Uses Playnite cover art where the grid supports it. For category summaries the option is labeled **Fall back to game covers instead of game icons for categories without art** and only selects the fallback image for categories without any category art; category art always displays when a category has one (see [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)).
- **Show Rarity Glow on Unlocked Icons**: Adds rarity-based glow to unlocked achievement icons.
- **Color Names by Rarity**: Tints achievement names with their rarity color.
- **Game metadata**: Shows the Platform, Playtime, and Region line under game names in Game Summaries grids.
- **Show Name Above Progress Bar**: Renders the game name (or the category name in Category Summaries grids) inside the Progress column cell, above the progress bar. The name follows the Progress column's configured cell text alignment. Off by default.
- **Show Completion Border**: Adds completion border styling for completed games.
- **Show column headers**: Toggles the grid's column headers.
- **Show control bar**: Toggles the grid's control bar.
- **Start in category mode**: Opens single-game achievement grids grouped by category. Category groups follow the game's category order (see [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)) and do not reorder when grid columns are re-sorted.
- **Date display**: Sets how the grid's date column renders (see below).
- **Row Height** and **Max Rows**: Set row height in pixels and cap how many rows the grid shows.
- **Max height**: Caps the shared achievement data grid height. Leave it empty for unlimited/default sizing.
- **Sort by / direction**: Sets the grid's default order. Default preserves provider/custom order for achievement grids.

### Date display format

Each grid that shows a date/time column has its own dropdown controlling how that column renders.
The choice affects display only; sorting always uses the underlying date, so a column still sorts chronologically in any mode.

- **Date and time** (default): short date and time, e.g. `6/15/2023 1:30 PM`.
- **Date only**: short date with the time omitted, e.g. `6/15/2023`.
- **Relative**: a bucketed label relative to now: Today, Yesterday, This Week, This Month, This Year, or a year count for older dates (e.g. `1 year ago`, `8 years ago`, by calendar year).

## General Page

- **Grid Column Header Alignment / Grid Cell Alignment / Grid Cell Vertical Alignment**: Set default alignment for supported grids.
- **Show Top Menu Bar Button**: Adds the desktop top-panel entry that opens the achievements Overview.
- **Hide friend spoilers until I unlock the achievement**: Masks friend achievement details you have not earned yourself.

An **Advanced** expander holds the icon-cache and hidden-achievement options:

- **Use separate locked icons when available**: Downloads and stores provider-supplied locked icons when they differ from the unlocked icon.
- **Preserve full-resolution achievement icons**: Stores original-size cached icons instead of only the optimized `128px` cache.
- **Reveal locked icon**: Shows the real locked icon instead of the locked fallback presentation.
- **Reveal hidden icon / title / description**: Shows hidden achievement details before reveal, with a live grid preview above the checkboxes.
- **Show (Hidden Achievement) suffix**: Appends a hidden marker to the title when the title itself stays hidden.
- **Reset Display Settings**: Restores every Display setting to its default.

## Appearance Page

- **Appearance presets**: Apply a preset badge color scheme or reset everything back to defaults.
- **Badge colors**: Configure the rarity badges: **Use Uniform Rarity Badges** keeps one badge shape across tiers, **Use Trophies for Rarity** switches badges to trophy icons, and per-tier color pickers cover rarity, the completed badge, and trophy colors.
- **Round Rarity Percentages**: Shows every rarity percentage rounded to the nearest whole percent, with values under 1% displayed as `<1%`. This is display-only and off by default; stored percent values are unaffected.

An **Advanced** expander holds the advanced theme resources, where individual colors can follow Playnite's theme, use a custom color, or be transparent.

## Overview Page

- **Collection Score Card / Prestige Score Card**: Toggle the score card widgets on the Overview.
- **Completed Games / Platform / Rarity / Trophy Pie Chart**: Toggle each Overview pie chart.
- **Show Pie Percentages**: Toggles center percentages for pie charts.
- **Show Overview Bar Charts**: Toggles the timeline chart panel.
- **Small Slice Handling**: Controls whether very small pie slices stay exact, are hidden, or are rounded up for readability.
- Grid options editors for the **Game Summaries** grid, the **Recent Achievements** grid, and the **Selected Game** grid.

## Friends Overview Page

Grid options editors for every friends surface:

- The **Friend Summaries** grid (the friend list).
- The **Game Summaries** grid for all friends.
- The **Game Summaries** grid for the selected friend.
- The friends **recent achievements** grid.

## Friends Achievements Page

This page appears right after Friends Overview when friends features are enabled and configures the View Friends Achievements window.
It holds grid options editors for every grid in that window:

- The **Friend Summaries** grid (the friends list pane).
- The **Game Summaries** grid shown when no friend is selected (all friends aggregated).
- The **Game Summaries** grid for the selected friend.
- The **Achievements** grid, which adds **Start in category mode** and **Hide category summary row** options.
- The **Category Grid**.

The window's top summary row follows this page's column and appearance settings (headers, cover images, row height, and game metadata) rather than the View Achievements settings, and switches between an aggregate all-friends row and the selected friend's row when a friend is selected.
Column layouts for each summary-row state are adjustable through the header right-click menu.
The summary row's right-click context menu holds the Refresh, Open Game in Library, Manage Achievements, Clear Data, and Exclude actions, the same menu as the View Achievements window's summary row.
When a friend is selected, the achievements grid offers a **Categories** toggle in its control bar, with a breadcrumb header to navigate back out of a category, and shows **Avatar** and **Friend** columns by default.

## View Achievements Window Page

This page was previously named Library.
It holds grid options editors for the View Achievements window: the **Game Summaries** grid and the single-game **Achievements** grid.

## StartPage Page

- **Game Scope**: Selects which activity and progress scopes feed the StartPage widgets.
- Grid options editors for the **Game Summaries** widget, the **Recent Achievements** widget, and the **Friends Recent Achievements** widget.
- **Pie Charts**: Controls center percentages and small-slice behavior for StartPage pie widgets.

## Desktop Theme Integration Pages

Each shared theme control gets its own page with an enable switch, its options, and a live preview: Achievement DataGrid, Compact List, Compact Unlocked List, Compact Locked List, Progress Bar, Stats, Button, View Item, Pie Chart, and Bar Chart.
The enable switch controls whether migrated or modern themes can use that control.
The Achievement DataGrid page also hosts the grid options for the shared theme grid, including its max height and default sort.

## Theme Migration Pages

The **Theme Migration** group holds the migration and revert pages.
See [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration) for the full walkthrough.

## Related Docs

- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements)
- [Manage Achievements: Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons)
- [Theme Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)

## Gotchas

- Display toggles change what the UI renders. They do not remove cached data.
- The pie center percentage always uses exact counts, so it can differ from the visible slices when small slices are hidden or rounded.
- The fullscreen build has a separate main menu entry called **Achievements Overview** because fullscreen does not have the normal desktop top-panel entry.
- Global icon options here set defaults. Use [Manage Achievements -> Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons) when you need per-achievement overrides for one game.
- Cover image usage is a presentation choice, not a provider-matching choice.
- Data grid column headers cycle between ascending, descending, and the default sort when clicked repeatedly.
