This page covers the modern theme contract exposed on the `PluginSettings` root object.

Use these bindings for new `Achievement*` layouts. The same values also exist under `Theme.*`, but root bindings are supported and documented here because that is what theme authors will actually use.

## Selected Game Context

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

`SelectedGame` is not the raw Playnite `Game` object. It is a small wrapper meant for theme bindings.

## Commands

| Path | Type | Meaning |
| --- | --- | --- |
| `OpenGameAchievementWindow` | `ICommand` | Opens the detailed achievement view for the selected game. |
| `OpenFullscreenAchievementWindow` | `ICommand` | Opens the selected game's fullscreen achievement window. |
| `SingleGameRefreshCommand` | `ICommand` | Refreshes achievement data for the selected game. |
| `OpenAchievementWindow` | `ICommand` | Opens the library or overview achievement window. |
| `RecentRefreshCommand` | `ICommand` | Refreshes recently played games. |
| `FavoritesRefreshCommand` | `ICommand` | Refreshes favorites. |
| `FullRefreshCommand` | `ICommand` | Refreshes all configured sources. |
| `InstalledRefreshCommand` | `ICommand` | Refreshes installed games. |

## Per-Game Fields

| Path | Type | Meaning |
| --- | --- | --- |
| `HasAchievements` | `bool` | `true` when the selected game has tracked achievements. |
| `AchievementCount` | `int` | Total achievement count for the selected game. |
| `UnlockedCount` | `int` | Number of unlocked achievements. |
| `LockedCount` | `int` | Number of locked achievements. |
| `ProgressPercentage` | `double` | Completion percent for the selected game. |
| `IsCompleted` | `bool` | Provider-aware completion flag. |
| `Achievements` | `List<AchievementDetail>` | All achievements, source order. |
| `AchievementsNewestFirst` | `List<AchievementDetail>` | Sorted by newest unlock first. |
| `AchievementsOldestFirst` | `List<AchievementDetail>` | Sorted by oldest unlock first. |
| `AchievementsRarityAsc` | `List<AchievementDetail>` | Sorted by rarest first. |
| `AchievementsRarityDesc` | `List<AchievementDetail>` | Sorted by most common first. |
| `Common` | `AchievementRarityStats` | Stats for the common rarity tier. |
| `Uncommon` | `AchievementRarityStats` | Stats for the uncommon rarity tier. |
| `Rare` | `AchievementRarityStats` | Stats for the rare rarity tier. |
| `UltraRare` | `AchievementRarityStats` | Stats for the ultra-rare rarity tier. |
| `RareAndUltraRare` | `AchievementRarityStats` | Combined stats for the rare and ultra-rare tiers. |

## Library Summary Collections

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
| `BattleNetGames` | `ObservableCollection<GameAchievementSummary>` | Games with Battle.net achievements. |
| `EAGames` | `ObservableCollection<GameAchievementSummary>` | Games with EA achievements. |
| `XboxGames` | `ObservableCollection<GameAchievementSummary>` | Games with Xbox achievements. |
| `PSNGames` | `ObservableCollection<GameAchievementSummary>` | Games with PlayStation Network achievements. |
| `RetroAchievementsGames` | `ObservableCollection<GameAchievementSummary>` | Games with RetroAchievements data. |
| `RPCS3Games` | `ObservableCollection<GameAchievementSummary>` | Games tracked through RPCS3 integration. |
| `XeniaGames` | `ObservableCollection<GameAchievementSummary>` | Games tracked through Xenia integration. |
| `ShadPS4Games` | `ObservableCollection<GameAchievementSummary>` | Games tracked through ShadPS4 integration. |
| `ManualGames` | `ObservableCollection<GameAchievementSummary>` | Games using the manual provider. |

Sorting notes:

- `GameSummariesDesc` and `CompletedGamesDesc` sort by `LastUnlockDate` descending, then progress, then name.
- `GameSummariesAsc` and `CompletedGamesAsc` sort by `LastUnlockDate` ascending, then progress, then name.
- Provider lists sort by newest unlock first.
- Exophase-managed Battle.net and EA titles still flow into `BattleNetGames` and `EAGames` because grouping uses the effective platform key, not the Exophase provider key.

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

