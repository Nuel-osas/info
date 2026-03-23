# CodeHawks / Cyfrin - Platform Overview

## Overview

CodeHawks is a competitive security auditing platform by **Cyfrin** where security researchers discover vulnerabilities in smart contracts and earn rewards. The platform hosts public and private audit contests, educational "First Flights" for beginners, and high-value engagements with top-tier blockchain projects.

- **Website:** [https://codehawks.cyfrin.io](https://codehawks.cyfrin.io)
- **Parent Company:** Cyfrin (founded by Patrick Collins)
- **Focus:** Smart contract security audits and education
- **Contest Types:** Public, Private (KYC/invite-only), First Flights

## Payout Structure

| Category | Reward Distribution |
|----------|-------------------|
| High Severity | Major share of prize pool, weighted by uniqueness |
| Medium Severity | Moderate share of prize pool |
| Low Severity | Small share |
| Eagle-Eye Findings | Minor findings with small rewards |
| Community Judging | Additional rewards for judging participation |

### Notable Recent Contest Prize Pools

| Contest | Prize Pool |
|---------|-----------|
| ZKsync Era | $500,000 USDC (Private) |
| Beanstalk: The Finale | $250,000 USDC |
| Chainlink CCIP v1.5 | $200,000 USDC (Private) |
| Starknet Staking Part 2 | $80,000 USDC (Private) |

Rewards are paid in USDC or alternative tokens (OP, etc.) depending on the contest.

## Scope

### What CodeHawks Covers

- Smart contracts in Solidity, Rust, Cairo, and other languages
- DeFi protocols, bridges, L1/L2 infrastructure
- Chainlink ecosystem (frequent partner)
- Governance and DAO systems
- ZK and privacy protocols

### Contest Scope Structure

Each contest defines:
- Specific contract files and functions in scope
- Known issues to exclude
- Deployment chain and environment
- External dependencies and integrations

## How to Get Started

1. Visit [https://codehawks.cyfrin.io](https://codehawks.cyfrin.io)
2. Create an account and complete your profile
3. Browse contests at [https://codehawks.cyfrin.io/contests](https://codehawks.cyfrin.io/contests)
4. Start with **First Flights** if you are new to competitive auditing
5. Review contest documentation and codebase
6. Submit findings before the deadline
7. Participate in community judging (when enabled)

## What To Look For

- Smart contract logic errors in core protocol functions
- Access control and authorization bypasses
- Reentrancy attacks (classic and cross-function)
- Oracle manipulation and price feed exploits
- Flash loan attack vectors
- Integer overflow/underflow and precision loss
- Upgrade mechanism vulnerabilities
- Cross-chain message handling issues (especially for Chainlink CCIP)
- State manipulation through unexpected execution paths

## Rules & Requirements

- **Registration:** CodeHawks account required
- **KYC:** Required for private contests
- **Submission Format:** Standard CodeHawks issue template
- **Severity Classification:** CodeHawks severity definitions
- **Judging:** Professional judges + community judging system
- **Appeals Process:** Available for disputed findings
- **XP System:** Experience points track researcher progression
- **Deadline:** Hard deadline for all contests

## Resources

- **CodeHawks Platform:** [https://codehawks.cyfrin.io](https://codehawks.cyfrin.io)
- **Cyfrin:** [https://cyfrin.io](https://cyfrin.io)
- **Cyfrin Updraft:** Free smart contract security education platform
- **Patrick Collins YouTube:** Educational content on smart contract auditing
- **Discord:** Community support and discussion

## Tips

- First Flights are excellent for building experience before tackling large contests
- CodeHawks has strong ties to Chainlink - expect frequent Chainlink ecosystem contests
- The community judging feature lets you earn rewards by evaluating other researchers' findings
- Private contests require KYC but have less competition and higher per-researcher payouts
- Study Cyfrin Updraft courses to learn the auditing methodology the judges expect
- XP boosts can increase your rewards - complete all platform activities
- Build your leaderboard ranking to unlock private contest invitations

## Status: ACTIVE - Checked March 22, 2026
