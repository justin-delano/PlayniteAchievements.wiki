## I authenticated a provider, but I still do not see data

- Make sure the provider is enabled on its page in the Platforms settings tab.
- Run a refresh that actually targets the games you expect.
- Check whether the game was excluded from tracking or excluded from summaries in [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
- For provider-specific issues, re-check the relevant Platforms page under [Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Settings).

## A platform's session expired but I was never told

- The dedicated per-platform "authentication has expired or is invalid" notification is raised only by a refresh of a single selected game, such as the game menu's refresh, the single-game view, or Manage Achievements.
- Automatic refreshes do not raise that one: the in-game poll, the refresh that runs when a game closes, the new-game import refresh, the periodic background refresh, and any bulk refresh.
- This keeps an expired session from re-posting the notification every poll while you are playing, which it previously did every few seconds even after you dismissed it.
- The periodic background refresh is the exception in one direction: when it finishes having faulted — a platform failed, or a platform needs re-authentication — it posts a single refresh-failure notification naming what went wrong. A clean periodic refresh stays silent.
- To check a platform's state directly, open its page in the Platforms settings tab, which shows live authentication status.
- A bulk refresh that hit an expired session still says so in its completion status, and the plugin log records every suppressed failure with the platform name.

## I unlocked achievements during play but got no notifications, and the refresh after closing the game found them

- In-game tracking picks its platform when the game launches, and it only considers platforms that are signed in at that moment. If none qualifies the game is not tracked for that session, so nothing can pop until the refresh that runs when the game closes.
- Platforms with short-lived sign-in tokens, such as Epic, used to read as signed out whenever the token had lapsed since the last refresh, even though the plugin would have renewed it silently. Those now count as signed in, and when a platform still reads as signed out at launch the plugin re-checks it without opening a login window before giving up.
- The plugin log records the outcome: `[InGameMonitor] No authenticated provider for '<game>' at start; probing.` followed by either `[InGameMonitor] Started for <game>` or `[InGameMonitor] Skipped: no authenticated provider`, with a line naming each platform that was checked.
- If the game is skipped every time, open the platform's page in the Platforms settings tab and sign in again; the Skipped line means no stored credential could be renewed.

## My data looks stale or obviously wrong

- Clear the affected game's cache from [Manage Achievements -> Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview).
- Use **Clear Cache** from the Maintenance page in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General) if the problem is library-wide.
- Use the icon cache clear buttons from the same Maintenance page if the issue is icon-only.
- For RetroAchievements matching problems, rebuild the file scan cache from [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements).

## My World of Warcraft achievements have no rarity percentages

