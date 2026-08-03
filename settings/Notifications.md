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
- **Notification preview**: A live mockup of the toast, with buttons that fire example notifications for each rarity tier, a completion, and a friend unlock.

A per-platform behavior-overrides grid lists one row per platform and controls whether that platform fires notifications and captures, independent of how they look.
Each cell is **Inherit** (follow the global setting above), **On**, or **Off**, with columns for unlock toasts, friend unlock toasts, screenshots (a popup with the clean, with-toast, and framed variants), and recordings.
A platform with every cell on Inherit follows the global switches, so new platforms inherit automatically.

## Appearance page

The Appearance page customizes how the toast and the framed screenshot look.

- **Platform selector**: Choose **Default** to edit the appearance every platform inherits, or pick a platform and choose **Customize for this platform** to give it its own full copy of the appearance settings. A platform either follows the default appearance or owns a complete custom copy.
- **Toast** and **Screenshot frame** sub-tabs: Each surface is customized on its own sub-tab.

Each sub-tab offers:

- **Shown fields**: Toggles for which parts the surface shows, such as the header, achievement name, description, game name, category, rarity glow, rarity-colored name, unlock time, and the provider icon.
- **Rarity badge**: A placement dropdown for the rarity or trophy badge with four choices: **None**, **Badge under icon**, **Inline badge** (before the achievement name), and **Large badge on right**. The large right-side badge takes the place of the provider icon, so the provider icon is hidden while it shows.
- **Rarity percent**: A placement dropdown for the rarity percent with three choices: **None**, **Under icon**, and **Under badge**. **Under badge** places the percent beneath the badge only when the badge is set to **Large badge on right**; otherwise the percent stays under the icon.
- **Size**: Numeric fields for the achievement icon, rarity badge, and provider icon render sizes, plus **Line padding**. A blank field uses the surface's built-in default, and the rarity badge size applies to the badge in every placement. **Line padding** sets the uniform vertical gap between every text line — the header or date-time, achievement name, description, and game or category — on both the toast and the frame; all lines share this single spacing value.
- **Text line order**: Drag to reorder the text lines, each with its own font size.
- **Font family**: Pick a font, or leave it on the theme default.
- **Header text**: Edit the header wording for four cases: achievement unlocked, friend unlocked, game completed, and friend completed the game. A blank field follows the localized default and re-localizes automatically until you type your own text.
- **Allow the theme to style this surface**: When on, a theme that ships its own toast or frame template styles that surface; turn it off to use the bundled plugin template and your appearance customization instead. See [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides).
- **Live preview** and on-screen preview buttons show the current look and fire example notifications on screen.

The Toast sub-tab adds:

- **Background image**: Pick a PNG, JPG, or GIF to sit behind the toast; animated GIFs play, and a dark overlay preserves text readability. Frames never get a background image. When a background image is set, the card's own opaque surface and border drop away so the image's own alpha — including transparent or rounded corners — defines the card shape, and the drop shadow or border glow wraps the image; this happens automatically with no setting of its own.
- **Badge images**: Five slots replace the built-in badge art for the Common, Uncommon, Rare, and UltraRare rarity tiers and for Completion. A custom rarity image also replaces the PSN trophy badge.

The Screenshot frame sub-tab adds:

- **Vignette**: A dropdown controlling the darkening drawn around the screenshot behind the frame's text, with three choices: **Full**, **Bottom**, and **None**. **Full** is the default and preserves the original look, a circular radial edge vignette plus a bottom contrast wash behind the text. **Bottom** keeps only the bottom contrast wash and drops the radial edge darkening. **None** applies no darkening at all, leaving the raw screenshot, which can make text harder to read on bright shots. This setting exists on the frame only; the toast has no vignette.

The background image, badge images, and header text are shared across the toast and the frame; the shown fields, text line order, and font family are per surface.
The provider icon appears on the right side of the toast and frame and is toggled with its shown-field toggle.

### Export, import, and custom templates

Two **Export** and **Import** buttons sit next to the platform selector so you can save and share a look.
Export saves the style currently shown in the platform dropdown to a file; Import applies a file onto the currently-selected slot.
Both act on the currently-selected scope — the global default, a platform, or, in a game's own Notifications tab, that game — exactly like the appearance style itself.
If the selected platform is still following the **Default** style, importing creates that platform's own customized copy; if it already owns a custom copy, importing replaces the current style after a Yes/No confirmation.

A style file holds the notification Appearance style: the toast and frame surface styles (visibility toggles, badge and percent placement, render sizes, text line order, fonts, card sizing, and timer-bar color), the background and badge images, and the header text.
It deliberately excludes anything edited outside the Appearance page, so rarity colors, theme-styling toggles, and toast placement or timing never travel with the file.

There are two file formats.
A `.pastyle` file is plain JSON and cannot carry local images, so it only works for a style with no custom background or badge images; if the style references local images, export tells you to use the zip format instead.
A `.pastyle.zip` file bundles the JSON manifest with the referenced images (the custom toast background and the five rarity and completion badge images) so the look transfers intact between machines.
On import the images are copied into the plugin's managed storage and the file's stored image paths are ignored, so machine-specific paths never carry over.

A `.pastyle.zip` package can additionally carry a full custom notification template and/or frame template: a complete, plugin-owned XAML layout that applies independently of the active theme.
When exporting to a package, the plugin asks separately whether to include the current notification template and the current frame template as an editable starting point, so you can include either, both, or neither.
When importing a package that carries templates, the plugin asks separately which available parts to apply — the appearance style, the notification template, and the frame template — so a single file can update just the parts you want.
An installed custom template applies to the scope the import targeted (global, platform, or game), and the **Remove custom notification template** and **Remove custom frame template** buttons remove the template for the currently-selected scope, reverting that surface to the active theme's template (if any) or the bundled default.
Authoring a custom template is covered on the [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides#custom-template-plugin-owned) page.

### Appearance presets

A **Presets** row sits below the **Export** and **Import** buttons, with a preset dropdown and **Apply**, **Save preset**, and delete buttons, so you can keep several named looks and switch between them without juggling files.

A preset captures only the sub-tab you are viewing when you save — the notification surface or the screenshot frame — never both surfaces at once.
It holds that surface's style settings; a notification-surface preset also carries the background image, badge images, and header texts.
If the currently-selected scope has a custom template installed for that surface, the preset includes the template too.

The dropdown lists only presets saved for the surface you are viewing, so switching sub-tabs swaps the list.
**Save preset** prompts for a name (up to 64 characters, up to 50 presets per surface); saving under an existing name asks before overwriting it.
The delete button removes the selected preset.

**Apply** targets the currently-selected scope — the global default, a platform's customized copy, or, in a game's own Notifications tab, that game — and replaces only the current surface's appearance.
Applying a preset that carries no custom template removes any custom template installed for that surface and scope, so the applied look always matches what was saved.
The theme-styling toggles are never affected by presets.

Preset files are standard `.pastyle.zip` packages stored in the plugin's user data folder under `notification_style_presets\toast` and `notification_style_presets\frame`, so you can copy one to share it, and anyone can apply a shared file through the regular **Import** button.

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
- If your custom badges, background, header text, or line order do not appear, the active theme is likely providing its own toast or frame template. Turn off **Allow the theme to style this surface** for that surface, or the theme must adopt the plugin's bindings.
- An installed custom template controls its surface's layout the same way a theme template does, so appearance toggles apply only to the extent the template binds them. Use **Remove custom notification template** or **Remove custom frame template** to revert a surface to the theme template or bundled default.
- Unlock recordings do nothing until you point the plugin at an `ffmpeg.exe` and pass the Test.
