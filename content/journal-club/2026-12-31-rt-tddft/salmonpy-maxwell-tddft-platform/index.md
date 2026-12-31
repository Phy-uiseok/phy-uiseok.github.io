---
roundup: 2026-12-31-rt-tddft
title: "SALMONpy: A modular platform for light-matter simulations and AI-assisted research"
date: 2026-12-31
draft: true
summary: "A Python framework couples classical electromagnetic propagation to independently configured real-time TDDFT regions, with feedback in both directions."
tags: [Maxwell-TDDFT, FDTD, hybrid functionals, software, RT-TDDFT]
paper:
  title: "SALMONpy: A modular platform for light-matter simulations and AI-assisted research"
  authors: "Tomohito Otobe, Mizuki Tani, Shunsuke Yamada, Takeshi Iwasa"
  venue: "arXiv"
  year: "2026"
  doi: ""
  arxiv: "2612.44449"
recommended_by: AI-curated weekly digest
---

## Bibliographic info

- **Title:** SALMONpy: A modular platform for light-matter simulations and AI-assisted research
- **Authors:** Tomohito Otobe, Mizuki Tani, Shunsuke Yamada, Takeshi Iwasa
- **Venue:** arXiv:2612.44449, submitted Dec 28, 2026
- **Link:** <https://arxiv.org/abs/2612.44449>

## Summary

Light propagation through a nanostructure is a macroscopic problem, but the response of a small active region may need a quantum treatment.
SALMONpy places RT-TDDFT regions inside a finite-difference time-domain (FDTD) Maxwell simulation and describes the surroundings with dielectric models.
Each quantum region has its own grid, functional, and share of MPI ranks.
In a TiO₂/SiO₂ multilayer cavity, a single silicon site treated with the HSE06 hybrid functional receives the local vector potential and returns its current to the field solver.
In a second example, an acetylene molecule 2.56 nm from a gold ellipsoid is driven by spatially varying electric and magnetic fields and acts back through its induced dipole.

## What is new

- Drops the equal-size processor groups of the conventional SALMON multiscale driver, so computing resources can follow the cost of each quantum region.
- Restarts a coupled field-and-electron calculation on a different MPI layout.
- Exposes a common interface to outside solvers, demonstrated with the all-electron code exciting, and a machine-readable catalog intended for AI coding assistants.

## Open questions

- How does the cost scale when many hybrid-functional regions are coupled at once?
- When does the back-action of a single molecule on the optical field become large enough to measure?
- How should convergence be judged when the field solver and the electrons use very different time steps?

← [Back to the roundup](../)
