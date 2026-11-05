This page covers the sortable and filterable theme lists, their option collections, keys, defaults, and commands, for theme authors building dropdown-driven achievement, game, category, and friend views.

Every path is relative to the binding root described on [Theme Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings).
The item types (`AchievementDetail`, `GameAchievementSummary`, and the friend items) are documented on [Bindings Reference](https://github.com/justin-delano/PlayniteAchievements/wiki/Bindings-Reference).

## Option items

Every option collection holds `DynamicThemeOption` items.

| Member | Type | Meaning |
| --- | --- | --- |
| `Key` | `string` | Stable value the theme writes back. |
| `Label` | `string` | Localized display text. |
| `Count` | `int` | Item count; filled for provider options, game options, and category label options, otherwise 0. |
| `IsSelected` | `bool` | `true` when the option matches the list's current key. |
| `ApplyCommand` | `ICommand` | Applies this option to its list; no parameter needed. |
| `CommandParameter` | `object` | The value `ApplyCommand` applies. |

For a ComboBox, bind `ItemsSource` to an option collection and `SelectedValue` to the matching writable key with `SelectedValuePath="Key"`:

```xml
<ComboBox ItemsSource="{PluginSettings Plugin=PlayniteAchievements, Path=DynamicAchievementRarityFilterOptions}"
          SelectedValue="{PluginSettings Plugin=PlayniteAchievements, Path=DynamicAchievementsRarityFilterKey}"
          SelectedValuePath="Key"
          DisplayMemberPath="Label" />
```

For a button row, render the collection and bind each button to the option's own `ApplyCommand`:

```xml
<ItemsControl ItemsSource="{PluginSettings Plugin=PlayniteAchievements, Path=DynamicAchievementStatusFilterOptions}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <Button Content="{Binding Label}" Command="{Binding ApplyCommand}" />
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

You can also declare `ComboBoxItem`s yourself and write the same keys through `SelectedValuePath="Tag"`; the theme then owns the display text.
Inside an item template the `DataContext` is the row, so use the `PluginSettings` form above rather than a relative `Binding` to reach the root.

## Selected-game achievements

Items: `DynamicAchievements` (`AchievementDetail`).

| Facet | Key | Label | Options | Command |
| --- | --- | --- | --- | --- |
| Game | `DynamicAchievementsGameKey` | `DynamicAchievementsGameLabel` | `DynamicAchievementGameOptions` | `SetDynamicAchievementsGameCommand` |
| Combined filter | `DynamicAchievementsFilterKey` | `DynamicAchievementsFilterLabel` | `DynamicAchievementsFilterOptions` | `SetDynamicAchievementsFilterCommand` |
| Status | `DynamicAchievementsStatusFilterKey` | - | `DynamicAchievementStatusFilterOptions` | `SetDynamicAchievementsStatusFilterCommand` |
| Progress | `DynamicAchievementsProgressFilterKey` | - | `DynamicAchievementProgressFilterOptions` | `SetDynamicAchievementsProgressFilterCommand` |
| Rarity | `DynamicAchievementsRarityFilterKey` | - | `DynamicAchievementRarityFilterOptions` | `SetDynamicAchievementsRarityFilterCommand` |
| Trophy | `DynamicAchievementsTrophyFilterKey` | - | `DynamicAchievementTrophyFilterOptions` | `SetDynamicAchievementsTrophyFilterCommand` |
| Category type | `DynamicAchievementsCategoryTypeFilterKey` | - | `DynamicAchievementCategoryTypeFilterOptions` | `SetDynamicAchievementsCategoryTypeFilterCommand` |
| Category label | `DynamicAchievementsCategoryLabelFilterKey` | `DynamicAchievementsCategoryLabelFilterLabel` | `DynamicAchievementCategoryLabelFilterOptions` | `SetDynamicAchievementsCategoryLabelFilterCommand` |
| Customization | `DynamicAchievementsCustomizationFilterKey` | - | `DynamicAchievementCustomizationFilterOptions` | `SetDynamicAchievementsCustomizationFilterCommand` |
| Sort | `DynamicAchievementsSortKey` | `DynamicAchievementsSortLabel` | `DynamicAchievementsSortOptions` | `SortDynamicAchievementsCommand` |
| Direction | `DynamicAchievementsSortDirectionKey` | `DynamicAchievementsSortDirectionLabel` | `DynamicAchievementsSortDirectionOptions` | `SetDynamicAchievementsSortDirectionCommand` |

Defaults: `DynamicAchievementsDefaultFilterKey` = `All`, `DynamicAchievementsDefaultSortKey` = `UnlockTime`, `DynamicAchievementsDefaultSortDirectionKey` = `Descending`.
`ResetDynamicAchievementsCommand` returns the list to those keys, and `FilterDynamicAchievementsByRunningGameCommand` points it at the running game.
The category label facet accepts `All` or a label present in the current game, sits outside the combined filter expression, and resets to `All` when the selected game lacks the label.

## Library achievements

Items: `DynamicLibraryAchievements` (`AchievementDetail`).

| Facet | Key | Label | Options | Command |
| --- | --- | --- | --- | --- |
| Provider | `DynamicLibraryAchievementsProviderKey` | `DynamicLibraryAchievementsProviderLabel` | `DynamicLibraryAchievementsProviderOptions` | `FilterDynamicLibraryAchievementsByProviderCommand` |
| Game scope (read-only) | `DynamicLibraryAchievementsGameKey` | `DynamicLibraryAchievementsGameLabel` | - | `FilterDynamicLibraryAchievementsByRunningGameCommand` |
| Combined filter | `DynamicLibraryAchievementsFilterKey` | `DynamicLibraryAchievementsFilterLabel` | `DynamicLibraryAchievementsFilterOptions` | `SetDynamicLibraryAchievementsFilterCommand` |
| Status | `DynamicLibraryAchievementsStatusFilterKey` | - | `DynamicLibraryAchievementStatusFilterOptions` | `SetDynamicLibraryAchievementsStatusFilterCommand` |
| Progress | `DynamicLibraryAchievementsProgressFilterKey` | - | `DynamicLibraryAchievementProgressFilterOptions` | `SetDynamicLibraryAchievementsProgressFilterCommand` |
| Rarity | `DynamicLibraryAchievementsRarityFilterKey` | - | `DynamicLibraryAchievementRarityFilterOptions` | `SetDynamicLibraryAchievementsRarityFilterCommand` |
| Trophy | `DynamicLibraryAchievementsTrophyFilterKey` | - | `DynamicLibraryAchievementTrophyFilterOptions` | `SetDynamicLibraryAchievementsTrophyFilterCommand` |
| Category type | `DynamicLibraryAchievementsCategoryTypeFilterKey` | - | `DynamicLibraryAchievementCategoryTypeFilterOptions` | `SetDynamicLibraryAchievementsCategoryTypeFilterCommand` |
| Customization | `DynamicLibraryAchievementsCustomizationFilterKey` | - | `DynamicLibraryAchievementCustomizationFilterOptions` | `SetDynamicLibraryAchievementsCustomizationFilterCommand` |
| Sort | `DynamicLibraryAchievementsSortKey` | `DynamicLibraryAchievementsSortLabel` | `DynamicLibraryAchievementsSortOptions` | `SortDynamicLibraryAchievementsCommand` |
| Direction | `DynamicLibraryAchievementsSortDirectionKey` | `DynamicLibraryAchievementsSortDirectionLabel` | `DynamicLibraryAchievementsSortDirectionOptions` | `SetDynamicLibraryAchievementsSortDirectionCommand` |

Defaults: `DynamicLibraryAchievementsDefaultProviderKey` = `All`, `DynamicLibraryAchievementsDefaultFilterKey` = `All`, `DynamicLibraryAchievementsDefaultSortKey` = `UnlockTime`, `DynamicLibraryAchievementsDefaultSortDirectionKey` = `Descending`.
`ResetDynamicLibraryAchievementsCommand` returns the list to those keys and clears the game scope.
This list has no category label facet.

## Game summaries

Items: `DynamicGameSummaries` (`GameAchievementSummary`).

| Facet | Key | Label | Options | Command |
| --- | --- | --- | --- | --- |
| Provider | `DynamicGameSummariesProviderKey` | `DynamicGameSummariesProviderLabel` | `DynamicGameSummariesProviderOptions` | `FilterDynamicGameSummariesByProviderCommand` |
| Game scope (read-only) | `DynamicGameSummariesGameKey` | `DynamicGameSummariesGameLabel` | - | `FilterDynamicGameSummariesByRunningGameCommand` |
| Combined filter | `DynamicGameSummariesFilterKey` | `DynamicGameSummariesFilterLabel` | `DynamicGameSummariesFilterOptions` | `SetDynamicGameSummariesFilterCommand` |
| Progress | `DynamicGameSummariesProgressFilterKey` | - | `DynamicGameProgressFilterOptions` | `SetDynamicGameSummariesProgressFilterCommand` |
| Activity | `DynamicGameSummariesActivityFilterKey` | - | `DynamicGameActivityFilterOptions` | `SetDynamicGameSummariesActivityFilterCommand` |
| Sort | `DynamicGameSummariesSortKey` | `DynamicGameSummariesSortLabel` | `DynamicGameSummariesSortOptions` | `SortDynamicGameSummariesCommand` |
| Direction | `DynamicGameSummariesSortDirectionKey` | `DynamicGameSummariesSortDirectionLabel` | `DynamicGameSummariesSortDirectionOptions` | `SetDynamicGameSummariesSortDirectionCommand` |

Defaults: `DynamicGameSummariesDefaultProviderKey` = `All`, `DynamicGameSummariesDefaultFilterKey` = `All`, `DynamicGameSummariesDefaultSortKey` = `LastUnlock`, `DynamicGameSummariesDefaultSortDirectionKey` = `Descending`.
`ResetDynamicGameSummariesCommand` returns the list to those keys and clears the game scope.

## Category summaries

Items: `DynamicCategorySummaries` (`GameAchievementSummary`, one per distinct category label of the selected game).
`HasCategorySummaries` is `false`, and the list empty, when the selected game has fewer than two distinct category labels.

| Facet | Key | Label | Options | Command |
| --- | --- | --- | --- | --- |
| Filter | `DynamicCategorySummariesFilterKey` | `DynamicCategorySummariesFilterLabel` | `DynamicCategorySummariesFilterOptions` | `SetDynamicCategorySummariesFilterCommand` |
| Sort | `DynamicCategorySummariesSortKey` | `DynamicCategorySummariesSortLabel` | `DynamicCategorySummariesSortOptions` | `SortDynamicCategorySummariesCommand` |
| Direction | `DynamicCategorySummariesSortDirectionKey` | `DynamicCategorySummariesSortDirectionLabel` | `DynamicCategorySummariesSortDirectionOptions` | `SetDynamicCategorySummariesSortDirectionCommand` |

Defaults: `DynamicCategorySummariesDefaultFilterKey` = `All`, `DynamicCategorySummariesDefaultSortKey` = `Default`, `DynamicCategorySummariesDefaultSortDirectionKey` = `Descending`.
`ResetDynamicCategorySummariesCommand` returns the list to those keys.

## Friend scope

The three friend lists share one scope: a provider, then a friend, then a game.

| Level | Key | Label | Options | Command |
| --- | --- | --- | --- | --- |
| Provider | `DynamicFriendScopeProviderKey` | `DynamicFriendScopeProviderLabel` | `DynamicFriendScopeProviderOptions` | `SetDynamicFriendScopeProviderCommand` |
| Friend | `DynamicFriendScopeUserKey` | `DynamicFriendScopeUserLabel` | `DynamicFriendScopeUserOptions` | `SetDynamicFriendScopeUserCommand` |
| Game | `DynamicFriendScopeGameKey` | `DynamicFriendScopeGameLabel` | `DynamicFriendScopeGameOptions` | `SetDynamicFriendScopeGameCommand` |

All three keys default to `All`.
`DynamicFriendScopeSummary` is the scoped friend as a single `FriendSummaryItem`, or `null` in the all-friends scope.
`ResetDynamicFriendScopeCommand` resets the three scope keys only; it does not touch the friend lists' filters or sorts.
`FilterDynamicFriendSummariesByRunningGameCommand`, `FilterDynamicFriendGameSummariesByRunningGameCommand`, and `FilterDynamicFriendAchievementsByRunningGameCommand` scope the friend view to the running game.
The friend lists have no `Default*` key properties and no per-list reset commands.

## Friend summaries

Items: `DynamicFriendSummaries` (`FriendSummaryItem`); favorites are pinned ahead of other friends under every sort.

| Facet | Key | Label | Options | Command |
| --- | --- | --- | --- | --- |
| Combined filter | `DynamicFriendSummariesFilterKey` | `DynamicFriendSummariesFilterLabel` | `DynamicFriendSummariesFilterOptions` | `SetDynamicFriendSummariesFilterCommand` |
| Last unlock | `DynamicFriendSummariesLastUnlockFilterKey` | - | `DynamicFriendSummaryLastUnlockFilterOptions` | `SetDynamicFriendSummariesLastUnlockFilterCommand` |
| Sort | `DynamicFriendSummariesSortKey` | `DynamicFriendSummariesSortLabel` | `DynamicFriendSummariesSortOptions` | `SortDynamicFriendSummariesCommand` |
| Direction | `DynamicFriendSummariesSortDirectionKey` | `DynamicFriendSummariesSortDirectionLabel` | `DynamicFriendSummariesSortDirectionOptions` | `SetDynamicFriendSummariesSortDirectionCommand` |

Initial state: filter `All`, sort `LastUnlock`, direction `Descending`.

## Friend game summaries

Items: `DynamicFriendGameSummaries` (`FriendGameAchievementSummary`), the scoped friend's games or the aggregate across friends.

| Facet | Key | Label | Options | Command |
| --- | --- | --- | --- | --- |
| Combined filter | `DynamicFriendGameSummariesFilterKey` | `DynamicFriendGameSummariesFilterLabel` | `DynamicFriendGameSummariesFilterOptions` | `SetDynamicFriendGameSummariesFilterCommand` |
| Progress | `DynamicFriendGameSummariesProgressFilterKey` | - | `DynamicFriendGameProgressFilterOptions` | `SetDynamicFriendGameSummariesProgressFilterCommand` |
| Activity | `DynamicFriendGameSummariesActivityFilterKey` | - | `DynamicFriendGameActivityFilterOptions` | `SetDynamicFriendGameSummariesActivityFilterCommand` |
| Sort | `DynamicFriendGameSummariesSortKey` | `DynamicFriendGameSummariesSortLabel` | `DynamicFriendGameSummariesSortOptions` | `SortDynamicFriendGameSummariesCommand` |
| Direction | `DynamicFriendGameSummariesSortDirectionKey` | `DynamicFriendGameSummariesSortDirectionLabel` | `DynamicFriendGameSummariesSortDirectionOptions` | `SetDynamicFriendGameSummariesSortDirectionCommand` |

Initial state: filter `All`, sort `LastUnlock`, direction `Descending`; this list uses the game summary filter and sort vocabularies.

## Friend achievements

Items: `DynamicFriendAchievements` (`FriendAchievementDisplayItem`).

| Facet | Key | Label | Options | Command |
| --- | --- | --- | --- | --- |
| Combined filter | `DynamicFriendAchievementsFilterKey` | `DynamicFriendAchievementsFilterLabel` | `DynamicFriendAchievementsFilterOptions` | `SetDynamicFriendAchievementsFilterCommand` |
| Status | `DynamicFriendAchievementsStatusFilterKey` | - | `DynamicFriendAchievementStatusFilterOptions` | `SetDynamicFriendAchievementsStatusFilterCommand` |
| Progress | `DynamicFriendAchievementsProgressFilterKey` | - | `DynamicFriendAchievementProgressFilterOptions` | `SetDynamicFriendAchievementsProgressFilterCommand` |
| Rarity | `DynamicFriendAchievementsRarityFilterKey` | - | `DynamicFriendAchievementRarityFilterOptions` | `SetDynamicFriendAchievementsRarityFilterCommand` |
| Trophy | `DynamicFriendAchievementsTrophyFilterKey` | - | `DynamicFriendAchievementTrophyFilterOptions` | `SetDynamicFriendAchievementsTrophyFilterCommand` |
| Category type | `DynamicFriendAchievementsCategoryTypeFilterKey` | - | `DynamicFriendAchievementCategoryTypeFilterOptions` | `SetDynamicFriendAchievementsCategoryTypeFilterCommand` |
| Customization | `DynamicFriendAchievementsCustomizationFilterKey` | - | `DynamicFriendAchievementCustomizationFilterOptions` | `SetDynamicFriendAchievementsCustomizationFilterCommand` |
| Sort | `DynamicFriendAchievementsSortKey` | `DynamicFriendAchievementsSortLabel` | `DynamicFriendAchievementsSortOptions` | `SortDynamicFriendAchievementsCommand` |
| Direction | `DynamicFriendAchievementsSortDirectionKey` | `DynamicFriendAchievementsSortDirectionLabel` | `DynamicFriendAchievementsSortDirectionOptions` | `SetDynamicFriendAchievementsSortDirectionCommand` |

Initial state: filter `All`, sort `UnlockTime`, direction `Descending`; this list uses the library achievement filter and sort vocabularies and has no category label facet.

## Filter keys

Every facet accepts `All` plus the keys of its group.

| Group | Lists | Keys |
| --- | --- | --- |
| Status | achievements | `Unlocked`, `Locked` |
| Progress | achievements | `InProgress`, `NoProgress` |
| Rarity | achievements | `Common`, `Uncommon`, `Rare`, `UltraRare` |
| Trophy | achievements | `Platinum`, `Gold`, `Silver`, `Bronze` |
| Category type | achievements | `Base`, `DLC`, `Update`, `Subset`, `Singleplayer`, `Multiplayer`, `Progression`, `SideQuest`, `WinCondition`, `PostGame`, `Completion`, `Collectable`, `Cumulative`, `Challenge`, `Difficulty`, `Stackable`, `Missable`, `Unobtainable`, `Miscellaneous`, `Softcore`, `Hardcore`, and user tag keys such as `u-1a2b3c4d` |
| Customization | achievements | `HasNotes`, `Capstone` |
| Progress | game summaries | `Completed`, `Incomplete`, `NotStarted` |
| Activity | game summaries | `Played`, `Unplayed` |
| Completion | category summaries | `Completed`, `Incomplete` |
| Last unlock | friend summaries | `HasLastUnlock`, `NoLastUnlock` |

A combined filter key joins keys with `+`, for example `Locked+Rare+UltraRare`.
Keys from different groups combine with AND; keys from the same group combine with OR.
Separate facet ComboBoxes compose the combined key automatically, and each facet key property reads its group back out of the combined key.
A category type key matches an achievement whose category has that kind (`Base`, `DLC`, `Update`, `Subset`) or that carries that tag, and kinds combine, so an achievement in a `DLC|Update` category matches either key.
The category type option collections list `All`, the kinds, every tag in the global tag list, then `Softcore` and `Hardcore`; the selected-game collection also lists that game's own tags, and every tag option's `Label` is the tag's current name.

## Sort keys

| List | Keys |
| --- | --- |
| Selected-game achievements | `Default`, `Name`, `UnlockTime`, `Rarity`, `Status`, `Progress`, `Points`, `CollectionScore`, `PrestigeScore`, `TrophyType`, `CategoryType`, `CategoryLabel`, `Notes` |
| Library achievements, friend achievements | `Name`, `Game`, `Provider`, `UnlockTime`, `Rarity`, `Status`, `Progress`, `Points`, `CollectionScore`, `PrestigeScore`, `TrophyType`, `CategoryType`, `CategoryLabel`, `Notes` |
| Game summaries, friend game summaries | `Name`, `Provider`, `Progress`, `LastUnlock`, `LastPlayed`, `UnlockedCount`, `AchievementCount` |
| Category summaries | `Default`, `Name`, `Progress` |
| Friend summaries | `Name`, `Provider`, `LastUnlock`, `UnlockedCount`, `SharedGamesCount` (`AchievementCount` is accepted as an alias) |

Direction keys are `Descending` and `Ascending`.
Direction applies to every sort except `Default`, which keeps the source order.
`Default` on the selected-game list is `AchievementDefaultOrder`; on category summaries it is the game's category order.
Goals are always pinned first in `DynamicAchievements` and `DynamicLibraryAchievements`, under every sort.

## Provider keys

Provider option collections are data-driven from the keys present in the library, so bind to them rather than hardcoding a provider list.
Any string is accepted as a provider key; it is matched case-insensitively against the known keys and otherwise used as written.
Grouping uses each item's effective provider key, so Exophase-managed platform data and linked definitions that resolve to a platform appear under that platform, and custom-tracked games without a platform appear under `Custom` with games made only of custom achievements.

## One state per list

Each dynamic list has a single current state, so several ComboBoxes bound to the same list stay in sync, and two copies of the same list with different filters are not possible.
A `Default*` key is the value the list starts from and returns to on reset; writing one does not change the current selection.
