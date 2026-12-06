---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: []
questions: 5
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [mid, senior]
aliases: [SnappBox flashcards]
tags: [interview, front-end-interview, flashcards, snappbox]
---

# Front-end Interview - One-off SnappBox

> [!abstract] What this covers
> The topics only SnappBox asks for: Angular, migrating between frameworks, and AI (AI coding tools, LLM features, agents and MCP). See [[src 2026-12-06 jobinja frontend postings#SnappBox]].

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] Flashcard mode
> Read the card, answer out loud, then click **Flip**.

> [!question] Card 1 · Angular · medium #level/mid
> **Explain Angular's core ideas to an interviewer.**
>
>> [!success]- Flip
>> - **Components** (standalone by default in recent versions) with templates, directives (`@if`, `@for` control flow; `ngClass`) and pipes.
>> - **Dependency injection:** services are `@Injectable` and provided at root or component level. `inject()` is the modern alternative to constructor injection.
>> - **RxJS** observables for async streams (HTTP, forms, router events), and `async` pipe to subscribe and unsubscribe in templates.
>> - **Change detection:** historically zone.js patches async APIs and checks the tree. `OnPush` limits checks to input changes and events. **Signals** (`signal`, `computed`, `effect`) bring fine-grained reactivity, and newer versions support zoneless apps.
>> - Router, reactive forms, `HttpClient` with interceptors (good for auth tokens).
>>
>> **React comparison:** DI vs context/props, RxJS vs hooks + query libraries, template syntax vs JSX.

> [!question] Card 2 · Angular → React · expert #level/senior
> **How do you migrate a large Angular app to React (SnappBox names this explicitly)?**
>
>> [!success]- Flip
>> **Strangler fig pattern:** never a big-bang rewrite.
>> 1. **Shell:** both frameworks run side by side, either through route-level splitting (a shell that mounts Angular or React per route) or through micro-frontends with module federation.
>> 2. **Interop:** wrap React components as custom elements (web components) to use them inside Angular templates, or mount React into a host element from an Angular component (`createRoot(el).render(...)` in `ngAfterViewInit`, `unmount` in `ngOnDestroy`).
>> 3. **Share:** design tokens and CSS, the auth/session, the API client and types (generated from OpenAPI), and an event bus or shared store for cross-framework state.
>> 4. **Order:** new features go in React. Migrate leaf screens first, then shared layouts. Each move goes behind a feature flag.
>> 5. **Measure:** Web Vitals, error rates and bundle size per route, before and after each move.
>> 6. **Finish:** delete Angular code as you go, and track the % of routes migrated.
>>
>> **Risks to name:** two runtimes shipped together (bundle size), duplicated components drifting apart, and a team skills gap. Plan training and pairing.

> [!question] Card 3 · AI-assisted dev · medium #level/mid
> **How do you validate AI-generated code before merging it?**
>
>> [!success]- Flip
>> Review it the way you'd review a new junior's PR:
>> - **Correctness:** read the diff line by line. Check for invented APIs, wrong library versions and missing edge cases (empty, null, error, race).
>> - **Security:** injection, unsafe HTML, secrets in code, licenses of pasted code.
>> - **Tests:** ask for tests, then check that they really test the behavior and don't just mirror the implementation.
>> - **CI:** typecheck, lint and tests must pass. Don't merge code you can't explain.
>> - Where it helps: boilerplate, tests, migrations, codemods, exploring an unfamiliar codebase, first drafts of docs.

> [!question] Card 4 · LLM features · hard #level/senior
> **How do you add an LLM feature to a web app?**
>
>> [!success]- Flip
>> - **Server-side calls only.** The API key never reaches the browser. Use a route handler or BFF.
>> - **Stream** tokens to the client (SSE or a `ReadableStream` response) and render them as they arrive. Support **cancel** with `AbortController` end to end.
>> ```ts
>> const res = await fetch('/api/chat', { method: 'POST', body, signal });
>> const reader = res.body!.pipeThrough(new TextDecoderStream()).getReader();
>> for (let r = await reader.read(); !r.done; r = await reader.read()) append(r.value);
>> ```
>> - **Structured output:** ask for JSON and validate it with a schema (e.g. Zod), with retry and fallback.
>> - **UX states:** thinking, partial, done, error and rate-limited. Show where the content came from.
>> - **Safety:** prompt injection when user or web content reaches tools, logging without personal data, cost and rate limits per user.

> [!question] Card 5 · Agents & MCP · expert #level/senior
> **What are tool calling and the Model Context Protocol?**
>
>> [!success]- Flip
>> - **Tool calling:** you describe tools (name, description, JSON schema of the arguments). The model replies with a structured *tool call*. Your code runs it and sends the result back, and this loops until the model gives a final answer. That loop is an **agent**.
>> - **MCP (Model Context Protocol):** an open protocol that standardizes how applications expose **tools**, **resources** (readable data) and **prompts** to AI clients. You write an MCP *server* once, and any MCP-capable *client* (IDEs, chat apps, coding agents) can use it.
>> - **Frontend angle:** UIs for streaming tool calls and their results, confirmation steps before destructive tool calls, and showing the user what the agent did.

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - One-off Tapsell]] · [[Front-end Interview - One-off Azki]] · [[Front-end Interview - Architecture Expert]]
