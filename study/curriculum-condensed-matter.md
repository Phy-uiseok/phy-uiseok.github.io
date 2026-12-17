# Condensed Matter Theory — Study Curriculum

## How to use

Work through the units in order. Each unit takes roughly 1–2 weeks alongside research. For each unit, read the core items first and do the derivations listed under "Key results" on paper without looking at the source. Then answer the self-check questions in your own words; these answers are the raw material for the study note you publish. Bracketed numbers such as [3] refer to the master reading list at the end. Every entry there was checked against a publisher page, arXiv abstract page or library catalogue (December 2026). Chapter numbers are given only where a table of contents was seen.

## Prerequisites

- Graduate quantum mechanics: angular momentum algebra, spin-1/2, time-dependent perturbation theory, Fermi's golden rule, identical particles.
- Statistical mechanics: Fermi–Dirac and Bose–Einstein distributions, grand canonical ensemble, density matrices.
- Classical electrodynamics: scalar and vector potentials, gauge transformations, dipole approximation.
- Undergraduate solid-state physics: crystal lattices, reciprocal lattice, free-electron (Drude/Sommerfeld) model.
- Mathematics: linear algebra (unitary transformations, eigenproblems), Fourier analysis, complex analysis (contour integrals, Kramers–Kronig), basic differential geometry vocabulary (connection, curvature) is helpful but not required.
- Practical: comfort with plane-wave DFT runs (Quantum ESPRESSO) so that each unit can be connected to something you can compute.

## Units

### Unit 1 — Bloch theorem, band structure, tight binding and Wannier functions

- Goals:
  - Derive Bloch's theorem from discrete translation symmetry and explain crystal momentum, the Brillouin zone and band index.
  - Build tight-binding Hamiltonians (s and p orbitals, graphene, a two-band chain) and connect them to first-principles bands.
  - Explain the gauge freedom of Bloch states and how maximally localized Wannier functions fix it.
- Core reading:
  - [1] Ashcroft & Mermin, Ch. 8 (Electron levels in a periodic potential: general properties), Ch. 9 (Electrons in a weak periodic potential), Ch. 10 (The tight-binding method).
  - [2] Marzari et al., RMP 84, 1419 (2012), Sec. II (Review of basic theory: Bloch and Wannier functions, gauge freedom, projection, maximal localization).
- Optional deeper reading:
  - [5] Martin, *Electronic Structure* (2nd ed.), Ch. 14 (Localized orbitals: tight-binding) and Ch. 23 (Wannier functions).
- Key results to be able to derive: Bloch's theorem; the nearly-free-electron gap at a zone boundary; the tight-binding dispersion of a 1D chain and of graphene; the Bloch–Wannier transform and its gauge freedom; the Marzari–Vanderbilt spread functional split into gauge-invariant and gauge-dependent parts.
  $$\psi_{n\mathbf k}(\mathbf r+\mathbf R)=e^{i\mathbf k\cdot\mathbf R}\psi_{n\mathbf k}(\mathbf r),\qquad w_{n\mathbf R}(\mathbf r)=\frac{V}{(2\pi)^3}\int_{\rm BZ}d^3k\,e^{-i\mathbf k\cdot\mathbf R}\psi_{n\mathbf k}(\mathbf r)$$
- Self-check questions:
  1. Why is crystal momentum conserved only modulo a reciprocal lattice vector, and what does that mean for scattering?
  2. Why are Wannier functions not unique, and which part of the spread cannot be removed by any gauge choice?
  3. When does Wannier interpolation of a DFT band structure fail (for example with entangled bands), and how is that handled?

### Unit 2 — Second quantization and many-body basics (mean field, Hartree–Fock, electron gas)

- Goals:
  - Write one- and two-body operators (kinetic energy, density, current, spin, Coulomb interaction) in second quantization for fermions and bosons.
  - Derive the Hartree–Fock equations and the exchange energy of the homogeneous electron gas.
  - Explain mean-field decoupling and its limits (correlation, screening).
- Core reading:
  - [3] Bruus & Flensberg, Ch. 1 (First and second quantization), Ch. 2 (The electron gas), Ch. 4 (Mean field theory).
  - [4] Giuliani & Vignale, Ch. 1 (Introduction to the electron liquid) and Ch. 2 (The Hartree–Fock approximation).
- Optional deeper reading:
  - [17] Fazekas, Ch. 4 (Mott transition and Hubbard model), as a first look at what mean field misses.
