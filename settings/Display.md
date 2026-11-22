The Display tab controls how the plugin renders everywhere: alignment and formatting, rarity badges and glows, which Overview panels show, colors and fonts, and what locked or hidden achievements reveal; read it when the defaults do not suit you.
It has four pages: General, Colors, Spoilers, and Theme Migration.
Per-grid options such as columns, row height, sort order, and cover images are set from each grid's right-click **Display Settings...** menu; see [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window) and [View Achievements Window](https://github.com/justin-delano/PlayniteAchievements/wiki/View-Achievements-Window).

## General page

The **General** section controls where the plugin appears in Playnite's desktop window; both take effect after Playnite restarts.

- **Show Top Panel Button**: adds the top panel button that opens the Overview in a separate window (on).
- **Show Sidebar Button**: adds the sidebar button that shows the Overview (on).

The **Alignment** section sets the defaults grids start from.

- **Column Header Alignment**: Left, Center, or Right (Center).
- **Cell Alignment**: Left, Center, or Right (Left).
- **Cell Vertical Alignment**: Top, Center, or Bottom (Center).

The **Formatting** section covers dates, playtime, progress bars, and categories.

- **Unlock date format**: **Date and time**, **Date only**, or **Relative**, which shows Today, Yesterday, or how many days, weeks, months or years ago; sorting always uses the underlying date (Date and time).
- **Playtime format**: Hours and minutes, or Hours only (Hours and minutes).
- **Color Completed Progress Bars**: fills the progress bars of fully completed games with the completed game badge colors from the Colors page (on).
- **Category column**: which part of a nested category the grids' Category column shows: **Subcategory** (the deepest level), **Top level**, or **Full path**; hovering a cell shows the full path (Subcategory).
- **Category completion badge**: which category rows show the completed badge in category mode: **All**, **First** (only the first category in your configured order), or **None** (All). See [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).
- **Image scaling in columns**: how achievement icons, category art and game art size in resizable grid columns, the Overview game list and the Manage Achievements editor: **Stretch to fill** grows art to fill the cell, and **Up to own size** stops at the image's own pixel size; both shrink art to fit a narrower column (Stretch to fill).
- **Game art corner rounding**: rounds the corners of game covers, game icons and category art across the plugin (off).
  - **Corner radius (px)**: how rounded game art is; each image caps it at half its shorter side, so a large value makes small art round (6).
- **Achievement icon corner rounding**: rounds the corners of achievement icons in the grids, lists, Manage Achievements, Showcase, Legacy theme controls and notifications; the completed-game badge keeps its own shape (off).
  - **Corner radius (px)**: how rounded achievement icons are, capped the same way (6).
- **Layout corner rounding**: rounds the corners of text boxes, dropdowns, buttons, cards and menus across the plugin; off draws them square (on).
  - **Corner radius (px)**: the one radius every rounded layout surface uses; notifications and Workshop previews keep their own corners (4).

Each **Corner radius (px)** row is indented under its checkbox and shows while that checkbox is on.

The **Rarity** section styles rarity badges and glows, including the score card badges.

