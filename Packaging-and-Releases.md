# Packaging and releases

## Build a .deb package

```bash
npm run tauri build -- --bundles deb
# → target/release/bundle/deb/DeskNotes_<version>_amd64.deb
sudo apt install ./target/release/bundle/deb/DeskNotes_<version>_amd64.deb
```

The package declares its runtime libraries (`libwebkit2gtk-4.1-0`, `libgtk-3-0`), so
apt installs anything missing. It was tested on a bare Ubuntu 24.04 container: all
libraries resolve, the app starts, and `apt remove desk-notes` removes it.

## AppImage

Built only in CI by the **Packages** workflow (its tool downloads helper programs).
Pull requests that change packaging get the `.deb` and AppImage as workflow artifacts.
Tested on Ubuntu 24.04 with GTK and graphics libraries but no WebKitGTK: it starts.

## Releasing

1. Set the same version in `src-tauri/tauri.conf.json`, `Cargo.toml` and `package.json`,
   and update `CHANGELOG.md`.
2. Merge, then push a tag such as `v0.2.0`.
3. The **Packages** workflow runs the tests, builds the `.deb`, the AppImage and a
   `SHA256SUMS` file, and creates a **draft** release.
4. Review the draft and click **Publish release**.

## Planned
- Updates without breaking data: versioned migrations, automatic backup before an
  upgrade, and a newer database is never opened by an older app. Delivery options:
  Flathub, or signed GitHub Releases with an opt-in update check.
