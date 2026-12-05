# VibeGuard Checker — Windows Beta 1

VibeGuard Checker is a developer-focused, local-first security configuration auditing tool. It helps developers inspect project files for potentially risky security configuration patterns and review findings with evidence and remediation guidance.

> **Archive notice: the existing Beta 1 ZIP is being retained unchanged, but it is a legacy local-testing workspace bundle — not a clean installer or a recommended general-public download.** Read [Archive Contents and Safety Notes](ARCHIVE-CONTENTS.md) before downloading or opening it.

## Existing Beta 1 download

The current GitHub Release asset is unchanged:

- **Asset:** [VibeGuard-Checker-Beta.1.zip](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/releases/download/VibeGuard-Checker-Beta1/VibeGuard-Checker-Beta.1.zip)
- **Release page:** [VibeGuard Checker Beta 1](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/releases/tag/VibeGuard-Checker-Beta1)
- **Size:** 252,067,469 bytes (about 240.39 MiB)
- **SHA-256:** \`6678d6e23654f2775ae143c047943cfcc236a280f315537bc65d7f1fcef76d2a\`

The hash above was checked against the uploaded archive and the GitHub Release asset digest. The archive contains a single top-level folder named \`VibeGuard-Local-Testing\`.

### Important privacy and packaging warning

This asset is a complete testing-workspace export, not just the application. It contains the app, a second nested ZIP, app data/cache, npm cache, temporary compile-cache files, logs, setup/audit notes, a placeholder-only app-local \`.env\`, and saved scan-history metadata.

The saved scan history contains project names, absolute Windows folder paths, timestamps, scan summaries, and report paths. The setup notes also contain machine-specific paths. No usable API key was identified in the app-local \`.env\` during the targeted review, but that does not make the archive suitable for public redistribution.

Because this repository and its release are public, treat the archive's embedded local metadata as disclosed. Do not redistribute it to other testers or use it where those paths and project names are confidential. The existing asset has deliberately not been deleted or replaced in this update.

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

## Application location and launch

After extracting the outer ZIP, the application folder is:

\`VibeGuard-Local-Testing/app/VibeGuard-Checker\`

The included package has its dependencies in \`node_modules\`. Its \`package.json\` defines \`npm start\` as \`electron .\` and requires Node.js 18 or later.

For the exact D-drive example, extract the archive so the top-level folder is:

\`D:\VibeGuard-Local-Testing\`

Then open PowerShell and run:

\`\`\`powershell
cd "D:\VibeGuard-Local-Testing\app\VibeGuard-Checker"
npm start
\`\`\`

The current archive does **not** contain the later clean-candidate batch launcher. Do not follow instructions that refer to \`Launch VibeGuard Checker.bat\` for this asset. See [Installation.txt](Installation.txt) for details.

## Runtime warning

The bundled Electron runtime is **32.3.3**. Electron 32.x reached end-of-support on **3 March 2025**. This archive should not be promoted as a secure, current public beta until the runtime is upgraded and the Windows workflow is regression-tested.

Official references:
- [Electron 32 end-of-support notice](https://www.electronjs.org/blog/electron-35-0)
- [Electron release schedule](https://releases.electronjs.org/schedule)
- [Electron support policy](https://www.electronjs.org/docs/latest/tutorial/electron-timelines)

## AI is optional

The core rule-based scan can run without a working AI API key. The app-local \`.env\` inside this particular archive contains a placeholder Groq key, not a usable credential. Optional AI assistance will require the user to configure their own provider credential locally.

A populated \`.env\` file is plaintext on disk in this beta. Never commit or upload one. Review [PRIVACY.md](PRIVACY.md) before enabling an external AI provider.

## Documentation

- [Installation and beginner guide](Installation.txt)
- [Archive contents and safety notes](ARCHIVE-CONTENTS.md)
- [Privacy and data handling](PRIVACY.md)
- [Known limitations](KNOWN-LIMITATIONS.md)
- [Release status](RELEASE-STATUS.md)
- [Security reporting](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Beta tester feedback guide](BETA-FEEDBACK.md)
- [SHA-256 checksum](SHA256SUMS.txt)

## Verification evidence and limits

The reports included with the archive record:

- Automated test suite: **92 passed, 1 skipped, 0 failed**.
- TypeScript typecheck and core build: passed.
- CLI no-AI smoke scan: passed.
- The setup report records a successful Windows Electron launch/no-AI startup check.
- A complete manual GUI workflow covering scan, export, restart, and history was not demonstrated in the audit report.
- Live Groq/API inference was not verified because the configuration contained a placeholder key.
- No dedicated installer is included or verified.

These results do not remove the Electron end-of-support issue or the privacy concerns caused by the archive's embedded local data.

## Product limitations

- Automated checks can produce false positives or miss issues.
- AI-generated explanations can be incomplete or incorrect.
- A finding is not automatically a confirmed exploitable vulnerability.
- A scan with zero findings does not prove that a project is secure.
- VibeGuard is not an antivirus, penetration-testing platform, automatic-remediation system, or guarantee of application security.

## Feedback

For controlled maintainer testing, report reproducible issues through [GitHub Issues](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/issues/new/choose).

Never attach API keys, passwords, populated \`.env\` files, private project archives, customer data, unredacted reports, or screenshots containing personal paths.

**Maintainer note:** this update changes repository documentation only. The existing Beta 1 binary asset and the images in the GitHub Release description have been left untouched.