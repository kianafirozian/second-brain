---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Caching TTL and Invalidation]]", "[[React Suspense and Error Boundaries]]", "[[Auth Concepts Sessions and Cookies]]", "[[Auth Concepts Token Storage and XSS]]"]
questions: 4
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [senior]
aliases: []
tags: [interview, front-end-interview, nextjs]
---

# Front-end Interview - Next.js Senior

> [!abstract] What this covers
> The trade-offs a senior owns in a Next.js app: revalidation strategy, streaming, where auth checks belong, and keeping the client bundle small. Azki, SnappShop and Hamrah Mechanic ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q8 · hard · Time-based vs on-demand revalidation? #level/senior

> [!success]- Answer
> **Short answer:** Time-based (`revalidate: 60`) regenerates cached data or pages at most once per interval, using stale-while-revalidate: the first request after expiry still gets the old version and triggers a background refresh. On-demand calls `revalidateTag('products')` or `revalidatePath('/products/1')` from a webhook, Server Action or route handler, so content updates right after it changes.
>
> **Why:** Time-based is simple but always either too stale or too frequent. On-demand is precise but needs a trigger for every change.
>
> ```ts
> // tag the data when you fetch it
> await fetch(`${API}/products/${id}`, { next: { tags: ['products', `product:${id}`] } })
>
> // after an admin edits a product (Server Action)
> 'use server'
> import { revalidateTag } from 'next/cache'
> export async function updateProduct(id: string, data: FormData) {
>   await api.products.update(id, data)
>   revalidateTag(`product:${id}`)   // just this product
>   revalidateTag('products')        // and the listings that include it
> }
> ```
>
> A good answer combines both: tags for precise updates, plus a long time-based fallback in case a webhook is missed. Recent versions also added `updateTag` / read-your-own-writes helpers and a profile argument to `revalidateTag`; check the version. With several self-hosted instances, the cache must be shared (custom cache handler) or each instance revalidates separately.
>
> **Common wrong answer:** Setting `revalidate: 1` everywhere. That's SSR with extra steps.
>
> **Follow-ups:** "Price changes every minute but the description rarely does?" → Cache the page, stream or client-fetch the price separately.
>
> **Learn it:** [[Caching TTL and Invalidation]]

### Q9 · hard · How does streaming work, and what does it buy you? #level/senior

> [!success]- Answer
> **Short answer:** With `loading.tsx` or `<Suspense>` boundaries, the server sends the layout and fast parts of the page immediately, then streams each slow section's HTML into the same response as its data resolves. You get a faster TTFB and first paint, and the page isn't held hostage by its slowest query.
>
> **Why:** Without streaming, SSR waits for *all* data before sending any HTML.
>
> ```tsx
> // app/products/[slug]/page.tsx
> import { Suspense } from 'react'
>
> export default async function Page({ params }) {
>   const { slug } = await params
>   const product = await getProduct(slug)            // fast, needed for LCP
>   return (
>     <>
>       <ProductHero product={product} />
>       <Suspense fallback={<ReviewsSkeleton />}>
>         <Reviews slug={slug} />                      {/* slow: streams later */}
>       </Suspense>
>       <Suspense fallback={<RecsSkeleton />}>
>         <Recommendations slug={slug} />              {/* personalised: streams later */}
>       </Suspense>
>     </>
>   )
> }
> ```
>
> Design boundaries around *what the user needs first*: keep the LCP element outside Suspense, make skeletons the same size as the real content (no CLS), and don't put a boundary around every tiny piece (too many spinners). Partial Prerendering (PPR) takes this further: a static shell served from the CDN with dynamic holes streamed in; in Next 16 this comes through Cache Components.
>
> **Common wrong answer:** "Streaming means the page loads in chunks over WebSockets." It's one HTTP response sent progressively.
>
> **Learn it:** [[React Suspense and Error Boundaries]]

### Q10 · hard · Where should you check auth in a Next.js app? #level/senior

> [!success]- Answer
> **Short answer:** Use middleware/proxy only for an *optimistic* check (is there a session cookie? redirect to login). Do the *real* check next to the data: in the Server Component, Server Action or route handler that reads or writes it, through a shared data-access layer. Keep sessions in `httpOnly`, `Secure`, `SameSite` cookies, and never treat hiding UI as authorization.
>
> **Why:** Middleware can be skipped by routing quirks and only sees the request, not the resource. Server Actions are public HTTP endpoints, so each one must verify the user itself.
>
> ```ts
> // lib/dal.ts — data access layer
> import 'server-only'
> import { cache } from 'react'
> import { cookies } from 'next/headers'
>
> export const getSession = cache(async () => {
>   const token = (await cookies()).get('session')?.value
>   return token ? verifySession(token) : null      // verify signature / look up session
> })
>
> export async function getOrder(id: string) {
>   const s = await getSession()
>   if (!s) throw new Error('Unauthenticated')
>   const order = await db.order.find(id)
>   if (order.userId !== s.userId) throw new Error('Forbidden')  // authorization, not just authn
>   return order
> }
> ```
>
> Return DTOs, not raw DB rows, so secrets never reach client components. Mention CSRF: Server Actions only accept POST and Next checks the Origin header, but custom route handlers need their own protection.
>
> **Common wrong answer:** "Middleware protects the routes, so we're done."
>
> **Learn it:** [[Auth Concepts Sessions and Cookies]] · [[Auth Concepts Token Storage and XSS]]

### Q11 · hard · How do you shrink the client JS bundle? #level/senior

> [!success]- Answer
> **Short answer:** Keep components on the server, push `'use client'` to the leaves, `next/dynamic` heavy widgets (maps, editors, charts), check `@next/bundle-analyzer`, avoid importing barrel files into client code, replace heavy libraries, and load third-party scripts with `next/script` `strategy="lazyOnload"` or move them off the main thread.
>
> **Why:** On low-end Android phones, JS parse and execution cost dominates INP and time to interactive.
>
> ```tsx
> import dynamic from 'next/dynamic'
>
> // only loads when rendered, never on the server
> const CourierMap = dynamic(() => import('./courier-map'), {
>   ssr: false,
>   loading: () => <div style={{ height: 320 }} />,   // reserve space
> })
>
> // tree-shake: import the function, not the whole library
> import { format } from 'date-fns/format'   // not: import * as dfns from 'date-fns'
> ```
>
> Checklist: run the analyzer and look for duplicates (two versions of one lib), moment/lodash-style full imports, icon libraries imported whole, polyfills you don't need, and big JSON or translations shipped to the client. Set `optimizePackageImports` for libraries with big barrels. Measure with field INP, not just bundle size.
>
> **Common wrong answer:** "Turn on minification." It's already on; the problem is *what* you ship.
>
> **Learn it:** _No vault lesson yet._

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Next.js Basics]] · [[Front-end Interview - Next.js Intermediate]] · [[Front-end Interview - Next.js Expert]]
