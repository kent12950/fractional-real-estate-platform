# Ufractional real estate platform

A revolutionary real estate investment platform that enables fractional ownership of properties through blockchain tokenization. Property owners can tokenize their assets to unlock liquidity while investors can purchase fractions of high-value properties with minimal capital requirements. The platform includes automated rental income distribution, property management voting rights, and secondary market trading for property tokens.

## Overview

This project implements a comprehensive blockchain solution using Clarity smart contracts on the Stacks blockchain.

## Smart Contracts


### property-tokenizer
Core contract that tokenizes real estate properties into fractions, manages ownership records, and handles property registration and verification processes.


### rental-distributor
Automatically distributes rental income to fractional owners based on their ownership percentage and manages property-related expenses and maintenance costs.


### governance-voting
Enables fractional property owners to vote on major property decisions including renovations, management changes, and sale proposals with voting power proportional to ownership stake.


## Getting Started

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet)
- [Node.js](https://nodejs.org/)
- [Git](https://git-scm.com/)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/kent12950/fractional-real-estate-platform.git
cd fractional-real-estate-platform
```

2. Install dependencies:
```bash
clarinet install
```

3. Run tests:
```bash
clarinet test
```

## Testing

Run all tests with:
```bash
clarinet test
```

## Deployment

Deploy to testnet:
```bash
clarinet deployments apply
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

This project is licensed under the MIT License.