- **Use Uniform Rarity Badges**: one badge shape across all tiers (off).
- **Use Trophies for Rarity**: trophy icons in place of rarity badges (off).
- **Round Rarity Percentages**: whole percentages, with values above 0% and under 1% shown as `<1%` (off).
- **Progress bar details per game**: how many of the [Achievement styles](https://github.com/justin-delano/PlayniteAchievements/wiki/General#general-page) a progress bar shows side by side, taking the first ones the game has data for and leaving out any that do not fit the column (1).
- **Soft Glow Tiers**: a multi-select of the tiers that get the soft halo around the icon; Completed covers the glow on completed game and category art (Uncommon, Rare, Ultra Rare, Completed).
- **Rotating Ray Tiers**: a multi-select of the tiers that get a slowly turning sunburst behind the icon; the two selections are independent, so a tier can have either effect, both, or neither (None).
- **Hardcore Border on RetroAchievements Unlocks**: gives Hardcore RetroAchievements unlocks a metallic border instead of a glow (on).
- **Animate Rarity Glows**: fades glows in and out and turns the rays, with **Minimum Glow**, **Maximum Glow**, and **Speed** setting the pulse range and rate (on).

The **Achievements Overview** section chooses which parts of the Overview window show; the mini showcase's widgets and layout are edited from its right-click menu in the window itself (see [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window)).

- **Score Cards**: two checkboxes, each labeled with the type of one Overview header score card, that show or hide that card; each card's type and appearance are set from its right-click menu (see [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window#score-cards)) (both on).
- **Show Mini Showcase**: the row of widgets below the Overview's grids that follow its filters and selected game (on).

The **Advanced** expander holds two items.

- **Use Separate Locked Icons When Available**: downloads platform-supplied locked icons where they differ from the unlocked icon; otherwise the unlocked icon is shown in grayscale (off).
- **Reset Display Settings**: reverts Display tab options, grid visibility, column layouts, row sizing, and Overview layout, including the mini showcase's widgets and height, to defaults, including the Spoilers page and its cover images.

## Colors page

The **Presets** section has one card with two rows.

- **Palettes**: the built-in rarity palettes, with **Apply** to load the selection and **Reset All** to return the rarity colors to their defaults.
- **Presets**: the color sets in your library, your own and from the Workshop, each holding the badge colors, platform colors, and advanced theme resources. The dropdown reloads each time it opens, so a Workshop install or a file imported elsewhere appears without reopening settings. Picking one replaces all three with its colors, **Save preset** asks for a name of up to 64 characters and confirms before overwriting a set of that name, and **Delete** removes the selection after confirmation. **Export** offers **To file...**, which saves the current colors as a `.pacolors` file, and **Share to Workshop**; **Import** offers **From file...**, which adds a `.pacolors` file to the list under its file name without applying it, and **From Workshop...**, which opens the Workshop's color sets (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).

Bundles, which carry colors together with sounds, a notification, and a frame, are exported, imported, and shared on the Workshop tab's Bundles page (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)).

- **Badge colors**: a **Select** and **Reset** per rarity tier, per trophy grade, and for the **Completed game badge**, whose gradient start `#9C27B0` and gradient end `#2196F3` also color the completion glow and completed progress bars. Score cards set to **Use Custom Rarity Colors** take their badge, tier text and bar from their rank's tier color, and Master ranks from the completed game badge; other score cards keep the shipped colors.
- **Platform colors**: a **Select** and **Reset** per platform, used for icons, charts, points score cards, and other platform visuals, plus **Reset All**.
- **Advanced theme resources** (in the **Advanced** expander): each entry can **Follow Playnite**, be **Custom**, or be **Transparent**; the list includes the text font picker, which lists weight variants and previews each entry in its own face, and three editable text size entries.
  **Input background** fills input fields and follows the theme's text box background.
  **Panel background** fills cards, including the settings sections, which **Border** outlines; it follows the theme's panel or card background, and is transparent when the theme has neither.
  **Window background** fills the plugin's own windows and their title bars; while it is transparent, those windows use **Popup background** instead.

## Spoilers page

This page, headed **Achievement Visibility**, chooses which details a locked or hidden achievement gives away, with a live preview above the settings.
The **Reveal when** table has a **Hidden** and a **Locked** column and one row each for **Icon**, **Name**, **Description**, **Trophy**, **Points**, and **Rarity**; a ticked box reveals that detail.
A hidden achievement reads the Hidden column and a merely locked one reads the Locked column.
By default Hidden Icon, Name, and Description are off, Hidden Trophy, Points, and Rarity are on, and every Locked box is on.
A masked rarity shows a gray unknown-rarity badge (a trophy shape while **Use Trophies for Rarity** is on) and "?" for the percentage, drops rarity-based name and percent coloring, and its tooltip offers a click to reveal.
Clicking an achievement's row reveals every masked field on that row for the rest of the session.

- **Show (Hidden Achievement) Suffix**: appends a hidden marker to the title while the title itself stays masked (on).
- **Show Friend Spoilers**: reveals friend achievement details you have not earned yourself (off; shown only while friends features are on).
- **Cover Images**: your own **Locked** and **Hidden** images that cover a masked icon; drag an image file or link onto a row, use **Browse**, or use **Paste** (or Ctrl+V) for a copied image file, link or screenshot, and **Clear** restores the built-in image. They are kept outside the icon cache, so clearing it leaves them in place, while **Reset Display Settings** clears them.

## Theme Migration page

This is the same migration page as on the Themes tab; see [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration).
