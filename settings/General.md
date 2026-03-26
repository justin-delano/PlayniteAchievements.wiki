## What This Tab Does

The General tab controls the global behavior of the plugin: language, refresh behavior, rarity buckets, notifications, tag sync, and maintenance tools.

## Options

- **Achievement Language**: Sets the language requested from providers that support localized achievement text. Providers fall back when that language is not available.
- **Enable Background Periodic Updates**: Lets the plugin refresh in the background on a schedule.
- **Hours Between Updates**: Sets the interval used by background periodic updates.
- **Auto-exclude hidden games and clear cached data**: Mirrors Playnite hide/unhide actions into achievement tracking. Hiding clears cached data and excludes the game from refreshes.
- **Recent Refresh count**: Controls how many games the Recent refresh mode targets.
- **Include unplayed games**: Lets refresh targeting include games with 0 playtime. Turn it off if you want full refreshes, recent targeting, and playtime-filtered scopes such as Installed and Missing to skip games you have not launched yet.
- **Enable parallel platform refresh**: Runs provider refreshes in parallel instead of a fixed sequential order.
- **Ultra Rare / Rare / Uncommon thresholds**: Defines the global percentage cutoffs used for rarity buckets and badges.
- **Enable Plugin Notifications**: Master switch for plugin toasts.
- **Show Toast for Periodic Updates**: Shows a completion toast for background updates.
- **Show Toast for Refresh Completion/Failure**: Shows a toast when refresh or rebuild work finishes or fails.
- **Enable Tag Sync**: Turns on Playnite tag integration for achievement state.
- **Tag Configuration**: Lets you enable and rename the built-in tags for Has Achievements, In Progress, Completed, No Achievements, Excluded, and Excluded from Summaries.
- **Set Playnite completion status**: Lets tag sync also drive Playnite's completion status for completed games.
- **Apply and Sync**: Saves tag changes and runs a full tag sync immediately.
- **Remove All Tags**: Removes the plugin's tags from games.
- **Clear Cache**: Deletes cached achievement data so the next refresh rebuilds it from providers.
- **Clear Image Cache**: Clears in-memory icon cache without wiping stored achievement data.
- **Reset Landing Page**: Shows the first-time setup page again the next time you open the sidebar.
- **Export CSV**: Exports database tables for debugging.
- **Open Folder**: Opens the extension data folder so you can get logs and cache files quickly.

## Common Setup Flow

1. Pick your achievement language first.
2. Decide whether you want background updates, recent refresh targeting, unplayed-game inclusion, and parallel provider refresh.
3. Leave notifications on while you are getting set up.
4. Enable tag sync only after you are happy with the tag names you want in Playnite.

## Related Docs

- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Tag Sync guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Tag-Sync)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Cache clearing removes cached achievement data and icons. It does not replace provider setup or your normal settings workflow.
- Tag sync works better after you already have refresh data in cache.
- Changing refresh defaults here affects the baseline behavior that Custom Refresh can override per run.






