This page collects answers to common problems, grouped by area, for anyone whose data, sign-in, notifications or display is not behaving.

## Data and refresh

### I signed in to a platform but see no data

- Make sure the platform is enabled on its page in the Platforms settings tab.
- Run a refresh that targets the games you expect; see [Refreshing](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing).
- Check the Game Exclusion dropdown on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab, which can exclude a game from refreshes or from summaries.
- For platform-specific issues, re-check the platform's page under [Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Settings).

### My data looks stale or wrong

- Use **Clear Platform Data** from the game's Maintenance menu or the Clear button on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#status-and-actions) tab, then refresh it.
- If only values from a metadata source look wrong, use **Clear Metadata** instead, which refreshes the game by itself; to show the platform's own values for good, untick **Use metadata for this game** on the Overview tab.
- Use the **Achievement Data** card on the Maintenance page in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General) if the problem is library-wide, and the icon cache buttons there if it is icon-only.
- For RetroAchievements matching problems, rebuild the file scan cache from [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements).

### I got no notifications the first time I refreshed a game

The first refresh of a game records the achievements you have already earned and shows no notifications for them; later unlocks notify normally.

### A platform shows an achievement locked but the plugin keeps it unlocked

A refresh never removes an unlock the plugin has already recorded, so an achievement that notified once does not notify again, and a platform that is briefly behind after offline play cannot undo your progress.
Resetting stats on the platform does not lock achievements here either; use **Clear Platform Data** on the game and refresh it to take the platform's word from scratch.

### The plugin's cached images take up a lot of disk space

- Images are kept at the size the platform served, so a large library can pass a gigabyte, most of it achievement icons.
- Use **Compress Cached Images** on the Maintenance page in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General); each button scans first and reports the current and estimated size before writing.
- Files at or below the selected size, animated images, formats that cannot be written back and files that would not shrink are skipped, so a group can report nothing to compress.
- Compression is one-way; **Clear All Icon Cache** followed by a refresh restores full-size icons, except custom icons, which must be re-selected by hand.
- To keep the icons on another drive instead, use **Icon cache folder** on the same page; it moves the existing icons with it.

### Icons stopped saving and a notification says the icon cache folder is not available

- The icon cache folder chosen in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General) was missing when Playnite started, usually because its drive was not connected.
- Connect the drive and restart Playnite, or use **Reset** on the Maintenance page to move the cache back to the plugin data folder.

### A linked file shows File not found or rows do not match

