# Dynamic lists

Dynamic Lists are the recommended way for fullscreen themes to show achievement and game lists that users can sort or filter from the theme UI.

Use Dynamic Lists when you want dropdowns for providers, games, rarity, progress, trophies, status, or sorting. The theme writes stable keys like `Steam`, `Rare`, or `LastUnlock`; Playnite Achievements shows localized labels like `Steam`, `Rare`, or `Last Unlock`.

Dynamic Lists are built from the current achievement data each time they change. They do not rely on the older pre-sorted static lists.

## Option items

Every dynamic dropdown option has these fields:

| Field | Use |
| --- | --- |
| `Key` | Stable value the theme writes back to the plugin. |
| `Label` | Localized display text. |
| `Count` | Optional count. Provider and game options use this. |

For normal ComboBoxes, bind `SelectedValue` to a writable `*Key` property and set `SelectedValuePath="Key"`.

```xml
<ComboBox
    ItemsSource="{Binding DynamicAchievementRarityFilterOptions}"
    SelectedValue="{Binding DynamicAchievementsRarityFilterKey, Mode=TwoWay}"
    SelectedValuePath="Key"
    DisplayMemberPath="Label" />
```

Do not bind `SelectedItem` unless you intentionally want the whole option object. For theme UI, `SelectedValue` is the safer path because the selected value is always the stable key.

## Showing counts

Options with counts can use an item template.

```xml
<ComboBox
    ItemsSource="{Binding DynamicGameSummariesProviderOptions}"
    SelectedValue="{Binding DynamicGameSummariesProviderKey, Mode=TwoWay}"
    SelectedValuePath="Key">
    <ComboBox.ItemTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="{Binding Label}" />
                <TextBlock Text=" " />
                <TextBlock Text="{Binding Count}" />
            </StackPanel>
        </DataTemplate>
    </ComboBox.ItemTemplate>
</ComboBox>
```

## Showing only some options

Use the smallest option collection that matches your UI. For example, use `DynamicAchievementRarityFilterOptions` if the ComboBox should only show rarity filters, not every achievement filter.

If you need a very custom list, declare the items yourself and still write the same keys from the tables below. This gives the theme full control over which options appear, but the theme owns the display text and localization for those manual items.

```xml
<ComboBox
    SelectedValue="{Binding DynamicAchievementsRarityFilterKey, Mode=TwoWay}"
    SelectedValuePath="Tag">
    <ComboBoxItem Tag="All" Content="All" />
    <ComboBoxItem Tag="Rare" Content="Rare" />
    <ComboBoxItem Tag="UltraRare" Content="Ultra Rare" />
</ComboBox>
```

The same pattern works for provider subsets:

```xml
<ComboBox
    SelectedValue="{Binding DynamicLibraryAchievementsProviderKey, Mode=TwoWay}"
    SelectedValuePath="Tag">
    <ComboBoxItem Tag="All" Content="All" />
    <ComboBoxItem Tag="Steam" Content="Steam" />
    <ComboBoxItem Tag="PSN" Content="PlayStation Network" />
</ComboBox>
```

## Binding from templates

If the current `DataContext` is the Playnite Achievements settings object, plain bindings work:

```xml
ItemsSource="{Binding DynamicAchievementRarityFilterOptions}"
```

Inside an item template, the `DataContext` is usually the achievement or game row. In that case, bind back to the nearest Playnite Achievements theme control and use `ThemeBindings`.

```xml
ItemsSource="{Binding ThemeBindings.DynamicAchievementRarityFilterOptions,
    RelativeSource={RelativeSource AncestorType={x:Type local:YourPlayniteAchievementsControl}}}"
```

`ThemeBindings` exposes the full root binding surface. `ModernBindings` and `LegacyBindings` are also available on Playnite Achievements theme controls, but Dynamic Lists are easiest through `ThemeBindings`.

## Selected-game achievement list

Use this when you want one achievement list for a selected game. It can also be switched to another tracked game with a game dropdown.

```xml
<ItemsControl ItemsSource="{Binding DynamicAchievements}" />
```

Game selector:

```xml
<ComboBox
    ItemsSource="{Binding DynamicAchievementGameOptions}"
    SelectedValue="{Binding DynamicAchievementsGameKey, Mode=TwoWay}"
    SelectedValuePath="Key"
    DisplayMemberPath="Label" />
```

