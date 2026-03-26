## What This Tab Changes

The Display tab changes what shows up in the sidebar, how achievement rows look, and whether the top menu button is visible.

> Screenshot placeholder: [display-settings-tab]

## Options

- **Enable Compact Grid Mode**: Uses a denser grid layout where supported.
- **Show Top Menu Bar Button**: Adds the top-panel entry that can open the achievements popout window.
- **Show Completed Games Pie Chart**: Toggles the completed-vs-incomplete chart in the sidebar.
- **Show Platform Pie Chart**: Toggles the provider distribution chart in the sidebar.
- **Show Rarity Pie Chart**: Toggles the rarity chart in the sidebar.
- **Show Trophy Pie Chart**: Toggles the trophy chart in the sidebar.
- **Show Pie Chart Percentages**: Toggles the center percentages for pie charts in the sidebar.
- **Small Slice Handling**: Controls how sidebar pie charts treat slices under 5%.
- **Small Slice Handling: Exact**: Keeps true slice sizes. Radial icons are hidden on slices under 5% to reduce overlaps.
- **Small Slice Handling: Hide**: Hides slices under 5% from the sidebar pie.
- **Small Slice Handling: Round**: Rounds slices under 5% up to 5% for readability.
- **Show Sidebar Bar Charts**: Toggles the timeline chart panel in the sidebar.
- **Show Games With No Unlocks**: Keeps zero-unlock games visible in the sidebar game list and aggregate views.
- **Show Unplayed Games**: Keeps unplayed games visible in sidebar lists and aggregates.
- **Use Cover Images**: Uses Playnite cover art in game lists where that presentation is supported.
- **Show Rarity Glow on Unlocked Icons**: Adds rarity-based glow to unlocked achievement icons.
- **Reveal locked icon**: Shows the real locked icon instead of using the hidden-style placeholder behavior.
- **Reveal hidden icon**: Shows hidden achievement icons before reveal.
- **Reveal hidden title**: Shows hidden titles before reveal.
- **Reveal hidden description**: Shows hidden descriptions before reveal.
- **Show (Hidden Achievement) suffix**: Appends a hidden marker to the title when the title itself stays hidden.
- **Show Rarity Bar**: Shows the rarity bar in the compact list preview and related modern control.
- **Max Height**: Caps the modern data grid height. Leave it empty to use the default sizing behavior.

## What The Previews Show

- The unlocked, locked, and hidden achievement previews show how those visibility settings change real rows.
- The compact list and data grid previews show the built-in layouts with your current settings.
- The progress bar, stats, button, pie chart, and bar chart previews show what those pieces will look like before you leave the tab.
- The pie chart preview also shows the center percentage and hover details the live sidebar pies use, including exact counts and percentages.

## Common Setup Flow

1. Decide whether you want the top-panel button and compact grid mode.
2. Trim sidebar charts to the ones you actually use.
3. Set hidden and locked achievement visibility rules.
4. Tune the compact list rarity bar and data grid height if you use those controls heavily.

## Related Docs

- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Game Options docs](https://github.com/justin-delano/PlayniteAchievements/wiki/Game-Options)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)

## Gotchas

- Sidebar chart toggles change what the sidebar renders. They do not remove cached data.
- The pie center percentage always uses exact counts, so it can differ from the visible slices when small slices are hidden or rounded.
- The preview sections are not extra features to enable. They are live examples of the modern controls.
- Cover image usage is a presentation choice, not a provider-matching choice.







