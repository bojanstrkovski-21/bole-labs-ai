---
name: reference_libadwaita_without_adwaita_follows_theme
description: "Stock libadwaita ignores gtk-theme-name (only ~/.config/gtk-4.0/gtk.css counts); AUR libadwaita-without-adwaita follows the system theme; detect stock via pacman -Qq on both names"
metadata:
  type: reference
---

Stock libadwaita (GTK4) apps ignore `gtk-theme-name`; they read only `~/.config/gtk-4.0/gtk.css`
(named colours such as `@define-color window_bg_color`). The AUR `libadwaita-without-adwaita` provides
and conflicts with `libadwaita` and is patched to follow the system GTK theme, so no gtk.css is needed.

**Detection gotcha:** `pacman -Q libadwaita` resolves provides, so it succeeds for both. Stock means
`pacman -Qq libadwaita-without-adwaita` fails AND `pacman -Qq libadwaita` succeeds.

**How to apply:** theming work on Arch X11 setups: check which libadwaita is installed before writing a
gtk-4.0 colour block; on the patched one it is unnecessary. Used in dwm-quickshell's
`dwm-quickshell-theme` (`set-gtk4-colors auto|on|off`).
