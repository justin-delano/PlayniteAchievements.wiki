This page explains Tag Sync, which keeps Playnite tags in step with achievement state and with what you have customized, for anyone who filters their library by tags.

## Status tags

| Row | Tags |
|---|---|
| Achievements | Has Achievements, No Achievements |
| Progress | In Progress, Completed |
| Excluded | Excluded, Excluded from Summaries |

Excluded and Excluded from Summaries follow the Game Exclusion dropdown on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab, the game menu's Maintenance submenu, and saved-filter exclusions set on the General tab's Sync & Updates page.
Hidden Playnite games are not tagged as excluded.
The status tags start turned on.

## Customization tags

Customization tags say where a game's data in each area comes from, and start turned off.
Each area has up to four tags, one per column of the grid:

- **Platform**: the game's own platform supplied it for at least one achievement.
- **Metadata**: a source chosen on the [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata) tab supplied it for at least one achievement.
- **Custom**: you changed it, with an override on a platform achievement or on a custom achievement of your own.
- **No**: no source and no edit gives the game any.

Platform, Metadata and Custom can all apply to one game; No applies only when none of them does.

| Row | Platform | Metadata | Custom | No |
|---|---|---|---|---|
| Customized | | | Customized | Not Customized |
| Icons | Platform Icons | Metadata Icons | Custom Icons | No Icons |
| Trophies | Platform Trophies | Metadata Trophies | Custom Trophies | No Trophies |
| Points | Platform Points | Metadata Points | Custom Points | No Points |
| Categories | Platform Categories | Metadata Categories | Custom Categories | No Categories |
| Tags | Platform Tags | Metadata Tags | Custom Tags | No Tags |
| Capstones | Platform Capstones | Metadata Capstones | Custom Capstones | No Capstones |
| Order | Platform Order | | Custom Order | |
| Goals | | | Custom Goals | No Goals |
| Notes | | | Custom Notes | No Notes |
| Notifications | | | Custom Notifications | |
| Source | | | Source Override | |
| Manual Tracking | | | Manual Tracking | |

- **Customized** covers any per-game custom data, including notification, sound and capture overrides.
- **Categories**: an achievement filed under Default counts as having no category, whoever filed it there, and a game whose achievements all share one category, such as a SteamHunters page with no groups, has no categories.
- **Capstones**: a PlayStation platinum is the platform's, a platinum's art borrowed for an auto capstone is metadata, and a capstone you chose or an auto capstone is custom.
- **Order**: Platform Order means you have not reordered the game's achievements.
- **Source Override**: you changed where the game's achievements come from, such as a platform override, an ID or slug you entered, or a metadata link you set.
- **Manual Tracking**: the game is tracked manually, has achievements you created, or uses a custom provider.

Platform and Metadata are recorded each time a game refreshes, so a game shows them only after its first refresh with these tags available; until then it gets only Custom and No.
A game made only of achievements you created has no platform or metadata data and needs no refresh.

## Setup

1. Open the Tag Sync page on the General tab (see [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General)).
2. Turn on **Enable Tag Sync**; the rest of the page appears.
3. In the **Status** and **Customization** grids, tick the tags you want and rename any of them.
4. Turn on **Set Completion Status for Completed Games** to also give completed games a Playnite completion status; a **Completion Status** picker appears under it, and leaving it on **Default** uses the status named `Completed`.
5. Click **Apply & Sync** after changing which tags are on or what they are called.

Default names take the form `[PA] Name` and follow Playnite's display language until you rename them.
A tag you turn off is removed from your games and deleted from Playnite's tag list on the next sync; turning it back on recreates it.

## What updates on its own

- Turning Tag Sync on runs a full sync, and turning it off removes the plugin's tags and restores the completion statuses it set; only the plugin's own tags are deleted, so a tag of yours that shares a name with one is kept.
- Game refreshes keep tags current.
- Newly added games are tagged once Playnite's library update, including its metadata download, finishes; games added with **Add Game** are picked up on the next library update or when refreshed.
- Per-game changes such as exclusions, capstones, overrides and notes update tags straight away.
- Changing the completion-status option re-syncs completed games, including ones that were already complete, and picking a different status moves the games the plugin set to it.

## Buttons

- **Apply & Sync** saves pending tag name edits, re-tags the library and cleans up old tag names.
- **Remove All Tags** removes the plugin's tags from all games now and restores the completion statuses it set; it does not disable Tag Sync, so later refreshes add them back.

## Good to know

- Tags reflect only the achievement data the plugin already has.
- Changing a choice on the Metadata tab moves a game's Metadata tags at its next refresh.
- Completion status does not depend on the Completed tag.
- The plugin remembers the completion status a game had before it set one, and restores it when the game is no longer completed or **Set Completion Status for Completed Games** is turned off.
- A completion status you change yourself in Playnite is left alone, and games excluded from refreshes keep whatever status they have.
