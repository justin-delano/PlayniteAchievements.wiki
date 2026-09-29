## What this tab changes

The Display tab controls how every plugin surface renders: the Overview, the Friends Overview, the Friends' Achievements window, the View Achievements window, Start Page widgets, and the shared desktop theme controls.
It uses a searchable page list on the left.
The ungrouped pages are General, Appearance, Overview, Spoilers, Friends Overview, Friends Achievements, View Achievements Window, and Start Page.
The Friends Achievements page only appears when friends features are enabled.
Below them, a **Desktop Theme Integration** group has one page per shared theme control, and a **Theme Migration** group holds the migration and revert pages.

## The grid options editor

Most pages configure their grids through the same repeated options block.
Each surface (each grid) gets its own copy, so a setting like row height on the Overview does not affect the Start Page.
Depending on the surface, the block offers:

- **Use Cover Images Instead of Icons in Games List**: Uses Playnite cover art where the grid supports it. For category summaries the option is labeled **Use Covers Instead of Icons for Missing Art** and only selects the fallback image for categories without any category art; category art always displays when a category has one (see [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)).
- **Show Rarity Glow on Unlocked Icons**: Adds rarity-based glow to unlocked achievement icons.
- **Color Names by Rarity**: Tints achievement names with their rarity color.
- **Game metadata**: Shows the Platform, Playtime, and Region line under game names in Game Summaries grids.
- **Show Name Above Progress Bar**: Renders the game name (or the category name in Category Summaries grids) inside the Progress column cell, above the progress bar. The name follows the Progress column's configured cell text alignment. Off by default.
- **Show Rarity Badges Below Progress Bar**: Shows the footer row under the progress bar in Game Summaries and Category Summaries grids: the rarity/trophy count badges and the completion checkmark badge. Turning it off leaves just the bar (and the name row when **Show Name Above Progress Bar** is on). On by default.
- **Show Completion Glow**: Adds a two-tone glow behind the game or category art for 100% completed entries in Game Summaries and Category Summaries grids. The glow colors come from the completed badge **Gradient start** and **Gradient end** pickers on the Appearance page (purple to blue by default). On by default.
- **Show Column Headers**: Toggles the grid's column headers.
- **Show Control Bar**: Toggles the grid's control bar. On the Overview and Friends Overview windows, the chevron at the right edge of each section header flips the same setting for the grid beneath it.
- **Start in Category Mode**: Opens single-game achievement grids grouped by category. Category groups follow the game's category order and do not reorder when grid columns are re-sorted. What each category row counts follows its collapsed state; see [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) for how category rows count and drill.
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

### Grid cell behavior

A few grid cell behaviors are always on and have no toggle:

- Zero-valued cells render blank instead of `0` where zero means no data: score and points cells, and friend count cells such as shared games and unlocked counts. A missing trophy type renders a blank Trophy cell, and the Default category type and label render blank in Type and Category cells.
- Grid cells show hover tooltips: the achievement title with its description on name cells, the friend name on friend cells, the game name on game cells, progress counts on progress cells, the exact unlock date on date cells, and the trophy tier or rarity detail on badge and percent cells.
- The grid scrollbar reveals when the pointer is over the grid body or the grid has keyboard focus.

## General page

The **Grid Defaults** card sets the defaults that supported grids start from:

