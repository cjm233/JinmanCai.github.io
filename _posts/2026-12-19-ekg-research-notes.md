---
layout: post
title: "Einstein–Klein–Gordon Joint Quantization: Research Notes, Stages 1–131"
date: 2026-12-19
math: true
categories: [research, theoretical-physics]
tags: [quantum-gravity, Einstein-Klein-Gordon, semiclassical-gravity, renormalization]
---

# From null-cone constraints and quantum geometric algebras to continuum one-loop backreaction

**Research notes | Stages 1–131 | 19 December 2026**

Based on the two original research records (R1 and R2) and the subsequent research dialogue through Stage 131.

> **Status and scope.** This is a working research note, not a peer-reviewed paper. It distinguishes identities within a specified model, conditional mathematical theorems, finite-cutoff numerical evidence, proposed constructions, and unresolved questions. Neither a conditional result nor finite-dimensional numerical convergence is taken as proof of a complete four-dimensional theory of quantum gravity.

## Abstract

The project began with an attempt to formulate a background-independent, nonperturbative quantum theory of gravity coupled to a scalar field, using gravitational constraints on intersecting null cones and a joint symplectic structure. One objective was to obtain a controllable physical state space for a finite causal diamond. The two original research records comprise 3,712 PDF pages; subsequent work extended the investigation to Stage 131. Along the way, it became clear that classical focusing positivity, area bounds, energy saturation and finite-dimensional physical Hilbert spaces do not automatically imply one another. Direct normal ordering, positive exponentiation and simple vacuum subtraction also fail to meet all ultraviolet and positivity requirements simultaneously. The later work therefore concentrated on a concrete, calculable, spherically symmetric massless Einstein–Klein–Gordon (EKG) model.

These notes reconstruct the exact mass constraint, its response kernel, the reduced geometric Poisson algebra, source-dependent dynamics and the full local–nonlocal Hessian. They then describe the leading quantum geometric algebra with spacetime smearing, composite-source mixing, finite-cutoff Gaussian symplectic evolution and one-loop mean-field energy conservation. The accounting of static Born-subtracted polarization, dynamical polarization and the finite restoration of reference-vacuum terms is developed explicitly. Finally, the notes address optical coordinates, Sylvester normal forms, second-order dynamical reference states, energy-weighted trace-class estimates, boundary obstructions to background differentiation, and sufficient conditions for continuum mean-field well-posedness.

The strongest established results concern the exact nonlinear classical structure in a specified regular canonical sector and causal one-loop backreaction at finite cutoff. Several continuum estimates have been obtained conditionally on smooth, compatible backgrounds. A fully covariant reference-restoration force, continuum quantum stress tensor and geometric Ward identities have not yet been established together. Nonperturbative positivity, a physical clock and finite-rank physical projections remain separate open problems.

**Keywords:** Einstein–Klein–Gordon; Misner–Sharp mass; null cones; Cartan–BFV; Bogoliubov transformations; Schatten ideals; second-order normal form; renormalization; causal backreaction.

### Evidence and conventions

| Level | Meaning |
|---|---|
| Identity | Derivable explicitly within the model and gauge specified in the text. |
| Conditional theorem | A mathematical conclusion under stated sufficient hypotheses; their verification for the full EKG system remains a separate task. |
| Numerical evidence | Recorded computations for specified parameters and cutoffs, not a rigorous continuum error bound. |
| Proposed construction | An explicit formula or matching prescription without a complete existence or covariance proof. |
| Negative result | An obstruction under stated assumptions, not a universal no-go theorem for quantum gravity. |

**Source convention.** R1 denotes the original file `记录1.pdf` (1,326 pages, Stages 1–33 and preliminary discussion); R2 denotes `记录2.pdf` (2,386 pages, Stages 34–119). C120–C131 refer to the subsequent research dialogue. Page numbers are the original PDF page positions. The mathematical expressions have been reconstructed and typeset rather than copied from potentially corrupted PDF text extraction. Some Stage 131 attachments could not be reopened; those findings are identified as dialogue reports. No numerical experiment was rerun for these notes, and no external literature-priority or originality survey was performed.

## Contents

