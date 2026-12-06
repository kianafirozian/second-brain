---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Caching Patterns]]", "[[Caching TTL and Invalidation]]"]
questions: 3
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [mid]
aliases: []
tags: [interview, front-end-interview, pwa]
---

# Front-end Interview - PWA Intermediate

> [!abstract] What this covers
> The service worker lifecycle, caching strategies, and Workbox. SnappBox, SnappShop and Hamrah Mechanic ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q3 · medium · Explain the service worker lifecycle. #level/mid

> [!success]- Answer
> **Short answer:** Register → **install** (precache the app shell) → **waiting** (while pages controlled by the old worker are still open) → **activate** (delete old caches) → controls fetches for pages in its scope. A changed `sw.js` (byte-different) starts this again. `self.skipWaiting()` and `clients.claim()` skip the waiting step, but then old pages can end up running against new cached assets.
>
> **Why:** The waiting step exists so one tab never runs two versions of your app at once.
>
> ```js
> const VERSION = 'v42'
> const SHELL = `shell-${VERSION}`
>
> self.addEventListener('install', (event) => {
>   event.waitUntil(
>     caches.open(SHELL).then(c => c.addAll(['/', '/app.css', '/app.js', '/offline.html']))
>   )
>   // self.skipWaiting()   // only if old pages can safely use the new worker
> })
>
> self.addEventListener('activate', (event) => {
>   event.waitUntil((async () => {
>     const keys = await caches.keys()
>     await Promise.all(keys.filter(k => k.startsWith('shell-') && k !== SHELL).map(k => caches.delete(k)))
>     // await self.clients.claim() // take control of already-open pages now
>   })())
> })
> ```
>
> Notes: the browser checks for an updated `sw.js` on navigation (and at least every 24 hours), bypassing the HTTP cache for the script by default, but still serve `sw.js` with `no-cache`. A refresh doesn't activate a waiting worker if the same tab stays open; all controlled tabs must close (or you call `skipWaiting`).
>
> **Common wrong answer:** "Deploying a new `sw.js` updates users immediately."
>
> **Learn it:** _No vault lesson yet._

### Q4 · medium · Cache-first vs network-first vs stale-while-revalidate: when do you use each? #level/mid

> [!success]- Answer
> **Short answer:** **Cache-first** for versioned static assets and fonts (fast, they never change under the same URL). **Network-first** for HTML and API data that must be fresh, with the cache as an offline fallback (and a timeout so a slow network falls back quickly). **Stale-while-revalidate** for things that may be a little old (avatars, category lists, non-critical JSON): answer from cache instantly and update the cache in the background. Never cache personal or sensitive responses carelessly.
>
> **Why:**
>
> ```js
> // stale-while-revalidate, by hand
> async function staleWhileRevalidate(request) {
>   const cache = await caches.open('swr-v1')
>   const cached = await cache.match(request)
>   const network = fetch(request).then(res => {
>     if (res.ok) cache.put(request, res.clone())   // a Response body can be read once
>     return res
>   }).catch(() => cached)
>   return cached || network
> }
>
> // network-first with a timeout
> async function networkFirst(request, ms = 3000) {
>   const cache = await caches.open('pages-v1')
>   try {
>     const res = await Promise.race([
>       fetch(request),
>       new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), ms)),
>     ])
>     cache.put(request, res.clone())
>     return res
>   } catch {
>     return (await cache.match(request)) || caches.match('/offline.html')
>   }
> }
> ```
>
> Others: *cache-only* (precached shell) and *network-only* (payments, auth, POST requests; the Cache API only stores GET). Decide per route, not one strategy for the whole app.
>
> **Common wrong answer:** Cache-first for `index.html`. Users never see the new deploy.
>
> **Learn it:** [[Caching Patterns]] · [[Caching TTL and Invalidation]]

### Q5 · medium · What does Workbox give you? #level/mid

> [!success]- Answer
> **Short answer:** Workbox is Google's library for service workers. It generates a precache manifest from your build output (with revision hashes), gives you routing plus ready-made strategies in a few lines, and adds plugins for cache expiration, background sync, broadcast updates and navigation preload. You stop hand-writing fetch handlers and cache cleanup.
>
> **Why:**
>
> ```js
> // sw.js (built with workbox-build, vite-plugin-pwa, or a Next.js PWA plugin)
> import { precacheAndRoute, cleanupOutdatedCaches } from 'workbox-precaching'
> import { registerRoute, NavigationRoute } from 'workbox-routing'
> import { CacheFirst, NetworkFirst, StaleWhileRevalidate } from 'workbox-strategies'
> import { ExpirationPlugin } from 'workbox-expiration'
> import { BackgroundSyncPlugin } from 'workbox-background-sync'
>
> precacheAndRoute(self.__WB_MANIFEST)   // injected at build: [{ url, revision }]
> cleanupOutdatedCaches()
>
> registerRoute(({ request }) => request.destination === 'image',
>   new CacheFirst({ cacheName: 'img', plugins: [new ExpirationPlugin({ maxEntries: 200, maxAgeSeconds: 30 * 86400 })] }))
>
> registerRoute(({ url }) => url.pathname.startsWith('/api/catalog'),
>   new StaleWhileRevalidate({ cacheName: 'catalog' }))
>
> registerRoute(new NavigationRoute(new NetworkFirst({ cacheName: 'pages', networkTimeoutSeconds: 3 })))
>
> registerRoute(({ url }) => url.pathname === '/api/orders/status',
>   new NetworkFirst({ plugins: [new BackgroundSyncPlugin('status-queue', { maxRetentionTime: 24 * 60 })] }),
>   'POST')
> ```
>
> On the page side, `workbox-window` helps you detect a waiting worker and show an "update available" prompt. In Vite projects, `vite-plugin-pwa` wraps Workbox.
>
> **Learn it:** [[Caching Patterns]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - PWA Basics]] · [[Front-end Interview - PWA Senior]] · [[Front-end Interview - PWA Expert]]
