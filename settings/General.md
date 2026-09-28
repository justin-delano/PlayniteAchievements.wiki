## What this tab does

The General tab controls plugin-wide behavior: language, friends features, refresh defaults, hotkeys, tag sync, and maintenance utilities.
It uses a page list on the left with five pages: General, Sync & Updates, Hotkeys, Tag Sync, and Maintenance.
Notification, screenshot, and recording settings moved to their own [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications) tab.

## General page

- **Quick links**: Buttons that jump straight to the Display tab, the Platforms tab, and the Theme Migration page.
- **Enable Friends Features**: Turns friends support on or off. When off, it hides all friends-related settings, the Friends Overview, and the friend achievement menus.
- **Language**: Sets the language requested from providers that support localized achievement text. Providers fall back when that language is not available. This language also controls how the plugin formats numbers and percentages, such as thousands separators in count, points, and score columns and percent values in score cards (German shows `1.234` and `12,3 %`, English shows `1,234` and `12.3%`). If the language value is unset or unknown, formatting falls back to the OS regional format. Changing the language applies to newly opened plugin windows and views immediately; already-open long-lived views update when they rebuild.
- **Links**: The bottom of the page has buttons for the plugin's GitHub repository and wiki, the Playnite Discord (the plugin's channels are `#extensions-forum` > PlayniteAchievements and `#extensions-devel` > PlayniteAchievements Dev), and Ko-fi.

## Sync & Updates page

- **Enable Background Periodic Refreshes**: Lets the plugin refresh in the background on a schedule.
- **Hours Between Refreshes**: Sets the interval used by background periodic refreshes.
- **Enable Background Friends Refreshes (Recent)**: Runs a Recent friends refresh in the background on its own schedule. This is off by default, with its own **Hours Between Refreshes** interval (default 24) on the same row.
- **Poll Achievements While a Game Is Running**: Refreshes the running game on a timer so unlocks show up while you play. This is on by default for fresh installs, and runs whether or not you have finished first-time setup — it is the only path by which an unlock is noticed during play, so gating it would leave in-game notifications and unlock clips silently dead.
- **Poll Interval (seconds)**: Sets how often in-game polling runs. Providers that can watch a local file — Steam, RetroAchievements with emulator logging, and the emulator providers — detect unlocks within a second regardless, and use this interval for their remote backstop instead. GOG watches Galaxy's local database, which Galaxy writes roughly half a minute after an unlock, and Epic polls its own live feed every five seconds; both are also independent of this interval.
- **Also Refresh Friends Who Own the Running Game**: Lets in-game polling refresh friend data too. This is off by default.
- **Friend Refresh Every N Polls**: Runs the friend portion only on every Nth poll.
- **Friends per Refresh (0 = all)**: Caps how many friends each friend-refresh pass touches.
- **Automatically Generate Auto Capstones**: Gives each game a capstone once, after it refreshes, if it has none yet. This is off by default. A game with an unmarked platinum trophy gets that platinum nominated, and any other game gets an authored auto capstone standing for its base-game achievements. A game is handled only once, so a generated capstone you delete stays gone. Turning the setting on asks whether to also add auto capstones to games already in your library; Yes runs a cancelable pass over the library, and its results are kept even if you then cancel the settings window. Turning it off stops new ones and keeps existing capstones. See [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones) for the full rules.
- **Default Overview Refresh Mode**: Sets which refresh mode the Overview's refresh button uses (Recent Refresh, Full Refresh, Installed Refresh, Favorites Refresh, or Missing Refresh).
- **Recent Games to Refresh**: Controls how many games the Recent Refresh mode targets.

An **Advanced** expander holds the less common refresh options:

- **Include Hidden Games in Bulk Refreshes**: Controls whether bulk refreshes include games marked hidden in Playnite. Explicit user-targeted refreshes still include hidden games.
- **Include unplayed games**: Lets refresh targeting include games with `0` playtime. Turn it off if you want playtime-filtered scopes to skip games you have not launched yet.
- **Enable parallel platform refresh**: Runs providers in parallel. Turn it off if you want deterministic sequential refresh order.

## Hotkeys page

- **Enable achievement hotkeys**: Master switch for the plugin's keyboard shortcuts.
- **Enable global hotkeys**: Lets the shortcuts work even when Playnite is not focused.
- **Per-hotkey checkboxes**: Every shortcut row now has its own enable/disable checkbox, so each hotkey is individually toggleable in addition to the two master switches above. A hotkey whose checkbox is unchecked is neither registered globally nor handled in-app.
- **Shortcut rows**: Bind and reset shortcuts for View Achievements, Manage Achievements, the Achievements Overview, and opening the plugin settings (default `Ctrl+Alt+P`).
- **Category grouping shortcut**: Flips category mode on and off (default `C`). It fires window-wide while the active window shows an achievement grid whose category toggle is available.
- **Retrigger notification**: Re-fires the full notification flow for the running game's most recently earned achievement (default `Ctrl+Alt+T`). It shows the on-screen notification, captures the screenshot, and records the clip when recording is enabled and a capture session is active (that is, when a game is actually running). Its screenshot and clip go to that game's normal capture folder, so a retrigger produces a real, keepable capture that appears alongside the game's other captures, and the notification composited into a retriggered clip is placed at the moment of the retrigger. The Notifications tab's **Notification delay (seconds)** and **Capture delay (seconds)** are never applied to a retrigger. When no game is running the shortcut does nothing at all, unless **Write retriggers to a test folder** below is on. It is individually toggleable and registered globally, so it works while a game is focused. This row was previously called **Fire last-earned notification**, and its captures always went to a separate `Test` subfolder.
- **Write retriggers to a test folder**: Sits directly under the retrigger row and is off by default. When on, retriggered captures are written to a shared `Test` subfolder of the capture root instead of the game's own folder, and the capture gallery and Captures column never show them beside a game's captures, which is the mode to use for throwaway testing. Turning it on also lets the retrigger shortcut work while no game is running, in which case it fires for the library-wide most-recently-earned achievement across all games, matching the Overview "recent achievements" ordering.

