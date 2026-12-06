---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[React Components and Props]]", "[[Caching TTL and Invalidation]]", "[[Caching HTTP Cache-Control]]", "[[Web Platform HTTP Headers]]"]
questions: 4
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [mid]
aliases: []
tags: [interview, front-end-interview, nextjs]
---

# Front-end Interview - Next.js Intermediate

> [!abstract] What this covers
> Day-to-day App Router decisions: where the client boundary goes, how fetching and caching work, SEO metadata, and route handlers vs middleware. Hamrah Mechanic asks you to "make technical decisions about rendering, data fetching, and caching in Next.js"; Azki and SnappShop ask for deep Next.js ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified. Next.js caching changed in v15 and again in v16; confirm against the docs for the version in use.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q4 · medium · When do you add `'use client'`? #level/mid

> [!success]- Answer
> **Short answer:** When a component needs state, effects, event handlers, refs, context or browser APIs. Put the directive as low in the tree as you can, so the rest of the page stays a Server Component and ships no JS.
>
> **Why:** `'use client'` marks a *boundary*: that file and everything it imports become part of the client bundle. Server Components can render Client Components and pass them serializable props, including other server-rendered JSX as `children`.
>
> ```tsx
> // app/jobs/[id]/page.tsx — Server Component (default)
> import { SaveButton } from './save-button'
>
> export default async function JobPage({ params }) {
>   const { id } = await params            // params is async in recent versions
>   const job = await getJob(id)           // runs on the server, no API round trip
>   return (
>     <article>
>       <h1>{job.title}</h1>
>       <div dangerouslySetInnerHTML={{ __html: job.safeHtml }} />
>       <SaveButton jobId={job.id} />      {/* small client island */}
>     </article>
>   )
> }
>
> // app/jobs/[id]/save-button.tsx
> 'use client'
> import { useState } from 'react'
> export function SaveButton({ jobId }: { jobId: string }) {
>   const [saved, setSaved] = useState(false)
>   return <button onClick={() => setSaved(s => !s)}>{saved ? 'Saved' : 'Save'}</button>
> }
> ```
>
> Patterns: wrap providers (theme, React Query) in one small client `Providers` component; pass Server Components as `children` into client wrappers instead of importing them; use the `server-only` package to make server code fail loudly if imported into the client.
>
> **Common wrong answer:** Putting `'use client'` on the root layout "to make things work". The whole app becomes client-side.
>
> **Follow-ups:** "Can a client component import a server component?" → Not directly; pass it in as `children` or a prop.
>
> **Learn it:** [[React Components and Props]]

### Q5 · medium · How do data fetching and caching work in the App Router today? #level/mid

> [!success]- Answer
> **Short answer:** Fetch in Server Components with `async`/`await`. Since Next 15, `fetch` responses are **not** cached by default and GET route handlers aren't either; you opt in with `fetch(url, { cache: 'force-cache' })` or `{ next: { revalidate: 60, tags: ['jobs'] } }`. Next 16 adds Cache Components with the `'use cache'` directive (enabled by config) to cache functions and components explicitly. Always check which version the company runs.
>
> **Why:** Next 13–14 cached aggressively by default, which surprised many teams, so the defaults were reversed.
>
> ```ts
> // opt in to caching one request, tagged for later invalidation
> const jobs = await fetch('https://api.example.com/jobs', {
>   next: { revalidate: 300, tags: ['jobs'] },
> }).then(r => r.json())
>
> // non-fetch data (DB, SDK): React's cache() dedupes within one request
> import { cache } from 'react'
> export const getUser = cache(async (id: string) => db.user.find(id))
>
> // Next 16 Cache Components style (when enabled)
> async function getCategories() {
>   'use cache'
>   // cacheLife / cacheTag can set lifetime and tags
>   return db.category.findMany()
> }
> ```
>
> Layers to name: request memoization (same fetch in one render runs once), the data cache (persisted fetch results), the full route cache (prerendered HTML/RSC payload of static routes), and the client router cache (RSC payloads kept in the browser during navigation).
>
> **Common wrong answer:** Describing the Next 14 defaults ("everything is cached unless you opt out") as current behaviour.
>
> **Follow-ups:** "How do you run independent fetches in parallel?" → Start them together and `await Promise.all`, or split into Suspense boundaries.
>
> **Learn it:** [[Caching TTL and Invalidation]] · [[Caching HTTP Cache-Control]]

