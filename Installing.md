# Installing DeskNotes

No release has been published yet. Packages arrive with Milestone 2.

## Planned packages

| Package | Systems | What you do |
|---|---|---|
| `.deb` | Ubuntu, Debian | `sudo apt install ./DeskNotes_<version>_amd64.deb` — apt installs the libraries it needs (WebKitGTK, GTK) automatically |
| AppImage | most Linux distributions | make the file executable and run it; nothing else to install |
| Windows and macOS | later | only after they are built and tested on those systems |

You never need Rust, Node.js or developer packages to *use* DeskNotes.

## Running from source today

Follow [[Development setup|Development-Setup]], then `npm run tauri dev`.

## Uninstalling

`sudo apt remove desk-notes` removes the app. Your notes stay in
`~/.local/share/io.github.krusselalex.desknotes/` until you delete that folder.
