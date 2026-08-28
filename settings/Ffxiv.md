## What this tab does

The Final Fantasy XIV tab points the plugin at one FFXIV character and imports that character's achievement definitions and unlock state.

Achievements in Final Fantasy XIV are tied to the character rather than to any one client, so the imported set is attached to the Final Fantasy XIV entry in your Playnite library. A game counts as Final Fantasy XIV when its title matches common forms such as "Final Fantasy XIV", "FFXIV", or "FF14". You can also force a specific game through this provider with a per-game override in [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).

There is no account sign-in. The character is identified by name, home world, and region, looked up on the Lodestone.

Unlock data itself comes from [FFXIV Collect](https://ffxivcollect.com/characters) rather than from the Lodestone directly. FFXIV Collect indexes characters on demand, so a character has to be added there once before the plugin can read it. Search for the character on that site: an already-indexed character offers **View**, while one that has never been imported offers **Add**. Selecting **Add** triggers the first sync from the Lodestone, after which the plugin works normally.

## Options

- **Enable this platform**: Turns Final Fantasy XIV tracking on or off.
- **Character name**: The in-game character name, for example `Raelys Skyborn`.
- **Home world**: The character's home world, for example `Behemoth`. This disambiguates the Lodestone search.
- **Region**: The Lodestone region used for the character search. Choices are North America, Europe, Germany, France, and Japan.
- **Check**: Looks up the character on the Lodestone and verifies the result. The status line above reports the outcome.

## Character status

The status card reflects the last check:

- Before any check it reads not checked, and it resets to that whenever you edit the character name, home world, or region.
- **Checking character...** shows while a check is running.
- On success it reads authenticated as the resolved character name and server.
- **No matching character found for the name, world, and region.** means the name, home world, and region did not resolve to a character. All three must match exactly.
- **The Lodestone could not be reached to look up the character.** means the search itself never completed, so nothing is known about the character yet. This is a network or Lodestone-side problem, not a problem with what you entered.
- **Character found on the Lodestone but not on FFXIV Collect.** means the character resolved but has never been imported on FFXIV Collect. Add it there, then check again.
- **Character found, but achievements are private on the Lodestone.** means the character was found but its achievements are hidden.

## Common setup flow

1. Enable the platform.
2. Enter the character name and home world, and pick the matching region.
3. Set your achievements to public on the Lodestone if they are not already.
4. Search for the character on [FFXIV Collect](https://ffxivcollect.com/characters) and select **Add** if the result offers it rather than **View**.
5. Select **Check** to confirm the character resolves and its achievements are visible.
6. Refresh your Final Fantasy XIV game.

## Related docs

- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- A character being public and valid on the Lodestone is not enough on its own. FFXIV Collect indexes characters on demand, and finding the character in its search results does not import it. The **Add** button has to be used once. Until then the plugin reports that the character is not on FFXIV Collect, and refreshes are skipped rather than importing an empty set.
- Achievements must be set to public on the Lodestone to be tracked. When they are hidden, the character still resolves but no achievement data can be read, so a refresh reports the problem and leaves any previously imported achievements untouched rather than resetting them to locked.
- The name, home world, and region must all match the character exactly. A partial or wrong-region search returns no match.
- Editing the character name, home world, or region clears the verified state, so run **Check** again after any change.
- Achievements are character-wide, so the imported set is the same regardless of which client or store version of the game the entry came from.
