# NanoLimiter — Zero-Dependency Node.js API Rate Limiter

A deterministic API rate-limiting and traffic-shaping library in pure Node.js implementing continuous Token Bucket and strict Sliding Window Log algorithms with `retryAfterMs` backpressure calculation.

## Architecture & Modules
- **Rate Limiting Algorithms (`limiter.js`)**: `TokenBucketLimiter` (burst-tolerant continuous refill) and `SlidingWindowLimiter` (exact rolling timestamp log) with injectable monotonic clocks.
- **Automated Regression Suite (`limiter.test.js`)**: `node:test` verification asserting burst exhaustion, refill recovery, and rolling window boundary expiration.
