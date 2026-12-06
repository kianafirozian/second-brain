---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Web Platform HTTP Headers]]", "[[JavaScript Prototypes and Classes]]"]
questions: 10
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [mid, senior]
aliases: [Tapsell flashcards]
tags: [interview, front-end-interview, flashcards, tapsell]
---

# Front-end Interview - One-off Tapsell

> [!abstract] What this covers
> The topics only Tapsell asks for. The role builds ad SDKs that run inside other people's sites and apps, built with vanilla JS and SolidJS, so the cards cover iframes, shadow DOM, webviews, bundle budgets, SolidJS, Vue and infra basics. See [[src 2026-12-06 jobinja frontend postings#Tapsell]].

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] Flashcard mode
> These cards don't belong to a shared category, so they use a different format: read the card, answer out loud, then click **Flip**.

> [!question] Card 1 · Third-party SDKs · hard #level/senior
> **Iframe or Shadow DOM for an ad SDK embedded in someone else's site?**
>
>> [!success]- Flip
>> **Iframe:** full isolation. It gets its own JS realm, globals and CSS, and a cross-origin iframe can't read the host page (or be read by it). The costs: more memory and a new document per ad, communication only through `postMessage`, sizing that has to be negotiated (the host must resize it), and the host can block it with CSP `frame-src`. Use the `sandbox` attribute to limit what the creative can do (`allow-scripts allow-popups-to-escape-sandbox`, etc.).
>>
>> **Shadow DOM:** CSS isolation only. Host styles don't leak in (apart from inherited properties like `font` and `color`, and CSS custom properties), and your styles don't leak out. JS is **shared**: you run in the host's realm, so if the host monkey-patched `Array.prototype` or `fetch`, you get the patched versions.
>>
>> **Common pattern:** a tiny loader script in the host page, which measures the slot, handles viewability and talks to the network, and renders the creative inside a sandboxed iframe. Shadow DOM is used for lightweight UI (a close button, a badge) that must sit in the host's layout.
>>
>> **Follow-ups:** "Can the host still break the shadow DOM?" → Yes. JS can reach an open shadow root, and inherited styles still apply, so reset them with `:host { all: initial }`.

> [!question] Card 2 · Third-party SDKs · expert #level/senior
> **How do you protect an SDK from a hostile or messy host page?**
>
>> [!success]- Flip
>> - **Keep native references early,** before the host can patch them: `const { fetch, JSON, Promise } = window; const push = Array.prototype.push;`. An iframe's realm (`iframe.contentWindow.fetch`) gives you a guaranteed clean copy.
>> - **Leave no globals behind,** or one namespaced global (`window.__tapsell`). Never extend built-in prototypes yourself.
>> - **Isolate styles:** shadow root plus `:host { all: initial }` and explicit fonts. Never rely on the host's reset.
>> - **Wrap every entry point** in try/catch and report your own errors to your own endpoint, so an SDK error never breaks the host page.
>> - **Verify origins on every message,** and treat all host input (config, data attributes) as untrusted.
>> - **Load idempotently,** so including the script twice doesn't run it twice.
>> - Load with `async` and keep the main-thread work in the loader under a few ms. You are a guest on their performance budget.
>>
>> **Learn it:** [[JavaScript Prototypes and Classes]]

> [!question] Card 3 · Third-party SDKs · hard #level/senior
> **How do you keep an SDK inside a bundle-size budget?**
>
>> [!success]- Flip
>> - **Pick the runtime carefully:** vanilla JS, or a tiny reactive library like SolidJS, which compiles to direct DOM updates. A full React runtime is usually too big for embedded ad code.
>> - **Split the bundle:** a small loader that is always loaded, plus lazily loaded chunks for rare features (video player, playable ads, debug UI).
>> - **Enforce it in CI:** `size-limit` (or a custom check on gzip/brotli size) fails the PR when the budget is exceeded. Look at the bundle visualizer (`rollup-plugin-visualizer` with Vite) on every growth.
>> - **Choose the target with care:** each lowered `build.target` brings transpilation and polyfills. Base the target on the real user-agent spread and polyfill only what you need.
>> - Avoid dependencies you can write in 20 lines, and avoid ones that pull in polyfills as side effects.

> [!question] Card 4 · Third-party SDKs · hard #level/senior
> **How do an SDK iframe and its host communicate safely?**
>
>> [!success]- Flip
>> ```js
>> // host side → iframe
>> frame.contentWindow.postMessage({ v: 1, type: 'init', id: 'r1', payload: cfg }, 'https://ads.example');
>> // receiving side
>> addEventListener('message', (e) => {
>>   if (e.origin !== 'https://host.example' || e.source !== parent) return; // check both
>>   const msg = e.data;
>>   if (msg?.v !== 1) return;                // versioned protocol
>>   // handle msg.type, reply with the same msg.id
>> });
>> ```
>> - Never post with `'*'` when the data is sensitive. Always pass an explicit `targetOrigin`.
>> - Use request/response IDs and timeouts so a missing reply doesn't hang the code waiting for it.
>> - `MessageChannel` gives a private port pair after the handshake, so other frames can't listen in.
>> - Messages are structured-cloned: no functions or DOM nodes.

