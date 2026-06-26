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
