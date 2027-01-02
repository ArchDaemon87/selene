<p align="center">
  <img src="assets/selene-mascot.jpg" alt="Selene Mascot" width="280" />
</p>

<h1 align="center">Selene</h1>

<p align="center">
  <strong>A fast, GPU-accelerated Wayland/Vulkan terminal emulator written in <a href="https://blood-lang.org/">Blood</a> — built natively for <a href="https://omarchy.org/">Omarchy</a> and Arch Linux.</strong>
</p>

<p align="center">
  <a href="https://github.com/ArchDaemon87/selene/releases"><img src="https://img.shields.io/badge/release-v0.1.5--beta-db5472?style=for-the-badge" alt="Release v0.1.5-beta" /></a>
  <img src="https://img.shields.io/badge/language-Blood%200.0.30-9f1239?style=for-the-badge" alt="Written in Blood 0.0.30" />
  <img src="https://img.shields.io/badge/renderer-Wayland%20%2B%20Vulkan-65f5d4?style=for-the-badge&logo=vulkan&logoColor=white" alt="Wayland + Vulkan" />
  <img src="https://img.shields.io/badge/platform-Omarchy%20%7C%20Arch%20Linux-1793d1?style=for-the-badge&logo=archlinux&logoColor=white" alt="Omarchy and Arch Linux" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-4ade80?style=for-the-badge" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#features">Features</a> ·
  <a href="#two-tailored-editions">Omarchy vs. Arch</a> ·
  <a href="#installation">Install</a> ·
  <a href="#keyboard-shortcuts">Shortcuts</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#build-from-source">Build</a>
</p>

> [!NOTE]
> **Beta (`v0.1.5-beta`):** Selene is built on the experimental **Blood `0.0.30`** toolchain and **`wgpu-native` v29**. Pre-built Arch Linux Pacman packages (`.pkg.tar.zst`) bundle the WebGPU runtime cleanly so you can install and run Selene with zero manual compiler setup.

---

## Screenshots

<p align="center">
  <img src="assets/screenshot-terminal.jpg" alt="Selene terminal with frosted Hyprland transparency, native Darkblood prompt, and Vulkan GPU status bar" width="100%" />
  <br />
  <em>Live frosted glass transparency, native Blood <code>darkblood</code> prompt with zero-fork Git branch detection, and optional Vulkan GPU status bar.</em>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshot-palette-actions.jpg" alt="Selene Command Palette — Actions tab" />
      <br />
      <strong>Command Palette — Actions (<code>Ctrl+Shift+P</code>)</strong>
      <br />
      <sub>Opens directly to Actions for splits, tabs, history, fuzzy search, and zoom (<code>Enter</code> to run).</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshot-palette-customization.jpg" alt="Selene Command Palette — Customization tab" />
      <br />
      <strong>Command Palette — Customization (<code>Tab</code>)</strong>
      <br />
      <sub>Toggle prompts, autosuggestions, fuzzy search, blur, opacity, and Vanilla Mode live in-place with <code>Space</code>.</sub>
    </td>
  </tr>
</table>

---

## Features

Every productivity feature in Selene is compiled directly into the native Blood binary — **no external prompt frameworks, no Zsh plugin bloat, and one-click Vanilla Mode** whenever you want a completely raw terminal.

### GPU Rendering & Performance
- **Native Vulkan / WebGPU Engine:** Built on Blood `0.0.30`'s `pkg/ui` + `wgpu-native` v29 with low-latency frame pacing (zero pre-echo swapchain stalls on keystrokes).
- **High-Throughput PTY Draining:** 256 KiB read buffer with 4 ms time-budgeted draining (up to 16 MiB/frame burst) and deferred snapshots for hidden background tabs.
- **Instant First Frame:** Bulk history indexing is deferred past Frame 1 and backed by an `O(N)` loader with a 128-bucket first-byte lookup index.
- **Modern Wayland Native:** Native fractional scaling (`wp_fractional_scale_v1` + `wp_viewporter`), BGRA8 GPU color emoji atlas, smooth eased mouse-wheel scrolling, Kitty graphics protocol, OSC 7 / 52 / 133 support, and 96-DPI Omarchy typography scaling.

