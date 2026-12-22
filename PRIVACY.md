# Privacy and Data Handling — VibeGuard Checker Beta 4

Last reviewed: 22 December 2026

This notice summarises the documented data flows for the VibeGuard Checker 0.1.0-beta.4 desktop application and this GitHub repository. It is a plain-language product notice, not a legal guarantee or an independent network-traffic certification. The website feedback service is not live yet.

## 1. Static-only scanning

The static/rule-based scan path is designed to process supported inputs locally on the user's computer. A provider API key is not required for this scan path.

Local-first does not mean every optional feature is offline. Review the mode selected in the application.

## 2. Optional provider-assisted analysis

If the user configures and enables an optional LLM/provider-assisted path, selected finding context may be sent to the external provider selected by the user.

The provider handles that request under its own terms, data practices, retention policy and pricing. The precise content depends on the finding and selected application workflow.

Before enabling a provider:
- Review the provider's current privacy and data-use terms.
- Do not use confidential, customer, regulated or production data for initial beta testing.
- Use a non-sensitive sample first.
- Do not assume every secret or sensitive value will be detected or redacted.

## 3. Local data, history and reports

The application stores scan history, settings and generated reports locally according to the configured data location. Reports can include file paths, finding evidence and snippets from scanned files.

Treat reports as potentially sensitive:
- Review and redact before sharing.
- Never attach populated `.env` files or credentials to public issues.
- Do not upload private project archives or customer data.
- Keep access to local reports limited to people authorised to see them.

## 4. Website and GitHub feedback

The GitHub repository and issue tracker are public. Anything submitted as a GitHub issue or comment may be publicly visible. Do not include personal paths, email addresses, credentials, private source code or unredacted reports.

The separate VibeGuard website feedback service is not deployed yet. If it is later enabled, the live privacy notice must identify the hosting provider, fields collected, retention period, access controls and contact route before submissions are accepted.

## 5. Telemetry and network behavior

This notice does not make a blanket claim that the application has no network communication. Optional provider-assisted analysis intentionally sends selected context to the configured provider. Review the exact release and provider configuration.

## 6. Beta 1 archive notice

The legacy public Beta 1 archive is a captured local-testing workspace and contains historical local scan metadata and development files. It should not be redistributed. See [ARCHIVE-CONTENTS.md](ARCHIVE-CONTENTS.md).

## 7. User responsibilities

Only scan projects you own or are authorised to inspect. Follow your organisation's rules for source code and security findings. Do not submit secrets or confidential data through feedback channels.

This notice should be reviewed by the publisher and an authorised adult before unrestricted public distribution.
