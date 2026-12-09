---
name: quickshell_jsonadapter_var_list_not_array
description: A Quickshell JsonAdapter `var` property holding a saved list reads back as a non-Array (Array.isArray false) - copy through JSON before validating
metadata:
  type: reference
---

In Quickshell, a `JsonAdapter` property declared `property var cities: null` that holds a list in the saved file is returned by the aliased `FileView` property as a wrapped value: `typeof` is "object", `Array.isArray()` is **false**, yet `JSON.stringify()` prints the list fine. Code that validates with `Array.isArray` then treats a perfectly good saved list as "nothing saved" and silently reseeds the defaults on every start (other scalar properties in the same file persist, which hides the bug).

**Why:** hit while building the dwm-quickshell world clock (2026-12-09): edits saved correctly to the file but were lost on restart.

**How to apply:** in the load function copy first: `const t = JSON.stringify(file.list); const list = t === undefined ? null : JSON.parse(t);` and validate `list`. Test persistence with a real restart of a scratch Quickshell, not only a write.

Related: [[quickshell_singleton_rebuilt_with_defaults_on_reload]]
