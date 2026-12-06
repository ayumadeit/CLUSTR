<p align="center">
  <img src="assets/logo.png" alt="CLUSTR Logo" width="280" />
</p>

<h1 align="center">CLUSTR</h1>

<p align="center">
  <strong>Your files. In their place.</strong>
</p>

<p align="center">
  <a href="https://goclustr.vercel.app/"><img src="https://img.shields.io/badge/WEBSITE-GOCLUSTR.VERCEL.APP-F97316?style=for-the-badge&logo=vercel&logoColor=white" alt="Website" /></a>
  <a href="https://goclustr.vercel.app/"><img src="https://img.shields.io/badge/DEPLOYED%20ON-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Deployed on Vercel" /></a>
  <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/BUILT%20WITH-RUST-DEA584?style=for-the-badge&logo=rust&logoColor=black" alt="Built with Rust" /></a>
  <a href="https://github.com/ayumadeit/CLUSTR/releases/tag/v0.1.0"><img src="https://img.shields.io/github/v/release/ayumadeit/CLUSTR?style=for-the-badge&color=F97316" alt="Release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-1E293B?style=for-the-badge" alt="MIT License" /></a>
</p>

CLUSTR is a lightweight, fast, intelligent file organization tool written in Rust. It works as **both a fast CLI and a modern Desktop App** (React + TypeScript + Tauri v2-ready), helping you clean up messy directories by automatically scanning, categorizing, and organizing files into structured folders—safely and reversibly.

## Features

- **Intelligent File Scanning**: Scans directories, detects file types, calculates total file count and size, and reports extensionless or unknown files.
- **Automatic Categorization**: Organizes files into `Images`, `Videos`, `Audio`, `Documents`, `Archives`, `Code`, and `Others`.
- **Safe File Organization**: Never overwrites existing files, generates unique filenames for duplicates, skips hidden files and symlinks by default, and never deletes original files.
- **Dry-Run Mode**: Preview every planned move before touching disk.
- **Recursive Mode**: Organize nested directories while avoiding re-scanning CLUSTR-created category folders.
- **Undo & History**: Tracks every move in `~/.clustr/history.json` and safely reverses the latest operation.

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (stable toolchain, 1.75+ recommended)

## Installation

### Pre-built Binaries

Download the latest release for **Windows**, **Linux**, or **macOS** from [GitHub Releases](https://github.com/ayumadeit/CLUSTR/releases/tag/v0.1.0).

### Build from Source

```bash
git clone https://github.com/ayumadeit/CLUSTR.git
cd CLUSTR
cargo install --path .
```

## Usage Examples

```bash
# Scan a directory without modifying anything
clustr scan ~/Downloads

# Preview organization changes
clustr organize ~/Downloads --dry-run

# Organize a directory
clustr organize ~/Downloads

# Organize recursively
clustr organize ~/Downloads --recursive

# Undo the latest organization
clustr undo

# View transaction history
clustr history

# View configuration
clustr config
```

## Command Reference

| Command | Description |
| --- | --- |
| `clustr --help` | Show CLI help |
| `clustr --version` | Show CLUSTR version |
| `clustr scan <DIR> [-r/--recursive]` | Scan directory and print statistics |
| `clustr organize <DIR> [--dry-run] [-r/--recursive]` | Organize files into category folders |
| `clustr undo` | Reverse the latest organization operation |
| `clustr history` | List recorded organization operations |
| `clustr config` | Display current CLUSTR configuration |

## Screenshots

### Desktop App UI

![CLUSTR Desktop Overview](assets/screenshots/desktop-overview.png)

![CLUSTR Desktop Organizer](assets/screenshots/desktop-organizer.png)

![CLUSTR Desktop Categories](assets/screenshots/desktop-categories.png)

![CLUSTR Desktop Activity History](assets/screenshots/desktop-history.png)

![CLUSTR Desktop Settings](assets/screenshots/desktop-settings.png)

### CLI

![CLUSTR Organize](assets/screenshots/ss-organize.jpg)

![CLUSTR Dry Run](assets/screenshots/ss-dry-run.jpg)

![CLUSTR Complete](assets/screenshots/ss-complete.jpg)

## Architecture Overview

```text
src/
  main.rs         # CLI entrypoint and command dispatch
  lib.rs          # Library exports for integration tests
  cli.rs          # Clap argument & subcommand definitions
  categorizer.rs  # Extension-to-category mapping
  scanner.rs      # Directory traversal & metadata collection
  organizer.rs    # Safe file movement, duplicate handling, dry-run
  history.rs      # Transaction history persistence (~/.clustr/history.json)
  undo.rs         # Safe rollback of the latest operation
  config.rs       # User configuration (~/.clustr/config.json)
  display.rs      # Branding, progress bars, and formatted summaries
  error.rs        # Domain-specific error types
frontend/         # React + TypeScript + Tailwind Desktop UI (Tauri v2-ready)
website/          # Public landing page (hosted on Vercel)
```

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Run `cargo test` to verify all unit and integration tests pass.
4. Open a pull request.

## Support & Author

If you find **CLUSTR** useful, please consider starring the repository on GitHub:
[Star ayumadeit/CLUSTR on GitHub](https://github.com/ayumadeit/CLUSTR)

**Creator**: Ayush Anand — [Connect on LinkedIn](https://www.linkedin.com/in/ayush-linked/)

## License

MIT © ayumadeit
