# Activepieces MCP Challenge ($1,250 total)

## Status: OPEN (Ongoing Challenge)
**Last checked:** 2026-03-22

This is an ongoing challenge program, not a single bounty. Individual MCP integration bounties are available at up to $200 each. Over 151 MCPs have already been completed, but new ones continue to be added.

## GitHub Issue Link
Individual issues are created per MCP integration in the Activepieces repository:
- Example: https://github.com/activepieces/activepieces/issues/9182
- Example: https://github.com/activepieces/activepieces/issues/9052

**Challenge page:** https://algora.io/challenges/activepieces

## What Needs To Be Done
Choose a service to integrate from the available list and build an MCP (Model Context Protocol) server that enables LLMs to interact with that service through Activepieces. Each integration typically involves:

1. **Pick a service** from the available bounty list on the challenge page
2. **Build an MCP server** that wraps the service's API
3. **Implement required actions/triggers** as specified in the issue (typically 5-10 specific operations)
4. **Write comprehensive documentation** and examples
5. **Submit a PR** with the MCP implementation

Examples of integration types:
- Design tool integrations (uploading assets, creating/importing/exporting designs, managing folders)
- Email automation extensions (new triggers and actions)
- Blockchain/API protocol integrations
- SaaS tool integrations (CRM, project management, etc.)

## Tech Stack Required
- **TypeScript** (Activepieces pieces framework)
- **Node.js** (runtime)
- **Model Context Protocol (MCP)** specification
- **REST APIs** (for the service being integrated)
- Knowledge of the specific service's API you choose to integrate

## Acceptance Criteria
- MCP server correctly implements all required actions specified in the issue
- Comprehensive documentation included
- Examples provided showing how the MCP works
- PR passes CI/CD checks
- Code review and merge by Activepieces maintainers

## How to Claim
1. Browse available bounties at https://algora.io/challenges/activepieces
2. Pick an unclaimed MCP integration issue
3. Comment `/attempt` on the GitHub issue
4. Build the MCP integration
5. Submit a PR referencing the issue
6. Once reviewed and merged, receive your bounty reward

## Competition
- **Moderate competition:** 151+ MCPs already completed
- Individual bounties range from $50-$200
- New integrations are regularly added
- First come, first served -- comment to claim before starting

## Estimated Effort
- 1-3 days per MCP integration (depending on API complexity)

## Getting Started
1. Visit the challenge page: https://algora.io/challenges/activepieces
2. Clone the repo: `git clone https://github.com/activepieces/activepieces.git`
3. Read the contributing guide and MCP development docs
4. Study existing MCP implementations in the codebase for patterns
5. Pick an available bounty and start building

## Tips / Approach
- Look at completed MCP implementations in the repo for patterns and conventions
- Start with simpler integrations if this is your first one
- Ensure thorough error handling and documentation
- Test with real API credentials before submitting
- The Activepieces team values quality over speed -- well-documented PRs merge faster

## Links
- **Repository:** https://github.com/activepieces/activepieces
- **Challenge Page:** https://algora.io/challenges/activepieces
- **MCP Bounty Program:** https://www.activepieces.com/mcp/bounty
- **Algora Bounty Page:** https://algora.io/activepieces/bounties
- **Activepieces Website:** https://www.activepieces.com/
- **MCP Protocol Docs:** https://modelcontextprotocol.io/
