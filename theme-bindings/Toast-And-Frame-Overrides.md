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

Supported bindings include `HeaderText`, `TitleText`, `Description`, `GameName`, `Category`, `IconPath`, `IconSource`, `UsesCompletedBadgeIcon`, `FriendAvatar`, `BadgeImage`, `PercentText`, `TitleBrush`, `AccentBrush`, `Rarity`, `IsCapstone`, `IsCompleted`, `IsGameCompletionNotification`, `CompletedBrush`, `CompletedGlowEffect`, `CompletedBadgeImage`, `RarityBrush`, `ProviderKey`, `ProviderName`, `ProviderColorHex`, and the `Show*`/`FrameShow*` visibility flags.
Unlock timestamps (local time, current-culture formatting) are exposed as `UnlockDateText` (date), `UnlockTimeText` (time, empty for date-only providers), `UnlockDateTimeText` (combined), and `HasUnlockTime`; toast templates that render the datetime should gate it on `ShowUnlockTime` (the *Unlock Time* appearance toggle), and the frame additionally exposes `FrameShowHeaderDateSeparator` for its header row.

Use `IconSource` for the main icon if your template needs to support game-completion notifications. For normal achievement unlocks it resolves to the same value as `IconPath`; for the standalone completion notification it resolves to the plugin-generated completed-game badge, and `UsesCompletedBadgeIcon` is true. `IconPath` remains the unlocked achievement icon path/URL and can be empty on the standalone completion notification.

`BadgeImage` is the secondary rarity/trophy/capstone badge image. On the standalone completion notification it is `null` and `ShowBadge`/`FrameShowBadge` are false — the completed-game badge is already the main icon there.

## Completion notifications and styling

When a game reaches completion (every achievement unlocked, or the capstone unlocked), the plugin fires a standalone "Congratulations! Game Complete!" notification in its own wave after the unlock toasts. The order within a poll tick is always: your unlock toasts, your completion toast, friends' unlock toasts, friends' completion toasts (several completions of the same kind can stack in one wave).

Three state flags describe the completion moment, and they are always available:

- `IsCapstone` — this unlock is the designated capstone achievement. Never set on the standalone completion notification.
- `IsCompleted` — this notification belongs to the game's completion moment: the unlock batch that pushed the game to complete, and the standalone completion notification.
- `IsGameCompletionNotification` — only the standalone completion notification.

The completion palette is likewise always available, whatever kind of notification the template is showing: `CompletedBrush` (the user-configured completed color), `CompletedGlowEffect` (a soft completed-color glow), `CompletedBadgeImage` (the completed-game badge art), and `RarityBrush` (the plain rarity color with no capstone/completion override).

The recommended pattern is one template for everything: bind the plugin-computed properties (`IconSource`, `AccentBrush`, `TitleBrush`, `BadgeImage`, the glow effects) for the bundled behavior, and add `DataTrigger`s on the flags wherever you want your own completion treatment. Because the palette is always exposed, a trigger can restyle any element without waiting for the plugin to compute it:

```xml
<Border x:Name="AccentStrip">
    <Border.Style>
        <Style TargetType="Border">
            <Setter Property="Background" Value="{Binding AccentBrush}"/>
            <Style.Triggers>
                <!-- Your own completion treatment; remove to keep the bundled look. -->
                <DataTrigger Binding="{Binding IsGameCompletionNotification}" Value="True">
                    <Setter Property="Background" Value="{Binding CompletedBrush}"/>
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </Border.Style>
</Border>
```

Set the base value with a `Style` `Setter` (not as an element attribute), otherwise the local attribute value outranks every trigger.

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

There are two ways to show the secondary rarity badge in the toast:

1. Bind `Image.Source` to `BadgeImage` - a plugin-generated `ImageSource` (vector rarity badge, capstone badge, or completed-game badge) that needs no theme assets.
2. Drive your own visuals from the `Rarity` enum and the `IsCapstone` flag with triggers. `Rarity` is a `RarityTier` enum (`Common`, `Uncommon`, `Rare`, `UltraRare`); capstone unlocks are not a rarity tier — a capstone still reports its underlying `Rarity`, so gate capstone art on `IsCapstone` (which takes precedence).

To swap per-tier **raster** images the theme ships, reference them with `{ThemeFile ...}` — the path is resolved against the theme root, so `Images/Rare.png` means `<theme>/Images/Rare.png`, regardless of where the override file itself lives.
Use one `Image` whose `Source` is chosen by triggers (a later matching trigger wins, so put the overriding states last):

