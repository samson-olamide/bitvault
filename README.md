# BitVault Pro: Decentralized Asset Portfolio Engine

[![Stacks](https://img.shields.io/badge/Stacks-4.0-blue.svg)](https://docs.stacks.co/)
[![Clarity](https://img.shields.io/badge/Clarity-3.0-orange.svg)](https://docs.stacks.co/clarity)
[![License](https://img.shields.io/badge/License-ISC-green.svg)](LICENSE)

## Overview

BitVault Pro is a sophisticated Bitcoin Layer-2 portfolio management protocol built on the Stacks blockchain. It delivers institutional-grade asset allocation and automated rebalancing capabilities, designed for Bitcoin maximalists who demand precision, security, and complete decentralized control over their digital wealth.

### Key Features

- **Multi-Asset Portfolio Construction**: Create custom portfolios with up to 10 different tokens per portfolio
- **Autonomous Rebalancing**: Time-based rebalancing triggers with 24-hour intervals
- **Gas-Optimized Operations**: Leverages Bitcoin's security model through Stacks Layer-2
- **Enterprise-Level Security**: Comprehensive error handling and access control mechanisms
- **Scalable Architecture**: Supports complex investment strategies and portfolio management

## System Architecture

### Contract Architecture

The BitVault smart contract is structured into several key components:

```
BitVault Contract
├── Error Definitions & Constants
├── Protocol Variables & System Constants
├── Data Storage Maps
│   ├── Portfolios
│   ├── PortfolioAssets
│   └── UserPortfolios
├── Read-Only Functions
├── Private Utility Functions
├── Public Interface Functions
└── Administrative Functions
```

### Data Models

#### Portfolio Structure
```clarity
{
  owner: principal,           // Portfolio owner
  created-at: uint,          // Block height of creation
  last-rebalanced: uint,     // Last rebalancing timestamp
  total-value: uint,         // Total portfolio value
  active: bool,              // Portfolio status
  token-count: uint          // Number of tokens in portfolio
}
```

#### Asset Allocation
```clarity
{
  target-percentage: uint,    // Target allocation (basis points)
  current-amount: uint,      // Current token amount
  token-address: principal   // Token contract address
}
```

## Data Flow

### Portfolio Creation Flow

```mermaid
graph TD
    A[User Initiates Portfolio Creation] --> B[Validate Input Parameters]
    B --> C[Check Token Count ≤ 10]
    C --> D[Validate Percentage Allocations]
    D --> E[Create Portfolio Record]
    E --> F[Initialize Asset Allocations]
    F --> G[Update User Portfolio Registry]
    G --> H[Increment Portfolio Counter]
    H --> I[Return Portfolio ID]
```

### Rebalancing Flow

```mermaid
graph TD
    A[User Triggers Rebalance] --> B[Verify Portfolio Ownership]
    B --> C[Check Portfolio Active Status]
    C --> D[Validate Time Since Last Rebalance]
    D --> E[Execute Rebalancing Logic]
    E --> F[Update Portfolio Timestamp]
    F --> G[Return Success]
```

## Core Functions

### Public Functions

#### `create-portfolio`
Creates a new portfolio with specified token allocations.

```clarity
(create-portfolio 
  (initial-tokens (list 10 principal))
  (percentages (list 10 uint))
) → (response uint uint)
```

**Parameters:**
- `initial-tokens`: List of token contract addresses (max 10)
- `percentages`: Corresponding allocation percentages in basis points

**Returns:** Portfolio ID on success

#### `rebalance-portfolio`
Rebalances an existing portfolio based on target allocations.

```clarity
(rebalance-portfolio (portfolio-id uint)) → (response bool uint)
```

#### `update-portfolio-allocation`
Updates the target allocation for a specific token in a portfolio.

```clarity
(update-portfolio-allocation 
  (portfolio-id uint)
  (token-id uint)
  (new-percentage uint)
) → (response bool uint)
```

### Read-Only Functions

#### `get-portfolio`
Retrieves portfolio information by ID.

```clarity
(get-portfolio (portfolio-id uint)) → (optional portfolio-data)
```

#### `get-user-portfolios`
Returns all portfolio IDs owned by a specific user.

```clarity
(get-user-portfolios (user principal)) → (list 20 uint)
```

#### `calculate-rebalance-amounts`
Calculates rebalancing requirements for a portfolio.

```clarity
(calculate-rebalance-amounts (portfolio-id uint)) → (response rebalance-info uint)
```

## Protocol Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `MAX-TOKENS-PER-PORTFOLIO` | 10 | Maximum tokens per portfolio |
| `BASIS-POINTS` | 10000 | Percentage calculation base (100% = 10000) |
| `REBALANCE-INTERVAL` | 144 blocks | ~24 hours rebalancing interval |
| `PROTOCOL-FEE` | 25 basis points | 0.25% protocol fee |

## Error Codes

| Code | Error | Description |
|------|-------|-------------|
| 100 | `ERR-NOT-AUTHORIZED` | Insufficient permissions |
| 101 | `ERR-INVALID-PORTFOLIO` | Portfolio doesn't exist or inactive |
| 102 | `ERR-INSUFFICIENT-BALANCE` | Insufficient token balance |
| 103 | `ERR-INVALID-TOKEN` | Invalid token contract |
| 104 | `ERR-REBALANCE-FAILED` | Rebalancing operation failed |
| 105 | `ERR-PORTFOLIO-EXISTS` | Portfolio already exists |
| 106 | `ERR-INVALID-PERCENTAGE` | Invalid percentage allocation |
| 107 | `ERR-MAX-TOKENS-EXCEEDED` | Too many tokens in portfolio |
| 108 | `ERR-LENGTH-MISMATCH` | Token/percentage array length mismatch |
| 109 | `ERR-USER-STORAGE-FAILED` | User portfolio storage failed |
| 110 | `ERR-INVALID-TOKEN-ID` | Invalid token identifier |

## Development Setup

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [Git](https://git-scm.com/)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/samson-olamide/bitvault.git
cd bitvault
```

2. Install dependencies:
```bash
npm install
```

3. Check contract syntax:
```bash
clarinet check
```

### Testing

Run the test suite:
```bash
npm test
```

Run tests with coverage:
```bash
npm run test:report
```

Watch mode for development:
```bash
npm run test:watch
```

### Project Structure

```
bitvault/
├── contracts/
│   └── bitvault.clar          # Main contract
├── tests/
│   └── bitvault.test.ts       # Test suite
├── settings/
│   ├── Devnet.toml           # Development network config
│   ├── Testnet.toml          # Testnet configuration
│   └── Mainnet.toml          # Mainnet configuration
├── Clarinet.toml             # Clarinet project config
├── package.json              # Node.js dependencies
└── README.md                 # This file
```

## Security Considerations

### Access Control
- Portfolio ownership validation on all modification operations
- Protocol owner controls for administrative functions
- Strict authorization checks prevent unauthorized access

### Input Validation
- Comprehensive percentage validation (0-10000 basis points)
- Token count limits enforced
- Array length matching for tokens and percentages

### State Management
- Atomic operations prevent partial state updates
- Proper error handling with descriptive error codes
- Safe arithmetic operations with overflow protection

## Deployment

### Testnet Deployment

1. Configure testnet settings in `settings/Testnet.toml`
2. Deploy using Clarinet:
```bash
clarinet deployments generate --testnet
clarinet deployments apply --testnet
```

### Mainnet Deployment

1. Configure mainnet settings in `settings/Mainnet.toml`
2. Deploy to mainnet:
```bash
clarinet deployments generate --mainnet
clarinet deployments apply --mainnet
```

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and add tests
4. Ensure all tests pass: `npm test`
5. Commit your changes: `git commit -m "Add feature"`
6. Push to the branch: `git push origin feature-name`
7. Submit a pull request

## License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## Roadmap

- [ ] Integration with major Stacks DeFi protocols
- [ ] Advanced rebalancing strategies (momentum, mean reversion)
- [ ] Portfolio performance analytics
- [ ] Multi-signature portfolio management
- [ ] Cross-chain asset support
- [ ] Automated yield farming integration

## Support

For questions, issues, or feature requests:

- Open an [issue](https://github.com/samson-olamide/bitvault/issues)
- Join our [Discord community](https://discord.gg/bitvault)
- Follow us on [Twitter](https://twitter.com/bitvault_pro)

---

**Disclaimer**: This software is experimental and under active development. Use at your own risk and conduct thorough testing before deploying with real assets.
