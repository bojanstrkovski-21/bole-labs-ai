---
name: reference_ps_grep_kill_loop_kills_own_shell
description: ps | grep NAME | kill in a tool call kills the tool's own bash, whose command line contains NAME; use pgrep -x
metadata:
  type: reference
---

`ps -eo pid,args | grep "[g]tk4-widget-factory" | while read p rest; do kill $p; done` matched the tool's own `bash -c '...gtk4-widget-factory...'` process (the pattern is in the command text), killed it, and the call ended with exit code 144 half-way through. The `[g]` trick only hides the grep itself, not the surrounding shell.

**Why:** hit twice in dwm-quickshell Session 61 (false counts earlier, a killed shell later).

**How to apply:** to stop a program use `pgrep -x <comm>` (comm is truncated to 15 characters, see [[reference_pkill_comm_15char_truncation]]) or match on `/proc/<pid>/environ` (as the rig's `stop.sh` does with `DISPLAY=:99`); to count, use `pgrep -xc`. Never kill by a pattern that also appears in your own command line. See [[project_dwm-quickshell]].
