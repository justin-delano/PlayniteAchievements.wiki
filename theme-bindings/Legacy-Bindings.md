This page covers the legacy theme contract exposed on the `PluginSettings` root object.

Use these bindings for legacy layouts, Aniki ReMake compatibility, older `Plugin*` controls, and migrated SuccessStory-style themes. Legacy names stay supported as-is.

## Selected game context

| Path | Type | Meaning |
| --- | --- | --- |
| `SelectedGame` | `SelectedGameBindingContext` | Theme-facing selected game wrapper. |
| `SelectedGame.Id` | `Guid` | Selected game id. |
| `SelectedGame.Name` | `string` | Game name. |
| `SelectedGame.DisplayName` | `string` | Alias for `Name`. |
| `SelectedGame.CoverImageObjectCached` | `string` | Full cover path. |
| `SelectedGame.DisplayBackgroundImageObject` | `string` | Full background path. |
| `SelectedGameCoverPath` | `string` | Root alias for the cover path. |
| `SelectedGameBackgroundPath` | `string` | Root alias for the background path. |

## Commands

| Path | Type | Meaning |
| --- | --- | --- |
| `OpenGameAchievementWindow` | `ICommand` | Opens the View Achievements window for the selected game. |
| `OpenFullscreenAchievementWindow` | `ICommand` | Opens the selected game's fullscreen View Achievements window. |
| `OpenViewAchievementsWindow` | `ICommand` | Opens the View Achievements window. Accepts a game context or game id; falls back to the selected game. |
| `OpenManageAchievementsWindow` | `ICommand` | Opens the Manage Achievements window. Accepts a game context or game id; falls back to the selected game. |
| `ToggleAchievementCapstoneCommand` | `ICommand` | Adds the given achievement to its game's capstones, or drops it when it is already one. A capstone belongs to its own achievement's category, so adding one displaces whatever stood for that category before and leaves the other categories' capstones alone. Requires an achievement context. See [Modern bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Modern-Bindings) for usage notes. |
| `ToggleAchievementGoalCommand` | `ICommand` | Adds the given achievement to its game's goal list, or removes it when it is already a goal. Requires an achievement context. |
| `SingleGameRefreshCommand` | `ICommand` | Refreshes achievement data for the selected game. |
| `OpenAchievementWindow` | `ICommand` | Opens the Overview achievement window. |
| `RecentRefreshCommand` | `ICommand` | Refreshes recently played games. |
| `FavoritesRefreshCommand` | `ICommand` | Refreshes favorites. |
| `FullRefreshCommand` | `ICommand` | Refreshes all configured sources. |
| `InstalledRefreshCommand` | `ICommand` | Refreshes installed games. |

## Per-game legacy fields

| Path | Type | Meaning |
| --- | --- | --- |
| `HasData` | `bool` | Legacy selected-game flag used by migrated themes. |
| `HasDataLegacy` | `bool` | Old inline compatibility flag. |
| `Total` | `int` | Total achievement count. |
| `Unlocked` | `int` | Number of unlocked achievements. |
| `Locked` | `int` | Number of locked achievements. |
| `Percent` | `double` | Completion percent. |
| `Is100Percent` | `bool` | `true` when the game is fully completed. |
| `ListAchievements` | `List<AchievementDetail>` | Legacy achievement list. |
| `ListAchUnlockDateAsc` | `List<AchievementDetail>` | Legacy list sorted by oldest unlock first. |
| `ListAchUnlockDateDesc` | `List<AchievementDetail>` | Legacy list sorted by newest unlock first. |
| `Common` | `AchievementRarityStats` | Shared common rarity stats object. |
| `Uncommon` | `AchievementRarityStats` | Shared uncommon rarity stats object. |
| `Rare` | `AchievementRarityStats` | Shared rare rarity stats object. |
| `UltraRare` | `AchievementRarityStats` | Shared ultra-rare rarity stats object. |
| `RareAndUltraRare` | `AchievementRarityStats` | Shared combined rare + ultra-rare stats object. |
| `NoCommon` | `AchievementRarityStats` | Legacy alias that currently points at `Uncommon`. Keep this as-is. |

## Overview and game summaries fields

