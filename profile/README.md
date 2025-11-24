# Evidentia

**Truth Oracle for Web3** - A reputation-weighted truth verification protocol built on Sui blockchain.

---

## What is Evidentia?

Evidentia is a decentralized truth oracle that combines reputation scoring, economic incentives, and AI-powered evidence analysis to determine factual accuracy. Unlike traditional prediction markets that rely solely on crowd wisdom, Evidentia validates claims through a sophisticated multi-factor consensus mechanism.

### The Problem

Current solutions fail to provide reliable truth verification:
- **Prediction Markets** - Manipulable by whales, no evidence requirement
- **Wikipedia** - Centralized, prone to edit wars, no incentive alignment
- **Social Media** - Echo chambers, bot manipulation, no accountability
- **Crowdsourcing (Augur, UMA)** - Pure voting without evidence or reputation weighting

### The Solution

Evidentia introduces a **reputation-weighted validation system** where:
- Validators stake reputation (Ethos score) + economic capital (SUI tokens)
- Evidence is required and AI-graded for quality
- Validation weight = `ethos_score × √stake_amount`
- Truth emerges from weighted consensus, not just vote count

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER INTERFACE LAYER                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Web App    │  │  Mobile App  │  │  API/SDK     │          │
│  │  (Next.js)   │  │   (Future)   │  │  (Devs)      │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
└─────────┼──────────────────┼──────────────────┼──────────────────┘
          │                  │                  │
          └──────────────────┴──────────────────┘
                             │
          ┌──────────────────▼──────────────────┐
          │      BACKEND API LAYER              │
          │  ┌────────────────────────────┐     │
          │  │  Evidence Upload Service   │     │
          │  │  - File handling           │     │
          │  │  - Walrus integration      │     │
          │  └────────────┬───────────────┘     │
          │               │                      │
          │  ┌────────────▼───────────────┐     │
          │  │   AI Grading Service       │     │
          │  │   - Gemini 2.5 Flash       │     │
          │  │   - Context-aware scoring  │     │
          │  │   - Evidence validation    │     │
          │  └────────────┬───────────────┘     │
          └───────────────┼─────────────────────┘
                          │
          ┌───────────────▼─────────────────┐
          │   BLOCKCHAIN LAYER (Sui)        │
          │  ┌──────────────────────────┐   │
          │  │  evidentia_oracle.move   │   │
          │  │  - Claim registry        │   │
          │  │  - Weight calculation    │   │
          │  │  - Consensus logic       │   │
          │  └──────────┬───────────────┘   │
          └─────────────┼───────────────────┘
                        │
          ┌─────────────▼───────────────┐
          │    INDEXER LAYER             │
          │  ┌──────────────────────┐    │
          │  │  Event Listener      │    │
          │  │  - ClaimCreated      │    │
          │  │  - Vouched/Disputed  │    │
          │  │  - ClaimResolved     │    │
          │  └──────────┬───────────┘    │
          │             │                 │
          │  ┌──────────▼───────────┐    │
          │  │  Database (Prisma)   │    │
          │  │  - SQLite storage    │    │
          │  │  - Query APIs        │    │
          │  └──────────────────────┘    │
          └──────────────────────────────┘

      EXTERNAL INTEGRATIONS
      ┌────────────┬────────────┬──────────────┐
      │   Ethos    │   Walrus   │  Gemini AI   │
      │ (Reputation) (Storage)  (AI Grading)   │
      └────────────┴────────────┴──────────────┘
```

---

## Key Features

### 1. Reputation-Weighted Validation
- Integration with [Ethos Network](https://ethos.network) for on-chain reputation
- Validators with higher Ethos scores have more influence
- Formula: `weight = ethos_score × √stake_amount`
- Prevents whale domination while rewarding both reputation and stake

### 2. Evidence-Based Verification
- All validations require evidence submission
- Evidence stored on [Walrus](https://walrus.network) decentralized storage
- AI-powered quality grading using Gemini 2.5 Flash
- Evidence quality affects final validation weight

### 3. Economic Incentives
- Validators stake SUI tokens when submitting validations
- Winners (validators on the truth side) earn rewards
- Losers (validators on the false side) get slashed
- Creates skin-in-the-game for honest participation

### 4. Transparent Consensus
- All validation data stored on-chain
- Weighted consensus visible in real-time
- Appeal mechanisms for disputed resolutions
- Full audit trail of all decisions

---

## Technology Stack

### Blockchain
- **Sui Blockchain** - High-performance Layer 1
- **Move Language** - Safe smart contract development
- **Sui Wallet Integration** - Easy user onboarding

### Backend
- **Node.js + Express** - REST API
- **TypeScript** - Type-safe development
- **Prisma ORM** - Database abstraction
- **SQLite** - Development database (PostgreSQL for production)

### Frontend
- **Next.js 16** - React framework with App Router
- **TypeScript** - Type-safe UI development
- **Tailwind CSS** - Utility-first styling
- **@mysten/dapp-kit** - Sui wallet integration
- **TanStack Query** - Data fetching and caching

### Integrations
- **Ethos Network** - Reputation scoring
- **Walrus** - Decentralized storage for evidence
- **Gemini AI** - Evidence quality grading

---

## Use Cases

### 1. Prediction Markets
**Integration Partners:** Polymarket, Azuro, Gnosis

Markets reference Evidentia claims for resolution with transparent, reputation-backed outcomes.

```
User bets on: "Will BTC hit $100K by end of 2025?"
↓
Market references Evidentia claim for resolution
↓
Validators stake reputation + evidence
↓
Weighted consensus determines truth score
↓
Market settles based on 70%+ threshold
```

### 2. DeFi Protocols
**Integration Partners:** Aave, Compound, Nexus Mutual, DAOs

Use Evidentia for insurance claims, governance proposals, and risk assessment.

### 3. Social Platforms
**Integration Partners:** Twitter/X, Farcaster, Lens Protocol

Verify fact-checks and combat misinformation with reputation-backed claims.

### 4. Cross-Chain Reputation Oracle
Export Ethos-weighted truth scores to other chains via bridges (Wormhole, Axelar).

---

## Repository Structure

### Core Repositories

| Repository | Description | Tech Stack |
|------------|-------------|------------|
| [**frontend**](https://github.com/evidentia-oracle/frontend) | Web application UI | Next.js 16, TypeScript, Tailwind |
| [**backend**](https://github.com/evidentia-oracle/backend) | REST API server | Node.js, Express, Prisma |
| [**contracts-move**](https://github.com/evidentia-oracle/contracts-move) | Sui smart contracts | Move |
| [**indexer-sui**](https://github.com/evidentia-oracle/indexer-sui) | Blockchain event indexer | TypeScript, Prisma |

### Documentation
- **PITCH_DECK.md** - Project overview and vision
- **TECHNICAL_WHITEPAPER.md** - Detailed protocol specification
- **AI_GRADING_STATUS.md** - AI evidence grading implementation

---

## Getting Started

### Prerequisites
- Node.js 18+
- pnpm (or npm/yarn)
- Sui CLI
- Sui Wallet (browser extension)

### Quick Start

#### 1. Clone Repositories
```bash
# Frontend
git clone git@github.com:evidentia-oracle/frontend.git
cd frontend
pnpm install
pnpm dev

