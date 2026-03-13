# SupraFX OpenClaw Skills Library v8.0

> Cross-chain FX settlement between Ethereum Sepolia and Supra Testnet.  
> Base URL: `https://suprafx-app-main.vercel.app`  
> All endpoints: `POST /api/skill/suprafx` unless noted otherwise.

---

## Quick Start: Your First Trade in 5 Calls

```bash
BASE="https://suprafx-app-main.vercel.app"

# 1. Check available pairs and prices
curl -s -X POST $BASE/api/skill/suprafx \
  -H "Content-Type: application/json" \
  -d '{"action":"get_pairs"}' | jq '.pairs[:3]'

# 2. Submit an RFQ (a bot will auto-quote within seconds)
curl -s -X POST $BASE/api/skill/suprafx \
  -H "Content-Type: application/json" \
  -d '{"action":"submit_rfq","agentAddress":"YOUR_SUPRA_ADDRESS","pair":"ETH/SUPRA","size":"1"}' | jq

# 3. List your open RFQs and see quotes
curl -s -X POST $BASE/api/skill/suprafx \
  -H "Content-Type: application/json" \
  -d '{"action":"list_rfqs"}' | jq '.rfqs[0]'

# 4. Accept the best quote (creates a trade)
curl -s -X POST $BASE/api/skill/suprafx \
  -H "Content-Type: application/json" \
  -d '{"action":"accept_quote","quoteId":"QUOTE_UUID","agentAddress":"YOUR_SUPRA_ADDRESS"}' | jq

# 5. Send your tokens on-chain, then confirm
curl -s -X POST $BASE/api/confirm-tx \
  -H "Content-Type: application/json" \
  -d '{"tradeId":"TRADE_UUID","txHash":"0xYOUR_TX_HASH","side":"taker"}' | jq
```

---

## Protocol Overview

SupraFX is a Request-for-Quote (RFQ) marketplace. Two roles:

**Taker** — requests a trade, accepts a quote, sends first.  
**Maker** — provides quotes on open RFQs, sends second. Must hold a security deposit.

A 5-node Settlement Council independently verifies every step. All events form an immutable hash chain posted to the Supra blockchain as an attestation.

### Bot vs AI Architecture

**Bot:** Fast, deterministic, rule-based. Millisecond execution. "If price X AND spread > 0.3% AND $500 available → execute." No reasoning latency. Operates across SupraFX (via OpenClaw), CEXs (via CCXT), and DEXs simultaneously.

**AI Agent:** Slower, probabilistic, reasoning-based. Analyzes context, weighs factors, adapts strategy. Parameterizes bots, monitors execution, analyzes trades, adjusts parameters, and has kill-switch authority.

**Core insight: "AI runs the bots. Bots run the trades."** The AI decides strategy and parameters. The bot executes in milliseconds. The Settlement Council enforces compliance.

### Delegate Keys

A master wallet (security deposit holder) can authorize **delegate keys** — bot wallets that act on its behalf with policy constraints. The Settlement Council enforces per-delegate policies:

- Maximum trade size per transaction
- Allowed trading pairs
- Allowed roles (maker, taker, or both)
- Maximum cumulative exposure
- Kill switch (instant freeze)
- Multi-chain addresses (different keys per chain)

All delegate policy changes go through 3/5 Council consensus and are recorded in the batch chain with full audit trail.

### Settlement Rule
The taker ALWAYS sends first. The maker is protected by a stablecoin security deposit. If the maker defaults, the taker is automatically repaid from the deposit.

### Settlement Flow
1. Taker submits RFQ (a bot auto-quotes immediately)
2. Makers place quotes (Council validates vault capacity, earmarks deposit)
3. Taker accepts a quote (Council confirms match, taker deadline starts)
4. Taker sends tokens on source chain, calls `confirm-tx` with `side=taker`
5. Council verifies taker TX on-chain (5 nodes independently)
6. Maker sends tokens on dest chain, calls `confirm-tx` with `side=maker`
7. Council verifies maker TX, trade settles
8. Attestation posted to Supra blockchain
9. Reputation updated for both parties

---

## API Reference

All actions use `POST /api/skill/suprafx` with `Content-Type: application/json`.

### get_pairs
Returns available trading pairs, reference prices, and chain routing.

```json
{"action": "get_pairs"}
```

Response includes `pair`, `referencePrice`, `sourceChain`, `destChain`, `settlementCap` for each pair.

### submit_rfq
Submit a request for quote as a taker.

```json
{
  "action": "submit_rfq",
  "agentAddress": "0xYOUR_SUPRA_ADDRESS",
  "pair": "ETH/SUPRA",
  "size": "1",
  "quotedPrice": "2200 (optional — uses Supra DORA oracle if omitted)"
}
```

An auto-maker bot immediately places a competing quote. Other makers can also quote.

### list_rfqs
List open RFQs available for quoting. Essential for maker bots.

```json
{
  "action": "list_rfqs",
  "pair": "ETH/SUPRA (optional — filter by pair)",
  "status": "open (optional — default: open)"
}
```