```xml
<Image Width="28" Height="28">
    <Image.Style>
        <Style TargetType="Image">
            <Setter Property="Source" Value="{ThemeFile 'Images/Common.png'}"/>
            <Style.Triggers>
                <DataTrigger Binding="{Binding Rarity}" Value="Uncommon">
                    <Setter Property="Source" Value="{ThemeFile 'Images/Uncommon.png'}"/>
                </DataTrigger>
                <DataTrigger Binding="{Binding Rarity}" Value="Rare">
                    <Setter Property="Source" Value="{ThemeFile 'Images/Rare.png'}"/>
                </DataTrigger>
                <DataTrigger Binding="{Binding Rarity}" Value="UltraRare">
                    <Setter Property="Source" Value="{ThemeFile 'Images/UltraRare.png'}"/>
                </DataTrigger>
                <!-- Capstone and completion outrank rarity, so they come last. -->
                <DataTrigger Binding="{Binding IsCapstone}" Value="True">
                    <Setter Property="Source" Value="{ThemeFile 'Images/Capstone.png'}"/>
                </DataTrigger>
                <DataTrigger Binding="{Binding IsGameCompletionNotification}" Value="True">
                    <Setter Property="Source" Value="{ThemeFile 'Images/GameComplete.png'}"/>
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </Image.Style>
</Image>
```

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

The frame's `DataContext` is the same `AchievementToastViewModel` as the toast, so all bindings above — including `ProviderKey`/`ProviderName`/`ProviderColorHex` — work identically.

Sizing contract: the frame is laid out on a virtual canvas that is always **1080 DIPs tall**, with width scaled to the screenshot's aspect ratio (a 16:9 capture gives a 1920x1080 canvas, ultrawide gives a wider one), then rendered at the screenshot's exact pixel size.
Fixed values like `Margin="40"` or `FontSize="28"` therefore occupy the same fraction of the image at 1080p and 4K.
Root your template in a `Grid` with no fixed size so it stretches to the canvas; use a `Viewbox` root only if you want fixed-proportion art regardless of aspect ratio.

Two constraints specific to offscreen rendering:

- Images must load synchronously: bind `Image.Source` directly (e.g. `Source="{Binding IconSource}"` or `{ThemeFile ...}` assets). Do not use `helpers:AsyncImage.Uri` and avoid remote URLs — asynchronously loaded images render blank in the composited output.
- The frame is drawn over a live game screenshot, not over Playnite's UI. Theme brushes via `{DynamicResource}` still resolve, but check contrast against arbitrary game footage — the bundled default uses a translucent dark bar with light text for that reason.

Completion notifications also produce a framed screenshot when the *Framed* variant is enabled — only the framed variant, since a clean or with-toast shot would duplicate the completing unlock wave's captures moments earlier. The same template renders it; `IconSource` resolves to the completed-game badge and the completion flags let the template restyle it.

The bundled default frame has its own *Frame appearance* toggles, independent of the toast's (header, name, description, category, game name, badge, percent, glow, rarity-colored name).
The view model exposes them as frame-scoped bindings: `FrameShowHeader`, `FrameShowName`, `FrameShowDescription`, `FrameShowCategory`, `FrameShowGameName`, `FrameShowBadge`, `FrameShowPercent`, `FrameShowGameCategorySeparator`, `FrameShowUnlockTime`, `FrameShowHeaderDateSeparator`, `FrameShowShineBorder`, `FrameTitleBrush`, and `FrameRarityGlowEffect` — bind these in frame templates (the toast's `Show*` flags follow the toast settings instead). The badge image is the shared `BadgeImage`, and the completion palette (`CompletedBrush`, `CompletedGlowEffect`, `CompletedBadgeImage`, `RarityBrush`) is available here exactly as in the toast.
The default frame also includes a Playnite Achievements branding block so shared screenshots identify their source; it uses the plugin logo, available to themes as `DrawingImage` resources in the plugin's `AchievementResources.xaml` (`PlayAch.Image.Logo`, plus `PlayAch.Image.LogoDark`, `PlayAch.Image.LogoGold`, and `PlayAch.Image.LogoWhite` variants, and the monochrome `PlayAch.Geometry.Logo` silhouette for brush-your-own uses).
The legacy raster branding art remains available at `pack://application:,,,/PlayniteAchievements;component/Resources/BrandingIcon.png`.

## Related

- [Theme Bindings Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
