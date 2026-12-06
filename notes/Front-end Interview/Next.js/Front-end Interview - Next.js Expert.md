---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Caching CDNs and Shared Caches]]", "[[Caching In-Memory LRU vs Redis]]", "[[Networking NGINX in Production]]", "[[System Design Observability]]"]
questions: 3
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [senior]
aliases: []
tags: [interview, front-end-interview, nextjs]
---

# Front-end Interview - Next.js Expert

> [!abstract] What this covers
> Open-ended production problems: diagnosing a slow page, self-hosting at scale, and migrating routers. SnappShop mentions "large-scale, high-traffic e-commerce"; Azki and Hamrah Mechanic own Next.js in production ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q12 · expert · An e-commerce listing page has slow TTFB. Walk through how you'd diagnose it. #level/senior

> [!success]- Answer
> **Short answer:** First find out *which* layer is slow: CDN, the Next server, or the data. Check whether the route is static or dynamic (`next build` output), whether something forces it dynamic (`cookies()`, `headers()`, `searchParams`, uncached fetches), whether fetches run in a waterfall, and how slow the APIs/DB are. Then cache what's shared, parallelize, and stream what's personalized.
>
> **Why:** A step-by-step approach shows seniority:
>
> 1. **Measure.** Field TTFB by route (RUM), server timing headers, traces (OpenTelemetry is supported by Next), CDN cache-hit ratio.
> 2. **Static or dynamic?** The build output marks each route. A single `cookies()` call in the layout (e.g. for an A/B test or currency) makes *every* page dynamic.
> 3. **Waterfalls.** `await getCategory(); await getProducts(); await getFilters();` in sequence. Start them together.
> 4. **Data latency.** Slow queries, N+1 calls to a backend, a far-away API region.
> 5. **Fix:**
>
> ```tsx
> export default async function Listing({ searchParams }) {
>   const sp = await searchParams
>   // parallel instead of sequential
>   const [category, products] = await Promise.all([
>     getCategory(sp.c),                                          // cached + tagged
>     getProducts(sp),                                            // cached per filter key
>   ])
>   return (
>     <>
>       <Grid products={products} />
>       <Suspense fallback={<PriceSkeleton />}><PersonalPrices /></Suspense>
>     </>
>   )
> }
> ```
>
> Move personalization (user, cart, currency from cookie) into small streamed or client parts so the shell stays cacheable; cache product data by tag with on-demand revalidation; put the CDN in front with `s-maxage` + `stale-while-revalidate`.
>
> **Common wrong answer:** Jumping straight to "add Redis" without measuring which layer is slow.
>
> **Learn it:** [[Caching CDNs and Shared Caches]] · [[System Design Observability]]

### Q13 · expert · How do you self-host Next.js on several instances behind Nginx? #level/senior

> [!success]- Answer
> **Short answer:** Build with `output: 'standalone'` into a small Docker image, run several instances behind Nginx (or a K8s Service/Ingress), configure a **shared cache handler** (e.g. Redis) so ISR and `revalidateTag` stay consistent across instances, serve `/_next/static` from a CDN with immutable caching, decide how image optimization runs, and pin a consistent build ID and Server Actions encryption key across instances.
>
> **Why:** By default each instance keeps its own cache on local disk/memory. Instance A revalidates, instance B keeps serving stale pages.
>
> ```js
> // next.config.js
> module.exports = {
>   output: 'standalone',
>   cacheHandler: require.resolve('./cache-handler.js'), // shared (e.g. Redis) cache
>   cacheMaxMemorySize: 0,                                // disable per-instance memory cache
>   generateBuildId: async () => process.env.GIT_SHA,     // same id on every instance
> }
> ```
>
> ```nginx
> location /_next/static/ {
>   proxy_pass http://next_upstream;
>   add_header Cache-Control "public, max-age=31536000, immutable";
> }
> location / {
>   proxy_pass http://next_upstream;
>   proxy_buffering off;            # let streamed responses flush
> }
> ```
>
> Other points: set `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` so actions work across instances and deploys; image optimization needs `sharp` and CPU (or use a CDN loader); health checks for the load balancer; graceful shutdown; keep old static assets during a rolling deploy so clients on the previous version don't 404 on chunks (version skew).
>
> **Common wrong answer:** "Just run `next start` on three servers." Caching and Server Actions break subtly.
>
> **Learn it:** [[Networking NGINX in Production]] · [[Caching In-Memory LRU vs Redis]]

### Q14 · expert · How do you migrate a large Pages Router app to the App Router? #level/senior

> [!success]- Answer
> **Short answer:** Incrementally: both routers run in one app, so move route by route. Start with a shared root layout and a low-risk leaf page, replace `getServerSideProps`/`getStaticProps` with data fetched in Server Components, move interactive parts into explicit client components, and compare RUM metrics before and after each step.
>
> **Why:** A big-bang rewrite blocks feature work and hides regressions.
>
> Plan:
> 1. **Upgrade first** to a Next version that supports both, fix deprecations, and get tests green.
> 2. **Shared pieces:** create `app/layout.tsx` that mirrors `_app`/`_document` (fonts, providers, `<html lang dir>`). Wrap providers that need client state in one `'use client'` component.
> 3. **Data layer:** extract data access into functions callable from both routers (`lib/jobs.ts`), so old and new pages share it.
> 4. **Migrate leaves:** a static page, then listing pages. A route must exist in only one router at a time.
> 5. **Translate concepts:** `getStaticProps` + `revalidate` → cached fetch with `revalidate`; `getServerSideProps` → dynamic Server Component; `useRouter` from `next/router` → `next/navigation` (`useRouter`, `usePathname`, `useSearchParams`); `next/head` → `metadata`/`generateMetadata`; API routes can stay or become route handlers.
> 6. **Watch out:** CSS-in-JS libraries that need registry setup for RSC (Emotion/MUI needs its App Router integration), client-only libraries used during SSR, and navigation between the two routers being a hard reload.
>
> **Common wrong answer:** "Mark everything `'use client'` and move the files." It works but throws away the benefits.
>
> **Learn it:** _No vault lesson yet._

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Next.js Basics]] · [[Front-end Interview - Next.js Intermediate]] · [[Front-end Interview - Next.js Senior]]
