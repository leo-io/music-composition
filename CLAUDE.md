# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **not an application** — it's the source for the `music-composition` Agent Skill: a `SKILL.md` + `references/` + `assets/` knowledge base that gets loaded by an AI agent (Claude, or any harness implementing the Agent Skills standard) to help with music composition, theory, songwriting, and arrangement. There is no build, no runtime, and essentially no application code — the only script is a maintainer-facing regression checker.

Two very different audiences read this repo:
- **The agent at runtime** reads `SKILL.md` → `references/00-navigation.md` → a handful of routed reference files. It should never need to read `MAINTENANCE.md` or the release/validation docs.
- **The maintainer (you, when asked to edit this repo)** reads `MAINTENANCE.md` for conventions before adding or restructuring content.

## Commands

```bash
python scripts/music_theory_sanity_check.py
```

This is the only executable in the repo. It checks for broken internal Markdown links, known high-risk music-theory regressions (e.g. misspelled altered-dominant tensions, wrong interval spellings), risky cultural-shortcut terminology (e.g. "exotic", "ethnic flavor"), missing snapshot notes in current-sensitive files, and presence of required release/validation files. **Run it after editing any file under `references/` or `assets/`, or after adding/removing/renaming files.** It's a regression net, not proof of musical correctness — it won't catch new mistakes it doesn't have a pattern for.

There is no test suite, linter, or build step beyond this script.

## Architecture: how content is organized and routed

The skill is designed around **lazy, minimal loading** — the agent should read 1–3 files per request, never the whole tree. This shapes how content must be written and where it goes:

- `SKILL.md` — the only file guaranteed to be loaded. Philosophy, top-level structure, notation conventions, and the instruction to consult `references/00-navigation.md` next. Keep it a routing layer, not a content dump.
- `references/00-navigation.md` — maps user-request patterns to specific reference files. **Any time a file is added, moved, or renamed under `references/` or `assets/`, this file must be updated** — it's the only routing mechanism the agent has.
- `references/<topic>/*.md` — synthesized, longer-form content (harmony, melody, form, orchestration, genres, instrument-idiom, etc.). Meant to be read and reasoned over, not quoted verbatim.
- `assets/*.md` — short, quotable cheat sheets and templates (progressions catalog, voicings, response templates, diagnostic checklists). Meant to be quoted directly.
- `references/genres/*.md` and `references/research/*.md` — content that goes stale. These carry **snapshot notes** (a "reviewed as of" date) rather than claims of being permanently current; the sanity checker enforces their presence in these directories.
- `references/validation/*.md`, `RELEASE-NOTES-*.md`, `VALIDATION-*.md`, `KNOWN-LIMITATIONS.md`, `RC1-*-decision-memo-*.md` — release-process audit trail, maintainer/reader-facing, not agent-facing.
- `benchmarks/` — evaluation harness and results showing the skill changes model behavior (blind comparison vs. baseline, native lazy-loading trace). `run_eval.py` runs prompts, `make_charts.py` renders the comparison charts in `benchmarks/charts/`.

## File conventions (required when adding/editing reference files)

Every file under `references/**/*.md` should follow this shape (defined fully in `MAINTENANCE.md`):

1. `# Title` matching the topic
2. Short (2–4 sentence) opening paragraph defining the topic
3. Cross-link paragraph to adjacent files
4. `## When to consult this file` — concrete user-ask triggers (this is what the agent uses to decide relevance, not an abstract topic description)
5. Body under `##` headers
6. `## Common pitfalls when advising` (where applicable)
7. `## Quick decision matrix` table (where applicable)
8. `## Cross-references` at the very end

`assets/` files are looser but still need a title, one framing paragraph, and a cross-references section.

Tone/style rules maintainers enforce (see `MAINTENANCE.md` for the full list): third person ("the user", "the composer") rather than "you"; no lists under three items (use prose instead); tables for symbol-to-meaning and decision matrices; no moralizing about technique ("this is convention, not law"); genre-specific standards never applied across genres; concrete examples, real songs preferred over invented ones; keep files under ~600 lines (split by sub-topic if longer).

Notation conventions (defined once in `SKILL.md`, used everywhere): chord symbols like `Cmaj7`, `Dm7`, `G7♭9`, `B♭/D`; Roman numerals like `I`, `vi`, `V7`, `ii⁶`, `vii°⁷`, `iiø7`, `♭VI`, `V/V`; scientific pitch notation (`C4` = middle C) when register matters.

## Adding new content — checklist

1. Add the file in the right `references/<topic>/` or `assets/` location, following the file conventions above.
2. Update `references/00-navigation.md` (routing table / genre table / asset map, as relevant).
3. If it's genre or research content, include a snapshot note.
4. Run `python scripts/music_theory_sanity_check.py`.
5. Record substantial validation work in the relevant `references/validation/` doc.
6. Bump version per the table in `README.md` (typo/link fix → `v1.0.x`; new genre/workflow/research doc → `v1.1`; larger structural change → `v2.0` candidate).

## Content sensitivities

- Avoid reducing culturally specific traditions to generic "flavor" — name the tradition, region, language, function, rhythm system, and instrumentation instead. The sanity checker flags known offending phrases (`exotic`, `ethnic flavor`, `world flavor`, `Asian flavor`, etc.).
- Style/artist references should be translated into craft variables (tempo, groove, harmonic density, form, arrangement density) rather than encouraging reproduction of protected melody, lyrics, riffs, or samples — see `references/research/style-reference-and-copyright.md` and `KNOWN-LIMITATIONS.md`.
