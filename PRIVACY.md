# Privacy and Data Handling — VibeGuard Checker Beta

Last updated: 5 December 2026

This document describes the data-handling information currently published for VibeGuard Checker Beta 1. It is a practical beta notice, not a legal privacy guarantee. It is not an independent source-code or network-traffic audit.

## 1. Local rule-based scanning

The Beta 1 release description states that the core rule-based scanning process operates locally on the selected project.

The local scanning feature is designed to inspect files on the user's computer without requiring an AI API key.

Do not interpret "local-first" as a promise that every optional feature is offline or that no network communication ever occurs.

## 2. Optional AI provider requests

AI assistance is optional. When the user enables and configures an external AI provider, relevant finding context may be sent to that provider for explanation.

The AI provider receives and processes the request under its own terms, retention practices, and privacy policy. Provider usage may also incur charges or rate limits.

The exact request contents can depend on the finding and application version. Users should not assume that all sensitive content is always recognized or redacted.

Before enabling AI:
- Review the provider's current privacy and data-use terms.
- Avoid confidential, regulated, customer, or production data in early testing.
- Use a non-sensitive sample project first.
- Do not send full project archives to the provider as a substitute for the app's intended AI workflow.

## 3. API keys and credentials

Users must provide and protect their own provider credentials when configuring AI.

- Never post an API key in a public issue, discussion, screenshot, or chat.
- Never upload a populated .env file.
- Do not include credentials in a scan report or support attachment.
- If a credential is exposed, revoke it with the provider and create a replacement.

The app-local .env file stores credentials as plaintext on disk in this beta. Treat it like a password file.

The specific app-local .env included in the retained Beta 1 workspace archive contains a placeholder Groq key rather than a usable credential, based on the archive review. Do not infer from this that future copies of the file are safe to publish.

## 4. Reports and local history

The application provides report-generation and scan-history functionality according to the Beta 1 release description. Reports may contain file paths, finding evidence, and snippets of project content.

Treat reports as potentially sensitive:
- Review reports before sharing.
- Redact secrets and private paths.
- Do not attach an unredacted report to a public issue.
- Back up reports you need to retain.

Use the application's Reports/open/reveal controls to find the actual storage location. This documentation does not guess a fixed AppData path.

## 5. Important notice about the currently published ZIP

The existing public Beta 1 release asset is a snapshot of a local testing workspace, not a clean app-only package.

The archive review found saved scan-history metadata containing project names, absolute Windows folder paths, timestamps, scan summaries, and report paths. It also contains local Electron app-data/cache, temporary compile-cache files, npm cache, logs, and setup/audit notes with environment paths.

The app-local .env in that archive contains a placeholder Groq key, not a usable credential. A targeted check did not identify a live API key there; this is not a guarantee that every byte of the archive is free of sensitive information.

Because the repository and release are public, treat the embedded workspace metadata as disclosed. Do not redistribute the archive or use it where the recorded project names and paths are confidential. The binary asset is being retained unchanged, but that does not make it a clean public distribution.

See [ARCHIVE-CONTENTS.md](ARCHIVE-CONTENTS.md).

## 6. Telemetry and network behavior

This documentation does not make a blanket claim that the application sends no telemetry or that its only network traffic is AI-provider traffic.

For sensitive environments, test with a non-sensitive project and review the application's documented behavior before wider use.

## 7. User responsibilities

Only scan projects you own or have permission to inspect. Follow your employer's, customer's, or organization's rules for handling source code and security findings.

## 8. Changes

Data handling may change between beta versions. Review the documentation for the exact release you install.

For privacy-related questions, open a repository issue without including private source code, personal data, or secrets:
https://github.com/DEV9873737566/VibeGuard-Checker-Beta/issues