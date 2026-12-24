# Beta 1 Archive Contents and Safety Notes

Last reviewed: 24 December 2026

> **Historical security review:** The user-uploaded Beta 1 workspace ZIP described below was removed from the public GitHub release on 24 December 2026. This document preserves the archive's identity and the reasons for removal; it is not a download or redistribution instruction.

## Identity of the removed GitHub Release asset

This review documents the former Beta 1 user-uploaded asset, not a current release candidate or available download.

- Release: https://github.com/DEV9873737566/VibeGuard-Checker-Beta/releases/tag/VibeGuard-Checker-Beta1
- Asset filename: \`VibeGuard-Checker-Beta.1.zip\`
- Compressed size: 252,067,469 bytes (about 240.39 MiB)
- Uncompressed total: 449,986,218 bytes (about 429.14 MiB)
- ZIP entries: 2,276
- SHA-256: \`6678d6e23654f2775ae143c047943cfcc236a280f315537bc65d7f1fcef76d2a\`

The archive passed ZIP CRC/integrity testing during review. The digest and size match the existing GitHub Release asset metadata.

## Top-level layout

The archive contains one top-level directory: \`VibeGuard-Local-Testing/\`.

| Path | Contents |
|---|---|
| \`app/VibeGuard-Checker/\` | Extracted application, bundled dependencies, local configuration/history, generated QA fixtures, and internal reports |
| \`source/VibeGuard-Checker-Fixed.zip\` | A nested application ZIP, 124,634,179 bytes |
| \`app-data/\` | 37 files of Electron user-data/cache, about 2.71 MiB |
| \`temp/\` | 401 temporary Node compile-cache files, about 2.33 MiB |
| \`npm-cache/\` | 12 npm cache files |
| \`logs/\` | 2 launch log files |
| \`setup-report.md\` | D-drive setup notes containing machine-specific environment paths |

The nested ZIP contains 1,330 files under its app folder. The extracted app folder has additional files generated or added in the testing workspace, including local configuration, saved history, QA fixtures, and internal documentation.

## App package facts

The extracted app package reports:

- Product: VibeGuard Checker
- App version: 1.0.0-beta
- Core package version: 0.1.3-beta.2
- Node engine: >=18
- Electron dependency range: ^32.3.3
- Installed Electron: 32.3.3
- Start script: \`electron .\`
- App folder: \`VibeGuard-Local-Testing/app/VibeGuard-Checker/\`

The app folder includes \`node_modules\`. There is no \`Launch VibeGuard Checker.bat\` in this archive and no dedicated installer.

## Captured local data

The archive includes an app-local \`.env\`. The Groq key entry in that file is a placeholder; the other provider-key entries reviewed were empty. A targeted credential-pattern check did not identify a usable API key in that app-local configuration. This is not a guarantee that every byte of the archive is free from sensitive information.

The archive also includes \`.vibeguard-data/history.json\` with five prior scan records. These records include:
- Project names.
- Absolute Windows project folder paths.
- Scan timestamps.
- Files/rules/findings summaries.
- Paths to generated Markdown, HTML, and PDF reports.

The setup report contains machine-specific C: and D: drive paths. The workspace also contains Electron cache/user data, npm cache, temporary compile-cache files, logs, internal audit and documentation-QA reports, and generated synthetic QA fixtures.

These details are not needed by an ordinary user installing a clean application. They may reveal private development activity and local folder structure.

## Runtime support issue

The bundled Electron version is 32.3.3. Electron 32.x reached end-of-support on 3 March 2025. Electron's official policy covers the latest three stable major releases.

Official references:
- https://www.electronjs.org/blog/electron-35-0
- https://releases.electronjs.org/schedule
- https://www.electronjs.org/docs/latest/tutorial/electron-timelines

## Verification scope

The archive and its internal reports were reviewed. The archived test report records 92 automated tests passed, one platform-specific test skipped, and zero failures, along with successful typecheck, build, and CLI smoke testing.

The setup report records a successful Windows Electron launch and no-AI startup. The separate audit report does not establish a complete manual GUI click-through of all scan/report/history workflows. No live Groq/API request was made with a valid key. No installer is included.

## Maintainer decision and removal record

On 24 December 2026, the user-uploaded `VibeGuard-Checker-Beta.1.zip` asset was removed from the Beta 1 GitHub release. The release and `VibeGuard-Checker-Beta1` tag were preserved as historical records. The three old screenshot embeds were also removed from the release description, which now labels Beta 1 as deprecated and points visitors to current repository information. No replacement archive, desktop application source, screenshot or executable was uploaded.

GitHub still displays its automatically generated source archives for the tag. A check of the tag's Git tree at commit `df8f43b739196823885d304816ee440ee7ab0ea9` found only one file, `README.md` (127 bytes); it contains no desktop application source tree. These generated repository snapshots are distinct from the removed 252 MB workspace asset.

Because the removed archive included captured local workspace metadata and an end-of-support Electron runtime, it must not be redistributed. Any future public application package must be built separately from a clean, verified app-only release candidate, with supported dependencies and a new release verification.