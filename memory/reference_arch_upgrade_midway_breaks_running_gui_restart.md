---
name: arch_upgrade_midway_breaks_running_gui_restart
description: Do not start or restart a Qt/Quickshell app while pacman -Syu is still running - half-upgraded libxkbcommon/nvidia libs abort it or kill OpenGL
metadata:
  type: reference
---

During a long `pacman -Syu`, packages are replaced one by one, so for minutes the system is a mix of old and new libraries. A Qt/Quickshell app started in that window can abort at startup (seen 2026-12-11: `libxkbcommon` 1.13.3 already installed while `libxkbcommon-x11` was still 1.13.2 -> assertion in `QXcbConnection`, SIGABRT, two core dumps), and with an nvidia driver bump the new userspace libs against the still-loaded old kernel module give "Failed to initialize graphics backend for OpenGL" until a reboot. `pacman -Q` read mid-transaction can also print a bogus "could not open .../desc" for the package being replaced; re-check after the transaction ends before calling a package database entry damaged.

**How to apply:** if asked to "check the crash" and `pgrep -ax pacman` shows a running upgrade, say so, do not restart the shell, wait for pacman to finish and the reboot. Find the cause with `coredumpctl info` plus `/var/log/pacman.log` timestamps.

Related: [[quickshell_hot_reload_new_inline_component_fails]]
