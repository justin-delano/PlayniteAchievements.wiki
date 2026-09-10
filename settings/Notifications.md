## What this tab does

The Notifications tab controls unlock notifications, unlock screenshots, and unlock recordings.
It uses a page list on the left with two pages: General and Appearance.
The three features are siblings on the General page, each with its own master switch. None of them depends on the others, so screenshots and recordings behave identically whether or not notifications are shown.
Notification settings were previously a single Notifications page under the General tab, and screenshots and recordings previously lived on their own Screenshots & Recordings page.

## General page

- **Enable notifications**: Master switch for plugin notifications.
- **Show my unlock notifications**: Shows a notification when you unlock an achievement.
- **Show friend unlock notifications**: Shows a notification when a tracked friend unlocks an achievement. This is on by default for fresh installs, and the checkbox is hidden entirely when Friends features are disabled.
- **Show achievement progress notifications**: Shows a notification when a still-locked achievement's progress advances while its game is running, on platforms that report progress (Steam's "3 / 10" stat-tracked achievements). On by default. The card shows a progress bar and the count in place of the rarity badge and percent, with the header "Achievement progress", and holds the description to a single line so the bar has room. The achievement is still locked, so the card follows the achievement visibility settings on the [Display](Display) page. With **Reveal Locked Icon** off it shows the locked fallback image instead of the achievement's own art. Hidden achievements do announce their progress, masked: with the hidden reveals off, the card reads "Hidden Achievement" with a blank description line and the hidden cover image, so you see the progress without learning what it is for. These notifications are deliberately quiet: no unlock sound, no controller vibration, no screenshot, and no recording clip, and they never stack in the same batch as unlock notifications. One notification fires per detected advance, so a burst of kills between two checks shows once. Reaching the target produces no progress notification; the unlock notification fires when the platform reports the unlock. Progress observed before the game was monitored (the first check of a session) is never announced, and the standalone **Retrigger notification** hotkey still re-fires your most recent unlock, not progress.
- A **Behavior** card holds **Duration (seconds)**, **Notification delay (seconds)**, **Capture delay (seconds)**, **Concurrent notifications**, and **Position**: how long notifications stay up, how long after an unlock the notification appears, how long after the notification its captures are taken, how many show at once, and which screen corner they use.
- **Notification delay (seconds)** (directly under **Duration** in the Behavior card) holds the entire unlock notification — the card, the unlock sound, the controller vibration, and screenshot-only unlocks alike — until this many seconds after the unlock was observed. Time the game spends minimized counts toward the delay, so the notification shows once the last gate clears. Simultaneous unlocks are all held to the same moment and then flow at the normal pace, so the delay shifts a burst once rather than spacing it out. The default is 0; any non-negative number is accepted and there is no upper limit. The Appearance page's test buttons and previews are never delayed.
- **Capture delay (seconds)** delays the unlock *captures* relative to the notification: the unlock screenshot is taken that many seconds after the card reaches the screen, and the unlock clip is anchored on that same instant with its composited card placed there — so both show the game a moment further on than the notification did, which is useful when the moment worth capturing comes just after the unlock. The default is 0 with no upper limit. With an unlock at X, a notification delay of Y, and a capture delay of Z, the notification appears at X+Y and the screenshot and clip moment land at X+Y+Z; with both at 0, captures stay anchored on the unlock moment. The notification's own on-screen time is unaffected, however large the delay. Neither delay applies to the Appearance page's test buttons or to the **Retrigger notification** hotkey, which capture immediately.
- **Vibrate controller on notification** (in the same Behavior card, off by default) pulses all connected controllers whenever a notification appears — your own unlocks, friend unlocks, and the Appearance page's test buttons alike. **Vibration strength (%)** sets the pulse intensity from 0 to 100 (default 50), and **Vibration duration (ms)** sets the pulse length: the slider covers 100–2000 ms and the text box accepts values up to 5000 (default 650). A **Test** button next to the sliders pulses at the current settings so you can tune both without waiting for an unlock.

