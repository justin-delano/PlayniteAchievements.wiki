# Legacy Per-Game Bindings

This page covers the legacy per-game contract exposed on the `PluginSettings` root object.

Use these bindings for legacy layouts, Aniki ReMake compatibility, and older `Plugin*` controls. Legacy names stay supported as-is.

## Shared Root Context

| Path | Type | Notes |
| --- | --- | --- |
| `SelectedGame.DisplayName` | `string` | Selected game title. |
| `SelectedGame.CoverImageObjectCached` | `string` | Full cover path. |
| `SelectedGame.DisplayBackgroundImageObject` | `string` | Full background path. |
| `SelectedGameCoverPath` | `string` | Root alias for the cover path. |
| `SelectedGameBackgroundPath` | `string` | Root alias for the background path. |
| `OpenGameAchievementWindow` | `ICommand` | Opens the detailed achievement view for the selected game. |
| `OpenFullscreenAchievementWindow` | `ICommand` | Opens the selected game's fullscreen achievement window. |
| `SingleGameRefreshCommand` | `ICommand` | Refreshes achievement data for the selected game. |

## Legacy Fields

| Path | Type | Meaning |
| --- | --- | --- |
| `HasData` | `bool` | Legacy selected-game flag. |
| `HasDataLegacy` | `bool` | Old inline compatibility flag. |
| `Total` | `int` | Total achievement count. |
| `Unlocked` | `int` | Number of unlocked achievements. |
| `Locked` | `int` | Number of locked achievements. |
| `Percent` | `double` | Completion percent. |
| `Is100Percent` | `bool` | `true` when the game is fully completed. |
| `ListAchievements` | `List<AchievementDetail>` | Legacy achievement list. |
| `ListAchUnlockDateAsc` | `List<AchievementDetail>` | Legacy list sorted by oldest unlock first. |
| `ListAchUnlockDateDesc` | `List<AchievementDetail>` | Legacy list sorted by newest unlock first. |
| `Common` | `AchievementRarityStats` | Shared rarity stats object. |
| `Uncommon` | `AchievementRarityStats` | Shared rarity stats object. |
| `Rare` | `AchievementRarityStats` | Shared rarity stats object. |
| `UltraRare` | `AchievementRarityStats` | Shared rarity stats object. |
| `NoCommon` | `AchievementRarityStats` | Legacy alias that currently points at `Uncommon`. Keep this as-is. |

## `AchievementDetail` Items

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
| `HasRarity` | `bool` | `true` when rarity data exists. |
| `Rarity` | `RarityTier?` | Computed rarity tier. |
| `GamerScore` | `int` | Compatibility score bucket used by some older fullscreen themes. |
| `Points` | `int?` | Provider point value, if available. |
| `ScaledPoints` | `int?` | Weighted points, currently used by RetroAchievements. |
| `ProgressNum` | `int?` | Current value for tracked progress achievements. |
| `ProgressDenom` | `int?` | Target value for tracked progress achievements. |
| `TrophyType` | `string` | Provider-specific trophy type, mainly PSN. |
| `IsCapstone` | `bool` | Marks a completion achievement. |

## Example

```xml
<TextBlock Text="{Binding SelectedGame.DisplayName}" />
<TextBlock Text="{Binding Unlocked}" />
<TextBlock Text="{Binding Total}" />
<ItemsControl ItemsSource="{Binding ListAchievements}" />
```
