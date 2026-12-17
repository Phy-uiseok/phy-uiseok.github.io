# Open Quantum Systems — Study Curriculum

## How to use

Work through the units in order. Each unit takes about 1–2 weeks. Do the core reading first, then derive the "key results" on paper without looking at the text. Write the answers to the self-check questions in your own words: those answers are what go into the study-note page. Bracketed numbers such as [3] point to the master reading list at the end. Where a free arXiv version exists it is linked. Book chapter numbers are the ones checked against the publisher or library table of contents. Where only the chapter (not the section) could be checked, only the chapter is given.

## Prerequisites

- Graduate quantum mechanics: Schrödinger, Heisenberg and interaction pictures; time-dependent perturbation theory; Fermi's golden rule.
- Second quantization for fermions and bosons; harmonic-oscillator (phonon) algebra.
- Equilibrium statistical mechanics: canonical ensemble, thermal correlation functions, fluctuation–dissipation theorem.
- Linear algebra on operator spaces: tensor products, partial trace, positive operators, superoperators (vectorization of ρ).
- Basic Green's functions at equilibrium (retarded/advanced, spectral function) are helpful for Unit 7.
- Familiarity with real-time propagation of Kohn–Sham orbitals or density matrices, and with electron–phonon matrix elements (DFPT), helps with Units 8 and 10.

## Units

### Unit 1 — Density matrices and quantum operations (CPTP maps, Kraus, Stinespring)

- Goals:
  - Explain why a subsystem must be described by a density matrix and how the partial trace defines the reduced state.
  - Show that "unitary on system + environment, then trace out" always gives a map with a Kraus (operator-sum) representation, and explain why such maps are completely positive and trace preserving (CPTP).
  - Tell positivity apart from complete positivity, using the transpose map as the standard counterexample.
- Core reading:
  - Nielsen & Chuang [1], Ch. 8 "Quantum noise and quantum operations".
  - Rivas & Huelga [3] (free arXiv version), Secs. 4.1–4.3 (dynamical maps, universal dynamical maps, contractions).
- Optional deeper reading:
  - Breuer & Petruccione [2], Ch. 2 "Quantum Probability" (the parts on density matrices and quantum operations).
  - Lidar [5], the early sections on CP maps (free).
- Key results to be able to derive:
  - Operator-sum form from a system–environment unitary with a product initial state: $\rho_S \mapsto \sum_k K_k \rho_S K_k^\dagger$, with $\sum_k K_k^\dagger K_k = \mathbb{1}$.
  - Unitary freedom of Kraus operators; Choi matrix positivity as the test for complete positivity.
  - Amplitude damping and dephasing channels for a qubit, written as Kraus maps.
- Self-check questions:
  1. Why does an initially correlated system–environment state spoil the derivation of a CPTP reduced map?
  2. Give a map that is positive but not completely positive, and explain what goes wrong when it acts on half of an entangled state.
  3. How many independent Kraus operators can a CPTP map on a d-level system need at most, and why?

### Unit 2 — System–bath models: spin-boson, Caldeira–Leggett, spectral density

- Goals:
  - Write the Caldeira–Leggett Hamiltonian (particle linearly coupled to a harmonic bath) and the spin-boson Hamiltonian, and explain the role of the counterterm.
  - Define the bath spectral density J(ω) and explain how ohmic, sub-ohmic and super-ohmic baths differ physically.
  - Relate J(ω) to the bath correlation function and to classical friction (the quantum Langevin equation).
- Core reading:
  - Weiss [4], Ch. 3 "System-plus-reservoir models" (Sec. 3.1, harmonic oscillator bath with linear coupling) and Ch. 2 (survey of approaches) for orientation.
  - Leggett et al. [7], the review of the dissipative two-state (spin-boson) problem; read the model setup and the overview of dynamical regimes.
- Optional deeper reading:
  - Caldeira & Leggett [6], original influence-functional treatment of quantum Brownian motion.
  - Grabert, Schramm & Ingold [8], long review of the functional-integral approach.
