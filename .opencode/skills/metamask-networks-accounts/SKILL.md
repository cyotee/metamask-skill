---
name: metamask-networks-accounts
description: This skill should be used when testing MetaMask networks and accounts — add/switch chain, testnets, Anvil, multi-account, and dApp accountsChanged handling.
license: MIT
---

# MetaMask Networks & Accounts

## Local Anvil network

| Field | Value |
|-------|-------|
| Network name | Anvil / Localhost |
| RPC URL | `http://127.0.0.1:8545` |
| Chain ID | `31337` (Foundry default) |
| Currency | ETH |

Hardhat node typically uses the same `31337` / `8545` defaults.

## Programmatic (Synpress)

```ts
await metamask.addNetwork({
  name: 'Anvil',
  rpcUrl: 'http://127.0.0.1:8545',
  chainId: 31337,
  symbol: 'ETH',
})
await metamask.switchNetwork('Anvil', true)
```

## dApp-initiated prompts

When the app calls `wallet_addEthereumChain` / `wallet_switchEthereumChain`:

```ts
await metamask.approveNewNetwork()
await metamask.approveSwitchNetwork()
// or rejectNewNetwork / rejectSwitchNetwork
```

## Multi-account testing

```ts
await metamask.addNewAccount('Liquidator')
await metamask.switchAccount('Liquidator')
// OR import second Anvil private key
await metamask.importWalletFromPrivateKey(ANVIL_KEY_1)
```

**Critical:** switching account in MetaMask does **not** update the dApp unless it listens to `accountsChanged` / reconnects. Assert both:

1. Wallet shows new account
2. UI address / balances refresh

## Mock-connector multi-account

With Wagmi mock, pass multiple `accounts` or call `window._setupAccount` with another key — no extension account switch UI.

## Test network visibility

Enable "Show test networks" when selecting Sepolia etc.:

```ts
await metamask.openSettings()
// open appropriate sidebar menu, then:
await metamask.toggleShowTestNetworks()
```
