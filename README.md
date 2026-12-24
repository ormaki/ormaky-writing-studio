# ormaky writing studio

Windows desktop writing application.

## Download

Download the latest installer from Releases:

- [ormaky writing studio v1.2.0](https://github.com/ormaki/ormaky-writing-studio/releases/tag/v1.2.0)
- Installer: `ormaky-writing-studio-1.2.0-setup.exe`
- SHA-256: `C7889E1DEB45607348E9A4C3990EE45EF07473847AEC3CE228D4A6528FDD92F7`

The installer is per-user, creates Desktop and Start Menu shortcuts, and keeps writing data in `%LOCALAPPDATA%\WritingStudio` across upgrades and uninstall.

## Update feed

Set `updateFeedUrl` in `%LOCALAPPDATA%\WritingStudio\preferences.json` to a trusted HTTPS JSON manifest compatible with `update-manifest.example.json`. Run “检查更新” from the command palette.