This page covers linked files, where a file on this PC supplies unlock status for a game's achievements; read it to read a checklist, spreadsheet or save file into the plugin instead of ticking unlocks by hand.

## Which games offer it

A linked file is offered for every game.
On a game with no achievements, **Add new achievements** starts on, so Apply turns the file's rows into custom achievements.
On a game a platform tracks, the file adds unlocks on top of the platform's: an achievement the file lists as unlocked is unlocked, and the file never locks one.
An unlock added this way stays through later refreshes of the platform.

## Opening the window

The **Link File** button in the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab's header opens the linked file window.
Once a file is linked, the button reads **Edit Linked File** and opens the same window; its tooltip shows the file's path and state, and a warning icon marks a link that cannot be read.
The state reads Read and the time of the last read, Not read yet, File not found, Mapping only, no file attached, or the problem that stopped the last read.
The [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab shows a Linked file line with the file name and state and a **Mapping** link, or **Attach file** while no file is attached.

## File and format

- **File**: the path to the file, with **Browse** to pick it.
- **Format**: Delimited text, JSON, TOML, Excel workbook, XML, INI or Binary save; picking a file chooses the format from its extension, or from its contents when the extension does not say.

The side panel beside the preview holds the options of the chosen format, then the settings below, then the saved mappings.

- Delimited text: **Delimiter** is Automatic, comma, semicolon, Tab, Space, pipe, or any character you type; **First row is a header** names the columns from the first row.
- Excel workbook: **Sheet** picks the sheet, and **First row is a header** works as for delimited text. Cell values are read as last saved, so formulas are not recalculated, and date-formatted cells read as dates.
- JSON and TOML: **Achievement list** is a dotted path to the part of the file with one entry per achievement, such as `data.achievements`, typed or picked from the lists and objects the file offers; `[*]` after a name takes every item of a list, and an empty path uses the whole file. When a newly chosen file has a single top-level list or table, such as `unlocked` in a file of `[unlocked.N]` sections, it is filled in automatically. An array of objects gives one row per object, with nested fields as dotted column names. An object keyed by achievement id gives one row per entry, with the key in a `$key` column. Plain values land in `$value`.
- XML: **Row element path** names the elements from the root down to the element that is one row, such as `achievements.achievement`; an empty path uses the root's children. Attributes appear as `@name` columns, child elements by their name, and element text as `$text` or `$value`.
- INI: the file's shape decides the rows, with no options. When the same keys repeat from section to section, as with one section per achievement, each section is one row, with its name in `$section` and its keys as columns. Otherwise each key is one row, with its name in `$key` and one column per section holding its value there; keys above the first section fill a `$value` column.
- Binary save: a binary file is read by recognizing its record layout, with no options, and a file whose layout is not recognized cannot be read. Hex or base64 text is decoded first, and a text file of single digits, one per achievement in order, gives one row per digit. Value columns are named by their position in the record.

## Saved mappings

A mapping is which column feeds which field, plus the match and parse settings below.
The **Presets** dropdown at the bottom of the side panel loads a saved mapping, and the button beside it saves, renames and deletes them, for reusing a setup across games.
The game always keeps its own copy of its mapping, so editing or deleting a saved mapping never changes a game.

## Preview and columns

The preview shows every row of the file; the refresh button beside **Browse** reads the file again.
Each column header has a dropdown that chooses the field the column feeds: Ignore, API Name, Order, Name, Description, Unlocked, Unlock Time, Progress, Progress Total, Hidden, Unlocked Icon, Locked Icon, Points, Trophy, Rarity or Category.
A field can be fed by one column only.
A newly chosen file starts with each column mapped from its header name, or from what its cells hold when the header names nothing known; the guess can be changed like any other mapping.
A column of positions is guessed as Order only when no column is guessed as API Name or Name.

The last column of the preview is not part of the file: it numbers the rows 1, 2, 3 and so on, and is shown muted to say so.
It is mapped and unmapped like any other column, and it is mapped to Order for you whenever no column of the file identifies the rows, so a file that is only a list in the game's own order needs nothing set.

## Matching rows

Rows are matched to achievements by the columns mapped to API Name, Order and Name, in that order.
A mapping with none of the three matches nothing, which is why the position column takes Order when the file identifies its rows in no other way.

- API Name: compares the API Name column with each achievement's API name, ignoring case; a custom achievement answers to its id with or without the `custom:` prefix.
- Order: reads the Order column as the achievement's position in the game's order before any custom order, so the rows can be in any order and the file can list only some achievements; a position outside the game's achievements, or one that appears on more than one row, matches nothing. With the position column mapped to it, each row pairs with the achievement at the same place in the game's list.
- Name: compares names ignoring case, accents and punctuation; a name shared by two achievements matches neither.

A row that could match more than one achievement stays unmatched and is listed in the results.

The Achievement cell of each preview row shows the paired achievement with its icon and is a dropdown that pairs the row by hand, with a search box over the game's achievements; each achievement shows the row it pairs with now.
Locked and hidden achievements show here as they do in the achievement lists, following the hidden and locked display settings; a masked achievement is found by its API name, and the eye in the Achievement column header shows or masks them all; clicking a masked achievement in the unlinked list reveals that one.
A row paired by hand shows in bold, comes before every other way of matching, and keeps its achievement from matching any other row.
**None** leaves the row out, so it is neither matched nor created as a new achievement, and **Automatic** returns the row to matching.
A hand pairing follows the row's API Name cell, or its Order cell, or its Name cell, so it holds when the file's order changes; with the position column as the Order column it follows the row's position, as it does when nothing is mapped.
Hand pairings are saved with the game's link on Apply and are not part of saved mappings, and pairings for rows the file no longer has are dropped.

## Reading values

- A mapping whose only mapped columns are API Name, Order or Name counts every matched row as unlocked, for files that list only earned achievements.
- **Add new achievements**: rows that match no achievement become new custom achievements, with the id taken from the API Name column or else made from the Name.
- **Order starts at 0**, shown while a column is mapped to Order: the file numbers the game's first achievement 0 instead of 1; a file with a 0 in the Order column is read this way without it (off).
- **Time format**, shown while a column is mapped to Unlock Time: Automatic, Unix seconds, Unix milliseconds, Windows file time, ISO 8601, or Custom, which takes a .NET date format string. Automatic reads a whole number as Unix seconds, Unix milliseconds or Windows file time by its size, and a text date as ISO or in the system's date format; 0 means no time.
- **Times are local**: times without a time zone are read as local time, and with it off as UTC (on).
- **Values meaning unlocked**, shown while a column is mapped to Unlocked: the values, separated by commas, that mean unlocked, with any other value meaning locked; left empty, true, yes, 1, unlocked, earned and achieved count, and so does any number other than 0.

## Results

A results line counts the matched rows, then each of unlocked, relocked, new, unmatched, unlinked achievements and unreadable rows that is not zero.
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

For custom achievements and [custom-tracked](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Tracking) games, the file wins for the rows it contains, including locking an achievement it lists as locked.
For a platform's achievements, a row can unlock an achievement and raise its progress, and a row listed as locked changes nothing.
Achievements with no row keep their state.
Name, Description, Hidden, icon, Points, Trophy, Rarity and Category columns apply to custom achievements only, and other achievements keep their source's values.
A Progress column needs no Progress Total column: the count is recorded and combines with a total set in the Editor or by the achievement's source.
A row with an unlock but no time keeps the time already recorded, or uses the current time.
A time in the future is an error, and that row is skipped.
Unlock state edited in the Editor is replaced by the next read.
While a game with a linked file runs, the file is the game's source of live unlocks in place of the platform's own.

## When it is read

- On every [refresh](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing) that includes the game: a library-wide refresh reads every linked game, and a refresh of named games reads those.
- When the game stops.
- While the game runs, the file is watched and new unlocks show notifications and captures like any platform's; this follows **Monitor Achievements While a Game Is Running** on the General tab's Sync & Updates page.

While the game runs only unlocks are picked up, and locks are applied when the game stops.
A missing, empty, half-written or unreadable file changes nothing.
A file does not have to exist when you link it or start the game: a program that writes it only at the first unlock is watched from the start, and that first unlock is announced. Type its path or name it in **Browse**, then link it with a complete mapping, for example a saved one.

## Packages

A `.pa` export carries the game's mapping but never the file path or the read state.
Importing a package with a mapping offers to attach a file, and the Overview line shows **Attach file** until one is attached.
Importing a package without a mapping keeps the game's own link.