- Key results to be able to derive:
  - Elimination of the bath coordinates gives a friction kernel set by J(ω). For an ohmic bath, $J(\omega) = \eta\,\omega$ (up to a cutoff), which gives memoryless friction in the classical limit.
  - Bath correlation function at temperature T: $C(t) = \int_0^\infty \frac{d\omega}{\pi} J(\omega)\left[\coth\frac{\beta\hbar\omega}{2}\cos\omega t - i\sin\omega t\right]$.
  - Mapping of an electron–phonon Hamiltonian linear in phonon displacements onto this "linear coupling to oscillators" form.
- Self-check questions:
  1. What does the spectral density encode that the individual bath-mode frequencies and couplings do not?
  2. Why is a counterterm added in Caldeira–Leggett, and what would happen to the potential without it?
  3. In the spin-boson model, which qualitative behaviours change with the exponent s in J(ω) ∝ ω^s? Describe them in words.

### Unit 3 — Projection operators: Nakajima–Zwanzig and time-convolutionless (TCL) equations

- Goals:
  - Set up the projector P (for example, P ρ = Tr_B(ρ) ⊗ ρ_B) and its complement Q, and derive the exact Nakajima–Zwanzig (NZ) equation with its memory kernel.
  - Derive the exact time-local TCL form and explain when it exists (invertibility condition).
  - Expand both to second order and compare the second-order TCL (TCL2) result with the Born–Redfield equation of Unit 4.
- Core reading:
  - Breuer & Petruccione [2], Ch. 9 "Projection Operator Techniques".
  - Rivas & Huelga [3], Sec. 6.1 (Nakajima–Zwanzig equation) and Sec. 7.2 (time-convolutionless forms).
- Optional deeper reading:
  - de Vega & Alonso [12], the sections on projection-operator master equations (free arXiv version).
- Key results to be able to derive:
  - NZ equation: $\frac{d}{dt}\mathcal{P}\rho(t) = \int_0^t ds\,\mathcal{K}(t,s)\,\mathcal{P}\rho(s) + \mathcal{I}(t)$, where the inhomogeneous term $\mathcal{I}$ vanishes for factorized initial states.
  - TCL2 generator equals the time-dependent Redfield generator. TCL and NZ agree at second order only after the Markov limit.
- Self-check questions:
  1. What physical assumption is hidden in the choice of projector P, and when is it a bad choice?
  2. Why can a time-local (TCL) equation describe memory effects at all?
  3. What breaks when the TCL generator fails to exist (when the dynamical map is not invertible)?

### Unit 4 — Born–Markov approximation and the Redfield equation

- Goals:
  - Carry out the Born (weak-coupling) and Markov approximations step by step and say what time-scale separation each one needs.
  - Write the Bloch–Redfield equation in the system eigenbasis and identify rates and Lamb-shift-type terms.
  - Explain why Redfield can violate positivity, and when this matters in practice.
- Core reading:
  - Breuer & Petruccione [2], Ch. 3, Sec. 3.3 "Microscopic derivations", Sec. 3.3.1 "Weak-coupling limit".
  - Rivas & Huelga [3], Sec. 6.2 (weak coupling limit, including the subsection on the secular approximation and positivity).
- Optional deeper reading:
  - Manzano [9], short tutorial with a worked microscopic derivation (open access).
  - Lidar [5], the master-equation chapters (free).
- Key results to be able to derive:
  - Redfield (Born–Markov) equation in the interaction picture: $\dot{\rho}_S(t) = -\frac{1}{\hbar^2}\int_0^\infty ds\,\mathrm{Tr}_B\big[H_I(t),[H_I(t-s),\rho_S(t)\otimes\rho_B]\big]$.
  - Rates written as one-sided Fourier transforms of the bath correlation function, evaluated at Bohr frequencies.
  - Detailed balance of the rates from the KMS property of a thermal bath.
- Self-check questions:
  1. State the two time scales that must be well separated for the Markov approximation, and estimate them for electrons coupled to optical phonons.
  2. Why does replacing ρ_S(s) by ρ_S(t) inside the integral (the Redfield step) not by itself give a Markovian semigroup?
  3. Give a concrete situation in which Redfield gives negative populations.

### Unit 5 — Secular approximation, GKSL/Lindblad form, and beyond-secular Lindblad equations

