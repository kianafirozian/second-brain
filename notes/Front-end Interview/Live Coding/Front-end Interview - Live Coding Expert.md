---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Caching In-Memory LRU vs Redis]]", "[[Programming Fundamentals Hash Maps and Sets]]", "[[JavaScript Collections and Immutability]]", "[[JavaScript Promises and Async Await]]", "[[Programming Fundamentals Concurrency and Parallelism]]"]
questions: 3
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [senior]
aliases: []
tags: [interview, front-end-interview, live-coding]
---

# Front-end Interview - Live Coding Expert

> [!abstract] What this covers
> Expert tasks: an O(1) LRU cache, a tiny signal-based reactive system (the core idea behind SolidJS, which Tapsell uses), and a promise concurrency pool. They test data structures, reactivity and async control flow. See [[src 2026-12-06 jobinja frontend postings]].

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Set a 30-minute timer, write the solution yourself, then compare. Say your thinking out loud as you would in the interview.

### Q10 · expert · Implement an LRU cache. #level/senior

> [!success]- Answer
> **Short answer:** Use a `Map`, which keeps keys in insertion order. `get`: if the key is present, delete it and set it again to move it to the "most recent" end, then return the value. `set`: delete the key if present, set it, and if the size is over capacity, evict the oldest key, `map.keys().next().value`. Both operations are O(1).
>
> **Why:**
>
> ```ts
> class LRUCache<K, V> {
>   private map = new Map<K, V>();
>   constructor(private capacity: number) {
>     if (capacity < 1) throw new RangeError("capacity must be ≥ 1");
>   }
>
>   get(key: K): V | undefined {
>     if (!this.map.has(key)) return undefined;
>     const value = this.map.get(key)!;
>     this.map.delete(key);          // move to most-recent position
>     this.map.set(key, value);
>     return value;
>   }
>
>   set(key: K, value: V): void {
>     if (this.map.has(key)) this.map.delete(key);
>     this.map.set(key, value);
>     if (this.map.size > this.capacity) {
>       const oldest = this.map.keys().next().value as K;   // first = least recently used
>       this.map.delete(oldest);
>     }
>   }
>
>   get size() { return this.map.size; }
> }
>
> const cache = new LRUCache<string, Product[]>(50);   // e.g., autocomplete results per query
> ```
>
> If the interviewer bans `Map` ordering, build the classic version: a hash map from key to node, plus a doubly linked list with sentinel head and tail nodes. Moving a node to the front and removing the tail are both O(1) pointer changes. Explain this even if you code the `Map` version.
>
> Extensions to mention: TTL per entry (store `expiresAt` and check it in `get`), size-based eviction (sum of byte sizes instead of a count), and an `onEvict` callback to release resources (e.g., `URL.revokeObjectURL`). Front-end uses: caching search results, decoded images and computed layouts.
>
> **Follow-ups:** "Why not a plain object?" → no guaranteed order for integer-like keys, string keys only, prototype keys.
>
> **Learn it:** [[Caching In-Memory LRU vs Redis]] · [[Programming Fundamentals Hash Maps and Sets]]

### Q11 · expert · Implement a tiny signal system (`createSignal`, `createEffect`). #level/senior

