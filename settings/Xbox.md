## What this tab does

The Xbox tab manages the Microsoft account sign-in for Xbox Live data and includes an optional smaller-icon download mode.

## Options

- **Enable this platform**: Turns Xbox scanning on or off.
- **Sign in**: Starts the Microsoft account sign-in.
- **Sign out**: Clears the stored Xbox sign-in.
- **Download Smaller Icons**: Requests 128px Xbox icons instead of full resolution. Enable this if Xbox icon downloads are slow.
- **Use Exophase for Metadata**: Keeps native achievement data but fills missing metadata from Exophase. This requires an Exophase sign-in.

The status area next to the sign-in buttons shows whether the current Xbox sign-in is valid.

## Game matching and icons

PC and Xbox Game Pass games match the Xbox provider: games from the Xbox library plugin, games whose platform name contains "Game Pass" (which covers games imported by third-party Game Pass importers), and games whose library source is named Xbox, Xbox Game Pass, or Microsoft Store.
Xbox achievement icons are cropped to a centered square after download, because Xbox achievement art is not always square; existing cached icons that are not square are also normalized when the icon cache is repopulated during a refresh.

## Common setup flow

1. Enable the platform.
2. Click **Sign in** and finish the Microsoft account sign-in.
3. If Xbox artwork is slow on your setup, enable **Download Smaller Icons**.
4. Run a refresh once the status area confirms the sign-in.

## Related docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The smaller-icon option only changes artwork downloads. It does not change which achievements are found or how games are matched.
- Exophase metadata requires the [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) to be signed in.


