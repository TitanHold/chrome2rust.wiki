# Building, Testing & CI/CD (`chrome2rust`)

`chrome2rust` is an **8-crate Cargo workspace** targeting **Rust 2024 Edition** with MSRV **1.89+**.

---

## 1. Local Toolchain & Platform Dependencies

### Windows (`x86_64-pc-windows-msvc`)
- Rust `1.89+` (`rustup toolchain install stable`) with `rustfmt` and `clippy`.
- Builds all 4 binaries (`chrome2rust`, `chrome2rust-win32`, `chrome2rust-iced`, `chrome2rust-mcp`).

### Linux (`ubuntu-latest`)
```bash
sudo apt-get update && sudo apt-get install -y \
  libssl-dev libfontconfig1-dev libgtk-3-dev \
  libx11-dev libxi-dev libxrandr-dev libxinerama-dev libxcursor-dev \
  libgl1-mesa-dev libglu1-mesa-dev libwayland-dev libxkbcommon-dev \
  libxkbcommon-x11-dev libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev
```

### macOS (`Unsupported for Now`)
- Platform Support: Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

---

## 2. Build & Verification Commands

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --verbose
cargo build --workspace --release
```

### 8 Workspace Crates
`chrome2rust-core`, `chrome2rust-cache`, `chrome2rust-forensics`, `chrome2rust-report`, `chrome2rust-mcp`, `chrome2rust-cli`, `chrome2rust-win32`, `chrome2rust-iced`.

---

## 3. GitHub Actions CI, CodeQL, `cargo-deny` & Policy G10 Releases

- **`.github/workflows/ci.yml`**: Runs `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test --workspace`, and release builds across Windows and Linux, plus `EmbarkStudios/cargo-deny-action@v2` (`deny.toml`) auditing `advisories bans licenses sources`.
- **`.github/workflows/codeql.yml`**: Runs automated GitHub CodeQL static security analysis across Rust source code and GitHub Actions workflows on pushes, pull requests, and weekly schedules.
- **`.github/workflows/release.yml`**: Governed by **GUAP Policy G10** (`YYYY.MM.DD-<h4 >` UTC date + 4-character lowercase commit SHA Git tags; Cargo SemVer `YYYY.M.D+<h4 >`) with protected `release-approval` environments; builds multi-target release archives (`x86_64-pc-windows-msvc` and `x86_64-unknown-linux-gnu`; macOS is currently not supported for the time being) with `SBOM-crates.txt`, per-target `.sha256` sidecars, and `SHA256SUMS.txt`.
- **`packaging/`**: Contains WinGet (`packaging/winget/`) and Homebrew (`packaging/homebrew/chrome2rust.rb`) manifests.
