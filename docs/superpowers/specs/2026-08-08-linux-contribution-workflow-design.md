# BambuStudio Linux fixes — contribution workflow

**Status:** Design v3 (2026-08-10). Internal to the local fork; not for upstream.

## Status log

- **2026-08-08 v1**: initial catalogue, assumed 5 local commits were user-authored (wrong — they were the tip of `upstream/master`).
- **2026-08-08 v2**: corrected — zero personal commits at design time. Phase 0 planned around fork wiring only, no branch surgery needed.
- **2026-08-08**: Phase 0 executed. Fork wired (`origin = mtharpe/BambuStudio`, `upstream = bambulab/BambuStudio`), `local/notes` branch created, this doc committed and pushed.
- **2026-08-09**: Phase 1 executed. Baseline build succeeded after four Fedora dep gaps and a `lib64` symlink workaround (see "Build recipe" below).
- **2026-08-10**: Phase 2 executed. pr/11821 rebuilt with EGL-enabled wxWidgets; smoke tested; findings drafted. **Draft not posted upstream** (see communication policy).
- **2026-08-10 v3**: this revision — record what we learned, add communication policy.

## Communication policy — hard rule

**No tooling ever publishes to `bambulab/*`.** No `gh pr comment`, no `gh issue create/comment`, no `gh pr create`, no `gh pr review`. Even if a picker or prior message seems to authorize it. Drafts stay in `scratchpad/` or `local/notes`; the user posts manually from the browser when they've reviewed and are ready.

Read-only `gh` calls (viewing PRs, listing issues, checking status) are fine — they don't publish.

## Problem

BambuStudio has multiple Linux-specific defects that affect daily use on Wayland-based desktops. Goals:

1. Identify and fix Linux issues encountered in daily use
2. Maintain a locally-usable build with any personal fixes applied
3. Submit each fix upstream — issue + PR, one per fix — so the community benefits

Repeatable "notice a bug → fix locally → PR upstream" path that scales across many independent issues.

## Environment

- **Distro / kernel:** Fedora Linux 44, `7.1.6-201.fc44.x86_64`
- **Desktop:** GNOME Shell 50.3, mutter 50.3
- **Session:** Wayland (`XDG_SESSION_TYPE=wayland`, `WAYLAND_DISPLAY=wayland-0`)
- **GPU:** Intel Core Ultra 200V (Lunar Lake), Arc 130V/140V, kernel driver `xe` (not `i915`)
- **Userspace GL:** Mesa 26.1.6, OpenGL 4.6 Core Profile, direct rendering
- **Toolchain:** GCC 16.1.1, CMake 4.3.0, Ninja 1.13.2

Historically BambuStudio forced XWayland via `setenv("GDK_BACKEND","x11")` at `src/BambuStudio.cpp:1501`. PR #11821 changes `replace` from `true` to `false` so user-set `GDK_BACKEND=wayland` opts into native Wayland.

## Upstream landscape

Key contributors on Linux support:

- **@mindrunner** (also commits as `lu <1413542+mindrunner@…>`) — active BambuLab-side maintainer. Recent commits include the DBus name-case fix and PR #11821.
- **@hadess** (Bastien Nocera) — outside contributor with several Linux fixes merged (SpaceMouse BT name, Linux ARM64 nodejs dep). Commented on #2595 with the exact fix path in #11821. Ally for Linux PRs.

Relevant issues/PRs:

- **PR #11821** ("Add opt-in native Wayland support on Linux") — OPEN, +825/-6 across 10 files including a 761-line wxWidgets patch and `wxUSE_GLCANVAS_EGL=ON`. Opened 2026-08-06 by @mindrunner. Tested by them on Arch/Hyprland/NVIDIA and Intel. Known follow-ups: window move/resize slightly laggy, `gtk_window_resize` assertion warnings from `Widgets/DropDown.cpp`.
- **Issue #2595** ("Linux Wayland support") — main tracking issue, 57 comments.
- **Issue #11520** ("Mouse cursor invisible over 3D viewport (wxGLCanvas) on Linux/Wayland — root cause found in `GLCanvas3D::set_cursor()`") — model our issue reports on this style: named source location, precise root cause, minimal repro.
- Adjacent open Linux threads: #8724 (Fedora 43/GNOME 49 display update), #6985 (models not showing on Ubuntu 25.04), #11532 (black window at startup), #11763 (Helio dialog broken on Fedora KDE).

## Issue catalogue

### Category B — User-reported

| ID | Description | Status |
|----|-------------|--------|
| B1 | UI artifacts on tab switch — wallpaper bleeds through rounded window corners | **Not yet retested** under native Wayland. Under XWayland it reproduced on the shipping AppImage. On native Wayland the window has no server-side decorations, so the reproduction geometry differs — need explicit re-test. |
| B2 | Slowness in 3D view + general UI under Wayland | **Confirmed dramatically improved** by pr/11821 with `GDK_BACKEND=wayland`. B2 root cause = forced XWayland; PR fixes it. No competing PR from us. |

