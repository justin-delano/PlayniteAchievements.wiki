Minecraft reads Java Edition advancements from your world saves and has no sign-in; read this page to point the plugin at your Minecraft folders and launcher instances.
The Enable this platform switch at the top of the page turns Minecraft tracking on or off.

## Which games it covers

Each game's folders are found in this order, and the first match wins:

- A Minecraft folder, a launcher instance folder, or a single world folder given through the Minecraft platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab; Playnite path variables such as `{InstallDir}` are accepted.
- A Prism Launcher, MultiMC or PolyMC play action that launches an instance with `-l <instance>` or `--launch <instance>`.
- The game's install folder, when it holds worlds with advancements, as CurseForge, Modrinth and ATLauncher instances do.
- For a game whose title contains Minecraft, the folders in the Root Folder list below, or `%AppData%\.minecraft` when the list is empty.

Titles naming another edition or spin-off, such as Minecraft Dungeons, Minecraft Legends, Minecraft: Story Mode, Bedrock, Windows 10 or Education Edition, and Hypixel, are not matched by name.
A game is covered only when its folders contain at least one world.

## Settings

- **Root Folder**: a list of Minecraft folders or launcher instances used for games named Minecraft that have no folder of their own; **Add** adds a row, **Browse** picks the folder for a row, and **Remove** deletes a row (empty, meaning `%AppData%\.minecraft`).
- **Player UUID**: the player whose progress is read, with or without dashes (empty, meaning the accounts signed in to the official launcher or to Prism Launcher, MultiMC or PolyMC).

The status card above the list reports Succeeded when a listed folder, or `%AppData%\.minecraft` when the list is empty, is a Minecraft folder.
A world that holds only one player's advancement file is always read, whatever the Player UUID.

## Notes

- Every advancement shown in-game is read, including those added by mods and datapacks; recipe advancements and advancements without a display are left out.
- Progress is merged across all of a game's worlds: an advancement is unlocked once any world completes it, with the earliest completion time.
- A locked advancement with several requirements shows progress from the world that is furthest along, except for hidden advancements.
- Each in-game tab becomes a category, such as Minecraft, Nether, The End, Adventure and Husbandry plus any mod or datapack tabs, and the tab's icon becomes the category's default art.
- Vanilla advancements are typed Base, and challenge advancements are also typed Challenge.
- Rarity follows the advancement frame: task is Common, goal Uncommon, challenge Rare and a hidden challenge Ultra Rare; there are no completion percentages.
- Icons are the item and block textures from the game and its mods, and an advancement whose item has no flat texture shows no icon.
- Advancement names and descriptions follow the Language setting on the [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General) page and fall back to English.
- The game's own files are needed for the advancement list, so the folder must contain the installed game version; without it the game does not refresh and achievements already fetched stay in place.
- Progress on multiplayer servers is stored on the server and is not read.
