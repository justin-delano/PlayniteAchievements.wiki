The Friends tab builds the list of friends whose achievements the plugin tracks and sets how their accounts are discovered, named, merged, and scanned; read it if you use friends features.
Friends features are turned on with **Enable Friends Features** on the General tab's General page, and this tab is hidden while that is off.
How friends, favorites, and comparisons appear in the windows is covered on [Friends Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends-Overview).

## Settings above the table

- **Refresh Friends List**: fetches the current roster, names, and avatars from the auto-discover platforms; it does not scan games or achievements.
- **Auto-discover friends**: one checkbox per platform that supplies a friend roster, Steam and RetroAchievements; each is available only while that platform can provide its roster (both on).
- **Use Exophase for Steam friend ownership**: adds missing Steam games from a friend's merged Exophase profile when working out which Steam games they own (off; usable only while Exophase is enabled).
- **Include unowned games in refresh**: lets Full friend refreshes scan games you do not own; while off, the Full scope is hidden and friend refreshes cover only games in your library (off). See [Refreshing](https://github.com/justin-delano/PlayniteAchievements/wiki/Refreshing).
- **Friend name display**: **Profile name**, **Nickname**, or **Profile name (nickname)**, combining the platform profile name with the nickname you gave the friend on the platform; a rename typed in the table always takes priority (Profile name (nickname)).
- **Add manual friend**: type an Exophase username and click **Add** to track someone no roster supplies.

## Buttons under the table

- **Merge Selected**: joins the selected rows into one person; it needs at least two selected accounts, each from a different platform.
- **Ignore Selected**: ignores every selected person; when most of the selection is already ignored it reads **Un-ignore Selected** and clears the flag instead. Neither asks for confirmation.
- **Skip Full Scans**: sets or clears Skip Full Scans on every selected person (shown only while Include unowned games in refresh is on).
- **Search Friends**: filters the visible rows by name, nickname, platform, or account id; the header select-all acts on the visible rows only.

## The friends table

The table lists everyone being tracked, active or ignored, one row per person.

- **Select**: a checkbox per row, with a select-all checkbox in the header.
- **Favorite**: pins the person ahead of everyone else in the friend lists.
- **Name**: the avatar and an editable nickname box; leave it empty to use the account's own name.
- **Accounts**: the linked accounts, each with its platform and account name.
- **Primary**: radio buttons shown only on merged rows, picking the account whose avatar and name represent the person.
- **Platform**: for Exophase accounts, a picker of the platforms that account contributes; other accounts show their fixed platform.
- **Ignore**: a checkbox per account; ignoring skips the account during refreshes and clears its cached data, and the row stays so you can bring it back later.
- **Skip Full Scans**: a checkbox per person (shown only while Include unowned games in refresh is on); it stops scans from discovering new unowned games for that friend, while library games always refresh, unowned games already tracked still update in Recent scans, and refreshing the friend directly still runs a Full scan. It applies to all accounts of a merged person.
- **Unmerge**: splits a merged row back into separate friends.
- **Remove**: deletes a manually added account that is not part of a merge; auto-discovered friends cannot be removed, so ignore them instead.

See also [Exophase](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) and [Troubleshooting](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting).