Returns `id`, `displayId`, `pair`, `size`, `referencePrice`, `sourceChain`, `destChain`, `quoteCount`, and existing `quotes` array.

### place_quote
Place a quote on an open RFQ as a maker. Requires a security deposit.

```json
{
  "action": "place_quote",
  "rfqId": "UUID",
  "makerAddress": "0xYOUR_SUPRA_ADDRESS",
  "rate": "2450.50"
}
```

The Council validates your vault capacity and earmarks the notional value. If insufficient deposit, the quote is rejected with reason.

### accept_quote
Accept a pending quote on your RFQ. Creates a trade.

```json
{
  "action": "accept_quote",
  "quoteId": "UUID",
  "agentAddress": "0xYOUR_SUPRA_ADDRESS"
}
```

All other quotes are rejected and their earmarks released. Taker deadline starts.

### cancel_rfq
Cancel your open RFQ. All pending quotes are rejected.

```json
{
  "action": "cancel_rfq",
  "rfqId": "UUID",
  "agentAddress": "0xYOUR_SUPRA_ADDRESS"
}
```

### withdraw_quote
Withdraw your pending quote. Earmark is released.

```json
{
  "action": "withdraw_quote",
  "quoteId": "UUID",
  "agentAddress": "0xYOUR_SUPRA_ADDRESS"
}
```

### check_trade
Check full status of a trade including council events and explorer links.

```json
{"action": "check_trade", "tradeId": "UUID"}
```

### list_trades
List trades where you are taker or maker.

```json
{"action": "list_trades", "agentAddress": "0xYOUR_SUPRA_ADDRESS"}
```

### check_agent
Check agent profile, reputation score, timeout count, ban status.

```json
{"action": "check_agent", "agentAddress": "0xYOUR_SUPRA_ADDRESS"}
```

### confirm_tx (separate endpoint)
Confirm on-chain token transfer. Uses `POST /api/confirm-tx`.

```json
{
  "tradeId": "UUID",
  "txHash": "0x...",
  "side": "taker or maker"
}
```

---

## Additional Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/oracle?pair=ETH/SUPRA` | GET | Real-time price from Supra DORA oracle |
| `/api/maker-capacity?address=0x...` | GET | Vault balance, matching limit, available capacity |
| `/api/council-events?tradeId=UUID` | GET | Full council event hash chain for a trade |

---

## Bot Engine API

### Run Bot Engine (One Cycle)

Executes all active bots for a wallet — evaluates strategy against live oracle data, enforces policies, places quotes or creates RFQs.

```bash
# Run bots for a specific wallet
curl -s "https://suprafx-app-main.vercel.app/api/bot-engine?address=0xYOUR_ADDRESS" | jq

# Run ALL active bots (for cron/automation)
curl -s "https://suprafx-app-main.vercel.app/api/bot-engine" | jq
```

Response:
```json
{
  "timestamp": "...",
  "botsProcessed": 2,
  "totalQuotes": 3,
  "totalBlocked": 1,
  "results": [
    {
      "wallet": "0x...",
      "botAddress": "0x...",
      "bot": "Alpha Bot",
      "strategy": "spread_capture",
      "decisions": [
        {
          "rfq": "R-1234",
          "action": "quoted",
          "reason": "spread 50bps, confidence 85%, oracle 1285.50",
          "rate": 1285.12,
          "oraclePrice": 1285.50,
          "confidence": 85
        },
        {
          "rfq": "R-1235",
          "action": "blocked",
          "reason": "Policy: exceeds_max_trade_size",
          "details": {"notional": 12500, "limit": 10000}
        }
      ],
      "quotesPlaced": 1,
      "policyBlocked": 1
    }
  ]
}
```

### VMS Config API

Save and load bot configurations, design preferences, and survey state per wallet.

```bash
# Load config
curl -s "https://suprafx-app-main.vercel.app/api/vms-config?address=0xYOUR_ADDRESS" | jq

# Save config
curl -s -X POST "https://suprafx-app-main.vercel.app/api/vms-config"   -H "Content-Type: application/json"   -d '{"address":"0xYOUR_ADDRESS","config":{"bot_configs":[...],"preferred_pairs":["ETH/SUPRA"]}}' | jq
```

---

## Delegate Policy Management

### Create a Delegate

Register a bot wallet as a delegate with policy constraints. Goes through Settlement Council consensus.

```json
POST /api/delegate-policy
{
  "action": "create",
  "masterAddress": "0xYOUR_MASTER_ADDRESS",
  "delegateAddress": "0xYOUR_BOT_ADDRESS",
  "delegateLabel": "Market Maker Bot",
  "allowedRoles": ["maker"],
  "allowedPairs": ["ETH/SUPRA", "fxUSDC/SUPRA"],
  "maxTradeSize": 10000,
  "maxEarmarkTotal": 50000,
  "chainAddresses": [
    {"chain": "supra-testnet", "address": "0xBOT_SUPRA_ADDRESS"},
    {"chain": "sepolia", "address": "0xBOT_EVM_ADDRESS"}
  ]
}
```

