This page covers the Editor tab of the Manage Achievements window, where every achievement of one game is edited, and the Achievement Editor window, which holds the same editor over every game; read it to rename, re-icon, reorder, categorize, tag, filter, note or author achievements, or to set goals and capstones.

## The header

The heading names where the achievements come from: the linked definitions, the custom platform, or the provider.
For a game that can be custom tracked, a Link Definitions button opens the link window, and the same button relinks a linked game (see [Custom Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Tracking)).
A linked game also carries Unlink Definitions and a Platform dropdown that chooses which platform the game displays as.
A Link File button opens the [linked file](https://github.com/justin-delano/PlayniteAchievements/wiki/Linked-Files) window; once a file is linked, the button reads Edit Linked File, shows the file and its state in its tooltip, and opens the same window.
A game whose achievements are all your own carries a custom platform picker with Add and Edit; a custom platform has a name, a color and an SVG icon, and editing it changes every game that uses it.

The buttons on the right act on the tab or on the current selection; Undo, Redo, Add, Duplicate, Revert, Delete, Import and Export are icons that name themselves on hover:

- Undo and Redo step through this tab's edit history; Ctrl+Z, Ctrl+Y and Ctrl+Shift+Z do the same, except while a text box has focus.
- Add appends a new authored achievement; a second Add sits under the grid.
- Duplicate copies the selected achievements as authored ones.
- Revert clears your customization for the selected provider achievements, after a confirmation; it is enabled only when at least one of them is customized.
- Delete removes the selected achievements and is offered only when every selected row is one you authored.
- Auto Capstone points a capstone at the game's platinum trophy, or authors one when the game has no platinum (see [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)).
- Reset Custom Order drops the custom order and returns the game to provider order; it is enabled only while a custom order exists.
- Import is a menu: **From file...** reads a `.csv` spreadsheet or a `.pa` package, where a spreadsheet edits the rows it names (see [Spreadsheet import and export](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor#spreadsheet-import-and-export)), a custom-achievements package merges into the list, and a whole-game package replaces the game's custom data; **From Workshop...** opens the [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop) filtered to this game's shared data.
  A whole-game package names the game it was exported from; when that is not the game you are on, a confirmation names both games before anything is replaced.
- Export is a menu with three entries: Custom Data (the whole game, including icons), Share to Workshop (the whole game's data, to the share dialog) and Export CSV Template (every row as a spreadsheet).
- Reset All drops every customization the game carries, authored achievements included, after a confirmation.

## Narrowing the list

The search box matches achievement name, description and API name.
Four dropdowns narrow the list further, and a dropdown with nothing ticked restricts nothing:

- Category lists the game's categories as a tree.
- Tags lists the tags the game's achievements carry, plus the Softcore and Hardcore modes RetroAchievements records; a row matches when it carries any ticked tag.
  None, listed first, matches the rows that carry no tag apart from Softcore and Hardcore.
- Status offers Unlocked, Locked and Hidden; Hidden adds the hidden rows to whatever else is ticked, and on its own shows only the hidden achievements.
- Customization narrows to the rows you have edited, or to the rows you have not.

Select All selects every achievement the grid currently shows, so a filter followed by Select All makes a bulk edit over a subset possible.
Deselect All clears the selection.

## The grid

Each row is one achievement.
Columns can be resized, reordered and hidden through the menu on any column header; the drag handle, status and unlocked columns stay pinned on the left.

- Drag handle: drag it to move the row; a bar down its left edge marks a row you have customized, and the tooltip names the facets.
- Status: the unlocked, capstone and goal glyphs the other achievement grids use.
- Unlocked: editable only on an achievement you authored or on a custom-tracked game; with a linked file, the next read replaces the rows the file contains.
- Icon: the achievement's art, and a drop target for an unlocked icon.
- Achievement Name and Description: editable text; Enter commits and Shift+Enter starts a new line, and text dropped on a cell replaces that achievement's name or description; emptying a provider achievement's description removes it rather than restoring the provider's text.
- API Name, hidden until turned on from the column menu: an authored achievement's id, which is editable, accepts and drops a `custom:` prefix, and keeps every customization attached when renamed; a platform or linked-definitions achievement shows its source's key read-only; it is masked like the description on a hidden achievement.
- Unlock Time: a date and time, available only on an unlocked achievement.
- Hidden, Goal, Capstone: per-achievement flags.
- Rarity: editable only on an authored achievement, which starts at Common; a provider achievement derives it from the provider's percentages.
- Trophy, Points, Progress: the trophy grade, the point value, and the progress numerator and denominator; a trophy of None removes the provider's grade and leaves the achievement out of trophy counts.
- Category and Tags: picked from the cell's menu; the tags on offer are described on [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories#tags).
- Filters: None, Summaries (still listed, but left out of summary surfaces and their counts) or All (hidden from achievement views and all counts as well).
- Note: a one-line preview with the full note in the tooltip and an Edit button.

Right-clicking a row opens a menu built from the whole selection with Capstone (single row only), Goal, Filters, Category, Tags, Note, Duplicate, Revert and Delete.

## Editing several achievements at once

Select several rows and the details pane on the right edits all of them, as does any cell you edit in the grid.
A blank tick or an empty field means the selected rows differ; setting it applies that value to every selected row.
The details pane can be collapsed with the chevron in its header, and it carries the same fields as the columns plus the icon overrides and the API name of both authored and provider achievements.

## Order and goals

Row order is the achievement order, so the list is reordered by dragging rows, and Ctrl and Shift select several rows to drag together.
Authored achievements take part like any other row, so one can sit between two provider achievements.
A custom order also sets the default category order everywhere, unless categories were reordered on the [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) tab.
A goal is an achievement you are working toward: tick Goal, use the row menu, or use Set as Goal in an achievement view.
Goals are pinned to the front of achievement lists whatever the sort, an unlocked achievement cannot be a goal, and a goal clears when its achievement unlocks.

## Capstones

The Capstone column pairs a tick that reports state with a button whose glyph and tooltip say whether the click adds a capstone, replaces the category's current one, or removes this one.
The details pane spells the same action out in words and names the category's current capstone.
[Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones) explains what a capstone means and how completion follows it.

## Notes

The Edit button in the Note column, the Note entry in the row menu, and the details pane all open the same note dialog, with Bold, Italic, Underline, Strikethrough and Link buttons, a Preview, Save and Clear.
Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+Shift+X and Ctrl+K do the same from the keyboard, and pressing one again on formatted text removes the formatting.
Notes support these markers, which can also be typed directly:

- `**bold**`
- `*italic*`
- `__underline__`
- `~~strikethrough~~`
- `[label](https://...)` for a link; a bare `http`, `https` or `www` address is also a link

## Icons

The details pane carries the unlocked icon on top and the locked icon below, each with a preview, a path box, a clear button, and Paste and Browse buttons.
The path boxes accept `http://` or `https://` URLs, local files, and images dragged from disk or a browser.
Paste, or Ctrl+V on the slot, takes a copied image file, image URL or path, or image data such as a screenshot.
Browse opens a file picker for `png`, `jpg`, `jpeg`, `bmp`, `gif`, `tif` and `tiff`.
The clear button reverts that variant to the provider icon and appears only when there is something to clear.
There is no save button; an override commits on focus loss, Enter, file selection, drop, paste or clear, and local files are copied so they keep working if the original moves.

## Revealing hidden achievements

A locked hidden achievement's icon, name, description, trophy grade, points and rarity are masked as they are in the achievement grids.
Click a masked cell to reveal it; the name, description, trophy, points and rarity cells and their column headers carry toggles for one facet or one column at a time, and the icon header steps every icon through the spoiler cover, the locked art and the unlocked art.
Revealing lasts for the session only, and the masking itself follows [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display).

## Custom achievements

Add creates an achievement of your own, and Duplicate copies the selected achievements into authored ones.
An authored achievement owns every field, including its unlock state and unlock time, and takes part in the order like any other row.
Searching the details pane's category picker or Tags list, or the row menu's Category and Tags lists, for a name that does not exist offers Add, which creates it and applies it to the selected achievements in one step.
To move authored achievements with their icons to another game or another person, export Custom Data or share to the Workshop.
A custom-achievements `.pa` package, which holds a `custom-achievements.csv` with the spreadsheet columns below and the icon files, imports through From file...: rows with a matching ID are updated and the rest are added.
A package never carries unlock state, so updated rows keep theirs and added rows start locked.

## Spreadsheet import and export

Export CSV Template saves every achievement in the editor, provider and authored, as a `.csv` named after the game that opens in Excel.
It separates cells with your Windows list separator, a semicolon in regions that write decimals with a comma, so Excel opens it in columns.
Import reads files separated by commas, semicolons or tabs, and honors an Excel `sep=` first line; a file must use one separator throughout, and a row that uses another, or has more cells than the header, is an error.
Its columns, in order, are ID, Title, Description, Points, Trophy Type, Hidden, Rarity, Category, Progress, Progress Total, Unlocked, Unlock Time, Unlocked Icon and Locked Icon.

- ID: the provider's achievement ID or the authored achievement's ID, and how an imported row finds its achievement.
- Trophy Type: bronze, silver, gold or platinum.
- Rarity: a percent such as `12.5%`, or a tier name (Common, Uncommon, Rare, Ultra Rare).
- Category: written as `Parent > Child`; on import, a category that does not exist is created with any missing parents, and matching ignores case.
- Unlock Time: local time as `yyyy-MM-dd HH:mm:ss`.
- Unlocked Icon and Locked Icon: a web address, or a path to an image file, where a relative path is read from the spreadsheet's folder. Export fills them only for icons you set yourself, and the file paths it writes point into this PC's plugin data. Locked Icon applies only to a game that shows separate locked icons.

Import > **From file...** applies an edited spreadsheet to the rows it names.
A blank cell or a missing column leaves that field unchanged, and achievements missing from the file are never deleted.
An ID that matches no achievement adds an authored achievement, and that row needs a Title.
On a provider achievement only the fields the editor allows are applied: title, description, points, trophy type, hidden, category, icons, and the unlock time of an achievement that is already unlocked, plus unlock state on a custom-tracked game.
An icon is fetched and stored when the import applies it, as when you set one in the details pane; art identical to the provider's own icon is not kept as a customization, and an icon that fails to download is reported in the status line.
Other values, such as a provider achievement's rarity or progress, are skipped and counted in the import summary, which also lists created categories and any columns it did not recognize.
Any bad value rejects the whole import and nothing changes; examples are an unknown trophy type, a rarity outside 0 to 100, an unlock time in the future, an Unlock Time with Unlocked set to false, progress above its total, an icon file that does not exist, or a repeated ID.
The status line then lists up to eight errors as "Row N, Column: ...", where N is the spreadsheet row and the header is row 1.
A successful import is one step in the undo history.

## Revert and reset

Revert clears your customization for the selected provider achievements so they show the provider's values again; authored achievements in the selection are left as they are, since nothing stands behind them, and Delete removes them.
Reset All clears the whole game, authored achievements included, and reloads the provider's achievements.
Both ask first, and both are one step in the undo history, so Undo takes either back.
Every edit on this tab saves immediately and survives Clear Platform Data and Clear Metadata; Clear Custom Data on the [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab removes all of it.

## Achievement Editor window

The Achievement Editor window is this editor over the achievements of every game the plugin holds achievements for.
Open it from **Achievement Editor** in the main menu or with Ctrl+Alt+E (see [Menus and hotkeys](https://github.com/justin-delano/PlayniteAchievements/wiki/Menus-And-Hotkeys)); opening it while it is open brings it to the front.
With several games selected in Playnite, **Achievement Editor** in the game menu opens it limited to those games: the Game filter lists only them, and with nothing ticked the list holds only their achievements.
Using it again while the window is open limits the open window to the new selection; closing the window lifts the limit.
It adds a Game filter before the other dropdowns and a Game column that shows each row's game icon, with the game's name in its tooltip.

With one game ticked in the Game filter, the window is that game's editor, as on the tab.
With no game or several ticked, the list holds the matching achievements of every game in the filter.
Cell, details pane and row menu edits, Revert, and bulk edits apply to rows of any game, each written to its own game.
Actions that need one game's whole list are unavailable across games: reordering, Add, Duplicate, Delete, editing an authored achievement's API name, Auto Capstone, Reset Custom Order, Reset All and Export CSV Template.
Their buttons are disabled, and the status line says "Pick one game in the Game filter to change this." when one is attempted another way.
Select All and Ctrl+A select every achievement the search and filters match across games, not only the rows on screen.

Link Definitions and Link File are not shown in this window, and Import and the Custom Data and Share to Workshop exports are unavailable; use the Manage Achievements tab for those.
Edits in this window save immediately, as they do on the tab.
