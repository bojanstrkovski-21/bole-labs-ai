---
name: mirror-live-and-staged
description: Every qtile config change must be made in both ~/.config/qtile and the staged port copy
metadata:
  node_type: memory
  type: feedback
  originSessionId: 91efe3d3-a1a5-4e51-8cac-148f70c3a5df
  modified: 2026-12-23T17:16:33.522Z
---

Make every change in both `~/.config/qtile/` (live) and `~/Projects/void-boki-qtile/port/qtile/` (staged, used by port/install-void.sh).

**Why:** the user's standing rule; the staged copy is what gets installed on a fresh Void machine.

**How to apply:** after editing a script, config or picom file, copy or sed both. The user runs sudo/package installs themselves (`! sudo xbps-install ...`); stop only processes I started. See [[launchpad-progress]].
