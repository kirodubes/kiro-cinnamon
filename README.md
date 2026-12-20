# kiro-cinnamon

Kiro's defaults for the **Cinnamon** desktop, shipped as a GSettings schema override, so every user gets them unless
they changed the setting themselves.

## What it ships

| Path | What |
|---|---|
| `/usr/share/glib-2.0/schemas/90_kiro-cinnamon.gschema.override` | the Kiro defaults below |
| `/usr/bin/kiro-cinnamon-premium-key` | ctrl + alt + h: opens KiroTux Cinnamon Premium when installed, otherwise an offline page about it in the web browser |
| `/usr/share/kiro-cinnamon/kirotux-cinnamon-premium/` | that offline page: every tab and every look of the app |

- **Wallpaper:** the Kiro wallpaper (`org.cinnamon.desktop.background picture-uri`).
- **Terminal:** alacritty is the default terminal (`org.cinnamon.desktop.default-applications.terminal`). Cinnamon's own ctrl + alt + t and Nemo's "Open in Terminal" use it.

The Kiro keyboard shortcuts for Cinnamon live in a separate package, `kiro-cinnamon-keybindings`.

## Install

```bash
sudo pacman -S kiro-cinnamon
```

ArchLinux Tweak Tool installs it with the Cinnamon desktop; the Kiro ISO ships it in the cinnamon edition block.

<!-- KIRO-FUNDING-FOOTER:START — managed by Kiro-HQ/cascade-readme-footer.sh -->
## Help fund Kiro

Everything I build here stays free and open — always. If Kiro or any of these
tools have ever saved you time or taught you something, a small monthly
contribution helps keep the work going. Donations target break-even, nothing
more — the core always stays free for everyone.

- GitHub Sponsors: https://github.com/sponsors/erikdubois
- Patreon: https://www.patreon.com/c/kiroproject
- YouTube memberships: https://www.youtube.com/@ErikDubois/join
- Ko-fi: https://ko-fi.com/erikdubois
- PayPal: https://www.paypal.me/erikdubois
<!-- KIRO-FUNDING-FOOTER:END -->
