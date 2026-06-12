# Lumex

> Open-source middleware bridge connecting Stellar Anchor Platform to MetaTrader 4/5

Lumex enables seamless cross-border payments by bridging the Stellar blockchain with traditional forex infrastructure. Built for the [Stellar Wave Programme](https://drips.network/wave/stellar/repos).

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    lumex-dashboard                       │
│              React/Vite Frontend (TypeScript)            │
│         https://github.com/lumex-onchain/lumex-dashboard │
└──────────────────────┬──────────────────────────────────┘
                       │ REST API
┌──────────────────────▼──────────────────────────────────┐
│                    lumex-platform                        │
│         Backend Services (Node.js / TypeScript)          │
│        https://github.com/lumex-onchain/lumex-platform   │
│                                                          │
│  ┌─────────────────────┐  ┌──────────────────────────┐  │
│  │ anchor-business-    │  │      bridge-core          │  │
│  │ server              │  │  (deposits, withdrawals,  │  │
│  │ (SEP-12, SEP-38)    │  │   MT4 integration)        │  │
│  └─────────────────────┘  └──────────────────────────┘  │
│  ┌──────────┐ ┌──────────────────┐ ┌──────────────────┐ │
│  │  shared  │ │  compliance-sdk  │ │ corridor-configs  │ │
│  └──────────┘ └──────────────────┘ └──────────────────┘ │
└──────────────────────┬──────────────────────────────────┘
                       │ Soroban
┌──────────────────────▼──────────────────────────────────┐
│                   lumex-contracts                        │
│            Soroban Smart Contracts (Rust)                │
│       https://github.com/lumex-onchain/lumex-contracts   │
│                                                          │
│   escrow · risk · multisig · dual-ledger                 │
└─────────────────────────────────────────────────────────┘

             @lumex/sdk (TypeScript Client SDK)
         https://github.com/lumex-onchain/lumex-sdk
```

---

## Repositories

| Repository | Description | Stack |
|------------|-------------|-------|
| [lumex-platform](https://github.com/lumex-onchain/lumex-platform) | Backend services — SEP-12 KYC, SEP-38 quotes, MT4 bridge, compliance | Node.js · TypeScript · Express · PostgreSQL |
| [lumex-contracts](https://github.com/lumex-onchain/lumex-contracts) | Soroban smart contracts for escrow, risk, multisig, and dual-ledger settlement | Rust · Soroban SDK |
| [lumex-dashboard](https://github.com/lumex-onchain/lumex-dashboard) | React frontend for deposits, withdrawals, copy trading, and ZK settlement | React 18 · Vite · TypeScript |
| [lumex-sdk](https://github.com/lumex-onchain/lumex-sdk) | TypeScript client SDK for interacting with lumex-platform APIs | TypeScript · GitHub Packages |

---

## Getting Started

Each repository has its own setup guide. Start with the one relevant to your contribution:

- **Backend / API work** → [lumex-platform](https://github.com/lumex-onchain/lumex-platform)
- **Smart contract work** → [lumex-contracts](https://github.com/lumex-onchain/lumex-contracts)
- **Frontend work** → [lumex-dashboard](https://github.com/lumex-onchain/lumex-dashboard)
- **SDK / integrations** → [lumex-sdk](https://github.com/lumex-onchain/lumex-sdk)

### Shared Package

Internal TypeScript types and utilities are published as `@lumex/shared` on GitHub Packages. Repos that consume it require a `.npmrc`:

```
@lumex:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=YOUR_GITHUB_TOKEN
```

Generate a token with `read:packages` scope at GitHub → Settings → Developer settings → Personal access tokens.

---

## Wave Programme

All repositories in this organization participate in the [Stellar Wave Programme](https://drips.network/wave/stellar/repos).

Look for issues labeled `wave:high`, `wave:medium`, `wave:trivial`, and `good-first-issue` across the repositories for bounty-eligible work.

---

## Contributing

Each repository has its own `CONTRIBUTING.md`. In general:

1. Find an issue labeled `good-first-issue` or `wave:*`
2. Fork the relevant repository
3. Create a branch and make your changes
4. Open a PR referencing the issue

For changes that span multiple repositories, open PRs in each and cross-reference them.

---

## License

MIT © 2026 Lumex Contributors
