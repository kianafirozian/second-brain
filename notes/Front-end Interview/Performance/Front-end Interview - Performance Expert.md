---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[System Design Observability]]", "[[Code Quality CI]]", "[[Programming Fundamentals How Programs Run]]"]
questions: 2
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [senior]
aliases: []
tags: [interview, front-end-interview, performance]
---

# Front-end Interview - Performance Expert

> [!abstract] What this covers
> Performance as a process: measuring in production and designing for low-end devices. Relevant to all five postings, and especially Tapsell's "legacy browser support (older Android webviews)" ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q10 · expert · How do you measure performance in production? #level/senior

> [!success]- Answer
> **Short answer:** Collect Real User Monitoring: send Core Web Vitals from the `web-vitals` library (attribution build) with context (route, device class, connection, app version) to your analytics or observability backend. Look at p75 per page type and segment, alert on regressions after deploys, and keep lab checks (Lighthouse CI, bundle budgets) in CI to stop regressions before they ship.
>
> **Why:** Averages hide the users having a bad time; segments show *where* to act.
>
> ```ts
> import { onINP, onLCP, onCLS } from 'web-vitals/attribution'
>
> function report(m) {
>   const body = {
>     name: m.name,
>     value: Math.round(m.name === 'CLS' ? m.value * 1000 : m.value),
>     rating: m.rating,
>     route: routePattern(location.pathname),        // '/products/:id', not the raw URL
>     release: import.meta.env.VITE_RELEASE,
>     conn: (navigator as any).connection?.effectiveType,
>     mem: (navigator as any).deviceMemory,          // rough device class (Chromium)
>     // what to fix:
>     target: m.attribution?.interactionTarget ?? m.attribution?.element,
>   }
>   navigator.sendBeacon('/rum', JSON.stringify(body)) // survives page unload
> }
> onINP(report); onLCP(report); onCLS(report)
> ```
>
> Then build a dashboard (Grafana, Kibana or a vendor like Sentry/PostHog) with p75 per route over time, broken down by release, and set budgets: alert if p75 INP on `/checkout` goes over 200 ms for a day. Sample if traffic is large, and don't send personal data in URLs.
>
> **Common wrong answer:** "We run Lighthouse before every release."
>
> **Learn it:** [[System Design Observability]] · [[Code Quality CI]]

### Q11 · expert · What changes when your users are on cheap Android phones? #level/senior

> [!success]- Answer
> **Short answer:** CPU becomes the bottleneck, not bandwidth. JavaScript is the most expensive resource byte for byte, because it must be downloaded, parsed, compiled and executed on a slow core. So: ship less JS, hydrate less (server-render static parts, islands), avoid big re-renders, prefer CSS animations on `transform`/`opacity`, keep the DOM small, watch memory, and test on a real low-end device or with heavy CPU throttling.
>
> **Why:** A bundle that executes in 300 ms on a developer laptop can take several seconds on a budget phone, blocking every tap.
>
> Practical list:
> - **Budget:** set a JS budget per route and enforce it in CI.
> - **Less hydration:** Server Components / static HTML for content, client code only for interactive islands.
> - **Lazy everything non-critical:** chat widgets, analytics, below-the-fold carousels.
> - **Images:** right-sized `srcset`, AVIF/WebP, lazy below the fold; decode cost matters too.
> - **Old WebViews:** choose the build target from real user-agent data, use `@supports` for newer CSS, polyfill selectively (polyfills cost bytes and parse time).
> - **Memory:** large in-memory lists, unbounded caches and detached DOM nodes cause GC pauses and tab kills.
> - **Network:** many users are on unstable mobile data; cache aggressively (service worker), retry with backoff, and design offline states.
> - **Measure:** segment RUM by `deviceMemory`/device model; test with a real mid/low-end Android phone and remote DevTools.
>
> **Common wrong answer:** "Compress the bundle more." Gzip/Brotli reduce download size, not parse and execution time.
>
> **Learn it:** [[Programming Fundamentals How Programs Run]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Performance Basics]] · [[Front-end Interview - Performance Intermediate]] · [[Front-end Interview - Performance Senior]]
