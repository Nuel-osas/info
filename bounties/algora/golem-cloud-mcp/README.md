# Golem Cloud MCP Server in CLI ($3,500)

## Status: CLOSED / COMPLETED
**Last checked:** 2026-03-22

The issue was closed on 2026-01-17 by jdegoes (John De Goes, Golem Cloud founder). The bounty has been completed. 60 comments on the issue.

## GitHub Issue Link
https://github.com/golemcloud/golem/issues/1926

## What Needs To Be Done
**This bounty is completed.** For reference, the task was:

Incorporate an MCP (Model Context Protocol) Server into the Golem CLI so that AI agents like Claude Code can interact with Golem through the CLI. Specifically:

1. **New serve mode for golem-cli:**
   ```
   golem-cli --serve --serve-port 1232
   ```
   This puts the CLI into MCP Server mode.

2. **Expose CLI commands as MCP tools:** All existing golem-cli commands should be available as MCP tools through the server.

3. **Expose resources:** Relevant resources (manifest files in the current, ancestor, and children directories) should be exposed as MCP resources.

4. **End-to-end testing:** All individual tools and resources must be end-to-end tested with an MCP Client that interacts with the MCP Server.

5. **Agent compatibility:** When complete, it should be possible to use an AI agent (like Claude Code) to perform anything that golem-cli can do.

The suggested Rust library for implementation was: https://github.com/rust-mcp-stack/rust-mcp-sdk

## Tech Stack Required
- **Rust** (Golem CLI is written in Rust)
- **MCP Protocol** (Model Context Protocol specification)
- **HTTP/SSE transport** (for the MCP server)
- **rust-mcp-sdk** or similar Rust MCP library
- Golem Cloud platform knowledge

## Acceptance Criteria
- `golem-cli --serve --serve-port <port>` starts an MCP server
- All CLI commands exposed as MCP tools
- Manifest files exposed as MCP resources
- End-to-end tests with an MCP Client
- An AI agent can perform any operation golem-cli supports

## How to Claim
This bounty is **closed**. The issue was completed on 2026-01-17.

## Competition
- 60 comments on the issue indicating very high interest
- Multiple PRs were submitted:
  - PR #2700 by 1r0nw1ll (MCP server mode with manifest resources, closed without merge)
  - Other contributors attempted solutions
- The bounty was ultimately completed and the issue closed

## Estimated Effort
- 1-3 weeks (required understanding of the full golem-cli command surface and MCP protocol)

## Getting Started
N/A -- bounty is completed. For reference:
- Clone: `git clone https://github.com/golemcloud/golem.git`
- The CLI code is in the golem-cli crate within the monorepo
- Build with: `cargo build -p golem-cli`

## Tips / Approach
- The golem-cli repo was merged into the main golemcloud/golem monorepo
- Each CLI subcommand maps to an MCP tool
- Manifest discovery (cwd, ancestors, children) maps to MCP resources
- HTTP/SSE is the standard MCP transport for server mode
- Testing requires spinning up an MCP client and verifying tool/resource interactions

## Links
- **Repository:** https://github.com/golemcloud/golem
- **Issue:** https://github.com/golemcloud/golem/issues/1926
- **CLI Repository (now in monorepo):** https://github.com/golemcloud/golem-cli
- **Algora Bounty Page:** https://algora.io/golemcloud/bounties/community?fund=golemcloud/golem
- **Golem Cloud Platform:** https://www.golem.cloud/platform
- **Bounty-to-hire Challenge:** https://algora.io/challenges/golem
- **rust-mcp-sdk:** https://github.com/rust-mcp-stack/rust-mcp-sdk
