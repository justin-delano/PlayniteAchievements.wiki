Use this if you want normal Playnite tags to follow achievement state.

## Tags You Can Use

- Has Achievements
- In Progress
- Completed
- No Achievements
- Customized
- Not Customized
- Excluded
- Excluded from Summaries

You can turn each one on or off and rename it.

## Quick Setup

1. Open the Tag Sync page in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General).
2. Turn on **Enable Tag Sync**.
3. Open the **Advanced** expander and keep the tag rows you want.
4. Rename any tag names there if you do not want the defaults.
5. Turn on **Set Completion Status for Completed Games** if you also want completed games to get a Playnite completion status. A **Completion Status** picker appears under the checkbox so you can choose any of your Playnite completion statuses; leaving it on **Default** uses the status named `Completed`.
6. Click **Apply & Sync** if you changed tag names or enabled or disabled individual tag rows.

## What Updates On Its Own

- Turning **Enable Tag Sync** on runs a full tag sync.
- Turning it off removes the plugin's managed tags.
- Game refreshes keep tags up to date after that.
- Per-game changes like exclusions and capstones can update tags too.
- Changing the completion-status option re-syncs completed games.

## Buttons

- **Apply & Sync**: Saves any pending tag name edits, re-tags the library, and cleans up old managed tag names.
- **Remove All Tags**: Removes the plugin's managed tags from all games right now.

## Good To Know

- **Remove All Tags** does not disable Tag Sync. If Tag Sync stays on, later refreshes can add those tags back.
- Tags only reflect the achievement data the plugin already has.
- **Customized** and **Not Customized** come from per-game custom data.
- **Excluded** and **Excluded from Summaries** come from [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
- Hidden Playnite games are not auto-tagged as excluded. Hidden-game bulk-scan behavior is a separate global refresh setting.

## Related Docs

- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)
