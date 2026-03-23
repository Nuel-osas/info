# Code4rena - Platform Overview & Active Contests

## Overview

Code4rena (C4) is a competitive smart contract auditing platform where security researchers ("Wardens") compete to find vulnerabilities in blockchain code. The platform has completed **505 audits**, identified **1,607 unique high-severity vulnerabilities**, and has **16,600+ registered Wardens**.

- **Website:** [https://code4rena.com](https://code4rena.com)
- **Total Audits:** 505 completed
- **High-Severity Findings:** 1,607 unique
- **Total Findings:** 26,898 unique
- **Registered Wardens:** 16,600+

## Payout Structure

### Competitive Audits

| Category | Reward Allocation |
|----------|------------------|
| High Severity | Largest share of pool, weighted by uniqueness |
| Medium Severity | Moderate share of pool |
| QA Reports | Fixed allocation for quality assurance |
| Gas Optimizations | Small allocation |
| Bot Race | Separate automated finding pool |

### Zenith Audits

Zenith assembles auditors with proven track records for curated, higher-assurance engagements. Compensation is typically higher and more structured.

## Active Contests (March 2026)

| Contest | Prize Pool | Duration | Blockchain |
|---------|-----------|----------|-----------|
| Chainlink Payment Abstraction V2 | $65,000 USDC | Mar 18-27, 2026 | EVM (Solidity) |
| Swafe Mitigation Review | $12,000 USDC | Mar 20-24, 2026 | EVM |

## Scope

### What Code4rena Covers

- Smart contracts across multiple ecosystems: Ethereum, Solana, Cosmos, StarkNet, and more
- DeFi protocols, governance systems, bridges, NFT infrastructure
- Solidity, Rust, Cairo, and other blockchain languages

### Typical Contest Scope

- Designated smart contracts and their dependencies
- New code or upgrade diffs
- Specific integration points called out by the protocol

### Standard Exclusions

- Known issues from previous audits
- Centralization risks acknowledged by the protocol
- Front-end and off-chain components
- Gas optimizations (unless explicitly included)

## How to Get Started

1. Visit [https://code4rena.com](https://code4rena.com)
2. Register as a Warden
3. Browse active and upcoming audits
4. Review the contest scope, documentation, and codebase
5. Submit findings before the contest deadline
6. Monitor judging results and participate in discussions

## What To Look For

- Smart contract logic errors in financial calculations
- Access control and privilege escalation
- Reentrancy and cross-function reentrancy
- Flash loan and oracle manipulation attacks
- Integer overflow/underflow and precision loss
- Unchecked external calls and return values
- Front-running and MEV exploitation
- Upgrade mechanism vulnerabilities
- Cross-chain message handling errors

## Rules & Requirements

- **Registration:** Code4rena Warden account required
- **Submission Format:** Standard C4 issue template (severity, title, description, PoC, impact)
- **Severity Classification:** C4-specific severity criteria
- **Judging:** C4 judges and sponsors review all findings
- **Duplicates:** Grouped and split per C4 sharing formula
- **Bot Race:** Automated tools can submit during a separate window
- **Deadline:** Hard deadline - no late submissions accepted
- **48-Hour Startup:** Platform can launch audits within 48 hours

## Resources

- **Code4rena Platform:** [https://code4rena.com](https://code4rena.com)
- **Findings Repository:** Public disclosure of past audit findings
- **Documentation:** Available on the Code4rena website
- **Leaderboard:** Warden rankings based on performance
- **Discord:** Community discussion and support

## Tips

- Code4rena is one of the most established competitive audit platforms in Web3
- The bot race feature means automated low-hanging fruit is often found quickly - focus on complex logic bugs
- Study the findings repository to understand accepted severity levels and report quality
- Chainlink Payment Abstraction V2 ($65K) is active right now - high-profile target
- Build your Warden ranking to earn higher shares and get invited to private contests
- QA reports and gas optimizations provide consistent smaller earnings
- Zenith audits offer a more traditional audit experience with better compensation

## Status: ACTIVE - Checked March 22, 2026
