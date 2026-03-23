# Firedancer Bug Bounty -- Developer Opportunities

## Overview

Firedancer is a new independent validator client for Solana developed by Jump Crypto (now Jump Trading). It is written in C and designed for extreme performance, aiming to dramatically increase Solana's throughput and resilience through client diversity. The Firedancer bug bounty program incentivizes security researchers to find and report vulnerabilities before they can be exploited.

## Bug Bounty

**Maximum Payout: $1,000,000 (single critical vulnerability)**

| Severity | Reward |
|----------|--------|
| Critical | Up to $1,000,000 |
| High | Up to $500,000 |
| Medium | Case-by-case |
| Low | Case-by-case |

- **Platform**: [Immunefi](https://immunefi.com/bug-bounty/firedancer/information/)
- **Payment**: USDC
- **Response Time**: Investigated and responded to within 24 hours on weekdays
- **Scope**: Firedancer validator client, including networking, consensus, and runtime components

### Historical Context

The initial bounty program launched **July 10, 2024** and ran for 42 days targeting Firedancer v0.1 ("Frankendancer"). Ongoing bounty programs continue on Immunefi with payouts up to $500,000 for the current version.

## How to Get Started

1. Review the Firedancer codebase on GitHub
2. Set up a local Firedancer node for testing
3. Study the Immunefi vulnerability severity classification system (V2.2)
4. Identify potential vulnerabilities in networking, consensus, or runtime
5. Submit findings through the Immunefi platform

## Tech Stack / Language

- **Primary Language**: C (high-performance systems programming)
- **Target**: Solana validator client
- **Architecture**: Custom networking stack, consensus engine, runtime
- **Build System**: Make/CMake
- **Testing**: Fuzzing, differential testing against Agave (Rust) client

## Key Resources

- **Immunefi Bounty Page**: [immunefi.com/bug-bounty/firedancer](https://immunefi.com/bug-bounty/firedancer/information/)
- **Firedancer GitHub**: [github.com/firedancer-io/firedancer](https://github.com/firedancer-io/firedancer)
- **Solana Docs**: [docs.solana.com](https://docs.solana.com)
- **Jump Crypto**: [jumpcrypto.com](https://jumpcrypto.com)
- **The Block Coverage**: [theblock.co](https://www.theblock.co/post/303846/1-million-bug-bounty-program-for-firedancer-solana-client-to-begin-july-10)

## Status

As of March 22, 2026: **Active** (ongoing bounty program on Immunefi). Firedancer continues to be developed and deployed across Solana mainnet validators. The original $1M bounty competition has concluded, but ongoing bounty payouts of up to $500,000 remain available for critical findings.
