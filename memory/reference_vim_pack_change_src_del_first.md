---
name: reference_vim_pack_change_src_del_first
description: Changing a vim.pack plugin's URL or removing it - vim.pack.del with force first, then edit config; plugin name is the URL basename so same-basename repos collide
metadata:
  type: reference
---

To swap a `vim.pack` plugin to a new source (renamed/moved repo) or remove it cleanly: run `nvim --headless -c 'lua vim.pack.del({"name"},{force=true})' -c 'qa!'` BEFORE editing `vim.pack.add` in the config, then edit the config, then start nvim once (headless works, it auto-confirms) so the new source installs and the lock file gets the new `src`/`rev`. `del` removes both the plugin directory and its lock entry; `force` is needed because the plugin is active in the session. The traceback printed afterwards (config requiring the just-deleted plugin) is harmless.

The plugin name is the URL basename: `arcticicestudio/nord-vim` moved to `nordtheme/vim`, whose name `vim` collides with `dracula/vim`. Pin the name in the spec: `{ src = "https://github.com/nordtheme/vim", name = "nord-vim" }`. Old org URLs still redirect, so URL updates are low urgency.

**Why:** done for mason, mason-lspconfig, mini.icons, colorizer, maximize and nord-vim on 2026-12-06 (all loaded fine afterwards).
**How to apply:** use this order for any plugin source swap or removal in Bojan's config; see [[project_neovim_boki_vimpack]].
