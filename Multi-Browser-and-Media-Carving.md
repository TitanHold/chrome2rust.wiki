# Multi-Browser Forensics & Media Carving

Beginning in **`chrome2rust v0.2.2`**, the offline inspection suite expands beyond Chromium caches and profiles to cover **Mozilla Firefox / Gecko**, **Opera (Blink & Presto)**, **Apple Safari**, cross-browser unified timelines (`unified`), cross-browser search-query extraction (`search-queries`), and raw binary media carving (`carve`) — built on `#![forbid(unsafe_code)]` pure-Rust parsers and unified `guap-kit` export/table pipelines.

> [!NOTE]
> **R4 Credential-Free Boundary:** Every multi-browser and media-carving module is strictly read-only. Plaintext password recovery or protected cookie-value decryption is never invoked or exposed.

---

## 1. Mozilla Firefox & Gecko Profiles (`chrome2rust fx`)

Inspects Mozilla Firefox and Gecko-based profiles (`cache2/entries`, `places.sqlite`, `cookies.sqlite` *metadata only — values omitted*, `bookmarkbackups/*.jsonlz4`, `formhistory.sqlite`, `extensions.json` / `addons.json`, and `sessionstore.jsonlz4` / `recovery.jsonlz4`):

| CLI Subcommand | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `fx cache` | `chrome2rust_fx_cache` | Inspect Mozilla Firefox `cache2/entries` HTTP cache (`MZCacheView` equivalent) |
| `fx history` | `chrome2rust_fx_history` | Inspect browsing history from `places.sqlite` (`MZHistoryView` equivalent) |
| `fx cookies` | `chrome2rust_fx_cookies` | Inspect `cookies.sqlite` metadata only with secret values omitted (`MZCookiesView` equivalent) |
| `fx bookmarks` | `chrome2rust_fx_bookmarks` | Inspect bookmarks from `places.sqlite` and `bookmarkbackups/*.jsonlz4` (`mozLz40\0`) |
| `fx downloads` | `chrome2rust_fx_downloads` | Inspect Firefox downloads from `places.sqlite` `moz_annos` |
| `fx formhistory` | `chrome2rust_fx_formhistory` | Inspect non-credential form autofill history (`formhistory.sqlite`) |
| `fx addons` | `chrome2rust_fx_addons` | Inspect installed Firefox add-ons & extensions (`extensions.json` / `addons.json`) |
| `fx sessions` | `chrome2rust_fx_sessions` | Decompress and inspect open & closed session tabs (`sessionstore.jsonlz4` / `recovery.jsonlz4`) |

---

## 2. Opera & Apple Safari Profiles (`chrome2rust opera`, `chrome2rust safari`)

### Opera (`chrome2rust opera`)
Supports both Blink-based Opera profiles and legacy Presto (`dcache4.url`, `global_history.dat`, `opera6.adr`) artifacts:

| CLI Subcommand | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `opera cache` | `chrome2rust_opera_cache` | Inspect Opera Blink & Presto (`dcache4.url`) HTTP caches (`OperaCacheView` equivalent) |
| `opera history` | `chrome2rust_opera_history` | Inspect Opera Blink `History` SQLite & Presto `global_history.dat` / `opera6.adr` |

### Apple Safari (`chrome2rust safari`)
Pure-Rust Apple binary `bplist00` (`plist`), `Cache.db`, and `History.db` parsers run natively on Windows, Linux, and macOS:

| CLI Subcommand | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `safari cache` | `chrome2rust_safari_cache` | Inspect Apple Safari `Cache.db` & `fsCachedData` (`SafariCacheView` equivalent) |
| `safari history` | `chrome2rust_safari_history` | Inspect Apple Safari `History.db` & `History.plist` (`SafariHistoryView` equivalent) |
| `safari bookmarks` | `chrome2rust_safari_bookmarks` | Inspect Apple Safari `Bookmarks.plist` recursively (`bplist00` or XML plist) |

---

## 3. Cross-Browser Unified Views & Search Queries (`chrome2rust unified`, `chrome2rust search-queries`)

Correlates normalized artifacts across Chrome, Edge, Brave, Opera, Firefox, and Safari directories:

| CLI Subcommand | MCP Tool ID | Capability |
| :--- | :--- | :--- |
| `unified history` | `chrome2rust_unified_history` | Aggregate normalized browsing history across browsers (`BrowsingHistoryView` equivalent) |
| `unified downloads` | `chrome2rust_unified_downloads` | Aggregate normalized download histories across browsers (`BrowserDownloadsView` equivalent) |
| `unified addons` | `chrome2rust_unified_addons` | Aggregate normalized extensions/add-ons and risk flags (`BrowserAddonsView` equivalent) |
| `unified bookmarks` | `chrome2rust_unified_bookmarks` | Aggregate normalized bookmarks across browsers (`WebBrowserBookmarksView` equivalent) |
| `unified autofill` | `chrome2rust_unified_autofill` | Aggregate non-credential form autofill across Chromium `Web Data` & Firefox `formhistory.sqlite` |
| `search-queries` | `chrome2rust_search_queries` | Extract search engine queries from history, cache URLs/`Referer` headers, and sessions (`MyLastSearch` equivalent) |

---

## 4. Signature-Based Media Carving (`chrome2rust carve`)

Performs magic-byte media carving across browser caches and evidence directories:

| CLI Subcommand | MCP Tool ID | Capability |
| :--- | :--- | :--- |
| `carve images` | `chrome2rust_carve_images` | Carve cached images with magic-byte validation, dimensions & pure-Rust TIFF/EXIF + GPS metadata (`ImageCacheViewer` equivalent) |
| `carve video` | `chrome2rust_carve_video` | Carve cached videos (`MP4`/`M4S`, `WebM`, `MPEG-TS`, `HLS .m3u8`, `DASH .mpd`) & 3-pass segment reassembly (`VideoCacheView` equivalent) |
