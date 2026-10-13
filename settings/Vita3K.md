Vita3K reads PlayStation Vita trophies from the Vita3K emulator's user data and has no sign-in; read this page to point the plugin at your Vita3K installs.
The Enable this platform switch at the top of the page turns Vita3K trophy tracking on or off.

## Which games it covers

- Any game given a Vita3K Title ID or NP Communication ID, such as `PCSE00120` or `NPWR01234_00`, through the platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
- A game that launches with a Vita3K emulator in Playnite.
- A game with the PlayStation Vita platform whose title ID is installed in Vita3K.
- Without an override, the title ID comes from a `-r <TITLEID>` launch argument, from the `.vpk` ROM itself, or from a title ID such as `PCSE00120` in the ROM or install path; a game whose name equals an installed trophy set's title is matched last.
- Games imported by the EmuLibrary add-on can be matched while uninstalled, because their source files are found through EmuLibrary's mappings.

## Which install is read

- A game that launches with a specific Vita3K emulator reads that install; otherwise the executables configured below are tried in order, and then the Vita3K emulator registered in Playnite when there is exactly one.
- A portable install, with a `portable` folder next to `Vita3K.exe`, and a custom `pref-path` in Vita3K's `config.yml` are followed; otherwise Vita3K's default `%APPDATA%\Vita3K\Vita3K` folder is read.
- Only the active Vita3K user is read, meaning the user selected in Vita3K, or the first user profile when none is selected.

## Settings

- **Executable Path**: a list of `Vita3K.exe` paths, one per Vita3K install; **Add** adds a row, **Browse** picks the executable for a row, and **Remove** deletes a row (empty).
- **Use Exophase for Metadata**: fills missing trophy metadata such as rarity from Exophase while the trophy data itself still comes from Vita3K; needs an Exophase sign-in (off).

The status card above the list shows whether a configured executable's active user has a trophy folder.

## Notes

- Trophies appear once the game is installed in Vita3K; before its first boot the full trophy list shows with everything locked, and unlocks and unlock times appear after Vita3K has booted it.
- Unlocks earned while the game runs are picked up without a manual refresh.
- Without Exophase, rarity follows the trophy grade: platinum is Ultra Rare, gold Rare, silver Uncommon and bronze Common.
- The platinum trophy is the game's capstone, and DLC trophy groups become DLC categories with the group's icon as their art.
- Trophy points count toward the PlayStation Points card, and friends' PlayStation games are compared against Vita3K games.
- Trophy names and descriptions follow the Language setting on the [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General) page and fall back to the trophy pack's default language.
- A refresh that cannot locate a game's trophy data leaves the trophies already fetched in place.
