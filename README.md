# FormFlow — conversational form demo

Turn long, boring forms into a quick conversation. FormFlow AI guides each person step by step and collects clean, validated answers — no more half-finished paperwork.

## What it does
- Three forms: **Employee onboarding**, **Bug report**, and **Support ticket** — switch anytime from the picker
- Conversational UI: one question at a time, real inputs inside the chat
- Smart validation with a shake + friendly hint when something's off
- Your progress survives a refresh; tap the pencil on any answer to fix it, or copy the recap in one click
- Step tracker + progress bar so people know where they are
- Celebration recap at the end with Start over

## Getting started
```bash
npm install
npm run dev
# open http://localhost:3000
```

## Current provider support

The implemented API runs a scripted guide in **demo mode**: the built-in flow knows every form's questions, so the form experience works with no key and no cost. The provider selector recognizes `gemini` and `openai`, but those adapters are **not connected yet**. Selecting either currently returns a not-connected message instead of calling a model. The repository name predates this clarification; this version is a frontend and workflow demo, not evidence of a deployed LLM integration.

To configure the existing demo locally:

```bash
cp .env.example .env.local
```

| Flag | What it does | Default |
| ---- | ------------ | ------- |
| `LLM_PROVIDER` | `mock` = working scripted guide; `gemini`/`openai` = placeholder response | `mock` |
| `GEMINI_API_KEY` | Reserved for a future Gemini adapter; not used by the current route | — |
| `OPENAI_API_KEY` | Reserved for a future OpenAI adapter; not used by the current route | — |

Leave `LLM_PROVIDER=mock` to use the implemented workflow. A real provider integration would require additional API route code, validation and tests before it could be described as live AI.

## Tech
Next.js (App Router) + TypeScript + Tailwind CSS. The scripted guide streams responses, uses Framer Motion for animation and has Playwright end-to-end tests (`npm run test:e2e`).
