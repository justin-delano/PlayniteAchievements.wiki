This page covers linked files, where a file on this PC supplies unlock status for a game's achievements; read it to read a checklist, spreadsheet or save file into the plugin instead of ticking unlocks by hand.

## Which games offer it

A linked file is offered for [custom-tracked](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Tracking) games, for games with custom achievements, and for games with no achievements yet.
On a game with no achievements, **Create achievements for unmatched rows** starts on, so Apply turns the file's rows into custom achievements.
It never overrides a platform provider's own data.
To use one for a platform game, switch the game to custom tracking with that platform's definitions first.

## Opening the window

The **Link File** button in the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab's header opens the linked file window.
Once a file is linked, the button reads **Edit Linked File** and opens the same window; its tooltip shows the file's path and state, and a warning icon marks a link that cannot be read.
The state reads Read and the time of the last read, Not read yet, File not found, Mapping only, no file attached, or the problem that stopped the last read.
The [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab shows a Linked file line with the file name and state and a **Mapping** link, or **Attach file** while no file is attached.

## File and format

- **File**: the path to the file, with **Browse** to pick it.
- **Format**: Delimited text, JSON, TOML, Excel workbook, XML or INI; picking a file chooses the format from its extension.

The side panel beside the preview holds the options of the chosen format, then the settings below, then the saved mappings.

- Delimited text: **Delimiter** is Automatic, comma, semicolon, Tab, pipe, or any character you type; **First row is a header** names the columns from the first row.
- Excel workbook: **Sheet** picks the sheet, and **First row is a header** works as for delimited text. Cell values are read as last saved, so formulas are not recalculated, and date-formatted cells read as dates.
- JSON and TOML: **Rows path** is a dotted path to the rows, such as `data.achievements`; `[*]` after a name takes every item of a list, and an empty path uses the whole file. An array of objects gives one row per object, with nested fields as dotted column names. An object keyed by achievement id gives one row per entry, with the key in a `$key` column. Plain values land in `$value`.
- XML: **Row element path** names the elements from the root down to the element that is one row, such as `achievements.achievement`; an empty path uses the root's children. Attributes appear as `@name` columns, child elements by their name, and element text as `$text` or `$value`.
- INI: each section is one row, with the section name in `$section`. **Each key is one achievement** gives one row per key instead, with `$section`, `$key` and `$value` columns, and is used automatically when the file has no sections.

## Saved mappings

A mapping is which column feeds which field, plus the match and parse settings below.
The **Presets** dropdown at the bottom of the side panel loads a saved mapping, and the button beside it saves, renames and deletes them, for reusing a setup across games.
The game always keeps its own copy of its mapping, so editing or deleting a saved mapping never changes a game.

## Preview and columns

The preview shows every row of the file; the refresh button beside **Browse** reads the file again.
Each column header shows the field the column feeds above the file's own column name, and clicking it opens a menu of fields: Ignore, API Name, Name, Description, Unlocked, Unlock Time, Progress, Progress Total, Hidden, Unlocked Icon, Locked Icon, Points, Trophy, Rarity or Category.
A field can be fed by one column only.
A newly chosen file starts with each column mapped from its header name, or from what its cells hold when the header names nothing known; the guess can be changed like any other mapping.

## Matching rows

**Match rows by** offers API Name, Name and Row order, tried in that order for each row.

- API Name: compares the API Name column with each achievement's API name, ignoring case; a custom achievement answers to its id with or without the `custom:` prefix.
- Name: compares names ignoring case, accents and punctuation; a name shared by two achievements matches neither.
- Row order: pairs row 1 with achievement 1 in the game's order, and applies only when no other key matched and the file has no more rows than the game has achievements.

A row that could match more than one achievement stays unmatched and is listed in the results.

The Achievement cell of each preview row shows the paired achievement with its icon and is a dropdown that pairs the row by hand, with a search box over the game's achievements; each achievement shows the row it pairs with now.
Locked and hidden achievements show here as they do in the achievement lists, following the hidden and locked display settings; a masked achievement is found by its API name, and the eye in the Achievement column header shows or masks them all; clicking a masked achievement in the unlinked list reveals that one.
A row paired by hand shows in bold, comes before every other way of matching, and keeps its achievement from matching any other row.
**None** leaves the row out, so it is neither matched nor created as a new achievement, and **Automatic** returns the row to matching.
A hand pairing follows the row's API Name cell, or its Name cell, so it holds when the file's order changes; with neither column mapped it follows the row's position.
Hand pairings are saved with the game's link on Apply and are not part of saved mappings, and pairings for rows the file no longer has are dropped.

## Reading values

- **A row means unlocked**: every matched row counts as unlocked, for files that list only earned achievements; available when no column is mapped to Unlocked or Unlock Time.
- **Create achievements for unmatched rows**: rows that match no achievement become new custom achievements, with the id taken from the API Name column or else made from the Name.
- **Time format**: Automatic, Unix seconds, Unix milliseconds, Windows file time, ISO 8601, or Custom, which takes a .NET date format string. Automatic reads a whole number as Unix seconds, Unix milliseconds or Windows file time by its size, and a text date as ISO or in the system's date format; 0 means no time.
- **Times are local**: times without a time zone are read as local time, and with it off as UTC (on).
- **Values meaning unlocked**: extra words, separated by commas, that mean unlocked; true, yes, 1, unlocked, earned and achieved always count, and any number other than 0 counts as unlocked.

## Results

A results line counts Matched, Unlocks, Relocks, Created, Rows without an achievement, Unlinked achievements and Errors.
An expandable list under it shows the unlinked achievements, the game's achievements that no row pairs with.
A cell whose value cannot be read for its field shows in red, with the field it failed as in its tooltip, and its row is skipped.
A progress total of 0 means the achievement has no progress.
The preview and the results write nothing to the game.

## Buttons

- **Apply** saves the link, reads the file into the game and closes the window.
- **Unlink File** removes the file and the mapping from the game after a confirmation; saved mappings and the unlocks already recorded are kept.
- **Cancel** closes the window and leaves the game as it was.

Nothing in the window is saved to the game until Apply. Saved mappings are saved to their list as soon as you save them.

## What the file decides

The file wins for the rows it contains, including locking an achievement it lists as locked, and achievements with no row keep their state.
Name, Description, Hidden, icon, Points, Trophy, Rarity and Category columns apply to custom achievements only, and linked definitions keep their source's values.
A Progress column needs no Progress Total column: the count is recorded and combines with a total set in the Editor or by the achievement's source.
A row with an unlock but no time keeps the time already recorded, or uses the current time.
A time in the future is an error, and that row is skipped.
Unlock state edited in the Editor is replaced by the next read.

## When it is read

- On every [refresh](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing) that includes the game: a library-wide refresh reads every linked game, and a refresh of named games reads those.
- When the game stops.
- While the game runs, the file is watched and new unlocks show notifications and captures like any platform's; this follows **Monitor Achievements While a Game Is Running** on the General tab's Sync & Updates page.

While the game runs only unlocks are picked up, and locks are applied when the game stops.
A missing, empty, half-written or unreadable file changes nothing.
A file does not have to exist when you link it or start the game: a program that writes it only at the first unlock is watched from the start, and that first unlock is announced. Link it with a complete mapping, for example a saved one.

## Packages

A `.pa` export carries the game's mapping but never the file path or the read state.
Importing a package with a mapping offers to attach a file, and the Overview line shows **Attach file** until one is attached.
Importing a package without a mapping keeps the game's own link.