- Goals:
  - Derive the Davies/quantum-optical master equation from Redfield by the secular (rotating-wave) approximation and show that it has GKSL form.
  - State the GKSL/Lindblad theorem for generators of quantum dynamical semigroups and explain why GKSL form guarantees complete positivity.
  - Explain why the full secular approximation fails for nearly degenerate spectra (dense bands in solids). Describe the partial-secular / unified approach and the universal Lindblad equation (ULE), which restore GKSL form without full secularization.
- Core reading:
  - Rivas & Huelga [3], Ch. 5 (quantum Markov processes; Sec. 5.3 Kossakowski conditions) and Sec. 6.2.
  - Nathan & Rudner [10], the universal Lindblad equation (free arXiv version).
- Optional deeper reading:
  - Lindblad [13] and Gorini, Kossakowski & Sudarshan [14], the two original 1976 papers.
  - Trushechkin [11], unified GKLS master equation using a partial secular approximation (arXiv).
- Key results to be able to derive:
  - GKSL form: $\dot\rho = -\frac{i}{\hbar}[H,\rho] + \sum_k \gamma_k\left(L_k\rho L_k^\dagger - \tfrac12\{L_k^\dagger L_k,\rho\}\right)$, with $\gamma_k \ge 0$.
  - Secular jump operators $L(\omega) = \sum_{\epsilon'-\epsilon=\omega} \Pi(\epsilon)\,A\,\Pi(\epsilon')$, and the Gibbs state as a steady state under detailed balance.
  - The ULE idea: factorize the bath correlation into a "square-root" jump kernel so that the resulting jump operator gives GKSL form, with errors controlled by the coupling strength and the bath correlation time.
- Self-check questions:
  1. Which step of the microscopic derivation turns a non-GKSL equation into a GKSL one, and what physical information is lost there?
  2. For a Bloch band with level spacing much smaller than the scattering rate, why is the full secular approximation unjustified?
  3. What does the ULE give up compared with Redfield, and what does it gain?

### Unit 6 — Non-Markovianity: definitions, measures, and HEOM

- Goals:
  - Define Markovianity through CP-divisibility, and define the information back-flow (trace-distance) measure. Explain how the two differ.
  - Name the physical sources of memory: structured spectral densities, strong coupling, initial correlations.
  - Explain how the hierarchical equations of motion (HEOM) give numerically exact reduced dynamics for Gaussian (harmonic) baths, and what the hierarchy truncation costs.
- Core reading:
  - Breuer, Laine, Piilo & Vacchini [15], Colloquium on non-Markovian dynamics (free arXiv version).
  - Tanimura [16], Perspective on HEOM (free arXiv version).
- Optional deeper reading:
  - de Vega & Alonso [12], broad review of non-Markovian methods (free arXiv version).
  - Breuer & Petruccione [2], Ch. 10 "Non-Markovian Dynamics in Physical Systems".
- Key results to be able to derive:
  - Divisibility condition: the propagator $\Phi(t,s)$ with $\Phi(t,0)=\Phi(t,s)\Phi(s,0)$ is CP for all $t\ge s$. The equivalent statement for TCL generators: the decay rates satisfy $\gamma_k(t)\ge 0$ at all times.
  - Trace-distance measure: non-Markovian dynamics is signalled by an increase of $D(\rho_1(t),\rho_2(t))$ for some pair of initial states.
  - Structure of HEOM for an exponentially decomposed bath correlation function (auxiliary density operators coupled up and down the hierarchy).
- Self-check questions:
  1. Why can a dynamics be non-Markovian in the divisibility sense but show no trace-distance back-flow?
  2. What property of the bath makes HEOM exact, and why are electron–electron baths harder to treat this way?
  3. In a solid, what would make electron–phonon dynamics noticeably non-Markovian on femtosecond time scales?

### Unit 7 — Open systems with nonequilibrium Green's functions (Keldysh, Kadanoff–Baym, GKBA)

- Goals:
  - Set up the Keldysh contour and the contour-ordered Green's function. Derive the Kadanoff–Baym equations and the Langreth rules.
  - Show how a reservoir is "embedded" into an open system through a self-energy, and compare this with the master-equation picture.
  - Explain the generalized Kadanoff–Baym ansatz (GKBA), which reduces two-time equations to equations for the one-time density matrix, and the G1–G2 scheme, which makes time stepping linear in the simulation time.
