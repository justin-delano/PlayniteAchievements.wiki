## What this tab does

The Notifications tab controls the unlock notification toast, the framed unlock screenshot, and unlock recordings.
It uses a page list on the left with three pages: General, Appearance, and Screenshots & recordings.
Notification settings were previously a single Notifications page under the General tab.

## General page

- **Enable Notifications**: Master switch for plugin notifications.
- **Show Achievement Unlock Notifications**: Shows a toast when you unlock an achievement.
- **Show Friend Unlock Notifications**: Shows a toast when a tracked friend unlocks an achievement. This is on by default for fresh installs.
- **Show notification for periodic refreshes**: Shows a completion notification for background refreshes.
- **Show notification for refresh completion/failure**: Shows a notification when refresh work finishes or fails.
- **Notification Duration (seconds)** / **Concurrent Notifications** / **Notification Position**: Control how long toasts stay up, how many show at once, and which screen corner they use.

The live preview and example-notification test buttons live on the Appearance page, not here.

A per-platform behavior-overrides grid lists one row per platform and controls whether that platform fires notifications and captures, independent of how they look.
Each cell is **Inherit** (follow the global setting above), **On**, or **Off**, with columns for unlock toasts, friend unlock toasts, screenshots (a popup with the clean, with-toast, and framed variants), and recordings.
A platform with every cell on Inherit follows the global switches, so new platforms inherit automatically.

## Appearance page

The Appearance page customizes how the unlock notification and the framed unlock screenshot look.
It has two bands: a pinned preview band on top, and scrolling settings cards below it.

### Preview band

**Notification** and **Screenshot frame** sub-tabs sit at the top and stay in view while the cards below scroll; switching tabs also switches which editor cards show below.
Each sub-tab shows:

- A source summary line naming, in words, where the previewed style comes from: the current scope (the global style, a platform's style, or this game's style) and the look (the plugin's look, your theme's look, or an imported template).
- A live preview of the surface. The frame preview shows only the bottom half of the frame's 1080p canvas (the frame's content is bottom-anchored) and fits the tab's width.
- An **Example unlock** selector choosing which sample the preview and test buttons use: one per rarity tier, a completion achievement, a game completion, and — on the Notification tab only — a friend unlock.
- **Plugin** and **Theme** buttons that fire the example on screen using the plugin's template or the active theme's template.

### Platform card

Choose **Default** to edit the appearance every platform inherits, or pick a platform and check **Customize for this platform** to give it its own full copy of the appearance settings.
A platform either follows the default appearance or owns a complete custom copy.
In a game's own Notifications tab, the same card offers a per-game customize checkbox instead.

### General card

- **Use my theme's design when available**: One checkbox per surface. When on, a theme that ships its own notification or frame template styles that surface; turn it off to use the plugin template and your appearance customization instead. See [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides).
- **Reset to default**: Resets the active surface to its built-in default after confirmation, clearing your style edits and removing any custom template installed for the current scope.
- **Export default template (.xaml)**: Saves the surface's bundled default template to a loose XAML file — a working, theme-independent starting point for authoring a custom template.

### Presets card

A preset dropdown with **Apply**, **Save preset**, and delete buttons keeps several named looks per surface, and the style share buttons live in the same card.

A preset captures only the sub-tab you are viewing when you save — the notification surface or the screenshot frame — never both surfaces at once.
It holds that surface's style settings, badge images, and header texts; a notification preset also carries the background image.
If the currently-selected scope has a custom template installed for that surface, the preset includes the template too.

The dropdown lists only presets saved for the surface you are viewing, so switching sub-tabs swaps the list.
**Save preset** prompts for a name (up to 64 characters, up to 50 presets per surface); saving under an existing name asks before overwriting it.
The delete button removes the selected preset.

**Apply** targets the currently-selected scope — the global default, a platform's customized copy, or, in a game's own Notifications tab, that game — and replaces only the preset's surface.
Applying a preset that carries no custom template removes any custom template installed for that surface and scope, so the applied look always matches what was saved.
The theme-styling checkboxes are never affected by presets.

