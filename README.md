<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="DiskNudge icon">
</p>

<h1 align="center">DiskNudge</h1>

<p align="center">
  <b>Disk space manager for developers — and for the coding agents that fill your disk.</b><br>
  See where the space went, get nudged when a folder balloons, delete only what you approve.
</p>

<p align="center">
  <a href="https://github.com/r-dev-limited/disk-nudge-releases/releases/latest"><b>⬇︎ Download the latest version</b></a>
  &nbsp;·&nbsp; macOS 14 Sonoma or later &nbsp;·&nbsp; Apple silicon &amp; Intel &nbsp;·&nbsp; Notarized by Apple
</p>

<p align="center">
  <img src="assets/map.png" alt="DiskNudge Disk Map: a cushion treemap next to an outline of folders, coloured by file type" width="900">
</p>

## Why

Coding agents and modern toolchains leave a lot behind: a 2 GB git worktree per task,
`node_modules` in every checkout, simulator and emulator images, Xcode DerivedData, Flutter and
Node versions, model weights, `/tmp` folders from test runs… Your disk fills up, and you find
out when a build fails.

DiskNudge **shows** where the space went, **watches** your disk in the background, and **asks
you** — with a native notification — before anything is deleted. It never deletes anything on
its own.

> **“agent-bench-output” grew by 20 GB**
> It hasn't been touched in 2 hours. Delete it?
> `Move to Trash` · `Delete` · `Keep` · `Later`

## Features

### Disk Map
A fast, Disk Inventory X–style **cushion treemap** next to a size-sorted outline, kept in sync:
click a block and the outline opens to it; select a row and it lights up on the map.

- Zoom with the mouse wheel or a pinch (up to 256×, re-laid out for real detail), pan by
  dragging or with the middle mouse button.
- Colour-blind-safe colours by file type — source code, build output, data & git, media,
  archives, apps, disk images — with folder icons and composition bars tinted to match.
- Re-opens instantly: the last map is cached and caught up with what changed since (FSEvents),
  so there's no full rescan.

### Dev Cleanup
One list of everything developer tools leave behind, grouped and sized, with a safety level
for each item: **Safe** (regenerated automatically), **Review first** (may hold work or data) or
**Manual** (shows the command to run).

<img src="assets/cleanup.png" alt="Dev Cleanup: developer caches and tools grouped by category with sizes and safety levels" width="900">

It knows about git worktrees (with uncommitted and unpushed work flagged), `node_modules`,
Pods / `target` / `.build` / `.dart_tool` / `.next` / virtualenvs, Xcode DerivedData, archives,
device support and old Xcode versions, iOS simulators and runtimes, Android emulators, system
images and NDKs, Gradle, npm / yarn / pnpm / bun / CocoaPods / Homebrew / pip / uv / Cargo / Go /
Maven / pub caches, Playwright and Puppeteer browsers, Flutter (fvm), Node (nvm…), Python, Ruby,
Java and Rust toolchains, Ollama and Hugging Face models, Docker / Colima / OrbStack data, and
temp leftovers. Sort by size, name or least recently used.

### Decisions, not surprises
A small **menu bar monitor** watches for folders that suddenly grow (by default 5 GB within a
day) and then go quiet, and for big items unused for a week. It asks in a notification, the menu
bar and the app; you choose **Move to Trash**, **Delete**, **Keep** or **Later**.

<img src="assets/decisions.png" alt="Decisions: questions about large idle folders, with Move to Trash, Delete, Keep and Later buttons" width="900">

Every deletion is **re-checked first**: DiskNudge refuses if the folder is gone, became a
symlink or something is running inside it, and asks again if it grew a lot or a worktree gained
uncommitted or unpushed work since you looked. Your home, system and standard folders are never
touched, and every deletion is logged.

### Knows your coding agents
- Recognises worktrees and scratch folders created by **Claude Code** and **Codex**, using only
  folder conventions and session metadata (working directory, branch, time — never conversation
  text).
- A folder something is running in (an agent, a dev server, a build) is *in use* and left alone.
- With the GitHub CLI installed, a worktree whose pull request was merged — or whose work is
  already in `main` — and that has nothing uncommitted is marked **Safe**.
- An optional **MCP server** lets agents register the worktrees and temp folders they create and
  say when they're done; DiskNudge then asks you whether to delete them. Agents can't delete
  anything through it. Connect it to Claude Code or Codex with one click in Settings.

## Install

1. [Download](https://github.com/r-dev-limited/disk-nudge-releases/releases/latest)
   `DiskNudge-<version>.dmg` (or the `.zip`).
2. Drag **DiskNudge** into **Applications** and open it.
3. On the **Overview**, click **Enable** under *Turn on the background monitor*. The monitor is
   the drive icon in the menu bar; pause it, rescan or open the app from there.
4. Finish setup. The setup window opens on first launch, and any time from **Settings**:
   - **Full Disk Access**, so Desktop, Documents, Downloads and app containers can be measured.
     macOS only lets you grant this yourself: drag the *DiskNudge* and *DiskNudge Monitor* tiles
     from the setup window into *System Settings › Privacy & Security › Full Disk Access*.
   - **Notifications** for the Delete / Keep questions.
   - **Coding agents**: connect the MCP server to Claude Code and/or Codex.

## Privacy

DiskNudge runs entirely on your Mac. There's no account, analytics or telemetry, and it sends
nothing anywhere. The only network access is optional: if you have the GitHub CLI (`gh`)
installed, it asks GitHub about the pull requests of your worktrees.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/r-dev-limited/disk-nudge-releases/issues).
This repository hosts releases only; the source code isn't public.

## Support

DiskNudge is free. If it saved you a few hundred gigabytes, you can buy me a coffee:

<a href="https://donate.stripe.com/8x214p1BZgozaDqbNS1kA00"><img src="assets/buy-me-a-coffee.svg" alt="Buy Me a Coffee" width="240"></a>

---

© 2026 R-DEV Limited
