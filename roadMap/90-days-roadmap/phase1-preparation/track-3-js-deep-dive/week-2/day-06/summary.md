# Week 2, Day 6 — Build: Retry with Exponential Backoff

## Topics Covered
1. [Retry with Exponential Backoff](./01-retry-exponential-backoff.md)

## Key Takeaways
- Exponential backoff: `delay = baseDelay × 2^attempt` (1s, 2s, 4s, 8s...)
- Cap with `Math.min(delay, maxDelay)` to prevent infinite growth
- Jitter (±25% random) prevents thundering herd
- Don't retry deterministic errors (400, 401, 404)
- DO retry transient errors (network, 500, 503, timeout)
- AbortController for cancellable retries
- Circuit breaker: stop retrying after N consecutive failures

## Implementations Covered
- Simple retry (interview version — ~10 lines)
- Full retry (production — configurable retryOn, onRetry, jitter, maxDelay)
- AbortController integration (cancellable)
- `withTimeout` using Promise.race
- Retry + timeout combined
- Circuit breaker pattern
- Retry queue (offline support)

## Practice Questions (Answer Later)
- 4 "build it" implementations
- 3 interview Q&As

## Week 2 Summary

| Day | Topic | Key Implementation |
|-----|-------|-------------------|
| 1 | Callbacks | promisify, runInSequence, runInParallel |
| 2 | Promises from Scratch | Full MyPromise class (~70 lines) |
| 3 | async/await | retryAsync, mapAsyncWithConcurrency |
| 4 | Promise Combinators | all, allSettled, race, any from scratch |
| 5 | Generators | range, fibonacci, take, async runner |
| 6 | Retry + Backoff | Production-ready retry with jitter |

---

*Previous: [Day 5 — Generators & Iterators](../day-05/summary.md)*
