The Workshop is a community repository of user-made customizations: color sets, notifications, frames, sounds, bundles, showcase pages, and per-game achievement data.
This page covers browsing and installing items, the library they go into, applying them, and sharing your own work.
The repository itself is at [github.com/justin-delano/PlayniteAchievements-Workshop](https://github.com/justin-delano/PlayniteAchievements-Workshop), where every item can also be browsed and its package downloaded from the item's release.

## Opening the Workshop

The Workshop tab of the plugin's settings holds the Browse and Library pages are the two views described below and whose Bundles and Account pages are covered on [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings).
**Workshop** in a game's right-click menu opens a separate Workshop window scoped to game data for that game.
The **Import** button of every surface that owns a Workshop kind is a menu whose **From Workshop...** entry opens that window scoped to that kind; the surfaces are listed under Importing and exporting from each surface below.
A scoped window hides the kind filter, lists only items of that kind on the Browse tab (bundles that carry the part appear under it too), and opens the Library tab filtered to that kind, with the game's item selected when the window is for a game.
The window has two tabs, **Browse** and **Library**, and the settings tab shows the same two views one per page.

## Browse tab

The toolbar has a search box, a kind filter (**All**, **Color sets**, **Notifications**, **Frames**, **Showcase pages**, **Sounds**, **Bundles**, **Game data**) when the window is not scoped, a sort (**Most installed**, the default, plus **Most liked**, **Newest**, and **Name**), and **Refresh**, which reloads the index.
The **Color sets**, **Notifications**, **Frames**, and **Sounds** filters also list the bundles that carry that part, after the standalone items.
**Only games in my library** appears while the kind filter is **All** or **Game data** and **Mine** is off, and hides items for games you do not own.
**Mine** lists only the items published with your submitter key, of every kind.
The tags box beside the search box takes a comma-separated list of tags and matches them exactly; the button next to it switches between **Include**, which lists only items carrying any of those tags, and **Exclude**, which hides them.
Each row shows the item's cover image (or its preview when it has no cover, or an icon for its kind when it has neither), name, kind, author, install count, and like count, plus an **Update available**, **In library**, or **Applied** marker when it applies and a **Mine** tag on items you published.
**In library** means the item is in your library, and deleting it from the Library page clears the marker; **Applied** marks game data that is on its game.
The install count rises by one each time an install of the item succeeds, so a reinstall or a version update adds to it as well, while previewing an item or opening it does not.
The like count beside it is a heart button: press it to add your like, press it again to take it back, and the heart is filled while you have liked the item.
Liking is described under Liking an item below.

Selecting a row fills the detail pane with the cover image above the preview, author, version, installs, the same heart button and like count, update date, tags, a **Contains** summary of what the package carries, the description, and the author's notes.
Click the cover or the preview to view it full size; click again or press Esc to close it.
Game data items also name the game the package was made for and the library game it is applied to or matched.

- **Install** downloads the package and adds it to your library as described below; the button reads **Update** when the Workshop has a newer version than the one in your library, and **In library** (disabled) when you are up to date.
  For game data the button reads **Install** until the item is on its game, **Update** when the Workshop has a newer version than the one applied there, which keeps the changes you made since, and **Applied** (disabled) when the game has the current version.
  When the game already has other custom data, Install asks whether to **Merge** (everything you set stays and the package fills in only what you have not set) or **Replace** (the game's custom data becomes the package's).
- **Preview** downloads the package and shows it in a preview window before anything is installed, as described under Previewing an item below.
- **Open on GitHub** opens the item's folder in the repository.
- **Report this item** opens a GitHub issue for the item.
- **Edit**, shown on an item marked **Mine**, opens the share dialog to change the item's published details, as described under Editing a published item below.
- **Remove from Workshop**, shown on an item marked **Mine**, takes the item down after a confirmation; nobody can install it afterwards, while copies already installed stay where they are.

An item built for a newer plugin shows *Requires extension version X or newer* and cannot be installed until you update.

## Liking an item

A like counts once per installation, and an item is liked from a Browse row, from the detail pane, or from the Library page.
Your likes are recorded under the **Submitter key** on the Workshop tab's Account page, the same key that proves your submissions are yours, so there is no account and nothing else about you is sent; copying that key to another install carries your likes with it, and liking something creates the key when you have never shared anything (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)).
Items you published are liked for you the first time the plugin sees them.
Install counts and like counts both come from the Workshop service; when it cannot be reached neither number is shown and the heart button is hidden, and browsing and installing work as usual.

## Previewing an item

The preview window names the item, its kind, version and author, and for game data the game it is for, above a view of what the package carries.

- Color sets show their colors as swatches grouped under **Rarity**, platform colors, and advanced theme resources.
- Notifications show a sample notification, and **Test** fires one on screen.
- Frames show the frame, and **Preview frame on screen** shows it over your screen.
- Sounds list one row per sound, each with a **Test** button that plays it.
- Showcase pages list their widgets and the images the page brings with it.
- Bundles show one tab per part they carry, each previewed as its standalone kind.
- Game data is compared against your copy of the game when the item matches a game in your library: each changed achievement shows its before and after icon, name, description, category, and capstone, added custom achievements are marked, and **Show unchanged achievements** reveals the rest.
  When you edited that game's data after installing an earlier version of the item, the preview says how many of your edits will be kept.
  When the game is not in your library, the package contents are shown without a comparison.
  When the result has two or more categories, **Categories** shows its category tree with each category's art, as the category list in View Achievements does.

**Install** (or **Update**) in the preview window installs the item exactly as the detail pane's button does, and installing right after a preview uses the package already downloaded.

## What installing does

Installing any kind except game data adds the item to your library, the one list of your own saved presets and everything added from the Workshop.
Color sets, notifications, frames, sounds, and bundles change nothing when installed; you apply one from the preset dropdown on its own settings card, which mixes your presets and Workshop items in one list.
The library item takes the item's name, with " (2)" appended when one of your presets already has it, and the status line names what the install added.
Each preset dropdown reloads when it opens, so an install shows up on its card without reopening settings, and every library item is also listed on the Library page described below.

- Color sets join the preset dropdown on the Display tab's Colors page, where picking one replaces the badge colors, platform colors, and advanced theme resources (see [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)).
- Notifications and frames join the **Presets** card of the Notifications tab's Styles page, under the matching sub-tab, with any custom template the package carries; picking one applies it to the selected scope, the default look, a platform, or a game (see [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications)).
- Sounds join the **Presets** card of the same page's Sounds sub-tab, where picking one applies it to the selected scope, the global pack, a platform, or a game, setting the tiers it carries and leaving the other tiers on their current sound.
- Bundles open a part picker for **Colors**, **Sounds**, **Notification**, and **Frame** and add one library item per ticked part under the bundle's name; parts the bundle does not carry are disabled, every carried part starts ticked from the **All** or **Bundles** filter, and only the matching part starts ticked from a part's own filter.
- Showcase pages are added as a new page alongside your existing ones, and that page is linked to the item; when a page is already linked to it, an update goes into that page instead (see [Showcase and Pin Collections](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections)).

Game data installs onto the matching library game, which is then linked to the item, and replaces that game's custom data, meaning icons, categories, capstones, notes, and order (see [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements)).
Your unlock progress is kept.
The game is matched by the platform identity stored in the package, then by a unique name match; when neither finds exactly one game you pick it from a list.
A confirmation names the target game before anything is replaced, and a refresh of that game runs afterwards if the package changed how its achievements are matched.
Export the game's `.pa` file from the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab first if you may want its current data back.
Installing an update keeps the achievement, category, note, order, and icon edits you made to that game since the previous install and updates everything you left alone; the status line reports how many of your edits were kept.
The game's Workshop source, with its Update, Reset, and Unlink buttons, is on the Custom Data card of that Overview tab, and the item is listed on the Library page with every game it is on.

## Updates keep your edits

A place that uses an item is linked to it: the colors, a sound pack scope, a notification or frame scope, a showcase page, or a game's data.
When the item gets a new version, every linked place takes the new version and keeps what you changed there since you applied it; values you left alone take the new version.
An update merges into every place linked to the item at once, and the status line reports how many of your edits were kept.
A notification or frame scope merges field by field, with each image and the custom template taken whole, and a kind you styled separately or stopped styling separately stays as you left it.
A showcase page merges widget by widget: each widget's title, options, and grid settings, the page's layout as a whole, its name and track sizes, a profile card's background, and an Image widget's picture, while widgets you added or removed stay as you left them; your pin collections and search and filter state on its widgets are never touched.
Saving your own preset again under the same name is a new version of it, and the places linked to it update from the Library page.
A Workshop item whose preset file you changed outside the plugin is kept as your own preset when an update arrives, and the new version is added beside it under a numbered name, which the status line reports.

## Library tab

The Library lists every item in your library, your own presets and Workshop items alike, plus each Workshop game data item that is on one of your games, grouped by kind.
Chips along the top filter it to **All** or one kind (**Color sets**, **Notifications**, **Frames**, **Sounds**, **Showcase pages**, **Game data**), each with its count, and the box beside them searches by name.
Each row shows a thumbnail (the Workshop cover or preview, the colors of a color set, or an icon for the kind), the name, the author and version for a Workshop item or the saved date for your own, the heart button and like count on items that came from the Workshop, and tags: **Mine** when you published it, **Applied** when a place uses it, **Edited** when you changed a place that uses it, and **Update** when a newer version is waiting.
**Mine** marks Workshop items published with your submitter key and presets you shared from the Library once the Workshop lists them.

Selecting a row fills the detail pane with a larger preview, the version, the Workshop description, and a **Used in** list of every place linked to the item; for game data the places are games.
Each place shows its state: `v<version>` for a Workshop item, **Edited** when you changed it there, and **Update available** when a newer version is waiting.
Its icon buttons act on that place.

- **Open** goes to where the place is set up: the colors to the Display tab's Colors page, a notification, frame, or sound pack scope for the default or a platform to the Notifications tab's Styles page with that scope picked and the Notification, Frame, or Sounds sub-tab shown, a game's scope to that game's Notifications tab in Manage Achievements on the matching sub-tab, a showcase page to the Overview window on that page, and a game's data to that game's Manage Achievements Overview tab.
  From the separate Workshop window, opening a settings page closes the Workshop window.
- **Reset**, shown on a place you changed, applies the item there again as published.
- **Unlink** keeps everything at that place as it is and stops taking updates from the item.

The icon buttons below the list act on the item.

- **Update** brings in a newer Workshop version, or for your own preset its latest save, and merges it into every linked place, keeping your edits.
- **Reinstall** downloads a Workshop item again; when places are linked to it, it asks whether to **Merge** (your edits there stay) or **Replace** (the item is applied as published).
- **Open on GitHub**, shown on an item marked **Mine**, opens the published item's folder in the repository.
- **Edit**, shown on an item marked **Mine**, opens the share dialog to change the published item's details, as described under Editing a published item below.
- **Remove from Workshop**, shown on an item marked **Mine**, takes the published item down after a confirmation and keeps your library copy.
- **Export** is a menu whose **To file...** entry saves a copy of the item's package and whose **Share to Workshop** entry opens the share dialog with that file, so an item can be shared without applying it.
- **Rename** renames the item; linked places stay linked.
- **Delete** removes the item after a confirmation; places that used it keep what they have now.

A game data item has **Update**, which merges the new version into every game that is behind, **Open on GitHub**, and **Delete**, which unlinks every game while each keeps its data; it has no **Reinstall**, **Export**, or **Rename**.

While Playnite runs, the extension checks the Workshop for newer versions of your library's Workshop items and of each game's Workshop game data about once an hour and posts a Playnite notification naming how many have updates; clicking it opens the Library page.

## Importing and exporting from each surface

Every surface that owns a shareable kind has an **Import** and an **Export** button or menu with two entries each.
Import offers **From file...**, which reads a package from disk, and **From Workshop...**, which opens the Workshop filtered to that kind.
Export offers **To file...**, which writes a package to disk, and **Share to Workshop**, which opens the share dialog for that one item.

- Color sets: the **Presets** row's Export and Import on the Display tab's Colors page.
- Bundles: **Export bundle...** and **Import bundle...** on the Workshop tab's Bundles page, which is the only place bundles are packed and unpacked (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)); both entries of the Export menu open the bundle composer first, where each part is built from your current settings or from a saved preset of that kind.
- Notifications, frames, and sounds: **Export** and **Import** in the Presets card of the Notifications tab's Styles page, acting on the sub-tab shown and the selected scope; in a game's own Notifications tab in Manage Achievements the same two menus act on the game's look or sound pack, and From file... there adds the file to your library and applies it to the game, which is then linked to it (see [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications)); sounds' Share is disabled while every tier of the pack shown is on the bundled default sound.
- Showcase pages: the **Export page** and **Import page** submenus of the page actions menu.
- Game data: Export and Import on the Custom Data card of the Manage Achievements Overview tab, and the Import and Export icons on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab's toolbar; From Workshop... there opens the window filtered to that game.
- Library items of any kind: **Export** on the Library page, whose Share to Workshop entry shares the selected item's file as it was saved, without applying it.

Importing a color set, notification, frame, sounds, or bundle file adds it to your library as a preset named after the file, with " (2)" appended when the name is taken, and applies nothing, except in a game's own Notifications tab as described above; a bundle file shows the part picker and adds one preset per ticked part.
Importing a showcase page file adds the page, and importing a game data file replaces the game's custom data and unlinks the game from any Workshop game data.

## Sharing

Share to Workshop opens a dialog with these fields.

- **Update my earlier submission**: **New submission** (the default) shares a new item; picking one of your published items of this kind, or typing an item's id, submits a new version of it instead.
  The list is filled from the Workshop index, so it also covers items shared from this install before they had an id.
  Picking an item fills every field below with its published details, and picking **New submission** puts the defaults back.
  Sharing a Library item marked **Mine** starts with that item picked.
- **Name** and **Your name**; the latter starts from the name on the Workshop tab's Account page and is saved back there when you submit.
- **Description**: a short summary shown in the list.
- **Tags**: comma-separated, up to 10.
- **Notes shown on the item's page**: longer text shown under the description.
- **Cover image**: optional picture shown in listings, such as a game's banner art; **Browse** picks a PNG, JPG, GIF, or WebP image of up to 5 MB, **Paste** takes a copied image file of those types or image data such as a screenshot, **Clear** removes it, and clicking the picture below opens it full size.
  For game data it starts filled with the game's background image from Playnite, or its cover image when there is no background.
- **Submit** uploads the package with these details.

Items shared from Playnite are published under CC-BY-4.0.

## Editing a published item

**Edit** on an item marked **Mine**, in Browse or the Library, opens the same dialog without **Update my earlier submission**, filled with the item's published name, author, description, tags, notes, and cover image.
**Submit** changes only those details: the package, version, and preview image stay as published, so nobody who installed the item is offered an update.
The published cover image can be replaced with another but not removed.

Every submission carries a preview image the plugin draws from the package itself, in a fixed dark look that is the same for every sharer, so Workshop listings look consistent.
For game data the preview is the achievement grid of the achievements the package changes, as your game shows them with the package applied, without your unlock status.
A published item's preview changes when you share an update of it with **Update my earlier submission**.

Game data is stripped of personal progress (unlock times, custom-tracking unlocks, linked file paths, and goals) before it is uploaded.
Submissions upload directly from Playnite without an account; a workflow validates the package, creates its release and merges it, and the item appears in the Workshop once the index rebuilds, usually within a couple of minutes.
Your submissions are tied to the **Submitter key** shown on the Workshop tab's Account page, so later updates to an item have to come from an install that holds the same key; copy it there to carry the identity to another Playnite install (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)).
The repository also has a submission issue form for sharing by hand.

See also [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications) and [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) for the preset dropdowns that library items are applied from.