### Native Blood Prompt Engine (`selene prompt`)
- **5 Built-In Prompt Styles:** `darkblood`, `minimal`, `powerline`, `robbyrussell`, and `vanilla` — rendered natively from compiled Blood via `selene prompt`.
- **Zero-Fork Git Branch Detection:** Reads `.git/HEAD` (including linked worktrees) directly in pure Blood without spawning `git`.
- **Live Theme Sync & Semantic Marks:** Uses ANSI 16-color escapes (automatically tracking Omarchy dark/light themes) wrapped cleanly in `OSC 7` CWD and `OSC 133;A/B` prompt boundaries.
- **Starship-Friendly:** Selecting **`Prompt: Vanilla`** (or `--vanilla`) leaves Omarchy's Starship or your `.bashrc` / `.zshrc` prompt completely untouched.

### Built-In Search, Autosuggestions & Clipboard
- **Keystroke-Tracked Inline Autosuggestions:** Pure-Blood ghost completions verified against echoed terminal cells — works with any shell or prompt (Bash, Zsh, Fish, Starship), supports full accept (`Right` / `End` / `Ctrl+F`) and word-by-word accept (`Alt+Right` / `Ctrl+Right`), and auto-suppresses in `nvim`/`btop`, running commands, and hidden password prompts (`sudo`, `ssh`, `gpg`).
- **Toggleable Fuzzy Scrollback Search (`Ctrl+Shift+F`):** Pure-Blood fuzzy finder across your active pane's scrollback and viewport (`Enter` jumps and highlights the line; `Tab` copies it to clipboard). Toggle it OFF in Customization (or `--no-fuzzy-search`) to fall back to standard exact literal Find.
- **Fuzzy Command History Picker (`Ctrl+R`):** Score-ranked overlay seeded from `~/.bash_history`, `~/.zsh_history`, and `~/.local/share/selene/history` (`Enter` runs; `Tab` inserts without executing).
- **Reliable Copy-on-Select & Wayland Clipboard Sync:** Toggleable Copy-on-Select and `Ctrl+Shift+C` sync cleanly via Wayland `wl-copy` with toast confirmation and clipboard persistence after closing Selene.

### Window Chrome, Splits & Compositor Glass
- **Tabbed Command Palette (`Ctrl+Shift+P`):** Opens directly to **Actions** (`Enter` runs) with `Tab` switching to **Customization** (`Space` toggles settings in-place with live badge updates) and **Save Current Settings as Default** (`~/.config/selene/config.toml`).
- **Live Hyprland Transparency & Blur Toggle:** Cycle opacity (`100%` / `92%` / `85%` / `75%`) and switch live between frosted blurred glass (**`BLUR`**) and crisp unblurred transparency (**`CLEAR`**) on both Hyprland 0.57+ Lua and classic Arch Hyprland.
- **Split Panes & Auto-Hiding Tabs:** Binary horizontal/vertical splits (`Ctrl+Shift+D` / `E`), pane zoom (`Ctrl+Shift+Z`), `Alt+Arrows` focus navigation, subtle unfocused pane dimming, and an auto-hiding tab bar (`auto` / `always` / `never`).
- **Optional Native GPU Status Bar:** Compact Vulkan-rendered bottom bar displaying CWD, zero-fork Git branch pill, split count, active mode, and palette hint.
- **One-Click Vanilla Mode (`--vanilla`):** Instantly strips custom prompts, themes, status bar, autosuggestions, fuzzy search, opacity, and dimming.

---

## Two Tailored Editions

Both editions are compiled from the exact same codebase with full feature parity — differing only in how themes and fonts are managed:

