---
name: session-log-void-boki-qtile
description: "Running log of work sessions on void-boki-qtile, newest first; full detail in PROJECT.md and to-do.md"
metadata:
  type: project
---

Full project doc: `~/Projects/void-boki-qtile/PROJECT.md` (Current State, Next Steps, Recent Work), checklist in `to-do.md`. Convention follows bole-labs-ai (`YYYY-MM-DD — what was done`, update instead of duplicating).

## 2026-12-27 — bole-labs-ai sync
Cloned bole-labs-ai to ~/.agents and ran install.sh; memory now in Claude store, project memory/ and ~/.agents/memory/ (identical mirror rule); session commands follow ~/.agents/commands.

## 2026-12-27 — grid menu, dock launcher, dock settings
CardMenu for grid right-click and gear (hover, side list, outside click/Esc via Gdk event filter, keyboard stays with the grid). Dock launcher: Void logo, toggles the grid, outline while open (via `launchpad.pid`). Control Center > Dock: corners, outline, zoom, gap. Created PROJECT.md. See [[launchpad-progress]], [[control-center]].

## 2026-12-26 — dock and Control Center ports
Dock with auto-hide, zoom, right-click menu, drag reorder; Bar widgets, Power, Web apps, Time and weather pages; clipboard history; weather. Fixed GTK `translate_coordinates` returning two values. See [[mirror-live-and-staged]].

## 2026-12-25 — crash fix and Control Center
Resolution-change crash fixed (wpctl instead of libpulse). See [[dont-assume-measure-first]].

## 2026-12-23 — initial port
Keybinds merged from butter-qtile, grid launcher, dropdowns, theme switcher.
