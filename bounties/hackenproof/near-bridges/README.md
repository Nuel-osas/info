# NEAR Intents Bridges Bug Bounty

## Overview

NEAR Intents Bridges is a cross-chain bridging infrastructure built on NEAR Protocol, enabling intent-based bridging between NEAR and other blockchain networks. The bug bounty program is hosted on HackenProof and launched in **March 2026**.

- **Platform:** HackenProof
- **Launch Date:** March 3, 2026
- **Program Type:** Bug Bounty
- **Focus:** Cross-chain bridge security

## Payout Structure

HackenProof programs follow a severity-based reward model:

| Severity | Estimated Payout Range |
|----------|----------------------|
| Critical | $10,000 - $100,000+ |
| High | $2,000 - $15,000 |
| Medium | $500 - $3,000 |
| Low | $100 - $500 |

*Note: Bridge programs often have higher critical payouts due to the high TVL at risk. Check the HackenProof program page for exact amounts.*

## Scope

### Likely In-Scope

- Bridge smart contracts on NEAR and connected chains
- Intent resolver and matching engine
- Cross-chain message verification
- Relayer infrastructure
- Bridge frontend and API
- Token locking/minting mechanisms

### Typically Out of Scope

- Vulnerabilities in NEAR Protocol itself (separate bounty)
- Third-party chain consensus issues
- Social engineering attacks
- DDoS/DoS attacks
- Issues requiring compromised validator keys

## How to Get Started

1. Visit [https://hackenproof.com/programs/near-intents-bridges](https://hackenproof.com/programs/near-intents-bridges)
2. Create a HackenProof account or log in
3. Review the complete scope, contract addresses, and rules
4. Familiarize yourself with NEAR Protocol and intent-based architectures
5. Submit findings through HackenProof

## What To Look For

- **Bridge exploits:** Unauthorized minting or unlocking of tokens
- **Intent manipulation:** Spoofing, replaying, or reordering intents
- **Cross-chain message forgery:** Fake proofs or invalid state transitions
- **Relayer vulnerabilities:** Censorship, front-running, or manipulation
- **Token accounting errors:** Mismatches between locked and minted tokens
- **Reentrancy in bridge contracts**
- **Access control issues** in admin/upgrade functions
- **Signature verification bypasses**

## Rules & Requirements

- **KYC:** Likely required for payouts above a threshold
- **Proof of Concept:** Required - demonstrate the full exploit path
- **Responsible Disclosure:** Required - no public disclosure
- **Testing:** Use testnets or local environments only
- **No automated scanning** on production bridge infrastructure
- **One vulnerability per report**

## Resources

- **HackenProof Program Page:** [https://hackenproof.com/programs/near-intents-bridges](https://hackenproof.com/programs/near-intents-bridges)
- **NEAR Protocol Documentation:** [https://docs.near.org](https://docs.near.org)
- **NEAR GitHub:** [https://github.com/near](https://github.com/near)

## Tips

- Bridges are historically the most exploited DeFi infrastructure - this is a high-value target
- Focus on the cross-chain message verification logic
- Intent-based architectures are relatively new - look for design-level flaws
- Check for issues in the transition between intent submission and execution
- Examine the relayer incentive structure for griefing or manipulation vectors
- Historical bridge exploits (Ronin, Wormhole, Nomad) can provide inspiration for attack vectors

## Status: ACTIVE - Checked March 22, 2026
