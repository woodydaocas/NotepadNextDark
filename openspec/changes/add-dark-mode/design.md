## Context

This working copy is a fork of `dail8859/NotepadNext`. Upstream is actively maintained, with regular commits and contributor pull requests merged most months. Neither dark mode pull request has been merged so far. See proposal.md for why the feature is wanted.

Two candidate implementations existed:

| | #411 (wayne-zhang, Jul 2023) | #1040 (aniro, May 2026) |
|---|---|---|
| Size | 318 files, +4527 / -1693 | 14 files, +379 / -69 |
| Source layout | `src/NotepadNext/...` (pre-restructure) | `src/...` (current) |
| Syntax colors | ~83 duplicated language `.lua` files under `languages/dark/` | translation in `init.lua`, one set of language files |
| Dependency | QDarkStyleSheet | none |
| System-follow | no, restart required | yes, `QStyleHints::colorScheme()` |

The maintainer's stated position on [#407](https://github.com/dail8859/NotepadNext/issues/407) (2023-06-28) was that UI elements are worth focusing on first and that dark styling of language definitions is "a whole separate discussion". On [#553](https://github.com/dail8859/NotepadNext/issues/553) (2024) he added that newer Qt versions have better dark mode support that needs evaluating.

## Goals / Non-Goals

**Goals:**
- A working dark mode in this fork's build, on macOS, now.
- Keep the diff small and rebasable so it stays a viable upstream contribution.
- Test on macOS ARM64, which neither PR author did.

**Non-Goals:**
- User-defined or multiple built-in color themes. Requested on #1040, out of scope here.
- Reviving #411.
- Maintaining a long-lived fork. The fork is a working vehicle, not a commitment.
- Guaranteeing an upstream merge. That is the maintainer's call.

## Decisions

**Adopt #1040, not #411.** #411 sits on the pre-restructure source layout and carries 83 duplicated language files, which is the language-styling approach #407 set aside for a separate discussion. Rebasing it onto current master would be a rewrite rather than a rebase. #1040 was written from scratch against current master, is 4 % of the size and matches the Qt-native direction described on #553. Rejected alternative: rebase #411 instead, on the grounds that it covers more. It does, but the extra coverage is the part that was deferred, so it does not help it land.

**Squash before rebasing.** #1040 is six iterative commits where later ones revise earlier ones. Squashing to a single commit first meant resolving each conflict once instead of up to six times.

**Resolve conflicts by keeping both sides.** All four conflicts were adjacency, not disagreement - master had added an `AutoCompletion` setting and a `connect()` in the same regions, and had changed one lambda capture from `[=]` to `[this]`. Nothing in #1040 contradicted master; the resolutions add the theme code beside the new master code and keep master's capture change.

**Theme state lives in one setting with one signal.** A single `ApplicationSettings::theme` enum drives everything; `effectiveDarkMode()` resolves System against the current color scheme, and one `effectiveDarkModeChanged(bool)` signal fires for both user-initiated and desktop-initiated changes. Every consumer connects to that one signal. This is #1040's design, kept as-is: it is why the change is small and why live switching works.

**Split editor style application in two.** Lua's `SetStyle` calls `StyleClearAll` on every language load, which wipes named styles. Fold markers and element colors are applied in one function, named styles (line numbers, brace match, indent guides) in another that runs after the language load. Also #1040's design; without the split, the surfaces would revert whenever the language changed.

**Publish the planning artifacts in the fork, keep them out of the upstream contribution.** `openspec/` is committed here so the reasoning, the defects and the build history survive with the code and anyone can pick the work up. `.claude/` stays out, it is local tool configuration rather than documentation. What an upstream pull request would carry is the single dark mode commit, not the branch.

**Re-sign the bundle ad-hoc after macdeployqt, before packaging.** On Apple Silicon macOS refuses to launch a binary carrying no signature at all, so every arm64 build needs at least an ad-hoc one. An ad-hoc signature (`codesign --sign -`) carries no identity; it is an integrity seal saying the files have not changed since it was applied. That is a different thing from the Developer ID signature this project deliberately does not use - see the Non-Goals above and the release constraints in tasks.md.

CMake signs the bundle ad-hoc when it builds it. `macdeployqt` then copies the Qt frameworks in and rewrites their library load paths, which invalidates that seal: the file list recorded in `Contents/_CodeSignature/CodeResources` no longer matches what the bundle contains. Verification then fails with `code has no resources but signature indicates they must be present`. So the order in the workflow is macdeployqt, then re-sign, then verify, then `hdiutil`. Re-signing after packaging would ship the broken bundle inside the image.

This surfaced only in CI. Locally the build links against Homebrew Qt, whose frameworks carry a different signature to begin with and survive the rewrite; the runner uses the official Qt binaries, signed by The Qt Company, which do not. A green local build is therefore not evidence that the packaged artifact is signed correctly - only the CI check is.

## Risks / Trade-offs

- **Qt 6.11.1 locally vs 6.10 upstream-tested** → the local Homebrew Qt is a minor version ahead of what #1040 was written against. If System mode misbehaves, `QStyleHints::colorScheme()` behavior differences across Qt minors are the first suspect.
- **The conflict resolutions are unverified by compilation alone** → the conflicts landed precisely in the `connect()` calls that drive live theme switching. A wrong resolution compiles fine and shows up only as "theme does not apply live". Section 3 of tasks.md exists specifically to catch this.
- **macOS is the untested platform** → #1040 was verified on Linux/Wayland/GNOME only. On #411 a macOS user reported dark title bar with a still-white editor area; that is the specific failure mode to look for.
- **Syntax translation is by color match, not by intent** → a language that legitimately declares black-on-white for a style gets remapped along with the defaults. Acceptable: the alternative is #411's per-language duplication.
- **Upstream may never merge** → mitigated by the fork building and running locally regardless. No work is wasted if the PR sits.

## Open Questions

Resolved. The rebase goes to upstream as a comment on [#1040](https://github.com/dail8859/NotepadNext/pull/1040), not as a fresh pull request. The branch and the green build are offered there for anyone to take. Nothing is offered beyond that, and no commitment to fix D1 or D2 was made.
