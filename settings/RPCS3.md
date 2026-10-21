RPCS3 reads PlayStation 3 trophies from the RPCS3 emulator's trophy data and has no sign-in; read this page to point the plugin at your RPCS3 installs.
The Enable this platform switch at the top of the page turns RPCS3 trophy tracking on or off.

## Which games it covers

- Any game given an RPCS3 NP Communication ID through the platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
- A game whose library source name contains RPCS3, or that launches with an RPCS3 emulator in Playnite, provided trophy data can be found for it.
- A game that launches with a specific RPCS3 emulator reads that install's trophy data; otherwise the executables configured below are tried in order.
- Games imported by the EmuLibrary add-on can be refreshed while uninstalled, because their source files are found through EmuLibrary's mappings.

## Settings

- **Executable Path**: a list of `rpcs3.exe` paths, one per RPCS3 install; **Add** adds a row, **Browse** picks the executable for a row, and **Remove** deletes a row (empty).

The status card above the list shows whether trophy data can be found from the configured paths.

## Notes

- A game RPCS3 has never booted still gets its full trophy list, all locked, read from its disc image or install folder; unlock data appears once RPCS3 creates the game's trophy folder on first boot. An unextracted `.iso` works the same as an extracted folder.
- A `dev_hdd0` relocated through RPCS3's virtual file system settings is followed automatically.
- A disc image holding several same-title trophy sets, such as a multi-region dump, is left unmatched rather than guessed; set the NP Communication ID override on that game to pick one.
- Trophy names and descriptions follow the Language setting on the [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General) page and fall back to the trophy pack's default language.
- Rarity comes from Exophase while the RPCS3 row's Rarity on [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata) is Exophase, its default, with one Exophase page per trophy set for a collection that holds several; trophies Exophase has no share for keep a rarity that follows the trophy grade.
- A refresh that cannot locate a game's trophy data leaves the trophies already fetched in place.