### Category C — Build system / Fedora ergonomics (discovered during Phases 1–2)

Each of these is a real bug against the current tree and a valid upstream PR candidate. None have been filed yet.

| ID | Description | Reproduction |
|----|-------------|--------------|
| C1 | `BuildFedora.sh -u` calls `apt`, not `dnf` | Line 104–111. Never installs any Fedora packages. Script is Fedora in name only. |
| C2 | Missing Fedora dep: `perl-FindBin` (OpenSSL's `./Configure` needs it) | Cascade: OpenSSL configure fails with `BEGIN failed—compilation aborted at ./Configure line 15`; deps build stalls; Studio configure fails on TBB. |
| C3 | Missing Fedora dep: `nasm` (FFMPEG configure needs it) | FFMPEG configure fails with `nasm/yasm not found or too old`; dep never installs. |
| C4 | Missing Fedora dep: `libquadmath-devel` (Boost.Multiprecision → BambuStudio) | `libslic3r/libnest2d.cpp` fails to compile: `fatal error: quadmath.h: No such file or directory`. Only manifests after Boost 1.84 headers pull in `cpp_bin_float.hpp`. |
| C5 | `deps/build/destdir/usr/local/lib` vs `lib64` split breaks `-lzlibstatic` on Fedora | Assimp installs `libzlibstatic.a` to `lib64/` per GNUInstallDirs. wxWidgets' `wx-config --libs` injects `-lzlibstatic` and the link line uses `-L .../lib` only. Result: `cannot find -lzlibstatic` at final BambuStudio link. Local workaround was a symlink `lib/libzlibstatic.a → ../lib64/libzlibstatic.a`. |
| C6 | `set -e` commented out at BuildFedora.sh line 2 → silent failure cascade | Deps build errors, script continues to Studio configure (which fails), continues to [8/9] (fails), continues to [9/9] which cheerfully `cp`s a nonexistent binary and produces a hollow AppImage. Script exits 0 through all of it. |
| C7 | `BuildFedora.sh` ships without executable bit (mode 0644) | Doesn't affect `bash ./BuildFedora.sh` but breaks `./BuildFedora.sh`. Trivial `chmod +x` in-tree fix. |

### Category D — Discovered during pr/11821 testing (2026-08-10)

Findings from smoke testing pr/11821 on this hardware. **Not filed upstream. Draft report in `scratchpad/pr-11821-report.md`.**

| ID | Description |
|----|-------------|
| D1 | Under `GDK_BACKEND=wayland`, mutter/GNOME provides no server-side decorations. Window is fully usable but has no GNOME titlebar / close / min / max. Expected on Mutter (CSD-only) but rough UX. Fix would require GtkHeaderBar or libdecor integration — out of scope for #11821 unless upstream wants to broaden. |
| D2 | Under default `GDK_BACKEND` (unset → XWayland), the main window opens but hangs before becoming interactive. Not yet confirmed whether this is a regression introduced by #11821 (EGL-on-X11 via `wxUSE_GLCANVAS_EGL=ON` + `a96dc5ad7`'s visual fix) or a pre-existing Fedora 44 / Mesa 26.1.6 / Intel `xe` issue affecting master too. Comparison test not yet run. |

## Build recipe — what actually works on Fedora 44 today

Baseline recipe until upstream lands the Category C fixes:

```bash
# Category C1/C2/C3/C4 workaround — install what -u should install:
sudo dnf install -y \
  libtool gcc-c++ ninja-build perl-FindBin perl-IPC-Cmd nasm \
  gtk3-devel glew-devel \
  mesa-libGL-devel mesa-libEGL-devel mesa-libGLU-devel mesa-compat-libOSMesa-devel \
  extra-cmake-modules eglexternalplatform-devel \
  cairo-devel libcurl-devel openssl-devel libquadmath-devel \
  dbus-devel systemd-devel \
  wayland-devel wayland-protocols-devel libxkbcommon-devel \
  libsecret-devel \
  gstreamer1-devel gstreamer1-plugins-base-devel \
  webkit2gtk4.1-devel libsoup-devel \
  glibc-langpack-en

# Category C7 workaround:
chmod +x BuildFedora.sh

# Build:
export CMAKE_BUILD_PARALLEL_LEVEL=6   # or whatever fits your RAM/CPU
./BuildFedora.sh -dsi

# After first FAILED deps build (if you skipped one of C2/C3/C4 above), clean the failed prefix:
rm -rf deps/build/dep_OpenSSL-prefix deps/build/dep_FFMPEG-prefix

# Category C5 workaround — apply after deps finish, before Studio link:
ln -sf ../lib64/libzlibstatic.a deps/build/destdir/usr/local/lib/libzlibstatic.a
```

Elapsed on the test machine (Intel Core Ultra 200V, 8 cores, 30 GB RAM, NVMe):

- **Full clean deps + Studio + AppImage:** ~40 min
- **Deps cached, Studio full rebuild + AppImage:** ~35 min
- **Deps cached, wxWidgets rebuild only, Studio incremental + AppImage:** ~40 min (larger than expected — branch change invalidated most .cpp objects)

## Workflow — phased plan (with status)

### Phase 0 — Fork and remotes → ✅ done (2026-08-08)

Remotes: `origin = mtharpe/BambuStudio`, `upstream = bambulab/BambuStudio`. `local/notes` created off `upstream/master`, this doc committed and pushed. `master` never committed to; passive mirror.

### Phase 1 — Baseline build → ✅ done (2026-08-09)

Baseline `bambu-studio` binary (149 MB) and `BambuStudio_ubu64.AppImage` (236 MB) at `build/`. See "Build recipe" above for how to reproduce.

### Phase 2 — Test pr/11821 → ✅ built + smoke tested (2026-08-10); ❌ findings not posted

- `git fetch upstream pull/11821/head:pr/11821` — fetched
- Nuked `deps/build/dep_wxWidgets-prefix` to force full wxWidgets rebuild with new EGL patch
- Built via same recipe → new binary with `eglMakeCurrent`, `eglSwapBuffers`, `wl_display_*`, `gdk_wayland_display_get_wl_display`, `wl_subsurface_interface` all linked in
- Smoke test findings: B2 dramatically improved under native Wayland (confirmed by user); default XWayland hangs on this hardware (D2, cause TBD); no SSD under GNOME Wayland (D1)
- Draft findings in `scratchpad/pr-11821-report.md`. Do not `gh` it — user posts manually if/when ready.

### Phase 2.5 — Confirm whether D2 is a regression (proposed, not started)

1. Return to `master` branch
2. Nuke wxWidgets prefix so it rebuilds against master (which has `wxUSE_GLCANVAS_EGL=OFF`)
3. Rebuild Studio, launch under default `GDK_BACKEND`
4. If it also hangs → D2 is a pre-existing Fedora 44 / Mesa 26.1.6 / `xe` issue. Update the draft.
5. If it launches → D2 is a real regression from #11821. Bisect the four PR commits to narrow.
6. Either way: sharpen the draft, hand to user.

### Phase 3 — Investigate B1 rounded corners (partial — needs retest)

1. Launch pr/11821 build under `GDK_BACKEND=wayland` and specifically observe tab-switch corner artifacts. Note: window has no SSD, so "wallpaper visible around rounded corners" may or may not still apply — the shape of the reproduction changes under Wayland.
2. If B1 vanishes under native Wayland → downstream effect of XWayland; closes with #11821 landing.
3. If B1 persists → source-diagnose paint handlers in `MainFrame` / notebook / `wxAuiNotebook` for tab-change repaints. Look for `EVT_PAINT` / `EVT_ERASE_BACKGROUND` handlers that don't fully cover the client area, especially in rounded-corner regions.
4. Once cause found: draft PR from a `fix/<slug>` branch, hand user the draft and copy-paste steps to open PR themselves.

### Phase 4 — Ongoing issue discovery

- New Linux bugs encountered → catalogue in Category C (or D if PR-specific)
- Each fix: reproduce, source-diagnose, draft PR on its own branch, hand to user for posting

## Branching topology summary

```
upstream/master (bambulab)
    │
    ├── master (local mirror — never commit here)
    │
    ├── local/notes                   → design docs, catalogue (this file lives here)
    │
    ├── pr/11821                      → fetched from upstream for Phase 2 testing
    │
    └── fix/<slug> for each new fix   → draft PR after test; USER posts manually
```

Also useful, on demand: `local/all-fixes` = merge of any in-flight `fix/*` branches for daily-use builds.

## Success criteria

- **Workflow proven** when the user opens (personally, via browser) the first PR from `mtharpe/BambuStudio` — likely a Category C build-system fix (small, obvious) or B1 (if it turns out independent of #11821).
- **B2 resolved** when #11821 lands (rely on upstream), and confirmed on our hardware once we've triangulated D2.
- **Daily-use build** = `BambuStudio_ubu64.AppImage` from `local/all-fixes` (or from `pr/11821` while B2 is the priority).

## Non-goals

- Not rewriting the Linux support architecture.
- Not duplicating in-flight upstream work (specifically PR #11821).
- Not committing to `master`; every change lives on its own branch off `upstream/master`.
- **Tooling never publishes to upstream.** See communication policy above.

## Open questions

- **D2 root cause**: is the XWayland hang a #11821-introduced regression or a Fedora-44/Mesa-26.1.6/`xe` pre-existing issue? Phase 2.5 above resolves this.
- **B1 under Wayland**: does it reproduce, or does the missing SSD change the shape enough that the original observation no longer applies?
- **Category C prioritization**: which of C1–C7 makes the best pilot PR? C7 (chmod +x) is trivially safe; C1 (dnf-not-apt) is high-impact; C4 (add libquadmath-devel) is small and clearly correct.
