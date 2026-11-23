# GUI Framework Decision & Comparison (`chrome2rust`)

Like `robocopy2rust` and `android2rust`, `chrome2rust` pairs **WinSafe (`0.0.29`)** for native Windows forensic triage with **Iced (`0.14`)** for cross-platform desktop coverage across Linux, macOS, and Windows.

---

## 1. Why Dual Pure-Rust GUIs?

| Criterion | `chrome2rust-win32` (WinSafe `0.0.29`) | `chrome2rust-iced` (Iced `0.14`) |
| :--- | :--- | :--- |
| **Zero WebView / Zero Browser Engine** | Pure Win32 API (`user32`, `comctl32`, `shell32`) | Pure Rust (`wgpu` + `tiny-skia`) |
| **Windows Server RDP & VM Resilience** | Runs with zero GPU/OpenGL driver requirements | Uses `tiny-skia` software fallback when GPU unavailable |
| **Cross-Platform Parity** | Windows only | Linux (Wayland/X11), macOS (ARM64/x86_64), Windows |
| **Theme & Rich Previews** | Native OS Light/Dark classic Explorer controls | Custom dark/light palette + decoded inline image preview |
| **Binary Footprint** | Compact (~3 MB class) | Includes `wgpu`/`iced` renderer (~11 MB class) |

---

## 2. Why Not Electron, Tauri, or WebView2?

A browser forensics workstation must **never** bundle a Chromium runtime or WebView2 instance that writes its own `User Data` cache folders or conflicts with live forensic evidence acquisition on the target workstation.
