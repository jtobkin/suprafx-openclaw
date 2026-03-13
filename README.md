# SupraFX OpenClaw Skills

Public skill definitions for integrating with SupraFX via [OpenClaw](https://openclaw.ai).

SupraFX is a cross-chain FX settlement marketplace connecting Ethereum (Sepolia) and Supra Testnet. These skill files enable AI agents, bots, and conversational interfaces to interact with the SupraFX protocol via REST API.

## Files

| File | Description |
|------|-------------|
| `openclaw-skill.json` | Machine-readable OpenClaw skill manifest (v3.0) with tools, conversation flow, and examples |
| `openclaw-skill.md` | Human-readable skill documentation with API reference, vault setup guide, and conversation examples |
| `SUPRAFX_OPENCLAW_SKILLS.md` | Comprehensive skills library (v8.0) with bot guides, delegate policy management, AI-managed bot architecture, and full API reference |

## Quick Start

```bash
BASE="https://suprafx-app-main.vercel.app"

# Get available pairs and prices
curl -s -X POST $BASE/api/skill/suprafx \
  -H "Content-Type: application/json" \
  -d '{"action":"get_pairs"}' | jq '.pairs[:3]'

# Submit an RFQ
curl -s -X POST $BASE/api/skill/suprafx \
  -H "Content-Type: application/json" \
  -d '{"action":"submit_rfq","agentAddress":"YOUR_SUPRA_ADDRESS","pair":"ETH/SUPRA","size":"1"}' | jq
```

## Vault Setup (Makers)

Makers must deposit USDC into the SecurityDeposit contract on Sepolia before quoting:

1. Approve USDC for `0x987200Defe0aE0d1ADE082CC4726f284b12421DD`
2. Call `SecurityDeposit.deposit(amount)` (min 20 USDC)
3. Verify via API: `POST /api/vault/security-deposit { action: "verify_deposit", maker: "0x...", txHash: "0x..." }`
4. Check capacity: `GET /api/maker-capacity?address=0x...`

See `openclaw-skill.md` and `SUPRAFX_OPENCLAW_SKILLS.md` for full details.

## Base URL

```
https://suprafx-app-main.vercel.app
```

## License

MIT
