# Wrapped PC (WPC)

**ERC-20 wrapped version of Pentagon Chain gas token**

---

## Overview

WPC is the wrapped ERC-20 version of PC (Pentagon Chain's native gas token). Enables PC to be used in DeFi protocols, bridges, and smart contracts that require ERC-20 compatibility.

---

## Token Details

| Property | Value |
|----------|-------|
| Name | Wrapped PC |
| Symbol | WPC |
| Decimals | 18 |
| Network | Pentagon Chain (3344) |
| Ratio | 1 WPC = 1 PC |

---

## Contract

**Source:** [WPC.sol](./WPC.sol)

---

## ABI

```json
[
  {"inputs":[],"name":"deposit","outputs":[],"stateMutability":"payable","type":"function"},
  {"inputs":[{"name":"wad","type":"uint256"}],"name":"withdraw","outputs":[],"stateMutability":"nonpayable","type":"function"},
  {"inputs":[],"name":"totalSupply","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},
  {"inputs":[{"name":"guy","type":"address"},{"name":"wad","type":"uint256"}],"name":"approve","outputs":[{"name":"","type":"bool"}],"stateMutability":"nonpayable","type":"function"},
  {"inputs":[{"name":"dst","type":"address"},{"name":"wad","type":"uint256"}],"name":"transfer","outputs":[{"name":"","type":"bool"}],"stateMutability":"nonpayable","type":"function"},
  {"inputs":[{"name":"src","type":"address"},{"name":"dst","type":"address"},{"name":"wad","type":"uint256"}],"name":"transferFrom","outputs":[{"name":"","type":"bool"}],"stateMutability":"nonpayable","type":"function"},
  {"inputs":[{"name":"","type":"address"}],"name":"balanceOf","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},
  {"inputs":[{"name":"","type":"address"},{"name":"","type":"address"}],"name":"allowance","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},
  {"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"stateMutability":"view","type":"function"},
  {"inputs":[],"name":"symbol","outputs":[{"name":"","type":"string"}],"stateMutability":"view","type":"function"},
  {"inputs":[],"name":"decimals","outputs":[{"name":"","type":"uint8"}],"stateMutability":"view","type":"function"},
  {"anonymous":false,"inputs":[{"indexed":true,"name":"src","type":"address"},{"indexed":true,"name":"guy","type":"address"},{"indexed":false,"name":"wad","type":"uint256"}],"name":"Approval","type":"event"},
  {"anonymous":false,"inputs":[{"indexed":true,"name":"src","type":"address"},{"indexed":true,"name":"dst","type":"address"},{"indexed":false,"name":"wad","type":"uint256"}],"name":"Transfer","type":"event"},
  {"anonymous":false,"inputs":[{"indexed":true,"name":"dst","type":"address"},{"indexed":false,"name":"wad","type":"uint256"}],"name":"Deposit","type":"event"},
  {"anonymous":false,"inputs":[{"indexed":true,"name":"src","type":"address"},{"indexed":false,"name":"wad","type":"uint256"}],"name":"Withdrawal","type":"event"}
]
```

---

## Usage

```javascript
// Wrap PC to WPC
await wpc.deposit({ value: ethers.parseEther("1.0") });

// Or just send PC directly to contract
await signer.sendTransaction({ to: WPC_ADDRESS, value: ethers.parseEther("1.0") });

// Unwrap WPC to PC
await wpc.withdraw(ethers.parseEther("1.0"));

// Standard ERC-20 operations
await wpc.transfer(recipient, amount);
await wpc.approve(spender, amount);
```

---

## Use Cases

- DEX liquidity pools
- Lending protocols
- Smart contract interactions
- Cross-chain bridges
- DeFi composability

---

*Pentagon Chain - Wrapped Gas Token*
