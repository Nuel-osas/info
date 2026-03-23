# Lido -- Developer Opportunities

## Overview

Lido Finance, the largest liquid staking protocol, offers one of the most significant bug bounty programs in DeFi with a **maximum payout of $2,000,000** per critical vulnerability. The program is hosted on Immunefi and includes special bonus reward pools for specific codebase reviews, such as the **Lido V3** and **Dual Governance** bug bounty competitions.

## Bug Bounty

**Maximum Payout: $2,000,000**

### Main Bug Bounty Program

- **Platform**: [Immunefi](https://immunefi.com/bug-bounty/lido/)
- **Max Reward**: $2,000,000 for critical vulnerabilities
- **Scope**: Lido staking protocol smart contracts, stETH, wstETH
- **Documentation**: [lido.fi/bug-bounty](https://lido.fi/bug-bounty)
- **Technical Docs**: [docs.lido.fi/security/bugbounty](https://docs.lido.fi/security/bugbounty/)

### Lido V3 Bug Bounty Competition (Bonus)

- **Bonus Pool**: $200,000 on top of existing bounty program
- **Focus**: Lido V3 codebase -- Staking Vaults (stVaults)
- **Max Total**: Up to $2,000,000 + $200,000 bonus
- **No KYC Required**
- **Distribution**: Top-down (higher severity submissions paid first)

### Lido Dual Governance Bug Bounty Competition

- **Bonus Pool**: $100,000 on top of existing bounty program
- **Focus**: Lido's Dual Governance codebase
- **Scope**: 3,262 NSLOC in Solidity
- **Period**: July 29 -- August 11, 2025

### Lido V3 Features in Scope

Lido V3 introduces **Staking Vaults (stVaults)** -- isolated vault contracts enabling specialized staking arrangements between stakers and node operators. Key components:
- stVaults for minting stETH from external ETH
- VaultHub contract for coordination and collateralization monitoring
- Admin fees for the DAO

## How to Get Started

1. Review the bounty scope at [immunefi.com/bug-bounty/lido](https://immunefi.com/bug-bounty/lido/)
2. Study the Lido V3 architecture and stVaults system
3. Set up a local testing environment with Lido contracts
4. Look for vulnerabilities in fund handling, governance, and vault logic
5. Submit findings through Immunefi

## Tech Stack / Language

- **Smart Contract Language**: Solidity
- **Protocol**: Liquid staking (stETH/wstETH)
- **Chains**: Ethereum (primary), with wstETH on L2s
- **Architecture**: Beacon Chain validators, staking pools, oracle system
- **Testing**: Hardhat, Foundry

## Key Resources

- **Bug Bounty Portal**: [lido.fi/bug-bounty](https://lido.fi/bug-bounty)
- **Immunefi Program**: [immunefi.com/bug-bounty/lido](https://immunefi.com/bug-bounty/lido/)
- **V3 Competition**: [immunefi.com/audit-competition/lido-v3-bug-bounty-competition](https://immunefi.com/audit-competition/lido-v3-bug-bounty-competition/information/)
- **Lido Docs**: [docs.lido.fi](https://docs.lido.fi/)
- **GitHub**: [github.com/lidofinance](https://github.com/lidofinance)
- **Discord**: Lido Discord

## Status

As of March 22, 2026: **Active**. The main $2M bug bounty program is live on Immunefi. The V3 bonus pool ($200K) and Dual Governance competition provide additional earning opportunities. Lido V3 with stVaults represents a major codebase expansion with significant bounty potential.
