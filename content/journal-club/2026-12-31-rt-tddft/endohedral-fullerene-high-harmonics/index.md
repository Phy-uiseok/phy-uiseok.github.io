---
roundup: 2026-12-31-rt-tddft
title: "Enhanced ultrafast interactions of single molecule and femtosecond lasers in endohedral-fullerenes probed with high harmonic generation"
date: 2026-12-31
draft: true
summary: "Real-time TDDFT shows that a C₆₀ cage reshapes high-harmonic emission and strengthens the laser ionization of the molecule trapped inside it."
tags: [high-harmonic generation, strong-field physics, fullerenes, RT-TDDFT, Octopus]
paper:
  title: "Enhanced ultrafast interactions of single molecule and femtosecond lasers in endohedral-fullerenes probed with high harmonic generation"
  authors: "Km Akanksha Dubey, Ofer Neufeld"
  venue: "arXiv"
  year: "2026"
  doi: ""
  arxiv: "2612.45633"
recommended_by: AI-curated weekly digest
---

## Bibliographic info

- **Title:** Enhanced ultrafast interactions of single molecule and femtosecond lasers in endohedral-fullerenes probed with high harmonic generation
- **Authors:** Km Akanksha Dubey, Ofer Neufeld
- **Venue:** arXiv:2612.45633, submitted Dec 28, 2026
- **Link:** <https://arxiv.org/abs/2612.45633>

## Summary

The authors ask whether a fullerene cage can act as a nanoscale environment that strengthens the coupling of a single molecule to intense light.
They propagate the Kohn–Sham equations in real time with the Octopus code for C₆₀ containing H₂O, N₂, CaF, or SrF, using the adiabatic local density approximation with a self-interaction correction and frozen nuclei.
The default drive is an eight-cycle, 800 nm pulse at 10¹⁴ W/cm².
For caged water, the harmonic spectrum departs from any sum of the separate C₆₀ and water responses: the 3rd and 9th harmonics are nearly doubled, and a sharp minimum appears near 32.5 eV.
Ionization from the four water-like orbitals grows by about a factor of ten in total. It is suppressed early in the pulse, when the cage screens the field, and enhanced from around the peak onward.

## What is new

- Separates two effects of the cage by freezing the Kohn–Sham potential: the 9th-harmonic enhancement survives and is attributed to orbital hybridization, whereas the 3rd-harmonic enhancement vanishes and is attributed to coupled electron dynamics.
- Finds that dynamical electron–electron interactions lower the harmonic yield of C₆₀ and H₂O@C₆₀ by one to two orders of magnitude relative to independent particles, with little effect near the cutoff.
- Identifies angle-dependent harmonic yields as a possible probe of the caged molecule, including a shift of about 15° in the emission pattern.

## Key equation

The propagated equation in the length gauge (atomic units) is

$$ i\,\partial_t \,|\phi_i^{\rm KS}(\mathbf r,t)\rangle = \left[-\tfrac12\nabla^2 + V_{\rm KS}(\mathbf r,t) - \mathbf E(t)\cdot\mathbf r\right]|\phi_i^{\rm KS}(\mathbf r,t)\rangle . $$

The independent-particle comparison sets $V_{\rm KS}(\mathbf r,t)=V_{\rm KS}(\mathbf r,0)$.

## Open questions

- How sensitive are the orbital-resolved ionization ratios to the choice of functional and self-interaction correction?
- Would the angular fingerprints survive the imperfect molecular alignment of a real gas-phase sample?
- Does nuclear motion of the caged molecule matter for longer pulses?

← [Back to the roundup](../)