- Key results to be able to derive: (anti)commutation relations and the Fock basis; the Coulomb interaction in plane waves; Hartree and exchange terms of the HF self-consistent field; the HF exchange energy per electron of the jellium model and its density dependence.
  $$\hat H=\sum_{\mathbf k\sigma}\varepsilon_{\mathbf k}c^\dagger_{\mathbf k\sigma}c_{\mathbf k\sigma}+\frac{1}{2V}\sum_{\mathbf k\mathbf k'\mathbf q\neq0}\sum_{\sigma\sigma'}\frac{4\pi e^2}{q^2}c^\dagger_{\mathbf k+\mathbf q\sigma}c^\dagger_{\mathbf k'-\mathbf q\sigma'}c_{\mathbf k'\sigma'}c_{\mathbf k\sigma}$$
- Self-check questions:
  1. Why does the $\mathbf q=0$ Coulomb term cancel against the positive background in jellium?
  2. Exchange is a "nonlocal" potential in HF. What does that mean concretely, and why does it matter for band gaps?
  3. What is the physical difference between exchange and correlation?

### Unit 3 — Density-functional theory foundations (Hohenberg–Kohn, Kohn–Sham)

- Goals:
  - State and prove the Hohenberg–Kohn theorems (reductio ad absurdum and constrained-search versions).
  - Derive the Kohn–Sham equations and explain what the exchange–correlation functional must contain.
  - Explain the meaning (and non-meaning) of Kohn–Sham eigenvalues, including the band-gap problem.
- Core reading:
  - [6] Hohenberg & Kohn, Phys. Rev. 136, B864 (1964).
  - [7] Kohn & Sham, Phys. Rev. 140, A1133 (1965).
  - [5] Martin, Ch. 6 (Density functional theory: foundations), Ch. 7 (The Kohn–Sham auxiliary system), Ch. 8 (Functionals for exchange and correlation I).
- Optional deeper reading:
  - [4] Giuliani & Vignale, Ch. 7 (Density functional theory).
- Key results to be able to derive: the HK one-to-one map between potential and ground-state density; the KS equations from a variation of the energy functional; the adiabatic-connection (coupling-constant) form of $E_{xc}$; the LDA built from the electron-gas $\varepsilon_{xc}(n)$; spin-density functional theory as the extension needed for magnetism.
  $$\Big[-\tfrac{1}{2}\nabla^2+v_{\rm ext}(\mathbf r)+v_H[n](\mathbf r)+v_{xc}[n](\mathbf r)\Big]\phi_i=\varepsilon_i\phi_i,\quad v_{xc}=\frac{\delta E_{xc}}{\delta n}$$
- Self-check questions:
  1. Why does HK guarantee existence of a functional but give no recipe for it?
  2. Which KS eigenvalue has a rigorous physical meaning, and why does the KS gap underestimate the fundamental gap?
  3. What changes when the basic variable is the spin-density matrix (noncollinear magnetism) rather than the density?

### Unit 4 — Green's functions and linear response (Kubo formula)

- Goals:
  - Derive the Kubo formula for a generic observable and specialize it to the conductivity.
  - Use retarded, time-ordered and Matsubara Green's functions and relate them through the Lehmann representation.
  - Derive the Lindhard function, RPA screening and the plasmon.
- Core reading:
  - [3] Bruus & Flensberg, Ch. 5 (Time evolution pictures), Ch. 6 (Linear response theory), Ch. 8 (Green's functions), Ch. 11 (Imaginary time Green's functions).
  - [4] Giuliani & Vignale, Ch. 3 (Linear response theory), Ch. 4 (Linear response of independent electrons), Ch. 5 (Linear response of an interacting electron liquid).
  - [13] Kubo, J. Phys. Soc. Jpn. 12, 570 (1957) — the original paper, for reference.
- Optional deeper reading:
  - [3] Bruus & Flensberg, Ch. 12–14 (Feynman diagrams and the interacting electron gas).
