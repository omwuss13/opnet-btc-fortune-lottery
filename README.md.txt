README.md

# ₿ BTC Fortune Lottery

> **Vibecoding Challenge Entry** — Autonomous on-chain lottery on Bitcoin L1, powered by OPNet smart contracts.

---

## What Is It?

BTC Fortune Lottery is a fully decentralized lottery running on **Bitcoin Layer 1** via the OPNet smart contract platform. Players buy tickets with real BTC, a verifiable on-chain random draw selects a winner every 144 blocks (~1 day), and the prize transfers automatically — no admins, no oracle dependencies, no trusted third parties.

---

## Features

| Feature | Details |
|---|---|
| 🎟️ **Ticket Purchase** | 0.001 BTC per ticket, up to 50 per address per round |
| ⛓️ **On-Chain Randomness** | Block hash XOR with round number — pure Bitcoin consensus entropy |
| 🤖 **Autonomous Draw** | Anyone can trigger after 144 blocks — no admin key required |
| 💰 **Auto Prize Transfer** | 98% to winner, 2% protocol treasury, all on-chain |
| 🔮 **AI Fortune Teller** | Quirky on-chain fortune derived from your wallet address |
| 🎨 **Web UI** | Vite + React frontend with OP_WALLET integration |

---

## Architecture
```
btc-fortune-lottery/
├── contract/               # AssemblyScript OPNet smart contract
│   ├── src/
│   │   ├── index.ts        # Entry point (factory + abort handler)
│   │   └── BTCFortuneLottery.ts   # Main contract
│   ├── asconfig.json       # AssemblyScript compiler config
│   └── package.json
│
├── frontend/               # Vite + React dApp
│   ├── src/
│   │   ├── abi/            # Contract ABI definition
│   │   ├── components/     # React components
│   │   ├── hooks/          # useLottery hook
│   │   ├── services/       # LotteryService (contract interaction)
│   │   └── types/          # Fortune messages + TypeScript types
│   └── package.json
│
├── deploy.ts               # Deployment script
└── README.md
```

---

## How the Lottery Works

### Round Lifecycle
```
1. New round begins (drawOpen = true)
2. Players call buyTickets(count) — BTC outputs verified on-chain
3. After 144 blocks, any address calls triggerDraw()
4. Winner selected via block hash randomness
5. Prize pool transferred to winner
6. Round resets (round counter increments)
```

### Randomness: Why It's Fair

The winner index is computed entirely from Bitcoin consensus data:
```typescript
// 8 bytes from current block hash, XOR'd with round number
let seed: u64 = 0;
for (let i = 0; i < 8; i++) {
    seed ^= blockHash[i] << (i * 8);
}
seed ^= roundNumber;

const winnerIndex = seed % totalTickets;
```

Bitcoin block hashes are determined by proof-of-work — they cannot be predicted or manipulated by any single participant. The entire computation is deterministic and verifiable by any node replaying the transaction.

### Ticket Weighting

Buying more tickets increases your proportional odds. If Alice buys 3 tickets and Bob buys 7 out of 10 total, Alice has a 30% chance and Bob has 70%. The winner resolution walks the participant list accumulating ticket counts until the winning index falls in a player's range.

### Payment Verification

OPNet contracts can inspect Bitcoin transaction outputs. `buyTickets()` verifies that a sufficient BTC output was sent to the contract address before recording any tickets.

---

## Getting Started

### Prerequisites

- Node.js 20+
- [OP_WALLET](https://chromewebstore.google.com/search/OP_WALLET) browser extension
- Some testnet BTC (faucet: https://faucet.opnet.org)

### 1. Build the Contract
```bash
cd contract

# IMPORTANT: uninstall upstream assemblyscript first (OPNet uses a custom fork)
npm uninstall assemblyscript 2>/dev/null
npm install

# Compile to WASM
npm run build
# → output: contract/build/BTCFortuneLottery.wasm
```

### 2. Deploy the Contract
```bash
cd ..  # project root
npm install

# Deploy to OPNet testnet
npx ts-node --esm deploy.ts --network testnet --wif YOUR_WIF_KEY

# Output:
# ✅ Contract deployed!
#    Contract address: bc1p...xyz
#    Deployment txid:  abc123...
```

### 3. Configure & Run the Frontend
```bash
cd frontend
cp .env.example .env
# Edit .env:
#   VITE_LOTTERY_ADDRESS=bc1p...xyz   ← your deployed contract address
#   VITE_NETWORK=testnet

npm install
npm run dev
# → http://localhost:5173
```

---

## Smart Contract API

| Method | Visibility | Description |
|---|---|---|
| `buyTickets(count)` | Public | Buy tickets; verifies BTC outputs on-chain |
| `triggerDraw()` | Public | Permissionless draw after 144 blocks |
| `getFortune()` | Public | On-chain fortune ID (0–19) |
| `lotteryInfo()` | View | Full state snapshot |
| `myTickets(address)` | View | Ticket count for an address |
| `withdrawTreasury()` | Owner | Withdraw 2% protocol fees |

---

## Why This Is Cool for Bitcoin DeFi

OPNet brings Ethereum-style programmability **directly to Bitcoin Layer 1** — no bridges, no wrapped tokens, no separate chain. Every lottery ticket purchase is a real Bitcoin transaction. The smart contract logic executes deterministically via WASM, anchored to Bitcoin's proof-of-work security.

Key OPNet primitives demonstrated:
- **BTC payment verification** inside a contract (no ERC-20 wrapping)
- **Block hash randomness** using native Bitcoin consensus data
- **Permissionless autonomous execution** — draw triggerable by any participant
- **Cross-round state management** with storage arrays and maps
- **Event emission** for off-chain indexers and UI reactivity

Bitcoin DeFi is no longer hypothetical. It's here, and it's on L1.

---

## Security Notes

- `SafeMath` used for all `u256` arithmetic — no overflow/underflow risk
- State zeroed before prize recording — reentrancy-safe pattern
- Per-address ticket cap (50) prevents whale monopolization
- Block hash randomness is fair for casual lotteries; consider commit-reveal for higher stakes

---

## License

MIT