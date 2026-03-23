# Google Bug Hunters (Vulnerability Reward Program)

## Overview

Google Bug Hunters (formerly Google VRP) is one of the oldest and most established bug bounty programs, covering Google products, Android, Chrome, and cloud services. The program offers up to **$151,515** for critical vulnerabilities and has paid out tens of millions in total rewards.

- **Company:** Google / Alphabet
- **Maximum Bounty:** $151,515
- **Platform:** Google Bug Hunters
- **Website:** [https://bughunters.google.com](https://bughunters.google.com)

## Payout Structure

### Google Products & Services

| Severity | Payout Range |
|----------|-------------|
| Critical (RCE, account takeover) | $30,000 - $151,515 |
| High (significant data access) | $5,000 - $31,337 |
| Medium (limited impact) | $1,000 - $5,000 |
| Low (minor issues) | $100 - $1,000 |

### Chrome VRP

| Severity | Payout Range |
|----------|-------------|
| Critical (sandbox escape + RCE) | $30,000 - $150,000+ |
| High (renderer RCE) | $10,000 - $30,000 |
| Medium | $1,000 - $10,000 |
| Low | $500 - $1,000 |

### Android VRP

| Severity | Payout Range |
|----------|-------------|
| Critical (remote exploit chain) | $50,000 - $151,515 |
| High | $10,000 - $50,000 |
| Medium | $1,000 - $10,000 |
| Low | $200 - $1,000 |

### Google Cloud Platform

| Severity | Payout Range |
|----------|-------------|
| Critical | $10,000 - $100,000+ |
| High | $5,000 - $31,337 |
| Medium | $1,000 - $5,000 |

## Scope

### In Scope

- **Google Products:** Gmail, Google Search, Google Maps, YouTube, Google Drive, Google Workspace
- **Chrome Browser:** V8 JavaScript engine, Blink renderer, sandbox, extensions
- **Android:** AOSP, Pixel devices, Android platform security
- **Google Cloud:** GCP services, Firebase, Google Kubernetes Engine
- **AI/ML:** Google AI products, Gemini, TensorFlow
- **Hardware:** Pixel phones, Nest devices, Chromecast, Titan security keys

### Out of Scope

- Third-party applications on Google Play
- Social engineering attacks
- Physical attacks requiring device access
- Denial of service without security impact
- Issues in third-party libraries (report to the maintainer)
- Spam or social engineering techniques
- Recently patched vulnerabilities

## How to Get Started

1. Visit [https://bughunters.google.com](https://bughunters.google.com)
2. Sign in with a Google account
3. Review the program rules and scope
4. Research vulnerabilities in Google products
5. Submit findings through the Bug Hunters portal
6. Track your submissions and earn recognition on the leaderboard

## What To Look For

- **Server-side vulnerabilities:** SSRF, RCE, SQL injection in Google services
- **Authentication bypasses:** OAuth token theft, session hijacking
- **Cross-site scripting (XSS):** In Google web properties
- **Chrome sandbox escapes:** Combining renderer bugs with sandbox bypasses
- **Android privilege escalation:** Kernel exploits, SELinux bypasses
- **GCP tenant isolation:** Cross-project data access, IAM bypasses
- **AI/ML attacks:** Adversarial inputs, model extraction, data poisoning in Gemini
- **Logic flaws:** Business logic bypasses in Google services

## Rules & Requirements

- **Google Account:** Required for submission
- **Responsible Disclosure:** Must not publicly disclose before Google patches
- **First Report:** Only the first reporter of a unique vulnerability is rewarded
- **Quality:** Clear reproduction steps, PoC, and impact assessment required
- **Legal Safe Harbor:** Provided under Google's VRP terms
- **No Automated Scanning:** Do not run automated scanners against Google production services
- **Testing Accounts:** Use your own test accounts, not others' data

## Resources

- **Google Bug Hunters:** [https://bughunters.google.com](https://bughunters.google.com)
- **Program Rules:** [https://bughunters.google.com/about/rules](https://bughunters.google.com/about/rules)
- **Chrome VRP:** [https://bughunters.google.com/about/rules/chrome](https://bughunters.google.com/about/rules/chrome)
- **Android VRP:** [https://bughunters.google.com/about/rules/android](https://bughunters.google.com/about/rules/android)
- **Google Security Blog:** [https://security.googleblog.com](https://security.googleblog.com)

## Tips

- Chrome sandbox escapes combined with renderer RCE pay the most in the browser category
- Android full exploit chains (remote to root) command the highest payouts ($151K)
- SSRF in GCP services can lead to metadata service access and high-impact findings
- XSS in Google properties is well-studied but still rewarded
- AI/ML is a growing focus area - Gemini and AI products are relatively under-explored
- Build your Bug Hunters profile and leaderboard ranking for recognition
- Google pays a $1,337 "leet" bonus for some categories - check specific program rules
- Study past Google VRP disclosures for inspiration on attack patterns

## Status: ACTIVE - Checked March 22, 2026