Current labels:

| Binding | Meaning |
| --- | --- |
| `DynamicAchievementsGameLabel` | Current selected game label. |
| `DynamicAchievementsFilterLabel` | Current filter label. |
| `DynamicAchievementsCategoryLabelFilterLabel` | Current category label filter label. |
| `DynamicAchievementsSortLabel` | Current sort label. |
| `DynamicAchievementsSortDirectionLabel` | Current direction label. |

Filter dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| One broad filter dropdown | `DynamicAchievementsFilterOptions` | `DynamicAchievementsFilterKey` |
| Status | `DynamicAchievementStatusFilterOptions` | `DynamicAchievementsStatusFilterKey` |
| Progress | `DynamicAchievementProgressFilterOptions` | `DynamicAchievementsProgressFilterKey` |
| Rarity | `DynamicAchievementRarityFilterOptions` | `DynamicAchievementsRarityFilterKey` |
| Trophy | `DynamicAchievementTrophyFilterOptions` | `DynamicAchievementsTrophyFilterKey` |
| Category type | `DynamicAchievementCategoryTypeFilterOptions` | `DynamicAchievementsCategoryTypeFilterKey` |
| Category label | `DynamicAchievementCategoryLabelFilterOptions` | `DynamicAchievementsCategoryLabelFilterKey` |
| Customization | `DynamicAchievementCustomizationFilterOptions` | `DynamicAchievementsCustomizationFilterKey` |

The category label dropdown is data-driven for the current game. `DynamicAchievementCategoryLabelFilterOptions` contains `All` first, then one option per category label of the selected game, ordered by the game's custom category order, with per-label counts. The `Default` label option is localized.

`DynamicAchievementsCategoryLabelFilterKey` accepts `All` or a category label present in the current game. Labels that do not exist in the current game are rejected. The key resets to `All` when the selected game changes to a game that lacks the label. Unlike the grouped filters above, the category label facet is not part of the combined filter expression in `DynamicAchievementsFilterKey`.

Sort dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| Sort | `DynamicAchievementsSortOptions` | `DynamicAchievementsSortKey` |
| Direction | `DynamicAchievementsSortDirectionOptions` | `DynamicAchievementsSortDirectionKey` |

Built-in defaults:

| Binding | Default |
| --- | --- |
| `DynamicAchievementsDefaultFilterKey` | `All` |
| `DynamicAchievementsDefaultSortKey` | `Default` |
| `DynamicAchievementsDefaultSortDirectionKey` | `Descending` |

`ResetDynamicAchievementsCommand` returns this list to its default keys.

## Library achievement list

Use this when you want one achievement list across all tracked games.

```xml
<ItemsControl ItemsSource="{Binding DynamicLibraryAchievements}" />
```

Provider dropdown:

```xml
<ComboBox
    ItemsSource="{Binding DynamicLibraryAchievementsProviderOptions}"
    SelectedValue="{Binding DynamicLibraryAchievementsProviderKey, Mode=TwoWay}"
    SelectedValuePath="Key"
    DisplayMemberPath="Label" />
```

Filter dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| One broad filter dropdown | `DynamicLibraryAchievementsFilterOptions` | `DynamicLibraryAchievementsFilterKey` |
| Status | `DynamicAchievementStatusFilterOptions` | `DynamicLibraryAchievementsStatusFilterKey` |
| Progress | `DynamicAchievementProgressFilterOptions` | `DynamicLibraryAchievementsProgressFilterKey` |
| Rarity | `DynamicAchievementRarityFilterOptions` | `DynamicLibraryAchievementsRarityFilterKey` |
| Trophy | `DynamicAchievementTrophyFilterOptions` | `DynamicLibraryAchievementsTrophyFilterKey` |
| Category type | `DynamicLibraryAchievementCategoryTypeFilterOptions` | `DynamicLibraryAchievementsCategoryTypeFilterKey` |
| Customization | `DynamicAchievementCustomizationFilterOptions` | `DynamicLibraryAchievementsCustomizationFilterKey` |

Sort dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| Sort | `DynamicLibraryAchievementsSortOptions` | `DynamicLibraryAchievementsSortKey` |
| Direction | `DynamicLibraryAchievementsSortDirectionOptions` | `DynamicLibraryAchievementsSortDirectionKey` |

Labels and defaults:

