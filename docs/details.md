# PlantLens: product thinking, tooling and architecture

More detail behind the [README](../README.md). PlantLens is a personal experiment, so this is about what I tried and why, not a product spec.

## Product thinking

The main risk with an AI plant check is a confident model giving a confident-sounding guess. Most choices below exist to keep facts, guesses and advice apart.

**What an answer contains**

| Part | What the user gets | What it may claim |
| --- | --- | --- |
| Visible observations | What the photo actually shows | Direct visual evidence only |
| Possible issues | A named concern and the evidence behind it | An interpretation, with a certainty |
| Recommendations | A next action, a reason and its basis | Advice tied to evidence, a reasonable inference, or something the photo can't show |
| Status | `healthy`, `watch`, `needs attention` or `uncertain` | A judgement of the visible plant, not of roots, soil or history |
| Missing information | Questions that would change the advice | Context a photo can't contain |
| Review flag | A signal that a person should look again | Used when the image or finding is too unclear to trust |

Certainty is `low`, `medium` or `high`; there are no made-up percentages. `uncertain` means the photo itself is too unclear. Missing watering history doesn't make a clear photo uncertain; it goes under missing information.

**Principles**

- **Evidence stays evidence.** Yellow leaves are an observation; overwatering is an interpretation, and only when the photo supports it. They are stored and shown separately, so you can disagree with the conclusion without losing the facts.
- **The model proposes, the person confirms.** An AI species guess never becomes the plant's identity on its own. Care advice is only generated after a person confirms or corrects the species, and is regenerated if the species changes.
- **Advice names its basis.** When the photo can't justify watering, feeding or repotting, the advice is to check what the photo can't show.
- **Change is judged from evidence, not silence.** Something is "resolved" only when the new photo shows it is gone. Two identical status labels aren't proof that nothing changed. If one problem eases while a new one appears, the trend is `mixed`.
- **Care is about the species and the setup, not today's photo.** The care profile covers light, water, fertiliser, placement, temperature, humidity and repotting for the confirmed species. It doesn't claim the plant needs water right now; it suggests checking the soil instead of following a calendar.

## Tooling

| Tool | Used for |
| --- | --- |
| [Next.js](https://nextjs.org) (App Router) | The interface and the API routes, in one app |
| [Groq](https://groq.com), model `qwen/qwen3.8-27b` | Reading the photo, comparing check-ins, writing care profiles |
| Groq structured output (`json_schema`, strict) | Making the model answer in a fixed shape |
| [Zod](https://zod.dev) | Checking every model answer against that shape before it is used or saved |
| [Supabase](https://supabase.com) | Postgres for plants and check-ins, private storage for photos |
| [Cursor](https://cursor.com) | AI coding assistant, used to build the app phase by phase |
| GitHub pull requests | One branch and pull request per phase |

**How the pieces fit**

- The model is asked for a strict JSON schema, and the app checks the answer again with Zod before showing or saving it, so a badly shaped answer never reaches the screen or the database.
- The prompt went through several rounds (commits of 29 Sep – 1 Oct), including asking for evidence and interpretation as separate steps.
- For comparisons, the model gets only the fields it needs from the two check-ins, not the whole past answers.

## Basic architecture

```mermaid
flowchart LR
    UI["Browser<br/>Next.js pages"] --> API["API routes<br/>(server only)"]
    API -- "photo + prompt" --> Groq["Groq<br/>vision model"]
    Groq -- "JSON answer" --> Zod["Zod check"]
    Zod --> API
    API --> DB[("Supabase Postgres<br/>plants, observations")]
    API --> Store[("Supabase Storage<br/>private plant-photos")]
    Store -- "signed URL, 1 hour" --> UI
```

**Pages**

- `/`: analyse a photo, confirm the species, save a new plant or a check-in
- `/plants`: the plant library
- `/plants/[id]`: one plant, with its status, history and care profile

**API routes** (all server-side; the browser never talks to the database directly)

- `POST /api/analyze`: photo → structured assessment
- `/api/plants`: create a plant, load the library
- `/api/plants/[id]/observations`: save a later check-in and compare it with the previous one
- `/api/plants/[id]/care-profile`: generate care advice once the species is confirmed

**Data**

- `plants`: nickname, confirmed species, growing context (city, placement, light) and the care profile with the species it was written for
- `observations`: one per check-in: photo path, the full model answer, model name and schema version, status, review flag, the person's species decision, and the comparison with the previous check-in
- Photos live in a private bucket; the library gets signed links that expire after an hour.

Each check-in stores which model and schema version produced it (`lib/plant-analysis-config.ts`), so an old answer can always be traced back to the system that made it.
