---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: []
questions: 3
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [senior]
aliases: []
tags: [interview, front-end-interview, behavioral]
---

# Front-end Interview - Behavioral Senior

> [!abstract] What this covers
> Senior ownership: breaking down vague requirements (Hamrah Mechanic, Azki), mentoring (Azki) and balancing tech debt against features ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs. The skeletons have placeholders like [your project]: fill them with your own real stories.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer. Answer with STAR.

### Q6 · hard · Break down an ambiguous feature for us. #level/senior

> [!success]- Answer
> **Short answer:** First clarify the **goal and how success is measured**, then the constraints and unknowns. Cut a **thin end-to-end first slice** that delivers value, agree on **API contracts** early so frontend and backend can work in parallel, list the risks and spike the biggest one, and plan milestones that each ship something usable behind a flag.
>
> **What they're testing:** whether you can turn fog into a plan without waiting for a perfect spec. Hamrah Mechanic's posting says so directly: "break down ambiguous requirements… explain technical trade-offs".
>
> **Worked example: "Let couriers report delivery problems" (SnappBox-style):**
> 1. **Goal:** fewer support calls, faster resolution. Metric: support-ticket rate and time to resolve.
> 2. **Questions:** Which problem types? Photos? Offline? Who acts on the reports? Is there an SLA?
> 3. **Slice 1:** report a problem from a fixed list, with an optional note → stored → visible in the admin panel. Online only.
> 4. **Slice 2:** photo upload with compression. **Slice 3:** an offline queue with background sync. **Slice 4:** push notifications to dispatch.
> 5. **Contract:** `POST /deliveries/:id/issues {type, note, photos[]}` → `201 {issueId}`, with mocks (MSW) so the frontend starts right away.
> 6. **Risks:** uploads on bad networks → spike resumable uploads early.
> 7. **Rollout:** flag for one city → monitor → expand.
>
> **Red flags:** starting to code immediately; a giant design document with no slices; never asking questions.
>
> **Follow-ups:** "The deadline is cut in half?" → Cut scope, not quality. Ship slice 1 and say clearly what's deferred.
>
> **Learn it:** _No vault lesson yet._

### Q7 · hard · How have you mentored a junior developer? #level/senior

> [!success]- Answer
> **Short answer:** Give a concrete growth story: I paired with them, gave them **well-scoped tasks that stretched them**, used reviews to teach (explaining the why and linking resources), wrote down recurring answers, and gradually handed over ownership. Then name the measurable outcome: they shipped [X] on their own and now review others.
>
> **What they're testing:** leadership without the title. Azki lists "mentor junior developers" as a responsibility.
>
> **STAR outline:**
> - **S:** "[Junior] joined with [skill gap: async JS / testing / React state]."
> - **T:** "I was their onboarding buddy / tech lead."
> - **A:** "Weekly 1:1s with a learning goal. First tasks: [bug fixes in one area]. Pair programming on [first feature]. Reviews with 'why' comments and links. I let them present their work in [demo/guild]."
> - **R:** "In [3 months] they owned [feature] end to end, and their PRs went from [many review rounds] to [one]. We turned the notes into the team's onboarding doc."
>
> **Also mention:** adjusting to how each person learns, safe space for questions, not grabbing the keyboard, and celebrating progress in public.
>
> **Red flags:** "I just fix their code"; mentoring only by answering questions; condescension.
>
> **Learn it:** _No vault lesson yet._

### Q8 · hard · How do you balance tech debt against features? #level/senior

> [!success]- Answer
> **Short answer:** Make the debt **visible and tie it to cost** (bugs, incidents, slower delivery, onboarding time) so it competes fairly with features. Pay it down **continuously**: fix things you're already touching ("boy-scout rule"), reserve a fixed share of capacity, and bundle refactors with the features that benefit. Escalate the dangerous items (security, data loss, an unsupported framework) with data.
>
> **What they're testing:** whether you think like a product engineer, not a code purist.
>
> **Toolkit:**
> - A **debt register:** each item with impact, effort and owner. Review it during planning.
> - **Quantify:** "Every change to the checkout takes about 3 days instead of 1 because of [X]" or "this module causes 40% of our frontend errors."
> - **Opportunistic refactoring:** pay down the debt in the area a feature touches.
> - **Guard against new debt:** lint rules, boundaries, ADRs, a definition of done.
> - **Big items** (framework migration): an RFC, incremental strangler-fig migration, metrics.
>
> **Skeleton story:** "At [company], [module] was [problem]. I measured [cost], proposed [plan] to [PM/lead], and we reserved [20%] of two sprints for it. Afterwards [metric improved], and the next feature in that area took [less time]."
>
> **Red flags:** "Stop features for a quarter to rewrite"; or "debt never matters, we ship".
>
> **Learn it:** _No vault lesson yet._

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Behavioral Basics]] · [[Front-end Interview - Behavioral Intermediate]] · [[Front-end Interview - Behavioral Expert]]
