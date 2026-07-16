## What This Tab Does

The Categories tab lets you organize achievements inside one game with category labels and category-type flags. Those labels and types then show up in filters elsewhere in the plugin.

## What The Controls Do

- **Search box**: Filters the current game's achievements.
- **Filter by Category Type**: Filters rows by type. The current UI supports Default, Base, DLC, Singleplayer, Multiplayer, Collectable, Missable, Difficulty, Stackable, Softcore, and Hardcore. Softcore and Hardcore are assigned automatically to unlocked RetroAchievements achievements based on how they were earned, so they appear in filters but not in the manual type-assignment menu.
- **Filter by Category Label**: Filters rows by the custom labels already used in the game.
- **Select All / Deselect All**: Bulk-selects rows.
- **Reset**: Clears custom category overrides for the game.
- **Bulk edit**: Opens the controls for assigning type flags and labels to the selected rows.
- **Apply To Selected**: Applies the chosen label and type selection to the current selection.
- **Reset Selected**: Clears category data from the selected rows.
- **Rename Label**: Renames an existing category label across the game.
- **Category list**: Renames categories, sets category art, and drag-reorders categories into a custom display order. Its **Reset** button opens a dropdown with three selective actions — **Order**, **Name**, and **Category Art** — each clearing only that aspect of your category customizations, and each enabled only when that aspect actually has custom data.

## Category Ordering

Every surface that groups or filters by category (the Overview category view, the View Achievements window, modern theme grids, and the category filter dropdowns) uses the same order.
By default, categories appear in the order they first appear in the game's achievement list: the provider's definition order, or your custom order from the [Achievement Order](https://github.com/justin-delano/PlayniteAchievements/wiki/Achievement-Order) tab when one exists.
Achievements without a category form the localized Default group at the position of the first uncategorized achievement.
Drag-reordering categories in this tab overrides that default order on every surface.
Category groups do not reorder when you re-sort the achievement grid columns.
In category-grouped views, the category list's name column is headed **Category**, and clicking its column headers cycles ascending, descending, and back to the default category order.

## Category Art

Each category has a single **Category Art** slot in the category list, with a preview, a URL or file path box, a browse button, drag-and-drop support, and a clear button.
For Steam games with the [Use SteamHunters for Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Steam) setting enabled, DLC categories receive default wide banner art from the Steam store during refreshes.
RetroAchievements games receive default art from RetroAchievements icons: the base game category receives the base set's official icon, and with subset fetching enabled each subset category receives the subset's official icon.
Art you set here always wins over those provider defaults.
Clearing custom art reverts to the provider default when one exists, and the preview shows that default as the revert target.
Categories without any art fall back to the game's cover or icon; the per-grid display option **Fall back to game covers instead of game icons for categories without art** chooses which (see [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)).
The fallback order everywhere is: your override, then the provider default, then the game cover or icon per that display option.

## What Persists Across Cache Clears

- Category labels persist across cache clears.
- Category-type overrides persist across cache clears.

## How It Interacts With Filters

- Categories organize achievements. They do not hide achievements by themselves.
- Use [Filters](https://github.com/justin-delano/PlayniteAchievements/wiki/Filters) when you want to remove achievements from achievement views or only exclude them from summaries.
- Overview and View Achievements filters use the category data you define here.

## Related Docs

- [Filters](https://github.com/justin-delano/PlayniteAchievements/wiki/Filters)
- [Achievement Order](https://github.com/justin-delano/PlayniteAchievements/wiki/Achievement-Order)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)

## Gotchas

- Categories are per-game, not global taxonomies for your whole library.
- Bulk edits are safer if you filter first instead of selecting from the full list blindly.
- Custom category icon and cover images set before the single Category Art slot existed are not carried over; re-set Category Art here for those categories.
- Category art from `.PA.ZIP` files exported before the Category Art change is not restored on import.
