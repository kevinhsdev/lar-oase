# Contributing to OASE · Lar

Thanks for your interest! Fixes, accessibility improvements, translations, new modules and reviews of the care rules are all welcome.

## How to contribute

1. **Fork** the repository and create a branch: `git checkout -b my-improvement`.
2. Make your change. The project has **no npm dependencies** (plain Node.js 22+, built-in `node:sqlite`, framework-free HTML/CSS/JS). Please keep it that way.
3. **Run the automated test** before opening a PR. It must finish without errors:

   ```bash
   node ferramentas/testar-telas.mjs
   ```

   It starts a temporary server with a throwaway database and opens every screen in a headless Microsoft Edge. New screens must be added to the `TELAS` list in that file.
4. Open a **Pull Request** describing what changed, why, and how to test it.

[`HANDOFF.md`](HANDOFF.md) (in Portuguese) explains the architecture and the steps to create a module.

## Use only fictional data

This system handles health data protected by Brazil's LGPD. **Never** put real people's data in commits, issues, PRs or screenshots: no names, national ID numbers (CPF), phone numbers, photos, databases (`dados/`, `*.db`) or backups. Use the built-in demo data (**Configurações › Geral › Carregar a demonstração**) instead.

## Security issues

Please do not open public issues for vulnerabilities. See [`SECURITY.md`](SECURITY.md).
