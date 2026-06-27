## What This Tab Does

The Battle.net tab enables Battle.net achievement tracking and stores the character or profile fields the provider needs.

## Options

- **Enable this platform**: Turns Battle.net tracking on or off.
- **Character status**: Shows whether the WoW Region, Realm, and Character are all set.
- **Region / Realm / Character**: Identifies which World of Warcraft character to track.
- **Combine achievements from every character on the account**: Merges achievements across all characters on the account instead of just the one above.
- **Client ID / Client Secret / Redirect URI**: The Blizzard API client credentials the official achievement API requires.
- **Login / Check / Clear**: Signs in to Blizzard, re-checks the current sign-in status, or clears the stored session.

## Common Setup Flow

Reading WoW achievements uses Blizzard's official API, which needs a free API client tied to your Battle.net account. You only have to set this up once.

1. Enable the platform.
2. Choose your character: pick the Region and Realm, then enter the Character name. Optionally turn on the combine option to pull every character on the account.
3. Create API credentials at the [Battle.net Developer Portal](https://develop.battle.net/access/clients) by creating a new client (any name and details are fine).
4. Set the client's Redirect URI to the value shown in the Redirect URI field (default `http://127.0.0.1:55431/`). Keep it exactly as written -- don't switch it to https or localhost.
5. Copy the client's Client ID and Client Secret into the matching fields.
6. Click Login and approve access when your browser opens.
7. Confirm both status cards are green, then refresh the affected games.

## Related Docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Battle.net settings are account and character specific. If you track a different character, update the fields here before refreshing.
- Exophase can also manage Battle.net data when the platform is checked in [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase).
