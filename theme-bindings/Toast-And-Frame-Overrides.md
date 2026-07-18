Themes can replace the Playnite Achievements unlock toast body by defining a template with this key in a `ResourceDictionary` that the theme **merges into its own resources**.
Because Playnite loads the theme's resources natively, `{ThemeFile}` and `{DynamicResource}` inside the template resolve with full theme context (theme root, active mode).

Keep the override in its own file — by convention `PlayniteAchievements/AchievementToast.xaml` inside the theme — and merge it from one of the theme files Playnite registers into `Application.Current.Resources` (that is where the plugin resolves the template).
Those are the files whose paths mirror the Default theme's structure — `Constants.xaml`, `Media.xaml`, and the `Views/*.xaml` dictionaries such as `Views/Main.xaml`.
Add the merge to any of them:

```xml
<ResourceDictionary.MergedDictionaries>
    <ResourceDictionary Source="{ThemeFile 'PlayniteAchievements/AchievementToast.xaml'}"/>
</ResourceDictionary.MergedDictionaries>
```

Use the `{ThemeFile ...}` markup extension for the `Source` — Playnite loads theme XAML with no base URI, so a bare relative `Source` will not resolve; `{ThemeFile}` expands to an absolute theme-root path.
This is the same mechanism themes already use to merge their own add-on view dictionaries, so `Views/Main.xaml` (next to the theme's other plugin views) is a natural home.
A standalone `PlayniteAchievements/AchievementToast.xaml` that is not merged from a loaded file has no effect — Playnite never loads it on its own, and the plugin then uses its bundled default.

The override file must be a `ResourceDictionary` that directly defines this template key:

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:vm="clr-namespace:PlayniteAchievements.ViewModels;assembly=PlayniteAchievements">
    <ResourceDictionary.MergedDictionaries>
        <!-- Optional: gives the template access to PlayAch brushes, converters, badges, and helpers. -->
        <ResourceDictionary Source="pack://application:,,,/PlayniteAchievements;component/Resources/AchievementResources.xaml"/>
    </ResourceDictionary.MergedDictionaries>

    <DataTemplate x:Key="PlayAch.Template.AchievementToast"
                  DataType="{x:Type vm:AchievementToastViewModel}">
        <Border Background="{DynamicResource PlayAch.Brush.PopupSurface}"
                BorderBrush="{DynamicResource PlayAch.Brush.PopupBorder}"
                BorderThickness="1"
                Padding="8">
            <TextBlock Text="{Binding TitleText}"
                       Foreground="{Binding TitleBrush}"/>
        </Border>
    </DataTemplate>
</ResourceDictionary>
```

The plugin looks for the template key among the loaded theme resources; when the theme does not define it, the bundled default template is used.
A theme that merely drops the file into its folder without merging it has no effect — the dictionary must be merged so Playnite loads it.

The template's `DataContext` is an `AchievementToastViewModel`.
The toast renders in a plugin-owned window that inherits `Application.Current.Resources`, so `{DynamicResource ...}` (the theme's brushes/styles) and `{ThemeFile ...}` (files relative to the theme root) both resolve normally inside the template.

Supported bindings include `HeaderText`, `TitleText`, `Description`, `GameName`, `Category`, `IconPath`, `FriendAvatar`, `BadgeImage`, `PercentText`, `TitleBrush`, `AccentBrush`, `Rarity`, `IsCompleted`, `IsCapstone`, `ProviderKey`, `ProviderName`, `ProviderColorHex`, and the `Show*` visibility flags.
`IsCompleted` is true when the unlock is a capstone achievement or when the game is at 100% completion — this is the flag that drives the plugin's completed styling (completed badge, completed accent color).
`IsCapstone` is a narrower legacy alias kept for older templates: it is true only when the unlocked achievement itself is the designated capstone, not when the game reaches 100% through an ordinary achievement.
Unlock timestamps (local time, current-culture formatting) are exposed as `UnlockDateText` (date), `UnlockTimeText` (time, empty for date-only providers), `UnlockDateTimeText` (combined), and `HasUnlockTime`; toast templates that render the datetime should gate it on `ShowUnlockTime` (the *Unlock Time* appearance toggle), and the frame additionally exposes `FrameShowHeaderDateSeparator` for its header row.

## Per-provider styling

The view model exposes the unlocking provider as bindable properties, so one template can restyle itself per platform with plain `DataTrigger`s — no per-provider template keys exist or are needed.
`ProviderKey` is the plugin's stable identifier (`Steam`, `Epic`, `GOG`, `BattleNet`, `EA`, `Ubisoft`, `PSN`, `Xbox`, `GooglePlay`, `Apple`, `FFXIV`, `RetroAchievements`, `RPCS3`, `ShadPS4`, `Xenia`, `Manual`, `Exophase`, `Hoyoverse`), `ProviderName` is its localized display name, and `ProviderColorHex` is the plugin's accent color string for that provider (usable with a `BrushConverter` or as `Background="{Binding ProviderColorHex}"`, which WPF converts implicitly).

```xml
<DataTemplate x:Key="PlayAch.Template.AchievementToast"
              DataType="{x:Type vm:AchievementToastViewModel}">
    <Border x:Name="ToastRoot"
            Background="{DynamicResource PlayAch.Brush.PopupSurface}"
            Padding="8">
        <TextBlock Text="{Binding TitleText}" Foreground="{Binding TitleBrush}"/>
    </Border>
    <DataTemplate.Triggers>
        <DataTrigger Binding="{Binding ProviderKey}" Value="RetroAchievements">
            <Setter TargetName="ToastRoot" Property="Background" Value="#1A237E"/>
        </DataTrigger>
    </DataTemplate.Triggers>
</DataTemplate>
```

## Rarity visuals

There are two ways to show rarity in the toast:

1. Bind `Image.Source` to `BadgeImage` — a plugin-generated `ImageSource` (vector badge, or trophy/completed art) that needs no theme assets.
2. Drive your own visuals from the `Rarity` enum and the `IsCompleted` flag with triggers. `Rarity` is a `RarityTier` enum (`Common`, `Uncommon`, `Rare`, `UltraRare`); completion is not a rarity tier — a completion unlock still reports its underlying `Rarity`, so gate completion art on `IsCompleted` (which takes precedence). Use the legacy `IsCapstone` alias only if the art should appear exclusively on the designated capstone achievement rather than on any unlock in a completed game.

To swap per-tier **raster** images the theme ships, reference them with `{ThemeFile ...}` — the path is resolved against the theme root, so `Images/Rare.png` means `<theme>/Images/Rare.png`, regardless of where the override file itself lives:

```xml
<!-- One Image per tier, each shown only for its tier via a trigger. -->
<Image Source="{ThemeFile 'Images/Rare.png'}" Visibility="Collapsed">
    <Image.Style>
        <Style TargetType="Image">
            <Style.Triggers>
                <MultiDataTrigger>
                    <MultiDataTrigger.Conditions>
                        <Condition Binding="{Binding IsCompleted}" Value="False"/>
                        <Condition Binding="{Binding Rarity}" Value="Rare"/>
                    </MultiDataTrigger.Conditions>
                    <Setter Property="Visibility" Value="Visible"/>
                </MultiDataTrigger>
            </Style.Triggers>
        </Style>
    </Image.Style>
</Image>
```

Set `Visibility="Collapsed"` via the `Style` `Setter` (not as an element attribute), otherwise the local attribute value outranks the trigger and the image never appears.
The trigger comparison converts the `Value` string to the `RarityTier` enum, so the `Value=` text must match an enum member name exactly (`Common`/`Uncommon`/`Rare`/`UltraRare`).

## Animations

The toast's slide-in, slide-out, and countdown-bar animations are also theme-overridable.
Define any of these `Storyboard` keys in the same merged dictionary as the template (they resolve with the same precedence as the template — a loaded theme resource wins, otherwise the plugin default; omit a key to keep the plugin default):

```xml
<Storyboard x:Key="PlayAch.Storyboard.ToastSlideIn">
    <DoubleAnimation Storyboard.TargetProperty="(Window.Top)"
                     Duration="0:0:0.24"
                     FillBehavior="HoldEnd">
        <DoubleAnimation.EasingFunction>
            <BackEase EasingMode="EaseOut" Amplitude="0.35"/>
        </DoubleAnimation.EasingFunction>
    </DoubleAnimation>
</Storyboard>

<Storyboard x:Key="PlayAch.Storyboard.ToastSlideOut">
    <DoubleAnimation Storyboard.TargetProperty="(Window.Top)"
                     Duration="0:0:0.2"
                     FillBehavior="HoldEnd">
        <DoubleAnimation.EasingFunction>
            <CubicEase EasingMode="EaseIn"/>
        </DoubleAnimation.EasingFunction>
    </DoubleAnimation>
</Storyboard>

<Storyboard x:Key="PlayAch.Storyboard.ToastCountdown">
    <DoubleAnimation Storyboard.TargetProperty="(UIElement.RenderTransform).(ScaleTransform.ScaleX)"
                     From="1" To="0"
                     FillBehavior="HoldEnd"/>
</Storyboard>
```

The plugin takes the first `DoubleAnimation` from each storyboard and applies it, so author the animation you want as that first child.
Some values are supplied at runtime and override whatever the storyboard declares, because they depend on live state WPF markup cannot express:

- Slide in/out: the animation's `From`/`To` are set at runtime to the toast window's off-screen and resting positions (which depend on the live game-window position and the configured toast corner). The `Duration` and `EasingFunction` are yours to change.
- Countdown: the `Duration` is set at runtime to the toast's display time (the *Toast duration* setting) so the bar depletes exactly as the toast dismisses. The animation must drive the bar's `ScaleX` (this is a contract); `From`/`To` and `EasingFunction` are yours to change.

## Position and duration

The toast corner and display time default to the plugin's *Toast position* and *Toast duration* settings.
A theme can override either by declaring these resources in the same merged dictionary; the plugin setting is used whenever the theme omits the key:

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:sys="clr-namespace:System;assembly=mscorlib">
    <!-- One of: TopLeft, TopRight, BottomLeft, BottomRight (case-insensitive). -->
    <sys:String x:Key="PlayAch.Toast.Position">TopRight</sys:String>

    <!-- Seconds; clamped to a 2s minimum. Also accepts a numeric resource. -->
    <sys:String x:Key="PlayAch.Toast.DurationSeconds">8</sys:String>
</ResourceDictionary>
```

The position controls both which corner the toast sits in and the slide direction (top corners slide down, bottom corners slide up).
An invalid value falls back to the plugin setting.
Because these are per-theme (resolved per Desktop/Fullscreen theme), a fullscreen theme and a desktop theme can each set their own.

## Screenshot frame

When the user enables the *Framed* screenshot variant, the plugin composites a decorative frame onto the saved unlock screenshot.
The frame never appears on screen during play — it exists only in the saved image (and in the settings page's mockup/full-monitor preview).

The frame template uses its own key and its own override file, a sibling of the toast override:

- Key: `PlayAch.Template.ScreenshotFrame`
- File: `PlayniteAchievements/ScreenshotFrame.xaml` inside the theme

Resolution precedence matches the toast: a key found in the theme's loaded (merged) resources wins, then a standalone `PlayniteAchievements/ScreenshotFrame.xaml` in the theme directory is parsed directly, then the plugin's bundled default frame is used.
Merging via `{ThemeFile 'PlayniteAchievements/ScreenshotFrame.xaml'}` from `Views/Main.xaml` (like the toast) is the recommended path.

The frame's `DataContext` is the same `AchievementToastViewModel` as the toast, so all bindings above — including `IsCompleted` and `ProviderKey`/`ProviderName`/`ProviderColorHex` — work identically.

Sizing contract: the frame is laid out on a virtual canvas that is always **1080 DIPs tall**, with width scaled to the screenshot's aspect ratio (a 16:9 capture gives a 1920x1080 canvas, ultrawide gives a wider one), then rendered at the screenshot's exact pixel size.
Fixed values like `Margin="40"` or `FontSize="28"` therefore occupy the same fraction of the image at 1080p and 4K.
Root your template in a `Grid` with no fixed size so it stretches to the canvas; use a `Viewbox` root only if you want fixed-proportion art regardless of aspect ratio.

Two constraints specific to offscreen rendering:

- Images must load synchronously: bind `Image.Source` directly (e.g. `Source="{Binding IconPath}"` or `{ThemeFile ...}` assets). Do not use `helpers:AsyncImage.Uri` and avoid remote URLs — asynchronously loaded images render blank in the composited output.
- The frame is drawn over a live game screenshot, not over Playnite's UI. Theme brushes via `{DynamicResource}` still resolve, but check contrast against arbitrary game footage — the bundled default uses a translucent dark bar with light text for that reason.

The bundled default frame has its own *Frame appearance* toggles, independent of the toast's (header, name, description, category, game name, badge, percent, glow, rarity-colored name).
The view model exposes them as frame-scoped bindings: `FrameShowHeader`, `FrameShowName`, `FrameShowDescription`, `FrameShowCategory`, `FrameShowGameName`, `FrameShowBadge`, `FrameShowPercent`, `FrameShowGameCategorySeparator`, `FrameShowShineBorder`, `FrameTitleBrush`, and `FrameRarityGlowEffect` — bind these in frame templates (the toast's `Show*` flags follow the toast settings instead).
The default frame also includes a Playnite Achievements branding block so shared screenshots identify their source; it uses the plugin logo, available to themes as `DrawingImage` resources in the plugin's `AchievementResources.xaml` (`PlayAch.Image.Logo`, plus `PlayAch.Image.LogoDark`, `PlayAch.Image.LogoGold`, and `PlayAch.Image.LogoWhite` variants, and the monochrome `PlayAch.Geometry.Logo` silhouette for brush-your-own uses).
The legacy raster branding art remains available at `pack://application:,,,/PlayniteAchievements;component/Resources/BrandingIcon.png`.

## Related

- [Theme Bindings Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