- **Column Header Alignment / Cell Alignment / Cell Vertical Alignment**: Set default alignment for supported grids.
- **Unlock date format / Playtime format**: Set the default date display mode (see the modes above) and whether playtime shows hours and minutes or hours only.
- **Round Rarity Percentages**: Shows every rarity percentage rounded to the nearest whole percent, with values under 1% displayed as `<1%`. This is display-only and off by default; stored percent values are unaffected.
- **Color Completed Progress Bars**: Fills the progress bars of fully completed games with the completed badge **Gradient start** and **Gradient end** colors from the Appearance page. When it is off, completed games' progress bars use the normal fill color like every other game. This applies to every game and category summary grid, including the Overview, the View Achievements window, friends grids, Start Page widgets, and theme controls. On by default.
- **Highlight Missable Achievements**: Draws the status column lock (the padlock, or the capstone lock) of a locked achievement whose category type includes **Missable** or **Unobtainable** in red, at the same opacity as the other locks. When it is off, those locks use the normal glyph color. Hovering any status icon shows its state, for example *Locked (Missable)* or *Locked (Unobtainable)*, whether or not this is on. On by default.
- **Progress bar badges**: Chooses which badges the footer under the progress bar shows. **Trophy when available** (the default) uses a game's trophy badges where it reports trophies and its rarity spread everywhere else; **Rarity** always shows the rarity spread, including for a game that reports trophies. This was previously implicit: a PlayStation game's trophy badges took over from its rarity badges with no way to ask for rarity.
- **Category completion badge**: Chooses which category rows show the completed badge under their progress bar while a grid is in category mode. **All** (the default) shows it on every completed category. **First** shows it only on the first category in your configured category order, so it stays with that category when you sort the grid by a column, and no badge appears at all when that first category is not complete. **None** hides it on every category row. This applies to every grid that can show category rows, including the Overview, the View Achievements window, friends grids, and the Modern theme achievement grid, and it also covers the header row shown when you drill into a single category. Game summary rows keep their completed badge in every mode, and the completion glow and completed progress-bar fill are unaffected.
- **Rarity Glow Style**: Chooses how rarity and completion glows look. **Soft glow** (the default) is the original look: a soft halo blurred from the icon's own outline, in the rarity color. **Rotating rays** replaces that halo with a sunburst of rarity-colored rays behind the icon, which turns slowly. The choice applies everywhere glows appear, including the achievement grid, the Overview, per-game and friends lists, the Modern compact list, the Legacy SuccessStory-compatible lists, the completion glow behind completed game and category art, the unlock notification, and the framed unlock screenshot. Two things keep the soft look under either style: the notification card's outer border glow, which is an outline rather than something a sunburst can sit behind, and Hardcore RetroAchievements unlocks, which keep their crisp metallic border instead of any glow. Common-tier achievements glow only when Common is checked in **Soft Glow Tiers** or **Rotating Ray Tiers** (it is off by default), and an achievement with no rarity data never glows as Common. The rays read strongest on dark themes and more subdued on light ones.
- **Animate Rarity Glows**: Gently fades the rarity glow on unlocked achievement icons in and out as a subtle opacity pulse, and turns the sunburst when **Rarity Glow Style** is set to Rotating rays. It applies everywhere rarity glows appear, including the achievement grid, the Overview, per-game and friends lists, the Modern compact list, the Legacy SuccessStory-compatible lists, and the live desktop unlock notification. In the live desktop notification it also pulses the card border glow, not just the icon glow, when the notification style's **Rarity glow** is set to Notification or Both. It does not animate the fullscreen unlock notification, which is rendered offscreen and captured as a static image; with Rotating rays selected, that frame shows the sunburst held at a fixed angle. This is purely cosmetic and on by default; turn it off to render glows at static full opacity and hold the rays still.
- **Minimum Glow \ Maximum Glow \ Speed**: Bound the pulse's opacity range and its rate. With Rotating rays selected, **Speed** also sets how fast the sunburst turns, from roughly a minute per revolution at the slowest to a few seconds at the fastest.
- **Show Top Menu Bar Button**: Adds the desktop top-panel entry that opens the achievements Overview.

An **Advanced** expander holds two options:

- **Use Separate Locked Icons When Available**: Downloads and stores provider-supplied locked icons when they differ from the unlocked icon.
- **Reset Display Settings**: Restores every Display setting to its default, including all ten reveal settings on the Spoilers page.

The reveal checkboxes, the hidden-achievement suffix, **Show Friend Spoilers**, and the **Fallback Icons** block all moved to the Spoilers page.
**Show Friend Spoilers** previously sat outside the Grid Defaults card on this page.

### The finish badge and the platinum

While **Progress bar badges** is set to Trophy when available, the finish badge on a row whose capstones are exactly its platinum trophies, or which names no capstone at all, is drawn as the platinum trophy, and the trophy badge row leaves out its own platinum.
The platinum therefore appears once rather than twice, which is the ordinary PlayStation case.
When a row's capstones and its platinums are different achievements, both are shown as before: the finish badge keeps the completed badge art and the trophy row keeps its platinum count.
Setting **Progress bar badges** to Rarity shows the rarity spread and the completed badge art in every case.

## Appearance page

- **Appearance presets**: Apply a preset badge color scheme or reset everything back to defaults.
- **Badge colors**: Configure the rarity badges: **Use Uniform Rarity Badges** keeps one badge shape across tiers, **Use Trophies for Rarity** switches badges to trophy icons, and per-tier color pickers cover rarity, the completed badge, and trophy colors. The completed badge **Gradient start** and **Gradient end** colors (defaults `#9C27B0` and `#2196F3`) also color the completion glow and the completed progress bars in summary grids.

