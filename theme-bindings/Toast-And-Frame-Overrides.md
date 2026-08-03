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

The plugin looks for the template key among the loaded theme resources; when the theme does not define it, the plugin falls back to an installed user custom template (see [Custom template (plugin-owned)](#custom-template-plugin-owned) below) and otherwise to the bundled default template.
A theme that merely drops the file into its folder without merging it has no effect — the dictionary must be merged so Playnite loads it.

When a theme defines the template, that template controls the surface's layout, so the plugin's per-user appearance customization on the Notifications -> Appearance page (shown fields, text line order, font family, header text edits, the toast background image, and badge image replacements) applies only to the extent the theme's template binds the properties below.
The user can bypass a theme's template per surface with the *Use my theme's design when available* checkbox on that page: turning it off forces the plugin's template (an installed custom template, or the bundled default, which does honor every appearance setting).
A theme that wants to keep working with the appearance customization should bind the surface style properties listed below rather than hardcoding its own layout.

The template's `DataContext` is an `AchievementToastViewModel`.
The toast renders in a plugin-owned window that inherits `Application.Current.Resources`, so `{DynamicResource ...}` (the theme's brushes/styles) and `{ThemeFile ...}` (files relative to the theme root) both resolve normally inside the template.

Supported bindings include `HeaderText`, `TitleText`, `Description`, `GameName`, `GameIconPath`, `GameCoverPath`, `Category`, `IconPath`, `FriendAvatar`, `FriendDisplayName`, `BadgeImage`, `PercentText`, `TitleBrush`, `AccentBrush`, `Rarity`, `TrophyType`, `HasTrophy`, `IsHardcore`, `UnlockedCount`, `TotalCount`, `Points`, `ScaledPoints`, `IsCapstone`, `IsCompletionAchievement`, `IsGameCompleted`, `CompletedBrush`, `CompletedGlowEffect`, `FrameCompletedGlowEffect`, `CompletedBadgeImage`, `RarityBrush`, `ProviderKey`, `ProviderName`, `ProviderColorHex`, and the `Show*`/`FrameShow*` visibility flags.
Unlock timestamps (local time, current-culture formatting) are exposed as `UnlockDateText` (date), `UnlockTimeText` (time, empty for date-only providers), `UnlockDateTimeText` (combined), and `HasUnlockTime`; toast templates that render the datetime should gate it on `ShowUnlockTime` (the *Unlock Time* appearance toggle), and the frame additionally exposes `FrameShowHeaderDateSeparator` for its header row.

The provider icon (right side of the bundled toast and frame) is exposed as `ProviderIconKey` (a geometry key rendered through `ProviderIconConverter` with `ProviderColorHex`), gated on `ShowProviderIcon` / `FrameShowProviderIcon`.
For a template that just wants to show the platform icon, `ProviderIcon` is a ready-to-bind, provider-tinted `ImageSource` — bind `Image.Source="{Binding ProviderIcon}"` directly, with no converter (it loads synchronously, so it works in the offscreen frame render too).
The rarity badge has three placements the Appearance page chooses between with a dropdown: the icon-column footer (`ShowBadge` / `FrameShowBadge`), inline before the achievement name (`ShowInlineBadge` / `FrameShowInlineBadge`), and a larger badge on the right that replaces the provider icon (`ShowRightBadge` / `FrameShowRightBadge`); while the right-side badge shows, `ShowProviderIcon` / `FrameShowProviderIcon` report false so the two never overlap.
The rarity percent has its own placement dropdown and sits either under the icon (`ShowPercent` / `FrameShowPercent`) or under the right-side badge (`ShowRightPercent` / `FrameShowRightPercent`).
Render sizes are exposed per surface so a theme template can match the user's size settings: `ToastIconSize` / `FrameIconSize` (achievement icon), `ToastBadgeSize` / `FrameBadgeSize` (footer and inline badge), `ToastRightBadgeSize` / `FrameRightBadgeSize` (the larger right-side badge), and `ToastProviderIconSize` / `FrameProviderIconSize` (provider icon); each surface's rarity-badge size setting drives that surface's badge sizes so a badge is the same size wherever it sits on the surface.
The bundled templates also honor the Appearance page's per-user customization through these bindings, which a theme template can adopt: `ToastLines` / `FrameLines` (the user's ordered, per-line-sized text lines as `ToastLineDescriptor` items), `ToastFontFamily` / `FrameFontFamily` (the chosen font, or the theme body family when unset), `ToastBadgeSource` / `FrameBadgeImage` (that surface's user badge image or the drawn badge — badge images are stored per surface), and, for the toast only, `ToastBackgroundImagePath` with `HasToastBackground` for a user background image (frames never get one).
Header texts are per surface too, but the view model's `HeaderText`, `CompletionHeaderText`, and `FriendCompletionHeaderText` always resolve the notification (toast) surface's texts — including when bound as `Parent.HeaderText` from a line descriptor, and even inside a frame template.
The bundled templates instead render header text through the header line descriptor in `ToastLines` / `FrameLines`, whose `HeaderText`, `CompletionHeaderText`, and `FriendCompletionHeaderText` are resolved for that line's surface; a template that should honor the frame's own header edits must bind those descriptor properties rather than the view model's.
When a toast background image is set (`HasToastBackground` true), the bundled toast drops its opaque card surface and border so the image's own alpha — including transparent or rounded corners — defines the card shape, and the drop shadow or border glow wraps the image instead of a solid rectangle; this is automatic with no setting of its own.
A subtle content drop shadow (`PlayAch.Effect.ContentShadow` in `AchievementResources.xaml`) sits behind the text, badges, and logos on both surfaces for legibility over arbitrary backgrounds, and a theme that merges `AchievementResources.xaml` can apply it the same way.
The bundled templates render the provider-icon column and the toast background image; a theme's own template shows neither unless it binds these properties itself.

A few notes on the data bindings: `TrophyType` is the canonical trophy tier for trophy-based providers — exactly `Platinum`, `Gold`, `Silver`, or `Bronze` (normalized casing, so `DataTrigger Value="Platinum"` always matches) and empty when the unlock has no trophy. `UnlockedCount`/`TotalCount` are the game's progress after this unlock (compose them for a "27/40" line). `Points`/`ScaledPoints` are provider-specific scores and null when the provider has none. `GameIconPath`/`GameCoverPath` are absolute local paths to the Playnite game's icon and cover art (null when the game has none, e.g. in the settings previews) — local files, so frame templates may bind `Image.Source` to them directly. Completion notifications carry the triggering achievement's unlock time in the `Unlock*Text` bindings (empty when the provider supplies no timestamps).

## Completion notifications and styling

When a game reaches completion (every achievement unlocked, or the capstone unlocked), the plugin fires a standalone "Congratulations! Game Complete!" notification in its own wave after the unlock toasts. The order within a poll tick is always: your unlock toasts, your completion toast, friends' unlock toasts, friends' completion toasts (several completions of the same kind can stack in one wave).

The view model carries no completion logic of its own. Three flags describe the moment:

- `IsCapstone` — this unlock is the designated capstone achievement.
- `IsCompletionAchievement` — this real unlock made the game complete (all achievements unlocked, or the capstone unlocked). Computed for your own unlocks and friend unlocks alike; trigger on it to restyle the unlock that finished the game.
- `IsGameCompleted` — this is the standalone completion notification itself. Real unlocks always report false here.

Everything else about how a completion notification looks — the completed-game badge replacing the icon, the "Congratulations!" header, the "Game Complete!" title, the completed accent and glow, the forced game name — is plain trigger logic inside the bundled templates in the plugin's `AchievementResources.xaml`. Nothing is hidden in code: copy the bundled template into your override and every completion decision is visible and editable as a `DataTrigger` on `IsGameCompleted`.

To feed those triggers, a completion palette is always available, whatever kind of notification the template is showing: `CompletedBrush` (the user-configured completed color), `CompletedGlowEffect` / `FrameCompletedGlowEffect` (a soft completed-color glow honoring the toast/frame rarity-glow toggles), `CompletedBadgeImage` (the completed-game badge art), and `RarityBrush` (the plain rarity color with no capstone override). The completion strings are ordinary localization resources (`LOCPlayAch_Toast_Congratulations`, `LOCPlayAch_Toast_GameComplete`, and the friend suffix `LOCPlayAch_Toast_CompletedTheGame` composed after `FriendDisplayName`), referenced with `{DynamicResource}` straight from the template.

The pattern, exactly as the bundled template uses it — base values in `Style` `Setter`s, completion overrides in a trigger:

```xml
<Border x:Name="AccentStrip">
    <Border.Style>
        <Style TargetType="Border">
            <Setter Property="Background" Value="{Binding AccentBrush}"/>
            <Style.Triggers>
                <DataTrigger Binding="{Binding IsGameCompleted}" Value="True">
                    <Setter Property="Background" Value="{Binding CompletedBrush}"/>
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </Border.Style>
</Border>
```

Set the base value with a `Style` `Setter` (not as an element attribute), otherwise the local attribute value outranks every trigger. A template with no `IsGameCompleted` triggers simply renders the completion notification like a plain toast (header "Achievement unlocked", empty icon fallback), so themes opt in to exactly as much completion styling as they want.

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
                <DataTrigger Binding="{Binding IsGameCompleted}" Value="True">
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

Resolution precedence matches the toast: a key found in the theme's loaded (merged) resources wins, then a standalone `PlayniteAchievements/ScreenshotFrame.xaml` in the theme directory is parsed directly, then an installed user custom frame template (see [Custom template (plugin-owned)](#custom-template-plugin-owned)), then the plugin's bundled default frame.
Merging via `{ThemeFile 'PlayniteAchievements/ScreenshotFrame.xaml'}` from `Views/Main.xaml` (like the toast) is the recommended path.

The frame's `DataContext` is the same `AchievementToastViewModel` as the toast, so all bindings above — including `ProviderKey`/`ProviderName`/`ProviderColorHex` — work identically.

Sizing contract: the frame is laid out on a virtual canvas that is always **1080 DIPs tall**, with width scaled to the screenshot's aspect ratio (a 16:9 capture gives a 1920x1080 canvas, ultrawide gives a wider one), then rendered at the screenshot's exact pixel size.
Fixed values like `Margin="40"` or `FontSize="28"` therefore occupy the same fraction of the image at 1080p and 4K.
Root your template in a `Grid` with no fixed size so it stretches to the canvas; use a `Viewbox` root only if you want fixed-proportion art regardless of aspect ratio.

Two constraints specific to offscreen rendering:

- Images must load synchronously: bind `Image.Source` directly (e.g. `Source="{Binding IconPath}"`, `Source="{Binding CompletedBadgeImage}"`, or `{ThemeFile ...}` assets). Do not use `helpers:AsyncImage.Uri` and avoid remote URLs — asynchronously loaded images render blank in the composited output.
- The frame is drawn over a live game screenshot, not over Playnite's UI. Theme brushes via `{DynamicResource}` still resolve, but check contrast against arbitrary game footage — the bundled default uses a translucent dark bar with light text for that reason.

Completion notifications run the full notification pipeline like any other own unlock: they produce whichever screenshot variants are enabled (clean, with notification visible, framed) and a recording clip, named "Game Complete!". The same frame template renders their framed screenshot; the bundled frame's `IsGameCompleted` triggers swap in the completed-game badge and texts, and a custom frame restyles it the same way.

The bundled default frame has its own *Frame appearance* toggles, independent of the toast's (header, name, description, category, game name, badge, percent, glow, rarity-colored name, provider icon).
The view model exposes them as frame-scoped bindings: `FrameShowHeader`, `FrameShowName`, `FrameShowDescription`, `FrameShowCategory`, `FrameShowGameName`, `FrameShowBadge`, `FrameShowInlineBadge`, `FrameShowRightBadge`, `FrameShowPercent`, `FrameShowRightPercent`, `FrameShowGameCategorySeparator`, `FrameShowUnlockTime`, `FrameShowHeaderDateSeparator`, `FrameShowShineBorder`, `FrameShowProviderIcon`, `FrameTitleBrush`, and `FrameRarityGlowEffect` — bind these in frame templates (the toast's `Show*` flags follow the toast settings instead). The frame's badge image is `FrameBadgeImage` (the frame surface's own user badge image, falling back to the drawn `BadgeImage`), and the completion palette (`CompletedBrush`, `CompletedGlowEffect`, `CompletedBadgeImage`, `RarityBrush`) is available here exactly as in the toast, with `FrameCompletedBadgeImage` honoring the frame's own completion badge slot.
The default frame also includes a Playnite Achievements branding block so shared screenshots identify their source; it uses the plugin logo `PlayAch.Image.Logo`, a `DrawingImage` defined in `LogoResources.xaml` and merged into `AchievementResources.xaml`, so a theme that merges `AchievementResources.xaml` can bind it directly.
The logo is composed from the `PlayAch.Geometry.Logo.*` path geometries (`PlayAch.Geometry.Logo.Ring`, `PlayAch.Geometry.Logo.Trophy`, and the badge segments), so a theme can brush its own version from those geometries.
The raster branding art is available at `pack://application:,,,/PlayniteAchievements;component/Resources/BrandingIcon.png`.

## Custom template (plugin-owned)

A theme override is the right tool when a theme wants to ship its own notification look, but it lives inside the theme and stops applying when you switch themes.
For a look that follows you regardless of the active theme, install a user custom template: a plugin-owned template file stored in the plugin's own user-data folder and resolved independently of whatever theme is loaded.

The two tiers combine into one resolution order, most specific first: a template key found in the active theme's loaded (merged) resources, then the active theme's override file (`PlayniteAchievements/AchievementToast.xaml` or `PlayniteAchievements/ScreenshotFrame.xaml`), then your installed custom template, then the plugin's bundled default.
Turning off *Use my theme's design when available* skips both theme tiers, so the custom template — or, absent one, the bundled default — wins.

A custom template is authored exactly like a theme override file, because the plugin loads it through WPF's native `ResourceDictionary` `Source` loader, the same mechanism as the bundled default.
It must be a `ResourceDictionary` defining the surface's template key (`PlayAch.Template.AchievementToast` or `PlayAch.Template.ScreenshotFrame`), and it may merge `AchievementResources.xaml` by pack URI for the PlayAch brushes, converters, badges, and helpers.
Because it is loaded as loose XAML rather than compiled into an assembly, every `clr-namespace` reference must be assembly-qualified: use `xmlns:vm="clr-namespace:PlayniteAchievements.ViewModels;assembly=PlayniteAchievements"`, never a bare `clr-namespace:...` without the `;assembly=PlayniteAchievements` suffix.
Omitting the assembly is the classic loose-XAML authoring mistake; the plugin validates the file when it is installed and rejects it with an error if the template key is missing or the XAML fails to load, so a bad file can never break notifications.

Custom templates are scoped the same way the appearance style is: a global default, a per-provider template, and a per-game template, resolved most specific first (game, then provider, then global).
They are stored under `<PluginUserData>/custom_templates/` in `global/`, `providers/<ProviderKey>/`, and `games/<GameId>/` subfolders, each holding an `AchievementToast.xaml` and/or a `ScreenshotFrame.xaml`.
You install a custom template by importing a style package (`.panotif`, `.paframe`, or `.pastyle`) that carries one, or by applying an appearance preset saved with one; both act on the platform or game scope currently selected on the Notifications Appearance page.
You remove one with the Appearance page's *Reset to default* (which also clears the surface's style edits) or by applying a preset that carries no template.
The *Export default template (.xaml)* button on the same page saves the bundled default template as a working, theme-independent starting point to author from.
See [Custom templates in packages](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications#custom-templates-in-packages) for that flow.

## Related

- [Theme Bindings Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings)
- [Notification settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
