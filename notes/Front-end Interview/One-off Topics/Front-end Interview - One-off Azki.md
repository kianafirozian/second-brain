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
levels: [junior, mid, senior]
aliases: [Azki flashcards]
tags: [interview, front-end-interview, flashcards, azki]
---

# Front-end Interview - One-off Azki

> [!abstract] What this covers
> The extras on Azki's preferred list: React Native, feature flags and A/B tests, headless CMSs, Storybook and Agile. Sentry/PostHog are on the Tapsell deck's observability card. See [[src 2026-12-06 jobinja frontend postings#Azki]].

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] Flashcard mode
> Read the card, answer out loud, then click **Flip**.

> [!question] Card 1 · React Native · hard #level/senior
> **What changes when you move from React web to React Native?**
>
>> [!success]- Flip
>> - **No DOM:** native primitives (`View`, `Text`, `Image`, `Pressable`, `FlatList`). All text must be inside `<Text>`.
>> - **Styling:** JS objects via `StyleSheet.create`. Flexbox everywhere with `flexDirection: 'column'` by default. No cascade, little inheritance.
>> - **Navigation:** a library (React Navigation, or Expo Router with file-based routes).
>> - **Architecture:** the "new architecture" (JSI, Fabric renderer, TurboModules) replaced the old async JSON bridge with direct JS↔native calls.
>> - **Expo:** managed builds (EAS), OTA updates and a large set of native modules. It's the default way to start.
>> - **Shared with web:** hooks, state libraries, React Query, TypeScript types and business logic, which is often a shared package in a monorepo.

> [!question] Card 2 · Experimentation · hard #level/senior
> **How do you implement feature flags and A/B tests well?**
>
>> [!success]- Flip
>> - **Evaluate on the server or edge** when the flag changes what renders, so users don't see a flicker of the wrong variant. Pass the result down as props or cookies.
>> - **Sticky bucketing:** hash a stable user ID so a user stays in the same group across sessions and devices.
>> - **Log an exposure event** when the user actually sees the variant, not when the flag is evaluated.
>> - **Agree before launch** on the primary metric, guardrail metrics (errors, Web Vitals) and the sample size, and don't stop the test early when it "looks significant".
>> - **Clean up:** every flag has an owner and an expiry date. Old flags become hidden branches in the code.
>> - Flags also enable **kill switches** and gradual rollouts.

> [!question] Card 3 · Headless CMS · medium #level/mid
> **How do you integrate a headless CMS (Sanity, Strapi, Contentful)?**
>
>> [!success]- Flip
>> - Content comes over an API (REST or GraphQL; Sanity has GROQ). Generate **TypeScript types** from the content model.
>> - Render with SSG/ISR for speed. A **webhook** from the CMS calls your revalidation endpoint (`revalidateTag`/`revalidatePath` in Next.js) so published edits show up quickly.
>> - **Draft/preview mode** lets editors see unpublished content, using a secret preview route that sets a cookie.
>> - Rich text renders through a serializer (portable text, etc.), never raw `innerHTML` without sanitizing it.
>> - Images go through the CMS's image CDN with sizes for responsive images.

> [!question] Card 4 · Storybook · medium #level/mid
> **What is component-driven development with Storybook?**
>
>> [!success]- Flip
>> - Build UI bottom-up in isolation: each **story** is one state of a component (`args`), so loading, empty, error and long-text states are all visible.
>> - Stories double as **documentation** (autodocs, controls), **interaction tests** (play functions), **a11y checks** (addon-a11y with axe) and **visual regression** tests (Chromatic or screenshot tests).
>> - Pair it with MSW to mock the network in stories for data-driven components.
>> - In a design system, Storybook is the catalog that designers and developers agree on.

> [!question] Card 5 · Agile · easy
> **Walk through the Scrum ceremonies and your part in them.**
>
>> [!success]- Flip
>> - **Sprint planning:** commit to a sprint goal and split stories into tasks. A senior flags risks and dependencies.
>> - **Daily stand-up:** short sync on progress and blockers. Take problem-solving offline.
>> - **Sprint review:** demo working software to stakeholders and collect feedback.
>> - **Retrospective:** what went well, what to change, and one or two actions with owners.
>> - **Backlog refinement:** clarify, estimate (story points or t-shirt sizes) and split stories so they're ready.
>> - Azki asks for this plus the ability to "explain technical concepts to non-technical stakeholders".

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - One-off Tapsell]] · [[Front-end Interview - One-off SnappBox]]
