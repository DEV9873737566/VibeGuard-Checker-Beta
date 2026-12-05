# Changelog

All notable changes to the Beta 1 package documentation and release records are recorded here.

## 2026-12-05 — Archive review and documentation reconciliation

- Re-checked the current published Beta 1 Release asset against the reviewed archive.
- Confirmed the release asset filename is \`VibeGuard-Checker-Beta.1.zip\`.
- Confirmed size: 252,067,469 bytes.
- Confirmed SHA-256: \`6678d6e23654f2775ae143c047943cfcc236a280f315537bc65d7f1fcef76d2a\`.
- Updated README, installation guide, release status, known limitations, privacy notes, and checksum file to describe the existing archive rather than a separate clean candidate.
- Documented the archive's workspace data, captured scan history, cache/temp/log files, nested ZIP, and Electron runtime limitation.
- Kept the existing GitHub Release binary and attached images unchanged.
- No application source code or binary asset was changed by this documentation update.

## VibeGuard Checker Beta 1 — 2026-12-05

First published Windows beta pre-release.

### Included capabilities described for this release

- Local-first rule-based project scanning.
- Security-oriented checks covering secrets, environment configuration, MCP/AI-agent configuration, Docker, CORS, authentication-related patterns, database configuration, dependencies, and selected code patterns.
- Findings with severity, evidence, file/line references where available, and remediation guidance.
- Optional AI-assisted finding explanations.
- Markdown, HTML, and PDF report formats.
- Local scan history.

See [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md), [ARCHIVE-CONTENTS.md](ARCHIVE-CONTENTS.md), and [RELEASE-STATUS.md](RELEASE-STATUS.md) before using or redistributing the existing Beta 1 archive.