# Contributing to NovaEvents API

Thanks for considering a contribution. This guide covers everything you need to go from zero to a merged PR.

## What this project is

NovaEvents API is the off-chain layer for the NovaEvents platform — an Express/TypeScript server that sits on top of the Soroban smart contract and provides faster queries, event-driven notifications, and services that can't run on-chain.

If you haven't read the README, do that first. It explains the architecture, available endpoints, and the relationship between this API and the on-chain contract.

## Before you start

Browse the open issues. Each issue has clear acceptance criteria that define what "done" looks like. Pick one, leave a comment so others know it's being worked on, and only then start writing code.

If you want to work on something that isn't in the issues, open an issue first and describe what you'd like to build. Don't spend time writing code for a change that hasn't been discussed.

## Prerequisites

- [Node.js](https://nodejs.org/) 20 or later
- npm (comes with Node.js)
- A funded Stellar testnet account if you need to call write endpoints manually

## Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Set up your environment

Copy the example file and fill in your values:

```bash
cp .env.example .env
```

Open `.env` and set the following variables:

| Variable | Description | Default / Example |
|---|---|---|
| `PORT` | Port the API listens on | `3001` |
| `STELLAR_RPC_URL` | Soroban RPC endpoint | `https://soroban-testnet.stellar.org` |
| `NOVA_EVENTS_CONTRACT_ID` | Deployed NovaEvents contract address | see `.env.example` |
| `USDC_CONTRACT_ID` | Testnet USDC token contract address | see `.env.example` |
| `CORS_ORIGIN` | Allowed CORS origin(s), comma-separated | `http://localhost:3000` |

> `.env` is gitignored and must never be committed. `.env.example` is the committed reference — keep it up to date when you add new variables.

### 3. Run in development mode

```bash
npm run dev
```

The API starts at `http://localhost:3001`. The dev server uses `ts-node-dev` and restarts automatically on file changes.

Verify it's running:

```bash
curl http://localhost:3001/health
```

You should get a JSON response with server uptime and contract info.

## Running tests

```bash
npm test
```

All tests must pass before you open a PR. If you add a new route or modify existing behaviour, add or update the corresponding tests.

> A test framework will be wired up as part of the testing infrastructure issue. Until then, manually verify your changes against the running dev server using the endpoints listed in the README.

## Building for production

```bash
npm run build
```

This runs the TypeScript compiler (`tsc`) and writes compiled output to `dist/`. The build **must succeed with zero errors** before you open a PR. A failing build will block CI.

To verify the compiled output starts correctly:

```bash
npm start
```

## Making a contribution

1. Fork the repository and create a branch named after the issue: `feature/index-events` or `fix/timeout-handling`.
2. Write your code. Keep changes focused — don't refactor unrelated things in the same PR.
3. Add or update tests for any behaviour you change.
4. Run `npm test` — all tests must pass.
5. Run `npm run build` — the build must succeed with zero TypeScript errors.
6. Open a pull request against `main`. Fill in the PR description: what changed, why, and how you tested it.

## Code standards

- **Language:** TypeScript. No plain `.js` files in `src/`.
- **Imports:** use named imports; avoid default-exporting raw values.
- **Environment:** never hard-code secrets or contract IDs — read them from `process.env` using the variables documented in `.env.example`.
- **Error handling:** always handle promise rejections; don't let unhandled errors crash the process.
- **Rate limiting and security:** the existing `helmet` and `express-rate-limit` middleware must stay in place. New routes must be registered through the router, not bolted directly onto `app`.
- **Comments:** only add a comment when the *why* is non-obvious. Don't describe what the code does — the code does that.

## AI-assisted contributions

You may use AI tools to help write or understand code. However:

- You are responsible for every line you submit. Review and understand all AI-generated code before including it in a PR.
- Submitting unreviewed AI output — code you can't explain or defend — is grounds for a flag under the GrantFox quality policy.
- If a reviewer asks you to explain a section of your PR, you should be able to do so.

## Questions

Open an issue or leave a comment on the relevant issue thread. Don't open a PR without prior discussion for anything beyond a small, clearly scoped bug fix.

## Related repos

- [NovaEvents contract](https://github.com/NovaFest-Labs/NovaEvents) — Soroban smart contract (Rust)
- [NovaEvents App](https://github.com/NovaFest-Labs/NovaEvents-app) — frontend (Next.js)
