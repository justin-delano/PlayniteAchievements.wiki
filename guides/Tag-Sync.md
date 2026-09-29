This page explains Tag Sync, which keeps Playnite tags in step with achievement state, for anyone who filters their library by tags.

## Tags

- Has Achievements
- In Progress
- Completed
- No Achievements
- Customized
- Not Customized
- Excluded
- Excluded from Summaries

Each tag can be turned on or off and renamed.
Default names take the form `[PA] Name` and follow Playnite's display language until you rename them.
A tag you turn off is removed from your games and deleted from Playnite's tag list on the next sync; turning it back on recreates it.
Customized and Not Customized come from per-game custom data.
Excluded and Excluded from Summaries follow the Game Exclusion dropdown on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab and the game menu's Maintenance submenu.
Hidden Playnite games are not tagged as excluded.

## Setup

1. Open the Tag Sync page on the General tab (see [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General)).
2. Turn on **Enable Tag Sync**; the rest of the page appears.
3. Open the **Advanced** expander to enable, disable or rename individual tags.
4. Turn on **Set Completion Status for Completed Games** to also give completed games a Playnite completion status; a **Completion Status** picker appears under it, and leaving it on **Default** uses the status named `Completed`.
5. Click **Apply & Sync** after changing tag names or tag rows.

## What updates on its own

- Turning Tag Sync on runs a full sync, and turning it off removes the plugin's tags.
- Game refreshes keep tags current.
- Newly added games are tagged once Playnite's library update, including its metadata download, finishes; games added with **Add Game** are picked up on the next library update or when refreshed.
- Per-game changes such as exclusions and capstones update tags.
- Changing the completion-status option re-syncs completed games, including ones that were already complete.

## Buttons

- **Apply & Sync** saves pending tag name edits, re-tags the library and cleans up old tag names.
- **Remove All Tags** removes the plugin's tags from all games now; it does not disable Tag Sync, so later refreshes add them back.

## Good to know

- Tags reflect only the achievement data the plugin already has.
- Completion status does not depend on the Completed tag, and it is only ever set, never cleared.
