## Goal

Move your data and theme setup forward without doing the hard parts by hand first.

## Recommended Order

1. Install the current release of Playnite Achievements.
2. Open [Manual settings](../settings/Manual.md) and import legacy manual links first if you used manual tracking before.
3. Open [Theme Migration](../settings/Theme-Migration.md) and run the least invasive migration mode that gets you moving.
4. Restart Playnite.
5. Run refreshes and spot-check a few games in [Game Options](../Game-Options.md).

## Picking A Migration Mode

- **Limited Migration** is the safe first pass when you mostly want references updated and do not want a control rewrite yet.
- **Full Migration** is the more direct option if you want to move onto the modern native surface.
- **Custom Migration** is for mixed cases where some parts of the theme are ready to modernize and others are not.

## Data Notes

- Legacy manual-link import is add-only.
- Theme migration makes backups before it writes.
- Per-game tools such as capstones, categories, custom order, and overrides live inside this plugin once you move over.

## Related Docs

- [Theme Migration settings](../settings/Theme-Migration.md)
- [Theme bindings index](../Theme-Bindings.md)
- [Manual settings](../settings/Manual.md)

## Gotchas

- Do the manual-link import before a large rebuild if you want the importer to have the best chance of matching old data.
- Restart after migration. Theme changes are not something to judge mid-session.



