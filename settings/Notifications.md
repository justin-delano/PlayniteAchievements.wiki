The Notifications tab controls what happens when an achievement unlocks: on-screen notifications, sounds and vibration, unlock screenshots and clips, how the notification and screenshot frame look, and per-platform overrides; read it to tune or silence any of these.
It has four pages: Behavior, Captures, Styles, and Platforms.
Viewing saved screenshots and clips is covered on [Captures](https://github.com/justin-delano/PlayniteAchievements/wiki/Captures).

## Behavior page

The **Notifications** card holds the master switches.

- **Enable notifications**: master switch for every plugin notification (on).
- **Show my unlock notifications**: a notification when you unlock an achievement (on).
- **Skip the 100% notification when a capstone completes the game**: when a platinum or other main-game capstone is the unlock that reaches 100%, its own notification stands in for the separate 100% one, for you and for friends; a DLC capstone finishing the game still gets the 100% notification (on).
- **Show friend unlock notifications**: a notification when a tracked friend unlocks an achievement (on; shown only while friends features are on).
- **Show achievement progress notifications**: a notification when a still-locked achievement's progress advances while its game is running (on).
  - **Notify every (%)**: how far an achievement must progress between notifications; 10 notifies at 10%, 20%, 30% and so on, and 0 notifies on every update (0).

A game's own Notifications tab in Manage Achievements shows **Set this game's notification behavior separately**, which gives that game its own copy of these switches, the progress interval, and the delay.

Progress notifications come only from platforms that report per-achievement progress, such as Steam's stat-tracked achievements.
They are quiet: no sound, vibration, screenshot, or clip.
A hidden achievement's progress is announced with its details masked according to the Spoilers page.

Background refreshes notify only when a platform failed or needs re-authentication; this has no setting of its own beyond the master switch.

The **Behavior** card sets timing, placement, rendering, and vibration.

- **Duration (seconds)**: how long a notification stays on screen (6).
- **Notification delay (seconds)**: holds the whole notification, including its sound and captures, this long after the unlock; the Styles page's test buttons and the retrigger hotkey are never delayed (0).
- **Concurrent notifications**: how many show at once (3).
- **Position**: Bottom right, Bottom left, Bottom center, Top right, or Top left, with stacked notifications at Bottom center each centered; a style's own **Position** on the Styles page overrides it (Bottom right).
- **Rendering**: **Performance** leaves a running game its full frame rate, so a notification can stutter while the game keeps the GPU busy; **Quality** gives notifications priority on the GPU while one is shown, which keeps them smooth at some cost to the game's frame rate (Performance).
- **Vibrate controller on notification**: pulses connected controllers when a notification appears (off). Supported are XInput pads, DualSense, DualSense Edge, DualShock 4, and the Steam Controller over USB or Bluetooth.
- **Vibration strength (%)** (50) and **Vibration duration (ms)** (650), with a **Test** button that pulses at the current values.

Unlock sounds are set on the Styles page's Sounds tab.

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

## Styles page

The Styles page customizes how the unlock notification and the framed unlock screenshot look and which sounds play on unlock.
A pinned preview band stays on top while the editor cards scroll below it.

The preview band has **Notification**, **Frame**, and **Sounds** sub-tabs; everything else on the page switches with the sub-tab.
Beside the sub-tabs sit the sample dropdown, the platform dropdown, the **Plugin** and **Theme** test buttons, and the circular-arrow **Reset to default** button; the Sounds tab shows only the platform dropdown.
The sample dropdown picks the example the preview and test buttons use: one per rarity tier, **Capstone Completion**, **100% Completion**, and, on the Notification tab only, **Friend Unlock** and **Achievement Progress**.
The platform dropdown chooses the scope: leave it on **Default** to edit the appearance every platform inherits, or pick a platform.
**Plugin** and **Theme** fire the example on screen with the plugin's template or the active theme's; **Theme** is disabled when the theme ships no template for that surface.
On the Notification tab, the image button after the test buttons shows the preview over game art: the game's background in a game's own tab, otherwise the most recently played game's.
It is a preview aid only and is not saved, and it turns on whenever **Blurred background** is turned on.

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

- **Display**: toggles for **Header line**, **Achievement name**, **Description**, **Game name**, **Category**, **Unlock Time**, and the **Platform** icon. The Notification tab adds **Left rarity accent**, **Timer bar**, and **Timer bar color** with **Select** and **Reset**, followed by a **Position** dropdown and four motion dropdowns; any motion dropdown off its default replaces the theme's own notification animations, clips recorded with notifications show the chosen motion, and all five dropdowns are hidden while the sample is a kind styled separately because a stack of notifications moves together. The Frame tab adds **Vignette** (**Full**, **Bottom**, **Background image**, or **None**) with a **Strength** slider from 0 to 100 (Full, 50); choosing **Background image** replaces the slider with an image picker right under the dropdown, and the image replaces the vignette, stretched to the screenshot's width and height without keeping its aspect ratio. With no image set nothing is drawn. Both tabs end with **Keyframe (ms)**, a slider and box for the moment of animated background and badge images that screenshots show, disabled while none of the surface's images is animated: framed screenshots draw every animated image at that moment while framed clips play them from their first frame, and the with-notification screenshot shows it in place of whatever frame is playing while the notification on screen and in clips keeps animating. The Notification tab adds a pause button that holds the preview on the keyframe, and changing the value pauses it (blank: framed screenshots use first frames and the with-notification screenshot is not pinned).
  - **Position**: the screen corner for notifications using this style, from the same list as the Behavior page's **Position**, which **Default** follows; any other value also overrides a theme's position (Default).
  - **Entrance**: how the notification appears: **Slide** moves it in vertically from the screen edge its corner is on, **Slide from side** moves it in horizontally from its corner's side, or up from the bottom edge at Bottom center, **Fade** fades it in place, **Zoom** grows it from 85% while fading in, **None** shows it instantly, and **Default** plays the theme's slide-in or the built-in slide (Default).
  - **Exit**: the motion played in reverse when the notification leaves, from the same list plus **Match entrance** (Match entrance).
  - **Easing**: **Default** and **Smooth** settle into place without overshoot and accelerate on exit, which stays even when a game holds the display's frame rate down, and **Bouncy** overshoots on entry and winds up briefly before exit (Default).
  - **Speed**: **Quick**, **Normal**, or **Relaxed** pace for the entrance and exit, while the time on screen stays the Behavior page's **Duration** (Normal).
- **Rarity**: **Rarity-colored name**; **Rarity badge** placement (**None**, **Badge under icon**, **Inline with name**, **Inline with game**, or **Large badge on right**, which takes the platform icon's place); **Rarity percent** placement (**None**, **Under icon**, or **Under badge**); **Rarity glow** (**Icon**, **Notification**, **Both**, or **None** on the notification, **Icon** or **None** on the frame); and a **Font family** with bold, italic, underline, and strikethrough toggles for the percent.
- **Size**: the achievement icon, rarity badge, rarity percent, and platform icon sizes plus **Line padding**; a blank field uses the built-in default. The Notification tab adds **Width**, **Height**, **Left padding**, **Right padding**, and a **Badge line offset** slider that indents the line carrying an inline badge (or, when negative, every other line).
- **Text lines**: drag to reorder the lines, each with its own size and font, and a shared **Font family**; the Notification tab has an extra **Progress** line for progress notifications. **Text shadow** and **Image shadow** below each have **Opacity** and **Offset**.
- **Badge images**: **Common**, **Uncommon**, **Rare**, **Ultra Rare**, and **Completed** slots that replace the built-in badge art; each accepts **Browse**, a dropped image file or link, or **Paste** (or Ctrl+V) of a copied image file, link or screenshot, in PNG, JPG, GIF, BMP, TIFF, or WebP. WebP needs the Windows WebP Image Extension.
- **Background image**: Notification tab only, an image behind the notification; animated GIF and WebP play, and **Fit card to image** sets the card size to match.
- **Blurred background**: Notification tab only, shows the game behind the card blurred and tinted with the theme's surface color, in place of the theme surface or background image; **Strength** sets how blurry the game looks and **Opacity** how strongly the tint covers it, both from 0 to 100, and saved screenshots and clips show the same blur (off; Strength 50, Opacity 50).
- **Header text**: the wording for **Achievement unlocked**, **Friend unlocked**, **100% Completion**, the **Game Complete!** title, **Friend completed the game**, and **Achievement Progress**; a blank field uses the localized default, `{0}` in the friend rows is the friend's name and in the **Game Complete!** row the game's name, and edits commit with **Apply**.

### Sounds tab

The Sounds tab edits a sound pack: one sound per tier, played with the unlock notification.
Leave the platform dropdown on **Default** to edit the global pack, or pick a platform.
An unlock plays its game's own pack if the game has one, else its platform's pack, else the global pack.

- **Use separate sounds for "..."**: shown for a picked platform and named after it; gives the platform its own pack, starting as a copy of the global one. Unchecking, after a confirmation, makes the platform play the global pack again. While it is unchecked, the tier rows are read-only and only **Test** works (off).

A game's own Notifications tab in Manage Achievements shows **Use separate sounds for "..."** named after the game in place of the platform dropdown, starting from the pack the game plays now.

These switches apply to every pack and show only while the dropdown is on **Default**.

- **Play a sound on unlock notifications** (on).
- **Volume (%)** (50).
- **Use unlock sounds provided by the active theme**: lets a blank tier use the theme's sound (on).
- **Use the hidden achievement sound instead of the rarity sound**: a hidden achievement plays the Hidden row rather than its rarity's row (off).

The tier table has one row per tier: Common, Uncommon, Rare, Ultra Rare, Hidden, and Capstone, which also plays on game completion.
Each row shows where its sound comes from (**Custom**, **Theme**, or **Default**), a path box, **Browse**, **Paste** for a copied sound file or its path, **Clear**, **Test**, and **Theme**, which plays the sound the active desktop or fullscreen theme ships for that tier.
For each tier the plugin plays the first available of the pack's file, the theme's sound (while theme sounds are on), and the bundled default, so a blank row is never silent and never plays the file of the pack it was copied from.
Supported formats are `.wav`, `.mp3`, and `.flac`.
When several achievements unlock at once, one sound plays for the batch, taken from its highest-ranked achievement: a capstone or completion first, then a hidden achievement, then the rarest tier present.

On this tab the **Presets** card lists the sound packs in your library.
Picking one applies it to the pack shown, the global pack, the picked platform's, or the game's, which then takes the preset's new versions; tiers the preset does not carry keep their current sound, and a platform that plays the global pack gets its own copy.
**Save preset** saves every tier of the shown pack that is not on the bundled default.
**Export** offers **To file...**, which saves the shown pack's tiers that are not on the bundled default, your own files and theme sounds alike, as a `.pasounds` file, and **Share to Workshop**, which is disabled while every tier is on the bundled default.
**Import** offers **From file...**, which adds a pack to the presets under its file name without changing any tier, and **From Workshop...**, which opens the Workshop's sounds.
In a game's own Notifications tab the presets row, Export, and Import are disabled until **Use separate sounds for "..."** is ticked, and **From file...** there also applies the pack to the game.

## Platforms page

The **Per-platform settings** grid has one row per platform and decides whether that platform fires notifications and captures, independent of how they look.
Its columns are **Platform**, **Unlock Notifications**, **Friend Notifications** (shown only while friends features are on), **Progress Notifications**, **Screenshots** (a popup with a cell per variant: Clean, With notification, and Framed), and **Recordings**.
Every cell is **Default**, **On**, or **Off**.
Default follows the global settings on the Behavior and Captures pages, and the master toggles always win, so a platform set to On still stays silent while the matching master switch is off.
