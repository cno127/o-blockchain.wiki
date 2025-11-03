# Welcome to O Blockchain Wiki

> The world's first water price-based stablecoin - **Early Development / Prototype**

## ⚠️ Development Status

**This is a prototype for discussion and feedback, not production-ready software.**

The O Blockchain is in early development:
- 🔬 Architectural exploration and concept demonstration
- 🎯 Built to gather community input and feedback
- ⚙️ Code focused on prototyping, not production optimization
- 🧪 Requires extensive testing and development before production use
- 📝 All suggestions and contributions welcome!

## 🌍 What is O Blockchain?

O Blockchain is a revolutionary cryptocurrency system built on Bitcoin Core that provides:

- **💧 Stable Value**: 1 O = 1 liter of water (universal basic need)
- **🌍 Universal Coverage**: 142 currencies across 195 countries  
- **⚖️ Economic Equality**: Same UBI for all humans on Earth
- **🌱 Climate Restoration**: Unlimited, debt-free environmental funding
- **🏠 Immigration Reversal**: Local economic stability ends mass migration
- **🔓 Decentralized**: No central authority, community consensus

## 🎉 Recent Major Updates

### November 2025: Measurement System Fully Operational ✅

Critical fixes completed - users can now fully participate in the measurement system:

- ✅ **User Submissions Working**: Fixed wallet signing for `submitwaterpricetx`, `submitexchangeratetx`, `submitvalidationtx`
- ✅ **Average Calculations Fixed**: Water prices and exchange rates calculated from blockchain database
- ✅ **Stability Detection Working**: Currency stability determined from blockchain measurements  
- ✅ **Automatic Invitations**: Miners create invitations every 10 blocks for all 142 currencies
- ✅ **Complete Data Flow**: User submission → Blockchain → Validation → Database → Averages → Stability → New invitations
- ✅ **Stabilization Mining**: Detects unstable currencies and triggers reward/dilution mechanisms
- ✅ **Full Currency Coverage**: All 142 currencies monitored (not just 11)

**See [[Measurement-System]] and [[Invitation-System]] for complete documentation.**

### November 2025 (Earlier): Blockchain Synchronization - COMPLETE!

O Blockchain now has **complete blockchain-based synchronization** for all critical data:

- ✅ **6 Transaction Types**: User verification, measurements, validations, invitations
- ✅ **Birth Currency**: Immutable UBI currency stored in blockchain (critical for economics!)
- ✅ **Perfect Consensus**: All nodes have identical data via blockchain
- ✅ **Measurement Invitations**: Consensus on who measures what (prevents spam)
- ✅ **Human Validations**: Distributed trust via blockchain consensus
- ✅ **Persistent Databases**: 3 LevelDB databases scale to 8+ billion users
- ✅ **RPC Interface**: 5 blockchain transaction commands + deprecation of RAM-based commands
- ✅ **Clean Codebase**: Removed duplicate RAM-based implementation
- ✅ **0 Errors, 0 Warnings**: Production-ready compilation

**See [[Transaction-Types]] and [[Architecture-Overview]] for complete technical details.**

---

## 🚀 Quick Navigation

### New to O Blockchain?
- [Installation](Installation) - Build and install O Blockchain
- [Testing Guide](Testing-Guide) - Test on regtest/testnet

### Understanding the System
- [Architecture Overview](Architecture-Overview) - How O Blockchain works
- [**Transaction Types**](Transaction-Types) ✅ **NEW** - Blockchain transaction types
- [**Database Architecture**](Database-Architecture) - Persistent storage for billions
- [Currency Coverage](Currency-Coverage) - 142 global currencies
- [Measurement System](Measurement-System-Overview) - Water price calibration
- [Stabilization System](Stabilization-System) - Maintaining currency stability

### Economic & Social Impact
- [Universal Basic Income](Universal-Basic-Income) - Why O Coin is perfect for UBI
- [Immigration Impact](Immigration-Impact) - How UBI stops mass migration
- [Climate Change Solution](Climate-Change-Solution) - Debt-free planetary restoration

### Technical Details
- [Currency Coverage](Currency-Registry) - All 142 currencies mapped
- [Scalability](Scalability-Overview) - Scaling to 8 billion users
- [High TPS Strategy](High-TPS-Strategy) - Transaction throughput plans
- [Currency Exchange](Currency-Exchange) - How O currencies trade

