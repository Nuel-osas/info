# Ern DeFi Bug Bounty

## Overview

Ern is a non-custodial DeFi protocol on Ethereum that allocates stablecoin deposits into decentralized money markets and programmatically converts the generated yield into Bitcoin. The bug bounty program launched on **March 3, 2026** and is hosted on Immunefi.

- **Platform:** Immunefi
- **Maximum Bounty:** $50,000
- **Rewards Currency:** USDC on Ethereum
- **Launch Date:** March 3, 2026
- **Last Updated:** March 9, 2026

## Payout Structure

### Smart Contracts

| Severity | Payout |
|----------|--------|
| Critical | $11,000 - $50,000 (10% of funds directly affected, capped at max) |
| High | $3,000 - $10,000 |
| Medium | $2,000 (flat) |
| Low | $1,000 (flat) |

### Special Rules

- Minimum enforced on critical to discourage report withholding
- Temporary freezing rewards double per additional 24 hours frozen (high severity)

## Scope

### In-Scope Assets

1. **ernUSDT** - Smart contract for USDT deposits
2. **ernUSDC** - Smart contract for USDC deposits
3. **rewardDistributor** - Smart contract managing yield-to-BTC conversion
4. **Primacy of Impact** - Vulnerabilities across the protocol

### Out of Scope

- Bugs in third-party money markets where funds are deposited
- Oracle manipulation vulnerabilities
- Previously audited and disclosed issues
- Front-end/UI vulnerabilities (smart contracts only)

## How to Get Started

1. Visit [https://immunefi.com/bug-bounty/ern/](https://immunefi.com/bug-bounty/ern/)
2. Create an Immunefi account or log in
3. Review the ernUSDT, ernUSDC, and rewardDistributor contracts
4. Set up a local Ethereum fork for testing
5. Submit findings through Immunefi with a working PoC

## What To Look For

- Stablecoin deposit/withdrawal logic errors in ernUSDT and ernUSDC
- Yield calculation manipulation or theft
- Reward distribution bypass or manipulation in rewardDistributor
- Unauthorized fund drainage from vaults
- Reentrancy attacks during deposit/withdrawal flows
- Flash loan exploits affecting yield calculations
- BTC conversion logic manipulation
- Access control issues in admin functions

## Rules & Requirements

- **KYC Required:** Yes - for payout processing
- **Proof of Concept:** Mandatory for all severity levels
- **Responsible Disclosure:** Category 2 (Notice Required)
- **Testing:** Local forks only - no mainnet or testnet testing
- **Prohibited:** Testing on live networks, oracle manipulation testing, phishing, DDoS, public disclosure without embargo approval
- **Arbitration:** Enabled through Immunefi

## Resources

- **Immunefi Program Page:** [https://immunefi.com/bug-bounty/ern/](https://immunefi.com/bug-bounty/ern/)
- **Protocol:** Deployed on Ethereum mainnet
- **Focus Areas:** Stablecoin vaults, money market integrations, yield-to-BTC conversion

## Tips

- The yield-to-BTC conversion mechanism is a novel design - look for edge cases in the swap logic
- Focus on the interaction between the ern vaults and external money markets (Aave, Compound, etc.)
- Rounding errors in yield calculations can compound into significant losses
- The rewardDistributor contract is a high-value target since it handles the yield conversion
- New program (March 2026) means less researcher saturation - higher chance of finding bugs

## Status: ACTIVE - Checked March 22, 2026