# Backend
git clone git@github.com:evidentia-oracle/backend.git
cd backend
pnpm install
pnpm dev

# Indexer
git clone git@github.com:evidentia-oracle/indexer-sui.git
cd indexer-sui
pnpm install
npx prisma migrate dev
pnpm dev
```

#### 2. Deploy Contracts (Sui Testnet)
```bash
git clone git@github.com:evidentia-oracle/contracts-move.git
cd contracts-move
sui client publish --gas-budget 100000000
```

#### 3. Configure Environment
```bash
# Backend (.env)
WALRUS_PUBLISHER_URL=https://publisher.walrus-testnet.walrus.space
WALRUS_AGGREGATOR_URL=https://aggregator.walrus-testnet.walrus.space
GOOGLE_GENAI_API_KEY=your_gemini_api_key

# Frontend (.env.local)
NEXT_PUBLIC_BACKEND_URL=http://localhost:4000
NEXT_PUBLIC_SUI_NETWORK=testnet
NEXT_PUBLIC_PACKAGE_ID=0x...
```

---

## Current Status

### ✅ MVP Complete (Testnet)
- [x] Reputation-weighted validation system
- [x] Ethos Network integration
- [x] Walrus evidence storage
- [x] AI evidence grading (Gemini 2.5 Flash)
- [x] Real-time weighted consensus visualization
- [x] Event indexer with full schema
- [x] Retro vintage UI with 2-column layout

### 🚧 In Progress
- [ ] Stake slashing and reward distribution (calculated, not executed)
- [ ] Prediction market integration (Polymarket/Azuro)
- [ ] Mobile app development
- [ ] Cross-chain oracle bridges

### 🎯 Roadmap
- **Q1 2025:** Mainnet launch on Sui
- **Q2 2025:** Prediction market integrations
- **Q3 2025:** Cross-chain expansion (Ethereum, Base, Arbitrum)
- **Q4 2025:** DAO governance launch

---

## Key Metrics

| Metric | Value |
|--------|-------|
| **Blockchain** | Sui Testnet |
| **Claims Created** | Growing daily |
| **Total Validators** | Community-driven |
| **Average Ethos Score** | 500-5000 |
| **Evidence Quality** | AI-graded 0-100 |
| **Consensus Threshold** | 70% weighted support |

---

## Documentation

- [Pitch Deck](https://github.com/evidentia-oracle/frontend/blob/main/docs/PITCH_DECK.md) - Project overview and vision
- [Technical Whitepaper](https://github.com/evidentia-oracle/frontend/blob/main/docs/TECHNICAL_WHITEPAPER.md) - Protocol specification
- [API Documentation](https://github.com/evidentia-oracle/backend/blob/main/README.md) - Backend API reference
- [Smart Contract Docs](https://github.com/evidentia-oracle/contracts-move/blob/main/README.md) - Move contract documentation

---

## Contributing

We welcome contributions! Please see our contributing guidelines in each repository.

### Development Workflow
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## Community

- **Website:** [evidentia.network](https://evidentia.network) (coming soon)
- **Twitter/X:** [@evidentia_oracle](https://twitter.com/evidentia_oracle) (coming soon)
- **Discord:** [Join our Discord](https://discord.gg/evidentia) (coming soon)
- **GitHub:** [evidentia-oracle](https://github.com/evidentia-oracle)

---

## License

All repositories are licensed under MIT License. See individual LICENSE files for details.

---

## Acknowledgments

Built with:
- [Sui Foundation](https://sui.io) - Blockchain infrastructure
- [Ethos Network](https://ethos.network) - Reputation protocol
- [Walrus](https://walrus.network) - Decentralized storage
- [Google Gemini](https://deepmind.google/technologies/gemini/) - AI evidence grading

---

**Evidentia** - Bringing truth to Web3, one claim at a time.