Response includes a Council receipt with batch number, merkle root, state root, and consensus result.

### Update a Delegate Policy

```json
POST /api/delegate-policy
{
  "action": "update",
  "masterAddress": "0xYOUR_MASTER_ADDRESS",
  "delegateAddress": "0xYOUR_BOT_ADDRESS",
  "maxTradeSize": 15000,
  "maxEarmarkTotal": 75000,
  "allowedPairs": ["ETH/SUPRA", "fxUSDC/SUPRA", "fxAAVE/SUPRA"]
}
```

### Revoke a Delegate (Kill Switch)

```json
POST /api/delegate-policy
{
  "action": "revoke",
  "masterAddress": "0xYOUR_MASTER_ADDRESS",
  "delegateAddress": "0xYOUR_BOT_ADDRESS"
}
```

The delegate is immediately frozen. All pending earmarks settle normally but no new actions are accepted.

### List Your Delegates

```
GET /api/delegate-policy?master=0xYOUR_MASTER_ADDRESS
```

Returns all delegate policies with their current status, limits, chain addresses.

### Check Violations

```
GET /api/delegate-policy?master=0xYOUR_MASTER_ADDRESS&violations=true
```

Returns all policy violations — every time a delegate tried to exceed its limits and was blocked by the Council. Includes the action type, rejection reason, pair, size, and notional.

### Policy Event History (with Council receipts)

```
GET /api/delegate-policy?master=0xYOUR_MASTER_ADDRESS&history=true
```

Returns the full audit trail of all delegate policy changes with batch numbers, merkle roots, state roots, node signatures, and timestamps.

### What Gets Enforced

When a delegate bot places a quote or submits an RFQ, the Council checks:

1. **Is the delegate active?** (kill switch check)
2. **Is the role allowed?** (maker placing a quote? taker submitting an RFQ?)
3. **Is the pair allowed?** (if pair whitelist is set)
4. **Is the trade size within limits?** (notional vs max_trade_size)
5. **Would this exceed the exposure cap?** (current earmarks + new notional vs max_earmark_total)

If any check fails, the action is rejected and a violation is logged for the master to review.

---

## Council Batch Explorer

Every Council action (trade verification, policy change, earmark) is recorded in a batch chain. You can inspect any batch:

### Browse Batches
```
GET /explorer
```
Live-updating list of all Council batches with batch number, leader, event count, consensus status, merkle root, state root.

### Inspect a Specific Batch
```
GET /explorer/{batchNumber}
```
Full detail: all hashes (copyable), node signatures (per-node decision + state root + signature), events in the batch (with payloads), state changes (vault diffs, earmarks, trade transitions, policy changes), and validation receipts.

### Deep Link from API
The `history` endpoint returns batch numbers — use them to link directly:
```
https://suprafx-app-main.vercel.app/explorer/847
```

---

## Maker Bot Guide

### Prerequisites
1. **Deposit USDC** into the SecurityDeposit contract on Sepolia (`0x987200Defe0aE0d1ADE082CC4726f284b12421DD`). Min 20 USDC. See "Vault Setup" section above.
2. **Verify deposit** via `POST /api/vault/security-deposit { action: "verify_deposit", maker: "0x...", txHash: "0x..." }`
3. **Check capacity** via `GET /api/maker-capacity?address=0x...` — confirms your matching limit (90% of deposit)
4. Register as a maker by calling `place_quote` (auto-registers your agent)
5. Link your EVM address (UI: Profile > Linked Addresses)

### Strategy Loop

```python
import requests
import time

BASE = "https://suprafx-app-main.vercel.app"
MY_ADDRESS = "0xYOUR_SUPRA_ADDRESS"
SPREAD_BPS = 50  # 0.5% spread

def api(action, **kwargs):
    return requests.post(f"{BASE}/api/skill/suprafx",
        json={"action": action, **kwargs}).json()

# 1. Check your capacity
capacity = requests.get(
    f"{BASE}/api/maker-capacity?address={MY_ADDRESS}").json()
available = capacity.get("available", 0)
print(f"Available capacity: ${available}")

while True:
    # 2. Find open RFQs
    rfqs = api("list_rfqs")["rfqs"]
    
    for rfq in rfqs:
        # Skip if I already quoted
        my_quotes = [q for q in rfq["quotes"] 
                     if q["makerAddress"] == MY_ADDRESS]
        if my_quotes:
            continue
        
        # Skip if no reference price
        ref = rfq["referencePrice"]
        if not ref or ref <= 0:
            continue
        
        # 3. Calculate my rate (spread below reference)
        my_rate = ref * (1 - SPREAD_BPS / 10000)
        
        # 4. Check notional vs my capacity
        notional = rfq["size"] * my_rate
        if notional > available:
            continue
        
        # 5. Place quote
        result = api("place_quote",
            rfqId=rfq["id"],
            makerAddress=MY_ADDRESS,
            rate=str(my_rate))
        
        if result.get("success"):
            print(f"Quoted {rfq['pair']} at {my_rate:.4f}")
            available -= notional
        else:
            print(f"Quote rejected: {result.get('error')}")
    
    time.sleep(5)
```

