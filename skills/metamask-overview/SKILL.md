---
name: metamask-overview
description: This skill should be used when the user asks about MetaMask in testing or dApps — injected provider, window.ethereum, connection flow, or how MetaMask fits into Playwright/Synpress E2E.
license: MIT
---

# MetaMask Overview (for Testers & Devs)

MetaMask is a browser-extension wallet that injects an EIP-1193 provider (`window.ethereum`). dApps request accounts, signatures, chain switches, and transactions through that provider; MetaMask shows **user-facing confirmations**.

## Why it matters for E2E

| Layer | What to verify |
|-------|----------------|
| Provider | `eth_requestAccounts`, chain id, RPC errors |
| UX | Connect modal, account list, network add/switch |
| Tx | Gas, reject/confirm, stuck/pending states |
| Permissions | ERC-20 `approve` / Permit2 vs spend caps |
| Multi-account | `accountsChanged` handling in the dApp |

## Two automation strategies

1. **Real MetaMask (Synpress)** — drives the extension. Highest fidelity.
2. **Mock / injected provider (Wagmi mock)** — no extension. Fast, wallet-agnostic.

This plugin documents **wallet domain knowledge** shared by both strategies. Implementation details live in `synpress` and `defi-ui-testing`.

## Default local test identity

Anvil/Hardhat account #0 (public test key — never use on mainnet funds you care about):

- Address: `0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`
- Seed: `test test test test test test test test test test test junk`

## Skills in this plugin

- `metamask-extension-testing` — extension vs mock tradeoffs
- `metamask-networks-accounts` — chains, accounts, switching
- `metamask-transactions-approvals` — txs, signatures, token allowances

## Docs

- https://docs.metamask.io/
- https://eips.ethereum.org/EIPS/eip-1193
