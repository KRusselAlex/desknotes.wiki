# Your data and privacy

- DeskNotes makes **no network requests**. No account, analytics, telemetry or ads.
- All notes live in one SQLite file:
  `~/.local/share/io.github.krusselalex.desknotes/desknotes.db`.
- Before a database upgrade, a copy is saved in the `backups/` folder next to it.
- Note text is stored as structured data (Tiptap JSON), never as web pages. Links are
  limited to web and e-mail addresses.
- Window titles always read "DeskNotes", so note text never appears in the task
  switcher.

## About the privacy lock (coming in Milestone 3)
The PIN lock will hide notes from someone looking at your unlocked screen. It does
**not** encrypt the notes file: anyone who can read your user files can read your
notes. Use full-disk encryption to protect data at rest.

## Deleting
"Move to trash" can be undone. "Delete permanently" removes the note from the
database. Older copies may remain in `backups/` until you delete them.
