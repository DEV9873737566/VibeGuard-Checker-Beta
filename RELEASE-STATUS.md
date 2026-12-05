# Release Status — VibeGuard Checker Beta 1

**Decision: DISTRIBUTION ON HOLD — NOT READY FOR PUBLIC BETA.**

## Why distribution is on hold

The previously published Beta 1 asset, `VibeGuard-Checker-Beta.1.zip`, matches a full `VibeGuard-Local-Testing` workspace archive. It contains local caches, history, logs, temporary files, a nested ZIP, and an extracted application folder. Do not redistribute that asset.

A clean app-only candidate has been prepared:

- Filename: `VibeGuard-Checker-Beta1-Clean-Candidate.zip`
- Size: 124,467,071 bytes (118.69 MiB)
- SHA-256: `43e1d5ae11f12b3cf5957d3b189cf0150439d769f56f607994584845baa47d51`

The candidate excludes the local root `.env`, scan history, Electron user-data/cache, npm cache, temp, logs, nested ZIP, internal audit reports, and generated QA fixtures. It includes `Installation.txt` and a Windows launcher.

## Blocking issue

The candidate still bundles Electron 32.3.3, which is end-of-support. It must be upgraded to a supported stable Electron version and the Windows application must be manually tested before any public beta distribution.

## Verification evidence

- Automated suite: 92 passed, 1 skipped, 0 failed.
- TypeScript typecheck: passed.
- Core build: passed as part of the test command.
- CLI smoke scan: passed.
- ZIP integrity/path checks: passed.
- Windows GUI manual workflow: not performed.
- Live AI provider request: not performed.
- Installer verification: not performed.

## Maintainer action required

1. Upgrade Electron and rebuild the Windows package.
2. Repeat automated tests and Windows manual GUI testing.
3. Rebuild the ZIP and update its SHA-256.
4. Replace the old GitHub Release asset with the verified new package.
5. Update the Release description and public download instructions only after the asset upload succeeds.
