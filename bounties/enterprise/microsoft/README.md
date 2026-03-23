# Microsoft MSRC Bug Bounty

## Overview

The Microsoft Security Response Center (MSRC) operates one of the largest corporate bug bounty programs, covering cloud services, operating systems, browsers, and enterprise software. The program awards up to **$250,000 USD** for critical vulnerabilities.

- **Company:** Microsoft
- **Maximum Bounty:** $250,000 USD
- **Program:** Microsoft Bug Bounty Programs
- **Website:** [https://www.microsoft.com/en-us/msrc/bounty](https://www.microsoft.com/en-us/msrc/bounty)

## Payout Structure

### By Program Category

| Program Category | Maximum Payout |
|-----------------|---------------|
| Endpoint & On-Prem Programs | Up to $250,000 |
| Cloud Programs | Up to $100,000 |
| Zero Day Quest | Up to $100,000 |

### By Severity (General Guidelines)

| Severity | Typical Range |
|----------|--------------|
| Critical | $15,000 - $250,000 |
| Important | $5,000 - $50,000 |
| Moderate | $1,000 - $15,000 |
| Low | $500 - $5,000 |

Higher awards go to submissions with clear reproduction steps, PoC code, and detailed impact analysis.

## Scope

### In-Scope Products & Services

**Cloud Programs:**
- Microsoft Azure (VMs, containers, networking, identity)
- Microsoft 365 (Exchange Online, SharePoint, Teams)
- Dynamics 365
- Power Platform

**Endpoint & On-Prem Programs:**
- Windows (desktop and server)
- Microsoft Edge (Chromium-based)
- Microsoft Office
- .NET Framework and ASP.NET
- Visual Studio

**Special Programs:**
- Zero Day Quest (targeted vulnerability campaigns)
- AI and Machine Learning services
- Microsoft Copilot

### Out of Scope

- Denial of service attacks
- Social engineering of Microsoft employees
- Physical attacks on Microsoft facilities
- Vulnerabilities in third-party software on Microsoft platforms
- Previously reported or publicly known issues
- Issues in end-of-life products

## How to Get Started

1. Visit [https://www.microsoft.com/en-us/msrc/bounty](https://www.microsoft.com/en-us/msrc/bounty)
2. Review individual program scopes and rules
3. Create a Microsoft Security Response Center account
4. Test within the defined scope and rules of engagement
5. Submit through the MSRC vulnerability submission portal
6. Track your submission through the MSRC dashboard

## What To Look For

- **Azure cloud vulnerabilities:** Tenant isolation bypasses, privilege escalation, cross-tenant data access
- **Windows kernel exploits:** Local privilege escalation, sandbox escapes
- **Edge browser bugs:** Renderer vulnerabilities, V8/Blink exploits
- **Identity and authentication bypasses:** Azure AD, Entra ID, OAuth flaws
- **Office document exploits:** Macro-less RCE, file format parsing bugs
- **Server-side request forgery (SSRF):** In Azure and Microsoft 365 services
- **AI/ML vulnerabilities:** Prompt injection in Copilot services

## Rules & Requirements

- **Coordinated Vulnerability Disclosure (CVD):** Must report privately and allow remediation time
- **Rules of Engagement:** No accessing/modifying customer data, no disrupting services, no unsafe testing
- **Proof of Concept:** Clear reproduction steps and PoC code strongly recommended
- **Quality:** Detailed analysis demonstrating measurable impact earns higher rewards
- **First Discovery:** Priority given to first reports of new vulnerabilities
- **Legal Safe Harbor:** Provided under Microsoft's bounty terms and conditions

## Resources

- **MSRC Bounty Portal:** [https://www.microsoft.com/en-us/msrc/bounty](https://www.microsoft.com/en-us/msrc/bounty)
- **MSRC Submission Portal:** [https://msrc.microsoft.com/report](https://msrc.microsoft.com/report)
- **Bounty Terms & Conditions:** Available on the MSRC website
- **Microsoft Security Blog:** [https://msrc.microsoft.com/blog](https://msrc.microsoft.com/blog)
- **Microsoft Security Documentation:** [https://learn.microsoft.com/security](https://learn.microsoft.com/security)

## Tips

- Endpoint/on-prem programs pay the most ($250K) - focus on Windows kernel and hypervisor bugs
- Azure tenant isolation bypasses are high-value targets
- The Zero Day Quest program offers targeted bounties for specific vulnerability classes
- Microsoft pays more for reports with detailed analysis and working PoC
- Edge browser bugs that escape the sandbox or achieve RCE are premium findings
- AI/ML services (Copilot) represent a newer, less-explored attack surface
- Study Patch Tuesday releases to understand what types of bugs Microsoft prioritizes

## Status: ACTIVE - Checked March 22, 2026
