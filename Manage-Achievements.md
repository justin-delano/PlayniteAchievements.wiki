This page covers the Manage Achievements window, where one game's tracking, achievements, categories, tags and notification appearance are edited; read it when you want to change anything about a single game.

## Opening the window

Manage Achievements opens for one game from any of these places:

- the Playnite game menu, under Playnite Achievements
- the Ctrl+Alt+M hotkey (see [Menus and hotkeys](https://github.com/justin-delano/PlayniteAchievements/wiki/Menus-And-Hotkeys))
- the game row menu in the [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window) and the summary row menu in the [View Achievements window](https://github.com/justin-delano/PlayniteAchievements/wiki/View-Achievements-Window)
- Manage Categories on a category row in category mode, which opens the Categories tab directly

## Tabs

The window has five tabs.

- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview): status, platform override, metadata sources and links, exclusions, custom data import and export, and the game's Workshop game data.
- [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor): every achievement the game has, where names, icons, order, categories, tags, filters, goals, capstones and notes are edited and custom achievements are authored.
- [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories): the game's category list, with its order, nesting, names, art and types.
- [Tags](https://github.com/justin-delano/PlayniteAchievements/wiki/Tags): the tags only this game uses, including the ones its achievement data brings.
- Notifications: the game's notification appearance.

Categories is hidden when the game has no cached achievements.
Editor stays available even then, because custom achievements are authored there.
The same editor over every game opens as the [Achievement Editor window](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor#achievement-editor-window).

## Left panel

A panel on the left shows on every tab: the game cover, a Completion bar, and stat chips for capstones, rarity tiers, trophy grades, points, goals, categorized, filters and notes.
The rarity tier chips are left out for a game without rarity (see [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window#grid-behaviours)).
Right-click the chips to show or hide groups of them; the choice applies to every game.
The bar and chips cover the categories the current tab is focused on, and the Completion label shows their names: the categories ticked in the Editor's Category filter, or on the Categories tab the selected category rows (or that tab's Category filter when no row is selected).
With nothing selected, and on the Overview, Tags and Notifications tabs, they cover the whole game.

## Notifications tab

The Notifications tab holds the same appearance editor as [Notifications settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications), scoped to this game.
Ticking **Style this game's notifications separately** gives the game its own copy of the style, so later changes to the platform style do not affect it.
Until it is ticked the presets, Import Style and Export Style are disabled; Import Style's From file... entry applies a style file straight onto the game and its From Workshop... entry opens the Workshop, while Export Style's To file... entry saves the game's look to a file and its Share to Workshop entry shares the surface shown.
Discarding the customization returns the game to the platform style and deletes the game's custom notification images.
Its Sounds tab has **Use separate sounds for "..."**, named after the game, which gives the game its own sound pack copied from the one it plays now, its platform's or else the global pack; unchecking it after a confirmation makes the game play that pack again.

## Concepts

- [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones): the achievement that marks a category or the game as finished.
- [Custom Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Tracking): linking a game to Steam or Exophase definitions and recording unlocks yourself.
- [Linked Files](https://github.com/justin-delano/PlayniteAchievements/wiki/Linked-Files): reading unlock status for a game's achievements from a file on this PC.
