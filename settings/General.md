## What This Tab Does

The General tab controls plugin-wide behavior: language, refresh defaults, notifications, tag sync, and maintenance utilities.

## Options

- **Achievement Language**: Sets the language requested from providers that support localized achievement text. Providers fall back when that language is not available.
- **Enable Background Periodic Updates**: Lets the plugin refresh in the background on a schedule.
- **Hours Between Updates**: Sets the interval used by background periodic updates.
- **Include hidden games in bulk refreshes**: Controls whether bulk refreshes include games marked hidden in Playnite. Explicit user-targeted refreshes still include hidden games.
- **Recent Refresh count**: Controls how many games the Recent refresh mode targets.
- **Include unplayed games**: Lets refresh targeting include games with `0` playtime. Turn it off if you want playtime-filtered scopes to skip games you have not launched yet.
- **Enable parallel platform refresh**: Runs providers in parallel. Turn it off if you want deterministic sequential refresh order.
- **Ultra Rare / Rare / Uncommon thresholds**: Defines the global percentage cutoffs used for rarity buckets and badges.
- **Enable Plugin Notifications**: Master switch for plugin toasts.
- **Show Toast for Periodic Updates**: Shows a completion toast for background updates.
- **Show Toast for Refresh Completion/Failure**: Shows a toast when refresh or rebuild work finishes or fails.
- **Enable Tag Sync**: Turns on Playnite tag integration for achievement state.
- **Tag Configuration**: Lets you enable and rename the built-in tags for Has Achievements, In Progress, Completed, No Achievements, Excluded, and Excluded from Summaries.
- **Set Completion Status for Completed Games**: Lets tag sync also drive Playnite's completion status for completed games.
- **Apply and Sync**: Saves tag changes and runs a tag sync immediately.
- **Remove All Tags**: Removes the plugin's tags from games.
- **Clear Cache**: Deletes cached achievement data so the next refresh rebuilds it from providers.
- **Clear All Icon Cache**: Deletes all cached achievement icons without wiping the achievement database.
- **Clear Compressed Icon Cache**: Clears the optimized `128px` icon cache only.
- **Clear Full-Resolution Icon Cache**: Clears only the original-size icon cache used when full-resolution icon preservation is enabled.
- **Clear Locked Icon Cache**: Clears cached provider-supplied locked icons and their references.
- **Reset Landing Page**: Shows the first-time setup page again the next time you open the overview/sidebar.
- **Export CSV**: Exports database tables for debugging.
- **Open Folder**: Opens the extension data folder so you can get logs and cache files quickly.

## Common Setup Flow

1. Pick your achievement language first.
2. Decide whether you want background updates, recent refresh targeting, hidden-game inclusion for bulk refreshes, unplayed-game inclusion, and parallel provider refresh.
3. Leave notifications on while you are getting set up.
4. Enable tag sync only after you are happy with the tag names you want in Playnite.
5. Use the maintenance tools only when you are fixing stale data, stale icons, or gathering files for troubleshooting.

## Related Docs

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