Preset files are standard style packages stored in the plugin's user data folder under `notification_style_presets\toast` and `notification_style_presets\frame`, so you can copy one to share it, and anyone can apply a shared file through the regular **Import Style** button.

### Sharing styles

Three buttons in the Presets card exchange styles as files:

- **Export Style** saves the active sub-tab's surface: a `.panotif` file from the Notification tab or a `.paframe` file from the Screenshot frame tab.
- **Export Both** saves both surfaces as one `.pastyle` file.
- **Import Style** applies a style file onto the currently-selected scope and accepts any of the three formats from either tab.

Every style file is a zip package that bundles the style's referenced images under an `images/` folder, so the look transfers intact between machines: each carried surface's five badge images, plus the background image for the notification surface.
On import the bundled images are copied into the plugin's managed storage and the file's stored image paths are ignored, so machine-specific paths never carry over.
A style file holds the surface style: visibility toggles, badge and percent placement, glow display, render sizes, card sizing, timer-bar color, text line order, fonts, badge images, and header texts.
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

- **Display**: Toggles for which parts the surface shows: header, achievement name, description, game name, category, unlock time, and the platform (provider) icon. The Notification tab adds **Left rarity accent** and **Timer bar** toggles plus a **Timer bar color** (blank follows the default progress color; **Pick** and **Reset** buttons manage it). The Screenshot frame tab adds **Vignette**, a dropdown controlling the darkening drawn around the screenshot behind the frame's text: **Full** (the default: a circular radial edge vignette plus a bottom contrast wash), **Bottom** (only the bottom contrast wash), and **None** (the raw screenshot, which can make text harder to read on bright shots).
- **Rarity**: A **Rarity colored name** checkbox, plus three dropdowns. **Rarity badge** placement has four choices: **None**, **Badge under icon**, **Inline badge** (before the achievement name), and **Large badge on right**; the large right-side badge takes the place of the provider icon, so the provider icon is hidden while it shows. **Rarity percent** placement has three choices: **None**, **Under icon**, and **Under badge**; **Under badge** places the percent beneath the badge only when the badge is set to **Large badge on right**, otherwise the percent stays under the icon. **Rarity glow** picks where the rarity-colored glow renders: **Icon**, **Notification** (a border glow around the card), **Both**, or **None** on the notification, and **Icon** or **None** on the frame.
- **Size**: Numeric fields for the achievement icon, rarity badge, rarity percent, and platform icon render sizes, plus **Line padding**. A blank field uses the surface's built-in default, and the rarity badge size applies to the badge in every placement, the inline badge included. **Line padding** sets the uniform vertical gap between every text line on the surface. The Notification tab adds the card dimensions (**Width**, **Height**, **Left padding**, **Right padding**). A **Name line offset** slider indents the achievement-name line (a negative value indents the other lines instead, so the name line never slides under the icon).
- **Text lines**: Drag to reorder the text lines, each with its own font size, and pick a **Font family** below (or leave it on the theme default).
- **Badge images**: Five slots replace the built-in badge art for the Common, Uncommon, Rare, and UltraRare rarity tiers and for Completion, separately per surface. A custom rarity image also replaces the PSN trophy badge.
- **Background image** (Notification tab only): Pick a PNG, JPG, or GIF to sit behind the notification; animated GIFs play, and a dark overlay preserves text readability. Frames never get a background image. When a background image is set, the card's own opaque surface and border drop away so the image's own alpha — including transparent or rounded corners — defines the card shape, and the drop shadow or border glow wraps the image; this happens automatically with no setting of its own. The image's dimensions are shown with a **Fit card to image** button that sets the card size to match.
- **Header text**: Edit the header wording for four cases: achievement unlocked, friend unlocked, game completed, and friend completed the game. The friend rows appear on the Notification tab only, since friend unlocks never produce screenshots. A blank field follows the localized default and re-localizes automatically until you type your own text; `{0}` in the friend formats is the friend's name, and edits commit with the **Apply** button rather than per keystroke.

## Screenshots & recordings page

