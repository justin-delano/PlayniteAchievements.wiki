This page covers linked files, where a file on this PC supplies unlock status for a game's achievements; read it to read a checklist, spreadsheet or save file into the plugin instead of ticking unlocks by hand.

## Which games offer it

A linked file is offered for every game.
On a game with no achievements, **Add new achievements** starts on, so Apply turns the file's rows into custom achievements; the window then shows only the file, without the match line or the Achievements tab, and later reads find the new achievements by the column mapped to API Name, else Name.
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

A mapping is which column feeds which field, plus the way rows are matched and the parse settings below.
The **Presets** dropdown at the bottom of the side panel loads a saved mapping, and the button beside it saves, renames and deletes them, for reusing a setup across games.
The game always keeps its own copy of its mapping, so editing or deleting a saved mapping never changes a game.

## Matching rows

The **Match rows by** dropdown above the lists says which column identifies each row and how its cells are read, and the count beside it says how many of the game's achievements a row pairs with.
Each entry shows the column, the reading and how many rows it matches, with the entries that match most first.

- API Name: the cells are compared with each achievement's API name, ignoring case; a custom achievement answers to its id with or without the `custom:` prefix.
- Name: the cells are compared with names, ignoring case, accents and punctuation; a name shared by two achievements matches neither.
- Position, from 1 or Position, from 0: the cells are read as the achievement's place in the game's order before any custom order, numbered from 1 or from 0, so the rows can be in any order and the file can list only some achievements; a number outside the game's achievements, or one on more than one row, matches nothing.
- Row order: each row pairs with the achievement at the same place in the game's list, for a file that is only a list in the game's own order.

A newly chosen file is matched the best way it offers: a column of API names or names is chosen over positions unless positions match more than twice as many rows, a numbered column only when every numbered row lands on an achievement of its own, and row order only when the file has exactly one row per achievement.
The window keeps following the file this way until a way is picked from the dropdown, and a linked game keeps the way it was saved with.
When no way fits, nothing is matched until one is picked.
A row that could match more than one achievement stays unmatched.

## Achievements tab

The Achievements tab lists the game's achievements, each with the row it pairs with and what that row says: its status, then one column per mapped field.
Locked and hidden achievements show as they do in the achievement lists, following the hidden and locked display settings; a masked achievement is found by its API name, and the eye in the Achievement column header shows or masks them all.

The File cell of each achievement is a dropdown that pairs it with a row by hand, with a search box over the file's rows.
When another way of matching pairs that row with that achievement on its own and matches at least as many rows, picking it switches the dropdown to that way instead of adding a hand pairing, so one correct example can fix the whole file.
Otherwise the pairing is kept by hand: it shows in bold, comes before every other way of matching, and keeps its achievement from matching any other row.
**None** leaves the achievement without a row, and **Automatic** returns it to matching.

## File tab

The File tab shows every row of the file; the refresh button beside **Browse** reads the file again.
Each column header has a dropdown that chooses the field the column feeds: Ignore, API Name, Name, Description, Unlocked, Unlock Time, Progress, Progress Total, Hidden, Unlocked Icon, Locked Icon, Points, Trophy, Rarity or Category.
A field can be fed by one column only.
A newly chosen file starts with each column mapped from its header name, or from what its cells hold when the header names nothing known; the guess can be changed like any other mapping.
The last column numbers the rows 1, 2, 3 and so on; it is not part of the file, is shown muted to say so, and is what Row order matches by.

The Achievement cell of each row shows the paired achievement with its icon and is a dropdown that pairs the row by hand, with a search box over the game's achievements, and works as the File cell of the Achievements tab does.
A hand pairing follows the row's cell in the match column, so it holds when the file's order changes, and with Row order it follows the row's position.
Hand pairings are saved with the game's link on Apply and are not part of saved mappings, and pairings for rows the file no longer has are dropped.

## Reading values

- A mapping whose only mapped columns are API Name or Name counts every matched row as unlocked, for files that list only earned achievements.
- **Add new achievements**: rows that match no achievement become new custom achievements, with the id taken from the API Name column, or the match column when it is read as API names, or else made from the name. When the game has no custom achievements and this is off, a note under it says that names, descriptions and other details apply to custom achievements only.
- **Time format**, shown while a column is mapped to Unlock Time: Automatic, Unix seconds, Unix milliseconds, Windows file time, ISO 8601, or Custom, which takes a .NET date format string. Automatic reads a whole number as Unix seconds, Unix milliseconds or Windows file time by its size, and a text date as ISO or in the system's date format; 0 means no time.
- **Times are local**: times without a time zone are read as local time, and with it off as UTC (on).
- **Values meaning unlocked**, shown while a column is mapped to Unlocked: the values, separated by commas, that mean unlocked, with any other value meaning locked; left empty, true, yes, 1, unlocked, earned and achieved count, and so does any number other than 0.

## Results

A results line counts the matched rows, then each of unlocked, relocked, new, unmatched, unlinked achievements and unreadable rows that is not zero; the unlinked achievements are the ones the Achievements tab shows with no row.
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
