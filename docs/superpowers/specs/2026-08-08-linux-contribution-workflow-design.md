# BambuStudio Linux fixes — contribution workflow

**Status:** Design v2, 2026-08-08. This document is internal to the local fork; it is not intended for upstream (`bambulab/BambuStudio`).

## Problem

BambuStudio has multiple Linux-specific defects that affect daily use on Wayland-based desktops. The user wants to:

1. Identify and fix Linux issues they encounter
2. Maintain a locally-usable build with any personal fixes applied
3. Submit each fix upstream — issue + PR, one per fix — so the community benefits

The workflow needs a repeatable path from "notice a bug" through "fix locally" through "PR upstream" that scales across many independent issues.

## Environment

- **Distro:** Fedora (inferred from `BuildFedora.sh` in tree; user to confirm during Phase 1)
- **Session:** Wayland. BambuStudio currently forces XWayland via `setenv("GDK_BACKEND","x11")` at `src/BambuStudio.cpp:1501`, which is at least partial root cause of the observed slowness (B2 below).
- **Local git state at design time:** on `master`, tracking `origin = bambulab/BambuStudio` directly (no personal fork wired). Local `HEAD` == `bambulab/master` bit-exactly. **Zero personal commits.** Working tree contains only this design doc (untracked).

## Upstream landscape at design time

Key contributors on Linux support:
- **@mindrunner** (also commits as `lu <1413542+mindrunner@…>`) — active BambuLab-side maintainer. Recent commits include the DBus name-case fix and PR #11821.
- **@hadess** (Bastien Nocera) — outside contributor with several Linux fixes merged (SpaceMouse BT name, Linux ARM64 nodejs dep). Commented on #2595 with the exact fix path we're seeing in #11821. Strong ally for Linux PRs.

Relevant issues/PRs:
- **PR #11821** ("Add opt-in native Wayland support on Linux") — OPEN, mergeable, +825/-6 across 10 files including a wxWidgets patch. Opened 2026-08-06 by @mindrunner. Native Wayland via `GDK_BACKEND=wayland` opt-in; default behavior unchanged. Known remaining bug: 3D viewport blanks after loading a model on some configs. **Testing / helping close this PR is the highest-leverage contribution the user can make right now.**
- **Issue #2595** ("Linux Wayland support") — main tracking issue, 57 comments.
- **Issue #11520** ("Mouse cursor invisible over 3D viewport (wxGLCanvas) on Linux/Wayland — root cause found in `GLCanvas3D::set_cursor()`") — model our issue reports and PR bodies on this style: named source location, precise root cause, minimal repro.
- Adjacent unresolved Linux threads worth watching: #8724 (Fedora 43/GNOME 49 display update), #6985 (models not showing on Ubuntu 25.04), #11532 (black window at startup), #11763 (Helio dialog broken on Fedora KDE).

## Issue catalogue

### Category B — User-reported, unfixed