Supported controllers: any XInput-compatible pad (Xbox pads, and anything routed through Steam Input or DS4Windows), plus DualSense, DualSense Edge, DualShock 4, and the 2026 Steam Controller, which are driven directly over USB or Bluetooth and need no third-party driver.
A pad that is both connected directly and routed through XInput emulation is reached twice and pulses twice; that is harmless.
If a controller does not vibrate, press **Test** and check `ExtensionsData\<plugin-guid>\playniteachievements.log` for the `HID vibration controllers:` line, which lists every pad that was found along with any unrecognized Sony or Valve device. If XInput is unavailable on the machine, that backend silently turns itself off for the session and the others keep working.

### Unlock sounds

Unlock sounds are built into the plugin and live at the bottom of the Behavior card.
They are played by a small helper process (`PlayniteAchievementsHelper.exe`, shipped with the plugin) rather than by Playnite itself, which is what lets unlock recordings leave the live sound out of clips.
UniPlaySong is no longer involved: this plugin no longer sends it the unlock signal it used to play on, so its achievement sounds stay silent even if it is still installed, and you never hear two chimes.

- **Play a sound on unlock notifications** (on by default): the master switch.
- **Volume (%)**: linear playback volume from 0 to 100 (default 50). Clips mix their composited chime at the same level.
- **Use unlock sounds provided by the active theme** (on by default): lets a tier with no file of your own take the active theme's sound. Turning it off drops the theme step out of the chain, leaving your own file and the bundled default, which is how you keep the built-in pack while running a theme whose sounds you do not want.
- **Use the hidden achievement sound instead of the rarity sound** (off by default): when a hidden (secret) achievement unlocks, play the Hidden slot rather than the slot for that achievement's rarity. The Hidden slot falls back like every other tier, so enabling this never silences an unlock. A hidden achievement that is also the game's capstone plays the hidden sound.
- A six-row table, one per tier (Common, Uncommon, Rare, Ultra Rare, Hidden, Capstone). Each row shows the tier's badge, its name, where its sound currently comes from (**Custom**, **Theme**, or **Default**), a path box, and **Browse**, **Clear**, **Test** and **Theme** buttons. Game completion uses the Capstone sound.

For each tier the plugin plays the first of: the file you picked, the active theme's sound (see [Theme-supplied sounds](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides#theme-supplied-sounds)) while theme sounds are on, or the bundled default.
A row with no file of your own is therefore never silent, and it names the file it will actually play in place of the empty path box.
Each row's badge is drawn from your own rarity appearance settings, so the table reads as the notifications it configures; the Hidden row uses the hidden-achievement cover, which is your own hidden fallback icon when you set one, and the Capstone row the completion badge.
Editing a rarity's appearance while this page is open redraws the badges.

**Test** plays what the row currently resolves to, at the configured volume.
**Theme** plays what a theme ships for that tier whether or not theme sounds are on, because it auditions the theme's file rather than previewing what will fire, and it is disabled when neither theme provides the tier.
It reports both the desktop and the fullscreen theme, so the fullscreen theme's sound can be played while Playnite is running in desktop mode and the other way round, with no restart and no mode switch.
With one file the button plays it outright; when the two modes ship different files for the tier it opens a menu labelled "Desktop: <file>" and "Fullscreen: <file>".

Supported formats are `.wav`, `.mp3` and `.flac` (anything Windows Media Foundation decodes); an `.ogg` file is skipped with a line in the plugin log.
The first launch after upgrading from a UniPlaySong setup copies its volume, its master switch and, when its pack setting was Custom, its per-tier files into these settings once.

When several achievements unlock at once only one sound plays for the whole batch, picked from the highest-ranked achievement in it.
A capstone or game completion outranks everything, a hidden achievement outranks all four rarity tiers, and otherwise the rarest tier present wins.

Background refreshes report only when something went wrong: a provider failed, or a provider needs re-authentication.
A clean refresh finishes silently, so a refresh notification always means something wants attention.
This is not configurable — turning off **Enable notifications** silences it along with everything else.
Earlier versions had **Notify on periodic refreshes** and **Notify when a refresh finishes or fails** checkboxes; the first notified on every completed background refresh, and the second never did anything.

