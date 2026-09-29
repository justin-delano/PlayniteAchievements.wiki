This page covers the modern theme contract exposed on the `PluginSettings` root object and the `ModernTheme` runtime object.

Use these bindings for new `Achievement*` layouts. Most values have root aliases because that is what theme authors usually bind to. Modern-runtime-only values are documented with their `ModernTheme.*` path.

For new sortable or filterable theme UI, use [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists). They are the recommended path for provider, filter, sort, and game-selection ComboBoxes.

All existing static lists remain supported.

## Selected game context

| Path | Type | Meaning |
| --- | --- | --- |
| `SelectedGame` | `SelectedGameBindingContext` | Theme-facing selected game wrapper. |
| `SelectedGame.Game` | `Game` | Raw Playnite `Game` reference when the wrapper is not enough. |
| `SelectedGame.Id` | `Guid` | Selected game id. |
| `SelectedGame.Name` | `string` | Game name. |
| `SelectedGame.DisplayName` | `string` | Alias for `Name`. |
| `SelectedGame.CoverImage` | `string` | Raw Playnite cover path stored on the game. |
| `SelectedGame.BackgroundImage` | `string` | Raw Playnite background path stored on the game. |
| `SelectedGame.CoverImageObjectCached` | `string` | Full cover path. |
| `SelectedGame.CoverImageObject` | `string` | Legacy alias for the full cover path. |
| `SelectedGame.DisplayBackgroundImageObject` | `string` | Full background path. |
| `SelectedGameCoverPath` | `string` | Root alias for the cover path. |
| `SelectedGameBackgroundPath` | `string` | Root alias for the background path. |

`SelectedGame` is not the raw Playnite `Game` object. It is a small wrapper meant for theme bindings, but it exposes the raw object at `SelectedGame.Game` when you need it.

## Commands

| Path | Type | Meaning |
| --- | --- | --- |
| `OpenGameAchievementWindow` | `ICommand` | Opens the View Achievements window for the selected game. |
| `OpenFullscreenAchievementWindow` | `ICommand` | Opens the selected game's fullscreen View Achievements window. |
| `OpenViewAchievementsWindow` | `ICommand` | Opens the View Achievements window. Accepts a game context or game id; falls back to the selected game. |
| `OpenManageAchievementsWindow` | `ICommand` | Opens the Manage Achievements window. Accepts a game context or game id; falls back to the selected game. |
| `ToggleAchievementCapstoneCommand` | `ICommand` | Adds the given achievement to its game's capstones, or drops it when it is already one. A capstone belongs to its own achievement's category, so adding one displaces whatever stood for that category before and leaves the other categories' capstones alone. Requires an achievement context. |
| `ToggleAchievementGoalCommand` | `ICommand` | Adds the given achievement to its game's goal list, or removes it when it is already a goal. Requires an achievement context. |
| `SingleGameRefreshCommand` | `ICommand` | Refreshes achievement data for the selected game. |
| `OpenAchievementWindow` | `ICommand` | Opens the Overview achievement window. |
| `RecentRefreshCommand` | `ICommand` | Refreshes recently played games. |
| `FavoritesRefreshCommand` | `ICommand` | Refreshes favorites. |
| `FullRefreshCommand` | `ICommand` | Refreshes all configured sources. |
| `InstalledRefreshCommand` | `ICommand` | Refreshes installed games. |
| `SetDynamicAchievementsGameCommand` | `ICommand` | Changes the selected-game dynamic achievement list game. Accepts a game id key from `DynamicAchievementGameOptions`. |
| `SetDynamicAchievementsFilterCommand` | `ICommand` | Changes the selected-game dynamic list filter. Accepts achievement filter keys or combined filter keys. |
| `SetDynamicAchievementsCategoryTypeFilterCommand` | `ICommand` | Changes the selected-game dynamic list category type facet. Accepts `All` or a category type key. |
| `SetDynamicAchievementsCategoryLabelFilterCommand` | `ICommand` | Changes the selected-game dynamic list category label facet. Accepts `All` or a category label present in the current game. |
| `SortDynamicAchievementsCommand` | `ICommand` | Changes the selected-game dynamic list sort. Accepts selected-game achievement sort keys. |
| `SetDynamicAchievementsSortDirectionCommand` | `ICommand` | Changes the selected-game dynamic list direction. Accepts `Ascending` or `Descending`. |
| `FilterDynamicLibraryAchievementsByProviderCommand` | `ICommand` | Filters the dynamic all-game achievement list by provider. Accepts `All` or an effective provider key such as `Steam`, `Epic`, `GOG`, `BattleNet`, `EA`, `Xbox`, `PSN`, `RetroAchievements`, `Apple`, `GooglePlay`, `Ubisoft`, `Hoyoverse`, `RPCS3`, `Xenia`, `ShadPS4`, or `Manual`. |
| `SetDynamicLibraryAchievementsFilterCommand` | `ICommand` | Changes the dynamic all-game achievement list filter. Accepts achievement filter keys or combined filter keys. |
| `SetDynamicLibraryAchievementsCategoryTypeFilterCommand` | `ICommand` | Changes the dynamic all-game achievement list category type facet. Accepts `All` or a category type key. |
| `SortDynamicLibraryAchievementsCommand` | `ICommand` | Changes the dynamic library-achievement sort. Accepts library achievement sort keys. |
| `SetDynamicLibraryAchievementsSortDirectionCommand` | `ICommand` | Changes the dynamic library-achievement direction. Accepts `Ascending` or `Descending`. |
| `SetDynamicFriendAchievementsCategoryTypeFilterCommand` | `ICommand` | Changes the dynamic friend achievement list category type facet. Accepts `All` or a category type key. |
| `FilterDynamicGameSummariesByProviderCommand` | `ICommand` | Filters the dynamic Game Summaries list by provider. Accepts `All` or an effective provider key such as `Steam`, `Epic`, `GOG`, `BattleNet`, `EA`, `Xbox`, `PSN`, `RetroAchievements`, `Apple`, `GooglePlay`, `Ubisoft`, `Hoyoverse`, `RPCS3`, `Xenia`, `ShadPS4`, or `Manual`. |
| `SetDynamicGameSummariesFilterCommand` | `ICommand` | Changes the dynamic Game Summaries filter. Accepts game summary filter keys or combined filter keys. |
| `SortDynamicGameSummariesCommand` | `ICommand` | Changes the dynamic Game Summaries sort. Accepts game summary sort keys. |
| `SetDynamicGameSummariesSortDirectionCommand` | `ICommand` | Changes the dynamic Game Summaries direction. Accepts `Ascending` or `Descending`. |
| `SetDynamicCategorySummariesFilterCommand` | `ICommand` | Changes the dynamic Category Summaries filter. Accepts `All`, `Completed`, or `Incomplete`. |
| `SortDynamicCategorySummariesCommand` | `ICommand` | Changes the dynamic Category Summaries sort. Accepts `Default`, `Name`, or `Progress`. |
| `SetDynamicCategorySummariesSortDirectionCommand` | `ICommand` | Changes the dynamic Category Summaries direction. Accepts `Ascending` or `Descending`. |
| `ResetDynamicAchievementsCommand` | `ICommand` | Resets the selected-game dynamic list to its default keys. |
| `ResetDynamicLibraryAchievementsCommand` | `ICommand` | Resets the dynamic all-game achievement list to its default keys. |
| `ResetDynamicGameSummariesCommand` | `ICommand` | Resets the dynamic Game Summaries list to its default keys. |
| `ResetDynamicCategorySummariesCommand` | `ICommand` | Resets the dynamic Category Summaries list to its default keys. |

