# OpenAI Bug Bounty (Bugcrowd)

## Overview

OpenAI's bug bounty program is hosted on **Bugcrowd** and covers the security of ChatGPT, the OpenAI API, DALL-E, and other OpenAI products and services. The program offers up to **$100,000** for critical vulnerabilities and has run special promotions including **2x payouts for IDOR vulnerabilities**.

- **Company:** OpenAI
- **Platform:** Bugcrowd
- **Maximum Bounty:** $100,000
- **Special Promotion:** 2x IDOR (Insecure Direct Object Reference) bounties
- **Website:** [https://bugcrowd.com/openai](https://bugcrowd.com/openai)

## Payout Structure

| Severity | Payout Range |
|----------|-------------|
| Critical (P1) | $10,000 - $100,000 |
| High (P2) | $2,500 - $10,000 |
| Medium (P3) | $500 - $2,500 |
| Low (P4) | $200 - $500 |

### Special Promotions

- **2x IDOR Bounties:** Double payouts for Insecure Direct Object Reference vulnerabilities across all severity levels. Check the program page for current promotion status.

## Scope

### In Scope

- **ChatGPT:** Web application (chat.openai.com), mobile apps
- **OpenAI API:** api.openai.com and all API endpoints
- **DALL-E:** Image generation service
- **OpenAI Platform:** Developer portal, playground
- **Authentication:** Login, SSO, session management
- **Payment/Billing:** Subscription and billing infrastructure

### Out of Scope

- **Model safety/alignment issues:** Jailbreaks, prompt injection for content policy bypass (not a security bug)
- **Model hallucinations:** Incorrect or fabricated outputs
- **Content policy bypasses:** Getting the model to produce disallowed content
- **Denial of service** against API or web services
- Social engineering of OpenAI employees
- Physical security
- Third-party integrations and plugins (unless OpenAI-owned)

**Important:** AI safety issues (jailbreaks, prompt injection for content bypass) are explicitly OUT of scope for the bug bounty. Only traditional security vulnerabilities qualify.

## How to Get Started

1. Visit [https://bugcrowd.com/openai](https://bugcrowd.com/openai)
2. Create a Bugcrowd account or log in
3. Review the full scope, rules, and exclusions carefully
4. Test using your own OpenAI account
5. Submit findings through the Bugcrowd platform
6. Track your submissions in the Bugcrowd dashboard

## What To Look For

- **IDOR vulnerabilities:** (2x payout!) Accessing other users' conversations, API keys, or account data
- **Authentication bypasses:** Session hijacking, token theft, SSO flaws
- **API key exposure:** Leaking or accessing other users' API keys
- **Server-side request forgery (SSRF):** In API processing or plugin infrastructure
- **Injection attacks:** SQL injection, command injection in backend services
- **Authorization flaws:** Accessing admin endpoints, privilege escalation
- **Data exposure:** Accessing other users' chat histories, uploaded files
- **Payment/billing manipulation:** Bypassing rate limits, subscription abuse
- **Cross-site scripting (XSS):** In the ChatGPT web interface

## Rules & Requirements

- **Bugcrowd Account:** Required for participation
- **Proof of Concept:** Required for all submissions
- **Responsible Disclosure:** Do not publicly disclose before OpenAI patches
- **Testing:** Use your own accounts only - do not access other users' data
- **No Automated Scanning:** Manual testing preferred
- **Model Safety Exclusion:** Jailbreaks and content policy bypasses are NOT eligible
- **Duplicate Policy:** First valid report wins
- **Safe Harbor:** Provided under Bugcrowd/OpenAI terms

## Resources

- **Bugcrowd Program:** [https://bugcrowd.com/openai](https://bugcrowd.com/openai)
- **OpenAI Security:** [https://openai.com/security](https://openai.com/security)
- **OpenAI API Documentation:** [https://platform.openai.com/docs](https://platform.openai.com/docs)
- **OpenAI Status:** [https://status.openai.com](https://status.openai.com)

## Tips

- IDOR bugs are paying 2x right now - prioritize testing for unauthorized data access
- The distinction between AI safety and security is important - jailbreaks are NOT bounty-eligible
- API endpoint testing is fruitful - look for authorization issues between organizations/users
- ChatGPT plugins and integrations introduce new attack surfaces
- Test the boundary between free and paid tiers for authorization issues
- Server-side vulnerabilities in the API infrastructure pay the highest bounties
- File upload features (ChatGPT, DALL-E) are worth testing for SSRF and path traversal
- OpenAI's rapid feature releases mean new attack surfaces appear frequently

## Status: ACTIVE - Checked March 22, 2026
