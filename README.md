# PlantLens

PlantLens helps someone look after a plant they already own. A photo becomes a structured check-in: what is visible, what it might mean, what to do next, and — once the same plant has a history — whether it looks better, the same, or worse than last time.

Most plant apps answer “what is this?” and stop. The harder job shows up a week later: *is this the same problem, is it getting better, and what should I actually do?* PlantLens is built for that second question.

## The product loop

1. **Photograph the plant.** One image is enough. PlantLens reads only what that photo can support.
2. **Read a structured assessment.** Status, visible evidence, possible issues, and recommendations each stay in their own layer, with a certainty level on every claim.
3. **Confirm the species.** The model proposes an identity. A person confirms it or corrects it. Species-level care waits for that confirmation.
4. **Save the plant, or check in again.** The first save creates a named plant and its first observation. Later photos attach to that plant and are compared with the previous check-in.
5. **Open the plant.** The library shows the latest status. The plant page shows check-in history and, when the species is confirmed, a care profile for that species in this growing setup.

```text
Photo → assessment → human species review → plant record
                         ↑                        │
                         └── next check-in ← comparison
```

## What a good answer looks like

A useful PlantLens response is specific, cautious, and actionable. It does three jobs at once:

| Layer | What the user gets | What it is allowed to claim |
| --- | --- | --- |
| Visible observations | What the photo actually shows | Direct visual evidence only |
| Possible issues | A named concern plus the evidence behind it | An interpretation, with certainty |
| Recommendations | A next action, a reason, and a basis | Advice tied to evidence, a reasonable inference, or something the photo cannot show |
| Status | `healthy`, `watch`, `needs attention`, or `uncertain` | A decision about the visible plant, not a diagnosis of roots, soil moisture, or history |
| Missing information | Questions that would change the advice | Context the photo cannot contain |
| Review flag | A signal that a person should look again | Used when the image or the finding is too ambiguous to trust |

Certainty is `low`, `medium`, or `high`. PlantLens does not invent a percentage.

`uncertain` means the photograph itself is too unclear to assess. Missing watering history does not make a clear photo uncertain; that gap is listed as missing information instead.

## Product principles

These constraints are the product. They keep a confident model from becoming a confident-sounding guess.

**Evidence stays evidence.** Yellow leaves are an observation. Overwatering is an interpretation, and only when the photo supports it. The two are stored and shown separately so the user can disagree with the conclusion without losing the facts.

**The model proposes. The person confirms.** An AI species guess never becomes the plant’s identity on its own. Care guidance is generated only after a human confirms or corrects the species, and it is regenerated when that identity changes. A stale guide says which species it was written for.

**Advice names its basis.** Every recommendation is grounded in visible evidence, a reasonable inference, or missing information. When the photo cannot justify watering, feeding, or repotting, the suggested action is to check the thing the photo cannot show.

**Change is judged from evidence, not from silence.** A later check-in compares the new observation with the previous one. Something is “resolved” only when the new observation shows it is gone. Something is “new” only when the new observation supports that. Two identical status labels are not treated as proof that nothing changed. If yellowing eases while a new problem appears, the trend is `mixed`.

**Two comparisons, one saved check-in.** Status movement (`improving`, `stable`, `worsening`, `uncertain`) is computed in application code from the status scale. A second pass reads the structured observations and explains what changed, with limitations. If that explanation fails, the check-in is still saved and the status comparison remains.

**Care is about the species and the setup, not today’s diagnosis.** The care profile covers light, water, fertilizer, placement, temperature, humidity, and repotting for the confirmed species, then assesses how well the recorded growing context fits. It does not claim this plant needs water or fertilizer right now. Watering guidance prefers a check of the substrate over a calendar. Fertilizer guidance stays general and seasonal.

**The photo record belongs to the plant.** Each observation keeps the image, the full model output, the model and schema version, and the human species review. The plant itself is the thing that lasts: nickname, confirmed species, growing context, and care profile.

## Current product slice

Shipped in this version:

- Single-photo analysis with a fixed output contract
- Confirm or correct the species before it is stored as fact
- A plant library with latest photo, status, and last check-in
- A plant page with check-in history
- A follow-up check-in that compares against the previous observation
- A care profile generated from the confirmed species and any stored growing context (city, indoor / balcony / outdoor, light)

Intentionally out of this version:

- Accounts and shared households. The app talks to the database from the server only.
- A screen for editing growing context. The plant record can hold city, placement, and light, and the care profile uses them when they are present. The current UI shows them; it does not yet collect them.
- Watering logs, reminders, weather, and multi-photo angles. One photo is the unit of a check-in.

## Stack

- [Next.js](https://nextjs.org) App Router for the product UI and API
- [Groq](https://groq.com) for vision analysis, longitudinal comparison, and care profiles, constrained with JSON schema
- [Zod](https://zod.dev) as the application contract for every model response
- [Supabase](https://supabase.com) Postgres for plants and observations, and private Storage for photos

Photos stay in a private `plant-photos` bucket. The library receives short-lived signed URLs. Browser clients have no direct table access.

## Run it locally

Requirements: Node.js, a Groq API key, and a Supabase project.

1. Install dependencies.

```bash
npm install
```

2. Create `.env.local` in the project root:

```bash
GROQ_API_KEY=
SUPABASE_URL=
SUPABASE_SECRET_KEY=
```

`SUPABASE_SECRET_KEY` is the server secret key. It is used only in Route Handlers.

3. Apply the SQL in `supabase/migrations/` in filename order.

4. Create a private Storage bucket named `plant-photos`.

5. Start the app.

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Where the product lives

| Path | Role |
| --- | --- |
| `app/page.tsx` | Analyze a photo, review the species, save a plant or a check-in |
| `app/plants/page.tsx` | Library of saved plants |
| `app/plants/[plantId]/page.tsx` | One plant: status, history, care profile |
| `app/api/analyze/route.ts` | Photo → structured assessment |
| `app/api/plants/route.ts` | Create a plant and load the library |
| `app/api/plants/[plantId]/observations/route.ts` | Save a later check-in and compare it |
| `app/api/plants/[plantId]/care-profile/route.ts` | Generate care guidance after species confirmation |
| `lib/plant-analysis-schema.ts` | Assessment contract |
| `lib/plant-comparison-schema.ts` | Change-over-time contract |
| `lib/plant-care-profile-schema.ts` | Species care contract |
| `lib/compare-observations.ts` | Deterministic status comparison |
| `supabase/migrations/` | Plants, observations, comparison, growing context, care profile |

Model and schema versions live in `lib/plant-analysis-config.ts` so a stored observation can be traced to the system that produced it.
