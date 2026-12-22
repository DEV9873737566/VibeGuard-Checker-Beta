# Beta 4 Tester Feedback Guide

Thank you for helping evaluate VibeGuard Checker 0.1.0-beta.4.

**Distribution status:** controlled beta only. The Windows binaries are unsigned. Only use an installer shared through the approved controlled beta process. Do not disable SmartScreen, Defender, UAC or other Windows protections. If Windows blocks the application or you are uncomfortable with the unsigned warning, stop and report the issue instead of bypassing the warning.

## Before testing

- Use a Windows PC and a non-sensitive sample project that you own or are authorised to inspect.
- Verify the installer SHA-256 against the value supplied by the maintainer.
- Do not use private production repositories, customer code or confidential data for initial testing.
- Keep optional LLM/provider assistance disabled for the first scan.
- Review [PRIVACY.md](PRIVACY.md) and [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md).

## Suggested test sequence

1. Record Windows version and VibeGuard version.
2. Install the approved Beta 4 installer to a normal or disposable test location.
3. Launch the application and confirm that the bundled engine becomes ready.
4. Scan a small, non-sensitive supported skill folder.
5. If applicable, test an MCP Registry JSON report.
6. Review findings, evidence, severity, search, filters and grouping.
7. Export/open supported JSON or Markdown reports.
8. Restart the application and verify scan history.
9. Test a second benign sample and compare behavior.
10. Uninstall only if you are using a disposable test installation and understand where application data is stored.

Do not enable external AI on confidential material. Do not change Windows security settings to force an unsigned build to run.

## Feedback questions

- Windows version/build:
- VibeGuard version:
- Installer SHA-256 verified? (Yes/No)
- Did installation complete?
- Did the application launch?
- Did the bundled engine become ready?
- What input type did you scan? (Do not include private paths.)
- Did the scan complete or time out?
- Were findings and evidence understandable?
- Did search, filters, grouping and pagination behave correctly?
- Did reports open?
- Did history remain after restarting?
- Did the app crash, freeze or show an error?
- Steps to reproduce:
- Expected behavior:
- Actual behavior:
- What should be improved first?

## Reporting

Use [GitHub Issues](https://github.com/DEV9873737566/VibeGuard-Checker-Beta/issues/new/choose) for non-sensitive reproducible bugs and suggestions. GitHub issues are public.

Never send:
- API keys, passwords or access tokens.
- Populated `.env` files.
- Private source code or project archives.
- Customer data.
- Unredacted scan reports.
- Screenshots exposing personal paths, usernames or account details.

Share only sanitized error messages and the minimum evidence needed to reproduce a problem.