- Key results to be able to derive: the Kubo formula from first-order time-dependent perturbation theory in the interaction picture; causality and the Kramers–Kronig relations; the fluctuation–dissipation theorem; the Lindhard function; the RPA dielectric function and plasma frequency.
  $$\chi^R_{AB}(t-t')=-\frac{i}{\hbar}\,\theta(t-t')\,\big\langle[\hat A_I(t),\hat B_I(t')]\big\rangle_0$$
- Self-check questions:
  1. Why must a response function be analytic in the upper half of the complex frequency plane?
  2. What is the difference between the "proper" (irreducible) and full density response, and where does the Hartree potential enter?
  3. Why is a finite DC conductivity impossible for a clean, noninteracting band in the Kubo formula, and what supplies it in reality?

### Unit 5 — Time-dependent DFT (Runge–Gross, linear response, real time)

- Goals:
  - State the Runge–Gross theorem and its assumptions (initial state, Taylor-expandable potentials).
  - Derive linear-response TDDFT (the Dyson-like equation with the xc kernel) and know why ALDA misses excitons in solids.
  - Understand real-time propagation of the time-dependent KS equations and how spectra are obtained from it.
- Core reading:
  - [8] Runge & Gross, Phys. Rev. Lett. 52, 997 (1984).
  - [9] Ullrich, *TDDFT: Concepts and Applications*, Ch. 3 (Fundamental existence theorems), Ch. 4 (Time-dependent Kohn–Sham scheme), Ch. 7 (The formal framework of linear-response TDDFT), Ch. 12 (Extended systems); Appendix G (Systems with noncollinear spin).
  - [11] Yabana & Bertsch, Phys. Rev. B 54, 4484 (1996) — the real-time method.
- Optional deeper reading:
  - [10] Ullrich & Yang, Braz. J. Phys. 44, 154 (2014) — short overview (open access via arXiv).
  - [12] Onida, Reining & Rubio, RMP 74, 601 (2002) — TDDFT versus GW/Bethe–Salpeter.
- Key results to be able to derive: the RG uniqueness argument through the current density; the TDKS equations; the response equation $\chi=\chi_s+\chi_s(f_H+f_{xc})\chi$; the dipole strength function from a real-time "kick"; why long-range ($\sim1/q^2$) kernels are needed for excitons in solids.
  $$\chi(\mathbf r,\mathbf r',\omega)=\chi_s+\int\!\!\int\chi_s\Big[\frac{1}{|\mathbf r_1-\mathbf r_2|}+f_{xc}(\mathbf r_1,\mathbf r_2,\omega)\Big]\chi$$
- Self-check questions:
  1. Why does the RG theorem need the initial state as an extra argument, and why does it not matter when starting from the ground state?
  2. What is the "adiabatic" approximation, and what physics does it remove (memory)?
  3. In a periodic solid, why can a uniform electric field not be added as a scalar potential, and what do real-time codes do instead (link to Unit 11)?

### Unit 6 — Electron–phonon interaction

- Goals:
  - Quantize lattice vibrations and write the electron–phonon coupling Hamiltonian to first order in displacements.
  - Compute the Fan–Migdal self-energy, phonon-limited lifetimes and the Eliashberg function.
  - Connect the formalism to density-functional perturbation theory as implemented in Quantum ESPRESSO.
- Core reading:
  - [1] Ashcroft & Mermin, Ch. 22 (Classical theory of the harmonic crystal), Ch. 23 (Quantum theory of the harmonic crystal), Ch. 26 (Phonons in metals).
  - [3] Bruus & Flensberg, Ch. 3 (Phonons: coupling to electrons) and Ch. 17 (Green's functions and phonons).
  - [14] Giustino, RMP 89, 015003 (2017), Sec. III (electron–phonon interaction in DFT/DFPT) and Sec. IV (field-theoretic approach).
- Optional deeper reading:
  - [15] Baroni et al., RMP 73, 515 (2001) — DFPT.
- Key results to be able to derive: phonon normal modes and the quantized displacement operator; the matrix element $g_{mn\nu}(\mathbf k,\mathbf q)$ as the derivative of the KS potential; the lowest-order electron self-energy; the dimensionless coupling $\lambda$ from the Eliashberg function.
  $$\hat H_{ep}=\frac{1}{\sqrt{N_p}}\sum_{\mathbf k\mathbf q}\sum_{mn\nu}g_{mn\nu}(\mathbf k,\mathbf q)\,c^\dagger_{m\mathbf k+\mathbf q}c_{n\mathbf k}\,(a_{\mathbf q\nu}+a^\dagger_{-\mathbf q\nu})$$
- Self-check questions:
  1. Why is the Born–Oppenheimer (adiabatic) approximation good for phonon frequencies but sometimes poor for electron self-energies?
  2. What does DFPT compute that a frozen-phonon supercell calculation would also compute, and what does it do more cheaply?
  3. How would electron–phonon scattering appear as damping in a real-time TDDFT simulation, and why does a standard Ehrenfest calculation capture only part of it?

### Unit 7 — Magnetism: exchange, Hubbard and Heisenberg models, spin waves

- Goals:
  - Explain the origin of exchange (direct, superexchange, itinerant/Stoner) from the Coulomb interaction plus the Pauli principle.
  - Derive the Heisenberg model as the strong-coupling limit of the half-filled Hubbard model ($J=4t^2/U$).
  - Derive spin-wave (magnon) dispersions for ferromagnets and antiferromagnets via Holstein–Primakoff.
- Core reading:
  - [16] Blundell, *Magnetism in Condensed Matter*, Ch. 4 (Interactions), Ch. 5 (Order and magnetic structures), Ch. 6 (Order and broken symmetry), Ch. 7 (Magnetism in metals).
  - [17] Fazekas, Ch. 4 (Mott transition and Hubbard model), Ch. 5 (Mott insulators), Ch. 6 (Heisenberg magnets), Ch. 7 (Itinerant electron magnetism).
- Optional deeper reading:
  - [1] Ashcroft & Mermin, Ch. 32 (Electron interactions and magnetic structure), Ch. 33 (Magnetic ordering).
- Key results to be able to derive: the two-site singlet–triplet splitting; superexchange by second-order perturbation theory (or Schrieffer–Wolff); the Stoner criterion; linear spin-wave theory for the ferromagnet ($\omega\propto k^2$) and antiferromagnet ($\omega\propto k$).
  $$\hat H_{\rm Hub}=-t\sum_{\langle ij\rangle\sigma}c^\dagger_{i\sigma}c_{j\sigma}+U\sum_i n_{i\uparrow}n_{i\downarrow}\;\xrightarrow{U\gg t,\ \text{half filling}}\;J\sum_{\langle ij\rangle}\mathbf S_i\cdot\mathbf S_j,\quad J=\frac{4t^2}{U}$$
- Self-check questions:
  1. Why does superexchange usually favour antiparallel alignment?
  2. What distinguishes local-moment from itinerant magnetism, and where do 3d metals sit?
  3. Why is the antiferromagnetic magnon linear in $k$, and what symmetry argument (Goldstone) underlies the gaplessness?

### Unit 8 — Spin–orbit coupling and orbital angular momentum in solids

- Goals:
  - Derive atomic $\xi\,\mathbf L\cdot\mathbf S$ from the Pauli (Dirac) Hamiltonian and apply Hund's rules and crystal-field quenching.
  - Derive Rashba and Dresselhaus terms from symmetry and use double groups for spinful bands.
  - Explain orbital angular momentum of Bloch states, orbital textures, and why orbital currents can exist despite quenching; connect to chirality-induced spin selectivity.
- Core reading:
  - [16] Blundell, Ch. 2 (Isolated magnetic moments, incl. Hund's rules) and Ch. 3 (Environments: crystal fields, quenching).
  - [18] Manchon et al., Nat. Mater. 14, 871 (2015).
  - [19] Go et al., EPL 135, 37001 (2021).
- Optional deeper reading:
  - [25] Dresselhaus, Dresselhaus & Jorio, chapters "Spin–Orbit Interaction in Solids and Double Groups" and "Application of Double Groups to Energy Bands with Spin".
  - [20] Evers et al., Adv. Mater. 34, 2106629 (2022) — theory of CISS.
- Key results to be able to derive: the SOC term $\frac{\hbar}{4m^2c^2}\boldsymbol\sigma\cdot(\nabla V\times\mathbf p)$ and its spherical reduction to $\xi(r)\mathbf L\cdot\mathbf S$; quenching of $\langle\mathbf L\rangle$ in a real-orbital basis; the Rashba Hamiltonian and its spin-split, spin-momentum-locked Fermi contours; Kramers degeneracy from $\mathcal T$ and spin degeneracy from $\mathcal{PT}$.
  $$\hat H_R=\alpha_R\,(\boldsymbol\sigma\times\mathbf k)\cdot\hat{\mathbf z},\qquad E_\pm(\mathbf k)=\frac{\hbar^2k^2}{2m}\pm\alpha_R k$$
- Self-check questions:
  1. Why is orbital angular momentum "quenched" in a crystal field, and how do SOC or inversion-symmetry breaking partially restore it?
  2. Which symmetries must be broken to get spin splitting of bands with SOC, and which without SOC (compare Unit 10)?
  3. In a gauge-invariant treatment, how should SOC transform under a $U(1)$ gauge change of the vector potential, and why does that matter in a velocity-gauge real-time code?

### Unit 9 — Berry phase and band geometry

- Goals:
  - Define Berry connection, curvature and phase for Bloch bands and compute them for two-band models.
  - Derive the modern theory of polarization (King-Smith–Vanderbilt) and the "quantum of polarization".
  - Derive the anomalous velocity, the intrinsic anomalous Hall conductivity and the modern theory of orbital magnetization.
- Core reading:
  - [21] Xiao, Chang & Niu, RMP 82, 1959 (2010) — start with Sec. I (basic concepts: Berry phase, curvature, two-level example), then the sections on polarization, anomalous Hall effect and orbital magnetization.
  - [22] Vanderbilt, *Berry Phases in Electronic Structure Theory*, Ch. 3 (Berry phases and curvatures), Ch. 4 (Electric polarization), Ch. 6 (Orbital magnetization and axion coupling).
- Optional deeper reading:
  - [23] King-Smith & Vanderbilt, PRB 47, 1651 (1993).
  - [24] Nagaosa et al., RMP 82, 1539 (2010) — anomalous Hall effect (intrinsic, skew, side-jump).
  - [5] Martin, Ch. 24 (Polarization, localization, and Berry phases).
- Key results to be able to derive: gauge invariance of the closed-loop Berry phase; Berry curvature of $H=\mathbf d(\mathbf k)\cdot\boldsymbol\sigma$; semiclassical equations with the anomalous velocity; TKNN/Kubo form of $\sigma_{xy}$; polarization as a Berry phase (and its multivaluedness); the two terms of orbital magnetization.
  $$\boldsymbol\Omega_n=\nabla_{\mathbf k}\times\mathbf A_n,\quad \mathbf A_n=i\langle u_{n\mathbf k}|\nabla_{\mathbf k}u_{n\mathbf k}\rangle,\qquad \sigma_{xy}=-\frac{e^2}{\hbar}\sum_n\int\frac{d^3k}{(2\pi)^3}f_{n\mathbf k}\,\Omega^z_{n}(\mathbf k)$$
- Self-check questions:
  1. Why is the polarization of a periodic crystal defined only modulo $e\mathbf R/V$, while its change is well defined?
  2. Which symmetry kills Berry curvature at every $\mathbf k$ ($\mathcal{PT}$), and which kills its integral ($\mathcal T$)?
  3. How is orbital magnetization related to (and different from) the sum of atomic-sphere $\langle L\rangle$ that DFT codes usually print?

### Unit 10 — Symmetry and group theory: space groups, magnetic groups, spin groups, altermagnetism

- Goals:
  - Use characters, irreducible representations and compatibility relations to label bands and derive selection rules.
  - Understand magnetic (Shubnikov) groups with time reversal combined with spatial operations, and nonrelativistic spin groups where spin and space rotate independently.
  - Explain altermagnetism: compensated collinear order with sublattices related by rotation (not translation or inversion), giving nonrelativistic, momentum-dependent ($d$-, $g$-, $i$-wave) spin splitting.
- Core reading:
  - [25] Dresselhaus, Dresselhaus & Jorio, *Group Theory*, the "Basic Mathematics" part (representation theory, characters, basis functions) and the "Application to Periodic Lattices" part (space groups in real and reciprocal space); plus the chapter "Time Reversal Symmetry".
  - [26] Šmejkal, Sinova & Jungwirth, PRX 12, 031042 (2022).
  - [27] Šmejkal, Sinova & Jungwirth, PRX 12, 040501 (2022) — perspective.
- Optional deeper reading:
  - [28] Liu et al., PRX 12, 021016 (2022) — spin-group symmetry.
- Key results to be able to derive: the great orthogonality theorem and character tables of small point groups; the little group of $\mathbf k$ and compatibility relations; why $[C_2\|\mathbf t]$ or $[C_2\|\mathcal P]$ enforce spin degeneracy while $[C_2\|C_{4z}]$ gives $d$-wave splitting; symmetry-allowed form of a response tensor (e.g. Hall vector) for a given magnetic point group.
  $$E_\uparrow(\mathbf k)=E_\downarrow(R\mathbf k)\quad\text{for a spin-group element }[C_2\|R]\ \Rightarrow\ \Delta E(\mathbf k)\ \text{changes sign under } R$$
- Self-check questions:
  1. Why can an altermagnet show an anomalous Hall effect while a conventional $\mathcal{PT}$-symmetric antiferromagnet cannot?
  2. What extra symmetries does a spin group allow that a magnetic group forbids, and when is the spin-group description accurate?
  3. For a planar $d$-wave altermagnet, which components of a light-induced spin or orbital response are symmetry-allowed with and without SOC?

### Unit 11 — Light–matter interaction in solids (gauges, optical conductivity, nonlinear optics)

- Goals:
  - Write the light–matter coupling in the velocity ($\mathbf A\cdot\mathbf p$) and length ($\mathbf E\cdot\mathbf r$) gauges and show their equivalence for complete bases.
  - Derive the linear optical conductivity / dielectric function in the independent-particle approximation.
  - Derive second-order responses (shift and injection currents) and understand their geometric (Berry-connection) content.
- Core reading:
  - [5] Martin, Ch. 21 (Excitation spectra and optical properties) and Appendix E (Dielectric functions and optical properties).
  - [29] Sipe & Shkrebtii, PRB 61, 5337 (2000).
  - [30] Ventura et al., PRB 96, 035431 (2017).
- Optional deeper reading:
  - [31] Taghizadeh, Hipolito & Pedersen, PRB 96, 195413 (2017) — velocity vs length gauge with truncated bases.
  - [9] Ullrich, Ch. 12 (Extended systems), for the TDDFT treatment of periodic solids in fields.
- Key results to be able to derive: the minimal-coupling Hamiltonian and the gauge transformation to the length gauge; the position operator in Bloch space (intraband covariant derivative + interband Berry connection); the Kubo–Greenwood-type expression for $\varepsilon_2(\omega)$; the f-sum rule and diamagnetic term in the velocity gauge; the shift-current integrand with the shift vector.
  $$\hat H(t)=\frac{[\hat{\mathbf p}+e\mathbf A(t)]^2}{2m}+V(\mathbf r)\quad\longleftrightarrow\quad \hat H(t)=\frac{\hat{\mathbf p}^2}{2m}+V(\mathbf r)+e\,\mathbf E(t)\cdot\hat{\mathbf r}$$
- Self-check questions:
  1. Why is $\hat{\mathbf r}$ ill defined for Bloch states, and how does the length-gauge formalism avoid the problem?
  2. Why do velocity-gauge calculations with a finite number of bands produce spurious low-frequency divergences, and what sum rule fixes them?
  3. In a real-time code using the velocity gauge, how must nonlocal pseudopotential and SOC terms be modified to keep gauge invariance?

### Unit 12 — Topological band theory basics

- Goals:
  - Compute Zak phase, Chern number and $\mathbb Z_2$ invariant for standard lattice models (SSH, Qi–Wu–Zhang/Haldane, BHZ/Kane–Mele).
  - Explain bulk–boundary correspondence and the role of symmetry (time reversal, chiral, particle–hole).
  - Connect topology to Berry curvature (Unit 9) and symmetry (Unit 10), including Weyl semimetals.
- Core reading:
  - [33] Asbóth, Oroszlány & Pályi, *A Short Course on Topological Insulators* (open access), chapters on SSH model, Berry phase/Chern number, polarization and Berry phase, and two-dimensional Chern insulators.
  - [32] Hasan & Kane, RMP 82, 3045 (2010), Secs. I–IV.
  - [22] Vanderbilt, Ch. 5 (Topological insulators and semimetals).
- Optional deeper reading:
  - [34] Bernevig & Hughes, *Topological Insulators and Topological Superconductors* — Ch. 2–3 (Berry phase; Hall conductance and Chern numbers) and later chapters.
  - [5] Martin, Ch. 25–26 (Topology of the electronic structure; two-band models).
- Key results to be able to derive: Zak phase quantization in the chiral-symmetric SSH chain; Chern number of a massive Dirac model (half-integer per Dirac point) and of the QWZ model; Thouless pumping as a Chern number in $(k,t)$; $\mathbb Z_2$ from parity eigenvalues (Fu–Kane) for inversion-symmetric insulators.
  $$C=\frac{1}{2\pi}\int_{\rm BZ}d^2k\,\Omega_{xy}(\mathbf k)\in\mathbb Z$$
- Self-check questions:
  1. Why can a Chern number change only when the gap closes?
  2. What protects the helical edge states of a quantum spin Hall insulator, and why does a magnetic impurity destroy that protection?
  3. How would you compute a Chern number or $\mathbb Z_2$ index from a Quantum ESPRESSO + Wannier calculation in practice?

## Master reading list

1. N. W. Ashcroft and N. D. Mermin, *Solid State Physics*, Holt, Rinehart and Winston (1976). ISBN 0-03-083993-9. Catalogue record: https://libcat.library.tamu.edu/Record/in00000608150
2. N. Marzari, A. A. Mostofi, J. R. Yates et al., "Maximally localized Wannier functions: Theory and applications", Rev. Mod. Phys. 84, 1419–1475 (2012). DOI: 10.1103/RevModPhys.84.1419. https://doi.org/10.1103/RevModPhys.84.1419 — open access: arXiv:1112.5411, https://arxiv.org/abs/1112.5411
3. H. Bruus and K. Flensberg, *Many-Body Quantum Theory in Condensed Matter Physics: An Introduction*, Oxford University Press (2004; corrected version 2016). ISBN 978-0-19-856633-5. Catalogue record: https://ci.nii.ac.jp/ncid/BA70529411
4. G. Giuliani and G. Vignale, *Quantum Theory of the Electron Liquid*, Cambridge University Press (2005). ISBN 978-0-521-82112-4. DOI: 10.1017/CBO9780511619915. https://doi.org/10.1017/CBO9780511619915
5. R. M. Martin, *Electronic Structure: Basic Theory and Practical Methods*, 2nd ed., Cambridge University Press (2020). ISBN (online) 978-1-108-55558-6. DOI: 10.1017/9781108555586. https://doi.org/10.1017/9781108555586
6. P. Hohenberg and W. Kohn, "Inhomogeneous Electron Gas", Phys. Rev. 136, B864–B871 (1964). DOI: 10.1103/PhysRev.136.B864. https://doi.org/10.1103/PhysRev.136.B864
7. W. Kohn and L. J. Sham, "Self-Consistent Equations Including Exchange and Correlation Effects", Phys. Rev. 140, A1133–A1138 (1965). DOI: 10.1103/PhysRev.140.A1133. https://doi.org/10.1103/PhysRev.140.A1133
8. E. Runge and E. K. U. Gross, "Density-Functional Theory for Time-Dependent Systems", Phys. Rev. Lett. 52, 997–1000 (1984). DOI: 10.1103/PhysRevLett.52.997. https://doi.org/10.1103/PhysRevLett.52.997
9. C. A. Ullrich, *Time-Dependent Density-Functional Theory: Concepts and Applications*, Oxford University Press (2012). ISBN 978-0-19-956302-9. DOI: 10.1093/acprof:oso/9780199563029.001.0001. https://doi.org/10.1093/acprof:oso/9780199563029.001.0001
10. C. A. Ullrich and Z.-H. Yang, "A Brief Compendium of Time-Dependent Density Functional Theory", Braz. J. Phys. 44, 154–188 (2014). DOI: 10.1007/s13538-013-0141-2. https://doi.org/10.1007/s13538-013-0141-2 — open access: arXiv:1305.1388, https://arxiv.org/abs/1305.1388
11. K. Yabana and G. F. Bertsch, "Time-dependent local-density approximation in real time", Phys. Rev. B 54, 4484–4487 (1996). DOI: 10.1103/PhysRevB.54.4484. https://doi.org/10.1103/PhysRevB.54.4484
12. G. Onida, L. Reining, and A. Rubio, "Electronic excitations: density-functional versus many-body Green's-function approaches", Rev. Mod. Phys. 74, 601–659 (2002). DOI: 10.1103/RevModPhys.74.601. https://doi.org/10.1103/RevModPhys.74.601
13. R. Kubo, "Statistical-Mechanical Theory of Irreversible Processes. I. General Theory and Simple Applications to Magnetic and Conduction Problems", J. Phys. Soc. Jpn. 12, 570–586 (1957). DOI: 10.1143/JPSJ.12.570. https://doi.org/10.1143/JPSJ.12.570
14. F. Giustino, "Electron-phonon interactions from first principles", Rev. Mod. Phys. 89, 015003 (2017). DOI: 10.1103/RevModPhys.89.015003. https://doi.org/10.1103/RevModPhys.89.015003 — open access: arXiv:1603.06965, https://arxiv.org/abs/1603.06965
15. S. Baroni, S. de Gironcoli, A. Dal Corso et al., "Phonons and related crystal properties from density-functional perturbation theory", Rev. Mod. Phys. 73, 515–562 (2001). DOI: 10.1103/RevModPhys.73.515. https://doi.org/10.1103/RevModPhys.73.515 — open access: arXiv:cond-mat/0012092, https://arxiv.org/abs/cond-mat/0012092
16. S. Blundell, *Magnetism in Condensed Matter*, Oxford Master Series in Condensed Matter Physics, Oxford University Press (2001). ISBN 978-0-19-850591-4 (paperback). Author's book page: https://users.ox.ac.uk/~sjb/magnetism/
17. P. Fazekas, *Lecture Notes on Electron Correlation and Magnetism*, Series in Modern Condensed Matter Physics Vol. 5, World Scientific (1999). ISBN 978-981-02-2474-5. Catalogue record: https://libcat.library.tamu.edu/Record/in00001476197
18. A. Manchon, H. C. Koo, J. Nitta et al., "New perspectives for Rashba spin–orbit coupling", Nat. Mater. 14, 871–882 (2015). DOI: 10.1038/nmat4360. https://doi.org/10.1038/nmat4360 — open access: arXiv:1507.02408, https://arxiv.org/abs/1507.02408
19. D. Go, D. Jo, H.-W. Lee et al., "Orbitronics: Orbital currents in solids", EPL 135, 37001 (2021). DOI: 10.1209/0295-5075/ac2653. https://doi.org/10.1209/0295-5075/ac2653 — open access: arXiv:2107.08478, https://arxiv.org/abs/2107.08478
20. F. Evers, A. Aharony, N. Bar-Gill et al., "Theory of Chirality Induced Spin Selectivity: Progress and Challenges", Adv. Mater. 34, 2106629 (2022). DOI: 10.1002/adma.202106629. https://doi.org/10.1002/adma.202106629 — open access: arXiv:2108.09998, https://arxiv.org/abs/2108.09998
21. D. Xiao, M.-C. Chang, and Q. Niu, "Berry phase effects on electronic properties", Rev. Mod. Phys. 82, 1959–2007 (2010). DOI: 10.1103/RevModPhys.82.1959. https://doi.org/10.1103/RevModPhys.82.1959 — open access: arXiv:0907.2021, https://arxiv.org/abs/0907.2021
22. D. Vanderbilt, *Berry Phases in Electronic Structure Theory: Electric Polarization, Orbital Magnetization and Topological Insulators*, Cambridge University Press (2018). ISBN 978-1-107-15765-1. DOI: 10.1017/9781316662205. https://doi.org/10.1017/9781316662205
23. R. D. King-Smith and D. Vanderbilt, "Theory of polarization of crystalline solids", Phys. Rev. B 47, 1651–1654 (1993). DOI: 10.1103/PhysRevB.47.1651. https://doi.org/10.1103/PhysRevB.47.1651
24. N. Nagaosa, J. Sinova, S. Onoda et al., "Anomalous Hall effect", Rev. Mod. Phys. 82, 1539–1592 (2010). DOI: 10.1103/RevModPhys.82.1539. https://doi.org/10.1103/RevModPhys.82.1539 — open access: arXiv:0904.4154, https://arxiv.org/abs/0904.4154
25. M. S. Dresselhaus, G. Dresselhaus, and A. Jorio, *Group Theory: Application to the Physics of Condensed Matter*, Springer (2008). ISBN 978-3-540-32897-1. DOI: 10.1007/978-3-540-32899-5. https://doi.org/10.1007/978-3-540-32899-5
26. L. Šmejkal, J. Sinova, and T. Jungwirth, "Beyond Conventional Ferromagnetism and Antiferromagnetism: A Phase with Nonrelativistic Spin and Crystal Rotation Symmetry", Phys. Rev. X 12, 031042 (2022). DOI: 10.1103/PhysRevX.12.031042. https://doi.org/10.1103/PhysRevX.12.031042 (open access, CC BY 4.0). Preprint: arXiv:2105.05820 (posted under a different title), https://arxiv.org/abs/2105.05820
27. L. Šmejkal, J. Sinova, and T. Jungwirth, "Emerging Research Landscape of Altermagnetism", Phys. Rev. X 12, 040501 (2022). DOI: 10.1103/PhysRevX.12.040501. https://doi.org/10.1103/PhysRevX.12.040501 (open access) — preprint: arXiv:2204.10844, https://arxiv.org/abs/2204.10844
28. P. Liu, J. Li, J. Han et al., "Spin-Group Symmetry in Magnetic Materials with Negligible Spin-Orbit Coupling", Phys. Rev. X 12, 021016 (2022). DOI: 10.1103/PhysRevX.12.021016. https://doi.org/10.1103/PhysRevX.12.021016 — open access: arXiv:2103.15723, https://arxiv.org/abs/2103.15723
29. J. E. Sipe and A. I. Shkrebtii, "Second-order optical response in semiconductors", Phys. Rev. B 61, 5337–5352 (2000). DOI: 10.1103/PhysRevB.61.5337. https://doi.org/10.1103/PhysRevB.61.5337
30. G. B. Ventura, D. J. Passos, J. M. B. Lopes dos Santos et al., "Gauge covariances and nonlinear optical responses", Phys. Rev. B 96, 035431 (2017). DOI: 10.1103/PhysRevB.96.035431. https://doi.org/10.1103/PhysRevB.96.035431 — open access: arXiv:1703.07796, https://arxiv.org/abs/1703.07796
31. A. Taghizadeh, F. Hipolito, and T. G. Pedersen, "Linear and nonlinear optical response of crystals using length and velocity gauges: Effect of basis truncation", Phys. Rev. B 96, 195413 (2017). DOI: 10.1103/PhysRevB.96.195413. https://doi.org/10.1103/PhysRevB.96.195413 — open access: arXiv:1710.01300, https://arxiv.org/abs/1710.01300
32. M. Z. Hasan and C. L. Kane, "Colloquium: Topological insulators", Rev. Mod. Phys. 82, 3045–3067 (2010). DOI: 10.1103/RevModPhys.82.3045. https://doi.org/10.1103/RevModPhys.82.3045 — open access: arXiv:1002.3895, https://arxiv.org/abs/1002.3895
33. J. K. Asbóth, L. Oroszlány, and A. Pályi, *A Short Course on Topological Insulators: Band Structure and Edge States in One and Two Dimensions*, Lecture Notes in Physics Vol. 919, Springer (2016). ISBN 978-3-319-25605-4. DOI: 10.1007/978-3-319-25607-8. https://doi.org/10.1007/978-3-319-25607-8 — open access: arXiv:1509.02295, https://arxiv.org/abs/1509.02295
34. B. A. Bernevig with T. L. Hughes, *Topological Insulators and Topological Superconductors*, Princeton University Press (2013). ISBN 978-0-691-15175-5. https://press.princeton.edu/books/ebook/9781400846733/topological-insulators-and-topological-superconductors
