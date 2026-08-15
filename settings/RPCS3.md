## What this tab does

The RPCS3 tab points the plugin at your RPCS3 executable so it can find the trophy data it reads.

## Options

- **Enable this platform**: Turns RPCS3 trophy scanning on or off.
- **Executable Path**: The path to `rpcs3.exe`.
- **Browse**: Opens a file picker for the executable.
- **Use Exophase for Metadata**: Keeps native achievement data but fills missing metadata from Exophase. This requires an Exophase sign-in.

The status card above the path shows whether the plugin can find the trophy data from that path.

## Common setup flow

1. Enable the platform.
2. Point the tab at `rpcs3.exe`.
3. Confirm the status card, then refresh the games you want to import.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The tab expects the executable path, not just the install folder.
- If RPCS3 is moved after setup, update the path here before troubleshooting anything else.
- A `dev_hdd0` relocated through RPCS3's virtual file system settings (`config/vfs.yml`) is followed automatically; trophy data is read from wherever RPCS3 actually writes it.
- Games never booted in RPCS3 still get their full trophy list (all locked, with icons) read from the disc image or install folder; unlock data appears once RPCS3 creates the game's trophy folder on first boot.
- Disc dumps are read as-is. An unextracted `.iso` works the same as an extracted folder, and the image may be referenced either by the game's install folder or by its ROM list.
- An NPWR override also works for a game RPCS3 has never booted: the trophy list is read from the disc image or install folder for the set you name.
- If the emulator attached to a game in Playnite points at a different RPCS3 copy than the one set here, and that copy holds no trophy profile, the plugin falls back to the installation configured on this tab.
- A disc image holding several same-title trophy sets (multi-region dumps) is treated as ambiguous and left unmatched rather than guessing; set an NPWR override on the game to pick one.
- Games added through the EmuLibrary add-on can be refreshed while uninstalled: the plugin uses the game's EmuLibrary id to locate its source files, for example on the original drive or network share.
- A refresh that cannot locate a game's trophy data leaves previously fetched achievements in place instead of clearing them.
- Trophy names and descriptions follow the **Language** setting on the [General page](https://github.com/justin-delano/PlayniteAchievements/wiki/General), not RPCS3's own system language. A game only has the languages its trophy pack shipped with; anything else falls back to the pack's default language. Changing the language takes effect on the next refresh of that game.
- Exophase metadata requires the [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) to be signed in.
- Multipack collections (one disc with several trophy sets, like The Sly Collection) look up Exophase by each trophy set's own title, since Exophase has no pages for collections. A per-game [Exophase rarity slug override](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides) instead forces one page for the whole collection.


