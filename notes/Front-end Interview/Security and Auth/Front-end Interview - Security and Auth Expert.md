---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Auth Concepts Sessions and Cookies]]", "[[Auth Concepts OAuth and OIDC]]", "[[Auth Concepts RBAC]]"]
questions: 2
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [senior]
aliases: []
tags: [interview, front-end-interview, security-and-auth]
---

# Front-end Interview - Security and Auth Expert

> [!abstract] What this covers
> Designing auth end to end for a Next.js app behind Keycloak (Azki's stack) and reducing npm supply-chain risk ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q9 · expert · Design auth for a Next.js app behind Keycloak. #level/senior

> [!success]- Answer
> **Short answer:** Use a **BFF (backend-for-frontend)**. The Next.js server is the OIDC confidential client: it runs Code + PKCE with Keycloak, stores the tokens **server-side** (or in an encrypted `httpOnly` session cookie) and gives the browser only an opaque session cookie. Server Components, Server Actions and route handlers read the session and call APIs with the access token. Refresh happens on the server. The browser never holds raw tokens.
>
> **Why:** It removes token theft through XSS and lets you use a client secret (confidential client). It's also what the OAuth guidance for browser-based apps currently recommends for high-security apps.
>
> ```text
> Browser ──cookie: sid──▶ Next.js (BFF)
>                           ├─ session store (Redis): sid → {access, refresh, exp, user}
>                           ├─ proxy/middleware: no session → redirect /login
>                           ├─ /api/auth/callback: code+verifier → tokens → set sid cookie
>                           └─ server fetch → API with Authorization: Bearer <access>
> Keycloak ◀──── token / refresh / end-session
> ```
>
> Design points:
> - **Where the checks go:** an optimistic redirect in middleware or proxy, and the **real** check right next to the data (every Server Action and route handler), because a middleware check alone can be bypassed and only filters requests.
> - **Refresh:** a single in-flight refresh per session (lock in Redis) and rotation with reuse detection.
> - **Roles:** map Keycloak realm and client roles to app permissions on the server, and send the UI only the flags it needs.
> - **CSRF:** `SameSite=Lax` cookies plus Origin checks (Server Actions check them), and CSRF tokens for anything else.
> - **Logout:** clear the session plus Keycloak's end-session endpoint, plus back-channel logout to kill sessions when the user logs out elsewhere.
> - **Libraries:** Auth.js with the Keycloak provider, or a hand-rolled `openid-client` integration.
> - **Multiple instances:** a shared session store, not process memory.
>
> **Common wrong answer:** Storing the Keycloak access token in localStorage and calling APIs directly from the browser "because it's simpler".
>
> **Follow-ups:** "Client components need user info?" → Pass a minimal user object from the server layout as props or context. Never pass tokens.
>
> **Learn it:** [[Auth Concepts Sessions and Cookies]] · [[Auth Concepts OAuth and OIDC]] · [[Auth Concepts RBAC]]

### Q10 · expert · How do you reduce npm supply-chain risk? #level/senior

> [!success]- Answer
> **Short answer:** Treat dependencies as code you ship. Commit lockfiles and install with `npm ci` or `pnpm install --frozen-lockfile`. Review new dependencies (maintainers, size, install scripts, activity). Limit or block install scripts. Update through reviewed bot PRs with a cooldown period. Audit in CI. Check provenance and signatures. Use SRI for anything loaded from a CDN.
>
> **Why:** Attackers now go after the package ecosystem directly: maintainer accounts get phished and malicious versions of very popular packages are published, and self-spreading worms that steal tokens have appeared on npm. A frontend bundle runs in every customer's browser, and build scripts run on your CI with access to secrets.
>
> Controls:
> - **Pin and lock:** a lockfile in git, CI fails if it's out of sync, exact versions for critical dependencies.
> - **Install scripts:** `--ignore-scripts` where possible. Recent pnpm versions don't run dependencies' lifecycle scripts unless you allow them (check your version).
> - **Update hygiene:** Renovate or Dependabot with a minimum release age (don't adopt a version published an hour ago), grouped and reviewed updates.
> - **Scanning:** `npm audit`, `npm audit signatures` (provenance), Socket or Snyk for behavior analysis.
> - **CI secrets:** least-privilege tokens, no publish tokens on PR builds, OIDC-based publishing.
> - **Runtime:** CSP and SRI (`<script integrity="sha384-…" crossorigin>`) for third-party scripts.
> - **Fewer dependencies:** every `is-odd` is attack surface. Prefer the platform APIs.
>
> **Common wrong answer:** "We run `npm audit`, so we're covered." Audit only knows *reported* vulnerabilities, not a malicious version published yesterday.
>
> **Follow-ups:** "A compromised package hits your lockfile. What do you do?" → Pin to the last good version, rotate any secrets CI could reach, rebuild from a clean cache, and check the deployed bundles.
>
> **Learn it:** _No vault lesson yet._

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Security and Auth Basics]] · [[Front-end Interview - Security and Auth Intermediate]] · [[Front-end Interview - Security and Auth Senior]]
