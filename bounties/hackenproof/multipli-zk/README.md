# Multipli ZK Yield Bug Bounty

## Overview

Multipli is a DeFi protocol leveraging zero-knowledge (ZK) proofs for yield generation and optimization strategies. The bug bounty program is hosted on HackenProof and launched in **March 2026**.

- **Platform:** HackenProof
- **Launch Date:** March 3, 2026
- **Program Type:** Bug Bounty
- **Focus:** ZK-based yield protocol security

## Payout Structure

HackenProof programs follow a severity-based reward model:

| Severity | Estimated Payout Range |
|----------|----------------------|
| Critical | $5,000 - $50,000+ |
| High | $2,000 - $10,000 |
| Medium | $500 - $2,000 |
| Low | $100 - $500 |

*Note: Exact payouts are listed on the HackenProof program page. Visit the link below for current amounts.*

## Scope

### Likely In-Scope

- ZK proof generation and verification circuits
- Yield vault smart contracts
- Strategy execution contracts
- Protocol governance contracts
- Web application and frontend
- API endpoints

### Typically Out of Scope

- Theoretical ZK cryptographic attacks without practical PoC
- Social engineering attacks
- DDoS/DoS attacks
- Third-party library vulnerabilities (unless directly exploitable)
- Known issues from prior audits

## How to Get Started

1. Visit [https://hackenproof.com/programs/multipli](https://hackenproof.com/programs/multipli)
2. Create a HackenProof account or log in
3. Review the complete scope, contract addresses, and ZK circuit specifications
4. Familiarize yourself with ZK proof systems used by Multipli
5. Submit findings through HackenProof

## What To Look For

- **ZK proof soundness issues:** Invalid proofs that pass verification
- **Yield calculation manipulation:** Inflating or stealing yield
- **Vault share accounting errors:** Deposit/withdrawal discrepancies
- **Strategy execution flaws:** Unauthorized strategy changes or drain
- **Access control bypasses** in governance or admin functions
- **Front-running vulnerabilities** in yield strategies
- **Flash loan exploits** affecting share prices or yield calculations
- **Reentrancy attacks** in deposit/withdrawal flows

## Rules & Requirements

- **KYC:** May be required for payouts (check program page)
- **Proof of Concept:** Required for all submissions
- **Responsible Disclosure:** Required - no public disclosure before fix
- **Testing:** Use local environments or testnets only
- **No automated scanning** on production infrastructure
- **One vulnerability per report**

## Resources

- **HackenProof Program Page:** [https://hackenproof.com/programs/multipli](https://hackenproof.com/programs/multipli)
- **HackenProof Platform:** [https://hackenproof.com](https://hackenproof.com)

## Tips

- ZK-based protocols have unique attack surfaces compared to traditional DeFi
- Focus on the proof verification logic - a soundness bug is always critical
- Look for discrepancies between on-chain and off-chain computations
- Yield strategy interactions with external protocols introduce composability risks
- New program (March 2026) with a novel tech stack - higher probability of undiscovered bugs
- Review how the protocol handles edge cases in ZK proof generation failures

## Status: ACTIVE - Checked March 22, 2026
