The General tab holds plugin-wide behavior: language, the friends features switch, background and in-game refreshes, hotkeys, auto capstones, Playnite tag sync, and maintenance tools; every user passes through it at least once.
It has six pages: General, Sync & Updates, Hotkeys, Editor, Tag Sync, and Maintenance.

## General page

- **Display**, **Platforms**, **Theme Migration**: quick-link buttons; the third opens the Display tab's Theme Migration page.
- **Enable Friends Features**: turns friends support on or off; when off, the Friends tab, every friends-related setting, the Friends Overview, and the friend achievement menus are hidden (on).
- **Language**: the language requested for achievement text from platforms that support it, falling back to English where it is not available, and the culture used to format numbers, percentages and dates in plugin views, following the Windows regional format when it is a variant of the same language (English; 28 languages).
- **Links**: buttons for the GitHub repository, this wiki, the Playnite Discord, and Ko-fi.

## Sync & Updates page

- **Enable Background Periodic Refreshes**: refreshes your library in the background on a schedule (on).
- **Hours Between Refreshes**: the interval between those refreshes (6).
- **Enable Background Friends Refreshes (Recent)**: runs a Recent friends refresh on its own schedule, with its own **Hours Between Refreshes** on the same row (off; 24 hours; shown only while friends features are on).
- **Monitor Achievements While a Game Is Running**: watches the running game for unlocks so they show up while you play; in-game notifications and captures depend on it (on).
- **Fallback Interval (seconds)**: how often a lightweight scoped refresh runs for platforms without a faster local detection path (15).
- **Also Refresh Friends Who Own the Running Game**: lets in-game monitoring refresh friend data too (off; shown only while friends features are on).
- **Friend Refresh Every N Polls**: runs that friend pass on every Nth interval (4).
- **Friends per Refresh (0 = all)**: caps how many friends each pass touches (10).
- **Default Overview Refresh Mode**: the mode the Overview's refresh button starts on: Recent, Full, Installed, Favorites, or Missing Refresh (Installed Refresh). See [Refreshing](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing).
- **Recent Games to Refresh**: how many recently played games a Recent Refresh targets (10).

The **Filter presets** group excludes games automatically by your saved Playnite filters.
Each setting opens a multi-select list of your saved filters in Playnite's order; filters that only sort or group, with no conditions, are greyed out.

- **Exclude from Refreshes**: games matching any selected filter are excluded from refreshes; refreshing a game you selected still works, as with a manual exclusion (none).
- **Exclude from Summaries**: games matching any selected filter are excluded from summaries (none).

