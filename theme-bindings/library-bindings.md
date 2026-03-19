# Library Bindings

All library and overview bindings still come from the `PluginSettings` root object.

Use the split docs below:

- `native-library-bindings.md` for new `Achievement*` layouts and native naming
- `legacy-library-bindings.md` for legacy layouts, Aniki ReMake compatibility, and old `Plugin*` names

Shared root commands:

| Path | Type | Notes |
| --- | --- | --- |
| `OpenAchievementWindow` | `ICommand` | Opens the library or overview achievement window. |
| `RecentRefreshCommand` | `ICommand` | Refreshes recently played games. |
| `FavoritesRefreshCommand` | `ICommand` | Refreshes favorites. |
| `FullRefreshCommand` | `ICommand` | Refreshes all configured sources. |
| `InstalledRefreshCommand` | `ICommand` | Refreshes installed games. |

Use one set of names per layout. Do not mix native summary names and legacy trophy-style helpers unless you are deliberately targeting an older theme.