- Core reading:
  - Stefanucci & van Leeuwen [17] (1st ed.), Ch. 4 "The contour idea", Ch. 5 (Sec. 5.5 Langreth rules), Ch. 9 (Sec. 9.4 Kadanoff–Baym equations), and Ch. 16 (Sec. 16.1 Kadanoff–Baym equations for open systems; Sec. 16.7 embedding technique).
  - Lipavský, Špička & Velický [18], original GKBA paper.
- Optional deeper reading:
  - Schlünzen, Joost & Bonitz [19], G1–G2 scheme (free arXiv version).
  - Sieberer, Buchhold & Diehl [20], Keldysh field theory for Lindblad (Markovian) open systems (free arXiv version). This connects Units 5 and 7.
- Key results to be able to derive:
  - Equation of motion on the contour, $[i\hbar\partial_t - h(t)]G(t,t') = \delta(t,t') + \int_C d\bar t\,\Sigma(t,\bar t)G(\bar t,t')$, and its lesser/greater components.
  - GKBA: $G^<(t,t') \approx -G^R(t,t')\rho(t') + \rho(t)G^A(t,t')$ (sign and $i$ conventions follow the source). The closed equation of motion for the one-time density matrix ρ(t) then has collision integrals.
  - Markov limit of the GKBA collision integral giving Boltzmann-type electron–phonon scattering rates.
- Self-check questions:
  1. What is the "open system" in the embedding picture, and what plays the role of the bath correlation function?
  2. Which information does the GKBA discard, and why is it often a good approximation for ultrafast dynamics?
  3. How does a Lindblad master equation appear as a special (Markovian) case of the Keldysh description?

### Unit 8 — Electron–phonon (and spin) dissipation in solids from density-matrix approaches

- Goals:
  - Formulate carrier dynamics in a photoexcited solid as single-particle density-matrix (semiconductor Bloch) equations with electron–phonon scattering terms. Identify coherent (polarization) and incoherent (population) parts.
  - Explain why the usual mean-field Markov scattering terms can violate positivity of the single-particle density matrix, and how a many-body Lindblad formulation repairs this.
  - Describe how first-principles (DFT plus Wannier-interpolated electron–phonon) Lindblad density-matrix dynamics give spin and carrier relaxation times, including Elliott–Yafet and D'yakonov–Perel' mechanisms on equal footing.
- Core reading:
  - Rossi & Kuhn [21], review of the density-matrix theory of ultrafast phenomena in semiconductors.
  - Xu, Habib, Kumar et al. [23], first-principles Lindblad density-matrix approach to spin–phonon relaxation (open access).
- Optional deeper reading:
  - Rosati, Iotti, Dolcini & Rossi [22], many-body Lindblad superoperators giving positivity-preserving single-particle equations (free arXiv version).
  - Xu, Habib, Sundararaman & Ping [24], real-time ab initio ultrafast spin dynamics including e–ph, e–impurity and e–e scattering (free arXiv version).
- Key results to be able to derive:
  - Markov electron–phonon scattering term for the single-particle density matrix ρ_k, written as in-scattering minus out-scattering with phonon occupations $n_q$ and $n_q+1$.
  - Diagonal limit giving the Boltzmann equation with golden-rule rates. Show where energy conservation (delta functions) comes from the Markov limit and how it is broadened in practice.
  - Spin relaxation time from the linearized density-matrix dynamics around equilibrium.
- Self-check questions:
  1. In a real-time TDDFT code, where would a dissipative electron–phonon term enter: in the orbital propagation or in a density-matrix propagation? What does each choice cost?
  2. Why does a positivity-preserving many-body Lindblad form not automatically stay Lindblad after the mean-field reduction?
  3. What extra ingredient is needed to capture D'yakonov–Perel' relaxation beyond golden-rule spin-flip rates?

### Unit 9 — Driven (Floquet) open quantum systems

- Goals:
  - Review Floquet theory for periodically driven closed systems (quasienergies, Floquet modes, effective Hamiltonians).
  - Derive the Floquet–Born–Markov master equation: Bohr frequencies are replaced by quasienergy differences shifted by multiples of the drive frequency.
  - Discuss what the steady state of a driven-dissipative system looks like, and when (if ever) it resembles a Gibbs state of an effective Hamiltonian.
- Core reading:
  - Mori [26], review of Floquet states in open quantum systems (free arXiv version).
  - Grifoni & Hänggi [25], classic review of driven dissipative tunnelling; read the Floquet and dissipative-dynamics parts.
- Optional deeper reading:
  - Sieberer, Buchhold & Diehl [20], for driven-dissipative many-body steady states.
- Key results to be able to derive:
  - Floquet–Markov rates built from the bath spectrum evaluated at $\epsilon_\alpha - \epsilon_\beta + k\hbar\Omega$ for all sideband indices $k$.
  - Why detailed balance generally fails in the Floquet basis, so the steady state is non-thermal.
- Self-check questions:
  1. Why does the choice of "secular" approximation become subtle when quasienergies are defined only modulo ħΩ?
  2. What sets the heating-versus-cooling balance in a Floquet system coupled to a bath?
  3. For a solid under a strong periodic laser field, which bath (phonons or electrons) would you include first, and why?

### Unit 10 (optional) — Open-system TDDFT

- Goals:
  - State the extension of the Runge–Gross mapping to systems evolving under a master equation, and what it does and does not guarantee.
  - Contrast two strategies: a Kohn–Sham master equation (a dissipative KS density matrix) and a closed, unitarily propagated KS system that reproduces the open-system density.
  - Identify the open problems: bath functionals, positivity and the KS density matrix, memory.
- Core reading:
  - Burke, Car & Gebauer [27], TDDFT for dissipative systems under a master equation, applied to conductance (free arXiv version).
  - Yuen-Zhou, Tempel, Rodríguez-Rosario & Aspuru-Guzik [28], open-system TDDFT with unitary KS propagation (free arXiv version).
- Optional deeper reading:
  - None. Return to [22]–[24] for how scattering terms are built in practice.
- Key results to be able to derive:
  - A density-preserving Kohn–Sham master equation of GKSL form, and the conditions under which the steady-state current in a weak field reduces to the Landauer result (follow [27]).
  - Why a unitary KS system can in principle reproduce an open-system density, and what the bath-dependent KS potential must then encode.
- Self-check questions:
  1. If you added a Lindblad term to an rt-TDDFT density-matrix propagation, what would you use as jump operators, and what would fix their rates?
  2. Which observables, other than the density, are not guaranteed to come out right in the unitary-KS approach?
  3. Why is it non-trivial to keep the KS density matrix idempotent or positive once dissipation is included?

## Master reading list

Every item below was checked against a publisher page, arXiv abstract or PDF, a DOI resolver or a library catalog. No item is marked unverified.

1. M. A. Nielsen, I. L. Chuang, "Quantum Computation and Quantum Information: 10th Anniversary Edition", Cambridge University Press (2010; publisher listing dated January 2011). ISBN 978-1-107-00217-3. DOI: 10.1017/CBO9780511976667. https://doi.org/10.1017/CBO9780511976667
2. H.-P. Breuer, F. Petruccione, "The Theory of Open Quantum Systems", Oxford University Press (2002; paperback 2007). ISBN 978-0-19-852063-4 (hardback), 978-0-19-921390-0 (paperback). DOI: 10.1093/acprof:oso/9780199213900.001.0001. https://academic.oup.com/book/27757
3. Á. Rivas, S. F. Huelga, "Open Quantum Systems: An Introduction", SpringerBriefs in Physics, Springer, Berlin Heidelberg (2012). ISBN 978-3-642-23354-8. DOI: 10.1007/978-3-642-23354-8. arXiv:1104.5242. https://link.springer.com/book/10.1007/978-3-642-23354-8. Free: https://arxiv.org/abs/1104.5242. (Section numbers in this curriculum follow the arXiv version. The printed book shifts chapter numbers by one, e.g. arXiv Ch. 6 = book Ch. 5.)
4. U. Weiss, "Quantum Dissipative Systems", 4th ed., Series in Modern Condensed Matter Physics Vol. 13, World Scientific, Singapore (2012). ISBN 978-981-4374-91-0 (paperback), eISBN 978-981-4374-92-7.
5. D. A. Lidar, "Lecture Notes on the Theory of Open Quantum Systems", arXiv:1902.00967 (2019; v2 2020). DOI: 10.48550/arXiv.1902.00967. https://arxiv.org/abs/1902.00967
6. A. O. Caldeira, A. J. Leggett, "Path integral approach to quantum Brownian motion", Physica A 121, 587–616 (1983). DOI: 10.1016/0378-4371(83)90013-4. https://doi.org/10.1016/0378-4371(83)90013-4
7. A. J. Leggett, S. Chakravarty, A. T. Dorsey, et al., "Dynamics of the dissipative two-state system", Rev. Mod. Phys. 59, 1–85 (1987). DOI: 10.1103/RevModPhys.59.1. https://doi.org/10.1103/RevModPhys.59.1
8. H. Grabert, P. Schramm, G.-L. Ingold, "Quantum Brownian motion: The functional integral approach", Phys. Rep. 168, 115–207 (1988). DOI: 10.1016/0370-1573(88)90023-3. https://doi.org/10.1016/0370-1573(88)90023-3 (free repository copy: https://opus.bibliothek.uni-augsburg.de/opus4/files/40636/40636.pdf)
9. D. Manzano, "A short introduction to the Lindblad master equation", AIP Advances 10, 025106 (2020). DOI: 10.1063/1.5115323. arXiv:1906.04478. https://doi.org/10.1063/1.5115323. Free: https://arxiv.org/abs/1906.04478
10. F. Nathan, M. S. Rudner, "Universal Lindblad equation for open quantum systems", Phys. Rev. B 102, 115109 (2020); Erratum: Phys. Rev. B 104, 119901(E) (2021), DOI: 10.1103/PhysRevB.104.119901. arXiv:2004.01469. Free: https://arxiv.org/abs/2004.01469
11. A. Trushechkin, "Unified Gorini–Kossakowski–Lindblad–Sudarshan quantum master equation beyond the secular approximation", arXiv:2103.12042 (v3, 2021). https://arxiv.org/abs/2103.12042 (The journal reference was not confirmed during checking, so only the arXiv record is cited.)
12. I. de Vega, D. Alonso, "Dynamics of non-Markovian open quantum systems", Rev. Mod. Phys. 89, 015001 (2017). DOI: 10.1103/RevModPhys.89.015001. arXiv:1511.06994. https://journals.aps.org/rmp/abstract/10.1103/RevModPhys.89.015001. Free: https://arxiv.org/abs/1511.06994
13. G. Lindblad, "On the generators of quantum dynamical semigroups", Commun. Math. Phys. 48, 119–130 (1976). DOI: 10.1007/BF01608499. https://doi.org/10.1007/BF01608499 (free: Project Euclid PDF, https://projecteuclid.org/journals/communications-in-mathematical-physics/volume-48/issue-2/On-the-generators-of-quantum-dynamical-semigroups/cmp/1103899849.pdf)
14. V. Gorini, A. Kossakowski, E. C. G. Sudarshan, "Completely positive dynamical semigroups of N-level systems", J. Math. Phys. 17, 821–825 (1976). DOI: 10.1063/1.522979. https://doi.org/10.1063/1.522979
15. H.-P. Breuer, E.-M. Laine, J. Piilo, et al., "Colloquium: Non-Markovian dynamics in open quantum systems", Rev. Mod. Phys. 88, 021002 (2016). DOI: 10.1103/RevModPhys.88.021002. arXiv:1505.01385. https://doi.org/10.1103/RevModPhys.88.021002. Free: https://arxiv.org/abs/1505.01385
16. Y. Tanimura, "Numerically 'exact' approach to open quantum dynamics: The hierarchical equations of motion (HEOM)", J. Chem. Phys. 153, 020901 (2020). DOI: 10.1063/5.0011599. arXiv:2006.05501. https://doi.org/10.1063/5.0011599. Free: https://arxiv.org/abs/2006.05501
17. G. Stefanucci, R. van Leeuwen, "Nonequilibrium Many-Body Theory of Quantum Systems: A Modern Introduction", Cambridge University Press (2013). ISBN 978-0-521-76617-3. DOI: 10.1017/CBO9781139023979. https://doi.org/10.1017/CBO9781139023979. (A 2nd edition appeared in 2025, DOI: 10.1017/9781009536776, with new material on GKBA and Bloch/Boltzmann equations. Chapter numbers given here are for the 1st edition.)
18. P. Lipavský, V. Špička, B. Velický, "Generalized Kadanoff-Baym ansatz for deriving quantum transport equations", Phys. Rev. B 34, 6933 (1986). DOI: 10.1103/PhysRevB.34.6933. https://doi.org/10.1103/PhysRevB.34.6933
19. N. Schlünzen, J.-P. Joost, M. Bonitz, "Achieving the Scaling Limit for Nonequilibrium Green Functions Simulations", Phys. Rev. Lett. 124, 076601 (2020). DOI: 10.1103/PhysRevLett.124.076601. arXiv:1909.11489. Free: https://arxiv.org/abs/1909.11489
20. L. M. Sieberer, M. Buchhold, S. Diehl, "Keldysh field theory for driven open quantum systems", Rep. Prog. Phys. 79, 096001 (2016). DOI: 10.1088/0034-4885/79/9/096001. arXiv:1512.00637. https://doi.org/10.1088/0034-4885/79/9/096001. Free: https://arxiv.org/abs/1512.00637
21. F. Rossi, T. Kuhn, "Theory of ultrafast phenomena in photoexcited semiconductors", Rev. Mod. Phys. 74, 895–950 (2002). DOI: 10.1103/RevModPhys.74.895. https://doi.org/10.1103/RevModPhys.74.895 (open-access repository copy: https://iris.polito.it/handle/11583/1405197)
22. R. Rosati, R. C. Iotti, F. Dolcini, et al., "Derivation of nonlinear single-particle equations via many-body Lindblad superoperators: A density-matrix approach", Phys. Rev. B 90, 125140 (2014). DOI: 10.1103/PhysRevB.90.125140. arXiv:1408.1898. Free: https://arxiv.org/abs/1408.1898
23. J. Xu, A. Habib, S. Kumar, et al., "Spin-phonon relaxation from a universal ab initio density-matrix approach", Nat. Commun. 11, 2780 (2020). DOI: 10.1038/s41467-020-16063-5. arXiv:1910.14198. https://doi.org/10.1038/s41467-020-16063-5 (open access)
24. J. Xu, A. Habib, R. Sundararaman, et al., "Ab initio ultrafast spin dynamics in solids", Phys. Rev. B 104, 184418 (2021). DOI: 10.1103/PhysRevB.104.184418. arXiv:2012.08711. Free: https://arxiv.org/abs/2012.08711
25. M. Grifoni, P. Hänggi, "Driven quantum tunneling", Phys. Rep. 304, 229–354 (1998). DOI: 10.1016/S0370-1573(98)00022-2. https://doi.org/10.1016/S0370-1573(98)00022-2 (author copy: https://www.physik.uni-augsburg.de/theo1/hanggi/Papers/213.pdf)
26. T. Mori, "Floquet States in Open Quantum Systems", Annu. Rev. Condens. Matter Phys. 14, 35–56 (2023). DOI: 10.1146/annurev-conmatphys-040721-015537. arXiv:2203.16358. Free: https://arxiv.org/abs/2203.16358
27. K. Burke, R. Car, R. Gebauer, "Density functional theory of the electrical conductivity of molecular devices", Phys. Rev. Lett. 94, 146803 (2005). DOI: 10.1103/PhysRevLett.94.146803. arXiv:cond-mat/0410352. Free: https://arxiv.org/abs/cond-mat/0410352
28. J. Yuen-Zhou, D. G. Tempel, C. A. Rodríguez-Rosario, et al., "Time-dependent density functional theory for open quantum systems with unitary propagation", Phys. Rev. Lett. 104, 043001 (2010). arXiv:0902.4505. Free: https://arxiv.org/abs/0902.4505
