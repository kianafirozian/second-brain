---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Project Architectures Monorepo vs Polyrepo]]"]
questions: 1
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [junior]
aliases: []
tags: [interview, front-end-interview, architecture]
---

# Front-end Interview - Architecture Basics

> [!abstract] What this covers
> The first architecture question when the job goes beyond one app: monorepo or polyrepo. SnappBox (Nx, shared libraries), Azki (Nx/Turborepo) and Tapsell (monorepos) all ask about it ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q1 · easy · Monorepo vs polyrepo: what are the trade-offs?

> [!success]- Answer
> **Short answer:** A **monorepo** holds many apps and packages in one repository: you can change several of them in one commit, share code and tooling easily and keep one version of each dependency. It needs build caching, "affected" builds and boundary rules to stay fast and clean. A **polyrepo** gives each project its own repository: clear ownership and independent pipelines, but changes across repos, version drift and duplicated tooling hurt.
>
> **Why:** The real question is how often your code changes cross project boundaries. SnappBox has several apps (customer, courier, admin) sharing a UI kit and API client, which is the textbook case for a monorepo.
>
> ```text
> repo/
> ├─ apps/
> │  ├─ customer-web/      # Next.js
> │  └─ admin/             # React + Vite
> ├─ packages/
> │  ├─ ui/                # design-system components
> │  ├─ api-client/        # typed fetch layer
> │  └─ config/            # eslint, tsconfig, tailwind presets
> ├─ nx.json | turbo.json
> └─ pnpm-workspace.yaml
> ```
>
> | | Monorepo | Polyrepo |
> |---|---|---|
> | Change across projects | one PR | several PRs plus releases |
> | Shared code | import directly | publish and version packages |
> | CI | needs caching and affected-only builds | simple per repo |
> | Ownership | needs CODEOWNERS and boundaries | natural |
> | Dependency versions | one policy | drift |
>
> **Common wrong answer:** "Monorepo means monolith." A monorepo can hold independently deployed apps. It's about where the code lives, not how it's deployed.
>
> **Follow-ups:** "What tooling does a monorepo need?" → A workspace package manager (pnpm or npm workspaces), a task runner with caching (Nx or Turborepo) and CODEOWNERS.
>
> **Learn it:** [[Project Architectures Monorepo vs Polyrepo]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Architecture Intermediate]] · [[Front-end Interview - Architecture Senior]] · [[Front-end Interview - Architecture Expert]]
