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

> **Beta (`v0.1.1-beta`):** Selene is an early beta built on the experimental Blood `0.0.30` toolchain and `wgpu-native` v29. Expect rough edges and breaking changes as both Selene and Blood evolve.

Every theme, font choice, prompt style, and productivity feature is built directly into Selene in pure Blood (zero shell plugins or external tools required) and can be toggled live via the **Command Palette (`Ctrl+Shift+P`)** — including a one-click **Vanilla Mode** and **Save Current Settings as Default**.

## Highlights

- **Tabbed Command Palette (`Ctrl+Shift+P`, `Tab` switches tabs):** Split cleanly into **Customization** (themes, fonts, prompt styles, cursor, opacity, autosuggestions, Vanilla Mode, Save as Default) and **Actions** (splits, zoom, tabs, search, history, Omarchy reload) with fuzzy search.
- **One-Click Vanilla Mode (`--vanilla` or `Ctrl+Shift+P` → `Toggle Vanilla Mode`):** Instantly strips custom palettes, prompt wrappers, autosuggestions, and unfocused dimming for a completely raw terminal.
- **Built-in Color Palettes:** `omarchy` *(default, live hot-reload from `~/.local/state/omarchy/current/theme/colors.toml`)*, `selene-nocturne`, `catppuccin-mocha`, `tokyo-night`, `dracula`, `gruvbox-dark`, `nord`, `rose-pine`, and `vanilla`.
- **5 Built-in Prompt Styles (Bash & Zsh, zero plugins required):** `darkblood` *(default)*, `minimal` *(with slow-command timer)*, `powerline`, `robbyrussell`, and `vanilla` — all rendered strictly via ANSI 16-color codes so they adapt live to Omarchy dark & light themes.
- **Native Inline Autosuggestions:** Fish/`zsh-autosuggestions`-style ghost text built directly into Selene in pure Blood; works in Bash, Zsh, or any shell, seeds from `~/.bash_history`, `~/.zsh_history`, and `~/.local/share/selene/history`, and auto-suppresses in `nvim`/`btop`, password prompts, and while commands run.
- **Fuzzy History Picker (`Ctrl+R`):** Built-in Atuin/`fzf`-style history overlay (`Enter` to run, `Tab` to insert without running).
- **Split Panes & Auto-Hiding Tabs:** Horizontal/vertical binary splits per tab (`Ctrl+Shift+D` / `E`), `Alt+Arrows` focus navigation, `Ctrl+Shift+Z` pane zoom, subtle unfocused pane dimming, and an auto-hiding Omarchy tab bar.
- **Live-Switchable Fonts, Color Emoji & Native Wayland Fractional Scaling:** Switch live between your **Omarchy System Font** (`omarchy`, resolved via `omarchy-font-current`) and 6 popular Nerd Fonts (`VictorMono Nerd Font`, `JetBrainsMono Nerd Font`, `FiraCode Nerd Font`, `CaskaydiaCove Nerd Font`, `Hack Nerd Font`, `IosevkaTerm Nerd Font`), with native color emoji rendering (BGRA8 GPU glyph atlas), Wayland fractional scaling (`wp_fractional_scale_v1`), smooth eased mouse-wheel scrolling, and 1-to-1 scaling with Omarchy's `~/.config/omarchy/shell.toml` `[font] base-size`.

## Install on Arch Linux / Omarchy (Recommended)

Pre-built Arch Linux Pacman packages (`.pkg.tar.zst`) are automatically built and tested on Arch Linux for every release on the **[GitHub Releases](https://github.com/ArchDaemon87/selene/releases)** page — no Blood compiler or manual `wgpu-native` setup required:

```sh
curl -fLO https://github.com/ArchDaemon87/selene/releases/download/v0.1.1-beta/selene-0.1.1beta-1-x86_64.pkg.tar.zst
sudo pacman -U ./selene-0.1.1beta-1-x86_64.pkg.tar.zst
```

Installing the package automatically sets up:
- **Native binary & bundled WebGPU runtime:** `/usr/bin/selene` linked privately to `/usr/lib/selene/libwgpu_native.so` (zero `LD_LIBRARY_PATH` leakage into child shells)
- **Omarchy desktop integration:** App launcher entry (`/usr/share/applications/selene.desktop` with `X-Omarchy-Dock-Click=new`), SVG icon (`/usr/share/icons/hicolor/scalable/apps/selene.svg`), and MIT license
- **Core Wayland/Vulkan dependencies:** `wayland`, `libxkbcommon`, `libxcb`, `harfbuzz`, `fontconfig`, `freetype2`, `vulkan-icd-loader`, and `hicolor-icon-theme`

*(If you previously installed Selene manually into `~/.local/bin/selene` or `~/.local/share/applications/selene.desktop`, remove those local copies so the system package is not shadowed.)*

## Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Shift+P` | **Command Palette** (`Tab` switches `Customization` / `Actions`) |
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
| `Ctrl+Shift+F` | Find in scrollback |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Zoom font in / out / reset |
| `Ctrl+Shift+R` | Force reload Omarchy theme & font |
| `Ctrl+Shift+B` | Cycle tab bar mode (`auto` / `always` / `never`) |

## Configuration (`~/.config/selene/config.toml`)

Can be edited manually or saved directly from the Command Palette (`Ctrl+Shift+P` → `Save Current Settings as Default`):

```toml
vanilla = false
color-theme = "omarchy"       # omarchy | selene-nocturne | catppuccin-mocha | tokyo-night | dracula | gruvbox-dark | nord | rose-pine | vanilla
prompt-theme = "darkblood"    # darkblood | minimal | powerline | robbyrussell | vanilla
font-family = "VictorMono Nerd Font"  # or "omarchy", "JetBrainsMono Nerd Font", "FiraCode Nerd Font", "CaskaydiaCove Nerd Font", "Hack Nerd Font", "IosevkaTerm Nerd Font"
font-size = 14
padding-x = 14
padding-y = 12
scrollback = 25000
tab-bar = "auto"              # auto | always | never
cursor-style = "block"        # block | bar | underline
cursor-blink = true
copy-on-select = false
unfocused-dim = true
shell-integration = true
autosuggestions = true
opacity = 1.0
```

## Build from Source

### Prerequisites

- **Blood `0.0.30`** (`blood toolchain install 0.0.30`)
- **`wgpu-native` v29** (`libwgpu_native.so` + `webgpu/webgpu.h` in `/usr/local`)
- Linux Wayland + Vulkan (`wayland`, `libxkbcommon`, `libxcb`, `harfbuzz`, `fontconfig`, `freetype2`, `vulkan-icd-loader`)
- Optional: Nerd Fonts (`ttf-jetbrains-mono-nerd`, `ttf-victor-mono-nerd`, `ttf-firacode-nerd`, `ttf-cascadia-code-nerd`, `ttf-hack-nerd`, `ttf-iosevka-nerd`)

### Build & Test

```sh
bin/build               # Compiles native release binary -> build/selene
bin/test                # Runs blood check, blood test, bin/build, and --version check
./build/selene          # Launch Selene
./build/selene --vanilla
```

## License

MIT — see [LICENSE](LICENSE).
