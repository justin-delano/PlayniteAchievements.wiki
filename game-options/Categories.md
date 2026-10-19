This page covers categories and category types, how they are assigned, and how the Categories tab of the Manage Achievements window manages a game's category list; read it to group achievements, tag them, or change how a game's categories are ordered and drawn.

## Categories and types

A category groups a game's achievements, and categories can nest inside one another.
Providers supply categories such as a base set and its DLC, and you can add your own; achievements with no category form the Default category.
A category type is a tag on an achievement, such as DLC or Missable, that filters and colours it in grids, and an achievement can carry several types.

Assignment happens on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab: the Category and Type cells pick from menus, and the details pane's category picker ends with New Category..., which creates a category and files the selected achievements in it.
Achievement row menus in the achievement views offer the same Type, Set Label... and Clear entries under Categories.
The Categories tab manages the categories themselves.

## Manage categories

The list shows one row per category, the Default row included, with its unlock progress.
Above the list:

- Add creates an empty category named New Category and focuses its name box.
- Reset is a dropdown with Order, Name and Category Art, each clearing only that aspect of your changes; Order also returns every category to the parent its provider gave it.
- Open Icons Folder opens the folder that holds category art.

On each row:

- Drag the row to reorder it, or drop it onto the middle of another row to make it a subcategory; two arrow buttons nest the row under the one above or move it out one level.
- The name box renames the category.
- Category Art takes a URL, a file, a dropped image, or a copied image file, link or screenshot through Paste or Ctrl+V, with a clear button that returns to the provider's art when there is one; a category without art uses the game's cover or icon, per the Use Covers Instead of Icons for Missing Art display option.
- Use for Games makes the category's art the game's image in game grids.
- Filters applies None, Summaries or All to every achievement directly in the category; subcategories keep their own scope, and the button is blank when the achievements differ.

These platforms supply category art, and art you set on a row always takes precedence:

- Steam: DLC art from the Steam store when Use SteamHunters for Categories is on.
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

## Category types

The types, in the order every menu lists them:

- Default: no type assigned.
- Base, DLC, Update, Subset: which set the achievement belongs to; Update marks content added to the base game after launch, and Subset a RetroAchievements subset.
- Singleplayer, Multiplayer: which play mode it needs.
- Progression, Side Quest, Win Condition, Post Game, Completion: where it sits in a playthrough; Side Quest marks optional content, Post Game content after the credits, and Completion finishing everything a game or mode offers.
- Collectable, Cumulative: what kind of task it is; Cumulative marks running totals built up across play.
- Challenge, Difficulty, Stackable: what the run asks of the player; Challenge marks self-imposed or restricted runs.
- Missable, Unobtainable: whether it can still be earned; Missable means only for a limited time or before a point of no return, and Unobtainable means not any more.
- Miscellaneous: fits none of the other kinds.
- Softcore, Hardcore: how a RetroAchievements achievement was earned; only a RetroAchievements refresh sets them, and they cannot be assigned or changed by hand.

Some platforms assign types automatically, and any of them except Softcore and Hardcore can be changed in the Editor:

- Steam assigns Base, DLC and Update from SteamHunters groups when Use SteamHunters for Categories is on, and Unobtainable to achievements SteamHunters reports as unobtainable (see [Steam](https://github.com/justin-delano/PlayniteAchievements/wiki/Steam)).
- PSN, RPCS3, ShadPS4 and Vita3K assign Base or DLC from trophy groups.
- RetroAchievements assigns Base or Subset from the set, Progression, Win Condition or Missable from the achievement's own type, and Softcore or Hardcore from how it was unlocked (see [RetroAchievements](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements)).
- Riot marks archived challenges and past seasons' challenges Unobtainable, and challenges whose end date is still ahead Missable (see [Riot](https://github.com/justin-delano/PlayniteAchievements/wiki/Riot)).
- Battle.net marks officially unobtainable World of Warcraft achievements Unobtainable, Guild Wars 2 marks historical achievements Unobtainable, Hypixel marks legacy achievements Unobtainable, and FFXIV marks limited-time achievements Missable.

## Category rows in grids

Achievement grids have a category mode, toggled from the control bar or with the C hotkey, in which the list shows one row per category with its progress and clicking a row drills into its achievements under a breadcrumb that leads back.
An expanded category row counts only the achievements directly in it, while a collapsed row absorbs its whole subtree, and drilling in opens exactly what the row counted.
Each grid's Display Settings menu has a Start in Category Mode option.
See [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window) for the grids themselves.
