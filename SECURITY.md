# Security Policy

## Supported Versions

Legacis is currently in active development. Security fixes are applied to the latest version on the `main` branch.

| Version | Supported |
|---|---|
| `main` (latest) | ✅ Active |
| Older commits | ❌ Not supported |

---

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

If you discover a security vulnerability in Legacis — including the smart contracts, backend API, or frontend — please report it responsibly by emailing:

**security@legacis.app** *(or open a private GitHub Security Advisory)*

To report via GitHub:

1. Go to the [Security tab](https://github.com/Fracverse/Legacis/security/advisories) of this repository
2. Click **"Report a vulnerability"**
3. Fill in the details

### What to include

A useful report includes:

- A description of the vulnerability and its potential impact
- The affected component (smart contract, backend, frontend)
- Steps to reproduce or a proof-of-concept
- Any suggested fix or mitigation, if known

We will acknowledge your report within **48 hours** and aim to provide a full response within **7 days**.

---

## Scope

The following are **in scope** for security reports:

- **Soroban smart contracts** — reentrancy, fund draining, unauthorized access, integer overflow/underflow, logic errors in inheritance triggers or settlement
- **Backend API** — authentication bypass, authorization flaws, injection attacks, data exposure, improper input validation
- **Frontend** — XSS, CSRF bypass, sensitive data leakage, wallet interaction vulnerabilities
- **Cryptographic issues** — weak key management, insecure signature verification

The following are **out of scope**:

- Denial-of-service attacks requiring exceptional resources
- Social engineering of team members
- Issues in third-party dependencies not directly exploitable in Legacis
- Theoretical vulnerabilities without a realistic attack path

---

## Disclosure Policy

We follow a **coordinated disclosure** process:

1. You report the vulnerability privately
2. We confirm and investigate within 48 hours
3. We develop and test a fix
4. We release the fix and credit you (unless you prefer to remain anonymous)
5. We publish a security advisory after the fix is deployed

We ask that you give us a reasonable amount of time to resolve the issue before any public disclosure.

---

## Security Design Principles

Legacis is built with the following security properties:

- **Non-custodial** — assets are held in Soroban smart contracts, not by Legacis
- **No hidden execution paths** — all state transitions are on-chain and auditable
- **Reentrancy protection** — enforced at the contract level on all fund-moving operations
- **Upgradeability via governance** — contract upgrades require on-chain governance approval
- **Audit trail** — every plan creation, modification, trigger, and payout is logged on-chain
- **CSRF protection** — all mutating API endpoints require a valid CSRF token
- **Session security** — server-side sessions with short TTLs and secure cookie flags
- **Input validation** — all user inputs are validated and sanitized before processing

---

## Bug Bounty

We do not currently operate a formal bug bounty program. However, we recognize and publicly credit security researchers who responsibly disclose valid vulnerabilities. If a finding is critical, we will discuss a reward on a case-by-case basis.

---

## Contact

For any security-related questions that are not vulnerability reports, open a GitHub Discussion or reach out via the contact information in the repository.
