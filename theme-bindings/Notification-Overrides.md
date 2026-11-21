This page is for theme authors who want to replace the unlock notification card, its animations, its position and duration, the framed screenshot, or the unlock sounds; the user-facing settings are on [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications).

## Keys and files

| Key | Type | Purpose |
| --- | --- | --- |
| `PlayAch.Template.AchievementToast` | `DataTemplate` | The notification card body. |
| `PlayAch.Template.ScreenshotFrame` | `DataTemplate` | The frame composited onto framed unlock screenshots. |
| `PlayAch.Storyboard.ToastSlideIn` | `Storyboard` | Slide-in animation. |
| `PlayAch.Storyboard.ToastSlideOut` | `Storyboard` | Slide-out animation. |
| `PlayAch.Storyboard.ToastCountdown` | `Storyboard` | Countdown bar animation. |
| `PlayAch.Toast.Position` | `string` | Screen position override. |
| `PlayAch.Toast.DurationSeconds` | `string` or number | Display time override. |

Define the keys in a `ResourceDictionary`, either merged into the theme's own resources or saved as `PlayniteAchievements\AchievementToast.xaml` (toast, storyboards, position, duration) and `PlayniteAchievements\ScreenshotFrame.xaml` (frame) in the theme folder.
Merging from a theme file Playnite loads (for example `Views/Main.xaml`) gives the template the theme's full resource context; use `{ThemeFile ...}` for the `Source`, because theme XAML has no base URI:

```xml
<ResourceDictionary.MergedDictionaries>
    <ResourceDictionary Source="{ThemeFile 'PlayniteAchievements/AchievementToast.xaml'}"/>
</ResourceDictionary.MergedDictionaries>
```

## Lookup order

Each key is resolved most specific first: a loaded theme resource, then the theme file above, then the user's installed custom template, then the bundled default.
Turning off *Use my theme's template when available* on the Notifications settings page skips the first two steps for that surface.
Storyboards, position, and duration are read only from loaded theme resources or `AchievementToast.xaml`, never from a custom template or from `ScreenshotFrame.xaml`.

## Template contract

A template is a `DataTemplate` whose `DataContext` is an `AchievementToastViewModel`.
The override file may merge the plugin's `NotificationResources.xaml` for the `PlayAch.Brush.*` brushes, converters, badges, `PlayAch.Effect.ContentShadow`, and the shared text-line templates:

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:controls="clr-namespace:PlayniteAchievements.Views.Controls;assembly=PlayniteAchievements"
                    xmlns:vm="clr-namespace:PlayniteAchievements.ViewModels;assembly=PlayniteAchievements">
    <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary Source="pack://application:,,,/PlayniteAchievements;component/Resources/NotificationResources.xaml"/>
    </ResourceDictionary.MergedDictionaries>

    <DataTemplate x:Key="PlayAch.Template.AchievementToast" DataType="{x:Type vm:AchievementToastViewModel}">
        <controls:ToastCard>
            <TextBlock Text="{Binding TitleText}" Foreground="{Binding TitleBrush}" Margin="12"/>
        </controls:ToastCard>
    </DataTemplate>
