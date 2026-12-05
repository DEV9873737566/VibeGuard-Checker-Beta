# Release Status — VibeGuard Checker Beta 1

**Decision: EXISTING BETA 1 ASSET RETAINED; NOT APPROVED FOR GENERAL PUBLIC REDISTRIBUTION.**

The maintainer requested that the already-published Beta 1 ZIP remain in place. This update does not delete, replace, rename, or upload any binary release asset.

## Current published asset

- Release: [VibeGuard Checker Beta 1](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/releases/tag/VibeGuard-Checker-Beta1)
- Filename: \`VibeGuard-Checker-Beta.1.zip\`
- Size: 252,067,469 bytes (about 240.39 MiB)
- SHA-256: \`6678d6e23654f2775ae143c047943cfcc236a280f315537bc65d7f1fcef76d2a\`
- Binary status: existing asset retained unchanged.

The archive's size and digest match the file reviewed for this documentation update.

## Why the archive is not recommended for general distribution

The ZIP is a complete local-testing workspace, not an app-only release package. It includes:
- The extracted application with bundled dependencies.
- A nested copy of the app ZIP.
- Electron user-data/cache, npm cache, temporary compile-cache files, and logs.
- An app-local \`.env\` with a placeholder Groq credential.
- Five saved scan-history records containing project names, absolute Windows paths, timestamps, scan summaries, and report paths.
- Setup and internal QA/audit notes containing local environment information.

The repository and release are public. Treat the embedded local workspace metadata as disclosed. The asset is being kept in place at the maintainer's request, but it should not be redistributed to other testers or used where this metadata is confidential.

See [ARCHIVE-CONTENTS.md](ARCHIVE-CONTENTS.md).

## Runtime blocker

The app bundles Electron 32.3.3. Electron 32.x reached end-of-support on 3 March 2025. The application should move to a currently supported stable Electron release before a future public beta.

References:
- https://www.electronjs.org/blog/electron-35-0
- https://releases.electronjs.org/schedule
- https://www.electronjs.org/docs/latest/tutorial/electron-timelines

## Verification scope

- Automated suite: 92 passed, 1 skipped, 0 failed.
- TypeScript typecheck and core build: passed.
- CLI no-AI smoke scan: passed.
- Archived Windows setup report: records a successful Electron launch/no-AI startup.
- Full manual GUI workflow: not established by the audit report.
- Live AI provider request: not performed with a valid key.
- Dedicated installer: not included.

## Future public release requirements

1. Create a clean app-only archive with no captured user history, local paths, caches, logs, or setup artifacts.
2. Verify that no populated credentials are included.
3. Upgrade Electron and rebuild the Windows runtime.
4. Repeat automated tests and Windows manual workflow tests.
5. Generate and verify the new ZIP checksum.
6. Upload the replacement asset and update release notes and installation instructions together.

## Scope of this documentation update

Repository documentation and checksum information are being reconciled with the existing ZIP. The GitHub Release binary asset and its attached images have not been modified.