Anything a saved filter can match works, such as tags, categories, completion status, platform or source; to require several conditions together, save them as one filter in Playnite.
For example, a saved filter for the completion statuses No Status and Unavailable keeps those games out once selected here.
A game is excluded while it matches a selected filter and included again once it stops matching, and games are checked again when they change, when a saved filter is edited or deleted, when the selection changes, at startup, and before a newly added game's first refresh.
Including or excluding a game yourself, from the game menu, an Overview row menu or [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#game-exclusion), keeps your choice while the filters still match it, and the filters take over again once it stops matching; a game you excluded by hand is never included by a filter.

An **Advanced** expander holds the less common refresh options.

- **Include Hidden Games in Bulk Refreshes**: includes games hidden in Playnite in bulk refreshes; single-game and other targeted refreshes always include them (on).
- **Include Hidden Games in Summaries**: includes games hidden in Playnite in the Overview window, showcase widgets and theme totals; their own achievement views work either way (on).
- **Include unplayed games**: includes games with no playtime in refreshes (on).
- **Enable parallel platform refresh**: refreshes platforms in parallel; when off they run one after another in a fixed order (on).

## Hotkeys page

- **Enable achievement hotkeys**: master switch for every shortcut on this page (on).
- **Enable global hotkeys**: lets shortcuts work while Playnite is not focused (off). A shortcut is registered system-wide only when both this and the master switch are on, and plain letters or digits never work globally; use function keys or modifier combinations for those.

Each shortcut row has its own enable checkbox (on), a key box, and **Reset**.
Game-specific shortcuts act on the running game first, then the selected game.

- **View Achievements** (`Ctrl+Alt+V`).
- **Manage Achievements** (`Ctrl+Alt+M`).
- **Achievements Overview** (`Ctrl+Alt+O`).
- **Open Plugin Settings** (`Ctrl+Alt+P`).
- **Workshop**: opens the Workshop tab of these settings in its own window, or switches an open settings window to that tab; a second press brings that window to the front, or closes it when it is already in front; it works only while Playnite is focused, even with global hotkeys on (`Ctrl+Alt+W`).
- **Group achievements by category**: flips category mode in the active window's achievement grid when that grid has a category toggle (`C`).
- **Retrigger notification**: re-fires the full notification flow, including the screenshot and the clip when those are enabled, for the running game's most recently earned achievement, and saves the captures to that game's capture folder (`Ctrl+Alt+T`). It ignores the notification and capture delays, and it does nothing while no game is running unless the option below is on.
- **Write retriggers to a test folder**: sends retriggered captures to a shared `Test` folder that the captures gallery never shows, and lets the retrigger shortcut fire for your most recent unlock across the whole library while no game is running (off).

## Editor page

The **Auto Capstone** card controls automatic capstones and the text authored auto capstones get (see [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)).

- **Automatically Generate Auto Capstones**: after a game refreshes, gives it an auto capstone once if it has none yet; turning it on asks whether to also process games already in your library, and turning it off keeps existing capstones (off).

The templates sit under **Game**, for capstones that stand for the whole game, and **Category**, for capstones that stand for one category.
In a template, `{0}` is the game's name and `{1}` is the category's name.
Each template has **Reset to default**, a template that does not format shows an error and is not saved, and a template left at its default follows Playnite's language.

- **Game** > **Name**: the title of a whole-game auto capstone (`{0}`).
- **Game** > **Description**: the description of a whole-game auto capstone (`Obtain every base game achievement.`).
- **Category** > **Name**: the title of a category auto capstone (`{0}: {1}`).
- **Category** > **Description**: the description of a category auto capstone (`Obtain every achievement in {1}.`).
- **Apply**: after a confirmation, updates every existing auto capstone whose title or description is still default text to the current templates; text you edited is kept.

## Tag Sync page

- **Enable Tag Sync**: tags games in Playnite by achievement status; every other row on the page is hidden until this is on (off).
- **Set Completion Status for Completed Games**: gives games you have completed the chosen Playnite completion status and restores the status they had before once they are no longer completed or this option is turned off (off). A completion status combo appears beside it while it is checked; Default uses the status named Completed.
- **Apply & Sync**: saves tag changes and runs a sync now.
- **Remove All Tags**: removes the plugin's tags from your games and restores the completion statuses it set.

An **Advanced** expander holds the **Tag Configuration** table, where each of the eight tags can be enabled and renamed.
See [Tag Sync](https://github.com/justin-delano/PlayniteAchievements/wiki/Tag-Sync) for the tag list and how default names follow Playnite's language.

## Maintenance page

The **Cached Achievement Data** card has two **Clear** buttons.

- **Clear cached achievement data**: deletes cached achievement data so the next refresh rebuilds it; icon files are untouched.
- **Remove discovered unowned friend games**: deletes unowned friend games and their cached images; owned and shared friend data is kept.

The **Achievement Icon Cache** card has two **Clear** buttons.

- **Clear every cached icon file**: missing icons download again on the next refresh.
- **Clear only separate locked icons**: the next refresh restores them.

The **Compress Cached Images** card downscales oversized cached images in place to reclaim disk space.

- **Maximum image size**: the cap the next Compress button applies, 64, 128, 256, or 512 px (128; not saved between visits).
- **Achievement icons**, **Category default art**, **Friend avatars and unowned game images**, **Custom icons**: each **Compress** button first scans its group and shows how many files exceed the cap, their size on disk, and the estimated size afterwards; nothing is written until you confirm, and both steps can be cancelled.
- Files at or below the cap, animated images, formats the plugin cannot write back, and files that would not shrink are skipped.
- Compression is one-way; clearing the icon cache and refreshing restores the original achievement icons, category art, and friend images.
- Custom icons have no source to download again, so compress them only if you can re-select the originals yourself.

The **Utilities** card has three buttons.

- **Reset Landing Page**: shows the first-time setup landing page again the next time the Overview opens.
- **Export CSV**: exports the database tables to CSV for debugging.
- **Open Folder**: opens the extension data folder, which holds the logs and cache.

See also [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display), [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications), and [Troubleshooting](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting).
