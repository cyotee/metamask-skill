---
name: metamask-extension-testing
description: This skill should be used when deciding how to test MetaMask integration — real extension automation vs mock provider, flaky UX, and CI constraints.
license: MIT
---

# Testing with the MetaMask Extension

## Real extension path

**Tooling:** Synpress + Playwright (Chromium) + cached wallet setup.

**Pros**

- Validates true connect / approve / sign UX
- Catches MetaMask version regressions that affect your dApp
- Exercises network add/switch prompts from the wallet side

**Cons**

- Slower; Chromium-centric
- Sensitive to MetaMask UI changes (Synpress absorbs most selectors)
- Extension + dApp multi-page screenshots/debug complexity

## Mock provider path

**Tooling:** Playwright + Wagmi `mock` connector (or custom EIP-1193 mock).

**Pros**

- Fast, parallel-friendly, fewer moving parts
- Programmatic failures via mock `features`
- Impersonate addresses without importing keys into an extension

**Cons**

- Does not prove MetaMask UI compatibility
- Won't catch extension-only permission quirks

## Recommended matrix

| Suite | When | Stack |
|-------|------|-------|
| PR / local | Every change | Playwright + Wagmi mock + Anvil |
| Nightly / release | Pre-deploy | Synpress + MetaMask + Anvil |
| Manual exploratory | Design review | MetaMask + Anvil accounts imported |

## Manual import of Anvil key (exploratory)

1. Run `anvil` and copy a listed private key
2. MetaMask → Import account → paste key
3. Add network RPC `http://127.0.0.1:8545`, chain id `31337`
4. Connect dApp pointed at local RPC

## Flakiness checklist

- Wait for dApp button enabled after `connectToDapp`
- Don't race `confirmTransaction` before notification page exists
- Stabilize gas (Anvil instant mine / fixed base fee)
- Snapshot Anvil when using time-dependent MetaMask-displayed data
