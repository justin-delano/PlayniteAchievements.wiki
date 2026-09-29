## What this tab does

The Editor tab is the one place where a game's achievements are edited.
It lists every achievement the game has — the provider's own and any you authored — in one grid, and each row can be renamed, re-described, re-iconed, re-categorized, filtered, noted, made a goal, or made a capstone.
It replaces the separate Filters, Order, Goals, Notes, Icons and Custom tabs, which all edited one facet of the same list.

The tab stays in the navigation rail even when the game has no cached achievements, because that is where custom achievements are authored from nothing.

## The header

The heading names where the achievements come from: the manual link, the custom bucket, or the provider.

For a game that can be manually tracked, a **Manual Tracking** button opens the [manual-link wizard](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking) in its own window; the same button relinks a game that is already linked.
A linked game also carries **Unlink Manual Tracking**, and a **Provider** dropdown that chooses which platform the game displays as.
A game whose achievements are all your own instead carries a custom-provider picker with **Add** and **Edit** beside it, for defining a provider of your own.

The buttons on the right of the header act on the tab as a whole or on the current selection:

- **Undo** and **Redo** step through this tab's edit history; the tooltip names the edit each one would reverse. `Ctrl+Z` and `Ctrl+Y` (or `Ctrl+Shift+Z`) do the same, except while a text box has focus, where the box keeps its own undo.
- **Add** appends a new authored achievement, and **Duplicate** copies the selected ones as authored achievements, so a provider achievement can be the starting point for one of your own. A second **Add** sits under the grid.
- **Revert** clears your customization for the selected achievements so they show the provider's values again. It asks first, naming the achievement or the count.
- **Delete** removes the selected achievements, and is offered only when every selected row is one you authored: a provider achievement would come back on the next refresh.
- **Auto Capstone** points a capstone at the game's platinum trophy, authoring one when the game has no platinum (see [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)).
- **Reset Order** drops the custom achievement order and returns the game to provider order. It is enabled only while a custom order exists.
- **Import** reads a `.pa` file: a custom-achievements package is merged into the list, and a whole-game package replaces the game's custom data. **Export** offers this game's whole custom data, its custom achievements, or an empty template to author against.
- **Reset All** drops every customization the game carries, authored achievements included, and reloads the grid so it shows what the providers supply. It asks first.

## Narrowing the list

The search box above the grid matches achievement name, description and API name.
Four drop-downs narrow the list further, each the same summary-button-over-checkable-menu the achievement grids use: tick nothing and that facet restricts nothing.

- **Category** lists the game's categories as the tree they describe, with the same connector lines the category list draws.
- **Type** matches a row when any of the category types it carries is ticked. It offers the same list as the Categories tab's type filter: Default, which matches achievements with no type, every assignable type, and the Softcore and Hardcore unlock modes RetroAchievements derives.
- **State** offers Unlocked, Locked and Hidden as alternatives rather than as three independent switches. A hidden achievement is also either locked or unlocked, so ticking Hidden *adds* the hidden rows to whatever else is ticked instead of excluding the rest; ticking Hidden on its own shows only the hidden achievements.
- **Customization** narrows to the rows you have touched, or to the rows you have not. It is the counterpart to the marker each customized row carries.

Narrowing only changes what the grid shows.
The rows behind it stay whole, so every write still sees the game's complete, ordered list.

**Select All** selects every achievement the grid is currently showing, which with a filter active is the matching subset — that is what makes a bulk edit over a search possible.
**Deselect All** clears the selection.

## The grid

Each row is one achievement.
The columns can be resized, reordered, and hidden through the menu on any column header; the drag handle, status and unlocked columns are pinned to the left edge and cannot be hidden.
The header menu also names the clicked column and offers the same pixel width box and lock button as the other grids (see [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)).