The live preview and example-notification test buttons live on the Appearance page, not here.

A **Per-platform settings** grid lists one row per platform and controls whether that platform fires notifications and captures, independent of how they look.
Its hint sums up the semantics: "Default" follows the settings above, and the master toggles always win.
Each cell is **Default** (follow the global setting above), **On**, or **Off**, with columns **Unlock Notifications**, **Friend Notifications**, **Progress Notifications**, **Screenshots** (a popup with a cell per variant: Clean, With notification, and Framed), and **Recordings**.
The Friend Notifications column is hidden when Friends features are disabled.
A platform with every cell on Default follows the global switches, so new platforms inherit automatically.

## Appearance page

The Appearance page customizes how the unlock notification and the framed unlock screenshot look.
It has two bands: a pinned preview band on top, and scrolling settings cards below it.

### Preview band

**Notification** and **Screenshot frame** sub-tabs sit at the top and stay in view while the cards below scroll; switching tabs also switches which editor cards show below.
Each sub-tab shows:

- A source summary line naming, in words, where the previewed style comes from: the current scope (the global style, a platform's style, or this game's style) and the look (the plugin's look, your theme's look, or an imported template).
- A live preview of the surface. The frame preview shows only the bottom half of the frame's 1080p canvas (the frame's content is bottom-anchored) and fits the tab's width.
- An **Example unlock** selector choosing which sample the preview and test buttons use: one per rarity tier, a capstone completion, a 100% completion, and — on the Notification tab only — a friend unlock and an achievement progress sample (3/10 to 4/10). The progress sample is a hidden achievement, so it previews the achievement visibility settings as well: with the hidden reveals off it shows the masked title, a blank description line, and your hidden cover image, and turning each reveal on in [Display](Display) changes the sample immediately. A fired progress sample runs the real notification path, so it also demonstrates that progress notifications play no sound and vibrate nothing.
- **Plugin** and **Theme** buttons that fire the example on screen using the plugin's template or the active theme's template. The **Theme** button is disabled when the active theme ships no template for that surface, and a fired test always matches the preview because pending edits are flushed first.

The Screenshot frame tab also offers a **Preview frame on screen** button; the on-screen preview dismisses on click, on Esc, or after 10 seconds.

### Platform card

Choose **Default** to edit the appearance every platform inherits, or pick a platform and check **Customize for this platform** to give it its own full copy of the appearance settings.
A platform either follows the default appearance or owns a complete custom copy.
Unchecking **Customize for this platform** reverts it to the default appearance after a confirmation that warns its custom images will be deleted.
In a game's own Notifications tab, the same card offers a per-game customize checkbox instead.

### General card

- **Use my theme's design when available**: One checkbox per surface. When on, a theme that ships its own notification or frame template styles that surface; turn it off to use the plugin template and your appearance customization instead. At platform scope these checkboxes are global: they stay editable with any platform selected and apply to all platforms at once. Only in a game's own Notifications tab do they become per-game, saved with that game's override. See [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides).
- **Reset to default**: Resets the active surface to its built-in default after confirmation: it clears your style edits, deletes the surface's five managed badge images (and, on the notification surface, the background image), resets all custom header texts to their defaults, and removes any custom template installed for the current scope. It silently does nothing when the selected platform is not customized.
- **Export default template (.xaml)**: Saves the surface's bundled default template to a loose XAML file — a working, theme-independent starting point for authoring a custom template.

### Presets card

A preset dropdown with **Apply**, **Save preset**, and delete buttons keeps several named looks per surface, and the style share buttons live in the same card.
The dropdown's first entry is an empty placeholder; **Apply** and the delete button stay disabled until a preset is selected, and both ask for confirmation before acting.

A preset captures only the sub-tab you are viewing when you save — the notification surface or the screenshot frame — never both surfaces at once.
It holds that surface's style settings, badge images, and header texts; a notification preset also carries the background image.
If the currently-selected scope has a custom template installed for that surface, the preset includes the template too.

