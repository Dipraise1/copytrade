# Copy Trade App - Ethereum

A decentralized copy trading application built on Ethereum that allows users to create and join trading pools with USDT deposits. The smart contract handles pool management, timer functionality, and profit/loss distribution in a trustless and transparent manner.

## Features

- **Smart Contract Management**: Handles deposits, pool filling (max 10 participants), 7-day timer, and profit/loss distribution
- **USDT Integration**: Uses USDT (Tether) for deposits and withdrawals
- **Trustless & Transparent**: All operations are on-chain and verifiable
- **Modern Frontend**: React-based web interface with wallet integration
- **Real-time Updates**: Live pool status and participant information

## Architecture

### Smart Contracts
- **CopyTradePool.sol**: Main contract managing pools, deposits, and distributions
- **MockUSDT.sol**: Test USDT token for local development

### Frontend
- **React + Vite**: Modern frontend framework
- **Wagmi + RainbowKit**: Web3 wallet integration
- **Tailwind CSS**: Styling and responsive design

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Git
- MetaMask or compatible Web3 wallet
- USDT tokens for testing

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd copytradedapp
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install
   
   # Install contract dependencies
   cd contracts
   npm install
   
   # Install frontend dependencies
   cd ../frontend
   npm install
   ```

3. **Set up environment variables**
   ```bash
   # Copy environment files
   cp contracts/env.example contracts/.env
   cp frontend/env.example frontend/.env
   
   # Edit the .env files with your configuration
   ```

## Development

### Smart Contracts

1. **Start local Hardhat node**
   ```bash
   cd contracts
   npm run dev
   ```

2. **Deploy contracts**
   ```bash
   # In a new terminal
   cd contracts
   npm run deploy
   ```

3. **Run tests**
   ```bash
   npm run test
   ```

### Frontend

1. **Start development server**
   ```bash
   cd frontend
   npm run dev
   ```

2. **Open browser**
   Navigate to `http://localhost:3000`

## Usage

### Creating a Pool

1. Connect your wallet
2. Click "Create Pool" in the sidebar
3. Confirm the transaction
4. Your pool will appear in the pool list

### Joining a Pool

1. Browse available pools
2. Click "Join Pool" on a pool you want to join
3. Enter your deposit amount (minimum 100 USDT)
4. Approve USDT spending and confirm the transaction

### Pool Management

- **Pool Status**: Shows active, full, expired, or closed
- **Time Remaining**: Displays countdown timer
- **Participants**: Shows current and maximum participants
- **Deposits**: Total USDT deposited in the pool

## Smart Contract Details

### Pool Lifecycle

1. **Creation**: Anyone can create a pool
2. **Joining**: Users deposit USDT to join (max 10 participants)
3. **Timer**: 7-day countdown starts with first participant
4. **Closing**: Pool closes when full or timer expires
5. **Distribution**: Profits/losses distributed proportionally

### Key Functions

- `createPool()`: Creates a new trading pool
- `joinPool(poolId, amount)`: Joins a pool with USDT deposit
- `closePool(poolId)`: Closes a pool and distributes funds
- `getPoolInfo(poolId)`: Returns pool information
- `getTimeRemaining(poolId)`: Returns time left in pool

### Security Features

- **ReentrancyGuard**: Prevents reentrancy attacks
- **Pausable**: Emergency pause functionality
- **Ownable**: Owner controls for emergency functions
- **Input Validation**: Comprehensive parameter validation

## Deployment

### Local Development

1. Start Hardhat node: `npm run dev` (in contracts directory)
2. Deploy contracts: `npm run deploy`
3. Update frontend .env with contract addresses
4. Start frontend: `npm run dev` (in frontend directory)

### Testnet (Sepolia)

1. Configure .env with Sepolia RPC URL and private key
2. Deploy: `npm run deploy:sepolia`
3. Update frontend .env with deployed contract addresses

### Mainnet

1. Configure .env with mainnet RPC URL and private key
2. Deploy: `npm run deploy:mainnet`
3. Verify contracts on Etherscan
4. Update frontend .env with deployed contract addresses

## Testing

```bash
cd contracts
npm run test
```

Tests cover:
- Pool creation and management
- User joining and deposits
- Timer functionality
- Pool closing and distribution
- Edge cases and error conditions

## Security Considerations

- **Audit Required**: This is a prototype - professional audit needed for production
- **USDT Integration**: Ensure proper USDT contract integration
- **Gas Optimization**: Consider gas costs for all operations
- **Access Control**: Review owner functions and permissions

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Disclaimer

This software is provided as-is for educational purposes. Use at your own risk. Always conduct thorough testing and security audits before using in production.

## Support

For questions or issues:
- Create an issue in the repository
- Check the documentation
- Review the smart contract code

## Roadmap

- [ ] Advanced trading strategies
- [ ] Multi-token support
- [ ] Mobile app
- [ ] Analytics dashboard
- [ ] Governance token
- [ ] Insurance mechanisms

# copytrade
