The Display tab controls how the plugin renders everywhere: alignment and formatting, rarity badges and glows, Overview chart visibility, colors and fonts, and what locked or hidden achievements reveal; read it when the defaults do not suit you.
It has four pages: General, Colors, Spoilers, and Theme Migration.
Per-grid options such as columns, row height, sort order, and cover images are set from each grid's right-click **Display Settings...** menu; see [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window) and [View Achievements Window](https://github.com/justin-delano/PlayniteAchievements/wiki/View-Achievements-Window).

## General page

The **General** section has one setting.

- **Show Top Menu Bar Button**: adds the desktop top-panel button that opens the Overview (on).

The **Alignment** section sets the defaults grids start from.

- **Column Header Alignment**: Left, Center, or Right (Center).
- **Cell Alignment**: Left, Center, or Right (Left).
- **Cell Vertical Alignment**: Top, Center, or Bottom (Center).

The **Formatting** section covers dates, playtime, and progress bars.

- **Unlock date format**: **Date and time**, **Date only**, or **Relative**, which shows Today, Yesterday, This Week, This Month, This Year, or a year count; sorting always uses the underlying date (Date and time).
- **Playtime format**: Hours and minutes, or Hours only (Hours and minutes).
- **Color Completed Progress Bars**: fills the progress bars of fully completed games with the completed game badge colors from the Colors page (on).
- **Highlight Missable Achievements**: draws the status lock of locked missable and unobtainable achievements in red (on).
- **Category completion badge**: which category rows show the completed badge in category mode: **All**, **First** (only the first category in your configured order), or **None** (All). See [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).

The **Rarity** section styles rarity badges and glows, including the score card badges.

- **Use Uniform Rarity Badges**: one badge shape across all tiers (off).
- **Use Trophies for Rarity**: trophy icons in place of rarity badges (off).
- **Round Rarity Percentages**: whole percentages, with values under 1% shown as `<1%` (off).
- **Progress bar badges**: **Trophy when available** uses a game's trophies where it has them and its rarity spread elsewhere; **Rarity** always shows the rarity spread (Trophy when available).
- **Soft Glow Tiers**: a multi-select of the tiers that get the soft halo around the icon; Completed covers the glow on completed game and category art (Uncommon, Rare, Ultra Rare, Completed).
- **Rotating Ray Tiers**: a multi-select of the tiers that get a slowly turning sunburst behind the icon; the two selections are independent, so a tier can have either effect, both, or neither (None).
- **Hardcore Border on RetroAchievements Unlocks**: gives Hardcore RetroAchievements unlocks a metallic border instead of a glow (on).
- **Animate Rarity Glows**: fades glows in and out and turns the rays, with **Minimum Glow**, **Maximum Glow**, and **Speed** setting the pulse range and rate (on).

The **Overview Charts** section toggles the Overview's charts; see [Overview Window](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview-Window) for how they behave.

- **Show Collection Score Card**: the Collection score card (on).
- **Collection Badge Position**: puts the Collection card's tier badge on the **Left** or **Right**, where Right mirrors the card so the label, tier and caption right-align beside the badge and the points sit on the far left (Left; disabled while the card is hidden).
- **Show Prestige Score Card**: the Prestige score card (on).
- **Prestige Badge Position**: the same choice for the Prestige card (Left; disabled while the card is hidden).
- **Show Completions Pie Chart**, **Show Platform Pie Chart**, **Show Rarity Pie Chart**, and **Show Trophy Pie Chart** (all on).
- **Show Bar Charts**: the Achievements Over Time chart (on).
- **Pie Center**: **Percentage** shows the unlocked percentage inside the ring, **Empty** leaves the ring open, and **Filled** draws a full pie (Percentage).
- **Show Pie Icons**: the icons around each pie slice (on).
- **Show Pie Legend**: a legend of up to eight entries beside each pie (off).
- **Legend Position**: puts the legend on the **Left** or **Right** of the pie (Right).
- **Show locked slice**: includes locked achievements as a slice (on).
- **Small Slice Handling**: **Exact**, **Hide** (drops slices under 5%), or **Round** (rounds them up to 5%); the center percentage always uses exact counts (Round).

The **Advanced** expander holds two items.

- **Use Separate Locked Icons When Available**: downloads platform-supplied locked icons where they differ from the unlocked icon; otherwise the unlocked icon is shown in grayscale (off).
- **Reset Display Settings**: reverts Display tab options, grid visibility, column layouts, row sizing, and Overview layout to defaults, including the Spoilers page and its cover images.

## Colors page

The **Presets** section has one card with two rows.

- **Palettes**: the built-in rarity palettes, with **Apply** to load the selection and **Reset All** to return the rarity colors to their defaults.
- **Presets**: the color sets in your library, your own and from the Workshop, each holding the badge colors, platform colors, and advanced theme resources. The dropdown reloads each time it opens, so a Workshop install or a file imported elsewhere appears without reopening settings. Picking one replaces all three with its colors, **Save preset** asks for a name of up to 64 characters and confirms before overwriting a set of that name, and **Delete** removes the selection after confirmation. **Export** offers **To file...**, which saves the current colors as a `.pacolors` file, and **Share to Workshop**; **Import** offers **From file...**, which adds a `.pacolors` file to the list under its file name without applying it, and **From Workshop...**, which opens the Workshop's color sets (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).

Bundles, which carry colors together with sounds, a notification, and a frame, are exported, imported, and shared on the Workshop tab's Bundles page (see [Workshop Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop-Settings)).

- **Badge colors**: a **Select** and **Reset** per rarity tier, per trophy grade, and for the **Completed game badge**, whose gradient start `#9C27B0` and gradient end `#2196F3` also color the completion glow and completed progress bars. Score cards take their badge, tier text and bar from their rank's tier color, and Master ranks from the completed game badge.
- **Platform colors**: a **Select** and **Reset** per platform, used for icons, charts, and other platform visuals, plus **Reset All**.
- **Advanced theme resources** (in the **Advanced** expander): each entry can **Follow Playnite**, be **Custom**, or be **Transparent**; the list includes the text font picker, which lists weight variants and previews each entry in its own face, and three editable text size entries.

## Spoilers page

This page, headed **Achievement Visibility**, chooses which details a locked or hidden achievement gives away, with a live preview above the settings.
The **Reveal when** table has a **Hidden** and a **Locked** column and one row each for **Icon**, **Name**, **Description**, **Trophy**, and **Points**; a ticked box reveals that detail.
A hidden achievement reads the Hidden column and a merely locked one reads the Locked column.
By default Hidden Icon, Name, and Description are off, Hidden Trophy and Points are on, and every Locked box is on.
Clicking an achievement's row reveals every masked field on that row for the rest of the session.

- **Show (Hidden Achievement) Suffix**: appends a hidden marker to the title while the title itself stays masked (on).
- **Show Friend Spoilers**: reveals friend achievement details you have not earned yourself (off; shown only while friends features are on).
- **Cover Images**: your own **Locked** and **Hidden** images that cover a masked icon; drag an image file or link onto a row or use **Browse**, and **Clear** restores the built-in image. They are kept outside the icon cache, so clearing it leaves them in place, while **Reset Display Settings** clears them.

## Theme Migration page

This is the same migration page as on the Themes tab; see [Theme Migration](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration).
