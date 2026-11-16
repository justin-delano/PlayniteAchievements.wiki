The Themes tab covers theme migration and the desktop theme controls the plugin exposes to themes; read it if you use a theme that shows achievement data.
Its page list has two groups: Theme Migration and Desktop Theme Integration.

## Theme Migration

The **Theme Migration** page lists installed themes that still reference SuccessStory and offers **Limited Migration**, **Full Migration**, a **Custom** expander with a Legacy or Modern switch per control, and a **Revert Theme** section.
The same page appears on the Display tab, and both copies act on the same state.
See [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration) for what each mode changes.

## Desktop Theme Integration

There is one page per theme control: Achievement Grid, Compact List, Compact Unlocked List, Compact Locked List, Progress Bar, Stats, Button, View Item, Pie Chart, and Bar Chart.
Every page has an **Enabled** switch (on) and a live preview.
A disabled control collapses in the theme and reserves no space.
The switch also governs the control's SuccessStory-compatible `Plugin*` counterpart, so a legacy theme loses the same control at the same time.
Element names and bindings are listed on [Theme Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings), with the legacy names on [Legacy Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Legacy-Bindings).

Only the three compact list pages carry extra options.

- **Show Rarity Bar**: the rarity bar on each icon, set separately for each of the three lists (on). The Compact Unlocked List setting also covers the `AchievementCompactLatest` element. In the legacy `Plugin*` counterparts it hides the percent text along with the bar.
- **Show Rarity Glow on Unlocked Icons**: the rarity glow on unlocked icons (Compact List and Compact Unlocked List; on).
- **Sort By** with a direction toggle: **Default**, **Unlock Time**, or **Rarity** (all three lists; Default).

The Achievement Grid page has no grid options; the theme grid's columns, sort, and control bar are set from its right-click **Display Settings...** menu like any other grid (see [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window)).
The Bar Chart control renders the Achievements Over Time chart with preset ranges only, **7D**, **1M**, **3M**, **1Y**, and **All**, and has no custom range or granularity picker.
