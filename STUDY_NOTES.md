# Study Notes spec

Study notes record **only what the owner has understood and explained in their own words** during a study session.
Claude acts as checker/challenger in those sessions; it does not add material the owner did not explain.
This file is the single source of truth for the format. Study sessions must read it before writing a note.

## Tracks and paths

```
content/study-notes/
├── open-systems/<slug>/index.md        # Open Quantum Systems track
└── condensed-matter/<slug>/index.md    # Condensed Matter Theory track
```

- `<slug>`: `uNN-short-topic` (e.g. `u03-born-markov-redfield`), where `NN` is the curriculum unit number.
- Curricula (reading lists and unit plans) live in `study/curriculum-open-systems.md` and `study/curriculum-condensed-matter.md`.

## Front matter

```yaml
---
title: "Born–Markov and the Redfield equation"
date: 2026-12-20
draft: true                       # owner publishes from https://phy-uiseok.github.io/admin/
track: open-systems               # or condensed-matter
unit: 3
summary: "<one sentence, own words>"
tags: [Redfield, Born-Markov]
readings:
  - "Breuer & Petruccione, The Theory of Open Quantum Systems (OUP, 2002), Ch. 3.3"
---
```

## Body (English)

1. `## What I understood` — the owner's explanation, edited only for clarity and grammar.
   Do not add steps, interpretations, or results the owner did not state.
2. `## Key equations` — only equations the owner derived or explicitly worked with in the session (LaTeX, `$$ … $$`).
3. `## Example` — optional; a worked example the owner did.
4. `## Still unclear` — points the owner flagged as not yet understood (keep them; they are part of the record).
5. `## Readings` — the items from `readings:` with links.

## Rules

- Never mark a note `draft: false`; the owner publishes it.
- Citations only as verified in the curriculum file or checked during the session; otherwise write "(unverified)".
- No long quotations from books or papers; paraphrase.
- Commit message: `Study note draft: <track> <slug>`; author `Uiseok Jeong <Phy-uiseok@users.noreply.github.com>`; push to `main`.
