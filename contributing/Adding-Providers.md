This guide covers implementing a new `IDataProvider` (an automatic scraper or API fetcher) or a new `IManualSource` (a searchable source for manual linking).

## Adding a data provider

1. Implement the provider

   Create `source/Providers/YourProvider/YourProviderDataProvider.cs`. Extend `DataProviderBase<YourProviderSettings>` and implement `IDataProvider`. `DataProviderBase` supplies default `GetSettings` and `ApplySettings` implementations backed by your settings type.

   The interface requires:
   - `ProviderName`, `ProviderKey`, `ProviderIconKey`, and `ProviderColorHex`.
   - `IsCapable(Game game)` to decide whether the provider handles a given game.
   - `IsAuthenticated`, reporting only whether credentials are present (the enabled state is tracked separately by `ProviderRegistry`).
   - `AuthSession`, returning an `ISessionManager` when the provider has external auth, or `null` otherwise.
   - `Friends`, returning an `IFriendsProvider` when the provider supports friends, or `null` otherwise.
   - `RefreshAsync(...)` to fetch and map achievement data, reporting progress through the `onGameStarting` and `onGameCompleted` callbacks.
   - `CreateSettingsView()`, returning a `ProviderSettingsViewBase` for the settings UI, or `null` when the provider needs no custom UI.

2. Add authentication (if needed)

   For providers with a login, implement `ISessionManager` and return the instance from `AuthSession`. It handles `ProbeAuthStateAsync` (reading auth state from the source of truth), `AuthenticateInteractiveAsync` (interactive login via WebView or browser), and `ClearSession`.

3. Add an icon

   Add a geometry to `source/Providers/ProviderIcons.xaml` with an `x:Key` that matches the provider's `ProviderIconKey` (for example `x:Key="ProviderIconYourNewKey"`).

4. Add settings

   Create `source/Providers/YourProvider/YourProviderSettings.cs` extending `ProviderSettingsBase`, override `ProviderKey`, and add any configuration properties. `ProviderSettingsBase` provides JSON serialization; `ProviderRegistry` handles persistence and three-way merge during edit sessions. For a settings screen, add a `ProviderSettingsViewBase` (a XAML view plus code-behind, as in `EpicSettingsView`) and return it from `CreateSettingsView()`.

Registration is automatic. `ProviderRegistry` discovers every non-abstract `IDataProvider` in the assembly by reflection and constructs it, injecting constructor parameters it recognizes: `ILogger`, `PlayniteAchievementsSettings`, `IPlayniteAPI`, a plugin-data path string, or any registered shared service. There is no provider list to edit.

## Adding a manual source

`IManualSource` represents a source you can search on demand from the Manual Tracking UI.

1. Implement the source

   Create `source/Providers/Manual/YourManualSource.cs` implementing `IManualSource`. Provide `SourceKey`, `SourceName`, `IsAuthenticated`, and `AuthSession`, then implement `SearchGamesAsync` to discover games, `GetAchievementsAsync` to return achievement objects for a linked game, and `ResolveProviderPlatformKey` to map a source game to the provider key used for display.

2. Register the source

   Add an instance to the `_sources` list in the `ManualSourceRegistry` constructor (`source/Providers/Manual/ManualSourceRegistry.cs`). `GetSourceByKey` and `GetAllSources` derive from that list. If the source needs post-processing after a fetch (such as applying rarity), wire it into `GetPostProcessorByKey`.

## Testing your implementation

- Build the solution (`source/PlayniteAchievements.sln`) or the project (`source/PlayniteAchievements.csproj`).
- Load the built extension via Playnite's Developer mode, or pack a `.pext` and install it in Playnite.
