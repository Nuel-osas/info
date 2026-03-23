# Archestra Agent Schedule Triggers ($500)

## Status: OPEN (Assigned / Reserved)
**Last checked:** 2026-03-22

The issue is open but states "The issue is reserved for a specific contributor." It is assigned to `kennethaasan`. There are 39 comments. Created 2026-03-16, updated 2026-03-23.

## GitHub Issue Link
https://github.com/archestra-ai/archestra/issues/3378

## What Needs To Be Done
Implement agent schedule triggers for the Archestra platform. This feature allows AI agents to be triggered on a schedule (cron-like or interval-based) rather than only on manual invocation or event-based triggers.

Based on the Archestra platform context (Enterprise AI Platform with guardrails, MCP registry, gateway & orchestrator), the task likely involves:

1. **Schedule trigger system:** Allow users to configure agents to run on a schedule (e.g., every hour, daily at 9am, cron expressions)
2. **Trigger execution:** The scheduler fires the agent at the configured time with the configured inputs
3. **UI integration:** Add schedule configuration to the agent setup UI
4. **Backend scheduling:** Implement reliable job scheduling (likely using a task queue or cron-like system)
5. **Monitoring:** Track scheduled runs, success/failure, and execution history

**Note:** The issue body simply states "The issue is reserved for a specific contributor," so the detailed requirements may be discussed in the 39 comments or provided privately to the assigned contributor.

## Tech Stack Required
- **TypeScript/JavaScript** (Archestra platform)
- **React** (frontend UI)
- **Node.js** (backend)
- **Cron scheduling** (node-cron, Bull/BullMQ, or similar)
- Docker for local development

## Acceptance Criteria
- Agents can be configured with schedule-based triggers
- Schedules execute reliably at the configured times
- UI allows creating, editing, and deleting schedules
- Execution history is tracked and visible
- Specific criteria may be detailed in issue comments

## How to Claim
**This issue is currently reserved for a specific contributor (`kennethaasan`).** Do not attempt to claim unless the reservation is lifted.

If the reservation opens up:
1. Comment on the issue expressing interest
2. Wait to be assigned by the maintainer (Matvey-Kuk)
3. Do not publish a PR before being assigned

## Competition
- 39 comments on the issue
- Currently reserved for and assigned to `kennethaasan`
- This bounty is effectively unavailable to new contributors unless the reservation is lifted

## Estimated Effort
- 3-5 days (schedule trigger systems are well-understood patterns, but integration with Archestra's agent architecture adds complexity)

## Getting Started
1. Clone the repo: `git clone https://github.com/archestra-ai/archestra.git`
2. Study the existing agent trigger system
3. Look at how agents are currently invoked
4. Review the 39 comments on the issue for detailed requirements
5. Understand the agent execution pipeline

## Tips / Approach
- Study existing trigger types in Archestra to understand the pattern
- Use a reliable scheduling library (e.g., BullMQ with Redis for distributed scheduling)
- Consider timezone handling for scheduled triggers
- Implement idempotency to handle scheduler restarts
- Add proper error handling and retry logic for failed scheduled runs
- The issue is reserved, so check with maintainers before starting work

## Links
- **Repository:** https://github.com/archestra-ai/archestra
- **Issue:** https://github.com/archestra-ai/archestra/issues/3378
- **Archestra Website:** https://archestra.ai/
- **Algora Bounty Page:** https://algora.io/archestra-ai/bounties
