---
name: project_neovim_boki_vimpack
description: Bojan's neovim config (live ~/.config/nvim, repo neovim-boki-vimpack) - layout, sync procedure, custom archboki-statusline, open ideas
metadata:
  type: project
---

Neovim 0.12 config using built-in `vim.pack` (lock file `nvim-pack-lock.json`). Live copy: `~/.config/nvim`. Repo copy: `/home/bojanstrko/mnt/Toshiba2/Boki 2/Github-Boki/neovim-boki-vimpack/.config/nvim/` (GitHub bojanstrkovski-21/neovim-boki-vimpack, branch master). Bojan commits and pushes himself.

**Sync live -> repo:** `rsync -rltv --exclude='.git/' ~/.config/nvim/ "<repo>/.config/nvim/"` then `diff -rq` to verify. rsync is run without `--delete`, so files deleted live (e.g. `lua/plugins/lualine.lua`) must be removed from the repo by hand. Always sync when asked; never git-commit.

**State as of 2026-12-07:** lualine removed; `lua/archboki-statusline.lua` is the whole statusline (own code, three styles `flat`, `powerline`, `archboki`, picked by the uncommented `style = "..."` line near the top or `:StatuslineStyle <name>`, which rewrites that block). Contrast logic is adapted from lualine's auto theme (MIT, credited in a comment); `desert` and `evening` get dark bar text via the `dark_bar_text` table. Old configs live in `lua/old/` and `old/`. `plugins/themes.lua` is not loaded (commented out in `init.lua`); the live colorscheme setup is `plugins/everforest.lua`, and `current-theme.lua` is rewritten by the fzf-lua colorscheme picker.

**Next:** `custom_write_plugins.md` in the config root lists plugins to replace with custom code (fidget segment, custom tabline for barbar, transparent.nvim, telescope removal first). Nothing from it is applied yet.

**Why:** Bojan wants fewer plugins and a self-written, readable config he fully controls.
**How to apply:** state intent and wait before edits (confirm-first); after config changes, verify in a real nvim via tmux ([[reference_nvim012_statusline_winid_use_actual_curwin]]) and offer the sync. Plugin source changes need [[reference_vim_pack_change_src_del_first]].
