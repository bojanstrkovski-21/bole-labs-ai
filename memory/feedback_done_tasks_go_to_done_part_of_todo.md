---
name: feedback_done_tasks_go_to_done_part_of_todo
description: "dwm-quickshell: a finished task moves to the DONE part of to-do-tasks.txt, from any to-do file; delete a to-do file once it holds nothing open"
metadata:
  type: feedback
---

When a task in any to-do file of a project (for example `sync's-to-do.txt`, `omarchy-feature-to-do.txt`)
is finished, move it to the DONE section of the main `to-do-tasks.txt`, text kept. Delete the source file
once it has nothing open left. Items that are only built and untested (DONE-UNTESTED) stay where they
are until the user has tested them live.

**Why:** the user (2026-12-09) wants one place that records what is done, and no to-do files that only
hold finished work.

**How to apply:** at the moment a task is accepted as done, not only at end of session.