### Capstone and goal toggles

`ToggleAchievementCapstoneCommand` and `ToggleAchievementGoalCommand` are the only commands that write user data rather than change what a view shows, so they behave differently from the filter and sort commands above.

Items in `DynamicAchievements` and `DynamicLibraryAchievements` carry their own copy of both commands, so inside those item templates you bind them with no `CommandParameter`:

```xml
<Button Content="Set as capstone"
        Command="{Binding ToggleAchievementCapstoneCommand}" />
<Button Content="Set as goal"
        Command="{Binding ToggleAchievementGoalCommand}" />
```

A context menu declared inline on the row inherits the row's `DataContext` and binds the same way. A context menu declared as a shared resource does not, so it has to reach through the placement target:

```xml
<ContextMenu x:Key="AchievementRowMenu">
  <MenuItem Header="Set as capstone"
            IsCheckable="True"
            IsChecked="{Binding PlacementTarget.DataContext.IsCapstone,
                        RelativeSource={RelativeSource AncestorType=ContextMenu}, Mode=OneWay}"
            Command="{Binding PlacementTarget.DataContext.ToggleAchievementCapstoneCommand,
                      RelativeSource={RelativeSource AncestorType=ContextMenu}}" />
</ContextMenu>
```

Notes:

- Only the two dynamic lists carry per-item commands. In any other achievement list, bind the command from the settings root and pass the achievement explicitly with `CommandParameter="{Binding}"`, or the binding silently resolves to nothing.
- Bind `IsCapstone` and `IsGoal` for check state. `IsCapstone` is the effective value, so it already accounts for both a manual capstone and a provider-assigned one.
- A game holds one capstone per category rather than a single capstone. The toggle adds this achievement to that set or drops it, and adding displaces only the capstone that stood for this achievement's own category, so a checked row elsewhere in the list can stay checked. The first capstone edit on a game copies the provider's capstones into the game's stored data, and the stored set is what the toggle reads and writes from then on.
- The goal toggle is ignored on unlocked achievements, because unlocking retires a goal. Gate the control on `Unlocked` so it does not present a dead action.
- Both toggles are ignored on friend achievement rows, which describe someone else's progress.
- The toggle writes to disk and the theme lists are rebuilt afterwards, so a row repaints shortly after the click rather than instantly. Changes are coalesced, so a burst of toggles repaints once.
- In Fullscreen, controller navigation reaches controls laid out in the view. Playnite drives input for theme-hosted content, so a pop-up context menu is not guaranteed to be reachable with a gamepad; prefer in-layout buttons or a toggled panel when targeting controller use.

