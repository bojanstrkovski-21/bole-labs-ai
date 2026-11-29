---
name: reference_gtk_builtin_stylesheet_hardcoded_hex_define_color_not_enough
description: GTK3/GTK4 built-in dark stylesheets use hard-coded hex, so overriding @define-color leaves grey patches; recolor a copy instead
metadata:
  type: reference
---

GTK's own built-in dark stylesheets (GTK3 `resource:///org/gtk/libgtk/theme/Adwaita/gtk-contained-dark.css`, GTK4 `.../theme/Default/Default-dark.css`) are compiled with hard-coded hex (`#353535` window, `#2d2d2d` fields, `#1b1b1b` borders, `#15539e` selection, about 20 greys). They have 0 `var()` uses and `@import`-ing them works. Only about 36 `@define-color` names exist and most widgets do not use them, so a theme that only redefines those keeps grey leftovers.

**Why:** found while moving the Chadboki GTK themes off adw-gtk3-dark (dwm-quickshell, 2026-11-15). The earlier belief "GTK 3.24 cannot parse the built-in CSS because of var()" was wrong.

**How to apply:** to theme the built-in sheet, read it with python `gi` (`Gio.resources_lookup_data`, one process per Gtk major version; GTK4's resource tree is `Default/`, GTK3's is `Adwaita/`), map every near-grey hex through a palette ramp and the stock blue to the accent, copy the `assets/` folder next to it (the sheet uses relative `url("assets/...")`). Also: the stock sheet paints hover/checked with `background-image`, which draws over a `background-color`, and gives headerbar stack-switcher buttons a more specific rule than `button:checked` -- override with `background-image: none` and mirror the selector. See [[project_dwm-quickshell]].
