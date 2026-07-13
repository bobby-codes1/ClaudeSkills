# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is not an application codebase — it's a Claude Code skills project. There is no build, lint, or test tooling; the only content is Claude Code skill definitions under `.claude/skills/`.

## Structure

```
.claude/skills/skill-builder/
  SKILL.md       # The skill-builder skill itself
  reference.md   # Detailed technical reference the skill links to
```

Any new skill added to this project should follow the same layout: `.claude/skills/<skill-name>/SKILL.md`, with longer reference material split into companion files (e.g. `reference.md`) rather than inlined.

## The skill-builder skill

`skill-builder` (`.claude/skills/skill-builder/SKILL.md`) is a meta-skill: it guides the creation and auditing of *other* Claude Code skills in this or any project. It has two modes:

- **Mode 1 — Build a new skill**: runs a structured discovery interview (goal/name, trigger phrasing, step-by-step process, inputs/outputs, guardrails, confirmation) before writing any files.
- **Mode 2 — Audit an existing skill**: a checklist covering frontmatter, content, integration, and quality.

`reference.md` is the companion file it points to for the full frontmatter field reference, the invocation control matrix (`disable-model-invocation` vs `user-invocable`), `allowed-tools` syntax, advanced patterns (`context: fork`, dynamic `!command` injection, hooks), and troubleshooting. When editing `SKILL.md`, keep detailed reference material in `reference.md` rather than growing `SKILL.md` past ~500 lines.

## The edu-infographic skill

`edu-infographic` (`.claude/skills/edu-infographic/SKILL.md`, `/edu-infographic [topic]`) generates a brand-consistent educational infographic PNG for a given topic. It drafts a concept, confirms it with the user, then generates the image via kie.ai's Nano Banana API using colors/typography from the skill's `brand-guidelines.md` (currently a placeholder "Yebi Studios" brand).

- Requires `KIE_AI_API_KEY` in the project's root `.env` (gitignored) — the skill refuses to call the API without it.
- Outputs land in `output/edu-infographic/<topic-slug>.png`.
- Each run costs a paid API call, so the skill confirms the concept with the user before generating.

## Working in this repo

- When asked to create or modify a skill, invoke/follow `skill-builder` rather than writing SKILL.md files ad hoc — it encodes the project's conventions (frontmatter rules, file layout, discovery-before-building).
- Skill names must match their directory name (lowercase, hyphens, max 64 chars).
- Keep each skill's own SKILL.md and reference.md consistent with each other — reference.md is authoritative for field-level detail; SKILL.md should stay high-level and link out rather than duplicate it.
