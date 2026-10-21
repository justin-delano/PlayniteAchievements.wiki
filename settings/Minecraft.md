Minecraft reads Java Edition advancements from your world saves and has no sign-in; read this page to point the plugin at your Minecraft folders and launcher instances.
The Enable this platform switch at the top of the page turns Minecraft tracking on or off.

## Which games it covers

Each game's folders are found in this order, and the first match wins:

- A Minecraft folder, a launcher instance folder, or a single world folder given through the Minecraft platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab; Playnite path variables such as `{InstallDir}` are accepted.
- A Prism Launcher, MultiMC or PolyMC play action that launches an instance with `-l <instance>` or `--launch <instance>`.
- The game's install folder, when it holds worlds with advancements, as CurseForge, Modrinth and ATLauncher instances do.
- For a game whose title contains Minecraft, the folders in the Root Folder list below, or `%AppData%\.minecraft` when the list is empty.

Titles naming another edition or spin-off, such as Minecraft Dungeons, Minecraft Legends, Minecraft: Story Mode, Bedrock, Windows 10 or Education Edition, and Hypixel, are not matched by name.
A game is covered only when its folders contain at least one world with advancements; worlds from versions before advancements existed, such as 1.7.10 packs, are not read.

## Settings

- **Root Folder**: a list of .minecraft folders, single instances, or launcher folders such as `%AppData%PrismLauncher` whose instances are all read, used for games named Minecraft that have no folder of their own; **Add** adds a row, **Browse** picks the folder for a row, and **Remove** deletes a row (empty, meaning `%AppData%\.minecraft`).
- **Player UUID**: the player whose progress is read, with or without dashes (empty, meaning the accounts signed in to the official launcher or to Prism Launcher, MultiMC or PolyMC).

The status card above the list reports Succeeded when a listed folder, or `%AppData%\.minecraft` when the list is empty, is a Minecraft folder.

## Notes

- Every advancement shown in-game is read, including those added by mods and datapacks; recipe advancements and advancements without a display are left out.
- Each instance keeps its own advancements, so a game covering several instances lists each instance separately; within an instance, progress is merged across its worlds and an advancement is unlocked once any world completes it, with the earliest completion time. Point the override at a single world folder to read only that world.
- A locked advancement with several requirements shows progress from the world that is furthest along, except for hidden advancements.
- Categories are the instance, named as the launcher shows it, with each in-game tab beneath it, such as Minecraft, Nether, The End, Adventure and Husbandry plus any mod or datapack tabs; the tab's icon becomes the subcategory's default art. Advancements in tabs the game never shows, such as a mod's internal tracking advancements, are left out.
- Vanilla advancements get the Base type; mod and datapack advancements have no type.
- Rarity follows the advancement frame: task is Common, goal Uncommon, challenge Rare and a hidden challenge Ultra Rare; there are no completion percentages.
- While the game runs, an unlock in a world on this PC (single player or a LAN world you host) is notified as soon as the game announces it in chat, including in a brand-new world or instance; announcements are recognized in the language the game runs in, including wording changed by mods or resource packs, and advancements the game does not announce are notified when the world next saves (pausing, autosave or quitting). Unlocks made while joining someone else's LAN world or a server are never counted, since that progress is saved on the host.
- Icons are the textures the game and its mods draw each item with; an item drawn from a 3D or code-built model shows no icon.
- Advancement names and descriptions follow the Language setting on the [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General) page and fall back to English.
- The game's own files are needed for the advancement list, so the folder must contain the installed game version; without it the game does not refresh and achievements already fetched stay in place.
- Progress on multiplayer servers is stored on the server and is not read.
