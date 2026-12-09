---
name: feedback_new_paths_chadboki_qswm_not_dwm_titus
description: In dwm-quickshell, anything new uses the chadboki-qswm name and lives under ~/.local/share/chadboki-qswm/ (settings that can ship as first-install defaults), never dwm-titus or ~/.cache
metadata:
  type: feedback
---

New files, folders, settings keys and docs in dwm-quickshell are named `chadboki-qswm`, not `dwm-titus`, and durable settings go under `~/.local/share/chadboki-qswm/` (for example `settings/gtk-base`), not `~/.cache/`. Said by the user in Session 61 ("we changed every occurrence of titus, remember"; "everything can go in .local from here so I can save it as settings for first install on other machines").

**Why:** the project was renamed from the dwm-titus port; settings kept under `~/.local/share/chadboki-qswm/` can be copied as defaults for a first install, while a cache dir is for disposable data. The user believed the rename was complete, but it is not: runtime settings still live in `~/.cache/dwm-titus/*.json` (ControlCenterModel `settingsCacheDir`, Clock/Weather/Drawer/Notification models, `dwm-quickshell-wallpaper`, `dwm-quickshell-controlcenter` `dwm_config_dir`, `dwm-system-health`). Comments crediting the original dwm-titus project are fine and should stay.

**How to apply:** use the new name and location for everything you add; the old `~/.cache/dwm-titus` files were moved in Session 62 (one-time copy in `make install-quickshell`); the system xorg file `90-dwm-titus-display.conf`, `$XDG_RUNTIME_DIR/dwm-titus` and a few old titus-only scripts still carry the name on purpose (see `to-do-tasks.txt` item 0.j); when you read the old paths in the code, say so instead of assuming the rename is done. See [[project_dwm-quickshell]].
