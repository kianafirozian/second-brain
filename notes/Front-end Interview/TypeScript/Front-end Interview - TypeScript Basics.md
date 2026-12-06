---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[TypeScript Types and Interfaces]]", "[[TypeScript Unions and Narrowing]]", "[[TypeScript Overview]]"]
questions: 4
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [junior]
aliases: []
tags: [interview, front-end-interview, typescript]
---

# Front-end Interview - TypeScript Basics

> [!abstract] What this covers
> The TypeScript questions an interviewer uses to warm up: object types, the "escape hatch" types, and narrowing. All five postings (SnappBox, Azki, SnappShop, Tapsell, Hamrah Mechanic) list TypeScript; Azki asks for "advanced proficiency" and Tapsell builds its SDKs in TS. See [[src 2026-12-06 jobinja frontend postings]].

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q1 · easy · What's the difference between `type` and `interface`?

> [!success]- Answer
> **Short answer:** Both describe object shapes and both can be extended. Only `interface` supports declaration merging and `extends`; only `type` can name unions, tuples, primitives, mapped and conditional types. A common team rule: `interface` for public object contracts, `type` for everything else.
>
> **Why:** An `interface` is always an object-like shape. Declaring it twice merges the declarations, which is how libraries let you augment globals (`interface Window { myFlag: boolean }`). A `type` alias is just a name for any type expression, so it is the only way to write `type Status = 'idle' | 'loading'`.
>
> ```ts
> interface User { id: string; name: string }
> interface User { email: string }          // merged: User now has id, name, email
>
> interface Admin extends User { role: 'admin' }
>
> type Role = 'admin' | 'editor' | 'viewer'  // union: only a type alias can do this
> type Point = [x: number, y: number]        // tuple
> type AdminT = User & { role: 'admin' }     // intersection instead of extends
> ```
>
> Practical differences: `extends` reports conflicts between properties as an error at the declaration, while `&` silently produces `never` for conflicting property types. The compiler also caches interface relationships, so very large intersections can be slower to check than an equivalent `interface ... extends`.
>
> **Common wrong answer:** "Interfaces are for classes and types are for everything else" or "they're identical". They overlap a lot, but merging and union support are real differences.
>
> **Follow-ups:** "Can a class implement a `type`?" → Yes, if the type is an object type (not a union). · "When is merging dangerous?" → Two files accidentally declaring the same global interface silently combine.
>
> **Learn it:** [[TypeScript Types and Interfaces]]

### Q2 · easy · What's the difference between `any`, `unknown` and `never`?

> [!success]- Answer
> **Short answer:** `any` turns type checking off for that value. `unknown` accepts anything but forces you to narrow before you use it, so it's the safe type for untrusted input. `never` is the type with no values: a function that never returns, or what's left after you've handled every case.
>
> **Why:** In set terms, `unknown` is the top type (every value fits) and `never` is the bottom type (no value fits). `any` is both at once, which is why it "infects" code: anything you do with it compiles.
>
> ```ts
> function parse(json: string): unknown {
>   return JSON.parse(json)
> }
>
> const data = parse('{"id":1}')
> // data.id            // error: 'data' is of type 'unknown'
> if (typeof data === 'object' && data !== null && 'id' in data) {
>   console.log(data.id) // ok after narrowing
> }
>
> function fail(msg: string): never {
>   throw new Error(msg) // never returns normally
> }
> ```
>
> Use `unknown` for `JSON.parse`, `catch (e)` (with `useUnknownInCatchVariables`, part of `strict`), postMessage data and API responses before validation (Zod, Valibot). Use `never` for exhaustiveness checks and to remove members in conditional types.
>
> **Common wrong answer:** "`unknown` is the same as `any` but stricter about assignment." The key point is that you can't *use* an `unknown` value until you narrow it.
>
> **Follow-ups:** "What is `unknown | string`?" → `unknown` (it absorbs everything). · "What is `never | string`?" → `string` (never disappears in unions).
>
> **Learn it:** [[TypeScript Unions and Narrowing]] · [[TypeScript Overview]]

### Q3 · easy · How does narrowing work?

> [!success]- Answer
> **Short answer:** TypeScript follows control flow. After a check like `typeof`, `instanceof`, `in`, `===`, a truthiness check or a user-defined type guard, it treats the variable as the narrower type in that branch. Discriminated unions narrow on a shared literal field like `status`.
>
> **Why:** The checker tracks the possible types of a variable at every point in the code. Each check removes possibilities.
>
> ```ts
> type Result =
>   | { status: 'ok'; data: string[] }
>   | { status: 'error'; message: string }
>
> function render(r: Result) {
>   if (r.status === 'ok') {
>     return r.data.join(', ')   // r is the 'ok' member here
>   }
>   return r.message             // only 'error' is left
> }
>
> // user-defined type guard
> function isString(x: unknown): x is string {
>   return typeof x === 'string'
> }
> ```
>
> Narrowing tools: `typeof x === 'string'`, `x instanceof Date`, `'id' in x`, `x === null`, `Array.isArray(x)`, truthiness (careful: it also drops `0` and `''`), `x is T` guards, and `asserts x is T` functions.
>
> **Common wrong answer:** Using `as` to "narrow". `as` is an assertion: it tells the compiler to trust you and does no runtime check.
>
> **Follow-ups:** "Why doesn't narrowing survive inside a callback?" → The variable could change before the callback runs, so for `let` variables and properties TS resets it; copy it into a `const` first.
>
> **Learn it:** [[TypeScript Unions and Narrowing]]

### Q4 · easy · What does TypeScript do at runtime?

> [!success]- Answer
> **Short answer:** Nothing. Types are erased when TS compiles to JavaScript, so there are no runtime type checks. Data coming from the network still needs runtime validation (Zod, Valibot, hand-written guards).
>
> **Why:** `tsc` (or esbuild, SWC, Babel, Node's type stripping) removes annotations and outputs plain JS. A few features do emit code (`enum`, `namespace`, parameter properties, legacy decorators), which is why `erasableSyntaxOnly` and `isolatedModules` exist: they keep your code strippable by fast tools.
>
> ```ts
> type User = { id: string }
> const res = await fetch('/api/me')
> const user = (await res.json()) as User // compiles, but nothing checks the shape
> ```
>
> TypeScript is also *structurally* typed: two types with the same shape are compatible, regardless of their names.
>
> **Follow-ups:** "So why use `unknown` for API data?" → It forces a validation step before use.
>
> **Learn it:** [[TypeScript Overview]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - TypeScript Intermediate]] · [[Front-end Interview - TypeScript Senior]] · [[Front-end Interview - TypeScript Expert]]
