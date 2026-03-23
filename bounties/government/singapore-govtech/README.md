# Singapore GovTech Bug Bounty Programme

## Overview

The Singapore Government Technology Agency (GovTech) runs periodic **Government Bug Bounty Programmes (GBBP)** to test the security of critical government digital services. The program engages ethical hackers to find vulnerabilities in key government systems including Singpass, gov.sg websites, and other essential digital infrastructure.

- **Organization:** Government Technology Agency of Singapore (GovTech)
- **Country:** Singapore
- **Type:** Periodic bug bounty challenges + ongoing Vulnerability Disclosure Programme (VDP)
- **VDP:** [https://www.tech.gov.sg/report-vulnerability/](https://www.tech.gov.sg/report-vulnerability/)
- **Partners:** HackerOne, Bugcrowd (varies by edition)

## Payout Structure

Payouts vary by GBBP edition. Typical ranges:

| Severity | Typical Range (SGD/USD) |
|----------|------------------------|
| Critical | $5,000 - $20,000+ |
| High | $2,500 - $10,000 |
| Medium | $500 - $5,000 |
| Low | $150 - $500 |

### Vulnerability Disclosure Programme (VDP)

The ongoing VDP is **non-monetary** - researchers receive acknowledgment and recognition for responsible disclosure. Monetary rewards are limited to the periodic GBBP events.

## Scope

### GBBP Targets (Varies by Edition)

Previous GBBP editions have included:
- **Singpass:** National digital identity platform
- **MyInfo:** Government-verified personal data platform
- **gov.sg websites:** Government agency websites
- **LifeSG:** Citizens' services super-app
- **GoBusiness:** Business licensing portal
- **Parents Gateway:** School-parent communication platform
- **Open Government Products (OGP):** Various government digital services

### VDP Scope

The VDP covers all internet-accessible government systems at *.gov.sg domains.

### Out of Scope

- Social engineering of government employees
- Physical attacks on government facilities
- Denial of service attacks
- Systems not operated by the Singapore government
- Classified or restricted government networks
- Third-party services hosted on government domains

## How to Get Started

### For GBBP (Paid Challenges)

1. Watch for GBBP announcements from GovTech
2. Register through the designated platform (HackerOne/Bugcrowd)
3. Review the specific scope and rules for the edition
4. Complete any required registration or background verification
5. Test during the designated challenge window
6. Submit findings through the official platform

### For VDP (Ongoing)

1. Visit [https://www.tech.gov.sg/report-vulnerability/](https://www.tech.gov.sg/report-vulnerability/)
2. Review the VDP policy
3. Report vulnerabilities affecting *.gov.sg systems
4. Receive acknowledgment from GovTech CSIRT

## What To Look For

- **Authentication vulnerabilities:** Bypassing Singpass/MyInfo authentication
- **Data exposure:** Accessing citizens' personal data without authorization
- **Cross-site scripting (XSS):** On government portals and applications
- **Server-side vulnerabilities:** SSRF, SQL injection, RCE in government systems
- **Authorization flaws:** Accessing unauthorized government services or data
- **API security issues:** In government digital service APIs
- **Session management:** Session fixation, hijacking in citizen-facing apps
- **File upload vulnerabilities:** In government submission portals
- **Subdomain takeover:** Unclaimed *.gov.sg subdomains

## Rules & Requirements

- **Legal Compliance:** Follow Singapore's Computer Misuse Act - only test authorized systems
- **Registration:** Required for GBBP events
- **Identity Verification:** May be required depending on the edition
- **No Data Exfiltration:** Do not access, download, or store citizens' personal data
- **No Destructive Testing:** Do not modify or disrupt government services
- **Responsible Disclosure:** Report through official channels only
- **Confidentiality:** Do not publicly disclose findings without GovTech authorization
- **Testing Hours:** GBBP events may have specific testing windows

## Resources

- **GovTech VDP:** [https://www.tech.gov.sg/report-vulnerability/](https://www.tech.gov.sg/report-vulnerability/)
- **GovTech Website:** [https://www.tech.gov.sg](https://www.tech.gov.sg)
- **Singpass:** [https://www.singpass.gov.sg](https://www.singpass.gov.sg)
- **Singapore Government:** [https://www.gov.sg](https://www.gov.sg)
- **CSA Singapore:** [https://www.csa.gov.sg](https://www.csa.gov.sg)

## Tips

- Singapore's GBBP is one of the most established government bug bounty programs in Asia-Pacific
- Singpass is the highest-value target - it is the national digital identity system
- GBBP events are periodic (typically annual or biannual) - watch for announcements
- The VDP covers all *.gov.sg domains - massive scope for reconnaissance
- Government systems in Singapore are generally well-maintained but complex integrations create opportunities
- Previous GBBP editions have attracted hundreds of researchers from around the world
- Focus on authentication and authorization bugs - identity systems are the priority
- Understanding Singapore's digital government architecture (SGTS, GCC) helps target effectively

## Status: ACTIVE (VDP ongoing; GBBP periodic) - Checked March 22, 2026
