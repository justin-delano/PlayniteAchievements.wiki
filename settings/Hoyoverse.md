HoYoverse imports achievement definitions for Genshin Impact, Honkai: Star Rail and Zenless Zone Zero and marks them unlocked from a tracker export file; it has no sign-in, so read this page for the per-game toggles and export files.
The Enable this platform switch at the top of the page turns HoYoverse tracking on or off.

## Which games it covers

- A game named Genshin Impact, Honkai: Star Rail (or Honkai Star Rail), or Zenless Zone Zero (or ZZZ).
- Any other game given a HoYoverse Game platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
- In both cases the matching title's toggle below must be on.

## Settings

- **Enable Genshin Impact**: tracks Genshin Impact (on).
- **Enable Honkai: Star Rail**: tracks Honkai: Star Rail (on).
- **Enable Zenless Zone Zero**: tracks Zenless Zone Zero (on).
- **Tracker Export Files**: one optional export file per game, picked with **Browse**, that marks achievements unlocked (empty). Supported formats are stardb-exporter, StarDB, Paimon.moe, SEELIE.me and rng.moe JSON, plus Star Rail Station `.dat`.

## Getting an export file

The How to Get the JSON panel on the page walks through the StarDB route.

1. Open the StarDB achievement importer and log in.
2. Download and run stardb-exporter and follow its prompts until the export JSON is copied to your clipboard.
3. Save the copied text as a `.json` file and select it in the matching game's row.
4. Optionally paste the same JSON into StarDB so your StarDB tracker stays in sync.

## Notes

- Without an export file a refresh still downloads the achievement definitions and leaves them all locked.
- If a configured export file is missing, fix the path before refreshing.
- Use the export for the matching game; one game's export does not unlock achievements for the others.
