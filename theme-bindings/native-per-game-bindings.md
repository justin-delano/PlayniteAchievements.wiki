This page covers the native per-game contract exposed on the `PluginSettings` root object.

Use these bindings for new `Achievement*` layouts and any new fullscreen work. The same values also exist under `Theme.*`, but root bindings are supported and documented here because that is what theme authors will actually use.

## Root Context

| Path | Type | Notes |
| --- | --- | --- |
| `SelectedGame` | `SelectedGameBindingContext` | Theme-facing selected game wrapper. |
| `SelectedGame.Id` | `Guid` | Selected game id. |
| `SelectedGame.Name` | `string` | Game name. |
| `SelectedGame.DisplayName` | `string` | Alias for `Name`. |
| `SelectedGame.CoverImageObjectCached` | `string` | Full cover path. |
| `SelectedGame.DisplayBackgroundImageObject` | `string` | Full background path. |
| `SelectedGameCoverPath` | `string` | Root alias for the cover path. |
| `SelectedGameBackgroundPath` | `string` | Root alias for the background path. |
| `OpenGameAchievementWindow` | `ICommand` | Opens the detailed achievement view for the selected game. |
| `OpenFullscreenAchievementWindow` | `ICommand` | Opens the selected game's fullscreen achievement window. |
| `SingleGameRefreshCommand` | `ICommand` | Refreshes achievement data for the selected game. |

`SelectedGame` is not the raw Playnite `Game` object. It is a small wrapper meant for theme bindings. If you need another selected-game field for native themes later, that can be added cleanly without touching legacy names.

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

## `AchievementRarityStats`

| Path | Type | Meaning |
| --- | --- | --- |
| `Total` | `int` | Total achievements in that tier. |
| `Unlocked` | `int` | Unlocked achievements in that tier. |
| `Locked` | `int` | Locked achievements in that tier. |
| `UnLocked` | `int` | Legacy alias for `Unlocked`. |
| `Stats` | `string` | Formatted value such as `4 / 10`. |

## `AchievementDetail` Items

The items inside `Achievements`, `AchievementsNewestFirst`, `AchievementsOldestFirst`, `AchievementsRarityAsc`, and `AchievementsRarityDesc` are `AchievementDetail`.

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
| `Points` | `int?` | Provider point value, if available. |
| `ScaledPoints` | `int?` | Weighted points, currently used by RetroAchievements. |
| `ProgressNum` | `int?` | Current value for tracked progress achievements. |
| `ProgressDenom` | `int?` | Target value for tracked progress achievements. |
| `TrophyType` | `string` | Provider-specific trophy type, mainly PSN. |
| `IsCapstone` | `bool` | Marks a completion achievement. |

## Example

```xml
<TextBlock Text="{Binding SelectedGame.DisplayName}" />
<ProgressBar Maximum="{Binding AchievementCount}" Value="{Binding UnlockedCount}" />
<ItemsControl ItemsSource="{Binding AchievementsNewestFirst}" />
```

