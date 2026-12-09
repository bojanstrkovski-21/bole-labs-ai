---
name: reference_qml_textinput_ontextchanged_fires_on_binding_use_ontextedited
description: A QML TextInput with text bound to a model plus onTextChanged calling a setter runs the setter at creation and on every external change; use onTextEdited
metadata:
  type: reference
---

`TextInput { text: model.value; onTextChanged: model.setValue(text) }` calls `setValue` when the item is created (text goes from "" to the bound value) and whenever the model changes by itself (for example after loading a file), not only when the user types. If the setter also saves, the save runs before a FileView has its path or before the real value has loaded; in dwm-quickshell's ClockModel it logged `Cannot write file, as no path has been specified` at every start and only avoided overwriting the saved file by luck.

**Why:** found in Session 62 (2026-12-08) with `console.trace()` inside `save()`, which printed the caller `onTextChanged (ClockWindow.qml:727)`.

**How to apply:** use `onTextEdited` for "the user changed this" (TextInput and TextField emit it only for user edits), keep `onTextChanged` only for reacting to the text itself. When a startup warning has no obvious source, put `console.trace()` in the function that logs or saves. See [[project_dwm-quickshell]].
