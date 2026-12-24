# Release Status — VibeGuard Checker

Last reviewed: 24 December 2026

## Current release: 0.1.0-beta.4

**Decision: FROZEN RELEASE CANDIDATE; CONTROLLED BETA DISTRIBUTION READY; UNRESTRICTED PUBLIC RELEASE NOT READY.**

Beta 4 engineering and reported Windows release acceptance are complete. The source and release binaries are frozen. The installer, portable executable and application executable are currently **NotSigned**.

### Beta 4 artifacts

| Artifact | Filename | Size | SHA-256 | Authenticode |
|---|---|---:|---|---|
| Source ZIP | `VibeGuard-Checker-Source-0.1.0-beta.4-Final.zip` | 9,996,107 bytes | `53F7B3FAFF2A25ABFA4AF70E785E0FB9441258676748F3506E098796B89C3EC7` | N/A |
| Windows installer | `VibeGuard Checker Setup 0.1.0-beta.4.exe` | 177,741,913 bytes | `93AAE8D567CFB508BEF96906078BC828A280182B00DE052C43CA87282C361CBE` | NotSigned |
| Single-file portable | `VibeGuard-Checker-0.1.0-beta.4-Portable.exe` | 177,488,433 bytes | `29E8D0BC0BE367DD56DEBD3FC15F81E13569E7E741BD7BCCD641089E825E06E3` | NotSigned |
| Unpacked application | `VibeGuard Checker.exe` | 250,932,224 bytes | `B087372EA25384E496D36B608B6FA51FF408D58A0DDD4D0622A66269AE16EB3A` | NotSigned |

The source ZIP and handoff archive are source/evidence packages. They are not the Windows installer.

### Verification recorded for Beta 4

- Automated suite: 102 tests, 0 failures, 2 skipped in the non-elevated freeze session; the operator separately reported the elevated symlink run as 18 PASS / 0 FAIL / 0 BLOCKED.
- `npm run check`: passed.
- `npm audit`: 0 vulnerabilities in the recorded freeze run.
- NVIDIA SkillSpector upstream: 638/638 files preserved.
- Source manifest: 758/758 verified.
- NSIS installation acceptance: 16/16 items passed, including custom-path install, launch, bundled-engine health, two controlled scans, report persistence, uninstall, reinstall and Beta 3-to-Beta 4 install-over upgrade.
- Portable behavior and data isolation were tested.
- The release source and binaries were frozen; no rebuild was needed because the shipped tree matched the verified source package.

Read the final release evidence and known limitations before distributing the beta.

## Distribution decision

### Controlled beta

Controlled beta distribution is ready for selected testers using the exact installer artifact and hash listed above. The unsigned status must be disclosed before a tester downloads anything. Do not ask testers to turn off SmartScreen, Defender, UAC or other Windows protections. A tester who is uncomfortable with the warning should stop.

### Unrestricted public release

**Not ready.** A publisher-owned code-signing certificate and signed, timestamped binaries are still required. After signing, calculate new SHA-256 values, verify Authenticode and RFC 3161 timestamping, and repeat the release freeze checks. The unsigned hashes above must not be reused for a signed binary.

## Historical Beta 1 release

The [Beta 1 release](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/releases/tag/VibeGuard-Checker-Beta1) and tag are retained as historical records. On 24 December 2026, the user-uploaded `VibeGuard-Checker-Beta.1.zip` workspace snapshot (252,067,469 bytes; SHA-256 `6678d6e23654f2775ae143c047943cfcc236a280f315537bc65d7f1fcef76d2a`) was removed from the release's public assets. It contained captured local metadata and an end-of-support Electron 32.3.3 runtime and must not be redistributed.

GitHub continues to display automatically generated `Source code (zip)` and `Source code (tar.gz)` archives for the tag. These are generated from the Git tree and are not the removed user-uploaded workspace ZIP. The Beta 1 tag's tree contains only `README.md`; it does not contain the VibeGuard desktop application source. Beta 1 is not the current download.

## Before any public launch

1. Obtain publisher-owned signing credentials through an authorised adult/publisher.
2. Sign the installer, portable executable and application executable using the documented publisher workflow.
3. Verify signatures and trusted RFC 3161 timestamps with Windows Authenticode tools.
4. Recalculate and publish new hashes.
5. Re-run the release integrity and Windows smoke tests on the signed artifacts.
6. Have the privacy notice, beta terms, support contact and public download page reviewed.
7. Publish a new prerelease only after the above gates pass.

No binary signing is claimed by this repository update.
