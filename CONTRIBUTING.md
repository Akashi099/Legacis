# Contributing to Legacis

Thanks for your interest in contributing to Legacis — a programmable, fiat-native digital inheritance platform built on Stellar. We welcome contributions of all kinds: bug fixes, new features, documentation improvements, and test coverage.

---

## Table of Contents

- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Development Setup](#development-setup)
- [How to Contribute](#how-to-contribute)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Issue Labels](#issue-labels)
- [Community](#community)

---

## Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Legacis
   cd Legacis
   ```
3. **Create a branch** for your work:
   ```bash
   git checkout -b feat/your-feature-name
   ```
4. Make your changes, then **open a pull request** against `main`

For significant changes, please **open an issue first** to discuss the approach before writing code. This avoids duplicate work and ensures alignment with the project's direction.

---

## Project Structure

```
legacis/
├── frontend/        # Next.js 16 app (TypeScript, Tailwind CSS)
├── backend/         # Rust API server (Actix-web)
├── contracts/       # Soroban smart contracts (Rust)
│   ├── inheritance-contract/
│   ├── lending-contract/
│   ├── borrowing-contract/
│   ├── governance-contract/
│   ├── loan-nft/
│   ├── access-control/
│   └── mock-token/
└── docs/            # Compliance and architecture docs
```

---

## Development Setup

### Prerequisites

- **Node.js** >= 20.9.0
- **Rust** (stable) + `stellar-cli`
- **PostgreSQL** (for the backend)

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

```bash
cd backend
cp env.example .env   # fill in your values
cargo run
```

### Smart Contracts

```bash
# Add a Stellar identity for local testing
stellar keys add deployer

# Build all contracts
cd contracts
cargo build --target wasm32-unknown-unknown --release

# Run contract tests
cargo test
```

---

## How to Contribute

### Reporting Bugs

- Search [existing issues](https://github.com/Fracverse/Legacis/issues) before opening a new one
- Include a clear title, reproduction steps, expected vs. actual behavior, and your environment

### Suggesting Features

- Open a GitHub issue with the `enhancement` label
- Describe the problem you're solving and why it belongs in Legacis

### Picking Up Issues

- Issues tagged `good first issue` are great entry points for new contributors
- Issues tagged `help wanted` are open for anyone to claim
- Comment on an issue to let others know you're working on it

---

## Pull Request Guidelines

- **One concern per PR** — keep changes focused and reviewable
- **Reference the issue** your PR addresses (e.g., `Closes #42`)
- **Write or update tests** for any code you add or modify
- **Pass CI** — all checks must be green before merging
- **Keep commits clean** — squash fixup commits before requesting review
- **Update documentation** if your change affects user-facing behavior

PR titles should follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add contingent beneficiary cascade logic
fix: correct fee calculation rounding in settlement
docs: update smart contract deployment guide
test: add concurrent claim edge case coverage
refactor: extract safe math into standalone module
```

---

## Coding Standards

### Rust (Backend & Contracts)

- Run `cargo fmt` before committing
- Run `cargo clippy -- -D warnings` and fix all warnings
- Avoid `unwrap()` in production paths — use proper error handling
- All public functions must have doc comments

### TypeScript / Frontend

- Run `npm run lint` before committing
- Follow the existing component patterns (functional components, hooks)
- Use the `cn()` utility for conditional class names
- All API calls should go through the existing `lib/api` layer

---

## Testing

### Backend

```bash
cd backend
cargo test
```

### Frontend (unit)

```bash
cd frontend
npm run test
```

### Frontend (E2E)

```bash
cd frontend
npx playwright test
```

### Contracts

```bash
cd contracts
cargo test
```

CI runs all of the above automatically on every pull request.

---

## Issue Labels

| Label | Meaning |
|---|---|
| `good first issue` | Suitable for first-time contributors |
| `help wanted` | Open for community contributions |
| `bug` | Something is broken |
| `enhancement` | New feature or improvement |
| `contracts` | Relates to Soroban smart contracts |
| `backend` | Relates to the Rust API server |
| `frontend` | Relates to the Next.js app |
| `documentation` | Docs-only change |
| `security` | Security-sensitive — see SECURITY.md |

---

## Community

- Please follow our [Code of Conduct](CODE_OF_CONDUCT.md)
- Be respectful and constructive in all interactions
- For questions, open a GitHub Discussion or comment on the relevant issue

---

**Built on Stellar. Designed for the real world.**
