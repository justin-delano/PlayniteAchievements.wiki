The Workshop is a community repository of user-made customizations: color sets, notification styles, screenshot frames, sound packs, themes, showcase pages, and per-game achievement data.
This page covers browsing and installing items, reverting an install, and sharing your own work.
The repository itself is at [github.com/justin-delano/PlayniteAchievements-Workshop](https://github.com/justin-delano/PlayniteAchievements-Workshop), where every item can also be browsed and its package downloaded from the item's release.

## Opening the Workshop

**Workshop** in Playnite's main menu, under the Playnite Achievements section, opens the window on the Browse tab.
**Workshop** in a game's right-click menu opens the same window filtered to game data for that game.
The window has three tabs: **Browse**, **Installed**, and **Share**.

## Browse tab

The toolbar has a search box, a kind filter (**All**, **Color sets**, **Notification styles**, **Screenshot frames**, **Showcase pages**, **Sound packs**, **Themes**, **Game data**), a sort (**Most downloaded**, **Newest**, **Name**), and **Refresh**, which reloads the index.
The **Color sets**, **Notification styles**, **Screenshot frames**, and **Sound packs** filters also list the themes that carry that part, after the standalone items.
**Only games in my library** appears while the kind filter is **All** or **Game data** and hides items for games you do not own.
Each row shows the item's preview, name, kind, author, and download count, plus an **Update available** or **Installed** marker when it applies.

Selecting a row fills the detail pane with the preview, author, version, downloads, license, update date, tags, a **Contains** summary of what the package carries, the description, and the author's notes.
Game data items also name the game the package was made for and the library game it matched.

- **Install** downloads the package and applies it; the button reads **Update** when the Workshop has a newer version than the one you installed, and **Installed** (disabled) when you are up to date.
- **Open on GitHub** opens the item's folder in the repository.
- **Report this item** opens a GitHub issue for the item.

An item built for a newer plugin shows *Requires extension version X or newer* and cannot be installed until you update.

## What installing does

- Color sets replace the badge colors, platform colors, and advanced theme resources on the Display tab's Colors page (see [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)).
- Notification styles and screenshot frames replace the global style for that surface on the Notifications tab's Appearance page, including any custom template the package carries.
- Sound packs copy their files into the plugin's storage and set the tiers they carry; tiers the pack does not carry keep their current sound.
- Themes open a part picker for **Colors**, **Unlock sounds**, **Notification**, and **Screenshot frame** and apply only the parts you tick; parts the theme does not carry are disabled, every carried part starts ticked from the **All** or **Themes** filter, and only the matching part starts ticked from a part's own filter.
- Showcase pages are added as a new page alongside your existing ones (see [Showcase and Pin Collections](https://github.com/justin-delano/PlayniteAchievements/wiki/Showcase-And-Pin-Collections)).
- Game data installs onto the matching library game and replaces that game's custom data: icons, categories, capstones, notes, and order (see [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements)). Your unlock progress is kept. The game is matched by the platform identity stored in the package, then by a unique name match; when neither finds exactly one game you pick it from a list. A confirmation names the target game before anything is replaced, and a refresh of that game runs afterwards if the package changed how its achievements are matched.

## Installed tab

The left list shows every item installed from the Workshop, with an **Update available** marker when the index has a newer version; select one to see its details and update it.

**Recent installs** on the right lists the last ten installs that changed settings, each with a **Revert** button.
Revert restores the colors, unlock sounds, notification and frame styles, and showcase pages exactly as they were before that install.
Game data installs are not listed here; export the game's `.pa` file from the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab first if you may want it back.

## Share tab

**What to share** lists everything on this install that can be submitted, each with a **Share to Workshop** button.

- **Colors**: the Colors page's badge colors, platform colors, and advanced theme resources as a color set.
- **Notification style** and **Screenshot frame**: the global style of each surface.
- **Unlock sounds**: shown while at least one tier uses your own file or a theme sound.
- **Theme (colors, sounds, notification style, frame)**: all four parts as one bundle; the sounds part is left out while every tier is on the bundled default sound.
- **Showcase page: ...**: one entry per showcase page.
- **Game data: ...**: one entry per game with custom data.

Share to Workshop opens a dialog with these fields.

- **Name** and **Your name**.
- **Description**: a short summary shown in the list.
- **Tags**: comma-separated, up to 10.
- **License**: **CC-BY-4.0** or **CC0-1.0** (CC-BY-4.0).
- **Notes shown on the item's page**: longer text shown under the description.
- **Preview image**: prefilled with a rendered preview for notification styles, frames, and themes; use **Browse** to pick an image for other kinds.
- **Update my earlier submission**: pick one of your published items, or type its id, to submit a new version of it instead of a new item.
- A rights checkbox confirming the package is your own work or licensed for redistribution and holds no personal progress you want to keep private.
- **Submit** uploads the package.

Game data is stripped of personal progress (unlock times, manual-link unlocks, and goals) before it is uploaded.
Submissions upload directly from Playnite without an account, and a maintainer reviews every submission before it appears in the index.
Your install is identified by a random key kept in the plugin's data folder, so later updates to an item have to come from the same install.

**My submissions** lists what you have submitted with its state (**Checking**, **Needs changes**, **In review**, **Published**, or **Closed**) and an **Open on GitHub** button for the submission's issue; **Refresh** reloads the list.
The repository also has a submission issue form for sharing by hand.

## Pointing at a fork

**Workshop index URL** and **Workshop submission service URL** under the General tab's Sync & Updates Advanced expander switch the window to a fork or a local test service; leave both blank for the official Workshop (see [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General)).

See also [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications) and [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) for exporting and importing sound packs, color sets, and theme bundles as files without the Workshop.
