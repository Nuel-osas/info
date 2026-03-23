# Hack the Pentagon

## Overview

"Hack the Pentagon" is the U.S. Department of Defense (DoD) vulnerability disclosure and bug bounty initiative, originally launched in 2016 as the first bug bounty program by the federal government. The program operates through the DoD Vulnerability Disclosure Program (VDP) on HackerOne, with periodic paid bounty challenges for specific DoD assets.

- **Organization:** U.S. Department of Defense
- **Platform:** HackerOne (VDP), with periodic challenge events via HackerOne/Synack/Bugcrowd
- **Type:** Vulnerability Disclosure Program (ongoing) + periodic paid challenges
- **Website:** [https://hackerone.com/deptofdefense](https://hackerone.com/deptofdefense)
- **Launched:** 2016

## Payout Structure

### DoD Vulnerability Disclosure Program (VDP)

The ongoing VDP is a **disclosure-only program** - there are no monetary rewards for the continuous VDP. Researchers receive recognition and hall-of-fame acknowledgment.

### Periodic Paid Challenges

When the DoD runs paid challenge events (e.g., Hack the Pentagon 3.0, Hack the Army, Hack the Air Force), payouts vary:

| Severity | Typical Range |
|----------|--------------|
| Critical | $5,000 - $25,000+ |
| High | $2,500 - $10,000 |
| Medium | $1,000 - $5,000 |
| Low | $500 - $1,000 |

*Payouts vary by challenge. Check current challenge announcements for specific reward pools.*

## Scope

### DoD VDP (Ongoing)

- All publicly accessible DoD websites and applications
- DoD-owned IP addresses
- Any DoD information system accessible from the internet

### Paid Challenges (Varies)

Each paid challenge targets specific assets, such as:
- Specific DoD web applications
- Military branch-specific systems (Army, Air Force, Navy, Marines)
- Pentagon IT infrastructure
- Defense contractor systems (when designated)

### Out of Scope

- Classified systems and networks (SIPRNet, JWICS)
- Social engineering of DoD personnel
- Physical access attacks on DoD facilities
- Denial of service attacks against DoD systems
- Systems not owned or operated by the DoD
- Findings requiring access to internal networks

## How to Get Started

1. Visit [https://hackerone.com/deptofdefense](https://hackerone.com/deptofdefense) for the VDP
2. Create a HackerOne account
3. Review the DoD VDP policy carefully
4. **Read the rules of engagement thoroughly** - unauthorized testing of DoD systems is a federal offense
5. Test only within the defined scope
6. Submit findings through HackerOne
7. Watch for announcements of paid challenge events

## What To Look For

- **Web application vulnerabilities:** XSS, SQL injection, CSRF in DoD websites
- **Authentication bypasses:** Accessing restricted DoD web portals
- **Information disclosure:** Exposed sensitive configuration files, credentials, or PII
- **Server misconfigurations:** Outdated software, open admin panels
- **Subdomain takeover:** Unclaimed DoD subdomains
- **IDOR vulnerabilities:** Accessing unauthorized records in DoD applications
- **File upload vulnerabilities:** Unrestricted file upload leading to RCE
- **API security issues:** In DoD-operated APIs

## Rules & Requirements

- **CRITICAL: Legal Compliance** - Only test systems explicitly in scope. Unauthorized access to DoD systems is a federal crime under the Computer Fraud and Abuse Act
- **HackerOne Account:** Required
- **U.S. Persons:** Some paid challenges may restrict participation to U.S. citizens or persons
- **Background Check:** May be required for certain paid challenges
- **No Automated Scanning:** Do not run automated vulnerability scanners against DoD systems without explicit authorization
- **No Data Exfiltration:** Do not download, copy, or exfiltrate any DoD data
- **No Destructive Testing:** Do not modify, delete, or disrupt any DoD systems
- **Responsible Disclosure:** All findings must be reported through official channels only
- **Classification:** Do not discuss classified information in reports

## Resources

- **DoD VDP on HackerOne:** [https://hackerone.com/deptofdefense](https://hackerone.com/deptofdefense)
- **DoD Cyber Crime Center (DC3):** [https://www.dc3.mil](https://www.dc3.mil)
- **DoD VDP Policy:** Available on the HackerOne program page
- **CISA:** [https://www.cisa.gov](https://www.cisa.gov)

## Tips

- The VDP is unpaid but provides recognition and is a resume-builder for government security careers
- Paid challenges are announced periodically - follow DoD and HackerOne announcements
- DoD has a massive attack surface with thousands of public-facing websites
- Subdomain takeovers and information disclosure are the most commonly found and accepted bug classes
- Be extremely careful about scope - unauthorized testing of DoD systems has legal consequences
- The DoD VDP is one of the largest VDPs in the world by scope
- Government systems often run legacy software with known vulnerabilities
- Reports should be detailed and professional - DoD personnel review them

## Status: ACTIVE (VDP is ongoing; paid challenges are periodic) - Checked March 22, 2026
