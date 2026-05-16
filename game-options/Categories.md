## What This Tab Does

The Categories tab lets you organize achievements inside one game with both category labels and category-type flags. Those labels then show up in filters elsewhere in the plugin.

> Screenshot placeholder: [categories-tab]

## What The Controls Do

- **Search box**: Filters the current game's achievements.
- **Category Type filter**: Filters rows by type. The current UI supports Default, Base, DLC, Singleplayer, Multiplayer, Collectable, Missable, Difficulty, Stackable, Ignored, and SummaryIgnored.
- **Category Label filter**: Filters rows by the custom labels already used in the game.
- **Select All / Deselect All**: Bulk-selects rows.
- **Reset**: Clears custom category overrides for the game.
- **Bulk edit expander**: Opens the controls for assigning type flags and labels to the selected rows.
- **Apply To Selected**: Applies the chosen label and type selection to the current selection.
- **Reset Selected**: Clears category data from the selected rows.
- **Rename Label**: Renames an existing category label across the game.

## What Persists Across Cache Clears

- Category labels persist across cache clears.
- Category-type overrides persist across cache clears.

## How It Interacts With Global Settings

- Sidebar and single-game filters use the category data you define here.
- Achievements marked Ignored are hidden everywhere, while SummaryIgnored excludes them from sidebar summaries and pie charts but keeps them visible in per-game lists.
- Display settings do not change category logic, but they do change how achievement rows and lists present those results.

## Related Docs

- [Achievement Order](https://github.com/justin-delano/PlayniteAchievements/wiki/Achievement-Order)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)

## Gotchas

- Categories are per-game, not global taxonomies for your whole library.
- Bulk edits are safer if you filter first instead of selecting from the full list blindly.






