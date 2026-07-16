Use this index only if you are editing a theme.

## Current Bindings

- [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists) - recommended for new sortable and filterable theme lists.
- [Modern Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Modern-Bindings)

## Legacy Names

- [Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings)

## Shared Desktop Theme Controls

Current modern controls:

- `AchievementCompactListControl`
- `AchievementDataGridControl`
- `AchievementCompactUnlockedListControl`
- `AchievementCompactLockedListControl`
- `AchievementProgressBarControl`
- `AchievementStatsControl`
- `AchievementButtonControl`
- `AchievementViewItemControl`
- `AchievementPieChartControl`
- `AchievementBarChartControl`

You can enable or disable each control from its Desktop Theme Integration page in [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display).

## Toast Overrides

The unlock toast is separately overridable. A theme replaces the toast body template (`PlayAch.Template.AchievementToast`) and, optionally, the slide-in, slide-out, and countdown-bar animations (the `PlayAch.Storyboard.Toast*` keys) by defining those keys in a `ResourceDictionary` it **merges into its own resources** — for example a `PlayniteAchievements/AchievementToast.xaml` file referenced from the theme's `Constants.xaml`. Merely dropping the file into the theme folder without merging it has no effect. When the theme does not define the key, the bundled default is used. See the repository's `docs/theme-toast-overrides.md` for the keys, supported bindings, and which animation values the plugin supplies at runtime.

## Related

- [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration)
- [Migrating From Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/Migrating-From-Legacy)
