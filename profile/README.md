<p align="center">
  <img src="https://raw.githubusercontent.com/nvterm/NovaTerm/main/.github/icon.png" width="128" alt="NovaTerm">
</p>

<h1 align="center">NovaTerm</h1>

<p align="center">
  <strong>Next-generation Android terminal emulator</strong><br>
  Rust-powered &bull; GPU-accelerated &bull; AI-native
</p>

<p align="center">
  <a href="https://github.com/nvterm/NovaTerm"><img src="https://img.shields.io/github/stars/nvterm/NovaTerm?style=flat-square&color=d79921" alt="Stars"></a>
  <a href="https://github.com/nvterm/NovaTerm/releases"><img src="https://img.shields.io/github/v/release/nvterm/NovaTerm?style=flat-square&color=98971a&include_prereleases" alt="Release"></a>
  <a href="https://github.com/nvterm/NovaTerm/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-458588?style=flat-square" alt="License"></a>
</p>

---

The first terminal emulator built from the ground up for modern Android flagships. NovaTerm combines a Kotlin + Jetpack Compose UI with a Rust core (VT parser, PTY, GPU renderer) and on-device AI.

### Repositories

| Repository | Description | Status |
|---|---|---|
| [**NovaTerm**](https://github.com/nvterm/NovaTerm) | Main application &mdash; Kotlin + Compose + Rust | Active |
| [**novaterm-packages**](https://github.com/nvterm/novaterm-packages) | Package build system (fork of termux-packages) | Active |
| [**novaterm-api**](https://github.com/nvterm/novaterm-api) | Android device API bindings (camera, sensors, TTS) | Planned |
| [**proot-distro**](https://github.com/nvterm/proot-distro) | Linux distribution installer (Debian, Ubuntu, Alpine) | Planned |
| [**command-not-found**](https://github.com/nvterm/command-not-found) | Smart package suggestions for unknown commands | Planned |

### Why NovaTerm?

Termux pioneered terminal emulation on Android. NovaTerm builds on that foundation with:

- **Rust core** &mdash; VT parser (alacritty_terminal), safe PTY, JNI bridge, 177+ tests
- **GPU rendering** &mdash; wgpu + Vulkan compute shaders (software fallback included)
- **AI-native** &mdash; MCP server, on-device LLM, command prediction, entity detection
- **All-in-one** &mdash; No separate APKs for styling, boot, widget, or float
- **7 color schemes** &mdash; Gruvbox, Catppuccin, Solarized, Monokai, Nord, Dracula + hot-reload
- **Touch-first** &mdash; Adaptive UI for all screen sizes (5"–8"+), extra keys, swipe tabs
- **Session persistence** &mdash; SQLite + CAS dedup + boot restore
- **All Android 11+** &mdash; Runs on any arm64 phone, budget to flagship, Material 3

### Tech Stack

```
UI          Kotlin + Jetpack Compose + Material 3
VT Parser   Rust (alacritty_terminal 0.25.1)
PTY         Rust (rustix + libc)
Renderer    wgpu 29.0 + Vulkan compute shaders
AI          MCP server + on-device LLM (Gemma/Qwen)
Packages    Termux-compatible APT ecosystem
```

### License

Apache License 2.0
