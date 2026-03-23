# Split Mudlet into libmudlet ($1,000)

## Status: CLOSED (Duplicate)
**Last checked:** 2026-03-22

The issue was closed on 2026-03-06 by maintainer vadi2 with reason "duplicate". The bounty has been closed -- it may have been superseded by a different issue or approach.

## GitHub Issue Link
https://github.com/Mudlet/Mudlet/issues/8030

## What Needs To Be Done
**This bounty is closed.** For reference, the task required:

1. **Architectural split:** Separate Mudlet into `libmudlet` (core functionality library) and a Qt Widgets front-end application, similar to how VLC is split into libVLC and various front-ends
2. **Pre-work required:** Before starting, open a new GitHub issue providing:
   - A plan for how the library/frontend split works at an architectural level
   - A plan for the migration strategy (one mega PR will not work)
3. **Library constraints:** `libmudlet` may use Qt Core classes (QObject, QTimer, QThread, QSettings, etc.) but must NOT depend on Qt Widgets, Qt GUI, or any UI-related Qt modules
4. **Full feature parity:** All existing functionality must be preserved:
   - All automated tests must pass
   - All menu items and dialogs function identically
   - All Lua API functions return identical results
   - All protocol features work (GMCP, MXP, etc.)
   - All file formats (profiles, packages) remain compatible
5. **Performance requirements:** No more than 10% regression in:
   - Text display throughput (lines/second, measured with Stressinator package)
   - Network processing throughput (MB/s)
   - Base memory usage

## Tech Stack Required
- **C++** (primary language)
- **Qt Framework** (Qt Core, Qt Widgets, Qt GUI)
- **CMake** (build system)
- **Lua** (scripting engine)
- MUD protocols: GMCP, MXP, MCCP, etc.

## Acceptance Criteria
- libmudlet has zero dependencies on Qt Widgets/GUI modules
- 100% feature parity with pre-split Mudlet
- All existing automated tests pass
- Performance within 10% of pre-split benchmarks
- Migration strategy delivered in incremental PRs (not one mega PR)

## How to Claim
This bounty is **closed**. The issue was marked as duplicate on 2026-03-06.

## Competition
- 39 comments on the issue indicating significant community discussion
- The issue was closed as duplicate, suggesting the work may be tracked elsewhere

## Estimated Effort
- 3-6 weeks (major architectural refactor of a large C++ codebase)
- This is a significant undertaking requiring deep understanding of Mudlet's architecture

## Getting Started
N/A -- bounty is closed. For reference:
- Clone: `git clone https://github.com/Mudlet/Mudlet.git`
- Build instructions in the repo wiki
- Key areas: `src/` directory contains the monolithic codebase that would need splitting

## Tips / Approach
- Study how VLC splits libVLC from its frontends
- Start by identifying all UI-dependent code paths
- Create a dependency graph of classes and their Qt module dependencies
- Incrementally move non-UI code into the library target
- Use CMake's target_link_libraries to enforce the boundary

## Links
- **Repository:** https://github.com/Mudlet/Mudlet
- **Issue:** https://github.com/Mudlet/Mudlet/issues/8030
- **Algora Bounty Page:** https://algora.io/Mudlet/bounties/community?fund=Mudlet/Mudlet
- **Mudlet Website:** https://www.mudlet.org/
