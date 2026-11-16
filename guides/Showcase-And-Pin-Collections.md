This page describes the Showcase, a set of dashboard pages built from widgets, and the pin collections that feed several of them, for anyone who wants a personal achievement display.

## Opening the Showcase

The Showcase is a view of the [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window), third when friends features are on and second otherwise; the header refresh controls are hidden while it is showing.
Every Showcase widget is also a Playnite start page widget through the StartPage extension, under the same name and with the same settings: Profile, Score Card, Pie Chart, Timeline, Overall Statistics, Mosaic, Screenshot Slideshow, Achievements Grid, Game Grid, Activity Calendar, Image and Text.
A start page Pie Chart picks its pie type in its settings, and every start page widget can be added more than once.

## Pages and layout

A Showcase holds named pages, switched with the previous and next page buttons in its header.
The page actions menu offers **Add page**, **Duplicate page**, **Rename page**, **Move page left**, **Move page right**, **Reset row and column sizes**, **Reset page**, **Delete page**, **Export page** and **Import page**.
A new page starts from a template: **Blank**, **Analytics**, **Collection**, **Up Next**, **Trophy Case** or **Library**.
A duplicated page is independent of its source, except that widgets keep pointing at the same pin collections, which are shared across the whole Showcase.

The pencil button in the header switches the page into layout editing, and the eye button switches back.
While editing, select a block to assign a widget to it, split it or merge it with a neighbour, drag widgets to move or swap them, and open a widget's settings or delete it.
Right-click a row's or column's edge strip to insert or delete rows and columns; a page can have any number of them, as long as each stays at least 12 px wide or tall, and drags and typed sizes stop at that size too.

**Export page** is a submenu: **To file...** writes the page to a `.pashowcase` file holding the layout, each widget's settings including which control bar items it shows and their search and filter choices, any profile card background image and each Image widget's picture, while pin collections, **Game** filter picks, and a profile card's name, subtitle, avatar and links are left out; **Share to Workshop** opens the share dialog for the page (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).
**Import page** is a submenu: **From file...** adds the file's page after the current one and points widgets limited to a pin collection at your Default collections; **From Workshop...** opens the Workshop's showcase pages, which install as a new page linked to the Workshop item.
A page linked to a Workshop item takes the item's updates and keeps the widgets, titles, options, layout, and grid settings you changed since; its state, a reset to the item as published, and Unlink are on the Workshop's Library page (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).
Deleting a page removes its link.
A file exported by a newer version of the plugin is refused with a message asking you to update.

## Widgets

Each widget's options are edited in its settings dialog, opened from the widget's settings button and titled with the widget's name.
Right under the dialog's custom title box, **Alignment** places the custom title Left, Center or Right (Left), shown only while the widget has a custom title, and **Show Background** follows it.

