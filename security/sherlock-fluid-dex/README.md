# Fluid DEX v2 - Sherlock Audit Contest ($150K)

## Overview

Fluid is a liquidity protocol that combines a lending protocol and a DEX. This Sherlock audit contest focuses on the **new version of Fluid DEX and the lending protocol**, with a prize pool of **$150,000 USDC** and total rewards of **$200,000**.

- **Platform:** Sherlock
- **Prize Pool:** $150,000 USDC
- **Total Rewards:** $200,000
- **Status:** Sherlock Judging (as of March 2026)
- **Type:** Public Audit Contest

## Payout Structure

Sherlock audit contests distribute rewards based on finding severity and uniqueness:

| Category | Reward Distribution |
|----------|-------------------|
| High Severity | Proportional share of the prize pool based on finding uniqueness |
| Medium Severity | Proportional share of a smaller pool allocation |
| Escalation Rewards | Additional rewards for successful escalations |
| Lead Judge | Separate compensation for judging |

### How Sherlock Rewards Work

- Rewards are split among all valid findings of each severity
- Unique findings (solo discoveries) receive a larger share
- Duplicate findings split the reward proportionally
- Higher severity findings receive exponentially more reward

## Scope

### In-Scope

- Fluid DEX v2 smart contracts
- Fluid lending protocol contracts
- Liquidity pool management logic
- DEX swap and routing mechanisms
- Lending/borrowing logic
- Oracle integrations

### Out of Scope

- Previously known issues from v1 audits
- Front-end or off-chain components
- Third-party contract vulnerabilities
- Economic/governance attacks requiring >51% token control
- Gas optimization issues

## How to Get Started

1. Visit [https://audits.sherlock.xyz](https://audits.sherlock.xyz)
2. Create a Sherlock account or log in
3. Find the Fluid DEX v2 contest page
4. Review the contest repository and documentation
5. Submit findings through the Sherlock platform before the deadline
6. Participate in escalations if your findings are disputed

## What To Look For

- **DEX vulnerabilities:** Price manipulation, sandwich attacks, flash loan exploits
- **Lending protocol bugs:** Liquidation logic errors, bad debt creation, oracle manipulation
- **Liquidity pool exploits:** LP token minting/burning manipulation, pool draining
- **Cross-feature interactions:** Bugs arising from DEX-lending integration
- **Access control issues:** Unauthorized parameter changes
- **Reentrancy attacks:** In swap, deposit, or withdrawal flows
- **Rounding errors:** In share/token calculations
- **Upgrade mechanism flaws:** If contracts are upgradeable

## Rules & Requirements

- **Registration:** Sherlock account required
- **Submission Format:** Follow Sherlock's standard issue template
- **Severity Classification:** Sherlock's severity definitions apply
- **Judging:** Lead judge + community escalation process
- **Duplicates:** Similar findings are grouped and rewards split
- **Invalid Findings:** No reward for informational or invalid submissions
- **Timeline:** Fixed contest duration - late submissions not accepted

## Resources

- **Sherlock Contests:** [https://audits.sherlock.xyz](https://audits.sherlock.xyz)
- **Sherlock Documentation:** [https://docs.sherlock.xyz](https://docs.sherlock.xyz)
- **Fluid Protocol:** [https://fluid.instadapp.io](https://fluid.instadapp.io)
- **Contest Repository:** Available on the Sherlock contest page

## Tips

- $150K prize pool attracts top auditors - focus on unique, non-obvious findings
- The DEX + lending combination creates complex interactions - look at the edges
- Fluid v2 implies changes from v1 - focus on what changed and new attack surfaces
- Liquidity protocols are prone to oracle manipulation and flash loan attacks
- Check the integration points between the DEX and lending modules carefully
- Read the previous v1 audit reports to understand known issues and fixed patterns
- Escalation process is key - engage with disputed findings to maximize rewards

## Status: JUDGING PHASE - Checked March 22, 2026