</ResourceDictionary>
```

The `AchievementToast` theme element renders whatever template this lookup resolves.
The bundled templates honor every appearance setting; a theme template honors only the properties it binds.

## The card

`controls:ToastCard` is the notification card around a template's content: the rays around the card, its glow or shadow, its surface, and the user's background image or blurred background.
Its size, glow, rays and background follow the notification appearance settings, so a template that wraps its content in it writes only the content.
A notification built on `ToastCard` stays smooth while a running game keeps the GPU busy; a template with its own root element is shown as one piece and can stutter there while it rests on screen.

| Property | Default | Meaning |
| --- | --- | --- |
| `Background` | `PlayAch.Brush.PopupSurface` | The card's surface where no background image or blur covers it. |
| `BorderBrush`, `BorderThickness` | `PlayAch.Brush.PopupBorder`, `1` | The surface's border. |
| `CornerRadius` | `8` | The corners of the surface, the background and the content clip. |
| `Width`, `Height`, `Margin` | from the appearance settings | The card's size and the room around it for the glow and rays. |

The card stays smooth only while the lowest thing it draws is fully opaque: an opaque `Background`, or a background image without transparent pixels.
When a notification is not shown that way, the extension log has a line starting `[Toast] Hold layers: not split` with the reason.

Content that animates directly over the background, such as a pulsing halo behind an icon, can be marked `helpers:ToastLayer.Role="Underlay"` (`xmlns:helpers="clr-namespace:PlayniteAchievements.Views.Helpers;assembly=PlayniteAchievements"`), provided nothing else of the content is drawn under it; its redraws then leave the rest of the content alone.

Identity and text:

| Property | Type | Meaning |
| --- | --- | --- |
| `HeaderText`, `TitleText`, `Description`, `GameName`, `Category` | `string` | Card texts; `HeaderText` resolves the toast surface's header, and `Category` is the category's own name without its parent path, blank for Default. |
| `FriendDisplayName`, `IsFriendUnlock` | `string`, `bool` | The friend for a friend unlock. |
| `ProviderKey`, `ProviderName`, `ProviderColorHex` | `string` | The unlocking provider; drive per-provider `DataTrigger`s from `ProviderKey`. |
| `ProviderIconKey`, `ProviderIcon` | `string`, `ImageSource` | Provider icon geometry key, and a ready-to-bind tinted image. |
| `UnlockDateText`, `UnlockTimeText`, `UnlockDateTimeText`, `HasUnlockTime` | `string`, `bool` | Local unlock time texts. |
| `UnlockedCount`, `TotalCount` | `int` | The game's progress after this unlock. |
| `Points`, `ScaledPoints` | `int?` | Provider points; `null` when none. |
| `TrophyType`, `HasTrophy` | `string`, `bool` | `Platinum`, `Gold`, `Silver`, `Bronze`, or empty. |
| `Rarity`, `PercentText`, `IsHardcore` | `RarityTier`, `string`, `bool` | Rarity tier, percent text, and RetroAchievements hardcore flag. |
| `IsPreview`, `IsTestFire` | `bool` | Settings-page preview and manual test fire. |

Images:

| Property | Type | Meaning |
| --- | --- | --- |
| `IconImage` | `ImageSource` | The achievement icon with locked, hidden, and grayscale decisions applied. |
| `IconPath` | `string` | The same artwork as a path or pack URI. |
| `GameIconPath`, `GameCoverPath` | `string` | Absolute paths to the Playnite game's icon and cover, or `null`. |
| `BadgeImage` | `ImageSource` | Drawn rarity, trophy, or completed badge; a capstone that is a platinum trophy draws the platinum. |
| `FriendAvatar`, `HasFriendAvatar` | `string`, `bool` | Friend avatar path. |
| `ToastBadgeSource`, `ToastBackgroundRenderSource`, `ToastBackgroundImagePath`, `HasToastBackground` | `object`, `object`, `string`, `bool` | Toast badge and user background image sources. |

To follow the user's achievement icon corner rounding, set `helpers:RoundedClip.Radius="{DynamicResource PlayAch.Radius.AchievementIcon}"` on the icon `Image`, and `CornerRadius="{DynamicResource PlayAch.CornerRadius.AchievementIcon}"` on a border drawn around it; both are 0 while the setting is off.

Toast styling (each `Show*` flag follows the toast appearance settings):

| Property | Type | Meaning |
| --- | --- | --- |
| `ToastUseThemeStyling` | `bool` | The toast's *Use my theme's template when available* setting. |
| `ShowHeader`, `ShowName`, `ShowDescription`, `ShowCategory`, `ShowGameName`, `ShowGameCategorySeparator`, `ShowUnlockTime`, `ShowHeaderDateSeparator`, `ShowFriendAvatar` | `bool` | Text visibility. |
| `ShowIcon`, `ShowIconColumn`, `ShowBadge`, `ShowInlineBadge`, `ShowInlineGameBadge`, `ShowRightBadge`, `ShowPercent`, `ShowRightPercent`, `ShowProviderIcon`, `HasIconFooter` | `bool` | Icon, badge, percent, and provider icon placement. |
| `ShowAccentStrip`, `ShowCountdownBar`, `CountdownBarBrush` | `bool`, `Brush` | Left accent spine and countdown bar. |
| `ShowShineBorder`, `IconBorderBrush`, `RarityGlowEffect`, `AnimateRarityGlows`, `HasSoftGlowTier`, `ShowRayBurst`, `ShowCardRayBurst` | `bool`, `Brush`, `Effect` | Rarity glow visuals. |
| `HasBorderGlow`, `BorderGlowEffect`, `ToastGlowMargin` | `bool`, `Effect`, `Thickness` | Card border glow and the margin reserved for it. |
| `TitleBrush`, `AccentBrush`, `RarityBrush` | `Brush` | Rarity-colored brushes; for a capstone, `TitleBrush` and `AccentBrush` are the completed gradient. |
| `ToastCardWidth`, `ToastCardHeight`, `ToastContentPadding` | `double`, `Thickness` | Card geometry. |
| `ToastFontFamily`, `ToastHeaderFontSize`, `ToastTitleFontSize`, `ToastRarityFontSize` | `FontFamily`, `double` | Fonts. |
| `ToastIconSize`, `ToastBadgeSize`, `ToastRightBadgeSize`, `ToastProviderIconSize` | `double` | Render sizes. |
| `ToastContentShadow`, `ToastContentShadowInner`, `ToastImageShadow`, `RarityEdgeEffect` | `Effect` | Shadow and edge effects. |

Frame styling (each follows the frame appearance settings):

| Property | Type | Meaning |
| --- | --- | --- |
| `FrameUseThemeStyling` | `bool` | The frame's *Use my theme's template when available* setting. |
| `FrameShowHeader`, `FrameShowName`, `FrameShowDescription`, `FrameShowCategory`, `FrameShowGameName`, `FrameShowGameCategorySeparator`, `FrameShowUnlockTime`, `FrameShowHeaderDateSeparator` | `bool` | Text visibility. |
| `FrameShowIcon`, `FrameShowIconColumn`, `FrameShowBadge`, `FrameShowInlineBadge`, `FrameShowInlineGameBadge`, `FrameShowRightBadge`, `FrameShowPercent`, `FrameShowRightPercent`, `FrameShowProviderIcon`, `FrameHasIconFooter` | `bool` | Icon, badge, percent, and provider icon placement. |
| `FrameShowShineBorder`, `FrameShowRayBurst`, `FrameRarityGlowEffect`, `FrameRarityEdgeEffect`, `FrameTitleBrush` | `bool`, `Effect`, `Brush` | Rarity visuals. |
| `FrameShowRadialVignette`, `FrameShowBottomWash`, `FrameRadialVignetteBrush`, `FrameBottomWashBrush` | `bool`, `Brush` | Vignette layers built from the frame's vignette strength setting; `FrameShowBottomWash` is true only for the Full and Bottom vignettes. |
| `FrameBackgroundImage`, `FrameShowBackgroundImage` | `ImageSource`, `bool` | The frame's background image, synchronously decoded and `null` unless the vignette is Background image and the file exists; the default template draws it first with `Stretch="Fill"`. |
| `FrameBadgeImage`, `FrameCompletedBadgeImage` | `ImageSource` | Synchronously decoded badge images. |
| `FrameFontFamily`, `FrameHeaderFontSize`, `FrameTitleFontSize`, `FrameRarityFontSize` | `FontFamily`, `double` | Fonts. |
| `FrameIconSize`, `FrameBadgeSize`, `FrameRightBadgeSize`, `FrameProviderIconSize` | `double` | Render sizes. |
| `FrameContentShadow`, `FrameContentShadowInner`, `FrameImageShadow` | `Effect` | Shadow effects. |

Completion:

| Property | Type | Meaning |
| --- | --- | --- |
| `IsCapstone` | `bool` | This unlock is a capstone achievement. |
| `IsCompletionAchievement` | `bool` | This unlock brought the game to 100%. |
| `IsGameCompleted` | `bool` | This is the standalone game-completion notification; real unlocks report `false`. |
| `UsesCompletionColors` | `bool` | The card is using the completion palette. |
| `CompletedBrush`, `CompletedTitleBrush`, `FrameCompletedTitleBrush` | `Brush` | The completed gradient, Completed Start to Completed End. |
| `CompletedGlowEffect`, `FrameCompletedGlowEffect`, `CompletedGlowStartEffect`, `FrameCompletedGlowStartEffect`, `CompletedEdgeEffect`, `FrameCompletedEdgeEffect` | `Effect` | Completion glow and edge effects. |
| `CompletedBadgeImage`, `ToastCompletedBadgeSource`, `FrameCompletedBadgeImage` | `ImageSource`, `object`, `ImageSource` | Completed-game badge art. |
| `CompletionHeaderText`, `FriendCompletionHeaderText`, `CompletionTitleText` | `string` | Completion header texts and the completion title, with the game name filled in, for the toast surface. |

Set base values with `Style` setters and completion overrides in a `DataTrigger` on `IsGameCompleted`, because a local attribute value outranks every trigger.

Progress notifications:

| Property | Type | Meaning |
| --- | --- | --- |
| `IsProgressUpdate` | `bool` | This is an incremental-progress notification for a still-locked achievement. |
| `ProgressNum`, `ProgressDenom`, `PreviousProgressNum`, `HasProgress` | `int?`, `bool` | Progress values; `null` on other kinds. |
| `ProgressFraction`, `PreviousProgressFraction` | `double` | Filled shares, 0 to 1. |
| `ProgressText`, `ProgressPercentText`, `ProgressHeaderText` | `string` | Formatted progress and the progress header. |

Text lines:

| Property | Type | Meaning |
| --- | --- | --- |
| `ToastLines`, `FrameLines` | `IReadOnlyList<ToastLineDescriptor>` | The user's ordered text lines per surface. |
| `HeaderLine`, `TitleLine`, `DescriptionLine`, `GameCategoryLine`, `ProgressLine` | descriptor | Named toast lines. |
| `FrameHeaderLine`, `FrameTitleLine`, `FrameDescriptionLine`, `FrameGameCategoryLine` | descriptor | Named frame lines; the frame has no progress line. |
| `ToastRarityText`, `FrameRarityText` | `ToastRarityTextLine` | Font values for the rarity percent text. |

Every `ToastLineDescriptor` exposes `Parent`, `RowIndex`, `FontSize`, `FontFamily`, `FontWeight`, `FontStyle`, `TextDecorations`, `TextShadow`, `LeftIndent`, `VerticalPadding`, `LeftIndentMargin`, `LineVisibility`, `IsBottomLine`, and `DescenderSlack`.
The header line adds `ShowHeader`, `ShowUnlockTime`, `ShowDateSeparator`, `ShowFriendAvatar`, `HeaderText`, `CompletionHeaderText`, and `FriendCompletionHeaderText`, resolved for its own surface.
The title line adds `ShowName`, `TitleBrush`, `CompletedTitleBrush`, `CompletionTitleText`, `ShowInlineBadge`, `InlineBadgeSource`, and `InlineBadgeSize`.
The description line adds `ShowDescription`, `MaxLines`, `LineBoxHeight`, and `MaxTextHeight`.
The game/category line adds `ShowGameName`, `ShowCategory`, `ShowSeparator`, `GameCategoryText`, `HasGameCategoryContent`, `ShowInlineBadge`, `InlineBadgeSource`, and `InlineBadgeSize`.
The progress line adds `ShowProgress`, `ProgressText`, `ProgressFraction`, `PreviousProgressFraction`, `BarBrush`, `TrackBrush`, `BarHeight`, and `BarCornerRadius`.
Bind `Grid.Row="{Binding TitleLine.RowIndex}"` on one block per line to honor the user's line order, or render `ToastLines` in an `ItemsControl`.

## Animations

The plugin clones the whole slide storyboard and aims every child without a `Storyboard.TargetName` at the slide host.
A child that animates `TranslateTransform.Y`, or has no `Storyboard.TargetProperty` at all, is treated as the slide: its property path is rewritten to the host's translate transform and its `From` and `To` are supplied at runtime from the card's laid-out height and the configured corner.
Other untargeted children, such as an `Opacity` animation, run as authored.
The storyboard's duration is the longest child duration and must be finite and non-zero; otherwise the built-in slide is used.
When the user sets any of the notification style's **Entrance**, **Exit**, **Easing**, or **Speed** options away from its default, for the global, platform, or game style that applies, the plugin plays that motion and ignores `PlayAch.Storyboard.ToastSlideIn` and `PlayAch.Storyboard.ToastSlideOut`; with all four at their defaults the theme storyboards apply.

```xml
<Storyboard x:Key="PlayAch.Storyboard.ToastSlideIn">
    <DoubleAnimation Duration="0:0:0.24" FillBehavior="HoldEnd">
        <DoubleAnimation.EasingFunction>
            <BackEase EasingMode="EaseOut" Amplitude="0.35"/>
        </DoubleAnimation.EasingFunction>
    </DoubleAnimation>
    <DoubleAnimation Storyboard.TargetProperty="Opacity" From="0" To="1" Duration="0:0:0.24"/>
