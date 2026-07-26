## What this tab does

The PSN tab handles the NPSSO-based PlayStation sign-in and lets you check or clear the current sign-in.

## Options

- **Enable this platform**: Turns PSN scanning on or off.
- Sign-in steps: The tab walks you through signing in at PlayStation.com and opening Sony's SSO cookie page. That page shows `{"npsso":"xxx"}`; copy only the `xxx` part.
- **NPSSO Cookie**: The field where you paste the copied value.
- **Check**: Verifies the current PSN sign-in.
- **Sign in**: Re-runs the PSN sign-in from the tab.
- **Sign out**: Clears the stored PSN sign-in.

The status area next to these buttons shows whether the current sign-in is valid.

## Common setup flow

1. Enable the platform.
2. Follow the steps in the tab to get a fresh NPSSO value.
3. Paste it into the NPSSO Cookie field and press Enter.
4. Use **Check** to verify the value, then refresh your PSN library.

## Related docs

- [Manage Achievements: Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- NPSSO is a browser cookie. When it expires or stops validating, fetch a new one.
- PSN trophy views and capstones populate only after a full refresh has built the game's trophy data.
- PSN games with additional trophy groups now show each trophy group as its own named category card, using the group's title as the category label. This includes the base game's trophy group (whose title is typically the game name); if a group has no title, its trophies fall back to the localized Default category.


