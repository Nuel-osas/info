# ZIO ZScheduler Parks Workers Too Frequently ($850)

## Status: OPEN
**Last checked:** 2026-03-22

The issue is open and actively seeking solutions. Updated as recently as 2026-03-22. Multiple PRs have been submitted but all were closed without merge. The $850 label is attached.

## GitHub Issue Link
https://github.com/zio/zio/issues/9878

## What Needs To Be Done
Optimize the `ZScheduler` in ZIO to reduce the frequency of `LockSupport.park()` and `LockSupport.unpark()` calls, which are expensive JVM operations invoked in the hot path too often.

**Core problem:**
- `maybeUnparkWorker` calls `LockSupport.unpark(worker)` which is very expensive
- This is called on every task submission and every time a worker transitions from searching to found-work
- Profiling shows `LockSupport.unpark()` dominates CPU time in `maybeUnparkWorker`
- The issue suggests trading some fairness for aggression to avoid excessive cycling

**Key file:**
- `core/jvm-native/src/main/scala/zio/internal/ZScheduler.scala` (specifically the `maybeUnparkWorker` method around line 443-454)

## Tech Stack Required
- **Scala** (ZIO is written in Scala)
- **JVM internals** (LockSupport, thread parking/unparking, CAS operations)
- **Concurrent programming** (lock-free data structures, work-stealing schedulers)
- **JMH benchmarking** (Java Microbenchmark Harness for performance validation)
- **sbt** (build tool)

## Acceptance Criteria
- Measurable reduction in `LockSupport.unpark()` call frequency
- No correctness regressions (all existing tests must pass)
- No deadlocks or starvation scenarios introduced
- Performance benchmarks showing improvement
- Maintained responsiveness under varying load conditions

## How to Claim
1. Comment `/attempt #9878` on the issue
2. Submit a PR referencing the issue
3. Include benchmark results demonstrating the improvement

## Competition
- **Very high competition:** 30 comments on the issue, updated today (2026-03-22)
- Multiple PRs submitted and closed without merge:
  - PR #10440 by dillaryclump (batching approach, closed)
  - PR #10444 by dillaryclump (adaptive batching, closed)
  - PR #10502 by hhhcccbbb (fast-path early returns, closed)
  - PR #10518 by Abu1982 (throttling approach, closed)
  - PR #10522 by Abu1982 (state-based batching, closed)
  - PR #10573 by FraktalDeFiDAO (coalescing approach, closed)
  - PR #10598, #10599, #10629 by ghost/bots (automated attempts, closed)
- **None merged yet** -- maintainers have high standards for this critical performance code

## Estimated Effort
- 3-7 days (requires deep understanding of concurrent scheduler internals and rigorous benchmarking)

## Getting Started
1. Clone the repo: `git clone https://github.com/zio/zio.git`
2. Switch to the `series/2.x` branch
3. Build with sbt: `sbt compile`
4. Study `core/jvm-native/src/main/scala/zio/internal/ZScheduler.scala`
5. Focus on the `maybeUnparkWorker` method and `submit` method
6. Run existing tests: `sbt core/test`
7. Run benchmarks: `sbt benchmarks/Jmh/run`

## Tips / Approach
- Study why previous PRs were rejected -- they all had different approaches but none met the bar
- Approaches tried and rejected include: simple batching, adaptive batching, throttling, state-based batching, time-based coalescing
- The maintainers (hearnadam, a ZIO collaborator) want a solution that:
  - Does not introduce new atomic counters or fields unnecessarily
  - Handles cold-start scenarios (all workers idle) correctly
  - Does not cause task loss or excessive latency
  - Is simple and maintainable
- Consider fast-path guards (check if workers are already searching before unparking)
- Profile with `async-profiler` or similar to understand the actual bottleneck
- Write JMH benchmarks that demonstrate real improvement
- Ensure the solution works across different load profiles (bursty, steady, idle-to-busy transitions)

## Links
- **Repository:** https://github.com/zio/zio
- **Issue:** https://github.com/zio/zio/issues/9878
- **Key Source File:** https://github.com/zio/zio/blob/series/2.x/core/jvm-native/src/main/scala/zio/internal/ZScheduler.scala#L443-L454
- **Algora Bounty Page:** https://algora.io/ZIO/bounties
- **ZIO Documentation:** https://zio.dev/
