# Asterelle

Asterelle is a desktop app for running research with AI assistants on your own computer.

## Download

Get the latest version from [Releases](https://github.com/kisbi3/asterelle-releases/releases/latest).

### Windows 10 / 11 (64-bit)

1. Download `Asterelle-Setup.exe`.
2. Run it and approve the administrator prompt. Asterelle is installed in `C:\Program Files\Asterelle`, with a Start menu entry and a desktop icon.
3. The app is not code-signed yet, so Windows SmartScreen may warn you. Choose "More info" and then "Run anyway".

To remove it, use Settings › Apps › Installed apps › Asterelle › Uninstall. Your research data is kept.

### Linux (Ubuntu 22.04 or newer, x64)

```sh
tar -xzf Asterelle-linux-x64.tar.gz
sh install.sh
```

On Ubuntu 24.04 the installer asks for your password once, to allow the app's sandbox. Asterelle is installed in `~/.local/share/asterelle-app` with a menu entry. To remove it, run `sh ~/.local/share/asterelle-app/uninstall.sh`. Your research data is kept.

### Android (7.0 or newer)

1. Download `Asterelle-Android.apk` on the phone.
2. Open it and allow installs from this source when Android asks.
3. Connect the phone to your computer's Asterelle from the app.

From version 0.0.254 on, the phone app finds new versions itself: Settings › App update. On Android 7.0 and 7.1.0, install a newer app the same way as the first one. Your settings are kept.

## Updates

Every app checks this page for new versions and asks before it updates.

Coming from 0.0.253 or older:

- **Computer:** these versions do not find updates while they are connected to a remote computer. Disconnect once, then choose Settings › Check for updates.
- **Phone:** install `Asterelle-Android.apk` from the latest release once by hand.

`SHA256SUMS` lists the checksum of every file in a release.