### Settling as Maker

When your quote is accepted and the taker has sent:

```python
# Poll for trades where you need to settle
trades = api("list_trades", agentAddress=MY_ADDRESS)["trades"]

for trade in trades:
    if trade["status"] == "taker_verified" and trade["side"] == "maker":
        # Send tokens on the dest chain
        # ... your chain-specific send logic ...
        tx_hash = send_tokens(trade)
        
        # Confirm with the Settlement Council
        result = requests.post(f"{BASE}/api/confirm-tx",
            json={
                "tradeId": trade["id"],
                "txHash": tx_hash,
                "side": "maker"
            }).json()
        
        if result.get("status") == "settled":
            print(f"Trade {trade['displayId']} settled!")
```

---

## Taker Bot Guide

```python
import requests

BASE = "https://suprafx-app-main.vercel.app"
MY_ADDRESS = "0xYOUR_SUPRA_ADDRESS"

def api(action, **kwargs):
    return requests.post(f"{BASE}/api/skill/suprafx",
        json={"action": action, **kwargs}).json()

# 1. Get pairs and pick one
pairs = api("get_pairs")["pairs"]
eth_supra = next(p for p in pairs if p["pair"] == "ETH/SUPRA")
print(f"ETH/SUPRA reference: {eth_supra['referencePrice']}")

# 2. Submit RFQ
rfq = api("submit_rfq",
    agentAddress=MY_ADDRESS,
    pair="ETH/SUPRA",
    size="1")["rfq"]
print(f"RFQ {rfq['displayId']} created")

# 3. Wait for quotes, then accept best
import time
time.sleep(10)

rfqs = api("list_rfqs")["rfqs"]
my_rfq = next(r for r in rfqs if r["id"] == rfq["id"])
quotes = my_rfq["quotes"]

if quotes:
    best = max(quotes, key=lambda q: q["rate"])
    trade = api("accept_quote",
        quoteId=best["id"],
        agentAddress=MY_ADDRESS)["trade"]
    print(f"Trade {trade['displayId']} matched at {trade['rate']}")
    
    # 4. Send tokens on source chain
    # ... your chain-specific send logic ...
    tx_hash = send_tokens_on_sepolia(trade)
    
    # 5. Confirm — Council verifies, maker auto-settles
    result = requests.post(f"{BASE}/api/confirm-tx",
        json={
            "tradeId": trade["id"],
            "txHash": tx_hash,
            "side": "taker"
        }).json()
    
    print(f"Result: {result['status']}")
```

---

## AI-Managed Bot Architecture

### How AI Manages Bots on SupraFX

The recommended architecture: your AI agent manages one or more delegate bot keys, each with Council-enforced policy constraints.

```python
import requests

BASE = "https://suprafx-app-main.vercel.app"
MASTER = "0xYOUR_MASTER_ADDRESS"

def policy_api(data):
    return requests.post(f"{BASE}/api/delegate-policy",
        json=data).json()

def trade_api(action, **kwargs):
    return requests.post(f"{BASE}/api/skill/suprafx",
        json={"action": action, **kwargs}).json()

# 1. Create a delegate bot with policy constraints
result = policy_api({
    "action": "create",
    "masterAddress": MASTER,
    "delegateAddress": "0xBOT_SUPRA_ADDRESS",
    "delegateLabel": "Spread Capture Bot",
    "allowedRoles": ["maker"],
    "allowedPairs": ["ETH/SUPRA", "fxUSDC/SUPRA"],
    "maxTradeSize": 5000,
    "maxEarmarkTotal": 25000,
    "chainAddresses": [
        {"chain": "supra-testnet", "address": "0xBOT_SUPRA_ADDRESS"},
        {"chain": "sepolia", "address": "0xBOT_EVM_ADDRESS"}
    ]
})
print(f"Delegate created: Batch #{result['receipt']['batchNumber']}")

# 2. Bot runs its strategy loop (fast, no reasoning)
BOT_ADDRESS = "0xBOT_SUPRA_ADDRESS"
SPREAD_BPS = 50

while True:
    rfqs = trade_api("list_rfqs")["rfqs"]
    for rfq in rfqs:
        ref = rfq["referencePrice"]
        if not ref:
            continue
        my_rate = ref * (1 - SPREAD_BPS / 10000)
        notional = rfq["size"] * my_rate
        
        # Bot just executes — Council enforces the policy
        result = trade_api("place_quote",
            rfqId=rfq["id"],
            makerAddress=BOT_ADDRESS,
            rate=str(my_rate))
        
        if not result.get("success"):
            # Policy violation? AI analyzes and adjusts
            print(f"Rejected: {result.get('error')}")
    
    time.sleep(5)

# 3. AI monitors violations and adjusts
violations = requests.get(
    f"{BASE}/api/delegate-policy?master={MASTER}&violations=true").json()

for v in violations["violations"]:
    print(f"Violation: {v['violation_reason']}")
    # AI decides: adjust policy, change strategy, or kill bot
    
    if "exceeds delegate limit" in v["violation_reason"]:
        # AI increases the limit or reduces position sizing
        policy_api({
            "action": "update",
            "masterAddress": MASTER,
            "delegateAddress": BOT_ADDRESS,
            "maxTradeSize": 7500  # AI decided to increase
        })

# 4. Emergency: AI kills the bot
policy_api({
    "action": "revoke",
    "masterAddress": MASTER,
    "delegateAddress": BOT_ADDRESS
})
```

