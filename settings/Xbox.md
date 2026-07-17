## What This Tab Does

The Xbox tab manages the Microsoft account sign-in for Xbox Live data and includes the optional smaller-icon download mode.

## Options

- **Enable this platform**: Turns Xbox scanning on or off.
- **Xbox auth card**: Shows whether the current Xbox session is valid.
- **Sign in**: Starts the Microsoft account sign-in flow.
- **Sign out**: Clears the stored Xbox session.
- **Use Exophase for Metadata**: Keeps native achievement data but uses Exophase to fill missing metadata. This requires Exophase authentication.
- **Download Smaller Icons**: Requests lower-resolution Xbox icons to reduce image download cost.

## Common Setup Flow

1. Enable the provider.
2. Click **Sign in** and finish the Microsoft account flow.
3. If Xbox artwork is slow on your setup, enable **Download Smaller Icons**.
4. Run a refresh after the auth card verifies.

## Related Docs

- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- The smaller-icon option only changes artwork download behavior. It does not change achievement coverage or matching logic.
- Exophase metadata requires [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) to be authenticated.






