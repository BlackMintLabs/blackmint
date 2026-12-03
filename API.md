# BlackMint API

**Real-time Solana wallet intelligence and market data, over REST.**

> Query any Solana wallet's on-chain risk profile, transaction history and holdings, plus live market data, with a single API key. Free to start, no signup fee, no credit card. Higher-rate plans (Premium and Pro) are opening soon.

---

## Contents

- [Quick Start](#quick-start)
- [Authentication](#authentication)
- [Rate Limits](#rate-limits)
- [Endpoints](#endpoints)
- [Risk Score](#risk-score)
- [Errors](#errors)
- [Notes](#notes)

---

## Quick Start

**1. Get a key.** Connect your wallet on [BlackMint](https://blackmint.app), sign in, and generate a key from the API tab. It's free and instant.

**2. Make a request:**

```bash
curl https://api.blackmint.app/api/wallet/{address}/risk \
  -H "Authorization: Bearer bm_live_your_key_here"
```

**3. Read the response:**

```json
{
  "score": 42,
  "band": "Medium",
  "stats": {
    "txCount": 87,
    "failed": 3,
    "ageDays": 120
  }
}
```

No OAuth flow, no client registration, no approval wait.

---

## Authentication

Every request needs your key in one of these headers:

| Header | Example |
|---|---|
| `Authorization` | `Bearer bm_live_your_key_here` |
| `X-API-Key` | `bm_live_your_key_here` |

Missing or invalid keys return `401 Unauthorized`.

---

## Rate Limits

BlackMint uses a weight-based system: your plan gives you a total request-weight budget per second, and each endpoint costs a fixed weight against it.

| Plan | Price | Weight Budget | Example | Status |
|---|---|---|---|---|
| **Free** | $0 | 5 | ~5 req/sec on a weight-1 endpoint | Available now |
| **Premium** | $250 / year | 20 | ~10 req/sec on a weight-2 endpoint | Opening soon |
| **Pro** | $750 / year | 50 | ~25 req/sec on a weight-2 endpoint | Opening soon |

**Requests/sec = your plan's weight budget ÷ the endpoint's weight.**

Going over budget returns a `429 Too Many Requests` response with a `Retry-After` header telling you how many seconds to wait:

```json
{
  "error": "Rate limit exceeded",
  "tier": "free",
  "budget": 5,
  "weight": 2
}
```

Paid plans will be billed once a year, on-chain in SOL. The SOL amount is calculated at checkout from the live SOL/USD rate, so you always pay the listed USD price.

---

## Endpoints

| Endpoint | Weight | What it returns |
|---|---|---|
| [`GET /wallet/:address/tokens`](#get-walletaddresstokens) | 1 | SPL token holdings and balances |
| [`GET /wallet/:address/balance`](#get-walletaddressbalance) | 1 | Live SOL balance |
| [`GET /wallet/:address/risk`](#get-walletaddressrisk) | 2 | BlackMint Risk Score (0-100) |
| [`GET /wallet/:address/transactions`](#get-walletaddresstransactions) | 2 | Enriched transaction history |
| [`GET /wallet/:address/risk-history`](#get-walletaddressrisk-history) | 2 | Stored risk score history |
| [`GET /watchlist/leaderboard/:mint`](#get-watchlistleaderboardmint) | 3 | Top holders for a token |
| [`GET /market/prices`](#get-marketprices) | 1 | Live BTC/ETH/SOL/BNB/XRP prices |
| [`GET /market/sentiment`](#get-marketsentiment) | 1 | Fear & Greed index reading |
| [`GET /market/top`](#get-markettop) | 1 | Top-performing Solana tokens |

All paths are relative to `https://api.blackmint.app/api`.

---

### `GET /wallet/:address/tokens`

SPL token holdings and balances for a wallet.

Request:

```bash
curl https://api.blackmint.app/api/wallet/{address}/tokens \
  -H "Authorization: Bearer bm_live_..."
```

Response:

```json
{
  "address": "...",
  "count": 3,
  "tokens": [
    { "mint": "...", "symbol": "...", "amount": 1000 }
  ]
}
```

---

### `GET /wallet/:address/balance`

Live SOL balance for a wallet.

---

### `GET /wallet/:address/risk`

The BlackMint Risk Score for a wallet. See [Risk Score](#risk-score) for how it is built and what it means.

Request:

```bash
curl https://api.blackmint.app/api/wallet/{address}/risk \
  -H "Authorization: Bearer bm_live_..."
```

Response:

```json
{
  "score": 42,
  "band": "Medium",
  "factors": [
    {
      "name": "Activity History",
      "score": 30,
      "weight": 0.25,
      "detail": "Recent activity spans ~120 days"
    }
  ],
  "stats": {
    "txCount": 87,
    "failed": 3,
    "failedRatio": 0.034,
    "ageDays": 120,
    "distinctTokens": 6,
    "topShare": 0.41
  }
}
```

---

### `GET /wallet/:address/transactions`

Enriched transaction history: swaps, transfers, staking, and failed transactions.

---

### `GET /wallet/:address/risk-history`

Stored history of how a wallet's risk score has changed over time.

---

### `GET /watchlist/leaderboard/:mint`

Top holders for a given SPL token mint.

---

### `GET /market/prices`

Live prices and 24h change for BTC, ETH, SOL, BNB, and XRP.

Response:

```json
{
  "coins": [
    { "symbol": "SOL", "name": "Solana", "price": 99.31, "change24h": -4.98 }
  ],
  "cached": false
}
```

---

### `GET /market/sentiment`

Current Fear & Greed index reading.

---

### `GET /market/top`

Top-performing Solana tokens right now.

---

## Risk Score

The BlackMint Risk Score runs from 0 to 100. **A higher score means more risk signals were found in the wallet's observable on-chain behaviour.** It is a heuristic indicator built from four weighted factors:

| Factor | Weight | What it looks at |
|---|---|---|
| Activity History | 25% | How long the wallet's recent activity spans |
| Activity Level | 20% | How many recent transactions were analysed |
| Failed Transactions | 30% | The share of recent transactions that failed |
| Diversification | 25% | How many distinct fungible tokens the wallet holds |

Each factor is scored from 0 to 100 and combined using the weights above. Every response includes the individual factors and the stats behind them, so you can see exactly how a score was reached.

The score is a heuristic based on observable on-chain behaviour. It is not a guarantee, a scam verdict, or financial advice.

---

## Errors

| Status | Meaning |
|---|---|
| `400` | Invalid request, usually a malformed wallet or token address |
| `401` | Missing or invalid API key |
| `404` | Resource not found |
| `429` | Rate limit exceeded for your plan |
| `502` | An upstream data source (Helius, CoinGecko, alternative.me) is temporarily unavailable |

---

## Notes

- Responses are built from live on-chain and market data sources. Market responses may be cached for a short time, and say so in a `cached` field.
- Store your API key securely. BlackMint only stores a hash of it. The plaintext key is shown once, at creation, and can't be retrieved again.
- Endpoints and response shapes may evolve. Check the [Changelog](CHANGELOG.md) for updates.
- Found a bug or want an endpoint added? [Open an issue](https://github.com/BlackMintLabs/blackmint/issues).