<table>
  <thead>
    <tr>
      <th align="center" width="12%">Icon</th>
      <th align="left" width="22%">Edition</th>
      <th align="left" width="24%">Package / Binary</th>
      <th align="left" width="42%">Designed For</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="share/selene.png" alt="Selene Omarchy Icon" width="56" /></td>
      <td><strong>Omarchy Edition</strong></td>
      <td><code>selene</code><br /><code>build/selene</code></td>
      <td><strong>Omarchy Linux.</strong> Automatically tracks Omarchy's live <code>colors.toml</code>, <code>omarchy-font-current</code>, and <code>shell.toml</code> base font size with zero redundant theme/font menus. Includes <code>Reload Omarchy</code> (<code>Ctrl+Shift+R</code>).</td>
    </tr>
    <tr>
      <td align="center"><img src="share/selene-arch.png" alt="Selene Arch Icon" width="56" /></td>
      <td><strong>Vanilla Arch Edition</strong></td>
      <td><code>selene-arch</code><br /><code>build/selene-arch</code></td>
      <td><strong>Standalone Arch Linux.</strong> Ships <strong>8 built-in color palettes</strong> (<code>selene-nocturne</code>, <code>catppuccin-mocha</code>, <code>tokyo-night</code>, <code>dracula</code>, <code>gruvbox-dark</code>, <code>nord</code>, <code>rose-pine</code>, <code>vanilla</code>) and <strong>6 Nerd Font choices</strong> right inside Customization.</td>
    </tr>
  </tbody>
</table>

---

## Installation

