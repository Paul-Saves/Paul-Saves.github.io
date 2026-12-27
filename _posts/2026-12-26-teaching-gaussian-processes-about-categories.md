---
layout: post
title: "Steel, Wood or Aluminium? Teaching Gaussian Processes About Categories"
author: Paul Saves
about_work: "Paper: Neurocomputing, 2023"
section: Mathematics
date: 2026-12-26 18:00:00 +0100
description: "How can a model learn that two materials behave alike? Four ways to do it, what they cost, and a theoretical clarification on Remark 3 and Theorem 2."
next_post: the-shape-of-correlation
next_why: "What the set of all valid correlation matrices looks like."
---

A Gaussian process predicts by similarity: nearby points should give similar results. That works for a length or a load. But how close is steel to wood?

In a [2023 paper](https://doi.org/10.1016/j.neucom.2023.126472) with Youssef Diouane, Nathalie Bartoli, Thierry Lefebvre and Joseph Morlier, we compared several answers and proposed a new one. This post sums up the method and clarifies two of its theoretical statements (Remark 3 and Theorem 2); Theorem 1 and all numerical results remain unchanged.

## Four ways to compare categories

Each method builds a table of correlations between the *L* possible choices. They differ in how much freedom they allow.

| Kernel | What it learns | Parameters | With 13 choices |
|---|---|---|---|
| **Gower distance** | one correlation for all pairs | 1 | 1 |
| **Continuous relaxation** | one value per choice | L | 13 |
| **Exponential hypersphere** (ours) | one value per pair, positive only | L(L − 1)/2 | 78 |
| **Hypersphere** | one value per pair, any sign | L(L − 1)/2 | 78 |
{: .table .table-sm .small}

## More freedom, better predictions, higher cost

The first test is a set of 13 curves. The second is a bending beam with 12 possible cross-sections. Both tests use 98 training points. The curve errors are quoted as printed in the paper: only compare them with one another.

| Kernel | Curves: error | Beam: error | Beam: training time |
|---|---|---|---|
| **Gower distance** | 30.08 | 1.386 cm | 8 s |
| **Continuous relaxation** | 22.35 | 1.160 cm | 89 s |
| **Exponential hypersphere** | 1.88 | **0.125 cm** | 2,769 s |
| **Hypersphere** | **1.28** | not tested | not tested |
{: .table .table-sm .small}

The richer kernel is about ten times more accurate on the beam, and about 350 times slower to train. It is not always worth it: on a larger problem in the paper, the simplest kernel did about as well.

Since then, Raphaël Carpintero Perez, Sébastien Da Veiga and Josselin Garnier have published an [independent and reproducible comparison](https://arxiv.org/abs/2510.01840) of 23 categorical kernels on 42 datasets. Hypersphere kernels, including ours, can be competitive, but only with long training. *Nested* kernels, which group similar choices, are among the best, even when the groups are not known in advance. The clarifications below do not affect their results.

## Clarifying Remark 3: exponential vs. hypersphere

Our kernel is the entrywise exponential of the hypersphere one. If T is a hypersphere matrix, ours is

<p class="text-center"><strong>R<sub>ij</sub> = exp( |log ε| (T<sub>ij</sub> − 1) )</strong></p>

where ε is a small threshold. This can be undone number by number, with a logarithm. The paper concluded that, for correlations above ε, the two kernels are equivalent (Remark 3). **They are not**, because only one direction is safe:

- **Exponential:** a valid correlation matrix T always gives a valid R. This is Theorem 1.
- **Logarithm:** a valid R does not always come from a valid T.

Take three choices A, B and C, with correlations A–B = B–C = 0.9 and A–C = 0.65. Each kernel turns a correlation into a gap between points:

- **Hypersphere: the gap is an angle.** A correlation of 0.9 is 25.8°, so A and C can be up to 51.7° apart. A correlation of 0.65 needs 49.5°: possible.
- **Ours: the gap is a straight length, √(−log R).** A correlation of 0.9 is 0.325, so A and C can be up to 0.649 apart. A correlation of 0.65 needs 0.656: impossible.

Changing ε does not help: it only changes the size of the sphere, not the lengths we need. With more than three choices, closing every triangle is no longer enough: all the points must fit together on a common sphere.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/categorical-kernel-triangle.webp' | relative_url }}" alt="Left: with a correlation of 0.75 between A and C, sides of 0.325, 0.325 and 0.536 form a triangle. Right: with 0.65, the two sides of 0.325 laid end to end are slightly shorter than the third side of 0.656, leaving a gap." class="img-fluid rounded" width="1400" height="325" loading="lazy">
  <figcaption class="small text-secondary mt-2">Correlations turned into lengths, with A–B = B–C = 0.9.</figcaption>
</figure>

So, for three choices or more, the four kernels are nested, each strictly larger than the previous one. This holds when ε is free and the angles of our kernel may go up to π:

<figure class="text-center my-4">
  <img src="{{ '/assets/img/categorical-kernel-regions.webp' | relative_url }}" alt="Map of the correlations each kernel can reach for three choices. The Gower distance is a single diagonal line, inside the region of continuous relaxation, inside that of the exponential kernel, inside that of the hypersphere kernel. The point 0.9, 0.9, 0.65 lies in the region reached by the hypersphere kernel only." class="img-fluid rounded" style="max-width: 640px; width: 100%;" width="1400" height="711" loading="lazy">
  <figcaption class="small text-secondary mt-2">What each kernel can reach with three choices, when A–B = B–C and all correlations are positive. Darker regions belong to more kernels. The exponential kernel is shown with angles up to π (see below).</figcaption>
</figure>

## The proof of Theorem 2, repaired

Theorem 2 says that adding one parameter θ<sub>i</sub> ≥ 0 per choice to our kernel brings nothing new. Its proof relied on the same false equivalence. With ε fixed, the statement fails. Take six choices with T<sub>ij</sub> = 1 everywhere, θ<sub>i</sub> = &#124;log ε&#124;/2 for the first five and 0 for the sixth. Without the extra parameters, T would need correlations of 0 among the first five and ½ between each of them and the sixth. That is impossible, because 5 × (½)² > 1.

The statement becomes true if **ε may change** and the angles may go up to π. The paper stops at π/2, which also makes the result depend on the order in which the choices are listed.

Off the diagonal, the kernel with extra parameters is

<p class="text-center"><strong>R<sub>ij</sub> = exp( −θ<sub>i</sub> − θ<sub>j</sub> − |log ε| (1 − T<sub>ij</sub>) )</strong></p>

where T is a correlation matrix. Let S be the sum of all θ<sub>i</sub>, and choose

<p class="text-center"><strong>ε′ = ε · exp(−S/2), &nbsp; T′<sub>ij</sub> = ( |log ε| T<sub>ij</sub> + S/2 − θ<sub>i</sub> − θ<sub>j</sub> ) / ( |log ε| + S/2 )</strong></p>

with T′<sub>ii</sub> = 1. Then &#124;log ε′&#124; (1 − T′<sub>ij</sub>) = &#124;log ε&#124; (1 − T<sub>ij</sub>) + θ<sub>i</sub> + θ<sub>j</sub>, so R is unchanged and the extra parameters are gone.

It remains to check that T′ is a correlation matrix. Let e<sub>i</sub> be orthonormal vectors, u = ½ Σ √θ<sub>k</sub> e<sub>k</sub> and a<sub>i</sub> = √θ<sub>i</sub> e<sub>i</sub> − u. Then a<sub>i</sub> · a<sub>i</sub> = S/4, and a<sub>i</sub> · a<sub>j</sub> = S/4 − (θ<sub>i</sub> + θ<sub>j</sub>)/2 for i ≠ j. Therefore

<p class="text-center"><strong>|log ε′| T′ = |log ε| T + 2 [ a<sub>i</sub> · a<sub>j</sub> ]</strong></p>

on the diagonal too, where both sides equal &#124;log ε&#124; + S/2. This is a sum of two positive semidefinite matrices. ∎

## Summary of the clarified results

Here is what holds, and under which conditions:

| Result | Clarified statement | Conditions |
|---|---|---|
| **Theorem 1** | Our kernel always gives a valid correlation matrix, with values between 0 and 1. | None: true as published, and also with angles up to π. |
| **Theorem 2** | One extra parameter per choice adds nothing: L(L − 1)/2 parameters are enough. | ε is free, and angles go up to π. |
| **Remark 3** | Our kernel can reproduce a matrix R given by the hypersphere kernel. | ε is free, angles go up to π, R has positive entries, and the lengths √(−log R) are distances between points on a common sphere. |
| **Hierarchy** | Gower ⊂ continuous relaxation ⊂ exponential hypersphere ⊂ hypersphere. | ε is free, and angles go up to π. Strict from three choices on. |
{: .table .table-sm .small}

The numerical results do not change. The hypersphere kernel was slightly more accurate on the 13 curves, which is consistent with the clarified hierarchy.

**In SMT 2.0:** In the current implementation of `EXP_HOMO_HSPHERE` in [SMT](https://github.com/SMTorg/smt), the angles are rescaled to `(0, π/2]` and `|log ε|` is fixed to the upper hyperparameter bound `theta_bounds[1]` (default `20`, i.e. `ε = exp(−20)`), following the 2023 formulation. Theorem 1 guarantees that every resulting correlation matrix is valid; when full expressiveness or negative correlations are needed, `HOMO_HSPHERE` lets angles span `(0, 2π]` over the entire correlation elliptope.

---

**Acknowledgments:** I am grateful to my co-authors Youssef Diouane, Nathalie Bartoli, Thierry Lefebvre, and Joseph Morlier for their mentorship, collaboration, and foundational contributions to this work.

**Reference:** P. Saves, Y. Diouane, N. Bartoli, T. Lefebvre, and J. Morlier, "A mixed-categorical correlation kernel for Gaussian process," *Neurocomputing*, vol. 550, art. 126472, 2023. [DOI](https://doi.org/10.1016/j.neucom.2023.126472) · [arXiv](https://arxiv.org/abs/2211.08262) · [Code: SMT](https://github.com/SMTorg/smt). The theoretical clarifications in this post are my own informal note and have not yet been peer reviewed.

**See also:** R. Carpintero Perez, S. Da Veiga, and J. Garnier, "A reproducible comparative study of categorical kernels for Gaussian process regression, with new clustering-based nested kernels," preprint, 2025. [arXiv](https://arxiv.org/abs/2510.01840)
