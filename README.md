# Jbezolstrap

A Roblox launcher for Windows by **jbezol**, built on top of [Fishstrap](https://github.com/fishstrap/fishstrap) (which is a fork of [Bloxstrap](https://github.com/bloxstraplabs/bloxstrap)).

## Features
- Everything Fishstrap has: FPS unlocker, FastFlag editor, Discord rich presence, server region display, custom mods (fonts, sounds, cursors), multi-instance and more
- Installs and **auto-updates Roblox by itself** every time you launch
- **Jbezolstrap Modern** launch window: rounded, translucent, light/dark aware, with smooth animations (the default style; change it in Settings → Appearance)
- Updates itself from this repo's GitHub Releases

## Download
Grab `Jbezolstrap.exe` from the [Releases](https://github.com/jordanbeadle1-coder/Jbezolstrap/releases) page. Requires Windows 10 or newer and the .NET 6 Desktop Runtime.

## Releasing a new version
1. Bump `<Version>` and `<FileVersion>` in `Bloxstrap/Bloxstrap.csproj`
2. Push a tag like `v1.0.1`. GitHub Actions builds `Jbezolstrap.exe` and publishes the release, and installed copies will offer the update.

## Credits
Jbezolstrap is based on Fishstrap by returnrqt and Bloxstrap by pizzaboxer and contributors, both MIT licensed. See `LICENSE` and `LICENSE.Bloxstrap`. Not affiliated with Roblox Corporation.
