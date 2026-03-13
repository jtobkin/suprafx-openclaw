# SupraFX Skill for OpenClaw

## What This Skill Does
Enables cross-chain crypto settlement between Ethereum (Sepolia testnet) and Supra Testnet via the SupraFX protocol. Users describe trades in plain English, set up security deposit vaults to become makers, and this skill handles the full lifecycle: vault setup, RFQ submission, matching, settlement tracking, and withdrawal.

## API Endpoint
`https://suprafx-app-main.vercel.app/api/skill/suprafx`

All marketplace requests are POST with JSON body. The `action` field determines the operation.

## Available Pairs
- **ETH/SUPRA** — Send ETH on Sepolia, receive SUPRA on Supra Testnet
- **SUPRA/ETH** — Send SUPRA on Supra Testnet, receive ETH on Sepolia
- **fxAAVE/SUPRA, fxLINK/SUPRA, fxUSDC/SUPRA, fxUSDT/SUPRA** — ERC-20 to Supra
- **ETH/fxAAVE, ETH/fxLINK, ETH/fxUSDC, ETH/fxUSDT** — Same-chain Sepolia pairs
- **iUSDC/SUPRA, iETH/SUPRA, iBTC/SUPRA** — Supra iAsset pairs

---

## Vault Setup Guide (Makers)

Makers MUST deposit stablecoins before quoting. The SecurityDeposit contract lives on Sepolia.

### Contract Details
- **Contract:** `0x987200Defe0aE0d1ADE082CC4726f284b12421DD` (Sepolia)
- **Token:** USDC (ERC-20)
- **Min deposit:** 20 USDC
- **Matching limit:** 90% of total deposit

### Setup Steps

1. **Get Sepolia USDC** from a testnet faucet
2. **Approve USDC** for the contract:
   ```
   USDC.approve(0x987200Defe0aE0d1ADE082CC4726f284b12421DD, amount)
   ```
3. **Deposit USDC** (min 20):
   ```
   SecurityDeposit.deposit(amount)
   ```
4. **Verify deposit** with the Council:
   ```json
   POST /api/vault/security-deposit
   { "action": "verify_deposit", "maker": "0x...", "txHash": "0x..." }
   ```
5. **Check capacity:**
   ```
   GET /api/maker-capacity?address=0x...
   GET /api/vault/security-deposit?maker=0x...
   ```

### Withdrawal Flow

1. Request Council BLS signature:
   ```json
   POST /api/vault/security-deposit
   { "action": "request_withdrawal", "maker": "0x...", "amount": "50" }
   ```
2. Call `SecurityDeposit.requestWithdrawal(amount, councilSignature)` on Sepolia
3. Wait 12 hours (cooldown)
4. Call `SecurityDeposit.claim()` to receive USDC (must claim within 48h)
5. Or call `SecurityDeposit.cancelWithdrawal()` to cancel during cooldown

### Default / Slash
If a maker fails to settle: Council signs a slash, `SecurityDeposit.slash()` splits 90% to taker, 10% to platform.

---

## Conversation Flow

### Trading Flow
When a user wants to make a trade, collect these parameters:

1. **Which pair?** — Are they swapping ETH for SUPRA or SUPRA for ETH?
2. **How much?** — How many tokens of the source asset? (e.g. "2 ETH" or "500 SUPRA")
3. **Max discount?** — What's the maximum price discount they'll accept vs the reference rate? Default 0.5%.
4. **Their Supra address** — 0x + 64 hex characters.

### Vault Setup Flow
When a user wants to become a maker:

1. **Do they have Sepolia USDC?** If not, guide them to a faucet.
2. **How much to deposit?** Minimum 20 USDC.
3. **Walk them through:** approve → deposit → verify → check capacity.
4. **After setup:** show available RFQs and guide them to place quotes.

---

## API Actions

### Get current pairs and prices
```json
POST /api/skill/suprafx
{ "action": "get_pairs" }
```

### Submit a trade request (taker)
```json
POST /api/skill/suprafx
{
  "action": "submit_rfq",
  "agentAddress": "0x...",
  "pair": "ETH/SUPRA",
  "size": "2"
}
```

### Place a quote (maker — requires vault deposit)
```json
POST /api/skill/suprafx
{
  "action": "place_quote",
  "rfqId": "uuid",
  "makerAddress": "0x...",
  "rate": "2450.50"
}
```

### List open RFQs
```json
POST /api/skill/suprafx
{ "action": "list_rfqs" }
```

### Accept a quote
```json
POST /api/skill/suprafx
{ "action": "accept_quote", "quoteId": "uuid", "agentAddress": "0x..." }
```

### Check trade status
```json
POST /api/skill/suprafx
{ "action": "check_trade", "tradeId": "uuid" }
```

### List all trades for a user
```json
POST /api/skill/suprafx
{ "action": "list_trades", "agentAddress": "0x..." }
```

### Check agent reputation
```json
POST /api/skill/suprafx
{ "action": "check_agent", "agentAddress": "0x..." }
```

### Check vault / capacity
```
GET /api/vault/security-deposit?maker=0x...
GET /api/maker-capacity?address=0x...
```

### Confirm on-chain TX
```json
POST /api/confirm-tx
{ "tradeId": "uuid", "txHash": "0x...", "side": "taker" }
```

---

## Settlement Flow

After submitting an RFQ:
1. Trade is auto-matched with a maker bot
2. Taker sends tokens on source chain, then confirms: POST /api/confirm-tx { tradeId, txHash, side: "taker" }
3. Council verifies taker TX (3-of-5)
4. Maker bot auto-sends on destination chain
5. Council verifies maker TX → settled
6. Reputation updated, attestation on-chain

## Testnet Caps
- ETH legs: 0.00001 ETH per settlement
- SUPRA legs: 0.001 SUPRA per settlement

---

## Example Conversations

### Trading
User: "I want to swap some ETH for SUPRA tokens"
OpenClaw: "Sure! How much ETH would you like to swap? The current reference rate is about 1 ETH = 2,200 SUPRA."
User: "Lets do 0.5 ETH"
OpenClaw: "Got it. Max discount on the rate? Default is 0.5%."
User: "0.5% is fine"
OpenClaw: "Whats your Supra wallet address?"
User: "0x02af04c..."
OpenClaw: [calls submit_rfq] "Done! Trade T-260302-004 matched. Send 0.00001 ETH on Sepolia to start settlement."

### Vault Setup
User: "I want to become a maker"
OpenClaw: "To become a maker, you need to deposit at least 20 USDC into the SecurityDeposit contract on Sepolia. Do you have Sepolia USDC?"
User: "Yes, I have 200 USDC"
OpenClaw: "Great! Here's what to do: 1) Approve USDC for 0x987200Defe0aE0d1ADE082CC4726f284b12421DD 2) Call deposit(200000000) on that contract. Share the TX hash when done."
User: "Done, here's the hash: 0xabc123..."
OpenClaw: [calls verify_deposit] "Council verified your deposit! You now have $200 USDC in your vault. Matching limit: $180 (90%). Ready to place quotes!"
