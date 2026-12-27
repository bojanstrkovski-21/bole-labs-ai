---
name: omacalc_theme_folder_must_exist_at_start
description: Omacalc recolours live from ~/.local/state/omarchy/current/theme/colors.toml but only if that folder existed when it started
metadata:
  type: reference
---

Omacalc (Arch package `omacalc`, MIT, works on X11) reads four quoted hex keys (`background`, `foreground`, `accent`, `selection`) from `~/.local/state/omarchy/current/theme/colors.toml` and falls back to grey without it. It watches that folder and recolours live on in-place rewrite, atomic `mv` of the file, or swapping the whole folder; if the folder did not exist when the window started it never watches (needs one restart). Unquoted hex values are not read.

**How to apply:** create the folder before the first window can open (a theme writer should `mkdir -p` it), and tell the user the very first window may need one restart. `accent` is not visibly used.
