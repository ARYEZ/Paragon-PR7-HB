# Changelog

## 0.1.6

- **The header shows the PR7-HB mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 0.1.5

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 0.1.4

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.1.3

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.1.2

- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 0.1.1

- The family's list knows the newest apps (PR7-HB, PR7-FS, PR7-AR, PR7-WM), so links between apps and Check for Updates find them.

## 0.1.0

- First release: a video converter that works the way HandBrake works, running the official HandBrakeCLI 1.11.2.
- Open a file, a disc folder or a folder of videos; titles, chapter / seconds / frames ranges.
- HandBrake's built-in presets, read from the engine itself (hardware ones only when this machine has the encoder),
  and your own: save, default, import, export, all in HandBrake's own file format.
- The seven tabs: Summary, Dimensions, Filters, Video, Audio, Subtitles, Chapters.
- The queue: progress, pause, stop, retry, activity logs, When done.
- Preview frames with the crop shown, and a 15-second live preview played in PR7-M.
- One finish for the whole family (OBSIDIAN / AURORA), Check for updates, and PR7-U knows it.
