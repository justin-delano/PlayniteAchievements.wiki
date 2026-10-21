The Metadata tab chooses where each platform's icons, categories, tags, rarity and auto capstone art come from, controls auto capstones, and holds the global tag list; read it to fill in data a platform lacks or to set up tags.
It is one scrolling page with three sections: Sources, Auto Capstone, and Tags.

## Sources

The Sources grid has a **Default** row followed by one row per platform.
Each platform cell offers **Default**, which follows the Default row, plus the sources listed below; **Own** is the platform's own data.
Each choice is saved as soon as it is picked.
When a source has matched a game to the wrong page, fix the match on the game's [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab in Manage Achievements.

- **Icons**: **Own**, or **PlayStation**, which takes original-size trophy icons from PlayStation trophy pages on Exophase without a sign-in; PlayStation is not offered on the PSN, RPCS3, ShadPS4 and Vita3K rows (Own).
- **Categories**: **Own**, or one source whose categories replace the platform's: **PlayStation** or **Xbox**, from Exophase trophy and achievement pages, **SteamHunters**, or **TrueGaming**; the source also sets category types and supplies DLC category art (Own, and SteamHunters on the Steam row).
- **Tags**: **Own**, or **SteamHunters** or **TrueGaming**, whose tags replace the platform's on each achievement; it is chosen separately from Categories (Own, and SteamHunters on the Steam row).
- **Rarity**: **Own**, or **Exophase**, which fills rarity from Exophase; offered only on the Xbox, Xenia, EA, Ubisoft, RPCS3, ShadPS4 and Vita3K rows, and other rows show a dash (Exophase).
- **Auto Capstone**: **Own**, or **PlayStation**, which gives auto capstones the art of the matching PlayStation platinum trophy where one exists; PlayStation is not offered on the PSN, RPCS3, ShadPS4 and Vita3K rows (PlayStation).

SteamHunters supplies its groups as categories, and Multiplayer and Unobtainable as tags.
TrueGaming reads TrueAchievements for Xbox and Xenia games, TrueTrophies for PSN, RPCS3, ShadPS4 and Vita3K games, and TrueSteamAchievements for every other platform, without a sign-in.
It turns each site flag on an achievement into a tag and each DLC pack into a DLC category with the pack's art.
The TrueGaming sites are English only, so their achievements are matched to the game's by English title; pair the rest by hand from the game's [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#metadata-links) tab.
How the categories, types and tags from these sources are assigned is described on [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).

## Auto Capstone

This section controls automatic capstones and the text authored auto capstones get (see [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)).

- **Automatically Generate Auto Capstones**: after a game refreshes, gives it an auto capstone once if it has none yet; turning it on asks whether to also process games already in your library, and turning it off keeps existing capstones (off).

The templates sit under **Game**, for capstones that stand for the whole game, and **Category**, for capstones that stand for one category.
In a template, `{0}` is the game's name and `{1}` is the category's name.
Each template has **Reset to default**, a template that does not format shows an error and is not saved, and a template left at its default follows Playnite's language.
Saving a template also updates existing auto capstones whose title or description is still default text; text you edited is kept.

- **Game** > **Name**: the title of a whole-game auto capstone (`{0}`).
- **Game** > **Description**: the description of a whole-game auto capstone (`Obtain every base game achievement.`).
- **Category** > **Name**: the title of a category auto capstone (`{0}: {1}`).
- **Category** > **Description**: the description of a category auto capstone (`Obtain every achievement in {1}.`).

## Tags

This section is the global tag list every game can put on its achievements; a game's own tags are edited on its [Tags](https://github.com/justin-delano/PlayniteAchievements/wiki/Tags) tab, and what tags do is described on [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).
The list starts with the built-in tags, and every edit is saved at once.
Tags belong to achievements, and this list names and colors them, so renaming a tag applies everywhere.

On each row:

- Drag the handle at the left to reorder the tag, which sets its place in tag menus.
- The icon button shows a dimmed tag until an icon is chosen; clicking it opens a picker of Playnite's icon font, searchable by name, whose **None** clears the icon.
- The name box renames the tag; a built-in tag shows its translated name until renamed, and clearing the box restores that name.
- The color has a swatch, a hex box that takes `#RRGGBB` or blank for the default (the theme's text color, shown in the swatch and dimmed in the box), **Select** to open the color picker, and **Reset** to clear it.
- Remove deletes the tag from the list; when the settings are saved, its name, color and icon are copied into the own tag list (see [Tags](https://github.com/justin-delano/PlayniteAchievements/wiki/Tags)) of each game whose achievements carry it, whether you tagged them or a platform or source did, and other games are left as they are; Missable and Unobtainable show a lock instead, since they can be renamed and recolored but not removed.

**Add**, under the list, creates a tag named Tag.
