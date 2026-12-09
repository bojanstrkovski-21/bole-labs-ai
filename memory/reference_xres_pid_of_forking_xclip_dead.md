---
name: reference_xres_pid_of_forking_xclip_dead
description: "XRes (XResQueryClientIds) gives the pid of the process that opened the X connection; a forking xclip/xsel parent is already dead, so owner-pid checks on clipboard copies see a dead pid"
metadata:
  type: reference
---

When identifying who owns a selection (XFixes owner notify, then `XResQueryClientIds` mask 2 = PID), the
pid is of the process that opened the X connection. `xclip -i` and `xsel` fork into the background: the
connection opener is the parent, which has already exited, so `/proc/<pid>` is gone.

**Why it matters:** a clipboard watcher that checks the owner (password-manager filter) must decide what
to do with an unknown/dead pid. Fail closed (skip the copy) is the safe choice, but it silently drops
`echo x | xclip` copies; document it. Tests need a persistent owner process (python/ctypes), not xclip.

**How to apply:** any owner-based filter on X selections, in the dwm-quickshell clipboard helper
(`dwm-quickshell-clipboard`) or elsewhere.
