This page is for contributors implementing a new `IDataProvider` (an automatic scraper or API fetcher) or a new `IManualSource` (a searchable source for linked definitions).

## Adding a data provider

1. Implement the provider

   Create `source/Providers/YourProvider/YourProviderDataProvider.cs`, extend `DataProviderBase<YourProviderSettings>`, and implement `IDataProvider`.
   `DataProviderBase` supplies `ProviderSettings` and the `GetSettings` and `ApplySettings` implementations backed by your settings type.

   The interface requires:
   - `ProviderName`, `ProviderKey`, `ProviderIconKey`, and `ProviderColorHex`.
   - `IsCapable(Game game)` to decide whether the provider handles a given game.
   - `IsAuthenticated`, reporting only whether credentials are present; the enabled state is tracked separately.
   - `AuthSession`, returning an `ISessionManager` when the provider has external auth, or `null` otherwise.
   - `Friends`, returning an `IFriendsProvider` when the provider supports friends, or `null` otherwise.
   - `RefreshAsync(IReadOnlyList<Game> gamesToRefresh, Action<Game> onGameStarting, Func<Game, GameAchievementData, Task> onGameCompleted, CancellationToken cancel)`, returning a `Task<RebuildPayload>` and reporting each game through the two callbacks.
   - `CreateSettingsView()`, returning a `ProviderSettingsViewBase` for the settings UI, or `null` when the provider needs no custom UI.

   The constructor may take any of `ILogger`, `PlayniteAchievementsSettings`, `IPlayniteAPI`, a registered shared service, or a `string` whose parameter name contains `path` (the plugin user-data path).
   `ProviderRegistry` discovers every non-abstract `IDataProvider` in the assembly by reflection and tries constructors from the longest parameter list down, so there is no provider list to edit.

2. Add authentication (if needed)

   Implement `ISessionManager` and return it from `AuthSession`.
   It provides `ProviderKey`, `ProbeAuthStateAsync(CancellationToken)`, `AuthenticateInteractiveAsync(bool forceInteractive, CancellationToken, IProgress<AuthProgressStep>)`, and `ClearSession()`.

3. Add settings

   Create `source/Providers/YourProvider/YourProviderSettings.cs` extending `ProviderSettingsBase` and override `ProviderKey`.
   The base class supplies `IsEnabled`, `Clone`, `CopyFrom`, `SerializeToJson`, and `DeserializeFromJson`; the JSON is stored per provider key in `Persisted.ProviderSettings`.
   For a settings screen, add a `ProviderSettingsViewBase` (a XAML view plus code-behind, as in `EpicSettingsView`) and return it from `CreateSettingsView()`.

4. Add the display name, icon, and ordering

   Add `LOCPlayAch_Provider_<Key>` to `source/Localization/en_US.xaml`; the registry reads it for the provider's display name.
   Add a geometry to `source/Providers/ProviderIcons.xaml` whose `x:Key` matches `ProviderIconKey` (the fallback convention is `ProviderIcon<Key>`).
   Add the key to the `ProviderDisplayOrder` and `ProviderRefreshOrder` arrays in `source/PlayniteAchievementsPlugin.cs`; unlisted keys sort last.

5. Optional capability interfaces

   - `IAchievementPageLinkProvider` supplies achievement page links.
   - `IProfileLinkProvider` describes the platform's public profile page address, which the showcase profile card links to.
   - `IInGameProgressSource` makes the provider a source for the in-game unlock monitor; `IInGamePollingExempt` marks a provider whose data cannot change while a game runs, so the monitor skips its games.
   - `IOfflineRefreshFallbackProvider` lets a current-user refresh produce a result without live web authentication.
   - `IProviderOverride` (in `Providers/Overrides/`) lets the user bind a single game to this provider's data source through the override UI.
   - `IAuthRefreshable` (in `Providers/Settings/`) is for settings views that can refresh the authentication status they display.
   - `IRefreshAuthContextReceiver` receives the shared refresh auth context at the start and end of a refresh, and `IRefreshAuthArtifactSource` supplies an auth artifact from a probe result (both in `Services/Refresh/RefreshEntryPoint.cs`).

6. Theme impact

   Dynamic lists and provider filter options pick up the new key automatically.
   A static `<Key>Games` collection on the binding root exists only if you add one to `ModernThemeBindings` and `PluginSettings`.

7. Tests

   Add tests under `tests/PlayniteAchievements.Tests` and link every source file they need with a `Compile Include ... Link` entry, as described in [Getting Started](https://github.com/justin-delano/PlayniteAchievements/wiki/Getting-Started).

## Adding a definitions source

`IManualSource` represents a source you can search on demand from the Link Definitions window, whose achievement list a custom-tracked game links to.

1. Implement the source

   Create `source/Providers/Manual/YourManualSource.cs` implementing `IManualSource`.
   Provide `SourceKey`, `SourceName`, `IsAuthenticated`, and `AuthSession`, then implement `SearchGamesAsync(query, language, ct)` to discover games, `GetAchievementsAsync(sourceGameId, language, ct)` to return achievement objects for a linked game, and `ResolveProviderPlatformKey(sourceGameId)` to map a source game to the provider key used for display.

2. Register the source

   Add an instance to the `_sources` list in the `ManualSourceRegistry` constructor (`source/Providers/Manual/ManualSourceRegistry.cs`); `GetSourceByKey` and `GetAllSources` derive from that list.
   If the source needs post-processing after a fetch (such as applying rarity), wire it into `GetPostProcessorByKey`.

## Testing your implementation

Build the solution (`source/PlayniteAchievements.sln`) or the project (`source/PlayniteAchievements.csproj`), then load the built extension through Playnite's Developer mode or pack a `.pext` from `bin\Release` and install it.
