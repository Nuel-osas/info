# Archestra Support MCP Apps ($900)

## Status: OPEN (Assigned)
**Last checked:** 2026-03-22

The issue is open and actively being worked on. It is assigned to contributor `priyanshu0x`. There are 185 comments indicating high activity and competition.

## GitHub Issue Link
https://github.com/archestra-ai/archestra/issues/1301

## What Needs To Be Done
Bring support for MCP Apps (Model Context Protocol Applications) into the Archestra platform. The task has four distinct parts:

1. **MCP Apps in Archestra Chat UI:** Implement support for MCP Apps (as defined at https://modelcontextprotocol.io/docs/extensions/apps, formerly https://github.com/MCP-UI-Org/mcp-ui) in Archestra's Chat UI
2. **Third-party UI via MCP Gateway:** Ensure MCP Apps work in third-party UIs through Archestra's MCP Gateway
3. **Third-party UI via LLM Gateway:** Ensure MCP Apps work in third-party UIs through Archestra's LLM Gateway
4. **Real-life vendor testing:** Test at least two real-life vendor MCPs with MCP UI and bring them to the Archestra catalog. Suggested vendors:
   - https://github.com/czlonkowski/n8n-mcp
   - https://github.com/excalidraw/excalidraw-mcp

## Tech Stack Required
- **TypeScript/JavaScript** (Archestra is a web platform)
- **React** (Chat UI components)
- **Model Context Protocol (MCP)** specification knowledge
- **MCP Gateway & LLM Gateway** architecture understanding
- Docker for local development

## Acceptance Criteria
- A demo video/recording showing all four steps working
- PR with the implementation
- MCP Apps rendering correctly in Archestra Chat UI
- MCP Apps working through both the MCP Gateway and LLM Gateway for third-party UIs
- At least two real vendor MCPs tested and integrated into the catalog

**Important:** You must be assigned to the issue before publishing a PR. Do not submit a PR before assignment.

## How to Claim
1. Comment on the issue expressing interest and your approach
2. Wait to be assigned by the maintainer (Matvey-Kuk)
3. **Do not publish a PR before being assigned**
4. Once assigned, implement and submit PR with demo

Note: This issue is currently assigned to `priyanshu0x`. Check if the assignment is still active before attempting.

## Competition
- **Very high competition:** 185 comments on the issue
- Currently assigned to `priyanshu0x`
- Multiple contributors have likely attempted this

## Estimated Effort
- 1-2 weeks (requires understanding MCP protocol, Archestra's gateway architecture, and UI integration)

## Getting Started
1. Clone the repo: `git clone https://github.com/archestra-ai/archestra.git`
2. Read the MCP Apps specification: https://modelcontextprotocol.io/docs/extensions/apps
3. Understand Archestra's MCP Gateway and LLM Gateway architecture
4. Study the existing Chat UI implementation
5. Test with the suggested vendor MCPs (n8n-mcp, excalidraw-mcp)

## Tips / Approach
- Start by understanding the MCP Apps specification thoroughly
- Get the Archestra development environment running locally first
- Implement the Chat UI integration first, then extend to gateways
- Use n8n-mcp and excalidraw-mcp as your two test vendors
- Record your demo as you go -- it is a hard requirement for acceptance
- Check the 185 comments for guidance and previous feedback from maintainers

## Links
- **Repository:** https://github.com/archestra-ai/archestra
- **Issue:** https://github.com/archestra-ai/archestra/issues/1301
- **Archestra Website:** https://archestra.ai/
- **MCP Apps Spec:** https://modelcontextprotocol.io/docs/extensions/apps
- **Algora Bounty Page:** https://algora.io/archestra-ai/bounties
- **n8n MCP (test vendor):** https://github.com/czlonkowski/n8n-mcp
- **Excalidraw MCP (test vendor):** https://github.com/excalidraw/excalidraw-mcp
