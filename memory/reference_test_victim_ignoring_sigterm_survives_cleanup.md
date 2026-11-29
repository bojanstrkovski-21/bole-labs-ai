---
name: reference_test_victim_ignoring_sigterm_survives_cleanup
description: A test process that traps SIGTERM survives a cleanup script that sends TERM; kill -KILL it and re-check ps
metadata:
  type: reference
---

The Force-quit test process (`sh -c 'trap "" TERM; while :; do :; done'`) was still running after the rig's `stop.sh` (which sends SIGTERM to everything carrying the test DISPLAY) and even got picked up by the next test run as a duplicate.

**How to apply:** after any test that starts a process ignoring TERM, `pkill -KILL -x <name>` it and confirm with `ps -eo comm | grep -c '^<name>'`; never leave busy-loop test processes running. Related: [[feedback_test_cleanup_must_not_leave_live_shell_dead]].
