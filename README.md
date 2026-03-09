# 🌿 EcoBond - Blockchain-Based Green Bond Investment Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Built with Solidity](https://img.shields.io/badge/Solidity-^0.8.0-blue)](https://soliditylang.org/)
[![Node.js Backend](https://img.shields.io/badge/Node.js-Express-green)](https://nodejs.org/)
[![Chainlink CRE Integration](https://img.shields.io/badge/Chainlink-CRE-red)](https://docs.chain.link/)

A full-stack green bond investment platform that tokenizes environmental projects and enables USDC-backed investments through a sophisticated blockchain ecosystem. EcoBond combines **smart contracts**, **IoT data simulators**, and **Chainlink CRE workflows** to create a transparent, measurable impact investment system.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Chainlink Integration Files](#-chainlink-integration-files)
- [Quick Start](#quick-start)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running All Services](#running-all-services)
- [Component Documentation](#component-documentation)
    - [Chainlink CRE Workflow](#chainlink-cre-workflow)
  - [Smart Contracts (Solidity)](#smart-contracts-solidity)
  - [IoT Simulation Backend](#iot-simulation-backend)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [API Reference](#api-reference)
- [Testing](#testing)

---

## Project Overview

EcoBond is a blockchain-based platform that democratizes investment in environmental projects. The platform enables:

✅ **Tokenization of Environmental Projects** - Projects are represented as NFTs (ERC-721)  
✅ **USDC-Backed Investment Shares** - Fungible investment tokens (ERC-4626 vault)  
✅ **Off-Chain Impact Scoring** - Powered by Chainlink CRE for real-time environmental metrics  
✅ **IoT Data Integration** - Real-world data from solar farms and satellite imagery  
✅ **Transparent Impact Tracking** - Verifiable, on-chain project metrics and performance

### Key Features

- **Dual-Token Architecture**: ERC-4626 vault for shares + ERC-721 registry for project identity
- **Chainlink CRE Integration**: Off-chain computation and oracle-based impact scoring
- **Real-Time IoT Simulation**: Solar farm monitoring and satellite imagery analysis
- **Secure Asset Management**: USDC token transfers with Chainlink forwarder pattern
- **Investor Dashboard Ready**: Built for transparency and impact measurement

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     EcoBond Ecosystem                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Smart Contracts Layer (Foundry/Solidity)                │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │ │
│  │  │ InvestmentMod│  │ ProjectMod   │  │ CREentrypoint│    │ │
│  │  │   (ERC-4626) │  │  (ERC-721)   │  │  (Oracle)    │    │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘    │ │
│  └────────────────────────────────────────────────────────────┘ │
│                           ↑                                       │
│  ┌────────────────────────┼────────────────────────────────────┐ │
│  │  Chainlink CRE Workflow (TypeScript)                        │ │
│  │  - Cron triggers for scheduled updates                      │ │
│  │  - Reads IoT data and processes impact scores              │ │
│  │  - Writes ProjectDetails to blockchain                      │ │
│  └────────────────────────┼────────────────────────────────────┘ │
│                           ↑                                       │
│  ┌────────────────────────┼────────────────────────────────────┐ │
│  │  IoT Simulation Backend (Node.js/Express)                   │ │
│  │  ┌──────────────┐  ┌──────────────────┐                    │ │
│  │  │ Solar Farm   │  │ Satellite Imagery│                    │ │
│  │  │ Simulator    │  │ AI Simulator     │                    │ │
│  │  └──────────────┘  └──────────────────┘                    │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

## 🔗 Chainlink Integration Files

### Smart Contracts (Using Chainlink CRE)
- [`Contracts/src/CREentrypoint.sol`](Contracts/src/CREentrypoint.sol) - Receives Chainlink CRE reports via trusted forwarder
- [`Contracts/src/libraries/ReceiverTemplate.sol`](Contracts/src/libraries/ReceiverTemplate.sol) - Base contract for Chainlink forwarder integration
- [`Contracts/src/interfaces/IReceiver.sol`](Contracts/src/interfaces/IReceiver.sol) - Interface for receiving Chainlink reports
- [`Contracts/src/interfaces/IProjectMod.sol`](Contracts/src/interfaces/IProjectMod.sol) -Defines ProjectDetails struct used in CRE reports
- [`Contracts/src/ProjectMod.sol`](Contracts/src/ProjectMod.sol) - Receives decoded impact scores from CREentrypoint

### Deployment Scripts
- [`Contracts/script/DeployEcobond.s.sol`](Contracts/script/DeployEcobond.s.sol) - Deploys CREentrypoint with forwarder configuration
- [`Contracts/script/CREhelper.sol`](Contracts/script/CREhelper.sol) - Helper contract for CRE forwarder addresses by chain ID

### Chainlink CRE Workflow (TypeScript)
- [`EcoBond-CRE/project.yaml`](EcoBond-CRE/project.yaml) - Project-level CRE configuration
- [`EcoBond-CRE/secrets.yaml`](EcoBond-CRE/secrets.yaml) - Secret references for CRE
- [`EcoBond-CRE/first-workflow/main.ts`](EcoBond-CRE/first-workflow/main.ts) - Workflow entrypoint with CRE SDK
- [`EcoBond-CRE/first-workflow/workflow.yaml`](EcoBond-CRE/first-workflow/workflow.yaml) - Workflow manifest and targets
- [`EcoBond-CRE/first-workflow/controllers/onCronTrigger-Write.ts`](EcoBond-CRE/first-workflow/controllers/onCronTrigger-Write.ts) - Core logic: fetches IoT data, encodes reports, writes to blockchain
- [`EcoBond-CRE/first-workflow/config.staging.json`](EcoBond-CRE/first-workflow/config.staging.json) - Staging config (Sepolia testnet)
- [`EcoBond-CRE/first-workflow/config.production.json`](EcoBond-CRE/first-workflow/config.production.json) - Production config
- [`EcoBond-CRE/first-workflow/package.json`](EcoBond-CRE/first-workflow/package.json) - Depends on @chainlink/cre-sdk

### Test Files
- [`Contracts/test/CREentrypoint.t.sol`](Contracts/test/CREentrypoint.t.sol) - Tests for Chainlink report processing

### Contract & Token Flow

```
Investor
   │
   ├─ deposit(USDC)
   │     ↓
   ├──→ InvestmentMod (ERC-4626 Vault)
   │     │
   │     ├─ Transfer USDC
   │     ├─ Mint EBS Shares (ERC-4626)
   │     └─ Call fundProject()
   │           ↓
   │      ProjectMod (ERC-721)
   │           │
   │           └─ Receives USDC
   │           └─ Updates project details
   │
   └─ getProjectScore() via CREentrypoint
         ↓
      Chainlink CRE (Off-Chain Scoring)
         ↓
      Oracle Reports Impact Metrics
```

### Dual-Token System Explained

**EBS (Ecobond Shares) - ERC-4626 Vault**

- Fungible investment tokens
- Represent fractional ownership of projects
- Asset: USDC (6 decimals)
- Shares: EBS (18 decimals)
- Decimal offset: 12

**Project NFTs - ERC-721 Registry**

- Unique project identities
- One-to-one mapping to environmental projects
- Immutable metadata
- Routes USDC funds to project implementers

---

## Quick Start

### Prerequisites

Before starting, ensure you have the following installed:

- **Node.js** >= 16.0.0
- **npm** or **bun** package manager
- **Foundry** (for Solidity development) - [Install](https://book.foundry.sh/getting-started/installation)
- **Git**
- **Solc** (Solidity compiler)
- A `.env` file with required secrets (see component docs)

### Installation

#### 1. Clone the Repository with Submodules

```bash
# Clone the repository and its submodules
git clone --recurse-submodules https://github.com/Ecobond/EcoBond-Backend.git
cd EcoBond-Backend

# If you already cloned without submodules, you can initialize them manually:
# git submodule update --init --recursive
```

#### 2. Install Smart Contracts Dependencies

```bash
cd contracts
# Dependencies are managed as git submodules, so forge install is not needed.
# Just build to compile:
forge build
```

#### 3. Install IoT Backend Dependencies

```bash
cd ../EcoBond-Backend-IOT-Simulation
npm install
```

#### 4. Install CRE Workflow Dependencies

```bash
cd ../ecobond-cre/first-workflow
bun install
# or
npm install
```

### Running All Services

To run the complete system locally:

#### Terminal 1: Start IoT Simulation Backend

```bash
cd EcoBond-Backend-IOT-Simulation
npm run dev
# Server runs on http://localhost:5000
```

#### Terminal 2: Run Contracts (Tests/Local Deployment)

```bash
cd contracts
forge test                    # Run all tests
forge script script/DeployEcobond.s.sol:DeployEcobond \
--rpc-url <RPC_URL> \
--account <KEYSTORE_ACCOUNT> \
--sender <SENDER_ADDRESS> \ #optional
--broadcast \
--verify #optional
```

#### Terminal 3: Run CRE Workflow Simulation

```bash
cd ecobond-cre
cre workflow simulate first-workflow --target=staging-settings
```

---

## Component Documentation

### Chainlink CRE Workflow

Located in: [`ecobond-cre/`](ecobond-cre/)

#### Overview

TypeScript-based Chainlink CRE (Compute, Read, Execute) workflow that:

1. **Reads** IoT data from Solar Farm and Satellite simulators
2. **Computes** impact scores and environmental metrics
3. **Executes** on-chain updates via smart contracts

#### Architecture

```
┌──────────────────────────────────────────┐
│  Cron Trigger                            │
│  Schedule: Configurable (e.g., 0 0 * * *)│
└─────────────────┬────────────────────────┘
                  │
          ┌───────▼────────┐
          │  writeDataOnchain
          │  Controller    │
          └───────┬────────┘
                  │
      ┌───────────┼────────────┐
      │           │            │
    Read      Compute      Execute
  IoT Data  Impact Score   On-Chain
      │           │            │
      └───────────┼────────────┘
                  │
          ┌───────▼────────┐
          │  CREentrypoint │
          │  Contract      │
          └────────────────┘
```

#### Technology Stack

- **Runtime**: Node.js/Bun
- **Language**: TypeScript
- **CRE SDK**: @chainlink/cre-sdk 1.0.9
- **Dev Tools**: TypeScript compiler, Bun bundler
- **Time-Based Triggers**: Cron capabilities

#### Project Structure

```
EcoBond-CRE/
├── project.yaml              # Project-level CRE settings
├── secrets.yaml              # Secret references
└── first-workflow/
    ├── main.ts               # Workflow entrypoint
    ├── workflow.yaml         # Workflow manifest
    ├── package.json
    ├── tsconfig.json
    ├── config.staging.json   # Staging environment config
    ├── config.production.json # Production environment config
    ├── controllers/
    │   └── onCronTrigger-Write.ts  # Data processing logic
    └── utils/
        └── config.ts         # Configuration utilities
```

#### Setup & Running

```bash
# Navigate to workflow directory
cd ecobond-cre/first-workflow

# Install dependencies using bun (recommended)
bun install

# Configure environment
export CRE_ETH_PRIVATE_KEY=0x...

# Simulate workflow (from EcoBond-CRE directory)
cd ..
cre workflow simulate first-workflow --target=staging-settings

# Schedule workflow (deployment)
cre workflow deploy first-workflow --target=production-settings
```

#### Configuration

**`config.staging.json`** - Development/testing configuration

```json
{
  "schedule": "*/5 * * * *",
  "contractAddress": "0x...",
  "rpcUrl": "http://localhost:8545",
  "gasLimit": 500000
}
```

**`config.production.json`** - Live deployment configuration

```json
{
  "schedule": "0 0 * * *",
  "contractAddress": "0x...",
  "rpcUrl": "https://...",
  "gasLimit": 500000
}
```

#### Workflow Execution Flow

1. **Trigger**: Cron schedule fires (e.g., daily at midnight)
2. **Read**: Fetch data from IoT simulators via HTTP
3. **Compute**: Calculate impact scores and metrics
4. **Build Report**: Encode ProjectDetails[] into bytes
5. **Execute**: Call CREentrypoint.onReport() on blockchain
6. **Update**: ProjectMod updates with new metrics

#### Key Files

**`main.ts`** - Workflow initialization

```typescript
import { CronCapability, handler, Runner } from "@chainlink/cre-sdk";
import { Config } from "./utils/config";
import { writeDataOnchain } from "./controllers/onCronTrigger-Write";

const initWorkflow = (config: Config) => {
  const cron = new CronCapability();
  return [
    handler(cron.trigger({ schedule: config.schedule }), writeDataOnchain),
  ];
};

export async function main() {
  const runner = await Runner.newRunner<Config>();
  await runner.run(initWorkflow);
}
```

**`controllers/onCronTrigger-Write.ts`** - Data processing

- Fetch IoT readings from backend
- Retrieve satellite analysis data
- Aggregate impact scores
- Encode and send to blockchain

---

### Smart Contracts (Solidity)

Located in: [`contracts/`](contracts/)

#### Architecture

**InvestmentMod (ERC-4626)**

- Vault contract for managing USDC deposits
- Mints EBS shares to investors
- Funds projects and tracks vault performance
- Implements standard ERC-4626 methods: `deposit()`, `withdraw()`, `maxDeposit()`, `maxWithdraw()`

**ProjectMod (ERC-721)**

- Registry of environmental projects
- Mints NFTs for each unique project
- Stores and updates ProjectDetails:
  - Impact metrics (carbon offset, water saved, etc.)
  - Funding status
  - Owner address
  - Impact scores
- Functions: `registerProject()`, `updateProjects()`, `getProjectScore()`

**CREentrypoint**

- Receives Chainlink CRE reports
- Decodes ProjectDetails from off-chain data
- Forwards updates to ProjectMod
- Acts as Oracle bridge between off-chain and on-chain

**ReceiverTemplate (Library)**

- Base implementation for Chainlink forwarder integration
- Handles message authenticity verification
- Provides report processing pipeline

#### Key Contracts

```
contracts/
├── src/
│   ├── CREentrypoint.sol           # Oracle entry point
│   ├── InvestmentMod.sol           # ERC-4626 vault
│   ├── ProjectMod.sol              # ERC-721 registry
│   ├── interfaces/
│   │   ├── IProjectMod.sol         # Interface definitions
│   │   └── IReceiver.sol
│   └── libraries/
│       └── ReceiverTemplate.sol    # Forwarder integration
├── script/
│   ├── DeployEcobond.s.sol         # Main deployment script
│   └── CREhelper.sol               # Deployment helpers
├── test/
│   ├── CREentrypoint.t.sol         # Oracle tests
│   ├── InvestmentMod.t.sol         # Vault tests
│   └── ProjectMod.t.sol            # Registry tests
└── foundry.toml                    # Foundry configuration
```

#### Setup & Deployment

```bash
# Navigate to contracts directory
cd contracts

# Build contracts
forge build

# Run all tests
forge test

# Run specific test file
forge test --match-path test/InvestmentMod.t.sol

# Deploy to network
forge script script/DeployEcobond.s.sol --rpc-url <RPC_URL> --broadcast
```

#### Environment Variables for Contracts

```env
# In Contracts/.env
ETH_PRIVATE_KEY=0x...           # Private key for deployments
L2_RPC_URL=http://localhost:8545
ETHERSCAN_API_KEY=...           # For verification
```

### IoT Simulation Backend

Located in: [`EcoBond-Backend-IOT-Simulation/`](EcoBond-Backend-IOT-Simulation/)

#### Overview

A Node.js/Express backend that simulates real-world environmental data:

1. **Solar Farm IoT Devices** - Real-time power generation monitoring
2. **Satellite Imagery AI** - Forest monitoring and carbon analysis

#### Technology Stack

- **Runtime**: Node.js
- **Framework**: Express.js 4.18.2
- **Logging**: Winston 3.8.2 + Morgan 1.10.0
- **Development**: nodemon
- **Configuration**: dotenv

#### Features

##### Solar Farm Simulator

- **Real-time power output** with daily solar cycle simulation
- **Multiple independent devices** with configurable capacity
- **Environmental metrics**: Temperature, humidity, efficiency
- **Historical data tracking** (up to 1000 readings/device)
- **Online/offline status** management
- **Aggregate statistics** computation

**Example Devices:**

```
1: California Solar Farm (500 kW capacity)
2: Texas Solar Farm (750 kW capacity)
3: Arizona Solar Farm (600 kW capacity)
```

##### Satellite Imagery Simulator

- **Forest density analysis** simulation
- **Deforestation detection** with trend analysis
- **Carbon stock estimation** based on biomass
- **NDVI vegetation index** calculation
- **Cloud cover assessment** for data quality

**Simulated Regions:**

- Amazon Basin
- Congo Basin
- Southeast Asia
- Boreal Forest

#### Project Structure

```
EcoBond-Backend-IOT-Simulation/
├── controllers/
│   ├── solarController.js       # Solar API handlers
│   └── satelliteController.js   # Satellite API handlers
├── routes/
│   ├── solar.js                 # Solar endpoints
│   └── satellite.js             # Satellite endpoints
├── simulators/
│   ├── SolarFarmSimulator.js    # IoT device simulator
│   └── SatelliteImagery.js    # Forest analyzer
├── utils/
│   ├── logger.js                # Winston logging setup
│   └── morgan.js                # HTTP logging config
├── index.js                     # Express server setup
├── package.json
├── README.md                    # Component README
├── API_GUIDE.md                 # Detailed API examples
└── logs/
    ├── combined.log
    └── error.log
```

#### Setup & Running

```bash
# Navigate to backend directory
cd EcoBond-Backend-IOT-Simulation

# Install dependencies
npm install

# Create .env file (optional)
cat > .env << EOF
PORT=5000
NODE_ENV=development
LOG_LEVEL=info
EOF

# Run in development mode (with hot reload)
npm run dev

# Or run
npm start
```

Server runs on: **http://localhost:5000**

#### Key Endpoints

**Health Check**

```
GET /health
Response: { "message": "Server is running" }
```

**Solar Farm API**

```
GET     /api/solar/devices                      # List all devices
POST    /api/solar/devices                      # Register new device
GET     /api/solar/readings                     # All current readings
GET     /api/solar/devices/:deviceId/reading    # Single device reading
GET     /api/solar/devices/:deviceId/history    # Historical data
GET     /api/solar/statistics/:deviceId         # Device statistics
PATCH   /api/solar/devices/:deviceId/status     # Toggle online/offline
```

**Satellite imagery API**

```
POST    /api/satellite/capture                           # Capture image
GET     /api/satellite/regions                           # Available regions
GET     /api/satellite/analysis/forest-density           # Forest analysis
GET     /api/satellite/analysis/ndvi/:region             # Vegetation trend
GET     /api/satellite/analysis/deforestation/:region    # Deforestation
GET     /api/satellite/analysis/carbon/:region           # Carbon estimation
GET     /api/satellite/metadata/:imageId                 # Image details
```

#### Sample Requests

**Add Solar Device**

```bash
curl -X POST http://localhost:5000/api/solar/devices \
  -H "Content-Type: application/json" \
  -d '{
    "deviceId": 14,
    "farmName": "Nevada Solar Park",
    "capacity": 850
  }'
```

**Get Solar Readings**

```bash
curl http://localhost:5000/api/solar/readings
```

**Capture Satellite Image**

```bash
curl -X POST http://localhost:5000/api/satellite/capture \
  -H "Content-Type: application/json" \
  -d '{
    "region": "Amazon Basin",
    "timestamp": 1678886400000
  }'
```

## Project Structure

```
EcoBond-Backend/
│
├── Contracts/                                    # Smart Contracts (Solidity)
│   ├── foundry.toml                            # Foundry configuration
│   ├── README.md                               # Contracts documentation
│   ├── remappings.txt                          # Import paths
│   ├── script/
│   │   ├── DeployEcobond.s.sol                # Deployment script
│   │   └── CREhelper.sol                       # Deployment helpers
│   ├── src/
│   │   ├── CREentrypoint.sol                   # Oracle entry point
│   │   ├── InvestmentMod.sol                   # ERC-4626 vault
│   │   ├── ProjectMod.sol                      # ERC-721 registry
│   │   ├── interfaces/
│   │   │   ├── IProjectMod.sol
│   │   │   └── IReceiver.sol
│   │   └── libraries/
│   │       └── ReceiverTemplate.sol            # Forwarder integration
│   ├── test/
│   │   ├── CREentrypoint.t.sol
│   │   ├── InvestmentMod.t.sol
│   │   └── ProjectMod.t.sol
│   └── lib/                                    # External dependencies
│       ├── forge-std/
│       ├── openzeppelin-contracts/
│       └── solady/
│
├── EcoBond-Backend-IOT-Simulation/             # IoT Simulation API
│   ├── index.js                                # Express server
│   ├── package.json
│   ├── README.md
│   ├── API_GUIDE.md
│   ├── SIMULATOR_SUMMARY.md
│   ├── controllers/
│   │   ├── solarController.js                  # Solar API handlers
│   │   └── satelliteController.js              # Satellite API handlers
│   ├── routes/
│   │   ├── solar.js                            # Solar endpoints
│   │   └── satellite.js                        # Satellite endpoints
│   ├── simulators/
│   │   ├── SolarFarmSimulator.js               # IoT device simulator
│   │   └── SatelliteImageryAI.js               # AI forest analyzer
│   ├── utils/
│   │   ├── logger.js                           # Winston logging
│   │   └── morgan.js                           # HTTP logging
│   └── logs/
│       ├── combined.log
│       └── error.log
│
├── EcoBond-CRE/                                # Chainlink CRE Workflow
│   ├── project.yaml                            # CRE project config
│   ├── secrets.yaml                            # Secret references
│   ├── README.md
│   └── first-workflow/
│       ├── main.ts                             # Workflow entrypoint
│       ├── workflow.yaml                       # Workflow manifest
│       ├── package.json
│       ├── tsconfig.json
│       ├── config.staging.json                 # Staging config
│       ├── config.production.json               # Production config
│       ├── controllers/
│       │   └── onCronTrigger-Write.ts          # Data processing
│       └── utils/
│           └── config.ts                       # Config utilities
│
└── README.md                                   # This file
```

---

## Tech Stack

### Smart Contracts Layer

| Technology       | Version | Purpose                                  |
| ---------------- | ------- | ---------------------------------------- |
| **Solidity**     | ^0.8.0  | Smart contract language                  |
| **Foundry**      | Latest  | Build, test, and deploy framework        |
| **OpenZeppelin** | Latest  | Secure ERC standards (ERC-4626, ERC-721) |
| **Solady**       | Latest  | Gas-optimized utilities                  |
| **Forge-Std**    | Latest  | Testing utilities                        |

### Backend Layer

| Technology     | Version  | Purpose                   |
| -------------- | -------- | ------------------------- |
| **Node.js**    | >=16.0.0 | JavaScript runtime        |
| **Express.js** | 4.18.2   | Web framework             |
| **Winston**    | 3.8.2    | Application logging       |
| **Morgan**     | 1.10.0   | HTTP request logging      |
| **dotenv**     | 16.0.3   | Environment configuration |
| **CORS**       | 2.8.5    | Cross-origin support      |
| **nodemon**    | 2.0.20   | Development auto-reload   |

### Blockchain Integration

| Technology              | Version  | Purpose                         |
| ----------------------- | -------- | ------------------------------- |
| **Chainlink CRE**       | 1.0.9    | Off-chain oracle and automation |
| **Chainlink Forwarder** | Latest   | Secure message forwarding       |
| **USDC Token**          | Standard | Stablecoin for investments      |

### Development Tools

| Tool           | Purpose                         |
| -------------- | ------------------------------- |
| **TypeScript** | Type-safe JavaScript            |
| **Bun**        | Fast JavaScript bundler/runtime |
| **Git**        | Version control                 |

---

## API Reference

### Health & Status

```
GET /health
```

**Response:**

```json
{
  "message": "Server is running"
}
```

### Solar Farm API

#### Get All Devices

```
GET /api/solar/devices
```

**Response:**

```json
{
  "success": true,
  "data": [
    {
      "deviceId": "1",
      "farmName": "California Solar Farm",
      "capacity": 500,
      "lastUpdated": 1678886400000
    }
  ]
}
```

#### Add Solar Device

```
POST /api/solar/devices
```

**Request Body:**

```json
{
  "deviceId": 14,
  "farmName": "Nevada Solar Park",
  "capacity": 850
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "deviceId": "SOLAR-014",
    "farmName": "Nevada Solar Park",
    "capacity": 850,
    "status": "online"
  }
}
```

#### Get Current Readings

```
GET /api/solar/readings
```

**Response:**

```json
{
  "success": true,
  "data": [
    {
      "deviceId": "SOLAR-001",
      "output": 285.5,
      "efficiency": 57.1,
      "temperature": 48.2,
      "humidity": 35.4,
      "status": "online",
      "timestamp": 1678886400000
    }
  ]
}
```

#### Get Device Reading

```
GET /api/solar/devices/:deviceId/reading
```

**Response:**

```json
{
  "success": true,
  "data": {
    "deviceId": "SOLAR-001",
    "output": 285.5,
    "efficiency": 57.1,
    "temperature": 48.2,
    "humidity": 35.4,
    "status": "online",
    "timestamp": 1678886400000
  }
}
```

#### Get Device History

```
GET /api/solar/devices/:deviceId/history?limit=100
```

**Response:**

```json
{
  "success": true,
  "data": [
    {
      "deviceId": "SOLAR-001",
      "output": 285.5,
      "efficiency": 57.1,
      "timestamp": 1678886400000
    }
  ]
}
```

#### Get Device Statistics

```
GET /api/solar/statistics/:deviceId
```

**Response:**

```json
{
  "success": true,
  "data": {
    "deviceId": "1",
    "avgOutput": 325.8,
    "minOutput": 12.3,
    "maxOutput": 487.2,
    "avgEfficiency": 65.2,
    "totalReadings": 245
  }
}
```

#### Toggle Device Status

```
PATCH /api/solar/devices/:deviceId/status
```

**Request Body:**

```json
{
  "status": "offline"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "deviceId": "1",
    "status": "offline"
  }
}
```

### Satellite Imagery API

#### Capture Satellite Image

```
POST /api/satellite/capture
```

**Request Body:**

```json
{
  "region": "Amazon Basin",
  "timestamp": 1678886400000
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "imageId": "SAT-001-2024-03-15",
    "region": "Amazon Basin",
    "timestamp": 1678886400000,
    "cloudCoverage": 15.5,
    "confidence": 0.95
  }
}
```

#### Get Available Regions

```
GET /api/satellite/regions
```

**Response:**

```json
{
  "success": true,
  "data": ["Amazon Basin", "Congo Basin", "Southeast Asia", "Boreal Forest"]
}
```

#### Forest Density Analysis

```
GET /api/satellite/analysis/forest-density
```

**Response:**

```json
{
  "success": true,
  "data": {
    "region": "Amazon Basin",
    "forestDensity": 78.5,
    "cloudCoverage": 15.5,
    "confidence": 0.95,
    "timestamp": 1678886400000
  }
}
```

#### NDVI Vegetation Index

```
GET /api/satellite/analysis/ndvi/:region
```

**Response:**

```json
{
  "success": true,
  "data": {
    "region": "Amazon Basin",
    "ndvi": 0.76,
    "interpretation": "Dense vegetation",
    "trend": "stable",
    "timestamp": 1678886400000
  }
}
```

#### Deforestation Detection

```
GET /api/satellite/analysis/deforestation/:region
```

**Response:**

```json
{
  "success": true,
  "data": {
    "region": "Amazon Basin",
    "deforestationRate": 0.5,
    "hectaresLost": 125,
    "period": "2024-Q1",
    "confidence": 0.92
  }
}
```

#### Carbon Estimation

```
GET /api/satellite/analysis/carbon/:region
```

**Response:**

```json
{
  "success": true,
  "data": {
    "region": "Amazon Basin",
    "carbonSequestration": 285.5,
    "biomass": 425.3,
    "unit": "tons/hectare",
    "timestamp": 1678886400000
  }
}
```

#### Image Metadata

```
GET /api/satellite/metadata/:imageId
```

**Response:**

```json
{
  "success": true,
  "data": {
    "imageId": "SAT-001-2024-03-15",
    "region": "Amazon Basin",
    "captureDate": 1678886400000,
    "resolution": "30m",
    "satellite": "Sentinel-2",
    "cloudCoverage": 15.5,
    "confidence": 0.95
  }
}
```

---

## Testing

### Smart Contract Tests

Run Solidity tests using Foundry:

```bash
cd Contracts

# Run all tests
forge test

# Run with verbose output
forge test -vvv

# Run specific test file
forge test --match-path test/ProjectMod.t.sol

# Run specific test
forge test --match-test testRegisterProject -vvv

# Run with gas reports
forge test --gas-report
```

Test files are located in `Contracts/test/`:

- `CREentrypoint.t.sol` - Oracle functionality
- `InvestmentMod.t.sol` - Vault operations
- `ProjectMod.t.sol` - Project registry

### Backend Tests

Currently, the backend doesn't have automated tests (can be added):

```bash
cd EcoBond-Backend-IOT-Simulation

# Manual API testing with curl
curl http://localhost:5000/api/solar/devices

# Using Postman or similar tool
# (Import the API endpoints from this README)
```

To add tests:

```bash
npm install --save-dev jest supertest
# Create test files in tests/
npm test
```

### Integration Tests

End-to-end testing with all components:

```bash
# Terminal 1: Start backend
cd EcoBond-Backend-IOT-Simulation
npm run dev

# Terminal 2: Deploy contracts
cd Contracts
ANVIL_IP=127.0.0.1 ANVIL_PORT=8545 forge script script/DeployEcobond.s.sol --rpc-url http://localhost:8545 --broadcast --private-key 0x

# Terminal 3: Simulate workflow
cd EcoBond-CRE
cre workflow simulate first-workflow --target=staging-settings
```

---

## Acknowledgments

- Built with **Solidity** and **Foundry** for smart contracts
- Powered by **Chainlink CRE** for off-chain automation
- Backend with **Node.js/Express** and **Winston** logging
- Inspired by environmental impact measurement best practices

---

## Contact

For questions, partnerships, or more information:

📧 **Email**: contact.abel321@gmail.com  
💬 **Telegram**: [abelosaretin](https://t.me/AbelOsaretin)

---

**Made for a sustainable future**
