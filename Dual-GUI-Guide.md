# Dual-GUI Guide (`chrome2rust-win32` & `chrome2rust-iced`)

`chrome2rust` ships two 100% pure-Rust desktop forensic consoles without Electron, WebView2, or Node.js.

---

## 1. Launching Either GUI

```bash
# Platform default: WinSafe Win32 on Windows; Iced 0.14 on Linux/macOS
chrome2rust

# Force cross-platform Iced GUI on Windows
chrome2rust gui --iced [PATH] [--decrypt] [--key <KEY_OR_HEX>]

# Standalone binaries (also support --help, --version / -V, --pick, --decrypt, --key)
chrome2rust-win32.exe --pick
chrome2rust-iced --decrypt
```

---

## 2. `chrome2rust-win32` (`winsafe 0.0.29`)
- **Target Platforms**: Windows 10/11, Windows Server RDP, Hyper-V/VMware triage VMs.
- **UI Architecture**: Native Win32 Common Controls (`TreeView`, virtualized/sortable `ListView`, tabbed `Property Sheet`, Vista+ COM Open/Folder/Save dialogs) with Per-Monitor DPI v2 and ComCtl v6 theming.
- **Safety & Stability**: Zero GPU/DirectX/OpenGL initialization dependency, ensuring instant startup in headless VM and administrative RDP sessions.
- **Features**: Discovers local Chromium profiles, scans HTTP caches, analyzes User Data forensics, filters entries, inspects HTTP/X.509/MIME headers, exports CSV/JSON cache tables, writes HTML/JSON/Markdown/Bundle forensic reports, and creates SHA-256 Merkle custody manifests.

---

## 3. `chrome2rust-iced` (`iced 0.14`)
- **Target Platforms**: Linux, macOS (Apple Silicon & Intel), and Windows.
- **Rendering Backend**: GPU-accelerated `wgpu` with automatic `tiny-skia` software rasterizer fallback.
- **Features**:
  - **Cache Explorer & Payload Extraction Dialog (`ExtractDialogState`)**: Supports all 8 export formats (`Tabular`, `CSV`, `TSV`, `HTML Horizontal`, `HTML Vertical`, `XML`, `JSON`, `URLs`), `--website-dirs`, `--use-detected-ext`, and filename mode selection.
  - **Inline Payload & Image Preview**: Renders decoded PNG/JPEG/GIF/WebP/BMP/ICO images alongside hex/UTF-8 HTTP payload previews.
  - **User Data Forensic Tabs**: Interactive tables for History, Downloads, Cookies, Logins, Extensions, Bookmarks, Sessions, Storage, Security Findings, and Unified Timeline.
  - **Linux Keyring Toggle**: Explicit UI toggle for Chromium `"peanuts"` fallback decryption (`allow_peanuts`).
