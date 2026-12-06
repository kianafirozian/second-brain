---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Auth Concepts OAuth and OIDC]]", "[[Web Platform HTTP Headers]]"]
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

# Front-end Interview - Security and Auth Senior

> [!abstract] What this covers
> OIDC login with Keycloak (named in the Azki posting) and Content Security Policy as defense in depth against XSS ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q7 · hard · Explain OIDC Authorization Code + PKCE with Keycloak for an SPA. #level/senior

> [!success]- Answer
> **Short answer:** The app creates a random `code_verifier`, hashes it into a `code_challenge`, and redirects to Keycloak's `/authorize` with the challenge, `state` and `nonce`. The user logs in, and Keycloak redirects back with a short-lived **code**. The app exchanges the code **plus the verifier** at `/token` for an ID token, an access token and (optionally) a refresh token. PKCE means an intercepted code is useless without the verifier, which never left the app.
>
> **Why:** SPAs are **public clients**: they can't keep a client secret. The old **implicit flow** returned tokens in the URL fragment, where they leak through history, logs and referrers, and the current OAuth security best practice (RFC 9700) says not to use it.
>
> ```text
> SPA ──redirect──▶ Keycloak /auth?response_type=code&client_id=web
>                    &redirect_uri=…&scope=openid profile
>                    &code_challenge=BASE64URL(SHA256(verifier))&code_challenge_method=S256
>                    &state=…&nonce=…
> user logs in
> Keycloak ──302──▶ SPA /callback?code=XYZ&state=…   (check state!)
> SPA ──POST /token (code, verifier, redirect_uri)──▶ tokens
> ```
>
> Details that show seniority: check `state` (CSRF on the callback) and `nonce` (ID token replay); the **ID token** is for the client to learn who the user is, and the **access token** is for APIs; Keycloak roles live in `realm_access`/`resource_access` claims; logout should call the end-session endpoint; silent renew uses refresh tokens (iframe-based renew breaks under third-party cookie blocking). Libraries: `keycloak-js`, `oidc-client-ts`, or Auth.js in Next.js.
>
> **Common wrong answer:** "Store the client secret in the SPA's env." Anything in the bundle is public.
>
> **Follow-ups:** "Why is a BFF often preferred now?" → It keeps tokens off the browser entirely (see the Expert file).
>
> **Learn it:** [[Auth Concepts OAuth and OIDC]]

### Q8 · hard · What does a Content Security Policy do, and how do you roll one out? #level/senior

> [!success]- Answer
> **Short answer:** CSP is a response header that tells the browser which sources of scripts, styles, images, frames and connections are allowed. Even if an attacker injects markup, their inline script or foreign script won't run. Roll it out in **report-only** mode first, fix the violations, then enforce it. Prefer a **nonce-based** `script-src` with `'strict-dynamic'` over long host allowlists.
>
> **Why:** Host allowlists are easy to bypass (JSONP endpoints, CDNs that host anything). Nonces tie script execution to markup the server generated.
>
> ```http
> Content-Security-Policy:
>   default-src 'self';
>   script-src 'nonce-r4nd0m' 'strict-dynamic';
>   style-src 'self' 'unsafe-inline';
>   img-src 'self' data: https://cdn.example.ir;
>   connect-src 'self' https://api.example.ir;
>   object-src 'none'; base-uri 'none';
>   frame-ancestors 'none';                         # anti-clickjacking
>   report-to csp-endpoint
> ```
>
> Rollout: `Content-Security-Policy-Report-Only` → collect reports (Sentry supports CSP reports) → fix inline handlers and `eval` → enforce. In Next.js, generate a fresh nonce per request in middleware or proxy and pass it to scripts. This makes pages dynamic, which is a trade-off with static caching. Add **Trusted Types** (`require-trusted-types-for 'script'`) to lock down DOM XSS sinks where browsers support it.
>
> Related headers: `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Strict-Transport-Security`, `Permissions-Policy`.
>
> **Common wrong answer:** "`'unsafe-inline'` in script-src is fine." It removes most of CSP's protection.
>
> **Follow-ups:** "Third-party analytics?" → Allow them explicitly in `connect-src` and `script-src`, or load them through `strict-dynamic` from a nonced loader.
>
> **Learn it:** [[Web Platform HTTP Headers]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Security and Auth Basics]] · [[Front-end Interview - Security and Auth Intermediate]] · [[Front-end Interview - Security and Auth Expert]]
