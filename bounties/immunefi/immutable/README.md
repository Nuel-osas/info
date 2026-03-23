# Immutable Bug Bounty

## Overview

Immutable is a leading Web3 gaming platform built on Immutable zkEVM, providing infrastructure for NFT minting, trading, and blockchain gaming. The bug bounty program is hosted on Immunefi and offers up to **$1,000,000** for critical smart contract vulnerabilities.

- **Platform:** Immunefi
- **Maximum Bounty:** $1,000,000
- **Last Updated:** January 29, 2026
- **Active Since:** June 10, 2025

## Payout Structure

### Smart Contracts

| Severity | Payout |
|----------|--------|
| Critical | $50,000 - $1,000,000 (10% of funds directly affected, min $50K) |
| High | $5,000 - $20,000 |
| Medium | $1,000 (flat) |

### Special Rules

- For **temporary freezing** of funds: rewards double from the full frozen value for every additional 24 hours frozen, capped at the maximum high severity reward
- For **repeatable attacks** on upgradeable contracts: only the initial exploitation counts
- For **non-upgradeable contracts**: cumulative impact consideration is allowed
- Calculation date is based on submission time

## Scope

### In-Scope Assets (10 Total)

- Eight smart contract addresses across **Ethereum mainnet** and **Immutable zkEVM**
- One Primacy of Impact placeholder covering any critical/high severity vulnerabilities
- Core bridge, staking, and token contracts

### Out of Scope

- Previously disclosed vulnerabilities
- Impacts from oracle manipulation
- Third-party contract interactions
- Theoretical vulnerabilities without working PoC

## How to Get Started

1. Visit [https://immunefi.com/bug-bounty/immutable/](https://immunefi.com/bug-bounty/immutable/)
2. Create an Immunefi account or log in
3. Review all 10 in-scope assets and their addresses
4. Set up local forks of Ethereum and Immutable zkEVM
5. Submit findings through Immunefi with a complete PoC

## What To Look For

- Bridge vulnerabilities between Ethereum and Immutable zkEVM
- Token minting/burning logic errors
- Staking contract manipulation
- Fund drainage or permanent freezing of locked assets
- Privilege escalation in contract admin functions
- Reentrancy and flash loan attack vectors
- Gaming asset (NFT) theft or unauthorized transfers

## Rules & Requirements

- **KYC Required:** Yes - external service for identity verification with government ID
- **Proof of Concept:** Required for all severity levels
- **Responsible Disclosure:** Category 3 (Approval required before publication)
- **Primacy of Impact:** Applied to critical and high smart contract vulnerabilities
- **Testing:** Local forks only - no mainnet or public testnet testing
- **Prohibited:** Social engineering, phishing, DoS attacks against project assets

## Resources

- **Immunefi Program Page:** [https://immunefi.com/bug-bounty/immutable/](https://immunefi.com/bug-bounty/immutable/)
- **Immutable Documentation:** [https://docs.immutable.com](https://docs.immutable.com)
- **Immutable zkEVM:** [https://www.immutable.com](https://www.immutable.com)
- **GitHub:** [https://github.com/immutable](https://github.com/immutable)

## Tips

- The $50K minimum for critical bugs means even smaller-impact critical findings pay well
- Focus on the bridge between Ethereum and Immutable zkEVM - bridges are historically vulnerable
- The Primacy of Impact policy means you can report bugs on untracked assets if the impact qualifies
- Temporary fund freezing bugs can compound in reward value (doubling per 24h), making high-severity reports potentially very lucrative
- Check staking mechanics for rounding errors and edge cases

## Status: ACTIVE - Checked March 22, 2026
