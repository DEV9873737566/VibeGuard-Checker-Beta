# VibeGuard Checker

**A Windows desktop security-configuration auditor for supported AI-agent skill folders and MCP Registry reports.**

[Release status](RELEASE-STATUS.md) · [Beta 4 notes](BETA4-RELEASE-NOTES.md) · [Installation](Installation.txt) · [Known limitations](KNOWN-LIMITATIONS.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Feedback](BETA-FEEDBACK.md)

> **Current status: Beta 4 is frozen and available for controlled beta distribution only. The Windows binaries are unsigned. Public self-service downloads are not open yet.**

## What is VibeGuard?

VibeGuard Checker helps developers inspect supported AI-agent skill inputs and MCP Registry JSON reports for security-related configuration risks. It presents findings, evidence, severity, scan coverage and report output so developers can investigate potential issues.

The static/rule-based scan path works locally and does not require an AI provider key. Optional provider-assisted explanations can send selected finding context to the provider configured by the user.

VibeGuard is an independent project. It is not an NVIDIA product. The application integrates the NVIDIA SkillSpector engine and preserves its upstream notices.

## Current release

| Item | Beta 4 |
|---|---|
| Version | `0.1.0-beta.4` |
| Status | Frozen release candidate; controlled beta only |
| Electron | `45.8.2` |
| Windows installer | `VibeGuard Checker Setup 0.1.0-beta.4.exe` |
| Installer size | 177,741,913 bytes (about 169.53 MiB) |
| Installer SHA-256 | `93AAE8D567CFB508BEF96906078BC828A280182B00DE052C43CA87282C361CBE` |
| Authenticode | **NotSigned** |
| Public download | **Closed pending publisher code signing** |

The Beta 4 installer is not attached to a public release yet. Approved testers should use only the installer shared through the controlled beta process and verify its SHA-256 before running it. Do not disable SmartScreen, Defender or other Windows protections.

See [Beta 4 release notes](BETA4-RELEASE-NOTES.md), [installation notes](Installation.txt) and [release status](RELEASE-STATUS.md).

## Main capabilities

- Supported AI-agent skill-folder scanning.
- MCP Registry JSON report inspection.
- Findings with severity, evidence and location details where available.
- Grouping, search, filtering and scan history.
- JSON/Markdown reporting where supported by the installed build.
- Optional AI-assisted explanations; static scanning does not require a provider key.
- Local-first processing for the static-only scan path.

Capabilities depend on the selected input type and scan mode. VibeGuard is not a general-purpose antivirus or a guarantee that a project is secure.

## Verification summary

The frozen Beta 4 release record reports:

- Automated suite: 102 tests, 0 failures; 2 platform-dependent tests were skipped in the non-elevated run and separately exercised in the operator's elevated run.
- Elevated symbolic-link / reparse-point checks: 18 passed, 0 failed, 0 blocked (operator-run evidence).
- NSIS installer acceptance: 16/16 items passed, including install, launch, controlled scans, uninstall, reinstall and Beta 3-to-Beta 4 upgrade.
- Dependency audit: 0 vulnerabilities in the recorded freeze run.
- NVIDIA upstream source: 638/638 files preserved.
- Source manifest: 758/758 files verified.

These are release-specific test results, not a security certification. See the detailed reports in the maintainer's release evidence package.

## Download access

**Public download is currently closed.** The Beta 4 installer is unsigned, so Windows may display an unknown-publisher / SmartScreen warning. A matching SHA-256 confirms that a downloaded file matches the published release record; it does not prove that software is malware-free or bug-free.

The [Beta 1 GitHub release](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/releases/tag/VibeGuard-Checker-Beta1) is retained as a historical record only. Its legacy user-uploaded workspace ZIP has been removed from public downloads because it contained captured local workspace metadata and an end-of-support Electron 32.3.3 runtime. **Do not use or redistribute copies of that legacy workspace archive.** GitHub may still show automatically generated source archives for the tag; those are repository snapshots, not the removed desktop application package. The Beta 1 tag's repository tree contains only a README file, not the VibeGuard desktop application source. See [ARCHIVE-CONTENTS.md](ARCHIVE-CONTENTS.md).

## Documentation

- [Beta 4 release notes](BETA4-RELEASE-NOTES.md)
- [Installation and first scan](Installation.txt)
- [Release status](RELEASE-STATUS.md)
- [Known limitations](KNOWN-LIMITATIONS.md)
- [Privacy and data handling](PRIVACY.md)
- [Security reporting](SECURITY.md)
- [Beta feedback guide](BETA-FEEDBACK.md)
- [Beta 4 checksums](BETA4-SHA256SUMS.txt)
- [Legacy Beta 1 archive contents](ARCHIVE-CONTENTS.md)

## Report a bug or share feedback

Use [GitHub Issues](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/issues/new/choose) for non-sensitive, reproducible reports. Never post API keys, passwords, populated `.env` files, private source code, customer data, personal paths or unredacted scan reports. The website feedback inbox is not live yet.

## Project boundaries

- Automated findings can contain false positives and false negatives.
- A finding is not automatically proof of exploitability.
- A scan with zero findings is not proof that a project is secure.
- Optional LLM assistance may send selected finding context to an external provider.
- Large scans can take time and may hit configured timeouts.
- Storage migration is not fully atomic in every crash scenario.
- The binaries are unsigned; code signing remains a release requirement.

VibeGuard should help developers investigate security configuration. It must not be advertised as virus-free, bug-free, certified or guaranteed safe.
