# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

paired.exchange is a permissionless token launchpad on Robinhood Chain (chain ID 4663). It launches fixed-supply coins whose bonding curves are quoted in tokenized stocks, and it ships a remote MCP server so an assistant can plan a launch that a person signs.

- Live site: https://paired.exchange (returned HTTP 404 on 2026-12-10; deploy details in `docs/deploy.md`)
- Source: https://github.com/nirholas/paired.exchange
- License: Apache-2.0

## Repository layout

- `contracts/`: Solidity, Foundry, no dependencies. `PairedLaunchpad.sol` (factory, curves, fees, claims) and `PairedToken.sol` (fixed-supply ERC-20, no admin). Tests in `contracts/test/`.
- `apps/web/`: React, Vite, Tailwind, wagmi. Pages: Home, Explore, Launch, Token, Portfolio, Docs.
- `apps/api/`: Node server for artwork and descriptor hosting, chain reads and the MCP endpoint (`src/mcp.js`, eight tools). Tests in `apps/api/test/`.
- `packages/sdk/`: TypeScript SDK (chain and stock registry). `packages/mcp/`: `paired-mcp`, the stdio bridge.
- `plugins/paired-exchange/`: Claude Code plugin skills. `server.json`: MCP registry manifest.
- `docs/`: `deploy.md` and `research/launchpads.md`. `ROADMAP.md`: planned work.

## Setup

```bash
npm install
cd contracts && forge install foundry-rs/forge-std --no-git   # once, for forge test
```

Node.js 22.20+ (or 24.5+) and Foundry are required. The API needs `PAIRED_LAUNCHPAD`, the web app needs `VITE_LAUNCHPAD` (a deployed launchpad address).

## Commands

| Task | Command |
|---|---|
| dev | `npm run dev` |
| build | `npm run build` |
| test | `npm test` |
| typecheck | `npm run typecheck` |
| contract tests | `npm run contracts:test` |
| build image | `docker build .` |

Run the test and lint commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- This is a monorepo (`workspaces` in `package.json`); run scripts from the root unless a package README says otherwise.
- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- The token contract must stay admin-free (no mint, owner, pause, blacklist or upgrade), and the launchpad swap fee cap (500 bps) is enforced in code. Do not weaken either without an explicit owner decision.
- The MCP `plan_launch` flow never holds a key that can spend; the user signs. Keep it that way.
- Metadata and image URLs are committed on chain at launch, so the Cloud Run hostname they point at must not change (see `docs/deploy.md`).
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/paired.exchange/issues
- Questions and ideas: https://github.com/nirholas/paired.exchange/discussions
- Security issues: report privately at https://github.com/nirholas/paired.exchange/security/advisories/new, never in a public issue.
