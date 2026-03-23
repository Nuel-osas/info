# Chainlink Payment Abstraction V2 - Code4rena Audit ($65K)

## Overview

Chainlink Payment Abstraction is infrastructure enabling users to **pay for Chainlink services in their preferred form of payment**, which is then programmatically converted to LINK. This Code4rena competitive audit covers the V2 upgrade with a prize pool of **$65,000 in USDC**.

- **Platform:** Code4rena
- **Prize Pool:** $65,000 USDC
- **Duration:** March 18 - March 27, 2026
- **Blockchain:** EVM (Solidity)
- **Type:** Competitive Audit

## Payout Structure

Code4rena distributes rewards based on finding severity and uniqueness:

| Severity | Reward Allocation |
|----------|------------------|
| High | Major share of the prize pool, split among valid findings |
| Medium | Smaller share, split among valid findings |
| QA Report | Fixed allocation for quality assurance reports |
| Gas Optimization | Small allocation for gas savings findings |

### How Code4rena Rewards Work

- Solo high-severity findings receive the largest individual payouts
- Duplicate findings split rewards based on Code4rena's sharing formula
- Selected findings are included in the final audit report
- Wardens are ranked on the leaderboard based on performance

## Scope

### In-Scope

- Payment Abstraction V2 smart contracts
- Token swap/conversion logic (user token to LINK)
- Fee calculation and distribution mechanisms
- Service payment routing infrastructure
- Upgrade mechanisms from V1 to V2

### Out of Scope

- Chainlink oracle contracts (separate scope)
- Previously known issues from V1
- Front-end applications
- Off-chain Chainlink node infrastructure
- Economic attacks requiring extreme market conditions

## How to Get Started

1. Visit [https://code4rena.com](https://code4rena.com)
2. Register as a Warden (security researcher)
3. Find the Chainlink Payment Abstraction V2 contest
4. Clone the contest repository and review the codebase
5. Submit findings before March 27, 2026
6. Follow up during the judging period

## What To Look For

- **Token swap manipulation:** Exploiting the conversion from user tokens to LINK
- **Fee calculation errors:** Overcharging, undercharging, or fee theft
- **Access control bypasses:** Unauthorized administrative actions
- **Reentrancy in payment flows:** During token swaps or fee distribution
- **Oracle manipulation:** Affecting conversion rates
- **Upgrade vulnerabilities:** V1 to V2 migration exploits
- **Flash loan attacks:** Manipulating swap rates during payment
- **Precision/rounding errors:** In token conversion calculations

## Rules & Requirements

- **Registration:** Code4rena Warden account required
- **Submission Format:** Standard Code4rena issue template
- **Severity Classification:** Code4rena severity definitions
- **Deadline:** March 27, 2026 (hard deadline)
- **Judging:** Code4rena judges review all submissions
- **Duplicates:** Grouped and rewards split per Code4rena formula
- **Bot Races:** Automated findings may be submitted separately

## Resources

- **Code4rena Platform:** [https://code4rena.com](https://code4rena.com)
- **Chainlink Documentation:** [https://docs.chain.link](https://docs.chain.link)
- **Chainlink GitHub:** [https://github.com/smartcontractkit](https://github.com/smartcontractkit)
- **Contest Repository:** Available on the Code4rena contest page

## Tips

- Chainlink is a high-profile target - finding valid bugs here boosts your reputation significantly
- Focus on the payment conversion logic - token swaps are a common source of vulnerabilities
- Study the V1 implementation to understand what changed in V2
- Look for edge cases with unusual ERC-20 tokens (fee-on-transfer, rebasing, etc.)
- The 9-day contest window is relatively short - start early and prioritize high-severity findings
- Check for compatibility issues with different EVM chains if the system is multi-chain
- Precision loss in LINK conversion rates can compound into significant value extraction

## Status: ACTIVE (March 18-27, 2026) - Checked March 22, 2026
