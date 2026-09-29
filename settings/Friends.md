## What this tab does

The Friends tab is where you build and manage the list of friends whose achievements the plugin tracks, across every provider that supports friends.
It collects friends discovered automatically from your connected platforms, lets you add friends by hand, and gives you one table to rename, ignore, remove, merge, and fine-tune each person.
Friend achievement tracking as a whole is turned on with the friends features toggle on the [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) pages; this tab controls who is tracked and how.

## Auto-discover friends

The Auto-discover friends section decides which platforms may populate the list for you.
A checkbox appears for each platform that can supply a friend roster, currently Steam and RetroAchievements, with RetroAchievements available once you are signed in to it.
Check the platforms you want to pull from, then use Refresh Friends List to fetch the current roster from those platforms and update the table.
This is a roster-only refresh: it pulls the list of friends and their names and avatars, not their games or achievements.

The plugin also caches your own avatar for each platform that supports friends, currently Steam, RetroAchievements, and Exophase, stored beside the friend avatars and used by the compare view on the achievement grids to show your side of a comparison.
Steam reads it from the profile page of the account resolved from the [Steam settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Steam), RetroAchievements derives it from the configured username without an extra request, and Exophase reads it from your own Exophase profile page.
Refresh Friends List always re-fetches it, so it is what picks up a changed profile picture; an ordinary friend refresh only fetches it once, to fill in a missing avatar, and there is no separate schedule or expiry for it.
If the fetch fails or the platform is not signed in, the friend refresh still completes normally and you are simply left without a cached avatar for that platform.

Use Exophase for Steam friend ownership adds missing Steam games from a friend's merged Exophase profile when the plugin works out which Steam games that friend owns.
It is only available when the Exophase provider is enabled.

## Include unowned games in refresh

Include unowned games in refresh controls whether friend refreshes are allowed to scan games you do not own yourself, and it is off by default.
While it is off, the Full friend-refresh scope is hidden everywhere in the plugin and every friend refresh only covers games in your own library; Full requests coming from the UI, a per-friend refresh, or a scheduled run are clamped down to the Shared scope.
Turn it on to let Full refreshes reach into a friend's whole library and surface achievements for games you have never owned.
With it on, the Recent scope also picks up unowned games a friend has played since the last refresh, so day-to-day Recent runs keep unowned achievements current without needing a Full pass.

## Add manual friend

The Add manual friend section lets you track someone who is not in any auto-discovered roster.
Type their Exophase username into the box and click Add.
The friend is added to the list and their Exophase roster is fetched so their data is ready to refresh.

## The friends list

The table at the bottom lists everyone being tracked, whether active or ignored, one row per person.
A search box sits above the table; type any part of a name, nickname, provider, or account id and the list narrows to the matching people, which makes it easier to find the two accounts of one person before merging them.
The search is case-insensitive and only filters the view, so it does not change who is tracked.
Favorites are pinned to the top and ignored friends sort to the end, and the hint above the table is a reminder that ignoring a friend skips them during refreshes.

The selection column has a checkbox on each row plus a select-all checkbox in its header that ticks or clears every row currently visible under the search filter.
Selected rows are the target of the Merge Selected and Ignore Selected buttons below the table.

The Favorite column has a checkbox per person that pins that person ahead of everyone else in the friend lists.
Marking someone favorite moves them to the top of the Friends overview grid under every sort column and direction, the theme's dynamic friend bindings, and the View Friends Achievements friend picker.
Favorites can also be toggled from a friend row's right-click menu, where **Add to Favorites** or **Remove from Favorites** appears in both the Friends overview grid and the Friends' Achievements window.
Toggling a merged person from the menu applies to all of their accounts, and favorited friends are marked with a star.
For a merged person the favorite applies to the whole person, and it is remembered per friend.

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

The Skip Full Scans column has a checkbox per person and is only visible while Include unowned games in refresh is enabled.
Ticking it stops scans from discovering new unowned games for that friend: Full scans skip their unowned games entirely, and Recent scans stop adding new unowned games, while unowned games already tracked still update in Recent scans.
Games in your own library always refresh normally, and explicitly refreshing that friend from the right-click menu still runs a real Full scan.
For a merged person the checkbox applies to all of their accounts as a unit.

The Remove column removes an account, and is only available for friends you added manually.
Auto-discovered friends cannot be removed here; ignore them instead.

## Merging and unmerging accounts

If the same person exists on more than one platform, you can join their accounts into a single row.
Tick the selection checkbox on two or more friends from different platforms, then click Merge Selected.
Merging requires at least two friends from different platforms; a merged person keeps a shared nickname and a chosen avatar and shows all their accounts together.
Use Unmerge on a merged row to split it back into separate friends.

Next to Merge Selected is a single Ignore Selected button that ignores every selected person at once, with the same effect as ticking their per-account Ignore boxes: they are skipped during refreshes and their cached achievement data is deleted.
When most of the selected rows are already ignored the button reads Un-ignore Selected instead and clears the flag, and the freed friends are re-fetched on the next refresh.
Neither action asks for confirmation.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Refresh Friends List only updates the roster; it does not scan games or achievements.
- With Include unowned games in refresh off, the Full scope is hidden and friend refreshes stay limited to games you own; with it on, Recent refreshes also cover unowned games friends have played recently.
- Skip Full Scans only stops the discovery of new unowned games; library games always refresh, unowned games already tracked still update in Recent scans, and refreshing that friend directly still runs a real Full scan.
- Use Exophase for Steam friend ownership needs the Exophase provider enabled before it does anything.
- Remove is limited to manually added friends; ignore auto-discovered friends you no longer want scanned.
- The search box and the header select-all act only on the visible list; select-all ticks or clears just the rows matching the current search.
- Ignore Selected deletes the selected friends' cached achievement data just like the per-account Ignore checkbox; un-ignoring only clears the flag and the data returns on the next refresh.
