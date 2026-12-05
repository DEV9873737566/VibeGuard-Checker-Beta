# VibeGuard Checker — Windows Beta

VibeGuard Checker is a developer-focused, local-first security configuration auditing tool. It helps developers review selected project files for potentially risky configuration patterns and inspect findings with evidence and remediation guidance.

> **Beta software:** This release is intended for careful early testing. It has not completed a full manual GUI click-through or dedicated installer verification. Read the known limitations before using it on important projects.

## Download

**[Download VibeGuard Checker Beta 1 (Windows ZIP)](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/releases/download/VibeGuard-Checker-Beta1/VibeGuard-Checker-Beta.1.zip)**

Or open the [GitHub Beta Release page](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/releases/tag/VibeGuard-Checker-Beta1) and choose the ZIP under **Assets**.

- Release: `VibeGuard-Checker-Beta1`
- Asset: `VibeGuard-Checker-Beta.1.zip`
- Size reported by GitHub: approximately 240.3 MiB
- SHA-256: `6678d6e23654f2775ae143c047943cfcc236a280f315537bc65d7f1fcef76d2a`

### Verify the download (recommended)

Open PowerShell and run the following command, changing the path only if you saved the ZIP somewhere else:

```powershell
$zip = Join-Path $env:USERPROFILE 'Downloads\VibeGuard-Checker-Beta.1.zip'
Get-FileHash -LiteralPath $zip -Algorithm SHA256
```

The SHA256 value should match the value above. Do not run a file if its hash does not match.

## Start here

1. Download the ZIP from the official release link above.
2. Verify its SHA-256 hash.
3. Right-click the ZIP and choose **Extract All**. Do not run an application from inside the compressed ZIP.
4. Read **[Installation.txt](Installation.txt)** in this repository before installing. If a copy is present in the extracted folder, you may use that copy as well.
5. Start with a small, non-sensitive test project.
6. Report reproducible problems using [GitHub Issues](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/issues/new/choose).

The release asset is a ZIP package. The documentation repository contains the installation guide; the binary archive's internal file list has not been independently inspected through this publishing workflow. After extraction, follow the guide's packaged-app or source/developer path based on the actual files you see. Do not assume Node.js is needed for a packaged application.

## Screenshots

The following screenshots were attached to the Beta 1 release.

![VibeGuard Checker beta screenshot — scan workspace](https://github.com/user-attachments/assets/0a985239-02aa-4816-ada8-1d39bab71e25)

![VibeGuard Checker beta screenshot — findings workspace](https://github.com/user-attachments/assets/0018f1db-2a33-4109-94f7-210896c850c9)

![VibeGuard Checker beta screenshot — report or settings view](https://github.com/user-attachments/assets/9823cd9b-e5d9-4e78-b55c-7f2446c33a34)

## What it does

The beta is designed to help inspect project configuration and code patterns in areas such as:

- Exposed-secret and API-key patterns
- Environment-file configuration
- MCP and AI-agent configuration
- Docker configuration
- CORS configuration
- Authentication-related patterns
- Database security configuration
- Dependency-related risks and selected code patterns

The exact rule coverage depends on the rules included in this beta. Findings are indicators for investigation, not proof that an issue is exploitable.

## AI is optional

The core rule-based scan can run without an AI API key. Optional AI assistance can provide additional explanations for findings when a supported provider is configured.

AI provider usage may have separate rate limits, terms, and costs. Read [PRIVACY.md](PRIVACY.md) before enabling an external AI provider. Never publish an API key or a populated `.env` file.

## Documentation

- **[Installation and beginner guide](Installation.txt)** — download, extract, first launch, first scan, optional AI setup, reports, troubleshooting, and feedback.
- **[Privacy and data handling](PRIVACY.md)** — local scanning and external AI-provider considerations.
- **[Known limitations](KNOWN-LIMITATIONS.md)** — current beta status and testing gaps.
- **[Security reporting](SECURITY.md)** — how to report a security concern safely.
- **[Changelog](CHANGELOG.md)** — release notes.

## Beta feedback wanted

We are looking for a small number of developers to test the real workflow and provide candid feedback:

- Download, extraction, and first launch
- First scan with AI disabled
- Finding accuracy and false positives
- Markdown, HTML, and PDF exports
- Scan history and reopening reports
- Optional AI configuration and explanations
- Performance and reliability on different project types

Please include the app version, Windows version, steps to reproduce, expected result, actual result, and a sanitized error message. Do not attach private project files, passwords, API keys, populated `.env` files, or unredacted secrets.

[Report a bug](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/issues/new?template=bug_report.md) · [Request an improvement](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/issues/new?template=feature_request.md)

## Beta quality status

The project-provided independent pre-beta audit summary for this build reports:

- 92 automated tests passed
- 1 platform-specific test skipped
- 0 automated test failures
- Typecheck, build, and Electron launch checks passed

The same audit summary records important gaps: full manual Electron GUI click-through testing and dedicated installer verification were not completed. It also records two remaining lower-priority follow-ups concerning label clarity and a missing `.gitignore` entry. These are disclosed in [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md).

These results are reported from the project's audit summary; this documentation repository does not independently rerun the application test suite.

## Important scope note

VibeGuard Checker is not an antivirus, penetration-testing platform, or guarantee of security. A scan with no findings does not prove a project is secure. Automated checks can produce false positives and miss issues. Review evidence and validate suggested changes before applying them.

## Licence and redistribution

This repository currently provides beta distribution files and documentation; it does not include an open-source licence for the application. Do not assume permission to redistribute, modify, or commercially repackage the application. Contact the project owner through GitHub for permission or licensing questions.
