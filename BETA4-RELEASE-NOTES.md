# VibeGuard Checker 0.1.0-beta.4

**Release channel:** Frozen controlled beta  
**Release date:** 22 December 2026  
**Public self-service downloads:** Closed  
**Authenticode:** NotSigned

## Highlights

- Electron upgraded to 45.8.2.
- Original NVIDIA SkillSpector 2.14.0 scanner engine preserved.
- Findings views support search, filtering, grouping, pagination and expanded evidence.
- Scan history, JSON/Markdown reporting and storage migration workflows tested.
- Electron security boundaries, IPC, preload and content-security policy reviewed.
- Local-first static scanning; optional provider-assisted analysis remains opt-in.

## Release verification recorded

- 102 automated tests; zero failures. Two environment-dependent tests were skipped in the non-elevated run and separately exercised by the operator in an elevated session.
- Elevated symbolic-link and NTFS reparse-point checks: 18 PASS, 0 FAIL, 0 BLOCKED (operator-run result).
- NSIS installer acceptance: 16/16 items passed, including fresh install, launch, bundled engine health, controlled scans, report persistence, uninstall, reinstall and Beta 3-to-Beta 4 upgrade.
- npm audit: 0 vulnerabilities in the recorded freeze run.
- NVIDIA upstream files: 638/638 preserved.
- Source manifest: 758/758 verified.

These results are specific to the tested environment and are not a security certification or a guarantee that no bugs exist.

## Windows installer

- Filename: `VibeGuard Checker Setup 0.1.0-beta.4.exe`
- Size: 177,741,913 bytes (about 169.53 MiB)
- SHA-256: `93AAE8D567CFB508BEF96906078BC828A280182B00DE052C43CA87282C361CBE`
- Authenticode: **NotSigned**

The installer is not attached as a public download. Only distribute it through a controlled beta process after verifying its hash. Do not ask testers to disable SmartScreen or antivirus protection.

## Portable build

- Filename: `VibeGuard-Checker-0.1.0-beta.4-Portable.exe`
- Size: 177,488,433 bytes
- SHA-256: `29E8D0BC0BE367DD56DEBD3FC15F81E13569E7E741BD7BCCD641089E825E06E3`
- Authenticode: **NotSigned**

## Known limitations

- Findings may include false positives and false negatives.
- A scan with zero findings does not prove that a project is secure.
- Optional LLM analysis may send selected finding context to the configured provider.
- Large scans can hit timeouts.
- Storage migration is not fully atomic under every crash scenario.
- The single-file portable requires significant temporary disk space and can start slowly.
- Chromium cache artifacts may remain in the default %APPDATA% location when application data is redirected.
- The binaries are unsigned.

## Distribution decision

Beta 4 is ready for controlled beta distribution with an explicit unsigned-binary notice. Unrestricted public release remains pending publisher-owned code signing, timestamping, and final hash re-verification.
