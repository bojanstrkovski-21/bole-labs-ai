---
name: drun-show-actions-stays-off
description: User keeps drun-show-actions off; flat action rows (one extra row per desktop action) clutter the list
metadata:
  node_type: memory
  type: feedback
  originSessionId: 283ced70-3be3-49b8-a282-6b2581b3a672
  modified: 2026-12-13T18:45:11.096Z
---

Bojan keeps `drun-show-actions` off in the rofi categories setup. With it on,
every `.desktop` action (Firefox: New Window / New Private Window / Open
Profile Manager) becomes its own row, which he finds ridiculous clutter; he
turned it off years ago for the same reason.

**Why:** plain rofi has no collapse/expand for actions (checked source and
docs 2026-12-13); the `>` expander he remembers is not in rofi itself.

**How to apply:** don't suggest enabling it. If actions come up again, the
only idea he liked is on-demand access (keybind or right-click on the
selected app opening a small actions list), which would be a new feature in
`source/modes/drun-categories.c` and not yet scoped. The upstream port of
`is_action`/`action_name` into that file is still needed so actions launch
correctly if the option is ever enabled. See [[project-categories-fork]].
