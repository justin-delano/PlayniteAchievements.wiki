Xenia reads Xbox 360 achievements from the profile files the Xenia emulator writes to its account folders and has no sign-in; read this page to point the plugin at those folders.
The Enable this platform switch at the top of the page turns Xenia achievement tracking on or off.

## Which games it covers

- Any game given an Xenia Title ID through the platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
- Otherwise the game needs a supported ROM, meaning an `.iso`, an `.xex` or an extensionless package file, and one of the following: it launches with a Xenia emulator in Playnite, its library source name contains xenia, or it carries the Xbox 360 platform.
- Games imported by the EmuLibrary add-on can be refreshed while uninstalled, because their source files are found through EmuLibrary's mappings.

## Settings

- **Account Path**: a list of Xenia account folders, one per Xenia build such as stock, Canary or Netplay; **Add** adds a row, **Browse** picks the folder for a row, and **Remove** deletes a row (empty). Each entry is the innermost profile folder, `<Xenia Path>\content\<Account ID>\FFFE07D1\00010000\<Account ID>\`, which is the folder that contains a file named exactly `Account`.

The status card above the list shows whether the configured folders are valid.

## Notes

- Every configured folder is scanned, and so is every account under the install folder of the Xenia emulator a game launches with, so a game can be read without any folder configured.
- Results from several folders are merged: an achievement is unlocked if any copy has it unlocked, and the earliest unlock time is kept.
- Only progress that Xenia writes locally to the profile is tracked.
- Pointing a row at the `xenia.exe` folder instead of the inner account folder is reported as an invalid account path.
- Rarity comes from Exophase while the Xenia row's Rarity on [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata) is Exophase, its default; achievements Exophase has no share for keep a rarity that follows their gamerscore.
- A refresh that cannot locate a game's data leaves the achievements already fetched in place.
