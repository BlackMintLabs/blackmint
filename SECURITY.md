# Security Policy

## Reporting a Vulnerability

At BlackMint, we take security seriously. If you discover a security vulnerability, we appreciate your responsible disclosure and will work with you to resolve it promptly.

**Please do not report security vulnerabilities through public GitHub issues.** This would expose the vulnerability before it is fixed.

Instead, report it privately using GitHub's private vulnerability reporting:

1. Go to the [Security tab](https://github.com/BlackMintLabs/blackmint/security) of this repository
2. Click **"Report a vulnerability"**
3. Fill in the details. This creates a private report visible only to us, not the public

If you can't use GitHub, send a short message through the contact page at [blackmint.app/contact](https://blackmint.app/contact) saying you have a security report and asking for a private way to share it. Please don't put technical details in that first message.

Include the following in your report:
- A clear description of the vulnerability
- Steps to reproduce the issue
- The potential impact
- Any suggested fix (optional)

Never include your seed phrase or private keys in a report.

## What to Expect

- We will acknowledge your report within 3 working days
- We will give you a more detailed response within 14 days
- We will keep you informed of our progress
- We will tell you when the issue has been resolved

BlackMint does not currently run a paid bug bounty program.

## Scope

In scope:
- The BlackMint web application and its subdomains
- BlackMint API endpoints
- Authentication and wallet connection flows
- On-chain payment verification logic
- API key generation, authentication and rate limiting

Out of scope:
- Third-party services and APIs (Helius, Anthropic, CoinGecko, alternative.me)
- The Solana blockchain itself
- Social engineering attacks
- Denial of service attacks and high-volume automated testing
- Automated scanner output without a demonstrated impact
- Testing against other users' accounts, wallets or data

## Supported Version

BlackMint is a hosted service. Only the live version at [blackmint.app](https://blackmint.app) is supported.

## Security Measures

- Wallet authentication uses Sign-In With Solana (SIWS). We never store or request private keys
- Payments are verified on-chain with replay protection, so each transaction signature can only be used once
- API keys are stored as SHA-256 hashes, and the plaintext key is shown only once at creation
- All connections are encrypted with HTTPS/TLS
- We collect minimal data. See [PRIVACY.md](PRIVACY.md) for details

## Responsible Disclosure

We follow responsible disclosure principles. We ask that you:
- Give us reasonable time to fix the issue before public disclosure
- Not exploit the vulnerability beyond what is necessary to demonstrate it
- Not access, modify or delete other users' data
- Act in good faith throughout the process

> _**Safe Harbor:** We will not pursue legal action against researchers who act in good faith and follow these guidelines._
