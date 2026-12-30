<div align="center">

# dune

**A tight, fast, private macOS in one command.**

Coral on charcoal · square windows · no Liquid Glass · no Apple bloat · no surprise updates

<img src="docs/render-1.png" alt="The desktop: no menu bar, no Dock, just the wallpaper" width="100%">

</div>

## Install

On a **fresh** macOS 26 or 27 Mac with Apple silicon:

```bash
git clone https://github.com/MoeDia/dune.git && zsh dune/mac-setup.sh
```

You only click buttons and type your password. When it's done, reboot, then confirm:

```bash
zsh dune/mac-setup.sh --check     # changes nothing
```

## What you get

| | |
|---|---|
| **Look** | Dark, coral accent, square corners, no transparency, Commit Mono |
| **Bars** | Menu bar and Dock auto-hide · Dock on the left · clock with seconds |
| **Windows** | [OmniWM](https://github.com/OmniNull/OmniWM) tiling + window switcher (free, no paid tier) · Maccy clipboard |
| **Terminal** | Ghostty · zsh · fzf, zoxide, eza, bat, ripgrep, fd, btop, lazygit, delta |
| **Code** | Neovim · herdr · Claude Code · git · gh · mise · Colima + docker |
| **Browser** | Firefox, themed · uBlock Origin + Proton Pass · telemetry off |
| **Media** | mpv (every codec, hardware decode, HDR) · yt-dlp · Syncplay · Transmission · LocalSend · Keka |
| **Privacy** | ~115 Apple services off (Siri, Apple Intelligence, analytics, ads, iCloud…) · telemetry hosts blocked |
| **Security** | Firewall + stealth · LuLu with 160+ rules for Apple processes · FileVault · no SSH or sharing |
| **Speed** | No animations · More Space display · Spotlight skips caches and build folders |
| **Updates** | Nothing updates by itself. Run `update` when you want to |

**macOS 27:** Apple turns its services back on at every boot. The LuLu rules cut their network access instead. After setup, import them: LuLu › Rules › Import › `~/Downloads/lulu-rules-dune.json`.

**macOS 26:** OmniWM 0.9.7 is the last version that runs there; newer ones need macOS 27.

**Coming from an older dune?** Re-run the script: it removes the AeroSpace and AltTab it installed and sets up OmniWM with the same shortcuts.

## Screens

<img src="docs/render-2.png" alt="Ghostty with herdr, Neovim and Claude Code" width="100%">

<table><tr>
<td><img src="docs/render-3.png" alt="lazygit, fastfetch and the shell"></td>
<td><img src="docs/render-4.png" alt="mpv and LocalSend"></td>
</tr><tr>
<td align="center"><sub>lazygit · fastfetch · eza</sub></td>
<td align="center"><sub>mpv · LocalSend</sub></td>
</tr></table>

## Keys

The full cheat sheet lands in `~/quickstart.html`.

| Keys | |
|---|---|
| `⌥ H J K L` · `⌥⇧ H J K L` | focus · move window |
| `⌥ 1–5` · `⌥⇧ 1–5` | switch · send to workspace |
| `⌘ D` · `⇧⌘ D` | split terminal right · down |
| `⌃ R` · `cd proj` | fuzzy history · jump to a folder |
| `⇧⌘ C` · `⌥ ⇥` | clipboard history · window switcher |

## Make it yours

Apps are listed in `CASKS` and `FORMULAE` at the top of [`mac-setup.sh`](mac-setup.sh): edit and re-run. Swap `wallpaper.png` for your own. Shell additions go in `~/.zshrc.local`, which setup never touches.

## Undo

```bash
zsh dune/mac-setup.sh --undo
```

Turns Apple services back on and removes the hosts block, Firefox policies, square corners, Spotlight exclusions and file limits.

## Credits

**Wallpaper:** *Silent Hill 3*-inspired artwork from [Wallhaven #qroy2d](https://wallhaven.cc/w/qroy2d), uploaded by **Cyb3RPh30nix**, cropped to 16:10. The original artist isn't listed; if it's yours, open an issue to have it credited or removed. Not covered by the MIT license.

<div align="center"><sub>MIT (code only)</sub></div>
