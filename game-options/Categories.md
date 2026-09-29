## What this tab does

The Categories tab lets you organize achievements inside one game with category labels and category-type flags. Those labels and types then show up in filters elsewhere in the plugin.
The tab is split into two sub-tabs: **Assign Achievements**, which lists the game's achievements for assigning types and labels, and **Manage Categories**, which lists the categories themselves.

## What the controls do

These controls sit on the **Assign Achievements** sub-tab; the **Manage Categories** sub-tab is described in its own sections below.

- **Search box**: Filters the current game's achievements.
- **Filter by Category Type**: Filters rows by type. The current UI supports Default, Base, DLC, Update, Subset, Singleplayer, Multiplayer, Progression, Side Progression, Win Condition, Collectable, Difficulty, Miscellaneous, Missable, Unobtainable, Stackable, Softcore, and Hardcore, listed in that order: which set an achievement belongs to, which play mode it needs, what kind of goal it is, whether it can still be earned, and how it was earned. Side Progression marks optional content such as side quests, and Miscellaneous marks achievements that fit none of the other kinds; both are assigned manually only. Update is assigned automatically to Steam achievements that SteamHunters reports in a post-launch game update group; because an update is free content added to the base game, those achievements carry both Base and Update. Subset is assigned automatically to RetroAchievements achievements that belong to a subset rather than the base set. Both Update and Subset can also be assigned manually like Base or DLC. Progression and Missable are assigned automatically to RetroAchievements achievements that RetroAchievements types as progression (Progression), win condition (Win Condition), or missable (Missable), and all three can also be assigned manually. Softcore and Hardcore are assigned automatically to unlocked RetroAchievements achievements based on how they were earned, so they appear in filters but not in the manual type-assignment menus. Missable means an achievement can still be earned but only for a limited time or before a point of no return; Unobtainable means it can no longer be earned at all. Unobtainable is assigned automatically to officially unobtainable World of Warcraft achievements, Guild Wars 2 Historical achievements, League of Legends challenges that Riot archives, whose end date has passed, or that belong to a past year's seasonal set (a current-year seasonal set and a challenge with a future end date are Missable instead), and Steam achievements SteamHunters marks unobtainable or broken, and can also be assigned manually.
Default also appears only in filters; it marks achievements with no assigned type and is applied automatically when an achievement's last type is removed.
- **Filter by Category Label**: Filters rows by the custom labels already used in the game.
- **Select All / Deselect All**: Bulk-selects rows.
- **Reset**: Clears custom category overrides for the game.
- **Bulk edit**: Opens the controls for assigning type flags and labels to the selected rows.
- **Apply to Selected**: Applies the chosen label and type selection to the current selection.
- **Reset Selected**: Clears category data from the selected rows.
- **Rename Label**: Renames an existing category label across the game.

## Per-achievement Type, Set Label, and Clear menu

Right-clicking a row in this tab, and the achievement grid's row options menu elsewhere in the plugin, exposes a **Type** selector, **Set Label...**, and **Clear** for individual achievements.
In the achievement grid these sit under a **Categories** submenu; in this tab they are the top-level items of the row's context menu.
The **Type** selector is a checkable list of the assignable category types, with the achievement's current types pre-checked.
Checking a type adds it to the achievement, and unchecking a type removes it, including auto-assigned types such as the Update tag SteamHunters reports or the Subset tag RetroAchievements reports.
Removing an achievement's last remaining type falls back to Default.
The selector works on a single right-clicked achievement, and in this tab it also applies to a multi-row selection; for a selection, a type shows as checked only when every selected achievement already carries it, and toggling it adds or removes that type across the whole selection.
**Set Label...** opens a dialog to enter a custom category label for the selection.
The **Set Label...** dialog and the bulk editor's category picker offer every category the Manage Categories sub-tab shows, including empty ones, so achievements can be assigned into an empty subcategory.
**Clear** removes the custom label and type overrides from the selection, reverting those achievements to their provider values.

The top-of-tab bulk editor is additive: its Type selector and **Apply to Selected** stamp the chosen types onto the selection without removing any existing types, whereas the row context menu's **Type** selector both adds and removes.

The tab's achievement list live-sorts: category edits update the affected cells in place, and an edited row repositions to its new sorted spot only while a column sort is active, leaving the list order untouched otherwise.

## The Manage Categories sub-tab

The **Manage Categories** sub-tab holds the category list: each row has a rename box, the Category Art slot, the category's unlock progress, the "use for game summaries" radio, and the **Filters** button (see Filtering a whole category below), and dragging rows sets a custom display order (see Category ordering below).
Two buttons sit in the sub-tab's header:

