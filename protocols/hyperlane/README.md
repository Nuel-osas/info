# Hyperlane -- Developer Opportunities

## Overview

Hyperlane is a modular interoperability platform empowering developers to build interchain applications -- apps that can communicate seamlessly between blockchains. The protocol offers a **$2.5M bug bounty** on Immunefi, one of the highest in the cross-chain infrastructure space.

## Bug Bounty

**Maximum Payout: $2,500,000**

| Severity | Reward |
|----------|--------|
| Critical | Up to $2,500,000 |
| High | Determined by impact |
| Medium | Determined by impact |
| Low | Determined by impact |

- **Platform**: [Immunefi](https://immunefi.com/bug-bounty/hyperlane/)
- **Payment**: USDC on Ethereum
- **Classification**: Immunefi Vulnerability Severity Classification System V2.2
- **KYC Required**: Yes (Passport, Driving License, or National ID)
- **Proof of Concept**: Required for all severities

### Scope

The bounty covers Hyperlane's core interchain messaging infrastructure:
- Mailbox contracts (message sending/receiving)
- Interchain Security Modules (ISMs)
- Validator and relayer infrastructure
- Token bridge contracts (Warp Routes)

## How to Get Started

1. Review the bounty scope at [immunefi.com/bug-bounty/hyperlane](https://immunefi.com/bug-bounty/hyperlane/)
2. Study Hyperlane's modular security architecture (ISMs)
3. Understand the Mailbox contract pattern for interchain messaging
4. Set up a local multi-chain testing environment
5. Focus on message verification, replay attacks, and ISM bypass vectors

## Tech Stack / Language

- **Smart Contract Language**: Solidity (EVM chains), Rust (non-EVM), Move (Sui/Aptos)
- **Architecture**: Modular -- Mailbox + Interchain Security Modules (ISMs)
- **SDK**: Hyperlane SDK (TypeScript), hyperlane-monorepo
- **Supported Chains**: 70+ chains (EVM and non-EVM)
- **Key Concepts**: Warp Routes (token bridging), ISMs (customizable security), Mailbox (messaging)
- **Deployment**: Permissionless -- anyone can deploy Hyperlane to a new chain

## Key Resources

- **Bug Bounty**: [immunefi.com/bug-bounty/hyperlane](https://immunefi.com/bug-bounty/hyperlane/)
- **Developer Docs**: [docs.hyperlane.xyz](https://docs.hyperlane.xyz/)
- **GitHub**: [github.com/hyperlane-xyz](https://github.com/hyperlane-xyz)
- **Discord**: Hyperlane Discord
- **Website**: [hyperlane.xyz](https://www.hyperlane.xyz/)

## Status

As of March 22, 2026: **Active**. The $2.5M bug bounty is live on Immunefi. Hyperlane supports 70+ chains with permissionless deployment, making it one of the most accessible interchain platforms. KYC is required for bounty payouts. Proof of concept is mandatory for all severity levels.
