This page lists the SuccessStory-compatible and Aniki ReMake-compatible names that exist only for older themes; new layouts should use [Bindings Reference](https://github.com/justin-delano/PlayniteAchievements/wiki/Bindings-Reference).

Every path is relative to the binding root described on [Theme Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings).
The shared item types `AchievementDetail`, `GameAchievementSummary`, and `AchievementRarityStats`, the window and refresh commands, and the `Total*` library stats are documented on Bindings Reference and work the same in legacy layouts.

## Element names

| Legacy element | Modern element |
| --- | --- |
| `PluginButton` | `AchievementButton` |
| `PluginProgressBar` | `AchievementProgressBar` |
| `PluginCompactList` | `AchievementCompactList` |
| `PluginCompactLocked` | `AchievementCompactLockedList` |
| `PluginCompactUnlocked` | `AchievementCompactUnlockedList` |
| `PluginChart` | `AchievementBarChart` |
| `PluginUserStats` | `AchievementStats` |
| `PluginList` | `AchievementDataGrid` |
| `PluginViewItem` | `AchievementViewItem` |

Each pair reads the same enable setting, and [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration) rewrites the left column to the right one in Full mode.

## Selected-game properties

| Path | Type | Meaning |
| --- | --- | --- |
| `HasData` | `bool` | `true` when the selected game has achievements; reads `ModernTheme.HasAchievements`. |
| `HasDataLegacy` | `bool` | The legacy runtime's own selected-game flag, `LegacyTheme.HasData`. |
| `Total` | `int` | Total achievements. |
| `Unlocked` | `int` | Unlocked achievements. |
| `Locked` | `int` | Locked achievements. |
| `Percent` | `double` | Completion percent. |
| `Is100Percent` | `bool` | `true` when the game is fully completed. |
| `ListAchievements` | `List<AchievementDetail>` | The selected game's achievements. |
| `ListAchUnlockDateAsc` | `List<AchievementDetail>` | Oldest unlock first. |
| `ListAchUnlockDateDesc` | `List<AchievementDetail>` | Newest unlock first. |
| `NoCommon` | `AchievementRarityStats` | Alias for `Uncommon`. |
| `LegacyTheme.TotalGamerScore` | `int` | Gamerscore-style total for the selected game. |
| `LegacyTheme.EstimateTimeToUnlock` | `string` | Estimated time-to-unlock text. |

## Library properties

| Path | Type | Meaning |
| --- | --- | --- |
| `HasDataAllGames` | `bool` | `true` when library summary data exists. |
| `GamesWithAchievements` | `ObservableCollection<GameAchievementSummary>` | All games with achievements, newest unlock first. |
| `AllGamesWithAchievements` | `ObservableCollection<GameAchievementSummary>` | Identical content to `GamesWithAchievements`. |
| `PlatinumGames` | `ObservableCollection<GameAchievementSummary>` | Completed games, newest first. |
| `PlatinumGamesAscending` | `ObservableCollection<GameAchievementSummary>` | Completed games, oldest first. |
| `TotalTrophies` | `int` | `PlatinumTrophies` + `GoldTrophies` + `SilverTrophies` + `BronzeTrophies`. |
| `PlatinumTrophies` | `int` | Number of completed games. |
| `GoldTrophies` | `int` | Sum of every game's `GoldCount` (rare and ultra-rare unlocks). |
| `SilverTrophies` | `int` | Sum of every game's `SilverCount` (uncommon unlocks). |
| `BronzeTrophies` | `int` | Sum of every game's `BronzeCount` (common unlocks). |
| `Level` | `int` | Legacy level. |
| `LevelProgress` | `double` | Progress inside the current legacy level. |
| `Rank` | `string` | `Bronze5` to `Bronze1`, `Silver5` to `Silver1`, `Gold5` to `Gold1`, `Plat5` to `Plat1`, `Master5` to `Master1`. |
| `GSTotal` | `string` | String form of `TotalTrophies`. |
| `GSPlat` | `string` | String form of `PlatinumTrophies`. |
| `GS90`, `GS30`, `GS15` | `string` | String forms of `GoldTrophies`, `SilverTrophies`, `BronzeTrophies`. |
| `GSScore` | `string` | Formatted legacy score. |
| `GSLevel` | `string` | String form of `Level`. |
| `GSLevelProgress` | `double` | Same value as `LevelProgress`. |
| `GSRank` | `string` | String form of `Rank`. |

The trophy buckets are compatibility values built from rarity tiers, not a provider trophy model.

## Enable flags

Each flag mirrors the Enabled checkbox of the matching page under Settings > Themes > Desktop Theme Integration and updates when the setting changes.

| Path | Tracks |
| --- | --- |
| `EnableIntegrationButton` | Button |
| `EnableIntegrationCompact` | Compact List |
| `EnableIntegrationCompactUnlocked` | Compact Unlocked List |
| `EnableIntegrationCompactLocked` | Compact Locked List |
| `EnableIntegrationChart` | Bar Chart |
| `EnableIntegrationUserStats` | Stats |
| `EnableIntegrationList` | Achievement Grid |
| `EnableIntegrationViewItem` | View Item |

The Progress Bar has no legacy flag; bind `Persisted.EnableAchievementProgressBarControl` instead.

## Legacy aliases on shared item types

| Type | Path | Meaning |
| --- | --- | --- |
| `AchievementDetail` | `IsHidden` | Alias for `Hidden`. |
| `AchievementDetail` | `GamerScore` | Compatibility score bucket. |
| `GameAchievementSummary` | `GoldCount` | Rare plus ultra-rare unlocks. |
| `GameAchievementSummary` | `SilverCount` | Uncommon unlocks. |
| `GameAchievementSummary` | `BronzeCount` | Common unlocks. |
| `GameAchievementSummary` | `GS90Count`, `GS30Count`, `GS15Count` | Aliases for `GoldCount`, `SilverCount`, `BronzeCount`. |
| `GameAchievementSummary` | `LatestUnlocked` | Alias for `LastUnlockDate`. |
| `AchievementRarityStats` | `UnLocked` | Alias for `Unlocked`. |

## Example

```xml
<TextBlock Text="{PluginSettings Plugin=PlayniteAchievements, Path=Unlocked}" />
<TextBlock Text="{PluginSettings Plugin=PlayniteAchievements, Path=Total}" />

<ItemsControl ItemsSource="{PluginSettings Plugin=PlayniteAchievements, Path=AllGamesWithAchievements}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="{Binding Name}" />
                <TextBlock Text="{Binding GS90Count}" />
            </StackPanel>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```
