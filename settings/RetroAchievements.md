## What this tab does

The RetroAchievements tab handles your account credentials, rarity and points display preferences, and the scanning rules used when the plugin matches your local ROM-based and disc-based games to RetroAchievements.

## Options

- **Enable this platform**: Turns RetroAchievements scanning on or off.
- **Username**: Your RetroAchievements account name.
- **Web API Key**: The API key from your RetroAchievements control panel.
- **Rarity stats**: Each *unlocked* achievement always reports the rarity that matches how you earned it: an achievement earned in hardcore uses the hardcore rarity, and one earned in softcore uses the casual rarity. This setting only controls which rarity is shown for *locked* achievements. Both rarities use the total number of distinct players as the denominator (Casual = all unlockers / total players, Hardcore = hardcore unlockers / total players). Changing it takes effect after a refresh.
- **Points Display**: Chooses between Standard Points and TrueRatio (Scaled), which weights points by achievement rarity so harder achievements count for more.
- **Enable archive scanning**: Lets the plugin look inside supported archive formats (.zip/.7z/.rar/.rvz/.cso/.ciso) when matching a game. CSO and Dolphin RVZ images are read in place, so only the parts of the disc that RetroAchievements hashes are decompressed. A zipped disc image is hashed through its cue sheet when the archive contains one.
- **Enable disc hashing**: Lets the plugin hash disc-based games for consoles that need them. Disc images can be .cue/.bin, .gdi (Dreamcast), .iso, a bare .bin, or an .m3u playlist, which is hashed by its first disc. Hashes follow the same rules as RetroAchievements' own rcheevos library.
- **Enable fuzzy name matching**: Makes name-based matching more forgiving when the plugin falls back to matching by game name instead of a file hash.
- **Fetch RetroAchievements subsets**: Pulls subset achievement sets alongside the base set and merges them into the same game with distinct categories. Subset achievements are flagged with the canonical `Subset` category type, and base-set achievements with `Base`. Each subset category receives the subset's official RetroAchievements game icon as its default category art. The base game category receives the base set's official RetroAchievements icon the same way for every scanned game, regardless of this setting. Per-game Category Art set in Manage Achievements wins over these defaults.
- **File Scan Cache Max Age (days)**: How long the file scan cache can live before the plugin rebuilds it.
- **Rebuild File Scan Cache**: The **Rebuild Now** button deletes the current file scan cache so the next refresh rebuilds it.

## How repeat refreshes avoid re-hashing

The plugin remembers the hashes it computed for each game file, together with the file's size and modification time.
While a file is unchanged, later refreshes reuse those hashes instead of reading the file again, including for files that did not match any RetroAchievements game.
When RetroAchievements adds a hash for your dump, the next refresh after the file scan cache updates picks up the match without re-reading the file.
Editing, replacing, or moving the file makes the plugin hash it again.

## Instant in-game unlock notifications via emulator logs

RetroAchievements surfaces in-game unlock notifications through a live web-API feed that the plugin polls roughly every five seconds while a game is running.
When the plugin also finds a usable emulator log, it tails that log alongside the feed, so the notification appears the instant the emulator records the unlock rather than on the next poll.
Both run together: the log is the fast path, and the web-API feed keeps polling as a safety net for anything the log does not report, such as an emulator that stops writing its log mid-session.
An unlock seen by both paths is only recorded and announced once.

A game without a readable log simply uses the web-API feed on its own.
There is no enable/disable toggle for this behavior; log tracking is always added when a usable log is detected, and the full refresh that runs when the game closes remains the authoritative backstop either way.

The supported emulators are RetroArch, Dolphin, PCSX2, PPSSPP, and DuckStation.
These are all rcheevos-based and write an `Awarding achievement <id>` line to their log that the plugin watches for.
DuckStation is best-effort because its log format is inconsistent; treat it as experimental.

For any of this to work you must enable "log to file" in the emulator itself, since the plugin can only read a log the emulator is writing.
The plugin auto-detects each emulator's default log file path.
If your emulator writes its log somewhere other than the default, use the per-emulator override rows on this settings tab to point the plugin at the correct log path.
There is one override row per supported emulator, and each row is optional; leave it blank to use the auto-detected default.

### Enabling logging per emulator

- **RetroArch**: Open Settings > Logging, turn Logging Verbosity ON, set Frontend Logging Level to 1 (Info), and turn Log to File ON. Default log: `<RetroArch install>\Logs\retroarch.log`.
- **Dolphin**: Open View > Show Log Configuration, set Verbosity to Info, check Logger Outputs > Write to File, and check Log Types > Achievements. Default log: `Documents\Dolphin Emulator\Logs\dolphin.log` (portable installs use `<install>\User\Logs\dolphin.log`).
- **PCSX2**: Open Tools and enable File Logging. Default log: `Documents\PCSX2\Logs\emulog.txt` (portable installs use `<install>\logs\emulog.txt`).
- **PPSSPP**: Open Settings > Developer Tools, turn on Log to File, and set Achievements to Info. Default log: `<install>\memstick\PSP\SYSTEM\DUMP\log.txt` (or the matching path under `Documents\PPSSPP\`).
- **DuckStation**: Enable achievement/RAIntegration logging. Default log: `Documents\DuckStation\RACache\RALog.txt` or `Documents\DuckStation\duckstation.log`. This emulator is experimental and its log format is inconsistent.

## Common setup flow

1. Enable the platform.
2. Enter your username and Web API key.
3. Pick the rarity-stat mode and points mode you want to see.
4. Leave archive scanning, disc hashing, and fuzzy name matching on unless you are troubleshooting a specific matching problem.
5. Turn subset scanning off only if you do not want subset data merged into the game.

## Related docs

- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Changing rarity mode or points mode changes how RetroAchievements data is shown, but cached games still need a refresh to reflect the new choice everywhere.
- RetroAchievements no longer assigns capstones from win-condition achievements. A win condition means the game was beaten, which is not the same as finishing the set; mastering a set is plain 100% and needs no capstone. Capstone flags stamped on RetroAchievements games by the old behavior are cleared once when the database upgrades, and a capstone you nominated by hand in [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones) is untouched.
- RetroAchievements' own achievement types become category types: progression achievements are tagged `Progression`, win-condition achievements `WinCondition`, and missable achievements `Missable`. These combine with the `Base` or `Subset` set type and, for unlocked achievements, the `Hardcore` or `Softcore` unlock mode (for example `Base|Progression|Hardcore`), so they can be used in category type filters. Cached games pick up these types on their next refresh.
- Fuzzy name matching only helps when the plugin falls back to name-based matching. It is not a replacement for a good ROM or disc match.
- Rebuilding the file scan cache is a good first step when matching looks stale or wrong.
- If one game still will not match correctly, use the per-game RetroAchievements Game ID override from [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
