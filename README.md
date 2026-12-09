# PlantLens

**A personal experiment to learn building with LLMs and today's tooling.**
Take a photo of a plant you own and get a structured check-in: what is visible, what it might mean and what to do next. Later photos of the same plant are compared with the last one: better, the same or worse.

Not a product and not deployed; it runs locally.

More detail on the product thinking, tooling and architecture: [docs/details.md](docs/details.md).

## What I wanted to try

- **Structured output from a vision model:** every answer follows a fixed JSON schema, validated with Zod before it is used.
- **Evidence apart from interpretation:** "yellow leaves" (seen in the photo) is stored separately from "overwatering" (a guess), each with a certainty of low, medium or high, so a confident model can't pass a guess off as a fact.
- **Human in the loop:** the model proposes the species; the person confirms or corrects it. Care advice is only generated for a confirmed species.
- **Change over time:** whether a plant got better or worse is worked out in code from the status scale; the LLM only explains what changed. If that explanation fails, the check-in is still saved.
- **Building with AI coding assistants,** one phase at a time.

## How it works

```text
Photo → assessment → person confirms the species → plant saved
                            ↑                            │
                            └──── next photo: compared ←─┘
```

## How it was built

About 10 days, in phases (see the commit history and pull requests):

1. **29 Sep – 1 Oct:** photo → structured result. Prompt reworked several times to improve quality, including splitting evidence from interpretation.
2. **1 Oct:** human in the loop: change the species by hand.
3. **4–6 Oct:** Supabase database and private photo storage.
4. **6 Oct:** comparing a new photo with the previous one, sending the model only the data it needs.
5. **7–8 Oct:** plant library, care profile and check-in history.

## Stack

Next.js · Groq (Qwen vision model) · Zod · Supabase (Postgres + private Storage)

## Run it locally

You need Node.js, a Groq API key and a Supabase project.

1. `npm install`
2. Create `.env.local` with `GROQ_API_KEY`, `SUPABASE_URL` and `SUPABASE_SECRET_KEY` (server-only key).
3. Run the SQL files in `supabase/migrations/` in filename order, and create a private Storage bucket called `plant-photos`.
4. `npm run dev`, then open http://localhost:3000.

## Not built

Accounts, a screen to edit growing conditions, watering logs, reminders and multi-photo check-ins.
