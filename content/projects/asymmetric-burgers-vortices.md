+++
title = 'Linear Stability of Asymmetric Burgers Vortices at Large Circulation Beyond the Half-Strain Threshold'
date = 2026-11-06
weight = 1
summary = 'The asymmetric Burgers vortex is a steady Navier–Stokes flow held together by a non-axisymmetric strain with asymmetry ratio λ. At large circulation it was known to exist for every λ < 1, but its linear stability was known only for λ < 1/2. The paper gives a computer-assisted proof of linear stability for every λ ≤ 0.9399, using the vortex’s own profile as the weight in place of a Gaussian. Nonlinear stability is not addressed.'
tags = ['research', 'topic']
draft = false
+++

## Overview

Burgers vortices are a standard model of the thin vortex tubes seen in turbulent flow: diffusion spreads the vorticity, an external strain gathers it back in, and the two balance. When the strain is the same in every direction across the tube, the vortex is a Gaussian and its stability is well understood. When it is not, the vortex is squeezed out of shape by an amount measured by the asymmetry ratio λ, with 0 ≤ λ < 1.

At large circulation such a vortex exists for every λ < 1 (Maekawa), but its linear stability had been proved only for λ < 1/2. The obstacle is structural. The classical argument, due to Gallay and Wayne, works in a Gaussian-weighted space where the fast rotation of the vortex is skew-symmetric and drops out of the energy estimate. From λ = 1/2 on, the vortex no longer belongs to that space. The paper asks whether the threshold belongs to the flow or to the method, and shows that at 1/2 it belongs to the method.

## My role

Single-author paper, and the paper states how a large language model (Claude, Anthropic) was used: for the literature search, symbolic and algebraic derivations, the interval-arithmetic scripts and drafting the text. I set the direction of the work, chose the approach and the proof strategy, and checked the results. Responsibility for the content is mine.

## Approach

- **The vortex's own weight.** The energy estimate is carried out in the space weighted by the inverse of the vortex itself. There, all but one of the terms that grow with the circulation α are neutral.
- **An exact identity for what is left.** An entropy budget and a virial identity express the Fisher information of the vortex, relative to the Gaussian, through its second moments. This shows that the remaining term stays bounded as α grows.
- **A limiting form, checked by computer.** As α → ∞ the estimate reduces to one quadratic form that no longer depends on α. Its coercivity is proved with interval arithmetic (Arb), with outward rounding and no floating-point step. This is the only computer-assisted step in the proof.
- **Rotation-adapted barriers.** Gaussian bounds on the vortex, uniform in α, come from barriers with a small angular correction that cancels the angular part of the strain. The same correction gives a weight that works far from the core, where the vortex's own weight cannot be controlled.

## Results

- **Stability beyond the threshold.** For every λ ≤ 0.9399 and every sufficiently large circulation, the linearized operator is coercive on zero-mass perturbations, with an explicit rate. At λ = 1/2 the certified rate is 0.2408, against an upper limit of 0.25 set by the translation modes.
- **Decay in standard spaces.** The linearized flow decays exponentially in the polynomially weighted spaces used in the earlier literature.
- **Horizontal vorticity in three dimensions.** The horizontal-vorticity block of the three-dimensional linearization is stable for every λ < 1 and every circulation.
- **Three-dimensional perturbations, conditionally.** Together these give linear stability against three-dimensional perturbations in the same regime, under spectral hypotheses that are proved in the axisymmetric case and stated as assumptions otherwise.

## Links

- [Preprint of a preliminary version, with the certificates (Zenodo)](https://doi.org/10.5281/zenodo.23448800)

## Remark

Submitted to the Journal of Mathematical Fluid Mechanics in November 2026; not yet peer reviewed. The Zenodo version contains Sections 1–8; the decay and three-dimensional results were added for the submission. The circulation threshold is not explicit, and the proof gives a very large value. The method itself stops near λ = 1, where the limiting form is provably indefinite, so that range would need a different argument. The paper concerns the stability of one family of steady flows and makes no claim about the regularity of the Navier–Stokes equations.
