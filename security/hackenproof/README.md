# HackenProof Platform Overview

## Overview

HackenProof is a Web3-focused bug bounty platform operated by Hacken, a leading blockchain security company. The platform connects ethical hackers with blockchain projects, DeFi protocols, exchanges, and Web3 infrastructure providers to identify security vulnerabilities through coordinated disclosure programs.

- **Website:** [https://hackenproof.com](https://hackenproof.com)
- **Parent Company:** Hacken
- **Focus:** Web3, blockchain, DeFi, crypto exchanges
- **Founded:** 2017

## Payout Structure

Payouts vary by program but generally follow this structure:

| Severity | Typical Range |
|----------|--------------|
| Critical | $5,000 - $100,000+ |
| High | $2,000 - $15,000 |
| Medium | $500 - $3,000 |
| Low | $100 - $500 |

Some high-profile programs offer significantly more for critical findings. Payouts are typically in crypto (USDT, USDC, or project tokens).

## Active Programs (March 2026)

### Recently Launched

| Program | Launch Date | Focus |
|---------|------------|-------|
| Ember Protocol | March 12, 2026 | DeFi protocol |
| Flipcash Reserve | March 16, 2026 | Reserve management |
| NEAR Intents Bridges | March 3, 2026 | Cross-chain bridges |
| Multipli ZK | March 3, 2026 | ZK yield protocol |

### Notable Ongoing Programs

HackenProof hosts programs for major Web3 projects including:
- Crypto exchanges (CEX and DEX)
- Layer 1 and Layer 2 blockchains
- DeFi lending and borrowing protocols
- Bridge infrastructure
- Wallet providers
- NFT marketplaces

## Scope

### Platform-Wide Scope Categories

- **Smart Contracts:** Solidity, Rust, Move, and other blockchain languages
- **Web Applications:** Exchange frontends, DApp interfaces
- **APIs:** REST, GraphQL, WebSocket endpoints
- **Mobile Applications:** iOS and Android wallet/exchange apps
- **Infrastructure:** Node software, consensus mechanisms

### Common Out-of-Scope Items

- Social engineering / phishing
- DDoS / DoS attacks
- Physical security
- Issues requiring unlikely user interaction
- Third-party service vulnerabilities
- Rate limiting issues (unless leading to significant impact)

## How to Get Started

1. Visit [https://hackenproof.com](https://hackenproof.com)
2. Create a researcher account
3. Complete profile verification
4. Browse active programs at [https://hackenproof.com/programs](https://hackenproof.com/programs)
5. Select a program and review its specific scope and rules
6. Begin testing and submit findings through the platform

## What To Look For

- Smart contract logic flaws and reentrancy
- Access control vulnerabilities in admin functions
- Cross-chain bridge message verification bypasses
- Exchange order book manipulation
- Wallet private key exposure
- API authentication and authorization bypasses
- Token minting/burning manipulation
- Flash loan and oracle manipulation attacks
- Frontend injection (XSS, CSRF) in DApps

## Rules & Requirements

- **Account Required:** HackenProof researcher registration
- **KYC:** Required for most programs with payouts above a threshold
- **Proof of Concept:** Required for all severity levels
- **Responsible Disclosure:** Mandatory - no public disclosure without authorization
- **Testing Guidelines:** No testing on production systems unless explicitly allowed
- **Report Quality:** Clear title, description, reproduction steps, impact assessment
- **One Bug Per Report:** Separate submissions for each vulnerability
- **Duplicate Policy:** First valid submission receives the reward

## Resources

- **HackenProof Platform:** [https://hackenproof.com](https://hackenproof.com)
- **Program Directory:** [https://hackenproof.com/programs](https://hackenproof.com/programs)
- **Hacken Security:** [https://hacken.io](https://hacken.io)
- **Hacken Blog:** Security research and announcements

## Tips

- HackenProof is the go-to platform for Web3/crypto bug bounties alongside Immunefi
- Newly launched programs have the highest probability of undiscovered bugs
- Bridge programs (like NEAR Intents) tend to have the highest critical payouts
- Build reputation on the platform leaderboard to get invited to private programs
- Focus on smart contract security - it is the highest-paying category
- Combine automated tooling (Slither, Mythril) with manual review for best results
- Check for common DeFi patterns: reentrancy, flash loans, oracle manipulation, access control

## Status: ACTIVE - Checked March 22, 2026