1. [Research framework](#section-1)
2. [Null-cone algebra and spectral projections](#section-2)
3. [Exact spherical classical reduction](#section-3)
4. [Geometric canonical algebra and source-dependent transport](#section-4)
5. [The full gravitational Hessian and stability](#section-5)
6. [Covariant constraints and reduced quantization](#section-6)
7. [Leading quantum geometric algebra and domain obstructions](#section-7)
8. [Composite-operator mixing and positivity obstructions](#section-8)
9. [Finite-cutoff one-loop causal dynamics](#section-9)
10. [One-loop divergences and reference-vacuum restoration](#section-10)
11. [Static and dynamical gravitational vacuum polarization](#section-11)
12. [Optical coordinates and second-order dynamical normal form](#section-12)
13. [Stage 131: matching and background-variation obstructions](#section-13)
14. [Numerical evidence](#section-14)
15. [Results and next research tasks](#section-15)

<a id="section-1"></a>

## 1. Research framework

### 1.1 The original problem and its mathematical levels

For a minimally coupled scalar field in four dimensions, consider the action

$$
S[g,\phi]=\int\mathrm{d}^4x\sqrt{-g}
\left[\frac{R-2\Lambda}{16\pi G}-\frac12g^{\mu\nu}\partial_\mu\phi\partial_\nu\phi-\frac12 m^2\phi^2\right]+S_{\partial}.
\tag{1.1}
$$

Its variation gives the Einstein and Klein–Gordon equations:

$$
\begin{aligned}
G_{\mu\nu}+\Lambda g_{\mu\nu}&=8\pi G T_{\mu\nu},&
(\Box_g-m^2)\phi&=0.
\end{aligned}
\tag{1.2}
$$

The initial proposal was to reduce the geometric and matter data on null cones together, define a common Poisson algebra and its quantum representation, and then select admissible states using a geometric clock or physical constraints. Four levels must be kept distinct: classical reduction, finite-cutoff quantization, a continuum effective theory, and the nonperturbative physical Hilbert space. None automatically establishes the next.

### 1.2 Null focusing and the classical origin of geometric clocks

Let $k^\mu=\mathrm{d} x^\mu/\mathrm{d}\lambda$ be the affinely parametrized generator of a twist-free null congruence, with expansion $\theta$ and shear $\sigma_{AB}$. On solutions of the Einstein equation,

$$
\frac{\mathrm{d}\theta}{\mathrm{d}\lambda}=-\frac12\theta^2-\sigma_{AB}\sigma^{AB}
-8\pi G(k^\mu\nabla_\mu\phi)^2.
\tag{1.3}
$$

This is the Raychaudhuri equation under the stated affine and twist-free conditions. Since $\theta=(\log\sqrt{q})'$, transverse area evolution is controlled by both matter and gravitational radiation. A classical clock may be defined using integrated focusing or affine-length relations; however, replacing the pointwise nonnegative terms in (1.3) by renormalized quantum operators does not preserve the classical inequalities automatically.

Under spherical symmetry, the shear vanishes. The areal radius $r$ satisfies $\theta=2r'/r$, so

$$
r''=-4\pi G r\, (\phi')^2.
\tag{1.4}
$$

This provides the simplified foundation for nonlinear focusing estimates in the original investigations. For a massless field, the constant shift $\phi\mapsto\phi+c$ leaves the focusing source unchanged. If this zero mode is retained, the clock cannot control the entire scalar configuration; one must specify whether it is fixed or quotiented out.

### 1.3 Overview of the research stages

| Stages | Principal work | Status |
|---|---|---|
| 1–17 | Four-dimensional characteristic data, symplectic current, Peierls bracket, clock spectra and focusing kernels | Classical/linear, conditional and negative results |
| 18–33 | Spherical double-null propagation, mass clocks, compressed algebras, gluing, replicas and entropy | Conditional spectral and entropy structures |
| 34–45 | Nonspherical extensions, joint BV–BRST, nonlinear geometric Hamiltonians | Classical structure and UV obstructions |
| 46–78 | First-order Cartan constraints, BFV, geometric integration, measure and boundary polarization | Local classical results and partial finite-cutoff matching |
| 79–106 | Positivity, vacuum reconstruction, geometric composite operators, semiclassical response | Several no-go results and leading-order models |
| 107–119 | Source matching, Schur complements, full Hessian and dynamic polarization | Closed finite-cutoff one-loop system |
| 120–131 | Reference-vacuum restoration, adiabatic reference states, optical normal forms and renormalized forces | Conditional continuum control and boundary-variation obstruction |

*Record references: R1 pp. 274–1326; R2 pp. 7–2386; C120–C131.*

<a id="section-2"></a>

## 2. Null-cone algebra and spectral projections

### 2.1 Covariant symplectic current and fixed-background algebra

On a fixed background, two solutions $u,v$ of the linear Klein–Gordon equation define the conserved current

$$
j^\mu(u,v)=u\nabla^\mu v-v\nabla^\mu u,
\qquad \nabla_\mu j^\mu=0.
\tag{2.1}
$$

If the hypersurfaces, end caps and boundary conditions make the additional Stokes fluxes vanish, then

$$
\Omega_\Sigma(u,v)=\int_\Sigma \mathrm{d}\Sigma_\mu\,j^\mu(u,v)
\tag{2.2}
$$

is independent of the compatible hypersurface chosen. For coupled gravitational and matter perturbations, the second variation of the action gives a mixed Hessian. For a suitably gauge-fixed hyperbolic operator $L$, assuming the retarded and advanced Green operators exist, the Peierls bracket of physical observables is

$$
\{F,G\}_{\rm P}=\left\langle F^{(1)},(G_{\rm ret}-G_{\rm adv})G^{(1)}\right\rangle .
\tag{2.3}
$$

Equivalence between the reduced null-cone bracket and the Peierls bracket requires the same gauge-invariant solution space, boundary conditions and nondegenerate symplectic form. Two-end Dirichlet constraints may introduce zero modes or a noninvertible first-order symplectic operator. A fixed-background result is not a complete nonlinear coupled quantum algebra.

*Record references: R1 pp. 129, 334–370; R2 pp. 74–97.*

### 2.2 A sufficient criterion for finite rank, not an area bound

**Proposition 2.1.** Let $T\ge0$ have compact resolvent. Let $P$ be an orthogonal projection with range in the form domain of $T$, such that for every $\psi\in\operatorname{Ran}P$,

$$
\left\langle \psi,T\psi\right\rangle\le E\left\lVert \psi\right\rVert^2 .
\tag{2.4}
$$

Then $P$ has finite rank.

**Proof.** Choose $\Lambda>E$ and let $Q=\mathbf1_{[0,\Lambda]}(T)$. Compact resolvent implies that $Q$ has finite rank. If $\psi\in\operatorname{Ran}P$ and $Q\psi=0$, then $\left\langle \psi,T\psi\right\rangle\ge\Lambda\left\lVert \psi\right\rVert^2$, contradicting the energy bound unless $\psi=0$. Thus $Q$ is injective on $\operatorname{Ran}P$, and $\operatorname{rank}P\le\operatorname{rank}Q$. $\square$

For regulated projections $P_M$, a physical nondegenerate limit also requires convergence in a common Hilbert space, a uniform reference-energy bound and nonzero acceptance probability, for example $\liminf_M\left\langle \Omega,P_M\Omega\right\rangle>0$. A bounded area or Brown–York energy controls a spectral range but not its multiplicities: even the identity operator is bounded in infinite dimension.

*Record references: R1 pp. 1094–1096; R2 pp. 1942–1944.*

### 2.3 Finite-dimensional compression and low-energy CCR

Let $P$ be a projection and set $A_P=PAP$, $B_P=PBP$. On compatible domains, the exact identity is

$$
[A_P,B_P]=P[A,B]P-PA(I-P)BP+PB(I-P)AP .
\tag{2.5}
$$

It follows by inserting $I=P+(I-P)$ in $PABP$ and $PBAP$. The last two terms are leakage corrections. For a low-energy subspace $P_0\le P$, for instance,

$$
\left\lVert P_0 PA(I-P)BP P_0\right\rVert
\le \left\lVert (I-P)A^*P_0\right\rVert\left\lVert (I-P)BP_0\right\rVert.
\tag{2.6}
$$

Thus if the relevant leakage tends to zero, low-energy compressed commutators can approximate the continuum algebra. Exact $[q,p]=i\hbar I$ cannot hold on an entire finite-dimensional space, because the trace of a commutator vanishes. The truncated oscillator gives an exact example:

$$
[a_N,a_N^\dagger]=I_N-N|N-1\rangle\langle N-1|.
\tag{2.7}
$$

The usual relation is recovered on a low-energy sector away from the highest truncated state, but the error cannot vanish in operator norm on the entire finite-dimensional space. Earlier low-energy Weyl and Hadamard comparison models exhibit this conditional mechanism; they cannot replace the construction of a genuine physical projection.

*Record references: R1 pp. 537–581, 1153–1175.*

### 2.4 Logical limits of gluing and generalized entropy

For two constraint projections $P,Q$ in finite dimension, the spectrum of $PQP$ lies in $[0,1]$. Its unit-eigenvalue subspace is $\operatorname{Ran}P\cap\operatorname{Ran}Q$. Therefore

$$
\lim_{n\to\infty}\operatorname{Tr}[(PQP)^n]=\dim(\operatorname{Ran}P\cap\operatorname{Ran}Q).
\tag{2.8}
$$

This is exact finite-dimensional intersection counting. One cannot interchange $n\to\infty$ and UV-cutoff removal without further proof. Likewise, a strictly positive trace-class gluing weight $W$ with $\operatorname{Tr} W<\infty$ does not imply finite dimension. An additional uniform lower bound $W\ge cI$ would imply $\operatorname{Tr} W\ge c\dim\mathcal H$.

With the appropriate Euclidean sign convention, the fixed-geometry Einstein conical replica calculation gives

$$
I_n-nI_1=(n-1)\frac{A}{4G}+O((n-1)^2),
\tag{2.9}
$$

and hence the geometric entropy contribution $A/(4G\hbar)$. This is a local action contribution, not a count of physical microscopic states. Dynamical replica saddles on nonextremal common spheres, the full finite scalar and gravitational ghost entropy, and positivity after physical projection remain separate problems.

*Record references: R1 pp. 1225, 1247, 1271, 1296–1325.*

<a id="section-3"></a>

## 3. Exact spherical classical reduction

### 3.1 Gauge, variables and boundary conditions

The rest of the main analysis concerns spherical EKG with $m=\Lambda=0$ in an untrapped annulus $I=[r_a,b]$ with $r_a>0$, using areal radius as coordinate. In polar-areal gauge,

$$
\mathrm{d} s^2=-f w^2\mathrm{d} t^2+f^{-1}\mathrm{d} r^2+r^2\mathrm{d}\Omega_2^2,
\quad f=1-\frac{2GC}{r},\quad h=fw .
\tag{3.1}
$$

In the radial-field normalization of the records, angular integration factors are absorbed into $\chi=r\phi$ and its canonical momentum $\Pi$. Define

$$
Y=\chi'-\frac\chi r,\quad
a=\tfrac12(Y^2+\Pi^2),\quad j=\Pi Y,
\quad \{\chi(r),\Pi(s)\}=\delta(r-s).
\tag{3.2}
$$

Fix the inner-boundary mass $m_a$, impose scalar Dirichlet conditions and sufficient time compatibility, and in the source-free case take the time at $b$ to be the wall proper time. No claim is made that this canonical chart extends across $f=0$, or that fixed outer-wall mass and fixed outer-wall time can automatically be imposed as independent quantum boundary conditions.

### 3.2 Exact mass constraint and integral solution

The Einstein radial constraint and lapse equation in this sector give

$$
C'=fa=a-\frac{2G}{r}aC,\qquad C(r_a)=m_a.
\tag{3.3}
$$

Define

$$
B(u,R)=2G\int_u^R\frac{a(s)}s\mathrm{d} s .
\tag{3.4}
$$

Using an integrating factor in (3.3), one obtains

$$
\boxed{
C(R)=m_a e^{-B(r_a,R)}+\int_{r_a}^R a(u)e^{-B(u,R)}\mathrm{d} u .}
\tag{3.5}
$$

If $m_a\ge0$, $a\ge0$ and $f(r_a)>0$, then $f'=(1-f)/r-(2Ga/r)f$. At $f=0$ its derivative would be $1/r>0$, so the classical radial solution remains in $f>0$ on a regular finite interval. A uniform positive lower bound for a family of backgrounds still needs separate control.

Define the Brown–York-type boundary Hamiltonian relative to flat space:

$$
H_b(C_b)=\frac bG(1-\sqrt{f_b}),\qquad
H_b'=f_b^{-1/2},\quad H_b''=\frac{G}{b f_b^{3/2}}.
\tag{3.6}
$$

Here $C_b=C(b)$ and $f_b=f(b)$; the fixed inner-boundary parameter and the source-free time convention must be kept consistent.

*Record references: R2 pp. 1723–1758, 2074–2076; C126, C130.*

### 3.3 Exact functional response

Vary (3.3) at fixed $m_a$:

$$
(\delta C)'=f\,\delta a-\frac{2Ga}{r}\delta C,\qquad \delta C(r_a)=0 .
\tag{3.7}
$$

Using the integrating factor again,

$$
\boxed{\delta C(R)=\int_{r_a}^R f(u)e^{-B(u,R)}\delta a(u)\mathrm{d} u.}
\tag{3.8}
$$

Let $p_R(u)=\Theta(R-u)f(u)e^{-B(u,R)}$. The chain rule for (3.6) yields

$$
\delta H_b=\int h(r)\delta a(r)\mathrm{d} r,\quad
w(r)=\frac{e^{-B(r,b)}}{\sqrt{f_b}},\quad h(r)=f(r)w(r).
\tag{3.9}
$$

From $w'=2Ga w/r$ and the equation for $f'$,

$$
\boxed{\frac{h'}{h}=\frac{1-f}{rf}},\qquad h_b=\sqrt{f_b}.
\tag{3.10}
$$

Consequently the Hamilton equations are

$$
\dot\chi=h\Pi,\qquad \dot\Pi=(hY)'+\frac{hY}{r}.
\tag{3.11}
$$

These equations show how the Einstein constraints determine the nonlocal propagation coefficient of the matter field.

### 3.4 Local weak field does not guarantee globally weak coupling

Consider the comparison background $a=\alpha/(2G)$, $m_a=0$, $0<\alpha\ll1$. The integral solution gives

$$
C(r)=\frac{\alpha}{2G(1+\alpha)}\left[r-r_a\left(\frac{r_a}{r}\right)^\alpha\right],\quad
\frac{2GC(r)}r<\frac\alpha{1+\alpha}.
\tag{3.12}
$$

Nevertheless $B(r_a,b)=\alpha\log(b/r_a)$ can be of order one or larger when the scale ratio is large. Small compactness alone does not ensure that a Taylor expansion of the accumulated redshift is reliable. Global propagation estimates must also control accumulated redshift.

*Record references: R2 pp. 2076–2077.*

<a id="section-4"></a>

## 4. Geometric canonical algebra and source-dependent transport

### 4.1 Poisson bracket of smeared energy densities

For smooth, field-independent smearing functions $p,q$, set $A_p=\int p a\mathrm{d} r$. Integration by parts under Dirichlet boundary conditions gives

$$
\begin{aligned}
\frac{\delta A_p}{\delta\chi}&=-(pY)'-pY/r,&
\frac{\delta A_p}{\delta\Pi}&=p\Pi .
\end{aligned}
\tag{4.1}
$$

The canonical bracket then yields

$$
\{A_p,A_q\}=\int j(r)[p q'-q p']\mathrm{d} r .
\tag{4.2}
$$

Although $p_R$ depends on the background, calculating $\{C(R),C(S)\}$ only requires the first-order gradient $\delta C=p_R\delta a$; one must not vary $p_R$ again. Alternatively the step function can be handled by smooth approximation.

**Proposition 4.1 (Exact mass bracket).** For $r_a<R<S<b$ in the regular canonical sector,

$$
\boxed{\{C(R),C(S)\}=f(R)^2 e^{-B(R,S)}j(R).}
\tag{4.3}
$$

**Proof.** For $r<R$, $p_S=e^{-B(R,S)}p_R$, so the bulk terms in (4.2) cancel. At $r=R$, $p_R'$ contains $-f(R)\delta(r-R)$, while $p_S(R)=f(R)e^{-B(R,S)}$. The remaining term is $j(R)p_S(R)f(R)$, giving (4.3). The sharp endpoint is understood as a compatible distributional limit; smearing is more appropriate for quantization. $\square$

This identifies radial flux as the dynamical origin of geometric noncommutativity. It is the classical Dirac bracket in reduced coordinates, not an already renormalized sharp quantum commutator.

*Record references: R2 pp. 1774–1800, 2074–2075.*

### 4.2 Mass source and nonlocal flux

Introduce a smooth interior mass source $J(R)$ through

$$
H_J=H_b+\int_{r_a}^b J(R)C(R)\mathrm{d} R .
\tag{4.4}
$$

Exchanging the integration order in (3.8) gives

$$
\begin{aligned}
\delta H_J&=\int h_J\delta a\mathrm{d} r,\qquad h_J=fw_J,\\
w_J(r)&=w(r)+\int_r^b J(R)e^{-B(r,R)}\mathrm{d} R,\\
w_J'&=\frac{2Ga}{r}w_J-J,\\
\boxed{h_J'}&=\frac{1-f}{rf}h_J-Jf .
\end{aligned}
\tag{4.5–4.8}
$$

Using (4.3) and splitting the source integral into $S<R$ and $S>R$ gives

$$
\boxed{\dot C(R)=h_J(R)f(R)j(R)-\int_{r_a}^R J(u)f(u)^2e^{-B(u,R)}j(u)\mathrm{d} u.}
\tag{4.9}
$$

Alternatively, the Hamilton equations with $h$ replaced by $h_J$ give $\dot a=h_Jj'+2h_J'j$; integration by parts in (3.8) yields the same formula when reflection eliminates the inner-end flux. Without a source, $\dot C(R)=hf j$, so vanishing outer-wall flux implies $\dot C_b=0$. A sourced system generally has nonlocal energy transport, and if $J=J(t,R)$ then $\dot H_J=\int\dot J C\mathrm{d} R$.

*Record references: R2 pp. 1981–2013, 2075–2076.*

<a id="section-5"></a>

## 5. The full gravitational Hessian and stability

### 5.1 Second variation: local and nonlocal terms

Write $z=(\chi,\Pi)$, $\xi=(\xi_\chi,\xi_\Pi)$ and define

$$
Y_\xi=\xi_\chi'-\xi_\chi/r,\quad
a_\xi=Y Y_\xi+\Pi\xi_\Pi .
\tag{5.1}
$$

The first variation $\delta H_J=\int h_J\delta a$ gives

$$
\begin{aligned}
K_J[\xi,\eta]&=\int h_J(Y_\xi Y_\eta+\xi_\Pi\eta_\Pi)\mathrm{d} r\\
&\quad+\iint a_\xi(r)\,\mathcal K_J(r,u)\,a_\eta(u)\mathrm{d} r\mathrm{d} u .
\end{aligned}
\tag{5.2}
$$

The first term is $K_{\rm loc}$; the second is gravitational feedback induced by the constraint. To derive the kernel, first vary the response $p_R(r)$ of $C(R)$. For $r,u<R$,

$$
\frac{\delta^2 C(R)}{\delta a(r)\delta a(u)}
=-\frac{2G}{r_>} f(r_<)e^{-B(r_<,R)},\quad r_<=\min(r,u),\ r_>=\max(r,u).
\tag{5.3}
$$

Applying the chain rule to $H_b(C_b)$ and integrating against $J(R)$ then gives

$$
\boxed{
\mathcal K_J(r,u)=-\frac{2G}{r_>}w_J(r_>)f(r_<)e^{-B(r_<,r_>)}
+\frac{G}{b f_b^{3/2}}K_b(r)K_b(u),}
\tag{5.4}
$$

where $K_b(r)=f(r)e^{-B(r,b)}$. **This sourced kernel cannot be obtained merely by making the substitution $h\mapsto h_J$ in the source-free kernel.** If only the external mass-source contribution is varied, the boundary rank-one term is absent.

In the source-free case, $w(r_>)e^{-B(r_<,r_>)}=w(r_<)$, so

$$
\mathcal K(r,u)=-2G\frac{h(r_<)}{r_>}+\frac{G}{b\sqrt{f_b}}h(r)h(u).
\tag{5.5}
$$

This is a closed, symmetric form of the complete nonlocal feedback.

*Record references: R2 pp. 2210–2211, 2329–2330; C130–C131.*

### 5.2 Definite sign of source-free gravitational feedback

**Proposition 5.1.** Under $f>0$, $h>0$ and $J=0$, the gravitational Hessian satisfies $K_{\rm grav}\preceq0$.

**Proof.** Set $U(r)=1/[r h(r)]$. Equation (3.10) gives

$$
U'(r)=-\frac{1}{r^2 h(r)f(r)}<0.
\tag{5.6}
$$

Equation (5.5) becomes

$$
\mathcal K(r,u)=-2G h(r)h(u)\left[U(r_>)-\tfrac12 U(b)\right].
$$

Moreover $U(r_>)-\frac12U(b)=\frac12U(b)+\int_{r_>}^b\mathrm{d} v/(v^2h(v)f(v))$. Hence for real $g=a_\xi$,

$$
\begin{aligned}
\iint g(r)\mathcal K(r,u)g(u)\mathrm{d} r\mathrm{d} u
&=-\frac{G}{b h_b}\left(\int h g\mathrm{d} r\right)^2\\
&\quad-2G\int_{r_a}^b\frac{\mathrm{d} v}{v^2 h(v)f(v)}
\left(\int_{r_a}^v h g\mathrm{d} r\right)^2\le0.
\end{aligned}
\tag{5.7}
$$

This proves the result. $\square$

Negative semidefiniteness of the gravitational Hessian does not imply negativity of the full Hessian, nor does it prove enhanced particle production in every nonequilibrium state.

### 5.3 A cutoff-independent sufficient condition for positivity

**Proposition 5.2.** In the preceding source-free setting, suppose $m_a\ge0$ and

$$
\kappa=\frac{4G}{r_a}\int_{r_a}^b a(r)\mathrm{d} r<1 ,
$$

Then $K\ge(1-\kappa)K_{\rm loc}$.

**Proof.** Since $C\ge0$, equation (3.10) implies that $h$ is nondecreasing. The boundary rank-one term is nonnegative, so

$$
\begin{aligned}
-K_{\rm grav}[\xi,\xi]
&\le 2G\iint\frac{h(r_<)}{r_>}|a_\xi(r)||a_\xi(u)|\mathrm{d} r\mathrm{d} u\\
&\le\frac{2G}{r_a}\left(\int\sqrt h\,|a_\xi|\mathrm{d} r\right)^2.
\end{aligned}
\tag{5.8}
$$

By Cauchy–Schwarz,

$$
|a_\xi|^2\le 2a(Y_\xi^2+\xi_\Pi^2),\quad
\left(\int\sqrt h\,|a_\xi|\mathrm{d} r\right)^2
\le 2\left(\int a\mathrm{d} r\right)K_{\rm loc}[\xi,\xi].
$$

Combining these estimates proves the claim. If $0<h_-\le h\le h_+$ also holds, the local form is equivalent to the natural energy norm. $\square$

*Record references: R2 pp. 2330, 2337–2338; C130.*

### 5.4 Third variation in the energy space

Let $\mathcal X=H_0^1(I)\oplus L^2(I)$ with the equivalent norm $\left\lVert \xi\right\rVert_\mathcal X^2=\left\lVert Y_\xi\right\rVert_2^2+\left\lVert \xi_\Pi\right\rVert_2^2$. Because $r_a>0$ and Dirichlet conditions remove the boundary term, $\int Y_\xi^2=\int(\xi_\chi')^2$. For smooth backgrounds with a uniform positive lower bound on $f$, $a_\zeta\in L^1$ and $\left\lVert a_\zeta\right\rVert_1\le C\left\lVert \zeta\right\rVert_\mathcal X$. The mass response (3.8) immediately implies

$$
\left\lVert \delta C\right\rVert_\infty+\left\lVert \delta h_J\right\rVert_\infty+\left\lVert \delta\mathcal K_J\right\rVert_\infty\le C\left\lVert \zeta\right\rVert_\mathcal X .
$$

Also $\delta_\zeta a_\xi=Y_\zeta Y_\xi+\zeta_\Pi\xi_\Pi\in L^1$. Varying (5.2) and applying $L^1$–$L^\infty$ or Cauchy–Schwarz estimates to every term yields

$$
\boxed{|D K_J[z][\zeta](\xi,\eta)|
\le C\left\lVert \zeta\right\rVert_\mathcal X\left\lVert \xi\right\rVert_\mathcal X\left\lVert \eta\right\rVert_\mathcal X.}
\tag{5.9}
$$

This is the key analytic basis for controlling the quantum force through energy-weighted covariance. It does not establish differentiability of the reference state with respect to the background.

*Record reference: C131.*

<a id="section-6"></a>

## 6. Covariant constraints and reduced quantization

### 6.1 Spherical action and the Cartan–BFV approach

In the four-dimensional Einstein–Hilbert action, take $g_4=g_{ab}(x)\mathrm{d} x^a\mathrm{d} x^b+r^2(x)\mathrm{d}\Omega_2^2$. Integrating over the sphere and integrating the $\Box r$ term by parts gives, for vanishing cosmological constant,

$$
S_2=\frac1{4G}\int\sqrt{-g_2}\,[r^2 R_2+2(\nabla r)^2+2]\mathrm{d}^2x
-2\pi\int\sqrt{-g_2}\,r^2(\nabla\phi)^2\mathrm{d}^2x+S_{\partial,2}.
\tag{6.1}
$$

With $X=r^2$, the geometric terms are $XR_2+(\nabla X)^2/(2X)+2$. A first-order Cartan representation introduces an independent frame, connection and auxiliary multipliers. In suitable gauges the geometric constraints can be solved by first-order radial or time initial-value equations. This underlies the exact geometric integration attempted in Stages 46–78.

In classical BFV theory, suppose constraints $G_\alpha$ satisfy $\{G_\alpha,G_\beta\}=U_{\alpha\beta}^{\ \ \gamma}G_\gamma$. Introducing ghosts $c^\alpha$ and their canonical conjugates $\mathcal P_\alpha$, a typical lowest-order BRST charge is

$$
\Omega_{\rm BFV}=c^\alpha G_\alpha-\tfrac12 c^\alpha c^\beta U_{\alpha\beta}^{\ \ \gamma}\mathcal P_\gamma+\cdots .
$$

The sign depends on the graded Poisson convention. For field-dependent structure functions the higher terms must be obtained from the master equation; one cannot assume they vanish in an arbitrary system. Stage 53 obtained classical nilpotence under specified smooth nondegenerate field and compactly supported constraint assumptions. Stage 54 verified partial cancellation of Faddeev–Popov and geometric Jacobians in an initial-value-type regularization. The quantum master equation, integration domain, zero modes, corner terms for a genuine finite region and physical inner product remain incomplete.

### 6.2 Why the Schur complement is central to the coupled Hessian

Let the finite-cutoff extended action be $S(x,y)$, with matter variables $x$ and eliminable geometric variables $y$. Suppose $S_y(x,y(x))=0$ and $S_{yy}$ is invertible. The implicit function theorem gives

$$
y_x=-S_{yy}^{-1}S_{yx}.
\tag{6.2}
$$

Thus the directly reduced action $S_{\rm red}(x)=S(x,y(x))$ satisfies

$$
D_x^2 S_{\rm red}=S_{xx}-S_{xy}S_{yy}^{-1}S_{yx}.
\tag{6.3}
$$

This coincides with block elimination in the extended quadratic action, and

$$
\det\begin{pmatrix}S_{xx}&S_{xy}\\S_{yx}&S_{yy}\end{pmatrix}
=\det S_{yy}\,\det(D_x^2 S_{\rm red}).
\tag{6.4}
$$

If geometric variables are constraint multipliers rather than ordinary nondegenerate Gaussian variables, the appropriate constrained version must be applied after gauge fixing on an invertible subspace. The inverse of $S_{yy}$ cannot simply be assumed. Stages 107–109 verified matching between the geometric-constraint Schur complement and the directly reduced Hessian for a specified regularization and relational sources.

**Scope.** A finite-cutoff algebraic factorization does not establish equivalence of the full quantum theories. If reduction precedes quantization, the original path-integral measure, ghosts, boundary polarization, composite-source Jacobian and counterterms still require independent matching in the same gauge-fixed theory. Quantization of a spherically symmetric sector is also distinct from a four-dimensional quantization summing over all angular modes.

*Record references: R2 pp. 456–513, 551–618, 931–1143, 1981–2071.*

<a id="section-7"></a>

## 7. Leading quantum geometric algebra and domain obstructions

### 7.1 Fixed reference Fock representation

Set $L=b-r_a$, $x=r-r_a$ and

$$
k_n=\frac{n\pi}{L},\qquad \psi_n(r)=\sqrt{2/L}\sin(k_n x).
$$

The finite-mode expansions of the free reference field are

$$
\begin{aligned}
\widehat\chi_M&=\sum_{n=1}^M\sqrt{\frac{\hbar}{2k_n}}\psi_n(a_n+a_n^\dagger),\\
\widehat\Pi_M&=-i\sum_{n=1}^M\sqrt{\frac{\hbar k_n}{2}}\psi_n(a_n-a_n^\dagger),\\
[a_n,a_m^\dagger]&=\delta_{nm}.
\end{aligned}
\tag{7.1–7.3}
$$

Define $y_n=\psi_n'-\psi_n/r$. The following quantum statements initially concern this reference representation, smooth smearing and the finite-particle core (or the rapidly decaying core specified below).

### 7.2 Quadratic operators and non-Gaussian geometric fluctuations

A real, normal-ordered quadratic operator is written as

$$
Q(A,D)=a^\dagger A a+\tfrac12\left(a^\dagger D a^\dagger+a\bar D a\right),
\quad A=A^*,\ D=D^T .
\tag{7.4}
$$

Here $$D$$ is the creation matrix, distinct from the pairing block $$B$$ of later Bogoliubov evolution. We have $$Q\vert 0\rangle=\frac{1}{2}a^\dagger D a^\dagger\vert 0\rangle$$ and zero mean. Using the two-particle inner product $$\langle 0\vert a_i a_j a_k^\dagger a_l^\dagger\vert 0\rangle=\delta_{ik}\delta_{jl}+\delta_{il}\delta_{jk}$$,
$$
\boxed{\kappa_2(Q)=\langle Q^2\rangle_0=\tfrac12\operatorname{Tr}(D^*D).}
\tag{7.5}
$$

In the third moment, only the number-preserving part contributes between the two-particle states on both sides. On that sector, $a^\dagger A a$ acts as $A\otimes I+I\otimes A$, yielding

$$
\boxed{\kappa_3(Q)=\langle Q^3\rangle_0=\operatorname{Tr}(D^*AD).}
\tag{7.6}
$$

In infinite dimension, the corresponding traces and operator products must first be well-defined. A Gaussian matter state therefore generally induces non-Gaussian distributions of quadratic geometric observables; a stochastic-gravity two-point noise kernel cannot fully describe their higher quantum statistics.

*Record references: R2 pp. 685–710, 2078–2079.*

### 7.3 Obstruction to a common equal-time flux domain

For a real smooth interior test function $v$, consider the symmetric normal-ordered flux

$$
\widehat J_M[v]=\tfrac12\int_I v(r):\!(\widehat\Pi_M\widehat Y_M+\widehat Y_M\widehat\Pi_M)\!:\mathrm{d} r.
$$

The two-particle creation matrix in the convention of (7.4) is

$$
D^J_{nm}=\frac{i\hbar}{2}\int v
\left(\sqrt{\frac{k_n}{k_m}}\psi_n y_m+
\sqrt{\frac{k_m}{k_n}}\psi_m y_n\right)\mathrm{d} r .
\tag{7.7}
$$

In the derivative terms, the frequency-normalized combination of $\psi_n\psi_m'+\psi_m\psi_n'$ is proportional to $\sqrt{k_n k_m}\sin((k_n+k_m)x)$. The Fourier coefficients of a smooth interior test function decay rapidly. The $-\psi/r$ term, however, contributes

$$
-\frac{i\hbar}{2}\left(\sqrt{k_n/k_m}+\sqrt{k_m/k_n}\right)
\int\frac vr\psi_n\psi_m\mathrm{d} r .
$$

For fixed $$\lvert n-m\rvert$$ as $$n,m\to\infty$$, the weight tends to $$2$$: the difference-frequency Fourier coefficient of this multiplication matrix does not decay with the total frequency. Write $$g=v/r$$. Since $$\psi_n\psi_m=L^{-1}[\cos((k_n-k_m)x)-\cos((k_n+k_m)x)]$$, Parseval's identity and smoothness give

$$
\frac1M\sum_{n,m\le M}\left|\int g\psi_n\psi_m\mathrm{d} r\right|^2\longrightarrow\frac1L\int g^2\mathrm{d} r .
\tag{7.8}
$$

The far-off-diagonal tail is controlled by Fourier decay, and the fixed-difference-frequency limits give the same leading coefficient near the diagonal. Consequently,

$$
\boxed{\left\lVert \widehat J_M[v]|0\rangle\right\rVert^2
=\frac{\hbar^2 M}{2L}\int\frac{v^2}{r^2}\mathrm{d} r+o(M).}
\tag{7.9}
$$

The coefficient is strictly positive for nonzero $v$. The corresponding individually spatially smeared mass operator can nevertheless have finite variance. Together with the classical mass bracket, this shows that quantum renormalization must address not only individual observables but also their products, common invariant domains and contact terms.

**Scope.** Equation (7.9) is an obstruction in the specified free Fock representation and vacuum-norm sense. It does not rule out other representations or other self-adjoint realizations, and it is not a proof of an unavoidable central anomaly in the complete quantum gravitational constraint algebra.

*Record references: R2 pp. 1801–1828, 2077–2078.*

### 7.4 Feasibility of spacetime smearing

For smooth compactly supported $F(t,r)$, define the leading quadratic geometric observable

$$
Q[F]=\int\mathrm{d} t\mathrm{d} r\,F(t,r):\!a(t,r)\!:\ .
\tag{7.10}
$$

Free spacetime evolution supplies a phase $e^{i(k_n+k_m)t}$ to the two-particle kernel. Integration by parts in time gives arbitrarily strong total-frequency decay (the spatial coefficients grow at most polynomially). Hence the pairing kernel belongs to $\mathfrak S_2$, and stronger smoothness gives any fixed polynomial frequency-weight estimate. Gaussian time smearing $e^{-t^2/\tau^2}$ produces Fourier suppression $e^{-\tau^2(k_n+k_m)^2/4}$.

Under suitable hypotheses, normal-ordered quadratics preserve a rapidly decaying finite-particle core and can admit self-adjoint realizations via energy or commutator estimates. The difference-frequency number-preserving part requires separate graph-norm control; $D\in\mathfrak S_2$ alone does not imply essential self-adjointness of an arbitrary quadratic operator.

*Record references: R2 pp. 1829–1882, 2078.*

<a id="section-8"></a>

## 8. Composite-operator mixing and positivity obstructions

### 8.1 Local logarithmic mixing in the first-order mass expansion

Define $X(R)=\int_{r_a}^R a(u)\mathrm{d} u$. Expanding the exact constraint to first order in $G$ gives

$$
\begin{aligned}
C(R)&=m_a+X(R)+G C^{(1)}(R)+O(G^2),\\
C^{(1)}(R)&=-2\int_{r_a}^R\frac{a(u)[m_a+X(u)]}{u}\mathrm{d} u .
\end{aligned}
\tag{8.1–8.2}
$$

Inserting $2aX=(X^2)'$ and integrating by parts,

$$
C^{(1)}(R)=-2m_a\int_{r_a}^R\frac{a(u)}u\mathrm{d} u
-\frac{X(R)^2}R-\int_{r_a}^R\frac{X(u)^2}{u^2}\mathrm{d} u.
\tag{8.3}
$$

Normal ordering $X$ alone therefore does not guarantee finiteness of $X^2$.

On a smooth background $(Y,\Pi)$, the linear fluctuation is $X_1(R)=\int_{r_a}^R(Y\,\delta Y+\Pi\,\delta\Pi)\mathrm{d} r$. Fix $R$ strictly inside the cavity, with Dirichlet conditions and $\Pi(r_a)=0$. Integration by parts for high-frequency free modes gives the leading vacuum quadratic contraction per mode:

$$
\frac{\hbar}{Lk_n}\left[Y(R)^2\sin^2(k_n(R-r_a))
+\Pi(R)^2\cos^2(k_n(R-r_a))\right].
\tag{8.4}
$$

For a smooth background, the remainder is summable in $n$; the oscillatory harmonic series converges at interior points. Hence

$$
[X_M(R)^2]_{\rm mix,div}=\frac{\hbar}{\pi}a(R)\log M .
\tag{8.5}
$$

This represents only the leading field-dependent quadratic mixing (understood as a background-field contraction). Identity-operator vacuum divergences and endpoint terms require independent accounting. Inserting it into (8.3) gives

$$
\boxed{ C^{(1)}_{\rm mix,div}(R)=-\frac{\hbar}{\pi}\log M\left[\frac{a(R)}R+\int_{r_a}^R\frac{a(u)}{u^2}\mathrm{d} u\right]. }
\tag{8.6}
$$

The actual first-order physical mass correction is multiplied by $G$, and the counterterm subtracts the divergence. The original investigations also recovered this structure through linear fluctuations and second responses of the geometric constraint. Both derivations share the reduced reference representation; independent confirmation in a complete unreduced BV–BRST theory remains open.

*Record references: R2 pp. 1774–1800, 2044–2071, 2079–2080.*

### 8.2 Positivity obstruction from high-frequency four-particle transitions

**Theorem 8.1 (Weak-coupling positivity restriction in a common representation).** Suppose a continuum Hamiltonian family $$H_G\geq 0$$ shares a representation containing the free vacuum $$\vert 0\rangle$$ and normalized orthogonal four-particle states $$\vert 4_n\rangle$$. Assume, for each fixed $$n,m$$,

$$
\begin{aligned}
\langle 4_n\vert H_G\vert 0\rangle
&=Gv_n+o(G),\\
\langle 4_n\vert H_G\vert 4_m\rangle
&\to E_n\delta_{nm}.
\end{aligned}
\tag{8.7}
$$

$$
E_n>0,\qquad
\sum_{n=1}^{\infty}
\frac{\lvert v_n\rvert^2}{E_n}
=\infty.
\tag{8.8}
$$

Then $$\liminf_{G\to 0^+}
\langle 0\vert H_G\vert 0\rangle/G^2
=+\infty$$.

**Proof.** Fix any finite $$N$$ and use the trial state

$$
\vert\Psi_{G,N}\rangle
=
\vert 0\rangle
-G\sum_{n=1}^{N}
\frac{v_n}{E_n}\vert 4_n\rangle.
$$

Positivity implies

$$
\begin{aligned}
0
&\leq
\langle\Psi_{G,N}\vert H_G\vert\Psi_{G,N}\rangle\\
&=
\langle 0\vert H_G\vert 0\rangle
-G^2\sum_{n=1}^{N}
\frac{\lvert v_n\rvert^2}{E_n}
+o(G^2).
\end{aligned}
$$

Taking $$G\to 0^+$$ first at fixed $$N$$, followed by $$N\to\infty$$, proves the result. This avoids interchanging the ultraviolet and weak-coupling limits without justification. $$\square$$

In the massless spherical Dirichlet reference model, take

$$
\vert 4_n\rangle
=
\frac{(a_n^\dagger)^4}{\sqrt{4!}}
\vert 0\rangle,
\qquad
E_n=4\hbar k_n.
$$

From (8.3) and the weak-gravity expansion of the boundary Hamiltonian, the relevant quartic vacuum-to-four-particle vertex includes

$$
V_4=
-\int_{r_a}^{b}
\frac{:X(r)^2:}{r^2}\,\mathrm{d}r
-\frac{1}{2b}:H_0^2:.
$$

Here only the relevant quartic terms are displayed, and $$H_0$$ is the free matter energy. The normal-ordered part of $$H_0^2$$ does not create four particles. Let $$B_{nn}(r)$$ denote the pairing matrix element in $$X(r)$$, with coefficient $$B_{nn}/2$$ for $$(a_n^\dagger)^2$$. The original calculation gives

$$
B_{nn}(r)
=
\frac{\hbar}{2L}\sin(2k_n x)
-
\frac{\hbar}{Lrk_n}\sin^2(k_n x).
\tag{8.9}
$$

Using

$$
\langle 4_n\vert(a_n^\dagger)^4\vert 0\rangle
=
\sqrt{24},
$$

we obtain

$$
\begin{aligned}
v_n
&=
-\frac{\sqrt{6}}{2}
\int_{r_a}^{b}
\frac{B_{nn}(r)^2}{r^2}\,\mathrm{d}r\\
&\longrightarrow
-\frac{\sqrt{6}\hbar^2}{16L^2}
\left(
\frac{1}{r_a}-\frac{1}{b}
\right)
\neq 0.
\end{aligned}
$$

Thus $$\sum_n \lvert v_n\rvert^2/E_n$$ diverges at least logarithmically. The theorem applies to this transition-matching requirement: positivity, the free correspondence and a finite second-order vacuum-energy Taylor coefficient cannot all hold. It does not exclude a theory bounded below after an energy-reference redefinition, nonanalytic coupling dependence, a reconstructed interacting vacuum or a different representation.

*Record references: R2 pp. 1955–1957, 2081–2083.*

### 8.3 Other established limitations

- Direct exponentiation of a bare positive operator modeling classical focusing can become degenerate when the mode cutoff is removed. Subtracting a vacuum constant does not remove every sharp-endpoint spectral fluctuation.
- Trace-class gluing weights, area bounds and energy saturation do not imply a finite number of states. A nonzero finite-rank physical clock projection requires a separate construction.
- A negative quartic term in a first-order weak-gravity expansion cannot be extrapolated to arbitrarily large fields, and does not alone show that the exact nonlinear Hamiltonian is unbounded below.
- A fixed-resolution continuum model, positivity of a finite matrix, vacuum normal ordering or the existence of a free Fock comparison state does not amount to a genuine nonperturbative theory after resolution removal.

*Record references: R1 pp. 434–497, 710–780, 946–1034; R2 pp. 149–299, 765–790, 1144–1251.*

<a id="section-9"></a>

## 9. Finite-cutoff one-loop causal dynamics

### 9.1 Consistent expansion in the quantum order

In a canonical Galerkin space, let $$z$$ be the classical trajectory and expand

$$
\widehat{z}
=
z+\sqrt{\hbar}\,\widehat{\xi}
+\hbar u+\cdots,
$$

with $$\langle\widehat{\xi}\rangle=0$$ and

$$
[\widehat{\xi}_i,\widehat{\xi}_j]
=i\mathbb{J}_{ij},
$$

where the canonical symplectic matrix is

$$
\mathbb{J}
=
\begin{pmatrix}
0 & I \\
-I & 0
\end{pmatrix}.
$$

Define the real symmetric covariance

$$
\Gamma_{ij}
=
\frac{1}{2}
\left\langle
\left\{
\widehat{\xi}_i,\widehat{\xi}_j
\right\}
\right\rangle.
$$

The quantum-order coefficients (without multiplying by $\hbar$ again) obey

$$
\begin{aligned}
\dot z&=\mathbb J\nabla H,\\
K&=D^2H[z],\\
\dot S&=\mathbb J KS,\\
\dot\Gamma&=\mathbb J K\Gamma+\Gamma(\mathbb J K)^T,\\
\dot u&=\mathbb J Ku+\mathbb J P_R,\\
P_R[\zeta]&=\tfrac12\operatorname{Tr}(DK[\zeta]\Gamma)-D\mathcal D[\zeta].
\end{aligned}
\tag{9.1–9.6}
$$

Here $\mathcal D$ is the common subtraction functional. The covariance equation is the quantum propagation associated with the linearized Hamilton equations. The mean-field equation comes from expanding $\langle\nabla H(\widehat z)\rangle$, including third derivatives and renormalization counterterms. This is a strict one-loop expansion; repeatedly inserting the corrected background and calling the result the same loop order would not be justified.

### 9.2 Symplecticity, quantum positivity and response

Since $K=K^T$,

$$
\partial_t(S^T\mathbb J S)=S^T[(\mathbb J K)^T\mathbb J+\mathbb J(\mathbb J K)]S=0 .
$$

With $S(0)=I$, we have $S^T\mathbb J S=\mathbb J$ and $\Gamma(t)=S(t)\Gamma(0)S^T(t)$. Therefore

$$
\Gamma(t)+\tfrac i2\mathbb J
=S(t)\left(\Gamma(0)+\tfrac i2\mathbb J\right)S^T(t)\succeq0 .
\tag{9.7}
$$

The symplectic spectrum of a pure Gaussian state is likewise preserved. Time ordering and retarded response are defined by the same symplectic evolution, not by introducing an independent static vacuum-noise model.

For a time-dependent geometric source, finite-cutoff causal response can be written (with the $1/(i\hbar)$ bracket convention) as

$$
\chi_{AB}(t,s)=\frac{\Theta(t-s)}{i\hbar}\langle[\widehat A(t),\widehat B(s)]\rangle .
\tag{9.8}
$$

Taking a time derivative produces an equal-time contact term:

$$
\partial_t\chi_{AB}-\chi_{\dot A B}
=\frac{\delta(t-s)}{i\hbar}\langle[\widehat A(t),\widehat B(t)]\rangle .
\tag{9.9}
$$

Thus mass-flux Ward relations require common renormalization of the equal-time algebra and contact terms as well as agreement of the dynamical kernels.

*Record references: R2 pp. 2098–2124, 2257.*

### 9.3 Derivation of one-loop total-energy conservation

For a source-free autonomous Hamiltonian and a common subtraction $\mathcal D(z)$ without explicit time dependence, set

$$
E_{1,R}=\tfrac12\operatorname{Tr}(K\Gamma)-\mathcal D(z).
$$

Then

$$
\begin{aligned}
\dot E_{1,R}
&=\tfrac12\operatorname{Tr}(\dot K\Gamma)+\tfrac12\operatorname{Tr}(K\dot\Gamma)-D\mathcal D[\dot z]\\
&=P_R[\dot z].
\end{aligned}
\tag{9.10}
$$

Indeed, with $L=\mathbb J K$, $KL+L^TK=0$, so cyclicity of the trace gives $\operatorname{Tr}(K\dot\Gamma)=0$. On the other hand,

$$
\begin{aligned}
\frac{\mathrm{d}}{\mathrm{d} t}(\nabla H\cdot u)
&=(K\dot z)\cdot u+\nabla H\cdot \mathbb J(Ku+P_R)\\
&=-P_R[\dot z],
\end{aligned}
\tag{9.11}
$$

Hence

$$
\boxed{\frac{\mathrm{d}}{\mathrm{d} t}(E_{1,R}+\nabla H\cdot u)=0 .}
\tag{9.12}
$$

This identity holds exactly at finite mode cutoff, independently of the numerical integrator. For time-dependent sources, moving boundaries or time-dependent references one must retain the explicit work and subtraction-derivative terms. In infinite dimension, existence of the relevant traces, variations and time derivatives, and interchange with cutoff removal, must first be justified.

*Record references: R2 pp. 2098–2124, 2236–2259, 2360–2385.*

### 9.4 Geometric mass readout requires both mean field and correlations

For a mass or other smooth relational observable $F[z,J]$, the one-loop coefficient is

$$
F_{1,R}=DF[z]u+\tfrac12\operatorname{Tr}(D^2F[z]\Gamma)-\mathcal D_F[z].
\tag{9.13}
$$

The mean-field term cannot be omitted in favor of the covariance contraction alone; the two can significantly cancel. If $F=\delta H_J/\delta J$, the same subtraction must give $\mathcal D_F=\delta_J\mathcal D$, rather than selecting unrelated subtractions for each observable. A nonlinear physical-metric field redefinition must also transform all composite readouts consistently.

*Record references: R2 pp. 2257–2292, 2382–2385.*

<a id="section-10"></a>

## 10. One-loop divergences and reference-vacuum restoration

### 10.1 High-frequency principal terms of the local potential and nonlocal kernel

By (5.2), integration by parts in the local configuration form gives

$$
\int_I h_J(\eta'-\eta/r)^2\mathrm{d} r
=\int_I\left[h_J(\eta')^2+\frac{h_J'}r\eta^2\right]\mathrm{d} r.
\tag{10.1}
$$

Thus the local effective potential contains $h_J'/r$, which is distinct from the propagation principal part.

The sourced gravitational kernel (5.4) is continuous at $r=u$, but its first $r$ derivative has a jump. Using $w_J'=2Ga w_J/r-J$ and $f'=(1-f)/r-2Gfa/r$, differentiate on both sides:

$$
\begin{aligned}
\partial_r\mathcal K_J(u^+,u)\big|_{\rm nonlocal}
&=2G f(u)\left[\frac{w_J(u)}{u^2}+\frac{J(u)}u\right],\\
\partial_r\mathcal K_J(u^-,u)\big|_{\rm nonlocal}
&=-\frac{2G w_J(u)}u\frac{1-f(u)}u .
\end{aligned}
\tag{10.2–10.3}
$$

The smooth boundary rank-one term cancels from the jump. Therefore

$$
\boxed{
D_J(r)=[\partial_r\mathcal K_J]_{u^-}^{u^+}\big|_{u=r}
=2G\left[\frac{h_J(r)}{r^2 f(r)}+\frac{J(r)f(r)}r\right].}
\tag{10.4}
$$

In the frozen-coefficient high-frequency interior symbol, the second derivative gives $D_J(r)\delta(r-u)$, so the kernel has principal symbol $-D_J/\xi^2$. Multiplication by the linear disturbance $a_\eta=Y(\eta'-\eta/r)+\Pi p$ gives a lower-order insertion $q_g=-D_JY^2$ in the configuration block and $p_g/\xi^2$ in the momentum block, where $p_g=-D_J\Pi^2$. Mixed blocks also occur; here only the diagonal contractions determining the leading logarithmic reference trace are displayed.

### 10.2 Common source-dependent spectral logarithmic divergence

The free high-frequency configuration and momentum covariances are proportional to $$\frac{1}{2\lvert\xi\rvert}$$ and $$\frac{\lvert\xi\rvert}{2}$$ respectively. Equivalently, in frozen local propagation,

$$
\int_{-\infty}^{\infty}\frac{\mathrm{d}\omega}{2\pi}\frac{h_J}{\omega^2+h_J^2\xi^2}=\frac1{2|\xi|}\quad(h_J>0).
$$

Because $q_g+p_g=-2D_Ja$, the leading logarithmic functional for the dimensionless one-loop coefficient is

$$
\boxed{
\mathcal D_{\log,M}[z,J]=\log M\int_{r_a}^b c_J(r)\mathrm{d} r,\quad
c_J=\frac1{4\pi}\left(\frac{h_J'}r-2D_Ja\right).}
\tag{10.5}
$$

The physical energy divergence is $\hbar\mathcal D_{\log,M}$. Without a source, the coefficient inside the parentheses reduces to $h'/r-4Gha/(r^2 f)$. The explicit source contribution $-GJfa/(\pi r)$ gives independent composite-mass mixing; simply replacing the source-free lapse by $h_J$ would miss it.

Varying in the source direction gives $\delta_{J(R)}h_J=p_R$ and

$$
\frac{\delta\mathcal D_{\log,M}}{\delta J(R)}
=\frac{\log M}{4\pi}\int\frac{p_R'}r\mathrm{d} r
-\frac{G\log M}{\pi}\left[\frac{f(R)a(R)}R+
\int_{r_a}^R\frac{a(u)e^{-B(u,R)}}{u^2}\mathrm{d} u\right].
\tag{10.6}
$$

In a first-order weak-gravity expansion, the bracketed term reproduces the mass mixing in (8.6). The first term contains free geometric and boundary contributions. The sourced calculation connects energy divergences to composite-source differentiation, but it remains a leading interior-symbol result with partial boundary matching for the specified mode cutoff, not a complete nonlocal closed-time-path (CTP) heat-kernel theorem.

*Record references: R2 pp. 2210–2212, 2222–2233; C120–C121.*

### 10.3 Covariant Ward identity and finite counterterms

For a genuinely covariant renormalized effective functional $\Gamma[g,r,\phi]$, define its variation by

$$
\delta\Gamma=\int\sqrt{-g}\,\left(\frac12 T^{ab}\delta g_{ab}+\mathcal E_r\delta r+\mathcal E_\phi\delta\phi\right)\mathrm{d}^2x+\delta\Gamma_{\partial}.
$$

Consider a compactly supported interior diffeomorphism $\delta g_{ab}=\nabla_a\xi_b+\nabla_b\xi_a$, $\delta r=\xi^a\nabla_a r$, $\delta\phi=\xi^a\nabla_a\phi$. Integrating by parts gives

$$
\boxed{\nabla_a T^{ab}=\mathcal E_r\nabla^b r+\mathcal E_\phi\nabla^b\phi.}
\tag{10.7}
$$

If the dilaton source is defined with the opposite variational sign, the corresponding term changes sign. Boundary variations must separately retain energy and wall flux. Covariant Noether identities do not uniquely fix finite couplings: additional local covariant functionals satisfy the corresponding identities as well. Physical mass and stress require matching the action, observables, boundary polarization and independent physical renormalization conditions.

### 10.4 Full vacuum subtraction is not physical renormalization

In the reference canonical variables, take $\Gamma_{\rm free}=I/2$, with finite-mode reference trace $\mathcal R_M=\frac14\operatorname{Tr} K_M$. If finiteness is obtained solely through

$$
\tfrac12\operatorname{Tr} K_M(\Gamma_M-\Gamma_{\rm free})
$$

then both the divergent and the finite parts of $\mathcal R_M$ are deleted. The required finite restoration functional is

$$
\boxed{
B_R[z,J]=\lim_{M\to\infty}\left[\tfrac14\operatorname{Tr} K_M[z,J]-\mathcal D_M[z,J]\right].}
\tag{10.8}
$$

Here $\mathcal D_M$ is the common physical subtraction prescription, including power and logarithmic divergences, finite matching and necessary boundary contributions. At finite cutoff the exact accounting is

$$
\begin{aligned}
E_{1,R,M}
&=\tfrac12\operatorname{Tr} K_M(\Gamma_M-\tfrac12 I)+B_{R,M},\\
P_{R,M}[\zeta]
&=\tfrac12\operatorname{Tr} DK_M[\zeta](\Gamma_M-\tfrac12 I)+D_z B_{R,M}[\zeta].
\end{aligned}
\tag{10.9–10.10}
$$

Source derivatives of the same $B_R$ must give the corresponding mass restoration. If the reference is instead background dependent, $\Gamma_R(z)$, its variation cannot be dropped:

$$
\begin{aligned}
\delta\tfrac12\operatorname{Tr} K\Gamma_R &=\tfrac12\operatorname{Tr}(\delta K\Gamma_R)+\tfrac12\operatorname{Tr}(K\delta\Gamma_R),\\
\delta\tfrac12\operatorname{Tr} K(\Gamma-\Gamma_R)\big|_{\Gamma\ {\rm fixed}}
&=\tfrac12\operatorname{Tr}(\delta K(\Gamma-\Gamma_R))-\tfrac12\operatorname{Tr}(K\delta\Gamma_R).
\end{aligned}
\tag{10.11–10.12}
$$

The contact terms cancel exactly at finite $M$. In the continuum, however, divergent pieces cannot be assigned separate limits without matching. Restoration of a fixed reference vacuum is distinct from the ground-state determinant of an arbitrary dynamical reference state.

*Record references: R2 pp. 2288–2292, 2340–2341, 2382–2385; C120–C131.*

### 10.5 Physical obstruction at the wall and in reference stress

In a flat spherical Dirichlet comparison model, the reference-vacuum Casimir spectral energy and local stress can be matched distributionally. Near an ideal reflecting wall, as the distance $d$ vanishes, the original model exhibits $1/d$-type energy density and a $1/d^2$-type dilaton source, potentially inducing logarithmic or inverse-power singularities in the first-order interior mass and curvature.

The smooth-reflection comparison in Stage 118 gave, for example,

$$
\int_0^\infty \kappa |\mathcal R(\kappa)|\mathrm{d}\kappa<\infty
$$

as a sufficient control condition for the relevant static second-derivative vacuum polarization, where $\mathcal R$ is a reflection coefficient. Ideal-reflection and local near-wall limits do not generally commute. This comparison cannot replace a dynamical physical wall, which requires its own stress, energy, backreaction and matching conditions.

*Record references: R2 pp. 2293–2325, 2341–2359.*

<a id="section-11"></a>

## 11. Static and dynamical gravitational vacuum polarization

### 11.1 Complete canonical determinant

Freeze a stable background and define $K_\gamma=K_0+\gamma K_g$, $K_0=K_{\rm loc}$, $K_g=K_{\rm grav}$, $0\le\gamma\le1$. This is an auxiliary interpolation, not a variation of Newton's constant followed by a new classical solution. In block form,

$$
K_\gamma=\begin{pmatrix}A_\gamma&B_\gamma\\B_\gamma^T&D_\gamma\end{pmatrix}.
$$

The finite-dimensional canonical frequency operator is $L_\gamma(\omega)=K_\gamma-\omega\mathbb J$. Eliminating the momentum gives

$$
P_\gamma(\omega)=A_\gamma-(B_\gamma-\omega I)D_\gamma^{-1}(B_\gamma^T+\omega I),
\quad \det L_\gamma=\det D_\gamma\det P_\gamma .
\tag{11.1}
$$

Retaining only the configuration determinant $\det P_\gamma$ and omitting $\det D_\gamma$ would change the relative vacuum energy incorrectly. The symplectic frequencies $\nu_{\gamma,j}>0$ of a positive finite-dimensional Hessian satisfy

$$
\det L_\gamma(\omega)=\prod_j(\omega^2+\nu_{\gamma,j}^2).
$$

Using $\partial_\nu\int(\mathrm{d}\omega/2\pi)\log(\omega^2+\nu^2)=1$, the relative spectral vacuum-energy coefficient is

$$
e_{\rm vac}(\gamma)-e_{\rm vac}(0)=\frac12\int\frac{\mathrm{d}\omega}{2\pi}\log\frac{\det L_\gamma(\omega)}{\det L_0(\omega)}.
\tag{11.2}
$$

The actual energy is obtained by multiplying by $\hbar$. This canonical determinant does not include the as-yet unmatched ghost and boundary measure factors of the original unreduced theory.

### 11.2 Born subtraction and a common det₂ estimate

Let $$\Gamma_0^*$$ be the Gaussian ground-state covariance of $$K_0$$. Then

$$
\begin{aligned}
e'_{\mathrm{vac}}(0)
&=
\frac{1}{2}
\operatorname{Tr}(\Gamma_0^* K_g),\\
e_{\mathrm{pol}}(\gamma)
&=
e_{\mathrm{vac}}(\gamma)
-e_{\mathrm{vac}}(0)
-\gamma e'_{\mathrm{vac}}(0).
\end{aligned}
$$

Define

$$
X_g=K_0^{-1/2}K_gK_0^{-1/2}
$$

and

$$
R_\omega
=
\left(
I-\omega K_0^{-1/2}
\mathbb{J}K_0^{-1/2}
\right)^{-1}.
$$

The Born-subtracted energy is

$$
e_{\mathrm{pol}}(\gamma)
=
\frac{1}{2}
\int
\frac{\mathrm{d}\omega}{2\pi}
\log\det_2
\left(
I+\gamma R_\omega X_g
\right).
\tag{11.3}
$$

Here the regularized determinant is defined by

$$
\det_2(I+A)
=
\det\left[(I+A)e^{-A}\right].
$$

If $$K_g\preceq 0$$ and

$$
K_0+K_g\geq\delta K_0
$$

for $$\delta>0$$, then

$$
\lVert X_g\rVert\leq 1-\delta,
\qquad
\lVert R_\omega\rVert\leq 1,
$$

because it is a resolvent of a real antisymmetric operator.

Expanding the logarithm and using

$$
\left\lvert
\operatorname{Tr}(A^n)
\right\rvert
\leq
\left\lVert A^{n-2}\right\rVert
\left\lVert A\right\rVert_2^2
$$

gives

$$
\left\lvert
\log\det_2(I+\gamma R_\omega X_g)
\right\rvert
\leq
C_\delta\gamma^2
\left\lVert R_\omega X_g\right\rVert_2^2.
\tag{11.4}
$$

Let

$$
\mathcal{A}
=
iK_0^{1/2}\mathbb{J}K_0^{1/2}.
$$

The inverse is

$$
\mathcal{A}^{-1}
=
iK_0^{-1/2}\mathbb{J}K_0^{-1/2}
$$

with the above canonical convention. Spectral integration gives

$$
\begin{aligned}
\int
\frac{\mathrm{d}\omega}{2\pi}
\left\lVert R_\omega X_g\right\rVert_2^2
&=
\frac{1}{2}
\operatorname{Tr}
\left(
\lvert\mathcal{A}\rvert X_gX_g^*
\right).
\end{aligned}
\tag{11.5}
$$

If, in addition, the form bound

$$
\lvert\mathcal{A}\rvert
\leq C K_0
$$

holds (to be controlled by the local energy and symplectic principal part in this model), then

$$
\int
\frac{\mathrm{d}\omega}{2\pi}
\left\lVert R_\omega X_g\right\rVert_2^2
\leq
C'
\left\lVert K_gK_0^{-1/2}\right\rVert_2^2.
$$

Thus uniform stability, the form bound and the weighted Hilbert–Schmidt condition give a cutoff-independent absolute bound on (11.3). The continuum limit further requires the corresponding weighted Galerkin convergence. Uniform boundedness is not itself convergence.

*Record references: R2 pp. 2328–2334.*

### 11.3 The negative sign of static polarization

**Proposition 11.1.** For a stable affine Hamiltonian family

$$
\widehat{H}_\gamma
=
\widehat{H}_0+\gamma\widehat{V}_g
$$

on a common domain, if its ground-state energy $$e(\gamma)$$ is differentiable at zero, then

$$
e(\gamma)-e(0)-\gamma e'(0)\leq 0.
$$

**Proof.** The ground-state energy

$$
e(\gamma)
=
\inf_{\lVert\psi\rVert=1}
\langle\psi\vert
\widehat{H}_\gamma
\vert\psi\rangle
$$

is the infimum of affine functions of $$\gamma$$, hence concave. A concave function lies below its tangent.

For a finite-dimensional Hamiltonian with a nondegenerate stable ground state, ordinary perturbation theory also gives

$$
e''(\gamma)
=
-2\sum_{n\neq 0}
\frac{
\left\lvert
\langle n_\gamma\vert
\widehat{V}_g
\vert 0_\gamma\rangle
\right\rvert^2
}{
e_{n,\gamma}-e_{0,\gamma}
}
\leq 0.
$$

This proves the claim. $$\square$$

The sign is specific to static Born-subtracted energy. It does not imply that all physical vacuum energy or arbitrary dynamical polarization is negative. Nor is this a two-loop correction: $$O(G^2\hbar)$$ remains one-loop order.

### 11.4 Full static background variation

Let $$\Gamma_\gamma^*$$ denote the ground-state covariance and define

$$
T^*
=
\left.
\partial_\gamma\Gamma_\gamma^*
\right\rvert_{\gamma=0}.
$$

By ground-state stationarity, varying $$e_{\mathrm{vac}}(\gamma)$$ requires only

$$
\delta e_{\mathrm{vac}}(\gamma)
=
\frac{1}{2}
\operatorname{Tr}
\left(
\Gamma_\gamma^*\delta K_\gamma
\right).
$$

Symmetry of the second variation of ground-state energy gives

$$
\operatorname{Tr}
\left(
\delta\Gamma_0^*K_g
\right)
=
\operatorname{Tr}
\left(
T^*\delta K_0
\right).
$$

Consequently,

$$
\boxed{
\begin{aligned}
\delta e_{\mathrm{pol}}
&=
\frac{1}{2}
\operatorname{Tr}
\Big[
(\Gamma_1^*-\Gamma_0^*-T^*)\delta K_0\\
&\qquad\qquad
+(\Gamma_1^*-\Gamma_0^*)\delta K_g
\Big].
\end{aligned}
}
\tag{11.6}
$$

This is stronger than differentiating with respect to $$\gamma$$ alone, since a physical background change affects both local and nonlocal Hessians. In infinite dimension, interchange of the mixed second variations needs separate proof.

*Record references: R2 pp. 2334–2340, 2382.*

### 11.5 Dynamical Born response and avoiding double counting

Along a common classical trajectory, set

$$
L_\gamma
=
\mathbb{J}K_\gamma
$$

and evolve the covariance according to

$$
\dot{\Gamma}_\gamma
=
L_\gamma\Gamma_\gamma
+
\Gamma_\gamma L_\gamma^T.
$$

Writing

$$
T
=
\left.
\partial_\gamma\Gamma_\gamma
\right\rvert_{\gamma=0}
$$

gives

$$
\boxed{
\dot{T}
=
L_0T+TL_0^T
+
L_g\Gamma_0
+
\Gamma_0L_g^T.
}
\tag{11.7}
$$

The initial value $$T(0)$$ must be the derivative of the auxiliary initial covariance. If different $$\gamma$$ use different ground states as initial conditions, $$T(0)$$ cannot simply be set to zero.

This is a linear causal response, not the instantaneous static response $$T^*$$.

Define

$$
e_\gamma
=
\frac{1}{2}
\operatorname{Tr}
\left(
K_\gamma\Gamma_\gamma
\right)
$$

and

$$
P_\gamma
=
\frac{1}{2}
\operatorname{Tr}
\left(
\Gamma_\gamma DK_\gamma
\right).
$$

The Born-subtracted energy is

$$
e_{\mathrm{pol}}
=
e_1-e_0
-
\left.
\partial_\gamma e_\gamma
\right\rvert_{\gamma=0},
$$

with the analogous definition of $$P_{\mathrm{pol}}$$.

Then

$$
\begin{aligned}
P_{\mathrm{pol}}[\zeta]
&=
\frac{1}{2}
\operatorname{Tr}
\Big[
(\Gamma_1-\Gamma_0-T)
DK_0[\zeta]\\
&\qquad\qquad
+
(\Gamma_1-\Gamma_0)
DK_g[\zeta]
\Big].
\end{aligned}
$$

Along the common source-free classical trajectory,

$$
\dot{e}_{\mathrm{pol}}
=
P_{\mathrm{pol}}[\dot{z}].
$$

If $$u_{\mathrm{pol}}$$ is the mean-field correction driven by the same full classical linearization and force $$P_{\mathrm{pol}}$$, equation (9.12) implies

$$
\partial_t
\left(
e_{\mathrm{pol}}
+
\nabla H\cdot u_{\mathrm{pol}}
\right)
=
0.
$$

A nonequilibrium covariance $$\Gamma_\gamma(t)$$ is not generally a ground state, so static concavity does not apply.

Where complete reference subtraction already contains the response $$\Gamma_1-\Gamma_0$$, polarization must not be added again as an independent force. The missing element is common covariant restoration of the finite reference terms.

*Record references: R2 pp. 2360–2385.*

<a id="section-12"></a>

## 12. Optical coordinates and second-order dynamical normal form

### 12.1 Frozen optical basis and the high-frequency principal part

Choose a compatible initial background $h_*(r)>0$ and freeze the optical coordinate

$$
x_*(r)=\int_{r_a}^r\frac{\mathrm{d} u}{h_*(u)},\qquad X_*=x_*(b).
\tag{12.1}
$$

Let $\psi_n(x)=\sqrt{2/X_*}\sin(k_nx)$ and $k_n=n\pi/X_*$. Use energy-normalized canonical variables

$$
\begin{aligned}
\eta(r)&=\sum_n k_n^{-1/2}Q_n\psi_n(x_*),\\
p(r)&=h_*^{-1}(r)\sum_n k_n^{1/2} P_n\psi_n(x_*).
\end{aligned}
\tag{12.2–12.3}
$$

Since $\mathrm{d} r=h_*\mathrm{d} x_*$, $\int p\,\delta\eta\mathrm{d} r=\sum P_n\delta Q_n$; this is a canonical transformation. The natural energy norm is equivalent to

$$
\left\lVert z\right\rVert_{\mathcal X}^2\simeq \sum_n k_n(|Q_n|^2+|P_n|^2)=\left\lVert \mathcal W^{1/2} z\right\rVert^2,\quad \mathcal W=\operatorname{diag}(W,W),\ W=\operatorname{diag}(k_n).
$$

The two canonical directions share the principal scaling $v(r)=h(r)/h_*(r)$. Freezing the coordinate avoids inadvertently omitting connections from a time-dependent basis. A moving optical coordinate requires the connection term of the time-dependent canonical transformation; controlling this was an important objective of Stage 127.

### 12.2 Bogoliubov evolution and three distinct ultraviolet conditions

Let $a=(Q+iP)/\sqrt2$ denote a complex canonical vector (or normalized quantum amplitude, distinct from the energy density $a(r)$). The linear fluctuation equations become

$$
\partial_t\binom{a}{\bar a}
=\mathcal M\binom{a}{\bar a},\quad
\mathcal M=\begin{pmatrix}-iH_+& B\\\bar B&i\bar H_+\end{pmatrix},
\quad H_+=H_+^*,\ B=B^T .
\tag{12.4}
$$

For stable backgrounds $H_+\asymp W$, assume $D(H_+)=D(W)$ and suitable time-dependent graph-norm bounds. Write the propagation in Bogoliubov blocks $\alpha(t),\beta(t)$. Three different conditions must be distinguished:

$$
\begin{aligned}
\beta\in\mathfrak S_2&\quad(\text{Fock unitary implementability}),\\
W^{1/2}\beta\in\mathfrak S_2&\quad(\text{finite excitation energy}),\\
\mathcal W^{1/2}(\Gamma-\Gamma_R)\mathcal W^{1/2}\in\mathfrak S_1&\quad(\text{energy-form trace and force control}).
\end{aligned}
\tag{12.5–12.7}
$$

The first two do not generally imply the third, nor do they imply finiteness of all local stresses. Anomalous covariance blocks appear at first order in the pairing amplitude before particle-number blocks; square summability of particle-number amplitudes does not guarantee absolute summability of anomalous correlations. This motivates background-adapted adiabatic references, moving-basis connections and full Sylvester normal forms.

*Record references: R2 pp. 2125–2182; C122–C129.*

### 12.3 Solving the Sylvester equation and applying energy weights

Suppose $H_+\ge cI>0$ is self-adjoint and $B\in\mathfrak S_2$. Define

$$
\boxed{i(H_+X+X\bar H_+)=B.}
\tag{12.8}
$$

In a discrete positive-spectrum eigenbasis $H_+e_i=\lambda_i e_i$,

$$
X_{ij}=\frac{-i B_{ij}}{\lambda_i+\lambda_j}.
\tag{12.9}
$$

Equivalently $X=-i\int_0^\infty e^{-tH_+}B e^{-t\bar H_+}\mathrm{d} t$. Symmetry of the complex pairing matrix is preserved. Entrywise estimates give

$$
\left\lVert H_+X\right\rVert_2\le\left\lVert B\right\rVert_2,\qquad
\left\lVert X\bar H_+\right\rVert_2\le\left\lVert B\right\rVert_2.
\tag{12.10}
$$

If $H_+\asymp W$ and $k_n\sim n$, then $H_+^{-1}\in\mathfrak S_2$. Hence $X=H_+^{-1}(H_+X)\in\mathfrak S_1$. This factorization depends on the one-dimensional radial spectral growth and need not hold for a full four-dimensional mode sum.

For time differentiation, suppose $\dot B\in\mathfrak S_2$, $\dot H_+H_+^{-1}$ is bounded, and the conjugate right-side condition holds. Then

$$
i(H_+\dot X+\dot X\bar H_+)=\dot B-i(\dot H_+X+X\dot{\bar H}_+) .
\tag{12.11}
$$

The right-hand side is Hilbert–Schmidt, implying $H_+\dot X\in\mathfrak S_2$. The same argument applied to second derivatives requires uniform estimates for $\ddot B$, $\ddot H_+H_+^{-1}$ and all mixed terms. Genuine time regularity and a common graph domain are required; solving finite matrices at each time does not prove the infinite-dimensional claim.

### 12.4 Second-order normal form (NF2)

Define the complex symplectic transformation

$$
Z_X=\begin{pmatrix}0&X\\\bar X&0\end{pmatrix},\qquad S_X=e^{Z_X}.
$$

For $b=S_X^{-1}(a,\bar a)^T$, its generator is

$$
\mathcal M_1=S_X^{-1}\mathcal M S_X-S_X^{-1}\dot S_X.
$$

With $\mathcal M_0=\operatorname{diag}(-iH_+,i\bar H_+)$, the first-order pairing is $B-i(H_+X+X\bar H_+)$ and is cancelled by (12.8). The principal time-dependent residual is $-\dot X$. Solve

$$
\boxed{i(H_+Y+Y\bar H_+)=-\dot X}
\tag{12.12}
$$

and apply the second symplectic transformation $S_Y=e^{Z_Y}$, giving $S=S_XS_Y$. All commutator-series and connection terms of the exact transformations must be retained; linear truncations of $S_X$ and $S_Y$ are not exact symplectic transformations.

Under the previous hypotheses $\dot X\in\mathfrak S_1$. Moreover $Y_{ij}=i\dot X_{ij}/(\lambda_i+\lambda_j)$, and the double half-energy-weighted kernel is

$$
(H_+^{1/2}Y\bar H_+^{1/2})_{ij}
=i\frac{\sqrt{\lambda_i\lambda_j}}{\lambda_i+\lambda_j}\dot X_{ij}.
$$

The Schur multiplier $m_{ij}=\sqrt{\lambda_i\lambda_j}/(\lambda_i+\lambda_j)$ is a semigroup Gram kernel $\int_0^\infty\sqrt{\lambda_i}e^{-t\lambda_i}\sqrt{\lambda_j}e^{-t\lambda_j}\mathrm{d} t$, with diagonal $1/2$. The resulting completely positive map has trace-class norm at most $1/2$, as follows by duality from its action on the identity operator. Therefore

$$
\left\lVert H_+^{1/2}Y\bar H_+^{1/2}\right\rVert_1\le\tfrac12\left\lVert \dot X\right\rVert_1 .
\tag{12.13}
$$

To control $\dot Y$ one must similarly deal with $\dot H_+$ and $\ddot X$; the corresponding graph-norm and weighted product estimates are part of the hypotheses in Stage 130.

**Scope.** Energy-weighted trace-class control of the complete second-order pairing residual also requires bounds for all nonlinear symplectic-transformation remainders, including change-of-basis connections, diagonal generator terms and infinite-dimensional domains. The Stage 130 conclusions are conditional on these bounds and smooth compatible boundaries. The Sylvester estimates just proved are not themselves an unconditional full normal-form theorem.

*Record references: C127–C130; `stage129_normalform_results.txt`; `stage130_nf2_results.txt`.*

### 12.5 Conditional propagation of relative NF2 covariance

Suppose the diagonal part of the generator in NF2 variables has bounded propagation on the energy space and its dual, and the complete residual pairing $B_2$ satisfies $\int_0^T\left\lVert W^{1/2}B_2(t)W^{1/2}\right\rVert_1\mathrm{d} t<\infty$. Starting in the NF2 vacuum, set $\Delta\Gamma=\Gamma_{\rm NF2\ variables}-I/2$. Its evolution is

$$
\dot{\Delta\Gamma}=L_2\Delta\Gamma+\Delta\Gamma L_2^T+F_2,
$$

In the corresponding real variables, $F_2=(L_2+L_2^T)/2$ is supplied by the pairing part (the diagonal antisymmetric part cancels). If the full propagator $S_2(t,s)$ satisfies the energy bounds as well, the Duhamel formula

$$
\Delta\Gamma(t)=\int_0^t S_2(t,s)F_2(s)S_2(t,s)^T\mathrm{d} s
$$

is integrable in the weighted trace-class norm. Returning to the original canonical variables, assuming uniform energy-operator bounds for the NF2 transformation and its inverse, one obtains

$$
\boxed{\mathcal W^{1/2}(\Gamma(t)-\Gamma_{\rm NF2}(t))\mathcal W^{1/2}\in\mathfrak S_1.}
\tag{12.14}
$$

This is continuum control of a relative state difference. It is not a proof of the Hadamard property of the full reference vacuum, nor does it automatically control pointwise local composite observables.

*Record reference: C130.*

<a id="section-13"></a>

## 13. Stage 131: matching and background-variation obstructions

### 13.1 Finite matching of optical cutoff and radial point splitting

Keep $h_*$ frozen: the basis and cutoff do not change when $z$ and the source vary. In the optical-basis reference trace of Stage 131, the local propagation principal part contributes

$$
\begin{aligned}
\frac14\sum_{n\le M}(K_{QQ,nn}+K_{PP,nn})
\big|_{\rm principal}
&=\frac1{2X_*}\sum_{n\le M} k_n\int_0^{X_*} v_J\mathrm{d} x_*\\
&=\frac{\pi M(M+1)}{4X_*^2}\int_{r_a}^b\frac{h_J}{h_*^2}\mathrm{d} r ,
\end{aligned}
\tag{13.1}
$$

Here $v_J=h_J/h_*$; the remaining logarithmic coefficient is given by (10.5). With the harmonic sum $H_M=\sum_{n=1}^M n^{-1}$ and a renormalization scale $\mu$, the candidate optical subtraction in the records is

$$
\begin{aligned}
\mathcal D_{\rm opt,M}
&=\left[\frac{\pi M(M+1)}{4X_*^2}+\frac{\pi}{24 X_*^2}\right]
\int \frac{h_J}{h_*^2}\mathrm{d} r\\
&\quad+\int c_J(r)\left[H_M+\log\left(\frac\pi{\mu X_*}\right)\right]\mathrm{d} r .
\end{aligned}
\tag{13.2}
$$

The finite term containing $\pi/(24X_*^2)$ uses the flat Casimir reference prescribed in the records. It is not uniquely implied by cancellation of the quadratic divergence. The local finite difference between optical and radial point splitting also involves a logarithmic scale and a Schwarzian term:

$$
\mathcal D_{\rm match,M}=\mathcal D_{\rm opt,M}
-\int c_J\log h_*\mathrm{d} r+\frac1{12\pi}\int h_J\{x_*,r\}\mathrm{d} r ,
\tag{13.3}
$$

where

$$
\{x_*,r\}=\frac{x_*'''}{x_*'}-\frac32\left(\frac{x_*''}{x_*'}\right)^2
=-\beta_*'-\tfrac12\beta_*^2,\qquad \beta_*=h_*'/h_* .
$$

The last equality follows directly from $x_*'=1/h_*$. The finite matching formula is retained as the Stage 131 prescription, not interpreted as a unique covariant counterterm independent of the reference geometry, vacuum, wall and unit conventions. Reference covariances in different bases also differ. Their finite energy difference is not a new physical energy; states, counterterms and source variations must be transformed consistently.

*Record reference: C131 (optical matching dialogue); some original computation attachments for this stage could not be reopened.*

### 13.2 Why a general background variation induces a boundary logarithm

At a matched background $h=h_*$, set $q=\delta_\zeta(h/h_*)$. By (3.10),

$$
\partial_{x_*}q= h_*\delta_\zeta(h'/h)
= -\frac{h_*\delta_\zeta f}{rf^2}
=\frac{2Gh_*}{r^2 f^2}\delta_\zeta C .
\tag{13.4}
$$

The inner-end value vanishes because the inner mass is fixed. A general variation changing the outer-boundary mass need not have $q_x(X_*)=0$. Tangent directions to source-free trajectories with fixed boundary mass do make both endpoints vanish; arbitrary smooth background variations do not.

For the pairing variation associated with the shared scaling principal part,

$$
\delta K_{QQ,nm}-\delta K_{PP,nm}
=\frac{2\sqrt{k_n k_m}}{X_*}\int_0^{X_*}q(x)\cos[(k_n+k_m)x]\mathrm{d} x
$$

Only the principal part is displayed here. With the pairing convention of (12.4), multiply this difference by $-i/2$. Integrating twice by parts,

$$
\int_0^{X_*}q\cos(sx)\mathrm{d} x=
\frac{(-1)^{n+m}q_x(X_*)-q_x(0)}{s^2}
-\frac1{s^2}\int_0^{X_*}q_{xx}\cos(sx)\mathrm{d} x,\quad s=k_n+k_m .
$$

For sufficiently smooth backgrounds, the last integral has extra decay. Hence the leading boundary matrix is

$$
\boxed{
(\delta B_\partial)_{nm}=-\frac{i}{X_*}
\frac{\sqrt{k_n k_m}}{(k_n+k_m)^2}
[(-1)^{n+m}q_x(X_*)-q_x(0)] .}
\tag{13.5}
$$

**Proposition 13.1 (Logarithmic shell coefficient).** Let $$d_0=q_x(0)$$ and $$d_1=q_x(X_*)$$ be real. The boundary principal part satisfies

$$
\boxed{
\left\lVert
\delta B_{\partial,M}
\right\rVert_2^2
=
\frac{d_0^2+d_1^2}{6\pi^2}
\log M+O(1).
}
\tag{13.6}
$$

**Proof.** Substituting

$$
k_n=\frac{n\pi}{X_*}
$$

gives

$$
\left\lvert
(\delta B_\partial)_{nm}
\right\rvert^2
=
\frac{nm}{\pi^2(n+m)^4}
\left[
(-1)^{n+m}d_1-d_0
\right]^2.
$$

For the shell $$l=n+m\leq M+1$$,

$$
\begin{aligned}
\sum_{n=1}^{l-1}
\frac{n(l-n)}{l^4}
&=
\frac{l^3-l}{6l^4}\\
&=
\frac{1}{6l}
-\frac{1}{6l^3}.
\end{aligned}
$$

The constant square terms give a harmonic series, while the cross term contains $$(-1)^l/l$$ and has bounded partial sums.

The remaining shells

$$
M+1<l\leq 2M
$$

in the rectangular truncation contribute a uniformly bounded amount. This gives equation (13.6).

Extending the $$O(1)$$ remainder to the full matrix requires sufficient additional frequency decay of the remaining variation terms. $$\square$$

Good control of $$B,\dot{B}$$ along fixed-mass trajectories therefore cannot be transferred mechanically to $$\delta B$$ in every background direction.

C131 reports a fit of the boundary principal part at 2,048 modes, with

$$
d_0=0,
\qquad
d_1\simeq 0.0506416.
$$

The analytic logarithmic coefficient is

$$
4.33076\times 10^{-5},
$$

and the measured coefficient is

$$
4.33181\times 10^{-5}.
$$

These values come from the dialogue report and have not been recomputed here.

*Record reference: C131 (boundary variation).*

### 13.3 Possible remedy using the boundary Sylvester inverse (work in progress)

Even when $\delta B_\partial\notin\mathfrak S_2$, it may be a bounded operator. Its absolute entries are controlled by $C\sqrt{nm}/(n+m)^2$; row and column sums are uniformly bounded (compare a scale integral), so the Schur test gives boundedness. For every $s>0$,

$$
\sum_{n,m}n^{-2s}\frac{nm}{(n+m)^4}<\infty
$$

since summing over $m$ at fixed $n$ gives $O(1/n)$ before the $n^{-2s}$ weight. Thus in the diagonal comparison model $W^{-s}\delta B_\partial\in\mathfrak S_2$. After Sylvester inversion,

$$
(\delta X_\partial)_{nm}\sim\frac{\sqrt{nm}}{(n+m)^3},
$$

For $0<s<1/2$, $W^{1-s}\delta X_\partial$ can be Hilbert–Schmidt, and $W^{-(1-s)}\in\mathfrak S_2$, so $\delta X_\partial\in\mathfrak S_1$. However, with a generic nonzero boundary coefficient, the squared Hilbert–Schmidt norm of $W^{1/2}\delta X_\partial W^{1/2}$ still has a logarithmic tail. It cannot automatically be trace class.

This is a conditional analysis of the diagonal boundary comparison model, offered to clarify the next research steps. It does not establish background differentiability for the genuine nondiagonal $H_+$ or complete $\delta X,\delta Y$. The actual variation also contains

$$
i(H_+\delta X+\delta X\bar H_+)=\delta B-i(\delta H_+X+X\delta\bar H_+)
$$

and mixed time–background derivatives such as $\delta\dot X$, which require control in a common function space.

*Record reference: C131 and the diagonal-model consequence worked out in these notes.*

### 13.4 Energy-dual bound for the renormalized force

Let $\Gamma_R=\Gamma_{\rm NF2}$ or the corresponding dynamical reference state. Equation (5.9) bounds the operator norm of $\mathcal W^{-1/2}DK[\zeta]\mathcal W^{-1/2}$ on $\ell^2$ by $C\left\lVert \zeta\right\rVert_\mathcal X$. Assuming (12.14) holds,

$$
\begin{aligned}
P_{\rm sub}[\zeta]&=\tfrac12\operatorname{Tr}(DK[\zeta](\Gamma-\Gamma_R)),\\
|P_{\rm sub}[\zeta]|&\le \tfrac C2\left\lVert \zeta\right\rVert_\mathcal X
\left\lVert \mathcal W^{1/2}(\Gamma-\Gamma_R)\mathcal W^{1/2}\right\rVert_1 .
\end{aligned}
\tag{13.7–13.8}
$$

The trace is understood as the product of the two weighted operators; its existence follows from bounded-operator/trace-class duality. Thus

$$
\boxed{P_{\rm sub}\in\mathcal X^*.}
\tag{13.9}
$$

For the full force $P_R=P_{\rm sub}+P_{\rm ref,R}$, one must further prove finiteness of the reference-restoration force in the same energy dual and justify finite matching and contact-term cancellation for dynamical references after cutoff removal.

### 13.5 A static-response criterion for continuum mean-field well-posedness

**Theorem 13.2 (Conditional well-posedness).** Let $K(t):\mathcal X\to\mathcal X^*$ be a uniformly coercive, form-bounded symmetric family. Assume the homogeneous equation $\dot v=\mathbb J K(t)v$ has a strongly continuous bounded propagator $U(t,s)$ on the energy space. If $u_{\rm stat}(t)=-K(t)^{-1}P_R(t)$ belongs to $W^{1,1}([0,T];\mathcal X)$, a continuous energy-space solution with initial state $u_0\in\mathcal X$ is given by

$$
u(t)=u_{\rm stat}(t)+U(t,0)(u_0-u_{\rm stat}(0))
-\int_0^t U(t,s)\dot u_{\rm stat}(s)\mathrm{d} s
\tag{13.10}
$$

**Proof.** Set $u=u_{\rm stat}+v$. Since $Ku_{\rm stat}=-P_R$, the equation formally becomes $\dot v=\mathbb J Kv-\dot u_{\rm stat}$. The last forcing term is in $L^1_t\mathcal X$, making the Duhamel integral legitimate in the energy space and yielding a continuous mild solution. With sufficient domain regularity it solves the differential equation. Coercivity supplies a uniform form bound on $K^{-1}:\mathcal X^*\to\mathcal X$. $\square$

A sufficient condition is $K\in W^{1,\infty}_t\mathcal B(\mathcal X,\mathcal X^*)$ and $P_R\in W^{1,1}_t\mathcal X^*$, since

$$
\dot u_{\rm stat}=K^{-1}\dot K K^{-1}P_R-K^{-1}\dot P_R
\tag{13.11}
$$

then gives the required time regularity. Mere $P_R\in C_t\mathcal X^*$ is insufficient. In particular, continuity of energy-weighted trace-class covariance does not automatically imply time differentiability when evolution has an unbounded generator. This is an independent obstacle after Stage 131.

*Record reference: C131; the static-response criterion is organized following the line of reasoning in the dialogue.*

<a id="section-14"></a>

## 14. Numerical evidence

Different references, initial states and grids are not combined into a single physical prediction. All data use the internal dimensionless units of their respective records; physical one-loop coefficients are multiplied by $\hbar$, and many runs take $\hbar=1$. The following tables are transcribed from the records and the accessible result files, not recomputed.

### 14.1 Static polarization: Stage 118

The frozen background has $r_a=1$, $b=2$, $G=0.12$ and $m_a=0.08$:

$$
\chi=\sum_{n=1}^4 c_n\sin(n\pi(r-1)),\quad
\Pi=\sum_{n=1}^4 p_n\sin(n\pi(r-1)),
$$

with $c=(0.21,-0.13,0.08,0.04)$ and $p=(0.19,0.11,-0.07,0.05)$. The background is used only for the instantaneous Gaussian spectrum and is not assumed to be a static Einstein solution.

| Modes $M$ | Born contraction | Full relative vacuum energy | $e_{\rm pol}$ |
|---:|---:|---:|---:|
| 16 | -0.169785462 | -0.172142302 | -0.002356840 |
| 32 | -0.175065207 | -0.177422119 | -0.002356912 |
| 64 | -0.180222860 | -0.182579786 | -0.002356926 |
| 128 | -0.185366014 | -0.187722943 | -0.002356929 |
| 256 | -0.190509998 | -0.192866927 | -0.002356930 |
| 512 | -0.195658368 | -0.198015297 | -0.002356929 |

The difference is stable and negative, consistent with the estimate in (11.3) and concavity. At 32 modes, independent frequency integration and the symplectic spectral method differ by about $4.3\times10^{-13}$. The last digits are not a rigorous continuum error bound.

*Record references: R2 pp. 2336–2338.*

### 14.2 Adiabatic initial state and covariance propagation: Stage 122

| Modes $M$ | Final free-subtracted energy | Final adiabatic-subtracted energy | Propagated purity residual |
|---:|---:|---:|---:|
| 16 | 0.0109126739 | 0.0106354782 | $2.22\times10^{-14}$ |
| 32 | 0.0109125455 | 0.0106354857 | $3.24\times10^{-14}$ |
| 64 | 0.0109124948 | 0.0106354880 | $6.86\times10^{-14}$ |

This run uses 240 time steps and 1,024 radial integration points. At the final classical time the minimum of $f$ is about 0.9336; the classical energy drift is of order $10^{-12}$–$10^{-11}$ and the one-loop work residual is about $1.15\times10^{-7}$. The different final subtracted energies demonstrate the need for reference matching.

*Record reference: `stage122_full_results.txt`.*

### 14.3 Tail control in a frozen optical basis: Stage 126

| Modes $M$ | Radial basis weighted HL | Optical basis weighted HL | Optical-subtracted energy |
|---:|---:|---:|---:|
| 16 | $7.00258\times10^{-4}$ | $5.36489\times10^{-4}$ | 0.0108171898 |
| 32 | $7.66953\times10^{-5}$ | $6.35572\times10^{-5}$ | 0.0108171941 |
| 64 | $2.17807\times10^{-5}$ | $1.53755\times10^{-5}$ | 0.0108171947 |

Here $X_*=1.0482244561$ and $k_1\simeq2.9993385$. The weighted HL is the recorded high–low-frequency weighted-block diagnostic, not a mathematical error bound. The optical basis reduces this tail indicator; the final subtracted energies of the two bases are close in this experiment.

*Record reference: `stage126_optical_results.txt`.*

### 14.4 Full Sylvester normal form and NF2: Stages 129–130

At $t=0.06$ in Stage 129, the full Sylvester residuals for 16 and 32 modes were approximately $1.93\times10^{-15}$ and $3.49\times10^{-15}$ respectively. The normal-form identity residual was about $4.01\times10^{-7}$, including the time-discrete derivative. Stage 130 compared both frozen and moving optical bases at $M=16,32,64,128$. The moving-basis results at $t=0.06$ are below; the finite-difference step is $2\times10^{-4}$.

| Modes $M$ | $\lVert B\rVert_2$ | NF2 weighted pairing trace norm | High-frequency tail | $\kappa$ |
|---:|---:|---:|---:|---:|
| 16 | 0.279063 | 3.019852 | 0.023886 | 0.238093 |
| 32 | 0.279082 | 3.025193 | 0.007093 | 0.238093 |
| 64 | 0.279089 | 3.027438 | 0.002596 | 0.238093 |
| 128 | 0.279092 | 3.028408 | 0.001115 | 0.238093 |

The mass $C_b\simeq0.5543331$, and $f_{\min}\simeq0.93348$. The stability criterion $\kappa<1$ has a substantial margin. The sampled trace norm approaches a stable value while the high-frequency tail decreases. A full infinite-dimensional trace-class proof remains dependent on the hypotheses of Section 12.

| Modes $M$ | Restored energy increment $H$ | Restored mass-source increment $J$ | Absolute residual of the $H$ identity |
|---:|---:|---:|---:|
| 16 | 0.0002773341 | 0.0003348979 | $1.10\times10^{-13}$ |
| 32 | 0.0002772816 | 0.0003348793 | $5.73\times10^{-13}$ |
| 64 | 0.0002772718 | 0.0003348750 | $2.67\times10^{-12}$ |
| 128 | 0.0002772698 | 0.0003348740 | $7.02\times10^{-12}$ |

Both normal and anomalous blocks contribute. At 128 modes the normal contribution to $H$ is 0.0102380365, whereas the anomalous contribution is -0.0099607667. Their substantial cancellation makes clear why particle-number contributions alone cannot reproduce the full backreaction.

*Record references: `stage129_normalform_results.txt`, `stage130_nf2_results.txt`, `stage130_recovery_results.txt`.*

### 14.5 Stage 131 boundary matching and mean-field tests

C131 reports matching in a frozen optical coordinate, reference-trace differences at 512 modes and a boundary-variation coefficient test at 2,048 modes. Reported mean-field calculations used 8 and 16 modes, the interval $[0,0.12]$, 120 time steps and a 512-point radial grid. The maximum one-loop total-energy drift after matched subtraction was respectively $1.143\times10^{-6}$ and $1.157\times10^{-6}$. At 8 modes, using 240 time steps reduced the drift to about $2.86\times10^{-7}$, consistent with reduced time-integration error.

These are finite-cutoff results. Convergence of the fully matched mean field at 32 and 64 modes, uniform energy-dual control of the complete reference force and its time regularity have not been established. Some original C131 numerical attachments could not be reopened; the values here are reported from the dialogue, with no further precision guarantee.

*Record reference: C131.*

<a id="section-15"></a>

## 15. Results and next research tasks

| Result or problem | Present evidence | Essential qualification |
|---|---|---|
| Spherical mass constraint, sourced flux and mass bracket | Exact classical derivations | Untrapped sector, specified canonical gauge and boundary conditions |
| Negative semidefinite nonlocal Hessian and coercivity | Source-free analytic proofs | Sign of sourced kernel does not follow automatically |
| Cartan–BFV and Schur complement | Classical and finite-cutoff matching | Complete original quantum measure not established |
| Spacetime-smeared geometric algebra | Leading reference-representation construction | Common domain of nonlinear composite operators not proved |
| Local geometric mass mixing | First-order contractions and geometric-response matching | Full covariant source counterterms not independently recovered |
| Static Born-subtracted polarization | Conditional absolute estimate and numerical convergence | Weighted Galerkin convergence required; nonequilibrium sign open |
| One-loop mean-field conservation | Exact finite-cutoff identity | Continuum traces and time variations not established |
| NF2 and continuum linear fluctuations | Conditional estimates on smooth backgrounds | Full Hadamard property and general background variation unproved |
| Matched reference-vacuum restoration force | Candidate functional and finite-cutoff tests | Complete covariant CTP matching and time regularity open |
| Nonperturbative Hamiltonian | Positivity-obstruction theorem | Physical energy zero and nondegenerate representation remain unknown |
| Physical clock and finite number of states | Comparison models and conditional finite-rank theorem | Genuine spectral selection and nonzero physical inner product unproved |
| Complete four-dimensional quantum gravity | Classical and perturbative structures | Spherical symmetry does not represent independent gravitational-wave modes |

### 15.1 Shortest logical route for the next stage

1. Separate the leading boundary pairing in general smooth background directions. Prove weighted ideal estimates for the Sylvester inverse and identify which weights remain nonsummable.
2. Differentiate the full $H_+$ and $B$ in background and time directions. Establish continuum control of $\delta X$, $\delta Y$ and the dynamical reference covariance. If reference derivatives diverge, first prove cancellation of the finite-cutoff contact terms within a common functional.
3. Under a single physical counterterm and wall-matching prescription, prove that $P_{\rm ref,R}$ and the total $P_R$ belong to $\mathcal X^*$. Establish adequate time regularity or a substitute weak-solution criterion.
4. Apply the well-posedness criterion (13.10) to obtain the continuum one-loop mean field, mass readout and energy conservation. Numerically, perform independent convergence tests in mode count (32, 64 and higher), time step and radial grid.
5. Unify the stress tensor, dilaton source, geometric sources, initial-surface terms and physical-wall contact terms through one effective action. Independently verify matching between the covariant and reduced quantum measures.

The aim of this sequence is a continuum **one-loop effective theory**. Nonperturbative positivity, the interacting vacuum, genuine physical constraint projections and four-dimensional nonspherical extensions should remain separate long-term research directions rather than being declared solved outside the one-loop framework.

## Conclusion

Starting from null-cone quantization and a finite physical state-space proposal, the project has progressively tested counterexamples, gauge matching, composite operators and semiclassical responses. It has obtained nonlinear classical EKG structures of clear scope and a finite-cutoff one-loop dynamics in which matter fluctuations and constrained geometry backreact together. The deeper mathematical findings also include restrictions on nonperturbative positivity, equal-time geometric operators and boundary background variations.

The decisive open problem is whether a physically matched reference-vacuum restoration force can be legitimately defined in general background directions with the time regularity needed in the continuum energy space. Its resolution, together with covariant source and boundary matching, would enable the next stage of the continuum one-loop theory to move beyond finite-mode calculations. A subsequent investigation of the full nonperturbative Hilbert space can then proceed on a clearer and more testable footing.

## Appendix A. Notation and normalization

| Symbol | Definition or convention |
|---|---|
| $r_a,b,L$ | Inner/outer-wall areal radii; $L=b-r_a$, $r_a>0$ |
| $C,f$ | Misner–Sharp mass and $1-2GC/r$; $f>0$ |
| $Y,\Pi,a,j$ | $Y=\chi'-\chi/r$, $a=(Y^2+\Pi^2)/2$, $j=\Pi Y$ |
| $B(u,R)$ | Classical accumulated exponent $2G\int_u^R a(s)\mathrm{d} s/s$, distinct from the pairing block $B$ |
| $w,h,H_b$ | Lapse variable, propagation coefficient $h=fw$, Brown–York-type Hamiltonian |
| $J,H_J,h_J$ | Smooth mass source and corresponding Hamiltonian/propagation coefficient |
| $K,\mathcal K_J$ | Hessian quadratic form and nonlocal constraint kernel |
| $D_J,c_J$ | First-derivative kernel jump and leading logarithmic reference-trace coefficient density |
| $\Gamma,u,P_R$ | Normalized Gaussian covariance, one-loop mean-field coefficient, renormalized backreaction force |
| $B_R,\mathcal D_M$ | Finite reference-vacuum restoration functional and common subtraction functional |
| $H_+,B,X,Y$ | Positive-frequency block, pairing block and two Sylvester corrections; the latter $Y$ differs from the radial derivative field $Y(r)$ |
| $W,\mathcal W,\mathcal X$ | One-dimensional frequency weight, doubled canonical weight and natural energy space |
| $\mathfrak S_2,\mathfrak S_1$ | Hilbert–Schmidt and trace classes |
| $e_{\rm pol},T$ | Born-subtracted polarization coefficient, derivative of covariance with respect to the auxiliary feedback interpolation |
| $\hbar$ | Quantum expansion parameter; after Section 9 the physical one-loop correction is generally obtained by multiplying its coefficient by $\hbar$ |

## Appendix B. Original-record index and verification notes

The locations below refer to the original internal records, not externally published references.

| Original record | Subject | Sections |
|---|---|---|
| R1 pp. 129, 274–398 | Null symplectic structure, linearization, Peierls bracket and one loop | 1–2 |
| R1 pp. 434–581 | Clock spectrum, finite dimension and compressed CCR | 2 |
| R1 pp. 663–780, 946–1096 | Coercivity, endpoint noise and two-sided clock | 2, 7 |
| R1 pp. 1153–1325 | Gluing, replica and fixed-geometry generalized entropy | 2 |
| R2 pp. 7–299 | Four-dimensional extension, continuum exponentiation obstructions | 1, 7 |
| R2 pp. 456–618, 931–1143 | Cartan–BFV, exact integration and boundary measure | 6 |
| R2 pp. 685–710, 765–790, 1144–1251 | Quadratic geometry, positivity and nonperturbative obstructions | 7–8 |
| R2 pp. 1723–1800 | Exact classical reduction and mass operators | 3–4, 8 |
| R2 pp. 1801–1882 | Equal-time flux, spacetime smearing and leading gravitational cumulants | 7 |
| R2 pp. 1942–1980 | Comprehensive assessment, four-particle positivity theorem | 2, 8 |
| R2 pp. 1981–2071 | Source matching, Schur complement and geometric contractions | 3–6, 8 |
| R2 pp. 2074–2097 | Affirmative results and research-route evaluation | 3–8, 15 |
| R2 pp. 2098–2182 | Dynamical Hessian, Fock representation and local-stress obstacles | 5, 9, 12 |
| R2 pp. 2184–2292 | Common counterterms, reference subtraction and Ward conditions | 9–10 |
| R2 pp. 2293–2359 | Finite reference vacuum, wall and relative determinant | 10–11, 14 |
| R2 pp. 2360–2386 | Causal polarization, Born response and reference-restoration objective | 10–11 |
| C120–C126 | Point splitting, adiabatic states, boundaries and optical geometry | 10, 12–14 |
| C127–C130 | Connections, Sylvester normal form, NF2 and trace class | 12–14 |
| C131 | Background variations, boundary logarithm, matched restoration and mean field | 13–15 |

These notes reorganize the derivations and clarify potentially conflated concepts: sourced versus source-free kernels, static versus dynamical polarization, and fixed-reference subtraction versus background-dependent reference differentiation. The original records contain many comparison models, numerical tests and intermediate revisions; this account does not reproduce every stage or independently verify every detail of all 3,712 pages. Some Stage 131 attachments were not accessible for renewed inspection. No code was rerun and no external literature-priority claims are made.

