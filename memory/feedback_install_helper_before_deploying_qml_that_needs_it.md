---
name: feedback_install_helper_before_deploying_qml_that_needs_it
description: When a helper script's output format changes, hand over the sudo cp before (or with) deploying the QML that expects it, or keep the QML tolerant of the old format
metadata:
  type: feedback
---

The QML hot-reloads instantly but the backend script in `/usr/local/bin` only changes when the user runs `sudo cp`. Deploying the new QML first leaves the live UI broken (here: the program list stuck on "sampling..." because the old `procs` printed 4 fields and the QML wants 6) until they copy the script.

**Why:** happened in Session 57 (end-process buttons): I deployed the QML, then told the user to copy the script; I flagged it afterwards, but the user had a half-working card in between.

**How to apply:** for a format change, either make the parser accept both the old and the new format, or give the `sudo cp` command first and deploy the QML after the user confirms. State the dependency in the hand-over message at the top, not as a footnote. See [[project_vm_staged_script_install]] for the three-copies rule.