An **Advanced** expander holds the advanced theme resources, where each entry can follow Playnite's theme or use a custom value, and colors can also be transparent.
**Text font** is a searchable dropdown that lists weight variants alongside the base families and previews each entry in its own font; the three text-size entries are editable dropdowns, so a size that is not listed can still be typed.

## Overview page

- **Collection Score Card / Prestige Score Card**: Toggle the score card widgets on the Overview.
- **Completed Games / Platform / Rarity / Trophy Pie Chart**: Toggle each Overview pie chart.
- **Show Pie Percentages**: Toggles center percentages for pie charts.
- **Show Bar Charts**: Toggles the **Achievements Over Time** chart panel (see below).
- **Small Slice Handling**: Controls whether very small pie slices stay exact, are hidden, or are rounded up for readability.
- Grid options editors for the **Game Summaries** grid, the **Recent Achievements** grid, and the **Selected Game** grid.

### The Achievements Over Time chart

The chart's time window is chosen on the chart itself rather than on this page, with a row of preset chips (**7D**, **1M**, **3M**, **6M**, **1Y**, **All**) and a **Custom** chip; the window and the granularity are both remembered across sessions.
The earlier fixed range buttons, including **14D**, are gone; a window already saved as 14 days keeps working until you pick something else.
**Custom** opens a small popup under the chip with a **From** and a **To** date picker (the labels are tooltips); it closes when you click elsewhere or press Escape, and while a custom range is active the chip shows the range itself.
A blank picker shows a dash. Leaving **To** blank means up to today (the range then reads "… – Today"), so the window rolls forward at midnight; leaving **From** blank starts the window at your earliest recorded unlock; **Clear** returns to All, and picking any preset chip closes the popup.
**From** must be on or before **To**, otherwise an inline error appears, and dates after today cannot be picked.

A **Granularity** dropdown next to the chips chooses the bar width: **Automatic** (the default), **Day**, **Week**, or **Month**; an entry that would need more bars than the chart can draw for the current window (Day across several years, say) is greyed out, and the chart falls back to the next wider unit on its own.
Automatic groups unlocks by day, week, month, quarter, or year depending on the window length, aiming for about 24 bars; weeks start on Monday.
Axis labels sit on calendar boundaries (Mondays, month starts, quarter starts, and January) rather than on every Nth bar, hovering a bar shows its full date or date range, and the Y axis uses whole-number gridlines.
A window with no unlocks shows *No unlocks in this period* instead of a blank chart.
Unlocks are counted by your local calendar day rather than the UTC date, so an unlock late in the evening no longer lands on the next day's bar.
The Showcase and Start Page Timeline widget uses the same picker and grouping (see [Showcase and Pin Collections](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections)), and the Modern theme bar chart uses the same grouping with preset buttons only (see the Bar Chart note under Desktop Theme Integration below).

When a game is selected, the selected-game achievement grid's control bar (the row with the search box, the Type and Category dropdowns, and the Unlocked/Locked/Hidden toggle buttons) gains a **Compare** dropdown, placed between the Category dropdown and the toggle buttons, whenever friends features are enabled and at least one friend has cached achievement data for that game.
The dropdown lists only the friends with cached data for that game.
Picking a friend adds a second row to every achievement's Unlocked cell with the friend's small avatar and their unlock date in the grid's date display mode, or a dimmed Locked label when they have not unlocked it.
The cell's own top row gains a matching small avatar while a comparison is active, showing your signed-in account's picture for the provider that supplies that achievement, so a Steam game shows your Steam avatar even when the compare friend came from Exophase or RetroAchievements.
When no avatar is available for that provider, because it has no friends support (such as Xbox, GOG, and PSN), because you are not signed in, or because the avatar has not been cached yet, the circle is left blank and still reserves its space so both rows stay aligned.
Hovering anywhere in the cell shows a tooltip that names both sides, each with its own exact unlock time or a Locked label.
Picking a different friend switches the comparison to them, and clicking the currently selected friend again clears the comparison.
The selection is session-only and resets when the selected game changes.

## Spoilers page

