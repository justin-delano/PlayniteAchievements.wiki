Use this if you want normal Playnite tags to follow achievement state.

## Tags you can use

- Has Achievements
- In Progress
- Completed
- No Achievements
- Customized
- Not Customized
- Excluded
- Excluded from Summaries

You can turn each one on or off and rename it.
Default tag names follow Playnite's display language.
A tag you turn off is removed from your games and its tag is deleted from Playnite's tag list on the next sync, so it stops appearing in the tag filter and the game edit dialog.
Turning it back on recreates it.

## Quick setup

1. Open the Tag Sync page in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General).
2. Turn on **Enable Tag Sync**.
3. Open the **Advanced** expander and keep the tag rows you want.
4. Rename any tag names there if you do not want the defaults.
5. Turn on **Set Completion Status for Completed Games** if you also want completed games to get a Playnite completion status. A **Completion Status** picker appears under the checkbox so you can choose any of your Playnite completion statuses; leaving it on **Default** uses the status named `Completed`. This applies to games that were already complete, not only ones completed from now on.
6. Click **Apply & Sync** if you changed tag names or enabled or disabled individual tag rows.

## What updates on its own

- Turning **Enable Tag Sync** on runs a full tag sync.
- Turning it off removes the plugin's managed tags.
- Game refreshes keep tags up to date after that.
- Newly added games are refreshed and tagged once Playnite's library update finishes, after its metadata download, so tags from your metadata sources are kept. Games added outside a library update (for example with **Add Game**) are picked up on the next library update or when you refresh them.
- Per-game changes like exclusions and capstones can update tags too.
- Changing the completion-status option re-syncs completed games, including ones that were already complete before you turned it on.
- Changing Playnite's display language updates default tag names on the next launch. Any tag name that still matches a shipped default (in any language the plugin ships) becomes the current language's default, and the matching tags in your library are renamed in place; games keep their tags, only the visible name changes.

## Buttons

- **Apply & Sync**: Saves any pending tag name edits, re-tags the library, and cleans up old managed tag names.
- **Remove All Tags**: Removes the plugin's managed tags from all games right now.

## Good to know

- **Remove All Tags** does not disable Tag Sync. If Tag Sync stays on, later refreshes can add those tags back.
- A tag name counts as customized when it does not match any shipped language's default for that tag type. Customized names are never re-localized, so to keep a default-looking name permanently, edit it in any way (for example, remove the `[PA] ` prefix or add a character).
- Tags only reflect the achievement data the plugin already has.
- Completion status does not depend on the **Completed** tag. You can turn that tag off and still have completed games get your chosen completion status.
- Completion status is only ever set, never cleared. If a game later stops counting as complete, its status stays where it is.
- **Customized** and **Not Customized** come from per-game custom data.
- **Excluded** and **Excluded from Summaries** come from [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
- Hidden Playnite games are not auto-tagged as excluded. Hidden-game bulk-scan behavior is a separate global refresh setting.

## Related docs

- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)
