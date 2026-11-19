ShadPS4 reads PlayStation 4 trophies from the shadPS4 emulator's data folders and has no sign-in; read this page to point the plugin at your shadPS4 roots.
The Enable this platform switch at the top of the page turns ShadPS4 trophy tracking on or off.

## Which games it covers

- Any game given a ShadPS4 Match ID through the platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
- A game that launches with a shadPS4 emulator in Playnite.
- A game whose install folder or ROM path contains a PS4 title ID, or whose trophy set id can be read from its `sce_sys
pbind.dat`, that matches trophy data found under one of the configured roots.
  The trophy set id is read from a dumped game folder or from inside a packed `.zar` image.
- Games imported by the EmuLibrary add-on can be refreshed while uninstalled, because their source files are found through EmuLibrary's mappings.

## Settings

- **Root Folder**: a list of shadPS4 roots, one per install; each entry may be the emulator's install folder or its data folder, and titles are looked up across every entry in order. **Add** adds a row, **Browse** picks the folder for a row, and **Remove** deletes a row (`%AppData%\shadPS4`).

The status card above the list shows whether a supported trophy layout was found.

## Notes

- Both the emulator install folder and the data folder are accepted as a root; the trophy layout underneath is detected automatically.
- If the status card is red, fix the folder first; refreshing does not repair a bad path or missing trophy files.
- Trophy names and descriptions follow the Language setting on the [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General) page and fall back to the trophy pack's default language.
- Rarity comes from Exophase while the ShadPS4 row's Rarity on [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata) is Exophase, its default; trophies Exophase has no share for keep a rarity that follows the trophy grade.
- A refresh that cannot locate a game's trophy data leaves the trophies already fetched in place.
- A Match ID override can be a trophy set id such as `NPWR10146_00` or a title ID such as `CUSA01623`; a title ID only matches trophies stored in shadPS4's older `game_data` layout, and otherwise the game is matched as if no override were set.
