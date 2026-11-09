This page covers the Overview tab of the Manage Achievements window, where a game's status, platform override, metadata links, exclusions and custom data are handled; read it when a game is matched to the wrong platform or metadata page, should be left out of refreshes or summaries, or needs its customization moved to another install.

## Status and actions

The header names the game and shows chips for Platform and Library Source, the Last Updated (Local) time, a Source page link when the platform has a web page for the game, and a Custom Tracking line naming the linked definitions when the game is [custom tracked](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Tracking).
A game with a [linked file](https://github.com/justin-delano/PlayniteAchievements/wiki/Linked-Files) also shows a Linked file line with the file's state and a **Mapping** link to the linked file window, or **Attach file** while the game has a mapping but no file.

Beside it, three buttons sit above **Export** and **Import**, which are described under [Custom data](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#custom-data):

- Clear opens a menu of four clears, each asking for confirmation first.
- Refresh refreshes only this game.
- View Achievements opens the game in the View Achievements window.

A game's values come from three places, decided field by field: your custom data wins over metadata, and metadata wins over the platform's own values.
The four clears each remove one of these, and the same four are on every Maintenance menu (see [Menus and Hotkeys](https://github.com/justin-delano/PlayniteAchievements/wiki/Menus-And-Hotkeys)):

- **Clear Platform Data** removes the game's achievements, unlocks and metadata until the next refresh downloads them again; your changes are kept, and nothing is refreshed automatically.
- **Clear Metadata** removes the values taken from metadata sources, shows the platform's own values and icons at once without downloading them again, and refreshes the game so its sources are searched again; metadata links you set are kept.
- **Clear Custom Data** removes everything you changed for the game, including any chosen achievement list, and unlinks its Workshop game data; the game is refreshed only when its custom data chose where its achievements come from.
- **Clear All Data** removes both platform data and custom data.

## Platform override

Platform Override forces the game to one achievement platform instead of automatic matching.
Pick the platform from the dropdown, supply a value when the platform needs one, and press Apply; Clear removes the override.
An override assigns the game to that platform exclusively, so no other platform services it.

Steam, Exophase and RetroAchievements show the overridden game's name, with its stored ID on hover, and a Select button (magnifier) that opens the [game search](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#game-search); picking a game applies the override at once.
RetroAchievements offers Select only with an API key set in [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements) and for a game on a platform RetroAchievements has a console for; otherwise it takes a Game ID in the value box.
Exophase keeps Apply as well, which with no game picked matches the game by name.

What the value box asks for on the other platforms:

- An ID: Epic Game ID, GOG Product ID, PSN NP Communication ID, Xbox Title ID, EA Offer ID, Ubisoft Product ID, Game Jolt Game ID, ShadPS4 Match ID, RPCS3 NP Communication ID, Vita3K Title ID or NP Communication ID, and Xenia Title ID.
- A folder: Minecraft takes a Minecraft folder, a launcher instance folder, a launcher folder whose instances are all read, or a single world folder, and accepts Playnite path variables.
- A fixed choice: HoYoverse and Battle.net offer a picker of their supported games.
- No value: FFXIV, Guild Wars 2, Hypixel and Riot take only the platform itself.

## Metadata links

Metadata links sets which sources fill in this game's data and which game page each source uses (see [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata)).
**Use metadata for this game** (on) comes first; unticked, the game takes nothing from any metadata source and shows the platform's own values, and the choices and links below are greyed out but kept for when it is ticked again.
Changing it clears the game's metadata and refreshes the game, and it does the same as **Exclude from Metadata** and **Include in Metadata** on the game's Maintenance menu.
The switch stays on this computer like the game's exclusions (see [Custom data](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#custom-data)), and Clear Custom Data turns it back on.
Below it is the game's own row of the Metadata Sources grid, without the Platform and Rarity columns, where **Default** follows the game's platform row and **Off** turns a column's source off for this game; press Refresh to apply changed choices.
Below it is one row per choice in that grid, once a refresh has reached the source for this game, and a link you set keeps its row even after its choice changes.
PlayStation on a PSN, RPCS3, ShadPS4 or Vita3K game and Xbox on an Xbox or Xenia game have no row, since that data is the platform's own.
A game on a platform no source has (RetroAchievements, Battle.net, Game Jolt, Riot Games, Final Fantasy XIV, Minecraft, Guild Wars 2, Hypixel or HoYoverse) has no Metadata links section.

Each row names the source and the linked game's title, or each game's for a link that names several, with the stored IDs on hover; under the title is what the source supplies to this game.
A title is followed by its console, such as BioShock (PS4), when the linked page names one.
When a link names several games and the source supplies categories, each game's achievements go in a category of their own, named after that game.
To its right, in order:

- Select (magnifier) opens the [game search](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#game-search), and the games picked become the source's link for this game, which is then refreshed.
- Reset (undo arrow) drops the stored link, whether you picked it or matching found it, so the game is matched again and refreshed; it is disabled when nothing is stored.
- The match count shows how many of the game's achievements the source matched at the last refresh.
- Edit (pencil), shown when the source has a match list from the last refresh, opens a window for pairing the source's achievements with the game's by hand.
- The page button opens the page the link uses, or a menu of pages when there are several.

A choice served by another source, such as Xbox points read from TrueAchievements or PlayStation trophy ranks from TrueTrophies, has a row that shows the page those fields are read from, the fields, and Uses TrueGaming.
Select on that row picks a different page for that choice alone, such as `BioShock-Xbox-One` in place of the original `BioShock` list, by searching TrueAchievements or by pasting the page's address; the TrueGaming row and its link are unchanged.
Reset returns the choice to the page the TrueGaming link leads to.
A Steam game's SteamHunters row shows the game's own App ID until you pick another game.
PlayStation, Xbox and Exophase search Exophase, with Exophase limited to the game's own platform, and an RPCS3 collection links one page per trophy set.
TrueGaming searches TrueAchievements, TrueTrophies and TrueSteamAchievements, and the page picked may be on a different site from the platform's.

## Game search

The game search window opens from Select on a metadata link or a platform override, and the [Link Definitions](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Tracking) window uses the same search.
It opens with the game's name searched, and the currently linked game is listed first and selected.
Results show each game's icon, name and, when the source lists them, platforms, best match first.
Typing a page link or ID into the search box, or into the Page link or ID field at the bottom and pressing Add, puts that game at the top of the results; Add is enabled once the text is recognized.
A metadata link can name several games, such as the parts of a collection, so its results carry checkboxes and the picked games show as removable chips above them; Apply stores them all.

Links and IDs each source recognizes:

- Steam and SteamHunters: a Steam store, Steam community or SteamDB app page, or an App ID.
- Exophase, PlayStation and Xbox: an Exophase game page, or a slug ending in its platform, such as `hades-steam`.
- TrueGaming: a TrueAchievements, TrueTrophies or TrueSteamAchievements game page.
- RetroAchievements: a RetroAchievements game page or Game ID.

## Game exclusion

Game Exclusion is one dropdown with three states: None, Excluded from Bulk Refreshes, and Excluded from Summaries.
A game holds one state at a time, so picking one clears the other.
Excluded from Bulk Refreshes keeps the game out of library-wide refreshes and leaves its cached data in place.
Excluded from Summaries keeps the game out of the Overview window and all-games summary data while its own views keep working.
With Include Hidden Games in Summaries off in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General), games hidden in Playnite are left out of summaries the same way, without changing this dropdown.
The Maintenance submenu of the Playnite game menu toggles the same two states, and [Tag Sync](https://github.com/justin-delano/PlayniteAchievements/wiki/Tag-Sync) can mirror them as tags.
Saved Playnite filters selected under Filter presets in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General#sync--updates-page) can set these states too, and the row reads Set by a saved filter when the current exclusion came from one.
Picking a state here keeps your choice over the filters while they still match the game.
When you have included a game that a selected filter would exclude, Follow Saved Filters hands the choice back to the filters.

## Separate locked icons

Always use separate locked icons for this game downloads separate locked icons for this game when the platform provides them, whatever the global setting in [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) says.
Unticked, the global setting applies.
A status line shows what applies, and the change takes effect on the next refresh.

## Playnite game ID

Playnite Game ID shows the game's identifier in the Playnite database.

## Custom data

Everything you customize about a game is its custom data: achievement edits, authored achievements, order, categories, filters, goals, capstones, notes, icon overrides, the linked definitions, the linked file mapping, the platform override, the notification appearance, the game's own sound pack, its exclusions and its metadata switch.
Custom data survives Clear Platform Data and Clear Metadata, and is removed by Clear Custom Data, Clear All Data, or removing the game from the Playnite library.
A game removed while the plugin was not running can leave a row behind with no game; Maintenance > Clear All Data on that row's right-click menu deletes both its achievements and its custom data.

The Export and Import buttons under the header move custom data in and out:

- Export is a menu: **To file...** writes the whole game's custom data as a `.pa` package, including icon and category images, and **Share to Workshop** opens the share dialog for this game's data (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).
- Import is a menu: **From file...** reads a `.pa` package, where a whole-game package replaces the game's custom data and unlinks the game from its Workshop game data, and a custom-achievements package merges its achievements into the game; **From Workshop...** opens the Workshop filtered to this game's shared data.
  A whole-game package names the game it was exported from; when that is not the game you are on, a confirmation names both games before anything is replaced, because overrides keyed by another game's achievement ids would otherwise land unseen.

When the game's data was installed from the Workshop, a Workshop line on the Custom Data card names the item and the version applied, with an **Edited** tag when you changed the data since and an **Update available** tag when the Workshop has a newer version.
Its icon buttons act on that link.

- **Update**, shown while an update is available, downloads the newer version and merges it in, keeping the edits you made since it was applied.
- **Reset** applies the package again as published after a confirmation, replacing the changes you made since; your unlock progress is kept.
- **Unlink** keeps the game's data as it is and stops taking updates from the item.

Refresh and summary exclusions and the metadata switch are not part of the package or a Workshop share, and an import keeps the game's current settings.
The game's own sound pack is not part of the package either; share it from the Sounds tab of the game's Notifications tab instead.
Your own progress is not part of the package either: unlock states, unlock times, progress counts and goals stay out of an export, and progress totals travel.
Importing a `.pa` package never changes unlock state, unlock times, progress or goals, so updated achievements keep their unlocks, a whole-game import keeps the game's goals, and custom-tracking unlocks survive when the package links the same source game.
A package carries the game's linked file mapping but never the file path; importing one with a mapping offers to attach a file, and importing one without a mapping keeps the game's own linked file.
A spreadsheet imported on the Editor tab can set unlock state, unlock times and progress where the editor allows it (see [Spreadsheet import and export](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor#spreadsheet-import-and-export)).
Chips under the card list what the game has customized, with counts that include the fields your custom achievements carry, or read Not Customized when there is nothing.
