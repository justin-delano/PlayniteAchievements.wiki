The Notifications tab controls what happens when an achievement unlocks: on-screen notifications, sounds and vibration, unlock screenshots and clips, how the notification and screenshot frame look, and per-platform overrides; read it to tune or silence any of these.
It has four pages: Behavior, Captures, Appearance, and Platforms.
Viewing saved screenshots and clips is covered on [Captures](https://github.com/justin-delano/PlayniteAchievements/wiki/Captures).

## Behavior page

The **Notifications** card holds the master switches.

- **Enable notifications**: master switch for every plugin notification (on).
- **Show my unlock notifications**: a notification when you unlock an achievement (on).
- **Show friend unlock notifications**: a notification when a tracked friend unlocks an achievement (on; shown only while friends features are on).
- **Show achievement progress notifications**: a notification when a still-locked achievement's progress advances while its game is running (on).

Progress notifications come only from platforms that report per-achievement progress, such as Steam's stat-tracked achievements.
They are quiet: no sound, vibration, screenshot, or clip.
A hidden achievement's progress is announced with its details masked according to the Spoilers page.

Background refreshes notify only when a platform failed or needs re-authentication; this has no setting of its own beyond the master switch.

The **Behavior** card sets timing, placement, and vibration.

- **Duration (seconds)**: how long a notification stays on screen (6).
- **Notification delay (seconds)**: holds the whole notification, including its sound and captures, this long after the unlock; the Appearance page's test buttons and the retrigger hotkey are never delayed (0).
- **Concurrent notifications**: how many show at once (3).
- **Position**: Bottom right, Bottom left, Top right, or Top left (Bottom right).
- **Vibrate controller on notification**: pulses connected controllers when a notification appears (off). Supported are XInput pads, DualSense, DualSense Edge, DualShock 4, and the Steam Controller over USB or Bluetooth.
- **Vibration strength (%)** (50) and **Vibration duration (ms)** (650), with a **Test** button that pulses at the current values.

The **Unlock sounds** card chooses what plays with an unlock notification.

- **Play a sound on unlock notifications** (on).
- **Volume (%)** (50).
- **Use unlock sounds provided by the active theme**: lets a tier without a file of your own use the theme's sound (on).
- **Use the hidden achievement sound instead of the rarity sound**: a hidden achievement plays the Hidden row rather than its rarity's row (off).
- **Presets**: the sound packs in your library, your own and from the Workshop; the dropdown reloads each time it opens, so a Workshop install or a file imported elsewhere appears without reopening settings. Picking one copies its files onto the tiers it carries while other tiers keep their current sound, **Save preset** asks for a name of up to 64 characters and saves every tier that is not on the bundled default, confirming before overwriting a preset of that name, and **Delete** removes the selection after confirmation.
- A table with one row per tier: Common, Uncommon, Rare, Ultra Rare, Hidden, and Capstone. Each row shows where its sound comes from (**Custom**, **Theme**, or **Default**), a path box, **Browse**, **Clear**, **Test**, and **Theme**, which plays the sound the active desktop or fullscreen theme ships for that tier. Game completion uses the Capstone sound.

For each tier the plugin plays the first available of your file, the theme's sound (while theme sounds are on), and the bundled default, so a blank row is never silent.
Supported formats are `.wav`, `.mp3`, and `.flac`.
**Export** above the table offers **To file...**, which saves every tier that is not on the bundled default, your own files and theme sounds alike, as a `.pasounds` file, and **Share to Workshop**, which is disabled while every tier is on the bundled default.
**Import** offers **From file...**, which adds a pack to the **Presets** list under its file name without changing any tier, and **From Workshop...**, which opens the Workshop's sounds (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).
When several achievements unlock at once, one sound plays for the batch, taken from its highest-ranked achievement: a capstone or completion first, then a hidden achievement, then the rarest tier present.

## Captures page

- **Capture delay (seconds)**: screenshots are taken, and clips anchored, this many seconds after the notification appears (0).

The **Unlock screenshots** card saves images of each unlock.

- **Save a screenshot on each unlock** (off).
- **Clean**, **With notification**, **Framed**: which images each unlock produces (off, on, off). Each variant has its own **Rarities to capture** menu, where exactly the checked tiers are captured (All), and its own **Always capture completion unlocks**, which lets completions and capstones bypass that filter (on).
- **Filename suffixes**: one per variant (`clean`, `notification`, `framed`).
- **Resolution**: Native, 1080p, or 720p; the smaller settings downscale only (Native).
- **Screenshot folder**: where screenshots are saved; it is also the recordings root while the recording folder is blank, and the folder the captures gallery scans.

Screenshots do not need notifications to be on.
Capture follows the game window and works while it is unfocused or covered, but not while it is minimized; HDR output is tone-mapped to SDR.
Files are saved as `<Screenshot folder>\<Game>\NNN_AchievementName_<suffix>.png`.

The **Unlock recordings** card saves a short clip of each unlock.

- **Save a clip on each unlock** (off).
- **Rarities to capture** (All) and **Always capture completion unlocks** (on), as for screenshots.
- **Recording folder**: where clips are saved; blank uses the screenshot folder.
- **Seconds before unlock**: how much lead-in each clip keeps, 5 to 60 (15).
- **Frame rate (FPS)**: 10 to 60 (30).
- **Resolution**: Native, 1080p, or 720p (Native).
- **Quality**: Native, High, Medium, or Low (Native).
- **Record sound** (off). **Audio source** picks **Full system audio** or **Game audio only**, which needs Windows 10 20H1 or newer and falls back to full system audio otherwise (Full system audio). **Include microphone** mixes in the default microphone (off).

Recording needs all of the following; when one is missing, recording is skipped for the session with a single notification.

- Windows 10 version 1903 or newer.
- A hardware H.264 encoder; Windows N and KN editions need the Media Feature Pack.
- At least 2 GB free on the drive holding the plugin's data when the game starts.
- A recording folder or a screenshot folder.

Clips are MP4 files saved as `<recordings root>\<Game>\NNN_AchievementName.mp4`.
The notification is composited into the clip, the clip runs from the lead-in through the notification duration, and only one game records at a time.

## Appearance page

The Appearance page customizes how the unlock notification and the framed unlock screenshot look.
A pinned preview band stays on top while the editor cards scroll below it.

The preview band has **Notification** and **Frame** sub-tabs; everything else on the page switches with the sub-tab.
Beside the sub-tabs sit the sample dropdown, the platform dropdown, the **Plugin** and **Theme** test buttons, and the circular-arrow **Reset to default** button.
The sample dropdown picks the example the preview and test buttons use: one per rarity tier, **Capstone Completion**, **100% Completion**, and, on the Notification tab only, **Friend Unlock** and **Achievement Progress**.
The platform dropdown chooses the scope: leave it on **Default** to edit the appearance every platform inherits, or pick a platform.
**Plugin** and **Theme** fire the example on screen with the plugin's template or the active theme's; **Theme** is disabled when the theme ships no template for that surface.

A column beside the live preview holds the scope toggles.

- **Style "..." notifications separately** for a platform: shown for a picked platform and named after it; gives it its own copy of the style. Unchecking deletes that copy and its images after confirmation (off).
- **Style "..." notifications separately**: shown when the sample is a special kind (Capstone, Completion, Friend, or Progress); gives that kind its own copy of the shared style, images included. Later changes to the shared style do not reach that copy, while custom templates still come from the shared style. The circular-arrow **Reset to shared style** button beside it discards the copy after confirmation (off).
- **Use my theme's template when available**: one checkbox per surface; when on, a theme that ships its own notification or frame template styles that surface. At platform scope it applies to all platforms; only in a game's own tab is it per game (on).

A game's own Notifications tab in Manage Achievements shows **Style this game's notifications separately** in place of the platform controls; see [Notification Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Notification-Overrides).

**Reset to default** clears the style edits, badge images, background image, header texts, and any custom template of the sub-tab's surface for the current scope, after confirmation.

The **Presets** card holds the notification or frame looks in your library for the sub-tab shown, your own and from the Workshop in one list; the dropdown reloads each time it opens, so a Workshop install appears without reopening settings.
Picking one applies it to the current scope (**Default**, the picked platform, or the game in a game's own tab), which is then linked to it: the dropdown shows the look the scope is linked to and stays blank while it is linked to none.
Applying replaces the surface's style, its images, and its custom template, removing the scope's template when the look has none; a platform that shows the default look gets its own copy.
While the sample is a special kind that is styled separately, picking a look copies it onto that kind alone, as a one-off that is not linked, and leaves the scope's template as it is.
**Save preset** prompts for a name of up to 64 characters and saves the surface as shown, with its images and the scope's custom template, and the scope is then linked to it; a name a Workshop look has gets a copy under a free name, and **Delete** removes the selection after confirmation.
A scope linked to a look takes its new versions and keeps the changes you made since you applied it (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)); unticking **Style "..." notifications separately** for a platform unlinks it.
Two sharing buttons sit in the same row: **Export** offers **To file...**, which saves the sub-tab's surface as `.panotif` (Notification) or `.paframe` (Frame), **Share to Workshop**, and **Default template (.xaml)**, which saves the surface's bundled template as a starting point for a custom one; **Import** offers **From file...**, which accepts either file from either tab and adds it to your library as a look of the surface it carries, named after the file, without changing the current look, and **From Workshop...**, which opens the Workshop's notifications or frames.
A file that carries both surfaces becomes one look per surface.
In a game's own Notifications tab in Manage Achievements, the presets row, Export, and Import are disabled until **Style this game's notifications separately** is ticked, and unticking it unlinks the game.
There **Import**'s **From file...** entry adds the file to your library after a confirmation and applies it to the game, which is then linked to it, template included, while its **From Workshop...** entry opens the Workshop's notifications or frames, and an install there lands in the list for the game tab to pick.
There **Export**'s **To file...** entry saves the game's look to a file, and its **Share to Workshop** entry packages the sub-tab's surface as the game shows it and opens the share dialog previewing that package.
To carry both surfaces together with colors and sounds, export a bundle from the Workshop tab's Bundles page (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)).

The editor cards below are stored per surface and save automatically.

- **Display**: toggles for **Header line**, **Achievement name**, **Description**, **Game name**, **Category**, **Unlock Time**, and the **Platform** icon. The Notification tab adds **Left rarity accent**, **Timer bar**, and **Timer bar color** with **Select** and **Reset**. The Frame tab adds **Vignette** (**Full**, **Bottom**, or **None**) with a **Strength** slider from 0 to 100 (Full, 50).
- **Rarity**: **Rarity-colored name**; **Rarity badge** placement (**None**, **Badge under icon**, **Inline with name**, **Inline with game**, or **Large badge on right**, which takes the platform icon's place); **Rarity percent** placement (**None**, **Under icon**, or **Under badge**); **Rarity glow** (**Icon**, **Notification**, **Both**, or **None** on the notification, **Icon** or **None** on the frame); and a **Font family** with bold, italic, underline, and strikethrough toggles for the percent.
- **Size**: the achievement icon, rarity badge, rarity percent, and platform icon sizes plus **Line padding**; a blank field uses the built-in default. The Notification tab adds **Width**, **Height**, **Left padding**, **Right padding**, and a **Badge line offset** slider that indents the line carrying an inline badge (or, when negative, every other line).
- **Text lines**: drag to reorder the lines, each with its own size and font, and a shared **Font family**; the Notification tab has an extra **Progress** line for progress notifications. **Text shadow** and **Image shadow** below each have **Opacity** and **Offset**.
- **Badge images**: **Common**, **Uncommon**, **Rare**, **Ultra Rare**, and **Completed** slots that replace the built-in badge art; each accepts **Browse** or a dropped image file or link in PNG, JPG, GIF, BMP, TIFF, or WebP. WebP needs the Windows WebP Image Extension.
- **Background image** (Notification tab only): an image behind the notification; animated GIF and WebP play, and **Fit card to image** sets the card size to match.
- **Header text**: the wording for **Achievement unlocked**, **Friend unlocked**, **100% Completion**, **Friend completed the game**, and **Achievement Progress**; a blank field uses the localized default, `{0}` in the friend rows is the friend's name, and edits commit with **Apply**.

## Platforms page

The **Per-platform settings** grid has one row per platform and decides whether that platform fires notifications and captures, independent of how they look.
Its columns are **Platform**, **Unlock Notifications**, **Friend Notifications** (shown only while friends features are on), **Progress Notifications**, **Screenshots** (a popup with a cell per variant: Clean, With notification, and Framed), and **Recordings**.
Every cell is **Default**, **On**, or **Off**.
Default follows the global settings on the Behavior and Captures pages, and the master toggles always win, so a platform set to On still stays silent while the matching master switch is off.
