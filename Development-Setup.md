# Development setup

## Ubuntu (recommended)

```bash
git clone https://github.com/KRusselAlex/desknotes.git && cd desknotes
scripts/setup-ubuntu.sh            # installs what is missing, then checks the build
npm run tauri dev                  # run the app
```

`scripts/setup-ubuntu.sh --check` only reports what is missing.
Pinned versions: Rust in `rust-toolchain.toml`, Node.js in `.nvmrc`. CI uses the same.

## Do I need Docker?
No. DeskNotes is a desktop app that needs your display, WebKitGTK and XWayland, so it
is developed directly on Linux. Useful alternatives:
- **GNOME Boxes** (a free virtual machine) to test installing on a clean Ubuntu.
- **distrobox** to try other distributions while still seeing their windows.
- **GitHub Actions** already builds every pull request on a fresh Ubuntu.

## Everyday commands

```bash
npm test && npm run lint && npm run typecheck
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## Previewing screens without the desktop app
`npm run dev`, then open `http://localhost:1420/preview.html?w=manager` or
`?w=note&id=a2`. It runs the real screens with a fake in-memory database.

## Checking changes in the real app
`scripts/verify/` drives the app with simulated input and isolated test data. See the
[verification report](https://github.com/KRusselAlex/desknotes/blob/main/docs/testing/m1-verification.md).

More: [CONTRIBUTING.md](https://github.com/KRusselAlex/desknotes/blob/main/CONTRIBUTING.md).