- **Add**: Instantly creates an empty category named "New Category" (suffixed for uniqueness when that name is taken), scrolls the list to it, and focuses its rename box.
- **Reset**: Opens a dropdown with three selective actions — **Order**, **Name**, and **Category Art** — each clearing only that aspect of your category customizations.
**Order** restores the provider structure and clears the custom display order in one step: every category returns to the parent its provider gave it, keeping any rename (**Name** still owns names).
User-created categories have no provider parent of their own and stay where you put them.
**Order** is enabled when either a custom order or custom nesting exists; **Name** and **Category Art** are each enabled only when that aspect actually has custom data.

Empty categories persist across window reopens and Playnite restarts because they live in the game's category order.
That also means the **Reset** dropdown's **Order** action removes them, since an empty category exists only in that order list; an empty category that carries category art or the game-summary selection survives the reset.

The Default category has no row actions: it cannot be renamed, made a subcategory, merged away, duplicated, or deleted, because it is the fallback bucket for achievements without an explicit category.
The Default row is always listed in the category list, even when every achievement has an explicit provider category and the bucket is empty (shown with 0/0 progress), so you can set its Category Art and select its "use for game summaries" radio ahead of time.
Merging another category into Default remains available as a way to un-categorize its achievements.

## Filtering a whole category

The right-most column of the category list, **Filters**, applies one of the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab's three filter scopes to a category's achievements in one step.
The choices are the same ones the Editor's Filters column offers per achievement: **None** shows the achievement everywhere, **Summaries** still lists it in achievement views but leaves it out of summary surfaces and their counts, and **All** hides it from achievement views as well, and from all counts.
This is how a subset you never want counted — a RetroAchievements romhack subset, for example — is excluded from the game's totals wholesale.

Click the cell's button and pick a scope from its menu to write it onto every achievement in that category.
Subcategories are not included: each keeps its own scope, so filter them from their own rows.
The category itself stores nothing: the scope lives on the achievements, exactly as if you had set it on each row of the Editor tab.
That also means the push is one-way. Changing a single achievement's scope on the Editor tab afterwards does not change the category, and re-picking a scope here overwrites what you did there for the whole category.

The button shows what the category's achievements currently agree on.
When they disagree — after editing one of them on the Editor tab, for instance — the button is blank to say the category is mixed.
The button is disabled for a category that holds no achievements of its own, such as a parent whose achievements all sit in subcategories, or the Default row while that bucket is empty.

## Subcategories and drag-and-drop

Categories can be subcategories of other categories, up to 8 levels deep.
Where you drop a dragged row decides what happens: dropping onto the middle of another row makes the dragged category a subcategory of that row, previewed as an outline around the target row, while dropping on the top or bottom quarter of a row is an insert-line drop into the gap between rows.
An insert-line drop adopts the gap's level, not just its position: dropping between two nested siblings makes the dragged category their sibling right there, dropping in the gap directly under a parent row makes it that parent's first child, and dropping past the last row makes it top level at the end.
The insert line indents to show the level the drop will land at.
When the gap's level cannot be adopted — because it would create a cycle, exceed the 8-level depth limit, or collide with a same-named sibling — the drop falls back to a plain reorder at the dragged item's current level.
Rows that cannot take the dragged categories as subcategories on a middle-of-row drop likewise fall back to the plain reorder.
Both work with a multi-row selection.
Dragging a parent visibly carries its whole subtree, a drop can never split a subtree, and the list snaps to tree order as soon as you drop.
Each row also has two arrow buttons: one makes the category a subcategory of the category above it, and one moves it out one level.

## The category row right-click menu

Right-clicking a category row opens a menu of row actions.
With a multi-row selection, **Make subcategory of** and **Make top level** apply to every selected category, **Duplicate** and **Delete** act on each selected category, and **Merge into** is offered only for a single row.

- **Make subcategory of**: A scrollable tree submenu of valid parents. It excludes the moved categories themselves and their subtrees, the Default category, and any parent that would exceed the 8-level depth limit or collide with an existing same-named sibling.
- **Make top level**: Moves the selected categories back to the top level.
- **Merge into**: A tree submenu of merge targets that folds the category into the one you pick (see Merging categories below). Targets inside the source category's own subtree are excluded.
- **Duplicate**: Creates an empty sibling copy under a unique name, with the same parent and the same category art. The source's achievements and subtree are not copied.
- **Delete**: Removes the category and its whole subtree, moving the achievements inside back to the Default category. A confirmation prompt appears when any achievements are affected; empty categories delete without a prompt.

## Merging categories

