# Packaging and releases

## Build a .deb package

```bash
npm run tauri build -- --bundles deb
# → target/release/bundle/deb/DeskNotes_<version>_amd64.deb
sudo apt install ./target/release/bundle/deb/DeskNotes_<version>_amd64.deb
```

The package declares its runtime libraries (`libwebkit2gtk-4.1-0`, `libgtk-3-0`), so
apt installs anything missing. Test it on a clean system (for example a GNOME Boxes
virtual machine) before publishing.

## AppImage
`npm run tauri build -- --bundles appimage`. Its bundling tool downloads helper
programs from GitHub during the build.

## Releases (planned)
- CI must pass; a beta is published first; the previous release stays downloadable.
- Updates without breaking data: versioned migrations, automatic backup before an
  upgrade, and a newer database is never opened by an older app.
- Delivery options under discussion: Flathub, or signed GitHub Releases with an
  opt-in update check (off until you agree, since DeskNotes makes no network requests
  by default).
