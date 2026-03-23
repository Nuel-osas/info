# Meta / Facebook Bug Bounty

## Overview

Meta's bug bounty program (formerly Facebook Bug Bounty / Whitehat) is one of the longest-running and most generous programs in the industry. It covers Facebook, Instagram, WhatsApp, Messenger, Oculus/Meta Quest, Threads, and all Meta services. The program has **no stated upper limit** on payouts, with past individual rewards exceeding $100,000.

- **Company:** Meta Platforms, Inc.
- **Maximum Bounty:** No upper limit
- **Minimum Bounty:** $500
- **Total Paid:** $16M+ (historical)
- **Program:** Meta Bug Bounty
- **Website:** [https://www.facebook.com/whitehat](https://www.facebook.com/whitehat)

## Payout Structure

Meta does not publish a fixed payout table. Rewards are based on impact, quality of the report, and the affected product.

| Severity | Typical Payout Range |
|----------|---------------------|
| Critical (account takeover, RCE) | $30,000 - $100,000+ (no cap) |
| High (significant data access) | $10,000 - $40,000 |
| Medium (limited impact) | $2,000 - $10,000 |
| Low (minor issues) | $500 - $2,000 |

**No Upper Limit Policy:** Meta has stated there is no maximum payout ceiling. Exceptional findings with severe impact can earn payouts significantly above typical ranges.

## Scope

### In Scope

- **Facebook:** facebook.com, mobile apps, Messenger
- **Instagram:** instagram.com, mobile apps, API
- **WhatsApp:** Mobile apps, WhatsApp Web, WhatsApp Business
- **Threads:** threads.net, mobile apps
- **Meta Quest / Oculus:** VR/AR devices, Horizon Worlds, Quest Store
- **Meta Workplace:** Enterprise communication platform
- **Meta Business Suite:** Business management tools
- **Meta Ads:** Advertising platform and APIs
- **Meta AI:** AI assistant and related infrastructure
- **Infrastructure:** meta.com, internal tools exposed to the internet

### Out of Scope

- Social engineering of Meta employees
- Physical attacks on Meta offices/data centers
- Denial of service attacks
- Spam and social engineering techniques
- Clickjacking on pages with no sensitive actions
- Self-XSS
- Issues requiring MITM or physical device access
- Content on the platform posted by users
- Third-party applications using Meta APIs

## How to Get Started

1. Visit [https://www.facebook.com/whitehat](https://www.facebook.com/whitehat)
2. Log in with a Facebook account
3. Review the bug bounty terms and scope
4. Create test accounts for research (do not use other people's accounts)
5. Submit findings through the Whitehat portal
6. Track submissions through the Meta bug bounty dashboard

## What To Look For

- **Account takeover:** Accessing another user's Facebook/Instagram/WhatsApp account
- **IDOR vulnerabilities:** Accessing private data through direct object references
- **Authentication bypasses:** Token theft, session hijacking, SSO flaws
- **Graph API exploitation:** Unauthorized data access through Facebook's Graph API
- **WhatsApp encryption bypasses:** Vulnerabilities in end-to-end encryption
- **Instagram API flaws:** Private content access, account enumeration
- **Cross-site scripting (XSS):** On Facebook, Instagram, or other properties
- **Server-side vulnerabilities:** SSRF, RCE, SQL injection in Meta infrastructure
- **Privacy violations:** Bypassing privacy settings or data access controls
- **Meta Quest/VR:** Security issues in VR hardware and Horizon Worlds

## Rules & Requirements

- **Facebook Account:** Required for submission
- **Proof of Concept:** Required - must demonstrate real security impact
- **Responsible Disclosure:** Do not publicly disclose before Meta patches (minimum 90 days)
- **Testing:** Use your own accounts - do not access real user data
- **No Automated Scanning:** Heavy scanning against production is prohibited
- **Minimum Impact:** Bug must have real security impact (not theoretical)
- **First Reporter:** Only the first report of a unique vulnerability is rewarded
- **Legal Safe Harbor:** Provided under Meta's bug bounty terms

## Resources

- **Meta Bug Bounty:** [https://www.facebook.com/whitehat](https://www.facebook.com/whitehat)
- **Meta Security Blog:** [https://engineering.fb.com/category/security/](https://engineering.fb.com/category/security/)
- **Facebook Graph API:** [https://developers.facebook.com/docs/graph-api](https://developers.facebook.com/docs/graph-api)
- **Instagram API:** [https://developers.facebook.com/docs/instagram-api](https://developers.facebook.com/docs/instagram-api)
- **WhatsApp Business API:** [https://developers.facebook.com/docs/whatsapp](https://developers.facebook.com/docs/whatsapp)

## Tips

- The no-upper-limit policy means exceptional bugs can earn huge payouts
- Account takeover bugs across Facebook, Instagram, and WhatsApp are the highest priority
- Graph API authorization bugs have historically been very lucrative
- WhatsApp and Instagram private content access bugs are premium findings
- Meta has a massive attack surface - focus on newer products (Threads, Meta AI, Quest)
- IDOR bugs remain common across Meta properties despite years of bounty hunting
- Test the interaction between different Meta products (e.g., Messenger to Instagram)
- Meta Quest/VR is a relatively under-explored attack surface
- Quality of report matters significantly for payout amount - invest in detailed write-ups

## Status: ACTIVE - Checked March 22, 2026
