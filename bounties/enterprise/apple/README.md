# Apple Security Bounty

## Overview

Apple's Security Bounty program rewards researchers who discover and report security vulnerabilities in Apple devices, software, and services. The program offers base rewards up to **$2,000,000** for the most critical vulnerabilities, with potential maximum rewards exceeding **$5,000,000** when bonus multipliers are applied.

- **Company:** Apple Inc.
- **Maximum Base Bounty:** $2,000,000
- **Maximum with Bonuses:** $5,000,000+
- **Website:** [https://security.apple.com/bounty/](https://security.apple.com/bounty/)

## Payout Structure

### Device/Product Vulnerabilities

| Attack Vector | Target | Base Reward |
|--------------|--------|-------------|
| Network Attack (No User Interaction) | Kernel | $2,000,000 |
| Network Attack (No User Interaction) | User Space | $350,000 |
| Network Attack (User Interaction Required) | Kernel | $1,000,000 |
| Wireless Proximity Attack | Application Processor | $1,000,000 |
| Physical Device Access | Sensitive User Data | $500,000 |
| App Sandbox Escape | Kernel | $500,000 |
| App Sandbox Escape | Sensitive User Data | $100,000 |
| Browser Attack | Kernel | $1,000,000 |
| Browser Attack | WebContent Sandbox Escape | $300,000 |
| Browser Attack | Web Content Code Execution | $10,000 |

### Service/Server Vulnerabilities

| Vulnerability Type | Reward |
|-------------------|--------|
| Unauthorized Access to iCloud Data | $1,000,000 |
| Remote Code Execution (Command Injection, XXE, Deserialization) | $100,000 |
| Unrestricted File System/Database Access (XXE, SQLi) | $50,000 |
| Logic Flaw Bypasses (IDOR, SSRF, Privilege Escalation) | $50,000 |
| Client/Server Code Execution (XSS, CSRF, HTML Injection) | $40,000 |
| PII Data Disclosure | $30,000 |
| Domain Takeover (DNS Zone/Subdomain) | $5,000 |

### Bonus Multipliers

| Condition | Additional Reward |
|-----------|------------------|
| Beta Software | +50% |
| Lockdown Mode Bypass | +100% |
| Both Beta + Lockdown Mode | +150% |

## Scope

### In Scope

- All Apple hardware devices (iPhone, iPad, Mac, Apple Watch, Apple TV, Vision Pro)
- iOS, iPadOS, macOS, watchOS, tvOS, visionOS
- Safari and WebKit
- iCloud and Apple services
- Apple silicon and firmware
- Networking and communication stacks

### Out of Scope

- Third-party apps on the App Store (report to the developer)
- Social engineering attacks against Apple employees
- Physical attacks requiring opening device hardware
- Denial of service attacks
- Issues in pre-release software already fixed in the latest beta

## How to Get Started

1. Visit [https://security.apple.com/bounty/](https://security.apple.com/bounty/)
2. Review the bounty categories and guidelines
3. Research vulnerabilities in Apple products
4. Prepare a thorough technical write-up with PoC
5. Submit through Apple's online security research tools
6. Use Target Flags for objective confirmation and faster rewards

## What To Look For

- **Zero-click remote exploits:** Network-based attacks requiring no user interaction (highest payouts)
- **Kernel vulnerabilities:** Memory corruption, logic errors in XNU kernel
- **WebKit/Safari exploits:** Renderer bugs, sandbox escapes
- **iCloud account takeover:** Authentication bypasses, token theft
- **Lockdown Mode bypasses:** Circumventing Apple's hardened security mode
- **Wireless proximity attacks:** Bluetooth, Wi-Fi, NFC, UWB exploits
- **Sandbox escapes:** Breaking out of app sandboxes
- **Server-side vulnerabilities:** SSRF, SQLi, RCE in Apple services

## Rules & Requirements

- **Proof of Concept:** Thorough technical description and PoC demonstration required
- **Submission Method:** Apple's online security research tools
- **Target Flags:** Use for objective exploitability confirmation and faster payouts
- **Responsible Disclosure:** Required - coordinate with Apple before public disclosure
- **Eligibility:** Open to researchers worldwide (subject to sanctions)
- **Quality:** Reports must include detailed technical analysis

## Resources

- **Apple Security Bounty:** [https://security.apple.com/bounty/](https://security.apple.com/bounty/)
- **Categories:** [https://security.apple.com/bounty/categories/](https://security.apple.com/bounty/categories/)
- **Guidelines:** Available on the security bounty page
- **Apple Security Updates:** [https://support.apple.com/en-us/HT201222](https://support.apple.com/en-us/HT201222)
- **Apple Platform Security Guide:** [https://support.apple.com/guide/security/](https://support.apple.com/guide/security/)

## Tips

- The highest payouts ($2M base) are for zero-click kernel exploits over the network
- Lockdown Mode bypass doubles your reward - always test with it enabled
- Beta software testing adds 50% - test on the latest developer beta
- Combining beta + Lockdown Mode gives 150% bonus (e.g., $2M becomes $5M)
- Safari/WebKit bugs are a well-studied but still fruitful attack surface
- iCloud service bugs ($1M for unauthorized access) are increasingly valuable
- Domain takeovers ($5K) are the most accessible entry point for new researchers
- Apple's program is one of the highest-paying in the industry - worth significant investment

## Status: ACTIVE - Checked March 22, 2026
