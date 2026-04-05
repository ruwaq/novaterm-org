# Contributing to NovaTerm

Thanks for your interest in contributing to NovaTerm!

## Getting Started

1. Fork the repository
2. Clone your fork
3. Create a feature branch: `git checkout -b feat/my-feature`
4. Make your changes
5. Run tests: `./gradlew test`
6. Commit with semantic messages: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`
7. Push and open a PR

## Development Setup

### Requirements

- Android SDK (API 36)
- JDK 17+
- Rust 1.94+ (for rust-core)
- NDK 27.2 (for JNI)

### Building

```bash
# Debug build
./gradlew assembleDebug

# Run tests
./gradlew test

# Rust tests
cd rust-core && cargo test --all
```

## Architecture

NovaTerm follows the **Strangler Fig** pattern: the legacy Java terminal core (from Termux, Apache 2.0) is progressively replaced by Rust.

- **app/** — Kotlin + Compose UI
- **core/** — Session management, bootstrap, terminal emulator (Java)
- **rust-core/** — Rust workspace: VT parser, PTY, JNI bridge, GPU renderer
- **feature/** — Feature modules (terminal UI, settings)

## What We're Looking For

- Bug fixes with tests
- Performance improvements (especially rendering)
- Accessibility improvements
- Documentation improvements
- New color schemes

## Code Style

- **Kotlin**: Follow Android/Kotlin conventions, ktlint
- **Rust**: `cargo fmt` + `cargo clippy`
- **Java**: Existing Termux style (legacy code)
- **Commits**: Semantic commit messages

## Reporting Issues

Use [GitHub Issues](https://github.com/nvterm/NovaTerm/issues) with the provided templates.

**Security issues**: See [SECURITY.md](https://github.com/nvterm/NovaTerm/blob/main/SECURITY.md) — do NOT open public issues.

## License

By contributing, you agree that your contributions will be licensed under the Apache License 2.0.
