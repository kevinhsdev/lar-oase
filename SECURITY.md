# Security policy

OASE · Lar stores health data about elderly residents, so security reports are taken seriously.

## Reporting a vulnerability

**Please report vulnerabilities privately**, using GitHub's
[private vulnerability reporting](https://github.com/kevinhsdev/lar-oase/security/advisories/new)
(the **Security** tab › **Report a vulnerability**). Do not open a public issue or PR for it.

Include what you found, the steps to reproduce it and the affected version (shown in the app and in `app/lib/versao.js`). You should get a first reply within a few days.

## Never publish real data

When reporting anything (security or not), **never include real resident data**: names, CPF numbers, phone numbers, photos, database files (`dados/`, `*.db`) or backups. Reproduce the problem with the built-in demo data instead.

## Supported versions

Only the latest version on the `main` branch receives fixes.
