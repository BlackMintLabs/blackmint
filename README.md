<div align="center">

<img src="./blackmint-logo.png" width="80" height="80" alt="BlackMint Logo" />

# BlackMint

**Free Solana wallet intelligence**

[![License](https://img.shields.io/badge/license-MIT-C8FF00?style=flat-square)](LICENSE.md)
[![Built on Solana](https://img.shields.io/badge/built%20on-Solana-9945FF?style=flat-square&logo=solana)](https://solana.com)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)](https://typescriptlang.org)

*See what smart money sees.*

[Website](https://blackmint.app) · [X](https://x.com/BlackMintApp) · [Community](https://t.me/BlackMintCommunity) · [Report a Bug](https://github.com/BlackMintLabs/blackmint/issues) · [Request a Feature](https://github.com/BlackMintLabs/blackmint/issues)

</div>

---

## What is BlackMint?

BlackMint is a Solana wallet intelligence platform for ordinary users, independent investigators and small teams. Paste in a wallet address and see what is going on with it: balance, transaction history, risk signals and whale activity, plus an AI Assistant you can ask questions in plain language, all backed by live blockchain data.

**The app is free to use.** No sign-up and no credit card. Connect your Solana wallet and start in seconds. Daily limits apply to AI features.

---

## Features

### Risk Score
An on-chain heuristic risk assessment for any Solana wallet. BlackMint looks at activity history, activity level, transaction failure rate and token diversification to generate a 0-100 score, with optional AI-generated recommendations that explain the result in plain English. A higher score means more risk signals were found. It is an indicator based on observable on-chain behaviour, not a guarantee, a scam verdict or financial advice.

### Transaction Intelligence
Enriched transaction history powered by Helius. Filter by swaps, transfers and failed transactions, with token logos, counterparty addresses and volumes.

### Wallet Search
Analyse any Solana wallet address instantly. Recent searches are saved locally in your browser for quick access.

### Whale Tracker
Build a watchlist of high-value wallets, track their SOL balances, and browse the top holders of any token.

### Investigate
Trace where a wallet's funds went or came from across multiple hops, ask the AI Assistant about what you find, keep your findings in cases, and export a report in which every step links to its transaction on Solscan. Investigate is an investigation aid: it shows on-chain transfers and does not identify who controls a wallet. Desktop only for now.

### AI Assistant
Ask questions about any wallet and get insights from on-chain data in plain English.

### Market Overview
Solana ecosystem market data: top tokens by market cap, 24H price changes and volume, plus a Fear and Greed sentiment gauge.

### REST API
Programmatic access to wallet and market data for developers. Generate an API key for free and start making requests immediately: wallet balances, token holdings, transaction history, risk scores, risk history, market data and token leaderboards. Higher request-rate plans are opening soon. See [API.md](API.md).

### Wallet Alerts
Telegram notifications when a monitored wallet makes an on-chain move. Connect Telegram from the Alerts tab with a one-time link code, then add wallets through the bot at [@BlackMintAlertsBot](https://t.me/BlackMintAlertsBot). Monitored wallets are checked every minute. Free accounts can monitor a small number of wallets.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React, TypeScript, Tailwind CSS |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL |
| Blockchain | Solana Web3.js, Wallet Adapter, SIWS |
| Data | Helius RPC & DAS API, CoinGecko, alternative.me |
| AI | Anthropic Claude (Haiku) |
| Auth | Sign-In With Solana (JWT) + API key authentication |
| Payments | On-chain SOL payments with replay protection, priced in live USD-equivalent SOL |

---

## Pricing

BlackMint itself is free to use. The only paid option is **API access**, for developers who need a higher request rate than the free tier provides. Every plan gets a request-weight budget, and each API endpoint costs a fixed weight against it.

| Plan | Price | Rate Budget | Status |
|---|---|---|---|
| **Free** | $0 | Weight 5 (about 5 requests/sec on a weight-1 endpoint) | Available now |
| **Premium** | $250 / year | Weight 20 (about 20 requests/sec on a weight-1 endpoint) | Opening soon |
| **Pro** | $750 / year | Weight 50 (about 50 requests/sec on a weight-1 endpoint) | Opening soon |

Paid plans will be billed on-chain in SOL, priced live against the current SOL/USD rate at checkout, so you always pay the equivalent of the listed USD price, not a fixed SOL amount.

---

## Getting Started

You need a Solana wallet such as Phantom or Solflare.

1. Go to [blackmint.app](https://blackmint.app) and connect your wallet
2. Sign the authentication message
3. Every feature is available straight away, with no plan selection

For the API, generate a free key from the API tab and follow [API.md](API.md).

---

## Architecture

```
blackmint-frontend/     -> Next.js app (Vercel)
blackmint-backend/      -> Express API (Railway)
                        -> PostgreSQL (Railway)
                        -> Helius RPC (Solana data)
                        -> CoinGecko & alternative.me (market data)
                        -> Anthropic API (AI)
```

The frontend talks to the backend over a REST API. Authentication uses Sign-In With Solana (SIWS): your wallet signs a message, the backend verifies the signature and issues a JWT. No passwords are used or stored. External API requests authenticate with a generated API key instead, rate-limited according to your plan.

API subscription payments are verified on-chain by checking the Solana blockchain for a confirmed SOL transfer to the BlackMint treasury wallet worth at least the plan's listed USD price at the time of payment.

---

## Roadmap

**Live**
- [x] Wallet overview and SOL balance tracking
- [x] Full transaction history with enriched metadata
- [x] On-chain risk scoring with optional AI recommendations
- [x] Whale watchlist and token holder leaderboard
- [x] AI wallet assistant
- [x] Investigate: fund tracing, cases and reports
- [x] REST API with API-key authentication and weight-based rate limiting
- [x] Telegram wallet alerts

**Coming next**
- [ ] Paid API plans open for payment
- [ ] Investigate on mobile
- [ ] Live 24H and 7D balance changes in the Whale Tracker

**Later**
- [ ] Portfolio tracking across multiple wallets
- [ ] Mobile app

---

## Security

- Payments are verified on-chain with replay protection (each transaction signature can only be used once)
- Wallet authentication uses Sign-In With Solana, and we never store private keys
- API keys are stored as SHA-256 hashes, and the plaintext key is shown only once at creation
- We collect minimal data. See [PRIVACY.md](PRIVACY.md) for exactly what

To report a security problem privately, see [SECURITY.md](SECURITY.md), or use the contact page at [blackmint.app/contact](https://blackmint.app/contact). Please do not open a public issue.

---

## Contributing

Found a bug or have a feature idea? Open an issue on this repository. See [CONTRIBUTING.md](CONTRIBUTING.md) first, and never post a seed phrase, private key or API key in an issue.

---

## Disclaimer

BlackMint shows public on-chain data and heuristic scores for information only. Nothing here is financial, investment or legal advice, and BlackMint does not identify who controls a wallet.

---

## License

This repository (documentation, issue tracking and support) is released under the MIT License. See [LICENSE.md](LICENSE.md) for the full text.

BlackMint's application source code (frontend and backend) is proprietary and not included in this repository. The MIT license applies only to the contents of this repository itself: the README, documentation and any code samples shown here. It does not cover the BlackMint application, the BlackMint API service, or the BlackMint name and logo.

---

<div align="center">

Built on Solana

</div>
