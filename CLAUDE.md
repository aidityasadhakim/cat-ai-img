# CLAUDE.md

Guidance for Claude Code (and headless `claude -p` runs) working in this repo.

## Project

**cat-ai-img** — "AI Cat Image Finder". A Next.js app that turns natural-language
requests into cat images via the CATAAS (Cat as a Service) API, using an
LLM with tool calling to map prompts to API parameters (tags, filters, text overlay).

## Stack

- Next.js 14 (App Router) + React 18 + TypeScript
- TanStack Query, Tailwind CSS, shadcn/ui (Radix)
- LangChain / LangGraph with `@langchain/groq`
- Zod for validation
- **Package manager: bun** (`bun.lock` is the lockfile — do not introduce npm/yarn/pnpm lockfiles)

## Commands

```bash
bun install      # install deps
bun run dev      # local dev server (next dev)
bun run build    # production build
bun run start    # serve production build
bun run lint     # next lint (eslint)
```

## Conventions

- Source lives under `src/`. UI components follow shadcn/ui patterns (`components.json`).
- Keep TypeScript strict; validate external/LLM input with Zod.
- Before opening a PR, run `bun run lint` and `bun run build` and make sure both pass.

## Learnings

<!-- The compound-engineering phase appends durable learnings below this line. -->

- **Homepage hero copy** lives in `src/app/page.tsx`: the `<h1>` is the headline and
  the `<p>` directly below is the explanatory subtext. The subtext carries the product
  truth (it *finds/matches* existing CATAAS cat photos via LLM tool calling — it does
  **not** generate images), so the headline can stay punchy without misleading. Keep
  copy from implying image generation.
