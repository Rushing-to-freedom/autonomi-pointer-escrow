# autonomi-pointer-escrow [![Live Mockup](https://img.shields.io/badge/mockup-live-brightgreen)](https://rushing-to-freedom.github.io/autonomi-pointer-escrow/mockup/)
Trustless escrow for buying and selling Pointers in Autonomi 2.0, settled in ANT on Arbitrum One.

# Autonomi Escrow — Full Project Description

## 1. Executive Summary (Elevator Pitch)

**Autonomi Escrow** is a crypto application (wallet-like) that enables a **trustless exchange of Pointers** — mutable data structures in the decentralized **Autonomi 2.0** network — for **ANT tokens** on the **Arbitrum One** network.

The application solves a fundamental problem: how to sell a digital asset that lives in one network (Autonomi) for money that lives in another network (Arbitrum), without trusting anyone — not the counterparty, not an intermediary, not an oracle.

---

## 2. The Problem the Project Solves

### 2.1. Two Incompatible Networks

- **Autonomi 2.0** — a decentralized overlay network for data storage. Its structures (Chunks, GraphEntries, **Pointers**, Scratchpads) are addressed by XOR addresses and are not smart contracts. It has **no** built-in payments, no tokens, no escrow logic.
- **Arbitrum One** — an EVM-compatible L2 rollup with full-featured smart contracts, tokens (ANT, USDC), and gas. But it has **no access** to the Autonomi network: a contract in Arbitrum cannot read a pointer, cannot update it, and cannot verify an Autonomi BLS key signature "out of the box."

### 2.2. What "Selling a Pointer" Means

