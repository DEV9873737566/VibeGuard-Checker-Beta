# Changelog

All notable changes to the publicly distributed beta package will be recorded here.

## VibeGuard Checker Beta 1 — 2026-12-05

First published Windows beta pre-release.

### Included capabilities described for this release
- Local-first rule-based project scanning.
- Security-oriented checks covering secrets, environment configuration, MCP/AI-agent configuration, Docker, CORS, authentication-related patterns, database configuration, dependencies, and selected code patterns.
- Findings with severity, evidence, file/line references where available, and remediation guidance.
- Optional AI-assisted finding explanations.
- Markdown, HTML, and PDF report formats.
- Local scan history.

### Quality status disclosed by the maintainer
The supplied pre-beta audit summary reports 92 automated tests passed, 1 platform-specific test skipped, 0 failures, and passing typecheck/build/Electron launch checks.

### Known gaps at release
- Full manual Electron GUI click-through not completed.
- Dedicated installer verification not completed.
- Additional real-world Windows testing required.
- Label clarity and a missing .gitignore entry were listed as lower-priority follow-ups.

See [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md) for the full beta caveats.