Rarity comes from [Data for Azeroth](https://dataforazeroth.com/), a separate community site that only serves data to signed-in visitors, and its session lasts about a week.

Open [Battle.net settings](https://github.com/justin-delano/PlayniteAchievements/wiki/BattleNet), sign in on the Data for Azeroth card, then refresh. No restart is needed.

Achievements themselves are unaffected while this is outstanding, and rarity values already stored are kept rather than blanked. Signing in from your normal browser does not help the plugin, which uses Playnite's own browser session.

## The plugin's cached images take up a lot of disk space

- Cached imagery is kept at whatever resolution the provider served, so a large library can run past a gigabyte. Achievement icons are normally by far the largest group.
- Use **Compress Cached Images** on the Maintenance page in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General) to downscale the oversized files in place. Each button scans first and reports the current size on disk and the estimated size afterwards before anything is written.
- Compressed files keep their existing name and format, so achievement icons keep working and a later refresh does not re-download the originals.
- A group can report nothing to compress: files already at or below the selected size are skipped, as are animated images and formats the plugin cannot write back, and so is any file that re-encoding would not make smaller.
- Compression is one-way. Use **Clear All Icon Cache** and run a refresh to get full-resolution icons back; custom icons have no source to re-download from and must be re-selected by hand.

## Instant RetroAchievements notifications are not appearing

- Instant notifications require log-to-file to be enabled in the emulator; confirm it is on and that the emulator is actually writing a log. See the per-emulator steps in [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements).
- If the emulator writes its log to a non-default location, set the matching per-emulator log-path override on the RetroAchievements settings tab so the plugin tails the right file.
- Only RetroArch, Dolphin, PCSX2, PPSSPP, and DuckStation are supported, and DuckStation is experimental with an inconsistent log format.
- The live web-API feed keeps polling every five seconds regardless, so unlock notifications still appear even when log tailing is not working, just on that poll instead of instantly.
- Either way, the full refresh that runs when the game closes reconciles the game's complete state, so a missed instant notification does not leave your data wrong.

## I got no notifications the first time I refreshed a game

- The first data grab after installing the plugin or clearing a game intentionally shows no notifications.
- That first grab establishes the baseline for already-earned achievements, so the plugin suppresses the backlog rather than firing a notification for every past unlock.
- Subsequent unlocks notify normally.

## I got a second notification for an achievement I already unlocked

- A refresh never removes an unlock the plugin has already recorded, so an achievement that has notified once does not notify again.
- This matters after playing offline: the platform's servers can still report those achievements as locked for a while after you reconnect, and an unlock the plugin kept would otherwise look new again on your next session.
- The plugin log notes each time it keeps an unlock the refreshed data reported as locked.
- Because unlocks are kept, resetting your stats on the platform does not lock them again here. Use **Clear Data** on the game and refresh it when you want the plugin to take the platform's word from scratch.

## I enabled unlock recordings but get no clips

- The game window must become resolvable within about 60 seconds of launch; when it never does, recording is skipped for that session.
- The drive holding the plugin's extension data needs at least 2 GB free at game start, because the rolling capture buffer lives there.
- A recording folder or a screenshot folder must be set on the Notifications -> General page; a blank recording folder falls back to the screenshot folder.
- Recording needs Windows 10 version 1903 or newer with the H.264 encoder present; Windows N/KN editions need the Media Feature Pack installed.
- The game window must not be minimized; the capture follows the game window, and a minimized window stops rendering.
- Check the platform's **Recordings** override in the per-platform grid in [Notifications settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications); **Off** disables clips for that platform.
- Check the recording group's **Rarities to capture** selection; unlocks outside the selected rarities produce no clip.
- No clip can be produced for an unlock that was never noticed while the game ran, so confirm **Poll Achievements While a Game Is Running** is on. Unlocks found only by the refresh that runs after a game closes arrive too late to be clipped.

## Recording was turned off for this session

- The notification reads "Unlock recording was turned off for this session. Check the free disk space and the plugin log."
- It fires when no output folder can be resolved, when the buffer drive has under 2 GB free at game start or drops under 500 MB while recording, or when the Windows capture and encoding stack is unavailable (see the checklist above).
- It appears at most once per game session; the plugin log names the specific cause.

## Windows draws a colored border around my game while recording

- That border is the operating system's screen-capture indicator, and it is never part of the captured pixels.
- On Windows 11 22H2 and newer the plugin requests borderless capture access and removes the border.
- Older builds do not allow removing it, so the border stays while the capture runs.

## "Game audio only" records everything or records nothing

- The Game audio only source needs Windows 10 build 19041 (20H1) or newer; on older builds the plugin falls back to full system audio with only a log entry, no notification.
- Per-process audio activation can also fail on supported builds, and that case falls back to full system audio the same way.
- If the audio recorder cannot start at all, clips are saved without sound rather than being dropped.

## A clip shows the wrong moment, or is much shorter than expected

- Clips are anchored on the moment the notification appeared, not on the unlock time the platform reports. Some games mark an achievement internally well before committing it — mid-cutscene, for instance — and only pop it later; the reported time then points at an unrelated moment, so it is used only while its footage is still in the buffer.
- A clip that is only about as long as the notification's display duration, with no lead-in, means the buffer could not reach back to the anchor at all.
- The plugin log's `[RecordingTiming]` line shows the whole calculation: `unlock` (the platform's time), `detected` (when the plugin saw it), and the resulting `window`. A large `unlock->detect` gap with a short window is the case above.
- `[RecordingHealth]` reports the buffer's `used` megabytes and `span` in seconds. The buffer is fixed at 2 GB, which is more than two minutes even at the highest capture settings, so a short `span` normally means the session had not been running long enough to fill it yet.
- Lowering **Quality** (or **Resolution**, or **Frame rate**) stretches that span, since the buffer is a fixed number of bytes rather than a fixed length of time.

## My clips are too large