- **Save a Screenshot When You Unlock an Achievement**: Captures a screenshot on unlock and saves it to the chosen folder. Variant checkboxes (**Clean**, **With notification visible**, **Framed**) pick which images each unlock produces.
- **Per-variant capture filters**: Each enabled variant has its own **Minimum rarity to capture** dropdown and its own **Always capture game completion unlocks** checkbox, nested under that variant's checkbox. The three variants are filtered independently, so a single unlock can produce, for example, a Framed screenshot but not a Clean one when they use different rarity floors.
- **Minimum rarity to capture** (per variant): Limits that variant to achievements at or above the selected rarity. **All** preserves the default behavior. In a burst containing several unlocks, only qualifying achievements receive that variant's screenshot files.
- **Always capture game completion unlocks** (per variant): Lets completing achievements, capstones, and the standalone game-complete notification bypass that variant's rarity filter. This is on by default. Configurations from earlier versions used a single shared screenshot threshold; on first load its value seeds all three variant thresholds so existing behavior is preserved.
- **Filename suffixes**: One textbox per variant sets the suffix appended to that variant's filename (defaults: `clean`, `notification`, `framed`). Screenshots are saved as `<folder>\Game\NNN_AchievementName_<suffix>.png`. A blank suffix means no suffix at all; invalid filename characters are replaced with underscores. If suffixes make two files share a name, the later one gets ` (2)`, ` (3)`, and so on.
- **Screenshot folder**: Where unlock screenshots are saved.

An **Unlock recordings** group saves a short video clip of each unlock. It requires a user-supplied `ffmpeg.exe`; the plugin never downloads one.

- **Save a Video Clip When You Unlock an Achievement**: Master switch for unlock recordings.
- **ffmpeg path** / **Test**: Points at your ffmpeg build. Test validates the build, probes which encoders and capture filters it supports, and runs 1-second capture smoke tests.
- **Recording folder**: Where clips are saved. Leave blank to save recordings to the screenshot folder.
- **Seconds Recorded Before the Unlock** / **Frame Rate (FPS)** / **Resolution** / **Encoder**: Control how much lead-in each clip keeps and its frame rate, resolution, and H.264 encoder. The encoder's **Automatic** option picks from the encoders your ffmpeg build supports.
- **Capture Method**: Picks the ffmpeg screen-capture backend. **Automatic** prefers DirectX (ddagrab) when your ffmpeg build supports it (ffmpeg 5.0 or newer) and falls back to GDI (gdigrab) otherwise; ddagrab is preferred because gdigrab's per-frame GDI capture makes the visible mouse cursor flicker on screen for the whole capture session. If an Automatic-resolved ddagrab capture dies at runtime (for example under Remote Desktop or on some hybrid-GPU laptops), the session restarts on gdigrab. Explicit **GDI (gdigrab)** and **DirectX (ddagrab)** selections are always used exactly as chosen.
- **Minimum rarity to capture**: Limits exported clips to achievements at or above the selected rarity. **All** preserves the default behavior.
- **Always capture game completion unlocks**: Lets completing achievements, capstones, and the standalone game-complete notification bypass the recording rarity filter. This is on by default.
- **Record sound**: Records everything your PC is playing, not just the game (music and voice chat included).

## Related docs

- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The per-platform behavior grid decides whether a platform fires notifications and captures; the Appearance page decides how they look. They are independent.
- A platform follows the default appearance until you choose **Customize for this platform**, after which it keeps a full independent copy.
- If your custom badges, background, header text, or line order do not appear, the active theme is likely providing its own toast or frame template. Turn off **Use my theme's design when available** for that surface, or the theme must adopt the plugin's bindings.
- An installed custom template controls its surface's layout the same way a theme template does, so appearance toggles apply only to the extent the template binds them. Use **Reset to default** on the General card to remove a surface's custom template (along with its style edits), reverting to the theme template or bundled default.
- Badge images and header texts became per-surface; settings, presets, and style files from before that change lose their custom badge images and header texts, so re-set them on each surface (and re-save presets) after updating.
- Unlock recordings do nothing until you point the plugin at an `ffmpeg.exe` and pass the Test.
