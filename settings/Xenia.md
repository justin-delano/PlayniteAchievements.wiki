## What This Tab Does

The Xenia tab allows the plugin to read your local Xbox 360 achievements from your Xenia emulator's account directory by scanning your `.gpd` profile files. 

## Options

- **Enable this platform**: Turns Xenia achievement scanning on or off.
- **Use Exophase for Metadata**: Keeps native achievement data but uses Exophase to fill missing metadata. This requires Exophase authentication.
- **Account Path**: The directory where your Xenia player profile data is located.
- **Browse**: Opens a folder picker so you can find and select your account path.
- **Status card**: Shows an indicator of whether the plugin successfully located the `Account` file inside the provided path.

## Finding Your Account Path

The plugin needs the deepest folder of your specific Xenia profile. By default, games and profiles are stored under the `content` folder near your Xenia executable or in your Documents directory (if not running in portable mode). 

The correct directory usually follows this structure:

`<Xenia Path>\content\<Account ID>\FFFE07D1\00010000\<Account ID>\`

You will know you are in the correct folder if there is a file named exactly `Account` sitting in it alongside any generated `.gpd` game profiles.

## Common Setup Flow

1. Enable the provider.
2. Under "Xenia Connection", use **Browse** or paste the path to your account directory.
3. Validate that the status card turns green and says "Xenia account path verified."
4. Close settings and refresh the games you want to import.

## Related Docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The plugin only tracks achievement progress that Xenia locally writes to the profile's `.gpd` files. 
- Games added through the EmuLibrary add-on can be refreshed while uninstalled: the plugin decodes the game's EmuLibrary id to locate its source files (for example on the original drive or network share) when it needs the title ID.
- A refresh that cannot locate a game's data leaves previously fetched achievements in place instead of clearing them.
- You MUST point the plugin at the exact inner account directory, not just the root `xenia.exe` folder! Otherwise, it will complain "Not a valid Xenia account path (missing Account file)".
- Exophase metadata requires [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) to be authenticated.
