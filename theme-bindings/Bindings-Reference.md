This page lists every property, collection, command, and item type on the plugin's binding root for theme authors building `Achievement*` layouts.

Every path below is relative to the binding root described on [Theme Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings), so `{PluginSettings Plugin=PlayniteAchievements, Path=UnlockedCount}` reads `UnlockedCount`.
Paths written as `ModernTheme.*` exist only on that sub-object.
The sortable and filterable lists, their keys, option collections, and commands are documented once on [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

## Selected game

| Path | Type | Meaning |
| --- | --- | --- |
| `SelectedGame` | `SelectedGameBindingContext` | Theme-facing wrapper around the selected game. |
| `SelectedGame.Game` | `Game` | The raw Playnite `Game`. |
| `SelectedGame.Id` | `Guid` | Selected game id, or `Guid.Empty` with no selection. |
| `SelectedGame.Name` | `string` | Game name. |
| `SelectedGame.DisplayName` | `string` | Alias for `Name`. |
| `SelectedGame.CoverImage` | `string` | Raw Playnite cover path stored on the game. |
| `SelectedGame.BackgroundImage` | `string` | Raw Playnite background path stored on the game. |
| `SelectedGame.CoverImageObjectCached` | `string` | Full cover path. |
| `SelectedGame.CoverImageObject` | `string` | Alias for the full cover path. |
| `SelectedGame.DisplayBackgroundImageObject` | `string` | Full background path. |
| `SelectedGameCoverPath` | `string` | Root alias for the full cover path. |
| `SelectedGameBackgroundPath` | `string` | Root alias for the full background path. |

## Per-game values

| Path | Type | Meaning |
| --- | --- | --- |
| `HasAchievements` | `bool` | `true` when the selected game has tracked achievements. |
| `AchievementCount` | `int` | Total achievements for the selected game. |
| `UnlockedCount` | `int` | Unlocked achievements. |
| `LockedCount` | `int` | Locked achievements. |
| `ProgressPercentage` | `double` | Completion percent. |
| `IsCompleted` | `bool` | Provider-aware completion flag. |
| `Achievements` | `List<AchievementDetail>` | The selected game's achievements in the plugin's display order; the same list as `ModernTheme.AllAchievements`. |
| `AchievementDefaultOrder` | `List<AchievementDetail>` | Provider order, or the user's custom order when one exists. |
| `AchievementsNewestFirst` | `List<AchievementDetail>` | Newest unlock first. |
| `AchievementsOldestFirst` | `List<AchievementDetail>` | Oldest unlock first. |
| `AchievementsRarityAsc` | `List<AchievementDetail>` | Rarest first. |
| `AchievementsRarityDesc` | `List<AchievementDetail>` | Most common first. |
| `LatestAchievementData` | `AchievementDetail` | The most recently unlocked achievement, or `null` when nothing is unlocked. |
| `HasLatestAchievementData` | `bool` | `true` when `LatestAchievementData` is set. |
| `Common`, `Uncommon`, `Rare`, `UltraRare` | `AchievementRarityStats` | Per-tier stats for the selected game. |
| `RareAndUltraRare` | `AchievementRarityStats` | Combined rare and ultra-rare stats. |
| `TagStats` | `List<AchievementTagStats>` | One entry per tag carried by the selected game's achievements, in tag list order; hidden tags and tags without achievements are left out. |
| `ModernTheme.SelectedGameId` | `Guid?` | Selected game id, or `null` with no selection. |
| `ModernTheme.HasCustomAchievementOrder` | `bool` | `true` when the selected game has a custom achievement order. |
| `ModernTheme.AllAchievementDisplayItems` | `List<AchievementDisplayItem>` | Display-ready rows used by the shared modern controls. |
| `ModernTheme.SelectedGameSummary` | `GameSummaryItem` | Display-ready summary row for the selected game, or `null` without data. |

`DynamicAchievements` and `DynamicCategorySummaries` are the sortable and filterable views of the selected game and are documented on [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

## Static library lists

Each game collection holds `GameAchievementSummary` items.

| Path | Meaning |
| --- | --- |
| `GameSummariesDesc` | All tracked games with achievements, newest unlock first. |
| `GameSummariesAsc` | All tracked games with achievements, oldest unlock first. |
| `CompletedGamesDesc` | Completed games, newest unlock first. |
| `CompletedGamesAsc` | Completed games, oldest unlock first. |
| `SteamGames`, `GOGGames`, `EpicGames`, `BattleNetGames`, `EAGames`, `XboxGames`, `PSNGames`, `RetroAchievementsGames`, `AppleGames`, `GooglePlayGames`, `HoyoverseGames`, `UbisoftGames`, `RPCS3Games`, `XeniaGames`, `ShadPS4Games`, `GameJoltGames`, `RiotGames`, `FFXIVGames` | Games grouped by their effective `ProviderKey`, so Exophase-managed platform data and linked definitions that resolve to a platform appear under that platform. |
| `ManualGames` | Custom-tracked games whose linked definitions do not resolve to a platform. |

Each achievement list holds `AchievementDetail` items.

| Path | Meaning |
| --- | --- |
| `AllAchievementsUnlockDesc` | Every achievement across all games, newest unlock first. |
| `AllAchievementsUnlockAsc` | Every achievement across all games, oldest unlock first. |
| `AllAchievementsRarityAsc` | Every achievement across all games, rarest first. |
| `AllAchievementsRarityDesc` | Every achievement across all games, most common first. |
| `MostRecentUnlocks` | Recent unlocks, newest first. |
| `MostRecentUnlocksTop3`, `MostRecentUnlocksTop5`, `MostRecentUnlocksTop10` | The first 3, 5, or 10 items of `MostRecentUnlocks`. |
| `RarestRecentUnlocks` | Rare unlocks from the last 180 days. |
| `RarestRecentUnlocksTop3`, `RarestRecentUnlocksTop5`, `RarestRecentUnlocksTop10` | The first 3, 5, or 10 items of `RarestRecentUnlocks`. |

`DynamicGameSummaries` and `DynamicLibraryAchievements` are the sortable and filterable library views and are documented on [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

## Library totals and scores

| Path | Type | Meaning |
| --- | --- | --- |
| `TotalCommon`, `TotalUncommon`, `TotalRare`, `TotalUltraRare` | `AchievementRarityStats` | Library-wide per-tier stats. |
| `TotalRareAndUltraRare` | `AchievementRarityStats` | Library-wide combined rare and ultra-rare stats. |
| `TotalOverall` | `AchievementRarityStats` | Library-wide aggregate across all rarity-classified achievements. |
| `TotalTagStats` | `List<AchievementTagStats>` | Library-wide counts for the global tags; hidden tags and tags without achievements are left out. |
| `CollectorScore` | `int` | Library-wide Collection Score. |
| `CollectorLevel` | `int` | Collection level. |
| `CollectorLevelProgress` | `double` | Progress through the current Collection level, 0 to 100. |
| `CollectorRank` | `string` | Collection rank. |
| `CollectorMastery` | `int` | Completed Collection mastery passes. |
| `PrestigeScore` | `int` | Library-wide Prestige Score. |
| `PrestigeLevel` | `int` | Prestige level. |
| `PrestigeLevelProgress` | `double` | Progress through the current Prestige level, 0 to 100. |
| `PrestigeRank` | `string` | Prestige rank. |
| `PrestigeMastery` | `int` | Completed Prestige mastery passes. |
| `GamerscoreScore` | `int` | Library-wide Gamerscore from Xbox and Xenia games. |
| `GamerscoreTotal` | `int` | Points of every achievement in Xbox and Xenia games, unlocked or not. |
| `EpicXpScore` | `int` | Library-wide Epic XP. |
| `EpicXpTotal` | `int` | Points of every achievement in Epic games, unlocked or not. |
| `RetroPointsScore` | `int` | Library-wide RetroAchievements points from hardcore unlocks. |
| `RetroPointsTotal` | `int` | Points of every achievement in RetroAchievements games, unlocked or not. |
| `PointsScores` | `List<PointsScoreItem>` | Every points card with points to earn, most earned first; each item has `FamilyKey` (`string`, the platform key, with `Xbox` for Gamerscore and `PSN` for PlayStation Points), `Name` (`string`, the card name such as Gamerscore or PlayStation Points), `Score` (`int`, the points earned) and `Total` (`int`, the points of every achievement in the card's games, unlocked or not). |

Rank values are `Bronze5` to `Bronze1`, `Silver5` to `Silver1`, `Gold5` to `Gold1`, `Plat5` to `Plat1`, and `Master5` to `Master1`.
How each score is earned and where its ranks start is described on [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window).

## Commands

| Path | Meaning |
| --- | --- |
| `OpenAchievementWindow` | Opens the Overview window. |
| `OpenGameAchievementWindow` | Opens the View Achievements window for the selected game, or for a game passed as the parameter. |
| `OpenFullscreenAchievementWindow` | The same command instance as `OpenGameAchievementWindow`. |
| `OpenViewAchievementsWindow` | Opens the View Achievements window; accepts a game context or game id and falls back to the selected game. |
| `OpenManageAchievementsWindow` | Opens the Manage Achievements window; accepts a game context or game id and falls back to the selected game. |
| `SingleGameRefreshCommand` | Refreshes the selected game. |
| `RecentRefreshCommand` | Refreshes recently played games. |
| `FavoritesRefreshCommand` | Refreshes favorites. |
| `FullRefreshCommand` | Refreshes all configured sources. |
| `InstalledRefreshCommand` | Refreshes installed games. |
| `ToggleAchievementCapstoneCommand` | Adds the achievement passed as the parameter to its game's capstones, or removes it when it already is one. |
| `ToggleAchievementGoalCommand` | Adds the achievement passed as the parameter to its game's goal list, or removes it when it already is one. |

The two toggles need an achievement parameter, so outside the dynamic lists bind them from the root with `CommandParameter="{Binding}"`.
Items in `DynamicAchievements` and `DynamicLibraryAchievements` carry their own copies, listed under `AchievementDetail` below, which need no parameter.
The dynamic-list filter, sort, scope, and reset commands are documented on [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

## `GameAchievementSummary`

| Path | Type | Meaning |
| --- | --- | --- |
| `GameId` | `Guid` | Playnite game id. |
| `Name` | `string` | Game name, or the category label on category summary items. |
| `SortingName` | `string` | Playnite sorting name. |
| `Platform` | `string` | Source or platform label. |
| `ProviderKey` | `string` | Effective provider key, for example `BattleNet` for Exophase-managed Battle.net data. |
| `ProviderName` | `string` | Localized provider or platform display name. |
| `CoverImagePath` | `string` | Full path to the cover image, with icon fallback. |
| `CoverImageObject`, `CoverImageObjectCached` | `string` | Aliases for `CoverImagePath`. |
| `Progress` | `int` | Completion percent: 0 when nothing is unlocked, 100 only when everything is, values above 99 capped at 99, otherwise rounded half away from zero. |
| `IsCompleted` | `bool` | Provider-aware completion flag. |
| `LastUnlockDate` | `DateTime` | Most recent unlock time; `DateTime.MinValue` when none is recorded. |
| `LastPlayed` | `DateTime?` | The Playnite game's `LastActivity`. |
| `UnlockedCount` | `int` | Unlocked achievements. |
| `AchievementCount` | `int` | Total achievements. |
| `IsBaseCategory`, `IsDlcCategory`, `IsUpdateCategory`, `IsSubsetCategory` | `bool` | Category kind flags; set only on category summary items, and kinds combine, so a category that is both DLC and Update sets both `IsDlcCategory` and `IsUpdateCategory`. |
| `CategoryKind` | `string` | The category's kind, such as `Base`, or kinds joined with a pipe when they combine; `null` when it has none and on ordinary game summaries. |
| `Common`, `Uncommon`, `Rare`, `UltraRare` | `AchievementRarityStats` | Per-tier stats. |
| `RareAndUltraRare` | `AchievementRarityStats` | Combined rare and ultra-rare stats. |
| `Overall` | `AchievementRarityStats` | Aggregate across all rarity-classified achievements. |
| `OpenAchievementWindow`, `OpenViewAchievementsWindow` | `ICommand` | Open the View Achievements window for this game. |
| `OpenManageAchievementsWindow` | `ICommand` | Opens Manage Achievements for this game. |
| `SetDynamicAchievementsGameCommand` | `ICommand` | Points `DynamicAchievements` at this game. |
| `FilterDynamicGameSummariesByProviderCommand` | `ICommand` | Filters `DynamicGameSummaries` to this item's provider. |

Bind nested stats members directly, for example `Common.Unlocked` or `Overall.Total`.
The legacy trophy buckets on this type are listed on [Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings).

## `AchievementDetail`

| Path | Type | Meaning |
| --- | --- | --- |
| `ApiName` | `string` | Stable provider identifier. |
| `DisplayName` | `string` | Display name. |
| `Name` | `string` | Alias for `DisplayName`. |
| `Description` | `string` | Description text. |
| `Unlocked` | `bool` | Unlock state. |
| `IsUnlock` | `bool` | Alias for `Unlocked`. |
| `Hidden` | `bool` | Hidden flag. |
| `UnlockTimeUtc` | `DateTime?` | Unlock time in UTC. |
| `DateUnlocked` | `DateTime?` | Unlock time converted to local time. |
| `Icon` | `string` | Display icon path. |
| `IconDisplay`, `UnlockedIconDisplay` | `string` | Unlocked icon path resolved for display. |
| `LockedIconDisplay` | `string` | Locked icon path resolved for display. |
| `UnlockedIconPath`, `LockedIconPath` | `string` | Stored icon paths. |
| `GlobalPercentUnlocked` | `double?` | Global unlock percent, 0 to 100. |
| `Percent` | `double?` | Alias for `GlobalPercentUnlocked`. |
| `HasRarityPercent` | `bool` | `true` when a rarity percentage exists. |
| `RarityPercentValue` | `double` | `Percent`, or 0 when absent. |
| `Rarity` | `RarityTier` | `Common`, `Uncommon`, `Rare`, or `UltraRare`. |
| `RarityText` | `string` | Short rarity label. |
| `RarityDetailText` | `string` | Longer rarity label. |
| `RaritySortValue` | `double` | Sort key for rarity ordering. |
| `Points` | `int?` | Provider point value. |
| `ScaledPoints` | `int?` | Weighted points, used by RetroAchievements. |
| `CollectionScore` | `int` | Collection Score contribution. |
| `PrestigeScore` | `int` | Prestige Score contribution. |
| `ProgressNum`, `ProgressDenom` | `int?` | Current and target values for progress-tracked achievements. |
| `TrophyType` | `string` | Provider trophy type, mainly PSN. |
| `CategoryType` | `string` | The category kind and tag keys together, pipe-delimited. |
| `CategoryKind` | `string` | Kind of the achievement's category (`Base`, `DLC`, `Update`, `Subset`), pipe-delimited when kinds combine, or `null`. |
| `Tags` | `string` | Tag keys, pipe-delimited: built-in tags by name, such as `Missable`, and user tags as `u-` keys; also carries `Softcore` or `Hardcore` for RetroAchievements. |
| `TagsDisplay` | `string` | Names of the achievement's tags, comma-separated, without `Softcore` and `Hardcore`. |
| `CategoryTypeDisplay` | `string` | The kind and tag names together, comma-separated. |
| `Category` | `string` | Category label. |
| `ProviderCategory` | `string` | Category label as supplied by the provider. |
| `CategoryArtPath` | `string` | Full path to the category's art, or `null`. |
| `CategoryOrderIndex` | `int` | Position of the category in the game's category order. |
| `DefaultOrderIndex` | `int` | Position in the game's default order. |
| `IsCapstone` | `bool` | Effective capstone flag, covering manual and provider-assigned capstones. |
| `IsGoal` | `bool` | `true` while the user has this achievement pinned as a goal. |
| `GoalOrderIndex` | `int` | Position in the goal list, or `int.MaxValue` when not a goal. |
| `AchievementNote` | `string` | The user's note. |
| `IsCustom` | `bool` | `true` for a user-created achievement. |
| `IsFiltered` | `bool` | `true` when the user hid the achievement from views and counts. |
| `IsFilteredFromSummaries` | `bool` | `true` when the user excluded the achievement from summaries only. |
| `CleanCapturePath` | `string` | Full path to the clean unlock screenshot, or `null`. |
| `NotificationCapturePath` | `string` | Full path to the screenshot with the notification composited in, or `null`. |
| `FramedCapturePath` | `string` | Full path to the framed screenshot, or `null`. |
| `VideoCapturePath` | `string` | Full path to the unlock clip, or `null`. |
| `HasAnyCapture` | `bool` | `true` when any capture path is set. |
| `Game` | `Game` | Parent Playnite game. |
| `ProviderKey` | `string` | Effective provider key. |
| `SetDynamicAchievementsGameCommand` | `ICommand` | Points `DynamicAchievements` at this achievement's game. |
| `FilterDynamicLibraryAchievementsByProviderCommand` | `ICommand` | Filters `DynamicLibraryAchievements` to this achievement's provider. |
| `OpenViewAchievementsWindow`, `OpenManageAchievementsWindow` | `ICommand` | Open the window for this achievement's game. |
| `ToggleAchievementCapstoneCommand`, `ToggleAchievementGoalCommand` | `ICommand` | Toggle this achievement without a parameter. |

The six per-item commands are attached only to items in `DynamicAchievements` and `DynamicLibraryAchievements`; on every other list they are `null`.
Legacy aliases on this type are listed on [Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings).

## `AchievementRarityStats`

| Path | Type | Meaning |
| --- | --- | --- |
| `Total` | `int` | Achievements in the tier. |
| `Unlocked` | `int` | Unlocked achievements in the tier. |
| `UnLocked` | `int` | Alias for `Unlocked`. |
| `Locked` | `int` | Locked achievements in the tier. |
| `Stats` | `string` | Formatted `Unlocked / Total`. |

## `AchievementTagStats`

| Path | Type | Meaning |
| --- | --- | --- |
| `Key` | `string` | The tag key. |
| `Name` | `string` | The tag's display name. |
| `Color` | `string` | The tag's color as `#RRGGBB`, or `null` for a tag without one. |
| `HasColor` | `bool` | `true` when `Color` is set. |
| `Icon` | `string` | The tag's icon as a glyph of the `PlayAch.FontFamily.Icon` font, or `null` for a tag without one. |
| `HasIcon` | `bool` | `true` when `Icon` is set. |
| `Total` | `int` | Achievements carrying the tag. |
| `Unlocked` | `int` | Unlocked achievements carrying the tag. |
| `Locked` | `int` | Locked achievements carrying the tag. |
| `Stats` | `string` | Formatted `Unlocked / Total`. |

An achievement with several tags counts toward each of them.

## Friend item types

The friend lists on [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists) use three item types.
Each exposes `Key`, `Label`, and `Count`, so a friend list can feed a ComboBox directly.

`FriendSummaryItem` (items of `DynamicFriendSummaries` and `DynamicFriendScopeSummary`):

| Path | Type | Meaning |
| --- | --- | --- |
| `Key`, `Label`, `Count` | `string`, `string`, `int` | Friend scope key, `DisplayName`, and `UnlockedAchievementsCount`. |
| `DisplayName`, `AvatarPath` | `string` | Friend name and cached avatar path. |
| `ProviderKey`, `ProviderDisplayName`, `ProviderIconKey`, `ProviderColorHex` | `string` | The friend's provider. |
| `IsFavorite`, `IsMergedFriend` | `bool` | Favorite flag; `true` when several accounts are merged into one friend. |
| `SharedGamesCount`, `GamesWithUnlocksCount`, `CompletedGamesCount` | `int` | Game counts. |
| `UnlockedAchievementsCount`, `RecentUnlockCount` | `int` | Unlock counts. |
| `CommonCount`, `UncommonCount`, `RareCount`, `UltraRareCount` | `int` | Unlocks per rarity tier. |
| `TrophyPlatinumCount`, `TrophyGoldCount`, `TrophySilverCount`, `TrophyBronzeCount` | `int` | Unlocks per trophy type. |
| `TotalCommon`, `TotalUncommon`, `TotalRare`, `TotalUltraRare`, `TotalRareAndUltraRare`, `TotalOverall` | `AchievementRarityStats` | Whole-library stats for the friend. |
| `PlatinumTrophies`, `GoldTrophies`, `SilverTrophies`, `BronzeTrophies`, `TotalTrophies`, `CompletedGames` | `int` | Legacy-style trophy totals. |
| `CollectionScore`, `PrestigeScore`, `CollectionLevel`, `PrestigeLevel`, `CollectionMastery`, `PrestigeMastery` | `int` | Scores. |
| `LastUnlockUtc`, `LastUnlockLocal`, `LastRefreshedUtc`, `LastRefreshedLocal` | `DateTime?` | Timestamps. |
| `TotalPlaytimeMinutes`, `TotalPlaytimeText`, `CountsText` | `long`, `string`, `string` | Playtime and formatted counts. |
| `SetDynamicFriendScopeProviderCommand`, `SetDynamicFriendScopeUserCommand` | `ICommand` | Scope the friend lists to this friend's provider or to this friend. |

`FriendGameAchievementSummary` (items of `DynamicFriendGameSummaries`) derives from `GameAchievementSummary` and adds:

| Path | Type | Meaning |
| --- | --- | --- |
| `Key`, `Label`, `Count` | `string`, `string`, `int` | Friend game scope key, `GameName`, and `FriendUnlockedAchievementsCount`. |
| `GameName`, `ProviderGameKey`, `AppId` | `string`, `string`, `int` | Game identity on the provider. |
| `FriendCount`, `FriendsWithUnlocksCount` | `int` | Friends owning the game and friends with unlocks in it. |
| `UnlockedAchievementsCount`, `FriendUnlockedAchievementsCount`, `UniqueFriendUnlockedAchievementsCount` | `int` | Unlock counts. |
| `FriendCompletionPercent`, `FriendCompletionText` | `int`, `string` | Friend completion. |
| `LastFriendUnlockUtc`, `LastFriendUnlockLocal`, `LastFriendPlayedUtc`, `LastFriendPlayedLocal` | `DateTime?` | Timestamps. |
| `TotalFriendPlaytimeMinutes`, `TotalFriendPlaytimeText`, `AverageFriendPlaytimeMinutes`, `AverageFriendPlaytimeText` | `long`, `string` | Playtime. |
| `CollectionScore`, `CollectionScoreTotal`, `PrestigeScore`, `PrestigeScoreTotal`, `Points` | `int` | Scores and points. |
| `TrophyPlatinumCount`, `TrophyGoldCount`, `TrophySilverCount`, `TrophyBronzeCount` and the matching `*Total` | `int` | Trophy counts; `HasTrophyTypes` is `true` when the game has trophy types. |
| `SetDynamicFriendScopeProviderCommand`, `SetDynamicFriendScopeGameCommand` | `ICommand` | Scope the friend lists to this game's provider or to this game. |

`FriendAchievementDisplayItem` (items of `DynamicFriendAchievements`) derives from `AchievementDisplayItem`, which exposes `DisplayName`, `Description`, `Unlocked`, `UnlockTimeUtc`, `UnlockTimeLocal`, `IconPath`, `Rarity`, `GlobalPercentUnlocked`, `RarityDetailText`, `TrophyType`, `Points`, `CategoryKind`, `Tags`, `TagsDisplay` (tag names), `CategoryType` and `CategoryTypeDisplay` (kind and tags together, as keys and as names), `CategoryLabel`, `GameName`, `ProviderKey`, `FriendName`, `FriendAvatarPath`, and `FriendIsFavorite`, and adds:

| Path | Type | Meaning |
| --- | --- | --- |
| `UnlockedBySelf`, `SelfUnlockTimeUtc`, `SelfHasGameData` | `bool`, `DateTime?`, `bool` | Your own state for the same achievement. |
| `FriendUnlockTimeUtc`, `FriendUnlockTimeLocal` | `DateTime?` | The friend's unlock time. |
| `UnlockedForVisibility` | `bool` | Unlock state after the spoiler settings are applied. |
| `ShowUnlockDate`, `ShowLockedProgress` | `bool` | Row display flags. |
| `SetDynamicFriendScopeProviderCommand`, `SetDynamicFriendScopeUserCommand`, `SetDynamicFriendScopeGameCommand` | `ICommand` | Scope the friend lists to this row's provider, friend, or game. |