</Storyboard>

<Storyboard x:Key="PlayAch.Storyboard.ToastCountdown">
    <DoubleAnimation From="1" To="0" FillBehavior="HoldEnd"/>
</Storyboard>
```

For the countdown, the storyboard's first `DoubleAnimation` is cloned, its `Duration` is set to the toast's display time, and it is applied as `ScaleX` of a fresh `ScaleTransform` on every element named `PART_ToastCountdown` in the template.
Name the countdown bar `PART_ToastCountdown` and give it `RenderTransformOrigin="0,0.5"` (or another origin) for the depletion to read correctly.

## Position and duration

```xml
<sys:String x:Key="PlayAch.Toast.Position">TopRight</sys:String>
<sys:String x:Key="PlayAch.Toast.DurationSeconds">8</sys:String>
```

`PlayAch.Toast.Position` accepts `BottomRight`, `BottomLeft`, `BottomCenter`, `TopRight`, or `TopLeft`, case-insensitively; an invalid value falls back to the plugin setting.
When the notification style that applies (global, platform, or game) sets its own **Position**, that position wins over `PlayAch.Toast.Position`.
The position also sets the slide direction: top positions slide down, bottom positions slide up.
At `BottomCenter`, stacked notifications are each centered horizontally.
`PlayAch.Toast.DurationSeconds` accepts a `double`, an `int`, or an invariant-culture numeric string, with a minimum of 2 seconds.
Both keys are resolved per theme, so a desktop theme and a fullscreen theme can each set their own.

## Screenshot frame

The frame is laid out on a canvas that is always 1080 DIPs tall, with the width following the screenshot's aspect ratio, and then rendered at the screenshot's pixel size, so fixed margins and font sizes occupy the same fraction of the image at every resolution.
Root the template in a `Grid` with no fixed size; the bundled frame places its content along the bottom edge.
Images must load synchronously: bind `Image.Source` to `IconImage`, `FrameBadgeImage`, `FrameCompletedBadgeImage`, `GameCoverPath`, or `{ThemeFile ...}` assets, and do not use `helpers:AsyncImage.Uri` or remote URLs.
The frame draws over game footage rather than Playnite's UI, so check contrast against arbitrary backgrounds.

## Theme-supplied sounds

A theme can ship unlock sounds without any XAML by placing audio files in `PlayniteAchievements\Sounds` under the theme root; `audio\Achievements` is also read for tiers the first folder lacks.

| Basename | Plays for |
| --- | --- |
| `common` | Common unlocks |
| `uncommon` | Uncommon unlocks |
| `rare` | Rare unlocks |
| `ultrarare` | Ultra Rare unlocks |
| `hidden` | Hidden achievements, when the user enabled the hidden sound |
| `capstone` | Capstone achievements and game completion |

Basenames are the bare lowercase words above.
Extensions are probed in the order `.wav`, `.mp3`, `.flac`; `.ogg` is skipped with a line in the plugin log.
A tier the theme does not ship falls back to the plugin's bundled default, a file the user picked for a tier in the Notifications settings always wins over the theme's, and the *Use unlock sounds provided by the active theme* checkbox removes the theme step entirely.
The lookup uses the theme active for the current mode (Desktop or Fullscreen).

## Custom templates

A custom template is a plugin-owned template file that applies regardless of the active theme.
It is authored exactly like a theme override file: a `ResourceDictionary` that defines `PlayAch.Template.AchievementToast` or `PlayAch.Template.ScreenshotFrame`, optionally merging `NotificationResources.xaml` by pack URI.
Because it is loaded as loose XAML, every `clr-namespace` reference must be assembly-qualified, for example `xmlns:vm="clr-namespace:PlayniteAchievements.ViewModels;assembly=PlayniteAchievements"`.
Custom templates live under `<PluginUserData>\custom_templates\` in `global\`, `providers\<ProviderKey>\`, and `games\<GameId>\`, each holding an `AchievementToast.xaml` and/or `ScreenshotFrame.xaml`, and resolve most specific first.
They are installed by applying a preset that came from a style package (`.panotif` or `.paframe`) or a `.pabundle` bundle carrying one; the preset, reset, and default-template export flow is described on [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications).
