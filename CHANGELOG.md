# Changelog

All notable changes to **kiro-cinnamon** are documented here. Dates are `YYYY.MM.DD`, newest first.

## 2026.12.20

### What Changed
- **Ctrl+Alt+H shows KiroTux Cinnamon Premium** (Erik: "the xfce solution would be not bad for cinnamon"). On the free
  Kiro Cinnamon it opens an offline page about the app in the web browser: a list of links to every tab and every look,
  then all of them to scroll through (the 13 tabs in sidebar order, the 50 ready-made looks, the 180 seasonal ones),
  with a "Get KiroTux Cinnamon on Ko-fi" button. With no web browser a notification says so. When the app is installed
  (KiroTux Cinnamon) the same key opens the app itself. The key comes from kiro-cinnamon-keybindings.

### Technical Details
- `usr/bin/kiro-cinnamon-premium-key`: a copy of kiro-xfce's `kiro-xfce-premium-key` (since 2026-12-13): `exec
  kirotux-cinnamon-premium` when `command -v` finds it, else the page in a real browser (`find_browser`, the kiro-news
  way), opened with `gio launch`; `xdg-open` alone would hand the page to Xed. The premium app already names this
  command as Kiro's (`KIRO_PROMO_COMMAND`) and takes Ctrl+Alt+H over from it.
- The page is built by `tools/make-premium-page.py` (not packaged) from `tools/premium-page.html`: the tab screenshots
  (Kiro-HQ `Kirotux/cinnamon-premium-tabs/`) and the app's own preview of every look, with each look's name and
  description read from the private app's look data. No premium code in this repo: only the check and pictures.

### Files Modified
- `usr/bin/kiro-cinnamon-premium-key` (new), `usr/share/kiro-cinnamon/kirotux-cinnamon-premium/` (new, generated)
- `tools/make-premium-page.py`, `tools/premium-page.html` (new)
- `README.md`, `CLAUDE.md`, `CHANGELOG.md`

## 2026.12.06

### What Changed
- **alacritty is the default terminal** (Erik: alacritty on every Kiro desktop). Cinnamon's own ctrl + alt + t and Nemo's "Open in Terminal" open alacritty. Cinnamon 6.8's default terminal is
  `velocitty` (Linux Mint's), which Arch does not have, so ctrl + alt + t did nothing.

### Technical Details
- README.md and CLAUDE.md added (the repo had no markdown scaffold).
- `usr/share/glib-2.0/schemas/90_kiro-cinnamon.gschema.override`: `[org.cinnamon.desktop.default-applications.terminal]` exec `alacritty`, exec-arg `-e`. Compiled
  against the real Cinnamon schemas with `glib-compile-schemas --strict`; ctrl + alt + t tested on a Belgian-layout box.

### Files Modified
- `usr/share/glib-2.0/schemas/90_kiro-cinnamon.gschema.override`, CHANGELOG.md, README.md and CLAUDE.md (new)
