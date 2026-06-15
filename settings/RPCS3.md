## What This Tab Does

The RPCS3 tab points the plugin at the RPCS3 installation so it can derive the trophy data paths it needs.

## Options

- **Enable this platform**: Turns RPCS3 trophy scanning on or off.
- **Use Exophase for Metadata**: Keeps native achievement data but uses Exophase to fill missing metadata. This requires Exophase authentication.
- **RPCS3 executable path**: Stores the path to `rpcs3.exe`.
- **Browse**: Opens a file picker for the executable.
- **Status card**: Shows whether the plugin can resolve the expected RPCS3 state from that path.

## Common Setup Flow

1. Enable the provider.
2. Point the tab at `rpcs3.exe`.
3. Verify the status card, then refresh the games you want to import.

## Related Docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The tab expects the executable path, not just the install folder.
- If RPCS3 is moved after setup, update the path here before troubleshooting anything else.
- Exophase metadata requires [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) to be authenticated.






