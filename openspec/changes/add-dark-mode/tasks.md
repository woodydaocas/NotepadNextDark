## 0. Status: stopped 2026-08-30

**Work on this change is stopped.** Not abandoned and not finished: it is handed over. What exists is complete and green. What remains needs Qt-on-macOS knowledge the owner chose not to spend more time acquiring, and the two defects live in #1040's own code, so its author is the right person to take them.

Do not pick this back up as maintenance work. Anyone reopening it should first read the defects in section 3 and the decisions in design.md.

**Delivered**

- #1040 rebased onto current master, squashed to one commit, four conflicts resolved
- A macOS arm64 build running on GitHub Actions, green, producing a dmg
- Two macOS defects located down to the line, plus one unrelated defect in upstream's own release build (Qt 6.5 and AGL)

**Not delivered**

- The two macOS contrast defects, D1 and D2
- A published release. Parked deliberately, see section 5.3
- Verification that System mode renders dark on a dark desktop. Only the light desktop was checked

**Links**

- Upstream PR being carried: https://github.com/dail8859/NotepadNext/pull/1040
- The older attempt, not adopted: https://github.com/dail8859/NotepadNext/pull/411
- The tracking issue since 2023: https://github.com/dail8859/NotepadNext/issues/407
- Fork branch: https://github.com/woodydaocas/NotepadNextDark/tree/dark-rebase
- Green build (run #3, commit `907606f`): https://github.com/woodydaocas/NotepadNextDark/actions/runs/33302170371

The handover comment for #1040 was written and handed to the owner to post. It is not stored in this repository - outgoing text goes to the vault, not into a public fork.

## 1. Get the upstream work onto current master

- [x] 1.1 Clone `dail8859/NotepadNext` and fetch PR #1040 as branch `dark-mode` (`git fetch origin pull/1040/head:dark-mode`)
- [x] 1.2 Squash the six iterative commits of #1040 into one on branch `dark-rebase`
- [x] 1.3 Rebase `dark-rebase` onto `master` (base moved from `3b34c7d`, May 2026, to `c627dea`, Aug 2026 - 55 commits behind)
- [x] 1.4 Resolve the four conflicts
  - [x] 1.4.1 `src/ApplicationSettings.cpp` / `.h` - keep both the new `AutoCompletion` setting and the `Theme` setting
  - [x] 1.4.2 `src/EditorManager.cpp` - keep both `connect()` blocks (autoCompletionChanged, effectiveDarkModeChanged)
  - [x] 1.4.3 `src/dialogs/MainWindow.cpp` - keep master's `[this]` capture, add the `effectiveDarkModeChanged` connect
- [x] 1.5 Confirm the rebased change is still 14 files, +379 / -69

## 2. Build toolchain (macOS ARM64)

- [x] 2.1 Install `cmake`, `ninja`, `qt` via Homebrew (Qt 6.11.1, cmake 4.4.3, ninja 1.13.2)
- [x] 2.2 Configure: `cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=/opt/homebrew/opt/qt`
- [x] 2.3 Build - completes, only warnings pre-existing on master
- [x] 2.4 Confirm `build/src/NotepadNext.app` exists and launches

## 3. Verify on macOS ARM64

Blocked on manual visual confirmation. `screencapture` needs Screen Recording permission that has not been granted, so these are checked by the user looking at the running application, not by an automated capture.

- [x] 3.1 The theme setting exists in Preferences with the three values and applies
- [ ] 3.2 System mode with the desktop in Dark: window chrome, menu bar and tab bar render dark on launch
- [x] 3.3 System mode with the desktop in Light renders the application light, which is correct
- [ ] 3.4 System mode: the **editor surface** is dark with readable syntax colors - open a `.cpp` and a `.lua` file. This is the reported macOS failure mode on #411 (dark title bar, white editor)
- [ ] 3.5 Switch the macOS system appearance while the application runs, in System mode - it follows
- [ ] 3.6 Line numbers, brace matching and indent guides survive a language switch
- [ ] 3.7 Light mode is unchanged from master - no regression for light-mode users

### Defects found on macOS

None of these affect System mode, which is the default every user gets. They are specific to the explicit Light and Dark overrides.

- [ ] D1 **Native style ignores the palette.** `setStyle` is never called anywhere in `src/`, so the active style on macOS is `"macos"` (confirmed with a minimal Qt probe). That style draws several controls natively and ignores `QApplication::setPalette()`, so `QComboBox` and `QSpinBox` in Preferences keep a white background inside a dark dialog. #1040's description calls these "Fusion-derived palettes", but the style is never switched to Fusion.
- [ ] D2 **Disabled text is unreadable.** `MainWindow::applyStyleSheet()` sets `QPalette::Disabled` for `Text` and `ButtonText` only. `WindowText` is not set, and that is the role disabled checkbox and label text uses. The value it does set, `#666666` on `#1E1E1E`, is about 2.6:1 - below any readable threshold even where it applies.
- [ ] D3 **An open dialog does not fully repaint on a live theme switch.** Observed: switching theme with Preferences open left the dialog in the previous appearance while the main window changed.

Ruled out, do not re-investigate: the System mode resolution itself. A probe confirmed `QStyleHints::colorScheme()` reports the desktop scheme and is not affected by a previously set custom palette. An apparent failure here was a stale reading of the desktop appearance on the tester's side, not a defect.

## 4. Fork housekeeping

- [x] 4.1 Initialize OpenSpec and record this change
- [ ] 4.2 Commit the dark mode work and the planning artifacts as separate commits, so the dark mode commit stays cleanly cherry-pickable for upstream

## 5. Upstream

Decided: hand over rather than finish. D1 and D2 need Qt-on-macOS knowledge the owner does not want to spend more time acquiring, and the defects belong to #1040's own code, so its author is the right person to take them.

- [x] 5.1 Draft a comment for PR #1040 reporting the rebase, the working macOS CI build, the AGL finding and defects D1 to D3. Text handed over for manual posting - do not post
- [ ] 5.2 Owner posts it
- [ ] 5.3 Park section 6 (release) until someone fixes D1 and D2. Publishing a build with known contrast defects means fielding the reports for it

## 6. Distribution to other users

Decided: **no code signing**. The owner has no Apple Developer Program membership and will not enroll, so a Developer ID certificate and notarization are out. The build is ad-hoc signed, which is the minimum an arm64 binary needs to run at all. Upstream's own macOS releases are unsigned too, so this is not a worse experience than the official download.

- [x] 6.1 Confirm no signing identity exists and none will be obtained (`security find-identity -v -p codesigning` reports 0)
- [x] 6.2 Build the DMG (`cmake --build build --target dmg`) and confirm macdeployqt bundled the Qt frameworks - 40 Qt frameworks bundled
- [x] 6.3 Confirm the bundle signature is intact after macdeployqt - `codesign --verify --deep --strict` passes, ad-hoc, no re-signing needed
- [x] 6.4 Confirm the bundle is self-contained - copied out of the DMG, launched, loaded its bundled Qt and exited cleanly against the running instance
- [x] 6.5 Repackage the DMG. The `dmg` target names the volume after the build path, so the mounted volume read `:Users:<user>:NotepadNext:build:install:NotepadNext` - it leaks the builder's home path and username. Rebuilt with `hdiutil create -volname "Notepad Next"` plus an `/Applications` symlink for drag-install
- [x] 6.6 Verify the download experience: with `com.apple.quarantine` set, `spctl -a -t exec` reports `rejected`, as expected for an unsigned build. Users reach it through System Settings > Privacy & Security > Open Anyway
- [ ] 6.7 Write install instructions covering the Gatekeeper prompt, to ship in the release notes
- [ ] 6.8 Publish as a GitHub release on the fork, labelled an unofficial build, with the source branch it was built from. The owner publishes; do not post on their behalf

Artifact: `build/NotepadNext-darkmode-v0.14-arm64.dmg`, 41 MB.

## 7. Building the dmg on GitHub Actions

Decided: no local builds shipped by hand. `.github/workflows/fork-release.yml` builds on a macOS runner and uploads the dmg as an artifact. It deliberately stops there - creating and publishing a release is done by hand, so nothing reaches the public without someone clicking Publish. Upstream's `build.yml` is left untouched, both because its release job is gated on the upstream repository and so the dark mode commit stays offerable as a pull request.

- [x] 7.1 Fork the repository (`woodydaocas/NotepadNextDark`), enable Actions, set the default branch to `dark-rebase` so `workflow_dispatch` appears in the UI
- [x] 7.2 Push `dark-rebase` under the owner's private identity, not the work address
- [x] 7.3 First run failed at link time: `ld: framework 'AGL' not found`. Qt 6.5, the version upstream's `build.yml` uses for releases, still declares Apple's AGL framework as a QtGui link dependency; current macOS SDKs no longer ship it. Moved the workflow to Qt 6.10
- [x] 7.4 Second run failed the signature check: `code has no resources but signature indicates they must be present`. Re-sign ad-hoc after macdeployqt and before `hdiutil` - see design.md
- [x] 7.5 Third run green (run #3, 3m26s), built from `907606f` on `dark-rebase`
- [ ] 7.6 Download the artifact, install it on a clean path and confirm it opens through Gatekeeper
- [ ] 7.7 Tag `dark-v0.14` so the dmg carries the version rather than the branch name in its filename

The AGL failure applies to upstream as well: their release workflow pins `QT_RELEASE_VER: 6.5` and runs on `macos-latest`. Worth raising separately from dark mode.

The volume-name leak in 6.5 is a defect in the project's own `dmg` target, not in this change. It is worth reporting upstream separately. It is deliberately not fixed in `cmake/PackagingMac.cmake` here, to keep the dark mode commit clean.

### Constraints on the release

- **arm64 only.** Homebrew Qt is arm64-only, so no universal binary. Intel Macs cannot run it. State this in the release notes.
- **GPL-3.0.** Distributing the binary obliges publishing the corresponding source. Publishing the fork branch alongside the release satisfies this. Keep LICENSE intact and state that the build is modified.
- **Not the official build.** Do not present it as a NotepadNext release. Name it as a fork build and link upstream.
- **Bundle identity is shared with the official app.** Same `CFBundleIdentifier` (`io.github.dail8859.NotepadNext`), same `SingleApplication` key, same `QSettings`. A user with the official app installed cannot run both: whichever starts second detects the first and exits. Decision: leave the identity as-is and tell users this build replaces the official one, rather than diverging the fork further.
