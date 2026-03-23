# Omnigres Slow Schema Views ($1,000)

## Status: CLOSED / COMPLETED
**Last checked:** 2026-03-22

The issue (#823) was closed on 2026-02-16 with reason "completed". The bounty program for Omnigres has also been shut down. The issue body states: "We're closing down our bounty program; this issue is no longer open for new submissions."

## GitHub Issue Link
https://github.com/omnigres/omnigres/issues/823

## What Needs To Be Done
**This bounty is completed and closed.** For reference, the task was:

- Significantly optimize the `omni_schema.dependency` and `omni_schema.acl` views which were extremely slow
- These views impacted schema diffing functionality, as the system scanned through all views and `dependency` and `acl` were the worst offenders
- The solution involved optimizing the SQL queries in `extensions/omni_schema/src/meta/catalog.sql`

Key problems that were found and fixed (by contributor zelosleone in PR #965):
1. **Cartesian product bug:** The dependency view was joining operator namespace with type namespace instead of type namespace table, causing 32 rows to balloon to 15,488 rows
2. **Missing early filtering:** Added early filtering with `deptype != 'i'` to avoid unnecessary materialization
3. **Unnecessary data retrieval:** Eliminated full composite type fetching when only specific fields were needed
4. **ACL view optimization:** Introduced pre-computation for the ACL view, computing once and reusing for every function (2.7x speed boost)
5. **Dependency view result:** 2.1x speed boost, from ~266ms to ~128ms

## Tech Stack Required
- **PostgreSQL** (extensions development)
- **SQL** (query optimization, view definitions)
- **C** (PostgreSQL extension code)
- **CMake** (build system)

## Acceptance Criteria
- Significant measurable improvement in query execution time for both views
- No regression in correctness of view results
- Use `EXPLAIN ANALYZE` with `BUFFERS` to demonstrate improvements

## How to Claim
This bounty is **closed**. The bounty program has been shut down entirely.

## Competition
- 20 comments on the original issue
- At least 3 PRs were submitted claiming the bounty:
  - PR #836 by benqethan (8 comments, still open)
  - PR #845 by AsimAlam (0 comments, still open)
  - PR #965 by zelosleone (5 comments, most detailed solution)

## Estimated Effort
- 2-4 days (required PostgreSQL query optimization expertise)

## Getting Started
N/A -- bounty is completed.

## Tips / Approach
- The key file was `extensions/omni_schema/src/meta/catalog.sql` (line 76+)
- Used `EXPLAIN (ANALYZE, BUFFERS)` to identify bottlenecks
- Looked for cartesian products in JOIN conditions
- Added early WHERE clause filtering before materialization
- Pre-computed expensive sub-queries that were being repeated

## Links
- **Repository:** https://github.com/omnigres/omnigres
- **Issue:** https://github.com/omnigres/omnigres/issues/823
- **Key PR (most detailed):** https://github.com/omnigres/omnigres/pull/965
- **Key Source File:** https://github.com/omnigres/omnigres/blob/master/extensions/omni_schema/src/meta/catalog.sql#L76