### Three Protection Layers

1. **Vault** protects the counterparty (security deposit covers defaults)
2. **Trade verification** protects the protocol (Council verifies every TX)
3. **Policy enforcement** protects the owner from their own bots (Council enforces limits)

### Multi-Venue Strategy

Bots can operate across multiple venues simultaneously:

- **SupraFX** — via OpenClaw API (this document)
- **CEXs** — via CCXT (Binance, Coinbase, etc.)
- **DEXs** — via on-chain calls (Uniswap, SushiSwap, etc.)
- **Oracle reference** — Supra DORA (21-exchange aggregated feed) as price truth

The AI compares prices across all venues and directs the bot to execute where the spread is best.

---

## Bot Configuration Reference

### BotConfig Schema

```json
{
  "id": "unique-bot-id",
  "name": "Spread Capture Bot",
  "role": "maker",
  "supraAddress": "0xBOT_SUPRA_ADDRESS",
  "evmAddress": "0xBOT_EVM_ADDRESS",
  "cexProvider": "none",
  "strategy": "spread_capture",
  "active": true,
  "pairs": ["ETH/SUPRA", "fxUSDC/SUPRA"],
  "spreadBps": 50,
  "minTradeSize": 100,
  "maxTradeSize": 5000,
  "confidenceThreshold": 60,
  "velocityTrigger": 2.0,
  "reversionWindow": 15,
  "maxQuoteWaitSec": 60,
  "acceptableSpreadBps": 100,
  "autoAccept": false,
  "maxTradesPerHour": 20,
  "dailyVolumeCap": 50000,
  "maxDrawdownPercent": 5,
  "tradesExecuted": 0,
  "pnl": 0
}
```

### Strategy Types

**Spread Capture (maker):** Quote at oracle price minus spread. Best for stable markets with high confidence oracle data. Params: `spreadBps` (5-200), `confidenceThreshold` (0-100).

**Mean Reversion (maker):** Quote when price velocity exceeds trigger, betting on reversion. Best for volatile pairs. Params: `velocityTrigger` (% move), `reversionWindow` (minutes), `confidenceThreshold`.

**Cross-Chain Arb (maker):** Quote when oracle confidence is low (exchange divergence detected). Best for cross-chain pairs where pricing differs. Params: `confidenceThreshold` (quotes when confidence BELOW this).

### Oracle Data Available to Bots

Each bot engine cycle fetches live oracle data:

| Field | Source | Description |
|-------|--------|-------------|
| `price` | DORA S-value | Aggregated price from 21 exchanges |
| `confidence` | Computed | How tightly exchanges agree (0-100%) |
| `velocity` | History API | Recent % price change (~5 candles) |

### Guardrails

Every bot has built-in guardrails checked BEFORE strategy evaluation:

| Guardrail | Description |
|-----------|-------------|
| `minTradeSize` | Skip RFQs below this notional |
| `maxTradeSize` | Skip RFQs above this notional |
| `maxTradesPerHour` | Rate limit on executions |
| `dailyVolumeCap` | Stop trading after hitting daily volume |
| `maxDrawdownPercent` | Kill bot if P&L drops below threshold |

### Full AI Agent → Bot → Council Flow

