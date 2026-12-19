# Merzher

> **Trustless escrow and payment infrastructure built on Stellar.**

Trinity is an open-source decentralized escrow platform that combines milestone-based payments, AI-powered assistance, and **Stellar Soroban smart contracts**.

The goal is simple:

**Make digital transactions safer through programmable agreements, transparent payments, and blockchain-enforced trust.**

---

## What is Trinity?

A traditional online transaction looks like:

```text
       Customer
          │
          │ Payment
          ▼
       Vendor
          │
          │ Product / Service
          ▼
       Customer
```

Trinity introduces Stellar into the transaction layer:

```text
                    Trinity
                       │
        ┌──────────────┴──────────────┐
        │                             │
    Off-chain                      On-chain
        │                             │
  AI Agreements                  Soroban
  Evidence                       Escrow Contract
  User Management                Milestones
  Dispute Management             Fund Release
        │                             │
        └──────────────┬──────────────┘
                       │
                    Stellar
```

Agreements, user information, and supporting evidence remain off-chain, while escrow funding, milestone approvals, and payment settlement are enforced through Soroban smart contracts.

---

## Core Features

* 🔐 Smart contract-powered escrow
* 💰 Stellar-based payments
* 🤖 AI-powered agreement assistance
* 📊 Milestone-based payment management
* 👛 Stellar wallet integration
* 🤝 Multi-party transactions
* ⚖️ Dispute management
* 🔎 On-chain transaction history
* 🧾 Transparent payment records

---

## Architecture

Trinity is organized into three primary applications:

```text
trinity/
│
├── frontend/       # Next.js
├── backend/        # NestJS
├── contracts/      # Soroban / Rust
│
├── docs/
├── .github/
├── docker-compose.yml
└── README.md
```

### Frontend

Built with:

* Next.js
* React
* TypeScript
* Tailwind CSS
* Stellar Wallets Kit

Responsible for the user experience, wallet connections, escrow management, and AI Guardian interface.

### Backend

Built with:

* NestJS
* TypeScript
* PostgreSQL
* Prisma
* Stellar SDK

Responsible for users, agreements, milestones, evidence, dispute coordination, AI integration, and blockchain indexing.

### Smart Contracts

Built with:

* Rust
* Soroban SDK

Responsible for the financial state of escrow agreements, including:

```text
Deal creation
Escrow funding
Recipient acceptance
Milestone approval
Fund release
Dispute resolution
Refunds
Events
```

---

## Escrow Transaction Flow

```text
Customer
   │
   ▼
Create Agreement
   │
   ▼
Recipient Accepts
   │
   ▼
Soroban Escrow
   │
   ▼
Funds Deposited
   │
   ▼
Work / Service Delivery
   │
   ▼
Milestone Submission
   │
   ▼
Customer Approval
   │
   ▼
Smart Contract Releases Funds
   │
   ▼
Transaction Completed
```

If a disagreement occurs, the transaction can enter a dispute workflow handled by an authorized resolution mechanism.

---

## AI Guardian

Trinity incorporates AI to simplify financial agreements and transaction management.

The AI Guardian helps users:

* Generate agreements from natural language.
* Suggest project milestones.
* Summarize submitted evidence.
* Explain agreement conditions.
* Assist users in understanding disputes.

AI recommendations do not authorize transactions or control escrow funds. Financial operations remain governed by Soroban smart contracts and authorized participants.

---

## Stellar

Trinity is designed specifically for the Stellar ecosystem.

Soroban provides the smart-contract layer, while Stellar provides the underlying asset and payment infrastructure.

The initial implementation will focus on established Stellar assets such as **USDC** rather than introducing a Trinity token.

---

## Development

### Requirements

* Node.js
* pnpm
* Rust
* Cargo
* Stellar CLI
* PostgreSQL
* Docker

### Install

```bash
git clone https://github.com/<your-org>/trinity.git

cd trinity

pnpm install
```

Start the development database:

```bash
docker compose up -d
```

Start the applications:

```bash
pnpm dev
```

Build the Soroban contracts:

```bash
cd contracts
stellar contract build
```

Run contract tests:

```bash
cargo test
```

---

## Project Status

🚧 **Early Development**

Trinity is currently being developed as an open-source project for the Stellar ecosystem.

The architecture, APIs, AI services, and smart contracts will evolve as development progresses.

---

## Roadmap

### Phase 1 — Foundation

* [ ] Monorepo setup
* [ ] Next.js frontend
* [ ] NestJS backend
* [ ] PostgreSQL integration
* [ ] Soroban escrow contract
* [ ] Stellar Testnet deployment

### Phase 2 — Escrow MVP

* [ ] Wallet integration
* [ ] User onboarding
* [ ] Agreement creation
* [ ] Recipient acceptance
* [ ] Escrow funding
* [ ] Milestone management
* [ ] Payment release

### Phase 3 — AI Guardian

* [ ] AI agreement generation
* [ ] Milestone suggestions
* [ ] Evidence summarization
* [ ] Dispute assistance

### Phase 4 — Advanced Features

* [ ] Multi-party escrow
* [ ] Multiple recipients
* [ ] Advanced dispute resolution
* [ ] Transaction analytics
* [ ] Mainnet deployment

---

## Contributing

Trinity is being built in public.

Contributions are welcome across:

* Frontend
* Backend
* Rust / Soroban
* Stellar
* AI integration
* Security
* DevOps
* Documentation
* Product development

Please open an issue before making significant architectural changes.

---

## Disclaimer

Trinity is experimental software infrastructure and does not itself constitute a licensed financial institution, custodian, or regulated payment service.

Production deployments must comply with applicable laws and regulations in the relevant jurisdictions.

---

## License

Trinity is intended to be released as open source.

The final license will be established before the first public release.