### Developers
- [RPC Commands](RPC-Commands) - API reference
- [Developer Promotion](Developer-Strategy) - Growing the community
- [Project Status](Implementation-Status) - Current progress

### Research
- [Adoption Simulation](Blockchain-Simulation) - Mathematical modeling
- [Transaction Analysis](Transaction-Volume-Analysis) - Global TPS requirements

## 📊 Key Statistics

- **Currencies**: 142 O currencies (one per national currency)
- **Countries**: 195+ countries and territories covered
- **Target Users**: 8 billion people (all of humanity)
- **UBI Proposal**: To be determined by community governance (basic needs coverage)
- **Consensus**: Hybrid PoW (33%) / PoB (67%)
- **Block Time**: 10 minutes (Bitcoin Core)
- **Inflation**: Dynamic based on currency stability needs

## 🎯 Core Features

### 1. Water Price-Based Stability
- 1 O = 1 liter of bottled water price (universal basic need)
- Water prices measured by randomly selected users and bots in each country
- Exchange rates calculated from water price ratios (e.g., if O_USD water = $1.50 and O_EUR water = €1.20, then 1 O_USD = 1.25 O_EUR)
- Economic incentives (coin creation for stable holders, dilution of unstable holders) force actors to maintain theoretical exchange rates
- Same relative value globally (1 O always equals 1 liter of water in each currency)

### 2. Multi-Currency System
- 142 separate O currencies (O_USD, O_EUR, O_JPY, etc.)
- Matches every major national currency
- Exchange between O currencies on-chain
- Stabilization mining maintains parity

### 3. Proof of Personhood
- BrightID integration prevents Sybil attacks
- One person = one identity
- Privacy-preserving verification
- Decentralized trust network

### 4. Universal Basic Income (Long-term Vision)
- Designed to enable UBI in the future
- Proposal: Same purchasing power for everyone
- Would be paid in birth country's O currency
- No inflation (based on stable water price)
- Note: UBI implementation requires significant development and governance

### 5. Climate Restoration
- Generate unlimited O for environmental projects
- No creditors, no interest, no debt
- Fund massive reforestation, ocean cleanup, renewables
- Local production reduces transportation emissions

## 🗺️ Documentation Map

| Section | Description | Start Here |
|---------|-------------|------------|
| **Getting Started** | Installation, setup, testing | [Quick Start](Quick-Start-Guide) |
| **Architecture** | System design and components | [Overview](Architecture-Overview) |
| **Measurement** | Water price calibration system | [Policy](Global-Measurement-Policy) |
| **Economic** | UBI, immigration, climate | [UBI](Universal-Basic-Income) |
| **Currencies** | 142 currencies, country mapping | [Registry](Currency-Registry) |
| **Scalability** | 8B users, high TPS | [Analysis](Scalability-Overview) |
| **Technical** | APIs, RPC, exchange | [Exchange](Currency-Exchange) |
| **Status** | Current implementation state | [Status](Implementation-Status) |
| **Research** | Simulations, strategies | [Simulation](Blockchain-Simulation) |

## 🔗 External Resources

