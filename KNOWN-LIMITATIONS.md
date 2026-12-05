# Known Limitations — VibeGuard Checker Beta 1

This page lists important limitations disclosed for the first Windows beta. It is intended to help testers make an informed decision.

## Release status

**Status: Limited / closed beta with conditions.**

The project-provided independent pre-beta audit summary reports:
- 92 automated tests passed
- 1 platform-specific test skipped
- 0 automated test failures
- Typecheck passed
- Build passed
- Electron launch test passed

The same audit summary explicitly says:
- A complete manual Electron GUI click-through was not completed.
- Dedicated installer verification was not completed.
- Additional real-world testing on different Windows systems is still required.
- Two lower-priority follow-ups remained: label clarity and a missing .gitignore entry.

These are results from the project's audit report as supplied by the maintainer. This documentation repository does not independently rerun those tests.

## Functional and security limitations

- Automated scanning can produce false positives.
- Some issues may be missed because static rules have coverage limits.
- A finding is not automatically proof of an exploitable vulnerability.
- A scan with zero findings is not proof that a project is secure.
- AI-generated explanations can be incomplete or incorrect.
- AI availability depends on the configured provider, credentials, model access, quotas, and network conditions.
- AI is optional; provider failure should be treated separately from local scan results.
- Report content may contain sensitive file paths or evidence and must be reviewed before sharing.

## Installation and platform limitations

- The current release is distributed as a Windows ZIP asset.
- A dedicated installer has not been verified according to the supplied audit summary.
- Full manual GUI workflow validation is not recorded as complete.
- The documentation repository cannot inspect the binary ZIP's internal file list through the available GitHub text-file interface. Confirm the exact packaged contents and launch path on the downloaded build.
- The exact minimum Windows version and architecture support matrix are not specified in the release metadata. The maintainer's audit environment was Windows 10 build 19045; this alone does not establish support for every Windows version.

## Remaining audit follow-ups

1. Complete and record a full manual GUI click-through: launch, browse/select project, scan without AI, inspect findings, export all report formats, restart, and verify history.
2. Verify the exact ZIP contents and first-launch workflow on a clean Windows environment.
3. Resolve and recheck the remaining label-clarity issue.
4. Resolve and recheck the missing .gitignore entry in the application source/release workflow, ensuring that secrets, local data, and generated artifacts cannot accidentally enter a public package.

## Recommended beta precautions

- Start with a non-sensitive sample project.
- Verify the download checksum.
- Keep backups of important projects and reports.
- Do not share populated .env files, API keys, private code, or unredacted reports.
- Review AI data handling before enabling an external provider.
- Report reproducible errors with sanitized details.

## Scope

VibeGuard Checker is a developer-focused security configuration auditing assistant. It is not an antivirus, penetration-testing suite, automatic remediation engine, or guarantee of application security.
