---
title: Change homepage H1 to "AI That Speaks Cat"
card: 10062856257
branch: bc/card-10062856257-change-h1-copywriting
date: 2026-07-04
type: [copywriting, ui, frontend]
files:
  - src/app/page.tsx
tags: [h1, hero-copy, landing-page, next-js]
---

# Solution: Homepage H1 copywriting change

## Problem

The homepage headline read "AI Cat Image Finder" — functional but flat. The user
wanted catchier hero copy and, after a batched brainstorm of 10 options across three
tones, selected **"AI That Speaks Cat"** (bold / brand-forward).

## Change

Single edit in `src/app/page.tsx`:

```diff
- <h1 className="text-4xl font-bold">AI Cat Image Finder</h1>
+ <h1 className="text-4xl font-bold">AI That Speaks Cat</h1>
```

The explanatory `<p>` beneath the headline was left unchanged — it already states the
product truth (finds/matches existing CATAAS photos via LLM tool calling; does not
generate images), which lets the shorter headline stand on its own without misleading.

## Validation

- `bun run lint` — no ESLint warnings or errors.
- `bun run build` — compiled successfully, all 6 static pages generated.

## Notes / reusable knowledge

- Hero copy for this app lives in `src/app/page.tsx` (headline `<h1>` + subtext `<p>`).
- When editing landing copy, preserve the "finds, not generates" framing so the copy
  stays truthful to how the app works.
