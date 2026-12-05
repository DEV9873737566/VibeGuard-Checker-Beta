# Beta Tester Feedback Guide

Thank you for taking an interest in VibeGuard Checker Beta 1.

**Important:** the currently published ZIP is a retained local-testing workspace archive, not a clean distribution package. It contains captured scan history and local workspace paths, and it bundles Electron 32.3.3, which is end-of-support. It is not recommended for general public testing or redistribution. Read [ARCHIVE-CONTENTS.md](ARCHIVE-CONTENTS.md) and [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md) first.

## Suggested controlled-test sequence

Only proceed when you understand the archive warning and are using a non-sensitive test environment.

1. Download the official Beta 1 asset only if you are authorized to use this legacy testing snapshot.
2. Verify its SHA-256 checksum against SHA256SUMS.txt.
3. Extract it and follow Installation.txt.
4. Record whether first launch succeeds.
5. Select a small, non-sensitive project you own or are allowed to test.
6. Run a scan with AI disabled.
7. Review several findings and note whether the file/line evidence makes sense.
8. Export/open each report format offered by the app.
9. Restart the app and check report history.
10. Do not enable AI on confidential projects. Review PRIVACY.md before any optional AI test.
11. Report issues using the Bug Report issue template.

## Feedback questions

- Windows version/build:
- Did checksum verification work?
- Did extraction complete?
- Did the app launch?
- Did the first scan complete?
- Was the interface understandable?
- Were findings understandable and relevant?
- Did you notice false positives or a suspected missed issue?
- Did Markdown, HTML, and PDF reports work?
- Did scan history persist after restarting?
- Did optional AI configuration work? (No need to share credentials.)
- Did the app freeze, crash, or show an error?
- What was the most confusing part?
- What is the single most useful improvement?

## Please protect your data

Never send API keys, passwords, populated .env files, private project archives, customer data, personal paths, or unredacted scan reports. Share only sanitized error messages and the minimum details needed to reproduce a problem.