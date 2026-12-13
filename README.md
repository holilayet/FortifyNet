# FortifyNet

A Solidity smart contract for storing hashed data records on-chain, built with [Hardhat](https://hardhat.org/) and [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/) v5.

The `Fortifynet` contract lets anyone create tamper-evident records (the keccak256 hash of arbitrary data, plus creator and timestamp), look them up by ID, deactivate them, and create up to 100 records in a single batch. The owner can pause and unpause the contract; creation functions are reentrancy-guarded.

## Contract

`contracts/Fortifynet.sol` — `Fortifynet is Ownable, ReentrancyGuard, Pausable`

| Function | Description |
| --- | --- |
| `createRecord(bytes data)` | Store a new record, returns its `recordId` (reverts on empty data or duplicate ID) |
| `getRecord(bytes32 recordId)` | Return a record's `dataHash`, `creator`, `timestamp` and `isActive` flag |
| `deactivateRecord(bytes32 recordId)` | Deactivate a record — only its creator or the owner |
| `batchCreateRecords(bytes[] dataArray)` | Create up to 100 records in one transaction (`MAX_BATCH_SIZE`) |
| `pause()` / `unpause()` | Owner-only circuit breaker |
| `getUserStats(address user)` | Number of operations performed by an address |
| `totalOperations` / `userOperations` | Public counters |

Custom errors: `InvalidInput`, `RecordNotFound`, `RecordAlreadyExists`, `Unauthorized`.

## Requirements

- Node.js 18+
- npm

## Installation

```bash
git clone https://github.com/holilayet/FortifyNet.git
cd FortifyNet
npm install
```

## Usage

```bash
# Compile
npx hardhat compile

# Run the tests
npx hardhat test

# Start a local node
npx hardhat node

# Deploy to localhost / Sepolia / mainnet
npm run deploy:local
npm run deploy:sepolia
npm run deploy:mainnet
```

`scripts/deploy.js` deploys the contract and, on live networks, verifies it on Etherscan after 5 block confirmations.

## Configuration

Copy `.env.example` to `.env` and fill in your values:

| Variable | Description |
| --- | --- |
| `PRIVATE_KEY` | Deployer private key (without the `0x` prefix) |
| `SEPOLIA_RPC_URL` / `MAINNET_RPC_URL` | RPC endpoint for the target network |
| `ETHERSCAN_API_KEY` | API key for contract verification |
| `REPORT_GAS` | Set to `true` to enable the gas reporter |

Never commit a real `.env` file — it is ignored by `.gitignore`.

## Tests

`test/Fortifynet.test.js` covers deployment, record creation (including rejecting empty data), batch creation, and access control (only the owner can pause). Run with `npx hardhat test`.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