## Per-game fields

| Path | Type | Meaning |
| --- | --- | --- |
| `HasAchievements` | `bool` | `true` when the selected game has tracked achievements. |
| `AchievementCount` | `int` | Total achievement count for the selected game. |
| `UnlockedCount` | `int` | Number of unlocked achievements. |
| `LockedCount` | `int` | Number of locked achievements. |
| `ProgressPercentage` | `double` | Completion percent for the selected game. |
| `IsCompleted` | `bool` | Provider-aware completion flag. |
| `Achievements` | `List<AchievementDetail>` | Canonical selected-game list used by default modern and legacy views. Uses custom order when configured; otherwise uses the plugin's default selected-game sort. |
| `AchievementDefaultOrder` | `List<AchievementDetail>` | Preserved source order for the selected game. This is provider order unless game custom data defines a custom order. |
| `AchievementsNewestFirst` | `List<AchievementDetail>` | Sorted by newest unlock first. |
| `LatestAchievementData` | `AchievementDetail` | The selected game's most recently unlocked achievement. Unlike the head of `AchievementsNewestFirst`, pinned goals do not take precedence. `null` when nothing is unlocked. |
| `HasLatestAchievementData` | `bool` | `true` when `LatestAchievementData` is set. |
| `AchievementsOldestFirst` | `List<AchievementDetail>` | Sorted by oldest unlock first. |
| `AchievementsRarityAsc` | `List<AchievementDetail>` | Sorted by rarest first. |
| `AchievementsRarityDesc` | `List<AchievementDetail>` | Sorted by most common first. |
| `Common` | `AchievementRarityStats` | Stats for the common rarity tier. |
| `Uncommon` | `AchievementRarityStats` | Stats for the uncommon rarity tier. |
| `Rare` | `AchievementRarityStats` | Stats for the rare rarity tier. |
| `UltraRare` | `AchievementRarityStats` | Stats for the ultra-rare rarity tier. |
| `RareAndUltraRare` | `AchievementRarityStats` | Combined stats for the rare and ultra-rare tiers. |

## Latest unlocked achievement

The `AchievementCompactLatest` element shows `LatestAchievementData` as a single compact icon.
It carries the same rarity glow, hardcore border, tooltip, and click-to-open behavior as the compact lists, and its glow follows the Compact Unlocked List's rarity glow setting.
It has no enable setting of its own, and it collapses to nothing when the selected game has no unlocked achievement.
The icon sizes itself to the height the theme gives the `ContentControl`, minus a 4px margin on each side, with a minimum of 16px.
When the height is unconstrained, the icon is 48px.

