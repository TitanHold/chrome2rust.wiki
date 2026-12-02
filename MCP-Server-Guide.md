# MCP Server Guide (`chrome2rust-mcp`)

`chrome2rust` embeds a policy-gated JSON-RPC 2.0 `stdio` **Model Context Protocol (MCP)** server (`protocolVersion: "2024-11-05"`), launched via `chrome2rust mcp` or the standalone `chrome2rust-mcp` binary. It exposes **29 forensic tools (`27` read-only + `2` mutating/disk-writing)** governed by `guap-mcp` `PolicyMode`.

---

## 1. Client Configuration (`mcp.json` & `smithery.yaml`)

```json
{
  "mcpServers": {
    "chrome2rust": {
      "command": "chrome2rust",
      "args": ["mcp"],
      "env": {
        "RUST_LOG": "warn"
      }
    }
  }
}
```

Inspect tool JSON schemas or select a policy mode from the terminal:
```bash
chrome2rust mcp --tools
chrome2rust mcp                       # Default: ReadOnlyOnly (-32003 on disk writes)
chrome2rust mcp --dry-run-only        # Permit dry_run=true previews; deny live disk writes (-32003)
chrome2rust mcp --allow-mutating      # Permit disk writes when confirm_destructive=true is passed
# or standalone binary
chrome2rust-mcp --tools
```

---

## 2. Policy Modes & `-32003` Safety Gating

- **`ReadOnlyOnly` (Default):** All **27 read-only tools** execute freely. Disk-writing tools (`chrome2rust_cache_extract`, `chrome2rust_report`) and optional file-writing arguments (`chrome2rust_custody` with `output_manifest`; `chrome2rust_carve_images` / `chrome2rust_carve_video` with `extract_dir`) are **refused with JSON-RPC error `-32003` (`SAFETY REFUSAL`)**.
- **`--dry-run-only` (`DryRunOnly`):** Allows `dry_run: true` previews on disk-writing tools while refusing live disk writes (`-32003`). Overrides `--allow-mutating` when both flags are passed.
- **`--allow-mutating` (`AllowMutating`):** Permits disk-writing operations only when the caller explicitly passes `confirm_destructive: true`; unconfirmed calls fail closed with `-32003`.

---

## 3. Supported JSON-RPC 2.0 Methods & Policy Precedence

- `initialize` — Returns `protocolVersion: "2024-11-05"`, `capabilities: { "tools": {}, "experimental": { "guapRollback": true } }`, and `serverInfo` (`chrome2rust-mcp` `v0.2.2`).
- `ping` — Health check returning `{}`.
- `notifications/*` (`notifications/initialized`, `notifications/cancelled`) — Handled silently with no response frame.
- `tools/list` — Returns JSON Schema definitions for all 29 tools (`8` legacy + `21` `guap-mcp` `BrowserTableAction` tools; `27` read-only + `2` mutating).
- `tools/call` — Enforces `-32003` policy gates (`ReadOnlyOnly` default / `DryRunOnly` / `AllowMutating` + `confirm_destructive: true`, including pre-registry `enforce_conditional_carve_policy` for `extract_dir` on carving tools) **before** `validate_against_schema` (`-32602`), then executes the tool and returns `content: [{ "type": "text", "text": "..." }]` with `isError`.
- `guap/rollback` — Executes or dry-runs compensating output cleanup from `RollbackSnapshot` payloads under the active `PolicyMode` (`ReadOnlyOnly` -> `-32003`, `DryRunOnly` requires `dry_run: true`, `AllowMutating` requires `confirm_destructive: true` unless `dry_run: true`).

### Schema Parity Highlights
- All 21 `BrowserTableAction` tools accept `sort` as `["string", "array"]` (e.g. `'visit_time:desc'` or `[{ column, direction }]`) and expose the `browser` filter property uniformly.
- Legacy tool schemas dynamically expose `dry_run` (and `confirm_destructive` on mutating tools) via `ensure_legacy_schema_properties`.

---

## 4. Exposed MCP Tools (29 Total — 27 Read-Only + 2 Mutating)

### Core Chromium Cache & User Data Tools (8: 6 Read-Only + 2 Mutating)

