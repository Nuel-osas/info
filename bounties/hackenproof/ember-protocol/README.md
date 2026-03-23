# Ember Protocol Bug Bounty

## Overview

Ember Protocol is a DeFi protocol with a bug bounty program hosted on HackenProof. The program was launched in **March 12, 2026** to identify security vulnerabilities in the protocol's smart contracts and web applications.

- **Platform:** HackenProof
- **Launch Date:** March 12, 2026
- **Program Type:** Bug Bounty

## Payout Structure

HackenProof programs typically follow a severity-based reward structure:

| Severity | Estimated Payout Range |
|----------|----------------------|
| Critical | $5,000 - $50,000+ |
| High | $2,000 - $10,000 |
| Medium | $500 - $2,000 |
| Low | $100 - $500 |

*Note: Exact payouts are listed on the HackenProof program page. Visit the link below for current reward amounts.*

## Scope

### Likely In-Scope

- Smart contracts deployed on-chain
- Protocol web application and frontend
- API endpoints
- Backend infrastructure

### Typically Out of Scope (HackenProof Standard)

- Social engineering attacks
- DDoS/DoS attacks
- Physical security issues
- Issues in third-party libraries (unless directly exploitable)
- Vulnerabilities requiring unlikely user interaction

## How to Get Started

1. Visit [https://hackenproof.com/programs/ember-protocol](https://hackenproof.com/programs/ember-protocol)
2. Create a HackenProof account or log in
3. Review the complete scope and rules on the program page
4. Begin testing within the defined scope
5. Submit findings through the HackenProof platform

## What To Look For

- Smart contract logic flaws
- Access control vulnerabilities
- Reentrancy attacks
- Flash loan exploits
- Fund drainage or freezing vulnerabilities
- Frontend injection attacks (XSS, CSRF)
- API authentication/authorization bypasses
- Oracle manipulation vectors

## Rules & Requirements

- **KYC:** May be required for payouts (check program page)
- **Proof of Concept:** Required for all submissions
- **Responsible Disclosure:** Required - do not publicly disclose before resolution
- **Testing:** Follow HackenProof testing guidelines
- **One vulnerability per report:** Submit separate reports for each finding
- **No automated scanning:** Manual testing preferred

## Resources

- **HackenProof Program Page:** [https://hackenproof.com/programs/ember-protocol](https://hackenproof.com/programs/ember-protocol)
- **HackenProof Platform:** [https://hackenproof.com](https://hackenproof.com)

## Tips

- New programs (March 2026) tend to have more undiscovered vulnerabilities
- Focus on core protocol logic and fund handling mechanisms
- Check for access control gaps in admin/governance functions
- Review the protocol's interaction with external DeFi protocols
- Look for edge cases in token transfer and approval mechanisms

## Status: ACTIVE - Checked March 22, 2026
