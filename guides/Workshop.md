The Workshop is a community repository of user-made customizations: color sets, notification styles, screenshot frames, sound packs, bundles, showcase pages, and per-game achievement data.
This page covers browsing and installing items, applying what you installed, reverting a showcase page install, and sharing your own work.
The repository itself is at [github.com/justin-delano/PlayniteAchievements-Workshop](https://github.com/justin-delano/PlayniteAchievements-Workshop), where every item can also be browsed and its package downloaded from the item's release.

## Opening the Workshop

**Workshop** in Playnite's main menu, under the Playnite Achievements section, opens the settings window on its Workshop tab, whose Browse and Installed pages are the two views described below and whose Bundles, Presets, and Account pages are covered on [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings).
**Workshop** in a game's right-click menu opens a separate Workshop window scoped to game data for that game.
The **Import** button of every surface that owns a Workshop kind is a menu whose **From Workshop...** entry opens that window scoped to that kind; the surfaces are listed under Importing and exporting from each surface below.
A scoped window hides the kind filter, lists only items of that kind on the Browse tab (bundles that carry the part appear under it too), and filters the Installed tab's list the same way.
The window has two tabs, **Browse** and **Installed**, and the settings tab shows the same two views one per page.

## Browse tab

The toolbar has a search box, a kind filter (**All**, **Color sets**, **Notification styles**, **Screenshot frames**, **Showcase pages**, **Sound packs**, **Bundles**, **Game data**) when the window is not scoped, a sort (**Most downloaded**, **Newest**, **Name**), and **Refresh**, which reloads the index.
The **Color sets**, **Notification styles**, **Screenshot frames**, and **Sound packs** filters also list the bundles that carry that part, after the standalone items.
**Only games in my library** appears while the kind filter is **All** or **Game data** and hides items for games you do not own.
Each row shows the item's cover image (or its preview when it has no cover, or an icon for its kind when it has neither), name, kind, author, and download count, plus an **Update available** or **Installed** marker when it applies.
**Installed** means the thing the install created still exists: the preset named after the item for a look, a page by that name for a showcase page, or custom data on the matched game; deleting the preset or clearing the data clears the marker the next time the list loads.
The download count in the list comes from the index, which is rebuilt daily and whenever an item is merged; selecting an item fetches the live count from the item's release, and the row and the detail pane show that count from then on.

Selecting a row fills the detail pane with the cover image above the preview, author, version, downloads, license, update date, tags, a **Contains** summary of what the package carries, the description, and the author's notes.
Game data items also name the game the package was made for and the library game it matched.

- **Install** downloads the package and saves or applies it as described below; the button reads **Update** when the Workshop has a newer version than the one you installed, and **Installed** (disabled) when you are up to date.
  Installed game data reads **Reinstall** instead, which applies the package again, while **Update** keeps the changes you made since installing.
  When the game already has custom data, Install and Reinstall ask whether to **Merge** (everything you set stays and the package fills in only what you have not set) or **Replace** (the game's custom data becomes the package's).
- **Preview** downloads the package and shows it in a preview window before anything is installed, as described under Previewing an item below.
- **Open on GitHub** opens the item's folder in the repository.
- **Report this item** opens a GitHub issue for the item.

An item built for a newer plugin shows *Requires extension version X or newer* and cannot be installed until you update.

## Previewing an item

The preview window names the item, its kind, version and author, and for game data the game it is for, above a view of what the package carries.

- Color sets show their colors as swatches grouped under **Rarity**, platform colors, and advanced theme resources.
- Notification styles show a sample notification, and **Test** fires one on screen.
- Screenshot frames show the frame, and **Preview frame on screen** shows it over your screen.
- Sound packs list one row per sound, each with a **Test** button that plays it.
- Showcase pages list their widgets and the images the page brings with it.
- Bundles show one tab per part they carry, each previewed as its standalone kind.
- Game data is compared against your copy of the game when the item matches a game in your library: each changed achievement shows its before and after icon, name, description, category, and capstone, added custom achievements are marked, and **Show unchanged achievements** reveals the rest.
  When you edited that game's data after installing an earlier version of the item, the preview says how many of your edits will be kept.
  When the game is not in your library, the package contents are shown without a comparison.

**Install** (or **Update**) in the preview window installs the item exactly as the detail pane's button does, and installing right after a preview uses the package already downloaded.

## What installing does

Color sets, notification styles, screenshot frames, sound packs, and bundles are saved as presets and change nothing until you apply them from the preset list on their own settings card.
The preset takes the item's name, and the status line under the list names the presets an install created.
Installing an update replaces the preset of that name unless you changed that preset after installing it; then your preset stays as it is and the new version is saved beside it under a numbered name, which the status line reports.
Each preset dropdown reloads when it opens, so an install shows up on its card without reopening settings, and every saved preset is also listed on the Workshop tab's Presets page, where **Export** and **Delete** act on any of them (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)).

- Color sets join the **Presets** row on the Display tab's Colors page, where **Apply** replaces the badge colors, platform colors, and advanced theme resources (see [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)).
- Notification styles and screenshot frames join the **Presets** card of the Notifications tab's Appearance page, under the matching sub-tab, with any custom template the package carries; **Apply** loads one onto the selected platform scope (see [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications)).
- Sound packs join the **Presets** row of the Unlock sounds card on the Notifications tab's Behavior page, where **Apply** sets the tiers the pack carries and leaves the other tiers on their current sound.
- Bundles open a part picker for **Colors**, **Unlock sounds**, **Notification**, and **Screenshot frame** and save one preset per ticked part under the bundle's name in each of those lists; parts the bundle does not carry are disabled, every carried part starts ticked from the **All** or **Bundles** filter, and only the matching part starts ticked from a part's own filter.
- Showcase pages are added as a new page alongside your existing ones (see [Showcase and Pin Collections](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections)).
- Game data installs onto the matching library game and replaces that game's custom data: icons, categories, capstones, notes, and order (see [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements)). Your unlock progress is kept.
Installing an update keeps the achievement, category, note, order, and icon edits you made to that game since the previous install and updates everything you left alone; the status line reports how many of your edits were kept. The game is matched by the platform identity stored in the package, then by a unique name match; when neither finds exactly one game you pick it from a list. A confirmation names the target game before anything is replaced, and a refresh of that game runs afterwards if the package changed how its achievements are matched.

## Installed tab

The list on the left shows every item installed from the Workshop, with an **Update available** marker when the index has a newer version; select one to fill the detail pane on the right, which is the same pane as on Browse, and update it from there.
While Playnite runs, the extension checks the Workshop for newer versions of your installed items about once an hour and posts a Playnite notification naming how many have updates; clicking it opens this tab.
Two cards sit under the detail pane.

**Recent installs** lists the last ten showcase page installs, each with a **Revert** button that restores your Showcase pages exactly as they were before that install.
Presets are removed with **Delete** on their own card or on the Workshop tab's Presets page, and game data installs are not listed here; export the game's `.pa` file from the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab first if you may want it back.

**My submissions** lists what you have submitted with its state (**Checking**, **Needs changes**, **In review**, **Published**, or **Closed**) and an **Open on GitHub** button for the submission's issue, and **Refresh** reloads the list.

## Importing and exporting from each surface

Every surface that owns a shareable kind has an **Import** and an **Export** button or menu with two entries each.
Import offers **From file...**, which reads a package from disk, and **From Workshop...**, which opens the Workshop filtered to that kind.
Export offers **To file...**, which writes a package to disk, and **Share to Workshop**, which opens the share dialog for that one item.

- Color sets: the **Presets** row's Export and Import on the Display tab's Colors page.
- Bundles: **Export bundle...** and **Import bundle...** on the Workshop tab's Bundles page, which is the only place bundles are packed and unpacked (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)); both entries of the Export menu open the bundle composer first, where each part is built from your current settings or from a saved preset of that kind.
- Notification styles and screenshot frames: **Export Style** and **Import Style** in the Presets card of the Notifications tab's Appearance page, acting on the sub-tab shown; in a game's own Notifications tab in Manage Achievements the same two menus act on the game's look, and From file... there applies the file straight onto the game (see [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications)).
- Sound packs: Export and Import above the tier table on the Notifications tab's Behavior page; Share is disabled while every tier is on the bundled default sound.
- Showcase pages: the **Export page** and **Import page** submenus of the page actions menu.
- Game data: Export and Import on the Custom Data card of the Manage Achievements Overview tab, and the Import and Export icons on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab's toolbar; From Workshop... there opens the window filtered to that game.
- Saved presets of any kind: **Export** on the Workshop tab's Presets page, whose Share to Workshop entry shares the selected preset's file as it was saved, without applying it (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)).

