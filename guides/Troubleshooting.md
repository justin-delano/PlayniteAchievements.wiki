## I authenticated a provider, but I still do not see data

- Make sure the provider is enabled on its page in the Platforms settings tab.
- Run a refresh that actually targets the games you expect.
- Check whether the game was excluded from tracking or excluded from summaries in [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
- For provider-specific issues, re-check the relevant Platforms page under [Settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Settings).

## My data looks stale or obviously wrong

- Clear the affected game's cache from [Manage Achievements -> Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview).
- Use **Clear Cache** from the Maintenance page in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General) if the problem is library-wide.
- Use the icon cache clear buttons from the same Maintenance page if the issue is icon-only.
- For RetroAchievements matching problems, rebuild the file scan cache from [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements).

## Instant RetroAchievements notifications are not appearing

- Instant notifications require log-to-file to be enabled in the emulator; confirm it is on and that the emulator is actually writing a log. See the per-emulator steps in [RetroAchievements settings](https://github.com/justin-delano/PlayniteAchievements/wiki/RetroAchievements).
- If the emulator writes its log to a non-default location, set the matching per-emulator log-path override on the RetroAchievements settings tab so the plugin tails the right file.
- Only RetroArch, Dolphin, PCSX2, PPSSPP, and DuckStation are supported, and DuckStation is experimental with an inconsistent log format.
- When no usable log is found, the game silently falls back to the live web-API feed, so unlock notifications still appear, just on the roughly five-second poll instead of instantly.
- Either way, the full refresh that runs when the game closes reconciles the game's complete state, so a missed instant notification does not leave your data wrong.

## I got no notifications the first time I refreshed a game

- The first data grab after installing the plugin or clearing a game intentionally shows no notifications.
- That first grab establishes the baseline for already-earned achievements, so the plugin suppresses the backlog rather than firing a notification for every past unlock.
- Subsequent unlocks notify normally.

## My custom toast or frame appearance changes do not show up

- Custom badge images, background images, header text, shown fields, and text line order come from the Notifications -> Appearance settings page.
- If those changes do not appear, the active theme is probably providing its own toast or frame template, which ignores the plugin's per-user appearance customization.
- Turn off **Use my theme's design when available** for that surface on the Appearance page to fall back to the plugin template, which honors your customization.
- Alternatively, the theme must adopt the plugin's appearance bindings; see [Toast and Frame Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Toast-And-Frame-Overrides).

## My custom badge images or header texts disappeared after updating

- Badge images and header texts used to be shared between the notification and the screenshot frame; they are now stored separately per surface.
- Settings saved before that change lose their custom badge images and header texts, so re-set them on each surface's Badge images and Header text cards on the Notifications -> Appearance page.
- Older presets and exported style files lose them too; re-save your presets and re-export shared style files after re-setting them.
- Style files also changed format: exports are now zip packages named `.panotif` (notification), `.paframe` (frame), or `.pastyle` (both surfaces). Old exports with a `.zip` suffix (such as `.pastyle.zip`) still import, but the retired plain-JSON `.pastyle` files do not.
- Per-game custom data exports similarly consolidated on a single `.pa` zip package that always bundles images; old `.pa.zip` files still import.

## Theme migration finished, but the theme still looks wrong

- Restart Playnite first.
- If the result is close but not right, try a different migration mode instead of layering manual edits on top immediately.
- If the result is worse, use the revert page described in [Theme Migration settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Migration).
- For binding-level problems, use the [theme bindings docs](https://github.com/justin-delano/PlayniteAchievements/wiki/Theme-Bindings).

## Legacy manual import skipped some entries

- The importer is add-only, so existing manual links and cached provider data can block an import.
- The summary can also report missing games, unsupported sources, invalid file names, or unresolved source IDs.
- If the skipped data matters, fix the blocking condition first, then re-run the import.

## When should I use Exophase overrides?

- Use global managed-platform settings when a whole platform group should go through Exophase.
- Use per-game Exophase overrides only for edge cases.
- A per-game Exophase override assigns the game to Exophase exclusively: no other provider refreshes it, so local unlock data (for example RPCS3 trophies) stays at 0%. If an emulator game shows the right trophy list but no unlocks, remove its Exophase override so the native provider can read local progress.

## Game Jolt shows no trophies for a game

- Confirm Game Jolt is enabled and signed in on its page in the Platforms settings tab. Game Jolt exposes nothing without a session, so only your own unlocked trophies are read.
- Game Jolt only matches games from the Game Jolt Library extension (whose game id is the numeric Game Jolt id) or games given a manual numeric Game Jolt game ID in [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides).
- For any other game, set its numeric Game Jolt game ID in Manage Achievements -> Overrides, then refresh.

## What makes a good bug report?

- Say which provider or workflow is failing.
- Include the exact settings page or Manage Achievements tab involved.
- Pull logs from the extension data folder using **Open Folder** on the Maintenance page in [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General).
- If the issue looks database-related, export CSV from the same page.
