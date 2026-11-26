# Reports & Forensic Exports (`chrome2rust-report` & `chrome2rust-cache`)

`chrome2rust` produces air-gapped forensic investigation reports, structured cache export tables, and cryptographic SHA-256 chain-of-custody manifests.

---

## 1. User Data Forensic Reports (`chrome2rust report`)

`chrome2rust-report` renders `UserDataReport` into four formats via `ReportFormat`:
- **`html`** — Self-contained offline HTML report with strict **Content-Security-Policy** (`default-src 'none'`), light/dark theme toggle, interactive search/filtering, security findings summary, and timeline tables.
- **`json`** — Complete structured `UserDataReport` JSON serialization.
- **`markdown`** — GitHub-flavored Markdown investigation summary.
- **`all`** — Writes all three sibling files (`forensic_report.html`, `forensic_report.json`, `forensic_report.md` or `<stem>.{html,json,md}`).

```bash
chrome2rust report "%LOCALAPPDATA%\Google\Chrome\User Data\Default" \
  -o ./case_bundle --format all --decrypt
```

---

## 2. HTTP Cache Table & Payload Exports (`chrome2rust cache`)

`chrome2rust cache list` supports 8 distinct output/export formats (`ExportFormat`):
`table`/`tabular`, `csv`, `tsv`/`tab`, `text`, `html` (horizontal), `vhtml` (vertical), `xml`, and `json`.

`chrome2rust cache extract` writes decompressed cached payloads to disk with:
- `--website-dirs` — Mirrors remote host and URL path structure on disk.
- `--use-detected-ext` — Replaces missing or mismatched extensions using magic-byte detection (`chrome2rust-core::magic`).
- Timestamp preservation (`mtime` updated to cached `Last Accessed` / `Server Time` unless `--no-update-mtime` is set).

---

## 3. Chain-of-Custody & Merkle Root (`chrome2rust custody`) & `guap-export`

`chrome2rust_forensics::custody` hashes every discovered artifact file with SHA-256 and builds a deterministic balanced **SHA-256 Merkle root** written to CSV or JSON via `-o` / `--output-manifest` (or globally via `--audit-manifest`).

Multi-browser, unified, search-query, and carved-media tables route through `chrome2rust-report` and `guap-export`, adding 7 deterministic formats (`csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, `markdown`) with automatic RFC-4180 CSV/TSV formula neutralization (`=`, `+`, `-`, `@`, `\t`, `\r`).