Pre-built Arch Linux Pacman packages (`.pkg.tar.zst`) for both editions are automatically built, verified, and published on **[GitHub Releases](https://github.com/ArchDaemon87/selene/releases)** — no Blood compiler or manual `wgpu-native` setup required.

### Omarchy Edition (Recommended on Omarchy)

```sh
curl -fLO https://github.com/ArchDaemon87/selene/releases/download/v0.1.5-beta/selene-0.1.5beta-1-x86_64.pkg.tar.zst
sudo pacman -U ./selene-0.1.5beta-1-x86_64.pkg.tar.zst
```

### Vanilla Arch Edition (Standalone Arch Linux)

```sh
curl -fLO https://github.com/ArchDaemon87/selene/releases/download/v0.1.5-beta/selene-arch-0.1.5beta-1-x86_64.pkg.tar.zst
sudo pacman -U ./selene-arch-0.1.5beta-1-x86_64.pkg.tar.zst
```

**What the package installs:**
- `/usr/bin/selene` linked privately to bundled `/usr/lib/selene/libwgpu_native.so` (`$ORIGIN/../lib/selene`, zero `LD_LIBRARY_PATH` leakage into child shells)
- `/usr/share/applications/selene.desktop` (`StartupWMClass=selene`, `X-Omarchy-Dock-Click=new`)
- `/usr/share/icons/hicolor/512x512/apps/selene-terminal.png` (collision-free 512×512 transparent PNG icon for your edition)
- Core runtime dependencies (`wayland`, `libxkbcommon`, `libxcb`, `harfbuzz`, `fontconfig`, `freetype2`, `vulkan-icd-loader`, `hicolor-icon-theme`)

> [!TIP]
> If you previously installed a local test build into `~/.local/bin/selene`, remove it before installing the Pacman package so `/usr/bin/selene` isn't shadowed. For Wayland Copy-on-Select on vanilla Arch, install `wl-clipboard` (pre-installed on Omarchy).

---

## Keyboard Shortcuts

### Overlays, Search & Autosuggestions

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Shift+P` | **Command Palette** (`Actions` default → `Enter` run; `Tab` → `Customization` → `Space` toggle) |
| `Ctrl+Shift+F` | **Fuzzy Scrollback Search** (`Enter` jump & highlight / `Tab` copy; exact Find when toggled OFF) |
| `Ctrl+R` | **Fuzzy Command History Picker** (`Enter` run / `Tab` insert) |
| `Right` / `End` / `Ctrl+F` | Accept full inline autosuggestion |
| `Alt+Right` / `Ctrl+Right` | Accept next word or path segment of autosuggestion |
| `Esc` | Dismiss active autosuggestion or close overlay |

### Panes, Tabs & Navigation

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Shift+D` / `Ctrl+Shift+E` | Split active pane right / down |
| `Ctrl+Shift+X` | Close active split pane |
| `Ctrl+Shift+Z` | Toggle split pane zoom |
| `Alt+Arrows` | Move focus between split panes |
| `Ctrl+Shift+T` / `Ctrl+Shift+W` | New tab (inherits CWD) / Close tab |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous tab |
| `Alt+1`..`Alt+9` | Jump directly to tab 1..9 |
| `Ctrl+Shift+Up` / `Down` | Jump to previous / next prompt (OSC 133) |

### Editing, Zoom & Appearance

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy / Paste |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Zoom font in / out / reset |
| `Ctrl+Shift+B` | Cycle tab bar visibility (`auto` / `always` / `never`) |
| `Ctrl+Shift+R` | Force reload Omarchy theme & font *(Omarchy Edition)* |

---

## Configuration

Edit `~/.config/selene/config.toml` directly or press **`Space`** on **Save Current Settings as Default** inside **Customization**:

```toml
vanilla = false
prompt-theme = "darkblood"        # darkblood | minimal | powerline | robbyrussell | vanilla
font-size = 14
padding-x = 14
padding-y = 12
scrollback = 25000
tab-bar = "auto"                  # auto | always | never
status-bar = true
cursor-style = "block"            # block | bar | underline
cursor-blink = true
copy-on-select = false
unfocused-dim = true
autosuggestions = true
fuzzy-search = true
opacity = 1.0                     # 0.25..1.0 (live Hyprland opacity)
blur = true                       # true = frosted blur | false = clear unblurred glass

# Vanilla Arch Edition only:
# color-theme = "selene-nocturne" # catppuccin-mocha | tokyo-night | dracula | gruvbox-dark | nord | rose-pine | vanilla
# font-family = "VictorMono Nerd Font"
```

### CLI Options

```sh
selene --vanilla                  # Raw terminal (no prompt override, status bar, or suggestions)
selene --prompt powerline         # Override native prompt style
selene --opacity 0.85 --no-blur   # Clear unblurred transparent glass
selene --no-fuzzy-search          # Use standard exact Find on Ctrl+Shift+F
selene --demo                     # Static ANSI & theme showcase without spawning a shell
selene prompt --shell bash --status 0  # Fast native Blood prompt subcommand
```

---

## Build from Source

### Prerequisites
- **Blood `0.0.30`** (`blood toolchain install 0.0.30`)
- **`wgpu-native` v29** (`libwgpu_native.so`, `webgpu/webgpu.h`, and `webgpu/wgpu.h` in `/usr/local`)
- Wayland & font stack: `wayland`, `libxkbcommon`, `libxcb`, `harfbuzz`, `fontconfig`, `freetype2`, `vulkan-icd-loader`
- Optional: `wl-clipboard` (Wayland clipboard sync), `noto-fonts-emoji`, and Nerd Fonts (`ttf-victor-mono-nerd`, `ttf-jetbrains-mono-nerd`, `ttf-firacode-nerd`, `ttf-cascadia-code-nerd`, `ttf-hack-nerd`, `ttf-iosevka-nerd`)

### Commands

```sh
bin/build               # Build Omarchy Edition      -> build/selene
bin/build --arch        # Build Vanilla Arch Edition -> build/selene-arch
bin/build --all         # Build both editions
bin/test                # Run blood check, blood test, bin/build --all, and --version checks
```

### Project Layout

```text
selene/
├── main.blood              # Event loop, PTY I/O, Hyprland glass/blur, clipboard, Omarchy entry
├── src/
│   ├── arch_main.blood     # Vanilla Arch edition entry point (`selene.arch.main`)
│   ├── config.blood        # Editions, TOML config, CLI parsing, XDG & compositor helpers
│   ├── theme.blood         # Omarchy colors.toml parser + 8 built-in palettes + WCAG contrast
│   ├── prompt.blood        # Native compiled Blood prompt engine (`selene prompt`) & shell bridge
│   ├── suggest.blood       # Keystroke-tracked autosuggestions, 128-bucket history, zero-fork Git
│   ├── palette.blood       # Command Palette, Fuzzy Scrollback Search, Fuzzy History Picker
│   ├── splits.blood        # Binary split-pane layout tree & spatial focus navigation
│   ├── tabs.blood          # Multi-tab/pane state, shortcut matching, viewport jump helpers
│   ├── chrome.blood        # Declarative Vulkan UI renderer for chrome, overlays & ghost text
│   └── selene_tests.blood  # Unit, parity, property (`verify`), and headless render tests
├── share/                  # Desktop entry + Omarchy & Arch 512x512 transparent PNG icons
└── .github/workflows/      # Arch Linux CI & automated dual-edition Pacman releases
```

---

## License

MIT — see [LICENSE](LICENSE).
