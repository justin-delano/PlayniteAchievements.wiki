## What this tab does

The Battle.net tab enables Battle.net achievement tracking and stores the World of Warcraft character details and Blizzard API credentials it needs.

## Options

- **Enable this platform**: Turns Battle.net tracking on or off.
- **Character status**: Shows whether the WoW Region, Realm, and Character are all set.
- **Region / Realm / Character**: Identifies which World of Warcraft character to track.
- **Combine achievements from every character on the account**: Merges achievements across all characters on the account instead of just the one above.
- **Use Data for Azeroth for WoW Rarity**: Fills global achievement rarity percentages from the Data for Azeroth website while keeping the achievement data read from Blizzard's API. On by default.
- **Data for Azeroth status**: Shows whether the site is currently serving rarity data, with its own **Verify Site Check**, **Check**, and **Sign out** buttons. See below.
- **Client ID / Client Secret / Redirect URI**: The Blizzard API client credentials the official achievement API requires.
- **Sign in / Check / Sign out**: Signs in to Blizzard, re-checks the current sign-in status, or clears the stored session.

## Common setup flow

Reading WoW achievements uses Blizzard's official API, which needs a free API client tied to your Battle.net account. You only have to set this up once.

1. Enable the platform.
2. Choose your character: pick the Region and Realm, then enter the Character name. Optionally turn on the combine option to pull every character on the account.
3. Create API credentials at the [Battle.net Developer Portal](https://develop.battle.net/access/clients) by creating a new client (any name and details are fine).
4. Set the client's Redirect URI to exactly the value shown in the Redirect URI field (default `http://127.0.0.1:55431/`). Don't switch it to https or localhost.
5. Copy the client's Client ID and Client Secret into the matching fields.
6. Click Sign in and approve access when your browser opens.
7. Confirm both status cards are green, then refresh the affected games.

## Clearing the Data for Azeroth site check

Data for Azeroth asks visitors to confirm they are human before it serves anything, so the plugin cannot fetch WoW rarity percentages until you clear that check yourself.

1. Open the Battle.net tab. The Data for Azeroth status shows whether the site is currently serving data.
2. If it is not, click **Verify Site Check**. The site opens in a window.
3. Tick the checkbox the site shows. The window closes on its own once the site starts serving data again.
4. While you are there, sign in to Data for Azeroth. The site says a signed-in visitor stops being asked, so this keeps the check from coming back.
5. Refresh the affected games. No restart is needed.

The check lapses after roughly a week if you are not signed in to the site. When it does, WoW achievements keep syncing normally: only the rarity percentages pause, and rarity values already stored are kept rather than being overwritten. Use **Check** to re-test at any time, or **Sign out** to discard the stored check. Signing out here only forgets the check; it does not sign you out of Data for Azeroth.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Battle.net settings are account and character specific. If you track a different character, update the fields here before refreshing.
- Exophase can also manage Battle.net data when the platform is checked in [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase).
