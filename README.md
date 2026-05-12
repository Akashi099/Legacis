# Legacis

**Programmable, Fiat-Native Digital Inheritance on Stellar**

Legacis is a blockchain-based inheritance and asset succession platform built on the **Stellar network** using **Soroban smart contracts**. It lets individuals and organizations lock digital assets and automatically transfer them to beneficiaries when predefined conditions are met — with settlement directly to local bank accounts or mobile money via Stellar anchors.

---

## What It Does

- Create on-chain inheritance plans with defined beneficiaries and allocation percentages
- Lock assets in non-custodial Soroban vaults
- Trigger automatic releases based on time or proof-of-life conditions
- Settle directly to Stellar wallets, bank accounts, or mobile money
- Full on-chain audit trail for every plan, trigger, and payout

---

## Stack

| Layer | Tech |
|---|---|
| Smart Contracts | Rust / Soroban |
| Backend | Rust (Actix-web) |
| Frontend | Next.js 16, TypeScript, Tailwind CSS |
| Network | Stellar (testnet / mainnet) |
| Auth | Wallet-based (Stellar Wallets Kit) |
| i18n | next-intl (EN, ES, FR) |

---

## Project Structure

```
legacis/
├── frontend/        # Next.js app
├── backend/         # Rust API server
├── contracts/       # Soroban smart contracts
└── docs/            # Compliance and architecture docs
```

---

## Getting Started

### Prerequisites

- Node.js >= 20.9.0
- Rust + `stellar-cli`

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

```bash
cd backend
cargo run
```

### Smart Contracts

```bash
# Set up a Stellar identity
stellar keys add deployer

# Deploy to testnet
./scripts/deploy.sh --admin deployer

# Deploy to mainnet
./scripts/deploy.sh --network mainnet --admin deployer
```

---

## Fees

- Plan creation: **0%**
- Plan modification: **1%**
- Successful settlement: **2%**

Fees are only deducted at settlement.

---

## Security

- Non-custodial — assets are controlled by smart contracts, not Legacis
- No reentrancy or hidden execution paths
- Upgradeability governed by on-chain governance
- Full audit trail for all state transitions

---

## Contributing

```bash
git clone https://github.com/Fracverse/Legacis
cd Legacis/frontend
npm install
npm run dev
```

PRs are welcome. Please open an issue first for significant changes.

---

**Built on Stellar. Designed for the real world.**
