---
name: edu-infographic
description: Use when someone asks to create an educational infographic, explain a concept visually, or generate a visual explainer graphic. Generates a brand-consistent infographic PNG using kie.ai's Nano Banana image model.
argument-hint: [topic]
---

## What This Skill Does

Turns a topic into a brand-consistent educational infographic PNG. Claude drafts a content concept, combines it with [brand-guidelines.md](brand-guidelines.md) (Yebi Studios' interim colors/typography/style), and generates the image via kie.ai's Nano Banana model.

## Prerequisites

- `KIE_AI_API_KEY` must be set in the project's `.env` file. If it's empty, stop and tell the user to add their key before continuing — never call the API without it.
- Read [brand-guidelines.md](brand-guidelines.md) fresh every run. Don't assume values from a previous run.

## Steps

1. **Determine the topic**
   - If `$ARGUMENTS` is provided, use it as the topic.
   - Otherwise, ask the user what the infographic should explain.

2. **Load context**
   - Read [brand-guidelines.md](brand-guidelines.md) for colors, typography, and style rules.
   - Read `KIE_AI_API_KEY` from the project's `.env`. If missing/empty, stop and tell the user to fill it in — do not proceed to Step 5.

3. **Draft the concept**
   - Write a short concept: 3-6 key facts/points, a suggested visual structure (linear flow, hub-and-spoke, comparison, etc.), and a central visual metaphor.
   - Show the concept to the user and get confirmation or adjustments before generating — this avoids spending an API call on the wrong direction.

4. **Build the image prompt**
   - Combine the confirmed concept with the brand guidelines' hex colors, typography feel, and style notes into one descriptive generation prompt. Be explicit about colors, the tech-but-friendly mood, layout, and that all on-image text must be legible and accurate to the concept.

5. **Generate the image**
   ```bash
   curl -s -X POST https://api.kie.ai/api/v1/jobs/createTask \
     -H "Authorization: Bearer $KIE_AI_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{
       "model": "google/nano-banana",
       "input": {
         "prompt": "<generated prompt>",
         "output_format": "png",
         "aspect_ratio": "4:5"
       }
     }'
   ```
   Extract `data.taskId` from the JSON response.

6. **Poll for the result**
   - Poll `GET https://api.kie.ai/api/v1/jobs/recordInfo?taskId=<taskId>` (same `Authorization` header) every ~5 seconds.
   - Stop and report failure if `state` is `fail`, or after ~24 attempts (~2 minutes) with nothing.
   - On `state: success`, parse `resultJson` for the generated image URL.

7. **Download and save**
   - Slugify the topic and download the image to `output/edu-infographic/<topic-slug>.png` (create the directory if needed).
   - If a file already exists at that path, append a numeric suffix (`-2`, `-3`, ...) rather than overwriting.

8. **Report**
   - Tell the user the saved file path.

## Notes / Guardrails

- Never call the generation endpoint (Step 5) without a real `KIE_AI_API_KEY` value.
- Never generate without the user confirming the Step 3 concept first — each generation call costs money.
- If [brand-guidelines.md](brand-guidelines.md) is missing real values or looks like an unfilled stub, ask the user for brand details instead of inventing them.
- Don't auto-retry a failed generation more than once without telling the user first.
- Never hardcode the API key in this file or in any generated script — always read it from `.env`.
