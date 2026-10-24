This page covers the Overview tab of the Manage Achievements window, where a game's status, platform override, metadata links, exclusions and custom data are handled; read it when a game is matched to the wrong platform or metadata page, should be left out of refreshes or summaries, or needs its customization moved to another install.

## Status and actions

The header names the game and shows chips for Platform and Library Source, the Last Updated (Local) time, a Source page link when the platform has a web page for the game, and a Manual Tracking line when the game is manually linked.

Three buttons sit beside it:

- Clear removes the game's cached achievements and icons, and with them any manual link and stored unlock times; customization is kept, but the game is unlinked from its Workshop game data.
- Refresh refreshes only this game.
- View Achievements opens the game in the View Achievements window.

## Platform override

Platform Override forces the game to one achievement platform instead of automatic matching.
Pick the platform from the dropdown, supply a value when the platform needs one, and press Apply; Clear removes the override.
A status line shows the current override.
An override assigns the game to that platform exclusively, so no other platform services it.

What the value box asks for depends on the platform:

- An ID or slug: Steam App ID, RetroAchievements Game ID, Epic Game ID, GOG Product ID, PSN NP Communication ID, Xbox Title ID, EA Offer ID, Ubisoft Product ID, Game Jolt Game ID, ShadPS4 Match ID, RPCS3 NP Communication ID, Vita3K Title ID or NP Communication ID, Xenia Title ID, and Exophase Game ID or Slug, which may be left empty to match by name.
- A folder: Minecraft takes a Minecraft folder, a launcher instance folder, a launcher folder whose instances are all read, or a single world folder, and accepts Playnite path variables.
- A fixed choice: HoYoverse and Battle.net offer a picker of their supported games.
- No value: FFXIV, Guild Wars 2, Hypixel and Riot take only the platform itself.

## Metadata links

Metadata links sets which sources fill in this game's data and which game page each source uses (see [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata)).
It starts with the game's own row of the Metadata Sources grid, without the Platform and Rarity columns, where **Default** follows the game's platform row and **Off** turns a column's source off for this game; press Refresh to apply changed choices.
Below it is one row per source that one of the game's choices uses, or whose link you entered yourself, and changing a choice adds or removes rows at once.
PlayStation on a PSN, RPCS3, ShadPS4 or Vita3K game and Xbox on an Xbox or Xenia game have no row, since that data is the platform's own.
A game on a platform no source has (RetroAchievements, Battle.net, Game Jolt, Riot Games, Final Fantasy XIV, Minecraft, Guild Wars 2, Hypixel or HoYoverse) has no Metadata links section.
Each row has a link box, Apply, which pins the page and refreshes the game, and Reset, shown for a link you entered, which lets matching find the page again and refreshes the game.
Under the box is what the source supplies to this game, and beside it how many of the game's achievements it matched at the last refresh.
Edit, shown when some achievements are unmatched or you have paired some, opens a window for pairing the source's achievements with the game's by hand.

What the link box takes:

- PlayStation, Xbox and Exophase: an Exophase game slug or exophase.com game URL; for Exophase it is the game's own platform's page, and an RPCS3 collection holds one page per trophy set, separated by commas.
- SteamHunters: a Steam App ID; a Steam game shows its own App ID here, an ID you enter replaces it, and clearing the box turns SteamHunters off for the game.
- TrueGaming: a page slug from the game's name, such as `Fallout-4`, or a full page URL from TrueAchievements, TrueTrophies or TrueSteamAchievements, which may be a different site from the platform's.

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

Everything you customize about a game is its custom data: achievement edits, authored achievements, order, categories, filters, goals, capstones, notes, icon overrides, the manual link, the platform override, the notification appearance and the game's own sound pack.
Custom data survives Clear and cache clears, and is removed by Clear Custom Data or by removing the game from the Playnite library.
A game removed while the plugin was not running can leave a row behind with no game; Maintenance > Clear Data on that row's right-click menu deletes both its achievements and its custom data.

The Custom Data card offers:

- Export is a menu: **To file...** writes the whole game's custom data as a `.pa` package, including icon and category images, and **Share to Workshop** opens the share dialog for this game's data (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).
- Import is a menu: **From file...** reads a `.pa` package, where a whole-game package replaces the game's custom data and unlinks the game from its Workshop game data, and a custom-achievements package merges its achievements into the game; **From Workshop...** opens the Workshop filtered to this game's shared data.
  A whole-game package names the game it was exported from; when that is not the game you are on, a confirmation names both games before anything is replaced, because overrides keyed by another game's achievement ids would otherwise land unseen.
- Clear Custom Data deletes every customization the game carries and unlinks its Workshop game data, after a confirmation.

When the game's data was installed from the Workshop, a Workshop line on the card names the item and the version applied, with an **Edited** tag when you changed the data since and an **Update available** tag when the Workshop has a newer version.
Its icon buttons act on that link.

- **Update**, shown while an update is available, downloads the newer version and merges it in, keeping the edits you made since it was applied.
- **Reset** applies the package again as published after a confirmation, replacing the changes you made since; your unlock progress is kept.
- **Unlink** keeps the game's data as it is and stops taking updates from the item.

Refresh and summary exclusions are not part of the package and are not changed by import.
The game's own sound pack is not part of the package either; share it from the Sounds tab of the game's Notifications tab instead.
Your own progress is not part of the package either: unlock states, unlock times, progress counts and goals stay out of an export, and progress totals travel.
Importing a `.pa` package never changes unlock state, unlock times, progress or goals, so updated achievements keep their unlocks, a whole-game import keeps the game's goals, and manual-tracking unlocks survive when the package links the same source game.
A spreadsheet imported on the Editor tab can set unlock state, unlock times and progress where the editor allows it (see [Spreadsheet import and export](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor#spreadsheet-import-and-export)).
Chips under the card list what the game has customized, with counts that include the fields your custom achievements carry, or read Not Customized when there is nothing.
