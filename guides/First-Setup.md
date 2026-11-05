This page walks through installing the plugin, signing in and running the first refresh, for anyone setting it up for the first time.

## Install

Download the latest `.pext` from [Releases](https://github.com/justin-delano/PlayniteAchievements/releases/latest) and open it with Playnite, then restart Playnite when it asks.

## The first-time landing page

Open the **Playnite Achievements** item in Playnite's sidebar.
Until setup is finished, or while no achievement data exists, the sidebar shows a landing page instead of the Overview.
The page contains:

- An **Achievement Language** picker and an **Open Plugin Settings** button.
- A **Platform Status** list with one row per platform and an **Enable** toggle on each row, so platforms you do not use can be switched off here.
- One of three panels depending on your state: **Configure Your Accounts** while no platform is signed in, **Ready to Refresh** once at least one is, and **Welcome Back** with a **Continue** button when cached data already exists.
- On the Ready to Refresh panel, a refresh mode dropdown that defaults to Installed and a **Begin Refresh** button.
- A theme migration panel with Limited, Full and Custom migration and a Revert button; see [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration).

## Sign in to your platforms

Click **Open Plugin Settings** and go to the **Platforms** tab.
Each platform has its own page with an **Enable this platform** switch and, where the platform needs one, sign-in buttons and a status card.
The provider pages listed under [Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Settings) explain what each platform needs and which games it covers.
Apple and Google Play appear on the Platforms tab but are served through [Exophase](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase).

## Run the first refresh

Return to the landing page, pick a mode and click **Begin Refresh**.
Installed refreshes the games currently installed; every mode is described on [Refreshing](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing).
The first refresh of a game records what you have already unlocked and shows no notifications.
Once setup is finished and data exists, the sidebar item shows the [Overview window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window) instead of the landing page.

## After the first refresh

- Right-click a game in Playnite for **View Achievements**, **Manage Achievements** and **Refresh Game**; [Menus and Hotkeys](https://github.com/justin-delano/PlayniteAchievements/wiki/Menus-And-Hotkeys) lists every entry point.
- [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) settings change how grids and badges look.
- [Tag Sync](https://github.com/justin-delano/PlayniteAchievements/wiki/Tag-Sync) adds Playnite tags and features that follow achievement state.
- Per-game changes, custom achievements, custom tracking and linked files live in [Manage Achievements](https://github.com/justin-delano/PlayniteAchievements/wiki/Manage-Achievements).

**Reset Landing Page** on the General tab's Maintenance page brings the landing page back the next time the Overview opens.
