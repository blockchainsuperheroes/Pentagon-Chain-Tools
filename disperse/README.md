# Disperse

**Batch transfer PC and tokens on Pentagon Chain**

---

## Overview

Disperse allows batch transfers of PC (native gas) and ERC-20 tokens in a single transaction. Save gas and time when distributing to multiple addresses.

---

## Live Application

**App:** https://disperse.pentagon.games

---

## Functions

### Native PC

| Function | Description |
|----------|-------------|
| `dispersePCExactDecimal(recipients[], values[])` | Send exact wei amounts |
| `dispersePCx18Decimal(recipients[], values[])` | Send whole PC (auto x10^18) |

### WPC (Wrapped PC)

| Function | Description |
|----------|-------------|
| `disperseWPCExactDecimal(recipients[], values[])` | Send exact WPC wei |
| `disperseWPCx18Decimal(recipients[], values[])` | Send whole WPC |

### Any ERC-20

| Function | Description |
|----------|-------------|
| `disperseTokenExactDecimal(token, recipients[], values[])` | Send exact amounts |
| `disperseTokenx18Decimal(token, recipients[], values[])` | Send whole tokens |

---

## Usage

```javascript
// Batch send 1 PC each to 3 addresses
const recipients = ["0x...", "0x...", "0x..."];
const values = [1, 1, 1]; // Will be multiplied by 10^18

await disperse.dispersePCx18Decimal(recipients, values, {
    value: ethers.parseEther("3") // Total PC to send
});
```

---

## Contract

**Source:** [Disperse.sol](./Disperse.sol)

**WPC Address:** `0xAA3d9411DD08FDA149d4545089e241E62EE87860`

---

*Pentagon Chain - Batch Transfers*