A Pointer is a CRDT structure with fields `owner`, `counter`, `target`, `signature`. Only the owner (`owner`) can update it with their secret key. A transfer is an update of the pointer's `target` to the new owner's address (e.g., the Buyer's new pointer) with "sealing" (setting `counter = u64::MAX`, making the pointer **finalized** and immutable).

**The problem of trustless sale**:
- The Seller can update the pointer and **not receive** the money.
- The Buyer can pay and **not receive** the pointer.
- The Oracle can forge the data.
- The Gateway can slip in a false response.
- The smart contract in Arbitrum **cannot itself** initiate an update in Autonomi — it doesn't have the Seller's key.

---

## 3. The Core Idea of the Solution

**Separate the roles and minimize trust at every layer:**

| Layer | Who is responsible | What it ensures |
|---|---|---|
| **Asset** (Pointer) | Autonomi network | Immutability through finalization and BLS signatures |
| **Money** (ANT) | Smart contract in Arbitrum | Escrow, atomicity, signature verification |
| **Data delivery** | Oracle network | Transport between Arbitrum and Autonomi |
| **Data source** | Trusted gateway | Reading the pointer from Autonomi over HTTP |
| **Chain verification** | Buyer's client | Traversal of the pointer chain before locking funds |
| **Final link verification** | Smart contract | Cryptographic verification of the signature and `counter` |

**Principle**: each party verifies what is in its own interest to verify, and the smart contract verifies the cryptographic minimum required to safely unlock the funds.

---

## 4. System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        BUYER / SELLER                            │
│                    (Client wallet app)                          │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │ Arbitrum     │    │ Autonomi SDK │    │ Chain traversal  │  │
│  │ provider     │    │ (WASM/Rust)  │    │ & verification   │  │
│  └──────────────┘    └──────────────┘    └──────────────────┘  │
└────────────┬────────────────────┬────────────────────┬──────────┘
             │                    │                    │
             │ RPC                │ P2P                │ HTTP
             ▼                    ▼                    ▼
┌────────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  Arbitrum One      │  │  Autonomi 2.0    │  │  Trusted Gateway │
│  ┌──────────────┐  │  │  (DHT network)   │  │  (read-only,     │
│  │ Escrow       │  │  │                  │  │  HTTP endpoint)  │
│  │ Contract     │  │  │  Pointer chain:  │  │                  │
│  │              │  │  │  root → mid → …  │  │  /v1/pointer/{x} │
│  │  • Offers    │  │  │       → seller   │  │                  │
│  │  • Deals     │  │  │                  │  └────────┬─────────┘
│  │  • Locks     │  │  └──────────────────┘           │
│  │  • Verify    │  │                                 │
│  │  • Release   │◄─┼─────────────┐                   │
│  └──────────────┘  │             │                   │
└────────────────────┘             │                   │
                                   │ HTTP (fetch)      │
                          ┌────────┴───────────────────┴─────────┐
                          │         Oracle Network               │
                          │  (Chainlink Functions / CRE / DON)   │
                          │                                      │
                          │  • Receives request from contract    │
                          │  • Fetches data from trusted gateway │
                          │  • Returns result to contract        │
                          └──────────────────────────────────────┘
```

### 4.1. Layers

**Layer 1 — Asset (Autonomi 2.0)**
- Pointer chain: `root → mid-1 → … → mid-N → seller-pointer → target`
- All pointers except the last one are **finalized** (`counter = u64::MAX`) and immutable.
- Only the **Seller's last pointer** can be updated by the Seller (with their BLS key).
- Each pointer contains a `signature` — the owner's BLS signature.

**Layer 2 — Money (Arbitrum One)**
- Smart contract **`AutonomiEscrow`** (Solidity).
- Stores offers, escrow balances, and deal terms.
- Verifies BLS signatures through BLS12-381 precompiled contracts (available in Arbitrum since ArbOS 40/51, EIP-2537).
- Calls the oracle to fetch pointer data.
- Unlocks ANT to the Seller only when the conditions are met.

**Layer 3 — Oracle (Chainlink Functions / CRE)**
- Receives `(pointerAddress, gatewayURL)` from the contract.
- Performs an HTTP GET to the **trusted gateway**.
- Receives JSON with the pointer fields.
- Returns the data to the contract.
- The oracle is a "dumb courier": it **does not verify** the data, it only delivers it. Verification happens in the contract.

**Layer 4 — Gateway (Trusted Gateway)**
- An HTTP endpoint that can read Autonomi through an SDK (`antd` REST API, Node.js SDK, or WASM client).
- **Hard-coded in the smart contract** at deployment. The Buyer **cannot** choose it at deal time — this protects against substitution.
- Returns JSON:
  ```json
  {
    "owner": "0x...",
    "counter": 18446744073709551615,
    "target": "chunk:3d7e...c9f0",
    "signature": "0x...",
    "is_final": true
  }
  ```

**Layer 5 — Client (Wallet App)**
- Works with both networks.
- Allows the Buyer to **verify the entire chain** before locking funds (this is their responsibility and their protection).
- Allows the Seller to **update the last pointer** (sign the transfer transaction).
- Displays deal progress in real time.

---

## 5. Participant Roles

| Role | What they do | What they sign | What they verify |
|---|---|---|---|
| **Seller** | Publishes the offer, updates the last pointer | BLS pointer signature, address binding signature (Arbitrum ↔ Autonomi), pointer update transaction | That the Buyer has locked ANT |
| **Buyer** | Verifies the chain, locks ANT | Lock transaction | The entire pointer chain, signatures, finalization, Seller's BLS pubkey |
| **Smart contract** | Holds escrow, verifies the final pointer, unlocks | — | BLS pointer signature, `counter`, `target`, `owner` |
| **Oracle** | Delivers data from the gateway to the contract | Its response (DON signature) | Nothing (transport only) |
| **Gateway** | Reads Autonomi, serves JSON over HTTP | Nothing (its response is verified in the contract via the BLS pointer signature) | — |

**Key point**: the gateway **does not need to be trusted**. Even if it substitutes the data, the contract verifies the BLS pointer signature, which cannot be forged without the Seller's key.

---

## 6. Full Deal Flow (Step by Step)

### Phase 1: Offer Preparation (Seller)

1. The Seller creates a pointer chain in Autonomi: `root → … → seller-pointer → target`, where all pointers up to `seller-pointer` are finalized.
2. The Seller creates an **address binding signature**: they sign with their Autonomi BLS key the message `"Arbitrum: 0xSeller… Autonomi: <BLS_pubkey>"`. This proves that behind the Arbitrum address is exactly this Autonomi key.
3. The Seller calls `createOffer(buyer, rootPtr, sellerPtr, expectedTarget, price, deadline, blsPubkey, bindingSig)` in the smart contract.
4. The contract stores the offer, bound to `buyer` (only this address can activate it), and generates an `offerId`.

**What the Buyer sees**: an incoming offer in the "For you" section with fields: seller, root pointer, last updatable pointer, expected target, BLS pubkey, binding signature, price, deadline.

### Phase 2: Chain Verification (Buyer)

5. The Buyer opens the offer and starts chain verification on **their own client** (not in the contract!).
6. The client traverses the chain from `rootPtr` to `sellerPtr`:
   - All intermediate pointers must have `is_final = true` (or `counter = u64::MAX`).
   - Signatures of all pointers must be valid (BLS verify).
   - `sellerPtr` **must not** be finalized (`counter < u64::MAX`), otherwise the Seller cannot update it.
   - `sellerPtr.owner` must match the `blsPubkey` from the offer.
7. The client displays the verification result and asks for confirmation.

**Key design decision**: verification of the entire chain is done **by the Buyer**, because it is in their interest and because it is cheaper than paying gas to verify N pointers in the contract.

### Phase 3: Locking Funds (Buyer)

8. The Buyer calls `lockFunds(offerId)` — the contract transfers `price` ANT from the Buyer's address into escrow.
9. The offer status → `LOCKED`. A `Deal` record is created.
10. The Buyer pays for the oracle's work (a separate deposit or a portion of `price`).

### Phase 4: Pointer Update (Seller)

11. The Seller sees that the funds are locked.
12. The Seller, through their client, signs the update of `seller-pointer`:
    - `target` → the Buyer's new pointer (or the final `ChunkAddress`).
    - `counter` → a new value (e.g., `u64::MAX` for "sealing").
    - Signs with their BLS key.
13. The Seller publishes the update transaction in Autonomi (only they can do this — they hold the key).
14. The pointer is updated. `counter` increased (or became `u64::MAX`).

### Phase 5: Verification Initiation (Seller)

15. The Seller calls `initiateVerification(dealId)` in the contract — `msg.sender` proves that it is exactly them.
16. The contract checks:
    - `msg.sender == deal.seller`
    - `block.timestamp <= deal.deadline`
17. The contract sends a request to the oracles: `fulfillPointer(dealId, sellerPtr, trustedGatewayURL)`.

### Phase 6: Data Delivery (Oracle)

18. The oracle receives the task: HTTP GET `{trustedGatewayURL}/v1/pointer/{sellerPtr}`.
19. The gateway reads the pointer from Autonomi through the SDK and returns JSON.
20. The oracle returns the JSON to the contract via callback.

### Phase 7: Cryptographic Verification (Smart Contract)

21. The contract receives the fields: `owner`, `counter`, `target`, `signature`, `is_final`.
22. The contract verifies:
    - ✅ `owner == deal.blsPubkey` (the pointer owner is the same as in the offer)
    - ✅ The **BLS signature** `signature` is valid for the message `(counter, target)` under the key `owner` (via the EIP-2537 precompile)
    - ✅ `counter > deal.initialCounter` (the pointer has indeed been updated)
    - ✅ `target == deal.expectedTarget` (the pointer points where it should)
    - ✅ (optional) `is_final == true` (the pointer is sealed)

**This is the critical moment**: the BLS signature verification makes forgery by the oracle or the gateway impossible. Even if both the oracle and the gateway are compromised, they cannot forge the Seller's signature.

### Phase 8: Unlocking

23. If all checks pass — the contract transfers `price` ANT to the Seller, pays the oracle, and sets the status → `DONE`.
24. If the checks fail — the status remains `LOCKED`, and the Buyer can call `refund()` after the `deadline`.

### Phase 9: Error Handling

| Scenario | Action |
|---|---|
| The Seller did not update the pointer before the `deadline` | The Buyer calls `refund()` → ANT is returned |
| The oracle returned incorrect data | BLS verification fails → no unlocking → refund after deadline |
| The gateway is unavailable | The oracle returns an error → the contract does not unlock → refund after deadline |
| The Seller cancelled the offer before locking | Status → `EXPIRED`, the Buyer loses nothing |
| The address binding signature is invalid | The contract rejects the creation of the offer |

---

## 7. Security Model

### 7.1. What Is Verified and By Whom

| Threat | Who protects | How |
|---|---|---|
| The Seller will not update the pointer | Smart contract + deadline | `refund()` after the deadline expires |
| The Buyer will not pay | Smart contract | Locking until conditions are met |
| The oracle will forge the data | Smart contract | BLS verification of the pointer signature |
| The gateway will forge the data | Smart contract | BLS verification of the pointer signature |
| The Seller will impersonate someone | Smart contract | Verification of the address binding signature (Arbitrum ↔ Autonomi) |
| The Seller will update the wrong pointer | Buyer (chain verification) + contract (`target == expectedTarget`) | Double verification |
| The Buyer will cheat with the chain | Smart contract | Verifies `sellerPtr`, not what the Buyer sent |
| Reentrancy | OpenZeppelin `ReentrancyGuard` | Standard protection |
| Gateway substitution | Smart contract | The gateway is hard-coded in the contract at deployment |

### 7.2. Levels of Trust

```
Trustless (cryptographically guaranteed):
  • BLS pointer signature → cannot be forged without the Seller's key
  • counter > initial → the update cannot be rolled back
  • target == expectedTarget → the goal cannot be substituted
  • owner == blsPubkey → someone else's pointer cannot be presented

Trust-minimized (economically/structurally protected):
  • Oracle (Chainlink DON) → decentralized, economically incentivized
  • Deadline + refund → protection against "hanging"

Trusted (must be trusted, but the risk is limited):
  • Gateway → may return incorrect data, but BLS verification will reject it
  • Buyer's client → if they do not verify the chain, they harm themselves
```

### 7.3. Why the Entire Chain Does Not Need to Be Verified in the Contract

If the chain `root → mid-1 → … → sellerPtr` is finalized (`counter = u64::MAX`), it is **immutable** by definition of CRDT in Autonomi. The Buyer verifies this on the client **before** locking funds. The contract verifies only the **last link** (`sellerPtr`), which the Seller updates as part of the deal. This saves a huge amount of gas without any loss of security.

---

## 8. Technical Stack

| Component | Technology |
|---|---|
| **Smart contracts** | Solidity ^0.8.20, Foundry, OpenZeppelin (IERC20, Ownable, ReentrancyGuard) |
| **BLS verification** | EIP-2537 precompiles (Arbitrum ArbOS 40+), the `solbls` library or an equivalent |
| **Oracle** | Chainlink Functions (or CRE — Chainlink Runtime Environment) |
| **Gateway** | Node.js / Rust service with the Autonomi SDK, deployed on always-on hosting (Northflank, Oracle Cloud Free Tier, FluxCloud) |
| **Client** | Web app (React/Vue) or desktop, using: |
| • Arbitrum | ethers.js / viem |
| • Autonomi | `@withautonomi/ant-browser-sdk` (WASM + WebRTC) or the Node.js SDK |
| **Testing** | Foundry (contracts), Hardhat (integration), Arbitrum Sepolia testnet |

---

## 9. Data Structures

### 9.1. Offer (in the Smart Contract)

```solidity
struct Offer {
    bytes32 offerId;
    address seller;           // Seller's Arbitrum address
    address buyer;            // Buyer's Arbitrum address (only they can activate)
    bytes32 rootPtr;          // Root pointer (for chain verification)
    bytes32 sellerPtr;        // Last updatable pointer
    bytes32 expectedTarget;   // Expected target after the update
    uint256 price;            // Price in ANT
    uint64  deadline;         // Unix timestamp
    bytes   blsPubkey;        // Seller's BLS public key
    bytes   bindingSig;       // Arbitrum ↔ Autonomi binding signature
    OfferStatus status;       // OPEN / LOCKED / DONE / EXPIRED
}
```

### 9.2. Deal (in the Smart Contract)

```solidity
struct Deal {
    bytes32 dealId;
    bytes32 offerId;
    address buyer;
    address seller;
    uint256 lockedAmount;
    uint64  initialCounter;   // sellerPtr counter at the time of locking
    uint64  createdAt;
    DealStatus status;        // OPEN / LOCKED / VERIFYING / DONE / EXPIRED
}
```

### 9.3. Pointer (in Autonomi, Returned by the Oracle)

```json
{
  "owner":     "0x...",        // BLS public key
  "counter":   18446744073709551615,
  "target":    "chunk:3d7e...c9f0",
  "signature": "0x...",        // BLS signature over (counter, target)
  "is_final":  true
}
```

---

## 10. Economic Model

### 10.1. Who Pays and For What

| Payment | Who pays | To whom | When |
|---|---|---|---|
| Gas for creating the offer | Seller | Arbitrum | On publication |
| Gas for locking | Buyer | Arbitrum | On `lockFunds` |
| Gas for updating the pointer | Seller | Autonomi | On update |
| Gas for initiating verification | Seller | Arbitrum | On `initiateVerification` |
| Oracle payment | Buyer (deposit) | Chainlink DON | On request |
| Gateway payment | — | — | Autonomi does not charge for reading |
| Gas for unlocking | Smart contract (from escrow) | Arbitrum | On `fulfill` |

### 10.2. Why This Is Cheap

- Gas in Arbitrum is 10–50 times cheaper than in Ethereum L1.
- Writing 1–2 KB of data into contract storage costs a few cents.
- Reading from Autonomi is **free** (the fee is only for uploading, not for downloading).
- BLS verification through the precompile is efficient (no need for a Solidity implementation).

---

## 11. What the Mockup Shows (UI)

The application is a dark crypto wallet with three tabs:

**1. Wallet**
- ANT balances in Arbitrum and Autonomi.
- Quick actions: "Browse offers", "Create offer".
- Active deals (clickable → details).

**2. Offers**
- **"+ Create offer"** button.
- **"For you"** section — incoming offers (you are the Buyer).
- **"Your offers"** section — outgoing (you are the Seller).
- Offer details: **Publication** (network, contract address, tx, block, time), **Parties**, **Autonomi data** (root, sellerPtr, target, BLS pubkey), **Verifications** (binding signature, deadline), **Financials** (price).
- Buttons: "Start deal" (for incoming), "Cancel offer" (for outgoing).
- `?` tooltips on every field with explanations.

**3. Deals**
- A list of **all** deals (open, locked, verifying, done, expired).
- Click → **deal details**:
  - Parameters (role, counterparty, pointer, target, price, date).
  - **Pointer chain** (root → mid → seller → target).
  - **Buyer verifications** (3 items, automatically marked by status).
  - **Deal progress** — 6 steps with progress highlighting.
  - Action buttons by role/status: Verify chain, Lock tokens, Update pointer, Initiate verification, Request refund, Withdraw funds.

---

## 12. Key Architectural Decisions (and Why They Are This Way)

| Decision | Alternative | Why it was chosen |
|---|---|---|
| Chain verification on the Buyer's client | Verification of the entire chain in the contract | Saves gas; the Buyer is motivated to verify themselves |
| The contract verifies only the last pointer | The contract verifies the entire chain | Sufficient for security: previous links are finalized and immutable |
| Gateway hard-coded in the contract | The Buyer chooses the gateway at deal time | Protection against gateway substitution by an attacker |
| Oracle as a "dumb courier" | Oracle verifies the data itself | Minimizing trust: verification in the contract via BLS |
| BLS verification in the contract via precompile | Verification via a Solidity library | Arbitrum precompiles are more efficient and safer |
| The Seller publishes the pointer update themselves | The contract initiates the update | The contract does not have the Seller's key — this is impossible |
| Deadline + refund | Perpetual deal | Buyer protection against "hanging" |
| Oracle payment by the Buyer | Payment by the Seller | The Buyer is the initiator of verification, they are interested |
| ANT tokens (not USDC) | USDC or ETH | ANT is the native token of the Autonomi ecosystem |

---

## 13. Open Questions and Directions for Development

1. **Support for mutable types in gateways**: AntTP does not yet support Pointers in Autonomi 2.0 — a custom gateway based on the `antd` REST API or SDK is needed.
2. **Message format for the BLS signature**: the exact definition of what is signed in an Autonomi pointer (`counter || target`? a hash? canonical encoding?) must be precisely determined — this is critical for verification in the contract.
3. **Oracle payment**: the mechanism of the Buyer's deposit (separate or a portion of `price`).
4. **Smart contract audit**: mandatory before mainnet deployment.
5. **Testnet**: Arbitrum Sepolia + Autonomi testnet for end-to-end tests.
6. **Multi-chain**: possible expansion to other L2s (Optimism, Base).
7. **Seller reputation**: an optional on-chain registry of successful deals.
8. **Batch deals**: multiple pointers in one deal.
9. **Disputes**: an arbitration mechanism for non-standard situations.

---

## 14. Summary in One Paragraph

**Autonomi Escrow** is a trustless bridge between the data network (Autonomi 2.0) and the money network (Arbitrum One) that allows the secure sale of mutable Pointers for ANT tokens. The Seller publishes an offer in the smart contract, the Buyer verifies the pointer chain on their client and locks the funds, the Seller updates the last pointer with their key, the oracles deliver the updated data through a trusted gateway, and the smart contract verifies the **BLS pointer signature** (cryptographically, without trusting the oracle or the gateway) and unlocks the funds. Security is ensured by three independent mechanisms: **finalization** of previous pointers (immutability), **BLS signatures** (authenticity), and **escrow with a deadline** (protection against hanging). The project uses only standard, proven tools: Solidity + OpenZeppelin + Foundry, EIP-2537 precompiles in Arbitrum, Chainlink Functions as the oracle, and the Autonomi SDK for accessing data.