| Binding | Meaning |
| --- | --- |
| `DynamicLibraryAchievementsProviderLabel` | Current provider label. |
| `DynamicLibraryAchievementsFilterLabel` | Current filter label. |
| `DynamicLibraryAchievementsSortLabel` | Current sort label. |
| `DynamicLibraryAchievementsSortDirectionLabel` | Current direction label. |
| `DynamicLibraryAchievementsDefaultProviderKey` | Default provider key. Built-in default: `All`. |
| `DynamicLibraryAchievementsDefaultFilterKey` | Default filter key. Built-in default: `All`. |
| `DynamicLibraryAchievementsDefaultSortKey` | Default sort key. Built-in default: `UnlockTime`. |
| `DynamicLibraryAchievementsDefaultSortDirectionKey` | Default direction key. Built-in default: `Descending`. |

`ResetDynamicLibraryAchievementsCommand` returns this list to its default keys.

## Game summary list

Use this when you want a list of games with achievement progress.

```xml
<ItemsControl ItemsSource="{Binding DynamicGameSummaries}" />
```

Provider dropdown:

```xml
<ComboBox
    ItemsSource="{Binding DynamicGameSummariesProviderOptions}"
    SelectedValue="{Binding DynamicGameSummariesProviderKey, Mode=TwoWay}"
    SelectedValuePath="Key"
    DisplayMemberPath="Label" />
```

Filter dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| One broad filter dropdown | `DynamicGameSummariesFilterOptions` | `DynamicGameSummariesFilterKey` |
| Progress | `DynamicGameProgressFilterOptions` | `DynamicGameSummariesProgressFilterKey` |
| Activity | `DynamicGameActivityFilterOptions` | `DynamicGameSummariesActivityFilterKey` |

Sort dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| Sort | `DynamicGameSummariesSortOptions` | `DynamicGameSummariesSortKey` |
| Direction | `DynamicGameSummariesSortDirectionOptions` | `DynamicGameSummariesSortDirectionKey` |

Labels and defaults:

| Binding | Meaning |
| --- | --- |
| `DynamicGameSummariesProviderLabel` | Current provider label. |
| `DynamicGameSummariesFilterLabel` | Current filter label. |
| `DynamicGameSummariesSortLabel` | Current sort label. |
| `DynamicGameSummariesSortDirectionLabel` | Current direction label. |
| `DynamicGameSummariesDefaultProviderKey` | Default provider key. Built-in default: `All`. |
| `DynamicGameSummariesDefaultFilterKey` | Default filter key. Built-in default: `All`. |
| `DynamicGameSummariesDefaultSortKey` | Default sort key. Built-in default: `LastUnlock`. |
| `DynamicGameSummariesDefaultSortDirectionKey` | Default direction key. Built-in default: `Descending`. |

`ResetDynamicGameSummariesCommand` returns this list to its default keys.

## Category summary list

Use this when you want a per-category rollup of the selected game's achievements.

```xml
<ItemsControl ItemsSource="{Binding DynamicCategorySummaries}" />
```

Each item has the same game-summary shape as `DynamicGameSummaries`, so existing game card templates render category cards unchanged. `Name` is the localized category label, and `CoverImagePath` is the category's art when it has any, falling back to the shared game cover or icon. `Progress`, `GoldCount`/`SilverCount`/`BronzeCount`, the rarity stats objects, `IsCompleted`, `UnlockedCount`, and `AchievementCount` describe only that category's achievements. `OpenAchievementWindow` opens the game's achievement window.

A category counts as completed when every capstone filed in it is unlocked, or when every achievement in it is unlocked. A capstone belongs to its own achievement's category, so a category is judged only by the capstones labelled with it — a capstone in a sibling or parent category neither completes it nor holds it back. Each row counts only the achievements labelled exactly that category, so a parent row does not absorb its subcategories.

`HasCategorySummaries` gates the section. It is `false`, and `DynamicCategorySummaries` is empty, when the selected game has fewer than two distinct category labels.

Filter dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| Completion | `DynamicCategorySummariesFilterOptions` | `DynamicCategorySummariesFilterKey` |

Sort dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| Sort | `DynamicCategorySummariesSortOptions` | `DynamicCategorySummariesSortKey` |
| Direction | `DynamicCategorySummariesSortDirectionOptions` | `DynamicCategorySummariesSortDirectionKey` |

Labels and defaults:

