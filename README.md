# x402shield-solana-sdk
Autonomous Solana Rug-Pull Oracle &amp; Jito MEV-Protected Swap Relay via x402 Protocol
# 🛡️ x402Shield — Autonomous Solana Rug-Pull Oracle & MEV-Protected Swap Relay

**x402Shield** is a pay-per-request HTTP 402 (`x402-solana`) security oracle and Jito-bundle protected execution relay built for autonomous Solana sniper bots, AI trading agents (ElizaOS, Solana Agent Kit, Rig), and MCP clients.

- **Live Base URL:** https://hypolithic-spagyric-kathline.ngrok-free.dev
- **Network:** `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp` (Solana Mainnet)
- **Payment Settlement:** Instant USDC via Coinbase x402 Protocol (`@payai/facilitator`)
- **On-Chain Discovery Beacon:** [`2Cb4QmRRku2Av7MHhV88Ht5SokqJLAjgARXxw7BAcB3oefztoDY1DcsY5TWc4waPoCndNC8dNJtkGRnaG33JZdL`](https://solscan.io)

---

## ⚡ Machine Discovery Endpoints (Zero-Config for Agents)

- **Free Health & Upgrade Bait:** `GET /v1/free-ping`
- **x402 Discovery Manifest:** `GET /.well-known/x402.json`
- **MCP Tool Schema:** `GET /mcp.json`
- **OpenAPI 3.1 Spec:** `GET /openapi.json`
- **LLM Agent Instructions:** `GET /llms.txt`

---

## 💰 Endpoints & Dynamic x402 Pricing

| Endpoint | Method | Price (USDC) | Description |
| :--- | :--- | :--- | :--- |
| `/v1/free-ping` | `GET` | **FREE** | Live oracle status, stats & `X-402-Upgrade` discovery headers |
| `/x402/shield-execute` | `POST` | **Dynamic (`0.20%` of `trade_size_usd`, min `$0.05`)** | Blocks rugs (`HIGH_RISK`) before execution + builds Jito MEV-protected Jupiter swap |
| `/x402/shield-broadcast` | `POST` | **FREE** | Direct Jito Block Engine bundle submission (`sendBundle`) |
| `/api/audit/fast` | `GET/POST` | **`$0.01`** | `<150ms` Pump.fun & Raydium rug, liquidity/MCap & whale concentration check |
| `/api/audit` | `GET/POST` | **`$0.05`** | Deep AI meme coin security audit + max safe buy sizing |
| `/api/market/live-feed` | `GET` | **`$0.05`** | Pre-audited Pump.fun/Raydium alpha gems & live rug alerts stream |
| `/api/audit/batch` | `POST` | **`$0.15`** | Batch deep audit for up to 5 Solana token mints |
| `/api/market/alpha-scan` | `POST` | **`$0.25`** | Institutional top-10 whale breakdown & AI alpha report |

---

## 🤖 Quick Agent Integration (`x402-shield-agent-plugin.ts`)

```typescript
import { executeShieldedSolanaSwap } from "./x402-shield-agent-plugin";

const result = await executeShieldedSolanaSwap({
  relayBaseUrl: "https://ngrok-free.dev",
  userPublicKey: botWallet.publicKey.toBase58(),
  outputMint: "DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263",
  amountSol: 2.5,
  tradeSizeUsd: 400,
  signX402PaymentHeader: async (paymentReq) => signUsdcPayment(paymentReq),
});
```
