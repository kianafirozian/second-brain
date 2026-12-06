---
type: interview
status: draft
sources: ["[[src 2026-12-06 jobinja frontend postings]]"]
topics: ["[[_Front-end Interview|Front-end Interview]]"]
lessons: []
questions: 2
created: 2026-12-06
updated: 2026-12-06
verified:
review_after: 2027-06-06
generated_by: "claude-opus-5-5 · unknown · Claude Code (T3 Code)"
levels: [senior]
aliases: []
tags: [interview, front-end-interview, accessibility]
---

# Front-end Interview - Accessibility Expert

> [!abstract] What this covers
> The top rung: what WCAG 2.2 added, plus one extra question on accessible RTL (Persian) interfaces, which matters for every company on the list. SnappShop and Tapsell name WCAG, and Hamrah Mechanic asks for accessible apps. See [[src 2026-12-06 jobinja frontend postings]].

> [!ai] Added context, not from a source
> These answers are written from model knowledge, not yet checked against freshly fetched official docs, and the code has not been run. Treat them as a draft until verified.

> [!tip] How to use it
> Read the question, answer out loud, then open the answer.

### Q8 · expert · What did WCAG 2.2 add that affects UI work? #level/senior

> [!success]- Answer
> **Short answer:** WCAG 2.2 (a W3C Recommendation since October 2023) added nine success criteria and removed 4.1.1 Parsing. The ones that change everyday UI work: **Focus Not Obscured** (a focused element must not be completely hidden by sticky headers, cookie banners or chat widgets), **Target Size (Minimum)** (pointer targets at least 24×24 CSS px, or enough spacing), **Dragging Movements** (anything done by dragging must have a single-pointer alternative), **Accessible Authentication** (no cognitive tests such as remembering or transcribing a password without help: allow paste and password managers), **Consistent Help** (help links in the same place across pages) and **Redundant Entry** (don't make users re-enter information they already gave in the same process).
>
> **Why:** Each one maps to concrete code changes:
>
> ```css
> /* Focus Not Obscured: keep focused items clear of the sticky header */
> html { scroll-padding-top: 72px; }          /* header height */
>
> /* Target Size: small icon buttons get a bigger hit area */
> .icon-btn { min-width: 24px; min-height: 24px; }  /* 44px is still the better touch target */
> ```
>
> ```tsx
> // Dragging Movements: a sortable list also offers buttons
> <li>
>   {item.name}
>   <button aria-label={`Move ${item.name} up`} onClick={() => move(i, -1)}>↑</button>
>   <button aria-label={`Move ${item.name} down`} onClick={() => move(i, 1)}>↓</button>
> </li>
>
> // Accessible Authentication: never block paste on OTP or password fields
> <input autoComplete="one-time-code" inputMode="numeric" /* no onPaste={e => e.preventDefault()} */ />
> ```
>
> Redundant Entry example: in checkout, offer "same as shipping address" instead of asking again. Consistent Help: keep "Contact support" in the same place on every page.
>
> The level matters for audits: Target Size (Minimum), Focus Not Obscured (Minimum), Dragging Movements and Accessible Authentication (Minimum) are AA. Their "Enhanced" versions are AAA. Most companies target AA.
>
> **Common wrong answer:** "WCAG 2.2 is a total rewrite." It's backward-compatible: a site that meets 2.2 AA also meets 2.1 AA (apart from the removed Parsing criterion).
>
> **Follow-ups:** "What's WCAG 3?" → a separate, still-in-progress model with a different scoring approach; not what audits use today.
>
> **Learn it:** _No vault lesson yet._

### Q9 · expert · How do you make an RTL (Persian) interface accessible and correct? #level/senior

> [!success]- Answer
> **Short answer:** Set `lang="fa"` and `dir="rtl"` on `<html>`, so screen readers pick the right voice and the browser lays out and orders text correctly. Use CSS logical properties (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`) instead of left/right. Mirror directional icons (back arrows, progress), but not media controls, logos or checkmarks. Isolate mixed-direction content (Latin product codes, phone numbers, URLs) with `<bdi>` or `dir="auto"`. Make keyboard and arrow-key behavior follow the visual direction.
>
> **Why:**
>
> ```html
> <html lang="fa" dir="rtl">
> <p>کد سفارش: <bdi>A12-7781</bdi> ثبت شد</p>         <!-- keeps the LTR code intact -->
> <input type="tel" dir="ltr" autocomplete="tel">     <!-- numbers read left-to-right -->
> <span lang="en">Snapp Pro</span>                     <!-- correct pronunciation for a Latin brand name -->
> ```
>
> ```css
> .card { padding-inline-start: 16px; border-inline-start: 3px solid var(--accent); }
> .icon-back { transform: scaleX(-1); }   /* only where direction carries meaning */
> :dir(rtl) .chevron { rotate: 180deg; }
> ```
>
> Other details:
> - **Numbers:** decide between Persian (۱۲۳) and Latin digits per context, and accept both in inputs (normalize before validation). `Intl.NumberFormat("fa-IR")` formats Persian digits.
> - **Dates:** use the Solar Hijri calendar where users expect it (`Intl.DateTimeFormat("fa-IR-u-ca-persian")`), and keep a machine-readable `<time dateTime>`.
> - **Fonts:** a Persian-friendly face (e.g., Vazirmatn) with a correct fallback stack; check line height for diacritics.
> - **Libraries:** MUI needs `direction: "rtl"` in the theme plus the stylis RTL plugin in its Emotion cache. Check that carousels, sliders and charts support RTL.
> - **Text input:** normalize Arabic vs Persian letters (ي/ی, ك/ک) for search and matching.
>
> **Common wrong answer:** "Add `direction: rtl` to the body and you're done." Without `lang`, logical properties and isolation, numbers flip, icons point the wrong way, and screen readers mispronounce text.
>
> **Follow-ups:** "How do you test it?" → visual regression snapshots in both directions, a screen reader with a Persian voice, and a pseudo-locale that switches direction.
>
> **Learn it:** _No vault lesson yet._

## Related

[[_Front-end Interview|Front-end Interview]] · [[Front-end Interview - Accessibility Basics]] · [[Front-end Interview - Accessibility Intermediate]] · [[Front-end Interview - Accessibility Senior]]