This page, headed **Achievement Visibility**, chooses which details a locked or hidden achievement gives away.
A live grid preview sits at the top of the page and shows the effect of the settings below it.

Reveal is controlled by a matrix of checkboxes with a **Hidden** and a **Locked** column and one row per detail: **Icon**, **Name**, **Description**, **Trophy**, and **Points**.
A ticked box reveals that detail; unticking it covers the detail until you click the achievement's row to reveal it.
Because a hidden achievement is also locked, a hidden achievement reads the Hidden column and a merely locked one reads the Locked column.
Every box is ticked by default, so nothing is masked until you ask for it.
Only the locked icon could be masked before: a locked non-hidden achievement always showed its real name and description.
The locked Name, locked Description, hidden Trophy, hidden Points, locked Trophy, and locked Points settings are new.

Masking a cell substitutes a placeholder rather than blanking it.
A masked Trophy cell draws the trophy silhouette in grey with a `?` over it instead of the grade badge, and its tooltip reads Click to reveal rather than naming the grade.
A masked Points cell renders `?` in italics.
Trophy and Points only mask when the achievement actually carries one, so an achievement with no trophy grade, or with zero points, has nothing to hide and gets no placeholder.
Only the Points column masks; the Collection Score and Prestige Score columns still render raw.

Reveal stays row-level, as it already was for the icon: clicking anywhere on a row reveals every masked field on that row at once.
The locked Icon box also covers achievement progress notifications, whose achievement is still locked, so with it unticked a progress notification shows the locked fallback in place of the artwork.

Below the matrix, **Show (Hidden Achievement) Suffix** appends a hidden marker to the title while the title itself stays hidden.
**Show Friend Spoilers** reveals friend achievement details you have not earned yourself; while it is off, those details stay masked.
It appears only when friends features are enabled.

**Fallback Icons** replaces the built-in placeholder with your own images, one for each of the two masked states shown in the preview above.
Drag an image file or an image link from your browser onto the **Locked** or **Hidden** row, or use **Browse** to pick a file.
The image is copied or downloaded into the plugin's own storage, so the original can be moved or deleted afterwards, and **Clear** restores the built-in icon.
Setting a **Locked** image also replaces the grayscaled unlocked icon that locked achievements otherwise fall back to, so a locked achievement then shows either a provider-supplied locked icon or your image.
An achievement that is both hidden and locked uses the **Hidden** image.
These images are stored outside the icon cache, so clearing the icon cache leaves them in place, and **Reset Display Settings** on the General page clears both.

## Friends Overview page

Grid options editors for every friends surface:

- The **Friend Summaries** grid (the friend list).
- The **Game Summaries** grid for all friends.
- The **Game Summaries** grid for the selected friend.
- The friends **recent achievements** grid.

The Friend Summaries grid's control bar pairs its search box with a **Platform** multi-select dropdown that filters the friend list by provider.
The Game Summaries grid's control bar has two dropdowns after its search box: a **Platform** filter grouped by display provider using the same labels as the grid's Platform column, and an **Ownership** filter with **Owned** and **Unowned** options.

When a game is selected, the Friend Summaries grid is titled with that game's name; when a friend is selected, the Game Summaries grid is titled with that friend's name.
Each title is followed by a ✕ button that clears that selection, and the titles revert to **Friend Summaries** and **Game Summaries** with no ✕ when nothing is selected.
When both a friend and a game are selected, the achievements section header is titled with the friend and game names and its ✕ clears both selections.
The pair view's achievement grid control bar ends with **Unlocked**, **Locked**, and **Hidden** toggle buttons; the Unlocked and Locked toggles appear only when the pair has both unlocked and locked rows, and the Hidden toggle additionally requires hidden locked rows.
Ahead of those toggles sits the same **Compare** dropdown, listing the other friends with cached data for the selected game (the selected friend is excluded).
Picking one adds their avatar and unlock date (or a dimmed Locked label) as a second row in each achievement's Unlocked cell, comparing the selected friend against them; clicking the currently selected friend again clears the comparison, and the selection is session-only and resets when the friend or game selection changes.
Because the rows belong to the selected friend rather than to you, the cell's top row carries the selected friend's avatar, and the tooltip names both friends with their unlock times.
The dropdown also offers you as its first entry, labeled with your platform username for the game's provider (or **Me** when no username is stored for that provider), whenever the selected friend's game is matched to a game in your Playnite library and you have cached achievement progress for it.
Picking yourself overlays your own unlock date (or a dimmed Locked label) onto the friend's rows, rendered exactly like a friend comparison.

