Adding a new provider or manual source expands what this plugin can do. This guide takes you through the steps required to implement and wire up a new `IDataProvider` or `IManualSource`.

## Adding a New Data Provider

`IDataProvider` represents an automatic data scraper or API fetcher. When adding one:

1. **Implement `IDataProvider`**
   Create your provider in `source/Providers/YourProvider/YourDataProvider.cs`. It dictates its own name, key, logic for whether it can parse a particular game (`IsCapable`), and handles the core `RefreshAsync` loop.
   You must implement:
   - `ProviderName`, `ProviderKey`, `ProviderIconKey` and `ProviderColorHex`.
   - `IsCapable(Game game)` to determine if it should trigger on a specific game.
   - `IsAuthenticated` if you have login criteria.
   - `RefreshAsync(...)` to pull and map the achievement data.

2. **Add an Icon**
   Open `source/Providers/ProviderIcons.xaml` and add a new geometry (like `x:Key="ProviderIconYourNewKey"`).
   Match this to what you set your `ProviderIconKey` to be in code.

3. **Register the Provider**
   Open `source/Providers/ProviderInitializationStrategy.cs` and add it to the `List<IDataProvider>` within `CreateProviders()`. This ensures the plugin discovers it.

4. **Add Settings (Optional but Recommended)**
   If your provider needs configuration (like an Enable toggle or API keys):
   - Add properties to `source/Models/Settings/PersistedSettings.cs` (e.g., `YourProviderEnabled`).
   - Sync the state in `source/Providers/ProviderRegistry.cs` so the core logic respects the toggle.
   - Add UI for it in `source/Views/SettingsControl.xaml` and link it to the settings view models.

## Adding a New Manual Source

`IManualSource` represents unstructured sources you can search through dynamically from the Manual Tracking menus.

1. **Implement `IManualSource`**
   Create a class in `source/Providers/Manual/YourManualSource.cs` implementing `IManualSource`. Handle `SearchGamesAsync` to discover items, and `GetAchievementsAsync` to return fresh achievement objects when paired.

2. **Register the Source**
   Open `source/Providers/Manual/ManualAchievementsProvider.cs`. Add your new source:
   - Declare an instance of your new manual source class as a private readonly field.
   - Initialize it in the provider's constructor.
   - Inside `GetSourceByKey()`, add it to the switch map for `link.SourceKey`.
   - Update `GetAllSources()` to reflect your newly added source.

## Testing Your Implementation

- Build the project from the root folder.
- Drop the `.pext` into Playnite or load the extension via Playnite's Developer mode.