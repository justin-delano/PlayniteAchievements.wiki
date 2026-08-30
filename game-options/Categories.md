## What this tab does

The Categories tab lets you organize achievements inside one game with category labels and category-type flags. Those labels and types then show up in filters elsewhere in the plugin.

## What the controls do

- **Search box**: Filters the current game's achievements.
- **Filter by Category Type**: Filters rows by type. The current UI supports Default, Base, DLC, Update, Subset, Singleplayer, Multiplayer, Collectable, Missable, Difficulty, Stackable, Softcore, and Hardcore. Update is assigned automatically to Steam achievements that SteamHunters reports in a post-launch game update group; because an update is free content added to the base game, those achievements carry both Base and Update. Subset is assigned automatically to RetroAchievements achievements that belong to a subset rather than the base set. Both Update and Subset can also be assigned manually like Base or DLC. Softcore and Hardcore are assigned automatically to unlocked RetroAchievements achievements based on how they were earned, so they appear in filters but not in the manual type-assignment menus.
Default also appears only in filters; it marks achievements with no assigned type and is applied automatically when an achievement's last type is removed.
- **Filter by Category Label**: Filters rows by the custom labels already used in the game.
- **Select All / Deselect All**: Bulk-selects rows.
- **Reset**: Clears custom category overrides for the game.
- **Bulk edit**: Opens the controls for assigning type flags and labels to the selected rows.
- **Apply to Selected**: Applies the chosen label and type selection to the current selection.
- **Reset Selected**: Clears category data from the selected rows.
- **Rename Label**: Renames an existing category label across the game.
- **Category list**: Renames categories, sets category art, and drag-reorders categories into a custom display order. Its **Reset** button opens a dropdown with three selective actions — **Order**, **Name**, and **Category Art** — each clearing only that aspect of your category customizations, and each enabled only when that aspect actually has custom data.
- **Merge column**: Each row in the category list has a per-row **Merge** button that folds that category into another one. The button is disabled when the game has only one category.

The Default category cannot be renamed or merged away; it is the fallback bucket for achievements without an explicit category, so its rename field and Merge button are disabled.
The Default row is always listed in the category list, even when every achievement has an explicit provider category and the bucket is empty (shown with 0/0 progress), so you can set its Category Art and select its "use for game summaries" radio ahead of time.
Merging another category into Default remains available as a way to un-categorize its achievements.

## Per-achievement Type, Set Label, and Clear menu

Right-clicking a row in this tab, and the achievement grid's row options menu elsewhere in the plugin, exposes a **Type** selector, **Set Label...**, and **Clear** for individual achievements.
In the achievement grid these sit under a **Categories** submenu; in this tab they are the top-level items of the row's context menu.
The **Type** selector is a checkable list of the assignable category types, with the achievement's current types pre-checked.
Checking a type adds it to the achievement, and unchecking a type removes it, including auto-assigned types such as the Update tag SteamHunters reports or the Subset tag RetroAchievements reports.
Removing an achievement's last remaining type falls back to Default.
The selector works on a single right-clicked achievement, and in this tab it also applies to a multi-row selection; for a selection, a type shows as checked only when every selected achievement already carries it, and toggling it adds or removes that type across the whole selection.
**Set Label...** opens a dialog to enter a custom category label for the selection.
**Clear** removes the custom label and type overrides from the selection, reverting those achievements to their provider values.

The top-of-tab bulk editor is additive: its Type selector and **Apply to Selected** stamp the chosen types onto the selection without removing any existing types, whereas the row context menu's **Type** selector both adds and removes.

The tab's achievement list live-sorts: category edits update the affected cells in place, and an edited row repositions to its new sorted spot only while a column sort is active, leaving the list order untouched otherwise.

## Merging categories

Clicking a row's **Merge** button opens a small popup showing the source category as read-only text and a dropdown for picking a target category from every other category in the game.
Confirming with **Merge** moves every achievement in the source category into the target category, re-labeling those achievements so the source category no longer exists.
The dropdown draws the game's categories as a tree, with the source category shown in its place but not pickable as its own target.
The popup remembers its window position between uses.

Merging replaces the moved achievements' group-based type tag with the target category's group-based type.
The group-based types are Base, DLC, Update, and Subset, and an achievement never keeps two conflicting group tags after a merge (for example, it is never left with both Base and DLC).
If the target category has no group-based type, the moved achievements' group tag is cleared.
All other type tags — Missable, Stackable, Difficulty, Collectable, Singleplayer, Multiplayer, Softcore, and Hardcore — are preserved on each moved achievement.

If the merged-away source category was the game's "use for game summaries" art source, that selection is reset to none.
If the target category was the summary-art source, it is left unchanged.

## Category ordering

Every surface that groups or filters by category (the Overview category view, the View Achievements window, modern theme grids, and the category filter dropdowns) uses the same order.
By default, categories appear in the order they first appear in the game's achievement list: the provider's definition order, or your custom order from the [Achievement Order](https://github.com/justin-delano/PlayniteAchievements/wiki/Achievement-Order) tab when one exists.
Achievements without a category form the localized Default group at the position of the first uncategorized achievement.
Drag-reordering categories in this tab overrides that default order on every surface.
Category groups do not reorder when you re-sort the achievement grid columns.
In category-grouped views, the category list's name column is headed **Category**, and clicking its column headers cycles ascending, descending, and back to the default category order.

Category dropdowns show that same order as a tree.
Every dropdown that lists categories shows one row per category with its own name only, placed under its parent by connector lines, and its full path on hover: the category filter in the achievement grid's control bar and on this tab, the Filters tab's category filter, the bulk-edit category picker, the **Set Label...** dialog, and the Merge target picker.
A parent category that holds no achievements of its own is drawn so its children have something to sit under, but it cannot be checked or picked.
For a game whose categories are not nested, the dropdowns look exactly as they always have, with no indent.

## Category art

Each category has a single **Category Art** slot in the category list, with a preview, a URL or file path box, a browse button, drag-and-drop support, and a clear button.
For Steam games with the [Use SteamHunters for Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Steam) setting enabled, DLC categories receive default wide banner art from the Steam store during refreshes.
RetroAchievements games receive default art from RetroAchievements icons: the base game category receives the base set's official icon, and with subset fetching enabled each subset category receives the subset's official icon.
Art you set here always wins over those provider defaults.
Clearing custom art reverts to the provider default when one exists, and the preview shows that default as the revert target.
Categories without any art fall back to the game's cover or icon; the display option **Use Covers Instead of Icons for Missing Art** chooses which (see [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)).
The fallback order everywhere is: your override, then the provider default, then the game cover or icon per that display option.

## What persists across cache clears

- Category labels persist across cache clears.
- Category-type overrides persist across cache clears.

## How it interacts with filters

- Categories organize achievements. They do not hide achievements by themselves.
- Use [Filters](https://github.com/justin-delano/PlayniteAchievements/wiki/Filters) when you want to remove achievements from achievement views or only exclude them from summaries.
- Overview and View Achievements filters use the category data you define here.

## Related docs

- [Filters](https://github.com/justin-delano/PlayniteAchievements/wiki/Filters)
- [Achievement Order](https://github.com/justin-delano/PlayniteAchievements/wiki/Achievement-Order)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)

## Gotchas

- Categories are per-game, not global taxonomies for your whole library.
- Bulk edits are safer if you filter first instead of selecting from the full list blindly.
- Custom category icon and cover images set before the single Category Art slot existed are not carried over; re-set Category Art here for those categories.
- Category art from `.pa` packages exported before the Category Art change is not restored on import.
