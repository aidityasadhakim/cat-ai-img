# Plan: Change H1 copywriting → "AI That Speaks Cat"

**Card:** 10062856257 — "I want to change the H1 of the page"
**Branch:** `bc/card-10062856257-change-h1-copywriting`
**Brainstorm:** `docs/brainstorms/card-10062856257-change-h1-copywriting.md`

## Goal

Replace the homepage headline with the user-selected copy: **"AI That Speaks Cat"**.

## Scope

- Single change: the `<h1>` text in `src/app/page.tsx:8`.
- Keep the supporting paragraph unchanged — it already explains the product
  accurately (finds/matches, does not generate; CATAAS; LLM tool calling) and the
  user did not ask to re-tune it.
- No component, styling, or layout changes. The existing `text-4xl font-bold`
  classes remain.

## Steps

1. Edit `src/app/page.tsx` — swap H1 text to `AI That Speaks Cat`.
2. Validate: `bun run lint` and `bun run build` both green.
3. Review the diff, compound, open PR.

## Acceptance criteria

- Homepage H1 reads "AI That Speaks Cat".
- Subtext paragraph unchanged.
- Lint and build pass.

## Risks

- None material. Pure copy change, no logic touched.
