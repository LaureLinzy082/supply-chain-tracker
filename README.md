# Supply Chain Tracker

Transparent supply chain tracking system with provenance verification, built on the Stacks blockchain.

## Overview

Supply Chain Tracker enables end-to-end visibility of product journeys through supply chains. The system registers products with unique identifiers, tracks custody chain, and verifies provenance at each step.

## Features

- **Product Registration**: Unique blockchain-based product identifiers
- **Custody Tracking**: Complete chain of custody recording
- **Provenance Verification**: Cryptographic proof of origin and journey
- **Transfer Management**: Secure transfer of product ownership
- **Event Logging**: Immutable record of all supply chain events
- **Quality Checkpoints**: Track quality control and compliance events
- **Batch Management**: Handle product batches and SKUs
- **Multi-Party Access**: Stakeholder visibility with permission controls

## Architecture

### Product Registry Contract

- Registers products with unique identifiers
- Tracks custody chain with timestamps
- Records transfer events and verifications
- Manages quality control checkpoints
- Enables provenance queries

## Use Cases

1. **Food Safety**: Farm-to-table traceability
2. **Pharmaceuticals**: Drug supply chain verification
3. **Luxury Goods**: Authenticity verification
4. **Electronics**: Component tracking
5. **Compliance**: Regulatory audit trails
6. **Recalls**: Quick product identification

## Getting Started

```bash
git clone https://github.com/LaureLinzy082/supply-chain-tracker.git
cd supply-chain-tracker
npm install
clarinet check
```

## License

MIT License
