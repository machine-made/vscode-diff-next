# Changelog

## Unreleased

## 0.10.1

- Added a disclaimer to the README
- Changed `simple-git` from 3.x to 4.0.2, which fixes a critical vulnerability (`GHSA-v5rq-49vh-5v5c`) in the git library the extension uses

## 0.10.0

- Added tab dragging to reorder the strip, with the order surviving a reload and `Ctrl+Shift+←` and `Ctrl+Shift+→` doing the same from the keyboard, so tabs behave like editor tabs
- Added renaming a tab by double-click or `F2`, where clearing the name brings back the `folder · folder` label
- Added a right-click tab menu with Rename, Duplicate, Close, Close others, and Close to the right, where the last tab can still never be closed
- Added the second box starting on the folder the first box is using, so comparing two branches of one repo is two clicks, where an explicit folder on that side is never overridden and the `←` crumb still gets you back to the folder list
- Added a new tab from `+` opening on the folder you were last working in, so the picker remembers the folder you are in

## 0.9.2

- Added saved notes turning the text amber, with a wash that stays warm on top of the diff's green, an amber rail, a mark in the scrollbar, and a `{fix}` chip at the end of the range
- Added hovering an amber range showing the tag, the lines, the note, and Delete
- Added every tag as a radio you click, with `fix` armed on every new note
- Added the armed tag riding inside the note box as `{fix}`, so it is never a lookup away, and real padding with a 20-character minimum width for the box
- Changed the row to read `💾 Save · ◉ fix ◯ improve ◯ explain ◯ re-check ◯ discuss · 🗑 Delete`, giving a thicker strip with real icons and amber on everything already noted, with Delete last because deleting is the rare move

## 0.9.1

- Fixed the note sitting after the first selected line instead of in front of it, so the code no longer shifts sideways while you type
- Fixed typing being captured only while the caret is still on the selection, so clicking anywhere else sends the keys back to the file
- Fixed clicking a tag re-opening the document, so a compare stays a compare
- Fixed a long note freezing at the first 120 characters by scrolling it with the caret
- Improved note, rail, and tag chip colours to take their colours from the theme instead of a fixed cream and gold, so they read the same in dark and light and the strip looks like part of the editor and stops holding the keyboard
- Changed the toolbar to read `✓ Save  ✕  fix improve explain re-check discuss`, with a small dot on the active tag

## 0.9.0

- Added Save, Delete, and the tags (`fix`, `improve`, `explain`, `re-check`, `discuss`) in one row on top of the note, as a small strip on the selected lines instead of the native comment box
- Added typing the note on the selection, where Enter saves, Esc discards, and the strip collapses so the next range is free
- Added clicking a tag to mark it, where it does not save until you press Enter or Save

## 0.8.1

- Added Save and Delete on the top left of the selected text, then the tags, making the comment box smaller
- Added saving collapsing the box so the next range is free to mark and the box gets out of the way after a save
- Added Delete discarding a draft, or removing a saved note from the `-rev.json` file

## 0.8.0

- Added the first saved comment creating a revision file next to the source, `myfile.md` → `myfile-rev.json` in the same folder, with later notes appending to that file
- Added each note having `selected_text`, `range` (`14-21`, inclusive), `tag`, and `comment`
- Added commenting working in a compare and in ordinary files on disk

## 0.7.9

- Added the inline box having `fix`, `improve`, `explain`, `re-check`, and `discuss` tags, so each comment is tagged for Claude / Codex
- Added `{name}.comment.json` next to the file holding `selected_text`, `line`, `tag`, and `comment`

## 0.7.8

- Added selecting text in a compare showing **Add comment** above that selection, so comments sit on the selected line
- Added the note being typed in the inline box on that line, not a top input, writing a tiny sibling file
- Added the file `{name}.comment.json` next to the reviewed file, with only `selectedText` and `comment`

## 0.7.7

- Added the Command Palette always listing **Comment selection for agent**, so commenting a selection is easier to find and no longer depends on focus staying in the compare
- Added the shortcut `Ctrl+Alt+M` (`Cmd+Alt+M` on Mac)
- Added a **Comment** button in the compare view, and keeping the last compare selection if the sidebar takes focus

## 0.7.6

- Added an editor context menu item **Comment selection for agent**, so you select text in a compare and leave a comment for an agent
- Added each note as a JSON file under `.diff-next/comments/` plus one `review.json` to hand over
- Added the JSON having the file, side, line range, the exact selected text, and your comment

## 0.7.5

- Fixed prev/next file walking the list you see, one file at a time, with the order matching the grouped file list instead of git's raw order
- Fixed opening a file also jumping to the next hunk
- Fixed an unknown selection snapping to the first or last file

## 0.7.4

- Added picking a branch closing the list so the file tree is visible again, so the folder picker gets out of the way
- Added **Compare view** under the two targets with Wrap, Ignore spaces, Two columns, Fold same, Pin tab, Moved code, and Prev/Next file as labeled toggles, where each option is on or off by itself and the defaults are wrap and two columns on and the rest off