- **Profile**: a card with a display name, subtitle, avatar, background image and profile links; a blank name shows no name, and a blank avatar uses your provider profile. Each profile link is its own icon, and a platform can have several links. Options include **Medals** (three rows, Rarity tiers, Trophy grades and Points, each ticked on or off and moved up or down to order the medals; Rarity tiers only), **Unlocks** (on), **Full-size background**, **Layout**, **Avatar width (px)** and **Avatar height (px)** (72 each; left at 72 the avatar follows the widget's density, and the two need not match), **Link icon size (px)** (18), **Overall Statistics** (the card's statistics, an ordered list edited like the Overall Statistics widget's; completions, completion, playtime and unlocks per active day) and **Pin collection**, and a control bar (see [Control bars](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections#control-bars)); a game collection and the bar limit the games the medals and stats count, while the name, avatar, background and links stay as they are. The Rarity row is your completions then your unlocks per rarity tier, and the Trophy row your trophies per grade. The Points row starts with a mythic medal counting the games with every point earned, then one medal per platform, drawn as the platform's icon in its color with the points earned on that platform, highest first; hovering a platform medal names it. **Unlocks** starts the medals with an open-padlock medal showing your total unlocked achievements, even with every row off.
- **Score Card**: one score card, so a page can hold several. **Type** is Collection, Prestige or one of the points cards (Collection), **Badge Position** puts the rank badge of Collection and Prestige, or the platform icon of a points card, on the Left or Right (Left), **Show Total Points** (points cards only) shows the points earned out of the total or the points earned alone, with the bar filled by earned out of total either way (on), **Show Rarity Badges Below Progress Bar** (points cards only) shows the unlocks per rarity tier of the card's platform games under the bar (off), **Icon for one game** (points cards only) replaces the platform icon with the game's Cover or Game icon while the control bar narrows the card to one game (Platform icon), **Use Custom Rarity Colors** (Collection and Prestige only) draws the card in the badge colors set on [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) instead of the shipped colors (off), and **Score over time** adds a line of the score across the widget's time window (on). A points card also has a control bar (see [Control bars](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections#control-bars)), and Collection and Prestige cards have none. Clicking a Collection or Prestige card opens the score system dialog; the scores, which points cards are listed, and how they are counted are described on [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window).
- **Pie Chart**: a **Mode** of Completions, Platform, Rarity, Trophy or Tag (see [Tag pies](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections#tag-pies)), with **Show** (Platform only: Achievements counts unlocked achievements per platform plus a Locked slice, and Completed games counts completed games per platform plus an Incomplete slice for the games not completed; Achievements), **Pie Center**, **Show Legend**, **Legend Position**, **Show Pie Icons**, **Show locked slice**, **Small Slice Handling** and **Pin collection** options and a control bar (see [Control bars](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections#control-bars)). A game collection limits the games the pie counts. A Completions pie counts each finished game under the badge it shows, Mythic, Platinum or Completed, which the [Achievement styles](https://github.com/justin-delano/PlayniteAchievements/wiki/General#general-page) decide, with the largest slice first and the unfinished slices last; games with no platinums or points show only Completed. The legend lists every slice and scrolls when its rows are taller than the pie; while they fit, the mouse wheel scrolls the page.
- **Timeline**: bars over a time window, with **Show**, **Granularity** Automatic, Day, Week or Month and **Split by**; its control bar can hold the time window picker and the split menu below the chart and filters above it; a window with nothing to count reads *No unlocks in this period*. **Show** is Unlocks, which counts unlocks per bar, or Completions, which places each completed game on the first day it was finished by any of: unlocking its last capstone, reaching 100%, or unlocking a platinum (Unlocks). **Split by** stacks each bar in segments by None, Platform, Rarity or Trophy (None); rarity segments run Ultra Rare to Common and trophy segments Platinum to Bronze, with unlocks that have no trophy grade in an Unknown segment, in the colors of the Rarity and Trophy pies. A Completions timeline splits by Platform only.
- **Overall Statistics**: a choice of total points earned across all platforms, completion, tracked games, played games, completions, playtime, unlocks per active day, 30-day rate, average global unlock, current streak and longest streak, all shown by default; the widget's settings list them in display order, each row with move up, move down and remove buttons, and **Add** offers the statistics not listed, with **Horizontal alignment** (default left) and **Vertical alignment** (default top) options for the tile text, a **Pin collection** option and a control bar (see [Control bars](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections#control-bars)). A game collection limits the games the statistics count. While the statistics count a single game, tracked, played and completed games are left out.
- **Mosaic**: a tile grid of achievement icons or game art. **Mode** switches between Achievements and Games. In Achievements mode the mosaic shows your unlocked achievements, newest first, or an achievement collection's pins in pin order, and the **Unlock next** checkbox (off) shows Unlock next candidates instead; for the rarest achievements set **Sort By** to Rarity in ascending order, and for capstones use the control bar's **Rarity** filter with **Capstone**. In Games mode the **Source** is All games, Playnite favorites or Finish next, and the control bar's **Progress** filter set to Complete keeps only completed games. Each mode has **Sort By**, **Sort Direction** and **Pin collection**, with Unlock next showing its own options in place of the sort, and the widget has **Item count** and **Tile spacing**. The control bar's **Sort By** lists the same sort modes and starts on the sort set in the settings; unsorting it keeps the source's own order, and it hides while Achievements mode shows Unlock next. In Games mode, as in the game grid widgets' and the Overview Games grid's sort, **Sort By** also offers Date Added (when the game entered your Playnite library), Release Date, Playtime and Locked (achievements still to unlock); games with no date sort as the oldest. In Games mode, **Show Completion Frame** (off) frames each game that shows a completion badge the way the game grids' option of the same name does (see [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window)).
- **Screenshot Slideshow**: cycles through your captures. **Interval**, **Fit** (Fit or Fill) and **Shuffle** control playback; **Info panel** is off or docked Left, Right or Bottom and shows the achievement's details beside the image. A **Pin collection** option and a control bar (see [Control bars](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections#control-bars)) narrow which captures play.
- **Achievements Grid**: an achievement grid of your unlocked achievements, or of Unlock next candidates while its **Unlock next** checkbox is on (off), with a **Pin collection** option. While its rows come from one game, for example through the control bar's **Game** filter, the bar offers category mode: categories total the game's whole achievement list, locked achievements included, clicking a category lists all of its achievements, and the header row steps back out.
- **Game Grid**: a game grid whose **Source** is All games, Playnite favorites or Finish next, with a **Pin collection** option.
- **Activity Calendar**: a calendar heat map per day over a time window (All by default), with **Show** Unlocks, which counts unlocks per day, or Completions, which marks each completed game on the day it was finished, as on the Timeline (Unlocks), **Show Legend** (on), and **Color**, a swatch that opens the color picker, with **Reset to default** returning to the theme accent; weeks start on the first day of the week of the plugin's language; its control bar can hold the time window picker below the calendar and game filters above it; clicking a day lists the unlocks it counts (on a Completions calendar, each finished game's finishing unlock), and clicking one opens it in the View Achievements window, except in the Overview's [mini showcase](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window), where a day click sets the Achievements grid's date range.
- **Image**: one picture you choose with **Paste** (a copied image file or image data such as a screenshot) or **Browse** and remove with **Clear**, filling the card edge to edge. The plugin keeps its own copy of the picture, so moving or deleting the original file does not affect the widget. **Fit** is Fit, which keeps the whole picture visible, or Fill, which covers the card and crops the overflow (Fill). **Horizontal alignment** (Left, Center or Right) and **Vertical alignment** (Top, Center or Bottom) choose where a fitted picture sits or which part of a filled picture stays visible (Center, Center).
- **Text**: text you write in the **Text** box of its settings, where Enter adds a line and the text saves when the box loses focus or on Ctrl+Enter. The buttons above the box, or Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+Shift+X and Ctrl+K, toggle bold, italic, underline, strikethrough and insert a link; the same `**bold**`, `*italic*`, `__underline__`, `~~strikethrough~~` and `[label](https://...)` markers can be typed directly, a bare `http`, `https` or `www` address also becomes a link, and links are clickable. **Text size** is Small, Normal, Large or Huge, sized to match the Playnite theme, or Custom with a size in pixels (Normal); **Font family** is Theme default or any installed font, with a search box (Theme default); **Horizontal alignment** and **Vertical alignment** place the text (Center, Center). Text longer than the card scrolls.

### Time windows

The Timeline, Score Card and Activity Calendar widgets, and the **Played within** option below, share one time window picker.
It has preset chips **7D**, **1M**, **3M**, **6M**, **1Y** and **All**, and in widget settings a **From** and a **To** date picker.
A blank To means today, a blank From means your earliest unlock, and picking a preset clears the dates; From must be on or before To.

### Unlock next and Finish next

Unlock next fills a widget with locked achievements worth going after, and Finish next with unfinished games closest to being done.
Unlock next draws from your recently played and nearly complete games rather than the whole library, so "easiest" means easiest among those games.

Unlock next has these options:

- **Hunt for**: **Easiest to get** takes the achievements the largest share of players have unlocked, and **Closest to completion** leads with achievements from the games nearest to finished.
- **Played within**: a time window, defaulting to 1M, that the game's last play session must fall inside; a game Playnite has never recorded a session for is excluded by every window other than All.
- **Most per game**: caps how many entries one game contributes, defaulting to 1.
- **Include hidden achievements**: brings hidden achievements in, still masked according to your spoiler settings.

Finish next has a criterion of **Closest to completion**, **Fewest remaining** or **Easiest to get**, plus **Minimum progress (%)**, **Most remaining (0 = any)**, **Include unplayed games** and the same **Played within** window.

### Tag pies

A Tag pie has one slice per achievement tag, counting your unlocked achievements, and an achievement with several tags counts under each of them.
**Show locked slice** adds a Locked slice for the achievements still locked.
Slices use each tag's color and icon, and tags without a color get distinct colors.
The pie's **Tags** bar item picks which tags become slices, and with none picked every offered tag does; its **Rarity** and **Trophy** items narrow the achievements each slice counts.
It offers the global tags, the tags of the one game picked in the pie's **Game** filter including that game's own tags, or with several games picked only the tags they all share.
The pie updates when you tag achievements or rename or recolor a tag.

### Control bars

A widget's bar is laid out like a grid's, with the search box, toggles and **Sort By** on the bar and the dropdown filters in its Filters panel (see [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window#control-bars)).
A widget's settings dialog has a **Show Control Bar** switch (off) heading one row per bar item, Filters panel items included: the item's name, a checkbox (on) that shows the item in the widget's bar, the item's filter across the rest of the row, a clear button (×) that resets that item's filter alone, and move earlier and move later buttons that set the item's place on the bar or in the Filters panel.
A **Filters** row, listed when the bar has a dropdown filter, has a checkbox (on) for the Filters button; unchecked, the dropdown filters show on the bar itself.
With the switch off the widget has no bar at all, including the time window picker and split menu, and the item checkboxes are greyed out while the filters beside them stay editable; with it on, the bar shows every item whose checkbox is checked, and the Filters button hides when no checked filter is left for its panel.
Grid and Mosaic widgets offer **Search Achievements** or **Search Games**, **Sort By**, **Platform**, **Game** and, for game sources, **Progress** and **Activity**.
**Game** is a searchable list of games by name; on a widget limited to a pin collection it lists only the collection's games, or the games of an achievement collection's pins, and choosing a collection, in the widget or its settings, unpicks the games outside it at once.
Picking platforms in a bar's **Platform** limits its **Game** list to those platforms' games and unpicks games on other platforms.
For achievement sources they also offer **Tags**, **Unlocked**, an unlock date range dropdown that works like the one on the Overview's [Achievements grid](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window), **Rarity**, and **Trophy** when your library has trophies.
While a Mosaic's or Achievements Grid's **Unlock next** is on, the **Unlocked** range does not apply and its item is hidden from the bar, and the chosen range applies again once Unlock next is off.
**Tags** keeps achievements carrying any picked tag; in every bar it offers the global tags while no game is picked, a picked game's tags including its own tags, and with several games picked only the tags they all share.
**Rarity** keeps achievements of any picked tier, and its **Capstone** option narrows the picked tiers to capstones, or with no tier picked keeps every capstone. On a Profile widget the Rarity options instead combine as one set: a picked tier or Capstone keeps its achievements, and the completions medal shows only while Capstone is picked or nothing is.
**Rarity**, **Trophy** and **Tags** show each option's badge before its label (a tag's badge is its icon in its color), and once options are picked the bar shows their badges, comma separated, in place of their names, which appear on hover; a pick without a badge, such as a tag with no icon, keeps the names shown.
**Tags**, **Rarity** and **Trophy** narrow achievements, never games: on a widget counting achievements they narrow its achievement counts, locked achievements included, and on a widget counting games (a Completions pie, a Platform pie showing Completed games, a Completions timeline or calendar) they hide from the bar and the settings dialog and their picks wait until it counts achievements again.
The Screenshot Slideshow offers the same achievement items, which keep the captures of the achievements they keep, plus **Show**, which picks one capture style (Clean, Notification or Framed) at a time; with none picked, every style plays.
Pie Chart widgets, on the Showcase and on the start page, offer **Platform**, **Game**, **Tags**, **Progress** (Mythic, Platinum, Completed, In Progress or No Progress), **Rarity** and **Trophy**.
Platform, Game and Progress narrow the games the pie's totals are counted from in every pie type, so a Platform pie filtered to Steam shows only the Steam slice and the Locked or Incomplete slice, and a Completions pie shows only the slices its Progress picks.
Tags, Rarity and Trophy narrow the achievements counted, so a Rarity pie filtered to Rare shows the Rare slice and the Rare achievements still locked.
Timeline widgets offer **Range**, the time window picker with the bar width, and **Split by**, and Activity Calendar widgets offer **Range**; their values are the widget's time window and split options, so these rows have only the name and checkbox.
The **Split by** item is a layers button below the chart that opens a menu of Platform, Rarity and Trophy with the current split checked; picking the checked entry again stops splitting, the button shows pressed while the bars are split, and on a Completions timeline only Platform is available.
After those rows, Timeline widgets offer **Platform**, **Game**, **Tags**, **Rarity** and **Trophy**: Platform and Game narrow the bars to the unlocks of the games they keep, or on a Completions timeline to those games' completions, and Tags, Rarity and Trophy narrow which unlocks the bars count.
On a Completions timeline, Tags, Rarity and Trophy hide.
Activity Calendar widgets offer **Platform**, **Game**, **Tags**, **Progress** (Mythic, Platinum, Completed or In Progress), **Rarity** and **Trophy**: the game filters narrow the days to the games they keep, and Tags, Rarity and Trophy fill the days with only the unlocks they keep.
On a Completions calendar, Tags, Rarity and Trophy hide.
A points Score Card offers **Platform**, **Game** and **Progress** (Mythic, Platinum, Completed or In Progress), which narrow the games its points are counted from; its Platform and Game lists hold only the card's own platforms' games, so a Gamerscore card lists Xbox and Xenia games and a PlayStation Points card PSN, RPCS3, ShadPS4 and Vita3K games.
Profile and Overall Statistics widgets offer **Platform**, **Game**, **Tags**, **Progress** (Mythic, Platinum, Completed or In Progress), **Rarity** and **Trophy**.
The game filters narrow the games every statistic and medal is counted from.
Tags, Rarity and Trophy narrow the achievement statistics (unlocks, locked, completion, unlock rates, average global unlock and streaks) and the rarity and trophy medals, while tracked, played and completed games and the completions medal count the games alone.
A filter set in the dialog is the same filter as the one in the widget's bar, so it applies to the widget at once, whether or not the bar shows, and **Cancel** does not undo it, while the switch and checkboxes are saved with **Save** like the other options.
The bar filters the whole source before the widget's count applies.
Every widget's control bar sits above its content, except the time window picker and split menu, which sit below the chart or calendar.
In a narrow widget, the control bar items wrap onto further lines.
Each widget saves its own search, filter and sort choices, which stay in effect while their items are hidden from the bar.
The **Platform** dropdown lists every platform in your library, not only those the widget currently shows.
Pressing Enter in the search box applies the search and leaves the box.

## Pin collections

Achievement pins and game pins are separate named collections.
An item can be in several collections but appears once within each.
There is always a protected Default collection for achievements and one for games; Default can be renamed or cleared but not deleted.

Right-click one of your achievement rows or game rows and open **Pin to Showcase**:

- Select a collection to add or remove the item; a check mark shows membership.
- Select the pencil beside a collection to rename it; names must be non-empty and unique for that pin type regardless of case.
- Select the trash button to clear Default or, after confirmation, delete another collection.
- Select **New Collection...** to name a collection; the item is pinned into it immediately.

Friend-owned rows cannot be pinned, and Playnite's own game menu has no pin item, so pin games from the plugin's game rows.
The Achievements Grid, Game Grid, Mosaic, Pie Chart, Screenshot Slideshow, Profile and Overall Statistics widgets have a **Pin collection** option in their settings, just before the control bar items.
It offers **None** and the game collections, and on the Achievements Grid, an Achievements-mode Mosaic and the Screenshot Slideshow also the achievement collections, with each name followed by its kind when both kinds are listed.
A collection limits whatever the widget's source picks.
On the Achievements Grid and the Achievements-mode Mosaic with **Unlock next** off, an achievement collection shows its pins in pin order, locked ones included, and dragging reorders the collection.
On the Game Grid's and the Games-mode Mosaic's All games source, a game collection shows its games in pin order, and dragging reorders the collection.
Other sources show only their own entries that are in the collection, and a game collection on an achievement widget keeps the achievements of its games.
The first Showcase page's Achievements Grid and Game Grid show the Default achievement and game collections, and a widget whose collection is deleted falls back to Default.
On the Screenshot Slideshow, a game collection plays the captures of its games and an achievement collection the captures of its pinned achievements.
Pin changes save immediately and update every open Showcase and start page instance.
Each placement of a grid widget keeps its own columns, display settings and collection.
