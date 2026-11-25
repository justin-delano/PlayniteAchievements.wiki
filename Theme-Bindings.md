This page is the starting point for theme authors: it shows how to host a plugin element, how to bind plugin data, which elements exist, and where the detailed references live.

## Hosting an element

The plugin registers its theme elements under the source name `PlayniteAchievements`.
Host one by naming a `ContentControl` `PlayniteAchievements_<Element>`:

```xml
<ContentControl x:Name="PlayniteAchievements_AchievementProgressBar" />
```

The plugin fills the control when the theme view loads.
A control whose enable setting is off collapses and reserves no space in the layout.

## Binding data

The binding root is the plugin settings object, reached through Playnite's `PluginSettings` markup extension:

```xml
<TextBlock Text="{PluginSettings Plugin=PlayniteAchievements, Path=ProgressPercentage}" />
```

Every property on the reference pages is a `Path` on that root, and nested objects are reached with dotted paths such as `SelectedGame.Name` or `ModernTheme.SelectedGameId`.
The user's saved settings are also readable through `Persisted.*`, for example `Persisted.EnableAchievementButtonControl`.

## Controls

The table lists every registered element, its SuccessStory-compatible name, and the page under Settings > Themes > Desktop Theme Integration whose Enabled checkbox controls it.
Both names of a pair read the same setting.

| Element | SuccessStory-compatible name | Enable setting (Themes tab) | What it shows |
| --- | --- | --- | --- |
| `AchievementButton` | `PluginButton` | Button | A button that opens the selected game's achievement window. |
| `AchievementProgressBar` | `PluginProgressBar` | Progress Bar | The selected game's completion progress bar. |
| `AchievementCompactList` | `PluginCompactList` | Compact List | The selected game's achievements as a compact icon row. |
| `AchievementCompactUnlockedList` | `PluginCompactUnlocked` | Compact Unlocked List | The selected game's unlocked achievements as a compact icon row. |
| `AchievementCompactLockedList` | `PluginCompactLocked` | Compact Locked List | The selected game's locked achievements as a compact icon row. |
| `AchievementCompactLatest` | - | none | The selected game's newest unlock as a single icon. |
| `AchievementBarChart` | `PluginChart` | Bar Chart | The selected game's unlock bar chart. |
| `AchievementChart` | `PluginChart` | Bar Chart | Alias of `AchievementBarChart`. |
| `AchievementPieChart` | - | Pie Chart | The selected game's pie chart. |
| `AchievementStats` | `PluginUserStats` | Stats | Rarity tier counts for the selected game; `AchievementStats` also lists a count per tag. |
| `AchievementDataGrid` | `PluginList` | Achievement Grid | The selected game's full achievement grid with a game summary header row. |
| `AchievementViewItem` | `PluginViewItem` | View Item | A compact progress item for list views. |
| `AchievementFriendSummariesGrid` | - | none | The friends grid. |
| `AchievementFriendGameSummariesGrid` | - | none | The scoped friend's games grid. |
| `AchievementFriendAchievementsGrid` | - | none | The scoped friend's achievements grid. |
| `AchievementToast` | - | none | Renders the resolved unlock notification template. |

The three friend grids, `AchievementCompactLatest`, and `AchievementToast` have no enable setting and always render.
The legacy `EnableIntegration*` flags that mirror these settings are listed on [Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings).

## Where to go next

[Bindings Reference](https://github.com/justin-delano/PlayniteAchievements/wiki/Bindings-Reference) lists every property, collection, command, and item type on the binding root.
[Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists) covers the sortable and filterable lists and the option collections that drive ComboBoxes.
[Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings) lists the SuccessStory-compatible and Aniki-compatible names that exist only for older themes.
[Notification Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Notification-Overrides) covers the toast and screenshot frame templates, storyboards, position, duration, and theme-supplied sounds.
[Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration) describes the SuccessStory-to-PlayniteAchievements rewrite the plugin can apply to an installed theme.
[Themes](https://github.com/justin-delano/PlayniteAchievements/wiki/Themes) documents the settings tab where users enable controls and configure their appearance.