> [!success]- Answer
> **Short answer:** Keep a global "currently running effect". A signal's getter records that effect as a subscriber; its setter updates the value and re-runs the subscribers. Before an effect re-runs, remove it from all the signals it subscribed to last time, so dependencies are re-collected each run (conditional reads work). This automatic dependency tracking is the core of SolidJS, Vue's reactivity and Preact/Angular signals.
>
> **Why:**
>
> ```ts
> type Effect = { run: () => void; deps: Set<Set<Effect>> };
> let current: Effect | null = null;
>
> export function createSignal<T>(initial: T) {
>   let value = initial;
>   const subscribers = new Set<Effect>();
>
>   const read = () => {
>     if (current) {                       // track: whoever is running now depends on me
>       subscribers.add(current);
>       current.deps.add(subscribers);
>     }
>     return value;
>   };
>   const write = (next: T | ((prev: T) => T)) => {
>     const v = typeof next === "function" ? (next as (p: T) => T)(value) : next;
>     if (Object.is(v, value)) return;     // no change, no work
>     value = v;
>     for (const eff of [...subscribers]) eff.run();   // snapshot: run() re-subscribes
>   };
>   return [read, write] as const;
> }
>
> export function createEffect(fn: () => void) {
>   const effect: Effect = {
>     deps: new Set(),
>     run() {
>       for (const dep of effect.deps) dep.delete(effect);  // cleanup old subscriptions
>       effect.deps.clear();
>       const prev = current;
>       current = effect;
>       try { fn(); } finally { current = prev; }           // support nested effects
>     },
>   };
>   effect.run();
> }
>
> export function createMemo<T>(fn: () => T) {
>   const [get, set] = createSignal<T>(undefined as T);
>   createEffect(() => set(fn()));
>   return get;
> }
>
> // Usage
> const [count, setCount] = createSignal(0);
> const double = createMemo(() => count() * 2);
> createEffect(() => console.log("double is", double()));  // logs 0
> setCount(5);                                              // logs 10
> ```
>
> Compare with React: React re-runs the whole component function and diffs a virtual DOM. Signals update only the exact effects (in Solid, the exact DOM bindings) that read the changed value. Components run once.
>
> What a production version adds: **batching** (several writes trigger one run), **glitch-free ordering** (a memo is updated before the effects that read it, using a topological order or push-pull marking), effect disposal and owner trees, and scheduling effects in microtasks.
>
> **Common wrong answer:** Subscribing without cleanup. An effect that conditionally stopped reading a signal keeps re-running forever and leaks memory.
>
> **Follow-ups:** "Why does destructuring props break reactivity in Solid?" → props are getters; destructuring reads them once, outside any tracking scope.
>
> **Learn it:** [[JavaScript Collections and Immutability]]

### Q12 · expert · Write `runWithConcurrency(tasks, limit)`. #level/senior

> [!success]- Answer
> **Short answer:** Start `min(limit, tasks.length)` workers. Each worker loops: take the next index from a shared counter, run that task, store the result at that index, repeat until no tasks are left. `await Promise.all(workers)`. Because JavaScript is single-threaded, incrementing the shared index is safe without locks. Decide whether one failure should reject everything (fail-fast) or be collected like `allSettled`.
>
> **Why:**
>
> ```ts
> async function runWithConcurrency<T>(
>   tasks: Array<() => Promise<T>>,
>   limit: number
> ): Promise<T[]> {
>   const results = new Array<T>(tasks.length);
>   let next = 0;
>
>   async function worker() {
>     while (next < tasks.length) {
>       const i = next++;                 // claim a task (atomic: single thread)
>       results[i] = await tasks[i]();    // keep input order
>     }
>   }
>
>   const workers = Array.from({ length: Math.min(limit, tasks.length) }, worker);
>   await Promise.all(workers);           // fail-fast: first rejection rejects all
>   return results;
> }
>
> // Upload 200 photos, 4 at a time
> await runWithConcurrency(files.map(f => () => upload(f)), 4);
> ```
>
> Points to discuss:
> - **Tasks must be functions** (`() => Promise`), not promises. A promise has already started, so you couldn't limit it.
> - **Fail-fast vs settle-all:** fail-fast stops starting new tasks once you add a `stopped` flag set in a catch; settle-all wraps each task in try/catch and stores `{ status, value | reason }`.
> - **Cancellation:** pass an `AbortSignal` into each task, and check `signal.aborted` before claiming the next index.
> - **Why limit at all:** browsers allow only a few connections per host on HTTP/1.1, servers rate-limit, and memory spikes with too many files in flight.
> - **Streaming results:** call an `onResult(i, value)` callback for progress bars.
>
> **Follow-ups:** "What's the time complexity?" → total time ≈ (sum of task durations) / limit, if durations are similar.
>
> **Learn it:** [[JavaScript Promises and Async Await]] · [[Programming Fundamentals Concurrency and Parallelism]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Live Coding Basics]] · [[Front-end Interview - Live Coding Intermediate]] · [[Front-end Interview - Live Coding Senior]]
