# 🪙 Private Coin Flipper vs House — Zama FHEVM DApp

Private Coin Flipper vs House models an encrypted biased coin flop between the player and the house.  
The house stores an encrypted bias (heads/tails). The player submits an encrypted choice, and the contract returns only an encrypted outcome: `lose / win / push`, while maintaining an encrypted win counter.

---
## Contract
- **Contract name:** `PrivateCoinFlipperVsHouse`
- **Network:** Sepolia
- **Contract address:** `0x409f8a50e5d64CadE057Eb48a917E40C8320B404` 
- **Relayer SDK:** `@zama-fhe/relayer-sdk` (v0.3.x required)

---

## Features

- Encrypted house bias `euint8`: `0 = heads, 1 = tails`.
- Encrypted player choice `euint8`: `0 = heads, 1 = tails`.
- Homomorphic result flag:
  - 0 = lose
  - 1 = win
  - 2 = push (special condition)
- Encrypted `wins` counter per player (`euint16`), with the option to reveal later.

---

Modern glassmorphic UI built with pure HTML + CSS.  
Powered by Zama Relayer SDK v0.3.0-5 and Ethers.js v6.15.


Zero knowledge of inputs — full privacy preserved

Modern dual-column glassmorphic UI built with pure HTML + CSS

Powered by Zama Relayer SDK v0.3.0 and Ethers.js v6

🛠 Quick Start
Prerequisites

Node.js ≥ 20

npm / yarn / pnpm

MetaMask or any injected Ethereum-compatible wallet

## Installation (development)
1. Clone repo  
```bash
git clone <repo-url>
cd health-metric-zone
Install dependencies (example)

npm install
# or
yarn install

Install Zama Relayer SDK on frontend

npm install @zama-fhe/relayer-sdk @fhevm/solidity ethers

Build & deploy (Hardhat)

npx hardhat clean
npx hardhat compile
npx hardhat deploy --network sepolia
Make sure your hardhat.config.js includes the Zama config and the Solidity version ^0.8.27.


Make sure `hardhat.config.js` has the fhEVM config and Solidity `^0.8.27`.

---

## Frontend (Quickstart)

1. Set `CONFIG.CONTRACT_ADDRESS` in `frontend/index.html`.  
2. Serve `frontend` with a static server.  

**House workflow:**

- Encrypt bias with `add8(bias)` and call:

setHouseBias(bytes32 encBias, bytes attestation)

**Player workflow:**

- Encrypt choice with `add8(choice)` and call:

playFlip(bytes32 encChoice, bytes attestation)


- Get latest flip handle via `resultHandle(address)`.  
- Call `makeMyResultPublic()` then decrypt the 0/1/2 flag with Relayer.  

**Wins:**

- Get `winsHandle(address)`.  
- Call `makeMyWinsPublic()`, then decrypt the uint16 total via `publicDecrypt([handle])`.

---

# Security & Privacy
The contract never stores plain health data.
FHE.allow and FHE.allowThis are used so only authorized parties (owner + contract) can decrypt.
Users must protect their wallets and local attestation proofs — if lost, privacy is still preserved (attestations are on inputs).

# Common Commands:

Compile: npx hardhat compile
Deploy: npx hardhat deploy --network sepolia
Serve frontend: npx serve frontend or any static server

Troubleshooting
If publicDecrypt returns undefined: ensure you passed a clean bytes32 handle and that the contract used FHE.makePubliclyDecryptable(...).
If Relayer worker fails in browser: ensure server sends Cross-Origin-Opener-Policy: same-origin and Cross-Origin-Embedder-Policy: require-corp headers.

📁 Project Structure
tinderdao-private-match/
├── contracts/
│   └── PrivateCoinFlipperVsHouse.sol        # Main FHE-enabled matchmaking contract
├── deploy/                                  # Deployment scripts
├── frontend/                                # Web UI (FHE Relayer integration)
│   └── index.html
├── hardhat.config.js                        # Hardhat + FHEVM config
└── package.json                             # Dependencies and npm scripts

📜 Available Scripts
Command	Description
npm run compile	Compile all smart contracts
npm run test	Run unit tests
npm run clean	Clean build artifacts
npm run start	Launch frontend locally
npx hardhat deploy --network sepolia	Deploy to FHEVM Sepolia testnet
npx hardhat verify	Verify contract on Etherscan
🔗 Frontend Integration

The frontend (pure HTML + vanilla JS) uses:

@zama-fhe/relayer-sdk v0.3.0

ethers.js v6.13

Web3 wallet (MetaMask) connection

Workflow:

Connect wallet

Encrypt & Submit a preference query (desired criteria)

Compute match handle via computeMatchHandle()

Make public the result using makeMatchPublic()

Publicly decrypt → get final result (MATCH ✅ / NO MATCH ❌)

🧩 FHEVM Highlights

Encrypted types: euint8, euint16

Homomorphic operations: FHE.eq, FHE.and, FHE.or, FHE.gt, FHE.lt

Secure access control using FHE.allow & FHE.allowThis

Public decryption enabled with FHE.makePubliclyDecryptable

Frontend encryption/decryption handled via Relayer SDK proofs

📚 Documentation

Zama FHEVM Overview

Relayer SDK Guide

Solidity Library: FHE.sol

Ethers.js v6 Documentation

🆘 Support

🐛 GitHub Issues: Report bugs or feature requests

💬 Zama Discord: discord.gg/zama-ai
 — community help

📄 License

BSD-3-Clause-Clear License
See the LICENSE
 file for full details.