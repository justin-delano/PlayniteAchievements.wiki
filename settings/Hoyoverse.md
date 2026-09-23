## What this tab does

The HoYoverse tab imports achievement definitions and optional unlock state for supported HoYoverse games.

## Options

- **Enable this platform**: Turns HoYoverse tracking on or off.
- **Enable Genshin Impact**: Enables the Genshin Impact export path.
- **Enable Honkai: Star Rail**: Enables the Honkai: Star Rail export path.
- **Enable Zenless Zone Zero**: Enables the Zenless Zone Zero export path.
- **Tracker Export Files**: Stores optional public tracker export files used to mark achievements unlocked.
- **Browse**: Picks the export file for the matching game.
- **How to Get the JSON**: Shows the StarDB importer and `stardb-exporter` instructions.

## Supported export files

- raw `stardb-exporter` JSON
- StarDB JSON
- Paimon.moe JSON
- SEELIE.me JSON
- Star Rail Station `.dat`
- rng.moe JSON

## Common setup flow

1. Enable the platform.
2. Enable each HoYoverse game you want to track.
3. Export your tracker data from the matching tracker.
4. Save the export as a file and select it in the matching row.
5. Refresh the affected games.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Manage Achievements: Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Export files are optional. Without an export file, refresh still imports locked achievement definitions.
- If a configured export file no longer exists, fix the path before refreshing.
- Use the export file for the matching game. One game's tracker export does not unlock achievements for the others.
