---
name: reference_qml_listview_new_array_model_resets_scroll
description: A ListView whose model is replaced by a new JS array on every refresh jumps back to the top; feed it an integer count and read rows by index
metadata:
  type: reference
---

Giving a `ListView` a new array each time the data refreshes (a 2 s poll replacing `rows`) resets the view: the scroll position snaps to the top and delegates are rebuilt. Same family as [[reference_qml_repeater_integer_model_count_change_rebuilds_delegates]].

**Why:** found in the System stats card's "Show all" program list (Session 56): scrolling mid-list was lost on every refresh.

**How to apply:** `model: root.rows.length` (an integer) and in the delegate `readonly property var d: root.rows[index]`, guarding every use against `undefined` (the count can shrink before the delegate is destroyed). Verified: scroll position stays put across refreshes. To stop rows jumping under the pointer, freeze the ORDER (a list of names) while hovered and keep updating the numbers.