The dropdown lists only presets saved for the surface you are viewing, so switching sub-tabs swaps the list.
**Save preset** prompts for a name (up to 64 characters, up to 50 presets per surface), pre-filled with the selected preset's name; saving under an existing name asks before overwriting it.
The delete button removes the selected preset.

**Apply** targets the currently-selected scope — the global default, a platform's customized copy, or, in a game's own Notifications tab, that game — and replaces only the preset's surface.
Applying a preset to a platform still following the **Default** style creates that platform's own customized copy first, exactly like importing a style file.
In a game's own Notifications tab, applying a preset or importing a style creates the game's override even when the per-game customize checkbox was unchecked.
Applying a preset that carries no custom template removes any custom template installed for that surface and scope, so the applied look always matches what was saved.
The theme-styling checkboxes are never affected by presets.

Preset files are standard style packages stored in the plugin's user data folder under `notification_style_presets\toast` and `notification_style_presets\frame` — always with the `.pastyle` extension, in the frame folder too — so you can copy one to share it, and anyone can apply a shared file through the regular **Import Style** button.

### Sharing styles

Three buttons in the Presets card exchange styles as files:

- **Export Style** saves the active sub-tab's surface: a `.panotif` file from the Notification tab or a `.paframe` file from the Screenshot frame tab.
- **Export Both** saves both surfaces as one `.pastyle` file.
- **Import Style** applies a style file onto the currently-selected scope and accepts any of the three formats from either tab.

