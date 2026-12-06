# Changelog

All notable changes to **kiro-cinnamon** are documented here. Dates are `YYYY.MM.DD`, newest first.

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