| Tool Name | Mode | Required Inputs | Optional Inputs | Description |
| :--- | :---: | :--- | :--- | :--- |
| **`chrome2rust_profiles`** | Read-Only | *(None)* | — | Discover local Chromium-family browsers, User Data directories, profiles, and HTTP caches. |
| **`chrome2rust_sniff`** | Read-Only | `path` | — | Identify Chrome artifact format, magic bytes, and missing/mismatched file extensions. |
| **`chrome2rust_cache_list`** | Read-Only | `path` | `url`, `content_type`, `filter`, `no_zero_length`, `hashes`, `limit` | Scan Simple Cache / Blockfile entries and return structured JSON metadata. |
| **`chrome2rust_cache_inspect`** | Read-Only | `path` | `url`, `preview` | Inspect HTTP headers, TLS/ALPN metadata, X.509 certificates, SHA-256 digest, and optional UTF-8 preview. |
| **`chrome2rust_cache_extract`** | **`[MUT]`** | `path`, `output_dir` | `url`, `content_type`, `website_dirs`, `prefer_detected_ext`, `dry_run`, `confirm_destructive` | Extract cached payloads into `output_dir` with decompression and extension recovery (`-32003` under `ReadOnlyOnly`; requires `--allow-mutating` + `confirm_destructive: true`). |
| **`chrome2rust_analyze`** | Read-Only | `path` | `decrypt`, `hashes` | Run full read-only User Data forensics (history, downloads, cookies, logins, extensions, sessions, storage, timeline). |
| **`chrome2rust_report`** | **`[MUT]`** | `path`, `output` | `format` (`html`\|`json`\|`markdown`\|`all`), `decrypt`, `dry_run`, `confirm_destructive` | Generate standalone HTML, JSON, Markdown, or bundled forensic reports on disk (`-32003` under `ReadOnlyOnly`; requires `--allow-mutating` + `confirm_destructive: true`). |
| **`chrome2rust_custody`** | Read-Only *(disk flag gated)* | `path` | `output_manifest`, `dry_run`, `confirm_destructive` | Compute deterministic SHA-256 artifact digests and balanced Merkle root manifest (writing `output_manifest` to disk requires `--allow-mutating` + `confirm_destructive: true`). |

### Multi-Browser, Unified & Media-Carving Tools (`v0.2.2`, 21 Read-Only Tools)

All 21 multi-browser and carving tools carry `readOnlyHint: true` (passing optional `extract_dir` to `chrome2rust_carve_images` or `chrome2rust_carve_video` writes carved files to disk and enforces `--allow-mutating` + `confirm_destructive: true`, returning `-32003` under `ReadOnlyOnly`):

| Family | Tool Names |
| :--- | :--- |
| **Firefox (`fx`, 8)** | `chrome2rust_fx_cache`, `chrome2rust_fx_history`, `chrome2rust_fx_cookies`, `chrome2rust_fx_bookmarks`, `chrome2rust_fx_downloads`, `chrome2rust_fx_formhistory`, `chrome2rust_fx_addons`, `chrome2rust_fx_sessions` |
| **Opera (2)** | `chrome2rust_opera_cache`, `chrome2rust_opera_history` |
| **Safari (3)** | `chrome2rust_safari_cache`, `chrome2rust_safari_history`, `chrome2rust_safari_bookmarks` |
| **Unified (5)** | `chrome2rust_unified_history`, `chrome2rust_unified_downloads`, `chrome2rust_unified_addons`, `chrome2rust_unified_bookmarks`, `chrome2rust_unified_autofill` |
| **Search & Carving (3)** | `chrome2rust_search_queries`, `chrome2rust_carve_images`, `chrome2rust_carve_video` |

> [!NOTE]
> Destructive cache deletion (`chrome2rust cache delete`) is intentionally **not** exposed to MCP agents.

---

## 4. Compensating Rollback (`guap/rollback` & `RollbackSnapshot`)

Disk-writing MCP invocations emit a `RollbackSnapshot` restored by `guap/rollback` (`capabilities.experimental.guapRollback = true`):

| Tool | `RollbackSnapshot` Behavior | Compensating Restore (`guap/rollback`) |
| :--- | :--- | :--- |
| **`chrome2rust_cache_extract`** | Tracks newly extracted file paths via `extract_cache_entries_tracked` and `output_dir_existed` | Removes newly extracted files and empty newly created directories |
| **`chrome2rust_carve_images` / `chrome2rust_carve_video`** (with `extract_dir`) | `ActionCommand::supports_rollback()` snapshots pre-existing `extract_dir` files (up to `4 MiB` inline backup) | Removes newly carved files, restores modified files, and removes empty newly created `extract_dir` |
| **`chrome2rust_custody`** (with `output_manifest`) | Captures prior `output_manifest` bytes (up to `4 MiB`) and `missing_dirs` | Restores pre-existing manifest or deletes created manifest and empty parent dirs |
| **`chrome2rust_report`** | Captures prior bytes (up to `4 MiB`) across single output or `all` bundle (`.html`/`.json`/`.md`) and `missing_dirs` | Restores overwritten report files or deletes newly created files and empty parent dirs |
