# KiteVault

> Programmable, non-custodial vaults that let an autonomous agent spend your ERC-20 funds within owner-defined per-transaction, daily, and monthly caps.

> ⚠️ **EXPERIMENTAL. UNAUDITED.** v0.1 is testnet-only. Do **not** deposit real funds on mainnet until an external audit is complete.

## Overview

KiteVault lets you hold ERC-20 tokens in a contract you own, then authorize a single **agent** address to spend on your behalf under strict on-chain rules: a per-transaction limit, a sliding 24-hour daily cap, a sliding 30-day monthly cap, and a minimum balance that must always remain. The agent calls `agentWithdraw(to, amount)` and the contract validates every transfer against those rules before releasing funds. As owner, you can deposit, withdraw everything, edit rules, pause, or revoke the agent at any time. It targets developers building autonomous on-chain agents who want spend controls without giving up custody.

This repository contains the Solidity contracts (Foundry) and a React dashboard for creating and managing vaults.

## Features

- **Non-custodial vault** — the owner keeps full control; the agent can only spend within configured limits.
- **Per-agent spend rules** — per-transaction limit, daily limit, monthly limit, and minimum vault balance threshold.
- **Sliding-window counters** — daily and monthly spend reset on rolling 24h / 30d windows (no fixed calendar-boundary edge cases).
- **Emergency controls** — owner can pause, revoke, or update the agent in a single transaction; counters reset when a new agent is set.
- **Reentrancy-safe withdrawals** — `ReentrancyGuard` plus checks-effects-interactions on `agentWithdraw` and `ownerWithdraw`.
- **VaultFactory** — deploys one vault per `(owner, token)` pair and indexes all vaults on-chain for easy discovery.
- **Web dashboard** — connect a wallet, create a vault, deposit, configure agent rules, track remaining spend headroom, and trigger an emergency revoke.

## Tech stack

- **Contracts:** Solidity 0.8.24, Foundry (forge), OpenZeppelin Contracts (`Ownable`, `ReentrancyGuard`, `SafeERC20`).
- **Web:** Vite, React 19, TypeScript, wagmi, viem, TanStack Query, Tailwind CSS, lucide-react.
- **Chains:** Kite Mainnet (chain id 2366) and Kite Testnet (chain id 2368).

## Architecture

- `contracts/` — Foundry project.
  - `src/KiteVault.sol` — the per-owner vault holding one ERC-20, enforcing agent spend rules.
  - `src/VaultFactory.sol` — factory that deploys and indexes `KiteVault` instances.
  - `script/Deploy.s.sol` — deploys the factory; vaults are deployed per-user by the factory.
  - `test/` — Foundry tests for the vault and factory (plus a `MockERC20` helper).
- `web/` — Vite + React dashboard that reads the factory/vault contracts via wagmi/viem.

## Getting started

### Prerequisites

- [Foundry](https://book.getfoundry.sh/) (forge) for the contracts.
- Node.js with [pnpm](https://pnpm.io/) for the web app.
- Git (the contracts use submodules for OpenZeppelin and forge-std).

### Installation

```bash
# Contracts
cd contracts
git submodule update --init --recursive   # OpenZeppelin + forge-std
forge build

# Web
cd ../web
pnpm install
```

### Configuration

The contracts read these environment variables when deploying / verifying:

| Variable           | Used by             | Purpose                                              |
| ------------------ | ------------------- | ---------------------------------------------------- |
| `PRIVATE_KEY`      | `forge script`      | Deployer key. Use a **testnet** wallet only.         |
| `KITESCAN_API_KEY` | `foundry.toml`      | KiteScan API key for contract verification.          |

The web app reads these (e.g. via `web/.env.local`):

| Variable                     | Purpose                                                                 |
| ---------------------------- | ----------------------------------------------------------------------- |
| `VITE_VAULT_FACTORY_TESTNET` | Deployed `VaultFactory` address on Kite Testnet.                        |
| `VITE_VAULT_FACTORY_MAINNET` | Deployed `VaultFactory` address on Kite Mainnet.                        |
| `DISABLE_HMR`                | Optional dev flag; set to `true` to disable Vite hot-module reloading.  |

If a factory address is unset, the UI disables vault creation for that network but you can still open an existing vault by pasting its address.

### Running

Deploy the factory to Kite Testnet:

```bash
cd contracts
export PRIVATE_KEY=0x...   # testnet wallet, NOT mainnet keys
forge script script/Deploy.s.sol --rpc-url kite_testnet --broadcast --private-key $PRIVATE_KEY
```

Note the printed `VaultFactory` address and set it as `VITE_VAULT_FACTORY_TESTNET` for the web app.

Run the dashboard:

```bash
cd web
echo "VITE_VAULT_FACTORY_TESTNET=0xYourFactoryAddress" > .env.local
pnpm dev      # http://localhost:3060
```

Other web scripts: `pnpm build` (production build to `dist`), `pnpm preview` (serve the build), `pnpm lint` (`tsc --noEmit`).

## Usage

The `KiteVault` contract surface (v0.1):

```solidity
// state-changing
function deposit(uint256 amount) external;                  // anyone can top up
function ownerWithdraw(address to, uint256 amount) external;
function setAgent(address newAgent, AgentRules calldata newRules) external;
function updateRules(AgentRules calldata newRules) external;
function revokeAgent() external;
function pauseAgent() external;
function unpauseAgent() external;
function agentWithdraw(address to, uint256 amount) external; // agent only, within rules

// views
function balance() external view returns (uint256);
function spendingHeadroom() external view returns (uint256 dailyRemaining, uint256 monthlyRemaining);
```

Rules struct:

```solidity
struct AgentRules {
  uint256 dailyLimit;
  uint256 monthlyLimit;
  uint256 perTxLimit;
  uint256 minBalanceThreshold;
  bool active;
}
```

`VaultFactory` exposes `createVault(address token)`, the `vaultOf[owner][token]` mapping, and `allVaults` / `allVaultsCount()` for discovery.

## Testing

Foundry tests cover the vault rule enforcement (caps, min balance, pause/revoke, counter resets, reentrancy paths) and the factory (mapping, duplicate prevention, zero-address guard).

```bash
cd contracts
forge test           # 21 tests
forge test -vvv      # verbose
```

All 21 tests pass locally.

## Threat model

| Threat                                          | v0.1 mitigation                                            |
| ----------------------------------------------- | ---------------------------------------------------------- |
| Agent key compromised                           | Caps + minimum balance + emergency revoke (single tx).     |
| Owner key compromised                           | **Not mitigated.** v0.1 has no timelock or multi-sig.      |
| Reentrancy on `agentWithdraw` / `ownerWithdraw` | `ReentrancyGuard` + checks-effects-interactions.           |
| Counter wraparound at boundaries                | Sliding-window resets via `block.timestamp`, not calendar. |

The agent can withdraw to any recipient in v0.1; there is no recipient whitelist yet.

## Status

**Experimental, v0.1, testnet-only.** The contracts are functional and fully tested locally (21 passing Foundry tests) but **have not been externally audited** — do not use with mainnet funds. The web dashboard runs against the configured Kite network and displays a persistent unaudited-warning banner. Factory addresses are supplied via environment variables; none are committed to this repository. A recipient whitelist, owner-action timelock, and multi-sig owner support are not implemented in v0.1.

## License

MIT — the Solidity sources declare `SPDX-License-Identifier: MIT`. No top-level `LICENSE` file is present.
