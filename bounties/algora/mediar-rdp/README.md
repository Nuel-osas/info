# Screenpipe RDP Support ($1,000)

## Status: CLOSED / COMPLETED
**Last checked:** 2026-03-22

The issue was closed on 2026-01-22 by the project maintainer (louis030195). The bounty has been completed.

## GitHub Issue Link
https://github.com/screenpipe/screenpipe/issues/850

(Note: The repo was originally at `mediar-ai/screenpipe` and has been moved to `screenpipe/screenpipe`.)

## What Needs To Be Done
**This bounty has been completed.** For historical reference, the task was:

- Make RDP (Remote Desktop Protocol) screen capture work in Screenpipe's enterprise solution
- Screenpipe runs on a Windows Server 2022 instance; multiple clients connect via Microsoft Remote Desktop
- Each client has their own user/session/screen, and Screenpipe needed to capture each client's screen individually (not the local server screen)
- Prior work in PR #686 got session listing and token retrieval working, but screenshots were showing the server's own screen instead of the connected user's remote session
- The fix required making one of the provided binary implementations (Python or Rust) correctly capture remote session screens

## Tech Stack Required
- **Rust** (primary language of Screenpipe)
- **Python** (alternative implementation existed)
- **Windows RDP APIs** (Windows Terminal Services API, WTS session enumeration)
- **Windows Server 2022** environment for testing
- Screen capture libraries compatible with RDP sessions

## Acceptance Criteria
- One of the provided binary implementations (Rust or Python) correctly captures remote session screens
- Screenshots show the connected user's screen, not the local server screen
- Multiple concurrent RDP sessions are properly captured independently

## How to Claim
This bounty is **closed**. No further claims are accepted.

## Competition
- 25 comments on the issue
- Multiple contributors attempted solutions
- The issue was ultimately resolved and closed on 2026-01-22

## Estimated Effort
- 2-5 days (required deep knowledge of Windows RDP APIs and session management)

## Getting Started
N/A -- bounty is completed. For reference:
- Key PR: https://github.com/mediar-ai/screenpipe/pull/686
- The codebase is a Rust project with Tauri-based desktop app

## Tips / Approach
- The core challenge was using the correct Windows API to capture the virtual desktop of an RDP session rather than the console session
- Required understanding of Windows Terminal Services API (WTSEnumerateSessions, WTSQuerySessionInformation)
- Testing required a Windows Server environment with active RDP connections

## Links
- **Repository:** https://github.com/screenpipe/screenpipe
- **Issue:** https://github.com/screenpipe/screenpipe/issues/850
- **Original PR with partial work:** https://github.com/mediar-ai/screenpipe/pull/686
- **Algora Bounty Page:** https://algora.io/mediar-ai/bounties/community?fund=mediar-ai/screenpipe
