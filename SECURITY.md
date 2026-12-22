# Security Policy — VibeGuard Checker

Thank you for helping keep VibeGuard Checker and its users safe.

## Current release

The current frozen release candidate is **VibeGuard Checker 0.1.0-beta.4**.

The Windows installer, portable executable and application executable are currently **unsigned**. Controlled beta access only; unrestricted public release is not approved.

## Reporting a vulnerability

Please do not publish exploitable details, real credentials, personal data, private source code or sensitive scan reports in a public issue.

If GitHub private vulnerability reporting is enabled for this repository, use the **Security** tab and choose **Report a vulnerability**.

If private reporting is unavailable, open a minimal public issue asking for a private reporting channel. Do not include reproduction details or proof-of-concept code in that request. The maintainer will coordinate a suitable private contact route.

## What to include in a private report

- A concise description of the suspected vulnerability.
- The affected VibeGuard version and Windows version.
- Safe reproduction steps using a non-sensitive fixture.
- Expected and actual behavior.
- Security impact and relevant sanitized logs.

## What not to include

- API keys, passwords, access tokens or populated `.env` files.
- Private repositories, full project archives or customer data.
- Unredacted scan reports containing secrets.
- Personal information not required to reproduce the issue.

## Responsible testing

Only test systems, repositories and data that you own or are explicitly authorised to assess. Do not use VibeGuard to access data or systems without permission.

VibeGuard findings are indicators for investigation, not a guarantee of exploitability or proof that a project is secure.
