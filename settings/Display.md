## What This Tab Changes

The Display tab controls sidebar layout, game-list presentation, achievement-row visibility rules, icon caching behavior, and whether the shared modern controls are enabled for migrated or modern themes.

> Screenshot placeholder: [display-settings-tab]

## Options

- **Enable Compact Grid Mode**: Uses a denser shared DataGrid layout where supported.
- **Show Top Menu Bar Button**: Adds the desktop top-panel entry that opens the achievements overview/popout window.
- **Use Uniform Rarity Badges**: Uses the same badge shape for each rarity tier while keeping the current rarity colors.
- **Show Completed Games Pie Chart**: Toggles the completed-vs-incomplete chart in the sidebar.
- **Show Platform Pie Chart**: Toggles the provider distribution chart in the sidebar.
- **Show Rarity Pie Chart**: Toggles the rarity chart in the sidebar.
- **Show Trophy Pie Chart**: Toggles the trophy chart in the sidebar.
- **Show Pie Percentages**: Toggles the center percentages for sidebar pie charts.
- **Small Slice Handling**: Controls how sidebar pie charts treat slices under `5%`.
- **Small Slice Handling: Exact**: Keeps true slice sizes. Radial icons are hidden on slices under `5%` to reduce overlaps.
- **Small Slice Handling: Hide**: Hides slices under `5%` from the visible pie.
- **Small Slice Handling: Round**: Rounds slices under `5%` up to `5%` for readability.
- **Show Sidebar Bar Charts**: Toggles the timeline chart panel in the sidebar.
- **Show Game Platform/Playtime/Region**: Shows the extra metadata line under game names in the sidebar overview.
- **Use cover images instead of icons in games list**: Uses Playnite cover art where that presentation is supported.
- **Show Completion Border**: Adds the completion border styling for completed games in the overview lists.
- **Sidebar Games Overview Grid Sort By / Direction**: Controls the default sort for the sidebar `Games Overview` grid. `Recent Unlock` sorts by each game's latest achievement unlock and does not show a dedicated visible column or sort arrow.
- **Show Rarity Glow on Unlocked Icons**: Adds rarity-based glow to unlocked achievement icons.
- **Reveal locked icon**: Shows the real locked icon instead of the more hidden placeholder-style presentation.
- **Use separate locked icons when available**: Downloads and stores provider-supplied locked icons when they differ from the unlocked icon.
- **Preserve full-resolution achievement icons**: Stores original-size cached icons instead of the optimized `128px` cache.
- **Reveal hidden icon**: Shows hidden achievement icons before reveal.
- **Reveal hidden title**: Shows hidden titles before reveal.
- **Reveal hidden description**: Shows hidden descriptions before reveal.
- **Show (Hidden Achievement) suffix**: Appends a hidden marker to the title when the title itself stays hidden.
- **Show Rarity Bar**: Shows the rarity bar in the shared compact list control.
- **Compact List Sort By / Direction**: Controls the default sort for the shared compact list. `None` preserves provider/custom order.
- **Achievement Data Grid Max Height**: Caps the shared modern data grid height. Leave it empty for unlimited/default sizing.
- **Sidebar Selected Game Grid Sort By / Direction**: Controls the default sort for the sidebar's selected-game grid. `None` preserves provider/custom order.
- **Single Game View Grid Sort By / Direction**: Controls the default sort for the single-game window grid. `None` preserves provider/custom order.
- **Theme Control Grid Sort By / Direction**: Controls the default sort for the shared modern `AchievementDataGrid` theme control. `None` preserves provider/custom order.
- **Compact Unlocked List Sort By / Direction**: Controls the default sort for the shared unlocked-only list. `None` preserves newest-first ordering.
- **Compact Locked List Sort By / Direction**: Controls the default sort for the shared locked-only list. `None` preserves provider order.
- **Compact List / Achievement Data Grid / Compact Unlocked List / Compact Locked List / Progress Bar / Stats / Button / View Item / Pie Chart / Bar Chart Enabled toggles**: Each preview section has its own `Enabled` switch. Turn a control off if you do not want migrated or modern themes using that shared control.

## What The Previews Show

- The unlocked, locked, and hidden achievement previews show how those visibility settings change real rows.
- The compact list and data grid previews show the built-in layouts with your current sort and display settings.
- The progress bar, stats, button, view item, pie chart, and bar chart previews show the shared modern controls that migrated themes can use.
- The pie chart preview also shows the center percentage and hover details the live sidebar pies use, including exact counts and percentages.

## Common Setup Flow

1. Decide whether you want compact grid mode and the desktop top-panel button.
2. Trim the sidebar charts down to the ones you actually use.
3. Pick your locked and hidden achievement visibility rules.
4. Decide whether you want separate locked icons or full-resolution icon caching.
5. Tune compact-list sorting and any shared-control enable toggles only if you use migrated or modern theme bindings heavily.

## Related Docs

- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Game Options docs](https://github.com/justin-delano/PlayniteAchievements/wiki/Game-Options)
- [Game Options: Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons)
- [Theme Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)

## Gotchas

- Sidebar chart toggles change what the sidebar renders. They do not remove cached data.
- The pie center percentage always uses exact counts, so it can differ from the visible slices when small slices are hidden or rounded.
- The fullscreen build now has a separate main menu entry called **Achievements Overview** because fullscreen does not have the normal desktop sidebar panel.
- The single-game view also shows platform, playtime, and region metadata when that data exists. The sidebar toggle only controls the sidebar overview list.
- Global icon options here set defaults. Use [Game Options -> Icons](https://github.com/justin-delano/PlayniteAchievements/wiki/Icons) when you need per-achievement overrides for one game.
- Cover image usage is a presentation choice, not a provider-matching choice.
- Data grid column headers cycle between ascending, descending, and the default sort when clicked repeatedly.