## Tag Sync page

- **Enable Tag Sync**: Turns on Playnite tag integration for achievement state.
- **Set Completion Status for Completed Games**: Lets tag sync also drive Playnite's completion status for completed games.
- **Completion Status**: Picks which of your Playnite completion statuses completed games get. It appears only while the checkbox above is on. **Default** uses the status named `Completed`. Changing the selection re-syncs completion statuses right away.
- **Apply & Sync**: Saves tag changes and runs a tag sync immediately.
- **Remove All Tags**: Removes the plugin's tags from games.

An **Advanced** expander holds the per-tag configuration grid, where you enable and rename the built-in tags for Has Achievements, In Progress, Completed, No Achievements, Customized, Not Customized, Excluded, and Excluded from Summaries.

Default tag names follow Playnite's display language. On each launch, any tag name that still matches a shipped default (in any language the plugin ships) is updated to the current language's default, and the matching tags in your library are renamed in place; games keep their tags, only the visible name changes. Names you customized here are never touched; a name counts as customized when it does not match any shipped language's default for that tag type, so any edit (even removing the `[PA] ` prefix or adding a character) makes it stick.

## Maintenance page

- **Clear Cache**: Deletes cached achievement data so the next refresh rebuilds it from providers.
- **Clear unowned friend data**: Deletes cached friend data for games you do not own.
- **Clear All Icon Cache**: Deletes all cached achievement icons without wiping the achievement database. Icons are always cached at their original resolution and re-download on the next refresh, so this is also how you restore full-resolution icons after compressing them.
- **Clear Locked Icon Cache**: Clears cached provider-supplied locked icons and their references.
- **Reset Landing Page**: Shows the first-time setup page again the next time you open the Overview.
- **Export CSV**: Exports database tables for debugging.
- **Open Folder**: Opens the extension data folder so you can get logs and cache files quickly.

### Compress Cached Images

Achievement icons and other cached imagery are stored at whatever resolution the provider served, which on a large library can exceed a gigabyte.
This card downscales the oversized ones in place to reclaim disk space.

- **Maximum image size**: Sets the cap used by whichever button you press next: 64, 128, 256, or 512 px, defaulting to 128 px. The choice is not saved between visits to the settings page.
- **Achievement icons**: Compresses cached achievement icons. This is normally by far the largest group.
- **Category default art**: Compresses provider-supplied default images for achievement categories.
- **Friend avatars and unowned game images**: Compresses friend avatars and images for games you do not own. These are usually already small, so most files are skipped.
- **Custom icons**: Compresses your own icon and category images. Unlike the other groups, these cannot be restored by refreshing, because there is no source to download them from again.

Pressing a button first scans that group and shows how many files exceed the cap, their current size on disk, and the estimated size afterwards.
Nothing is written until that dialog is confirmed, and both the scan and the compression can be cancelled.

Files at or below the selected size are left completely untouched, as are animated images (GIF and animated WebP) and any format the plugin cannot write back without changing its extension.
A file is also left alone when re-encoding it would not actually make it smaller.

Compression keeps each file's existing name and format, so achievement icons keep working and a later refresh does not re-download the originals — the space stays reclaimed.

## Common setup flow

1. Pick your achievement language first on the General page.
2. On Sync & Updates, decide whether you want background updates, in-game polling, recent refresh targeting, and the advanced refresh options.
3. Leave notifications on while you are getting set up.
4. Enable tag sync only after you are happy with the tag names you want in Playnite.
5. Use the Maintenance page only when you are fixing stale data, stale icons, reclaiming disk space, or gathering files for troubleshooting.

## Related docs

- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Notifications settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Tag Sync guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Tag-Sync)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Cache clearing removes cached achievement data. It does not replace provider setup or your normal settings workflow.
- Icon-cache clears do not wipe the achievement database. They only force icon files to rebuild on the next refresh.
- Compressing cached images is one-way. Restoring full-resolution images means clearing the icon cache and running a refresh, and custom icons must be re-selected by hand because nothing re-downloads them.
- Tag sync works better after you already have refresh data in cache.
- Changing refresh defaults here affects the baseline behavior. Custom Refresh only overrides the refresh options it exposes per run.
- Hidden-game handling here only affects bulk targeting. It does not change per-game exclusion state or tag sync state.
- The Language setting defaults to English, so number and percent formatting defaults to en-US even on a non-English OS until you pick your language.
