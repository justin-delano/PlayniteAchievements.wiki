## What this tab does

The Guild Wars 2 tab reads achievement definitions and your account's progress from ArenaNet's official API and attaches them to the Guild Wars 2 entry in your Playnite library.

Achievements in Guild Wars 2 belong to the account rather than to a character or a client, so one configured key covers everything. A game counts as Guild Wars 2 when its title matches that name, which tolerates the registered-trademark sign the Steam entry carries in its title and matches expansion-suffixed entries such as "Guild Wars 2: Secrets of the Obscure". The original Guild Wars is deliberately not matched. You can also force a specific game through this provider with a per-game override in [Manage Achievements -> Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides); the override is presence-only, since there is no per-game Guild Wars 2 identifier to enter.

There is no browser sign-in and no OAuth flow. You create a personal API key on your ArenaNet account page and paste it into this tab.

## Options

- **Enable this platform**: Turns Guild Wars 2 tracking on or off.
- **API Key**: The personal API key created at [account.arena.net/applications](https://account.arena.net/applications). It is stored in the plugin settings and sent only to `api.guildwars2.com`.
- **Check**: Confirms the key against the API and resolves the account name. The status line above reports the outcome.

## Key permissions

The key needs the **progression** permission, and that is the only one this plugin uses. **account** is granted to every key automatically and is not a tickbox.

Grant nothing else. The permissions are independent, so a key limited to progression cannot read your wallet, inventory, characters or trading post history even though the same account exposes them to a key that asks.

A key without **progression** is still a valid key, and it authenticates, but it can read no achievement data at all. The check treats that as its own state rather than as a rejected key and reports that the key lacks the progression permission. There is no way to add a permission to an existing key, so create a new one with progression ticked.

## Key status

The status card reflects the last check:

- Before any check it reads waiting for check, and it resets to that whenever you edit the key.
- **Checking authentication...** shows while a check is running.
- On success it reads authenticated as your account name, in `Player.1234` form.
- **The key is valid but lacks the progression permission. Create a new key with progression ticked.** means the key works but cannot read achievements.
- Not authenticated means the key itself was rejected, which includes a key that has been deleted on the ArenaNet side.
- **Authentication check failed. Retry.** means the check never completed, so nothing is known about the key yet. This is a network or API-side problem.

## Common setup flow

1. Enable the platform.
2. Open [account.arena.net/applications](https://account.arena.net/applications) and sign in with your Guild Wars 2 account.
3. Create a new key and tick **progression**. Leave the rest unticked.
4. Copy the key into the API Key box.
5. Select **Check** to confirm the key resolves to your account.
6. Refresh your Guild Wars 2 game.

## What the import looks like

Guild Wars 2 has an unusually large achievement set, and it is presented differently from a typical storefront's.

Multi-tier achievements become one entry per tier, named with the threshold that tier is earned at, for example "Slayer (10)" and "Slayer (1,000)". About 2,061 of the game's 6,879 achievements are multi-tier, and the longest ladder has 42 tiers. A tier is the only all-or-nothing unit in the game's own model, so a tier climb reads here as an ordinary locked-to-unlocked transition, and the tiers above the one you have reached show your running total as progress toward their own threshold.

A full refresh therefore produces about 13,067 entries for the single game, by far the largest set the plugin handles for one game. The first refresh is noticeably slower than later ones because the achievement catalog has to be paged in.

Categories render as a two-level tree, group then category, such as "Raids > Spirit Vale", using the game's own 19 groups and 355 categories. The Historical group is classified as Unobtainable, Collections as Collectable, and the PvP and WvW groups as Multiplayer. Daily and other rotating achievements are included.

Achievement names and descriptions follow the plugin's global language for English, Spanish, German, French, and Chinese, which are the five languages the API serves. Any other language falls back to English.

## Related docs

- [Manage Achievements: Overrides](https://github.com/justin-delano/PlayniteAchievements/wiki/Overrides)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Guild Wars 2 records no unlock time for any achievement, so Guild Wars 2 achievements show no unlock date, and anything that orders by unlock date does not order them meaningfully.
- Guild Wars 2 publishes no global completion rates, and no third-party source carries them, so Guild Wars 2 achievements show no rarity percentage and no meaningful rarity tier.
- A key that validates is not enough on its own; without the progression permission a refresh reads no achievements.
- Changing the key clears the resolved account, so run **Check** again after any edit.
- The achievement catalog is cached on disk under the plugin's user data folder as `gw2/catalog-<language>.json`, one file per language. It is re-paged only when the game's build id changes, so repeat refreshes are fast and a patch day is the only thing that makes one slow again.
- Most achievements carry no art of their own; those entries use their category's icon, so different achievements in one category share an image.
