## What this tab does

The General tab controls plugin-wide behavior: language, friends features, refresh defaults, notifications, hotkeys, tag sync, and maintenance utilities.
It uses a page list on the left with six pages: General, Sync & Updates, Notifications, Hotkeys, Tag Sync, and Maintenance.

## General page

- **Quick links**: Buttons that jump straight to the Display tab, the Platforms tab, and the Theme Migration page.
- **Enable Friends Features**: Turns friends support on or off. When off, it hides all friends-related settings, the Friends Overview, and the friend achievement menus.
- **Language**: Sets the language requested from providers that support localized achievement text. Providers fall back when that language is not available. This language also controls how the plugin formats numbers and percentages, such as thousands separators in count, points, and score columns and percent values in score cards (German shows `1.234` and `12,3 %`, English shows `1,234` and `12.3%`). If the language value is unset or unknown, formatting falls back to the OS regional format. Changing the language applies to newly opened plugin windows and views immediately; already-open long-lived views update when they rebuild.

## Sync & Updates page

- **Enable Background Periodic Refreshes**: Lets the plugin refresh in the background on a schedule.
- **Hours Between Refreshes**: Sets the interval used by background periodic refreshes.
- **Enable Background Friends Refreshes (Recent)**: Runs a Recent friends refresh in the background on its own schedule. This is off by default, with its own **Hours Between Refreshes** interval (default 24) on the same row.
- **Poll Achievements While a Game Is Running**: Refreshes the running game on a timer so unlocks show up while you play. This is on by default for fresh installs.
- **Poll Interval (seconds)**: Sets how often in-game polling runs.
- **Also Refresh Friends Who Own the Running Game**: Lets in-game polling refresh friend data too. This is off by default.
- **Friend Refresh Every N Polls**: Runs the friend portion only on every Nth poll.
- **Friends per Refresh (0 = all)**: Caps how many friends each friend-refresh pass touches.
- **Default Overview Refresh Mode**: Sets which refresh mode the Overview's refresh button uses (Recent Refresh, Full Refresh, Installed Refresh, Favorites Refresh, or Missing Refresh).
- **Recent Games to Refresh**: Controls how many games the Recent Refresh mode targets.

An **Advanced** expander holds the less common refresh options:

- **Include Hidden Games in Bulk Refreshes**: Controls whether bulk refreshes include games marked hidden in Playnite. Explicit user-targeted refreshes still include hidden games.
- **Include unplayed games**: Lets refresh targeting include games with `0` playtime. Turn it off if you want playtime-filtered scopes to skip games you have not launched yet.
- **Enable parallel platform refresh**: Runs providers in parallel. Turn it off if you want deterministic sequential refresh order.

## Notifications page

- **Enable Notifications**: Master switch for plugin notifications.
- **Show notification for periodic refreshes**: Shows a completion notification for background refreshes.
- **Show notification for refresh completion/failure**: Shows a notification when refresh work finishes or fails.
- **Show Achievement Unlock Notifications**: Shows a notification when you unlock an achievement.
- **Show Friend Unlock Notifications**: Shows a notification when a tracked friend unlocks an achievement. This is on by default for fresh installs.
- **Notification preview**: A live mockup of the notification, with buttons that fire example notifications for each rarity tier, a completion, and a friend unlock.
- **Notification Duration (seconds)** / **Concurrent Notifications** / **Notification Position**: Control how long notifications stay up, how many show at once, and which screen corner they use.
- **Appearance checkboxes**: Choose which parts the notification shows: header, achievement name, description, game name, category, rarity badge, rarity percent, rarity glow, and rarity-colored name.
- **Save a Screenshot When You Unlock an Achievement**: Captures a screenshot on unlock and saves it to the chosen folder. Variant checkboxes (**Clean**, **With notification visible**, **Framed**) pick which images each unlock produces.
- **Filename suffixes**: One textbox per variant sets the suffix appended to that variant's filename (defaults: `clean`, `notification`, `framed`). Screenshots are saved as `<folder>\Game\NNN_AchievementName_<suffix>.png`. A blank suffix means no suffix at all; invalid filename characters are replaced with underscores. If suffixes make two files share a name, the later one gets ` (2)`, ` (3)`, and so on.
- **Screenshot folder**: Where unlock screenshots are saved.

