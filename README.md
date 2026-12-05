# VibeGuard Checker — Windows Beta

VibeGuard Checker is a developer-focused, local-first security configuration auditing tool. It helps developers inspect project files for potentially risky security configuration patterns and review findings with evidence and remediation guidance.

> **Distribution status: ON HOLD.** Do not distribute the currently attached Beta 1 ZIP. It is a workspace bundle, not the clean app package. A clean packaging candidate has been prepared, but it still bundles Electron 32.3.3, which is end-of-support. It must not be promoted as a public beta until the runtime is upgraded and Windows GUI testing is completed.

## Current release status

The [Beta 1 Release page](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/releases/tag/VibeGuard-Checker-Beta1) currently contains the earlier asset `VibeGuard-Checker-Beta.1.zip`. Its checksum matches the uploaded `VibeGuard-Local-Testing` workspace archive, which included test-machine data, caches, logs, and a nested ZIP. **Do not download or redistribute that old asset.**

A clean replacement candidate has been prepared for maintainer review:

- Candidate filename: `VibeGuard-Checker-Beta1-Clean-Candidate.zip`
- Size: 124,467,071 bytes (118.69 MiB)
- SHA-256: `43e1d5ae11f12b3cf5957d3b189cf0150439d769f56f607994584845baa47d51`
- Candidate status: **NOT APPROVED FOR PUBLIC DISTRIBUTION**
- Reason: Electron 32.3.3 is end-of-support; Windows GUI launch and full manual workflow still need verification after upgrading Electron.

The candidate will become downloadable from the Release page only after the maintainer uploads it as a replacement/new asset. Until then, the old release asset remains unchanged.

## What it checks

The beta is designed to inspect project configuration and selected code patterns in areas such as:

- Exposed-secret and API-key patterns
- Environment-file configuration
- MCP and AI-agent configuration
- Docker configuration
- CORS configuration
- Authentication-related patterns
- Database security configuration
- Dependency-related risks and selected code patterns

Findings are indicators for investigation, not proof that an issue is exploitable.

## Desktop launch

The clean candidate includes `Launch VibeGuard Checker.bat`, which starts the bundled Windows Electron runtime. Node.js and npm are not required for the normal desktop launch.

Extract the ZIP completely to a folder your Windows account can write to. Do not extract it to a protected location such as `C:\Program Files`, because this beta stores local settings and scan history beside the application.

See [Installation.txt](Installation.txt) for the complete beginner guide.

## AI is optional

The core rule-based scan can run without an AI API key. Optional AI assistance can provide additional explanations when a supported provider is configured.

The app-local `.env` file is **plaintext on disk**. It is excluded from the clean candidate. Users must create their own local `.env` from `.env.example` only if they want AI. Never commit or upload a populated `.env` file.

Read [PRIVACY.md](PRIVACY.md) before enabling an external AI provider.

## Documentation

- [Installation and beginner guide](Installation.txt)
- [Privacy and data handling](PRIVACY.md)
- [Known limitations](KNOWN-LIMITATIONS.md)
- [Release status](RELEASE-STATUS.md)
- [Security reporting](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Beta tester feedback guide](BETA-FEEDBACK.md)

## Verification performed on the uploaded app source

- Automated tests: 92 passed, 1 platform-specific test skipped, 0 failed.
- TypeScript typecheck: passed.
- Core build: passed as part of the test command.
- CLI no-AI smoke scan: passed (3 files, 4 rule runs, exit code 0).
- Clean candidate ZIP integrity: passed; no path traversal entries or symlinks.
- Windows GUI launch/manual click-through: not run in this Linux environment.
- Live AI provider request: not run.
- Installer verification: not run; the candidate is a ZIP package.

These test results do not override the Electron runtime support blocker.

## Known limitations and product scope

- Automated checks can produce false positives or miss issues.
- AI-generated explanations can be incomplete or incorrect.
- A finding is not automatically a confirmed exploitable vulnerability.
- A scan with zero findings does not prove a project is secure.
- VibeGuard is not an antivirus, penetration-testing platform, or guarantee of application security.

## Beta feedback

When distribution resumes, report reproducible issues through [GitHub Issues](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/issues/new/choose).

Never attach API keys, passwords, populated `.env` files, private project archives, customer data, or unredacted reports.
