# Known Limitations — VibeGuard Checker 0.1.0-beta.4

Last reviewed: 22 December 2026

## Release status

Beta 4 is a frozen release candidate for controlled beta distribution. The installer, portable executable and application executable are unsigned. Unrestricted public release remains pending publisher-owned code signing.

The old Beta 1 release is a legacy testing-workspace archive, not the current product download. It is retained for historical reference and should not be redistributed.

## Scanner limitations

- Automated rules can produce false positives and false negatives.
- A finding is an indicator to investigate, not automatically a confirmed exploitable vulnerability.
- A scan with zero findings does not prove that a project is secure.
- Coverage depends on the supported input type and the files the scanner can read.
- Large scans can exceed 300 seconds and are subject to timeout and cancellation behavior.
- Optional AI explanations may be incomplete or incorrect; verify suggestions before applying them.
- VibeGuard is not an antivirus, penetration-testing platform or guarantee of application security.

## Data and privacy limitations

- Static-only scanning is designed to run locally.
- When optional provider-assisted analysis is enabled, selected finding context may be sent to the configured provider.
- Reports and scan history may contain file paths, snippets and security configuration details. Review and redact before sharing.
- Website feedback service is not deployed yet; public GitHub issues are visible to everyone.

## Desktop and Windows limitations

- All Beta 4 binaries are currently unsigned and may trigger Windows unknown-publisher / SmartScreen warnings. Do not disable Windows security controls to install the beta.
- The single-file portable requires approximately 530 MB of free temporary space on every start and took about four minutes to become usable on the tested host. The folder-based portable avoids those characteristics.
- Storage migration is not fully atomic under every possible crash; a crash during migration may require manual recovery.
- The NSIS uninstaller is asynchronous; its launcher may return before removal finishes.
- Chromium cache artifacts can remain in the default %APPDATA% location when the application's data root is redirected.

## Release evidence

The frozen Beta 4 report records:
- Automated tests: 102 total, 0 failures; 2 environment-dependent tests skipped in the non-elevated agent session and separately exercised in the operator's elevated session.
- Elevated symlink/reparse-point verification: 18 pass, 0 fail, 0 blocked (operator-run evidence).
- NSIS installer acceptance: 16/16 items passed, including install, launch, controlled scans, uninstall, reinstall and Beta 3-to-Beta 4 upgrade.
- Dependency audit: 0 vulnerabilities in the recorded freeze run.
- NVIDIA upstream: 638/638 files preserved.
- Source manifest: 758/758 files verified.

These are release-specific test results, not a security certification and not a guarantee across every Windows configuration.
