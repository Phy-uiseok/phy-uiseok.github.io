---
title: "Real-Time TDDFT & Light–Matter Roundup — Week of Dec 31, 2026"
date: 2026-12-31
draft: true
series: rt-tddft
summary: "High harmonics from molecules caged in C₆₀, light-and-heat-driven electron trapping on TiO₂, a new Maxwell–TDDFT platform, and shorter propagations for optical spectra."
tags: [roundup, rt-tddft]
---

This first roundup on real-time time-dependent density functional theory (RT-TDDFT) covers Dec 24–31, 2026.
Two application papers follow electrons under strong or femtosecond excitation, in fullerene-caged molecules and at a CO₂/TiO₂ interface.
The rest of the week was methodological: a Python platform that couples Maxwell and TDDFT solvers, and two signal-processing schemes that extract optical spectra from short trajectories.
No new RT-TDDFT study of laser-driven magnetism or bulk photocurrents turned up in this week's search.

## Highlights

- **Strong-field response of nanostructured hosts** — a C₆₀ cage first screens and then amplifies the ionization of the molecule inside it, which a static cage potential would not capture.
- **Light and lattice temperature acting together** — on TiO₂(110), photoexcitation alone does not trap electrons on CO₂; moderate thermal motion is also needed.
- **Lower cost per spectrum** — dynamic mode decomposition and ESPRIT both recover the main peaks of a 20,000-step Fourier spectrum from 5,000 steps in small organic molecules.

## Papers

### New this week

- **Enhanced ultrafast interactions of single molecule and femtosecond lasers in endohedral-fullerenes probed with high harmonic generation** — K. A. Dubey, O. Neufeld, *arXiv:2612.45633* (Dec 28, 2026). TDDFT simulations show that caging water in C₆₀ leaves fingerprints in the harmonic spectrum and raises the ionization of water-like orbitals about tenfold. [arXiv](https://arxiv.org/abs/2612.45633) → [notes](endohedral-fullerene-high-harmonics/)
- **Thermally Gated Photoinduced Electron Trapping and CO₂ Activation on TiO₂** — X. Yan, Z. Liu, D. Lei et al., *J. Am. Chem. Soc.* (Dec 24, 2026). RT-TDDFT molecular dynamics finds a nonmonotonic role of temperature in stabilizing a photogenerated electron on adsorbed CO₂. [DOI](https://doi.org/10.1021/jacs.6c16845) → [notes](photothermal-co2-electron-trapping-tio2/)
- **SALMONpy: A modular platform for light-matter simulations and AI-assisted research** — T. Otobe, M. Tani, S. Yamada, T. Iwasa, *arXiv:2612.44449* (Dec 28, 2026). A Python layer embeds semilocal or hybrid RT-TDDFT regions in a finite-difference time-domain Maxwell simulation, with feedback in both directions. [arXiv](https://arxiv.org/abs/2612.44449) → [notes](salmonpy-maxwell-tddft-platform/)
- **High-Resolution Estimation of Optical Spectra from Short-Time RT-TDDFT Data Using SVD-ESPRIT** — Y. Zempo, S. S. Kano, *arXiv:2612.46742* (Dec 29, 2026). A subspace method gives excitation energies and damping rates from short dipole signals, reproducing the lowest bright lines of ethylene and the acenes within 0.01 eV of a four-times-longer reference. [arXiv](https://arxiv.org/abs/2612.46742)
- **Spectrum Analysis of Real-Time TDDFT Time-Series Data Using Dynamic Mode Decomposition** — N. Tani, S. S. Kano, Y. Zempo, *arXiv:2612.46712* (Dec 29, 2026). Delay-embedded mode decomposition yields peak positions off the Fourier grid and resolves closely spaced band-edge peaks in fluorene oligomers. [arXiv](https://arxiv.org/abs/2612.46712)

### Related real-time dynamics

- **Ultrafast Spin Dynamics during Adsorption of Chiral Molecules from First Principles** — U. Pototschnig, Y. Paltiel, C. Herrmann, *ChemRxiv* (Dec 29, 2026). Relativistic RT-TDDFT follows methyl lactate landing on gold and gold-capped nickel and finds a transient, handedness-dependent spin polarization; the drive here is adsorption, not light. [DOI](https://doi.org/10.26434/chemrxiv.15015099/v1)

### Slightly earlier

- **Electron excitation probability in dielectrics under two-color intense laser fields** — M. Tani, K. L. Ishikawa, T. Otobe, *Phys. Rev. B* (Dec 21, 2026). An analytical excitation rate for two-color driving is tested against TDDFT for quartz and agrees within a factor of order unity, except just above the 400 nm channel closing. [DOI](https://doi.org/10.1103/bzwn-y625)
- **QuanticsKS: A quantics tensor train algorithm for equilibrium and time-dependent density functional theory calculations** — L. Kuang, J. Chen, *arXiv:2612.35517* (Dec 21, 2026). Tensor-train compression of Kohn–Sham orbitals is demonstrated for ground states and for the absorption and high-harmonic spectra of H₂. [arXiv](https://arxiv.org/abs/2612.35517)

*Curated with AI assistance, mostly from public abstracts; summaries may contain errors — consult the original papers.*
