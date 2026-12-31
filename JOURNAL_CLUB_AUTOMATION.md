# Journal Club automation spec

Weekly digests (scheduled tasks) post **drafts** here. The owner reviews and publishes them.
This file is the single source of truth for the format. Scheduled runs must read it before writing.

## Structure (roundup → paper posts)

```
content/journal-club/<YYYY-MM-DD>-<series>/          # one roundup per digest run
├── _index.md                                        # roundup post (A)
└── <paper-slug>/index.md                            # one post per ★★★ paper (B)
```

- `<YYYY-MM-DD>`: the run date (Asia/Seoul).
- `<series>`: `hot-materials` (Monday digest), `density-matrix` (Wednesday digest), or `rt-tddft` (Friday digest:
  materials and phenomena in light–matter interaction studied with real-time TDDFT).
- `<paper-slug>`: lowercase, hyphenated, ≤ 6 words from the title (e.g. `kv2se2o-spin-splitting-arpes`).
- If the directory already exists, do not overwrite it; append `-2` to the directory name.

## Draft flags (owner publishes from the web editor)

Every file written by a scheduled run must start as a draft:

- Roundup `_index.md`: `draft: true` and `series: <series>`.
- Each paper post: `draft: true` and `roundup: <YYYY-MM-DD>-<series>` (the folder name of its roundup).

Do **not** use YAML anchors or `cascade` for drafts. The owner publishes each page by unticking
"Draft" at https://phy-uiseok.github.io/admin/ (Sveltia CMS), or by setting `draft: false` on GitHub.

## Roundup `_index.md`

```yaml
---
title: "Hot Materials Roundup — Week of Dec 21, 2026"      # or "Density-Matrix & Open Systems Roundup — Week of …", "Real-Time TDDFT & Light–Matter Roundup — Week of …"
date: 2026-12-21
draft: true
series: hot-materials                                      # or density-matrix, rt-tddft
summary: "<one sentence, ≤ 30 words>"
tags: [roundup, hot-materials]                             # or [roundup, density-matrix], [roundup, rt-tddft]
---
```

Body (English):
1. One-paragraph overview of the week (2–4 sentences, own words).
2. `## Highlights` — for hot-materials: the materials ranking (3–5 bullets, one line each);
   for density-matrix and rt-tddft: 2–3 trend bullets.
3. `## Papers` — every verified paper as one bullet:
   `**Title** — Authors (first author et al.), *Journal or arXiv:ID* (date). One-sentence summary. [link](https://doi.org/… or https://arxiv.org/abs/…)`
   For ★★★ papers, append ` → [notes](<paper-slug>/)`.
4. Closing line, italic:
   `*Curated with AI assistance from public abstracts; summaries may contain errors — consult the original papers.*`

## Paper post `<paper-slug>/index.md` (★★★ papers only)

```yaml
---
roundup: 2026-12-21-hot-materials                          # folder name of the parent roundup
title: "<paper title>"
date: 2026-12-21
draft: true
summary: "<one sentence, own words>"
tags: [<material or method tags>]
paper:
  title: "<paper title>"
  authors: "<First Author, Second Author, … (et al. if > 6)>"
  venue: "<Journal or arXiv>"
  year: "2026"
  doi: "<DOI or empty>"
  arxiv: "<arXiv ID or empty>"
recommended_by: AI-curated weekly digest
---
```

Body (English):
- `## Bibliographic info` — title, authors, venue, link.
- `## Summary` — 3–5 sentences in own words.
- `## What is new` — 2–3 bullets on the advance relative to prior work.
- `## Key equation` — optional; include only if the equation is stated in the verified abstract/paper. Use `$$ … $$`.
- `## Open questions` — 1–3 bullets of general scientific questions (not about the owner's own code).
- Final line: `← [Back to the roundup](../)`

## Content rules (public site)

- **Exclude**: the owner's code status, research gaps, action priorities, "RT-TDDFT implications" boxes,
  anything about private/unpublished work, and any paper marked 미확인 / ID 미확인 / unverified.
- Bibliographic data only if verified in this run (arXiv/DOI page or search result).
- Summaries in own words; never paste abstracts. At most one direct quote per paper, under 15 words.
- No images copied from papers.

## Commit

- Commit message: `Journal Club draft: <series> <YYYY-MM-DD>`
- Author: `Uiseok Jeong <Phy-uiseok@users.noreply.github.com>`
- Push to `main`. The site rebuild skips drafts, so nothing becomes public until the owner unticks Draft.
