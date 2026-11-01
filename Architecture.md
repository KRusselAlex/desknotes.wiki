# Architecture

A modular monolith in three layers ([ADR-0001](https://github.com/KRusselAlex/desknotes/blob/main/docs/adr/0001-modular-monolith-with-pure-rust-core.md)):

| Layer | Path | Role |
|---|---|---|
| Core | `crates/desknotes-core` | Pure Rust: models, validation, SQLite migrations and repository. No GUI dependency; tested anywhere. |
| Desktop adapter | `src-tauri` | Tauri commands, one window per visible note, geometry persistence, platform code. |
| Interface | `src` | React + TypeScript screens shared by every operating system. |

Key rules:
- All SQL lives in the core. The webview calls named commands only, and Rust validates
  every input ([ADR-0003](https://github.com/KRusselAlex/desknotes/blob/main/docs/adr/0003-sqlite-behind-native-commands.md)).
- Note content is validated Tiptap JSON with an allowlist, never HTML
  ([ADR-0004](https://github.com/KRusselAlex/desknotes/blob/main/docs/adr/0004-rich-text-as-validated-json.md)).
- Windows are created only by Rust. A note window saves before it hides, archives or
  is trashed; quitting waits for every note to confirm it saved.
- Platform specifics stay in `src-tauri/src/windows` and `src-tauri/src/platform`.

Full design: [docs/design.md](https://github.com/KRusselAlex/desknotes/blob/main/docs/design.md).
