# Known Limitations — VibeGuard Checker Beta 1

Last reviewed: 5 December 2026

## Release decision

**Status: NOT READY FOR PUBLIC DISTRIBUTION.**

A clean packaging candidate has been prepared, but the current application bundle still uses Electron 32.3.3. Electron 32.x is end-of-support. The Windows GUI workflow has also not been manually verified in this review environment.

The prior pre-beta audit gave a limited/closed-beta verdict. This additional ZIP review found a release blocker that was not reflected in that earlier summary.

## Confirmed release blocker: Electron 32.3.3

The root `package.json` declares Electron `^32.3.3`, and the bundled Windows runtime is Electron `32.3.3`.

Electron's official release schedule marks 32.x as end-of-life. Electron's support policy covers only the latest three stable major releases. On 5 December 2026, the official stable release listing shows Electron 45.6.1 as the latest stable version.

References:
- https://releases.electronjs.org/schedule
- https://www.electronjs.org/blog/electron-35-0
- https://www.electronjs.org/docs/latest/tutorial/electron-timelines
- https://releases.electronjs.org/?channel=stable

**Required before public beta distribution:**
1. Upgrade to a currently supported stable Electron release.
2. Regenerate the lockfile and the Windows Electron runtime using the supported build environment.
3. Run all automated tests and typecheck again.
4. Test the Windows launcher on Windows 10/11.
5. Manually test launch, folder selection, no-AI scan, findings, Markdown/HTML/PDF exports, app restart, and history persistence.
6. Retest optional AI configuration with a valid key kept locally.
7. Rebuild and re-checksum the ZIP.

The npm registry query for the current Electron release timed out in this review environment. No major-version upgrade was attempted without the ability to obtain and validate the Windows runtime.

## Testing completed in this review

| Check | Result |
|---|---|
| Existing automated suite | 92 passed, 1 skipped, 0 failed |
| TypeScript typecheck | Passed |
| Core build | Passed as part of `npm test` |
| CLI no-AI smoke scan | Passed: 3 files, 4 rule runs |
| ZIP integrity | Passed |
| Path traversal / symlink checks | None found in candidate |

The skipped test is the platform-specific junction/symlink test; the environment did not permit junction creation.

## Tests not completed

- Windows GUI launch and manual click-through
- Dedicated installer verification
- Live Groq/API request
- Online dependency advisory audit (offline audit is not treated as authoritative)

## Packaging correction

The originally uploaded `v1v.zip` was a full `VibeGuard-Local-Testing` workspace archive. It contained an inner ZIP, extracted app, local Electron user-data/cache, npm cache, temporary files, logs, and scan history.

The clean candidate:
- Contains the application folder only.
- Includes `Installation.txt` and a one-click Windows launcher.
- Excludes the root `.env`, local scan history, app-data caches, npm cache, logs, temporary files, nested ZIP, and internal audit artifacts.
- Has a verified ZIP structure with no path traversal entries or symlinks.

Candidate:
- Filename: `VibeGuard-Checker-Beta1-Clean-Candidate.zip`
- SHA-256: `43e1d5ae11f12b3cf5957d3b189cf0150439d769f56f607994584845baa47d51`
- Size: 124,467,071 bytes (118.69 MiB)

The candidate is for maintainer review only while the Electron blocker remains.

## Functional limitations

- Automated scanning can produce false positives.
- Some issues may be missed because static rules have coverage limits.
- AI explanations may be incomplete or incorrect.
- Provider usage may have separate terms, quotas, and costs.
- The app-local `.env` file is plaintext on disk.
- Reports may include file paths and finding evidence; review and redact before sharing.
- A clean scan is not a security certification.

## Product scope

VibeGuard Checker is a developer-focused security configuration auditing assistant. It is not an antivirus, penetration-testing suite, automatic remediation engine, or guarantee of application security.
