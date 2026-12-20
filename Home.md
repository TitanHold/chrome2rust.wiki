# `chrome2rust` Project Wiki

> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** This project is under active pre-release development; APIs, CLI flags, schemas, and packaging may change without notice.

Welcome to the official documentation hub for **`chrome2rust` (`v0.2.2`)** — a **100% pure-Rust Chromium-family HTTP cache inspector, read-only `User Data` forensic workstation, dual desktop console (`WinSafe Win32` + `Iced 0.14`), CLI orchestrator, and Model Context Protocol (MCP) server**.

- **Repository:** <https://github.com/TitanHold/chrome2rust>
- **Ecosystem Hub:** <https://guap.ca/chrome2rust/> (part of the GUAP ecosystem)
- **Current Version:** `0.2.2` (`Rust 2024 Edition`, requires Rust `1.92+`)
- **License:** Apache-2.0

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release & Screenshots

- **Initial v1 Alpha Release (`2026.12.15-08aa`)**: [Chrome2Rust v1 Alpha (2026.12.15-08aa)](https://github.com/TitanHold/chrome2rust/releases/tag/2026.12.15-08aa) *(Windows `x86_64` static CRT + Linux `x86_64`; macOS not currently supported; Windows Sandbox verified `20/20`)*.

| Native Win32 (`chrome2rust-win32.exe`) | Cross-Platform Iced 0.14 (`chrome2rust-iced`) |
| :---: | :---: |
| ![chrome2rust Win32 GUI](https://raw.githubusercontent.com/TitanHold/chrome2rust/main/docs/screenshots/chrome2rust-win32.png) | ![chrome2rust Iced GUI](https://raw.githubusercontent.com/TitanHold/chrome2rust/main/docs/screenshots/chrome2rust-iced.png) |
<!-- GUAP-ALPHA-END -->

---

## Core Design Goals

1. **Read-Only Forensic Integrity:** Inspects Chrome `User Data`, profiles, SQLite databases (`History`, `Cookies`, `Login Data`, `Web Data`, `Favicons`), LevelDB/IndexedDB storage, SNSS `Sessions`, and HTTP caches without mutating live browser state (`sqlite_util` safe snapshot / read-only opens).
2. **Dual Pure-Rust Desktop Consoles:**
   - **`chrome2rust-win32`** (**WinSafe `0.0.29`**): Zero-GPU authentic Win32 Common Controls GUI for Windows Desktops, Windows Server RDP triage, and Hyper-V/VMware VMs.
   - **`chrome2rust-iced`** (**Iced `0.14`**): Retained-mode cross-platform GUI (`wgpu` + `tiny-skia` CPU fallback) shipping across Windows and Linux (`chrome2rust gui --iced`).
3. **Complete Cache & Artifact Coverage:** Parses both Chromium **Simple Cache** (`*_0` / `*_1` entries with `gzip`, `brotli`, `zstd`, `deflate` decompression and HTTP response/X.509 certificate pickle decoding) and **Blockfile Cache** (`index`, `data_0..3`, `f_xxxxxx`), plus magic-byte MIME mismatch detection.
4. **Tamper-Evident Chain of Custody:** Computes deterministic per-artifact SHA-256 hashes and a balanced Merkle root (`chrome2rust custody` / `chrome2rust_custody`).

---

## Workspace Binaries (v0.2.2)

| Binary | Role | Platforms |
| :--- | :--- | :--- |
| `chrome2rust` (`.exe`) | Unified CLI, cache/User Data forensic orchestrator, MCP subcommand, & GUI launcher | Windows, Linux |
| `chrome2rust-win32.exe` | Native zero-GPU Win32 Common Controls GUI via **WinSafe `0.0.29`** | Windows (default GUI) |
| `chrome2rust-iced` (`.exe`) | Cross-platform **Iced `0.14`** desktop GUI (`wgpu` + `tiny-skia` fallback) | Windows, Linux (`--iced`) |
| `chrome2rust-mcp` (`.exe`) | Standalone JSON-RPC 2.0 `stdio` Model Context Protocol (MCP) server (29 tools) | Windows, Linux |

---

## Quick Start

```bash
# Launch the default GUI (chrome2rust-win32 on Windows; chrome2rust-iced on Linux)
chrome2rust

# Launch the cross-platform Iced UI explicitly
chrome2rust gui --iced

# Discover local Chromium-family browsers, profiles, and cache directories
chrome2rust profiles

# List HTTP cache entries with SHA-256 hashes as a table or JSON
chrome2rust cache list --hashes --format table

# Extract decompressed payloads into website directories with detected extensions
chrome2rust cache extract -o ./extracted_cache --website-dirs --use-detected-ext

# Run comprehensive read-only User Data forensics and generate an HTML report
chrome2rust report -o ./forensic_report.html --format html --decrypt

# Compute deterministic SHA-256 Merkle chain-of-custody manifest
chrome2rust custody -o ./custody_manifest.json

# Start the stdio MCP server (29 tools)
chrome2rust mcp
```

---

## Wiki Directory

### Getting Started & Architecture
- **[Workspace Architecture](Architecture)** — 8-crate dependency graph, discovery engine, Simple Cache / Blockfile backends, and User Data forensic pipeline.
- **[Building, Testing & CI/CD](Building-Testing-and-CI-CD)** — Rust `1.92+` (2024 edition) toolchain setup, Windows/Linux dependencies, GitHub Actions CI, CodeQL, `cargo-deny`, Policy G10 Release workflows, and `packaging/` WinGet/Homebrew manifests.

### Desktop GUIs, Decisions & Hardening
- **[Dual-GUI Guide (Win32 & Iced)](Dual-GUI-Guide)** — Feature walkthrough, launcher behavior, ComCtl v6 manifest, cache/forensic tabs, image preview, and WinSafe/Iced comparison.
- **[GUI Framework Decision & Comparison](GUI-Framework-Decision-and-Comparison)** — Architectural rationale for pairing WinSafe Win32 with Iced 0.14.
- **[Security & Stability Considerations](Security-and-Stability)** — `#![forbid(unsafe_code)]` across 7/8 crates, read-only SQLite snapshots, strict CSP HTML reports, and MSVC binary hardening.

### Forensics, Reporting & Automation
- **[Chrome Cache & Artifact Forensics](Chrome-Cache-and-Artifact-Forensics)** — Deep dive into Simple Cache (`*_0`/`*_1`), Blockfile (`index`/`data_N`/`f_xxxxxx`), Chromium SQLite tables, SNSS sessions, LevelDB, and OS decryption (`--decrypt`).
- **[Multi-Browser & Media Carving](Multi-Browser-and-Media-Carving)** — Pure-Rust Firefox (`fx`), Opera (`opera`), Safari (`safari`), cross-browser `unified` correlation, `search-queries` extraction, and EXIF/GPS + video carving (`carve`).
- **[Reports & Forensic Exports](Reports-and-Forensic-Exports)** — Air-gapped HTML, JSON, Markdown, `guap-export` 7-format tables (CSV/TSV/JSON/JSONL/HTML/HTML-Vertical/Markdown), and Merkle custody manifests.
- **[Validation Rules & Status Codes](Validation-Rules-and-Status-Codes)** — `ChromeError` diagnostics, `WarningSeverity` (`info`, `warn`, `error`), MIME mismatch flags, and deterministic CLI exit codes.
- **[CLI Reference](CLI-Reference)** — Global flags (`--pick`, `--audit-manifest`, `--log-level`) and all 15 subcommands (`profiles`, `sniff`, `cache`, `analyze`, `report`, `custody`, `pick`, `gui`, `mcp`, `fx`, `opera`, `safari`, `unified`, `search-queries`, `carve`).
- **[MCP Server Guide](MCP-Server-Guide)** — JSON-RPC 2.0 `stdio` setup (`mcp.json`, Smithery), policy-first schema validation (`-32003` `ReadOnlyOnly` / `--dry-run-only` / `--allow-mutating` before `-32602`), `guap/rollback` output cleanup, and all 29 MCP forensic tools (`27` read-only + `2` mutating/disk-writing).
