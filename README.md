# EV-V2G-Flex-Market

## Overview

The EV-V2G-Flex-Market system is a blockchain-based platform that aggregates electric vehicle (EV) flexibility and enables bidding into demand response (DR) and ancillary energy markets. This innovative solution empowers EV owners to monetize their vehicle's battery capacity while supporting grid stability and renewable energy integration.

## System Architecture

The platform consists of three core smart contracts that work together to create a transparent, trustless marketplace for EV grid services:

### 1. Availability Attestor
Provides cryptographic proof of EV availability and state-of-charge (SOC) through secure attestations.

**Key Features:**
- Records plug-in window timestamps
- Tracks battery state-of-charge (SOC) proofs
- Validates vehicle availability for grid services
- Maintains historical attestation records

**Use Cases:**
- Verify EV is plugged in during specified time windows
- Prove minimum SOC for grid service participation
- Establish trust for market participation
- Enable auditable availability records

### 2. Bid Manager
Manages portfolio-level bids and baseline energy consumption logic for aggregated EV flexibility.

**Key Features:**
- Portfolio bid submission and management
- Baseline load calculation
- Bid validation and matching
- Market clearing mechanisms
- Multi-vehicle aggregation

**Use Cases:**
- Submit collective bids for multiple EVs
- Calculate expected vs. actual energy consumption
- Optimize bidding strategies
- Track bid performance and execution

### 3. Settlement Splitter
Handles fair distribution of revenue to participating EV owners based on their actual contribution.

**Key Features:**
- Proportional payout calculation
- Contribution tracking per vehicle
- Transparent revenue distribution
- Settlement verification

**Use Cases:**
- Distribute market earnings to drivers
- Calculate individual contributions
- Process bulk settlements efficiently
- Maintain payout history

## Market Participation Flow

1. **Registration**: EV owners register their vehicles and availability windows
2. **Attestation**: Vehicles provide SOC and plug-in proofs via availability-attestor
3. **Aggregation**: Bid manager aggregates flexibility across multiple EVs
4. **Bidding**: Portfolio bids submitted to DR/ancillary markets
5. **Execution**: Selected bids are executed during specified time windows
6. **Settlement**: Revenue distributed proportionally via settlement-splitter

## Benefits

### For EV Owners
- Passive income from idle battery capacity
- No impact on daily driving needs
- Transparent, automated payments
- Support for renewable energy integration

### For Grid Operators
- Additional flexibility resources
- Distributed energy storage access
- Demand response capability
- Grid stabilization support

### For Aggregators
- Scalable portfolio management
- Automated settlement processes
- Reduced operational overhead
- Transparent contribution tracking

## Technical Stack

- **Blockchain**: Stacks (Bitcoin L2)
- **Smart Contract Language**: Clarity
- **Development Tool**: Clarinet
- **Key Features**: Immutable records, trustless execution, transparent settlements

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Node.js and npm
- Git

### Installation

```bash
git clone <repository-url>
cd EV-V2G-Flex-Market
npm install
```

### Development

```bash
# Check contract syntax
clarinet check

# Run tests
npm test

# Deploy to testnet
clarinet deploy
```

## Contract Interactions

### Availability Attestor
```clarity
;; Submit availability proof
(contract-call? .availability-attestor submit-attestation vehicle-id soc-level plug-in-time)

;; Query attestation
(contract-call? .availability-attestor get-attestation vehicle-id block-height)
```

### Bid Manager
```clarity
;; Submit portfolio bid
(contract-call? .bid-manager submit-bid vehicle-ids capacity price-per-kwh duration)

;; Query bid status
(contract-call? .bid-manager get-bid-status bid-id)
```

### Settlement Splitter
```clarity
;; Process settlement
(contract-call? .settlement-splitter process-settlement bid-id total-revenue contributions)

;; Query payout
(contract-call? .settlement-splitter get-payout vehicle-id settlement-id)
```

## Security Considerations

- All attestations are cryptographically verified
- Settlement calculations are transparent and auditable
- Only authorized parties can submit bids and attestations
- Contract ownership and access controls are enforced
- Historical records are immutable

## Roadmap

- [ ] Phase 1: Core contract deployment
- [ ] Phase 2: Integration with market operators
- [ ] Phase 3: Mobile app for EV owners
- [ ] Phase 4: Advanced forecasting and optimization
- [ ] Phase 5: Cross-chain compatibility

## Contributing

Contributions are welcome! Please read our contributing guidelines and submit pull requests for any enhancements.

## License

MIT License - See LICENSE file for details

## Contact

For questions, issues, or partnerships, please open an issue on GitHub.

---

**Note**: This is a decentralized system built on the Stacks blockchain. All transactions are transparent and recorded on-chain for maximum trust and auditability.