- **Drag handle**: the whole cell is the handle, and dragging it moves the row. A thin bar down the left of this cell marks a row you have customized, and its tooltip names which facets, or names the row as one you authored.
- **Status**: the same unlocked, capstone and goal glyphs the other achievement grids draw.
- **Unlocked**: a tick, editable only on an achievement you authored or on a manually tracked game. A provider owns its own unlock state.
- **Icon**: the achievement's art, and a drop target in its own right (see below).
- **Name** and **Description**: editable text. Enter commits and Shift+Enter starts a new line; leaving the box commits as well.
- **Unlock time**: a tick that says whether a time is stored, with a date picker and a time box beside it. Only an unlocked achievement can carry one, because the timestamp is a correction to an unlock that already happened.
- **Hidden**, **Goal**, **Capstone**: per-achievement flags, described below.
- **Rarity**: an unlock percentage, or a tier picked from the cell's menu. Rarity is user input only on an achievement you authored; a provider achievement derives it from the unlock percentages the provider supplies. An authored achievement always has a rarity: a new one starts at Common, and clearing the box sets it back to Common. When several achievements are selected, a blank box means their rarities differ; clearing it sets all of them to Common.
- **Trophy**, **Points**, **Progress**: the trophy grade badge, the point value, and the progress numerator and denominator.
- **Category** and **Type**: the achievement's category assignment and its category types, each picked from the cell's menu.
- **Filters**: the achievement's filter scope — **None**, **Summaries** (still listed, but left out of summary surfaces and their counts), or **All** (hidden from achievement views as well, and from all counts).
- **Note**: a one-line preview with the full note on the tooltip, and an **Edit** button that opens the note dialog.

Right-clicking a row opens a menu built from the whole selection: Capstone (offered only for a single row, because a capstone is a property of the game), Goal, Filters, Category, Type, Note, and then Duplicate, Revert and Delete.
A tick in that menu means every selected row already carries that value; a mixed selection shows none, and picking the entry applies it to all of them.

## Editing several achievements at once

Select several rows and the details pane on the right says so, and edits all of them.
Editing a routed cell in the grid does the same: a tick, a committed text box, or a pick from a cell menu is applied to the whole selection, not only to the row that was clicked.
A blank tick or an empty field means the selected rows disagree; setting it applies that value to all of them.

The details pane on the right can be folded away with the chevron in its header, handing the width to the grid, and brought back from the strip it leaves behind.
The pane carries the same fields as the columns, plus the icon overrides and the achievement's API name pinned at its foot.

## Order

Row order is the achievement order, so the list is reordered by dragging rows directly.
Ctrl and Shift select several rows first, and a multi-row drag moves them together; a count follows the cursor.
Authored achievements take part like any other row, which is what lets one sit between two provider achievements.

Dropping the custom order is **Reset Order** in the header.

The goal list is derived from the grid's row order rather than kept separately: the goals are written out in the order their rows sit in the grid, so reordering goals reorders the grid, and reordering the grid reorders the goals.

## Goals

A goal is an achievement you are currently working toward.
Tick the **Goal** column, use the row menu, or use the tick in the details pane.

Goals are pinned to the front of achievement lists after sorting, so neither the active sort nor a custom order pushes them down, and theme-facing achievement lists use the same goals-first order.
A goal shows a tack pin in place of the padlock, and that marker takes priority over the capstone marker.
Goals can also be toggled from the achievement row options menu in achievement views, using **Set as Goal**.

An unlocked achievement cannot be a goal: the toggle is disabled on one, and a goal clears when its achievement unlocks.

## Capstones

The **Capstone** column pairs a muted tick that reports state with a small button that acts, its glyph and tooltip saying whether the click would add a capstone, replace the one the category already has, or remove this one.
The details pane carries the same pair with the action spelled out in words, along with the category's current capstone and — while the game holds exactly one — the game's.
The row menu offers Capstone for a single-row selection.

**Auto Capstone** in the header points a capstone at the game's platinum trophy, authoring one when the game has none.

[Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones) covers what a capstone means, the one-per-category rule, inheritance, and what counts as completed.

## Notes

The **Edit** button in the Note column, the Note entry in the row menu, and the Edit button in the details pane all open the same note dialog.
The dialog has **Bold**, **Italic** and **Underline** buttons that insert the supported markers, a **Preview** of how the note will render, **Save**, and **Clear**.

Notes support these markers:

- `**bold**`
- `*italic*`
- `__underline__`

A note edited from a cell is routed to the whole selection the same way the details pane's Edit button is.

## Icons

The details pane carries the two icon variants an achievement can have, each as a row with a badge naming the variant, a live preview, a path box, a clear button and a browse button.
The top row is the unlocked icon and the bottom row the locked one.

- The path boxes accept absolute `http://` or `https://` URLs, managed local files, and local images or browser images dragged onto them.
- **Browse (`...`)** opens a file picker for `png`, `jpg`, `jpeg`, `bmp`, `gif`, `tif` and `tiff`.
- The clear button beside a box clears that variant only, reverting it to the provider icon. It appears only when there is something to clear.
- The grid's own **Icon** cell is a drop target as well, so artwork dragged onto an achievement's icon sets that achievement's unlocked icon without going by way of the pane.

There is no save button.
Each override commits when the input completes: on focus loss, Enter, file selection, drag-and-drop, or clear.
Local files are copied into plugin-managed storage, so they still work if the original moves.

