This page lists every place the plugin can be opened from: Playnite's game and main menus, the sidebar, the top panel, keyboard hotkeys and theme buttons.

## Game menu

Right-click a game in the Playnite library to find a **Playnite Achievements** section.
With one game selected it holds:

- **View Achievements** opens the [View Achievements window](https://github.com/justin-delano/PlayniteAchievements/wiki/View-Achievements-Window).
- **View Friends' Achievements** opens the friends variant of that window; it is shown only while friends features are on (see [Friends Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends-Overview)).
- **Refresh Game** refreshes that one game and is hidden while a refresh is running.
- **Manage Achievements** opens the [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements) window.
- **View Captures** opens the [captures gallery](https://github.com/justin-delano/PlayniteAchievements/wiki/Captures) and is shown only when the game has captures.
- A **Maintenance** submenu with **Clear Platform Data**, **Clear Metadata**, **Clear Custom Data** and **Clear All Data**, then **Exclude from Summaries**, **Exclude from Refreshes** and **Exclude from Metadata**.

Each clear asks for confirmation first; what each removes is described on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#status-and-actions) tab page, which offers the same four under its Clear button.
The exclusion items are toggles whose labels follow the game's state, so an excluded game shows **Include in Summaries**, **Include in Refreshes** or **Include in Metadata** instead.
The summary and refresh exclusions are also set from the Game Exclusion dropdown on the Overview tab, and the metadata exclusion from its **Use metadata for this game** box.

With several games selected the section holds **Refresh Selected Games**, **Achievement Editor**, which opens the [Achievement Editor window](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor#achievement-editor-window) limited to those games, and the same **Maintenance** submenu acting on all of them; an exclusion item reads Include only when every selected game is excluded, and picking it sets all of them the same way.
The right-click menu of a game row in the plugin's own windows carries the same Maintenance submenu.

While a refresh is running, both versions of the menu instead begin with **[Refresh in Progress]**, a **View** item that opens the progress window, and a **Cancel** item.
View is not offered while the fullscreen progress display is on screen.

## Main menu

Playnite's main menu has a **Playnite Achievements** section with **Overview**, which opens the [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window), **Achievement Editor**, which opens the [Achievement Editor window](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor#achievement-editor-window) over every game, **Settings**, and **Workshop**, which opens the Workshop tab of the settings in its own window.
In fullscreen mode Settings opens the settings in a popout window that saves when closed; fullscreen mode has no sidebar or top panel, so these items are the way in.
A **Refresh** submenu holds **Recent**, **Full**, **Installed**, **Favorites**, **Selected**, **Missing** and **Custom...**; each refresh is described on [Refreshing](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing).
While a refresh is running, the section instead begins with **[Refresh in Progress]**, **View** and **Cancel**, followed by Overview, Achievement Editor, Settings and Workshop, and the Refresh submenu is hidden.

## Sidebar and top panel

The **Playnite Achievements** sidebar button shows the Overview, or the first-time landing page until setup is finished (see [First Setup](https://github.com/justin-delano/PlayniteAchievements/wiki/First-Setup)).
A top panel button opens the Overview as a separate window.
Both buttons are on by default and controlled by **Show Sidebar Button** and **Show Top Panel Button** on the [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) tab's General page; changes take effect after Playnite restarts.

## Hotkeys

Hotkeys are configured on the General tab's Hotkeys page (see [General](https://github.com/justin-delano/PlayniteAchievements/wiki/General)).
Every row is on by default under the **Enable achievement hotkeys** master switch, and each shortcut can be rebound.

| Default | Action |
|---|---|
| Ctrl+Alt+V | Open View Achievements for the target game |
| Ctrl+Alt+M | Open Manage Achievements for the target game |
| Ctrl+Alt+O | Open the Overview |
| Ctrl+Alt+P | Open the plugin settings |
| Ctrl+Alt+W | Open the Workshop settings tab |
| Ctrl+Alt+E | Open the Achievement Editor |
| C | Toggle category mode in the active achievement grid |
| Ctrl+Alt+T | Retrigger the notification for the running game's most recent unlock |
| F5 | Refresh the active plugin view (not rebindable) |

Game hotkeys act on the running game first, then on the game selected in the library.
The category shortcut works while the active window shows an achievement grid with a category toggle, and applies to that whole window.
Retrigger re-fires the full notification flow, including the screenshot and clip regardless of the rarity thresholds, and saves the captures to the game's capture folder; with **Write retriggers to a test folder** on, it also works with no game running, using the most recent unlock in your library.
**Enable global hotkeys** is off by default; with it on, function keys and shortcuts with modifiers work outside Playnite, while plain letters and digits only work while Playnite is focused.
The Workshop and Achievement Editor shortcuts work only while Playnite is focused, even with global hotkeys on.

## Theme buttons

Themes can place buttons that open the same windows through the plugin's theme commands; see [Theme Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings).
