The Metadata tab chooses where each platform's icons, categories, tags, rarity, auto capstone art, trophy types, points, text and order come from, holds the global tag list, and controls auto capstones; read it to fill in data a platform lacks or to set up tags.
Its page list on the left has three pages: Sources, Tags, and Auto Capstone.

## Sources

- **Console version**: **Newest** or **Oldest**, which picks whose list the PlayStation and Xbox sources take when a game is on several consoles of that family; PS Vita comes last either way, and changing it looks for automatically matched pages again on the next refresh, leaving pages you set yourself (Newest).

Below it, the Sources page is one grid that fills the rest of the page, with a **Default** row followed by one row per platform.
Every platform row offers the same choices in each column: **Default**, which follows the Default row and shows the name of the source it stands for, **Off**, which keeps the platform's own data, and the sources listed below.
A dash marks a column that does not apply to the platform.
The RetroAchievements, Battle.net, Game Jolt, Riot Games, Final Fantasy XIV, Minecraft, Guild Wars 2, Hypixel and HoYoverse rows show a dash in every column, since no source has their games.
Choosing PlayStation on a PSN, RPCS3, ShadPS4 or Vita3K row, or Xbox on an Xbox or Xenia row, changes nothing, since that is the platform's own data.
Each choice is saved as soon as it is picked.
A game can override its platform's choices, turn metadata off altogether, and fix a source that matched the wrong page, on its [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#metadata-links) tab in Manage Achievements; changes you make to a game yourself always win over what a source supplies.

The defaults below are the Default row's.

- **Icons**: **Off**, or **PlayStation** or **Xbox**, whose icons replace the platform's, and switching to Off shows the platform's own icons at once without downloading them again (Off; on the EA and Ubisoft rows Default takes the icons of the game's Exophase page, since EA achievements come without icons and Ubisoft's without locked ones).
- **Categories**: **Off**, or one source whose categories replace the platform's: **PlayStation**, **Xbox** or **SteamHunters**; the source also sets category types and supplies DLC category art (SteamHunters, which the Steam row also sets for itself).
- **Tags**: **Off**, or **SteamHunters** or **TrueGaming**, whose tags replace the platform's on each achievement, except the platform's Unobtainable, which stays; it is chosen separately from Categories (TrueGaming).
- **Rarity**: **Off**, or **Exophase**, whose share of players who unlocked an achievement replaces the platform's rarity wherever Exophase has one; offered only on the Xbox, Xenia, EA, Ubisoft, RPCS3, ShadPS4 and Vita3K rows (Exophase).
- **Auto Capstone**: **Off**, or **PlayStation**, which gives auto capstones the art of the matching PlayStation platinum trophy where one exists (PlayStation).
- **Trophy**: **Off**, or **PlayStation**, which replaces each matched achievement's trophy type with the platinum, gold, silver or bronze type of the matching PlayStation trophy; the Exophase row shows a dash (PlayStation).
- **Points**: **Off**, or **Xbox**, which replaces each matched achievement's points with the points of the matching Xbox achievement; the Epic Games and Exophase rows show a dash (Xbox).
- **Text**: **Off**, or **PlayStation**, **Xbox** or **SteamHunters**, whose name and description replace each matched achievement's wherever the source has them in the plugin's language (Off).
- **Order**: **Off**, or **PlayStation** or **Xbox**, whose list order becomes the game's achievement order before any custom order; achievements the source does not match follow the ordered ones in the platform's order (Off).

PlayStation and Xbox read that platform's Exophase page for a game another platform services, found by the game's name, and take the version on the console **Console version** prefers when the page links one.
Exophase reads the game's own platform's Exophase page, which exists for Xbox, Xenia, EA, Ubisoft, RPCS3, ShadPS4 and Vita3K games.
All three find a game's page the same way: first by the page addresses its names make, then by an Exophase search, trying the platform's own title for the game before its Playnite name and preferring its region where the platform knows one, so a game renamed in Playnite still matches; an RPCS3 collection gets one page per trophy set, found by that set's title.
The Exophase sources read public pages and need no sign-in.

