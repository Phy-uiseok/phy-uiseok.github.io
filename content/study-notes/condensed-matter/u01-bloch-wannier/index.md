---
title: Bloch theorem, tight binding and Wannier functions
date: 2026-12-17
draft: false
track: condensed-matter
unit: 1
summary: From discrete translation symmetry to Bloch bands, their nearly-free-electron and tight-binding limits, and the gauge freedom that Wannier functions expose and maximal localization removes.
tags:
  - Bloch theorem
  - nearly free electron
  - tight binding
  - graphene
  - Wannier functions
  - gauge freedom
  - MLWF
readings:
  - N. W. Ashcroft and N. D. Mermin, Solid State Physics (Holt, Rinehart and Winston, 1976), Ch. 8–10
  - N. Marzari et al., Rev. Mod. Phys. 84, 1419 (2012), Sec. II
---

## 1. Bloch theorem

### 1.1 Translation symmetry

Let $\{\mathbf R\}$ be the Bravais lattice and define the translation operator $\hat T_{\mathbf R}\psi(\mathbf r)=\psi(\mathbf r+\mathbf R)$. Because the crystal potential is periodic, $V(\mathbf r+\mathbf R)=V(\mathbf r)$, one has

$$[\hat H,\hat T_{\mathbf R}]=0,\qquad \hat T_{\mathbf R}\hat T_{\mathbf R'}=\hat T_{\mathbf R'}\hat T_{\mathbf R}=\hat T_{\mathbf R+\mathbf R'} .$$

The set $\{\hat H,\hat T_{\mathbf R}\}$ is therefore a family of mutually commuting operators, and the eigenstates of $\hat H$ may be chosen as simultaneous eigenstates of every $\hat T_{\mathbf R}$.

### 1.2 The translation eigenvalues

Write $\hat T_{\mathbf R}\psi=c(\mathbf R)\psi$. The group law implies $c(\mathbf R+\mathbf R')=c(\mathbf R)\,c(\mathbf R')$. Impose Born–von Kármán boundary conditions on a crystal of $N=N_1N_2N_3$ cells, $\hat T_{N_i\mathbf a_i}=1$. Then $c(\mathbf a_i)^{N_i}=1$, so $c(\mathbf a_i)=e^{2\pi i m_i/N_i}$ with integer $m_i$. Defining

$$\mathbf k=\sum_{i=1}^{3}\frac{m_i}{N_i}\,\mathbf b_i,\qquad \mathbf a_i\cdot\mathbf b_j=2\pi\delta_{ij},$$

one obtains $c(\mathbf R)=e^{i\mathbf k\cdot\mathbf R}$. The unit modulus $|c|=1$ is a consequence of the unitarity of $\hat T_{\mathbf R}$ and of the boundary condition (equivalently, normalizability); the hermiticity of $\hat H$ guarantees only that the energies are real.

**Bloch theorem.**

$$\psi_{n\mathbf k}(\mathbf r+\mathbf R)=e^{i\mathbf k\cdot\mathbf R}\psi_{n\mathbf k}(\mathbf r)\quad\Longleftrightarrow\quad \psi_{n\mathbf k}(\mathbf r)=e^{i\mathbf k\cdot\mathbf r}u_{n\mathbf k}(\mathbf r),\qquad u_{n\mathbf k}(\mathbf r+\mathbf R)=u_{n\mathbf k}(\mathbf r).$$

### 1.3 Brillouin zone and band index

Since $e^{i\mathbf G\cdot\mathbf R}=1$ for every reciprocal lattice vector $\mathbf G$, the labels $\mathbf k$ and $\mathbf k+\mathbf G$ give the same translation eigenvalue and are physically equivalent. It thus suffices to restrict $\mathbf k$ to the first Brillouin zone (BZ), which contains exactly $N$ allowed points. Each band therefore accommodates $2N$ electrons including spin.

At fixed $\mathbf k$ the periodic part obeys

$$\hat H_{\mathbf k}\,u_{n\mathbf k}=\varepsilon_{n\mathbf k}u_{n\mathbf k},\qquad \hat H_{\mathbf k}=e^{-i\mathbf k\cdot\mathbf r}\hat He^{i\mathbf k\cdot\mathbf r}=\frac{(\hat{\mathbf p}+\hbar\mathbf k)^2}{2m}+V(\mathbf r),$$

an eigenvalue problem posed on a single unit cell with periodic boundary conditions. Its spectrum is discrete, and the discrete label is the band index $n$.

### 1.4 Crystal momentum

A Bloch state is not an eigenstate of $\hat{\mathbf p}$:

$$\hat{\mathbf p}\,\psi_{n\mathbf k}=\hbar\mathbf k\,\psi_{n\mathbf k}+e^{i\mathbf k\cdot\mathbf r}\big(-i\hbar\nabla u_{n\mathbf k}\big),$$

and the second term is not proportional to $\psi_{n\mathbf k}$ unless $u_{n\mathbf k}$ is constant. The quantity $\hbar\mathbf k$ is therefore called the crystal momentum; it is conserved only modulo $\hbar\mathbf G$. The actual expectation value of the momentum is set by the group velocity,

$$\langle\psi_{n\mathbf k}|\hat{\mathbf p}|\psi_{n\mathbf k}\rangle=\frac{m}{\hbar}\nabla_{\mathbf k}\varepsilon_{n\mathbf k},$$

which vanishes, for instance, at a 1D band edge $k=\pi/a$ even though $\hbar k\neq0$.

### 1.5 Empty-lattice limit

For $V\to0$ but with the lattice periodicity retained, the free-electron parabola is folded into the BZ:

$$\varepsilon_n(k)=\frac{\hbar^2}{2m}\Big(k+\frac{2\pi n}{a}\Big)^2,\qquad k\in(-\pi/a,\pi/a] .$$

The folded branches cross at $k=0$ and $k=\pm\pi/a$; a weak potential lifts these crossings (Sec. 2).

## 2. Nearly-free-electron limit

Expand the potential as $V(x)=\sum_G V_Ge^{iGx}$ with $G=2\pi m/a$, so that $\langle k|V|k-G\rangle=V_G$. For generic $k$ the effect of $V$ is a second-order energy shift. At the Bragg condition $|k|=|k-G|$, i.e. $k=G/2$, the plane waves $|k\rangle$ and $|k-G\rangle$ are degenerate and degenerate perturbation theory reduces to

$$\begin{pmatrix}\varepsilon^0_k & V_G^*\\ V_G & \varepsilon^0_{k-G}\end{pmatrix},\qquad \varepsilon_\pm=\frac{\varepsilon^0_k+\varepsilon^0_{k-G}}{2}\pm\sqrt{\Big(\frac{\varepsilon^0_k-\varepsilon^0_{k-G}}{2}\Big)^2+|V_G|^2}.$$

At the zone boundary the first term under the square root vanishes and a gap

$$E_g=2|V_G|$$

opens. The eigenstates there are standing waves, $\cos(\pi x/a)$ and $\sin(\pi x/a)$, with zero group velocity. If the ions sit at $x=0$ and $V_G<0$, then $V(x)=2V_G\cos(2\pi x/a)$ is minimal at the ions; the cosine state, which concentrates charge on the ions, forms the lower band at $\varepsilon^0-|V_G|$, and the sine state the upper band at $\varepsilon^0+|V_G|$. To first order the $n$-th gap is controlled by the Fourier component that connects the corresponding degenerate pair; the gap at $k=0$ between the second and third bands, for example, is $2|V_{4\pi/a}|$.

## 3. Tight-binding limit

### 3.1 One-dimensional chain

Take one orthonormal orbital $|j\rangle$ per site, on-site energy $\varepsilon_0$ and nearest-neighbour hopping $-t$ ($t>0$):

$$\hat H=\varepsilon_0\sum_j|j\rangle\langle j|-t\sum_j\big(|j\rangle\langle j+1|+\text{h.c.}\big).$$

The Bloch sum $|k\rangle=N^{-1/2}\sum_je^{ikja}|j\rangle$ satisfies Bloch's theorem by construction and diagonalizes $\hat H$:

$$\varepsilon(k)=\varepsilon_0-2t\cos ka .$$

The bandwidth is $4t$. Near the band bottom, $\varepsilon\simeq\varepsilon_0-2t+ta^2k^2$; matching to $\hbar^2k^2/2m^*$ gives

$$m^*=\frac{\hbar^2}{2ta^2},$$

so weaker hopping produces heavier carriers.

### 3.2 Graphene

The honeycomb lattice has two sites per cell, A and B. With C–C distance $a$, the vectors from an A site to its three B neighbours are $\boldsymbol\delta_1=\tfrac a2(1,\sqrt3)$, $\boldsymbol\delta_2=\tfrac a2(1,-\sqrt3)$, $\boldsymbol\delta_3=-a(1,0)$. Forming one Bloch sum per sublattice yields the $2\times2$ Bloch Hamiltonian

$$H_{\mathbf k}=\begin{pmatrix}\varepsilon_A & -t\,f(\mathbf k)\\ -t\,f^*(\mathbf k) & \varepsilon_B\end{pmatrix},\qquad f(\mathbf k)=\sum_{j=1}^{3}e^{i\mathbf k\cdot\boldsymbol\delta_j}.$$

For $\varepsilon_A=\varepsilon_B=0$ the bands are $\varepsilon_\pm=\pm t|f(\mathbf k)|$. At the BZ corners, e.g. $\mathbf K=\big(\tfrac{2\pi}{3a},\tfrac{2\pi}{3\sqrt3a}\big)$, the three phases are $e^{2\pi i/3},1,e^{-2\pi i/3}$ and sum to zero, so the bands touch. Expanding $\mathbf k=\mathbf K+\mathbf q$ gives the Dirac cone

$$\varepsilon_\pm\simeq\pm\hbar v_F|\mathbf q|,\qquad v_F=\frac{3ta}{2\hbar}.$$

With $t\approx2.7$ eV and $a=1.42$ Å, $v_F\approx0.9\times10^6$ m/s. Increasing $t$ does not open a gap, because $f(\mathbf K)=0$ regardless of $t$.

### 3.3 Two-band Hamiltonians and sublattice asymmetry

Any $2\times2$ Hermitian matrix can be written $H=d_0\,\mathbb 1+\mathbf d\cdot\boldsymbol\sigma$, with eigenvalues $d_0\pm|\mathbf d|$. The diagonal entries contribute $d_0=(\varepsilon_A+\varepsilon_B)/2$ and $d_z=(\varepsilon_A-\varepsilon_B)/2$. Breaking the A/B equivalence, $\varepsilon_A-\varepsilon_B=\Delta$ (as in hexagonal BN), gives

$$\varepsilon_\pm(\mathbf K+\mathbf q)\simeq d_0\pm\sqrt{(\Delta/2)^2+(\hbar v_Fq)^2},$$

a gap of $|\Delta|$ at $\mathbf K$. Setting $q=0$, or checking trace and determinant, is a reliable guard against factor-of-two errors in such expressions.

## 4. Wannier functions and gauge freedom

### 4.1 Origin of the gauge freedom

At each $\mathbf k$ the eigenvalue problem determines $|\psi_{n\mathbf k}\rangle$ only up to a phase, and the phases at different $\mathbf k$ are independent:

$$\psi_{n\mathbf k}\;\to\;e^{i\varphi_n(\mathbf k)}\psi_{n\mathbf k}.$$

For a composite group of $J$ bands that touch or cross, the freedom enlarges to a unitary mixing

$$\tilde\psi_{n\mathbf k}=\sum_{m=1}^{J}U_{mn}(\mathbf k)\,\psi_{m\mathbf k},\qquad U(\mathbf k)\in U(J).$$

Admissible gauges must respect the BZ periodicity, $\psi_{n,\mathbf k+\mathbf G}=\psi_{n\mathbf k}$. A numerical diagonalization performed independently at each $\mathbf k$ returns effectively random phases.

### 4.2 Definition and basic properties

$$w_{n\mathbf R}(\mathbf r)=\frac{V}{(2\pi)^3}\int_{\rm BZ}d^3k\,e^{-i\mathbf k\cdot\mathbf R}\psi_{n\mathbf k}(\mathbf r),\qquad \psi_{n\mathbf k}(\mathbf r)=\sum_{\mathbf R}e^{i\mathbf k\cdot\mathbf R}w_{n\mathbf R}(\mathbf r).$$

Wannier functions are translates of one another, $w_{n\mathbf R}(\mathbf r)=w_{n\mathbf 0}(\mathbf r-\mathbf R)$, form an orthonormal set, and span the same space as the Bloch states of the band group. They are not eigenstates of $\hat H$.

### 4.3 Localization is decided by the gauge

A Wannier function is a superposition of all Bloch states of the band, and the phases $\varphi(\mathbf k)$ determine where these interfere constructively. For the 1D chain of Sec. 3.1,

$$w_0(j)=\frac1N\sum_ke^{i[\varphi(k)+kja]},$$

the average of $N$ unit complex numbers. Four cases illustrate the general rule:

| Gauge $\varphi(k)$ | $w_0$ | Character |
|---|---|---|
| $0$ | $\delta_{j0}$ | perfectly localized |
| $mka$ (smooth winding) | $\delta_{j,-m}$ | same shape, shifted by $m$ cells |
| $0$ for $k<0$, $\pi$ for $k>0$ | $\lvert w_0(j)\rvert=2/(\pi\lvert j\rvert)$ for odd $j$ | power-law tail, divergent spread |
| random | $\lvert w_0(j)\rvert^2\sim1/N$ | delocalized over the chain |

This is the Fourier principle that smoothness in one variable corresponds to decay in the conjugate one: a gauge that is analytic and BZ-periodic yields exponentially localized Wannier functions, a discontinuity yields a power-law tail, and a random gauge yields no localization at all. Multiplying by a phase is not in itself harmful; non-smoothness is.

### 4.4 Gauge-invariant and gauge-dependent quantities

Band energies, the charge density $\sum_{n\mathbf k}|\psi_{n\mathbf k}|^2$ and the band projector $\hat P=\sum_{\mathbf k}\sum_{n\in J}|\psi_{n\mathbf k}\rangle\langle\psi_{n\mathbf k}|$ are invariant. The shape and spread of the Wannier functions are not.

The Wannier centre is expressed through the Berry connection $A_n(k)=i\langle u_{nk}|\partial_ku_{nk}\rangle$:

$$\bar x_n=\langle w_{n0}|x|w_{n0}\rangle=\frac{a}{2\pi}\int_{\rm BZ}A_n(k)\,dk .$$

Under $u\to e^{i\varphi}u$, $A\to A-\partial_k\varphi$. For a BZ-periodic gauge the phase can wind only by $2\pi m$ across the zone, so

$$\bar x_n\;\to\;\bar x_n-ma .$$

A single-band Wannier centre is thus gauge invariant modulo a lattice constant; the change merely relabels which cell is called $\mathbf R=0$. For a composite group, $U(\mathbf k)$ can shift individual centres continuously, and only their sum modulo $a$ is invariant.

### 4.5 Why band mixing is needed

At crossings and degeneracies the eigenvectors of individual bands can be non-smooth in $\mathbf k$ for every choice of phase. Mixing the bands with $U(\mathbf k)$ allows smooth combinations to be built. The four valence bands of Si are the standard illustration: the mixed Wannier functions are not atomic orbitals but sp³-like bond orbitals centred on the bonds.

## 5. Maximally localized Wannier functions

### 5.1 Spread functional

To select a gauge one minimizes the total quadratic spread

$$\Omega=\sum_n\Big[\langle w_{n0}|r^2|w_{n0}\rangle-\big|\langle w_{n0}|\mathbf r|w_{n0}\rangle\big|^2\Big].$$

### 5.2 Decomposition

Inserting $1=\hat P+\hat Q$ between the two position operators in $\langle r^2\rangle$ yields

$$\Omega=\Omega_I+\tilde\Omega,\qquad \Omega_I=\sum_n\langle w_{n0}|\,\mathbf r\,\hat Q\,\mathbf r\,|w_{n0}\rangle,$$

$$\tilde\Omega=\underbrace{\sum_n\sum_{\mathbf R\neq0}\big|\langle w_{n\mathbf R}|\mathbf r|w_{n0}\rangle\big|^2}_{\Omega_D}+\underbrace{\sum_{m\neq n}\sum_{\mathbf R}\big|\langle w_{m\mathbf R}|\mathbf r|w_{n0}\rangle\big|^2}_{\Omega_{OD}} .$$

$\Omega_I$ measures how far $\mathbf r$ carries a Wannier function out of the chosen band space; $\Omega_D$ and $\Omega_{OD}$ measure its spill-over, within that space, onto other cells and onto other Wannier functions.

### 5.3 The gauge-invariant part

$\Omega_I$ depends only on $\hat P$ and is therefore unaffected by any $U(\mathbf k)$. It is non-negative and constitutes a lower bound on the spread. Maximal localization (Marzari–Vanderbilt) consists in minimizing $\tilde\Omega$ alone. The resulting MLWFs remain non-unique up to lattice relabelling and overall phases, and the minimization can in practice land in local minima.

### 5.4 One-dimensional single band

Here $\Omega_{OD}=0$, and in the continuum-$k$ limit

$$\Omega_D=\frac{a}{2\pi}\int_{\rm BZ}dk\,\big[A(k)-\bar A\big]^2,\qquad \bar A=\frac{a}{2\pi}\int_{\rm BZ}A\,dk,$$

$$\Omega_I=\frac{a}{2\pi}\int_{\rm BZ}dk\,\Big[\langle\partial_ku|\partial_ku\rangle-\big|\langle u|\partial_ku\rangle\big|^2\Big].$$

Since $A\to A-\partial_k\varphi$, a gauge with uniform Berry connection exists and makes $\Omega_D=0$: in one dimension the maximally localized single-band Wannier function is the one built from the gauge whose Berry connection is constant, and its spread equals $\Omega_I$, the BZ integral of the quantum metric. In the idealized chain of Sec. 3.1, with point-like orbitals, $\hat Q\,x\,\hat P=0$, so $\Omega_I=0$, and the gauge $\varphi=0$ attains $\Omega=0$.

### 5.5 Practical construction

The functional $\tilde\Omega$ and its gradient can be evaluated from the overlap matrices $M_{mn}^{(\mathbf k,\mathbf b)}=\langle u_{m\mathbf k}|u_{n,\mathbf k+\mathbf b}\rangle$ between neighbouring $\mathbf k$ points, so the minimization reduces to a steepest-descent search over $U(\mathbf k)$, as implemented in Wannier90 on top of first-principles Bloch states. When the target bands are entangled with others, a preliminary disentanglement step first selects, within an energy window, the $J$-dimensional subspace that minimizes $\Omega_I$. The MLWF Hamiltonian matrix elements $\langle w_{m\mathbf 0}|\hat H|w_{n\mathbf R}\rangle$ are then first-principles tight-binding parameters, closing the loop with Sec. 3.

## Readings

- N. W. Ashcroft and N. D. Mermin, *Solid State Physics* (Holt, Rinehart and Winston, 1976), Ch. 8–10.
- N. Marzari, A. A. Mostofi, J. R. Yates *et al.*, "Maximally localized Wannier functions: Theory and applications", *Rev. Mod. Phys.* **84**, 1419 (2012), Sec. II. [doi:10.1103/RevModPhys.84.1419](https://doi.org/10.1103/RevModPhys.84.1419), [arXiv:1112.5411](https://arxiv.org/abs/1112.5411)
