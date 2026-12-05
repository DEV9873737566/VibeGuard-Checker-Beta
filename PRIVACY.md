# Privacy and Data Handling — VibeGuard Checker Beta

Last updated: 5 December 2026

This document describes the data-handling information currently published for VibeGuard Checker Beta 1. It is a practical beta notice, not a legal privacy guarantee. The application source code is not hosted in this documentation repository, so this document does not claim to be an independent source-code or network-traffic audit.

## 1. Local rule-based scanning

The Beta 1 release description states that the core rule-based scanning process operates locally on the selected project.

This means the local scanning feature is designed to inspect files on the user's computer without requiring an AI API key.

Do not interpret "local-first" as a promise that every optional feature is offline or that no network communication ever occurs.

## 2. Optional AI provider requests

AI assistance is optional. When the user enables and configures an external AI provider, relevant finding context may be sent to that provider for explanation.

The AI provider receives and processes the request under its own terms, retention practices, and privacy policy. Provider usage may also incur charges or rate limits.

The exact request contents can depend on the finding and application version. Users should not assume that all sensitive content is always recognized or redacted.

Before enabling AI:
- Review the provider's current privacy and data-use terms.
- Avoid using confidential, regulated, customer, or production data in early testing.
- Use a non-sensitive sample project first.
- Do not send full project archives to the provider as a substitute for the app's intended AI workflow.

## 3. API keys and credentials

Users must provide and protect their own provider credentials when configuring AI.

- Never post an API key in a public issue, discussion, screenshot, or chat.
- Never upload a populated .env file.
- Do not include credentials in a scan report or support attachment.
- If a credential is exposed, revoke it with the provider and create a replacement.

The exact configuration variables and file location must be taken from the matching Beta 1 package instructions or configuration example. Do not guess environment variable names.

## 4. Reports and local history

The application provides report-generation and scan-history functionality according to the Beta 1 release description. Reports may contain file paths, finding evidence, and snippets of project content.

Treat reports as potentially sensitive:
- Review reports before sharing.
- Redact secrets and private paths.
- Do not attach an unredacted report to a public issue.
- Back up reports you need to retain.

Use the application's Reports/open/reveal controls to find the actual storage location. This documentation does not publish an unverified fixed AppData path.

## 5. Telemetry and network behavior

This documentation repository does not contain the application source code or a network-capture report. Therefore, it does not make a blanket claim that the application sends no telemetry or that its only network traffic is AI-provider traffic.

For sensitive environments, test the app with a non-sensitive project and review the application's documented behavior before wider use.

## 6. User responsibilities

Only scan projects you own or have permission to inspect. Follow your employer's, customer's, or organization's rules for handling source code and security findings.

## 7. Changes

Data handling may change between beta versions. Review the documentation for the exact release you install.

For privacy-related questions, open a repository issue without including private source code, personal data, or secrets:
https://github.com/DEV9873737566/VibeGuard-Checker-Beta/issues