An **Unlock recordings** group saves a short video clip of each unlock. It requires a user-supplied `ffmpeg.exe`; the plugin never downloads one.

- **Save a Video Clip When You Unlock an Achievement**: Master switch for unlock recordings.
- **ffmpeg path** / **Test**: Points at your ffmpeg build. Test validates the build, probes which encoders and capture filters it supports, and runs 1-second capture smoke tests.
- **Recording folder**: Where clips are saved. Leave blank to save recordings to the screenshot folder.
- **Seconds Recorded Before the Unlock** / **Frame Rate (FPS)** / **Resolution** / **Encoder**: Control how much lead-in each clip keeps and its frame rate, resolution, and H.264 encoder. The encoder's **Automatic** option picks from the encoders your ffmpeg build supports.
- **Capture Method**: Picks the ffmpeg screen-capture backend. **Automatic** prefers DirectX (ddagrab) when your ffmpeg build supports it (ffmpeg 5.0 or newer) and falls back to GDI (gdigrab) otherwise; ddagrab is preferred because gdigrab's per-frame GDI capture makes the visible mouse cursor flicker on screen for the whole capture session. If an Automatic-resolved ddagrab capture dies at runtime (for example under Remote Desktop or on some hybrid-GPU laptops), the session restarts on gdigrab. Explicit **GDI (gdigrab)** and **DirectX (ddagrab)** selections are always used exactly as chosen.
- **Record sound**: Records everything your PC is playing, not just the game (music and voice chat included).

## Hotkeys page

- **Enable achievement hotkeys**: Master switch for the plugin's keyboard shortcuts.
- **Enable global hotkeys**: Lets the shortcuts work even when Playnite is not focused.
- **Shortcut rows**: Bind and reset shortcuts for View Achievements, Manage Achievements, the Achievements Overview, and opening the plugin settings (default `Ctrl+Alt+P`).
- **Category grouping shortcut**: Flips category mode on and off (default `C`). It fires window-wide while the active window shows an achievement grid whose category toggle is available.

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
- **Clear All Icon Cache**: Deletes all cached achievement icons without wiping the achievement database. Icons are always cached at their original resolution and re-download on the next refresh.
- **Clear Locked Icon Cache**: Clears cached provider-supplied locked icons and their references.
- **Reset Landing Page**: Shows the first-time setup page again the next time you open the Overview.
- **Export CSV**: Exports database tables for debugging.
- **Open Folder**: Opens the extension data folder so you can get logs and cache files quickly.

## Common setup flow

1. Pick your achievement language first on the General page.
2. On Sync & Updates, decide whether you want background updates, in-game polling, recent refresh targeting, and the advanced refresh options.
3. Leave notifications on while you are getting set up.
4. Enable tag sync only after you are happy with the tag names you want in Playnite.
5. Use the Maintenance page only when you are fixing stale data, stale icons, or gathering files for troubleshooting.

## Related docs

- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Tag Sync guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Tag-Sync)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Cache clearing removes cached achievement data. It does not replace provider setup or your normal settings workflow.
- Icon-cache clears do not wipe the achievement database. They only force icon files to rebuild on the next refresh.
- Tag sync works better after you already have refresh data in cache.
- Changing refresh defaults here affects the baseline behavior. Custom Refresh only overrides the refresh options it exposes per run.
- Hidden-game handling here only affects bulk targeting. It does not change per-game exclusion state or tag sync state.
- The Language setting defaults to English, so number and percent formatting defaults to en-US even on a non-English OS until you pick your language.