Importing a color set, style, frame, sound pack, or bundle file saves it as a preset named after the file, with " (2)" appended when the name is taken, and applies nothing; a bundle file shows the part picker and saves one preset per ticked part.
Importing a showcase page file adds the page, and importing a game data file replaces the game's custom data.

## Sharing

Share to Workshop opens a dialog with these fields.

- **Name** and **Your name**; the latter starts from the name on the Workshop tab's Account page and is saved back there when you submit.
- **Description**: a short summary shown in the list.
- **Tags**: comma-separated, up to 10.
- **License**: **CC-BY-4.0** or **CC0-1.0** (CC-BY-4.0).
- **Notes shown on the item's page**: longer text shown under the description.
- **Cover image**: optional picture shown in listings, such as a game's banner art; **Browse** picks a PNG, JPG, GIF, or WebP image of up to 5 MB and **Clear** removes it.
  For game data it starts filled with the game's background image from Playnite, or its cover image when there is no background.
- **Update my earlier submission**: pick one of your published items of this kind (the list is filled from the Workshop index, so it also covers items shared from this install before they had an id), or type an item's id, to submit a new version of it instead of a new item.
- A rights checkbox confirming the package is your own work or licensed for redistribution and holds no personal progress you want to keep private.
- **Submit** uploads the package.

Every submission carries a preview image the plugin draws from the package itself, in a fixed dark look that is the same for every sharer, so Workshop listings look consistent.
For game data the preview is the achievement grid of the achievements the package changes, as your game shows them with the package applied, without your unlock status.
A published item's preview changes when you share an update of it with **Update my earlier submission**.

Game data is stripped of personal progress (unlock times, manual-link unlocks, and goals) before it is uploaded.
Submissions upload directly from Playnite without an account; a workflow validates the package, creates its release and merges it, and the item appears in the Workshop once the index rebuilds, usually within a couple of minutes.
Your submissions are tied to the **Submitter key** shown on the Workshop tab's Account page, so later updates to an item have to come from an install that holds the same key; copy it there to carry the identity to another Playnite install (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)).
The repository also has a submission issue form for sharing by hand.

## Pointing at a fork

**Workshop index URL** and **Workshop submission service URL** under Advanced on the Workshop tab's Account page switch the plugin to a fork or a local test service; leave both blank for the official Workshop (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)).

See also [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications) and [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) for the preset lists that installs and file imports land in.
