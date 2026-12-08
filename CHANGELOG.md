## [Unreleased]
### Planned
- Paid API plans (Premium and Pro) open for payment
- Mobile layout for Investigate
- Real 24H and 7D balance change, and real activity and alerts, for the Whale Tracker
- Portfolio tracking across multiple wallets
- Mobile app

---

## [1.4.0] — 2026-12-08
### Added
- **Telegram wallet alerts are back** with a new alerts bot, @BlackMintAlertsBot. Link your account with a one-time code, monitor wallets, and get a message when a monitored wallet makes an on-chain move
- Bot command menu (`/link`, `/add`, `/remove`, `/list`, `/status`, `/help`)
- Free accounts can monitor up to 2 wallets; paid plans allow more. A total cap on monitored wallets keeps the service sustainable

### Changed
- Monitored wallets are checked every 60 seconds
- Swap and token transfer alerts now include a plain-English description of the transaction
- Wallet addresses are validated when you add a monitor, and labels are limited to 40 characters with special formatting characters removed
- Privacy Policy now states that your Telegram username is stored together with your chat ID when you connect alerts
- The Alerts page and landing page no longer say alerts are "coming back soon"

### Removed
- The estimated USD value in whale alerts, which used a fixed price rather than a live one

---