## 0.7.3

- Added several compares staying open as sidebar tabs, so session tabs work
- Added each side picked by folder, then that folder's branches, with folder-then-branch pickers
- Added the compare toolbar setting wrap, whitespace, layout, collapse, pin, moved code, and next/prev file, as compare-window controls
- Fixed opening a compare failing if a workspace setting write is refused

## 0.7.2

- Added `services/fileStatus.ts` as the one definition of the file-status vocabulary, replacing the separate copies in `gitService` (status names and git's letter codes), the panel (its own letters, group order, and group labels), and the stylesheet (its own classes), which nothing tied together, so a status added on one side never appeared on the other, with DiffHost injecting the table into the panel, which no longer keeps a copy
- Added behaviour following the status once, with flags on the table for "Added means the discard button deletes from disk", "deleted means there is nothing on disk to open", and "renamed takes its left side from the old path", instead of spelling those out at every call site in both the extension and the panel
- Added `npm run smoke:status` as a test that can fail, running the table rather than matching the source that declares it: git's codes map, letters stay unique, the order covers every status, unrecognised input still renders, the rendered page parses with the table in scope, and every status has a CSS rule, and it also fails if the panel grows a second copy of the vocabulary, wired into CI

## 0.7.1

- Added a read-only filesystem provider handing VS Code the bytes git actually stored for binary files, instead of a text provider that UTF-8 decoded committed content and rewrote every byte a PNG header or a PDF trailer depends on, so images and PDFs open
- Added clicking a figure or a PDF opening a viewer through normal editor resolution, so PNG, JPG and friends land in VS Code's image preview, PDFs in `vscode-pdf Next`, and a modified image or PDF opens as a side-by-side comparison of the two versions, instead of `openTextDocument` refusing binary content outright for added and deleted files with "File seems to be binary and cannot be opened as text"
- Added the repository and ref moving out of the URI query and into its path, because viewers are free to strip the query, which `vscode-pdf Next` does, and that would have pointed both sides of a PDF comparison at the same bytes
- Added binary files being marked `bin` in the list instead of showing a blank column where `+0 −0` would read as "nothing changed"

## 0.7.0

- Added comparing against the working tree when Target 2 is the branch you have checked out, so the list is `git diff <target 1>` against the files on disk rather than against the branch tip, uncommitted work shows up, anything you change on disk changes the list immediately, and the file list means "what I am about to commit"
- Added autorefresh, where the panel watches `.git/HEAD`, `refs/`, the index, and the working tree, and re-queries git within about a second of a commit, checkout, branch change, staging, or file edit made anywhere, including a terminal
- Fixed failed validation leaving a permanent "Loading changes…" spinner by reporting an error instead
- Changed the `↺` action to report what actually happened (deleted, restored, or already absent) and to make the row disappear once the working tree matches, instead of always editing files on disk while the list compared two commits, so deleting a file left the row exactly where it was and the extension still reported success even when it had done nothing at all, making the action visible and honest
- Changed the `↺` action to refuse when it cannot apply, where with another branch checked out the file at that path belongs to that branch, the button is disabled and says so instead of silently deleting the wrong file
- Changed the confirmation to name the operation, for example "Delete <file> from the working tree?" rather than "Apply Target 1 to Target 2 worktree" for a delete, and the icon differs for delete versus restore

## 0.6.0

- Added per-change revert arrows like VS Code's own diff editor, where when Target 2 is the checked-out branch of its repo and the file exists on disk, diffs open against the working-tree file instead of a read-only snapshot, the right side becomes editable and VS Code renders its native per-change gutter arrow (`→`) to revert a single change to Target 1's version, and the title marks the side as `· Working Tree`
- Added checkout state being read live with `git rev-parse --abbrev-ref HEAD` at diff-open time, so switching branches in a terminal is picked up immediately, and detached `HEAD` endpoints count as checked out
- Added a new setting `diff-next.diffAgainstWorktree` (default `true`) to restore the old always-read-only behavior
- Added falling back to read-only snapshots whenever the file is missing on disk or Target 2 is not checked out, with deleted files keeping the single-side view

## 0.5.0

- Added harmonization with `vscode-pdf Next` in settings and release process, with the same settings and the same release process
- Added a tag-driven **Release workflow**: pushing `vX.Y.Z` verifies, packages, attaches the VSIX to a GitHub Release, and publishes to Marketplace/Open VSX once the PATs are configured, with the same guardrails as vscode-pdf-next (SHA-pinned actions, tag/version validation, protected environment)
- Improved CI to the family standard with least-privilege permissions, concurrency groups, Node 22, a production-dependency audit, and `workflow_dispatch`
- Changed TypeScript to stricter settings (`ES2022`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`) matching the sibling repo
- Changed the engines floor to VS Code 1.95 and declared `untrustedWorkspaces.supported: false`, so the extension stays disabled in Restricted Mode because it runs git
- Changed `SECURITY.md` to the family format with an audit-history table, and added `docs/RELEASING.md` and shared `.vscode` workspace settings

## 0.4.0

- Fixed `simple-git` being below known RCE advisories (`GHSA-jcxm-m3jx-f287` and friends) by upgrading past them, as a security update
- Fixed crafted branch names opening an HTML-injection path by rendering error messages as text, with a nonce-based webview CSP and no more `unsafe-inline` scripts
- Fixed `--numstat` rename parsing (`old => new`) creating phantom "modified" entries, so renamed files now carry correct +/− counts
- Fixed unicode and unusual filenames by using NUL-separated (`-z`) git output everywhere
- Fixed renamed/copied files diffing old path ↔ new path instead of an empty left side
- Fixed cross-repo discard copying blob bytes (`cat-file`), so binary files survive unchanged
- Improved validation of every ref and path arriving from the webview or virtual-document URIs, where refs must not look like git flags and paths must be repo-relative with no `..` escapes
- Improved containment of discard/restore writes inside the target repository root
- Changed the default branch name from `master` to `main`, and releases are now tagged `vX.Y.Z`
- Changed commit history to cap at 1000 entries for huge ranges
- Changed ESLint to the version 9 flat config so `npm run lint` works again, added a lint step in CI, and cleaned the dev-dependency audit
- Removed the old `0.0.x` tags
- Removed redundant `activationEvents`, auto-generated since VS Code 1.75

## 0.3.0

- Changed endpoints to two endpoint fields only, `{folder} · {ref}` with HEAD first per folder
- Changed endpoints to be unique local endpoints (one git root, one id per root+ref), with remotes hidden
- Changed version-like folder names to sort first in the endpoint list

## 0.2.9

- Added foldable file groups (Modified / New / Deleted), and saving fold state in the webview
- Added a Unix install script and multi-OS CI (compile, path smoke, package)
- Changed opening U (new) and D (deleted) files as a single side, and keeping M as a side-by-side diff
- Changed comparing roots with case fold only on Windows, and keeping case on Linux and macOS

## 0.2.8

- Fixed an empty webview by declaring font size limits before restore of saved state

## 0.2.7

- Fixed empty dropdowns by normalizing Windows git paths (`C:/` vs `C:\`) for select matching
- Fixed init not finishing the full repo scan and reloading branches for the chosen pair, so init always finishes the full repo scan and reloads branches for the chosen pair

## 0.2.6

- Added restoring the last repo/branch pair and loading the diff before the full workspace scan as the starting point
- Added saving the last targets in workspace state after each successful compare

## 0.2.5

- Improved open speed with a parallel workspace git probe, a 60 s repo-list cache, and a debounced double diff
- Changed commit-history fetch to be skipped for cross-repo compares, which have no shared graph

## 0.2.4

- Added list font size +/− (10–18 px), saved in webview state
- Added grouped files: Modified (M yellow), New (U green), Deleted (D)
- Changed new files to show letter U instead of A

## 0.2.3

- Added a selected file row highlight and `↑`/`↓` and Enter in the file list
- Changed the list to a compact form with no per-row repo badge and one compare line under Changes
- Changed hiding `+0/−0` stats and making the header and rows denser

## 0.2.2

- Added a file list styled like Source Control (name, path, badge, M/A/D colours)
- Added a discard action: apply Target 1 onto Target 2 worktree (confirm first)

## 0.2.1

- Added a compact bar `[repo:branch] ⇄ [repo:branch] ↻` for any pair of repos and branches

## 0.2.0

- Added dual targets, where each side has its own repository and branch (cross-repo compare)
- Added swap and refresh applying to both targets
- Added commit history only when both targets use the same repository

## 0.1.3

- Added swap base and target with a ⇄ control between the branch lists
- Added a refresh control on the branch row (reload icon)
- Changed commit history to start collapsed

## 0.1.2

- Added multi-root workspace support: pick any workspace folder that is a Git repo (not only the first)
- Added listing all local and remote-tracking branches with `git for-each-ref`

## 0.1.1

- Fixed builds that used `--no-dependencies` failing to activate by packaging production dependencies into the VSIX again (`simple-git`)

## 0.1.0

- Added publishing as **vscode-diff Next** (`RicardoFrantz.diff-next`), in the same naming family as **vscode-pdf Next**
- Added a local update script, `LICENSE`/`NOTICE`, and development notes
- Improved commit history parsing by simplifying it and keeping subject and body as git writes them
- Changed the activity bar, view, and commands to use the full product name `vscode-diff Next`
- Changed the product, package, repository, and marketplace icon by renaming them
- Changed to sharing one host for the sidebar and the editor panel
- Changed reading file status from `git diff --name-status` instead of insert/delete counts
- Removed debug logs and unused language map code
