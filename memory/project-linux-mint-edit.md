---
name: project-linux-mint-edit
description: "linux-mint-edit compares two Erik Dubois Mint Chadwm trees; mint-chadwm is the newer installer; nothing has been run"
metadata:
  node_type: memory
  type: project
  originSessionId: 01a28a89-b38b-7e70-b75a-37b4d1d2f090
---

`linux-mint-edit` lives at `/home/bojanstrko/Projects/linux-mint-edit`. Study-then-adapt project for Erik Dubois Linux Mint Chadwm scripts. Target OS is Linux Mint. Stack is Bash, apt, Snap, git clones, and `make` / `dpkg-buildpackage`.

Two upstream trees, both untouched:

- `mint-chadwm/` — later Nemesis voyage-of-chadwm installer. No git. Runner `1-all-in-one.sh`. Documented in `mint-chadwm-overview.md`.
- `Ultimate-Linux-Mint-Cinnamon-22.2/` — older Mint 22.2 Cinnamon recipe. Nested clone of `https://github.com/erikdubois/Ultimate-Linux-Mint-Cinnamon-22.2.git`, last commit 2026-05-20 (`up.sh` “update” commits on the September 2025 scripts). Runner `0-current-selection.sh`. Clean and tracking `origin/main`.

`mint-comparsion.md` (that spelling) is the side-by-side table comparison. **mint-chadwm is the newer installer** even though Ultimate has the later git date.

**Facts that matter before editing:**

- Ultimate removes Mint apps first (Warpinator, HexChat, Transmission, Thunderbird, LibreOffice, Rhythmbox, and the rest). mint-chadwm removes none of those. Its only removal is `xdg-desktop-portal-gnome`, and only behind the Chadwm flag.
- mint-chadwm `install-chadwm.sh` exits unless `/tmp/install-chadwm` or `/tmp/install-ohmychadwm` exists. All-in-one never creates those files. Chadwm clone is `kirodubes/kiro-chadwm`, not the later `erikdubois/edu-chadwm` rename.
- Ultimate always builds the Chadwm source already in `arco-chadwm/` to `/usr/local/bin/chadwm`.
- No Flatpak apps in either tree. Snaps only in mint-chadwm: brave, code, opera, vivaldi (`--classic`).
- Both Surfn copies use `surfn-icons/*`. Current `erikdubois/Surfn` keeps the theme at `usr/share/icons/Surfn`.
- Do not run installers, add scripts, or build unless asked. Do not run Ultimate `up.sh` (it commits and pushes). The project root is not a git repository.

**How to apply:** Read `mint-comparsion.md` and `PROJECT.md` before changing scripts.