| Path | Type | Meaning |
| --- | --- | --- |
| `HasDataAllGames` | `bool` | `true` when Overview summary data exists. |
| `GamesWithAchievements` | `ObservableCollection<GameAchievementSummary>` | Legacy all-games list, newest unlock first. |
| `PlatinumGames` | `ObservableCollection<GameAchievementSummary>` | Completed games with a real unlock date, newest first. |
| `AllGamesWithAchievements` | `ObservableCollection<GameAchievementSummary>` | Aniki-compatible all-games list, newest unlock first. |
| `PlatinumGamesAscending` | `ObservableCollection<GameAchievementSummary>` | Aniki-compatible completed-game list, oldest unlock first. |
| `TotalTrophies` | `int` | Total trophy-style count used by legacy layouts. |
| `PlatinumTrophies` | `int` | Count of completed games. |
| `GoldTrophies` | `int` | Gold bucket count used by compatibility themes. |
| `SilverTrophies` | `int` | Silver bucket count used by compatibility themes. |
| `BronzeTrophies` | `int` | Bronze bucket count used by compatibility themes. |
| `Level` | `int` | Computed legacy level. |
| `LevelProgress` | `double` | Progress percent inside the current level. |
| `Rank` | `string` | Computed rank string such as `Bronze1` or `Plat2`. |
| `GSTotal` | `string` | String form of `TotalTrophies`. |
| `GSPlat` | `string` | String form of `PlatinumTrophies`. |
| `GS90` | `string` | String form of the gold bucket count. |
| `GS30` | `string` | String form of the silver bucket count. |
| `GS15` | `string` | String form of the bronze bucket count. |
| `GSScore` | `string` | Formatted legacy score. |
| `GSLevel` | `string` | String form of `Level`. |
| `GSLevelProgress` | `double` | Same numeric value as the legacy level progress field. |
| `GSRank` | `string` | String rank for Aniki-style layouts. |

Compatibility notes:

- The legacy trophy buckets are compatibility buckets, not a universal provider trophy model.
- `PlatinumTrophies` is the number of completed games, not a count of provider-modern platinum trophies.

## Shared rarity totals on root

These use modern-style names, but they are still available on the root object for legacy layouts that want the richer stats surface.

| Path | Type | Meaning |
| --- | --- | --- |
| `TotalCommon` | `AchievementRarityStats` | Library-wide common tier stats. |
| `TotalUncommon` | `AchievementRarityStats` | Library-wide uncommon tier stats. |
| `TotalRare` | `AchievementRarityStats` | Library-wide rare tier stats. |
| `TotalUltraRare` | `AchievementRarityStats` | Library-wide ultra-rare tier stats. |
| `TotalRareAndUltraRare` | `AchievementRarityStats` | Library-wide combined rare + ultra-rare stats. |
| `TotalOverall` | `AchievementRarityStats` | Library-wide aggregate across all rarity-classified achievements. |

## Legacy feature flags

Themes may bind container visibility to these switches.
Each flag tracks the corresponding theme-control enable setting under Settings → Display → Theme Controls, updating live when the setting changes.
All settings default to enabled, so the flags are `true` unless the user disables a control.
The legacy `Plugin*` controls also collapse themselves (reserving no space) when their setting is disabled.

| Path | Type | Tracks setting |
| --- | --- | --- |
| `EnableIntegrationCompact` | `bool` | Compact list control. |
| `EnableIntegrationButton` | `bool` | Button control. |
| `EnableIntegrationViewItem` | `bool` | View item control. |
| `EnableIntegrationCompactUnlocked` | `bool` | Compact unlocked list control. |
| `EnableIntegrationCompactLocked` | `bool` | Compact locked list control. |
| `EnableIntegrationList` | `bool` | Data grid (list) control. |
| `EnableIntegrationUserStats` | `bool` | Stats control. |
| `EnableIntegrationChart` | `bool` | Bar chart control. |

## `AchievementRarityStats`

| Path | Type | Meaning |
| --- | --- | --- |
| `Total` | `int` | Total achievements in that tier. |
| `Unlocked` | `int` | Unlocked achievements in that tier. |
| `Locked` | `int` | Locked achievements in that tier. |
| `UnLocked` | `int` | Legacy alias for `Unlocked`. |
| `Stats` | `string` | Formatted value such as `4 / 10`. |

## `GameAchievementSummary`

All summary collections on this page use `GameAchievementSummary`.

