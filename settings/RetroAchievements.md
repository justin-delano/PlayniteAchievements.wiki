RetroAchievements tracks achievements for emulated games by matching your ROMs and disc images to the RetroAchievements database, and it needs your RetroAchievements username and Web API key; read this page for the credentials, the rarity and points display, the scanning rules, and instant unlocks from emulator logs.
The Enable this platform switch at the top of the page turns RetroAchievements tracking on or off.

## Which games it covers

- Nothing is eligible until both Username and Web API Key are filled in.
- A game whose platform maps to a RetroAchievements console and whose ROM or disc image hashes to a known RetroAchievements game; archives and disc images are handled according to the scanning settings below.
- A game matched by name when a hash match is not possible, which includes games with no platform metadata at all.
- Any game given a RetroAchievements Game ID through the platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
- Games imported by the EmuLibrary add-on can be refreshed while uninstalled, because their source files are found through EmuLibrary's mappings.

## Sign in

There is no sign-in flow; the two credentials are entered as settings.

- **Username**: your RetroAchievements account name (empty).
- **Web API Key**: the key shown in your RetroAchievements control panel on retroachievements.org (empty).

## Settings

- **Rarity stats**: which rarity, Casual or Hardcore, is shown for locked achievements; unlocked achievements always show the rarity of the mode they were earned in, and a change takes effect after a refresh (Casual).
- **Points Display**: Standard Points, or TrueRatio (Scaled), which weights points by rarity so harder achievements are worth more (Standard Points).
- **Enable archive scanning (.zip/.7z/.rar/.rvz/.cso/.ciso)**: looks inside these archives and compressed images when matching a game (on).
- **Enable disc hashing (for disc-based consoles)**: hashes disc images given as .cue, .gdi, .pbp, .iso or a bare .bin, or as an .m3u playlist, which is hashed by its first disc (on).
- **Enable fuzzy name matching**: makes name matching more forgiving when a game is matched by name instead of by hash (on).
- **Fetch RetroAchievements subsets**: pulls subset sets alongside the base set and merges them into the same game as separate categories; see [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) for the kinds and tags sets and achievements get (on).
- **File Scan Cache Max Age (days)**: how long remembered file hashes are kept before the plugin rebuilds them; while a file is unchanged its hash is reused instead of reading the file again (30).
- **Rebuild File Scan Cache**: **Rebuild Now** deletes the remembered hashes so the next refresh hashes every file again.
- **Instant unlocks (emulator log)**: one row per supported emulator with an optional log path override and a **Browse** button; leave a row blank to use the default path shown under it (blank).

## Instant unlocks from emulator logs

While a game runs in RetroArch, Dolphin, PCSX2, PPSSPP or DuckStation, unlocks are read from the emulator's log file the moment the emulator records them, and the regular RetroAchievements poll keeps running as a backstop.
There is no switch for this; the log is used whenever a readable one is found, and a game without one uses the poll on its own.
Each emulator must be told to write its log to a file.

- RetroArch: Settings > Logging, turn Logging Verbosity on, set Frontend Logging Level to 1 (Info), and turn Log to File on.
- Dolphin: View > Show Log Configuration, set Verbosity to Info, check Write to File under Logger Outputs, and check Achievements under Log Types.
- PCSX2: Tools, enable File Logging.
- PPSSPP: Settings > Developer Tools, turn on Log to File, and set Achievements to Info.
- DuckStation: enable achievement logging; DuckStation's log format varies, so treat this emulator as experimental.

## Notes

- RetroAchievements is a friends source; friend discovery and friend options live on the [Friends](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends) page.
- Changing the rarity or points mode changes how existing data is shown only after the affected games are refreshed.
- Rebuilding the file scan cache is the first thing to try when matching looks stale or wrong; for a single stubborn game, set its RetroAchievements Game ID override.
- Fuzzy name matching only helps when a game falls back to name matching; it is not a substitute for a good ROM or disc match.
