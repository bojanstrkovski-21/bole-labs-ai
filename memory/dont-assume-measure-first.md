---
name: dont-assume-measure-first
description: "Don't guess what the user means or what the cause is; check their screenshots/evidence first, and keep replies short"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 91efe3d3-a1a5-4e51-8cac-148f70c3a5df
  modified: 2026-12-23T22:10:57.322Z
---

Do not make assumptions about what the user wants or what a visual problem is. Before changing anything, read the evidence they gave (measure pixel colors from their screenshots with GdkPixbuf, reproduce the problem in a throwaway test window of my own) and match exactly what they point at.

**Why:** in the Thunar/Xed file-dialog theming (2026-12-23) I guessed twice (picked an accent color when they meant the darker hover shade; offered options when they had already said "same bg"), costing several rounds. The user said "put a rule, not make that kind of assumptions again" and earlier "you're wasting tokens".

**How to apply:** when a request names an image or "same as X", sample X's real values first and reuse them. Ask a question only if the evidence cannot settle it, and keep it to one line; otherwise act, then verify with a screenshot or measurement. Keep reports short. Never click or send keys in the user's own windows (use my own test window, e.g. a throwaway GTK dialog). See [[mirror-live-and-staged]].

**2026-12-25 repeat:** an xdotool test typed "Daily" + Enter into the user's own terminal (launcher had lost keyboard focus after a menu), submitting it as their message. Sending keys/clicks is only safe when the target is my own window AND it has focus; after any menu/popup, re-check focus first, or don't send keys at all. Prefer reading the user's own check ("please try X") for anything interactive.
