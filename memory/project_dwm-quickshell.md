---
name: project-dwm-quickshell
description: dwm-quickshell project — parent dir wrapping a ChrisTitusTech dwm fork + Quickshell shell layer, ported/renamed to chadboki-qswm
metadata: 
  node_type: memory
  type: project
  originSessionId: a1ef345b-4266-40ee-a890-c039b99ee333
  modified: 2026-09-24T21:23:13.523Z
---

**Renamed 2026-08-22 (Session 16): the built/deployed result of this whole
port is now `chadboki-qswm`, not `chadwm-boki`** — the user separately
runs an actual `chadwm-boki` (dwmbar/dwmblocks-based, unrelated to
Quickshell) on the same machine, and the two collided on binary name and
`~/.config`/`~/.local/share` paths. Binary, session `.desktop`, and every
deploy path were renamed end-to-end; this repo's own `chadwm-boki/`
working-copy folder name was deliberately kept as-is (a dev-workspace
label, never deployed) at the time. See the repo's own `memory/PROJECT.md`
Session 16 entry for the full rename. Everything below this note through
the next paragraph is older narrative that still says `chadwm-boki`
throughout — read it as history, not the current target name.

**Superseded 2026-09-07 (Session 21): that "leave it split" call is now
reversed at the user's explicit request** — full naming consistency
everywhere. Phase 1 (repo-only, done): the working-copy folder itself was
renamed `chadwm-boki/` → `chadboki-qswm/` (confirmed zero runtime risk,
it's never itself deployed), plus every doc/reference to it. **Phase 2
(the test VM's live checkout, `~/.config/chadwm-boki` → `~/.config/
chadboki-qswm`) done same session**: 3 backend scripts updated first
(`dwm-quickshell-theme`/`-chadwm-hotkeys`/`-compositor`), deployed, THEN
the directory moved, then live-verified through the real Control Center
UI (Theme list rendering, a real `make dwm` compile, a real
picom-config-path read/write). **A real correction found mid-work: there
is no "Phase 3."** The daily-driver machine's `~/.config/chadwm-boki` was
never a stand-in for this project's own work under the old name the way
the VM's was — it's the real, currently-running, pre-Quickshell config
(the very thing Session 16's rename exists to avoid colliding with), and
this project's own work has never been deployed to the daily driver at
all (a separate, still-undecided "deploy timing" item). Renaming that
directory on its own, with nothing of this project's work in it, would
just break the user's actual desktop for no reason — not attempted.
Whenever deploy timing eventually gets decided, that first real deploy
lands under the new name from the start, no rename needed there.
See the repo's own `memory/PROJECT.md` Session 21 entry for the full
breakdown.

**Session 17 (2026-08-22/23)**: built a full Weather panel-widget feature
end-to-end (backend + model + a card-based popup redesign + a full
Settings panel — units/time-format/refresh-interval/section toggles/
storm alerts/radar site). Also found and fixed a real regression from
Session 16's rename: `dwm-quickshell-theme`/`-chadwm-hotkeys`/
`-compositor` had been pointed at the nonexistent `~/.config/
chadboki-qswm` instead of the actual (deliberately unrenamed) live
checkout `~/.config/chadwm-boki` — see [[reference_qml_repeater_modeldata_property_declaration_collision]]
for one of the real QML bugs hit building the Weather feature. Full
write-up in the repo's own `memory/PROJECT.md` Session 17 entry.

**Session 18 (2026-08-23)**: compared three external projects for
portable ideas (JKBar, dwm-titus's Phase 4 batch, omarchy-display-
manager) and built the genuinely portable pieces from each — hover-glow,
edge-auto-scroll, CPU temp monitoring, a `dwm.c` SIGUSR2 graceful-exit
handler, `dwm-status` identity-verified cleanup, and Displays'
preview+15s-rollback. A real relogin surfaced a real bug (an abandoned
session killing a fresh `dwm-status` via a shared-`DISPLAY` identity
key), answered with a new abandoned-session-detection+cleanup feature —
verified against the actual bug it was built to fix, not just tested in
the abstract. See [[reference_bash_backgrounded_function_ps_cmdline]] for
a real self-caught false alarm along the way. Full write-up in the
repo's own `memory/PROJECT.md` Session 18 entry.

**Session 19/19-continued/20 (2026-08-30 through 2026-09-02)**: Control
Center rewritten around a generic, searchable route/row engine (Omarchy-
style redesign, 6 phases, all done) with a new Setup section (Pacman/AUR
install-remove-update, WebApps, Nerd Fonts). Suspend feature shipped. A
full test-coverage sweep brought every one of the ~22 backend scripts to
mutation-tested coverage (was 6) and found/fixed several real,
previously-unknown bugs (`dwm-status` leaking orphan processes on every
logout since Session 12, chief among them). Then the occupied-workspace/
urgent-tag panel indicators were fixed at the root — chadwm-boki's own
pre-existing `_NET_CLIENT_INFO`/`setclienttagprop()` needed the shell-
script consumer fixed, not a new EWMH mechanism — extended with a real
urgency flag through `dwm.c`'s `seturgent()`/`updatewmhints()`. See
[[reference_argb_hex_alpha_byte_parsing]] for a real `Theme.qml` bug
found live during that work. Also ported a real `dwm.c` correctness fix
from upstream (`restack()` was only re-raising the *selected* floating
window, not every floating window, letting an unselected one sink below
a tiled client), and closed a searchability gap by adding Network/
Bluetooth/Audio + a Screenshots submenu to Control Center. Full write-up,
as always, in the repo's own `memory/PROJECT.md` (Session 19/19
continued/20 entries) and `CLAUDE.md`'s Current State.

Root folder `dwm-quickshell` (path: `/home/bojanstrko/Projects/dwm-quickshell/`). **Purpose (confirmed 2026-07-16): an R&D workspace to study how `dwm-titus/` wires Quickshell into dwm, in order to port an equivalent integration onto the user's actual daily-driver fork, `chadwm-boki` (`/home/bojanstrko/.config/chadwm-boki/chadwm-boki/`, outside this repo, no `.git` yet).** `dwm-titus/` (a clone of ChrisTitusTech's heavily-patched dwm fork, X11/C99/Xlib) is reference material to study/diff against, not the target desktop itself. Its `docs/ROADMAP.md` Rofi→Quickshell migration is fully complete (all 10 phases checked off), not in progress.

**chadwm-boki gap analysis:** already has the EWMH atoms Quickshell's state bridge needs. Missing the `isaltbar`/`managetray`-style patch (dwm-titus: `altbarclass = "quickshell"` in `dwm.c`) that reserves bar space for a `quickshell`-classed window instead of tiling it — chadwm-boki currently draws its own bar (`showbar`/`floatbar`) with a native XEmbed systray fed by `dwmblocks-async`. Recommended: port only the space-reservation patch + one `rules[]` entry, skip porting dwm-titus's `tomlparser.c`/hot-reload-TOML system (chadwm-boki's static config.h+rules[] approach is fine as-is), bind new keys straight to `quickshell ipc --path ... call <target> <function>`.

**showbar/showsystray**: both are pure runtime guards throughout `dwm.c` (`updatesystray()` itself starts with `if (!showsystray) return;` at `dwm.c:3747`; `showbar`/`m->showbar` gates `drawbar()` and the bar-space geometry math in `arrangemon()`). Setting both to `0` in config.h is sufficient and safe — no surrounding code needs deleting/commenting, keeps the diff against upstream minimal. Loose ends once that's done: the `togglebar` keybind (`MODKEY+b`) would still flip the old bar back on if pressed; `dwmblocks-async`/`STATUSBAR "dwmblocks"` references in keybinds become dead-but-harmless.

**Working copy**: live config at `/home/bojanstrko/.config/chadwm-boki/chadwm-boki/` is frozen/never edited directly. A plain-copy working directory exists at `dwm-quickshell/chadwm-boki/` (made 2026-07-16, named **chadwm-boki-quickshell** in its own README.md) — all patch/porting work happens there; deploying back to the live path is a separate, not-yet-decided step.

**Progress in the working copy (2026-07-16)**: bar/tray/statuscmd pieces being retired for Quickshell were moved into `chadwm-boki/excluded-for-quickshell/` (not deleted): the `togglebar` keybind, the `ClkStatusText`/`sigstatusbar` button bindings, `rebuild-dwmblocks.sh`, and documentation of the dwmblocks references stripped from the volume/quit keybinds. One thing could NOT be removed: `#define STATUSBAR "dwmblocks"` in `config.def.h` — `dwm.c`'s `getstatusbarpid()`/`sigstatusbar()` reference it as a literal C string, so deleting it breaks the build unless those `dwm.c` functions are also patched out (not done, flagged for later). Verified the edited config still builds clean.

**Space-reservation patch ported (2026-07-16, same day, later pass)**: full `isaltbar`/`managealtbar`/`updatealtbar`/`unmanagealtbar`/`wmclasscontains` port from dwm-titus into `chadwm-boki/dwm.c`, hooked into `maprequest`/`scan`/`destroynotify`/`unmapnotify`/`configurenotify`. Deliberately skipped porting `managetray`/`scantray` (dwm-titus's secondary "tray" sub-window) — no second top-level window exists in the actual Quickshell `panel/` QML, so it'd be speculative. **Important correction to earlier advice**: `showbar` must stay `1`, not `0` — confirmed from dwm-titus's own `updatebarpos()` that it still gates space-reservation on `m->showbar`; the semantic meaning shifted from "dwm draws a bar" to "reserve bar-height space" once `updatebars()`/`drawbar()` are short-circuited (dwm-titus's own pattern: early `return;` + comment, dead code kept below — replicated here, only the `m->barwin` part of `updatebars()` was skipped, leaving the unrelated `m->tabwin`/tab-bar feature untouched). `showsystray=0` applied as originally planned (independent, no interaction with space reservation). Build reverified clean.

**All remaining items completed same day, final pass**: `rules[]` entries added for all 8 Quickshell popup titles (matched by title; noted this fork's `Rule` struct lacks an "always on top" field dwm-titus has); `config/quickshell/` copied in from `dwm-titus/`; keybinds wired (`SUPER+r`/`F1`/`slash`, power menu moved to `SUPER+CTRL+SHIFT+q` since `SUPER+CTRL+q` was already chadwm-boki's quit keybind); `getstatusbarpid`/`sigstatusbar`/`STATUSBAR` macro fully removed from `dwm.c`/`config.def.h` (confirmed dead once `ClkStatusText` bindings were gone — saved to `excluded-for-quickshell/statuscmd.c`); `scripts/install-deps.sh` created listing build deps (matches `config.mk`'s actual link list, no xcb unlike dwm-titus) + the `quickshell` AUR package + the runtime stack the panel needs — **not run**, user explicitly said not to install quickshell on this machine. Build reverified clean throughout.

The chadwm-boki-quickshell port is now feature-complete for a first test run; remaining steps are running the install script and test-driving it in a real/nested X session, then deciding on deployment back to the live config.

**Autostart chain ported (2026-07-16, session 2)**: dwm-titus starts Quickshell via `dwm.c`'s `runautostart()` (a C-level patch chadwm-boki doesn't have) execing `scripts/autostart.sh`, which launches `quickshell --no-duplicate` and waits for its tray IPC before unblocking XDG autostart. chadwm-boki's actual startup instead goes through `/usr/share/xsessions/chadwm-boki.desktop` → root-owned `/usr/bin/exec-chadwm_boki` → live `~/.config/chadwm-boki/scripts/run.sh` (a file that was NOT part of the working copy — lives in a sibling dir of the live config, discovered this session). Created `chadwm-boki/scripts/autostart.sh` (run.sh adapted: removed `dunst`/`eww daemon`/`dwmblocks` — all conflict with or are made redundant by Quickshell — added the Quickshell-start+tray-IPC-wait snippet once before the restart loop) and `chadwm-boki/scripts/exec-chadwm_boki` (updated wrapper pointing at `autostart.sh`). **Critical ordering constraint**: the live wrapper must not be repointed until `autostart.sh` actually exists at the live path — doing it first would break the next login. Neither has been deployed yet.

**VM test found a bug (2026-07-16, session 3)**: panel showed centered instead of docked to top. Root cause hypothesis: `isaltbar()` was WM_CLASS-only (the `_NET_WM_WINDOW_TYPE_DOCK` fallback dwm-titus has was deliberately dropped earlier) — if WM_CLASS doesn't match exactly on this Quickshell build, the panel falls through to normal `manage()`/tiling. Fixed: re-added `NetWMWindowTypeDock` to the netatom enum + interned it, added a raw-`Window` `getwinatomprop()` helper (chadwm-boki's existing `getatomprop()` needs a `Client*`, not available yet at `isaltbar()`-check time), restored the two-stage check matching dwm-titus. Build reverified clean. Not confirmed against the actual VM (no direct access) — gave the user `xprop` diagnostic steps to check the live WM_CLASS and confirm the VM is actually running the patched binary.

**VM test round 2 (2026-07-16, same session)**: two more reports — Quickshell not autostarting, and launcher showing no apps. The launcher one had a **confirmed root cause**: the actual `dwm-quickshell-*` backend scripts the QML shells out to (via `Commands.qml`) were never copied anywhere in this project at all — only the QML and a hand-written `autostart.sh` existed. Fixed by copying all 8 needed scripts (`dwm-quickshell-launcher/-state/-controls/-network/-controlcenter`, `dwm-system-health`, `dwm-lock`, `dwm-terminal`) from `dwm-titus/scripts/` into a new `quickshell-scripts/` folder at the repo root, with a README explaining that PATH installation is the only viable lookup method for chadwm-boki (Commands.qml's dwm-titus-specific `$data_dir` fallback path is meaningless here). `dwm-quickshell-state` has no fallback at all — must be on PATH. Also found and fixed a real portability bug in `autostart.sh` (bash-only `function run {}` under a `#!/bin/sh` shebang — would totally block the script on a dash-based `/bin/sh`) as a plausible but unconfirmed explanation for the autostart-not-launching report. Neither `quickshell-scripts/` nor `autostart.sh` are wired into any install/deploy step yet.

**VM test round 3 (2026-07-16, same session)**: user pasted an actual Quickshell crash log from the VM (`bole-labs@archboki` — same VM as `archboki-doom-emacs-project`). Confirmed root cause: `libxcb-cursor` (hard Qt 6.5+ requirement for the "xcb" platform plugin on X11) was entirely missing from `install-scripts/install-deps.sh`. Fixed — added to `quickshell_pkgs`. Log also showed a `could not connect to display` warning before the cursor-plugin one; unresolved whether that's a secondary artifact or a real separate DISPLAY-not-set issue — asked user to check `echo $DISPLAY` in that shell once libxcb-cursor is installed.

**VM test round 4 (2026-07-16, same session)**: user correctly caught that `libxcb-cursor` isn't a real Arch package (Debian naming) — corrected to `xcb-util-cursor` (already installed on this host). Full `sh -x` trace of `autostart.sh` on the VM confirmed all deployment steps correct (wrapper, script with `run()` fix, quickshell config, quickshell on PATH) but showed `quickshell --no-duplicate` never actually executing — inconclusive whether that meant a block or just trace truncation.

**VM test round 5 (2026-07-16, same session) — CONFIRMED WORKING**: manual `quickshell --no-duplicate` (foreground) now launches completely clean — `Configuration Loaded`, no crash, only harmless warnings (notification server already owned by something else; no desktop portal on this VM). User confirmed **the panel is now visibly docked at the top of the screen, not centered**. This confirms both major fixes from this session work end-to-end: the `xcb-util-cursor` package fix (resolved the Qt crash) and the restored `isaltbar()`/`_NET_WM_WINDOW_TYPE_DOCK` fallback (correctly docks the panel).

**VM test round 6 (2026-07-17)**: launcher/workspace pills still not working through Quickshell despite the scripts working perfectly standalone (`dwm-quickshell-launcher list` returned a full app list, `dwm-quickshell-state watch` streamed valid state). Root cause: user had installed `quickshell-scripts/` to `~/.local/bin`, which only ends up on `PATH` via interactive-shell rc files — Quickshell is launched via the display-manager chain (never sources `.bashrc`), so that directory is invisible to it and everything it spawns. Fixed by reinstalling to `/usr/local/bin` (matches dwm-titus's own `Makefile` convention).

**Session 3 end-of-day result (2026-07-17)**: confirmed working — panel docks correctly, launcher shows apps, keyboard workspace switching (`SUPER+1/2/...`). New open bug: mouse-click on workspace pills doesn't switch, not yet investigated. Not yet tested: control center, network, bluetooth, notifications, power menu. Deployment to live paths still pending, separate step.

**Standing gotcha for this project's VM-testing workflow**: file edits made in this repo don't automatically reach the test VM — the user manually re-copies/re-applies changed files there before rebuilding. When a fix "doesn't work," check whether the edited file actually landed on the VM first (e.g. `grep` for the specific changed line in both `config.h` and `config.def.h`) before assuming the fix itself is wrong — this exact scenario happened with the launcher-sticky-tags fix (`~0` never made it onto the VM, both files still showed the old `0`).

**Session 4 (2026-07-17/18): mouse-click workspace switching fixed.** Root cause: `dwm-quickshell-state`'s click handler calls `wmctrl -s N` (standard EWMH `_NET_CURRENT_DESKTOP` `ClientMessage` to the root window) — `chadwm-boki/dwm.c`'s `clientmessage()` only ever *published* that property, never listened for incoming requests, and returned early (`if (!c) return;`, root window has no `Client`) before ever checking message type. Keyboard shortcuts worked because they call `view()` directly, bypassing this entirely. Fixed by porting dwm-titus's `_NET_CURRENT_DESKTOP` handler in verbatim (chadwm-boki already had matching `TAGSLENGTH`/`view()` conventions, no adaptation needed), placed before the `if (!c) return;` bailout. Build reverified clean, not yet tested on the VM. Also reviewed last session's `count=4`/generic-names secondary observation — chadwm-boki's real `tags[]` has 5 entries and `setnumdesktops()` correctly publishes `TAGSLENGTH`, so that was very likely a stale-binary artifact from earlier testing, not a current bug; not chased further.

**Session 5 (2026-07-18/19): panel UX changes.** Investigated a bigger redesign request (tabbed launcher+controls popup, unified positions, global escape, click-anywhere-dismiss) by reading `quickshell-configs/` thoroughly and checking a user-linked reference repo (`myamusashi/vast-shell` — Wayland/layer-shell only, technique transferable but code isn't). Gave a complexity assessment; user then simplified scope down to: swap panel buttons (Logo → Launcher, new gear-icon button before Power → Control Center), fix the font (`Theme.fontFamily` "Mono"→"Propo", one shared property, applies everywhere), and bigger workspace tag icons (dedicated `workspaceIconFontSize`, decoupled from the shared `panelFontSize`). Key reusable lesson: **never guess Nerd Font Unicode codepoints from memory** — looked up `cod-settings_gear` via `raw.githubusercontent.com/ryanoasis/nerd-fonts/master/glyphnames.json` (got U+EB51) and verified the byte-written result, rather than typing a remembered private-use codepoint that could easily render as a blank/wrong glyph. Also caught a would-be bug myself (added a `required property` to `DwmPanel` but almost forgot to wire it into `shell.qml`'s instantiation, which would've crashed at startup) before it shipped. `qmllint` doesn't work in this sandbox at all for Quickshell-specific QML (Quickshell isn't installed here, deliberately) — used manual brace-balance checks instead. Not yet tested on the VM as of this note.

**Session 5 (2026-07-18/19) completed**: panel UX redesign shipped — button
reorg (Logo→Launcher, new gear button→Control Center), font switched to
"MesloLGS Nerd Font Propo", icon sizes tuned, close buttons unified, all 6
popups centered under the panel, a mutual-exclusion fix (opening one popup
now closes the others — was the cause of a reported multi-second "freeze"
from competing `grabFocus` grabs), Launcher converted `FloatingWindow`→
`PopupWindow`. Also fully implemented, VM-confirmed, and then deliberately
**abandoned** (explicit user call, not a failure) a concave "popup grows out
of the panel" corner effect adapted from `myamusashi/vast-shell` — it
crashed Quickshell once along the way. Final popup background
(`ShellSurface.qml`) reverted to a plain `Rectangle`: bottom corners
`radius: 12`, top border hidden via a same-color masking overlay rather
than `Shape`/`ShapePath` (deliberately avoiding that crash-risk surface a
second time). **Nothing from this session tested on the VM yet** — that's
the very next step. Full session-by-session detail lives in the repo's own
`memory/PROJECT.md`, not duplicated here per [[feedback-session-workflow]].

**Session 6 (2026-07-19)**: researched Noctalia v4's "attached panel"
technique (read the actual last-v4 source rather than guessing) — confirmed
it needs merging bar+popups into one shared Wayland layer-shell window,
which doesn't port to this project's X11/separate-window setup; adopted
what does apply (squared popup top corners, border color fix). Built a
full Clock/Calendar popup from scratch (4-level drill-down calendar, custom
strftime-style formatter, disk-persisted settings) — hit and fixed a real
startup crash along the way (`ClockModel.qml` missing `import QtQuick`,
needed for `Component.onCompleted` to resolve; same root cause worth
remembering for any future model file copying that pattern). Found
dwm-titus's unmerged `agent/honor-ewmh-above-state` branch and ported its
EWMH always-on-top handling into `chadwm-boki/dwm.c`, closing a gap flagged
all the way back in this project's Session 1. Built `dwm-titus-sync.sh` +
a `CLAUDE.md` Session Workflow step so future sessions auto-check dwm-titus
for updates instead of a manual investigation each time. Fixed a real
ordering bug in `push.sh` (independent of the sandbox's known Codeberg-auth
limitation) and, while consulting Codeberg's docs for that, found a 33MB+
tracked binary blob bloating `.git` — added a standing "run `make clean`
after every chadwm-boki test build" rule as a result. Cleaned up the
Launcher (category counts moved off buttons onto the status line, app list
now cached under `~/.config/quickshell/cache/` and reparsed on a schedule
instead of every open, new manual-refresh button). Diagnosed a Codeberg SSH
auth gap (no `Host codeberg.org` entry, duplicate key files) which the user
then fixed on Codeberg's side directly. **None of this session's
`quickshell-configs/`/`dwm.c` work has been tested on the VM yet** — full
detail as always in the repo's own `memory/PROJECT.md`.

**Hard rule reinforced by user (2026-07-16)**: this project is still in the testing/porting phase — do not touch anything outside `/home/bojanstrko/Projects/dwm-quickshell/` (no edits to `/usr/bin/exec-chadwm_boki`, `~/.config/chadwm-boki/`, `~/.config/quickshell/`, no `sudo cp`/deploy, no package installs) regardless of how explicit an instruction sounds, until the user separately says it's time to deploy. Prepare deployable files in the repo and hand over exact commands instead. Now written into `CLAUDE.md`'s Hard Rules too.

**Git repo initialized (2026-07-16, later same day)**: `main` branch, first commit `cc262d1` ("initial commit", 158 files). Fixed `chadwm-boki/dwmblocks-async` having its own `.git` (embedded-repo gitlink issue) by stripping its `.git` and tracking the real files (user's choice — keep in-tree, unlike `dwm-titus/` which stays gitignored). Remote: `https://codeberg.org/bojanstrkovski-21/dwm-quickshell.git`. **Push from this sandbox fails** (no HTTPS credential helper, SSH gets `Permission denied (publickey)`) — same known limitation as `[[project_dwm-quickshell]]`'s sibling project `archboki-doom-emacs-project`. User must run `git push -u origin main` from their own terminal.

**install-scripts relocated + desktop extras (2026-07-16, later same day)**: moved `chadwm-boki/scripts/` → `dwm-quickshell/install-scripts/` at the repo root (renamed per user request; all doc references updated). Added a "desktop extras" section to `install-deps.sh`: `thunar file-roller poppler` (file manager stack), `networkmanager`, `lightdm lightdm-slick-greeter` (matched to what `dwm-titus/lightdm/` itself uses on Arch). Still not run — script only, syntax-checked via `bash -n`.

**quickshell-configs relocated (2026-07-16, later same day)**: moved `chadwm-boki/config/quickshell/` → `dwm-quickshell/quickshell-configs/` at the repo root per user request (removed the now-empty `chadwm-boki/config/`). All three repo docs (`chadwm-boki/README.md`, root `CLAUDE.md`, `memory/PROJECT.md`) updated to the new path. Note: `install-scripts/install-deps.sh`'s `build_pkgs` array was edited outside this conversation (by the user or a linter) — a stray `bse` entry plus `cmake`/`curl`/`wget` were added alongside `base-devel`; left as-is, not reverted.

**Repo-level docs:** `dwm-titus/AGENTS.md` and `dwm-titus/SPEC.md` are the authoritative agent rules and product spec for anything inside `dwm-titus/` — read them before touching that subfolder, don't duplicate them at the root level.

**Root scaffolding:** `CLAUDE.md` and `memory/PROJECT.md` at the project root, created 2026-07-16, following [[feedback-session-workflow]] and [[feedback_git-security-discipline]].

**`dwm-titus` explored in full (2026-07-16):** monolithic (non patch-queue) dwm fork, X11-only, C99/pkg-config build with an in-tree TOML parser (`tomlparser.c`) compiled into the binary for runtime-hot-reloadable `hotkeys.toml`/`themes.toml`/`window-rules.toml`. `install.sh` is distro-aware (Debian/Arch/Fedora-RHEL) with three cumulative profiles (core/recommended/full); the Fedora ISO builder is not a separate installer — its Kickstart `%post` just runs `install.sh --non-interactive --profile core` on the freshly provisioned box. Full Quickshell shell layer (panel/launcher/controlcenter/controls/network/notifications/power/health) is QML UI shelling out to `scripts/dwm-quickshell-*` helpers for all real system interaction. The Rofi→Quickshell migration in `docs/ROADMAP.md` is 100% complete, not in progress. Full write-up at `dwm-titus-overview.md` in the repo root.

**Open items (as of 2026-07-16):** `dwm-titus/`'s git `origin` still points at upstream `ChrisTitusTech/dwm-titus` (not forked to the user's own account, user said decide later); root `dwm-quickshell/` is not yet its own git repo; the actual chadwm-boki port work hasn't started and it's unconfirmed whether it'll be tracked/committed from `chadwm-boki`'s own location or via this project.

**Session 27 (2026-09-13) + Session 28 (2026-09-20) — deploy timing is now
resolved, first real live deploy happened.** Session 27 (still on the test
VM) built a full System Updates panel widget, a `hotkeys.conf` deploy-
safety overhaul (found the file has its own separate, 4th live path beyond
the documented 3-copy quickshell-scripts/quickshell-configs rule), and
Power Menu/Self-Heal fixes. **Session 28 was the first session run on the
user's actual laptop** (`/home/bojan/Data/dwm-quickshell`, a different
machine/user than this sandbox's `/home/bojanstrko/...` — real live paths
`~/.config/quickshell`/`~/.config/chadboki-qswm`, only touched on the
user's explicit per-request "copy"/"deploy", never assumed) — the
long-open "deploy timing" question from Session 21 is answered: it already
happened. That session root-caused a real battery-pill bug (a Session 25
QML `id`-vs-property confusion, see
[[reference_qml_child_id_not_root_property]]), replaced SDDM with LightDM+
slick-greeter after a logout hang (never fully proven to be SDDM's fault,
but the hang stopped), added a Panel Opacity stepper, and fixed a real
`dwm.c` focus-restore bug. Git remote there is now SSH
(`git@codeberg.org:bojanstrkovski-21/dwm-quickshell.git`), pushed
successfully from the user's own terminal — pushes still never run from
inside a Claude session, same standing rule. Full write-up in the repo's
own `memory/PROJECT.md` Session 27/28 entries.

**Session 30 (2026-09-24)**: built and VM-verified the self-update
mechanism (Update > Desktop button + a 4th `desktop` Updates-pill source,
`.source-repo`/`.deployed-commit` markers since the deployed checkout has
no `.git`), Makefile-installed login-screen badge/avatar (renamed to the
exact filenames slick-greeter/AccountsService actually look for),
overhauled Default Apps (an elide-direction bug fix — see
[[reference_text_elide_direction_matches_meaningful_part]] — plus a
"Restore Defaults" action with a red-text flag for a missing preferred
app), built a UI Scale setting (absorbed the old Layout pixel sliders
into one master `Theme.uiScalePercent`, per direct "one master" decision
over keeping both), and found+fixed a real bug where a passive Control
Center hover was silently triggering the system polkit auth agent — see
[[reference_hover_handler_privileged_action]]. Full write-up, as always,
in the repo's own `memory/PROJECT.md` Session 30 entry.

**Session 8 (2026-07-30): direct SSH access to the test VM established.** A dedicated key (`~/.ssh/vm_archboki`, alias `archboki-vm`) now connects this sandbox straight to `bole-labs@192.168.122.81` (the disposable test VM only, never the live daily-driver machine) — no passwordless `sudo` there, so privileged steps still get handed to the user. This changed the whole testing workflow going forward: deploy via `scp`, restart Quickshell over SSH, screenshot via `xwd` piped through `magick` (neither `import` nor `flameshot` worked reliably there; ImageMagick v7 on the VM prints a deprecation warning for the old `convert` alias — use `magick file.xwd file.png` instead), simulate clicks via `xdotool` — instead of relaying commands through the user and waiting for pasted output. Also learned: **picom is deliberately kept off on this VM** (caused real sluggishness/freeze problems for the user previously) — don't suggest re-enabling it without being asked, and remember this means `ClickAwayPopup`-style semi-transparent/dimmed overlays render as flat opaque colors there (X11 ignores alpha entirely without a compositor).

**Why:** Check the repo's own `memory/PROJECT.md` for the current status log before assuming anything above is still accurate — this snapshot is from session 1 (plus one Session 8 addendum above).
**How to apply:** On "start session" in this project, read `memory/PROJECT.md` and `dwm-titus-overview.md` in the repo (more detailed/up to date than this snapshot) before proposing next steps.

**Sessions 53-57 (2026-11-15), all recorded in the repo's `memory/PROJECT.md`:** drag and drop for the panel module lists in Control Center (Bar & Widgets); the System stats card rebuilt in five steps from `system-to-do.txt`: real CPU/RAM percentages and optional numbers on the panel, all disks + disk read/write speed + every temperature sensor, a two-column layout with a thin divider, a busiest-programs list in butterdwm's look with "Show all", and end-process buttons with a power-menu-style confirm panel (10 s auto-cancel, Esc cancels, helper re-checks owner/name/protected before signalling). The user confirmed the kill flow works on a real program. All five system-to-do items are done; everything is uncommitted until the user pushes. If the program list shows only "sampling...", the installed `dwm-quickshell-sysstat` is older than the QML (see [[feedback_install_helper_before_deploying_qml_that_needs_it]]).

**Sessions 58-59 (2026-11-15):** GPU usage + temperature in the System stats card with per-vendor autodiscovery (nvidia-smi stream, AMD sysfs, Intel/nouveau temperature only); the updates pill icon is now a ring with the Arch logo inside it, with eight styles to pick in Control Center -> Bar & Widgets -> Updates icon (`core/UpdatesGlyph.qml`). Details in the repo's `memory/PROJECT.md`.

**Sessions 60-61 (2026-11-15):** `docs/FONTS.md` (why a Nerd Font v3+ Propo font is needed for the panel glyphs). Session 61: the generated `Chadboki-<name>` GTK themes can now be built on GTK's own built-in stylesheet (default, recolored per theme, one shared assets folder, needs python-gobject) or on `adw-gtk3-dark`; one switch plus a "Rebuild GTK themes" button in Control Center -> Appearance -> Theme; the first install builds all 72 themes; new `make install-quickshell` target and Update -> Desktop skipping the dwm compile when only Quickshell files changed; stale Celestial leftovers in `~/.config/gtk-4.0` and `~/.themes/X-GNOME-Metatheme` removed. Full record in the repo's `memory/PROJECT.md` (Session 61). See [[reference_gtk_builtin_stylesheet_hardcoded_hex_define_color_not_enough]] and [[feedback_new_paths_chadboki_qswm_not_dwm_titus]].

**Session 62 (2026-12-08):** runtime settings moved from `~/.cache/dwm-titus/` to `~/.local/share/chadboki-qswm/settings/` (caches to `~/.cache/chadboki-qswm/`) with a one-time migration in `make install-quickshell`; ClockModel startup warning fixed (see [[reference_qml_textinput_ontextchanged_fires_on_binding_use_ontextedited]]); GTK4 notebook tab hover fixed; the user's own theme commit `bea003f` (new `archboki-util.h`, generated true yellow) recorded; upstream dwm-titus branches dated and butterdwm synced (review at the top of `dwm-titus-updates-review.md`); root folder cleaned; `MEMORY.md` index shortened under the loader's 24.4 KB limit. Details in the repo's `memory/PROJECT.md`.

**Session 62 addendum (2026-12-08):** the window overview (Super+Tab, thumbnails through XComposite, new `activateclient()` in dwm.c) was built from the dwm-titus review item T1 and waits for the user's live test; the butterdwm `st` reload fixes and the live GTK restyle were done and tested the same day. Open follow-ups are in `sync's-to-do.txt` (T3 layout controls, T4 clipboard history, B3 libadwaita colours). See [[reference_ewmh_active_window_source_indication_dwm_wmctrl_vs_xdotool]].