Picking a target in a row's **Merge into** submenu moves every achievement in the source category and its subtree into the target category, re-labeling those achievements so the source category no longer exists.
Merging into the Default category un-categorizes those achievements.

Merging replaces the moved achievements' group-based type tag with the target category's group-based type.
The group-based types are Base, DLC, Update, and Subset, and an achievement never keeps two conflicting group tags after a merge (for example, it is never left with both Base and DLC).
If the target category has no group-based type, the moved achievements' group tag is cleared.
All other type tags — Singleplayer, Multiplayer, Progression, Side Progression, Win Condition, Collectable, Difficulty, Miscellaneous, Missable, Unobtainable, Stackable, Softcore, and Hardcore — are preserved on each moved achievement.

If the merged-away source category was the game's "use for game summaries" art source, that selection is reset to none.
If the target category was the summary-art source, it is left unchanged.

## Category ordering

Every surface that groups or filters by category (the Overview category view, the View Achievements window, modern theme grids, and the category filter dropdowns) uses the same order.
By default, categories appear in the order they first appear in the game's achievement list: the provider's definition order, or the custom order you dragged the rows into on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab when one exists.
Achievements without a category form the localized Default group at the position of the first uncategorized achievement.
Drag-reordering categories in this tab overrides that default order on every surface.
Category groups do not reorder when you re-sort the achievement grid columns.
In category-grouped views, the category list's name column is headed **Category**, and clicking its column headers cycles ascending, descending, and back to the default category order.

Category dropdowns show that same order as a tree.
Every dropdown that lists categories shows one row per category with its own name only, placed under its parent by connector lines, and its full path on hover: the category filter in the achievement grid's control bar, on this tab and on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab, the bulk-edit category picker, the **Set Label...** dialog, and the **Make subcategory of** and **Merge into** submenus in the category row's right-click menu.
In the filter dropdowns, a parent category that holds no achievements of its own is drawn so its children have something to sit under, but it cannot be checked; the bulk-edit picker and the **Set Label...** dialog instead offer every category the Manage Categories sub-tab shows, including empty ones.
For a game whose categories are not nested, the dropdowns look exactly as they always have, with no indent.

## Category rows in category mode

What a category row counts while an achievement grid is in category mode follows its collapsed state.
An expanded category row counts only the achievements directly in it, so the visible rows never count an achievement twice and a category that holds only subcategories shows no numbers of its own.
A collapsed category row absorbs its hidden subtree: the progress bar, percent, unlocked/total counts, points, rarity badges, and trophy counts include every achievement nested under the category, and the completed badge appears when that whole subtree is unlocked.
Drilling into a category opens exactly what its numbers described: a collapsed row opens every achievement in its subtree, an expanded row opens only its direct achievements, and an expanded category that holds no achievements of its own opens its subtree rather than an empty list.
The summary header above the drilled list restates the row you clicked, so the header always matches the list.
Sorting the category list by a column always sorts on the displayed values.
The per-game category view, the friends' achievements category view, and the Modern theme achievement data grid's category mode all behave this way.
The theme-facing published category summaries (the [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists) binding surface themes consume) always count own achievements only.

## Collapsing subtrees in category mode

Every category row that opens a subtree carries a small circled minus on its connector line, at the point where the tree drops toward its children.
Clicking it hides the whole subtree and the glyph becomes a circled plus that brings the subtree back; clicking anywhere else on the row still opens the category's achievements as before.
While a subtree is hidden, its category row reports the combined progress of everything beneath it (see above); expanding it returns the row to its own achievements as the children reappear with theirs.
While the category list is showing, **Expand All** and **Collapse All** buttons appear beside the list's search box; they disappear when the list has nothing nested to collapse.
Typing in the category search shows every matching row regardless of collapsed state, and sorting by a column flattens the tree, so both temporarily hide the collapse toggles and return every row to its own counts; clearing the search or the sort restores the collapsed view exactly as it was.
Collapsed state also survives drilling into a category and coming back, but resets when the view is closed.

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

- Categories organize achievements. A category label by itself hides nothing; what hides an achievement is the filter scope stored on it.
- The Manage Categories sub-tab's **Filters** column is a bulk way to write that scope onto a whole category subtree (see Filtering a whole category above); the Filters column on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab sets it per achievement.
- Overview and View Achievements filters use the category data you define here.

## Related docs

- [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)

## Gotchas

- Categories are per-game, not global taxonomies for your whole library.
- Bulk edits are safer if you filter first instead of selecting from the full list blindly.
- Custom category icon and cover images set before the single Category Art slot existed are not carried over; re-set Category Art here for those categories.
- Category art from `.pa` packages exported before the Category Art change is not restored on import.
