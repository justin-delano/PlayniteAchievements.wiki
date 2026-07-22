## What this tab does

The Filters tab removes achievements from achievement views or only excludes them from summaries.

## What the controls do

- **Search box**: Filters by achievement name, description, API name, category label, or category type.
- **Filter by Category Type**: Narrows the grid to selected category types.
- **Filter by Category Label**: Narrows the grid to selected category labels.
- **State filter**: Shows All, Filtered Out, Filtered Out of Summaries, or Unfiltered achievements.
- **Filter Out**: Removes the achievement from achievement views and summaries.
- **Filter Out of Summaries**: Keeps the achievement visible but excludes it from summaries, charts, totals, and completion calculations that use summary data.
- **Select All / Deselect All**: Changes the current visible selection.
- **Reset**: Clears this game's achievement filters.
- **Visible-row actions**: Applies filtering changes to the rows currently shown after search and filter controls are applied.

## What persists across cache clears

- Full achievement filters persist across cache clears.
- Summary-only achievement filters persist across cache clears.

## How the two filters interact

- **Filter Out** is stronger than **Filter Out of Summaries**.
- When an achievement is filtered out fully, it is also effectively excluded from summaries.
- The summary-only checkbox is only useful for achievements that remain visible.

## Related docs

- [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Tag Sync](https://github.com/justin-delano/PlayniteAchievements/wiki/Tag-Sync)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)

## Gotchas

- Filters are per-game custom data.
- Filtering changes what later views and summaries use. It does not delete provider data from the cache.
- Game-level summary exclusion still lives in [Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