Every style file is a zip package that bundles the style's referenced images under an `images/` folder, so the look transfers intact between machines: each carried surface's five badge images, plus the background image for the notification surface.
On import the bundled images are copied into the plugin's managed storage and the file's stored image paths are ignored, so machine-specific paths never carry over.
Managed images live under `notification_images` in the plugin's user data folder — `global` for the default style, `providers\<key>` for a platform's copy, and `games\<guid>` for a game's override — with fixed per-slot filenames; importing a style or applying a preset prunes slot files the replaced style no longer references.
A style file holds the surface style: visibility toggles, badge and percent placement, glow display, render sizes, card sizing, timer-bar color, text line order, fonts (including the rarity percent's own font and emphasis), badge images, and header texts.
It deliberately excludes anything edited outside the Appearance page, so rarity colors, the theme-styling checkboxes, and notification placement or timing never travel with the file.

Import replaces only the surfaces the file carries: a `.panotif` replaces the notification surface, a `.paframe` the frame, and a `.pastyle` both.
Importing a file that does not cover the active tab's surface warns first, and that warning doubles as the import confirmation.
If the selected platform is still following the **Default** style, importing creates that platform's own customized copy.
Legacy exports carrying a `.zip` suffix (for example `.pastyle.zip`) still import; the retired plain-JSON `.pastyle` format does not.

### Custom templates in packages

A style package can additionally carry a full custom notification template and/or frame template: a complete, plugin-owned XAML layout that applies independently of the active theme.
Export bundles only a template you authored and installed for the current scope, asking first; the active theme's template is never bundled.
When importing a package that carries templates, the plugin asks separately which available parts to apply — the appearance style, the notification template, and the frame template — so a single file can update just the parts you want.
An installed custom template applies to the scope the import targeted (global, platform, or game); **Reset to default** on the General card removes it along with the surface's style edits, and applying a template-less preset also removes it.
Authoring a custom template is covered on the [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides#custom-template-plugin-owned) page.

### Editor cards

The remaining cards edit the surface selected in the pinned tabs.
Every setting in them is stored per surface — including the badge images and header texts — so the notification and the frame each keep their own copy of everything below.
Edits persist automatically on a short (about half a second) debounce and are flushed before test fires, exports, and preset saves, so a fired example or an exported file always matches the preview.

- **Display**: Toggles for which parts the surface shows: header, achievement name, description, game name, category, unlock time, and the platform (provider) icon. The Notification tab adds **Left rarity accent** and **Timer bar** toggles plus a **Timer bar color** (blank follows the default progress color; **Pick** and **Reset** buttons manage it). The Screenshot frame tab adds **Vignette**, a dropdown controlling the darkening drawn around the screenshot behind the frame's text: **Full** (the default: a circular radial edge vignette plus a bottom contrast wash), **Bottom** (only the bottom contrast wash), and **None** (the raw screenshot, which can make text harder to read on bright shots). A **Strength** slider (0–100) scales how dark both layers render: 50 is the original look and the default, and 0 removes the darkening entirely while keeping the chosen shape. Above 50 the layers both deepen and grow — the radial vignette encroaches further toward the center and the bottom wash's darkness climbs higher — so every step up remains clearly visible.
- **Rarity**: A **Rarity-colored name** checkbox, plus three dropdowns. **Rarity badge** placement has four choices: **None**, **Badge under icon**, **Inline badge** (before the achievement name), and **Large badge on right**; the large right-side badge takes the place of the provider icon, so the provider icon is hidden while it shows and the Display card's platform icon checkbox is disabled while this placement is selected. **Rarity percent** placement has three choices: **None**, **Under icon**, and **Under badge**; **Under badge** places the percent beneath the badge only when the badge is set to **Large badge on right**, otherwise the percent stays under the icon. **Rarity glow** picks where the rarity-colored glow renders: **Icon**, **Notification** (a border glow around the card), **Both**, or **None** on the notification, and **Icon** or **None** on the frame. A **Font family** row gives the rarity percent its own font and **B**/**I**/**U**/**S** emphasis toggles, matching what the text lines get; leave the dropdown on **Default** to follow the shared font family, and note the percent's size stays with the other render sizes in the **Size** card.
- **Size**: Numeric fields for the achievement icon, rarity badge, rarity percent, and platform icon render sizes, plus **Line padding**. A blank field uses the surface's built-in default, and the rarity badge size applies to the badge in every placement, the inline badge included. **Line padding** sets the uniform vertical gap between every text line on the surface. The Notification tab adds the card dimensions (**Width**, **Height**, **Left padding**, **Right padding**). A **Name line offset** slider indents the achievement-name line (a negative value indents the other lines instead, so the name line never slides under the icon).
- **Text lines**: Drag to reorder the text lines — multiple selected rows drag together — each with its own font size and its own font, and pick a shared **Font family** below (or leave it on the theme default). The Notification tab has a fifth **Progress** line: the progress bar and count that render only on achievement progress notifications (its font size also sets the bar's thickness); it sits last for anyone whose line order predates it and is absent from the Screenshot frame tab, since progress notifications are never screenshotted. Every font dropdown lists weight variants alongside the base families, so faces such as Segoe UI Light and Segoe UI Semilight can be picked directly, and each entry previews itself in its own font. Start typing in a font dropdown to narrow the list. A variant that has no bold face of its own renders the same with the line's **B** toggle on or off.
- **Badge images**: Five slots replace the built-in badge art for the Common, Uncommon, Rare, and UltraRare rarity tiers and for Completion, separately per surface. A custom rarity image also replaces the PSN trophy badge, and the Completion image also replaces the capstone-unlock badge art. Each slot accepts a browsed image file (PNG, JPG, GIF, BMP, TIFF, or WebP) or a drag-and-drop of an image file or an image dragged straight from a browser. A badge renders only when the unlock actually carries rarity, trophy, or capstone data.
- **Background image** (Notification tab only): Pick an image to sit behind the notification; animated GIF and WebP play, and a dark overlay preserves text readability. The box accepts the same drag-and-drop as the badge slots. Frames never get a background image. When a background image is set, the card's own opaque surface and border drop away so the image's own alpha — including transparent or rounded corners — defines the card shape, and the drop shadow or border glow wraps the image; this happens automatically with no setting of its own. The image's dimensions are shown with a **Fit card to image** button that sets the card size to match.
- **Header text**: Edit the header wording for five cases: achievement unlocked, friend unlocked, 100% completion, friend completed the game, and achievement progress. The friend and progress rows appear on the Notification tab only, since neither friend unlocks nor progress notifications produce screenshots. A blank field follows the localized default and re-localizes automatically until you type your own text. `{0}` in the friend formats is the friend's name; a friend header without `{0}` shows an inline error and the invalid value is not saved. Edits commit with the **Apply** button rather than per keystroke.

### Visual behavior notes

- The timer bar is a two-pixel hairline flush with the card's bottom edge. It is a pure overlay that never enlarges the card: it spans the card width regardless of the side paddings (inset only enough to stay inside the rounded corners), and it draws over the bottom of the content if **Height** is set too small.
- The left rarity accent is a full-height spine on the card's very left edge.
- Rarity glows pulse only while **Animate Rarity Glows** on the Display settings page is on.
- Enabling the border glow (**Rarity glow** set to **Notification** or **Both**) reserves a margin around the card for the glow to draw in, so the card body insets slightly; Common-rarity unlocks get no border glow.
- The thin gold outline around the icon in the settings preview marks the icon's bounds for editing and never appears on live notifications.
- Animated badge images (GIF and WebP) animate in notifications but contribute only their first frame to the screenshot frame.
- WebP support depends on an optional Windows component, the WebP Image Extension from the Microsoft Store. Without it Windows itself cannot decode WebP, so the format is left out of the image pickers and drag-and-drop, and importing a style package that bundles a WebP is refused with a message rather than producing a broken notification.

## Screenshots & Recordings page

### Unlock screenshots

- **Save a screenshot on each unlock**: Captures a screenshot on unlock and saves it to the chosen folder. Variant checkboxes (**Clean**, **With notification**, **Framed**) pick which images each unlock produces.
- **Per-variant capture filters**: Each enabled variant has its own **Rarities to capture** selector and its own **Always capture completion unlocks** checkbox, nested under that variant's checkbox. The three variants are filtered independently, so a single unlock can produce, for example, a Framed screenshot but not a Clean one.
- **Rarities to capture** (per variant): A checkable menu of the four rarity tiers — Common, Uncommon, Rare, and Ultra Rare — where a tier is captured only when it is checked. Membership is exact rather than a floor: you can capture only Ultra Rare unlocks, or Common and Rare with a gap in between. The button's summary reads **All**, **None**, or the comma-separated list of checked tiers.
- **Always capture completion unlocks** (per variant): Lets completing achievements, capstones, and the standalone 100% completion notification bypass that variant's rarity filter. This is on by default.
- **Filename suffixes**: One textbox per variant sets the suffix appended to that variant's filename (defaults: `clean`, `notification`, `framed`). Screenshots are saved as `<folder>\Game\NNN_AchievementName_<suffix>.png`, where NNN is zero-padded to the width of the game's achievement count (minimum 3 digits). A blank suffix means no suffix at all; invalid filename characters are replaced with underscores. If suffixes make two files share a name, the later one gets ` (2)`, ` (3)`, and so on.
- **Resolution**: **Native** keeps the game window's resolution; **1080p** and **720p** cap the screenshot's height, downscaling only (never upscaling) while preserving the aspect ratio. The cap is applied to the capture before the notification card and the frame are drawn onto it, so the card and frame chrome scale with the image and every variant shares the reduced size. The default is Native.
- **Screenshot folder**: Where unlock screenshots are saved. It doubles as the recordings root when the recording folder is blank, and as the root the capture gallery scans.

Screenshots do not require notifications. With notifications disabled all three variants are still produced, **With notification** included: the notification card is rendered off-screen purely for the composite, so the saved image looks the same either way.
Capture follows the game window's client area (retargeting if the window changes), works while the game is unfocused or covered by other windows, but not while it is minimized; HDR desktops are tone-mapped to correct SDR.
When unlock recording is active for the game, each screenshot depicts the unlock moment itself, pulled from the recording buffer — some platforms surface an unlock tens of seconds after it happened, and a live capture at that point would show unrelated gameplay. Each achievement in a batch gets the frame at its own unlock time. Without an active recording session (or when the buffered frame is unavailable), the screenshot is a live capture at notification time, as before; test fires and delayed captures always capture live.
When the Behavior card's **Capture delay (seconds)** is non-zero, the screenshot is taken that many seconds after the notification appears, so all three variants show the frame from the delayed moment rather than the one at the unlock.
Screenshots are off by default, and of the three variants only **With notification** starts checked.

### Unlock recordings

An **Unlock recordings** card saves a short video clip of each unlock.
Recording is built into the plugin (Windows.Graphics.Capture plus Media Foundation); no external tools are required or downloaded.

Requirements and disk use:

- Windows 10 version 1903 or newer.
- The hardware H.264 encoder, which is absent on Windows N/KN editions without the Media Feature Pack. There is no software fallback: when recording is unavailable, it is skipped for the session with a single notification — "Unlock recording was turned off for this session. Check the free disk space and the plugin log."
- Starting a session needs at least 2 GB free on the drive holding the plugin's user data; capture stops when free space drops below 500 MB. The rolling buffer lives under `RecordingBuffer` in the plugin's user data folder and may use up to 2 GB — a ceiling rather than an allocation, so it only ever occupies what it has written, and it is reduced automatically when the drive cannot spare that much. How far back 2 GB reaches depends on your **Resolution**, **Frame rate** and **Quality** settings: roughly 26 minutes at 1080p30, about 4.5 at 4K60, and over two minutes even at the encoder's highest bitrate. There is nothing to configure.
- If both the recording folder and the screenshot folder are blank, the session is skipped with the same notification.

Settings:

- **Save a clip on each unlock**: Master switch for unlock recordings. Off by default.
- **Rarities to capture** / **Always capture completion unlocks**: The same exact-membership rarity selector and completion bypass the screenshot variants use, with recordings' own independent selection.
- **Recording folder**: Where clips are saved. The hint says it: "Blank = use the screenshot folder."
- **Seconds before unlock**: How much lead-in each clip keeps before the unlock. The default is 15, and values are silently clamped to 5–60.
- **Frame rate (FPS)**: Defaults to 30 and is silently clamped to 10–60.
- **Resolution**: **Native** keeps the game window's resolution; **1080p** and **720p** cap the clip's height, downscaling only (never upscaling) while preserving the aspect ratio. The default is Native.
- **Quality**: The trade between file size and picture. **Native** is the bitrate the plugin works out on its own from the resolution and frame rate — about 8 Mbps at 1080p30, 15 at 1080p60, 60 at 4K60 — and is the default, so leaving it alone keeps clips exactly as they were. **High**, **Medium** and **Low** scale that down to roughly 83%, 67% and 42%. Lowering it also stretches how far back the capture buffer reaches, since the buffer is a fixed number of bytes rather than a fixed length of time — at 4K60, Low holds roughly twice the footage Native does. The tiers stay distinct at every resolution, including the low ones where the rate would otherwise bottom out.
- **Record sound**: Off by default. When on, an **Audio source** dropdown picks **Full system audio** (everything your PC is playing, music and voice chat included — the default) or **Game audio only** (just the game's process tree via Windows application loopback, which requires Windows 10 build 19041+ and silently falls back to full system audio when unsupported or on failure). An **Include microphone** checkbox (off by default) mixes the default microphone on top of either source.

How clips come out:

- Encoding always uses the hardware H.264 encoder (NVENC, QuickSync, or AMF). Clips are H.264/AAC MP4 files saved as `<recordings root>\<Game>\NNN_AchievementName.mp4`, with NNN zero-padded like the screenshots.
- The notification is composited into the clip — per-window capture cannot see the separate notification window — so it appears burned into recordings. This happens with notifications disabled too, from a card rendered off-screen for the purpose. Such clips carry no unlock chime, since none was played.
- Clip length is not directly settable: it is the pre-roll plus the notification's display duration, so the General page's **Duration** setting also lengthens every clip, whether or not the notification is shown. The clip ends with the composited notification — a platform surfacing the unlock late does not stretch the clip with extra footage after it. Export is a stream copy (no re-encode), and the trim start snaps to the previous keyframe, so clips can carry up to about one second of extra lead.
- Clips are built around the platform's reported unlock time whenever it is credible: the full pre-roll leads into the unlock moment itself, even when the platform surfaced the unlock tens of seconds later. A reported time that cannot be trusted — implausibly old, or pointing at footage no longer in the buffer (some games mark an achievement internally well before committing it, during a cutscene, say) — is discarded, and the clip follows the moment the unlock was detected instead. The unlock time shown in the achievement's details is always the platform's own value either way.
- A non-zero **Notification delay (seconds)** or **Capture delay (seconds)** moves that anchor forward to the moment the capture is taken, so the clip is built around the same frame the screenshot shows. A clip fired by the **Retrigger notification** hotkey is never delayed and is built around the moment of the retrigger, with its composited card placed there.
- If the game window changes size mid-session, capture rebuilds at the new size and the clip is built from one side of the change — the side holding the unlock. Such a clip is shorter rather than corrupt, since a clip cannot mix resolutions.
- Capture follows the game window like screenshots do: it works unfocused or occluded but not minimized, and HDR is tone-mapped to correct SDR.
- Only one game records at a time; the most recently started game owns the capture session.
- On Windows 11 releases before 22H2 a colored capture border may appear around the game while recording; the plugin suppresses it where the OS allows.

### Viewing captures

- **Captures column**: Both the achievement grid and the game-summaries grid have a **Captures** column holding a play-glyph button, hidden unless the row actually has captures. The column is visible by default on your own-data surfaces (desktop theme grids, Overview, View Achievements) and never appears on friend surfaces; toggle it like any column through the grid's column right-click menu.
- **View Captures menu items**: A **View Captures** entry appears in the Playnite game context menu (only when the game has captures), in the game summary row context menu (present but disabled when the game has none), and in the achievement row options menu.
- **Gallery viewer**: The captures window offers variant tabs — Clean, Notification, Framed, and Video — showing only the variants actually present. Opened for a single achievement it shows just that achievement's captures; opened for a game it adds previous/next navigation across achievements with an `n / m` position readout. Video clips play in the window with a transport bar holding play/pause, stop, a seekable timeline, an elapsed/total readout, and a mute button with a volume slider: click anywhere on the timeline to jump there, or press and drag to scrub — the readout tracks the thumb continuously, the frame previews whenever the drag pauses, and the clip always seeks to where you let go. Clicking the video itself toggles play/pause, and the volume level and mute state carry across clips and into the fullscreen viewer until Playnite is restarted. A **Fullscreen** button opens the current image or clip full screen, with the same transport bar for clips. Left/Right/Space keyboard navigation and controller navigation work throughout, and Shift+Left/Shift+Right seek a clip by five seconds — in the fullscreen viewer, which has nothing to page between, plain Left/Right seek instead. A variant with nothing to show reads "No captures of this type."
- There is no capture index: the plugin re-parses the filenames under the capture folders, so renaming files or changing a variant's filename suffix after captures exist changes what the gallery groups and what the Captures column detects. The `Test` subfolder, which holds retriggered captures while **Write retriggers to a test folder** is on, is excluded.

## Related docs

- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The per-platform settings grid decides whether a platform fires notifications and captures; the Appearance page decides how they look. They are independent.
- Achievement progress notifications appear only while the game is running and monitored, only for platforms that report per-achievement progress, and only for advances observed after the session's first check. If you never see one, the platform simply reports no progress for that achievement; a theme that ships its own notification template also shows no progress bar unless it binds the progress values (see [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides#progress-notifications)).
- A platform follows the default appearance until you choose **Customize for this platform**, after which it keeps a full independent copy.
- If your custom badges, background, header text, or line order do not appear, the active theme is likely providing its own notification or frame template. Turn off **Use my theme's design when available** for that surface, or the theme must adopt the plugin's bindings.
- An installed custom template controls its surface's layout the same way a theme template does, so appearance toggles apply only to the extent the template binds them. Use **Reset to default** on the General card to remove a surface's custom template (along with its style edits), reverting to the theme template or bundled default.
- Badge images and header texts became per-surface; settings, presets, and style files from before that change lose their custom badge images and header texts, so re-set them on each surface (and re-save presets) after updating.
- Recording quietly turns itself off for the session — with one notification — when the machine cannot record (Windows older than 10 1903, a missing H.264 encoder on N/KN editions, low disk space) or when both capture folders are blank; the plugin log names the reason.
