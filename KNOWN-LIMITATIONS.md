# Known Limitations — VibeGuard Checker Beta 1

Last reviewed: 5 December 2026

## Release and archive status

**Status: EXISTING BETA 1 ASSET RETAINED; NOT RECOMMENDED FOR GENERAL PUBLIC REDISTRIBUTION.**

The currently published release asset is:

- Filename: \`VibeGuard-Checker-Beta.1.zip\`
- Size: 252,067,469 bytes (about 240.39 MiB)
- SHA-256: \`6678d6e23654f2775ae143c047943cfcc236a280f315537bc65d7f1fcef76d2a\`

The uploaded archive reviewed for this update matches the existing GitHub Release asset's size and digest. The binary asset was not replaced or deleted.

## Confirmed packaging and privacy limitations

The ZIP is a full \`VibeGuard-Local-Testing\` workspace export, not an app-only release package. It contains 2,276 archive entries and expands to 449,986,218 bytes (about 429.14 MiB).

The archive contains:
- Extracted app folder with bundled dependencies.
- A second nested ZIP at \`source/VibeGuard-Checker-Fixed.zip\`.
- Electron app-data/cache (37 files).
- Temporary Node compile cache (401 files).
- npm cache (12 files).
- Logs (2 files).
- A root setup report and internal audit/QA documentation.
- An app-local \`.env\` whose Groq key is a placeholder, not a working credential.
- \`.vibeguard-data/history.json\` with five prior scan records, project names, absolute Windows paths, timestamps, scan summaries, and report paths.

The captured history and setup notes expose local workspace metadata. Since the repository and release are public, treat that metadata as disclosed. Do not redistribute this exact archive to general testers or use it where the recorded project names and local paths are confidential.

A targeted review did not identify a usable key in the app-local \`.env\`. This is not a guarantee that every byte of the archive is free of sensitive information.

See [ARCHIVE-CONTENTS.md](ARCHIVE-CONTENTS.md) for the full inventory and [PRIVACY.md](PRIVACY.md) for handling advice.

## Confirmed runtime support blocker: Electron 32.3.3

The app package declares Electron \`^32.3.3\`, and the installed bundled runtime is \`32.3.3\`.

Electron 32.x reached end-of-support on **3 March 2025**. Electron's support policy covers only the latest three stable major releases.

Official references:
- https://www.electronjs.org/blog/electron-35-0
- https://releases.electronjs.org/schedule
- https://www.electronjs.org/docs/latest/tutorial/electron-timelines

The runtime should be upgraded and the Windows package rebuilt before this app is described as a current, supported public beta.

## Actual package and launch instructions

- Product name: VibeGuard Checker
- App version: 1.0.0-beta
- Core package version: 0.1.3-beta.2
- Node engine declared by package: >=18
- Electron package range: ^32.3.3
- Installed Electron runtime: 32.3.3
- The archive's app folder is \`VibeGuard-Local-Testing/app/VibeGuard-Checker\`.
- The \`start\` script runs \`electron .\`.
- The archive contains bundled \`node_modules\`; no first-run \`npm install\` is documented.
- The archive does not contain the later \`Launch VibeGuard Checker.bat\` file.
- No dedicated installer is included.

## Testing evidence

The archived audit report records:
- Automated suite: 92 passed, 1 skipped, 0 failed.
- TypeScript typecheck: passed.
- Core build: passed.
- CLI sample scan: passed.
- A mocked Electron IPC/configuration harness passed.

The archived setup report separately records a successful Windows Electron launch and no-AI startup check.

## Tests and workflows not established

- Full manual GUI click-through covering every scan, findings, report export, restart, and history interaction.
- Live Groq/API request or inference with a valid key.
- Dedicated installer verification.
- Public-release suitability of the end-of-support Electron runtime.
- A clean, user-data-free distribution package.

The one skipped automated test was platform-specific junction/symlink fixture coverage.

## Functional limitations

- Automated checks can produce false positives or miss issues.
- AI explanations can be incomplete or incorrect.
- Provider usage can have separate terms, quotas, rate limits, and costs.
- App-local \`.env\` values are plaintext on disk.
- Reports may contain file paths, finding evidence, and snippets.
- A clean scan is not a security certification.

## Required before a future public beta

1. Remove captured user/workspace data, history, caches, logs, temp files, and internal reports from the release package.
2. Ensure no populated credential file is included.
3. Upgrade Electron to a currently supported stable major release.
4. Regenerate and verify the Windows runtime and lockfile.
5. Repeat automated tests and typecheck.
6. Test launch and the full scan/report/history workflow on Windows 10/11.
7. Test AI only with a valid locally stored key; do not put credentials in the archive.
8. Build a clean ZIP, calculate a new SHA-256, and update the release asset and documentation together.

Until then, the existing asset is retained as a legacy testing snapshot, not approved for general distribution.