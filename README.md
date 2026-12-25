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
  <a href="#install">Install</a> &nbsp;·&nbsp; <a href="#for-coding-agents">For coding agents</a> &nbsp;·&nbsp;
  <a href="#command-line">Command line</a> &nbsp;·&nbsp; <a href="#questions">Questions</a> &nbsp;·&nbsp; <a href="#privacy">Privacy</a>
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
   - **Coding agents**: connect the MCP server to Claude Code and/or Codex, and install the
     `disknudge` command.
5. Check that it works: `disknudge status` in a new terminal window.

## For coding agents

DiskNudge gives agents one simple contract: **say when you create a disposable folder, and say when
you're done with it.** You get asked whether to delete it. Agents can do this in two ways, and both
behave the same.

| | Set up | Agents use |
|---|---|---|
| **MCP server** (Claude Code, Codex) | Settings › Coding agents › **Connect**, or `disknudge connect` | `register_workspace`, `release_workspace`, `list_workspaces`, `disk_status`, `list_cleanup_candidates` |
| **`disknudge` command** (any agent or script) | Settings › Coding agents › **Install** | `disknudge register`, `release`, `workspaces`, `status`, `list` |

A typical task looks like this:

```console
$ git worktree add ~/wt/pr-123 && disknudge register ~/wt/pr-123 "worktree for PR #123 review"
Registered ~/wt/pr-123 for Claude Code. DiskNudge may ask the user about it once it has been idle after 24h, or after this session ends. Release this same path when you're done with it.

$ disknudge release ~/wt/pr-123 --note "PR merged"
Released ~/wt/pr-123. DiskNudge will ask the user whether to delete it, once no process is
working inside it. Nothing is deleted without their confirmation; don't delete it yourself.
```

With the MCP server connected, agents get these instructions automatically. For other agents, print
a ready-made section for your `AGENTS.md` or `CLAUDE.md`:

```bash
disknudge help agents >> AGENTS.md
```

**What keeps this safe**
- Registering and releasing never delete anything, and the MCP server has no tool that does.
- Your home folder, standard folders and main git repositories are refused. A clone counts as
  disposable within a day of creating it, or any time if it's in a temp folder.
- A registration lasts as long as the agent session that made it (24 hours if no time was given).
  After that you're asked about the folder once it has gone idle.
- An agent can't release a folder that contains another agent's open work.
- Folders that something is still running in are left alone.

DiskNudge also recognises worktrees and scratch folders from **Claude Code** and **Codex** that were
never registered, using only folder conventions and session metadata (working directory, branch,
time; never conversation text). With the GitHub CLI installed, a worktree whose pull request was
merged, or whose work is already in `main`, and that has nothing uncommitted is marked **Safe**.

## Command line

| Command | What it does |
|---|---|
| `disknudge status` | Free space, monitor state and developer clutter by category |
| `disknudge list [folder] [--safe]` | What could be cleaned up, biggest first |
| `disknudge size <folder>` | Measure a folder |
| `disknudge scan` | Scan again now and wait for the result |
| `disknudge questions` | "Delete this?" questions waiting for an answer |
| `disknudge answer <folder\|id> <answer>` | Answer one: `trash`, `delete`, `keep`, `snooze` or `ignore` |
| `disknudge register <folder> <purpose>` | Say you created a disposable folder, and why |
| `disknudge release <folder>` | Say you're done with it |
| `disknudge workspaces` | Folders registered and not released yet |
| `disknudge connect [claude\|codex]` | Add the MCP server to your coding agents |

`disknudge help <command>` shows options and examples. For scripts, add `--json` to any command that
reports something. Exit codes: `0` done, `1` failed, `2` wrong usage, `3` needs your confirmation.

`trash` and `delete` re-check the folder and ask you to confirm. Without a terminal they refuse
unless `--yes` is given, which is meant for when you've already agreed. A coding agent can't give
that answer for you: when an agent runs the command, `trash`, `delete` and `ignore` are refused and
only `keep` and `snooze` work.

## Updates

DiskNudge asks whether it may check for updates. When there's a new version, the menu bar monitor
tells you; click **Update…** to see what changed and install it. Every update is checked against
DiskNudge's signing key first. Change this in **Settings › Updates**, or check at any time with
**DiskNudge › Check for Updates…**. Version 1.0.0 can't update itself: install 1.1.0 or later by hand.

## Privacy

DiskNudge runs entirely on your Mac. There's no account, analytics or telemetry, and it sends
nothing about you or your files anywhere. It uses the network for two things, both optional:

- **Updates**: if you allow it, it asks GitHub once a day whether there's a new version.
- **Pull requests**: if you have the GitHub CLI (`gh`) installed, it asks GitHub about the pull
  requests of your worktrees.

## Questions

**Does it ever delete anything by itself?** No. It asks, and you answer.

**`disknudge: command not found`?** Click **Install** next to *disknudge command* in Settings › Coding
agents, then open a new terminal window. It's linked into `/opt/homebrew/bin`, `/usr/local/bin` or
`~/.local/bin`, whichever can be written to first.

**My agent doesn't see the MCP tools.** Agents load MCP servers when a session starts, so start a new
one after connecting. `disknudge status` shows which agents are connected.

**An agent says it couldn't save a registration.** It's probably running in a sandbox that can't
write to `~/Library/Application Support/DiskNudge`. Connect the MCP server, which runs outside it.

**How do I uninstall it?** Disconnect the agents and remove the command in Settings › Coding agents,
turn off the background monitor there too, then move DiskNudge to the Trash.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/r-dev-limited/disk-nudge-releases/issues).
This repository hosts releases only; the source code isn't public.

## Support

DiskNudge is free. If it saved you a few hundred gigabytes, you can buy me a coffee:

<a href="https://donate.stripe.com/8x214p1BZgozaDqbNS1kA00"><img src="assets/buy-me-a-coffee.svg" alt="Buy Me a Coffee" width="240"></a>

---

© 2026 R-DEV Limited
