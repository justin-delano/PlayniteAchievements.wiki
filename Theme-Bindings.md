Use this index only if you are editing a theme.

## Current bindings

- [Dynamic Lists](https://github.com/justin-delano/PlayniteAchievements/wiki/Dynamic-Lists) - recommended for new sortable and filterable theme lists.
- [Modern Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Modern-Bindings)

## Legacy names

- [Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings)

## Shared desktop theme controls

These are the theme-facing element names registered for the modern (`Achievement*`) family. Use the element name (without the `Control` suffix) in theme XAML.

- `AchievementButton`
- `AchievementProgressBar`
- `AchievementCompactList`
- `AchievementCompactUnlockedList`
- `AchievementCompactLatest` (the selected game's newest unlock as a single icon; see [Latest unlocked achievement](https://github.com/justin-delano/PlayniteAchievements/wiki/Modern-Bindings#latest-unlocked-achievement))
- `AchievementCompactLockedList`
- `AchievementBarChart`
- `AchievementPieChart`
- `AchievementChart` (legacy alias that resolves to `AchievementBarChart`)
- `AchievementStats`
- `AchievementDataGrid`
- `AchievementViewItem`
- `AchievementFriendSummariesGrid`
- `AchievementFriendGameSummariesGrid`
- `AchievementFriendAchievementsGrid`
- `AchievementToast`

The SuccessStory-compatible `Plugin*` element names are listed on [Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings).

You can enable or disable most of these controls from their Desktop Theme Integration page in [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display). A disabled control collapses and reserves no space in the theme layout. Each setting also applies to the SuccessStory-compatible `Plugin*` counterpart of the control. The friend grid controls, `AchievementCompactLatest`, and `AchievementToast` have no enable setting; the `AchievementToast` override is covered in the section below.

## Toast and frame overrides

The unlock toast, the separate game-completion notification, and the framed unlock/completion screenshot are overridable. A theme replaces the toast body template (`PlayAch.Template.AchievementToast`), the screenshot frame template (`PlayAch.Template.ScreenshotFrame`), and, optionally, the slide-in, slide-out, and countdown-bar animations (the `PlayAch.Storyboard.Toast*` keys) by defining those keys in a `ResourceDictionary` — merged into the theme's own resources (recommended, so the template resolves with the theme's full resource context), or as a standalone `PlayniteAchievements/AchievementToast.xaml` / `PlayniteAchievements/ScreenshotFrame.xaml` in the theme folder, which the plugin parses directly even when the theme never merges it. The override file may merge the plugin's `NotificationResources.xaml` for the PlayAch brushes, converters, badges, and shared text-line templates the bundled notifications use. A theme can also override the toast corner and display time with the `PlayAch.Toast.Position` and `PlayAch.Toast.DurationSeconds` resources. When the theme does not define a key, the user's installed custom template (if any) or the bundled default is used. A theme-provided template controls its surface's layout, so the plugin's per-user appearance customization on the Notifications -> Appearance settings page applies only to the extent the template binds the surface style properties; users can turn off *Use my theme's design when available* per surface to force the plugin template (the bundled default honors every appearance setting). The user-selectable toast background image and the provider-icon column render in the bundled templates by default; an override can adopt the documented bindings and single-source GIF host. See [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides) for the keys, the appearance-customization bindings, the `IsGameCompleted`/`IsCompletionAchievement` completion contract and palette, and which animation values the plugin supplies at runtime.

## Related

- [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration)
- [Migrating From Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/Migrating-From-Legacy)