- Lower **Quality** on the Notifications -> General page. **Native** is the default; **High**, **Medium** and **Low** cut the bitrate to roughly 83%, 67% and 42% of it, and the difference is largest at high resolutions and frame rates.
- **Resolution** and **Frame rate** move the size much more sharply than Quality does, because bitrate is derived from both — capping a 4K60 capture at 1080p is a far bigger saving than any quality tier.
- Clip *length* is the pre-roll plus the notification's display duration, so shortening either shortens every clip.

## I hear no unlock sound

- Check **Play a sound on unlock notifications** and **Volume (%)** on the Notifications -> General page, then press a tier's **Test** button.
- The plugin log's `[UnlockSound]` lines list, per tier, the source (Custom, Theme, Default) and the file that resolved, under a header line reporting `allowThemeSounds` and how many theme directories were found; `[SoundHost]` lines show whether the helper process started and how many milliseconds after each request its sound began.
- **Use unlock sounds provided by the active theme** has to be on for a theme's sounds to play at all; with it off, a tier with no file of your own falls straight to the bundled default, and the row's source column reads **Default** rather than **Theme**.
- Press a row's **Theme** button to hear what a theme ships for that tier regardless of that checkbox. It is disabled when neither the desktop nor the fullscreen theme provides the tier, which means the file is missing, named wrongly, or in the wrong folder.
- A theme `.ogg` file is not supported and is skipped; use `.wav`, `.mp3` or `.flac`.
- Progress notifications and notifications that were never shown play nothing by design.

## Clips have game sound but no unlock chime, or two chimes

- Unlock sounds play from a separate helper process, and the recorder leaves that process out of the capture: Full System records every program except the helper, Game Only records only the game's own processes, which the helper is never part of. The live chime therefore never enters a clip, and the one chime you hear is the copy placed on the notification card.
- The exclusion needs Windows 10 build 19041 or newer and a running sound host. On older builds, or when the host is down at the moment recording starts, the log says `clips keep the live unlock sound`: clips then carry the live chime at the time it actually played and no copy is added, so it is still exactly one chime. A sound host restarted during a recording session also blocks the copy for that session's clips, for the same reason.
- In Game Only, a game that plays its sound from a process outside its own tree (some launchers and emulators) leaves the game track silent. The recorder keeps an "everything except the sound host" track beside it and exports the clip from that instead, so the clip has sound rather than nothing; the log says `exporting the exclude-sound-host fallback track`.
- A clip carries no chime when the notification itself was never sounded, which includes every clip captured with notifications disabled.

## My clips have a buzzing or rumbling sound over the game audio

- A DualSense (or DualShock 4) connected by USB plays its haptics as real audio through its own "Wireless Controller" playback device, and Windows records a game's audio across every device it plays to — so the haptic waveform ends up in the clip alongside the game's sound. The same limitation is why other capture tools pick it up.
- Fixed. The controller's playback device is four channels wide, with the game's sound on the first two and the haptics on the other two. The recorder captures at eight channels, which keeps every channel where the game put it, and drops the two rear channels the haptics arrive on whenever such a controller is connected. Nothing is estimated or subtracted, nothing changes for anyone without a controller, and a controller connected over Bluetooth has no playback device at all, so it cannot cause this.
- If the controller is also your default output (headphones plugged into the pad), the recorder records the pad's own front left/right channels and again leaves the haptic channels out.
- On a surround speaker setup, every surround channel is folded into the clip's stereo. With a controller connected as well, the rear pair is dropped along with the haptics, while center, LFE and side channels still fold in.
- There is a second way the buzz gets in, and it is not removable: with "Include microphone" enabled, connecting a controller makes Windows switch the default recording device to the pad's own microphone, which sits beside the haptic motors and hears them. The plugin now prefers any other microphone that is present and only falls back to a controller's microphone when it is the only input on the machine. If that is your situation and the clips still buzz, either turn "Include microphone" off or plug in another microphone.

## A clip in the capture gallery will not play

- The capture viewer shows "This clip can't be played. Windows Media Player components may be missing."
- Windows N/KN editions without the Media Feature Pack are missing the components needed to play the clips; install the Media Feature Pack.

## My ffmpeg path, Encoder, or Capture Method settings disappeared after updating

- Recording no longer uses ffmpeg: clips are captured in-process with Windows graphics capture and encoded with Media Foundation.
- The ffmpeg path, Encoder, and Capture Method settings were removed along with it, and no `ffmpeg.exe` needs to be installed or configured.

## HDR games look wrong in screenshots or clips

