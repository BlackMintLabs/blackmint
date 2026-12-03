# Changelog
All notable changes to BlackMint are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]
### Planned
- Telegram wallet alerts return (new alerts bot)
- Paid API plans (Premium and Pro) open for payment
- Mobile layout for Investigate
- Real 24H and 7D balance change, and real activity and alerts, for the Whale Tracker
- Portfolio tracking across multiple wallets
- Mobile app

---

## [1.3.1] — 2026-12-01
### Added
- Daily cap on AI risk recommendations across all users, to keep the service sustainable

### Changed
- API documentation now states that Premium and Pro plans are opening soon
- API documentation (`API.md`) rewritten: risk score factors and weights explained, API host added, accuracy fixes

---

## [1.3.0] — 2026-11-30
### Added
- **Investigate** — trace where a wallet's funds went or came from across multiple hops, ask the AI Assistant about a wallet, keep findings in cases, and export a report in which every step links to its transaction on Solscan. Investigate is an investigation aid: it shows on-chain transfers and does not identify who controls a wallet. Desktop only for now
- Link previews for blackmint.app (title, description and preview image) when shared on X, Telegram and other apps
- Landing page: Investigate card and a fourth "Investigate" step in the How it works story

### Changed
- Whale Tracker now shows only live data. Removed figures that were not backed by real on-chain data: the 24H and 7D change columns, First Seen, the 24H volume card, the sparkline graphs, the 24H activity breakdown and the recent alerts panel. The 24H volume card is replaced by Average Balance. Balances and the token leaderboard are unchanged
- Telegram alert linking is temporarily disabled while the alerts bot is rebuilt; the Alerts tab and the landing page say alerts are coming back soon
- Subscribe page shows "Payments are opening soon" while paid API plans are switched off; the app itself stays free
- Investigate shows a desktop-only notice on phones until its mobile layout is ready
- Risk recommendations show a clear message when your daily limit is reached
- Privacy Policy and Terms updated: clearer description of the data collected, plan length stated as 365 days from payment

### Fixed
- Network Status no longer shows "Degraded" (the RPC connection was pointing at a retired key)

---

## [1.2.0] — 2026
### Changed
- **BlackMint is now free to use** — every feature (Risk Score, Whale Tracker, AI Assistant, Alerts) is available to any connected wallet, no subscription required
- Subscription tiers now apply to **API access only** — the app itself has no paywall
- API pricing rebuilt around a weight-based rate limit system: Free (weight 5), Premium (weight 20), Pro (weight 50)
- Subscription pricing is now USD-pegged ($250/year Premium, $750/year Pro), with the exact SOL amount computed live from the current SOL/USD price at checkout rather than a fixed SOL amount

### Added
- Real REST API authentication — API keys can now actually authenticate external requests
- Weight-based rate limiting per API tier
- Expanded public API surface: wallet balance, wallet risk history, and market prices/sentiment/top movers, alongside the existing wallet risk, transactions, and token holdings endpoints
- Wallet-level risk score caching to reduce redundant lookups on repeat requests

### Fixed
- Wallet session no longer clears unexpectedly on page refresh

### Removed
- Pricing section removed from the landing page, reflecting BlackMint's move to free-to-use

---

## [1.1.0] — 2026
### Added
- Telegram wallet alerts — link your account via a one-time code, monitor wallets, and receive instant notifications of on-chain activity, with full alert history
- Risk history page — full stored risk score history for any wallet
- Tiered daily usage limits on AI-powered features (AI Assistant, risk recommendations), scaled by subscription tier
- Redesigned Alerts, API documentation, and subscription management pages

---

## [1.0.0] — 2026
### Added
- Initial release of BlackMint
- Wallet overview dashboard with SOL balance, USD value, token count, and transaction count
- Full enriched transaction history powered by Helius — swaps, transfers, staking, and failed transactions
- On-chain risk scoring (0–100) with four heuristic factors: Activity History, Activity Level, Failed Transactions, and Diversification
- AI-powered risk recommendations via Anthropic Claude
- Risk score trend tracking
- Whale Tracker — watchlist of high-value wallets with balance tracking
- Token holder leaderboard for any SPL token
- AI Assistant — persistent chat with full conversation history
- Wallet search with recent search history
- Market Overview — top 100 Solana tokens with price, market cap, volume, and 24H change
- Fear and Greed sentiment gauge
- Token allocation chart
- API key generation and management
- Sign-In With Solana (SIWS) authentication
- On-chain SOL subscription payments with replay protection
- Free, Premium, and Pro subscription tiers
- Subscription management with downgrade, cancel, and resume flows
- Landing page with hero, features, pricing, and CTA sections

### Security
- API keys stored as SHA-256 hashes
- On-chain payment verification with transaction signature replay protection
- HTTPS enforced across all endpoints

---

## [0.9.0] — 2025
### Added
- Beta version of BlackMint
- Core wallet analysis features
- Initial subscription payment flow
- Whale tracking watchlist
- AI assistant integration

---

*BlackMint is built on Solana. All payments are on-chain and fully transparent.*
