# Shopify Bug Bounty (HackerOne)

## Overview

Shopify operates one of the most active and well-regarded bug bounty programs on **HackerOne**, covering the entire Shopify e-commerce platform, Shopify Plus, Shop Pay, and related services. The program offers up to **$200,000** for critical vulnerabilities and has paid out millions in total rewards.

- **Company:** Shopify
- **Platform:** HackerOne
- **Maximum Bounty:** $200,000
- **Website:** [https://hackerone.com/shopify](https://hackerone.com/shopify)

## Payout Structure

| Severity | Payout Range |
|----------|-------------|
| Critical | $20,000 - $200,000 |
| High | $5,000 - $20,000 |
| Medium | $800 - $5,000 |
| Low | $400 - $800 |

Shopify is known for being generous and responsive. Payouts reflect the actual impact of the vulnerability on merchants, customers, and the platform.

## Scope

### In Scope

- **Shopify Core:** shopify.com, admin dashboard, storefront
- **Shopify Plus:** Enterprise features and APIs
- **Shop Pay:** Payment processing and checkout
- **Shopify POS:** Point-of-sale systems
- **Shopify APIs:** REST API, GraphQL API, Storefront API
- **Shopify App Store:** App marketplace infrastructure
- **Shopify Partners:** Partner dashboard and tools
- **Shop App:** Consumer shopping application
- **Shopify Email:** Marketing email service
- **Liquid Template Engine:** Storefront rendering

### Out of Scope

- Vulnerabilities in third-party Shopify apps (report to the app developer)
- Social engineering of Shopify employees or merchants
- Denial of service attacks
- Physical security
- Clickjacking without demonstrable security impact
- Self-XSS without chaining potential
- Rate limiting issues (unless causing significant abuse)
- Issues requiring root access to a merchant's device

## How to Get Started

1. Visit [https://hackerone.com/shopify](https://hackerone.com/shopify)
2. Create a HackerOne account or log in
3. Set up a free Shopify development store for testing
4. Review the program scope and rules
5. Test on your own development store - never test on live merchant stores
6. Submit findings through HackerOne

## What To Look For

- **Cross-store data access:** Accessing another merchant's store data
- **Shop Pay payment manipulation:** Bypassing payment flows, price manipulation
- **API authorization flaws:** Accessing unauthorized API scopes or data
- **Liquid template injection:** Server-side template injection through Liquid
- **Storefront XSS:** Cross-site scripting affecting customers
- **Admin privilege escalation:** Staff account escalation within stores
- **App OAuth vulnerabilities:** Flaws in the Shopify app OAuth flow
- **GraphQL query manipulation:** Accessing unauthorized data through GraphQL
- **POS vulnerabilities:** Payment bypass or manipulation in point-of-sale
- **Checkout flow manipulation:** Bypassing discount/pricing logic

## Rules & Requirements

- **HackerOne Account:** Required
- **Testing Environment:** Use Shopify development stores only - never test on live stores
- **Proof of Concept:** Required for all submissions
- **Responsible Disclosure:** Coordinate with Shopify before public disclosure
- **No Customer Data:** Do not access real merchant or customer data
- **No Automated Scanning:** Against production infrastructure
- **Duplicate Policy:** First valid report wins
- **Safe Harbor:** Provided under Shopify/HackerOne terms

## Resources

- **HackerOne Program:** [https://hackerone.com/shopify](https://hackerone.com/shopify)
- **Shopify Dev Docs:** [https://shopify.dev](https://shopify.dev)
- **Shopify API Reference:** [https://shopify.dev/docs/api](https://shopify.dev/docs/api)
- **Shopify Partners:** [https://partners.shopify.com](https://partners.shopify.com)
- **Create Dev Store:** Available through the Shopify Partners dashboard

## Tips

- Shopify is one of the best-paying and most responsive programs on HackerOne
- Create a free development store through Shopify Partners for safe testing
- Multi-store and staff permission bugs are high-value findings
- Liquid template injection is a unique Shopify attack vector - study it
- GraphQL API endpoints often have complex authorization that can be bypassed
- Shop Pay and checkout flow bugs are premium targets due to financial impact
- Shopify's app ecosystem (OAuth flows, webhook handling) is a rich attack surface
- The program has been running for years - low-hanging fruit is scarce, focus on complex logic bugs

## Status: ACTIVE - Checked March 22, 2026