Friends marked as favorites on the [Friends settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends) page are starred across the friends surfaces: the Friend Summaries grid shows a star column whose gutter collapses entirely when no listed friend is favorited, the achievement grid's Friend column stars favorited friends, and the Compare dropdown renders a star gutter with favorited friends ordered first.

## Friends Achievements page

This page appears right after Friends Overview when friends features are enabled and configures the Friends' Achievements window.
It holds grid options editors for every grid in that window:

- The **Friend Summaries** grid (the friends list pane).
- The **Game Summaries** grid shown when no friend is selected (all friends aggregated).
- The **Game Summaries** grid for the selected friend.
- The **Achievements** grid, which adds **Start in Category Mode** and **Hide category summary row** options.
- The **Category Grid**.

The window's top summary row follows this page's column and appearance settings (headers, cover images, row height, and game metadata) rather than the View Achievements settings, and switches between an aggregate all-friends row and the selected friend's row when a friend is selected.
Column layouts for each summary-row state are adjustable through the header right-click menu.
The summary row's right-click context menu holds **Refresh Game**, an **Open** submenu, and **Manage Achievements**, plus a **Maintenance** submenu containing **Clear Data** and the exclusion actions.
The **Open** submenu offers **Game**, which launches the game through Playnite and is disabled when the game is not installed, and **Library**, which switches to the Playnite library and selects the game.
The exclusion items are stateful toggles: their labels flip between Include and Exclude based on the game's current state (for example **Exclude from Summaries** becomes **Include in Summaries**).
The View Achievements window's summary row shows the same menu with an added **View Captures** item, disabled when the game has no saved captures (captures are covered on the [Notifications settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications) page).
The Playnite library's right-click game menu groups the same Clear Data and stateful exclusion actions under a **PlayniteAchievements -> Maintenance** submenu.
When a friend is selected, the achievements grid offers a **Categories** toggle in its control bar, with a breadcrumb header to navigate back out of a category, and shows **Avatar** and **Friend** columns by default.
The control bar also carries a **Compare** dropdown, just ahead of the Unlocked/Locked/Hidden toggles, listing the other friends with cached data for the game (the selected friend is excluded).
Picking one adds their avatar and unlock date (or a dimmed Locked label) as a second row in each achievement's Unlocked cell, and the cell's top row carries the selected friend's avatar since the rows belong to them; the tooltip names both friends with their unlock times.
Clicking the currently selected friend again clears the comparison, and the selection is session-only and resets when the friend selection changes.
Like the Friends Overview pair view, the dropdown also offers you as its first entry when the friend's game is matched to a game in your Playnite library and you have cached achievement progress for it, labeled with your platform username for the game's provider (or **Me** when no username is stored); picking yourself overlays your unlock date (or a dimmed Locked label) exactly like a friend comparison.
The friends list pane is titled with the game's name, and the achievements header shows the selected friend's name followed by a ✕ button that clears the friend selection.

## View Achievements Window page

This page was previously named Library.
It holds grid options editors for the View Achievements window: the **Game Summaries** grid, the single-game **Achievements** grid, and the **Category Grid** group with its **Hide Category Summary Row** toggle.

The Game Summaries grid on this page always shows exactly one row, the game the window was opened for, and has no control bar, so it offers no **Show Control Bar**, **Max Rows**, or **Sort by** options.
The Achievements grid's **Show Rarity Glow on Unlocked Icons**, **Color Names by Rarity**, and **Show Column Headers** options apply only to this window; they are independent of the Overview page's Selected Game Achievements grid.

When the window shows a single game, the achievements grid's control bar carries the same **Compare** dropdown, just ahead of the Unlocked/Locked/Hidden toggles, whenever at least one friend has cached achievement data for that game.
It works the same way as the Overview's compare dropdown: the chosen friend's avatar and unlock date (or a dimmed Locked label) appear as a second row in each achievement's Unlocked cell, your own avatar for that achievement's provider appears on the cell's top row, the tooltip names both sides, clicking the currently selected friend again clears the comparison, and the selection resets when the game changes.

## Start Page page

- **Game Scope**: Selects which activity and progress scopes feed the Start Page widgets.
- Grid options editors for the **Game Summaries** widget, the **Recent Achievements** widget, and the **Friends' Recent Achievements** widget.
- **Pie Charts**: Controls center percentages and small-slice behavior for Start Page pie widgets.