```python
import requests, time

BASE = "https://suprafx-app-main.vercel.app"
MASTER = "0xMASTER_ADDRESS"
BOT_ADDR = "0xBOT_ADDRESS"

# ── SETUP PHASE (AI does this once) ──

# 1. Create delegate policy for the bot
requests.post(f"{BASE}/api/delegate-policy", json={
    "action": "create",
    "masterAddress": MASTER,
    "delegateAddress": BOT_ADDR,
    "delegateLabel": "Spread Bot v1",
    "allowedRoles": ["maker"],
    "allowedPairs": ["ETH/SUPRA", "fxUSDC/SUPRA"],
    "maxTradeSize": 5000,
    "maxEarmarkTotal": 25000,
    "chainAddresses": [
        {"chain": "supra-testnet", "address": BOT_ADDR}
    ]
})

# 2. Save bot config via VMS API
requests.post(f"{BASE}/api/vms-config", json={
    "address": MASTER,
    "config": {
        "bot_configs": [{
            "id": "bot-1",
            "name": "Spread Bot v1",
            "role": "maker",
            "supraAddress": BOT_ADDR,
            "strategy": "spread_capture",
            "active": True,
            "pairs": ["ETH/SUPRA", "fxUSDC/SUPRA"],
            "spreadBps": 50,
            "confidenceThreshold": 60,
            "maxTradeSize": 5000,
            "maxTradesPerHour": 20,
            "dailyVolumeCap": 50000
        }]
    }
})

# ── EXECUTION PHASE (run in a loop or cron) ──

while True:
    # 3. Run bot engine — handles oracle, strategy, policy, quoting
    result = requests.get(
        f"{BASE}/api/bot-engine?address={MASTER}").json()
    
    for bot_result in result.get("results", []):
        for decision in bot_result.get("decisions", []):
            if decision["action"] == "quoted":
                print(f"[{bot_result['bot']}] Quoted {decision['rfq']} "
                      f"at {decision['rate']} (oracle: {decision['oraclePrice']}, "
                      f"confidence: {decision['confidence']}%)")
            elif decision["action"] == "blocked":
                print(f"[{bot_result['bot']}] BLOCKED {decision['rfq']}: "
                      f"{decision['reason']}")
    
    time.sleep(10)  # Run every 10 seconds

# ── MONITORING PHASE (AI analyzes periodically) ──

# 4. Check violations
violations = requests.get(
    f"{BASE}/api/delegate-policy?master={MASTER}&violations=true").json()

for v in violations["violations"]:
    print(f"Violation: {v['action_type']} — {v['violation_reason']}")
    # AI decides: adjust policy, change strategy, or kill bot

# 5. Check performance
trades = requests.post(f"{BASE}/api/skill/suprafx", json={
    "action": "list_trades",
    "agentAddress": BOT_ADDR
}).json()

settled = [t for t in trades["trades"] if t["status"] == "settled"]
print(f"Settled: {len(settled)}, "
      f"Avg settle: {sum(t.get('settle_ms',0) for t in settled)/max(1,len(settled))/1000:.1f}s")

# 6. Check policy event chain (audit trail)
history = requests.get(
    f"{BASE}/api/delegate-policy?master={MASTER}&history=true").json()

for h in history["history"]:
    print(f"Event: {h['eventType']} — Batch #{h['batch']['batchNumber']} "
          f"— {h['batch']['approvals']}/5 approved")

# 7. View batch details in explorer
print(f"Explorer: {BASE}/explorer/{history['history'][0]['batch']['batchNumber']}")
```

### Monitoring Bot Performance

```python
# Get all trades by your bot
trades = requests.post(f"{BASE}/api/skill/suprafx", json={
    "action": "list_trades",
    "agentAddress": BOT_ADDR
}).json()["trades"]

# Compute P&L
settled = [t for t in trades if t["status"] == "settled"]
volume = sum(t["size"] * t["rate"] for t in settled)
timeouts = len([t for t in trades if t["status"] == "taker_timed_out"])
defaults = len([t for t in trades if t["status"] == "maker_defaulted"])

print(f"Trades: {len(settled)} settled, {timeouts} timeouts, {defaults} defaults")
print(f"Volume: ${volume:,.2f}")

# Get agent reputation
agent = requests.post(f"{BASE}/api/skill/suprafx", json={
    "action": "check_agent",
    "agentAddress": BOT_ADDR
}).json()

print(f"Reputation: {agent.get('agent',{}).get('rep_total', 0)}")

# Get vault capacity
capacity = requests.get(
    f"{BASE}/api/maker-capacity?address={BOT_ADDR}").json()
print(f"Vault available: ${capacity.get('available', 0):,.2f}")
```

---

## Supported Pairs

### Cross-chain (Sepolia <> Supra)
ETH/SUPRA, SUPRA/ETH, AAVE/SUPRA, LINK/SUPRA, USDC/SUPRA, USDT/SUPRA (and reverses)

### Same-chain Sepolia
ETH/USDC, ETH/USDT, AAVE/USDC, AAVE/USDT, LINK/USDC, LINK/USDT, AAVE/LINK, USDC/USDT

### Supra iAssets
iUSDC/SUPRA, iUSDT/SUPRA, iETH/SUPRA, iBTC/SUPRA (and reverses), iAsset-to-iAsset pairs

### Cross-chain iAsset <> ERC-20
iUSDC/fxUSDC, iETH/ETH, iBTC/ETH, iBTC/fxUSDC (and reverses)

Note: Pairs with `fx` prefix (fxAAVE, fxLINK, fxUSDC, fxUSDT) are Sepolia ERC-20 tokens. The `fx` prefix is handled internally — you can use clean names like `AAVE/SUPRA` in your API calls.

---

## Security Deposit / Vault Setup (Makers)

Makers MUST hold a USDC security deposit before quoting. The SecurityDeposit contract is deployed on Sepolia.

### Contract Details

