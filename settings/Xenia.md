## What this tab does

The Xenia tab lets the plugin read your local Xbox 360 achievements from your Xenia emulator's account directory by scanning the `.gpd` profile files.

## Options

- **Enable this platform**: Turns Xenia achievement scanning on or off.
- **Account Path**: The directory where your Xenia player profile data is located.
- **Browse**: Opens a folder picker so you can select your account path.
- **Use Exophase for Metadata**: Keeps native achievement data but fills missing metadata from Exophase. This requires an Exophase sign-in.

The status card above the path shows whether the plugin found the `Account` file inside the provided path.

## Finding your account path

The plugin needs the deepest folder of your specific Xenia profile. By default, games and profiles are stored under the `content` folder near your Xenia executable, or in your Documents directory if you are not running in portable mode.

The correct directory usually follows this structure:

`<Xenia Path>\content\<Account ID>\FFFE07D1\00010000\<Account ID>\`

You will know you are in the correct folder if there is a file named exactly `Account` sitting in it alongside any generated `.gpd` game profiles.

## Common setup flow

1. Enable the platform.
2. Under "Xenia Connection", use **Browse** or paste the path to your account directory.
3. Confirm the status card turns green and shows a success state.
4. Close settings and refresh the games you want to import.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The plugin only tracks achievement progress that Xenia writes locally to the profile's `.gpd` files.
- Games added through the EmuLibrary add-on can be refreshed while uninstalled: the plugin uses the game's EmuLibrary id to locate its source files, for example on the original drive or network share, when it needs the title ID.
- A refresh that cannot locate a game's data leaves previously fetched achievements in place instead of clearing them.
- Point the plugin at the exact inner account directory, not the root `xenia.exe` folder. Otherwise it reports "Not a valid Xenia account path (missing Account file)".
- Exophase metadata requires the [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) to be signed in.
