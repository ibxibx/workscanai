# Security Policy

WorkScanAI processes workflow descriptions, uploaded documents and email
addresses used for sign-in. Keeping that data private and keeping the AI
analysis inside its limits matters most. If you find a way around either,
please tell us privately first.

## Reporting a vulnerability

Please do **not** report security vulnerabilities in public GitHub issues.

Report privately through **GitHub private vulnerability reporting**: the
repository's **Security** tab → **Report a vulnerability**. If that is not
available, use the contact on [ianworks.dev](https://ianworks.dev) and ask
for a private channel; do not include details in the first message.

Please include:

- the affected route, page or component
- impact and an attack scenario
- reproduction steps, and a proof of concept if it is safe to share
- any suggested fix

We aim to acknowledge reports within five business days.

## What counts as a vulnerability

- Reading or changing another user's workflows, reports or account
- Bypassing OTP sign-in, its brute-force lock, or admin authentication
- Bypassing rate limits or quotas in a way that costs real money
- Prompt injection that makes the analyzer leak data, call tools or render
  untrusted content as active HTML/JS
- Leaking API keys, secrets or personal data in responses, logs or analytics

## Out of scope

- Findings that need a compromised device or browser
- Missing security headers with no demonstrated impact
- Denial of service through sheer request volume against the free tier
