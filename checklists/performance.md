# Performance Checklist

Use this when performance, cost, scale, or latency matters.

## Evidence

- [ ] Bottleneck is measured or clearly observed.
- [ ] User impact is understood.
- [ ] Current baseline is recorded when possible.
- [ ] The affected workflow is identified.

## Solution

- [ ] Simple improvements were considered first.
- [ ] Caching is justified by read pressure.
- [ ] Queues are justified by slow or asynchronous work.
- [ ] Indexes are based on query patterns.
- [ ] Public behavior remains unchanged.

## Verification

- [ ] Before and after behavior was checked.
- [ ] Performance impact was measured or reasonably verified.
- [ ] Tradeoffs are documented.
- [ ] Follow-up measurements are listed when needed.