| Binding | Meaning |
| --- | --- |
| `DynamicCategorySummariesFilterLabel` | Current filter label. |
| `DynamicCategorySummariesSortLabel` | Current sort label. |
| `DynamicCategorySummariesSortDirectionLabel` | Current direction label. |
| `DynamicCategorySummariesDefaultFilterKey` | Default filter key. Built-in default: `All`. |
| `DynamicCategorySummariesDefaultSortKey` | Default sort key. Built-in default: `Default`. |
| `DynamicCategorySummariesDefaultSortDirectionKey` | Default direction key. Built-in default: `Descending`. |

The `Default` sort key preserves the game's custom category order regardless of direction. Direction only affects the `Name` and `Progress` sorts.

`ResetDynamicCategorySummariesCommand` returns this list to its default keys.

## Friend lists

The friend surface adds three linked dynamic lists driven by a shared scope: a friend list, a per-friend game summary list, and a per-friend-game achievement list. Reading any friend binding builds the friend runtime state on demand, so themes that never bind friend data pay no cost.

### Friend scope

The scope is a three-level cascade: a provider (which friend service), a user (which friend), then a game. Each level has a writable key, a read-only label, and a data-driven option collection. All three default to `All`.

| Level | SelectedValue | Label | ItemsSource |
| --- | --- | --- | --- |
| Provider | `DynamicFriendScopeProviderKey` | `DynamicFriendScopeProviderLabel` | `DynamicFriendScopeProviderOptions` |
| User (friend) | `DynamicFriendScopeUserKey` | `DynamicFriendScopeUserLabel` | `DynamicFriendScopeUserOptions` |
| Game | `DynamicFriendScopeGameKey` | `DynamicFriendScopeGameLabel` | `DynamicFriendScopeGameOptions` |

The provider, user, and game option collections are data-driven from the friends present in the current runtime state. Bind to them so the theme only shows scope values that exist.

`DynamicFriendScopeSummary` exposes the currently scoped friend as a single `FriendSummaryItem`, so a theme can show that friend's whole-library rarity/trophy rollup next to their scoped achievements. It is `null` in the all-friends scope.

`ResetDynamicFriendScopeCommand` returns the scope to its defaults. Unlike the other dynamic lists, the friend lists do not expose per-list default-key properties or per-list reset commands; the scope reset is the single reset entry point.

### Friend summary list

```xml
<ItemsControl ItemsSource="{Binding DynamicFriendSummaries}" />
```

Each item is a `FriendSummaryItem`.

Filter dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| One broad filter dropdown | `DynamicFriendSummariesFilterOptions` | `DynamicFriendSummariesFilterKey` |
| Last unlock | `DynamicFriendSummaryLastUnlockFilterOptions` | `DynamicFriendSummariesLastUnlockFilterKey` |

Sort dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| Sort | `DynamicFriendSummariesSortOptions` | `DynamicFriendSummariesSortKey` |
| Direction | `DynamicFriendSummariesSortDirectionOptions` | `DynamicFriendSummariesSortDirectionKey` |

Labels: `DynamicFriendSummariesFilterLabel`, `DynamicFriendSummariesSortLabel`, `DynamicFriendSummariesSortDirectionLabel`. Default state: filter `All`, sort `LastUnlock`, direction `Descending`.

Friends marked favorite are pinned to the front of this list ahead of non-favorites under every sort key and direction.

### Friend game summary list

```xml
<ItemsControl ItemsSource="{Binding DynamicFriendGameSummaries}" />
```

Each item is a `FriendGameAchievementSummary`. It shows the scoped friend's games, or the aggregate across friends when no single friend is scoped.

Filter dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| One broad filter dropdown | `DynamicFriendGameSummariesFilterOptions` | `DynamicFriendGameSummariesFilterKey` |
| Progress | `DynamicFriendGameProgressFilterOptions` | `DynamicFriendGameSummariesProgressFilterKey` |
| Activity | `DynamicFriendGameActivityFilterOptions` | `DynamicFriendGameSummariesActivityFilterKey` |

Sort dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| Sort | `DynamicFriendGameSummariesSortOptions` | `DynamicFriendGameSummariesSortKey` |
| Direction | `DynamicFriendGameSummariesSortDirectionOptions` | `DynamicFriendGameSummariesSortDirectionKey` |