There is no **Open Icons Folder** button for achievement icons.
The [Category](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) tab has a button of that name, but it opens the category art folder, not the achievement icon folder.

## Revealing hidden achievements

A locked hidden achievement's icon, name, description, trophy grade and point value are masked the same way the achievement grids mask them, so opening the editor does not spoil what the achievement is.

Each masked cell can be clicked to reveal it, and the name and description cells carry their own small toggle that reveals and re-masks that facet for that row alone: reading one is not a reason to spoil the other.
The column headers carry the same toggle for every masked row on screen at once, and the icon column's header steps every icon through its stages — the spoiler cover, the art as it is drawn while locked, and the art as it is drawn once unlocked — so a locked achievement can be seen as it will look once it is not.
A toggle appears only where there is something to reveal, so a row whose display settings already reveal that facet carries no button at all.

Revealing is for the current session only. It changes nothing that is stored, and the display settings that do the masking live in [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display).

## Custom achievements

**Add** creates an achievement of your own and **Duplicate** copies the selected achievements into authored ones.
An authored achievement owns every field, including its unlock state and unlock time, and it takes part in the order like any other row.

The details pane's category picker can create a category and file the selected achievements in it in one step.
A category created here is a root category; moving one under another is done on the [Category](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) tab.
The category is written into the game's category order first, so it exists even when nothing was selected to put in it.

**Import** and **Export** move authored achievements between games as `.pa` packages, and the template export writes an empty package to author against.
A custom-achievements package holds a `custom-achievements.csv` that can be edited in a spreadsheet, plus any bundled icons.
Importing one merges by ID: a row with a matching ID is updated, and any other row is added.

## Revert and reset

**Revert** clears your customization for the selected achievements: the stored per-achievement record, and their entries in the game's category, filter and goal lists.
A capstone is cleared only when one of the reverted achievements currently holds it.
Reverted achievements are put back where the provider had them in the order, and when the result is the provider's order the stored order is cleared outright.
An authored achievement is not reverted but deleted, since there is nothing behind it to restore.

**Reset All** clears the whole game: every per-achievement record, the game-level lists, and the authored achievements with them.
The provider's achievements are reloaded rather than emptied, because they are not this tab's to delete.

Both are one step in the undo history, so either can be taken back with **Undo**.

## What persists across cache clears

- Everything this tab writes is per-game custom data and persists across cache clears: names, descriptions, points, trophy grades, unlock times, categories and category types, filter scopes, goals, capstones, notes, icon overrides, the custom achievement order, and the authored achievements themselves.
- Changes are saved as they are made; there is no save button.
- Clearing this game's custom data removes all of it.
- The undo history is per-session and is not stored.

## How it interacts with settings

- A custom order also sets the default category order everywhere: categories appear in the order they first appear in this list, unless categories were manually reordered on the [Category](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) tab.
- Display settings can still apply a default sort. Choose a `None` or default/source-order sort where you want the custom order to show directly.
- Sorting by unlock time uses the custom order to break ties: achievements sharing the same unlock time, and the entire locked section, display in custom order when one exists, otherwise provider order.
- Unlock notifications follow the same order: when several achievements unlock at the same moment, their notifications appear in custom or provider order.
- Global icon options in [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) set defaults such as separate locked icons and cache strategy; a per-achievement override here wins for the achievements you override.
- Filtering changes what later views and summaries use. It does not delete provider data from the cache. Game-level summary exclusion lives on [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
- The same three scopes can be applied to a whole category and its subcategories at once, from the Filters column of the Manage Categories sub-tab on [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories). That writes the scope onto the achievements themselves, so an edit here afterwards overrides it for the rows you edit.
- **Export → Custom Data** writes the same whole-game `.pa` file as [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview), including the local icon override images. Importing a whole-game file replaces the game's custom data and can be undone as one step.

## Related docs

- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)
- [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)
- [Manual Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual-Tracking)
- [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)

## Gotchas

- Customization is attached to achievement API names, so provider data changes can move which row an edit appears on.
- Unlock state is provider-owned. Only an achievement you authored, or one on a manually tracked game, has an unlock state you can set.
- Rarity on a provider achievement is derived from provider unlock percentages and is not editable.
- The goal list and the achievement order are the same order. Moving a goal moves its row in the grid.
- Deleting is offered only for authored achievements; a mixed selection disables it rather than silently skipping the provider rows.
- Setting a capstone needs the game's achievements loaded, since there is nothing to seed the stored set from without them.
- Resetting order or reverting affects this game only.
