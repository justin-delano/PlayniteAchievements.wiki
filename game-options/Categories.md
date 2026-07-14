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
- **Category list**: Renames categories, sets category images, and drag-reorders categories into a custom display order.

## Category Ordering

Every surface that groups or filters by category (the Overview category view, the View Achievements window, modern theme grids, and the category filter dropdowns) uses the same order.
By default, categories appear in the order they first appear in the game's achievement list: the provider's definition order, or your custom order from the [Achievement Order](https://github.com/justin-delano/PlayniteAchievements/wiki/Achievement-Order) tab when one exists.
Achievements without a category form the localized Default group at the position of the first uncategorized achievement.
Drag-reordering categories in this tab overrides that default order on every surface.
Category groups do not reorder when you re-sort the achievement grid columns.

## Category Images

The category list in this tab lets you set a custom icon and cover image per category.
For Steam games with the [Use SteamHunters for Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Steam) setting enabled, DLC categories receive default images from the Steam store during refreshes; base-game and update categories fall back to the game's own icon and cover.
RetroAchievements games work the same way: the base game category receives the game's official RetroAchievements icon and box art as defaults, and with subset fetching enabled each subset category receives the subset's official icon and box art (the icon is reused when no box art exists).
Images you set here always win over those defaults.
Clearing a custom image reverts to the provider default when one exists, and the icon/cover preview shows that default as the revert target.
The fallback order everywhere is: your override, then the provider default, then the game icon or cover.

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