Labels: `DynamicFriendGameSummariesFilterLabel`, `DynamicFriendGameSummariesSortLabel`, `DynamicFriendGameSummariesSortDirectionLabel`. Default state: filter `All`, sort `LastUnlock`, direction `Descending`. This list reuses the game summary progress, activity, and sort key vocabularies.

### Friend achievement list

```xml
<ItemsControl ItemsSource="{Binding DynamicFriendAchievements}" />
```

Each item is a `FriendAchievementDisplayItem`.

Filter dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| One broad filter dropdown | `DynamicFriendAchievementsFilterOptions` | `DynamicFriendAchievementsFilterKey` |
| Status | `DynamicFriendAchievementStatusFilterOptions` | `DynamicFriendAchievementsStatusFilterKey` |
| Progress | `DynamicFriendAchievementProgressFilterOptions` | `DynamicFriendAchievementsProgressFilterKey` |
| Rarity | `DynamicFriendAchievementRarityFilterOptions` | `DynamicFriendAchievementsRarityFilterKey` |
| Trophy | `DynamicFriendAchievementTrophyFilterOptions` | `DynamicFriendAchievementsTrophyFilterKey` |
| Category type | `DynamicFriendAchievementCategoryTypeFilterOptions` | `DynamicFriendAchievementsCategoryTypeFilterKey` |
| Customization | `DynamicFriendAchievementCustomizationFilterOptions` | `DynamicFriendAchievementsCustomizationFilterKey` |

Sort dropdowns:

| UI | ItemsSource | SelectedValue |
| --- | --- | --- |
| Sort | `DynamicFriendAchievementsSortOptions` | `DynamicFriendAchievementsSortKey` |
| Direction | `DynamicFriendAchievementsSortDirectionOptions` | `DynamicFriendAchievementsSortDirectionKey` |

Labels: `DynamicFriendAchievementsFilterLabel`, `DynamicFriendAchievementsSortLabel`, `DynamicFriendAchievementsSortDirectionLabel`. Default state: filter `All`, sort `UnlockTime`, direction `Descending`. This list reuses the library achievement filter and sort key vocabularies. It has no category label facet.

## Default state

Each dynamic list has current keys and default keys.

Current keys are what the user is looking at now, such as `DynamicGameSummariesProviderKey` or `DynamicAchievementsSortKey`. Bind ComboBoxes to current keys.

Default keys are the state the list should start from, or return to after a reset, such as `DynamicGameSummariesDefaultProviderKey` or `DynamicAchievementsDefaultSortKey`. A theme can write default keys with the same values used by normal ComboBoxes.

Defaults apply until the user changes that dynamic list. After the user changes it, changing a default key does not interrupt their current selection. Use the matching reset command when you want the current selection to return to the default.

## Filter keys

Achievement filter option collections expose these keys:

| Set | Keys |
| --- | --- |
| Status | `All`, `Unlocked`, `Locked` |
| Progress | `All`, `InProgress`, `NoProgress` |
| Rarity | `All`, `Common`, `Uncommon`, `Rare`, `UltraRare` |
| Trophy | `All`, `Platinum`, `Gold`, `Silver`, `Bronze` |
| Category type | `All`, `Base`, `DLC`, `Update`, `Subset`, `Singleplayer`, `Multiplayer`, `Progression`, `SideProgression`, `WinCondition`, `Collectable`, `Difficulty`, `Miscellaneous`, `Missable`, `Unobtainable`, `Stackable`, `Softcore`, `Hardcore` |
| Customization | `All`, `HasNotes`, `Capstone` |

The category type facet is available on the selected-game list (`DynamicAchievementsCategoryTypeFilterKey`), the library list (`DynamicLibraryAchievementsCategoryTypeFilterKey`), and the friend achievement list (`DynamicFriendAchievementsCategoryTypeFilterKey`, with options in `DynamicFriendAchievementCategoryTypeFilterOptions`).

Game summary filter option collections expose these keys:

| Set | Keys |
| --- | --- |
| Progress | `All`, `Completed`, `Incomplete`, `NotStarted` |
| Activity | `All`, `Played`, `Unplayed` |

Category summary filter option collections expose these keys:

| Set | Keys |
| --- | --- |
| Completion | `All`, `Completed`, `Incomplete` |

Friend summary filter option collections expose these keys:

| Set | Keys |
| --- | --- |
| Last unlock | `All`, `HasLastUnlock`, `NoLastUnlock` |

