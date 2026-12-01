# Security Policy

This policy applies to all repositories in the vantage6 organization, unless a
repository has its own `SECURITY.md`.

## Supported Versions

Security fixes are provided for the following versions of the vantage6
platform:

| Version | Supported          |
| ------- | ------------------ |
| 5.x.y   | :white_check_mark: |
| 4.x.y   | :white_check_mark: |
| < 4.0.0 | :x:                |

For other repositories, such as algorithms and tooling, only the latest
release is supported.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues,
discussions or pull requests.**

Instead, report them privately in one of the following ways:

- **GitHub (preferred):** go to the **Security** tab of the affected
  repository and click **Report a vulnerability**.
- **Email:** send your report to vantage6@iknl.nl.

Please include as much of the following as you can:

- The affected repository, component (e.g. server, node, UI, algorithm) and
  version
- A description of the vulnerability and its potential impact
- Steps to reproduce, or a proof of concept
- Any suggested mitigation or fix

## What to Expect

- You will receive a response from us within 72 hours.
- We will keep you informed while we investigate and work on a fix.
- If the issue is confirmed, we will release a patch as soon as possible and
  let you know when it is released.
- With your permission, we will credit you in the security advisory.
