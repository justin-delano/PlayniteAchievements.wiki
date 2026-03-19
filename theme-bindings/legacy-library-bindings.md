# Legacy Library Bindings

This page covers the legacy library and overview contract exposed on the `PluginSettings` root object.

Use these bindings for legacy layouts, Aniki ReMake compatibility, and older `Plugin*` controls. Legacy names stay supported as-is.

## Root Commands

| Path | Type | Notes |
| --- | --- | --- |
| `OpenAchievementWindow` | `ICommand` | Opens the library or overview achievement window. |
| `RecentRefreshCommand` | `ICommand` | Refreshes recently played games. |
| `FavoritesRefreshCommand` | `ICommand` | Refreshes favorites. |
| `FullRefreshCommand` | `ICommand` | Refreshes all configured sources. |
| `InstalledRefreshCommand` | `ICommand` | Refreshes installed games. |

## Library Flags and Collections

Each item in these collections is a `GameAchievementSummary`.

| Path | Type | Meaning |
| --- | --- | --- |
| `HasDataAllGames` | `bool` | `true` when library-wide summary data exists. |
| `GamesWithAchievements` | `ObservableCollection<GameAchievementSummary>` | Legacy all-games list, newest unlock first. |
| `PlatinumGames` | `ObservableCollection<GameAchievementSummary>` | Completed games with a real unlock date, newest first. |
| `AllGamesWithAchievements` | `ObservableCollection<GameAchievementSummary>` | Aniki-compatible all-games list, newest unlock first. |
| `PlatinumGamesAscending` | `ObservableCollection<GameAchievementSummary>` | Aniki-compatible completed-game list, oldest unlock first. |

## Trophy and Rank Stats

| Path | Type | Meaning |
| --- | --- | --- |
| `TotalTrophies` | `int` | Total trophy-style count used by legacy layouts. |
| `PlatinumTrophies` | `int` | Count of completed games. |
| `GoldTrophies` | `int` | Gold bucket count used by compatibility themes. |
| `SilverTrophies` | `int` | Silver bucket count used by compatibility themes. |
| `BronzeTrophies` | `int` | Bronze bucket count used by compatibility themes. |
| `Level` | `int` | Computed legacy level. |
| `LevelProgress` | `double` | Progress percent inside the current level. |
| `Rank` | `string` | Computed rank string such as `Bronze1` or `Plat2`. |

## Aniki String Helpers

| Path | Type | Meaning |
| --- | --- | --- |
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
- `PlatinumTrophies` is the number of completed games, not a count of provider-native platinum trophies.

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
| `OpenAchievementWindow` | `ICommand` | Opens the detailed achievement view for this game. |
| `GoldCount` | `int` | Compatibility gold bucket. |
| `SilverCount` | `int` | Compatibility silver bucket. |
| `BronzeCount` | `int` | Compatibility bronze bucket. |
| `GS90Count` | `int` | Alias for `GoldCount`. |
| `GS30Count` | `int` | Alias for `SilverCount`. |
| `GS15Count` | `int` | Alias for `BronzeCount`. |
| `CommonUnlockCount` | `int` | Unlocked common achievements. |
| `UncommonUnlockCount` | `int` | Unlocked uncommon achievements. |
| `RareUnlockCount` | `int` | Unlocked rare achievements. |
| `UltraRareUnlockCount` | `int` | Unlocked ultra-rare achievements. |

Notes:

- `GoldCount`, `SilverCount`, and `BronzeCount` are compatibility buckets built from unlocked rarity tiers.
- `GoldCount` includes both rare and ultra-rare unlocks.
- `SilverCount` maps to uncommon unlocks.
- `BronzeCount` maps to common unlocks.

## Example

```xml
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