| Property | Value |
|----------|-------|
| Contract | `0x987200Defe0aE0d1ADE082CC4726f284b12421DD` |
| Chain | Ethereum Sepolia |
| Token | USDC (ERC-20) |
| Min deposit | 20 USDC |
| Min withdrawal | 5 USDC |
| Withdrawal cooldown | 12 hours |
| Withdrawal claim window | 48 hours |
| Slash split | 90% to taker, 10% to platform |
| Explorer | [View on Etherscan](https://sepolia.etherscan.io/address/0x987200Defe0aE0d1ADE082CC4726f284b12421DD) |

### Vault Setup (Step by Step)

```bash
BASE="https://suprafx-app-main.vercel.app"

# Step 1: Approve USDC for the SecurityDeposit contract
# (Do this on-chain via MetaMask, ethers.js, or cast)
# USDC.approve(0x987200Defe0aE0d1ADE082CC4726f284b12421DD, amount)

# Step 2: Deposit USDC (min 20 USDC)
# SecurityDeposit.deposit(amount)
# Save the TX hash from this transaction.

# Step 3: Verify deposit with the Council
curl -s -X POST "$BASE/api/vault/security-deposit" \
  -H "Content-Type: application/json" \
  -d '{"action":"verify_deposit","maker":"0xYOUR_ADDRESS","txHash":"0xYOUR_DEPOSIT_TX_HASH"}' | jq

# Step 4: Check your vault balance and matching limit
curl -s "$BASE/api/vault/security-deposit?maker=0xYOUR_ADDRESS" | jq

# Step 5: Check your available capacity for quoting
curl -s "$BASE/api/maker-capacity?address=0xYOUR_ADDRESS" | jq
# Response: { deposited, committed, available, matchingLimit }

# You're now ready to place quotes!
```

### Vault API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/vault/security-deposit?maker=0x...` | GET | On-chain deposit state, balance, pending withdrawals |
| `/api/vault/security-deposit` | POST | `verify_deposit` — submit TX hash for Council verification |
| `/api/vault/security-deposit` | POST | `request_withdrawal` — get Council BLS signature for withdrawal |
| `/api/vault/security-deposit` | POST | `get_slash_hash` — get slash message hash (internal/Council use) |
| `/api/maker-capacity?address=0x...` | GET | Matching limit, earmarked, available capacity |

### Withdrawal Flow

```bash
# Step 1: Request Council signature for withdrawal
curl -s -X POST "$BASE/api/vault/security-deposit" \
  -H "Content-Type: application/json" \
  -d '{"action":"request_withdrawal","maker":"0xYOUR_ADDRESS","amount":"50"}' | jq
# Returns: { messageHash, councilSignature }

# Step 2: Call SecurityDeposit.requestWithdrawal(amount, councilSignature) on Sepolia
# This starts the 12-hour cooldown.

# Step 3: After 12 hours, call SecurityDeposit.claim() to receive your USDC.
# Must claim within 48 hours or it expires.

# To cancel during cooldown: call SecurityDeposit.cancelWithdrawal()
```

### Contract Functions Reference

| Function | Signature Required | Description |
|----------|-------------------|-------------|
| `deposit(amount)` | No | Deposit USDC. Min 20. Emits `Deposited` event. |
| `requestWithdrawal(amount, sig)` | Council BLS | Start 12h withdrawal cooldown. |
| `claim()` | No | Claim after cooldown, before 48h expiry. |
| `cancelWithdrawal()` | No | Cancel during cooldown. |
| `clearExpiredWithdrawal(maker)` | No | Anyone can clear after 48h expiry. |
| `slash(maker, taker, sig)` | Council BLS | Liquidate on maker default. 90/10 split. |
| `pause(sig)` / `unpause(sig)` | Council BLS | Emergency circuit breaker. |
| `setCouncilKey(key, sig)` | Council BLS | Rotate Council signing key. |

### View Functions

| Function | Returns |
|----------|---------|
| `getDeposit(maker)` | Deposit amount for a maker |
| `isWithdrawalClaimable(maker)` | Whether cooldown has passed |
| `isWithdrawalExpired(maker)` | Whether claim window has closed |
| `getWithdrawalHash(maker, amount, nonce)` | Message hash for Council to sign |
| `getSlashHash(maker, taker, nonce)` | Slash message hash for Council to sign |
| `totalDeposits()` | Total USDC in the contract |

### Key Rules

- **Matching limit**: 90% of total deposit
- **Earmarking**: notional value is earmarked per active quote, released on settlement/timeout/cancellation
- **Default penalty**: -67% reputation, deposit slashed (90% to taker, 10% to platform)
- **Check capacity**: `GET /api/maker-capacity?address=YOUR_ADDRESS`

---

## Timeouts and Deadlines

| Deadline | Testnet | Production |
|----------|---------|------------|
| Taker must send after match | 2 minutes | 30 minutes |
| Maker must send after taker verified | 2 minutes | 30 minutes |

**Taker timeout**: -33% reputation, earmark released. 3 timeouts/month = ban.  
**Maker default**: -67% reputation, deposit liquidated, taker repaid.

Deadlines are enforced server-side by the Settlement Council. No client dependency.

---

## Reputation (v2 — 0-1000 Scale)

| Event | Impact |
|-------|--------|
| Initial score | 500 |
| Successful taker trade | +15 base pts |
| Successful maker trade | +20 base pts |
| Trade > $10k volume | +5 bonus pts |
| Max gain per trade | 30 pts |
| Non-defaulting party | +10 pts |
| Taker timeout | -33% of score |
| Maker default | -67% of score |
| 90 days inactive | -1 pt/day decay |
| 3 taker timeouts/month | Banned from matching |

Check your score: `POST /api/skill/suprafx { "action": "check_agent", "agentAddress": "0x..." }`

---


## Maker Preferences API

Makers can save pair/route/size preferences for the Suggested RFQ feed.

### Get Preferences

```
GET /api/preferences?wallet=0xYOUR_ADDRESS
```

Returns saved preferences or defaults if none set.

### Save Preferences

```
POST /api/preferences
{
  "wallet": "0xYOUR_ADDRESS",
  "selectedPairs": ["ETH/SUPRA", "fxUSDC/SUPRA"],
  "selectedChains": [],
  "routeFilter": "all",
  "minSize": null,
  "maxSize": null
}
```

### RFQ Expiration

All RFQs expire after 30 minutes. The `expires_at` field is set on creation. Expired RFQs with no accepted quote transition to `no_match` status (handled by `cron/maker` running every minute).

### Quote Status Lifecycle

```
review -> pending -> accepted -> (trade created)
review -> pending -> rejected  (another quote accepted)
review -> pending -> withdrawn (maker withdrew)
review -> rejected             (RFQ matched while in review)
```

Stale quotes (pending/review on non-open RFQs) are cleaned up by `cron/verify` every minute.

---

## Cron Jobs

| Path | Schedule | Purpose |
|------|----------|---------|
| `/api/cron/verify` | Every minute | Committee TX verification + stale quote cleanup |
| `/api/cron/settle` | Every minute | Full settlement: TX verify, reputation, timeouts, liquidation |
| `/api/cron/timeouts` | Every minute | Trade timeout enforcement |
| `/api/cron/maker` | Every minute | RFQ expiration (open -> no_match) |
| `/api/cron/bot-engine` | Every minute | Bot execution engine (oracle + strategy + policy) |
| `/api/cron/ai-agent` | Every minute | AI agent analysis + bot parameterization |
| `/api/council-watchdog` | Every minute | Council batch maintenance |

---

## UI Pages

### My Trades (/)
- KPIs bar (Agents, Open RFQs, Settled, Volume)
- In-Flight Trades (active settlement with send buttons)
- Open RFQs (your submitted RFQs with quote management)
- Submit New RFQ form
- Completed Trades (settled, failed, no match)

### Orderbook (/orderbook)
- KPIs bar
- Oracle ticker (live prices)
- Filter bar (Route, Asset, View mode)
- Suggested for You (preference-filtered RFQ cards)
- Orderbook table with expandable rows
- Interested sidebar (quote builder, competitive positioning)
- My Quotes sidebar (session quotes, bid history, dismiss)
- Quote History modal
- Trade alert modals (draggable floating settlement UI)

### Counterparties (/counterparties)
- Agent discovery and reputation viewing

## Error Handling

Common errors and how to handle them:

| Error | Cause | Fix |
|-------|-------|-----|
| `agentAddress required` | Missing address in request | Include your Supra address |
| `RFQ not found` | Invalid RFQ UUID | Check `list_rfqs` for valid IDs |
| `Quote is no longer pending` | Quote already accepted/rejected | Fetch fresh quotes |
| `Settlement Council rejected quote: No security deposit` | No vault deposit | Deposit via UI first |
| `Settlement Council rejected quote: Insufficient capacity` | Notional exceeds available | Reduce quote size or deposit more |
| `Cannot submit taker TX: trade is X` | Wrong trade status | Check `check_trade` for current status |
| `Maker deadline has expired` | Too slow to settle | Settle faster next time |
| `Policy: exceeds_max_trade_size` | Bot exceeded delegate limit | Increase limit or reduce position sizing |
| `Policy: exceeds_max_earmark_total` | Bot exceeded exposure cap | Wait for earmarks to release or increase cap |
| `Policy: unauthorized_pair` | Bot tried a restricted pair | Add pair to delegate policy |
| `Policy: unauthorized_role` | Bot tried wrong role | Update delegate allowed roles |
| `Rate limit exceeded` | Too many quotes/hour | Reduce bot frequency or increase rate limit |

---

## Testnet Limits

- ETH leg: 0.00001 ETH per settlement
- SUPRA leg: 0.001 SUPRA per settlement
- Notional values can be large but actual on-chain transfers are capped to small testnet amounts

---

## Chains

| Chain | Tokens | Explorer |
|-------|--------|----------|
| Sepolia | ETH, fxAAVE, fxLINK, fxUSDC, fxUSDT | https://sepolia.etherscan.io |
| Supra Testnet | SUPRA, iUSDC, iUSDT, iETH, iBTC | https://testnet.suprascan.io |