## Desktop Theme Integration pages

Each shared theme control gets its own page with an enable switch, its options, and a live preview: Achievement Grid, Compact List, Compact Unlocked List, Compact Locked List, Progress Bar, Stats, Button, View Item, Pie Chart, and Bar Chart.
The enable switch controls whether themes can use that control; a disabled control collapses and reserves no space.
Each switch also applies to the control's SuccessStory-compatible `Plugin*` counterpart in legacy themes, and the matching legacy feature flag binding tracks it (see [Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings)).
The Bar Chart control renders the same Achievements Over Time chart as the Overview, with preset range buttons only (**7D**, **1M**, **3M**, **1Y**, **All**); it has no custom From/To range and no Granularity dropdown, and its bars are grouped automatically by window length exactly as the Overview chart's are (see the Overview page above).
The Achievement Grid page also hosts the grid options for the shared theme grid, including its max height, default sort, and the **Show Control Bar** toggle for the control bar inside the theme grid.
When the control bar is shown, it carries the same **Compare** dropdown as the Overview's selected-game grid, in the same position ahead of the Unlocked/Locked/Hidden toggles, scoped to the theme's selected game and gated the same way (friends features enabled and at least one friend with cached achievement data for that game).
Its Unlocked cells render the comparison the same way too, with your own avatar for the achievement's provider on the top row, the compare friend's avatar on the second row, and a tooltip naming both sides.
The theme grid shows a game summary header row above the achievements, mirroring the View Achievements window's top summary row.
The row appears whenever the selected game has achievement data and hides when there is no data or the control is disabled; there is no separate show/hide toggle.
Right-clicking the header row opens the same game context menu as the View Achievements window's summary row: **Refresh Game**, the **Open** submenu, **Manage Achievements**, **View Captures** (disabled when the game has no saved captures), and a **Maintenance** submenu with **Clear Data** and the stateful exclusion toggles.
The page's **Game Summaries** subsection, between the achievement grid options and the Category Grid subsection, holds the header row's own grid options editor (cover images, game metadata, completion glow, column headers, row height, and date display), with defaults matching the View Achievements summary row (icons rather than covers).
Column visibility, width, order, and alignment for the header row are adjusted through the column right-click menu on the grid itself, like other summary grids.

On every grid, the column right-click menu names the clicked column and, directly beneath the name, shows its current width in pixels in an editable box with a lock button beside it.
Type a number and press Enter to set the width; the neighbouring column absorbs the difference, as a drag does, and the box then reads the width the column actually landed on.
Locking a column protects it from drags: the resize grippers on both of its edges disappear and dragging or typing a width on another column never takes space from it.
It still scales with the grid, so resizing the window shrinks or grows a locked column in proportion with the rest.
A locked column can still be resized by typing a new width, and unlocking restores its grippers.
At least one visible column must stay unlocked, so the last unlocked column's lock button is disabled.
While a boundary is being dragged, a small pixel label appears above each of the two columns sharing it and disappears when the mouse is released.
The page's preview renders a mock summary row above the preview grid.

## Theme Migration pages

The **Theme Migration** group holds the migration and revert pages.
See [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration) for the full walkthrough.

## Related docs

- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements)
- [Manage Achievements: Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor)
- [Theme Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)

## Gotchas

- Display toggles change what the UI renders. They do not remove cached data.
- The pie center percentage always uses exact counts, so it can differ from the visible slices when small slices are hidden or rounded.
- The fullscreen build has a separate main menu entry called **Achievements Overview** because fullscreen does not have the normal desktop top-panel entry. It also has an **Open Plugin Settings** main menu entry that hosts the settings UI in a managed popout window, because fullscreen cannot open Playnite's native plugin-settings dialog; closing that window saves.
- Global icon options here set defaults. Use the icon fields on the [Manage Achievements Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab when you need per-achievement overrides for one game.
- Cover image usage is a presentation choice, not a provider-matching choice.
- The completion glow only appears in friends grids scoped to a single friend (the selected friend's game list and drilled friend category grids); grids that aggregate multiple friends never show it.
- The completion glow replaced the earlier **Show Completion Border** option; the old border setting's value is not carried over, and the glow starts enabled by default.
- Data grid column headers cycle between ascending, descending, and the default sort when clicked repeatedly.