### Code & Development
- **Main Repository**: [github.com/cno127/o-blockchain](https://github.com/cno127/o-blockchain)
- **Issue Tracker**: [Issues](https://github.com/cno127/o-blockchain/issues)
- **Pull Requests**: [PRs](https://github.com/cno127/o-blockchain/pulls)
- **Releases**: [Releases](https://github.com/cno127/o-blockchain/releases)

### Community
- **Website**: [o.international](https://o.international)
- **Email**: support@o.international

### Documentation
- **Bitcoin Core Docs**: [doc/](https://github.com/cno127/o-blockchain/tree/main/doc)
- **Developer Notes**: [developer-notes.md](https://github.com/cno127/o-blockchain/blob/main/doc/developer-notes.md)

## 💡 Key Innovations

### 1. First Water Price-Based Stablecoin
Traditional stablecoins peg to USD (unstable, centralized). O pegs to water price (universal basic need). Exchange rates between O currencies are calculated from water price ratios: if water costs $1.50 in USA and €1.20 in Europe, then 1 O_USD should exchange for 1.25 O_EUR (1.50/1.20). Economic incentives (not automatic correction) force market actors to maintain these theoretical rates.

### 2. Multi-Currency Native Design
Unlike other cryptos with one token, O has 142 currencies to match real-world economic diversity. Each O currency maintains its local water price peg (1 O = 1L water), with exchange rates calculated from water price ratios between countries.

**Important**: O currencies only exchange 1:1 when not attached to specific fiat currencies. This is O_ONLY - a universal O currency used when a national fiat currency disappears. O_ONLY still maintains the water price peg (1 O_ONLY = 1L water through measurement and stabilization) but exchanges 1:1 with all O currencies because it's detached from any specific fiat system. This allows inflation correction through water price monitoring regardless of fiat currency status.

### 3. Decentralized Measurement System
Users measure water prices globally, with cryptographic proofs and multiple validators. No central price oracle needed.

### 4. Incentive-Based Stabilization Mining
**Core Principle**: Offender fines reward the offended - bad actors enrich good actors.

The system creates economic incentives to enforce the theoretical exchange rate based on user water price measurements. When actors deviate from the measured water price ratio:
- **New coins are created** and distributed to holders of stable currencies (good actors)
- This **dilutes** the value held by unstable currency holders (bad actors)
- Bad actors lose purchasing power through dilution, good actors gain through coin rewards
- The system doesn't auto-correct; it incentivizes all actors to respect the measured rate through economic consequences

### 5. Unlimited Supply Without Inflation
Can generate infinite O because value is tied to water price (constant), not scarcity. Perfect for UBI and climate funding.

## 🤝 Contributing

We welcome contributions!

- **Code**: Submit pull requests to main repo
- **Documentation**: Edit wiki pages directly
- **Issues**: Report bugs or suggest features
- **Community**: Help others on Discord/Telegram

See [Contributing Guide](Contributing) for details.

## ❓ Quick FAQ

**Q: How are exchange rates maintained?**  
A: Randomly selected users and bots measure bottled water prices globally. Theoretical exchange rates are calculated from water price ratios (e.g., if O_USD water = $1.50 and O_EUR water = €1.20, then 1 O_USD = 1.25 O_EUR). When market rates deviate from this, new coins are created and given to stable currency holders, diluting unstable holders. This creates economic pressure to maintain the theoretical water price-based rates.

**Q: Why 142 currencies instead of one?**  
A: Matches real-world economics. Different countries have different price levels. Each O currency reflects its national economy.

**Q: What about Universal Basic Income?**  
A: UBI is a long-term vision. If implemented, everyone would receive a monthly amount in their birth currency, providing equal purchasing power globally. The specific amount would be determined by community governance based on economic analysis. UBI implementation requires significant development, testing, and governance mechanisms that are not yet in place.

**Q: Is this inflationary?**  
A: No. Value is tied to water price (constant basic need), not scarcity. Can generate unlimited supply without devaluation.

**Q: How do you prevent Sybil attacks?**  
A: BrightID proof-of-personhood ensures one person = one identity. Decentralized social graph verification.

**Q: What about scalability?**  
A: Layer 1 optimizations (10x block size, 1min blocks) + Layer 2 (Lightning Network) targets 100K+ TPS.

See full [FAQ](FAQ) for more questions.

## 📖 Featured Articles

### Must-Read Documents

1. **[Why O Coin is Perfect for UBI](Universal-Basic-Income)**  
   Comprehensive analysis of O's unique suitability for universal basic income

2. **[How UBI Reverses Immigration](Immigration-Impact)**  
   Economic analysis of how global UBI stops and reverses mass migration

3. **[Fighting Climate Change with Unlimited Funding](Climate-Change-Solution)**  
   How debt-free money creation enables planetary restoration

4. **[Blockchain Adoption Simulation](Blockchain-Simulation)**  
   Mathematical modeling of O's growth from 0 to 5 billion users

5. **[User Registry Scalability](User-Registry-Scalability)**  
   Technical analysis of scaling to 8 billion user records

## 🌟 Vision

> *"Money should serve humanity, not enslave it. O Blockchain creates a financial system based on basic human needs, providing stability, equality, and hope for all 8 billion people on Earth."*

---

**Last Updated**: 2025-01-06  
**Wiki Version**: 1.0  
**O Blockchain Version**: 27.0.0 (based on Bitcoin Core 27.0)

*For the latest code and releases, visit the [main repository](https://github.com/cno127/o-blockchain)*

