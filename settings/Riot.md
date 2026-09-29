Riot Games tracks League of Legends Challenges through Riot's official API using an API key you create yourself; read this page to get a key, enter your Riot ID and region, and verify them with Check.
The Enable this platform switch at the top of the page turns Riot tracking on or off.

## Which games it covers

- League of Legends imported by the Riot library plugin.
- Any game named League of Legends or Teamfight Tactics.
- Any other game given a Riot platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab; the override takes no value.

## Sign in

There is no sign-in flow; the key is entered as a setting and **Check** verifies it together with your Riot ID.

1. Open the Riot Developer Portal at developer.riotgames.com and sign in with your Riot account.
2. Copy the development API key shown on the dashboard into the API Key box; use the regenerate button there if it has expired.
3. Enter your Riot ID, pick the region your account plays on, then click **Check**.

A development key stops working after 24 hours and has to be regenerated each time.
For a key that does not expire, use Register Product on the portal to apply for a personal key; Riot reviews personal and production applications separately.
Check resolves the Riot ID to your account and shows its name on the status card; if the account is not found, the card says so and asks you to check the Riot ID and the selected region.
Editing any of the three fields clears the verified state, so run Check again after a change.

## Settings

- **Riot ID**: your in-game name and tag, for example Faker and KR1; the tag is the part after the # on your profile (empty).
- **Region**: the region your account plays on, chosen from Riot's sixteen regions (NA — North America).
- **API Key**: the key from the developer portal (empty).

## Notes

- Refreshes need a working key; an expired development key makes them fail until you regenerate it and Check again.
- There is no friends support for Riot.
