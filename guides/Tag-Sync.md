This page explains the Playnite Library settings page, which keeps Playnite tags, features and completion status in step with achievement state and with what you have customized, for anyone who filters their library.

## Status tags

| Row | Tags |
|---|---|
| Achievements | Platform Achievements, Custom Achievements, No Achievements |
| Tracking | Manual Tracking, Linked File |
| Progress | In Progress, Completed |
| Excluded | Excluded, Excluded from Summaries |

The Achievements row says what kind of achievements a game has, and a game can carry both of the first two.
The Tracking row says how a game's unlocks are recorded when the plugin does not read them from a platform.

- **Platform Achievements**: the game has achievements its platform supplied, linked definitions included.
- **Custom Achievements**: the game has achievements you created, an auto capstone aside.
- **No Achievements**: neither of the other two applies.
- **Manual Tracking**: the game's achievement list comes from linked definitions set in the Manage Achievements Editor (see [Custom Tracking](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Tracking)), so such a game gets Platform Achievements as well.
- **Linked File**: the game reads its unlocks from a [linked file](https://github.com/justin-delano/PlayniteAchievements/wiki/Linked-Files).

Excluded and Excluded from Summaries follow the Game Exclusion dropdown on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab, the game menu's Maintenance submenu, and saved-filter exclusions set on the General tab's Sync & Updates page.
Hidden Playnite games are not tagged as excluded.
An excluded game keeps Custom Achievements, Manual Tracking, Linked File and the Customization tags, which come from its custom data, but gets no other Achievements or Progress tag.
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
| Filters | | | Filtered Achievements | No Filtered Achievements |
| Notifications | | | Custom Notifications | |
| Source | | | Source Override | |

- **Customized** covers any per-game custom data, including notification, sound and capture overrides.
- **Categories**: an achievement filed under Default counts as having no category, whoever filed it there, and a game whose achievements all share one category, such as a SteamHunters page with no groups, has no categories.
- **Capstones**: a PlayStation platinum is the platform's, a platinum's art borrowed for an auto capstone is metadata, and a capstone you chose or an auto capstone is custom.
- **Order**: Platform Order means you have not reordered the game's achievements.
- **Filtered Achievements**: at least one of the game's achievements is set to **Filter** or **Filter from Summaries**.
- **Source Override**: you changed where the game's achievements come from, such as a platform override, an ID or slug you entered, a metadata link or metadata choice you set, or metadata turned off for the game.

Platform and Metadata are recorded each time a game refreshes, so a game shows them only after its first refresh with these tags available; until then it gets only Custom and No.
A game made only of achievements you created has no platform or metadata data and needs no refresh.

## Feature sync

Feature sync marks games with Playnite features by the kind of achievements they have, using the same four kinds as the tag rows: Platform Achievements, Custom Achievements, Manual Tracking and Linked File.
There is no No Achievements feature.
The Feature Sync section's **Status** grid has one row, Achievements, with a box to turn each feature on and a box to rename it; all four start turned on.
Features appear under Features in Playnite's library and in the filter panel.
Default feature names take the form `[PA] Name` and follow Playnite's display language until you rename them.
A feature you turn off is removed from your games and deleted from Playnite's feature list on the next sync; turning it back on recreates it.
Only the plugin's own features are deleted, so a feature of yours that shares a name with one is kept, except that a feature of yours whose name exactly matches a default name, such as `[PA] Platform Achievements`, is adopted as the plugin's.

## Completion status

**Set Completion Status for Completed Games** gives completed games a Playnite completion status, and it works on its own without tag sync or feature sync.
A **Completion Status** picker appears under it while it is on, and leaving it on **Default** uses the status named `Completed`.
Completion status does not depend on the Completed tag.
The plugin remembers the completion status a game had before it set one, and restores it when the game is no longer completed or the option is turned off; turning tag sync off leaves completion statuses as they are.
A completion status you change yourself in Playnite is left alone, and games excluded from refreshes keep whatever status they have.

## Setup

1. Open the Playnite Library page on the General tab (see [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General)).
2. In the Tag Sync section, turn on **Enable Tag Sync**; the buttons and the **Status** and **Customization** grids appear, where you tick the tags you want and rename any of them.
3. In the Feature Sync section, turn on **Enable Feature Sync**; the buttons and its **Status** grid appear, where you tick the features you want and rename any of them.
4. In the Completion Status section, turn on **Set Completion Status for Completed Games** and pick a status.
5. Click **Apply & Sync** after changing which tags or features are on or what they are called.

The three sections are independent, so any one can be used without the others.
Default tag names take the form `[PA] Name` and follow Playnite's display language until you rename them.
A tag or feature name box left empty shows its default name faintly and uses that name, following Playnite's display language.
Renaming one of the plugin's tags or features in Playnite, such as in Library Manager, also renames it in these settings.
A tag you turn off is removed from your games and deleted from Playnite's tag list on the next sync; turning it back on recreates it.
Only the plugin's own tags are deleted, so a tag of yours that shares a name with one is kept, except that a tag of yours whose name exactly matches a default name is adopted as the plugin's.
A tag or feature still named `[PA] Manual Achievements` or `[PA] Custom Tracking` counts as a default name and takes `[PA] Manual Tracking` on the next sync; a name you chose is left alone.

## What updates on its own

- Turning Tag Sync or Feature Sync on runs a full sync; turning one off removes only that section's tags or features from your games and leaves the other section and completion statuses alone.
- Game refreshes keep tags and features current.
- Newly added games are tagged once Playnite's library update, including its metadata download, finishes; games added with **Add Game** are picked up on the next library update or when refreshed.
- Per-game changes such as exclusions, capstones, overrides, notes, linked definitions and linked files update tags and features straight away.
- Changing the completion-status option re-syncs completed games, including ones that were already complete, and picking a different status moves the games the plugin set to it.

## Buttons

- **Apply & Sync**, in either the Tag Sync or the Feature Sync section, saves pending name edits, re-syncs tags, features and completion status together in one pass, and cleans up old names.
- **Remove All Tags** removes the plugin's tags from all games now and deletes them; it leaves features and completion statuses alone and does not disable Tag Sync, so later refreshes add the tags back.
- **Remove All Features** removes the plugin's features from all games now and deletes them; it leaves tags and completion statuses alone and does not disable Feature Sync, so later refreshes add the features back.

## Good to know

- Tags and features reflect only the achievement data the plugin already has.
- Changing a choice on the Metadata tab moves a game's Metadata tags at its next refresh.
