# Variational Bug Bounty

## Overview

Variational Omni is a peer-to-peer trading, clearing, and settlement platform for perpetuals and derivatives on Arbitrum. The protocol enables day traders to access perps across a massive universe of underlyings. The bug bounty program launched on **March 16, 2026** and is hosted on Immunefi.

- **Platform:** Immunefi
- **Maximum Bounty:** $100,000
- **Rewards Currency:** USDC on Arbitrum

## Payout Structure

### Smart Contracts

| Severity | Payout |
|----------|--------|
| Critical | $10,000 - $100,000 (10% of funds affected, capped at max) |
| High | $3,500 - $25,000 (based on funds at risk) |
| Medium | $3,500 (flat) |

### Websites & Applications

| Severity | Payout |
|----------|--------|
| Critical | $10,000 - $50,000 (higher for direct fund theft/key leakage) |
| High | $10,000 (flat) |
| Medium | $2,000 (flat) |
| Low | $1,000 (flat) |

## Scope

### In-Scope Assets (6 Total)

1. **Core OLP Vault** - Smart contract
2. **Variational Protocol Treasury** - Smart contract
3. **Settlement Pool Factory Contract** - Smart contract
4. **Omni App** - Websites/Applications
5. Primacy of Impact placeholders for critical direct theft impacts

### Out of Scope

- Previous audit findings
- Third-party contract interactions
- Oracle manipulation vulnerabilities
- Impacts requiring attacks the reporter has already exploited on mainnet

## How to Get Started

1. Visit [https://immunefi.com/bug-bounty/variational/](https://immunefi.com/bug-bounty/variational/)
2. Create an Immunefi account or log in
3. Review the full program scope and rules
4. Set up a local fork of Arbitrum for testing
5. Submit findings through the Immunefi dashboard

## What To Look For

- Direct theft of user funds from the OLP Vault
- Permanent freezing of funds in settlement pools
- Protocol insolvency vulnerabilities
- Smart contract logic errors in derivatives settlement
- Unauthorized access to the treasury
- Web application vulnerabilities leading to fund theft or key leakage
- XSS, CSRF, or injection attacks on the Omni App

## Rules & Requirements

- **KYC Required:** Yes - full name, DOB, address proof, government ID, and selfie with ID
- **Proof of Concept:** Required for all severity levels
- **Responsible Publication:** Category 3 (Approval Required)
- **Testing:** Local forks only - no testing on mainnet or public testnets
- **Prohibited:** Phishing, social engineering, DDoS attacks, oracle manipulation testing
- **Primacy of Impact:** Applies only to direct fund theft impacts
- **Eligibility Restrictions:** Cannot be OFAC-listed, official contributors, employees, or prior auditors

## Resources

- **Immunefi Program Page:** [https://immunefi.com/bug-bounty/variational/](https://immunefi.com/bug-bounty/variational/)
- **Protocol:** Deployed on Arbitrum
- **Documentation:** Available through the Variational protocol docs

## Tips

- Focus on the settlement logic between counterparties - P2P derivatives are complex
- Look for edge cases in the OLP Vault withdrawal/deposit mechanisms
- Test fund flow between Settlement Pool Factory and the Treasury
- Web application bugs that lead to private key exposure pay up to $50K
- Use Primacy of Impact to report critical findings even on untracked assets

## Status: ACTIVE - Checked March 22, 2026
