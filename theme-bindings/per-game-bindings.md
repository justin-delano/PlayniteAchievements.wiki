# Per-Game Bindings

All per-game theme bindings still come from the `PluginSettings` root object.

Use the split docs below:

- `native-per-game-bindings.md` for new `Achievement*` layouts and native naming
- `legacy-per-game-bindings.md` for legacy layouts, Aniki ReMake compatibility, and old `Plugin*` names

Shared root context:

| Path | Type | Notes |
| --- | --- | --- |
| `SelectedGame` | `SelectedGameBindingContext` | Theme-facing selected game wrapper. |
| `SelectedGame.Id` | `Guid` | Selected game id. |
| `SelectedGame.Name` | `string` | Game name. |
| `SelectedGame.DisplayName` | `string` | Alias for `Name`. |
| `SelectedGame.CoverImageObjectCached` | `string` | Full path to the cover image. |
| `SelectedGame.DisplayBackgroundImageObject` | `string` | Full path to the background image. |
| `SelectedGameCoverPath` | `string` | Same cover path exposed at the root. |
| `SelectedGameBackgroundPath` | `string` | Same background path exposed at the root. |
| `OpenGameAchievementWindow` | `ICommand` | Opens the detailed achievement view for the selected game. |
| `OpenFullscreenAchievementWindow` | `ICommand` | Opens the selected game's fullscreen achievement window. |
| `SingleGameRefreshCommand` | `ICommand` | Refreshes achievement data for the selected game. |

Use one contract per layout. Do not mix native and legacy names in the same control unless you are intentionally targeting backward compatibility.