| ID | Description | Investigation |
|----|-------------|---------------|
| B1 | UI artifacts on tab switch — wallpaper color bleeds through rounded window corners | May resolve once native Wayland works (PR #11821). Otherwise hunt through paint handlers. |
| B2 | Slowness in 3D view + general UI under Wayland (not slicing compute) | Root cause identified: forced XWayland at `src/BambuStudio.cpp:1501`. **PR #11821 addresses this** — we test rather than duplicate. |

Category C — additional issues to be catalogued as user encounters and reports them.

## Workflow — phased plan

### Phase 0 — Set up fork and remotes (~5 min)

**Prerequisites:**
- User creates fork of `bambulab/BambuStudio` on GitHub. **Confirmed: `git@github.com:mtharpe/BambuStudio.git`**.
- `git status` must show only the design doc as untracked. Nothing else in the working tree.

Then locally:
1. `git remote rename origin upstream`
2. `git remote add origin git@github.com:mtharpe/BambuStudio.git`
3. `git fetch upstream && git fetch origin`
4. Confirm `upstream/master` == local `HEAD`
5. Create `local/notes` from `upstream/master`, commit this design doc there, push to fork:
   - `git checkout -b local/notes upstream/master`
   - `git add docs/ && git commit -m "docs: linux contribution workflow design"`
   - `git push -u origin local/notes`
6. Return to `master`; leave master as a passive mirror of `upstream/master`

**Convention going forward:** never commit to `master`. Every fix lives on a branch named `fix/<slug>` or `feat/<slug>` off `upstream/master`.

### Phase 1 — Baseline build (~1–3 hrs, mostly waiting)

1. `sudo ./BuildLinux.sh -u` — install system dependencies (Fedora path is `BuildFedora.sh` if that fits better)
2. `./BuildLinux.sh -dsi` — build deps + Studio + AppImage
   - Requires ≥10 GB available RAM and ≥10 GB free disk (script enforces)
   - Deps compile can take 30+ min on typical hardware
3. Verify the AppImage launches, opens a project, and behaves as expected on the user's daily hardware
4. This build is the **baseline** — reference point for measuring the effect of any fix

### Phase 2 — Test PR #11821 for B2 slowness

1. `git fetch upstream pull/11821/head:pr/11821` — fetch the PR into a local branch
2. Build from `pr/11821` (or merge into a test branch first)
3. Test:
   - Under default (`GDK_BACKEND` unset or `x11`) — should behave like baseline
   - Under `GDK_BACKEND=wayland` — should feel dramatically faster; note any regressions
4. Reproduce the "3D viewport blanks after model load" issue on this hardware if it repros; capture GPU/driver info
5. Post findings on PR #11821 (attach sysinfo — the `SysInfoDialog` clipboard copy that landed in commit `ecd1578d8` is now available; use it)
6. If the residual bug repros on our setup, help debug it (that becomes its own tracked task)

### Phase 3 — Investigate B1 rounded corners

1. Under `GDK_BACKEND=wayland` (from Phase 2), check if B1 persists
2. If it vanishes → close the loop; B1 was an XWayland artifact resolved by native Wayland (dependent on #11821 landing)
3. If it persists → file an issue in #11520-style (source-diagnosed):
   - Reproduce on baseline build
   - Instrument paint handlers in `MainFrame` / notebook / `wxAuiNotebook` for tab-change repaints
   - Look for `EVT_PAINT` / `EVT_ERASE_BACKGROUND` handlers that don't fully cover the client area
   - Once cause found: write PR from a `fix/<slug>` branch, referencing the filed issue

### Phase 4 — Ongoing issue discovery

- As the user encounters more Linux bugs, catalogue them in Category C
- For each, follow the Phase 3 shape: reproduce, source-diagnose, file issue, PR fix
- Consider committing a Category-C update to `local/notes` periodically

## Branching topology summary

```
upstream/master (bambulab)
    │
    ├── master (local mirror — never commit here)
    │
    ├── local/notes                   → design docs, catalogue (this file lives here)
    │
    └── fix/<slug> for each new fix   → PR after test on top of upstream/master
```

Also useful, on demand:
- `local/all-fixes` = merge of any in-flight `fix/*` branches, for daily-use builds
- `pr/11821` = fetched from upstream PR for Phase 2 testing

## Success criteria

- **Workflow proven** when we open our first PR from `mtharpe/BambuStudio` — either fixing B1 (if it's not a #11821 downstream effect) or another Category C issue as it emerges.
- **B2 resolved** when either PR #11821 lands and we can confirm slowness gone on our hardware, or a follow-up PR closes the remaining "blank viewport" gap.
- **Daily-use build** = the AppImage from `local/all-fixes`, or if no local fixes are in flight, the AppImage from `master` (== upstream) with `pr/11821` if desired.

## Non-goals

- We are **not** rewriting the Linux support architecture.
- We are **not** duplicating in-flight upstream work (specifically PR #11821).
- We are **not** committing to `master`; every change is a branch off `upstream/master`.

## Open questions

- Distro/desktop specifics: Fedora + KDE? Fedora + GNOME? Something else?
- What CPU/GPU does the box have? Needed for B2 test reports on PR #11821 — Intel/AMD/NVIDIA differ under XWayland/Wayland.
- Is the user running an official BambuStudio AppImage today, or building from source already? (Affects Phase 1 timing.)
