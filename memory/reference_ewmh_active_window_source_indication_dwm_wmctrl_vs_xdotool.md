---
name: reference_ewmh_active_window_source_indication_dwm_wmctrl_vs_xdotool
description: Stock-style dwm only marks a window urgent on _NET_ACTIVE_WINDOW; wmctrl -a (source 0) cannot switch tags, xdotool windowactivate (source 2) can if dwm honours pager requests; XComposite can capture dwm-hidden windows
metadata:
  type: reference
---

In dwm (and the chadboki-qswm fork before Session 62) `clientmessage()` handles `_NET_ACTIVE_WINDOW` by only calling `seturgent()`. So `wmctrl -i -a <id>` does nothing for a window on another tag: it neither switches the tag nor focuses. `wmctrl` sends the request with source indication 0, `xdotool windowactivate` with 2 (pager/tool, libxdo `data.l[0] = 2`). The fix that keeps focus-stealing prevention: act only when `cme->data.l[0] == 2` (select the monitor, `view()` the lowest tag of the window, `show()` if `HIDDEN(c)`, `focus(c); restack()`), leave source 0/1 as urgent.

Windows on other tags are only moved off screen by dwm (x = -2 * width), never unmapped, so a compositor still holds their pixmap: `XCompositeNameWindowPixmap` (+ `XRenderComposite` with a transform to scale) captures them, while `xwd -id` and `import -window` fail. A running compositor owns the `_NET_WM_CM_S<screen>` selection, a cheap "is there one" test. ctypes from python is enough, no Pillow: PNG = signature + IHDR + zlib IDAT + IEND.

**Why:** found while building the dwm-quickshell window overview (Session 62, 2026-12-08); the dock helper's `activate` (wmctrl) had silently only ever worked for visible windows.

**How to apply:** any new "go to this window" feature uses `xdotool windowactivate` once dwm has `activateclient()`; test it on Xvfb with a real dwm build and one window per tag (`xdotool set_desktop N` before starting each). See [[project_dwm-quickshell]].
