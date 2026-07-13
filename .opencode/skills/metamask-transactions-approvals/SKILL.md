---
name: metamask-transactions-approvals
description: This skill should be used when testing MetaMask transactions, signatures, ERC-20 approvals, rejections, and gas confirmation flows in E2E tests.
license: MIT
---

# MetaMask Transactions & Approvals

## Mental model

1. dApp sends RPC (`eth_sendTransaction`, `eth_signTypedData_v4`, …)
2. MetaMask shows confirmation
3. User confirms/rejects
4. Provider promise resolves/rejects
5. dApp UI + chain state update

E2E must cover **steps 2–5**, not only the click that starts step 1.

## Transaction confirm / reject

```ts
// Synpress
await page.getByTestId('supply-button').click()
await metamask.confirmTransaction()
// negative
await metamask.rejectTransaction()
```

## ERC-20 allowances

Two-step DeFi pattern: approve then action.

```ts
await page.getByRole('button', { name: /Approve/i }).click()
await metamask.approveTokenPermission({ spendLimit: 'max' })
await page.getByRole('button', { name: /Supply/i }).click()
await metamask.confirmTransaction()
```

- Use `approveTokenPermission` for ERC-20 spend
- Use `confirmTransaction` for NFT approvals / generic txs
- Permit / Permit2 may be **signature** flows (`confirmSignature`) instead of approve txs

## Signatures

```ts
await metamask.confirmSignature()
await metamask.confirmSignatureWithRisk()
await metamask.rejectSignature()
```

Cover EIP-712 (Permit2, offline quotes) and `personal_sign` login if your app uses SIWE.

## Assertions after confirm

Don't stop at "button clicked":

```ts
await expect(page.getByTestId('tx-success')).toBeVisible()
// Optional chain assert with viem
const bal = await publicClient.getBalance({ address })
expect(bal).toBeLessThan(before)
```

## Failure modes to automate

| Scenario | How |
|----------|-----|
| User rejects tx | `rejectTransaction` |
| User rejects connect | cancel connect / mock `connectError` |
| Insufficient funds | drain account on Anvil or use empty imported key |
| Wrong network | stay on mainnet profile, expect switch prompt |
| Stale allowance | approve low spendLimit then attempt large swap |

## Gas

Local Anvil: cheap/instant — still confirm MetaMask gas UI doesn't block. Production-fork tests may need `gasSetting` overrides in Synpress.