| Path | Type | Meaning |
| --- | --- | --- |
| `GameId` | `Guid` | Playnite game id for the summary item. |
| `Name` | `string` | Game name. |
| `Platform` | `string` | Source or platform label. |
| `CoverImagePath` | `string` | Full path to the game's cover image, with icon fallback when no cover exists. |
| `Progress` | `int` | Integer completion percent from `0` to `100`. |
| `IsCompleted` | `bool` | Provider-aware completion flag for the game. |
| `LastUnlockDate` | `DateTime` | Most recent unlock time for that game. |
| `LatestUnlocked` | `DateTime` | Alias for `LastUnlockDate`. |
| `ProviderKey` | `string` | Effective provider key used for theme filtering and grouping. |
| `ProviderName` | `string` | Localized provider or platform display name. |
| `LastPlayed` | `DateTime?` | Last played time from the Playnite game when available. |
| `UnlockedCount` | `int` | Number of unlocked achievements for that game. |
| `AchievementCount` | `int` | Total achievement count for that game. |
| `OpenAchievementWindow` | `ICommand` | Opens the View Achievements window for this game. |
| `OpenViewAchievementsWindow` | `ICommand` | Opens the View Achievements window for this game. |
| `OpenManageAchievementsWindow` | `ICommand` | Opens Manage Achievements for this game. |
| `Common` | `AchievementRarityStats` | Per-game common tier stats. |
| `Uncommon` | `AchievementRarityStats` | Per-game uncommon tier stats. |
| `Rare` | `AchievementRarityStats` | Per-game rare tier stats. |
| `UltraRare` | `AchievementRarityStats` | Per-game ultra-rare tier stats. |
| `RareAndUltraRare` | `AchievementRarityStats` | Per-game combined rare + ultra-rare stats. |
| `Overall` | `AchievementRarityStats` | Per-game aggregate across all rarity-classified achievements. |
| `GoldCount` | `int` | Compatibility gold bucket. |
| `SilverCount` | `int` | Compatibility silver bucket. |
| `BronzeCount` | `int` | Compatibility bronze bucket. |
| `GS90Count` | `int` | Alias for `GoldCount`. |
| `GS30Count` | `int` | Alias for `SilverCount`. |
| `GS15Count` | `int` | Alias for `BronzeCount`. |

Notes:

- `GoldCount`, `SilverCount`, and `BronzeCount` are compatibility buckets built from unlocked rarity tiers.
- `GoldCount` includes both rare and ultra-rare unlocks.
- `SilverCount` maps to uncommon unlocks.
- `BronzeCount` maps to common unlocks.
- `ProviderKey` uses the effective provider key, so Exophase-managed platform data and manually tracked games with a resolvable link platform group under the platform themes expect.
- `CoverImagePath` reflects the user's "use for game summaries" category art override automatically: override art first, then the category's provider-default art, then the usual cover/icon fallback. The `CoverImageObject` and `CoverImageObjectCached` aliases follow it, so items in `AllGamesWithAchievements` and the other summary collections pick up the override without theme changes.
- The stats objects are the full per-game rarity surface. Use bindings like `Rare.Unlocked` or `Overall.Total` when you need more than the compatibility buckets.

## `AchievementDetail`

The items inside `ListAchievements`, `ListAchUnlockDateAsc`, and `ListAchUnlockDateDesc` are `AchievementDetail`.

Fields legacy themes commonly bind:

| Path | Type | Meaning |
| --- | --- | --- |
| `Name` | `string` | Display name. |
| `Description` | `string` | Description text. |
| `Unlocked` | `bool` | Unlock state. |
| `DateUnlocked` | `DateTime?` | Local unlock time. |
| `Icon` | `string` | Display icon path. |
| `UnlockedIconDisplay` | `string` | Explicit unlocked icon path. |
| `LockedIconDisplay` | `string` | Explicit locked icon path. |
| `Hidden` | `bool` | Raw hidden flag. |
| `IsHidden` | `bool` | Legacy alias for `Hidden`. |
| `Percent` | `double?` | Global unlock percent, normalized to `0-100`. |
| `HasRarityPercent` | `bool` | `true` when a real rarity percentage exists. |
| `Rarity` | `RarityTier` | Computed rarity tier. |
| `RarityText` | `string` | Short display label for rarity. |
| `GamerScore` | `int` | Compatibility score bucket used by some older fullscreen themes. |
| `Points` | `int?` | Provider point value, if available. |
| `ScaledPoints` | `int?` | Weighted points, currently used by RetroAchievements. |
| `ProgressNum` | `int?` | Current value for tracked progress achievements. |
| `ProgressDenom` | `int?` | Target value for tracked progress achievements. |
| `TrophyType` | `string` | Provider-specific trophy type, mainly PSN. |
| `IsCapstone` | `bool` | Marks a completion achievement. Effective value: covers both a manually set capstone and a provider-assigned one. |
| `IsGoal` | `bool` | `true` when the user has pinned this achievement as a goal. Always `false` once unlocked. |
| `GoalOrderIndex` | `int` | Position in the game's goal list, or `int.MaxValue` when not a goal. |

## Example

```xml
<TextBlock Text="{Binding SelectedGame.DisplayName}" />
<TextBlock Text="{Binding Unlocked}" />
<TextBlock Text="{Binding Total}" />

<ItemsControl ItemsSource="{Binding AllGamesWithAchievements}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="{Binding Name}" />
                <TextBlock Text="{Binding GS90Count}" />
                <TextBlock Text="{Binding GS30Count}" />
                <TextBlock Text="{Binding GS15Count}" />
            </StackPanel>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

