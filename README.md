# Selene

<p align="center">
  <img src="assets/selene-mascot.jpg" alt="Selene Mascot" width="320" />
</p>

<p align="center">
  <strong>A GPU-accelerated Wayland/Vulkan terminal emulator written in <a href="https://blood-lang.org/">Blood</a>, built natively for <a href="https://omarchy.org/">Omarchy</a>.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/language-Blood%200.0.30-db5472?style=flat-square" alt="Written in Blood 0.0.30" />
  <img src="https://img.shields.io/badge/platform-Omarchy%20%2F%20Arch%20Linux-1e1e2e?style=flat-square" alt="Omarchy / Arch Linux" />
  <img src="https://img.shields.io/badge/renderer-Wayland%20%2B%20Vulkan-65f5d4?style=flat-square" alt="Wayland + Vulkan" />
  <img src="https://img.shields.io/badge/license-MIT-4ade80?style=flat-square" alt="MIT License" />
</p>

> **Beta (`v0.1.4-beta`):** Selene is an early beta built on the experimental Blood `0.0.30` toolchain and `wgpu-native` v29. Expect rough edges and breaking changes as both Selene and Blood evolve.

Every feature — native prompt styles (`selene prompt`), keystroke-tracked autosuggestions, GPU status bar, fuzzy history picker, split panes, and live Hyprland transparency — is built natively in pure Blood. Everything can be toggled live in-place via the **Command Palette (`Ctrl+Shift+P`, `Space` toggles settings)**, including one-click **Vanilla Mode** and **Save Current Settings as Default**.

Selene ships in **two tailored editions** from the same Blood codebase:
- **Omarchy Edition (`selene` / `build/selene`):** Automatically tracks Omarchy's live theme (`colors.toml`) and system font (`omarchy-font-current` + `shell.toml`), omitting redundant theme & font pickers from settings.
- **Vanilla Arch Edition (`selene-arch` / `build/selene-arch`):** Standalone Arch Linux build with **8 built-in color palettes** and **6 Nerd Font choices** right inside the Command Palette.

## Highlights

- **Tabbed Command Palette (`Ctrl+Shift+P`, `Tab` switches tabs):** Split cleanly into **Customization** (`Space` toggles settings in-place with live badge updates) and **Actions** (`Enter` runs splits, zoom, tabs, history, Omarchy reload) with fuzzy search.
- **Native Blood Prompt Engine (`selene prompt`):** Built-in compiled Blood renderer for `darkblood`, `minimal`, `powerline`, `robbyrussell`, and `vanilla` (leaving Starship / your native shell prompt 100% untouched) with pure-Blood zero-fork `.git/HEAD` branch detection, ANSI 16-color palette syncing, and OSC 7 / OSC 133 semantic marks.
- **Live Window Transparency & Blur Toggle (`100% / 92% / 85% / 75%`, `BLUR` / `CLEAR`):** Applies real-time Hyprland compositor opacity and lets you switch live between frosted blurred glass and clear sharp transparency (supporting both Hyprland 0.57+ Lua and classic Arch Hyprland).
- **One-Click Vanilla Mode (`--vanilla` or `Ctrl+Shift+P` → `Toggle Vanilla Mode`):** Instantly strips prompt overrides, custom palettes, native status bar, autosuggestions, opacity, and unfocused dimming for a completely raw terminal.
- **Optional Native GPU Status Bar (`status-bar = true`):** Rendered directly in Vulkan at the bottom of the window showing CWD, pure-Blood zero-fork `.git/HEAD` branch detection, split count, and active mode.
- **Native Keystroke-Tracked Inline Autosuggestions:** Pure-Blood ghost completion integrated directly into Selene's input pipeline and verified against echoed terminal cells; works with **any prompt or shell** (Selene prompts, Starship, Bash, Zsh, Fish), seeds from `~/.bash_history`, `~/.zsh_history`, and `~/.local/share/selene/history`, and auto-suppresses in `nvim`/`btop`, password prompts, and while commands run.
- **Native Fuzzy Scrollback Search (`Ctrl+Shift+F`, toggleable):** Pure-Blood fuzzy finder over the active pane's scrollback & screen (`Enter` jumps and highlights the line, `Tab` copies it to clipboard). Toggle it off in Customization (or `--no-fuzzy-search`) to fall back to standard exact literal Find.
- **Fuzzy History Picker (`Ctrl+R`):** Built-in Atuin/`fzf`-style history overlay (`Enter` to run, `Tab` to insert without running).
- **Split Panes & Auto-Hiding Tabs:** Horizontal/vertical binary splits per tab (`Ctrl+Shift+D` / `E`), `Alt+Arrows` focus navigation, `Ctrl+Shift+Z` pane zoom, subtle unfocused pane dimming, and an auto-hiding tab bar.
- **Color Emoji & Native Wayland Fractional Scaling:** Native BGRA8 color emoji rendering, `wp_fractional_scale_v1`, smooth eased mouse-wheel scrolling, and 1-to-1 scaling with Omarchy's `~/.config/omarchy/shell.toml` `[font] base-size`.

## Install on Arch Linux / Omarchy (Recommended)

