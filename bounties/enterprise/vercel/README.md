# Vercel Bug Bounty (HackerOne)

## Overview

Vercel's bug bounty program is hosted on **HackerOne** and covers the Vercel platform, Next.js framework, and associated infrastructure. The program is notable for offering up to **$1,000,000** for critical vulnerabilities, making it one of the highest-paying programs in the tech industry.

- **Company:** Vercel
- **Platform:** HackerOne
- **Maximum Bounty:** $1,000,000
- **Website:** [https://hackerone.com/vercel](https://hackerone.com/vercel)

## Payout Structure

| Severity | Payout Range |
|----------|-------------|
| Critical | $5,000 - $1,000,000 |
| High | $2,500 - $15,000 |
| Medium | $1,000 - $5,000 |
| Low | $250 - $1,000 |

The $1M maximum is reserved for catastrophic vulnerabilities affecting Vercel's infrastructure at scale (e.g., supply chain attacks affecting all deployments, remote code execution across customer projects).

## Scope

### In Scope

- **Vercel Platform:** vercel.com dashboard, deployment infrastructure
- **Next.js Framework:** Server-side rendering, API routes, middleware
- **Vercel CLI:** Command-line deployment tools
- **Vercel Edge Network:** Edge functions, edge middleware
- **Vercel Serverless Functions:** Node.js, Go, Python, Ruby runtimes
- **Vercel KV, Postgres, Blob:** Data storage services
- **Vercel AI SDK:** AI integration tools
- **Authentication:** Vercel account management, team access
- **Git Integration:** GitHub, GitLab, Bitbucket integrations

### Out of Scope

- Vulnerabilities in customer-deployed applications (not Vercel's code)
- Social engineering of Vercel employees
- Denial of service attacks
- Physical security
- Rate limiting without significant impact
- Self-XSS without chaining potential
- Issues in third-party dependencies (report upstream)

## How to Get Started

1. Visit [https://hackerone.com/vercel](https://hackerone.com/vercel)
2. Create a HackerOne account or log in
3. Sign up for a free Vercel Hobby account for testing
4. Review the program scope and rules
5. Test on your own projects and deployments
6. Submit findings through HackerOne

## What To Look For

- **Deployment isolation bypass:** Accessing another customer's deployment or environment variables
- **Edge function exploitation:** RCE or sandbox escape in edge functions
- **Serverless function escape:** Breaking out of the serverless runtime
- **Build-time attacks:** Injecting malicious code during the build process
- **Environment variable exposure:** Accessing other teams' secrets
- **Git integration exploitation:** Unauthorized repository access through integrations
- **Next.js server-side vulnerabilities:** SSRF, RCE in server components
- **Team/organization authorization:** Accessing unauthorized team resources
- **Supply chain attacks:** Compromising the deployment pipeline
- **DNS/routing manipulation:** Redirecting traffic or hijacking domains

## Rules & Requirements

- **HackerOne Account:** Required
- **Testing Environment:** Use your own Vercel account and projects
- **Proof of Concept:** Required for all submissions
- **Responsible Disclosure:** Coordinate with Vercel before public disclosure
- **No Customer Impact:** Do not access or affect other customers' deployments
- **No Automated Scanning:** Avoid heavy automated tools on production
- **Duplicate Policy:** First valid report wins
- **Safe Harbor:** Provided under Vercel/HackerOne terms

## Resources

- **HackerOne Program:** [https://hackerone.com/vercel](https://hackerone.com/vercel)
- **Vercel Documentation:** [https://vercel.com/docs](https://vercel.com/docs)
- **Next.js Documentation:** [https://nextjs.org/docs](https://nextjs.org/docs)
- **Vercel GitHub:** [https://github.com/vercel](https://github.com/vercel)
- **Next.js GitHub:** [https://github.com/vercel/next.js](https://github.com/vercel/next.js)

## Tips

- The $1M bounty is aspirational but real - focus on infrastructure-level bugs affecting all customers
- Deployment isolation is the most critical attack surface - can you access other customers' code or secrets?
- Next.js server components and server actions introduce new server-side attack vectors
- Edge functions run in a sandboxed V8 environment - sandbox escapes are extremely valuable
- Environment variable handling (build-time vs runtime) is a common source of leaks
- Git integration webhooks and tokens are worth investigating for authorization issues
- Vercel's AI SDK is a newer product with potentially less-explored attack surfaces
- Study the Next.js middleware and server component architecture for SSRF and injection opportunities

## Status: ACTIVE - Checked March 22, 2026
