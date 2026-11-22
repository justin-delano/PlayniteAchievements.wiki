The General tab holds plugin-wide behavior: language, the friends features switch, background and in-game refreshes, hotkeys, Playnite tag and feature sync, and maintenance tools; every user passes through it at least once.
It has five pages: General, Sync & Updates, Hotkeys, Playnite Library, and Maintenance.
Auto capstones are set on the [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata) tab.

## General page

- **Display**, **Platforms**, **Theme Migration**: quick-link buttons; the third opens the Display tab's Theme Migration page.
- **Achievement styles**: Rarity, Trophy and Points dragged into the order the plugin prefers them wherever a game or achievement has more than one; Trophy and Points can be turned off, and Rarity is always on (Rarity first, Trophy and Points off). Progress bars show the first ones each game has data for, up to Display's **Progress bar details per game**, with Points showing the earned points of the game's platform, and badges before achievement names and descriptions show the first one each achievement has. A finished game's badge is the platinum trophy when Trophy comes first and the game's capstone is its platinum, the mythic star when Points comes first and every point is earned, and the completed badge otherwise; the Completions pie sorts finished games the same way.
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
- **Achievement Editor**: opens the [Achievement Editor window](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor#achievement-editor-window), brings it to the front, or closes it when it is already in front; it works only while Playnite is focused, even with global hotkeys on (`Ctrl+Alt+E`).
- **Group achievements by category**: flips category mode in the active window's achievement grid when that grid has a category toggle (`C`).
- **Retrigger notification**: re-fires the full notification flow, including the screenshot and the clip when those are enabled, for the running game's most recently earned achievement, and saves the captures to that game's capture folder (`Ctrl+Alt+T`). It ignores the notification and capture delays and the capture rarity thresholds, and it does nothing while no game is running unless the option below is on.
- **Write retriggers to a test folder**: sends retriggered captures to a shared `Test` folder that the captures gallery never shows, and lets the retrigger shortcut fire for your most recent unlock across the whole library while no game is running (off).

## Playnite Library page

The page has three independent sections: Tag Sync, Feature Sync, and Completion Status.

- **Enable Tag Sync**: tags games in Playnite by achievement status; the rest of the Tag Sync section is hidden until this is on (off).
- **Apply & Sync**: saves pending tag and feature name edits and re-syncs tags, features and completion status now.
- **Remove All Tags**: removes the plugin's tags from your games and deletes them; features and completion statuses are left alone.
- **Enable Feature Sync**: marks games with Playnite features by the kind of achievements they have; the rest of the Feature Sync section is hidden until this is on (off).
- **Apply & Sync**: the same action as the Tag Sync section's button.
- **Remove All Features**: removes the plugin's features from your games and deletes them; tags and completion statuses are left alone.
- **Set Completion Status for Completed Games**: gives games you have completed the chosen Playnite completion status and restores the status they had before once they are no longer completed or this option is turned off; it does not need tag sync or feature sync (off).
- **Completion Status**: the status to apply, shown beneath the option while it is on; Default uses the status named Completed (Default).

Below the Tag Sync buttons, the **Status** grid and the **Customization** grid list every tag with a box to turn it on and a box to rename it; the Status grid's Achievements row holds Platform Achievements, Custom Achievements and No Achievements, its Tracking row holds Manual Tracking and Linked File, the Customization grid's columns are Platform, Metadata, Custom and No, and both grids scroll sideways when the window is narrow.
The status tags start on and the customization tags start off.
Below the Feature Sync buttons, a **Status** grid has one row, Achievements, with the Platform Achievements, Custom Achievements, Manual Tracking and Linked File features, each with a box to turn it on and a box to rename it; all four start on.
See [Tag Sync](https://github.com/justin-delano/PlayniteAchievements/wiki/Tag-Sync) for what each tag and feature means and how default names follow Playnite's language.

## Maintenance page

The page has four sections: Achievement Data, Achievement Icon Cache, Compress Cached Images, and Utilities.
Every **Clear** button asks for confirmation first.

The **Achievement Data** section clears data for every game; to clear one game, use its Maintenance menu.
The first four rows run the clears of a game's Maintenance menu on every game at once; what each removes is described on the [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#status-and-actions) tab page.

- **Clear Platform Data**: removes every game's achievements, unlocks and metadata until the next refresh downloads them again, keeping your changes.
- **Clear Metadata**: removes every value taken from metadata sources and refreshes the games that had any, so their sources are searched again.
- **Clear Custom Data**: removes your changes to every game.
- **Clear All Data**: removes platform data and custom data for every game.
- **Clear Unowned Friend Games**: removes discovered unowned friend games and their cached images; owned and shared friend data is kept.

The **Achievement Icon Cache** section holds the icon cache folder and two clear rows; missing icons download again on the next refresh.

- **Icon cache folder**: where cached icons are kept; **...** moves every icon into an empty folder you pick and **Reset** moves them back (icon_cache in the plugin data folder).
  A move on the same drive is a single rename; to another drive it goes file by file under a progress bar, refreshes wait until it finishes, and a move that stops part way finishes the next time Playnite starts.
  If the folder is missing at startup, for example an unplugged drive, a notification says so and no icons are saved until it is back and Playnite restarts.
- **Clear All Icons**: deletes every cached icon file.
- **Clear Locked Icons**: deletes only the separate locked icons, which the next refresh restores.

The **Compress Cached Images** section downscales oversized cached images in place to reclaim disk space.

- **Maximum Image Size**: the cap the next **Compress** button applies, 64, 128, 256, or 512 px (128; not saved between visits).
- **Achievement Icons**: compresses cached achievement icons, normally the largest group.
- **Category Art**: compresses the default category art that platforms supply.
- **Friend Images**: compresses friend avatars and unowned game images.
- **Your Own Images**: compresses the icons and category images you set yourself; a refresh cannot restore these, so compress them only if you can re-select the originals.

Each **Compress** button first scans its group and shows how many files exceed the cap, their size on disk, and the estimated size afterwards; nothing is written until you confirm, and both steps can be cancelled.
Files at or below the cap, animated images, formats the plugin cannot write back, and files that would not shrink are skipped.
Compression cannot be undone; clearing the icon cache and refreshing restores the original achievement icons, category art, and friend images.

The **Utilities** section has three rows.

- **Show First-Time Setup Again**: **Reset Landing Page** shows the first-time setup landing page the next time the Overview opens.
- **Export Database**: **Export CSV** exports the database tables to CSV for debugging.
- **Open Data Folder**: **Open Folder** opens the extension data folder, which holds the logs and cache.

See also [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display), [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications), and [Troubleshooting](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting).
