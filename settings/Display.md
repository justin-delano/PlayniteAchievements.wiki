## What This Tab Changes

The Display tab controls the Overview layout, Game Summaries grids, View Achievements window defaults, StartPage widgets, achievement visibility rules, icon caching behavior, and shared Desktop Theme Integration controls.

## Global Display Options

- **Show Top Menu Bar Button**: Adds the desktop top-panel entry that opens the achievements Overview.
- **Use Uniform Rarity Badges**: Uses the same badge shape for each rarity tier while keeping the current rarity colors.
- **Show Rarity Glow on Unlocked Icons**: Adds rarity-based glow to unlocked achievement icons.
- **Show Rarity Bar**: Shows the rarity bar in the shared compact list control.
- **Use cover images instead of icons in games list**: Uses Playnite cover art where the current list supports it.
- **Show Completion Border**: Adds completion border styling for completed games.

## Hidden, Locked, And Icon Options

- **Reveal locked icon**: Shows the real locked icon instead of the locked fallback presentation.
- **Use separate locked icons when available**: Downloads and stores provider-supplied locked icons when they differ from the unlocked icon.
- **Preserve full-resolution achievement icons**: Stores original-size cached icons instead of only the optimized `128px` cache.
- **Reveal hidden icon**: Shows hidden achievement icons before reveal.
- **Reveal hidden title**: Shows hidden titles before reveal.
- **Reveal hidden description**: Shows hidden descriptions before reveal.
- **Show (Hidden Achievement) suffix**: Appends a hidden marker to the title when the title itself stays hidden.

## Overview Options

- **Collection Score Card / Prestige Score Card**: Toggles the score cards at the top of the Overview.
- **Completed Games Pie Chart**: Toggles the completed-vs-incomplete chart.
- **Platform Pie Chart**: Toggles the provider distribution chart.
- **Rarity Pie Chart**: Toggles the rarity chart.
- **Trophy Pie Chart**: Toggles the trophy chart.
- **Show Pie Percentages**: Toggles center percentages for pie charts.
- **Small Slice Handling**: Controls whether very small pie slices stay exact, are hidden, or are rounded up for readability.
- **Show Overview Bar Charts**: Toggles the timeline chart panel.
- **Show Game Platform/Playtime/Region**: Shows the extra metadata line under game names in Game Summaries.
- **Show Game Summaries Grid Column Headers**: Toggles column headers for the Overview Game Summaries grid.
- **Show Achievement Grid Column Headers**: Toggles column headers for recent achievements and the selected-game achievement grid in the Overview.
- **Last played format / Unlock date format**: Sets how the Last Played and Unlock Date columns render (see [Date Display Format](#date-display-format)).

## Date Display Format

Each grid that shows a date/time column has its own dropdown controlling how that column renders. The choice affects display only; sorting always uses the underlying date, so a column still sorts chronologically in any mode.

- **Date and time** (default): short date and time, e.g. `6/15/2023 1:30 PM`.
- **Date only**: short date with the time omitted, e.g. `6/15/2023`.
- **Relative**: a bucketed label relative to now: Today, Yesterday, This Week, This Month, This Year, or Long ago (older than the current year).

Dropdowns are per-surface, so you can format each grid independently:

- **Last played format**: Overview Game Summaries, View Achievements Game Summaries, and the StartPage Game Summaries widget.
- **Unlock date format**: Overview recent achievements, Overview selected-game achievements, the View Achievements window grid, the StartPage Recent Unlocks widget, and the Desktop Theme achievement grid.

## Grid Defaults And Sorting

- **Grid Column Header Alignment**: Sets default header alignment for supported grids.
- **Grid Cell Alignment**: Sets default horizontal cell alignment.
- **Grid Cell Vertical Alignment**: Sets default vertical cell alignment.
- **Row Height**: Sets row height for supported Game Summaries and achievement grids.
- **Max Rows**: Caps how many rows supported grids show.
- **Overview Game Summaries Grid Sort By / Direction**: Controls the default Game Summaries order. Recent Unlock sorts by each game's latest achievement unlock.
- **Overview Selected Game Grid Sort By / Direction**: Controls the default selected-game achievement order inside the Overview. None preserves provider/custom order.
- **View Achievements Grid Sort By / Direction**: Controls the default sort in the View Achievements window. None preserves provider/custom order.
- **Theme Control Grid Sort By / Direction**: Controls the default sort for the shared modern `AchievementDataGridControl`. None preserves provider/custom order.
- **Compact List / Compact Unlocked List / Compact Locked List Sort By / Direction**: Controls the default order for the shared compact theme controls.
- **Achievement DataGrid Max Height**: Caps the shared modern data grid height. Leave it empty for unlimited/default sizing.

## StartPage Options

- **Game Summaries Grid**: Controls metadata, cover images, completion borders, headers, row height, max rows, sort mode, and sort direction for the StartPage Game Summaries widget.
- **Recent Unlocks Grid**: Controls cover images, headers, row height, max rows, sort mode, and sort direction for the StartPage recent unlocks widget.
- **Pie Charts**: Controls center percentages and small-slice behavior for StartPage pie widgets.
- **StartPage widgets**: Current widgets include Game Summaries, Recent Unlocks, Completed Games, Achievements by Platform, Achievements by Rarity, Achievements by Trophy, Collection Score, and Prestige Score.

## Desktop Theme Integration

These switches control whether migrated or modern themes can use each shared control:

- `AchievementCompactListControl`
- `AchievementDataGridControl`
- `AchievementCompactUnlockedListControl`
- `AchievementCompactLockedListControl`
- `AchievementProgressBarControl`
- `AchievementStatsControl`
- `AchievementButtonControl`
- `AchievementViewItemControl`
- `AchievementPieChartControl`
- `AchievementBarChartControl`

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
