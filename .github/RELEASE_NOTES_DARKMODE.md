Notepad Next that follows your Mac. Set the theme to System and the editor turns dark when your desktop does, and back again, while the application is running. Light and Dark are there when you want the editor to disagree with the rest of your desktop.

The editor surface goes with it, not just the window frame. Line numbers, the fold margin, brace matching, indent guides and the syntax colours all follow. Switching the document language does not put them back.

## What this is

An unofficial build. Upstream is [dail8859/NotepadNext](https://github.com/dail8859/NotepadNext). The dark mode work is [PR #1040](https://github.com/dail8859/NotepadNext/pull/1040) by [@aniro](https://github.com/aniro), rebased onto current master and built for macOS. Nothing else is changed.

| | |
|---|---|
| Base | NotepadNext master plus one commit |
| Architecture | Apple Silicon (arm64) only |
| Qt | bundled, nothing to install |
| Signing | none |
| Theme setting | Preferences, defaults to System |

## Installing

The build is not signed, so macOS will not open it on the first try. Neither are the official NotepadNext downloads.

1. Open the disk image and drag Notepad Next to Applications
2. Open it once. macOS refuses and says it cannot check the app
3. System Settings, then Privacy & Security. Near the bottom is a line about Notepad Next, with an Open Anyway button
4. Click it, then open the app again

That is once per install.

**It replaces the official Notepad Next, it does not sit next to it.** Both carry the same bundle identifier, so whichever starts second hands over to the first and quits. Your settings carry over either way.

Intel Macs cannot run this build.

## Source

Built from the `dark-rebase` branch of this repository, GPL-3.0, same as upstream.
