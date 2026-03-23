# Anthropic Bug Bounty (HackerOne)

## Overview

Anthropic's bug bounty program is hosted on **HackerOne** and covers the security of Claude (AI assistant), the Anthropic API, and related infrastructure. The program offers up to **$35,000** for critical vulnerabilities affecting Anthropic's products and services.

- **Company:** Anthropic
- **Platform:** HackerOne
- **Maximum Bounty:** $35,000
- **Website:** [https://hackerone.com/anthropic](https://hackerone.com/anthropic)

## Payout Structure

| Severity | Payout Range |
|----------|-------------|
| Critical | $10,000 - $35,000 |
| High | $2,500 - $10,000 |
| Medium | $500 - $2,500 |
| Low | $100 - $500 |

## Scope

### In Scope

- **Claude AI:** claude.ai web application
- **Anthropic API:** api.anthropic.com and all API endpoints
- **Claude Mobile Apps:** iOS and Android applications
- **Authentication & Authorization:** Login, session management, API key handling
- **Anthropic Console:** Developer dashboard and management portal
- **Payment/Billing Infrastructure:** Subscription and usage billing

### Out of Scope

- **AI safety/alignment issues:** Jailbreaks, prompt injection for content policy bypass
- **Model output quality:** Hallucinations, incorrect responses
- **Content policy circumvention:** Getting Claude to produce disallowed content
- Denial of service attacks
- Social engineering of Anthropic employees
- Physical security
- Third-party integrations and services
- Rate limiting issues without security impact

**Important:** Similar to other AI company bug bounties, AI safety issues (jailbreaks, Constitutional AI bypasses) are NOT in scope. Only traditional application and infrastructure security bugs qualify.

## How to Get Started

1. Visit [https://hackerone.com/anthropic](https://hackerone.com/anthropic)
2. Create a HackerOne account or log in
3. Review the full scope and rules on the program page
4. Test using your own Anthropic account
5. Submit findings through the HackerOne platform
6. Respond to triage questions promptly

## What To Look For

- **Authentication bypasses:** Session hijacking, token theft, SSO vulnerabilities
- **IDOR (Insecure Direct Object Reference):** Accessing other users' conversations or API keys
- **API key exposure:** Unauthorized access to other organizations' keys
- **Server-side request forgery (SSRF):** In API processing or tool use features
- **Cross-site scripting (XSS):** In claude.ai web interface
- **Authorization flaws:** Accessing admin endpoints, privilege escalation between roles
- **Data exposure:** Accessing other users' conversation histories or files
- **Injection attacks:** SQL injection, command injection in backend services
- **File handling vulnerabilities:** In document upload and processing features

## Rules & Requirements

- **HackerOne Account:** Required for participation
- **Proof of Concept:** Required for all submissions
- **Responsible Disclosure:** Coordinate with Anthropic before any public disclosure
- **Testing:** Use your own accounts - do not access other users' data
- **No Automated Scanning:** Avoid heavy automated tools against production
- **AI Safety Exclusion:** Jailbreaks and content bypasses are NOT eligible
- **Duplicate Policy:** First valid report is rewarded
- **Safe Harbor:** Provided under HackerOne/Anthropic terms
- **Response Time:** Anthropic typically triages within a few business days

## Resources

- **HackerOne Program:** [https://hackerone.com/anthropic](https://hackerone.com/anthropic)
- **Anthropic Website:** [https://www.anthropic.com](https://www.anthropic.com)
- **Claude Documentation:** [https://docs.anthropic.com](https://docs.anthropic.com)
- **API Reference:** [https://docs.anthropic.com/en/docs/api-reference](https://docs.anthropic.com/en/docs/api-reference)
- **Anthropic Security:** [https://www.anthropic.com/security](https://www.anthropic.com/security)

## Tips

- IDOR and authorization bugs between workspaces/organizations are high-value targets
- The distinction between AI safety and traditional security is critical - jailbreaks do not qualify
- API endpoints for tool use, file uploads, and computer use introduce newer attack surfaces
- Test the boundary between different subscription tiers for authorization issues
- Claude's file upload and document analysis features are worth testing for SSRF/path traversal
- Anthropic is actively building new features - new endpoints mean new attack surfaces
- Focus on infrastructure security rather than model behavior for bounty eligibility
- Multi-user workspace features can introduce complex authorization bugs

## Status: ACTIVE - Checked March 22, 2026