SteamHunters supplies its groups as categories, and Multiplayer and Unobtainable as tags.
A Steam game uses SteamHunters' page for its own App ID without being matched, needs no Steam sign-in for it, and keeps Steam's own achievement sets in any field SteamHunters is not chosen for.
TrueGaming reads TrueAchievements, TrueTrophies and TrueSteamAchievements, in that order and for every platform, without a sign-in.
It turns each site flag on an achievement into a tag, taking an achievement's flags from the first of those sites that lists it.
TrueGaming matches the sites' achievements to the game's by title; pair any it misses by hand from the game's [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#metadata-links) tab.
How the categories, types and tags from these sources are assigned is described on [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).

Sources are read each time a game refreshes, except for refreshes made while a game is being played and Steam refreshes that fall back to the local stats files; those ask no source, and the game keeps what its last refresh saved.
When a source cannot be reached, or returns nothing for a page it had already matched, the fields it supplies keep their values from the last refresh instead of reverting to the platform's own.
A game the source has no page or no match for keeps the platform's own data in those fields.
With a plugin language other than English, achievements a source leaves unmatched are compared once more by their English titles, on every platform except Xenia, whose saves hold one language; the English titles are only compared, never shown.

## Tags

This page is the global tag list every game can put on its achievements; a game's own tags are edited on its [Tags](https://github.com/justin-delano/PlayniteAchievements/wiki/Tags) tab, and what tags do is described on [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).
The list starts with the built-in tags, and every edit is saved at once.
Tags belong to achievements, and this list names and colors them, so renaming a tag applies everywhere.

On each row:

- Drag the handle at the left to reorder the tag, which sets its place in tag menus.
- The icon button shows a dimmed tag until an icon is chosen; clicking it opens a picker of Playnite's icon font, searchable by name, whose grid fits as many icons per row as the window is wide and whose **None** clears the icon.
- The name box renames the tag; a built-in tag shows its translated name until renamed, and clearing the box restores that name.
- The color has a swatch, a hex box that takes `#RRGGBB` or blank for the default (the theme's text color, shown in the swatch and dimmed in the box), **Select** to open the color picker, and **Reset** to clear it.
- The eye shows or hides the tag; a hidden tag stays on its achievements and keeps its behavior, but it is left out of every view, filter, pie and menu except the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab and the tag lists (default shown).
- Remove deletes the tag from the list; when the settings are saved, its name, color and icon are copied into the own tag list (see [Tags](https://github.com/justin-delano/PlayniteAchievements/wiki/Tags)) of each game whose achievements carry it, whether you tagged them or a platform or source did, and other games are left as they are; Missable and Unobtainable show a lock instead, since they can be renamed and recolored but not removed.

**Add**, under the list, creates a tag named Tag.

## Auto Capstone

This page controls automatic capstones and the text authored auto capstones get (see [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)).

- **Automatically Generate Auto Capstones**: after a game refreshes, gives it an auto capstone once if it has none yet; turning it on asks whether to also process games already in your library, and turning it off keeps existing capstones (off).

The templates sit under **Game**, for capstones that stand for the whole game, and **Category**, for capstones that stand for one category.
In a template, `{0}` is the game's name and `{1}` is the category's name.
Each template has **Reset to default**, a template that does not format shows an error and is not saved, and a template left at its default follows Playnite's language.
Saving a template also updates existing auto capstones whose title or description is still default text; text you edited is kept.

- **Game** > **Name**: the title of a whole-game auto capstone (`{0}`).
- **Game** > **Description**: the description of a whole-game auto capstone (`Obtain every base game achievement.`).
- **Category** > **Name**: the title of a category auto capstone (`{0}: {1}`).
- **Category** > **Description**: the description of a category auto capstone (`Obtain every achievement in {1}.`).

Each group also has **Tags**, a multiselect of the global tag list (see [Tags](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata#tags), including hidden tags) that every auto capstone of that kind carries besides the tags of the achievements it stands for.

- **Game** > **Tags**: the tags every whole-game auto capstone carries (none).
- **Category** > **Tags**: the tags every category auto capstone carries (none).

Saving a changed tag list updates existing auto capstones; a tag you set on a capstone yourself still takes precedence, and a tag removed from the global list no longer applies.