- Captures from an HDR display are tone-mapped to SDR automatically; the saved image or clip is a standard SDR file, not an HDR one.
- The tone-map normalizes by the monitor's SDR white level, so it accounts for the Windows "SDR content brightness" setting and regular content keeps its on-screen exposure while HDR highlights are rolled off.

## The "with notification" screenshot is missing but Clean and Framed were saved

- Disabling notifications is not the cause. The notification card is rendered off-screen for the composite, so this variant is produced whether or not a notification is shown.
- Check that variant's own **Rarities to capture** and **Always capture completion unlocks**: the three variants filter independently, so this one can be excluded while the others pass.
- Check the platform's **Screenshots** override on the per-platform grid, which has a separate cell per variant.
- Otherwise the card could not be rendered or the game window could not be resolved for that unlock; `ExtensionsData\<plugin-guid>\playniteachievements.log` records both.

## My custom notification or frame appearance changes do not show up

- Custom badge images, background images, header text, shown fields, and text line order come from the Notifications -> Appearance settings page.
- If those changes do not appear, the active theme is probably providing its own notification or frame template, which ignores the plugin's per-user appearance customization.
- Turn off **Use my theme's design when available** for that surface on the Appearance page to fall back to the plugin template, which honors your customization.
- Alternatively, the theme must adopt the plugin's appearance bindings; see [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides).

## My custom badge images or header texts disappeared after updating

- Badge images and header texts used to be shared between the notification and the screenshot frame; they are now stored separately per surface.
- Settings saved before that change lose their custom badge images and header texts, so re-set them on each surface's Badge images and Header text cards on the Notifications -> Appearance page.
- Older presets and exported style files lose them too; re-save your presets and re-export shared style files after re-setting them.
- Style files also changed format: exports are now zip packages named `.panotif` (notification), `.paframe` (frame), or `.pastyle` (both surfaces). Old exports with a `.zip` suffix (such as `.pastyle.zip`) still import, but the retired plain-JSON `.pastyle` files do not.
- Per-game custom data exports similarly consolidated on a single `.pa` zip package that always bundles images; old `.pa.zip` files still import.

## My badge images and custom text disappeared after Reset to default

- **Reset to default** returns the selected appearance surface to its built-in default: it deletes that surface's badge images, the notification background image, and its custom header texts, and removes any installed custom template.
- This is by design and is confirmed before it runs; there is no undo afterward.
- To keep a snapshot you can return to, save a preset or export a style file before resetting.

## The notification card got smaller when I enabled the border glow

- The border glow reserves a wider margin around the card inside the notification window so the glow is never clipped, which insets the card body slightly.
- This is intended; turn the glow off or adjust the card's size settings on the Notifications -> Appearance page if the smaller card bothers you.

## Notifications only appear in one corner at high display scaling

- Reported on a 4K display at 200% scaling: the top-left position works but the other three corners show nothing.
- The three corners that subtract the card's size from the screen's right or bottom edge land off-screen when the display scale the notification is measured at and the scale its position is applied at disagree; top-left is unaffected because it is always measured from the top-left of the screen.
- The plugin now checks where the notification window actually landed and corrects it, so if this still happens, the log records one `[Toast] Placement corrected` line per notification followed by a line describing every monitor.
- Include both lines in a bug report, along with how many displays you have and the scaling set on each.

## Plugin windows look blurry on a high-DPI display

- Playnite itself is system-DPI aware, not per-monitor aware: it picks up one display scale when it starts and Windows stretches its windows to fit anywhere that scale does not apply.
- The most common cause is a scaling change made while Playnite was already running. Windows warns about this ("Some apps won't respond to scaling changes until you close and reopen them"). Restart Playnite after changing any display's scaling.
- The second cause is a second monitor set to a different scale than your primary. Plugin windows opened on it are stretched by Windows even though the primary looks fine.
- The plugin opens its own windows per-monitor aware when it detects that mismatch, so they stay sharp where the rest of Playnite does not. Restarting Playnite is still the fix for the stale-scale case.
- In versions 3.1.1 through 3.1.3, clicks in those per-monitor windows could stop registering after a display change (for example switching from a 4K monitor to a TV), while Playnite's own windows kept working. The fix ships in the next release; until then, restarting Playnite after the display change restores clicking.
- If a plugin window is still blurry, the log records one `[Dpi] Popout` line each time one opens, giving the monitor scale, the scale Playnite renders at, and whether the per-monitor path was used. Include that line in a bug report along with the scaling set on each display.
- Blurriness confined to the screenshot inside the captures gallery, with sharp text around it, is a different problem: that was a decode-size limit and is fixed.

