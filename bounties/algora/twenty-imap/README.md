# Twenty (YC S23) IMAP Integration ($2,500)

## Status: UNCLEAR -- Specific bounty issue could not be confirmed
**Last checked:** 2026-03-22

Twenty has an active Algora bounty program, and there are multiple open IMAP-related issues. However, the specific $2,500 IMAP bounty issue could not be confirmed through GitHub search. The bounty may be listed on Algora but not have a standard bounty label on GitHub. Check the Algora page directly for current status.

## GitHub Issue Link
**Likely candidates (check Algora page for the exact bounty):**
- https://github.com/twentyhq/twenty/issues/13884 (Mails not syncing for IMAP account)
- https://github.com/twentyhq/twenty/issues/15842 (IMAP Sync Stuck on ONGOING with ForwardEmail)
- https://github.com/twentyhq/twenty/issues/13504 (IMAP & SMTP Alias Support -- CLOSED)
- https://github.com/twentyhq/twenty/discussions/5489 (Integration with other email providers)

**Algora page:** https://algora.io/twentyhq/home

## What Needs To Be Done
Based on the IMAP issues in the Twenty repository, the work likely involves one or more of:

1. **Fix IMAP mail syncing:** Mails not syncing for IMAP accounts even though the connection works (issue #13884)
2. **IMAP sync stuck in ONGOING state:** Custom IMAP accounts remain stuck and never transition to ACTIVE status (issue #15842)
3. **Improve IMAP & SMTP alias support:** Multi-brand email handling with folder-level filtering and alias-based sending (issue #13504, now closed)
4. **General IMAP integration improvements:** Making IMAP work reliably as an alternative to Gmail/Microsoft OAuth for self-hosted email providers

Twenty is an open-source CRM (Customer Relationship Management) platform, and email integration is a core feature. IMAP support allows users with self-hosted or non-Google/Microsoft email to use Twenty's messaging features.

## Tech Stack Required
- **TypeScript** (Twenty's primary language)
- **Node.js / NestJS** (backend framework)
- **React** (frontend)
- **GraphQL** (API layer)
- **PostgreSQL** (database)
- **IMAP protocol** knowledge (RFC 3501)
- **SMTP protocol** knowledge
- **Docker** (local development)

## Acceptance Criteria
- IMAP accounts connect and sync messages reliably
- Messages appear correctly associated with contacts and companies
- No stuck sync states (ONGOING forever)
- Handles multiple email providers (Zoho, self-hosted, etc.)
- Existing Gmail and Microsoft integrations continue to work

## How to Claim
1. Visit the Algora bounty page: https://algora.io/twentyhq/home
2. Find the specific IMAP bounty issue
3. Comment `/attempt` on the GitHub issue
4. Submit a PR with the fix

## Competition
- Twenty has an active bounty program with many contributors
- IMAP-related issues have multiple comments and PR attempts
- PR #13582 "IMAP Fixes & Improvements" by neo773 was previously submitted

## Estimated Effort
- 3-7 days (IMAP protocol handling is complex, especially with various provider quirks)

## Getting Started
1. Clone the repo: `git clone https://github.com/twentyhq/twenty.git`
2. Follow the development setup guide in the repo
3. Set up a local development environment with Docker
4. Configure an IMAP email account for testing (e.g., Zoho Mail, or a local Dovecot instance)
5. Study the messaging module in the backend:
   - `packages/twenty-server/src/modules/messaging/`
   - Look at existing Gmail and Microsoft implementations for patterns
6. Run tests: Follow the repo's testing documentation

## Tips / Approach
- Study the existing Gmail and Microsoft email sync implementations as reference
- IMAP sync requires handling:
  - Initial full sync (downloading all messages)
  - Incremental sync (checking for new messages)
  - Proper state management (avoiding stuck ONGOING states)
  - Connection handling (reconnection, timeout, error recovery)
- Test with multiple IMAP providers -- each has quirks
- Pay attention to the `syncCursor` implementation per provider
- Twenty uses a message channel abstraction -- understand this before coding

## Links
- **Repository:** https://github.com/twentyhq/twenty
- **Algora Bounty Page:** https://algora.io/twentyhq/home
- **IMAP Discussion:** https://github.com/twentyhq/twenty/discussions/5489
- **IMAP Sync Bug:** https://github.com/twentyhq/twenty/issues/13884
- **IMAP Stuck Sync:** https://github.com/twentyhq/twenty/issues/15842
- **Twenty Website:** https://twenty.com/
