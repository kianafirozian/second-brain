---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Git Branching and Merging]]", "[[Git Rebase]]", "[[Git Remotes]]", "[[Git Workflows and Commit Messages]]"]
questions: 2
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [junior]
aliases: []
tags: [interview, front-end-interview, git-and-ci-cd]
---

# Front-end Interview - Git and CI-CD Basics

> [!abstract] What this covers
> Git basics every one of the five postings asks for ("mastery of Git and collaborative workflows" at Azki, "proficiency with Git and team development workflows" at Tapsell) ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q1 · easy · `git merge` vs `git rebase`?

> [!success]- Answer
> **Short answer:** `merge` joins two histories and adds a merge commit, so the history stays exactly as it happened. `rebase` replays your commits on top of another base, which gives a linear history but creates **new commits** with new hashes. Rebase your own local or feature branch freely. Don't rebase shared branches without agreement, and push with `--force-with-lease` after rebasing.
>
> **Why:**
>
> ```bash
> # update a feature branch with main
> git switch feature
> git fetch origin
> git rebase origin/main        # linear: your commits now sit after main's
> # conflicts? fix, then
> git add <files> && git rebase --continue
> git push --force-with-lease   # refuses if someone else pushed meanwhile
>
> # alternative: keep history as-is
> git merge origin/main
> ```
>
> Teams often combine the two: rebase locally to tidy up, then **squash-merge** PRs into main so there's one commit per PR. `git rebase -i` lets you reorder, squash and reword commits before review, but it's interactive, so not for scripted environments. `git pull --rebase` avoids pointless merge commits when updating.
>
> **Common wrong answer:** "Rebase is dangerous, never use it." It's safe on branches only you work on. The danger is rewriting history others have already pulled.
>
> **Follow-ups:** "`--force` vs `--force-with-lease`?" → The lease version fails if the remote moved since you last fetched, so you don't wipe out a teammate's push.
>
> **Learn it:** [[Git Branching and Merging]] · [[Git Rebase]] · [[Git Remotes]]

### Q2 · easy · Describe a branching workflow you've used.

> [!success]- Answer
> **Short answer:** Most product teams use **trunk-based development** with short-lived feature branches: a PR into `main`, required review and CI checks, squash-merge, and **feature flags** for unfinished work so `main` is always deployable. **GitFlow** (develop, release and hotfix branches) suits products with versioned releases, like mobile apps or SDKs. Say which one you used and *why it fit*.
>
> **Why:** The interviewer wants to hear about the trade-offs and your habits, not a diagram:
> - Short branches (merged within a day or two) mean fewer conflicts and faster feedback.
> - Conventional commit messages (`feat(cart): …`) enable automated changelogs.
> - Protected `main`: required checks (lint, typecheck, test, build) and at least one approval.
> - Preview deploys per PR for design and product review.
> - Hotfix path: branch from main (or the release tag), fix, deploy and cherry-pick if needed.
>
> ```text
> main ──●────●────●────●──  (always deployable, tagged releases)
>         \  /      \  /
>          f1        f2      (1–2 day feature branches, squash-merged)
> ```
>
> **Common wrong answer:** Describing GitFlow as "the standard" for a web app that deploys several times a day.
>
> **Follow-ups:** "How do you ship half-finished features?" → Behind a feature flag, merged dark.
>
> **Learn it:** [[Git Workflows and Commit Messages]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Git and CI-CD Intermediate]] · [[Front-end Interview - Git and CI-CD Senior]] · [[Front-end Interview - Git and CI-CD Expert]]