- File not found means the file moved or was renamed; open the linked file window from the Editor header and use **Browse** to pick it again.
- If the first row of the preview holds column names, turn on **First row is a header**, and turn it off if real rows are being used as names.
- Check the **Match rows by** dropdown: pick the column that holds achievement ids or titles, or pair one achievement with its row by hand on the Achievements tab, which switches to the way that pairs it.
- Unlock times that read as errors or far-off dates need a different **Time format**.
- For JSON, TOML or XML files with no rows or the wrong rows, check the **Achievement list** or **Row element path**.
- See [Linked Files](https://github.com/justin-delano/PlayniteAchievements/wiki/Linked-Files) for every option.

### Legacy import skipped some entries

The importer is add-only, so existing linked definitions or cached platform data block an entry, and the summary can also report missing games, unsupported sources, invalid file names or unresolved source IDs.
Fix the blocking condition and run the import again; see [Migrating from Legacy](https://github.com/justin-delano/PlayniteAchievements/wiki/Migrating-From-Legacy).

## Sign-in and sessions

### A platform's session expired but I was never told

- The per-platform "authentication has expired" notification is raised only by a refresh of a single game, such as **Refresh Game** in the game menu or **Refresh** in Manage Achievements.
- Automatic refreshes (in-game polling, the refresh when a game closes, periodic refreshes and bulk refreshes) do not raise it, so an expired session does not re-post every poll while you play; a periodic refresh that ends with a failed platform posts a single failure notification instead.
- To check a platform directly, open its page in the Platforms settings tab, which shows the live sign-in status.

### I unlocked achievements during play but got no notifications, and the refresh after closing the game found them

- In-game tracking picks its platform when the game launches and only considers platforms signed in at that moment; if none qualifies, nothing can pop until the refresh that runs when the game closes.
- When a platform reads as signed out at launch, the plugin re-checks it without opening a login window before giving up.
- If a game is skipped every time, open the platform's page in the Platforms settings tab and sign in again.

## Providers

### My World of Warcraft achievements have no rarity percentages

Rarity comes from Data for Azeroth, a separate community site that only serves signed-in visitors, and its session lasts about a week.
Open [Battle.net settings](https://github.com/justin-delano/PlayniteAchievements/wiki/BattleNet), sign in on the Data for Azeroth card, then refresh; stored rarity values are kept meanwhile, and signing in from your normal browser does not help because the plugin uses Playnite's own browser session.

### Instant RetroAchievements notifications are not appearing

- Instant notifications need log-to-file enabled in the emulator, and a per-emulator log path override when the log is written somewhere else; see [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements).
- Only RetroArch, Dolphin, PCSX2, PPSSPP and DuckStation are supported, and DuckStation is experimental.
- The web API poll keeps running regardless, so unlocks still notify on the next poll, and the refresh when the game closes reconciles the full state.

### When should I use Exophase overrides?

- Use the managed-platform checkboxes in [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) when a whole platform should go through Exophase, and a per-game Exophase Platform Override on the Manage Achievements Overview tab only for edge cases.
- A per-game Exophase override assigns the game to Exophase exclusively, so local unlock data (for example RPCS3 trophies) stays at 0%; if an emulator game shows the right trophy list but no unlocks, remove the override so the native provider can read local progress.

### TrueGaming tags are missing for some or all of a game's achievements

- TrueGaming finds a game by its name, so a game whose name differs from the site's title can go unfound; press Select on the TrueGaming row under Metadata links and pick the game, or paste its page URL, on the game's [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#metadata-links) tab.
- TrueGaming pairs achievements by title, and with a plugin language other than English it also compares achievements by their English titles on every platform except Xenia; use Edit beside the match count on the same row to pair what stays unmatched by hand.

### An RPCS3 game shows no trophies

- Check the status card on the [RPCS3 settings page](https://github.com/justin-delano/PlayniteAchievements/wiki/RPCS3); it has to find a user profile under the `dev_hdd0` that RPCS3 uses, not just a valid `rpcs3.exe`.
- Disc dumps do not need extracting; a `.iso` is read in place, in the install folder or in an EmuLibrary ROM list.
- The trophy list appears without booting the game, while unlock progress appears only after RPCS3 has recorded trophies for that profile.
- If the game carries a Platform Override for another provider, that provider refreshes it exclusively and RPCS3 never runs.
- An NPWR override is a last resort; games are matched from the disc image or install folder on their own.

### A Vita3K game shows no trophies

- Install the game in Vita3K first; the trophy list appears only after installation, and unlock progress only after Vita3K has booted the game once.
- Only the active Vita3K user is read, so check that the user you play on is the one selected in Vita3K.
- When several Vita3K emulators are registered in Playnite, none is picked automatically; set the Executable Path on the [Vita3K settings page](https://github.com/justin-delano/PlayniteAchievements/wiki/Vita3K) or give the game a play action that launches with Vita3K.

### Game Jolt shows no trophies for a game

- Confirm Game Jolt is enabled and signed in on its page in the Platforms settings tab; only your own unlocked trophies are read, and nothing is available without a session.
- Game Jolt matches games from the Game Jolt Library extension, whose game id is the numeric Game Jolt id, or games given a numeric Game Jolt game ID through the Platform Override on the Manage Achievements Overview tab; for any other game, set that override and refresh.

### Ubisoft refreshes say authentication is required

Ubisoft forgets a remembered account after about a month without use or after a sign-out.
Open [Ubisoft settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Ubisoft), click **Sign in**, finish signing in to Ubisoft Connect, then refresh.

### A game shows no Ubisoft achievements

- Confirm the game is owned on the Ubisoft account you signed in with; products owned on another account show nothing.
- Games outside the Ubisoft Connect library extension need a Ubisoft Product ID through the Platform Override on the Manage Achievements Overview tab; the ID is the number in the game's Ubisoft Connect desktop shortcut, such as 7021 in `uplay://launch/7021/0`.

### My Guild Wars 2 achievements have no unlock dates or rarity, and the first refresh was slow

- Guild Wars 2 records no unlock time and publishes no global completion rates, so neither can be shown; sort by category or name instead of unlock date.
- Every tier of a multi-tier achievement is its own entry, so the first refresh pages in a very large catalog; it is cached afterwards and re-paged only after a new game build or a change of plugin language.

### Guild Wars 2 authenticated but found no achievements

- The API key must grant the **progression** permission as well as **account**; without it the key authenticates but reads no achievement data, and the status card says so.
- Permissions cannot be added to an existing key, so create a new one at [account.arena.net/applications](https://account.arena.net/applications) with progression ticked, paste it into [Guild Wars 2 settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Guild-Wars-2) and select **Check**.

### Hypixel says no player was found, or that hypixel.net could not be reached

- No Hypixel player found with that username means hypixel.net has no profile under that name; check the spelling, and after a Minecraft name change enter the current name in [Hypixel settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Hypixel) and select **Check**.
- hypixel.net could not be reached means the site did not answer; try again later, and achievements already imported stay in place meanwhile.

### Hypixel unlocks show up long after I earned them

- hypixel.net updates its profile pages on its own schedule, which can lag hours behind play, so an unlock appears on a refresh after the site has caught up rather than during the session.

### A Minecraft game shows no advancements or does not update

- When a world holds advancement files for several players and none belongs to an account signed in to the official launcher or to Prism Launcher, MultiMC or PolyMC, the game is skipped and its existing advancements stay in place; enter your Player UUID in [Minecraft settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Minecraft).
- The advancement list comes from the installed game version, so the Minecraft folder or instance must still contain it; a folder with worlds but no installed version does not refresh.
- Progress on multiplayer servers is stored on the server and is not read; only worlds saved in the game's own folder count.
- A game not named Minecraft, or one launched through a launcher the plugin does not recognise, needs the Minecraft platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab pointing at its folder, instance or world.

## Notifications and captures

### I enabled unlock recordings but get no clips

- Recording needs Windows 10 version 1903 or newer with the hardware H.264 encoder; Windows N and KN editions need the Media Feature Pack.
- A recording folder or a screenshot folder must be set on the Notifications tab's Captures page, and the drive holding the plugin's data needs at least 2 GB free when the game starts.
- The game window must become resolvable shortly after launch and must not be minimized.
- Check the platform's **Recordings** cell on the Notifications tab's Platforms page and the recordings **Rarities to capture** selection.
- A clip needs the unlock to be noticed while the game runs, so **Enable in-game polling** must be on; unlocks found only by the refresh after the game closes cannot be clipped.
- When any of these fails, a notification says recording was turned off for this session; it appears at most once per session.

### Windows draws a colored border around my game while recording

That border is the operating system's capture indicator and is never part of the captured pixels; on Windows 11 22H2 and newer the plugin removes it, and older builds keep it while the capture runs.

### "Game audio only" records everything or records nothing

Game audio only needs Windows 10 20H1 or newer; on older builds, or when per-process capture fails, the plugin falls back to full system audio, and if the audio recorder cannot start at all, clips are saved without sound rather than dropped.

### A clip shows the wrong moment, is too short, or is too large

- Clips are built around the platform's reported unlock time when that time is credible and its footage is still buffered; otherwise they follow the moment the plugin saw the unlock, so a game that marks an achievement internally long before showing it can produce a clip of an unrelated moment.
- A clip only about as long as the notification's duration, with no lead-in, means the buffer could not reach back to the unlock; lowering **Quality**, **Resolution** or **Frame rate** lets it hold more seconds.
- The same three settings shrink files, with resolution and frame rate changing size the most; clip length is **Seconds before unlock** plus the notification **Duration**.

### I hear no unlock sound

- Check **Play a sound on unlock notifications** and **Volume (%)** on the Sounds tab of the Notifications tab's Styles page, then press a tier's **Test** button.
- A game or platform with separate sounds plays its own pack, not the global one; pick the platform on the Sounds tab, or open the game's Notifications tab in Manage Achievements, to see what it plays.
- **Use unlock sounds provided by the active theme** must be on for a theme's sounds to play; with it off, a blank tier uses the bundled default.
- A row's **Theme** button plays what the theme ships for that tier and is disabled when neither the desktop nor the fullscreen theme provides one; theme `.ogg` files are skipped, so use `.wav`, `.mp3` or `.flac`.
- Progress notifications play nothing.

### Unlock sounds are quiet even at 100% volume

Windows gives unlock sounds their own Volume Mixer row, named **Playnite Achievements**, separate from Playnite's.
Press a tier's **Test** button, then open the Volume Mixer (run `sndvol`, or Settings > System > Sound > Volume mixer) and raise that row; Windows keeps the level for later sounds.
At 100% the plugin plays a file at its own level, so a quietly mastered file stays quiet; pick a louder file for that tier.

### Clips have game sound but no unlock chime, or two chimes

- The live chime is left out of the recording and a copy is placed on the composited notification in the clip, so there is normally exactly one chime; on Windows older than 10 20H1 the live chime is recorded instead and no copy is added.
- A clip carries no chime when the notification itself made no sound, including every clip captured with notifications disabled.

### My clips have a buzzing or rumbling sound over the game audio

- A DualSense or DualShock 4 connected over USB plays its haptics through its own playback device; the plugin excludes that haptics track automatically.
- With **Include microphone** on, Windows may switch the default microphone to the controller's own, which hears the motors; the plugin prefers any other microphone present, so plug one in or turn Include microphone off.

### A clip in the capture gallery will not play

The gallery reports that Windows Media Player components may be missing; Windows N and KN editions need the Media Feature Pack.

### HDR games look wrong in screenshots or clips

Captures from an HDR display are tone-mapped to SDR using the monitor's SDR white level, so regular content keeps its on-screen exposure while HDR highlights are rolled off.

### The "with notification" screenshot is missing but Clean and Framed were saved

- Disabling notifications is not the cause; the card is rendered off-screen for the composite whether or not a notification is shown.
- Check that variant's own **Rarities to capture** and **Always capture completion unlocks**, since the three variants filter independently, and the platform's **Screenshots** cell on the Notifications tab's Platforms page, which has a cell per variant.

### My custom notification or frame appearance changes do not show up

The active theme is probably supplying its own notification or frame template, which ignores the plugin's appearance customization.
Turn off **Use my theme's template when available** for that surface on the Notifications tab's Styles page, or the theme must adopt the plugin's bindings; see [Notification Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Notification-Overrides).

### My badge images and custom text disappeared after Reset to default

**Reset to default** returns the selected surface to its built-in look: it deletes that surface's badge images, background image and header texts, and removes any custom template, after confirmation and with no undo.
Save a preset or export a style file first if you want a snapshot to return to.

### The notification card got smaller when I enabled the border glow

The border glow reserves a margin around the card so the glow is never clipped, which insets the card body; turn the glow off or adjust the card's size settings on the Notifications tab's Styles page.

## Display and windows

### Plugin windows look blurry on a high-DPI display

- Playnite picks up one display scale when it starts, so a scaling change made while it is running leaves its windows stretched; restart Playnite after changing any display's scaling.
- A second monitor set to a different scale than the primary is stretched by Windows even though the primary looks fine; the plugin opens its own windows per-monitor aware when it detects that mismatch, so they stay sharp.
- If a plugin window is still blurry, report it with the scaling set on each display.

## Themes

### Theme migration finished, but the theme still looks wrong

- Restart Playnite first.
- If the result is close but not right, try a different migration mode before editing theme files by hand; if it is worse, use the revert section described in [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration).
- For binding-level problems, see [Theme Bindings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings).

## Reporting a bug

- Say which platform or workflow is failing and which settings page or Manage Achievements tab is involved.
- The plugin log is in the extension data folder, opened with **Open Folder** on the General tab's Maintenance page; attach it.
- If the issue looks database-related, export CSV from the same page.