Pre-built Arch Linux Pacman packages (`.pkg.tar.zst`) for **both** editions are automatically built and tested on Arch Linux for every release on the **[GitHub Releases](https://github.com/ArchDaemon87/selene/releases)** page — no Blood compiler or manual `wgpu-native` setup required:

**Omarchy Edition** (tracks Omarchy's live theme & font switcher):
```sh
curl -fLO https://github.com/ArchDaemon87/selene/releases/download/v0.1.4-beta/selene-0.1.4beta-1-x86_64.pkg.tar.zst
sudo pacman -U ./selene-0.1.4beta-1-x86_64.pkg.tar.zst
```

**Vanilla Arch Edition** (includes 8 built-in color themes & 6 Nerd Fonts):
```sh
curl -fLO https://github.com/ArchDaemon87/selene/releases/download/v0.1.4-beta/selene-arch-0.1.4beta-1-x86_64.pkg.tar.zst
sudo pacman -U ./selene-arch-0.1.4beta-1-x86_64.pkg.tar.zst
```

Installing the package automatically sets up:
- **Native binary & bundled WebGPU runtime:** `/usr/bin/selene` linked privately to `/usr/lib/selene/libwgpu_native.so` (zero `LD_LIBRARY_PATH` leakage into child shells)
- **Desktop integration:** App launcher entry (`/usr/share/applications/selene.desktop` with `X-Omarchy-Dock-Click=new`), edition-specific 512×512 PNG icon (`/usr/share/icons/hicolor/512x512/apps/selene-terminal.png` — Omarchy or Arch themed), and MIT license
- **Core Wayland/Vulkan dependencies:** `wayland`, `libxkbcommon`, `libxcb`, `harfbuzz`, `fontconfig`, `freetype2`, `vulkan-icd-loader`, and `hicolor-icon-theme`

*(If you previously installed Selene manually into `~/.local/bin/selene` or `~/.local/share/applications/selene.desktop`, remove those local copies so the system package is not shadowed.)*

## Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Shift+P` | **Command Palette** (`Tab` switches `Customization` / `Actions`; `Space` toggles settings) |
| `Ctrl+R` | **Fuzzy Command History Picker** (`Enter` run / `Tab` insert) |
| `Right` / `End` / `Ctrl+F` | Accept full inline autosuggestion |
| `Alt+Right` / `Ctrl+Right` | Accept next word / path segment of autosuggestion |
| `Esc` | Dismiss active autosuggestion |
| `Ctrl+Shift+D` / `Ctrl+Shift+E` | Split pane right / down |
| `Ctrl+Shift+X` | Close active split pane |
| `Ctrl+Shift+Z` | Toggle split pane zoom |
| `Alt+Arrows` | Move focus between split panes |
| `Ctrl+Shift+Up` / `Down` | Jump to previous / next prompt (OSC 133) |
| `Ctrl+Shift+T` / `Ctrl+Shift+W` | New tab (inherits CWD) / Close tab |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous tab |
| `Alt+1`..`Alt+9` | Jump directly to tab 1..9 |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy / Paste |
| `Ctrl+Shift+F` | **Fuzzy Scrollback Search** (`Enter` jump / `Tab` copy; falls back to exact Find when toggled OFF) |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Zoom font in / out / reset |
| `Ctrl+Shift+R` | Force reload Omarchy theme & font |
| `Ctrl+Shift+B` | Cycle tab bar mode (`auto` / `always` / `never`) |

## Configuration (`~/.config/selene/config.toml`)

Can be edited manually or saved directly from the Command Palette (`Ctrl+Shift+P` → `Save Current Settings as Default`):

```toml
vanilla = false
prompt-theme = "darkblood"    # darkblood | minimal | powerline | robbyrussell | vanilla
# Vanilla Arch edition only:
# color-theme = "selene-nocturne"  # catppuccin-mocha | tokyo-night | dracula | gruvbox-dark | nord | rose-pine | vanilla
# font-family = "VictorMono Nerd Font"
font-size = 14
padding-x = 14
padding-y = 12
scrollback = 25000
tab-bar = "auto"              # auto | always | never
status-bar = true
cursor-style = "block"        # block | bar | underline
cursor-blink = true
copy-on-select = false
unfocused-dim = true
autosuggestions = true
fuzzy-search = true
opacity = 1.0
blur = true                   # true = frosted blur | false = clear unblurred glass
```

## Build from Source

### Prerequisites

- **Blood `0.0.30`** (`blood toolchain install 0.0.30`)
- **`wgpu-native` v29** (`libwgpu_native.so` + `webgpu/webgpu.h` in `/usr/local`)
- Linux Wayland + Vulkan (`wayland`, `libxkbcommon`, `libxcb`, `harfbuzz`, `fontconfig`, `freetype2`, `vulkan-icd-loader`)
- Optional: Nerd Fonts (`ttf-jetbrains-mono-nerd`, `ttf-victor-mono-nerd`, `ttf-firacode-nerd`, `ttf-cascadia-code-nerd`, `ttf-hack-nerd`, `ttf-iosevka-nerd`)

### Build & Test

```sh
bin/build               # Compiles Omarchy release binary -> build/selene
bin/build --arch        # Compiles Vanilla Arch release binary -> build/selene-arch
bin/build --all         # Compiles both Omarchy and Vanilla Arch binaries
bin/test                # Runs blood check, blood test, bin/build --all, and --version checks
./build/selene          # Launch Selene (Omarchy edition)
./build/selene-arch     # Launch Selene (Vanilla Arch edition)
./build/selene --vanilla
```

## License

MIT — see [LICENSE](LICENSE).
