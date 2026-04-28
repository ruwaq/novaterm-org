<p align="center">
  <img src="https://raw.githubusercontent.com/nvterm/NovaTerm/main/.github/banner.svg" alt="NovaTerm" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/nvterm/NovaTerm/releases/latest/download/NovaTerm-v0.3.1-alpha.apk">
    <img src="https://img.shields.io/badge/⬇%20Download%20APK-v0.3.1--alpha-d79921?style=for-the-badge" alt="Download APK"/>
  </a>
  &nbsp;
  <a href="https://github.com/nvterm/NovaTerm">
    <img src="https://img.shields.io/github/stars/nvterm/NovaTerm?style=for-the-badge&color=98971a" alt="Stars"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/nvterm/NovaTerm"><img src="https://img.shields.io/github/v/release/nvterm/NovaTerm?style=flat-square&color=98971a&include_prereleases" alt="Release"></a>
  <a href="https://github.com/nvterm/NovaTerm/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-458588?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/Android-11%2B-689d6a?style=flat-square" alt="Android 11+"/>
  <img src="https://img.shields.io/badge/Rust%20%2B%20Kotlin-d65d0e?style=flat-square" alt="Rust + Kotlin"/>
</p>

---

The first Android terminal emulator with a Rust core, Vulkan GPU renderer, and built-in AI. Runs on **any Android 11+ phone** — budget to flagship.

### ⚡ Install

1. **[Download NovaTerm-v0.3.1-alpha.apk](https://github.com/nvterm/NovaTerm/releases/latest/download/NovaTerm-v0.3.1-alpha.apk)**
2. Enable *Install unknown apps* → Install → Open

No setup, no bootstrap downloads — batteries included.

---

### Repositories

| Repository | Description | Status |
|---|---|---|
| [**NovaTerm**](https://github.com/nvterm/NovaTerm) | Main app — Kotlin + Compose + Rust | **Active** |
| [**novaterm-packages**](https://github.com/nvterm/novaterm-packages) | Package build system (fork of termux-packages) | Active |
| [**novaterm-api**](https://github.com/nvterm/novaterm-api) | Android device API bindings (camera, sensors, TTS) | Planned |
| [**proot-distro**](https://github.com/nvterm/proot-distro) | Linux distro installer (Debian, Ubuntu, Alpine) | Planned |
| [**command-not-found**](https://github.com/nvterm/command-not-found) | Smart `pkg install` suggestions | Planned |

### Why NovaTerm?

Termux pioneered Android terminals. NovaTerm goes further:

- **Rust core** — VT parser (alacritty_terminal), safe PTY, JNI bridge, 177+ tests
- **GPU rendering** — wgpu + Vulkan compute shaders (software fallback on all phones)
- **AI-native** — MCP server, API key management, one-tap Claude Code / Gemini CLI install
- **All-in-one** — No separate APKs for float, boot, widget, or styling
- **7 color schemes** — Gruvbox, Catppuccin, Solarized, Monokai, Nord, Dracula
- **Session persistence** — SQLite + CAS dedup + boot restore
- **All Android 11+** — Works on any arm64 phone, Material 3 UI

### Tech Stack

```
UI          Kotlin + Jetpack Compose + Material 3
VT Parser   Rust (alacritty_terminal 0.25.1 + vte 0.15 SIMD)
PTY         Rust (rustix + libc, replaces C)
Renderer    wgpu 29.0 + Vulkan compute shaders
AI          MCP server + on-device LLM (Gemma/Qwen via LiteRT)
Packages    Termux-compatible APT ecosystem
```

### License

Apache License 2.0 · Terminal core from [Termux](https://github.com/termux/termux-app) (Apache 2.0)
