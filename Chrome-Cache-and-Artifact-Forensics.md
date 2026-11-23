# Chrome Cache & User Data Artifact Forensics (`chrome2rust`)

---

## 1. HTTP Cache Formats (`chrome2rust-cache`)

### Simple Cache (`Cache_Data` on Modern Chromium / Desktop & Android)
- Parses `*_0` (and companion `*_1` stream) entry files directly using Chromium's Simple Cache magic headers (`0xfcfb6d1ba7725c30` initial magic and `0xf4fa6f45970d41d8` EOF trailer).
- Decodes Chromium `Pickle` stream 0 metadata: HTTP status line, raw headers, server/request timestamps (`chrome_us_to_datetime`), and TLS / X.509 certificate chains (`x509-parser`).
- Decompresses HTTP payloads encoded with `gzip`, `br` (Brotli), `zstd`, or `deflate`.

### Blockfile Cache (`index` + `data_0..3` + `f_xxxxxx`)
- Parses Chromium Blockfile hash tables (`index`), fixed-block storage pools (`data_0..3`), and external stream files (`f_xxxxxx`).
- Recovers missing/spoofed file extensions via magic-byte payload inspection (`chrome2rust-core::magic`), flagging mismatches (`mime_mismatch`).

---

## 2. Chromium User Data Artifacts (`chrome2rust-forensics`)

| Artifact / File | Extracted Forensic Data |
| :--- | :--- |
| **`History`** (SQLite) | Visited URLs, visit transitions, visit timestamps, download URLs, target paths, byte counts, and danger types. |
| **`Cookies`** (SQLite) | Host keys, cookie names, `HttpOnly`/`Secure`/`SameSite` attributes, expiry timestamps, and optional decrypted values (`--decrypt`). |
| **`Login Data`** (SQLite) | Origin/action URLs, usernames, creation/last-used timestamps, password change status, and optional decrypted passwords (`--decrypt`). |
| **`Web Data`** (SQLite) | Autofill profiles, search keyword engines, and saved metadata. |
| **`Bookmarks` / `Preferences`** | JSON bookmark trees, homepage/startup preferences, and sync state. |
| **`Extensions/`** | Installed extension IDs, manifest versions, permissions, and update URLs. |
| **`Sessions/`** (SNSS) | Open tabs, navigation histories, and window restore payloads from Chromium SNSS session logs. |
| **`Local Storage` / `IndexedDB`** | LevelDB key-value records (`StorageAnalysis`). |
| **`Local State`** | Profile directory map (`info_cache`) and `os_crypt` encrypted master key metadata. |

All timestamped records are unified into a chronological **`TimelineEvent`** stream (`timeline.rs`) alongside automated security **`ForensicFinding`** alerts.
