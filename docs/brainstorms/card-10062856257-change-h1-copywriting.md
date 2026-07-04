# Brainstorm: Change the H1 into catchier copywriting

**Card:** 10062856257 — "I want to change the H1 of the page"
**Request:** Change the H1 into more catchy copywriting. Brainstorm first, provide 10 ideas.

## Context (from repo research)

- The H1 lives in `src/app/page.tsx:8`:
  ```tsx
  <h1 className="text-4xl font-bold">AI Cat Image Finder</h1>
  ```
- Directly below it is a supporting paragraph that already explains the product:
  the app uses AI/LLM tool calling to understand natural-language requests and
  **find** (not generate) the perfect cat image from the CATAAS (Cat as a Service) API.
- So the H1 is the headline; the paragraph carries the explanatory detail. The
  headline can afford to be punchy/playful because the subtext does the explaining.
- Product truth to respect in copy: it **finds/matches** existing cat photos, it
  does **not** generate images. Copy shouldn't imply generation.

## 10 H1 copywriting ideas

Grouped by tone.

**Playful / pun-forward**
1. Purr-fect Cats, On Demand
2. Just Describe It. We'll Fetch the Cat.
3. Meow-chine Learning for Cat Lovers
4. Ask for a Cat. Any Cat.

**Benefit / clarity-forward**
5. Find Your Perfect Cat in Words
6. Describe a Cat, Get a Cat
7. The Smartest Way to Find Cat Photos

**Bold / brand-forward**
8. Every Cat You Can Imagine
9. Your Words, The Right Cat
10. AI That Speaks Cat

## Open questions for the user (batched)

1. Which tone do you want — playful/punny, clear/benefit-driven, or bold/minimal?
2. Do you have a favorite from the 10 (or a blend of two), or should I pick the strongest?
3. Should the supporting paragraph below the H1 stay as-is, or be re-tuned to match the new headline's tone?
4. Any words to avoid (e.g. "generate," since we match not generate) or must-keep (e.g. "AI," "CATAAS")?
5. After you pick, do you want just the code change + PR, or also a deployed preview URL to eyeball it?

## Decision

User picked **idea #10 — "AI That Speaks Cat"** (bold / brand-forward tone) and said
"execute changes".

- **Headline:** `AI Cat Image Finder` → `AI That Speaks Cat`.
- **Subtext:** kept as-is. It already carries the explanatory detail (finds, not
  generates; CATAAS; LLM tool calling), which lets the punchier headline stand alone.
  The user did not request a subtext re-tune.
- **Delivery:** code change + PR. No preview deploy requested.