## Theme migration finished, but the theme still looks wrong

- Restart Playnite first.
- If the result is close but not right, try a different migration mode instead of layering manual edits on top immediately.
- If the result is worse, use the revert page described in [Theme Migration settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration).
- For binding-level problems, use the [theme bindings docs](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings).

## Legacy manual import skipped some entries

- The importer is add-only, so existing manual links and cached provider data can block an import.
- The summary can also report missing games, unsupported sources, invalid file names, or unresolved source IDs.
- If the skipped data matters, fix the blocking condition first, then re-run the import.

## When should I use Exophase overrides?

- Use global managed-platform settings when a whole platform group should go through Exophase.
- Use per-game Exophase overrides only for edge cases.
- A per-game Exophase override assigns the game to Exophase exclusively: no other provider refreshes it, so local unlock data (for example RPCS3 trophies) stays at 0%. If an emulator game shows the right trophy list but no unlocks, remove its Exophase override so the native provider can read local progress.

## An RPCS3 game shows no trophies

- Check the status card on the [RPCS3 settings page](https://github.com/justin-delano/PlayniteAchievements/wiki/RPCS3). It has to find a user profile under the `dev_hdd0` that RPCS3 actually uses, not just a valid `rpcs3.exe`.
- Disc dumps do not need extracting. A `.iso` is read in place, whether the game sits in the game's install folder or in its ROM list (as with EmuLibrary games).
- The trophy list appears without ever booting the game; unlock progress appears only after RPCS3 itself has recorded trophies for the profile the plugin reads.
- If the game carries an override for another provider, that provider refreshes it exclusively and RPCS3 never runs. See "When should I use Exophase overrides?" above.
- An NPWR override is a last resort, not a requirement. Games are matched from the disc image or install folder on their own.
- In the log (**Open Folder** on the Maintenance page), search for `[RPCS3]`. A line starting `[RPCS3] Context:` names the emulator, `dev_hdd0`, profile and trophy sets the refresh used; if it is missing, the plugin could not resolve an RPCS3 installation for that game at all.

## Game Jolt shows no trophies for a game

- Confirm Game Jolt is enabled and signed in on its page in the Platforms settings tab. Game Jolt exposes nothing without a session, so only your own unlocked trophies are read.
- Game Jolt only matches games from the Game Jolt Library extension (whose game id is the numeric Game Jolt id) or games given a manual numeric Game Jolt game ID in [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
- For any other game, set its numeric Game Jolt game ID in Manage Achievements -> Overrides, then refresh.

## My Guild Wars 2 achievements have no unlock dates or rarity

- Guild Wars 2 records no unlock time for any achievement and publishes no global completion rates, so neither can be shown. Nothing is misconfigured, and no refresh will fill them in.
- Because there are no unlock dates, anything that orders or groups by unlock date leaves Guild Wars 2 achievements in no meaningful order. Sort by category or name instead.
- The plugin stores nothing in place of a missing rarity, so these achievements have no rarity percentage and no meaningful rarity tier.

## Guild Wars 2 authenticated but found no achievements

- The API key must grant the **progression** permission as well as **account**. Without progression the key is genuinely valid and authenticates, but it can read no achievement data.
- Permissions cannot be added to an existing key. Create a new one at [account.arena.net/applications](https://account.arena.net/applications) with progression ticked, paste it into [Guild Wars 2 settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Guild-Wars-2), and select **Check**.
- The status card names this case directly, reporting that the key is valid but lacks the progression permission.

## My first Guild Wars 2 refresh took a long time

- Guild Wars 2 produces about 13,067 achievement entries for the one game, because each tier of a multi-tier achievement is its own entry. That is by far the largest single-game set the plugin handles.
- The first refresh also pages in the whole achievement catalog. It is cached on disk afterward and re-paged only when ArenaNet ships a new game build, so later refreshes are fast until the next patch.
- Switching the plugin's language pages the catalog in again, since it is cached per language.

## What makes a good bug report?

- Say which provider or workflow is failing.
- Include the exact settings page or Manage Achievements tab involved.
- Pull logs from the extension data folder using **Open Folder** on the Maintenance page in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General).
- If the issue looks database-related, export CSV from the same page.
