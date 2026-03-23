# Flipcash Reserve Bug Bounty

## Overview

Flipcash Reserve is a financial/DeFi protocol with a bug bounty program hosted on HackenProof. The program launched on **March 16, 2026** to identify security vulnerabilities across its reserve management system and applications.

- **Platform:** HackenProof
- **Launch Date:** March 16, 2026
- **Program Type:** Bug Bounty

## Payout Structure

HackenProof programs follow a severity-based reward model:

| Severity | Estimated Payout Range |
|----------|----------------------|
| Critical | $5,000 - $50,000+ |
| High | $2,000 - $10,000 |
| Medium | $500 - $2,000 |
| Low | $100 - $500 |

*Note: Exact payouts are listed on the HackenProof program page. Visit the link below for current reward amounts.*

## Scope

### Likely In-Scope

- Reserve management smart contracts
- Web application and user-facing frontend
- API endpoints and backend services
- Wallet integration components

### Typically Out of Scope (HackenProof Standard)

- Social engineering and phishing
- DDoS/DoS attacks
- Physical security issues
- Third-party dependency vulnerabilities (unless directly exploitable)
- Self-XSS or issues requiring physical device access

## How to Get Started

1. Visit [https://hackenproof.com/programs/flipcash-reserve](https://hackenproof.com/programs/flipcash-reserve)
2. Create a HackenProof account or log in
3. Review the complete scope, rules, and reward structure
4. Begin testing within the defined scope
5. Submit findings through HackenProof

## What To Look For

- Reserve accounting errors or manipulation
- Unauthorized fund access or withdrawal
- Smart contract logic flaws in reserve management
- Authentication and authorization bypasses
- API rate limiting and injection vulnerabilities
- Cross-site scripting (XSS) and CSRF in web interfaces
- Business logic flaws in financial operations
- Integer overflow/underflow in calculations

## Rules & Requirements

- **KYC:** May be required for payouts (check program page)
- **Proof of Concept:** Required for all submissions
- **Responsible Disclosure:** Required - no public disclosure before resolution
- **Testing:** Follow HackenProof guidelines - no destructive testing on production
- **One vulnerability per report:** Separate reports for each finding
- **No automated scanning tools** on production systems

## Resources

- **HackenProof Program Page:** [https://hackenproof.com/programs/flipcash-reserve](https://hackenproof.com/programs/flipcash-reserve)
- **HackenProof Platform:** [https://hackenproof.com](https://hackenproof.com)

## Tips

- Brand new program (March 16, 2026) - high likelihood of undiscovered bugs
- Reserve mechanisms are high-value targets - focus on fund safety
- Look for discrepancies between reported reserves and actual balances
- Check edge cases in deposit/withdrawal flows
- Examine the interaction between the reserve system and external price feeds

## Status: ACTIVE - Checked March 22, 2026
