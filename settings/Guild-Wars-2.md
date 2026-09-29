Guild Wars 2 reads achievement definitions and your account's progress from ArenaNet's official API using a personal API key; read this page to create the key and verify it with Check.
The Enable this platform switch at the top of the page turns Guild Wars 2 tracking on or off.

## Which games it covers

- A game whose title starts with Guild Wars 2 or GW2, which includes expansion-suffixed entries such as Guild Wars 2: Secrets of the Obscure and tolerates the trademark sign in the Steam title; the original Guild Wars is not matched.
- Any other game given a Guild Wars 2 platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab; the override takes no value.
- Achievements belong to the account, so one key covers every character.

## Sign in

There is no browser sign-in; you create a key on your ArenaNet account page and paste it here.

1. Open account.arena.net/applications and sign in with your Guild Wars 2 account.
2. Create a new key and tick progression, leaving everything else unticked.
3. Copy the key into the API Key box and click **Check**, which confirms the key and shows your account name on the status card.

The key needs the account and progression permissions; account is granted to every key automatically, and progression is the only one the plugin uses.
A key without progression still authenticates but can read no achievement data, and because permissions cannot be added to an existing key, the fix is to create a new key with progression ticked.

## Settings

- **API Key**: the personal key from account.arena.net; it is stored in the plugin settings and sent only to the Guild Wars 2 API (empty).

## Notes

- Progress made while the game runs is tracked live, so tier climbs and unlocks show up during play.
- The Guild Wars 2 API records no unlock time and publishes no completion rates, so these achievements show no unlock date and no rarity.
- Multi-tier achievements become one entry per tier, named with the threshold that tier is earned at, and categories render as a group and category tree such as Raids > Spirit Vale.
- Names and descriptions follow the plugin's Language setting for English, Spanish, German, French and Chinese and fall back to English otherwise.
- Editing the key clears the resolved account, so run Check again after a change; the first refresh after a game patch is slower because the achievement catalog is re-read.
