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

## Toast and Frame Overrides

The unlock toast, the separate game-completion notification, and the framed unlock/completion screenshot are overridable. A theme replaces the toast body template (`PlayAch.Template.AchievementToast`), the screenshot frame template (`PlayAch.Template.ScreenshotFrame`), and, optionally, the slide-in, slide-out, and countdown-bar animations (the `PlayAch.Storyboard.Toast*` keys) by defining those keys in a `ResourceDictionary` it **merges into its own resources**. Merely dropping the file into the theme folder without merging it has no effect. When the theme does not define the key, the bundled default is used. See [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides) for the keys, the `IsGameCompleted`/`IsCompletionAchievement` completion contract and palette, and which animation values the plugin supplies at runtime.

## Related

- [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration)
- [Migrating From Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/Migrating-From-Legacy)
