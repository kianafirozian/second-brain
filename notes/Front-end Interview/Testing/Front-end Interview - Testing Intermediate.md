---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: ["[[Web Platform Fetch API]]", "[[React Rules of Hooks and Custom Hooks]]"]
questions: 3
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [mid]
aliases: []
tags: [interview, front-end-interview, testing]
---

# Front-end Interview - Testing Intermediate

> [!abstract] What this covers
> Day-to-day component testing: React Testing Library queries, mocking the network with MSW, and testing hooks and async UI. SnappShop and Hamrah Mechanic name RTL directly ([[src 2026-12-06 jobinja frontend postings]]).

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q3 · medium · What is RTL's philosophy, and which queries do you prefer? #level/mid

> [!success]- Answer
> **Short answer:** "The more your tests resemble the way your software is used, the more confidence they give you." Query the way a user or screen reader finds things: `getByRole` with a name first, then `getByLabelText`, `getByText`, and `getByTestId` only as a last resort. Interact with `user-event`, not raw `fireEvent`.
>
> **Why:** Role queries also check your accessibility. If you can't find the button by role and name, neither can a screen reader user. The query variants:
> - `getBy…` throws if there are zero matches or more than one. Use it for things that must be there now.
> - `queryBy…` returns `null`. Use it only to assert that something is **absent**.
> - `findBy…` returns a promise and retries until a timeout. Use it for things that appear asynchronously.
> - `…AllBy…` for lists.
>
> ```tsx
> import { render, screen } from '@testing-library/react';
> import userEvent from '@testing-library/user-event';
>
> it('submits the address', async () => {
>   const user = userEvent.setup();
>   render(<AddressForm onSubmit={onSubmit} />);
>   await user.type(screen.getByLabelText(/address/i), 'Valiasr St');
>   await user.click(screen.getByRole('button', { name: /confirm/i }));
>   expect(onSubmit).toHaveBeenCalledWith({ address: 'Valiasr St' });
>   expect(screen.queryByRole('alert')).not.toBeInTheDocument();
> });
> ```
>
> **Common wrong answer:** Testing state or props (`wrapper.state()`, Enzyme style). That's implementation detail and breaks on every refactor.
>
> **Follow-ups:** "Why `userEvent` over `fireEvent`?" → It simulates the full event sequence (focus, keydown, input, keyup, click) the way a browser does.
>
> **Learn it:** _No vault lesson yet._

### Q4 · medium · How do you mock the network? #level/mid

> [!success]- Answer
> **Short answer:** Use **MSW (Mock Service Worker)**. You define request handlers once, and they intercept `fetch`/XHR at the network level: in Node during tests, and through a service worker in the browser for Storybook and local development. Components use their real data layer (React Query, the axios client) unchanged.
>
> **Why:** Mocking `fetch` or a module per test couples tests to *how* the data is fetched. With MSW you can swap axios for fetch and the tests still pass. Shared handlers keep tests, stories and dev mocks consistent.
>
> ```ts
> // handlers.ts (MSW v2 style)
> import { http, HttpResponse } from 'msw';
> export const handlers = [
>   http.get('/api/orders', () => HttpResponse.json([{ id: 1, status: 'delivered' }])),
> ];
> // setup.ts
> import { setupServer } from 'msw/node';
> export const server = setupServer(...handlers);
> beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
> afterEach(() => server.resetHandlers());
> afterAll(() => server.close());
> // in one test: override to test the error state
> server.use(http.get('/api/orders', () => new HttpResponse(null, { status: 500 })));
> ```
>
> Tips: `onUnhandledRequest: 'error'` catches calls you forgot to mock. Give each test a **fresh QueryClient** with `retry: false` so cached data and retries don't leak between tests.
>
> **Follow-ups:** "Contract drift?" → Generate handlers or types from the OpenAPI spec so the mocks match the real API.
>
> **Learn it:** [[Web Platform Fetch API]]

### Q5 · medium · How do you test custom hooks and async UI? #level/mid

> [!success]- Answer
> **Short answer:** Test hooks through a component that uses them when you can. For reusable hooks, use `renderHook` from `@testing-library/react`. Wait for async UI with `await screen.findBy…` or `waitFor`. Control time with fake timers for debounce and polling.
>
> **Why:** RTL wraps renders and user-event calls in `act()` for you. Most "not wrapped in act" warnings mean an update happened after the test finished, so await the final UI state.
>
> ```ts
> import { renderHook, act } from '@testing-library/react';
> it('useCounter increments', () => {
>   const { result } = renderHook(() => useCounter(0));
>   act(() => result.current.inc());
>   expect(result.current.count).toBe(1);
> });
>
> it('shows orders after loading', async () => {
>   render(<Orders />, { wrapper: QueryWrapper });
>   expect(screen.getByText(/loading/i)).toBeInTheDocument();
>   expect(await screen.findByText(/delivered/i)).toBeInTheDocument();
> });
>
> it('debounced search', async () => {
>   vi.useFakeTimers();
>   const user = userEvent.setup({ advanceTimers: vi.advanceTimersByTime });
>   // type, advance 300ms, assert one request
> });
> ```
>
> Pitfalls: putting side effects inside `waitFor` (it retries the callback), using `waitFor` around `getBy` when `findBy` would do, forgetting providers (wrap them in a custom `render`), and mixing real and fake timers.
>
> **Follow-ups:** "Where do you put providers?" → A `renderWithProviders` helper that takes optional initial state and router.
>
> **Learn it:** [[React Rules of Hooks and Custom Hooks]]

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Testing Basics]] · [[Front-end Interview - Testing Senior]] · [[Front-end Interview - Testing Expert]]
