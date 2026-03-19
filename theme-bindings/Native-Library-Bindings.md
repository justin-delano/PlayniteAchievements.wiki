This page covers the native library and overview contract exposed on the `PluginSettings` root object.

Use these bindings for new `Achievement*` layouts. The same values also exist under `Theme.*`, but root bindings are supported and documented here because that is what theme authors will actually use.

## Root Commands

| Path | Type | Notes |
| --- | --- | --- |
| `OpenAchievementWindow` | `ICommand` | Opens the library or overview achievement window. |
| `RecentRefreshCommand` | `ICommand` | Refreshes recently played games. |
| `FavoritesRefreshCommand` | `ICommand` | Refreshes favorites. |
| `FullRefreshCommand` | `ICommand` | Refreshes all configured sources. |
| `InstalledRefreshCommand` | `ICommand` | Refreshes installed games. |

## Game Summary Collections

Each item in these collections is a `GameAchievementSummary`.

| Path | Type | Meaning |
| --- | --- | --- |
| `GameSummariesDesc` | `ObservableCollection<GameAchievementSummary>` | All tracked games with achievements, sorted by newest unlock first. |
| `GameSummariesAsc` | `ObservableCollection<GameAchievementSummary>` | All tracked games with achievements, sorted by oldest unlock first. |
| `CompletedGamesDesc` | `ObservableCollection<GameAchievementSummary>` | Completed games, newest completion activity first. |
| `CompletedGamesAsc` | `ObservableCollection<GameAchievementSummary>` | Completed games, oldest completion activity first. |
| `SteamGames` | `ObservableCollection<GameAchievementSummary>` | Games with Steam achievements. |
| `GOGGames` | `ObservableCollection<GameAchievementSummary>` | Games with GOG achievements. |
| `EpicGames` | `ObservableCollection<GameAchievementSummary>` | Games with Epic achievements. |
| `XboxGames` | `ObservableCollection<GameAchievementSummary>` | Games with Xbox achievements. |
| `PSNGames` | `ObservableCollection<GameAchievementSummary>` | Games with PlayStation Network achievements. |
| `RetroAchievementsGames` | `ObservableCollection<GameAchievementSummary>` | Games with RetroAchievements data. |
| `RPCS3Games` | `ObservableCollection<GameAchievementSummary>` | Games tracked through RPCS3 integration. |
| `ShadPS4Games` | `ObservableCollection<GameAchievementSummary>` | Games tracked through ShadPS4 integration. |
| `ManualGames` | `ObservableCollection<GameAchievementSummary>` | Games using the manual provider. |

Sorting notes:

- `GameSummariesDesc` and `CompletedGamesDesc` sort by `LastUnlockDate` descending, then progress, then name.
- `GameSummariesAsc` and `CompletedGamesAsc` sort by `LastUnlockDate` ascending, then progress, then name.
- Provider lists sort by newest unlock first.

## Global Achievement Lists

Each item in these lists is an `AchievementDetail`.

| Path | Type | Meaning |
| --- | --- | --- |
| `AllAchievementsUnlockDesc` | `List<AchievementDetail>` | All achievements across all games, newest unlock first. |
| `AllAchievementsUnlockAsc` | `List<AchievementDetail>` | All achievements across all games, oldest unlock first. |
| `AllAchievementsRarityAsc` | `List<AchievementDetail>` | All achievements across all games, rarest first. |
| `AllAchievementsRarityDesc` | `List<AchievementDetail>` | All achievements across all games, most common first. |
| `MostRecentUnlocks` | `List<AchievementDetail>` | Full recent unlock list, newest first. |
| `MostRecentUnlocksTop3` | `List<AchievementDetail>` | First 3 items from the recent unlock list. |
| `MostRecentUnlocksTop5` | `List<AchievementDetail>` | First 5 items from the recent unlock list. |
| `MostRecentUnlocksTop10` | `List<AchievementDetail>` | First 10 items from the recent unlock list. |
| `RarestRecentUnlocks` | `List<AchievementDetail>` | Full recent rare unlock list, limited to the last 180 days. |
| `RarestRecentUnlocksTop3` | `List<AchievementDetail>` | First 3 items from the rare recent list. |
| `RarestRecentUnlocksTop5` | `List<AchievementDetail>` | First 5 items from the rare recent list. |
| `RarestRecentUnlocksTop10` | `List<AchievementDetail>` | First 10 items from the rare recent list. |

Heavy-list note:

- `AllAchievementsUnlockAsc`, `AllAchievementsUnlockDesc`, `AllAchievementsRarityAsc`, `AllAchievementsRarityDesc`, `MostRecentUnlocks`, and `RarestRecentUnlocks` are the heavy lists.
- The `Top3`, `Top5`, and `Top10` recent lists are kept during lightweight overview refreshes.
- If you need the full heavy lists, build the layout so it still behaves when those collections are temporarily empty.

## Totals

| Path | Type | Meaning |
| --- | --- | --- |
| `TotalCommon` | `AchievementRarityStats` | Library-wide common tier stats. |
| `TotalUncommon` | `AchievementRarityStats` | Library-wide uncommon tier stats. |
| `TotalRare` | `AchievementRarityStats` | Library-wide rare tier stats. |
| `TotalUltraRare` | `AchievementRarityStats` | Library-wide ultra-rare tier stats. |
| `TotalRareAndUltraRare` | `AchievementRarityStats` | Library-wide combined rare + ultra-rare stats. |
| `TotalOverall` | `AchievementRarityStats` | Library-wide aggregate across all rarity-classified achievements. |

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
| `OpenAchievementWindow` | `ICommand` | Opens the detailed achievement view for this game. |
| `CommonUnlockCount` | `int` | Unlocked common achievements. |
| `UncommonUnlockCount` | `int` | Unlocked uncommon achievements. |
| `RareUnlockCount` | `int` | Unlocked rare achievements. |
| `UltraRareUnlockCount` | `int` | Unlocked ultra-rare achievements. |
| `GoldCount` | `int` | Compatibility gold bucket. |
| `SilverCount` | `int` | Compatibility silver bucket. |
| `BronzeCount` | `int` | Compatibility bronze bucket. |

Notes:

- `OpenAchievementWindow` is per-item. It opens the detail view for that specific game, not the library overview.
- `Progress` is an integer. It is floored during summary creation, except a fully completed game is forced to `100`.
- `LastUnlockDate` can be `DateTime.MinValue` when the game has no recorded unlock time yet.
- If you need real unlocked rarity counts, use `CommonUnlockCount`, `UncommonUnlockCount`, `RareUnlockCount`, and `UltraRareUnlockCount`.

## Example

```xml
<ItemsControl ItemsSource="{Binding GameSummariesDesc}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="{Binding Name}" />
                <TextBlock Text="{Binding Progress, StringFormat={}{0}%}" />
            </StackPanel>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