The element renders only the icon, so the theme lays out the name, description, or date beside it from the `LatestAchievementData` members listed under [`AchievementDetail`](#achievementdetail), such as `DisplayName` (aliased as `Name`), `Description`, `DateUnlocked`, and `RarityText`.
This example builds a Steam-style latest-unlock panel and hides it when nothing is unlocked:

```xml
<Grid>
    <Grid.Style>
        <Style TargetType="Grid">
            <Style.Triggers>
                <DataTrigger Binding="{Binding HasLatestAchievementData}" Value="False">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </Grid.Style>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>

    <ContentControl x:Name="PlayniteAchievements_AchievementCompactLatest"
                    Grid.Column="0"
                    Height="64" />

    <StackPanel Grid.Column="1" VerticalAlignment="Center" Margin="8,0,0,0">
        <TextBlock Text="{Binding LatestAchievementData.DisplayName}" />
        <TextBlock Text="{Binding LatestAchievementData.Description}" TextWrapping="Wrap" />
    </StackPanel>
</Grid>
```

## ModernTheme-only fields

These are exposed under `ModernTheme.*`, not as root aliases.

| Path | Type | Meaning |
| --- | --- | --- |
| `ModernTheme.SelectedGameId` | `Guid?` | Selected game id, or `null` when no game is selected. |
| `ModernTheme.HasCustomAchievementOrder` | `bool` | `true` when the selected game has a custom achievement order. |
| `ModernTheme.AllAchievementDisplayItems` | `List<AchievementDisplayItem>` | Display-ready achievement rows used internally by the shared modern controls. Bind to `Achievements` or `DynamicAchievements` for normal theme layouts. |
| `ModernTheme.SelectedGameSummary` | `GameSummaryItem` | Display-ready summary row for the selected game, used by the shared `AchievementDataGrid` control's game summary header row. `null` when the selected game has no achievement data. |

The shared `AchievementDataGrid` element renders a game summary header row above the achievement grid whenever the selected game has achievement data, mirroring the View Achievements window's top summary row. Existing theme XAML needs no changes; the row's appearance and columns are configured on the Achievement Grid page in [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display).

The element's control bar also carries the same **Compare** dropdown as the Overview's selected-game grid, placed just ahead of the Unlocked/Locked/Hidden toggles, scoped to the theme's selected game and shown when friends features are enabled and at least one friend has cached achievement data for that game.
While a comparison is active, each Unlocked cell stacks two rows: your own cached avatar for that achievement's provider next to your unlock date, and the compare friend's avatar next to theirs (or a dimmed Locked label), with a tooltip over the cell naming both sides. A side with no cached avatar leaves its circle blank rather than collapsing it, so the rows stay aligned.

Selected-game order notes:

- `Achievements` is the plugin's default selected-game display order.
- `AchievementDefaultOrder` preserves provider order, or the user's custom per-game order when one exists.
- `DynamicAchievements` with `SortKey = Default` resolves to `AchievementDefaultOrder`.
- Shared modern controls whose default sort mode is `None` also preserve their source order, so binding them to `AchievementDefaultOrder` or default-sorted `DynamicAchievements` keeps provider/custom order intact.

## Dynamic selected-game achievement view

These bindings expose one binding-first list for the selected game. For ComboBox examples, option collections, writable keys, and the complete key list, see [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

| Path | Type | Meaning |
| --- | --- | --- |
| `DynamicAchievements` | `List<AchievementDetail>` | Dynamic selected-game achievement list. `Default` resolves to `AchievementDefaultOrder` (provider/custom order), not the canonical `Achievements` list. |
| `DynamicAchievementsFilterKey` | `string` | Current filter key or combined filter key. |
| `DynamicAchievementsFilterLabel` | `string` | Localized label for the current filter key. |
| `DynamicAchievementsCategoryLabelFilterKey` | `string` | Current category label filter: `All` or a category label of the current game. |
| `DynamicAchievementsCategoryLabelFilterLabel` | `string` | Localized label for the current category label filter. |
| `DynamicAchievementsSortKey` | `string` | Current selected-game achievement sort key. |
| `DynamicAchievementsSortLabel` | `string` | Localized label for the current sort key. |
| `DynamicAchievementsSortDirectionKey` | `string` | Current direction key: `Ascending` or `Descending`. |
| `DynamicAchievementsSortDirectionLabel` | `string` | Localized label for the current direction key. |

Default state:

- `DynamicAchievementsFilterKey = All`
- `DynamicAchievementsCategoryLabelFilterKey = All`
- `DynamicAchievementsSortKey = Default`
- `DynamicAchievementsSortDirectionKey = Descending`

Notes:

- `DynamicAchievementsSortDirectionKey` is stored even when `DynamicAchievementsSortKey = Default`, but direction does not affect the list until the sort key changes to `UnlockTime` or `Rarity`.
- `DynamicAchievementsCategoryLabelFilterKey` only accepts labels present in the current game; other values are rejected, and the key resets to `All` when the selected game changes to a game that lacks the label.
- The category label facet is applied on top of, but is not part of, the combined filter expression in `DynamicAchievementsFilterKey`. Its data-driven options live in `DynamicAchievementCategoryLabelFilterOptions`, documented on [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).
- The writable grouped filter keys and option collections are documented on [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

## Library summary collections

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
| `AppleGames` | `ObservableCollection<GameAchievementSummary>` | Games with Apple achievements. |
| `GooglePlayGames` | `ObservableCollection<GameAchievementSummary>` | Games with Google Play achievements. |
| `UbisoftGames` | `ObservableCollection<GameAchievementSummary>` | Games with Ubisoft achievements. |
| `HoyoverseGames` | `ObservableCollection<GameAchievementSummary>` | Games with HoYoverse achievements. |
| `RPCS3Games` | `ObservableCollection<GameAchievementSummary>` | Games tracked through RPCS3 integration. |
| `XeniaGames` | `ObservableCollection<GameAchievementSummary>` | Games tracked through Xenia integration. |
| `ShadPS4Games` | `ObservableCollection<GameAchievementSummary>` | Games tracked through ShadPS4 integration. |
| `GameJoltGames` | `ObservableCollection<GameAchievementSummary>` | Games with Game Jolt achievements. |
| `FFXIVGames` | `ObservableCollection<GameAchievementSummary>` | Games with Final Fantasy XIV achievements. |
| `ManualGames` | `ObservableCollection<GameAchievementSummary>` | Games using the manual provider whose link does not resolve to a platform. |

Sorting notes:

- `GameSummariesDesc` and `CompletedGamesDesc` sort by `LastUnlockDate` descending, then progress, then name.
- `GameSummariesAsc` and `CompletedGamesAsc` sort by `LastUnlockDate` ascending, then progress, then name.
- Provider lists sort by newest unlock first.
- Exophase-managed Battle.net, EA, Google Play, Apple, and Ubisoft titles still flow into `BattleNetGames`, `EAGames`, `GooglePlayGames`, `AppleGames`, and `UbisoftGames` because grouping uses the effective platform key, not the Exophase provider key.
- Manually tracked games flow into the platform collection their link resolves to, for example `SteamGames` for a Steam manual link. Only manual games without a resolvable platform stay in `ManualGames`.

## Dynamic library achievement view

These bindings expose one binding-first all-game achievement list. For ComboBox examples, option collections, writable keys, and the complete key list, see [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

| Path | Type | Meaning |
| --- | --- | --- |
| `DynamicLibraryAchievements` | `List<AchievementDetail>` | Dynamic all-game achievement list. |
| `DynamicLibraryAchievementsProviderKey` | `string` | Current provider filter key: `All` or an effective provider key. |
| `DynamicLibraryAchievementsProviderLabel` | `string` | Localized label for the current provider filter. |
| `DynamicLibraryAchievementsFilterKey` | `string` | Current filter key or combined filter key. |
| `DynamicLibraryAchievementsFilterLabel` | `string` | Localized label for the current filter key. |
| `DynamicLibraryAchievementsSortKey` | `string` | Current library achievement sort key. |
| `DynamicLibraryAchievementsSortLabel` | `string` | Localized label for the current sort key. |
| `DynamicLibraryAchievementsSortDirectionKey` | `string` | Current direction key: `Ascending` or `Descending`. |
| `DynamicLibraryAchievementsSortDirectionLabel` | `string` | Localized label for the current direction key. |

Default state:

- `DynamicLibraryAchievementsProviderKey = All`
- `DynamicLibraryAchievementsFilterKey = All`
- `DynamicLibraryAchievementsSortKey = UnlockTime`
- `DynamicLibraryAchievementsSortDirectionKey = Descending`

Heavy-list note:

- `DynamicLibraryAchievements` is built from the same heavy library achievement lists as `AllAchievementsUnlockAsc`, `AllAchievementsUnlockDesc`, `AllAchievementsRarityAsc`, and `AllAchievementsRarityDesc`.
- Themes should still behave when the list is temporarily empty during lightweight overview refreshes.
- The writable grouped filter keys and option collections are documented on [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

## Dynamic game summary view

These bindings expose one binding-first Game Summaries list. For ComboBox examples, option collections, writable keys, and the complete key list, see [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

| Path | Type | Meaning |
| --- | --- | --- |
| `DynamicGameSummaries` | `ObservableCollection<GameAchievementSummary>` | Dynamic Game Summaries list. |
| `DynamicGameSummariesProviderKey` | `string` | Current provider filter key: `All` or an effective provider key. |
| `DynamicGameSummariesProviderLabel` | `string` | Localized label for the current provider filter. |
| `DynamicGameSummariesFilterKey` | `string` | Current filter key or combined filter key. |
| `DynamicGameSummariesFilterLabel` | `string` | Localized label for the current filter key. |
| `DynamicGameSummariesSortKey` | `string` | Current Game Summaries sort key. |
| `DynamicGameSummariesSortLabel` | `string` | Localized label for the current sort key. |
| `DynamicGameSummariesSortDirectionKey` | `string` | Current direction key: `Ascending` or `Descending`. |
| `DynamicGameSummariesSortDirectionLabel` | `string` | Localized label for the current direction key. |

Default state:

- `DynamicGameSummariesProviderKey = All`
- `DynamicGameSummariesFilterKey = All`
- `DynamicGameSummariesSortKey = LastUnlock`
- `DynamicGameSummariesSortDirectionKey = Descending`

## Dynamic category summary view

These bindings expose a per-category rollup of the selected game's achievements as `GameAchievementSummary` items, so existing game card templates render category cards unchanged. For ComboBox examples, option collections, writable keys, and the complete key list, see [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

| Path | Type | Meaning |
| --- | --- | --- |
| `DynamicCategorySummaries` | `ObservableCollection<GameAchievementSummary>` | One summary item per distinct category label of the selected game. |
| `HasCategorySummaries` | `bool` | `false` (with an empty list) when the selected game has fewer than two distinct category labels. |
| `DynamicCategorySummariesFilterKey` | `string` | Current filter key: `All`, `Completed`, or `Incomplete`. |
| `DynamicCategorySummariesFilterLabel` | `string` | Localized label for the current filter key. |
| `DynamicCategorySummariesSortKey` | `string` | Current sort key: `Default`, `Name`, or `Progress`. |
| `DynamicCategorySummariesSortLabel` | `string` | Localized label for the current sort key. |
| `DynamicCategorySummariesSortDirectionKey` | `string` | Current direction key: `Ascending` or `Descending`. |
| `DynamicCategorySummariesSortDirectionLabel` | `string` | Localized label for the current direction key. |

Default state:

- `DynamicCategorySummariesFilterKey = All`
- `DynamicCategorySummariesSortKey = Default`
- `DynamicCategorySummariesSortDirectionKey = Descending`

Notes:

- On each item, `Name` is the localized category label and `CoverImagePath` is the category's art when it has any, falling back to the shared game cover or icon.
- Each item also exposes the `IsBaseCategory`, `IsDlcCategory`, `IsSubsetCategory`, and `IsUpdateCategory` booleans, so a card can trigger on its category type without string-matching the localized `Name`. Exactly one is `true` per card when the category has a group-based type; all are `false` for a category with no group membership.
- `Progress`, the trophy bucket counts, the rarity stats objects, `IsCompleted`, `UnlockedCount`, and `AchievementCount` describe only that category's achievements.
- `OpenAchievementWindow` opens the game's achievement window.
- The `Default` sort key preserves the game's custom category order regardless of direction.

## Dynamic friend views

These bindings expose the friend surface: a friend list, a per-friend game summary list, and a per-friend-game achievement list, all driven by a shared three-level scope (provider, then friend, then game). Reading any friend binding builds the friend runtime state on demand, so themes that never bind friend data pay no cost. For ComboBox examples, option collections, filter/sort key vocabularies, and the complete command list, see [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists).

Friend scope:

| Path | Type | Meaning |
| --- | --- | --- |
| `DynamicFriendScopeProviderKey` | `string` | Current provider scope key: `All` or a provider key. |
| `DynamicFriendScopeProviderLabel` | `string` | Localized label for the current provider scope. |
| `DynamicFriendScopeUserKey` | `string` | Current friend scope key: `All` or a friend user key. |
| `DynamicFriendScopeUserLabel` | `string` | Localized label for the current friend scope. |
| `DynamicFriendScopeGameKey` | `string` | Current friend game scope key: `All` or a game key. |
| `DynamicFriendScopeGameLabel` | `string` | Localized label for the current friend game scope. |
| `DynamicFriendScopeSummary` | `FriendSummaryItem` | The currently scoped friend as a single item for a whole-library rollup, or `null` in the all-friends scope. |

All three scope keys default to `All`.

Friend lists:

| Path | Type | Meaning |
| --- | --- | --- |
| `DynamicFriendSummaries` | `ObservableCollection<FriendSummaryItem>` | Friends within the provider scope. Friends marked favorite are pinned ahead of non-favorites under every sort key and direction. |
| `DynamicFriendGameSummaries` | `ObservableCollection<FriendGameAchievementSummary>` | Games for the scoped friend, or the aggregate across friends when no single friend is scoped. |
| `DynamicFriendAchievements` | `ObservableCollection<FriendAchievementDisplayItem>` | Achievements for the scoped friend and game. |

Friend summary keys:

| Path | Type | Meaning |
| --- | --- | --- |
| `DynamicFriendSummariesFilterKey` | `string` | Current filter key or combined filter key. |
| `DynamicFriendSummariesFilterLabel` | `string` | Localized label for the current filter key. |
| `DynamicFriendSummariesLastUnlockFilterKey` | `string` | Last-unlock facet: `All`, `HasLastUnlock`, or `NoLastUnlock`. |
| `DynamicFriendSummariesSortKey` | `string` | Current friend summary sort key. |
| `DynamicFriendSummariesSortLabel` | `string` | Localized label for the current sort key. |
| `DynamicFriendSummariesSortDirectionKey` | `string` | Current direction key: `Ascending` or `Descending`. |
| `DynamicFriendSummariesSortDirectionLabel` | `string` | Localized label for the current direction key. |

Default state: filter `All`, sort `LastUnlock`, direction `Descending`.

Friend game summary keys:

| Path | Type | Meaning |
| --- | --- | --- |
| `DynamicFriendGameSummariesFilterKey` | `string` | Current filter key or combined filter key. |
| `DynamicFriendGameSummariesFilterLabel` | `string` | Localized label for the current filter key. |
| `DynamicFriendGameSummariesProgressFilterKey` | `string` | Progress facet key. |
| `DynamicFriendGameSummariesActivityFilterKey` | `string` | Activity facet key. |
| `DynamicFriendGameSummariesSortKey` | `string` | Current friend game summary sort key. |
| `DynamicFriendGameSummariesSortLabel` | `string` | Localized label for the current sort key. |
| `DynamicFriendGameSummariesSortDirectionKey` | `string` | Current direction key: `Ascending` or `Descending`. |
| `DynamicFriendGameSummariesSortDirectionLabel` | `string` | Localized label for the current direction key. |

Default state: filter `All`, sort `LastUnlock`, direction `Descending`. This list reuses the game summary filter and sort key vocabularies.

Friend achievement keys:

| Path | Type | Meaning |
| --- | --- | --- |
| `DynamicFriendAchievementsFilterKey` | `string` | Current filter key or combined filter key. |
| `DynamicFriendAchievementsFilterLabel` | `string` | Localized label for the current filter key. |
| `DynamicFriendAchievementsStatusFilterKey` | `string` | Status facet key. |
| `DynamicFriendAchievementsProgressFilterKey` | `string` | Progress facet key. |
| `DynamicFriendAchievementsRarityFilterKey` | `string` | Rarity facet key. |
| `DynamicFriendAchievementsTrophyFilterKey` | `string` | Trophy facet key. |
| `DynamicFriendAchievementsCategoryTypeFilterKey` | `string` | Category type facet key. |
| `DynamicFriendAchievementsCustomizationFilterKey` | `string` | Customization facet key. |
| `DynamicFriendAchievementsSortKey` | `string` | Current friend achievement sort key. |
| `DynamicFriendAchievementsSortLabel` | `string` | Localized label for the current sort key. |
| `DynamicFriendAchievementsSortDirectionKey` | `string` | Current direction key: `Ascending` or `Descending`. |
| `DynamicFriendAchievementsSortDirectionLabel` | `string` | Localized label for the current direction key. |

Default state: filter `All`, sort `UnlockTime`, direction `Descending`. This list reuses the library achievement filter and sort key vocabularies and has no category label facet.

`ResetDynamicFriendScopeCommand` resets the scope. Unlike the other dynamic views, the friend lists expose no per-list default-key properties or per-list reset commands.

## Global achievement lists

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

## Library totals

| Path | Type | Meaning |
| --- | --- | --- |
| `TotalCommon` | `AchievementRarityStats` | Library-wide common tier stats. |
| `TotalUncommon` | `AchievementRarityStats` | Library-wide uncommon tier stats. |
| `TotalRare` | `AchievementRarityStats` | Library-wide rare tier stats. |
| `TotalUltraRare` | `AchievementRarityStats` | Library-wide ultra-rare tier stats. |
| `TotalRareAndUltraRare` | `AchievementRarityStats` | Library-wide combined rare + ultra-rare stats. |
| `TotalOverall` | `AchievementRarityStats` | Library-wide aggregate across all rarity-classified achievements. |

## Library scores

| Path | Type | Meaning |
| --- | --- | --- |
| `CollectorScore` | `int` | Library-wide Collection Score. |
| `CollectorLevel` | `int` | Collection level, counting on past 250 across mastery passes. |
| `CollectorLevelProgress` | `double` | Progress through the current Collection level, 0 to 100. |
| `CollectorRank` | `string` | Collection rank within the current pass, from `Bronze5` to `Master1`. |
| `CollectorMastery` | `int` | Completed Collection mastery passes, 0 before level 250. |
| `PrestigeScore` | `int` | Library-wide Prestige Score. |
| `PrestigeLevel` | `int` | Prestige level, counting on past 250 across mastery passes. |
| `PrestigeLevelProgress` | `double` | Progress through the current Prestige level, 0 to 100. |
| `PrestigeRank` | `string` | Prestige rank within the current pass, from `Bronze5` to `Master1`. |
| `PrestigeMastery` | `int` | Completed Prestige mastery passes, 0 before level 250. |

Each score climbs a 250-level ladder of ranks from Bronze V to Master I.
Reaching level 250 grants a mastery and starts the ladder again at `Bronze5`, so the rank restarts while the level and score keep counting.
Every pass costs the same 1,040,480 points.
The legacy `Level` and `Rank` bindings use a separate curve and have no mastery.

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
| `CoverImageObject` | `string` | Alias for `CoverImagePath`. |
| `CoverImageObjectCached` | `string` | Alias for `CoverImagePath`. |
| `Progress` | `int` | Integer completion percent from `0` to `100`. |
| `IsCompleted` | `bool` | Provider-aware completion flag for the game. |
| `IsBaseCategory` | `bool` | `true` only on a dynamic category summary card that represents the base-game achievement category. `false` on ordinary per-game summaries. |
| `IsDlcCategory` | `bool` | `true` only on a dynamic category summary card that represents a DLC category. `false` on ordinary per-game summaries. |
| `IsSubsetCategory` | `bool` | `true` only on a dynamic category summary card that represents a subset category, such as a RetroAchievements subset. `false` on ordinary per-game summaries. |
| `IsUpdateCategory` | `bool` | `true` only on a dynamic category summary card that represents an update category. `false` on ordinary per-game summaries. |
| `LastUnlockDate` | `DateTime` | Most recent unlock time for that game. |
| `ProviderKey` | `string` | Effective provider key used for theme filtering, for example `BattleNet` for Exophase-managed Battle.net data. |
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

Notes:

- `OpenAchievementWindow` and `OpenViewAchievementsWindow` are per-item. They open the View Achievements window for that specific game, not the Overview.
- `OpenManageAchievementsWindow` is per-item. It opens Manage Achievements for that specific game.
- `Progress` is an integer. It is floored during summary creation, except a fully completed game is forced to `100`.
- `CoverImagePath` resolves to the user's summary-art category override when one is set for the game: override art first, then the category's provider-default art, then the usual cover/icon fallback. The `CoverImageObject` and `CoverImageObjectCached` aliases follow it.
- `LastUnlockDate` can be `DateTime.MinValue` when the game has no recorded unlock time yet.
- `ProviderKey` uses the effective provider key, so Exophase-managed platform data and manually tracked games with a resolvable link platform group under the platform themes expect.
- Bind the nested stats members you need, for example `Common.Unlocked`, `RareAndUltraRare.Total`, or `Overall.Locked`.
- The shared summary type still carries legacy trophy bucket fields for compatibility, but those fields are intentionally omitted from the modern contract. Use the stats objects above in modern layouts.

## `AchievementDetail`

The items inside the per-game achievement lists and the global achievement lists are `AchievementDetail`.

These are the fields most themes use:

| Path | Type | Meaning |
| --- | --- | --- |
| `ApiName` | `string` | Stable provider API identifier, mainly useful for custom ordering and per-achievement overrides. |
| `Name` | `string` | Display name. Alias for `DisplayName`. |
| `Description` | `string` | Description text. |
| `Unlocked` | `bool` | Unlock state. |
| `DateUnlocked` | `DateTime?` | Local unlock time. |
| `Icon` | `string` | Display icon path. |
| `UnlockedIconDisplay` | `string` | Explicit unlocked icon path. |
| `LockedIconDisplay` | `string` | Explicit locked icon path. |
| `Hidden` | `bool` | Raw hidden flag. |
| `CategoryType` | `string` | Canonical category type value(s), for example `Base`, `DLC`, or `Collectable`. Multiple values are pipe-delimited in the raw field. |
| `Category` | `string` | Freeform category label. |
| `CategoryArtPath` | `string` | Full path to the category's art image, or `null` when the category has no custom or provider art. |
| `CleanCapturePath` | `string` | Full path to the achievement's saved clean unlock screenshot (`.png`), or `null` when none exists on disk. |
| `NotificationCapturePath` | `string` | Full path to the unlock screenshot with the achievement's notification card composited in (`.png`), or `null` when none exists on disk. |
| `FramedCapturePath` | `string` | Full path to the framed unlock screenshot, with the theme frame rendered over the clean capture (`.png`), or `null` when none exists on disk. |
| `VideoCapturePath` | `string` | Full path to the unlock video clip (`.mp4`), or `null` when none exists on disk. |
| `HasAnyCapture` | `bool` | `true` when any of the four capture paths is set. Intended for visibility triggers on capture-related UI. |
| `Percent` | `double?` | Global unlock percent, normalized to `0-100`. |
| `HasRarityPercent` | `bool` | `true` when a real rarity percentage exists. |
| `Rarity` | `RarityTier` | Computed rarity tier. |
| `RarityText` | `string` | Short display label for rarity. |
| `Points` | `int?` | Provider point value, if available. |
| `ScaledPoints` | `int?` | Weighted points, currently used by RetroAchievements. |
| `ProgressNum` | `int?` | Current value for tracked progress achievements. |
| `ProgressDenom` | `int?` | Target value for tracked progress achievements. |
| `TrophyType` | `string` | Provider-specific trophy type, mainly PSN. |
| `IsCapstone` | `bool` | Marks a completion achievement. Effective value: covers both a manually set capstone and a provider-assigned one. |
| `IsGoal` | `bool` | `true` when the user has pinned this achievement as a goal. Always `false` once unlocked, since unlocking retires a goal. |
| `GoalOrderIndex` | `int` | Position in the game's goal list, or `int.MaxValue` when not a goal. Orders the pinned block. |
| `ToggleAchievementCapstoneCommand` | `ICommand` | Adds this achievement to its game's capstones, or drops it when it is already one. Present on `DynamicAchievements` and `DynamicLibraryAchievements` items only. |
| `ToggleAchievementGoalCommand` | `ICommand` | Toggles this achievement's goal membership. Present on `DynamicAchievements` and `DynamicLibraryAchievements` items only. |
| `ProviderKey` | `string` | Effective provider key used on theme-facing lists. Exophase-managed platform data and manual links with a resolvable platform resolve to the platform key. |
| `Game` | `Game` | Parent Playnite game. Mainly useful on all-game lists. |
| `Game.Name` | `string` | Game title for all-game lists. |

`CategoryArtPath` notes:

- `CategoryArtPath` replaces the former `CategoryIconPath` and `CategoryCoverPath` properties, which no longer exist; themes that bound either must rebind to `CategoryArtPath`.
- When it is `null`, plugin surfaces fall back to the game cover or icon per the grid's fallback setting for categories without art.

Capture path notes:

- `CleanCapturePath`, `NotificationCapturePath`, `FramedCapturePath`, and `VideoCapturePath` are runtime-only and never persisted; they are resolved from the unlock-capture library and respect the user's capture filename suffix settings.
- When repeated unlocks produced duplicate files, the original capture wins.
- The selected-game theme surface refreshes these live when a new capture is saved; library-wide lists pick them up on their next rebuild.

`CategoryType` notes:

- Canonical values currently include `Default`, `Base`, `DLC`, `Update`, `Subset`, `Singleplayer`, `Multiplayer`, `Progression`, `SideProgression`, `WinCondition`, `Collectable`, `Difficulty`, `Miscellaneous`, `Missable`, `Unobtainable`, `Stackable`, `Softcore`, and `Hardcore`, in that order within a multi-value.
- `Update` is assigned automatically to Steam achievements that SteamHunters reports in a post-launch update group, carried as the multi-value `Base|Update`. `Subset` is assigned automatically to RetroAchievements achievements belonging to a subset rather than the base set, and can carry a multi-value such as `Subset|Hardcore`. Both are also manually assignable like `Base` and `DLC`.
- `Progression`, `WinCondition`, and `Missable` are assigned automatically to RetroAchievements achievements typed as progression, win condition, and missable, combined with the set and unlock-mode types as a multi-value such as `Base|WinCondition|Hardcore`. All three are also manually assignable.
- `Softcore` and `Hardcore` are assigned automatically to unlocked RetroAchievements achievements based on the mode they were earned in. They are not manually assignable.
- Per-achievement hiding and summary exclusion are managed through the Filters column on the [Manage Achievements Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab, not category types.
- Theme-facing modern lists are built from visible achievements, so fully filtered achievements are removed before they reach `Achievements`, `DynamicAchievements`, and the all-game achievement lists.
- Summary-only filtered achievements remain visible in per-game lists but are excluded from summary and pie chart aggregates.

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
