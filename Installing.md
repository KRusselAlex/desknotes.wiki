# Installing DeskNotes

No release has been published yet. When it is, download `DeskNotes_<version>_amd64.deb`
from the [releases page](https://github.com/KRusselAlex/desknotes/releases) and run:

```bash
sudo apt install ./DeskNotes_<version>_amd64.deb
```

## How big is it?

- DeskNotes itself: about **10 MB** installed (a 4.7 MB download).
- It uses WebKitGTK and GTK. A normal Ubuntu desktop already has them, so nothing else
  is installed. On a minimal system without a desktop, `apt` adds them automatically
  (about 130 MB to download) — those libraries are shared with other apps.

You never need Rust, Node.js or developer packages to *use* DeskNotes.

## Running from source today

Follow [[Development setup|Development-Setup]], then `npm run tauri dev`.

## Uninstalling

`sudo apt remove desk-notes` removes the app. Your notes stay in
`~/.local/share/io.github.krusselalex.desknotes/` until you delete that folder.
