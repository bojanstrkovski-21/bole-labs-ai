---
name: feedback-show-me-means-open-a-kitty-window
description: When Bojan says "run it and show me" for a TUI or GUI, open it in a new kitty window on his display and say so; previews rendered by me are not what he sees
metadata:
  type: feedback
---

For "run the new build and show me" on a terminal UI, launch it detached in a new kitty window on his display: `setsid -f kitty --title "<name>" --directory "$PWD" "$PWD/target/release/<bin>" >/dev/null 2>&1`, then confirm with `pgrep -x <bin>`. His terminal is `xterm-kitty` (DISPLAY=:0, X11) and kitty, alacritty, ghostty, wezterm, xterm are installed. Done in [[project-arc-boki-util]] on 2026-11-29.

**Why:** he judges looks (logo sharpness, layout) on his own screen, and my tmux plus Pillow renders only approximate it. He also closes windows himself, so check `pgrep` before assuming one is still open.

**How to apply:** tell him a window is open and that my own previews are approximations. His window manager ignores `initial_window_width/height`, so windows open at about 95x38 cells (verify with `stty -F /dev/pts/N size` on the app's tty). When replacing a window, kill the old one with `pkill -f "[k]itty --title <name>"` (the bracket trick keeps the pattern from matching my own shell, see [[reference-ps-grep-kill-loop-kills-own-shell]]).
