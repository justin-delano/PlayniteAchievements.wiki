This page covers categories, category types and achievement tags, how they are assigned, and how the Categories tab of the Manage Achievements window manages a game's category list; read it to group achievements, tag them, or change how a game's categories are ordered and drawn.

## Categories, types and tags

A category groups a game's achievements, and categories can nest inside one another.
Providers supply categories such as a base set and its DLC, and you can add your own; achievements with no category form the Default category.
A category's type says which part of the game it covers, such as the base game or a DLC, and types combine, so a category can be both DLC and Update.
A tag marks an achievement, such as Missable or Multiplayer, and an achievement can carry several tags; the tag lists name and color tags, while the tags themselves sit on the achievements.
The Tags filters in achievement grids offer the tags present on the listed achievements.

Achievements are filed and tagged on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab: the Category and Tags cells pick from menus, and searching a category or tag that does not exist offers Add, which creates it and applies it to the selected achievements.
Achievement row menus in the achievement views offer Tags, Set Label... and Clear under Categories.
The Categories tab manages the categories themselves and sets their types.
The tags on offer are the global tag list on the [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata) settings tab plus the game's own and fetched tags on the [Tags](https://github.com/justin-delano/PlayniteAchievements/wiki/Tags) tab.

## Manage categories

The list shows one row per category, the Default row included, with its unlock progress.
Above the list:

- Add creates an empty category named New Category and focuses its name box.
- Reset is a dropdown with Order, Name and Category Art, each clearing only that aspect of your changes; Order also returns every category to the parent its provider gave it.
- Open Icons Folder opens the folder that holds category art.

A filter row between the buttons and the list narrows it: the search box matches a category's name, its path and its provider name, Category keeps the ticked categories with their subcategories, and Type keeps the ticked types, with None for categories that have no type; several categories or types can be ticked at once.
While a filter is active, rows cannot be dragged and the arrow buttons are disabled; Add and Duplicate clear the filters so the new row is visible.

On each row:

- Drag the row to reorder it, or drop it onto the middle of another row to make it a subcategory; two arrow buttons nest the row under the one above or move it out one level.
- The name box shows the provider's name dimmed until you edit it, and renames the category; names are case-sensitive, so DLC1 and dlc1 are two categories.
- Category Art takes a URL, a file, a dropped image, or a copied image file, link or screenshot through Paste or Ctrl+V, with a clear button that returns to the provider's art when there is one; a category without art uses the game's cover or icon, per the Use Covers Instead of Icons for Missing Art display option.
- Replace Game Art makes the category's art the game's image in game grids.
- Type is a menu that ticks Base, DLC, Update and Subset on and off, so types combine; None marks the category as having no type, and Reset hands the type back to the platform, which the cell shows dimmed and only when all the category's achievements agree on one.
- Filters applies None, Summaries or All to every achievement directly in the category; subcategories keep their own scope, and the button is blank when the achievements differ.

These platforms supply category art, and art you set on a row always takes precedence:

- The Categories source chosen on the [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata) tab: DLC art from the Steam store for SteamHunters, and each DLC's image for PlayStation and Xbox.
- PSN: each game's own icon in a collection that bundles several trophy sets.
- RPCS3: each sub-game's icon in a collection, and each DLC trophy group's icon.
- ShadPS4: each trophy group's icon, with the trophy set icon for the base game.
- Vita3K: each DLC trophy group's icon.
- RetroAchievements: the set icon for the base set and each subset.
- Guild Wars 2: each achievement category's icon.
- Riot: each challenge group's top-tier capstone token; the five top-level groups (Imagination, Expertise, Veterancy, Teamwork & Strategy, Collection) have no art of their own.
- Hypixel: each minigame's icon where hypixel.net shows one.

Right-clicking a row offers Make subcategory of, Make top level, Merge into, Duplicate and Delete; deleting a category moves its achievements back to Default.
Dragging categories here sets the category order on every surface; otherwise categories follow the order in which they first appear in the achievement list.

## Types

- Base: the base game.
- DLC: downloadable content.
- Update: content added to the base game or a DLC after launch.
- Subset: a RetroAchievements subset.

## Tags

The tag list starts with these built-in tags, in this order:

- Singleplayer, Multiplayer: which play mode it needs.
- Progression, Side Quest, Win Condition, Post Game, Completion: where it sits in a playthrough; Side Quest marks optional content, Post Game content after the credits, and Completion finishing everything a game or mode offers.
- Collectable, Cumulative: what kind of task it is; Cumulative marks running totals built up across play.
- Challenge, Difficulty, Stackable: what the run asks of the player; Challenge marks self-imposed or restricted runs.
- Missable, Unobtainable: whether it can still be earned; Missable means only for a limited time or before a point of no return, and Unobtainable means not any more.
- Miscellaneous: fits none of the other tags.

Tag menus list the global tags in the tag list's order, followed by the game's own tags.
Softcore and Hardcore record how a RetroAchievements achievement was earned; only a RetroAchievements refresh sets them, and they are offered in the Tags filters but cannot be assigned.

Some platforms set types and tags automatically, and you can change any of them:

- SteamHunters, as a platform's Categories source, sets Base, DLC and Update from its groups; as its Tags source, it tags achievements in multiplayer groups Multiplayer and achievements SteamHunters reports as unobtainable Unobtainable (see [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata)).
- TrueGaming, as a Tags source, turns each site flag into a tag: Single Player becomes Singleplayer, Main Storyline Progression, Story Completed Win Condition, Difficulty Specific Difficulty, and Collectable, Stackable, Missable and Unobtainable their built-in tags; Discontinued and Partly Discontinued also tag Unobtainable, and other flags, such as Cooperative, Versus, Buggy+ or Offline Mode, become fetched tags of their own name (see [Tags](https://github.com/justin-delano/PlayniteAchievements/wiki/Tags)).
- PlayStation and Xbox, as a Categories source, file base-game achievements under the game's name as Base and DLC achievements under the DLC's name as DLC.
- PSN, RPCS3, ShadPS4 and Vita3K set Base or DLC from trophy groups.
- RetroAchievements sets Base or Subset from the set and tags Progression, Win Condition or Missable from the achievement's own type (see [RetroAchievements](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements)).
- Riot tags archived challenges and past seasons' challenges Unobtainable, and challenges whose end date is still ahead Missable (see [Riot](https://github.com/justin-delano/PlayniteAchievements/wiki/Riot)).
- Battle.net tags officially unobtainable World of Warcraft achievements Unobtainable, Guild Wars 2 tags historical achievements Unobtainable, Hypixel tags legacy achievements Unobtainable, and FFXIV tags limited-time achievements Missable.

## Category rows in grids

Achievement grids have a category mode, toggled from the control bar or with the C hotkey, in which the list shows one row per category with its progress and clicking a row drills into its achievements under a header that reads the game name followed by the path to the category.
Clicking the game name returns to the category list; the path segments are labels only.
When the header is too narrow for the whole path, the levels nearest the current category are kept and a … segment stands for the dropped ones, listing them on hover.
An expanded category row counts only the achievements directly in it, while a collapsed row absorbs its whole subtree, and drilling in opens exactly what the row counted.
**Expand All** and **Collapse All** on the control bar open or close every category with subcategories, and each grid remembers the last one used, so its category lists open collapsed after **Collapse All** and expanded after **Expand All**.
Right-clicking a category row offers the row actions of the Categories tab plus Rename, as described on the [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window#selected-game-grid) page.
Each grid's Display Settings menu has a Start in Category Mode option.
See [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window) for the grids themselves.
