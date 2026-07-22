## What this tab does

The Friends tab is where you build and manage the list of friends whose achievements the plugin tracks, across every provider that supports friends.
It collects friends discovered automatically from your connected platforms, lets you add friends by hand, and gives you one table to rename, ignore, remove, merge, and fine-tune each person.
Friend achievement tracking as a whole is turned on with the friends features toggle on the [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) pages; this tab controls who is tracked and how.

## Auto-discover friends

The Auto-discover friends section decides which platforms may populate the list for you.
A checkbox appears for each platform that can supply a friend roster, currently Steam and RetroAchievements, with RetroAchievements available once you are signed in to it.
Check the platforms you want to pull from, then use Refresh Friends List to fetch the current roster from those platforms and update the table.
This is a roster-only refresh: it pulls the list of friends and their names and avatars, not their games or achievements.

Use Exophase for Steam friend ownership adds missing Steam games from a friend's merged Exophase profile when the plugin works out which Steam games that friend owns.
It is only available when the Exophase provider is enabled.

## Include unowned games in refresh

Include unowned games in refresh controls whether friend refreshes are allowed to scan games you do not own yourself, and it is off by default.
While it is off, the Full friend-refresh scope is hidden everywhere in the plugin and every friend refresh only covers games in your own library; Full requests coming from the UI, a per-friend refresh, or a scheduled run are clamped down to the Shared scope.
Turn it on to let Full refreshes reach into a friend's whole library and surface achievements for games you have never owned.

## Add manual friend

The Add manual friend section lets you track someone who is not in any auto-discovered roster.
Type their Exophase username into the box and click Add.
The friend is added to the list and their Exophase roster is fetched so their data is ready to refresh.

## The friends list

The table at the bottom lists everyone being tracked, whether active or ignored, one row per person.
Ignored friends sort to the end, and the hint above the table is a reminder that ignoring a friend skips them during refreshes.

The Name column shows the friend's avatar next to an editable name box.
Type a nickname to override the display name; leave it empty to fall back to the account's own name, which is shown faintly as a placeholder.

The Accounts column lists the linked accounts for that person, each with its provider and account name.
A single friend usually has one account, but a merged person shows all of theirs together.

The Avatar column offers one radio button per account so you can pick which account's picture represents the person.

The Platform column applies to Exophase accounts, where a button opens a list of platform groups you can check to choose which platforms that Exophase account contributes.
Accounts from other providers show their fixed platform and the selector is disabled.
When an Exophase account is merged with a Steam or RetroAchievements account, the matching platform is disabled on the Exophase side so the same games are not counted twice.

The Ignore column has a checkbox per account.
Ignoring an account skips it during refreshes and clears its cached data; the row stays in the table so you can clear the checkbox later to bring it back.

The Remove column removes an account, and is only available for friends you added manually.
Auto-discovered friends cannot be removed here; ignore them instead.

## Merging and unmerging accounts

If the same person exists on more than one platform, you can join their accounts into a single row.
Tick the selection checkbox on two or more friends from different platforms, then click Merge Selected.
Merging requires at least two friends from different platforms; a merged person keeps a shared nickname and a chosen avatar and shows all their accounts together.
Use Unmerge on a merged row to split it back into separate friends.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Refresh Friends List only updates the roster; it does not scan games or achievements.
- With Include unowned games in refresh off, the Full scope is hidden and friend refreshes stay limited to games you own.
- Use Exophase for Steam friend ownership needs the Exophase provider enabled before it does anything.
- Remove is limited to manually added friends; ignore auto-discovered friends you no longer want scanned.