The friend game summary list reuses the game summary progress and activity keys, and the friend achievement list reuses the achievement status, progress, rarity, trophy, category type, and customization keys.

## Combining filters

Separate grouped ComboBoxes compose a multi-filter automatically. For example, if the status ComboBox writes `Locked` and the rarity ComboBox writes `Rare`, the list behaves like `Locked+Rare`.

You can also write a combined filter key directly:

```xml
<Button
    Content="Locked Rare"
    Command="{Binding SetDynamicAchievementsFilterCommand}"
    CommandParameter="Locked+Rare" />
```

Filters from different groups are combined with AND logic. Multiple keys from the same group use OR logic. For example, `Locked+Rare+UltraRare` means locked achievements that are rare or ultra rare.

Category type keys join the same grammar. For example, `Locked+Base+DLC` means locked achievements whose category type is base or DLC. An achievement with a multi-valued category type such as `Base|DLC` matches either key.

## Sort keys

Selected-game achievement sort keys:

`Default`, `Name`, `UnlockTime`, `Rarity`, `Status`, `Progress`, `Points`, `CollectionScore`, `PrestigeScore`, `TrophyType`, `CategoryType`, `CategoryLabel`, `Notes`

Library achievement sort keys:

`Name`, `Game`, `Provider`, `UnlockTime`, `Rarity`, `Status`, `Progress`, `Points`, `CollectionScore`, `PrestigeScore`, `TrophyType`, `CategoryType`, `CategoryLabel`, `Notes`

Game summary sort keys:

`Name`, `Provider`, `Progress`, `LastUnlock`, `LastPlayed`, `UnlockedCount`, `AchievementCount`

Category summary sort keys:

`Default`, `Name`, `Progress`

Friend summary sort keys:

`Name`, `Provider`, `LastUnlock`, `UnlockedCount`, `SharedGamesCount`

`DynamicFriendSummaries` pins friends marked favorite ahead of non-favorites regardless of the active sort key and direction; the sort applies within each group.

The friend game summary list reuses the game summary sort keys, and the friend achievement list reuses the library achievement sort keys.

Sort direction keys:

`Descending`, `Ascending`

## Provider keys

Provider dropdowns are data-driven. Bind to `DynamicLibraryAchievementsProviderOptions` or `DynamicGameSummariesProviderOptions` when possible so the theme only shows providers that exist in the user's library and can show counts.

Known provider keys:

`All`, `Steam`, `Epic`, `GOG`, `BattleNet`, `EA`, `Ubisoft`, `GameJolt`, `PSN`, `Xbox`, `GooglePlay`, `Apple`, `RetroAchievements`, `RPCS3`, `ShadPS4`, `Xenia`, `Manual`, `Exophase`, `Hoyoverse`

`FFXIV` is also a valid provider key. Like `GameJolt`, it surfaces under its own effective key rather than folding into another platform, and each has a dedicated static provider collection (`FFXIVGames` and `GameJoltGames`, listed on [Modern Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Modern-Bindings)). Because the provider dropdown option collections are data-driven from the keys actually present, both appear as their own options in `DynamicGameSummariesProviderOptions` and `DynamicLibraryAchievementsProviderOptions`, and are accepted by the `DynamicGameSummariesProviderKey` and `DynamicLibraryAchievementsProviderKey` filters.

Exophase-managed platform data uses the effective platform key when possible. For example, Exophase Battle.net data groups under `BattleNet`.

Manually tracked games resolve the same way when their link identifies a platform, for example a Steam manual link groups under `Steam`. Manual games without a resolvable platform stay under `Manual`.

## Commands

ComboBoxes should usually use writable key bindings. Commands still exist for buttons, segmented controls, or theme actions.

