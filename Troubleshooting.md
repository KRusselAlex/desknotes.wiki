# Troubleshooting

## Notes don't keep their position, or "always on top" does nothing (Wayland)
On GNOME Wayland, apps are not allowed to place their own windows or keep them on
top. DeskNotes therefore runs its windows through XWayland by default, which supports
both. If you started it with `DESKNOTES_BACKEND=wayland`, positions and always-on-top
are not available. Background: [ADR-0002](https://github.com/KRusselAlex/desknotes/blob/main/docs/adr/0002-xwayland-on-linux-wayland.md).

## Notes look slightly blurry
XWayland windows can look soft with *fractional* display scaling (for example 125 %).
Integer scaling (100 %, 200 %) is sharp.

## "The notes database could not be opened"
Your notes are not deleted. Check the folder in [[Privacy and data|Privacy-and-Data]]
for disk space and permissions. A database from a *newer* DeskNotes is left untouched
on purpose; update DeskNotes instead.

## A note says "Not saved"
Your text is still in that window. Press Retry. If it keeps failing, copy the text
somewhere safe and report the problem (without the note's content).

## Memory use with many notes
Each open note currently uses its own web engine process (about 80 MiB). Hiding notes
you don't need frees that memory. Reducing this is planned for Milestone 2.

## Reporting a bug
Use the [issue form](https://github.com/KRusselAlex/desknotes/issues/new/choose).
Security problems: see [SECURITY.md](https://github.com/KRusselAlex/desknotes/blob/main/SECURITY.md).
