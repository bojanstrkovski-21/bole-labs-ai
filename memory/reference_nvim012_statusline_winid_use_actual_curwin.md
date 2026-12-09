---
name: reference_nvim012_statusline_winid_use_actual_curwin
description: Neovim 0.12 does not define g:statusline_winid during statusline eval; use g:actual_curwin. Headless nvim cannot verify statusline code - run nvim in tmux
metadata:
  type: reference
---

Inside a `%{%v:lua...%}` statusline expression on Neovim 0.12, `vim.g.statusline_winid` is `nil` (it is a Vim-only variable; `E121: Undefined variable`). The window being drawn is in `g:actual_curwin` (`tonumber(vim.g.actual_curwin)`). Comparing the nil to `nvim_get_current_win()` marked every window inactive and the custom statusline fell back to its inactive branch.

Headless checks missed it because `nvim_eval_statusline` does not set these variables, and the test had set `g:statusline_winid` by hand.

**Why:** the archboki-statusline "rounded shows no status line" bug on 2026-12-06.
**How to apply:** treat `actual_curwin` as the active-window test (and nil as active when evaluating headless). Verify statusline/tabline code in a real UI: `tmux new-session -d -x 120 -y 30 'nvim file'`, send keys with `tmux send-keys`, read it with `tmux capture-pane -p | tail -1`. PUA glyphs print as invisible/odd characters in the capture; map code points in a small Python filter. See also [[reference_unicode_pua_glyph_tool_calls]] (build glyphs with `vim.fn.nr2char`).
