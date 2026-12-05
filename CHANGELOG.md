# Changelog

All notable changes to the beta distribution and documentation are recorded here.

## 2026-12-05 — Clean packaging candidate (not a public release)

- Reviewed the uploaded `v1v.zip` and found it was a full test workspace bundle rather than an app-only distribution ZIP.
- Prepared `VibeGuard-Checker-Beta1-Clean-Candidate.zip` from the verified application folder.
- Excluded local `.env`, scan history, Electron user-data/cache, npm cache, temporary files, logs, nested ZIP, internal QA/audit reports, and generated QA fixtures.
- Added a one-click Windows launcher and corrected installation guidance.
- Added a clear plaintext-on-disk warning for app-local `.env` credentials.
- Automated suite: 92 passed, 1 skipped, 0 failed; typecheck and CLI smoke scan passed.
- **Not approved for public distribution:** the package still bundles Electron 32.3.3, which is end-of-support; Windows GUI click-through is still unverified.

## VibeGuard Checker Beta 1 — 2026-12-05

First published Windows beta pre-release.

### Included capabilities described for this release
- Local-first rule-based project scanning.
- Security-oriented checks covering secrets, environment configuration, MCP/AI-agent configuration, Docker, CORS, authentication-related patterns, database configuration, dependencies, and selected code patterns.
- Findings with severity, evidence, file/line references where available, and remediation guidance.
- Optional AI-assisted finding explanations.
- Markdown, HTML, and PDF report formats.
- Local scan history.

See [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md) and [RELEASE-STATUS.md](RELEASE-STATUS.md) before using or distributing any package.
