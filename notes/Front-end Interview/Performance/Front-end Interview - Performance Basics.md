---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[System Design Observability]]"]
questions: 2
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [junior]
aliases: []
tags: [interview, front-end-interview, performance]
---

# Front-end Interview - Performance Basics

> [!abstract] What this covers
> The vocabulary of web performance: Core Web Vitals and lab vs field data. Every posting mentions performance: SnappShop and Hamrah Mechanic name Core Web Vitals, Azki names Lighthouse and DevTools, Tapsell adds profiling and old Android webviews ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q1 · easy · What are the Core Web Vitals and their "good" thresholds?

> [!success]- Answer
> **Short answer:** LCP (Largest Contentful Paint) ≤ 2.5 s for loading, INP (Interaction to Next Paint) ≤ 200 ms for responsiveness, and CLS (Cumulative Layout Shift) ≤ 0.1 for visual stability. Each is judged at the 75th percentile of real page loads. INP replaced FID in March 2024.
>
> **Why:** Each metric captures one part of how a page *feels*.
>
> | Metric | Measures | Good | Poor | Typical causes |
> |---|---|---|---|---|
> | LCP | when the biggest image/text block is painted | ≤ 2.5 s | > 4 s | slow TTFB, render-blocking CSS/JS, lazy-loaded or late-discovered hero image |
> | INP | slowest-ish interaction latency (input → next paint) | ≤ 200 ms | > 500 ms | long tasks, heavy handlers, big re-renders, hydration |
> | CLS | sum of unexpected layout shifts (largest session window) | ≤ 0.1 | > 0.25 | images without size, injected banners/ads, font swaps |
>
> Supporting metrics: TTFB (server/network), FCP (first paint of any content), TBT (lab proxy for INP). FID only measured the *delay* before the first interaction's handler started; INP covers the whole interaction and all interactions on the page.
>
> **Common wrong answer:** Still naming FID as a Core Web Vital, or quoting the average instead of p75.
>
> **Follow-ups:** "What does p75 mean?" → 75 % of visits must be at or under the threshold for the page to pass.
>
> **Learn it:** _No vault lesson yet._

### Q2 · easy · Lighthouse score vs field data: which matters?

> [!success]- Answer
> **Short answer:** Field data matters for users and for Google ranking: it's what real visitors experience (Chrome UX Report, or your own RUM with the `web-vitals` library). Lighthouse is a lab test on one simulated device and network, which makes it repeatable and good for catching regressions in CI, but it can't measure INP (it uses TBT as a proxy) and doesn't reflect your real users' devices.
>
> **Why:**
>
> ```ts
> // RUM: send real users' metrics to your analytics
> import { onLCP, onINP, onCLS } from 'web-vitals'
>
> function send(metric) {
>   navigator.sendBeacon('/rum', JSON.stringify({
>     name: metric.name, value: metric.value, rating: metric.rating,
>     page: location.pathname, id: metric.id,
>   }))
> }
> onLCP(send); onINP(send); onCLS(send)
> ```
>
> A page can score 95 in Lighthouse on a fast laptop and still fail INP for users on cheap Android phones over mobile data. Use both: Lighthouse CI (or budgets) to stop regressions before merge, and field data to decide what to fix. Lab tools also help *debug* a field problem once you know which page and metric are bad.
>
> **Common wrong answer:** "We have 100 in Lighthouse, so performance is fine."
>
> **Learn it:** [[System Design Observability]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Performance Intermediate]] · [[Front-end Interview - Performance Senior]] · [[Front-end Interview - Performance Expert]]