> [!question] Card 5 · Legacy webviews · expert #level/senior
> **How do you support old Android WebViews?**
>
>> [!success]- Flip
>> Since Android 5, the System WebView updates through Google Play, but many devices still run outdated or vendor-modified versions, and some apps embed their own engine. Steps:
>> 1. **Measure:** log the WebView/Chrome version from the user agent and build a support matrix from real traffic.
>> 2. **Build:** set the Vite/esbuild `build.target` to match. Add only the polyfills you need (or load them conditionally).
>> 3. **CSS:** guard newer features with `@supports` (flex `gap`, `aspect-ratio`, `:has()`, container queries) and provide fallbacks.
>> 4. **Test** on real low-end devices or device farms, not only Chrome DevTools emulation.
>> 5. **Monitor** JS errors grouped by WebView version.
>>
>> Webview gotchas: `window.open` and popups behave differently, the native app controls cookies and storage, and the app can turn JS bridges on or off.

> [!question] Card 6 · SolidJS · hard #level/senior
> **How is SolidJS's reactivity different from React's?**
>
>> [!success]- Flip
>> - **The component runs once.** It's a setup function, not a render function. There is no virtual DOM and no re-rendering.
>> - **Signals track who reads them.** When a signal changes, only the effects and DOM bindings that read it update.
>> ```jsx
>> const [count, setCount] = createSignal(0);
>> const double = createMemo(() => count() * 2);   // derived
>> createEffect(() => console.log(count()));        // re-runs on change
>> return <button onClick={() => setCount(c => c + 1)}>{double()}</button>;
>> ```
>> - **Classic trap:** destructuring props (`const { name } = props`) reads them once and breaks reactivity. Use `props.name` or `splitProps`.
>> - Control flow uses components (`<Show>`, `<For>`) so updates stay fine-grained.
>> - Why Tapsell uses it: small runtime, fast updates, good for a bundle-size budget.
>>
>> **Learn it:** see the "signal system" exercise in [[Front-end Interview - Live Coding Expert]].

> [!question] Card 7 · Ad-tech · hard #level/senior
> **How do you measure whether an ad was viewable?**
>
>> [!success]- Flip
>> - Use `IntersectionObserver` with thresholds such as `[0, 0.5, 1]`. When the ratio reaches ≥ 0.5, start a timer, and cancel it when the ratio drops.
>> - The common industry definition (MRC/IAB) is **50% of the ad's pixels in view for 1 continuous second** for display ads, and **2 seconds** for video.
>> - Pause the timer when the tab is hidden (`visibilitychange`).
>> - Inside a cross-origin iframe, IntersectionObserver still reports intersection with the top-level viewport (Chromium-based browsers do this), but test the browsers you support.
>> - Send the impression event with `navigator.sendBeacon` so it survives the page unloading.

> [!question] Card 8 · Vue · medium #level/mid
> **You know React. How does Vue differ?**
>
>> [!success]- Flip
>> - **Reactivity:** Proxy-based `ref()` and `reactive()`. Vue tracks dependencies automatically, so you write no dependency arrays or `useMemo`, and `computed()` caches derived values.
>> - **Components:** single-file components (`<template>`, `<script setup>`, `<style scoped>`). Templates compile to optimized render functions.
>> - **Composition API** is close to hooks, but the setup runs **once** per component, not on every render.
>> - Two-way binding with `v-model`, directives (`v-if`, `v-for`), and Pinia for state.

> [!question] Card 9 · Infra basics · medium #level/mid
> **Docker and Kubernetes: what should a frontend engineer know?**
>
>> [!success]- Flip
>> - **Docker:** multi-stage builds (build stage with dev dependencies, slim runtime stage), `.dockerignore`, non-root user, `HEALTHCHECK`, and config through env vars at runtime.
>> - **Kubernetes:** a Deployment manages your replicas (pods), a Service gives them a stable address, Ingress routes HTTP traffic from outside, ConfigMaps and Secrets hold configuration, readiness probes control traffic and liveness probes control restarts.
>> - **Debugging a broken deploy:** `kubectl get pods`, `kubectl describe pod`, `kubectl logs`, and check the image tag and env.
>> - Tapsell lists GitLab CI/CD + Docker as nice-to-have and Kubernetes as "basic familiarity".

> [!question] Card 10 · Observability · hard #level/senior
> **Grafana and Kibana: what do they do for a frontend? (Azki also asks about Sentry and PostHog.)**
>
>> [!success]- Flip
>> - **Kibana** is the UI for Elasticsearch: search frontend and backend logs, build dashboards. **Grafana** builds dashboards and alerts over metrics (Prometheus, Loki, etc.).
>> - For an SDK, send your own telemetry (load time, errors, render success rate, per WebView version), sampled to control cost, and alert on error spikes after a release.
>> - **Sentry** tracks errors with source maps and releases. **PostHog** covers product analytics, funnels, feature flags and session replay.
>> - Scrub personal data, and tie frontend errors to backend traces with a request ID.
>>
>> **Learn it:** [[System Design Observability]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - One-off SnappBox]] · [[Front-end Interview - One-off Azki]]
