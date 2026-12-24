# Changelog

All notable repository, documentation and release-record changes are documented here.

## 2026-12-24 — Beta 1 legacy asset removal

- Removed the user-uploaded `VibeGuard-Checker-Beta.1.zip` legacy workspace snapshot from the public Beta 1 release because it contained captured local metadata, caches, temporary files and an end-of-support Electron runtime.
- Preserved the Beta 1 release and tag as historical records; removed the three outdated screenshot embeds from the release description and replaced the description with a deprecated/historical notice.
- Verified the Beta 1 tag's Git tree contains only `README.md`, not the VibeGuard desktop application source. GitHub's automatically generated source archives remain as repository snapshots and are not the removed workspace ZIP.
- Updated README, release status and archive safety documentation to reflect the removal.
- No replacement archive, desktop application source, screenshot or unsigned executable was uploaded.

## 2026-12-22 — Beta 4 controlled-beta documentation

- Updated the repository landing page and documentation to identify VibeGuard Checker 0.1.0-beta.4 as the current frozen controlled-beta build.
- Added Beta 4 release notes and artifact checksum records.
- Replaced the legacy Beta 1 installation instructions with the Beta 4 controlled-beta guide.
- Updated privacy, security, known limitations, release status and feedback guidance.
- Updated GitHub bug-report templates for Beta 4 and added clearer warnings about unsigned binaries and sensitive data.
- Kept the legacy Beta 1 release asset unchanged and clearly marked it as a historical local-testing archive, not the current download.
- No desktop application source or binary asset was changed or uploaded in this documentation refresh.
- No public Beta 4 binary download was opened; publisher-owned code signing remains pending.

## 2026-12-05 — Beta 1 archive review and documentation reconciliation

- Re-checked the current published Beta 1 Release asset against the reviewed archive.
- Confirmed the release asset filename is `VibeGuard-Checker-Beta.1.zip`.
- Confirmed size: 252,067,469 bytes.
- Confirmed SHA-256: `6678d6e23654f2775ae143c047943cfcc236a280f315537bc65d7f1fcef76d2a`.
- Updated README, installation guide, release status, known limitations, privacy notes, and checksum file to describe the existing archive rather than a separate clean candidate.
- Documented the archive's workspace data, captured scan history, cache/temp/log files, nested ZIP, and Electron runtime limitation.
- Kept the existing GitHub Release binary and attached images unchanged.
- No application source code or binary asset was changed by that documentation update.

## VibeGuard Checker Beta 1 — 2026-12-05

First published Windows beta pre-release.

### Included capabilities described for that release

- Local-first rule-based project scanning.
- Security-oriented checks covering secrets, environment configuration, MCP/AI-agent configuration, Docker, CORS, authentication-related patterns, database configuration, dependencies, and selected code patterns.
- Findings with severity, evidence, file/line references where available, and remediation guidance.
- Optional AI-assisted finding explanations.
- Markdown, HTML, and PDF report formats.
- Local scan history.

See [ARCHIVE-CONTENTS.md](ARCHIVE-CONTENTS.md), [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md), and [RELEASE-STATUS.md](RELEASE-STATUS.md) for the historical Beta 1 archive warning.
