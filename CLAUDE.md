# CLAUDE.md — kiro-cinnamon

Kiro defaults for Cinnamon as one GSettings override. User-facing description: [README.md](./README.md).

## How it works
- `usr/share/glib-2.0/schemas/90_kiro-cinnamon.gschema.override`: wallpaper and default terminal (alacritty, `-e`).
  pacman's glib-compile-schemas hook compiles it. A value the user set wins.
- Keyboard shortcuts are not here: `kiro-cinnamon-keybindings` (dconf defaults).
- `usr/bin/kiro-cinnamon-premium-key` (ctrl + alt + h, bound in kiro-cinnamon-keybindings): the premium app when
  installed, else the offline page `usr/share/kiro-cinnamon/kirotux-cinnamon-premium/`. Rebuild the page with
  `tools/make-premium-page.py` after new looks or tabs (needs the private app tree and Kiro-HQ's
  `Kirotux/cinnamon-premium-tabs/`); it reads only names, descriptions and pictures: never copy premium code here.

## Do not change
- Check an override against the real schemas before shipping: copy `/usr/share/glib-2.0/schemas/*.xml` of a box
  with Cinnamon plus the override into a temp folder and run `glib-compile-schemas --strict` there (a bad key breaks
  every schema's compile).

## Build
Recipe `~/KIRO-PKG-BUILD-APPS/kiro-cinnamon`, flow `flow-kiro-cinnamon`, nemesis_repo. Erik runs it.