| Command | Parameter |
| --- | --- |
| `SetDynamicAchievementsGameCommand` | Game id key from `DynamicAchievementGameOptions`. |
| `SetDynamicAchievementsFilterCommand` | Achievement filter key or combined filter key. |
| `SetDynamicAchievementsCategoryTypeFilterCommand` | `All` or category type key. |
| `SetDynamicAchievementsCategoryLabelFilterCommand` | `All` or a category label of the current game. |
| `SortDynamicAchievementsCommand` | Selected-game achievement sort key. |
| `SetDynamicAchievementsSortDirectionCommand` | `Ascending` or `Descending`. |
| `FilterDynamicLibraryAchievementsByProviderCommand` | `All` or provider key. |
| `SetDynamicLibraryAchievementsFilterCommand` | Achievement filter key or combined filter key. |
| `SetDynamicLibraryAchievementsCategoryTypeFilterCommand` | `All` or category type key. |
| `SortDynamicLibraryAchievementsCommand` | Library achievement sort key. |
| `SetDynamicLibraryAchievementsSortDirectionCommand` | `Ascending` or `Descending`. |
| `SetDynamicFriendScopeProviderCommand` | `All` or provider key. |
| `SetDynamicFriendScopeUserCommand` | `All` or a friend key from `DynamicFriendScopeUserOptions`. |
| `SetDynamicFriendScopeGameCommand` | `All` or a game key from `DynamicFriendScopeGameOptions`. |
| `ResetDynamicFriendScopeCommand` | No parameter. |
| `FilterDynamicFriendSummariesByRunningGameCommand` | No parameter. Scopes the friend view to the currently running game. |
| `FilterDynamicFriendGameSummariesByRunningGameCommand` | No parameter. Scopes the friend view to the currently running game. |
| `FilterDynamicFriendAchievementsByRunningGameCommand` | No parameter. Scopes the friend view to the currently running game. |
| `SetDynamicFriendSummariesFilterCommand` | Friend summary filter key or combined filter key. |
| `SetDynamicFriendSummariesLastUnlockFilterCommand` | `All`, `HasLastUnlock`, or `NoLastUnlock`. |
| `SortDynamicFriendSummariesCommand` | Friend summary sort key. |
| `SetDynamicFriendSummariesSortDirectionCommand` | `Ascending` or `Descending`. |
| `SetDynamicFriendGameSummariesFilterCommand` | Game summary filter key or combined filter key. |
| `SetDynamicFriendGameSummariesProgressFilterCommand` | `All` or a game progress key. |
| `SetDynamicFriendGameSummariesActivityFilterCommand` | `All` or a game activity key. |
| `SortDynamicFriendGameSummariesCommand` | Game summary sort key. |
| `SetDynamicFriendGameSummariesSortDirectionCommand` | `Ascending` or `Descending`. |
| `SetDynamicFriendAchievementsFilterCommand` | Achievement filter key or combined filter key. |
| `SetDynamicFriendAchievementsStatusFilterCommand` | `All` or a status key. |
| `SetDynamicFriendAchievementsProgressFilterCommand` | `All` or a progress key. |
| `SetDynamicFriendAchievementsRarityFilterCommand` | `All` or a rarity key. |
| `SetDynamicFriendAchievementsTrophyFilterCommand` | `All` or a trophy key. |
| `SetDynamicFriendAchievementsCategoryTypeFilterCommand` | `All` or category type key. |
| `SetDynamicFriendAchievementsCustomizationFilterCommand` | `All` or a customization key. |
| `SortDynamicFriendAchievementsCommand` | Library achievement sort key. |
| `SetDynamicFriendAchievementsSortDirectionCommand` | `Ascending` or `Descending`. |
| `FilterDynamicGameSummariesByProviderCommand` | `All` or provider key. |
| `SetDynamicGameSummariesFilterCommand` | Game summary filter key or combined filter key. |
| `SortDynamicGameSummariesCommand` | Game summary sort key. |
| `SetDynamicGameSummariesSortDirectionCommand` | `Ascending` or `Descending`. |
| `SetDynamicCategorySummariesFilterCommand` | Category summary filter key. |
| `SortDynamicCategorySummariesCommand` | Category summary sort key. |
| `SetDynamicCategorySummariesSortDirectionCommand` | `Ascending` or `Descending`. |
| `ResetDynamicAchievementsCommand` | No parameter. |
| `ResetDynamicLibraryAchievementsCommand` | No parameter. |
| `ResetDynamicGameSummariesCommand` | No parameter. |
| `ResetDynamicCategorySummariesCommand` | No parameter. |

## Current limits

There is one state per dynamic list. Multiple ComboBoxes can control the same list and stay in sync, but two independent `DynamicLibraryAchievements` or `DynamicGameSummaries` lists with different provider filters at the same time are not separate yet.

Use manual ComboBox items when a theme needs to hide specific options. Use the built-in option collections when you want automatic localization and counts.