### Q6 · medium · How do you set SEO metadata for dynamic routes? #level/mid

> [!success]- Answer
> **Short answer:** Export `generateMetadata` (it can be `async` and read params) from the page or layout, and use `generateStaticParams` to prebuild known slugs. Add `sitemap.ts`, `robots.ts`, Open Graph images, canonical URLs and JSON-LD for products or job postings.
>
> **Why:**
>
> ```tsx
> // app/products/[slug]/page.tsx
> import type { Metadata } from 'next'
>
> export async function generateStaticParams() {
>   const top = await getTopProducts()               // prebuild popular pages
>   return top.map(p => ({ slug: p.slug }))
> }
>
> export async function generateMetadata({ params }): Promise<Metadata> {
>   const { slug } = await params
>   const p = await getProduct(slug)                 // deduped with the page's fetch
>   return {
>     title: `${p.name} | Shop`,
>     description: p.summary,
>     alternates: { canonical: `/products/${slug}` },
>     openGraph: { images: [p.image] },
>   }
> }
>
> export default async function Page({ params }) {
>   const { slug } = await params
>   const p = await getProduct(slug)
>   return (
>     <>
>       <script type="application/ld+json"
>         dangerouslySetInnerHTML={{ __html: JSON.stringify({ '@context': 'https://schema.org', '@type': 'Product', name: p.name }) }} />
>       {/* ... */}
>     </>
>   )
> }
> ```
>
> Static `metadata` objects work for fixed pages; layouts merge with children. For RTL Persian sites, set `lang="fa" dir="rtl"` on `<html>` in the root layout.
>
> **Follow-ups:** "What about slugs not returned by `generateStaticParams`?" → By default they render on demand and get cached (`dynamicParams`); set it to `false` to 404 them.
>
> **Learn it:** _No vault lesson yet._

### Q7 · medium · What are route handlers and middleware used for? #level/mid

> [!success]- Answer
> **Short answer:** Route handlers (`app/**/route.ts`) are HTTP endpoints you write with the Web `Request`/`Response` API: webhooks, BFF proxies, file downloads. Middleware (`middleware.ts`, renamed `proxy.ts` in Next 16) runs *before* a route matches, for redirects, rewrites, header changes, locale detection and optimistic auth checks. Keep it light: it runs on every matching request.
>
> **Why:**
>
> ```ts
> // app/api/webhooks/cms/route.ts
> import { revalidateTag } from 'next/cache'
> export async function POST(req: Request) {
>   if (req.headers.get('x-secret') !== process.env.CMS_SECRET) {
>     return new Response('Unauthorized', { status: 401 })
>   }
>   revalidateTag('products')
>   return Response.json({ ok: true })
> }
>
> // middleware.ts (proxy.ts in Next 16)
> import { NextResponse, type NextRequest } from 'next/server'
> export function middleware(req: NextRequest) {
>   if (!req.cookies.has('session') && req.nextUrl.pathname.startsWith('/account')) {
>     return NextResponse.redirect(new URL('/login', req.url))
>   }
> }
> export const config = { matcher: ['/account/:path*'] }
> ```
>
> Don't do heavy work (DB queries) in middleware, and don't treat it as your only auth check; verify again where the data is read.
>
> **Common wrong answer:** Calling your own route handlers from Server Components (`fetch('/api/jobs')`). Call the data function directly; the HTTP hop adds latency and breaks during build.
>
> **Learn it:** [[Web Platform HTTP Headers]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Next.js Basics]] · [[Front-end Interview - Next.js Senior]] · [[Front-end Interview - Next.js Expert]]
