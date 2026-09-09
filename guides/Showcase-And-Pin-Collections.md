# Showcase and Pin Collections

Showcase is the third tab in the PlayniteAchievements Overview window. It supports named dashboard pages built from responsive widgets. The same widgets can also be added individually through the StartPage extension.

## Pin collections

Achievement pins and game pins use separate named collections. An achievement or game may be present in several collections, but it appears only once within any single collection.

To manage membership, open the context menu on one of your achievement rows or a PlayniteAchievements game-summary row and select **Pin to Showcase**:

- Select a collection row to add or remove the current item. A check mark shows its current membership.
- Select the pencil beside a collection to rename it. Names are trimmed, cannot be empty, and must be unique for that pin type regardless of capitalization.
- Select the trash button to clear the protected Default collection or to confirm deletion of another collection.
- Select **New Collection…** to name a collection. The current item is pinned into it immediately.

Friend-owned achievement and game-summary rows cannot be pinned. Showcase does not add an action to Playnite's native library-game context menu; pin games from PlayniteAchievements game-summary rows instead.

There is always one protected Default collection for achievements and one for games. Default collections may be renamed or cleared, but cannot be deleted. If a widget refers to a collection that no longer exists, it displays Default. Deleting any other collection also switches affected widgets to Default.

## Selecting a collection in a widget

Open a widget's options and choose **Pin collection** for any of these collection-aware sources:

- Pinned Achievements
- Favorite Games when its source is Showcase Pins
- Icon Mosaic when its source is Pinned
- Game Mosaic when its source is Pinned

Favorite Games and Game Mosaic ignore pin collections while their source is Playnite Favorites.

## Mosaic sources and sort

The Mosaic widget has a **Mode** option that switches it between Achievements and Games, and each mode has its own **Source** list.
Achievement mode offers Recent achievements, Rarest achievements, Capstone achievements, and Pinned achievements; the Capstone achievements source shows your unlocked capstone achievements, newest unlock first.
Game mode offers Completed games, All games, Pinned games, and Playnite favorites.

Each mode also has **Sort By** and **Sort Direction**.
Achievement mode sorts by Default, Unlock Time, or Rarity, and game mode sorts by Default, Last Unlock, Last Played, Total, Progress, or Name.
Default keeps whatever order the chosen Source produced, so a mosaic left on Default looks exactly as it did before the sort options existed.
Sort Direction chooses Descending or Ascending and applies to every mode except Default.

The two modes share one stored sort option, so switching a mosaic between Achievements and Games leaves it on Default until you pick a sort belonging to the new mode.

## Independent widget instances

Pinned Achievements and Favorite Games allow multiple placements in Showcase and multiple StartPage instances. Each placement stores its own display mode, visible columns, column widths/order, and selected collection. Changing one instance does not change another instance's grid presentation.

Pin, unpin, reorder, collection rename, clear, and delete actions are saved immediately and refresh all open Showcase and StartPage instances. Reordering or removing a pin affects only the collection selected by that widget.

## Showcase layout basics

Use **Edit layout** to select blocks, assign widgets, split or merge regions, and drag widgets to move or swap targets. Dashboard pages can be created from blank, analytics, or collection templates and may be duplicated, renamed, reordered, reset, or deleted. Controller bumpers switch between pages.
