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

| Repository | Description |
|---|---|
| [**NovaTerm**](https://github.com/nvterm/NovaTerm) | Main application &mdash; Kotlin + Compose + Rust |
| [**novaterm-packages**](https://github.com/nvterm/novaterm-packages) | Package build system (fork of termux-packages) |
| [**.github**](https://github.com/nvterm/.github) | Organization profile and shared templates |

### Key Features

- **Rust core**: VT parser (alacritty_terminal), safe PTY, JNI bridge &mdash; 177+ tests
- **GPU rendering**: wgpu + Vulkan compute shaders, 120 FPS target
- **AI-native**: MCP server, on-device LLM, command prediction, entity detection
- **7 color schemes**: Gruvbox, Catppuccin, Solarized, Monokai, Nord, Dracula + hot-reload
- **Touch-first**: Optimized for 6"+ displays, extra keys bar, swipe tabs
- **Session persistence**: SQLite + CAS dedup + boot restore
- **Modern Android**: minSdk 30, arm64-v8a, Vulkan 1.1+, Material 3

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