## Library Totals

| Path | Type | Meaning |
| --- | --- | --- |
| `TotalCommon` | `AchievementRarityStats` | Library-wide common tier stats. |
| `TotalUncommon` | `AchievementRarityStats` | Library-wide uncommon tier stats. |
| `TotalRare` | `AchievementRarityStats` | Library-wide rare tier stats. |
| `TotalUltraRare` | `AchievementRarityStats` | Library-wide ultra-rare tier stats. |
| `TotalRareAndUltraRare` | `AchievementRarityStats` | Library-wide combined rare + ultra-rare stats. |
| `TotalOverall` | `AchievementRarityStats` | Library-wide aggregate across all rarity-classified achievements. |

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
| `OpenAchievementWindow` | `ICommand` | Opens the detailed achievement view for this game. |
| `Common` | `AchievementRarityStats` | Per-game common tier stats. |
| `Uncommon` | `AchievementRarityStats` | Per-game uncommon tier stats. |
| `Rare` | `AchievementRarityStats` | Per-game rare tier stats. |
| `UltraRare` | `AchievementRarityStats` | Per-game ultra-rare tier stats. |
| `RareAndUltraRare` | `AchievementRarityStats` | Per-game combined rare + ultra-rare stats. |
| `Overall` | `AchievementRarityStats` | Per-game aggregate across all rarity-classified achievements. |

Notes:

- `OpenAchievementWindow` is per-item. It opens the detail view for that specific game, not the library overview.
- `Progress` is an integer. It is floored during summary creation, except a fully completed game is forced to `100`.
- `LastUnlockDate` can be `DateTime.MinValue` when the game has no recorded unlock time yet.
- Bind the nested stats members you need, for example `Common.Unlocked`, `RareAndUltraRare.Total`, or `Overall.Locked`.
- The shared summary type still carries legacy trophy bucket fields for compatibility, but those fields are intentionally omitted from the modern contract. Use the stats objects above in modern layouts.

## `AchievementDetail`

The items inside the per-game achievement lists and the global achievement lists are `AchievementDetail`.

These are the fields most themes use:

| Path | Type | Meaning |
| --- | --- | --- |
| `Name` | `string` | Display name. Alias for `DisplayName`. |
| `Description` | `string` | Description text. |
| `Unlocked` | `bool` | Unlock state. |
| `DateUnlocked` | `DateTime?` | Local unlock time. |
| `Icon` | `string` | Display icon path. |
| `UnlockedIconDisplay` | `string` | Explicit unlocked icon path. |
| `LockedIconDisplay` | `string` | Explicit locked icon path. |
| `Hidden` | `bool` | Raw hidden flag. |
| `Percent` | `double?` | Global unlock percent, normalized to `0-100`. |
| `HasRarity` | `bool` | `true` when rarity data exists. |
| `Rarity` | `RarityTier?` | Computed rarity tier. |
| `RarityText` | `string` | Short display label for rarity. |
| `Points` | `int?` | Provider point value, if available. |
| `ScaledPoints` | `int?` | Weighted points, currently used by RetroAchievements. |
| `ProgressNum` | `int?` | Current value for tracked progress achievements. |
| `ProgressDenom` | `int?` | Target value for tracked progress achievements. |
| `TrophyType` | `string` | Provider-specific trophy type, mainly PSN. |
| `IsCapstone` | `bool` | Marks a completion achievement. |
| `Game` | `Game` | Parent Playnite game. Mainly useful on library-wide lists. |
| `Game.Name` | `string` | Game title for library-wide lists. |

## Example

```xml
<TextBlock Text="{Binding SelectedGame.DisplayName}" />
<ProgressBar Maximum="{Binding AchievementCount}" Value="{Binding UnlockedCount}" />

<ItemsControl ItemsSource="{Binding GameSummariesDesc}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="{Binding Name}" />
                <TextBlock Text="{Binding RareAndUltraRare.Unlocked}" />
            </StackPanel>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```
